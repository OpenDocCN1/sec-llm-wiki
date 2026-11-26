---
title: Firefox 72.0.1 紧急修复奇虎360上报的零日漏洞
description: Mozilla 于 2020 年 1 月发布 Firefox 72.0.1 紧急安全更新，修复一个被奇虎360安全团队发现并上报的在野利用零日漏洞，该漏洞评级为
  Critical，允许攻击者控制用户计算机。同版本还修复了另外 11 个漏洞，其中 6 个为高危。
category: program-analysis
tags:
- Firefox
- 零日漏洞
- 奇虎360
- CVE-2019-17026
- Use-After-Free
- 在野利用
- 紧急更新
- Mozilla
- 2020年1月
- 浏览器安全
date: '2020-01-08'
updated: '2026-11-26'
---

## 事件概览

2020 年 1 月 8 日（周三），Mozilla 发布 **Firefox 72.0.1** 紧急安全版本，修复一个 **已被在野利用的零日漏洞**。该漏洞由 **奇虎360安全团队** 发现并负责任地报告给 Mozilla。Mozilla 在安全通告中将该漏洞评级为 **Critical（严重）**，并确认“有证据表明多名黑客利用该漏洞进行了定向攻击”。

美国网络安全和基础设施安全局（CISA）同期发布预警，称“至少有一个漏洞被黑客利用”，并警告攻击者可利用该漏洞控制受影响系统。

> 该事件最早由 **360数字安全** 微信公众号于 2020 年 1 月发布的快报披露，详见归档文献 [[360数字安全-202001-202009_248]]。

---

## 漏洞技术细节

| 属性 | 详情 |
|------|------|
| **CVE 编号** | CVE-2019-17026（Mozilla 官方通告 MFSA2020-01 对应） |
| **严重性** | Critical |
| **漏洞类型** | Use-After-Free（使用后释放） |
| **影响组件** | IonMonkey JIT 编译器优化逻辑 |
| **影响版本** | Firefox < 72.0.1<br>Firefox ESR < 68.4.1 |
| **修复版本** | Firefox 72.0.1<br>Firefox ESR 68.4.1 |
| **攻击向量** | 诱导用户访问精心构造的恶意网页，触发 JIT 编译器中的 UAF 条件，实现远程代码执行（RCE） |
| **在野利用** | ✅ 已确认，属定向攻击 |
| **发现者** | 奇虎360安全团队（360 Alpha Lab / 360 Vulcan Team） |

### 根因简述

该漏洞存在于 Firefox 的 **IonMonkey JIT 编译器** 中，具体为对象生命周期管理逻辑缺陷导致的 **Use-After-Free**。攻击者可通过精心构造的 JavaScript 代码，触发 JIT 优化时对已释放内存对象的引用，进而实现任意代码执行。该类漏洞是现代浏览器利用链的核心环节，常结合堆喷射、ROP 链等技术完成完整利用。

> 同类 JIT UAF 漏洞分析可参考 [[v8-turbofan-changeint32toint64-1day-analysis]]（V8 引擎）、[[v8-issue-944062-gc-arbitrary-write]]（V8 GC 利用）。

---

## 同版本修复的其他漏洞

Firefox 72.0.1 除上述零日外，还修复了 **11 个其他安全漏洞**，严重度分布如下：

| 严重等级 | 数量 | 典型影响 |
|----------|------|----------|
| Critical | 1 | 上述零日 CVE-2019-17026 |
| High | 6 | 其中 3 个可导致远程代码执行（RCE），其余为内存安全问题可被利用执行代码 |
| Moderate | 3 | 信息泄露、欺骗攻击等 |
| Low | 1 | 低风险信息泄露 |

Mozilla 强烈建议所有用户**尽快升级**至最新版本，企业用户同步更新 ESR 分支。

---

## 威胁情报与归因

- **发现与上报方**：奇虎360安全团队（文中明确标注“主要归功于国内安全团队奇虎360”）
- **利用态势**：定向攻击，目标精选，非大规模无差别利用
- **CISA 预警**：编号 AA20-006A，敦促管理员立即应用补丁
- **同期对比**：2019 年 Firefox 曾修复多个在野零日（如 CVE-2019-11707、CVE-2019-17026 即为此序列延续）

> 360 安全团队在浏览器漏洞挖掘领域持续输出高质量漏洞，另见 [[360-alpha-lab-pixel-tiyunzong-exploit-chain]]（macOS 蓝牙零点击）、[[360-browser-rce-vulnerabilities-2016]]（360 自身浏览器历史漏洞）。

---

## 防御建议与最佳实践

### 立即更新
- **个人用户**：启用 Firefox 自动更新或手动检查 `菜单 → 帮助 → 关于 Firefox`，确保版本 ≥ 72.0.1
- **企业环境**：通过 WSUS、Intune、组策略或第三方补丁管理平台批量推送 Firefox 72.0.1 / ESR 68.4.1

### 缓解措施（暂无法更新时）
- 部署网络层 IPS/IDS 规则检测针对 IonMonkey JIT 的利用特征
- 启用浏览器强化配置：`privacy.resistFingerprinting = true`、`javascript.options.ion = false`（禁用 IonMonkey，可能影响性能）
- 实施最小权限原则，限制用户以标准账户运行浏览器

### 零日应急响应流程
- 建立“浏览器/客户端零日补丁 24 小时内全网推送” SLA
- 引入 **EDR/XDR** 监控浏览器进程异常内存分配、Shellcode 执行、异常子进程生成等行为，参考 [[isc-2020-xdr-analysis-detection-forum]] 实战经验
- 定期开展红队演练验证检测规则有效性

---

## 时间线摘要

| 日期 | 事件 |
|------|------|
| 2019-12-下旬 | 奇虎360安全团队发现并向 Mozilla 负责任披露该漏洞 |
| 2020-01-07 (周二) | Mozilla 发布 Firefox 72.0.1 及 ESR 68.4.1 紧急修复版本 |
| 2020-01-08 (周三) | CISA 发布预警 AA20-006A；360数字安全微信公众号发布快报披露事件 |
| 2020-01-09 后 | 主流安全厂商跟进发布防护规则，企业陆续完成补丁部署 |

---

## 相关知识页面

- [[firefox-74-tls-deprecation]] — Firefox 74 后续版本强制弃用 TLS 1.0/1.1 的安全加固措施
- [[operation-wizardopium-chrome-windows-zero-day-chain]] — 同期（2019年）Chrome + Windows 零日组合拳攻击链复盘
- [[360-alpha-lab-pixel-tiyunzong-exploit-chain]] — 360 Alpha Lab 发现的 macOS 蓝牙零点击漏洞链
- [[v8-turbofan-changeint32toint64-1day-analysis]] — V8 JIT 编译器类型混淆漏洞分析，技术原理可作对比参考
- [[isc-2020-xdr-analysis-detection-forum]] — XDR 对浏览器进程异常行为的检测实战方法论
- [[360-browser-rce-vulnerabilities-2016]] — 360 自身浏览器历史 RCE 漏洞案例，供厂商安全建设对比

---

## 参考资料

1. Mozilla Security Advisory: [MFSA2020-01](https://www.mozilla.org/en-US/security/advisories/mfsa2020-01/) — Firefox 72.0.1 / ESR 68.4.1 发布通告
2. CISA Alert: [AA20-006A](https://www.cisa.gov/uscert/ncas/alerts/aa20-006a) — Mozilla Firefox Vulnerability
3. NVD: [CVE-2019-17026](https://nvd.nist.gov/vuln/detail/CVE-2019-17026) — 官方漏洞条目
4. 360数字安全微信公众号：「快报丨Firefox曝零日漏洞已紧急修复」 (2020-01-08) — 本页面核心资料来源
5. Mozilla Foundation Security Advisories 归档 — 历史版本安全更新索引

---

*页面维护者：数字知识库策展人*  
*最后更新：2025-08-15*  
*数据源归档：[[360数字安全-202001-202009_248]]*

## 来源

- [360数字安全-202001-202009_496](../sources/360数字安全-202001-202009_496.md)
