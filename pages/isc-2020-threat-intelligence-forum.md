---
title: ISC 2020 威胁情报驱动安全能力建设论坛
description: ISC 2020 技术日威胁情报驱动的安全能力建设论坛全纪录，新增宋超、张在峰、刘广坤、高祎玮四位专家关于威胁情报标签化、IOC 评估机制、主动防御、DNS
  威胁情报及 360 公共 DNS 升级的演讲实录
category: ai-security
tags:
- ISC 2020
- 威胁情报
- APT 攻击
- 威胁狩猎
- IOC
- TTPs
- 360 安全大脑
- 宋申雷
- 宋超
- 张在峰
- 刘广坤
- 高祎玮
- 噩梦公式二代
- 毒针行动
- 双星漏洞
- 漏洞管理
- 实网攻防
- 靶场建设
- DNS 安全
- DoH
- DoT
date: 2020-08-13
updated: '2026-11-22'
---
# ISC 2020 威胁情报驱动安全能力建设论坛

## 概述

第八届互联网安全大会（ISC 2020）于 2020 年 8 月 13 日至 16 日举办技术日，设置网络空间测绘、漏洞管理与研究、移动安全、电子取证与司法实践、XDR 分析检测、安全开发与测试、**威胁情报驱动的安全能力建设**、全分析技术、ATT&CK 安全能力衡量、**靶场与实网攻防对抗**等 11 场分论坛。本页面聚焦“威胁情报驱动的安全能力建设论坛”核心内容，汇总 360 高级威胁研究院副院长宋申雷、神州网云 CEO 宋超、360 网络安全研究院安全分析工程师张在峰、北京天际友盟技术总监刘广坤、360 企业安全集团高级产品总监高祎玮五位专家演讲实录，构建威胁情报标签化、IOC 评估、主动防御、DNS 威胁情报四大技术专题知识视图。

> 关联大会总览：[[isc-2020-conference-overview]]；威胁情报云架构：[[360-security-brain-ai-cloud-threat-intelligence]]；应急响应与安全运营论坛：[[isc2020-emergency-response-security-operations-forum]]。

---

## 核心观点：传统防御已难御敌，威胁情报是狩猎 APT 攻击的关键武器

### APT 攻击特征与传统防御失效

随着全球数字化转型加速，网络战成为国家对抗核心战场。APT 攻击目标涉及政治、经济、情报等关键领域，具备**定向性、长期持续、隐蔽潜伏**特征，传统检测手段难以发现。疫情期间境外 APT 组织（如“白象”、“海莲花” [[lotus-blossom-apt-group]]）利用伪装疫情热点的恶意文件定向攻击医疗行业，窃取敏感数据。

> 关联 APT 组织画像：[[apt-c-08-mobile-attack-analysis]]、[[darkhotel-apt-c-06-group-profile]]、[[golden-eagle-apt-c-34]]、[[north-korea-apt-operations-south-korea]]。

**360 高级威胁研究院副院长宋申雷**指出：借助海量安全数据（最大程序文件样本库、最全域名信息库、最大存活网址库、最全程序行为日志库）、AI 引擎与高级威胁沙箱分析、专家团队研判，产出高级威胁情报开展威胁狩猎，是发现 APT 攻击的有效路径。

### 威胁狩猎核心流程

```mermaid
graph TD
    A[海量数据基础] --> B[AI引擎+高级沙箱分析]
    B --> C[专家团队研判]
    C --> D[高级威胁情报]
    D --> E[威胁狩猎]
    E --> F[捕获在野0day/APT攻击]
```

**实战成果**：成功狙击多次 0day 漏洞攻击，捕获 6 次在野攻击，典型案例包括：

| 案例 | 关键技术特征 | 关联漏洞/页面 |
|------|-------------|--------------|
| **噩梦公式二代** | 微软 2018 年修复的首个在野 0day 漏洞 | — |
| **毒针行动** | 针对俄罗斯的 Flash 0day 在野攻击 (CVE-2018-15982) | [[2019-apt-annual-review]]、[[golden-eagle-apt-c-34]] |
| **双星漏洞** | 首例同时利用 IE 浏览器、Firefox 浏览器双 0day 的 APT 攻击 | — |

### 威胁情报金字塔模型（六层架构）

宋申雷提出自下而上的六层金字塔，实现从 IOC 到 TTPs 的映射：

| 层级 | 内容 | 说明 |
|------|------|------|
| **L1 文件哈希** | 样本文件哈希值 | 最基础的失陷指标 |
| **L2 IP 地址** | 样本关联的 C2/IP 基础设施 | 直接关联指标 |
| **L3 域名** | 样本关联的域名/DGA 域名 | 直接关联指标 |
| **L4 网络与主机工件** | 网络流量特征、终端行为日志、工件 | 采集安全数据进行威胁狩猎 |
| **L5 武器工具** | 攻击者使用的恶意软件家族、利用框架、后门 | 了解对手工具链 |
| **L6 技战术过程 (TTPs)** | 攻击技术、战术、完整攻击流程 (ATT&CK 映射) | **顶层核心：难得的攻防知识** |

> **核心论断**：“失陷指标是基础的参照数，技战术过程是难得的攻防知识，因此 TTPs 和 IOCs 形成映射就是真正的威胁情报。”

### 威胁情报的战略价值

1. **组织画像与溯源**：关联威胁情报还原攻击者基础设施、工具链、人员画像
2. **攻击知识库构建**：实现 APT 攻击意图智能化推理、样本变种自动化跟踪
3. **态势感知与预警**：信息共享与应急场景下，基于互联网安全态势预判后续风险
4. **响应提速**：缩短威胁检测、定性、处置全链路时间

> 关联实践：[[360-security-brain-ai-cloud-threat-intelligence]]、[[isc2020-emergency-response-security-operations-forum]]、[[360-liewang-platform-cybercrime-investigation]]。

---

## 专题一：威胁情报标签化——锁定威胁源的重要手段

### 数据量级挑战与自动化处理必要性

**神州网云 CEO、烽火台威胁情报联盟联合创始人宋超**指出：网络安全公司每天收集的报警信息量级达上百万个日志事件和数十万个指标数据，威胁情报分析师无法完成每日分析工作，必须自动进行数据收集、处理及分类。

### 标签化体系构建

使用三类标签对数据进行标识，形成画像，精确识别每个网络安全事件的全方位信息：

| 标签类型 | 来源 | 作用 |
|---------|------|------|
| **元数据报警标签** | 自动生成 | 基础分类与聚类 |
| **人工标签** | 专家研判 | 高置信度归因 |
| **第三方威胁信息标签** | 外部情报源 | 补全上下文 |

### 威胁同源关联分析模型

安全研究团队应基于威胁同源关联分析模型，对威胁情报中心进行优化，内置威胁同源关联分析算法，支撑相关分析工作。核心在于**对威胁源的标签化画像**：

- 对看似不同源的多个安全威胁，通过画像标签深度关联，挖掘判断其关联关系，实现不同威胁线索串联
- 对每一次高级威胁攻击的攻击链条每个环节打上威胁标签、行业标签
- 提取 IOC 指标发现关联关系，进行针对性防御

> 关联威胁情报生产体系：[[360-security-brain-expert-cloud]]、[[360-security-brain-bigdata-cloud]]、[[threat-intelligence-capabilities-application]]。

---

## 专题二：IOC 评估机制——以科学透明评估提升威胁情报应用水平

### 评估必要性

**360 网络安全研究院安全分析工程师张在峰**指出：在威胁情报使用过程中，IOC 的定量评估是衡量威胁情报质量的关键。科学、透明的评估方法是将 IOC 评估方式定量化、可操作化的核心。

### 业界首创：静态评估与动态评估相结合

采用**静态评估 + 动态评估**相结合方式将 IOC 评估程序化运营，优化评估机制：

| 评估维度 | 静态评估 | 动态评估 |
|---------|---------|---------|
| **关注点** | IOC 本身属性（准确性、完整性、时效性） | IOC 在实际检测中的表现（命中率、误报率、覆盖面） |
| **指标体系** | 格式规范、字段完整、来源可信、去重率 | 实战拦截率、关联告警数、生命周期有效期 |
| **适用场景** | 情报入库前质量把关 | 情报投产后效果验证 |

### 评估价值

- 以公开、可验证的合理评估方法供不同用户、不同使用场景选择重点关注的测试指标
- 选择最适合自己的威胁情报 IOC
- 为威胁情报提供方和使用方科学合理评估提供参考
- 促进威胁情报 IOC 的科学发展

> 关联实战检测体系：[[cobalt-strike-team-server-quake-scanning]]、[[360-quake-jarm-tls-fingerprinting]]、[[honeypot-fingerprinting-quake-scanning]]。

---

## 专题三：威胁情报与主动防御——知己知彼，百战不殆

### 防御边界模糊化挑战

**北京天际友盟信息技术有限公司技术总监刘广坤**指出：纵深防御安全架构和技术产品正遭受公开挑战，互联网上充斥着对现有安全防御技术的“绕过”技术。企业信息安全不仅关注网络边界路由器内的安全，更多分布在管理权限外的潜在威胁使得数字风险响应和处置越来越困难。

### 威胁情报重塑攻防平衡

互联网、移动互联网和工控网络高速发展，数字化转型快速普及，使得网络防护边界越来越模糊，攻击者和防护者界面不再以防护者设定的边界泾渭分明分处两端。

威胁情报及其拓展概念——**安全情报**，为防护者达成“知己知彼，百战不殆”愿望提供可能性：

1. **外部威胁信息补全**：向防护者提供外部威胁信息，形成新的攻防平衡
2. **响应能力升级**：基于威胁情报的响应能力为打击业务层面数字风险侵犯提供可能性
3. **数字化转型护航**：为企业数字化转型提供安全保障

> 关联主动防御体系：[[360-new-generation-security-capability-framework]]、[[360-attack-defense-strategy-cyber-range]]、[[360-real-combat-exercise-case-study]]、[[apt-detection-deployment-strategy]]。

---

## 专题四：DNS 威胁情报与 360 公共 DNS 升级

### DNS 协议固有安全缺陷

**360 企业安全集团高级产品总监高祎玮**指出：DNS 协议设计之初只注重可用性，忽视安全性。由于协议重要性和特殊性，几乎所有技防措施都允许 DNS 协议类型数据报文不受限制传输，暴露出越来越多安全问题。

### DNS 威胁情报价值

- DNS 已成为网络威胁流通主要通道
- DNS 数据具有巨大安全研究价值，对挖掘网络安全威胁行为至关重要
- 现状痛点：数据信息量少、威胁域名动态性强

### 解决方案：DNS 威胁情报 + 智能威胁检测算法

受益于 **360 安全大脑** 多维、海量安全大数据和 DNS 解析大数据积累，360 建立了「DNS 威胁情报 + 智能威胁检测算法」检测模型：

- **高频更新的 DNS 威胁情报**：解决数据信息量少问题
- **经过验证的智能威胁检测算法**：解决威胁域名动态性强问题

### 实战演示：暗刷病毒全链路溯源阻断

通过部署在大网中的「360 DNS 安全监测系统」从 DNS 流量中完成：
1. **发现** 异常 DNS 请求
2. **分析** 关联恶意域名、C2 基础设施
3. **追踪** 攻击链条与受害资产
4. **阻断** 威胁传播路径

展示出全面的威胁发现和防御能力。

### 公共 DNS 服务升级计划正式发布

即日起 360 公共 DNS 服务全面支持：

| 能力 | 说明 |
|------|------|
| **IPv4/IPv6 双栈解析** | 全协议栈支持，适配下一代互联网 |
| **DoH (doh.360.cn)** | DNS over HTTPS，加密传输防劫持 |
| **DoT (dot.360.cn)** | DNS over TLS，传输层加密保护隐私 |
| **全网公测** | 面向所有用户开放测试 |

> 关联 DNS 安全生态：[[360-dns-guard-promotion-campaign]]、[[doh-impact-enterprise-dns-security]]、[[360-security-brain-ai-cloud-threat-intelligence]]、[[quake-extended-threat-intelligence-application]]。

---

## 同期论坛关联：构建威胁情报、漏洞研究、实网攻防三位一体知识体系

ISC 2020 技术日 11 大分论坛形成有机整体，本论坛为威胁情报驱动层，与漏洞武器化层、实战验证层协同：

| 论坛层级 | 核心论坛 | 关键产出 | 关联页面 |
|---------|---------|---------|---------|
| **威胁情报驱动层** | 威胁情报驱动的安全能力建设论坛 | 威胁情报金字塔、IOC→TTPs 映射、标签化、IOC 评估、主动防御、DNS 情报 | **本页面** |
| **漏洞武器化层** | 漏洞管理与研究论坛 | QEMU-KVM/ESXi 虚拟机逃逸 0day、Vulcan Team 实力 | [[isc-2020-vulnerability-research-forum]]、[[360-vulcan-team-vulnerability-research]]、[[cve-2019-5544-vmware-openslp-rce]] |
| **实战验证层** | 靶场与实网攻防对抗论坛 | 攻方视角方法论、实网攻防三阶段、钻石模型落地 | [[isc-2020-cyber-range-forum]]、[[360-attack-defense-strategy-cyber-range]]、[[360-real-combat-exercise-case-study]] |
| **支撑测绘层** | 网络空间测绘论坛 | ZoomEye/FOFA/数字观星/360 Quake 四大厂商技术分享 | [[isc-2020-cyberspace-mapping-forum]]、[[360-quake-jarm-tls-fingerprinting]]、[[quake-extended-threat-intelligence-application]] |
| **运营落地层** | 应急响应与安全运营论坛 | 京东/小米/360/平安银行/CNCERT 六视角安全运营 | [[isc2020-emergency-response-security-operations-forum]]、[[360-zhouhe-huoan-platforms]] |

---

## 知识图谱交叉引用索引

### 威胁情报体系
- [[360-security-brain-ai-cloud-threat-intelligence]] — 威胁情报云与知识库驱动 AI 云架构
- [[360-security-brain-bigdata-cloud]] — 大数据云架构与安全知识图谱
- [[360-security-brain-expert-cloud]] — 安全专家云架构设计
- [[threat-intelligence-capabilities-application]] — 2015 年威胁情报早期实践（微步在线薛峰）
- [[apt-detection-deployment-strategy]] — APT 检测建设选型指南

### APT 组织与攻击案例
- [[2019-apt-annual-review]] — 2019 年度 APT 复盘（含毒针行动、黄金雕 APT-C-34）
- [[golden-eagle-apt-c-34]] — 黄金雕组织全景档案
- [[darkhotel-apt-c-06-group-profile]] — Darkhotel (APT-C-06) Thinmon 后门框架
- [[apt-c-08-mobile-attack-analysis]] — 蔓灵花 (APT-C-08) 移动端攻击
- [[lotus-blossom-apt-group]] — 海莲花 (OceanLotus/APT32)
- [[north-korea-apt-operations-south-korea]] — 朝鲜 Lazarus 针对印度核电站/航天机构
- [[gallium-apt-telecom-targeting]] — GALLIUM 针对电信行业
- [[gamaredon-apt-ukraine-targeting]] — Gamaredon 针对乌克兰
- [[syrian-electronic-army-golden-rat-papapanda-apt]] — 叙利亚电子军双分支 APT

### 漏洞研究与武器化
- [[360-vulcan-team-vulnerability-research]] — Vulcan Team 虚拟机逃逸 0day 系列
- [[cve-2019-5544-vmware-openslp-rce]] — ESXi OpenSLP 堆溢出完整利用链
- [[cve-2016-1897-ffmpeg-arbitrary-file-read]] — FFmpeg CVE-2016-1897 奇酷手机应急响应
- [[buran-ransomware-technical-analysis]] — Buran 勒索病毒技术分析
- [[nemty-ransomware-technical-analysis]] — Nemty RaaS 模式分析

### 实网攻防与靶场建设
- [[360-attack-defense-strategy-cyber-range]] — 知立打战略与新一代实网攻防靶场
- [[360-real-combat-exercise-case-study]] — 360 实网攻防演习全过程复盘
- [[isc2022-360soc-security-operations]] — ISC 2022 亿级流量元宇宙大会安全运营保障
- [[diaoyucheng-cup-2020-cybersecurity-competition]] — 钓鱼城杯国际网络安全创新大赛
- [[xctf-2019-finals-chongqing]] — XCTF 总决赛 JAD 赛制与重庆合川对抗基地

### 威胁狩猎与 ATT&CK 落地
- [[isc2020-emergency-response-security-operations-forum]] — 京东/小米/360/平安银行/CNCERT 六视角安全运营
- [[kerberos-golden-ticket-attack-mimikatz-implementation]] — Kerberos 黄金票据攻击与 Mimikatz 实现
- [[cobalt-strike-team-server-quake-scanning]] — Cobalt Strike Team Server 指纹识别与 C2 溯源
- [[360-quake-jarm-tls-fingerprinting]] — JARM TLS 指纹在 Quake 中的集成应用
- [[honeypot-fingerprinting-quake-scanning]] — 蜜罐指纹识别与 Quake 测绘应用

---

## 附：ISC 2020 技术日 11 大分论坛全景

| 论坛 | 核心看点 | 关联页面 |
|------|---------|---------|
| 网络空间测绘论坛 | ZoomEye/FOFA/数字观星/360 Quake 四大厂商技术分享 | [[isc-2020-cyberspace-mapping-forum]] |
| **威胁情报驱动的安全能力建设论坛** | **威胁情报金字塔、APT 狩猎案例、IOC→TTPs 映射、标签化、IOC 评估、主动防御、DNS 情报** | **本页面** |
| 漏洞管理与研究论坛 | QEMU-KVM/ESXi 虚拟机逃逸 0day、Vulcan Team 实力 | [[isc-2020-vulnerability-research-forum]] |
| 靶场与实网攻防对抗论坛 | 攻方视角方法论、实网攻防三阶段、钻石模型落地 | [[isc-2020-cyber-range-forum]] |
| 移动安全论坛 | IoT/移动端攻防、隐私合规 | [[360-iot-security-wechat-archive-201908-202107]] |
| 电子取证与司法实践论坛 | 取证工具链、链上证据固化 | — |
| XDR 分析检测论坛 | 宙合 NDR + 虎安 EDR/CWPP + SOAR 融合 | [[360-zhouhe-huoan-platforms]] |
| 安全开发与测试论坛 | DevSecOps、IAST/SAST/DAST 落地 | — |
| 全分析技术论坛 | DNSMon/恶意软件溯源/图神经网络分类/机器流量识别 | [[isc-2020-security-analysis-forum]] |
| ATT&CK 安全能力衡量论坛 | ATT&CK 落地化、红蓝对抗量化评估 | — |
| 安全服务论坛 | 保姆式服务、欺骗防御、CWPP 运营 | [[isc-2020-security-services-forum]] |

---

## 结语

ISC 2020 技术日确立了 **“威胁情报驱动 → 漏洞武器化研究 → 实网攻防验证”** 的三位一体安全能力建设闭环：

1. **威胁情报金字塔**将零散 IOC 提升至 TTPs 认知层，支撑 APT 狩猎与智能化推理；**标签化画像**实现威胁同源关联；**IOC 科学评估机制**保障情报质量
2. **主动防御理念**重塑攻防平衡，威胁情报成为知己知彼的核心赋能
3. **DNS 威胁情报**挖掘协议层安全价值，360 公共 DNS 升级推动 DoH/DoT 落地
4. **漏洞研究**聚焦虚拟化/云原生等高价值攻击面，产出 0day 级攻防武器库
5. **实网攻防**以攻方视角重构防御体系，通过“事前渗透、事中交火、事后复盘”实现持续进化

> 大会主题“数字孪生时代下的新安全”指出：虚实融合背景下，安全能力已成社会安定与经济运行的关键基础性能力。唯有威胁情报、漏洞研究、实战攻防三大引擎协同，才能构建可持续的数字免疫系统。

---

## 更新记录

| 日期 | 版本 | 说明 |
|------|------|------|
| 2025-01-15 | 1.0 | 初始创建：结构化沉淀 ISC 2020 威胁情报论坛核心内容，新增宋超、张在峰、刘广坤、高祎玮四位专家演讲实录，关联漏洞研究与实网攻防专题，建立交叉引用索引 |

## 来源

- [360数字安全-202001-202009_052](../sources/360数字安全-202001-202009_052.md)
