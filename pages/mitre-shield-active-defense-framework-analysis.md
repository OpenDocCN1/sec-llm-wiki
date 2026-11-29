---
title: MITRE Shield主动防御框架深度解析：从RSAC 2021看攻防映射与演进模型
description: 基于360数字安全微信归档文章，深度复盘RSAC 2021大会上MITRE首席信息安全官William Hill演讲《Getting Started
  with MITRE Shield》核心内容。系统梳理MITRE Shield知识库体系架构（8大战术、34个技术、三大技术分类）、与ATT&CK攻防映射关系（156/184技术覆盖率84.7%）、五阶段演进模型（被动→准主动→主动欺骗→入侵者互动→主动防御），并结合360政企安全集团实战化主动防御能力体系建设实践，构建主动防御框架落地指导知识页。
category: agent-engineering
tags:
- MITRE Shield
- 主动防御
- ATT&CK映射
- RSAC 2021
- 网络欺骗
- 对手交战
- 五阶段演进模型
- 360安全大脑
- 数字安全能力体系
- 主动防御知识库
date: 2021-06-15
updated: '2026-11-29'
---
## 概览

MITRE Shield是MITRE公司于2019年由交战团队创建的**主动防御知识库**，旨在为防御者提供对抗网络对手的工具与指导框架。该框架基于真实攻防对抗环境提炼，描述了积极防御、网络欺骗、对手交战行动中的基本活动。在RSAC 2021大会上，MITRE首席信息安全官William Hill通过议题《Getting Started with MITRE Shield》系统阐述了其战术体系、技术矩阵、与ATT&CK的映射关系及五阶段演进路线图。

> **核心定位**：Shield不是单一产品，而是**结构化认知框架**——帮助组织理解完成主动防御所需的基础能力，辅助搭建网络安全防御基础设施。

## 知识库体系架构

### 三大技术分类

MITRE将Shield涉及的防御技术统称为主动防御技术，分为三类：

| 技术分类 | 核心定义 | 典型应用场景 |
|----------|----------|--------------|
| **通用防御技术** | 适用于所有防御计划的基础技术 | 日志采集、数据包采集、数据备份、资产管理 |
| **欺骗技术** | 主动式检测技术，通过诱捕攻击者进入欺骗系统获取高置信度攻击信息 | 蜜罐部署、诱饵账号/网络/应用/数据/数字签名、威慑与检测 |
| **对手交战技术** | 通过主动与对手互动捕获攻击手法，提升红蓝对抗强度 | 让入侵者与C2建立通讯、展开提权/横移/数据提取、获取10倍以上APT情报 |

> **关键说明**：MITRE未明确列出三大类包含的具体技术清单，而是将具体技术映射到相应战术目标中。

### 八大战术与34个技术矩阵

Shield定义了**8个战术**、**34个技术**，战术与技术呈**多对多关系**：

| 战术编码 | 战术名称 | 核心目的 | 包含技术示例 |
|----------|----------|----------|--------------|
| **Channel** | 通道控制 | 控制对手通信通道 | Admin Access、Network Monitoring、Traffic Manipulation |
| **Collect** | 信息收集 | 收集对手活动证据 | Data Collection、Sensor Deployment、Log Analysis |
| **Contain** | 遏制阻断 | 限制对手行动范围 | Isolation、Quarantine、Access Revocation |
| **Deceive** | 欺骗诱导 | 部署欺骗资产诱捕对手 | Decoy Account、Decoy Network、Decoy Application、Honeytoken |
| **Detect** | 检测识别 | 识别对手存在与行为 | Anomaly Detection、Signature Matching、Behavioral Analytics |
| **Disrupt** | 破坏干扰 | 降低对手攻击效果 | Traffic Blocking、Resource Exhaustion、Command Interference |
| **Facilitate** | 便利支撑 | 支持其他防御行动 | Environment Preparation、Tool Deployment、Access Provisioning |
| **Test** | 测试验证 | 验证防御措施有效性 | Penetration Testing、Red Team Exercise、Control Validation |

**矩阵特征**：
- 同一技术可出现在多个战术中（如`Admin Access`同时见于Channel、Contain、Disrupt、Facilitate、Test五大战术）
- 单一战术包含多种技术，形成灵活组合能力

## ATT&CK攻防映射关系

### 映射机制与覆盖率

MITRE建立Shield与ATT&CK的**双向映射矩阵**，核心字段含义：

| 映射字段 | 含义说明 |
|----------|----------|
| **ATT&CK Technique** | ATT&CK模型中的攻击技术 |
| **AD Technique** | Shield中的主动防御技术 |
| **Opportunity Space** | 使用主动防御措施抵抗该攻击的概率/机会窗口 |
| **Use Case** | 相应防御技术的具体使用方法与适用条件 |

**覆盖率数据**：
- ATT&CK技术总数：184个
- 可映射ATT&CK技术：156个
- **覆盖率：84.7%**

### 映射关系的实战启示

1. **攻防视角互补**：ATT&CK站在攻击视角提炼，Shield站在防守视角构建，形成"矛盾统一"的认知闭环
2. **必要非充分条件**：84.7%覆盖率仅代表**基础能力覆盖**，不等同于100%抵御能力——Shield技术是抵御ATT&CK技术的**必要条件**
3. **能力建设加速器**：通过"入侵者战术→主动防御技战术"映射逻辑视图，使防御方能：
   - 实现并使用主动防御技战术
   - 选择入侵者战术留下的主动防御机会
   - 构建防守方主动防御能力体系
   - 加速安全厂商安全能力建设进程

> **实战警示**：面对海量攻击方式，防御动作难以穷举。Shield当前主要强调基础防御技术，具体技术无法100%抵御对应ATT&CK技术，甚至有时完全无法抵御，但能给出完整防御方案的系统化、结构化认知。

## 五阶段演进模型：从被动到主动防御

RSAC演讲重点披露的**Shield规划发展阶段模型**，横坐标为防御策略变化，纵坐标为防守方对APT理解程度：

### 阶段详解

| 阶段 | 防御策略 | APT理解程度 | 核心手段 | 信息增益 | 当前状态 |
|------|----------|-------------|----------|----------|----------|
| **1. 被动阶段** | 被动防御 | 低 | 单独logs、IOCs、样本分析 | 基础碎片化信息 | 已普遍具备 |
| **2. 准主动阶段** | 准主动防御 | 中低 | 蜜罐简单模拟 | 对手展示更多行为特征 | 已广泛部署 |
| **3. 主动欺骗阶段** | 主动欺骗 | 中 | 专用鱼饵（账号/网络/应用/数据/签名）提升仿真度 | 高置信度攻击情报、**Shield技战术当前上限** | **主流建设目标** |
| **4. 入侵者互动阶段** | 对手交互 | 中高 | 让入侵者与后端C2建立通讯，完整执行提权/横移/提数 | 获取初始APT样本信息**10倍以上**（IOC、files、签名、解码器等） | **Shield 2.0即将推出** |
| **5. 主动防御阶段** | 主动反制 | 高 | 核心层获取丰富行为数据实施有限反击 | 完整攻击链还原、溯源反制、攻防演练对抗加分 | **终极演进目标** |

### 演进核心逻辑

> **策略升级 ↔ 认知深化**的螺旋上升：
> - 每阶段策略升级依赖于上阶段积累的APT相关信息（IOCs、文件、行为模式）
> - 认知程度提升倒逼下一阶段更主动的部署
> - 信息增益呈指数级增长：被动阶段→主动防御阶段信息量级差达**10倍+**

## 360政企安全集团实战化落地实践

### 自主主动防御知识库建设

基于**15年攻防实战经验**与**230亿安全研发投入**，360构建自主主动防御知识库，核心资产包括：

- **海量安全大数据**：2EB+大数据、250亿样本、22万亿日志、80亿恶意域名
- **东半球白帽子军团**：[[360-bugcloud-vulnerability-response-platform|360BugCloud漏洞响应平台]]支撑的众测生态
- **领先漏洞挖掘能力**：[[360-vulcan-team-vulnerability-research|Vulcan团队]]零日漏洞发现与热补丁免疫
- **APT狩猎能力**：捕获46个国家级黑客组织，[[360-security-brain-ai-cloud-threat-intelligence|威胁情报云]]国家级背书
- **云端公共服务能力**：[[360-zhouhe-huoan-platforms|宙合NDR/虎安EDR]] SaaS化运营平台

### 数字安全能力体系三全融合

以**安全大脑**为核心构建：
- **全景安全知识库**：攻防知识图谱、[[360-cybersecurity-capability-maturity-model|网络安全能力成熟度模型]]、[[360-practical-driven-cybersecurity-methodology|实战驱动网络安全方法论]]
- **全栈核心技术**：[[360-local-security-brain|本地安全大脑]]（全视之眼/0day漏洞雷达/冰刃虚拟机/多维沙箱）、[[360-attack-deception-defense-service|攻击欺骗防御系统]]、[[360-tianxiang-asset-threat-management|天相资产威胁管理]]
- **全视安全大数据**：[[360-quake-city-asset-mapping-regulatory|Quake网络空间测绘]]、[[360-security-brain-ai-cloud-threat-intelligence|AI云/威胁情报云/专家云/神经元系统]]

### 城市/行业级主动防御落地标杆

| 场景 | 核心部署 | 实战成效 |
|------|----------|----------|
| **城市安全大脑** | [[360-city-security-group-three-brains|重庆/天津/青岛/鹤壁/苏州/郑州/贵阳]]七城落地 | 分布式国家级网络安全大脑雏形、国家大数据安全靶场支撑 |
| **行业安全大脑** | [[360-medical-industry-security-brain|医疗]]、[[360-industrial-internet-security-brain|工业互联网]]、[[360-2021-digital-military-industry-summit|军工]]、[[360-automotive-security-strategy|车联网]] | 垂直行业全生命周期安全运营闭环、合规基准线+能力提升线双轨制 |
| **实战化演练** | [[360-real-combat-exercise-case-study|苏州/珠海地市级攻防演练]]红队夺魁、[[isc-2021-cyber-range-forum|ISC 2021靶场论坛]]发布新一代攻防靶场 | 红蓝对抗实战验证、[[360-cybersecurity-competition-platform|第五空间大赛/网络安全对抗基地]]人才培养 |

## 关键洞察与趋势判断

### Shield框架的战略价值

1. **标准化语言**：为主动防御提供统一战术/技术术语体系，促进跨团队/跨厂商协同
2. **差距分析工具**：通过ATT&CK映射识别防御覆盖盲区，指导能力建设投资优先级
3. **演进路线图**：五阶段模型为组织制定3-5年主动防御成熟度提升规划提供参照坐标
4. **生态协同基石**：[[360-security-brain-alliance|360安全大脑联盟]]、[[360-hillstone-strategic-cooperation-isc2021|山石网科]]等生态伙伴可基于Shield构建互操作能力

### 当前局限与演进方向

| 局限点 | 演进应对 |
|--------|----------|
| 技术颗粒度偏战术，缺乏具体实现细节 | Shield 2.0引入**入侵者互动阶段**技战术，深化对手交战细节 |
| 覆盖率≠有效性，缺乏量化评估模型 | 结合[[360-cybersecurity-capability-maturity-model|成熟度模型]]222控制点量化评价体系 |
| 缺乏自动化编排与响应标准 | 融合[[360-local-security-brain|本地安全大脑]]SOAR/XDR/NDR/EDR联动编排能力 |
| 单组织视角，缺乏集体防御机制 | 推动[[defend-forward-threat-intelligence-sharing-strategy|威胁情报共享]]与[[360-hillstone-strategic-cooperation-isc2021|跨厂商情报联邦]] |

### 中国语境下的落地建议

1. **合规前置**：结合《[[network-product-vulnerability-management-regulations-2023|网络产品安全漏洞管理规定]]》《[[critical-infrastructure-protection-regulations-interpretation|关键信息基础设施安全保护条例]]》合规基线，在合规框架内部署主动防御
2. **实战驱动**：以[[360-attack-defense-strategy-cyber-range|实网攻防靶场]]、[[360-cybersecurity-competition-platform|攻防竞赛平台]]为练兵场，在红蓝对抗中验证Shield技战术有效性
3. **人才赋能**：依托[[360-cybersecurity-academy-university-collaborations|校企合作体系]]、[[isc-2021-cybersecurity-talent-summit|十百千万计划]]培养懂Shield、会部署欺骗、能交战的复合型人才
4. **生态共建**：加入[[360-security-brain-alliance|安全大脑联盟]]、参与[[360-gov-enterprise-ecological-partner-conference-2021|同路人计划]]，共享主动防御知识库与情报资源

## 交叉引用索引

### 核心框架与方法论
- [[360-new-generation-security-capability-framework|360新一代安全能力框架]]
- [[360-practical-driven-cybersecurity-methodology|实战驱动网络安全方法论]]
- [[360-cybersecurity-capability-maturity-model|网络安全能力成熟度模型]]

### 主动防御关键技术组件
- [[360-attack-deception-defense-service|360攻击欺骗防御系统]]
- [[360-local-security-brain|本地安全大脑（全视之眼/0day雷达/冰刃虚拟机）]]
- [[360-tianxiang-asset-threat-management|天相资产威胁漏洞管理系统]]
- [[360-quake-city-asset-mapping-regulatory|Quake网络空间测绘/360城市星图]]

### 威胁情报与溯源反制
- [[360-security-brain-ai-cloud-threat-intelligence|360安全大脑威胁情报云/AI云/四朵云架构]]
- [[360-zhouhe-huoan-platforms|宙合NDR/虎安EDR/XDR联动]]
- [[defend-forward-threat-intelligence-sharing-strategy|向前防御战略与威胁情报共享]]

### 实战验证与人才体系
- [[360-attack-defense-strategy-cyber-range|ISC 2021靶场与实网攻防对抗论坛]]
- [[360-real-combat-exercise-case-study|地市级攻防演练实战案例]]
- [[360-cybersecurity-competition-platform|网络攻防竞赛平台/第五空间大赛]]
- [[360-cybersecurity-academy-university-collaborations|校企合作/网络安全人才培养]]

### 标杆落地场景
- [[360-city-security-group-three-brains|城市安全大脑多城落地]]
- [[360-industrial-internet-security-brain|工业互联网安全大脑]]
- [[360-medical-industry-security-brain|医疗行业安全大脑]]
- [[360-automotive-security-strategy|车联网安全/智能网联汽车]]

### 归档溯源
- [[360-digital-security-wechat-archive-202009-202112|360数字安全微信归档202009-202112（含RSAC 2021系列）]]
- [[13th-information-security-senior-forum-rsa-2021-hotspot-seminar|第十三届信息安全高级论坛·RSA 2021热点研讨]]
- [[isc-2021-conference-overview|ISC 2021大会全景]]

---

**更新日志**：
- 2024-12-19：基于360数字安全微信归档文章创建页面，结构化沉淀MITRE Shield框架核心要素、ATT&CK映射关系、五阶段演进模型及360落地实践
- 关联既有知识页建立交叉引用网络，补全主动防御知识库在agent-engineering分类下的结构化覆盖

## 来源

- [360数字安全-202009-202112_203](../sources/360数字安全-202009-202112_203.md)
