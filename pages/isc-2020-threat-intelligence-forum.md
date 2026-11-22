---
title: ISC 2020 威胁情报驱动安全能力建设论坛
description: ISC 2020 技术日威胁情报驱动的安全能力建设论坛全纪录：360 高级威胁研究院副院长宋申雷分享威胁情报金字塔模型、APT 狩猎实战案例（噩梦公式二代、毒针行动、双星漏洞）及
  IOC 到 TTPs 的映射方法论；同期漏洞管理与研究论坛、靶场与实网攻防对抗论坛核心观点汇总。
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
- 噩梦公式二代
- 毒针行动
- 双星漏洞
- 漏洞管理
- 实网攻防
- 靶场建设
date: 2020-08-13
updated: '2026-11-22'
---
# ISC 2020 威胁情报驱动安全能力建设论坛

## 概述

第八届互联网安全大会（ISC 2020）于 2020 年 8 月 13 日至 16 日举办技术日，设置网络空间测绘、漏洞管理与研究、移动安全、电子取证与司法实践、XDR 分析检测、安全开发与测试、**威胁情报驱动的安全能力建设**、全分析技术、ATT&CK 安全能力衡量、**靶场与实网攻防对抗**等 11 场分论坛。本页面聚焦“威胁情报驱动的安全能力建设论坛”核心内容，并关联同期漏洞研究与实网攻防两大专题，构建威胁情报、漏洞武器化、实战攻防的三位一体知识视图。

> 关联大会总览：[[isc-2020-conference-overview]]；威胁情报云架构：[[360-security-brain-ai-cloud-threat-intelligence]]；应急响应与安全运营论坛：[[isc2020-emergency-response-security-operations-forum]]。

---

## 威胁情报驱动的安全能力建设论坛

### 核心观点：威胁情报是狩猎 APT 攻击的关键武器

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

## 漏洞管理与研究论坛：虚拟机逃逸实战复盘

### 核心议题：云时代的战略武器——虚拟机逃逸

**360 Vulcan Team 漏洞挖掘与利用高级专家肖伟**分享 QEMU-KVM 与 ESXi 两大虚拟机逃逸 0day 实例。

> 关联团队：[[360-vulcan-team-vulnerability-research]]；关联漏洞：[[cve-2019-5544-vmware-openslp-rce]]。

#### 案例一：QEMU-KVM 越界读写漏洞
- **背景**：QEMU 开源虚拟化软件，代码模拟网卡、显卡、声卡等硬件设备
- **攻击面**：虚拟设备模拟代码中的内存管理缺陷
- **影响**：突破 Guest 限制，实现 Host 代码执行

#### 案例二：VMware ESXi OpenSLP 堆溢出 (CVE-2019-5544)
- **组件**：ESXi hypervisor 默认运行的 `slpd` 服务（Open SLP 协议实现，427 端口）
- **利用链**：堆喷射 → 堆风水 → 任意地址写 → 栈地址泄露 → RIP 控制
- **场景**：虚拟机内部可直接访问宿主机 slpd 服务，无需认证

> 技术细节见：[[cve-2019-5544-vmware-openslp-rce]]。

### 漏洞作为战略资源的定位

- 漏洞数量持续增长、类型多样化，高危 0day 已成为具备威慑力的网络武器
- 万物互联时代未知漏洞利用概率上升，后果颠覆性认知
- **持续漏洞研究 = 根源铲除不安全因素**；挖掘与防御能力是安全技术水平最真实评价
- 360 Vulcan Team 多次屠榜微软 MSRC 年度/季度榜单，获多个漏洞大满贯奖励

---

## 靶场与实网攻防对抗论坛：攻方视角的实战方法论

### 核心观点：实战是检验安全能力的唯一标准

**360 政企安全集团诺亚实验室总经理洪宇**主题演讲《攻方视角下的实网攻防-未知攻焉知防》。

#### 实网攻防 vs 渗透测试 vs 风险评估

| 维度 | 渗透测试 | 风险评估 | **实网攻防** |
|------|---------|---------|-------------|
| **目标** | 发现指定应用系统漏洞 | 业务系统安全风险评估 | **不限制攻击路径，以提权、控制业务、获取数据为最终目的** |
| **人员** | 渗透工程师独立完成 | 监管测评机构按规则检查 | **团队合作，各有所长** |
| **方式** | 提前开好 VPN 内部权限 | 按合规清单核查 | **无内部权限，不限手段** |
| **侧重** | 目标系统是否安全 | 业务系统合规性 | **防守单位整体防护能力、应急响应能力** |
| **思维** | 正向合规驱动 | 正向清单驱动 | **逆向思维，验证结果导向** |

> 关联战略：[[360-attack-defense-strategy-cyber-range]]、[[360-real-combat-exercise-case-study]]。

### 攻击本质与完整攻击链（钻石模型 + Kill Chain）

```mermaid
graph LR
    A[攻击者] --> D[钻石模型]
    B[受害者] --> D
    C[能力] --> D
    E[基础设施] --> D
    
    D --> F[攻击链7阶段]
    F --> F1[侦查]
    F --> F2[武器构建]
    F --> F3[载荷投递]
    F --> F4[漏洞利用]
    F --> F5[驻留]
    F --> F6[命令控制]
    F --> F7[采取行动]
```

### 攻防对应实战思路

| 攻击阶段 | 攻击方动作 | 防守方对应措施 |
|---------|-----------|---------------|
| 侦查/信息收集 | 靶标分析、资产枚举 | **关键信息保护**、资产测绘去敏感化 [[isc-2020-cyberspace-mapping-forum]] |
| 武器构建/载荷投递 | 0day/1day 武器化、钓鱼投递 | **邮件/网关沙箱**、威胁情报封锁 IOC |
| 漏洞利用/关键突破 | 边界突破、提权 | **渗透测试、漏洞扫描、补丁管理**、攻击面管理 [[quake-extended-threat-intelligence-application]] |
| 横向移动/驻留 | 凭证窃取、横向渗透、持久化 | **密码管理、权限最小化、网络微隔离、EDR/NTA** [[360-zhouhe-huoan-platforms]] |
| 命控/行动 | 数据窃取、破坏 | **数据防泄露、蜜罐诱捕、威胁狩猎、应急响应** [[isc2020-emergency-response-security-operations-forum]] |

### 攻方视角实网攻防三阶段方法论

1. **事前·有效防御**  
   建立安全可控渗透通道，通过渗透测试发现问题，构建“红队常态化”能力
2. **事中·快速响应**  
   建立交火前沿阵地（SOC/XDR/NDR），降低损失同时充分了解对手，积累知识经验
3. **事后·备份恢复**  
   总结发现问题、复盘应急流程，含行为捕获、攻击链回溯、威胁情报入库

> **蜜罐策略**：部署高交互蜜罐赢得溯源时间，配合威胁情报平台自动化关联分析 [[honeypot-fingerprinting-quake-scanning]]。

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

---

## 附：ISC 2020 技术日 11 大分论坛全景

| 论坛 | 核心看点 | 关联页面 |
|------|---------|---------|
| 网络空间测绘论坛 | ZoomEye/FOFA/数字观星/360 Quake 四大厂商技术分享 | [[isc-2020-cyberspace-mapping-forum]] |
| **威胁情报驱动的安全能力建设论坛** | **威胁情报金字塔、APT 狩猎案例、IOC→TTPs 映射** | **本页面** |
| 漏洞管理与研究论坛 | QEMU-KVM/ESXi 虚拟机逃逸 0day、Vulcan Team 实力 | [[360-vulcan-team-vulnerability-research]] |
| 靶场与实网攻防对抗论坛 | 攻方视角方法论、实网攻防三阶段、钻石模型落地 | [[360-attack-defense-strategy-cyber-range]] |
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

1. **威胁情报金字塔**将零散 IOC 提升至 TTPs 认知层，支撑 APT 狩猎与智能化推理
2. **漏洞研究**聚焦虚拟化/云原生等高价值攻击面，产出 0day 级攻防武器库
3. **实网攻防**以攻方视角重构防御体系，通过“事前渗透、事中交火、事后复盘”实现持续进化

> 大会主题“数字孪生时代下的新安全”指出：虚实融合背景下，安全能力已成社会安定与经济运行的关键基础性能力。唯有威胁情报、漏洞研究、实战攻防三大引擎协同，才能构建可持续的数字免疫系统。

---

## 更新记录

| 日期 | 版本 | 说明 |
|------|------|------|
| 2025-01-15 | 1.0 | 初始创建：结构化沉淀 ISC 2020 威胁情报论坛核心内容，关联漏洞研究与实网攻防专题，建立交叉引用索引 |

## 来源

- [360数字安全-202001-202009_048](../sources/360数字安全-202001-202009_048.md)
