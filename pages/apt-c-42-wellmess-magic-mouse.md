---
title: APT-C-42 WellMess 魔鼠组织完整攻击画像
description: 沉淀360安全大脑首披露的APT-C-42（WellMess/魔鼠）组织完整攻击画像：供应链入侵（VPN客户端0day）、边界渗透、内网后渗透三阶段战术、Go/.NET双平台武器库、UTC+3时区归因分析，关联CISA/NCSC联合公报中APT29复用该工具集攻击疫苗研发机构的情报线索。
category: ai-security
tags:
- APT-C-42
- WellMess
- 魔鼠
- APT攻击
- 供应链攻击
- VPN客户端0day
- 威胁情报
- 归因分析
- 360安全大脑
- CISA
- NCSC
- APT29
- 新冠疫苗攻击
- Go语言恶意软件
- .NET后门
- UTC+3时区
date: 2020-07-17
updated: '2026-11-22'
---
## 概述

**APT-C-42（WellMess/魔鼠）** 是 360 安全大脑于 2020 年 7 月首次披露的一个全新 APT 组织。该组织自 2017 年 12 月起持续活跃至 2019 年 12 月，针对国内某机构服务器及某网络基础服务提供商实施长期定向攻击。其核心特征包括：擅长使用 Go 语言构建跨平台（Windows/Linux）攻击武器、具备供应链入侵、边界渗透、内网后渗透三阶段完整攻击链、攻击时区定位为 UTC+3（东三区）。

2020 年 7 月 16 日，美国网络安全和基础设施安全局（CISA）、英国国家网络安全中心（NCSC）、加拿大通信安全机构（CSE）及美国国家安全局（NSA）发布联合公报，披露 **APT29（Cozy Bear）复用 WellMess 工具集** 针对美、英、加三国新冠病毒研究及疫苗研发机构发动攻击，将该组织推向国际视野。

> **命名由来**：WellMess 为该组织核心函数名，推测原意为 "WelcomeMessage"。因 Golang 吉祥物为地鼠，且 "Mess" 谐音 "Mise"（混乱），360 安全大脑将其命名为 **"魔鼠"**，编号 **APT-C-42**。

## 攻击时间线

| 时间节点 | 事件描述 |
|----------|----------|
| **2017-12** | 首次针对目标机构服务器发起网络渗透攻击 |
| **2018** | 日本互联网应急响应中心（JPCERT/CC）报道该组织活动，但仅将其归类为未知 Golang 恶意软件 |
| **2019-08 至 2019-09** | 攻击重心转向某网络基础服务提供商（VPN 产品供应商），实施供应链攻击 |
| **2019-12** | 360 安全大脑完成溯源分析，正式定义为 APT 组织并命名 |
| **2020-07-16** | CISA/NCSC/CSE/NSA 联合公报披露 APT29 复用 WellMess 攻击疫苗研发机构 |
| **2020-07-17** | 360 安全大脑发布《独家四连问证实：被低估的混乱军团——全新APT组织WellMess“魔鼠”》完整披露 |

## 组织定性依据：为何属于 APT 行列

根据 APT 定义（高级持续性威胁，Advanced Persistent Threat），WellMess 组织满足三大核心特征：

| APT 特征 | WellMess 组织表现 |
|----------|-------------------|
| **高级** | • 使用 Go 语言开发跨平台（Windows/Linux）武器库<br>• 拥有 Go/.NET 双平台后门体系<br>• 利用 VPN 客户端 0day 漏洞（SRC-2020-281）实施供应链攻击<br>• 攻击工具模块化、插件化设计 |
| **长期** | • 持续活跃两年以上（2017.12–2019.12）<br>• 对目标进行长期控制与情报收集<br>• 服务器端后门无持久化设计（利用服务器极少重启特性） |
| **威胁** | • 针对网络基础服务提供商实施供应链攻击，影响面广<br>• 攻击前期周密筹划，多阶段联动<br>• 关键基础设施级目标，潜在破坏力毁灭性 |

## 三阶段攻击战术体系（基于 MITRE ATT&CK 映射）

360 安全大脑将 WellMess 攻击过程划分为三个阶段，形成 **"迂回作战、环环相扣"** 的战术闭环：

```mermaid
graph LR
    A[供应链入侵阶段] --> B[边界渗透阶段]
    B --> C[内网后渗透阶段]
```

### 供应链入侵阶段 —— **WellVpn** 代号行动

**核心手法**：恶意 VPN 服务器 + 社会工程学 + 客户端 0day 漏洞利用

- **攻击链条**：
  1. 架设恶意 VPN 服务器
  2. 社会工程学诱导目标单位技术人员连接
  3. 利用 **VPN 客户端升级程序漏洞（0day，后编号 SRC-2020-281）**，自动下载执行恶意更新包
  4. 投递 **WellMess_Downloader** 下载器 → 最终植入 **WellMess_Botlib** 后门

- **关键技术细节**：
  - 漏洞触发条件：客户端连接恶意服务器时自动检查更新并执行
  - 恶意更新包由攻击者控制，实现供应链投毒
  - 360 安全大脑捕获在野 0day 利用，协同厂商完成修复

- **影响评估**：该 VPN 产品为各机构广泛使用的网络基础服务系统，**"攻破一点，伤及一片"**，属关键基础设施级供应链风险。

### 边界渗透阶段 —— **WellServ** 代号行动

**核心手法**：公网服务器漏洞利用 + 供应商信任关系滥用 + 凭证窃取

- **攻击向量**：
  - 直接利用公网服务器安全漏洞入侵
  - **疑似** 利用失陷供应商的信任关系，获取账户凭证接入目标边界服务（VPN、邮件服务等）
  - 部署专用后门维持 Shell 权限，定时反连 C2

- **后门特征**：
  - Go 语言编写，跨平台
  - 无内置持久化机制（依赖服务器长期运行不重启特性）
  - 功能：信息收集、横向移动、内网端口转发、代理跳板隧道建立

### 内网后渗透阶段

**核心能力**：双平台后门体系 + 第三方工具链 + 隧道代理

| 组件类型 | 具体工具/技术 | 说明 |
|----------|---------------|------|
| **Go 类后门** | WellMess_Botlib 等 | 核心控制组件，跨平台 |
| **.NET 类后门** | 多个变种 | 针对 Windows 环境深度适配 |
| **持久化组件** | 计划任务、注册表、服务安装等 | 针对内网主机植入持久化 |
| **第三方工具** | Mimikatz、Procdump、Nmap、Frp/Neo-reGeorg 等 | 凭证导出、网络扫描、隧道代理 |
| **横向移动** | SMB/IPC/WMI/远程桌面 | 结合窃取凭证实施 |

- **隧道代理体系**：建立多层代理跳板（Frp、Neo-reGeorg 等），实现内网深层渗透与数据窃取通道隐匿。

## 武器库技术解析

### 核心恶意软件家族

| 家族名称 | 语言 | 平台 | 功能定位 | 关键特征 |
|----------|------|------|----------|----------|
| **WellMess_Botlib** | Go | Windows/Linux | 核心后门/远控 | 模块化插件架构、C2 通信加密、心跳机制 |
| **WellMess_Downloader** | Go | Windows/Linux | 阶段性下载器 | 体积小、反分析、动态解密 C2 |
| **.NET 后门系列** | C#/.NET | Windows | 内网持久化/横向辅助 | 利用 .NET 运行时特性免杀、内存执行 |
| **持久化组件** | 多语言 | Windows | 长期驻留 | 计划任务、WMI 事件订阅、镜像劫持等 |

### Go 语言武器化优势

- **交叉编译**：单一代码库生成 Windows/Linux/macOS 多平台载荷
- **静态链接**：无运行时依赖，部署便捷
- **反分析**：编译后符号表剥离、控制流混淆、字符串加密
- **生态工具链**：丰富的开源库支持 C2 框架、加密通信、插件化开发

## 归因分析：UTC+3 时区证据链

360 安全大脑通过两大维度时间统计分析，定位攻击者活动时区：

### 远程 Shell 交互时间分布（UTC+0 基准）

![远程Shell按小时统计](../Images/41303cb23016a02fd614482caf222412.png)

- 活跃高峰集中在 **UTC+0 的 06:00–14:00** 区间
- 对应 **UTC+3 的 09:00–17:00** —— 标准工作时间

### 样本编译时间分布（UTC+0 基准）

![样本编译时间按小时统计](../Images/a35fddfb84d48c7d55536accae073602.png)

- 编译活动高峰同样落在 **UTC+0 的 06:00–14:00**
- 强相关性印证攻击者常驻 **UTC+3（东三时区）** 地域

> **地理覆盖**：UTC+3 包括莫斯科、伊斯坦布尔、利雅得、内罗毕、明斯克、基辅（夏令时）、德黑兰（夏令时）等主要城市所在国家/地区。

## 国际关联：APT29 复用 WellMess 工具集

### CISA/NCSC/CSE/NSA 联合公报（2020-07-16）核心披露

| 要素 | 详情 |
|------|------|
| **攻击者** | APT29（Cozy Bear / The Dukes），俄罗斯特种通讯局（SVR）关联组织 |
| **目标** | 美国、英国、加拿大的新冠病毒研究及疫苗研发机构 |
| **工具集** | **WellMess** 及 **WellMail** 恶意软件 |
| **攻击向量** | 钓鱼邮件投递、漏洞利用、供应链渗透 |
| **技术指标** | 公报附带 IOCs（C2 域名、IP、文件哈希、YARA 规则） |

### 关键启示

1. **工具共享/采买**：APT29 直接复用 WellMess 组织工具集，暗示存在武器采买、代码共享或同源开发关系
2. **战略目标一致性**：疫苗研发情报属高价值战略目标，符合国家级 APT 画像
3. **归因复杂性**：WellMess 原为独立组织（APT-C-42），其工具被 APT29 复用，溯源需区分 **工具开发者** 与 **工具使用者**

## 检测与防御指引

### 网络层面

| 防御措施 | 实施要点 |
|----------|----------|
| **流量检测** | 部署 [[360-local-security-brain]] 本地安全大脑 / [[360-zhouhe-huoan-platforms]] 宙合 NDR 平台，识别 WellMess C2 通信特征（Go 语言 TLS 指纹、心跳间隔、加密协议细节） |
| **空间测绘** | 利用 [[360-quake-extended-threat-intelligence-application]] / [[360-quake-jarm-tls-fingerprinting]] 发现暴露在公网的恶意 VPN 服务器、C2 基础设施 |
| **威胁情报订阅** | 接入 [[360-security-brain-ai-cloud-threat-intelligence]] 威胁情报云，获取 WellMess/APT29 关联 IOCs 实时推送 |
| **供应链资产监测** | 重点监控 VPN、防火墙、负载均衡等网络边界设备厂商供应链安全，建立软件供应链完整性验证机制 |

### 主机层面

| 防御措施 | 实施要点 |
|----------|----------|
| **EDR 部署** | 部署 [[360-zhouhe-huoan-platforms]] 虎安 EDR/CWPP，检测 Go/.NET 后门进程行为（异常网络连接、计划任务创建、WMI 操作、内存注入） |
| **免疫补丁** | 及时安装 VPN 客户端厂商发布的 SRC-2020-281 修复补丁，参考 [[360-local-security-brain]] 微补丁免疫机制 |
| **横向移动阻断** | 启用 SMB 签名、限制管理共享、部署蜜罐（[[honeypot-fingerprinting-quake-scanning]]）诱捕横向扫描 |
| **凭证保护** | 开启 LSASS 保护（RunAsPPL）、部署凭证卫士、定期轮换高权限账户密码 |

### 运营层面

- **实战化攻防演练**：参照 [[360-attack-defense-strategy-cyber-range]]「知、立、打」战略，引入红队模拟 WellMess 战术（供应链投毒、VPN 劫持、多平台后门）
- **应急响应预案**：建立针对供应链 0day 利用的专项应急响应流程，参考 [[isc2020-emergency-response-security-operations-forum]] 甲方实战经验
- **威胁狩猎**：以 MITRE ATT&CK 为框架，开展 WellMess 战术技术（TTPs）专项狩猎，重点关注 T1195.002（供应链攻击）、T1021.004（Pass the Hash）、T1090.001（内部代理）、T1572（协议隧道）

## 关联知识页面

- [[360-security-brain-ai-cloud-threat-intelligence]] — 360 安全大脑威胁情报云架构，支撑 APT-C-42 情报生产与分发
- [[360-local-security-brain]] — 本地安全大脑/全视之眼 0day 雷达，捕获 WellMess 在野 0day 利用
- [[360-zhouhe-huoan-platforms]] — 宙合 NDR / 虎安 EDR 等 SaaS 平台，提供检测响应能力
- [[supply-chain-attack-fundamentals]] — 供应链攻击基本原理与 Peviru 案例对比
- [[darkhotel-apt-c-06-group-profile]] — Darkhotel (APT-C-06) 供应链攻击（VPN/OA/安全软件劫持）对比
- [[golden-eagle-apt-c-34]] — 黄金雕 (APT-C-34) 俄语系 APT 归因方法论参考
- [[apt-c-08-mobile-attack-analysis]] — APT-C-08 蔓灵花移动端攻击画像对比
- [[zerocleare-wiper-malware-apt34]] — APT34 (OilRig) 破坏性恶意软件技术特征对比
- [[apt33-elfin-iranian-apt-ics-targeting]] — APT33 针对工控供应链的密码喷洒战术对比
- [[gallium-apt-telecom-targeting]] — GALLIUM 针对电信行业的 JBoss 漏洞利用对比
- [[hwp-vulnerability-exploitation-north-korea]] — 朝鲜 APT 利用本土办公软件漏洞定向钓鱼对比
- [[north-korea-apt-operations-south-korea]] — Lazarus Group 攻击印度核电站/航天机构案例对比
- [[microsoft-dcu-apt-domain-seizure]] — 微软 DCU 法律手段反制 APT 基础设施策略参考
- [[critical-infrastructure-cyber-attack-trends]] — 关键基础设施攻击趋势全景，WellMess 属供应链渗透典型
- [[360-attack-defense-strategy-cyber-range]] — 360「知、立、打」实战化攻防演练体系
- [[360-real-combat-exercise-case-study]] — 360 实网攻防演习案例，含 0day 发现与蜜罐诱捕实战
- [[isc-2020-threat-intelligence-forum]] — ISC 2020 威胁情报论坛，毒针行动/双星漏洞等 APT 溯源实践
- [[isc2020-emergency-response-security-operations-forum]] — ISC 2020 应急响应与安全运营论坛，甲方实战经验
- [[isc2021-360soc-security-operations]] — ISC 2021 360SOC 安全运营保障实战
- [[cobalt-strike-team-server-quake-scanning]] — Cobalt Strike Team Server 指纹识别与溯源技术
- [[360-quake-jarm-tls-fingerprinting]] — JARM TLS 指纹识别 C2 基础设施
- [[360-quake-extended-threat-intelligence-application]] — Quake 攻击面管理三空间映射框架
- [[honeypot-fingerprinting-quake-scanning]] — 蜜罐指纹识别与 Quake 测绘联动

## 智库时评摘录

> **平地一声惊雷起，揭开万倾网络攻防风云战。** 此次全新 APT 组织的披露，无疑为网络安全的世界再蒙一层冰霜。尤其是在网络战早已成为大国博弈重要手段之下，WellMess 组织以其高隐秘性、广目标性、强杀伤性的供应链攻击，令全球的网络系统犹如不定时炸弹一样，随时会在临界点中"爆发"。
>
> **针对如此强劲的 APT 高阶威胁攻击，请相关单位提高警惕，保护好关键网络基础设施的安全，同时对客户端做好安全漏洞补丁的更新，并定期进行病毒查杀。危机时刻，我们更希望业界如 360 安全大脑及其 360 威胁情报云、APT 全景雷达等诸多安全产品，能持续性支持对该组织的攻击检测。**

## 版本历史

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| 1.0 | 2020-07-17 | 初始版本，基于 360 安全大脑首披露文章及 CISA/NCSC 联合公报整理 |
| 1.1 | 2024-XX-XX | 补充 MITRE ATT&CK 战术映射、武器库技术细节、防御指引矩阵、关联知识页面交叉引用 |

---
*本页面由数字知识库策展人基于 360 安全大脑微信公众号原文（2020-07-17）及 CISA/NCSC/CSE/NSA 联合公报（2020-07-16）沉淀生成，旨在构建可交叉引用、结构化的 APT 威胁情报知识资产。*

## 来源

- [360数字安全-202001-202009_091](../sources/360数字安全-202001-202009_091.md)
