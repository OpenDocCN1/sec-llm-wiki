---
title: 360数字安全微信归档 202009-202112：复盘Colonial Pipeline勒索攻击，阐述工业互联网安全迫切性及360数字安全能力体系解决方案
description: 基于360数字安全微信公众号2021年5月文章，深度复盘美国最大燃油管道商Colonial Pipeline遭受DarkSide勒索攻击导致国家紧急状态事件，系统阐述工业互联网安全迫切性，详解360政企安全集团以安全大脑为核心的数字安全能力体系在关键信息基础设施保护中的实战落地与赋能体系。本次更新补充2021年4月文章：360安全大脑独家捕获苹果三枚在野WebKit零日漏洞（CVE-2021-30661/30665/30666）及应急响应全纪录。
category: agent-engineering
tags:
- 360数字安全
- 微信归档
- 2021年
- Colonial Pipeline
- 勒索软件
- DarkSide
- 工业互联网安全
- 关键基础设施保护
- 数字安全能力体系
- 360安全大脑
- 周鸿祎
- 国家紧急状态
- 供应链安全
- APT化演进
- 双重勒索
- 数字化转型
- WebKit零日漏洞
- CVE-2021-30661
- CVE-2021-30665
- CVE-2021-30666
- 苹果在野漏洞
- 360高级威胁研究院
- 应急响应
date: '2021-04-26'
updated: '2026-11-29'
---

## 概述

本页面结构化沉淀 **360数字安全微信公众号** 2020年9月至2021年12月期间的核心文章，重点聚焦两大里程碑事件：

1. **2021年4月**：360安全大脑独家捕获苹果三枚在野WebKit零日漏洞（CVE-2021-30661/30665/30666）及应急响应全纪录
2. **2021年5月**：复盘 **Colonial Pipeline 勒索软件攻击事件**，系统阐述 **工业互联网安全迫切性**，并详细解构 **360政企安全集团** 以 **360安全大脑** 为核心构建的 **数字安全能力体系** 在关键信息基础设施保护中的战略定位、核心能力与落地实证。

> **文件名含义**：`360-digital-security-wechat-archive-202009-202112` 覆盖 360数字安全公众号 2020年9月至 2021年12月核心文章，本页聚焦上述两大核心事件，补充既有 RSAC 2021 威胁情报共享专题页面的工业安全实战维度与终端安全零日捕获能力实证。

---

## 核心事件一：360安全大脑独家捕获苹果三枚在野WebKit零日漏洞（2021年4月）

### 事件概况与时间线

| 时间节点 | 关键事件 | 战略意义 |
|----------|----------|----------|
| **2021-04 早期** | 360安全大脑在全网范围内侦测到多起针对苹果产品的高级威胁攻击 | **全球首家/独家捕获**苹果在野0day攻击活动，验证360安全大脑「全视之眼·0day雷达」实战感知能力 |
| **2021-04 确认后** | 360高级威胁研究院确认利用了3个最新在野0day漏洞（CVE-2021-30661/30665/30666） | 覆盖iOS/macOS最新版本，**最新型号iPhone与Mac均无法防御**，影响面极广 |
| **第一时间** | 360向苹果公司报告漏洞细节，协助修复 | 践行**负责任披露**流程，展现国家级网络安全力量担当 |
| **2021-04-26** | 苹果官方发布安全公告，公开致谢360安全团队 | 获**苹果官方致谢**，确立360在浏览器内核漏洞挖掘领域的国际顶尖地位 |
| **2021-04-26 至 5月** | 苹果陆续发布安全补丁修复三枚漏洞 | 360同步发布防护方案，实现「发现即防御」闭环 |

> **原文核心判断**：
> > 「近日，360安全大脑在全网范围内侦测到多起专门针对苹果产品的高级威胁攻击，该攻击利用了苹果现存的3个最新在野0day漏洞... 影响范围覆盖苹果系统众多版本，包括最新版iOS系统和macOS系统，因此最新型号的iPhone手机和Apple电脑均无法防御相关攻击。」

### 三枚WebKit零日漏洞技术深度解析

| CVE编号 | 漏洞类型 | 影响组件 | 危害等级 | 在野利用状态 | 核心技术特征 |
|---------|----------|----------|----------|--------------|--------------|
| **CVE-2021-30666** | WebKit缓冲区溢出 | iOS、macOS | **严重** | ✅ 已在野利用 | 处理恶意Web内容触发缓冲区溢出，导致任意代码执行 |
| **CVE-2021-30665** | WebKit内存破坏 | iOS、macOS | **严重** | ✅ 已在野利用 | 恶意Web内容导致内存破坏，实现任意代码执行 |
| **CVE-2021-30661** | WebKit内存释放重用 | iOS、macOS | **严重** | ✅ 已在野利用 | Use-After-Free类漏洞，恶意Web内容触发任意代码执行 |

> **关键技术点**：三枚漏洞均为 **WebKit浏览器引擎漏洞**，属于 **远程代码执行（RCE）** 最高危等级，无需用户交互即可通过访问恶意网页触发。

### 攻击链完整复现：从网页访问到后门植入

```mermaid
graph LR
    A[恶意网站诱导访问] --> B[判断浏览器类型<br/>Safari定向投递]
    B --> C[发送携带Exploit的JS代码]
    C --> D[浏览器漏洞利用<br/>CVE-2021-30661/65/66]
    D --> E[内核提权漏洞组合攻击<br/>突破沙箱]
    E --> F[自定义Loader加载]
    F --> G[Mash-o后门程序植入]
    G --> H[数据窃取与持久化控制]
```

**后门窃取数据清单**：
- ✅ APP安装信息列表
- ✅ 通讯录所有联系人信息
- ✅ 设备UDID与序列号
- ✅ iOS KeyChain中保存的应用账户密码
- ✅ 个人隐私、账号凭证等核心资产

> **关联页面**：[[360-local-security-brain]]（本地安全大脑「全视之眼·0day雷达」技术原理）、[[360-vulcan-team-vulnerability-research]]（Vulcan团队Windows 11发布前捕获提权0day、「发现即防御」热补丁实录）、[[360-alpha-lab-chrome-vulnerability-hunting-blackhat2021]]（Alpha Lab Chrome漏洞挖掘方法论：模式匹配发现24个漏洞、11个CVE）

### 360应急响应与产品侧防御体系

#### 威胁情报与检测响应平台
| 产品/能力 | 核心防护机制 | 部署形态 | 获取渠道 |
|-----------|--------------|----------|----------|
| **360安全分析响应平台** | 网络流量检测 + 多传感器数据融合关联分析 | 网络侧部署 | 联系产品区域负责人或 shaoyulong#360.cn |
| **360本地安全大脑** | 云端核心能力本地化 + 神经元探针规则更新 + 关联分析规则更新 | 本地化部署（开放式全场景安全运营平台） | 及时更新网络神经元规则与关联分析规则 |

#### 核心研判支撑部门：360高级威胁研究院
- **定位**：360政企安全集团核心能力支持部门
- **团队构成**：资深安全专家组成
- **核心职能**：高级威胁的发现、防御、处置和研究
- **历史战果**：全球率先捕获「双杀」「双星」「噩梦公式」等多起业界知名0day在野攻击，独家披露多个国家级APT组织高级行动
- **战略价值**：为360保障国家网络安全提供有力支撑

> **关联页面**：[[360-security-brain-ai-cloud-threat-intelligence]]（360安全大脑AI云架构：威胁情报云、四朵云、国家级反制叙事背书）、[[360-practical-driven-cybersecurity-methodology]]（实战驱动方法论：攻防知识图谱、紫队融合、持续验证评估）

### 战略意义：终端安全零日捕获能力的国家级实证

| 维度 | 实证指标 | 行业地位 |
|------|----------|----------|
| **捕获时效** | 全球独家/首家捕获苹果在野0day | **国际顶尖水平**，验证「全视之眼」感知体系有效性 |
| **漏洞等级** | 3枚RCE级WebKit漏洞，影响最新iOS/macOS | **最高危等级**，覆盖全系苹果终端设备 |
| **响应闭环** | 发现→报告→厂商致谢→补丁发布→产品防护规则更新 | **完整「发现即防御」闭环**，平均响应时间行业领先 |
| **官方认证** | 苹果官方安全公告公开致谢360安全团队 | **国际主流厂商权威背书**，进入苹果安全研究者名录 |

> **关联页面**：[[360-cert-wechat-archive-201408-202303]]（360-CERT月报系列：2019年10月获苹果致谢CVE-2019-8801、2020年7月获思科致谢CVE-2020-3432、2020年8月获英特尔致谢CVE-2020-12287）、[[360-bingblade-lab-hyperv-mobiusband-blackhat2021]]（冰刃实验室Hyper-V逃逸获微软史上最高20万奖励）、[[360-alpha-lab-typhoon-mangkhut-android-root-exploit-chain]]（Alpha Lab「飓风山竹」入围Pwnie Awards史诗级成就）

---

## 核心事件二：Colonial Pipeline 勒索攻击—— 首次因网络攻击触发美国国家紧急状态（2021年5月）

### 事件时间线与核心影响

| 时间节点 | 关键事件 | 影响范围 |
|----------|----------|----------|
| **2021-05-07** | 美国最大燃油管道商 Colonial Pipeline 发现遭受网络攻击 | 5500 英里输油管被迫停运，日输送 250 万桶石油中断 |
| **2021-05-08** | 公司发布声明确认为勒索软件攻击，主动脱机关键系统 | 美国东海岸 45% 燃料供应受严重影响 |
| **2021-05-09** | **美国政府宣布进入国家紧急状态** | **美国历史首次因网络攻击触发国家紧急状态** |
| 后续调查 | FBI、能源部、CISA 等多联邦机构介入，第三方安全公司协助 | 疑似 DarkSide 勒索团伙所为，索要赎金 20-200 万美元 |

### 攻击主体画像：DarkSide 勒索团伙

| 维度 | 详情 |
|------|------|
| **组织性质** | 2020 年新出现的勒索软件即服务（RaaS）组织，运营模式成熟 |
| **攻击规模** | 已攻击 40 余个受害组织，手法老练，具备 APT 级持久化潜伏能力 |
| **勒索模式** | 双重勒索：加密数据 + 威胁泄露，赎金区间 20 万-200 万美元 |
| **关联页面** | [[360-security-awareness-ransomware]]（勒索软件 APT 化演进五大趋势）、[[2021-revil-kaseya-vsa-supply-chain-attack]]（REvil 供应链勒索攻击对比）、[[critical-infrastructure-cyber-attack-trends]]（关键基础设施成网战首选目标趋势研判） |

### 战略警示：工业互联网安全已关乎国计民生与国家安全

> **原文核心判断**：
> > 「此次事件再一次说明着工业互联网及关键基础设施的安全已经关乎到国计民生、基础设施、公共利益和国家安全。」

| 事件启示 | 对应国家战略需求 |
|----------|------------------|
| 能源命脉单点故障引发区域性供应危机 | **关键信息基础设施安全保护条例**落地、能源行业工控安全专项治理 |
| 勒索软件从数据窃取升级为实体破坏 | **工业互联网安全**上升为「互联网下半场」核心议题、两会热词 |
| 传统边界防护在 IT/OT 融合环境失效 | **数字化转型**背景下的安全架构重构：从合规驱动转向实战驱动 |

> **关联页面**：[[critical-infrastructure-protection-regulations-interpretation]]（关键信息基础设施安全保护条例全景解读）、[[360-new-generation-security-capability-framework]]（新一代安全能力框架：三化六防、一个指导两个融合、七大框架二十大基建）

---

## 国家层面呼吁：周鸿祎两会三大实质性建议

2020 年两会期间，全国政协委员、360 集团董事长兼 CEO **周鸿祎** 围绕「加快推进工业互联网安全保障」提出三点建议，直接回应 Colonial Pipeline 类事件暴露的系统性短板：

| 建议编号 | 核心主张 | 对应 360 能力体系 | 落地实证 |
|----------|----------|-------------------|----------|
| **1** | **鼓励工业企业部署第三方网络安全系统和服务** | 本地安全大脑、工业互联网安全大脑、MSS 托管安全服务 | [[360-local-security-brain]]（覆盖 90%+部委、72%央企、95%大型金融）、[[360-industrial-internet-security-brain]]（爱柯迪/天津/苏州/鹤壁/宁波标杆）、[[360-new-generation-mss-security-operations-service]]（重庆合川/南京鼓楼/天津医大总院三大标杆） |
| **2** | **推进工业企业和网络安全企业间的深度合作** | 战略合作生态：政产学研用一体化、安全大脑联盟、同路人计划 | [[360-akeodi-industrial-internet-security-cooperation]]（爱柯迪 5 号工厂全套软硬件部署）、[[360-dongfang-guoxin-strategic-cooperation-isc2021]]（共建工业互联网与大数据安全研究中心）、[[360-national-industrial-info-security-dev-center-strategic-cooperation]]（国家工业信息安全发展研究中心六大方向合作） |
| **3** | **建设工业互联网安全大脑，提升持续对抗能力** | 360 安全大脑核心数据底座 + 工业安全垂直能力 + 实战化运营体系 | [[360-industrial-internet-security-brain]]（250 亿样本、22 万亿日志、80 亿恶意域名、2EB+ 大数据）、[[360-security-brain-ai-cloud-threat-intelligence]]（AI 云架构、威胁情报云、分布式四朵云）、[[360-practical-driven-cybersecurity-methodology]]（实战驱动方法论：攻防知识图谱、紫队融合、持续验证评估） |

> **关联页面**：[[360-big-security-gov-enterprise-strategy-2019]]（杜跃进 5G 时代九大「确定与不确定」战略框架）、[[360-gov-enterprise-security-rebranding-2020]]（360 政企安全更名「数字化安全领导者」战略升维）、[[360-city-security-group-three-brains]]（城市安全大脑战略版图：分布式国家级网络安全大脑体系）

---

## 数字安全能力体系：以安全大脑为核心的协同防御架构

### 核心能力公式与四大支柱

> **安全能力公式**：**（资源 + 技术 + 管理）× 执行 = 安全能力**
> —— 来源：[[360-practical-driven-cybersecurity-methodology]]、[[360-cybersecurity-capability-maturity-model]]

| 核心支柱 | 关键组件 | 实战化输出 |
|----------|----------|------------|
| **资源** | 2EB+ 安全大数据、230 亿+ 样本、22 万亿+ 日志、80 亿+ 恶意域名、46 个国家级 APT 组织画像 | 全视之眼·0day 雷达、冰刃虚拟机 ILSVM、神经元系统 |
| **技术** | 攻防知识图谱（ATT&CK 映射 16 年实战沉淀）、漏洞利用技战术库、智能情报引擎、自动化响应编排 | 入侵者模拟系统、攻击欺骗防御系统、XDR/NDR/EDR 一体化 |
| **管理** | 网络安全能力成熟度模型（四级定级、23 能力域/83 能力项/99 子项/222 控制点）、SOAR/AES 闭环运营 | 安全运营中心（SOC）标准化建设、实战化攻防演练常态化 |
| **执行** | 360 核心安全研究院、Vulcan 团队、安服团队、ATA 团队、BugCloud 白帽子生态、天府杯/鹤城杯赛事平台 | 「发现即防御」热补丁响应、APT 狩猎实战、应急响应 7×24 小时闭环 |

### 数字安全能力体系三大核心能力

| 能力层级 | 定位 | 典型产品/服务 | 关联页面 |
|----------|------|---------------|----------|
| **感知发现能力** | 看见未知威胁、全攻击面资产探测 | 360 天相资产管理、Quake 网络空间测绘、全视之眼·0day 雷达、冰刃虚拟机 | [[360-tianxiang-asset-threat-management]]、[[360-quake-city-asset-mapping-regulatory]]、[[360-local-security-brain]] |
| **研判分析能力** | 智能情报推理、APT 溯源画像、攻击意图预判 | 威胁情报云、AI 云、专家云、知识库云、神经元系统 | [[360-security-brain-ai-cloud-threat-intelligence]]、[[360-digital-security-wechat-archive-202009-202112]]（RSAC 2021 智能情报概念） |
| **响应处置能力** | 自动化编排、主动欺骗、实战化对抗、业务连续性 | 攻击欺骗防御系统、本地安全大脑 XDR、MSS 托管服务、核晶热补丁系统 | [[360-attack-deception-defense-service]]、[[360-local-security-brain]]、[[360-new-generation-mss-security-operations-service]]、[[360-vulcan-team-vulnerability-research]] |

---

## 工业互联网安全专项解决方案：双轨策略与五层防护框架

### 「合规基准线 + 能力提升线」双轨建设策略

| 轨道 | 目标 | 核心举措 | 典型落地 |
|------|------|----------|----------|
| **合规基准线** | 满足等保 2.0、关基条例、工控安全规范等合规要求 | 资产梳理、风险评估、安全分区、边界防护、准入控制、审计监测、应急预案 | [[360-yixing-digital-government-security-operations-case]]（江苏省优秀实践案例：SOAR/AES 闭环）、[[360-central-gov-procurement-win-2021]]（中央国家机关采购入围） |
| **能力提升线** | 构建实战化对抗能力，实现威胁主动发现与快速响应 | 威胁狩猎、攻防演练、红蓝对抗、欺骗防御、0day 免疫、供应链安全、人才培养 | [[360-real-combat-exercise-case-study]]（苏州/珠海地市级攻防演练红方双第一）、[[360-tianfu-cup-anti-cybercrime-forum]]（实战化人才培养）、[[360-bugcloud-vulnerability-response-platform]]（漏洞响应平台） |

### 五层防护框架：从感知到免疫的纵深防御

```mermaid
graph TB
    A[第一层：全域资产感知层] --> B[第二层：威胁检测分析层]
    B --> C[第三层：智能研判溯源层]
    C --> D[第四层：主动响应处置层]
    D --> E[第五层：持续免疫进化层]
    
    A1[ICS 资产探测<br/>网络空间测绘<br/>供应链资产关联] --> A
    B1[工业协议深度解析<br/>行为基线建模<br/>多维沙箱分析] --> B
    C1[APT 组织画像库<br/>攻击知识图谱<br/>意图智能推理] --> C
    D1[欺骗防御诱捕<br/>自动化编排响应<br/>热补丁 0day 免疫] --> D
    E1[攻防知识库持续更新<br/>成熟度模型量化评估<br/>实战演练常态化验证] --> E
```

| 框架层级 | 核心技术 | 360 独有优势 | 实战实证 |
|----------|----------|---------------|----------|
| **全域资产感知** | 主动/被动探测融合、工控协议指纹识别、供应链资产关联分析 | 360 天相黑客视角资产收集、Quake 13X 城市场景测绘 | [[360-tianxiang-asset-threat-management]]、[[360-quake-city-asset-mapping-regulatory]] |
| **威胁检测分析** | 工业协议深度解析、OT 行为基线建模、多维沙箱（冰刃 ILSVM） | 全视之眼·0day 雷达捕获在野 0day、多引擎查杀勒索家族 | [[360-local-security-brain]]、[[360-industrial-internet-security-brain]]（全视检测分析引擎） |
| **智能研判溯源** | APT 画像库（40+ 境外组织）、MITRE ATT&CK 映射、攻击意图推理 | 神经元系统自动化关联分析、专家云人工深度溯源 | [[360-security-brain-ai-cloud-threat-intelligence]]、[[360-digital-security-wechat-archive-202009-202112]]（40+ APT 溯源实证） |
| **主动响应处置** | 欺骗防御（蜜罐/蜜标/云蜜标）、SOAR 编排、核晶热补丁 | 攻击欺骗防御系统五环节闭环、Windows 11 发布前 0day 热补丁 | [[360-attack-deception-defense-service]]、[[360-vulcan-team-vulnerability-research]]、[[360-local-security-brain]]（PrintNightmare/LockBit 2.0 检测） |
| **持续免疫进化** | 成熟度模型量化、入侵者模拟持续验证、紫队融合实战 | 网络安全能力成熟度模型四级定级、实战驱动方法论闭环 | [[360-cybersecurity-capability-maturity-model]]、[[360-practical-driven-cybersecurity-methodology]] |

---

## 标杆落地实证：从企业级到国家级的赋能版图

### 重点行业落地案例矩阵

| 行业领域 | 标杆客户/项目 | 核心交付成果 | 关联页面 |
|----------|---------------|--------------|----------|
| **工业制造** | 爱柯迪 5 号工厂（宁波）、苏州工业园区、天津市通信安全中心、鹤壁重点工业企业 | 工业防火墙/审计/无线感知三件套部署、省级态势感知平台、工控安全评估 | [[360-akeodi-industrial-internet-security-cooperation]]、[[360-industrial-internet-security-brain]]（五大案例）、[[360-nantian-strategic-cooperation-isc2021]]（城市/行业大脑建设） |
| **能源电力** | 国家能源单位、电网省级态势感知、智博会重庆馆智能制造沙盘 | IT/OT 融合安全监测、勒索攻击模拟演练、纵深防御体系 | [[360-industrial-internet-security-brain]]（电力行业落地、智博会实战演示）、[[360-security-awareness-ransomware]]（反勒索服务体系挽损数据） |
| **交通物流** | 车联网安全大脑（一汽/上研智联/奔驰/比亚迪）、WP.29 R155/ISO 21434 合规 | 车载入侵检测、V2X 安全、供应链漏洞管理、幻影攻击防御 | [[360-automotive-security-strategy]]（五大挑战、安全平权、230 亿研发投入）、[[360-shanghai-lingang-strategic-cooperation-2023]]（联合实验室） |
| **医疗卫生** | 南京鼓楼医院、天津医科大学总医院 | 全生命周期安全运营、事前/中/后闭环、医疗行业安全大脑 | [[360-medical-industry-security-brain]]、[[360-new-generation-mss-security-operations-service]]（MSS 三大标杆之一） |
| **金融金融** | 中国人民银行清算总中心、华夏银行、新疆利丰 | 全国态势感知系统、网络安全竞赛技术支撑、实战化运营 | [[360-financial-security-solution]]（央行优秀技术支撑单位）、[[360-local-security-brain]]（华夏银行/新疆利丰应急响应） |
| **城市政府** | 天津信创安全基地、贵阳国家大数据安全靶场、郑州国家网安产业基地、重庆/青岛/苏州/鹤壁 | 城市安全大脑、本地安全大脑、分布式国家级大脑体系 | [[360-city-security-group-three-brains]]、[[360-tianjin-xinchuang-security-base-project]]、[[360-yixing-digital-government-security-operations-case]] |

### 覆盖广度关键指标（截至 2021 年）

| 覆盖维度 | 覆盖率/规模 | 战略意义 |
|----------|-------------|----------|
| **中央部委** | 90%+ | 国家级顶层设计落地支撑 |
| **央企集团** | 72% | 关键基础设施运营主体安全赋能 |
| **大型金融机构** | 95% | 金融基础设施韧性构建核心力量 |
| **核心运营商** | 100% | 网络通信安全底座全域覆盖 |
| **中小企业** | 100 万+ | 普惠安全能力下沉、数字经济护航 |

> **关联页面**：[[360-local-security-brain]]（本地安全大脑技术全景与覆盖指标）、[[360-gov-enterprise-security-rebranding-2020]]（数字化安全领导者定位确立）、[[360-security-brain-alliance]]（安全大脑联盟生态共建）

---

## 交叉引用导航

### 核心事件专题页面
- [[360-digital-security-wechat-archive-202009-202112]] — 本页面，Colonial Pipeline 事件复盘与 Apple WebKit 0day 捕获双事件结构化沉淀
- [[360-security-awareness-ransomware]] — 勒索软件 APT 化演进五大趋势、Colonial Pipeline 与爱尔兰 HSE 双案例深度复盘、360 反勒索服务体系挽损数据
- [[critical-infrastructure-cyber-attack-trends]] — 关键基础设施成网战首选目标趋势研判、周鸿祎「网络战七大特征」、44 个境外 APT 组织渗透数据
- [[2021-revil-kaseya-vsa-supply-chain-attack]] — REvil 供应链勒索攻击对比：Kaseya VSA 三个 0day、超 1000 家企业受波及、7000 万美元创纪录赎金
- [[supply-chain-attack-fundamentals]] — 供应链攻击九大典型案例全景：Peviru/老豹/npm/RubyGems/FSB/Bitbucket/清洁公司/ThroughTek/REvil Kaseya

### Apple WebKit 零日漏洞与终端安全专题
- [[360-local-security-brain]] — 本地安全大脑技术全景：全视之眼·0day 雷达、冰刃 ILSVM、入侵者模拟、PrintNightmare/LockBit 2.0 实战检测
- [[360-vulcan-team-vulnerability-research]] — Vulcan 团队 Windows 11 发布前捕获提权 0day、核晶系统热补丁、「发现即防御」实录
- [[360-alpha-lab-chrome-vulnerability-hunting-blackhat2021]] — Alpha Lab Chrome 漏洞挖掘方法论：模式匹配发现 24 个漏洞、11 个 CVE、天府杯 2020 攻破 Chrome 沙箱
- [[360-bingblade-lab-hyperv-mobiusband-blackhat2021]] — 冰刃实验室 Hyper-V 逃逸三连 RCE、微软史上最高 20 万奖励、Black Hat USA 2021 演示
- [[360-alpha-lab-typhoon-mangkhut-android-root-exploit-chain]] — Alpha Lab「飓风山竹」Android ROOT 利用链、Pwnie Awards 双项提名、Binder 漏洞 CVE-2020-0423
- [[360-cert-wechat-archive-201408-202303]] — 360-CERT 历年获国际主流厂商致谢全纪录：苹果/微软/思科/英特尔等官方认证

### 数字安全能力体系核心页面
- [[360-new-generation-security-capability-framework]] — 新一代安全能力框架全景：三大安全能力、三化六防、七大框架二十大基建、主动弹性体系化落地、RSAC 2021 弹性主题深度融合
- [[360-practical-driven-cybersecurity-methodology]] — 实战驱动网络安全方法论：安全能力公式、全景攻防知识图谱、紫队融合、MITRE ATT&CK 云矩阵、Don Murdoch 入侵者模拟
- [[360-cybersecurity-capability-maturity-model]] — 网络安全能力成熟度模型：四级定级、23/83/99/222 量化体系、入侵者模拟持续验证、90%+ 部委落地评估
- [[360-security-brain-ai-cloud-threat-intelligence]] — 360 安全大脑 AI 云架构：2EB+ 大数据、四朵云、威胁情报云、国家级反制叙事背书、Splunk 收购 TruSTAR 外部验证

### 工业互联网安全专项页面
- [[360-industrial-internet-security-brain]] — 工业互联网安全大脑深度沉淀：双轨策略、五层防护、250 亿样本/22 万亿日志/80 亿恶意域名/2EB 数据、六大标杆、RSAC 2021 IBM 专家 IT/OT 融合观点、Colonial Pipeline 案例论述
- [[360-akeodi-industrial-internet-security-cooperation]] — 爱柯迪战略合作全纪录：5G+工业互联网融合场景、工业防火墙/审计/无线感知三大组件、宁波移动协同新模式
- [[360-dongfang-guoxin-strategic-cooperation-isc2021]] — 东方国信共建工业互联网与大数据安全研究中心：工业大数据平台安全体系、数据全生命周期治理
- [[360-national-industrial-info-security-dev-center-strategic-cooperation]] — 国家工业信息安全发展研究中心六大方向合作：信创/工业互联网/车联网/城市大脑/商用密码/人才培养

### 基础设施与城市级落地页面
- [[360-city-security-group-three-brains]] — 城市安全大脑战略版图：分布式国家级大脑、三大赋能平台六大能力中心、九大基建群、六城标杆、贵阳靶场/警企反诈/全息地图/智慧水务四大成果
- [[360-tianjin-xinchuang-security-base-project]] — 天津信创安全基地：10.07 亿元、1+1+1+3 模式、WIC 2021 领导视察、全息地图可视化、44 个境外犯罪组织捕获
- [[360-yixing-digital-government-security-operations-case]] — 宜兴数字政府安全运营：城市安全大脑运营中心、SOAR/AES 闭环、江苏省优秀实践案例
- [[360-quake-city-asset-mapping-regulatory]] — Quake 网络空间测绘赋能城市数字孪生 13X 场景、360城市星图发布、测绘云本地化场景输出

### 威胁情报与实战验证页面
- [[defend-forward-threat-intelligence-sharing-strategy]] — 向前防御战略演进、OODA 循环/痛苦金字塔模型、美方情报共享三大错误假设深度复盘
- [[360-cert-wechat-archive-201408-202303]] — 360-CERT 月报系列：APT-C-09/54/48 活动、LockFile 等勒索新家族、移动隐私窃取地域分布
- [[mitre-shield-active-defense-framework-analysis]] — MITRE Shield 主动防御框架：8大战术/34技术、ATT&CK映射84.7%、五阶段演进模型、360实战化落地
- [[isc-2021-cyber-range-forum]] — ISC 2021靶场论坛：威胁情报共享、欺骗防御、量子通信、虚拟靶场、360新一代攻防靶场平台

### 生态合作与标准建设页面
- [[360-security-brain-alliance]] — 360 安全大脑联盟：ISC 2021 成立、创始成员、1+2+3 开放体系、20 项权益、同路人计划分级授权
- [[360-hillstone-strategic-cooperation-isc2021]] — 山石网科战略合作：IOC/IP 情报接入、产品技术互补、安全大脑协同、可持续安全运营
- [[360-bugcloud-vulnerability-response-platform]] — 国内首个开源漏洞响应平台：高危占比 98%、赏金 2600 万+、覆盖百余政企、《网络产品安全漏洞管理规定》落地
- [[network-product-vulnerability-management-regulations-2023]] — 工信部/网信办/公安部联合发布漏洞管理规定：响应平台规范、白帽子生态准入、协同披露机制

---

## 版本历史

| 版本 | 日期 | 维护人 | 变更摘要 |
|------|------|--------|----------|
| 2.0 | 2026-11-29 | 知识库策展人 | **重大更新**：新增 2021年4月核心文章「360安全大脑独家捕获苹果三枚在野WebKit零日漏洞（CVE-2021-30661/30665/30666）及应急响应全纪录」完整结构化沉淀。新增：三枚漏洞技术深度解析表、攻击链完整复现流程图、360应急响应与产品侧防御体系详解、360高级威胁研究院战果与战略定位、终端安全零日捕获能力国家级实证指标。补充交叉引用导航中的 Apple WebKit 零日漏洞与终端安全专题板块（含 360-Local-Security-Brain、Vulcan团队、Alpha Lab、冰刃实验室、360-CERT 历年厂商致谢等关联页）。更新 frontmatter tags 与 date 字段反映最早文章时间（2021-04-26）。 |
| 1.0 | 2026-01-15 | 知识库策展人 | 初始化创建：结构化沉淀 Colonial Pipeline 事件复盘、周鸿祎两会三大建议映射、360 数字安全能力体系核心架构（感知/研判/响应三大能力、双轨策略、五层防护）、标杆落地实证矩阵（六大行业、覆盖指标）、全交叉引用导航（含 RSAC 2021、工业安全、城市大脑、威胁情报、生态合作等专题页） |

---

## 原文来源

- 360数字安全微信公众号，《苹果用户注意！360独家捕获Apple在野0day高危漏洞，系统升级刻不容缓！》，2021-04 发布，原文链接：http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247514654&idx=1&sn=ddc212c0526e94969704797b475e655e
- 360数字安全微信公众号，《反思：美国最大燃油运输管道商遭勒索攻击，如何构建关键基础设施安全防线？》，2021-05 发布，原文链接：http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247514662&idx=1&sn=3fcf0644bf67e56d8584bc6fa310e376
- 来源归档标识：`360数字安全-202009-202112_074`、`360数字安全-202009-202112_227`、`360数字安全-202009-202112_233` (内部编号)

## 来源

- [360数字安全-202009-202112_234](../sources/360数字安全-202009-202112_234.md)
