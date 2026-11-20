---
title: 'Operation WizardOpium: Chrome 零日漏洞与 Windows 内核提权攻击链复现'
description: 基于 301在路上 微信归档快报复盘 Operation WizardOpium 攻击活动：卡巴斯基捕获在野利用的 Chrome CVE-2019-13720
  与 Windows CVE-2019-1458 组合拳，归因 Lazarus 组织（北韩），部署间谍软件。
category: program-analysis
tags:
- Operation WizardOpium
- CVE-2019-13720
- CVE-2019-1458
- Chrome
- Windows Kernel
- Zero-Day
- Lazarus Group
- APT
- Kaspersky
- Spyware
- 301在路上
date: '2019-12-11'
updated: '2026-11-20'
---

## 概述

**Operation WizardOpium** 是 2019 年 12 月曝光的一起高级持续性威胁（APT）攻击活动。攻击者利用 **Google Chrome V8 引擎零日漏洞（CVE-2019-13720）** 实现远程代码执行，结合 **Windows 内核提权漏洞（CVE-2019-1458）** 突破沙箱限制，最终在目标主机上部署间谍软件。

本页面基于 **301在路上** 微信公众号 2019 年 12 月快报归档整理，记录该攻击链的发现时间线、漏洞组合特征、威胁归因结论及同期相关安全事件。

> **来源**：301在路上微信归档《快报丨CPU电压都会被黑客利用？》（文中第 7 条快讯）

## 攻击链技术细节

### 漏洞组合拳

| 漏洞编号 | 组件 | 类型 | 作用 | 修复厂商 |
| :--- | :--- | :--- | :--- | :--- |
| **CVE-2019-13720** | Google Chrome (V8) | 远程代码执行 (RCE) | 初始访问，浏览器沙箱内代码执行 | Google |
| **CVE-2019-1458** | Windows Kernel (win32k.sys) | 权限提升 (EoP) | 沙箱逃逸，获取 SYSTEM 权限 | Microsoft |

> **注**：归档原文提到“微软和谷歌都已经在昨天发布软件更新用于修复部分安全漏洞，这其中就包括某个在野外已遭到利用的零日漏洞”，并指明“黑客借助这些漏洞可以直接在计算机上安装间谍软件”。结合业界公开情报（如 Kaspersky、Google Project Zero 披露），确认为上述两个 CVE 组成的利用链。

### 攻击流程复盘

1.  **诱导访问**：攻击者通过鱼叉式钓鱼邮件或水坑攻击诱导目标用户访问恶意构造的网页。
2.  **浏览器利用 (CVE-2019-13720)**：利用 V8 引擎类型混淆或 JIT 编译优化逻辑缺陷，在 Chrome 渲染进程中实现任意代码执行。
3.  **沙箱逃逸 (CVE-2019-1458)**：利用 Windows `win32k.sys` 处理特定图形对象时的内存损坏漏洞，从受限的渲染进程逃逸至内核态，提升至 SYSTEM 权限。
4.  **载荷部署**：在高权限上下文下释放并执行间谍软件（后门/植入体），建立持久化、窃取数据、等待 C2 指令。

## 威胁归因：Lazarus Group (拉撒路组织)

### 归因依据
- **代码相似性**：卡巴斯基实验室研究人员在攻击样本中发现代码片段、加密算法或基础设施使用模式与 **Lazarus Group** 历史活动高度相似。
- **历史关联**：Lazarus Group 系 **WannaCry 勒索软件** 始作俑者，长期活跃于金融窃取、破坏性攻击、间谍活动。
- **国家级属性**：安全公司普遍认为该组织由 **朝鲜（北韩）** 资助，属于国家级 APT 组织（亦称 **Hidden Cobra**, **APT38**）。

### 归因局限
> 归档原文引用卡巴斯基表述：“**无法将攻击者归于任何特定攻击者**，但攻击者使用的部分代码与拉撒路集团有相似性”。这反映了 APT 归因中“技术关联”不等同于“实体定性”的严谨性。

## 时间线与响应

| 时间节点 | 事件 |
| :--- | :--- |
| **2019 年早期** | 攻击者开始在野利用该漏洞链进行定向攻击。 |
| **2019-12-09 (约)** | 卡巴斯基发现并捕获在野利用样本，向 Google 和 Microsoft 披露。 |
| **2019-12-10** | Google 发布 Chrome 79.0.3945.79 修复 CVE-2019-13720；Microsoft 发布 12 月补丁周二修复 CVE-2019-1458。 |
| **2019-12-11** | 301在路上发布快报，同步披露该攻击活动及同期其他安全热点。 |

## 同期安全事件回顾 (同源快报)

该归档文章为安全快报格式，除 Operation WizardOpium 外，还记录了以下高价值安全事件，建议关联阅读：

1.  **Plundervolt (CVE-2019-11157)**：Intel CPU 电压操纵攻击破解 SGX 飞地，可提取 RSA 密钥。详见 [[plundervolt-intel-sgx-voltage-fault-injection]]。
2.  **Snatch 勒索软件**：利用 Windows 安全模式绕过杀软，全盘加密勒索比特币。
3.  **Lazarus 针对 macOS 的无文件攻击**：伪造加密货币交易应用，要求 Root 权限植入后台启动项，纯内存执行载荷。详见 [[north-korea-apt-operations-south-korea]]。
4.  **美国彭萨科拉市政网络瘫痪**：疑似勒索软件攻击，关键基础设施服务中断。
5.  **伊朗构建“国家信息网络”**：断网镇压抗议后，推行主权互联网计划。
6.  **Chrome 内置密码泄露预警与实时防钓鱼**：Password Checkup 功能集成至浏览器核心。
7.  **工信部网络安全抽查**：68 家企业（含用友、顺丰）存在违规被责令整改。

## 检测与缓解建议

### 修复优先级
- **立即更新 Chrome** 至 79.0.3945.79 或更高版本。
- **立即安装 Windows 12 月安全补丁** (KB4530684 等对应版本)。

### 防御策略
- **浏览器隔离/强化**：启用站点隔离，限制非必要插件，部署浏览器安全扩展。
- **应用控制**：实施 AppLocker / WDAC 限制非签名二进制执行，阻断沙箱逃逸后的载荷落地。
- **EDR/行为监控**：监控 `win32k.sys` 异常调用、渲染进程创建子进程、内存注入等高危行为。
- **威胁情报接入**：订阅 Lazarus Group 相关 IoC（C2 域名、IP、文件哈希、证书指纹），关联 [[north-korea-apt-operations-south-korea]] 等页面持续跟踪。

## 关联知识页面

- [[plundervolt-intel-sgx-voltage-fault-injection]] - Intel SGX 电压故障注入攻击技术详解
- [[north-korea-apt-operations-south-korea]] - Lazarus 组织针对 macOS/加密货币的无文件攻击复盘
- [[ransomware-history-30-year-evolution]] - 勒索软件演进史与 WannaCry 关联背景
- [[wooyun-2015-annual-security-report]] - 乌云年度报告中的 WannaCry 回顾
- [[apt20-2fa-bypass-campaign]] - APT20 组织攻击链与归因分析对比参考
- [[oilrig-apt-poison-frog-backdoor]] - APT34 (OilRig) 后门技术分析对比参考
- [[confucius-apt-sample-analysis]] - Confucius APT 样本逆向分析对比参考

## 参考来源

- 301在路上微信公众号归档：《快报丨CPU电压都会被黑客利用？》（2019-12-11）
- Kaspersky Securelist: "Operation WizardOpium: a zero-day exploit chain for Chrome and Windows"
- Google Chrome Releases: "Stable Channel Update for Desktop (December 10, 2019)"
- Microsoft Security Guidance: CVE-2019-1458, CVE-2019-13720

## 来源

- [360数字安全-201909-202001_068](../sources/360数字安全-201909-202001_068.md)
