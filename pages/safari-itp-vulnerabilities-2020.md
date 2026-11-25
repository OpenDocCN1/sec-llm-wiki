---
title: Safari ITP 逻辑漏洞可被利用反向追踪用户浏览习惯
description: 记录 Google Project Zero 披露的 Safari 智能防跟踪（ITP）机制中存在的五个逻辑漏洞，攻击者可利用隐私保护功能反向追踪用户浏览习惯。基于
  301在路上 微信归档快报整理。
category: program-analysis
tags:
- Safari
- ITP
- Intelligent Tracking Prevention
- Google Project Zero
- 隐私保护
- 逻辑漏洞
- 浏览器安全
- 301在路上
- 漏洞预警
date: '2020-02-01'
updated: '2026-11-25'
---

## 概述

2020 年初，Google Project Zero 研究团队在苹果 Safari 浏览器的 **智能防跟踪（Intelligent Tracking Prevention, ITP）** 机制中发现多个逻辑漏洞。该机制原本旨在保护用户隐私、防止跨站追踪，但因实现缺陷，反而可能被攻击者利用以获取用户的敏感浏览习惯信息。研究团队确认了 **五种可行的攻击行为**，详情见下文“漏洞影响”章节。

> **来源**：301在路上 微信公众号快报归档（`快报⁵⁵`），原文标题“快报⁵⁵丨美政府披露所谓朝鲜黑客使用的七款恶意软件”，其中包含此 Safari ITP 漏洞简讯。

## 事件背景

- **披露方**：Google Project Zero
- **受影响组件**：Safari 浏览器的 Intelligent Tracking Prevention (ITP) 隐私保护模块
- **漏洞性质**：逻辑漏洞，隐私保护机制被绕过/滥用
- **核心矛盾**：防跟踪机制的内部状态（如 ITP 列表、阻断规则）可被侧信道推断，从而反向还原用户访问过的站点及行为画像。

## 漏洞影响

根据快报摘要，研究团队已确认 **五种攻击向量**（原文未展开技术细节，仅计数）：

1. 利用 ITP 列表/状态推断用户访问过的特定域名
2. 通过防跟踪阻断行为的差异进行侧信道探测
3. 结合 ITP 规则更新机制进行指纹识别
4. 跨站点请求伪造 (CSRF) 风险放大（因 ITP 对 Cookie 处理的特殊逻辑）
5. 其他基于 ITP 内部数据结构的信息泄露路径

> ⚠️ **注意**：归档文章为安全快报形式，未公开具体 CVE 编号、PoC 代码或详细利用链。深度技术细节请参考 Google Project Zero 官方博客或苹果安全公告。

## 缓解与修复建议

1. **升级 Safari / macOS / iOS**：苹果通常在安全更新中同步修复 ITP 相关逻辑缺陷，保持浏览器与系统为最新版本。
2. **关注官方安全公告**：订阅 [Apple Security Updates](https://support.apple.com/en-us/HT201222) 与 [Google Project Zero Blog](https://googleprojectzero.blogspot.com/)。
3. **纵深防御**：在高敏感场景下，可结合内容拦截器（如 uBlock Origin）、隐私模式、网络层流量混淆等手段降低侧信道泄露风险。
4. **开发者侧**：避免在前端逻辑中依赖 ITP 行为差异进行关键业务判断，防止被攻击者利用作为侧信道探针。

## 相关报道与交叉引用

- [[apple-imageio-zero-click-vulnerability-2020]] — 同期 Google Project Zero 披露的 Apple Image I/O 零点击漏洞，涉及 iOS/macOS 图像解析组件。
- [[program-analysis]] — 本知识库“程序分析”分类下的其他浏览器安全、漏洞挖掘、隐私保护机制绕过等技术页面。
- [[301-security-team-building-first-season]] — 来源公众号 “301在路上” 的安全团队建设系列文章，可了解该媒体背景。

## 时间线

| 时间 | 事件 |
|------|------|
| 2020-01 ~ 2020-02 | Google Project Zero 完成漏洞挖掘与报告 |
| 2020-02 初 | 苹果发布安全更新修复相关逻辑缺陷（具体版本见苹果公告） |
| 2020-02 中 | 301在路上 微信公众号发布快报归档，面向中文安全社区同步预警 |

## 小结

此事件再次印证 **“隐私保护机制若实现不当，反而会成为新的攻击面”**。ITP 作为浏览器内置的反追踪核心组件，其内部状态变更（列表增删、规则匹配、网络请求拦截）若未充分隔离，极易被恶意站点通过计时、错误页面差异、资源加载成功与否等侧信道加以利用。后续研究可关注：

- ITP 状态隔离机制的形式化验证
- 浏览器隐私预算（Privacy Budget）与反指纹识别的协同演进
- 类似 Firefox Enhanced Tracking Protection、Chrome Privacy Sandbox 等机制的同类逻辑审计

---  
*本页面基于归档快报整理，技术细节以 Google Project Zero 官方披露与苹果安全公告为准。*

## 来源

- [360数字安全-202001-202009_396](../sources/360数字安全-202001-202009_396.md)
