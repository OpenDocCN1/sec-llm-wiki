---
title: Transparent Tribe APT组织画像：针对印度政府军方的长期网络谍报活动溯源分析
description: 基于360安全大脑与诺亚实验室溯源分析，系统梳理巴基斯坦APT组织Transparent Tribe（ProjectM/C-Major）针对印度政府、军方及空军的长期网络谍报活动画像、攻击手法演进、ATT&CK战术技术映射及防御建议。
category: ai-security
tags:
- APT
- Transparent Tribe
- ProjectM
- C-Major
- 巴基斯坦
- 印度
- 网络谍报
- 360安全大脑
- 诺亚实验室
- ATT&CK
- 威胁情报
- 溯源分析
date: 2020-04-12
updated: '2026-11-25'
---

## 概述

**Transparent Tribe**（又称 **ProjectM**、**C-Major**）是一个长期活跃的巴基斯坦国家级APT组织，主要攻击目标聚焦**印度政府、军方、军事研究机构及空军**。该组织最早于2016年3月被Proofpoint披露，溯源分析显示其活动可追溯至2012年。

2019年印巴克什米尔冲突升级后，网络战场成为地缘政治冲突的延伸。360安全大脑监测发现该组织**启用新资产与新手段**针对印度空军发起新一轮APT活动，360诺亚实验室完成全流程溯源分析并绘制ATT&CK攻击矩阵。

> 关联背景：[[2019-apt-annual-review]] 中记录了2019年度APT攻击七大趋势，印巴网络对抗为典型地缘政治驱动型网络冲突案例。

## 攻击活动时间线

| 时间节点 | 事件描述 |
|----------|----------|
| 2012年 | 组织早期活动痕迹（溯源判定） |
| 2016年3月 | Proofpoint首次公开披露Transparent Tribe活动 |
| 2019年2月 | 印方空军飞越控制线被巴方击落，印巴军事冲突升级 |
| 2019-2020年 | 360安全大脑监测到针对印度空军的新资产APT活动 |
| 2020年4月 | 360诺亚实验室发布溯源分析报告与风险提示 |

## 攻击流程复现

360诺亚实验室通过360安全大脑监测捕获的样本，还原了完整攻击链：

```mermaid
graph LR
    A[伪造印度军方DSOP基金表格文档] --> B[定向投递钓鱼邮件]
    B --> C[受害者开启文档触发漏洞/宏]
    C --> D[释放恶意载荷]
    D --> E[建立C2通信通道]
    E --> F[横向移动与数据窃取]
    F --> G[持久化驻留]
```

**核心TTPs（战术、技术、过程）：**
- **初始访问**：鱼叉式钓鱼，伪造印度军方DSOP（国防储蓄公积金）相关表格文档诱饵
- **执行**：利用文档漏洞或宏代码执行恶意载荷
- **命令与控制**：新启用的C2基础设施（新域名、新IP段）
- **持久化**：注册表Run键、计划任务等多种持久化机制
- **凭证获取**：内存凭证转储、浏览器凭证窃取
- **发现与横向移动**：网络拓扑扫描、SMB/远程服务利用
- **数据收集与渗出**：压缩打包敏感文档、加密外传

## ATT&CK 矩阵映射

根据样本细节分析，绘制的ATT&CK矩阵覆盖以下核心技术（节选）：

| 战术 | 技术编号 | 技术名称 | 观测行为 |
|------|----------|----------|----------|
| Initial Access | T1566.001 | Spearphishing Attachment | 伪造DSOP表格文档投递 |
| Execution | T1204.002 | Malicious File | 诱导用户开启恶意文档 |
| Execution | T1059.005 | Visual Basic | 宏/VBA代码执行 |
| Persistence | T1547.001 | Registry Run Keys | 注册表启动项持久化 |
| Persistence | T1053.005 | Scheduled Task | 计划任务持久化 |
| Privilege Escalation | T1068 | Exploitation for Privilege Escalation | 本地提权漏洞利用 |
| Defense Evasion | T1027 | Obfuscated/Stored Files | 载荷加密混淆 |
| Defense Evasion | T1140 | Deobfuscate/Decode Files | 运行时解码释放 |
| Credential Access | T1003 | OS Credential Dumping | LSASS内存凭证转储 |
| Discovery | T1018 | Remote System Discovery | 网络邻居/域枚举 |
| Lateral Movement | T1021.002 | SMB/Windows Admin Shares | SMB横向移动 |
| Collection | T1005 | Data from Local System | 文档/图纸/配置文件收集 |
| Command and Control | T1071.001 | Web Protocols | HTTP/HTTPS C2通信 |
| Exfiltration | T1041 | Exfiltration Over C2 Channel | 加密数据经C2外传 |

> 完整ATT&CK矩阵见图谱，建议结合 [[isc-2020-threat-intelligence-forum]] 中威胁情报标签化与IOC评估机制进行防御部署。

## 组织画像与归因分析

### 别名体系
- **Transparent Tribe**（主流安全厂商命名）
- **ProjectM**（早期代号，源于恶意代码内部字符串）
- **C-Major**（另一代号，关联特定恶意软件家族）
- **APT-C-35**（部分威胁情报平台编号，待交叉验证）

### 归属特征
| 维度 | 判定依据 |
|------|----------|
| **国家/地区** | 巴基斯坦 |
| **支持性质** | 国家级支持/容忍 |
| **主要目标** | 印度政府、军方、空军、国防研究机构 |
| **活跃周期** | 2012年至今（持续超8年） |
| **攻击动机** | 地缘政治情报窃取、军事部署侦察、核/导弹技术情报 |
| **关联冲突** | 印巴克什米尔争端、2019年空战后网络对抗升级 |

### 技术演进特征
1. **诱饵文档本地化程度高**：精准伪造印度军方内部表格（DSOP基金、人事档案、作战令牌），掌握内部文档格式与业务流程
2. **载荷免杀对抗升级**：采用多层加密、反调试、反沙箱、内存加载等技术绕过EDR
3. **基础设施轮换频繁**：近期活动启用全新域名注册商、托管服务商、IP段，与历史资产关联度低
4. **武器库模块化**：下载器、远控、凭证窃取、横向移动模块解耦，支持按需投递
5. **移动端扩展**：早期活动发现针对Android的恶意APK（伪装军事通讯应用），形成跨平台攻击能力

> 对比参考：[[sidewinder-apt-android-exploitation-cve-2019-2215]] 同为南亚地缘政治背景下的APT组织，SideWinder利用CVE-2019-2215针对Android提权，显示区域APT对移动端攻击的共同重视。

## 360安全大脑检测与溯源能力

### 核心支撑体系
- **多维度大数据感知**：2PB+安全大数据、100亿+样本、22万亿+日志、80亿+恶意域名 [[360-security-brain-bigdata-cloud]]
- **威胁情报战略库**：APT组织画像、攻击战役关联、武器库指纹、基础设施关联图谱 [[360-security-brain-ai-cloud-threat-intelligence]]
- **对抗知识库**：ATT&CK映射、检测规则、免疫补丁、溯源剧本 [[360-security-brain-expert-cloud]]
- **专家云协同**：诺亚实验室、烽火实验室、Vulcan团队、Alpha Lab等顶尖研究力量 [[360-real-combat-exercise-case-study]]

### 溯源分析流程
1. **样本捕获**：网络空间测绘、蜜罐诱捕、端点传感器、邮件网关多源采集
2. **静态分析**：文件结构、字符串、加密算法、编译时间戳、PDB路径、代码相似性比对
3. **动态行为**：沙箱运行、API调用序列、网络连接、文件系统变更、注册表操作
4. **关联研判**：IOC关联（域名、IP、证书、Whois、SSL指纹）、TTPs画像匹配、时间窗口关联、受害者画像重合度
5. **归因定级**：依据钻石模型、置信度评分体系输出归因结论 [[threat-intelligence-capabilities-application]]

## 防护建议与最佳实践

### 终端防护与系统加固
- 部署新一代终端安全产品（EDR/XDR），启用内存保护、进程行为分析、漏洞利用拦截模块
- **及时修补高风险漏洞**：Office/CVE-2017-11882、Equation Editor、Win32k等文档类漏洞为首选利用目标
- 禁用非必要宏、OLE嵌入、DDE、ActiveX等高风险文档功能
- 强制启用受保护视图、文件校验、应用程序防护（AppLocker/WDAC）

> 参考：[[360-security-guard-lateral-movement-protection]] 横向渗透防护六大机制；[[360-local-security-brain]] 本地安全大脑三阶段攻击捕获能力。

### 网络边界与流量检测
- 部署NDR（网络流量分析），识别C2信标、异常DNS隧道、加密流量异常特征
- 引入威胁情报订阅，实时封锁已知APT基础设施IOC（域名、IP、证书指纹）
- 实施SSL/TLS解密检测，发现隐藏在加密通道中的恶意通信

> 参考：[[360-zhouhe-huoan-platforms]] 宙合NDR平台签名+AI双引擎威胁鉴定；[[isc2020-cyberspace-mapping-forum]] 网络空间测绘资产暴露面管理。

### 高级威胁狩猎与渗透测试
- 定期开展**红蓝对抗实战演练**，模拟Transparent Tribe TTPs验证防御有效性
- 建立**威胁狩猎**常态化机制：基于ATT&CK矩阵编写检测规则，回溯历史日志发现潜在入侵痕迹
- 利用**网络靶场平台**开展实战化训练，覆盖教学、训练、对抗、测评、竞赛、武器测试、蜜罐七大业务模式 [[360-attack-defense-strategy-cyber-range]] [[diaoyucheng-cup-2020-cybersecurity-competition]]

### 安全运营体系建设
- 构建**SOC威胁运营闭环**：资产梳理→基线核查→威胁感知→告警研判→应急响应→复盘固化 [[isc2020-emergency-response-security-operations-forum]] [[isc2021-360soc-security-operations]]
- 接入**高质量威胁情报源**，建立APT组织画像库、武器库指纹库、基础设施关联图谱 [[360-security-brain-ai-cloud-threat-intelligence]]
- 开展**针对性安全意识培训**：针对重点岗位（军工、科研、政府）定制鱼叉式钓鱼演练与防范指引 [[covid19-enterprise-security-awareness-education]]

## 相关知识库交叉引用

### 同类APT组织画像
- [[apt-c-06-darkhotel-group-profile]] / [[darkhotel-apt-c-06-group-profile]] - Darkhotel（韩语系，供应链/水坑攻击）
- [[apt-c-08-mobile-attack-analysis]] - 蔓灵花（移动端定向攻击）
- [[apt-c-39-cia-vault7-attribution]] - CIA Vault 7武器库归因
- [[apt-c-42-wellmess-magic-mouse]] - WellMess/魔鼠（供应链+VPN 0day）
- [[apt33-elfin-iranian-apt-ics-targeting]] - APT33/Elfin（伊朗，工控供应链）
- [[gallium-apt-telecom-targeting]] - GALLIUM（电信行业，JBoss+Mimikatz）
- [[gamaredon-apt-ukraine-targeting]] - Gamaredon（俄乌冲突，文档模板注入）
- [[golden-eagle-apt-c-34]] - 黄金雕/APT-C-34（中亚俄语系，物理攻击+无线电监听）
- [[lotus-blossom-apt-group]] - 海莲花/OceanLotus/APT32（越南，政府/海事/科研）
- [[north-korea-apt-operations-south-korea]] - Lazarus Group（朝鲜，核设施/金融/供应链）
- [[sidewinder-apt-android-exploitation-cve-2019-2215]] - SideWinder（南亚，Android提权+Google Play投放）
- [[syrian-electronic-army-golden-rat-papapanda-apt]] - SEA/黄金鼠/拍拍熊（叙利亚内战，移动端RAT+水坑）
- [[zerocleare-wiper-malware-apt34]] - ZeroCleare/APT34/OilRig（伊朗，数据清除+中东能源）

### 360安全大脑核心能力体系
- [[360-security-brain-bigdata-cloud]] - 大数据云架构（四朵云+神经元系统）
- [[360-security-brain-ai-cloud-threat-intelligence]] - AI云与威胁情报云
- [[360-security-brain-expert-cloud]] - 专家云与知识库驱动
- [[360-local-security-brain]] - 本地安全大脑（全视之眼、冰刃沙箱、SOC工作平台）
- [[360-attack-deception-defense-service]] - 攻击欺骗防御（蜜罐/蜜标/精准溯源）
- [[360-quake-jarm-tls-fingerprinting]] / [[360-quake-naming-seismic-exploration-analogy]] - Quake网络空间测绘

### 实战演练与人才培养
- [[360-attack-defense-strategy-cyber-range]] - 知立打战略与实网攻防靶场
- [[360-cybersecurity-competition-platform]] - 3CTF/钓鱼城杯竞赛平台
- [[360-network-security-university-talent-cultivation]] - 网络安全人才能力发展白皮书
- [[isc-2020-cyber-range-forum]] - ISC 2020靶场论坛攻方视角实战体系

### 威胁情报与溯源方法论
- [[threat-intelligence-capabilities-application]] - 微步在线威胁情报早期实践（钻石模型）
- [[isc-2020-threat-intelligence-forum]] - ISC 2020威胁情报论坛（标签化、IOC评估、主动防御）
- [[apt-detection-deployment-strategy]] - APT检测部署选型指南

## 结语

Transparent Tribe作为巴基斯坦网络战核心力量，其长期、持续、高度定向的攻击活动印证了**“网络战与实战融合”**的趋势：地缘政治冲突直接驱动网络谍报行动升级，攻击手法随防御技术演进而持续迭代。

防御侧需从“单点防护”转向**“体系化对抗”**：以安全大脑为核心，融合威胁情报、资产测绘、攻击欺骗、实战靶场、专家云协同，构建**“感知-研判-响应-固化”**闭环能力。唯有常态化实战演练、持续化威胁狩猎、体系化人才培养，方能在国家级APT组织的长期博弈中守住关键基础设施与核心数据资产安全底线。

> “只要存在政治目的和经济利益，APT组织的攻击就不会停止，我们需要提高安全意识和防御手段应对可能面临的种种网络威胁。” —— 360安全大脑风险提示原文结语

## 来源

- [360数字安全-202001-202009_415](../sources/360数字安全-202001-202009_415.md)
