---
title: ASP.NET Cookieless 模式下 URL 插入 Session ID 实现 XSS 利用技巧
description: 深度解析 ASP.NET Cookieless 模式机制，结合实战案例演示如何利用 URL 中自动插入的 Session ID 标识符注入
  XSS Payload，绕过常规过滤实现跨站脚本攻击。
category: program-analysis
tags:
- ASP.NET
- Cookieless
- Session ID
- XSS
- URL注入
- 漏洞利用
- 红队技术
date: '2021-08-12'
updated: '2026-11-18'
---

## 概述

ASP.NET 框架提供 **Cookieless Session** 功能，用于在客户端禁用 Cookie 时仍能维持会话状态。该机制会自动将 Session ID 嵌入 URL 路径中（格式为 `/(S(<session_id>))/`）。本文详细记录一次真实 SRC 漏洞挖掘案例：目标站点 `liveblogat.redbull.com`（Intigriti 平台）虽未启用 Cookieless，但后端仍接受并解析 URL 中的 Cookieless 标识符，攻击者可借此在 URL 路径中注入任意字符，结合特定页面的反射逻辑实现 **存储型/反射型 XSS**。

> **核心洞察**：即使 `web.config` 中显式设置 `cookieless="UseCookies"` 禁用 Cookieless，ASP.NET 运行时仍会**无条件解析** URL 中的 `(A(...))` 或 `(S(...))` 标识符，且不会返回错误。这一“兼容性行为”成为绕过前端 WAF、注入 Payload 的关键攻击面。

## 技术原理

### Cookieless Session URL 结构

标准 Cookieless URL 示例：

```
http://www.example.com/(S(lit3py55t21z5v55vlm25s55))/orderform.aspx
```

- `(S(...))` —— 标准 Session ID 标识符
- `(A(...))` —— **匿名标识符**（Anonymous ID），用于未登录用户的会话追踪，**长度与字符集限制极宽松**

### 路径注入行为

| 访问路径 | 实际解析路径 | 页面内资源引用示例 |
|----------|--------------|-------------------|
| `/A/B/C/(A(xxx))/default.aspx` | `/A/B/C/default.aspx` | `<script src="/(A(xxx))/Script.js"></script>` |
| `/(A(xxx))/A/B/C/default.aspx` | `/A/B/C/default.aspx` | `<script src="/(A(xxx))/A/B/C/Script.js"></script>` |

**关键点**：ASP.NET 会将标识符**原样保留**在生成的 HTML 资源路径（`src`、`href`、`action` 等）中，且**不进行 HTML 实体编码**。

### 默认配置与兼容性

```xml
<!-- web.config 默认行为 -->
<sessionState cookieless="AutoDetect" />  <!-- 现代浏览器走 Cookie，不生成 URL 标识符 -->
```

即便改为 `cookieless="UseCookies"`（强制 Cookie），运行时 **依然会解析并剥离** URL 中的 `(A(...))`/`(S(...))`，不会抛出 400/500 错误。这种“宽容解析”使得攻击者可在**任意路径深度**插入 Payload。

## 实战利用链

### 漏洞发现流程

1. **目标识别**：`liveblogat.redbull.com`，后端 ASP.NET（响应头 `X-AspNet-Version`、`X-Powered-By` 暴露）。
2. **接口探测**：发现 `/特定ID/AllEvents.aspx` 反射用户可控参数。
3. **字符测试**：尝试反射 `"`)('` 等特殊字符 → **均成功回显**，无过滤/编码。
4. **常规 XSS Payload 失效**：`<script>alert(1)</script>` 等被 WAF/框架拦截或上下文不匹配。
5. **突破口**：结合 Cookieless 机制，将 Payload 嵌入 URL 路径标识符。

### Payload 构造

目标页面在生成 JS 引用时会拼接当前路径前缀，攻击者构造：

```
http://liveblogat.redbull.com/(A(%22onerror=%22alert%601%60%22))/AllEvents.aspx
```

- `%22` → 双引号 `"`
- `%60` → 反引号 `` ` ``（绕过引号过滤，利用 JS 模板字符串执行）

**服务端处理后生成的 HTML 片段**：

```html
<script src="/(A("onerror="alert`1`"))/Script.js"></script>
```

浏览器解析时，`src` 属性值为 `/(A("onerror="alert`1`"))/Script.js`，触发 `onerror` 事件 → **XSS 执行**。

### 利用条件清单

| 条件 | 说明 |
|------|------|
| 后端 ASP.NET (WebForms / MVC) | 依赖 `System.Web.SessionState` 模块 |
| 页面存在**相对路径资源引用** (`src="/..."`, `href="/..."`) | 绝对路径或 CDN 域名不受影响 |
| 目标页面**直接反射 URL 路径片段** | 或通过 `Request.Path` / `Request.RawUrl` 拼接输出 |
| 无 CSP `script-src 'self'` 等强策略 | 否则需结合 CSP Bypass 技巧 |

## 防御与缓解

### 代码层面

- **禁止在服务端拼接 `Request.Path`/`RawUrl` 到 HTML 属性**  
  改用 `ResolveClientUrl("~/Script.js")`、`Url.Content("~/Script.js")` 等框架方法生成安全路径。
- **显式禁用 Cookieless 解析**（需 .NET 4.7.2+）：

```xml
<sessionState cookieless="UseCookies" />
<httpRuntime enableVersionHeader="false" />
```

> 注：旧版本即使设置 `UseCookies` 仍会解析标识符，建议结合 **UrlRewrite / IIS Request Filtering** 在入口层拦截含 `(A(` 或 `(S(` 的请求。

### WAF / 网关层面

- 规则示例（ModSecurity / Nginx Lua）：

```nginx
if ($request_uri ~* \(A\(|\(S\() {
    return 400;  # 或重定向至安全页面
}
```

### CSP 防御纵深

```
Content-Security-Policy: script-src 'self' 'nonce-<random>' https://trusted.cdn.com; base-uri 'self';
```

- `base-uri 'self'` 限制 `<base>` 标签，防止相对路径劫持。
- `script-src` 仅允许 nonce/hash/白名单域名，内联脚本与非白名单域名均被阻断。

## 交叉引用与延伸阅读

- [[cookie-security-fundamentals]] —— Cookie/Session 基础安全机制与同源策略
- [[xss-haozi-lab-walkthrough]] —— XSS 靶场通关技巧，含上下文逃逸与编码绕过
- [[http-header-forgery-stored-xss]] —— HTTP 头伪造导致的存储型 XSS 另类攻击面
- [[web-cache-poisoning-techniques]] —— 缓存投毒视角下的路径注入与键污染
- [[xd-security-xss-vulnerability-notes-day25-28]] —— XD 安全课程 XSS 专题笔记（含 HttpOnly 绕过、WAF 绕过）

## 附录：常见 Cookieless 标识符变体

| 前缀 | 含义 | 典型场景 |
|------|------|----------|
| `(S(` | Session ID | 已登录用户会话 |
| `(A(` | Anonymous ID | 未登录/匿名用户追踪 |
| `(F(` | Forms Auth Ticket | `FormsAuthentication` 模块生成 |
| `(V(` | ViewState MAC | 旧版 ViewState 加密标识 |

> **提示**：渗透测试中可批量 Fuzz `/(A(<payload>))/...`、`/(S(<payload>))/...` 等路径，配合自动化工具（如 `ffuf`、`dirsearch` 自定义字典）快速发现反射点。

## 时间线

| 日期 | 事件 |
|------|------|
| 2021-08-06 ~ 2021-08-12 | 原文发布于微信公众号「web漏洞挖掘tips」周刊 |
| 2021-08-12 | 知识页创建归档 |

---
*本页面基于微信归档文章整理，旨在沉淀 ASP.NET Cookieless 机制导致的 XSS 攻击面与利用技巧，供代码审计、渗透测试、蓝队加固参考。*

## 来源

- [3072-201906-202301_12](../sources/3072-201906-202301_12.md)
