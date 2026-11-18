---
title: 利用360 Quake网络空间测绘检测Cobalt Strike Clone Site钓鱼网站
description: 本文详细分析了Cobalt Strike Clone Site工具生成钓鱼网站的特征，包括HTML标签嵌入的内容特征与顺序特征，构建了两条Quake搜索语法，全网探测发现44个独立IP其中40个确认为钓鱼站点，并给出全球分布情况与开源数据集链接。
category: uncategorized
tags:
- 360 Quake
- 网络空间测绘
- Cobalt Strike
- Clone Site
- 钓鱼网站检测
- 威胁情报
- 主动测绘
date: '2024-01-15'
updated: '2026-11-19'
---

## 概述

Cobalt Strike 作为一款商业化渗透测试工具，其 **Clone Site（克隆网站）** 功能可对任意目标网站进行镜像复制，并嵌入键盘记录 JavaScript 与零尺寸 IFRAME 投递载荷，广泛用于实战钓鱼攻击。360 Quake 团队通过对比克隆站点与真实站点的 HTTP 响应体差异，提炼出**内容特征**、**顺序特征**及**强特征**，编写 Quake 搜索语法，实现全网范围内的自动化检测与分布分析。

> 相关背景：360 Quake 在「深度协议特征分析」方法论下，已将主动测绘能力从「已知漏洞扫未知资产」延伸至「已知资产+协议深度特征挖掘未知威胁」[[deep-protocol-analysis-automated-vulnerability-discovery]]。本文即为该方法论在 C2 钓鱼基础设施发现场景的典型落地。

---

## Clone Site 生成钓鱼页面的特征分析

### 整体嵌入流程

Clone Site 工作流程可归纳为三阶段：

1. **Teamserver 侧**：拉取目标站点首页 HTML，在 `<head>` 后强制插入 `<base href="真实站点URL">` 与 `<link rel="shortcut icon" ...>`，确保相对路径静态资源正常加载。
2. **客户端侧**：根据攻击者勾选选项，在 `</body>` 前按固定顺序插入 `<IFRAME>`（载荷投递）与 `<script src="/jquery/jquery.min.js">`（键盘记录）。
3. **落站**：Teamserver 将最终 HTML 托管为钓鱼站点。

### 关键特征清单

| 特征类别 | 具体表现 | 备注 |
|----------|----------|------|
| **内容特征-Head** | `<head> <base href="...">` 紧随 `<link rel="shortcut icon" type="image/x-icon" href="/favicon.ico">` | 代码逻辑决定的固定顺序 |
| **内容特征-Body尾部** | `<IFRAME WIDTH="0" HEIGHT="0" src="..."></IFRAME>` 标签全大写、零尺寸 | 载荷投递向量 |
| **内容特征-Body尾部** | `<script src="/jquery/jquery.min.js"></script>` 路径固定 | 伪装成 jQuery 的键盘记录器 |
| **顺序特征** | 若两标签共存：`IFRAME → script → </body>`；若仅单标签：必在 `</body>` 前 | 客户端插入逻辑强制顺序 |
| **强特征（JS 文件）** | `/jquery/jquery.min.js` 实为 `keylogger.js` 修改版，变量名（如 `_0x...` 混淆变量）可做指纹 | 需主动请求 JS 文件二次验证 |

> 该特征提取过程类似于对 NPS 误配置 SOCKS5 代理的指纹化识别[[nps-misconfigured-socks-proxy-discovery]]，均属于「主动测绘+协议深度特征」的典型应用。

---

## Quake 检测语法构建

基于上述特征组合，生成两条高精度搜索语法（**语法一**侧重键盘记录脚本，**语法二**侧重零尺寸 IFRAME）：

```text
# 语法一：键盘记录脚本特征
response:"<head> <base href=" AND response:"<link rel=\\"shortcut icon\\" type=\\"image/x-icon\\" href=\\"/favicon.ico\\">" AND response:"jquery/jquery.min.js\\"></script> </body>"

# 语法二：零尺寸 IFRAME 特征
response:"<head> <base href=" AND response:"<link rel=\\"shortcut icon\\" type=\\"image/x-icon\\" href=\\"/favicon.ico\\">" AND response:"WIDTH=\\"0\\" HEIGHT=\\"0\\"></IFRAME>"
```

> 语法设计原则：多特征 AND 组合，降低误报；特征选取自 Clone Site 代码硬编码逻辑，版本迁移性强。

---

## 全网探测结果与分布

| 指标 | 数值 | 说明 |
|------|------|------|
| 命中独立 IP | 44 | Quake 实时测绘数据 |
| 确认钓鱼站点 | 40 | 人工复核/沙箱验证 |
| 误报率 | ~9% | 主为测试环境或已下线站点 |
| 全球分布 | 覆盖北美、欧洲、亚太多国 | 热力图见原文及 GitHub 数据集 |

**开放数据集**：完整 IP 列表、响应体样本、地理坐标已托管至  
👉 [360quake/CobaltStrike_Phishing_Website](https://github.com/360quake/CobaltStrike_Phishing_Website)

---

## 实战验证案例

随机抽取两个命中 IP 直接访问，均呈现典型钓鱼页面：
- 页面视觉与目标站点无差异（得益于 `<base>` 标签）
- 浏览器开发者工具 Network 面板可见 `jquery.min.js` 实为键盘记录脚本
- IFRAME 已加载远程载荷（C2 Beacon 或漏洞利用框架）

---

## 结论与展望

1. **主动测绘数据**已成为威胁情报的重要源头，可补全「资产-漏洞-威胁」闭环。
2. **协议深度特征**（而非单一 Banner/指纹）是识别 C2 基础设施、钓鱼站点、恶意代理等灰色资产的关键。
3. 后续可将该检测能力集成至 **Quake API**、**SOAR 自动化剧本** 或 **攻击面管理平台**，实现持续监测与封堵。

> 「网络空间测绘，始于资产，但不止于资产。」—— 360 Quake 团队

---

## 参考资料

1. Cobalt Strike 官方文档 - Website Clone Tool：<https://www.cobaltstrike.com/help-website-clone-tool>
2. MDN `<base>` 标签说明：<https://developer.mozilla.org/zh-CN/docs/Web/HTML/Element/base>
3. 360 Quake 开源数据集：<https://github.com/360quake/CobaltStrike_Phishing_Website>

---

## 交叉引用

- [[deep-protocol-analysis-automated-vulnerability-discovery]] — 360 Quake 深度协议特征分析方法论全景
- [[nps-misconfigured-socks-proxy-discovery]] — 同源「主动测绘+指纹识别」在 NPS 代理滥用场景的实战
- [[http3-quic-protocol-security-analysis]] — Quake 在 HTTP/3 协议层面的测绘与安全分析

## 来源

- [360Quake空间测绘-202011-202304_65](../sources/360Quake空间测绘-202011-202304_65.md)
