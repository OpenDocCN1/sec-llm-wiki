---
title: 利用 360 Quake 检测 GitHub Pages 域名接管漏洞实战指北
description: 详细记录利用 360 Quake 空间测绘引擎检测指向 GitHub Pages 且已被删除的域名，并演示完整的域名接管漏洞复现流程，涵盖
  IP 获取、Quake 检索语法、漏洞验证及 GitHub Pages 绑定接管的实战步骤。
category: ai-security
tags:
- 360 Quake
- 网络空间测绘
- 域名接管
- GitHub Pages
- Subdomain Takeover
- 攻击面管理
- 实战演示
date: '2023-08-15'
updated: '2026-11-18'
---

## 概述

本页面沉淀自 360 Quake 官方微信公众号发布的实战技术文章，系统梳理了利用 **360 Quake 网络空间测绘引擎** 发现并验证 **GitHub Pages 域名接管漏洞** 的完整方法论。文章采用「三步走」实战框架：获取 GitHub Pages IP 段 → Quake 检索存在隐患的域名 → 构建恶意 Pages 完成接管，并给出了关键检索语法、漏洞特征识别及修复建议。

> 相关背景：360 Quake 作为主动测绘型网络空间测绘系统，其核心技术 DNA 与石油地震勘探类比，具备综合性、动态性、多维性三大特点，详见 [[360-quake-naming-seismic-exploration-analogy]]。在攻击面管理（ASM）场景下，Quake 支持数字/物理/社会三空间映射与数据订阅服务，详见 [[quake-extended-threat-intelligence-application]]。

## 域名接管漏洞原理

**域名接管** 通常发生在 `example.com` 或 `subdomain.example.com` 通过 CNAME 指向已被删除或弃用的云服务（如 GitHub Pages、Heroku、AWS S3 等）时。攻击者可在同一服务商处创建同名资源，绑定该域名，从而发布任意内容、窃取 Cookie、实施钓鱼等。

**典型攻击链**：
1.  受害者配置 `sub.example.com` CNAME → `victim.github.io`
2.  受害者删除 GitHub Pages 仓库，但 **未删除 DNS 记录**
3.  攻击者创建同名仓库 `attacker.github.io`，添加 `CNAME` 文件指向 `sub.example.com`
4.  GitHub 验证通过，攻击者获得子域名控制权

> 此类风险属于 **攻击面管理（ASM）中的「影子 IT 资产」与「配置漂移」问题**，Quake 通过全网主动测绘可大规模发现此类悬空解析，详见 [[quake-extended-threat-intelligence-application#影子it资产]]。

## GitHub Pages 服务简介

**GitHub Pages** 是 GitHub 提供的静态站点托管服务，直接从仓库读取 HTML/CSS/JS 文件（可选 Jekyll 构建）并发布。默认域名格式为 `username.github.io` 或 `orgname.github.io`，支持自定义域名绑定。

- 官方文档：[管理 GitHub Pages 站点的自定义域](https://docs.github.com/cn/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- 核心特征：默认解析指向 GitHub 共享 IP 池，HTTP 响应头含 `Server: GitHub.com`，404 页面提示 `There isn't a GitHub Pages site here.`

## 实战流程：三步走接管演示

### 步骤 1：获取 GitHub Pages IP 地址段

GitHub Pages 默认域名 `github.io` 解析至统一 IP 池。可通过 `ping`、`dig` 或 Quake 资产详情获取。

```bash
ping github.io
# 示例输出：185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
```

> **实战提示**：GitHub Pages IP 段相对固定，但建议定期刷新。Quake 资产详情页可直接查看目标资产的历史解析 IP 变更记录。

### 步骤 2：使用 Quake 检索疑似可接管域名

在 Quake 搜索框使用以下语法组合，筛选 **指向 GitHub Pages IP 且 HTTP 响应特征为 404/默认页面** 的域名：

```yaml
# 核心语法：IP 段 + 协议/端口 + HTTP 特征
ip:"185.199.108.0/24" AND port:"80" AND http.body:"There isn't a GitHub Pages site here"
# 或
ip:"185.199.108.0/24" AND http.title:"404" AND http.body:"GitHub Pages"
```

**检索要点**：
- **IP 范围**：覆盖 GitHub Pages 全部出口段（建议使用 CIDR 聚合）
- **协议端口**：80/443 双协议覆盖
- **指纹特征**：
  - Body 包含 `There isn't a GitHub Pages site here`
  - Title 为 `404` 或 `Site not found`
  - Header `Server: GitHub.com`
  - 证书颁发者为 `DigiCert` / `Let's Encrypt` 且 SAN 含 `github.io`

> **进阶技巧**：结合 `domain:` 后缀过滤（如 `domain:".gov.cn"` 定向监测重保单位），或使用 Quake **数据订阅服务** 定期推送新增命中资产，详见 [[quake-extended-threat-intelligence-application#攻击面数据订阅]]。

### 步骤 3：验证漏洞并完成接管

#### 手工验证
访问候选域名，观察是否返回 GitHub Pages 默认 404 页面：
- 页面标题：`404 • There isn't a GitHub Pages site here`
- 无自定义内容，无重定向

#### 构建恶意 Pages 仓库
1.  新建公开仓库 `takeover-demo`
2.  根目录创建 `index.html`（任意演示内容）
3.  创建 `CNAME` 文件，内容为目标域名（如 `victim-sub.example.com`）
4.  Settings → Pages → Source 选择 `main` 分支 → Custom domain 填入目标域名 → 勾选 `Enforce HTTPS`

#### 验证接管成功
等待 DNS 传播（通常秒级~数分钟），访问目标域名，应显示攻击者部署的 `index.html` 内容，且浏览器地址栏显示受害者域名、证书有效。

## 检测自动化与持续监测建议

| 阶段 | 工具/方法 | 关键动作 |
|------|-----------|----------|
| **资产发现** | Quake API / 数据订阅 | 定期拉取 `ip:"GitHub Pages CIDR" AND http.body:"404特征"` 资产 |
| **去重校验** | 自有脚本 | 解析 CNAME 链，确认指向 `*.github.io` 且仓库不存在（API 404） |
| **风险分级** | 内部评分模型 | 结合域名等级（主域/子域）、业务敏感度、是否含 Cookie/表单 |
| **通知修复** | 工单系统 / 邮件 | 推送至资产责任人，附修复指引：删除 DNS 或恢复 Pages |
| **复测闭环** | 定时任务 | 修复后 24h/7d 复查，防止配置漂移复发 |

> **防御侧视角**：企业可部署 **品牌保护监测**，利用 Quake 历史测绘数据回溯发现早期钓鱼站点搭建痕迹，详见 [[quake-financial-anti-phishing-case-study]]。

## 扩展：同类托管服务接管风险

GitHub Pages 只是典型代表，**所有「DNS 指向共享托管服务」的场景均存在同类风险**：

| 服务商 | 典型 CNAME 后缀 | 404 特征关键词 |
|--------|-----------------|----------------|
| GitHub Pages | `*.github.io` | `There isn't a GitHub Pages site here` |
| GitLab Pages | `*.gitlab.io` | `The page could not be found` |
| Netlify | `*.netlify.app` | `Not Found - Netlify` |
| Vercel | `*.vercel.app` | `This page could not be found` |
| AWS S3 | `*.s3.amazonaws.com` | `NoSuchBucket` |
| Azure Blob | `*.blob.core.windows.net` | `The specified container does not exist` |
| Heroku | `*.herokuapp.com` | `No such app` |
| Shopify | `*.myshopify.com` | `Sorry, this shop is currently unavailable` |

**通用检测模板**（Quake 语法）：
```yaml
ip:"<服务商出口CIDR>" AND http.body:"<404特征关键词>" AND NOT http.body:"<正常业务特征>"
```

## 修复与防范指南

1.  **删除 DNS 记录**：停用服务时，同步删除对应的 CNAME/A 记录
2.  **启用 DNS 监控**：使用工具（如 `dnstwist`、Quake 订阅）监控核心域名解析变更
3.  **配置 CAA 记录**：限制证书颁发机构，降低接管后申请有效证书风险
4.  **资产全生命周期管理**：纳入 CMDB，变更流程强制校验 DNS 与服务状态一致性
5.  **定期攻击面扫描**：接入 Quake ASM 数据订阅，实现持续监测与零延迟告警

## 交叉引用与延伸阅读

- [[360-quake-naming-seismic-exploration-analogy]] — Quake 命名由来与主动测绘技术 DNA 解析
- [[quake-extended-threat-intelligence-application]] — Quake 在攻击面管理（ASM）中的三空间映射与数据订阅落地
- [[quake-financial-anti-phishing-case-study]] — 基于历史测绘数据的金融反钓鱼早期发现实战
- [[quake-device-fingerprint-login-restriction]] — Quake 平台设备指纹识别与登录限制机制
- [[llm-asset-discovery-via-network-mapping]] — 利用 Quake 等测绘引擎发现公网暴露的 LLM/API 资产方法论

## 参考资料

1.  GitHub Docs: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/cn/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
2.  360 Quake 官方公众号原文：《Quake接管域名指北》
3.  OWASP: [Subdomain Takeover](https://owasp.org/www-project-top-ten/2017/A6_2017-Security_Misconfiguration)
4.  EdOverflow: [can-i-take-over-xyz](https://github.com/EdOverflow/can-i-take-over-xyz) — 可接管服务清单与指纹库

## 来源

- [360Quake空间测绘-202011-202304_21](../sources/360Quake空间测绘-202011-202304_21.md)
