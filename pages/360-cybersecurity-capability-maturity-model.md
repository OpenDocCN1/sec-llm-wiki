---
title: 360网络安全能力成熟度模型
description: 沉淀360政企安全集团在ISC 2021发布的实战驱动网络安全方法论核心组件——网络安全能力成熟度模型，详解其量化百分制评价、能力成熟度建设基石、持续校验机制、关键信息基础设施专用度量标准四大核心特征，及攻击框架/防御框架/成熟度模型三大基础元素关联驱动的规划度量闭环。
category: agent-engineering
tags:
- 360政企安全集团
- 网络安全能力成熟度模型
- 实战驱动网络安全方法论
- ISC 2021
- 关键信息基础设施
- 本地安全大脑
- 攻防知识图谱
- 安全能力度量
- 量化评价
- 持续校验
date: 2021-08-12
updated: '2026-11-28'
---

## 概述

360网络安全能力成熟度模型是[[360-practical-driven-cybersecurity-methodology|实战驱动网络安全方法论]]的核心度量组件，由360政企安全集团在ISC 2021云峰会上正式发布。该模型旨在解决传统网络安全建设中“顶层设计与落地执行断层”、缺乏实战攻防经验支撑的核心痛点，通过**量化百分制评价**、**能力成熟度建设基石**、**持续校验机制**、**关键信息基础设施专用度量标准**四大核心特征，结合**攻击框架、防御框架、成熟度模型**三大基础元素的关联驱动，构建从实战攻防视角出发的网络安全规划与度量闭环体系。

> **发布背景**：2021年8月9日-12日，ISC 2021云峰会期间，360集团创始人周鸿祎提出“体系化作战”新战法，360政企安全集团CEO叶健阐述“未知攻、岂能知防；纵深防御、体系运营；检验机制、不断提升”三大能力，高级副总裁高瀚昭系统阐述方法论全景，产品战略专家何帆详解三大基础元素关联机制，战略创新研究院副院长吴露渟聚焦关键信息基础设施场景下的模型落地实践。

## 核心定位与战略价值

### 方法论中的基石地位

根据高瀚昭在“面向实战的安全体系建设方法论”演讲披露，网络安全体系建设需遵循：
- **输入端**：合规要求、业务风险、新型攻击趋势
- **指导原则**：大数据驱动、基础设施沉淀能力、攻防管控内外兼修、人才培育与持续运营
- **输出闭环**：顶层设计 → 能力建设 → 实战评估 → 改进计划 → 资源/管理/技术/执行四大要素构成的网络安全能力

**成熟度模型即为“实战评估”环节的核心度量引擎**，支撑三大关键元素协同：
1. **网络攻击知识图谱**（攻击框架落地）
2. **网络安全防御效能**（防御框架落地）
3. **网络安全成熟度模型**（度量模型落地）

### 解决的核心矛盾

| 传统建设痛点 | 模型应对机制 |
|--------------|--------------|
| 咨询机构/厂商缺乏实战攻防经验 | 360以实战攻防强项（国家级红队、靶场、应急支撑）为底座构建模型 |
| 顶层设计与落地执行断层 | 三大基础元素关联驱动，评估结果互为输入，形成规划-度量-改进闭环 |
| 定性评估主观、不可比 | 引入百分制量化机制，安全状态可度量、可对比、可追踪 |
| 缺乏持续验证手段 | 内置持续校验机制，结合本地安全大脑实现自动化、工程化评估 |

## 四大核心特征深度解析

### 量化百分制评价机制

**核心创新**：打破传统定性等级（如CMMI五级）的粗粒度局限，引入**百分制量化评分体系**，实现安全状态的精细化度量。

- **评价对象**：政企现有安全状态全景（资产、漏洞、威胁、防御、运营、人才等多维度）
- **评价输出**：单一量化分值（0-100分），支持横向对标（行业/同级单位）与纵向追踪（历史版本演进）
- **数据来源**：依托[[360-local-security-brain|本地安全大脑]]的全视之眼-0day漏洞雷达、全流量威胁分析、资产测绘（[[360-tianxiang-asset-threat-management|天相系统]]）、蜜罐诱捕（[[360-zhouhe-huoan-platforms|攻击欺骗防御]]）等多源感知数据
- **典型应用**：ISC 2021现场演示本地安全大脑GYC版入围[[360-central-gov-procurement-win-2021|中央国家机关2021年安全软件协议供货]]，即以量化评估能力为核心竞争力

> **量化优势**：将“安全好不好”转化为“安全得多少分”，使董事会、主管部门、监管单位能以统一语言沟通安全投入产出比（ROI）。

### 能力成熟度建设基石——安全能力公式落地工程

吴露渟在“国家关键信息基础设施安全防护研讨峰会”明确：**“能力成熟度建设，这个是360安全能力公式落地的基础工程。”**

#### 安全能力公式与成熟度模型的映射关系

| 安全能力公式要素（[[360-new-generation-security-capability-framework|新一代安全能力框架]]） | 成熟度模型度量维度 | 落地支撑设施 |
|---------------------------------------------|---------------------|--------------|
| 攻击面防御 | 攻击面资产全量识别率、暴露面收敛度 | [[360-quake-city-asset-mapping-regulatory|Quake网络空间测绘]]、天相资产管理 |
| 资源面管控 | 关键资产纳管率、配置合规率、身份权限最小化程度 | 本地安全大脑资源面管控模块 |
| 数据运营 | 威胁情报关联分析覆盖率、告警处置自动化率、态势感知可视化深度 | [[360-dta-dns-threat-analysis-platform|DTA平台]]、SOC工作台 |
| 专家运营 | 红蓝对抗实战频次、应急响应时效、人才认证覆盖率 | [[360-attack-defense-strategy-cyber-range|实网攻防靶场]]、[[360-cybersecurity-competition-platform|攻防竞赛平台]]、[[360-cybersecurity-academy-university-collaborations|校企合作人才体系]] |

#### 三大基础设施支撑体系（ISC 2021发布）

模型落地依赖三大实战化基础设施，形成“练-评-建”闭环：
1. **漏洞挖掘基础设施** → 360 BugCloud众测平台、360-CERT漏洞库、[[360-vulnerability-cloud-cappvd-support-unit|CAPPVD技术支撑单位]]资质
2. **靶场攻防演练基础设施** → [[360-attack-defense-strategy-cyber-range|新一代实网攻防靶场]]、[[360-cybersecurity-competition-platform|网络攻防竞赛平台]]、[[fifth-space-cybersecurity-competition-2021|第五空间大赛]]、[[hebi-cup-ctf-2021-cybersecurity-competition|鹤城杯CTF]]
3. **安全情报基础设施** → [[360-cert-wechat-archive-201408-202303|360-CERT威胁情报]]、[[360-dta-dns-threat-analysis-platform|DTA平台]]、APT组织画像库（已捕获46个国家级APT组织）

### 持续校验机制

**设计理念**：安全能力非一次性建设，需在实战对抗中持续验证、迭代提升。

#### 校验闭环四阶段

```mermaid
graph LR
    A[基线评估<br/>百分制量化] --> B[差距分析<br/>对标目标能力]
    B --> C[建设规划<br/>资源/管理/技术/执行]
    C --> D[实战验证<br/>红蓝对抗/攻防演练/靶场演练]
    D --> A
```

#### 关键技术支撑

| 校验手段 | 技术实现 | 落地案例 |
|----------|----------|----------|
| **自动化攻击模拟** | 基于[[360-practical-driven-cybersecurity-methodology|攻防知识图谱]]的ATT&CK技术映射，自动生成攻击路径并模拟执行 | 本地安全大脑集成AES持续评估模块（[[360-yixing-digital-government-security-operations-case|宜兴数字政府案例]]） |
| **防御效能量化** | 攻击框架→防御框架映射，计算各战术/技术层面的检测率、阻断率、响应时效 | [[360-attack-defense-strategy-cyber-range|中国人民银行清算总中心竞赛]]红蓝对抗实战验证 |
| **成熟度复评** | 固定周期（季度/半年）自动采集指标数据，输出趋势报告 | [[360-new-generation-mss-security-operations-service|MSS托管服务]]为重庆合川、南京鼓楼医院、天津医大总院提供持续运营度量 |
| **应急实战检验** | 重大活动安保、0day在野利用响应中的实战表现 | [[360-cncert-emergency-service-support-qualifications|CNCERT三大方向国家级应急支撑单位]]实绩 |

### 关键信息基础设施专用度量标准

针对《[[critical-infrastructure-protection-regulations-interpretation|关键信息基础设施安全保护条例]]》合规与实战双重要求，模型提供**行业化、场景化**度量标准体系。

#### 四大专用维度

| 维度 | 核心指标示例 | 关联法规条款 | 行业落地实证 |
|------|--------------|--------------|--------------|
| **合规基准线度量** | 等保2.0/3.0测评通过率、密码应用合规率、供应链安全审查覆盖率 | 条例第12/13/19条 | [[360-industrial-internet-security-brain|工业互联网安全大脑]]“合规基准线+能力提升线”双轨策略；[[360-tianjin-xinchuang-security-base-project|天津信创安全基地]]建设 |
| **核心业务韧性度量** | 关键业务系统RTO/RPO、熔断降级演练通过率、数据完整性校验频次 | 条例第14/15/16条 | [[360-medical-industry-security-brain|医疗行业安全大脑]]南京鼓楼/天津医大总医院全生命周期运营；[[360-financial-security-solution|金融态势感知平台]]央行清算总中心保障 |
| **高级威胁对抗度量** | APT攻击发现率、0day免疫生效时长、横向移动阻断成功率、溯源定责准确率 | 条例第17/18条 | [[360-local-security-brain|本地安全大脑]]捕获Darkhotel/APT-C-06双星0day、CVE-2021-40444死灵漏洞首发拦截；[[360-zhouhe-huoan-platforms|虎安EDR]]JavaXminer挖矿木马全链路溯源 |
| **生态协同运营度量** | 威胁情报共享及时性、跨域联防联动响应时效、人才实战化认证通过率 | 条例第20/21/22条 | [[360-city-security-group-three-brains|城市安全大脑]]六城部署（重庆/天津/青岛/鹤壁/苏州/郑州）联防联控；[[360-public-security-anti-fraud-cooperation|警企协同反诈]]追影实验室/决明平台 |

#### 行业化扩展路径

吴露渟强调：**“未来，360希望与各行业、各领域专家共同探索与落地具备行业特色的安全能力建设方法。”** 当前已形成标杆：
- **工业互联网**：[[360-industrial-internet-security-brain|双轨策略+五层防护框架]]、[[360-akeodi-industrial-internet-security-cooperation|爱柯迪5G工厂]]、[[360-industrial-internet-security-brain|天津省级态势感知平台]]（工信部典型案例）
- **智能网联汽车**：[[360-automotive-security-strategy|四位一体体系+ITU-T标准牵头+VSOC SaaS]]、工信部身份认证试点
- **数字政府/智慧城市**：[[360-city-security-group-three-brains|13X场景框架]]、[[360-yixing-digital-government-security-operations-case|宜兴SOAR+AES闭环]]、[[360-quake-city-asset-mapping-regulatory|苏州城市网络空间安全评价指标体系]]（5-24-65三级指标）
- **军工/国防**：[[360-2021-digital-military-industry-summit|新一代安全能力框架四大体系]]赋能数字化转型
- **教育/医疗/金融**：[[360-cybersecurity-academy-university-collaborations|600+高校校企合作]]、[[360-medical-industry-security-brain|三甲医院全生命周期]]、[[360-financial-security-solution|央行优秀技术支撑单位]]

## 三大基础元素关联驱动机制

何帆在ATT&CK安全能力衡量论坛揭示的核心创新：**攻击框架、防御框架、成熟度模型三者关联，而非孤立存在。**

### 关联拓扑

```mermaid
graph TD
    AF[攻击框架<br/>360攻防全景知识图谱<br/>基于ATT&CK/中国实战扩展] -->|映射关系<br/>技术/战术覆盖度| DF[防御框架<br/>360网络安全防御框架<br/>七大安全框架/二十大基础设施]
    DF -->|能力缺口<br/>成熟度评分输入| MM[成熟度模型<br/>百分制量化评价<br/>持续校验闭环]
    MM -->|改进优先级<br/>资源分配建议| AF
    MM -->|防御效能基线<br/>建设验收标准| DF
```

### 工程化落地——本地安全大脑三视角协同

| 视角 | 核心模块 | 关联动作 | 输出成果 |
|------|----------|----------|----------|
| **攻（红队视角）** | 攻击模拟引擎、漏洞验证平台、红队作战手册 | 依据攻击框架自动生成攻击路径，针对本地资产执行无损验证 | 攻击面暴露报告、关键路径拓扑、0day风险预警 |
| **防（蓝队视角）** | SOC工作台、SOAR编排、蜜罐诱捕、EDR/NDR联动 | 依据防御框架映射检测/响应能力，自动关联攻击模拟结果验证规则有效性 | 防御覆盖率矩阵、平均检测时间MTTD、平均响应时间MTTR |
| **度（评估视角）** | 成熟度评估仪表盘、趋势分析、差距报告生成器 | 汇聚攻/防双方实战数据，按成熟度模型计算百分制得分，输出改进路线图 | 综合得分、维度雷达图、同级对标、投资建议清单 |

> **自动化程度**：ISC 2021现场演示全流程工程化、自动化落地本地安全大脑，实现“攻击模拟→防御验证→成熟度评分→规划建议”零人工干预闭环。

## 典型应用场景与实证数据

### 场景一：关键信息基础设施运营者五年规划编制（十四五开年）

- **输入**：国务院/行业主管部门合规清单、历史攻防演练失分项、红队渗透报告
- **过程**：基线评估（现状得分） → 目标设定（行业标杆/监管要求） → 差距拆解 → 分年建设规划（资源/管理/技术/执行四要素）
- **输出**：量化的年度提分目标、重点建设项目清单、预算测算模型
- **实证**：[[360-national-information-center-strategic-cooperation|国家信息中心战略合作]]标准化研究支撑；多省市大数据局/网信办采纳模型编制规划

### 场景二：央企/金融机构董事会安全汇报

- **痛点**：技术指标（漏洞数、告警数）无法直接传达业务风险
- **方案**：成熟度模型输出**单一业务风险得分**，关联业务连续性指标（RTO/RPO）、合规等级、同行对标
- **实证**：[[360-central-gov-procurement-win-2021|中央国家机关采购]]、[[360-financial-security-solution|央行清算总中心]]、多家国有大行/股份制银行采用模型向董事会汇报

### 场景三：城市/园区级联防联控体系建设

- **架构**：云端安全大脑（威胁情报/专家/算力）+ 本地安全大脑（感知/响应/运营）+ 成熟度模型（统一度量/考核）
- **实证**：[[360-city-security-group-three-brains|六城市安全大脑]]统一度量体系；[[360-quake-city-asset-mapping-regulatory|苏州评价指标体系]]纳入“一网统管”考核；[[hebi-cup-ctf-2021-cybersecurity-competition|鹤壁鹤城杯]]依托国家大数据安全靶场实战考核人才成熟度

### 场景四：MSS托管服务SLA量化考核

- **指标体系**：成熟度模型衍生出服务层KPI（检测覆盖率≥95%、MTTD<15min、MTTR<60min、误报率<5%、客户成熟度年提分≥5分）
- **实证**：[[360-new-generation-mss-security-operations-service|IDC MarketScape入选]]、重庆合川/南京鼓楼/天津医大总院三大标杆SLA履约

## 与相关知识体系的映射关系

| 知识体系 | 映射关系 | 关联页面 |
|----------|----------|----------|
| **NIST CSF** | Identify/Protect/Detect/Respond/Recover五大职能 → 映射为模型七大安全框架/二十大基础设施维度 | [[360-new-generation-security-capability-framework]] |
| **MITRE ATT&CK** | 企业矩阵/移动矩阵/ICS矩阵 → 扩展为360攻防全景知识图谱（含中国本土APT技术谱系） | [[360-practical-driven-cybersecurity-methodology]] |
| **CMMI/ISO 27001** | 成熟度等级/控制目标 → 重构为百分制量化指标库，支撑自动化采集 | 本模型核心差异化优势 |
| **等保2.0/3.0** | 基本要求/设计要求 → 转化为合规基准线度量维度，纳入模型一级指标 | [[360-local-security-brain]]等保合规模块 |
| **关键信基设施条例** | 第二十条供应链安全、第十九条网络安全审查 → 专用度量标准四大维度直接对应 | [[critical-infrastructure-protection-regulations-interpretation]] |
| **数据安全法/个保法** | 数据分类分级、出境评估、全生命周期保护 → 数据运营/数据专家运营维度细化指标 | [[360-big-data-security-framework]] |

## 演进路线图与生态共建

### 近期重点（2021-2022）

- **模型版本迭代**：V1.0（ISC 2021发布） → V2.0（纳入更多行业专用指标库、增强自动化采集适配器）
- **工具链完善**：成熟度评估SaaS化（[[360-zhouhe-huoan-platforms|宙合/虎安]]模式）、API开放对接第三方GRC平台
- **人才认证体系**：联合[[360-cybersecurity-academy-university-collaborations|高校]]、[[360-network-security-university-talent-cultivation|产教融合基地]]推出“360网络安全成熟度评估师”认证

### 中长期愿景

- **行业标准化**：推动模型核心指标库进入国家网络安全标准化技术委员会（TC260）立项
- **跨域互认**：支撑[[360-city-security-group-three-brains|分布式国家级网络安全大脑]]节点间成熟度互认、联防联控统一度量
- **国际对标**：输出中文语境下的实战化成熟度模型，参与APEC/东盟网络安全成熟度互认机制探讨

### 生态共建邀请

> 吴露渟呼吁：**“希望与各行业、各领域专家共同探索与落地具备行业特色的安全能力建设方法，真正构建起面向未来的新一代安全能力框架。”**
>
> 360政企安全集团以[[360-gov-enterprise-ecological-partner-conference-2021|同路人计划]]、[[360-big-data-security-framework|新安盟数据安全专委会]]、[[tianjin-cyberspace-security-association-establishment|天津市网络空间安全协会]]等平台，开放模型方法论、指标库、评估工具，邀请安全厂商、咨询机构、行业用户、高校院所共建生态。

## 关键人物与组织架构

| 角色 | 姓名/单位 | 核心贡献 |
|------|-----------|----------|
| **战略发起** | 周鸿祎（360创始人/董事长） | 提出“体系化作战”新战法、上山下海使命、建医院比喻、一个指导两个融合 |
| **方法论总设计** | 叶健（360 COO/政企安全集团CEO） | 三大能力定义、安全实战方法论顶层架构、新一代安全能力框架发布 |
| **方法论全景阐述** | 高瀚昭（政企安全集团高级副总裁） | 安全体系建设方法论四输入/三原则/四输出、三大关键元素定位 |
| **三大元素关联机制** | 何帆（产品战略规划专家） | 攻击/防御/成熟度三框架关联拓扑、工程化自动化落地设计、ATT&CK论坛技术分享 |
| **关键信基设施落地** | 吴露渟（战略创新研究院副院长） | 四大核心特征定义、行业化扩展路径、国家级峰会实战分享 |
| **工程化支撑团队** | 360政企安全集团核心管理层、未来安全研究院、天枢智库、战略规划创新研究院、安全大脑各产品线 | 联合协作完成模型研发、指标库构建、平台集成、实战验证 |

## 相关里程碑事件

| 时间 | 事件 | 关联页面 |
|------|------|----------|
| 2021-08-09~12 | ISC 2021云峰会发布实战驱动网络安全方法论及成熟度模型 | [[isc-2021-cybersecurity-week-campaign]]、[[360-practical-driven-cybersecurity-methodology]] |
| 2021-10 | 国家网络安全宣传周西安/鹤壁/郑州/西安系列活动，模型在城市/行业落地展示 | [[national-cybersecurity-publicity-week]]、[[360-city-security-group-three-brains]]、[[hebi-cup-ctf-2021-cybersecurity-competition]] |
| 2021-10-16~17 | 天府杯大赛发布360城市星图、BugCloud、成熟度模型实战成果 | [[2021-tianfu-cup-anti-cybercrime-forum]]、[[360-tianxiang-asset-threat-management]] |
| 2021-11 | 第三届第五空间大赛信创方向自动化评测引入成熟度模型指标 | [[fifth-space-cybersecurity-competition-2021]]、[[360-cybersecurity-competition-platform]] |
| 2021-12 | 入选IDC MarketScape中国托管安全服务市场厂商评估，模型成MSS核心度量基座 | [[360-new-generation-mss-security-operations-service]] |

## 结语

360网络安全能力成熟度模型以**量化百分制**打破定性评估天花板，以**三大基础元素关联驱动**解决规划-执行断层，以**持续校验机制**保障能力迭代有效性，以**关键信基设施专用标准**直击合规与实战双重痛点。依托本地安全大脑工程化落地，已在中央部委、央企、大型金融、运营商、重点城市、军工、能源、医疗、教育等关键领域形成规模化实证。未来将持续向行业化深化、标准化推进、生态化开放演进，为构建面向数字化时代的新一代安全能力框架提供核心度量基座。

---

## 交叉引用索引

### 核心方法论体系
- [[360-practical-driven-cybersecurity-methodology]] - 实战驱动网络安全方法论总纲
- [[360-new-generation-security-capability-framework]] - 新一代安全能力框架（四大体系/七大框架/二十大基础设施）
- [[360-local-security-brain]] - 本地安全大脑（模型落地核心平台）

### 三大基础设施支撑
- [[360-cert-wechat-archive-201408-202303]] - 360-CERT漏洞挖掘与威胁情报基础设施
- [[360-attack-defense-strategy-cyber-range]] - 实网攻防靶场与竞赛平台
- [[360-dta-dns-threat-analysis-platform]] - DTA威胁情报分析平台

### 行业化落地标杆
- [[360-industrial-internet-security-brain]] - 工业互联网安全大脑（双轨策略）
- [[360-city-security-group-three-brains]] - 城市安全大脑六城部署与苏州评价指标体系
- [[360-medical-industry-security-brain]] - 医疗行业安全大脑全生命周期运营
- [[360-financial-security-solution]] - 金融态势感知平台央行清算总中心实证
- [[360-automotive-security-strategy]] - 智能网联汽车四位一体安全体系
- [[360-2021-digital-military-industry-summit]] - 军工行业新一代安全能力框架四大体系

### 人才与生态
- [[360-cybersecurity-academy-university-collaborations]] - 600+高校校企合作人才体系
- [[360-cybersecurity-competition-platform]] - 攻防竞赛平台实战化人才选拔
- [[360-gov-enterprise-ecological-partner-conference-2021]] - 同路人计划生态共建

### 法规标准对标
- [[critical-infrastructure-protection-regulations-interpretation]] - 关键信息基础设施安全保护条例深度解读
- [[360-big-data-security-framework]] - 大数据安全框架与数据安全法合规映射
- [[automotive-data-security-regulation-2021]] - 汽车数据安全管理若干规定合规指引

### 实战验证案例
- [[360-real-combat-case-study]] - 苏州/珠海地市级攻防演练红队第一实证
- [[360-yixing-digital-government-security-operations-case]] - 宜兴数字政府SOAR+AES闭环运营
- [[360-new-generation-mss-security-operations-service]] - MSS托管服务三大标杆SLA履约
- [[360-central-gov-procurement-win-2021]] - 中央国家机关采购入围权威认证
- [[360-cncert-emergency-service-support-qualifications]] - CNCERT三大方向国家级应急支撑单位

## 来源

- [360数字安全-202009-202112_113](../sources/360数字安全-202009-202112_113.md)
