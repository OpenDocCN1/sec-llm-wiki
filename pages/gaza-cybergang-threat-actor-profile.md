---
title: Gaza Cybergang 威胁行为体画像
description: 加沙黑客军团（Gaza Cybergang）自2012年持续活跃的APT组织画像，记录其攻击目标（政府实体、使馆、石油天然气、媒体、政要）、核心TTPs（鱼叉式钓鱼、宏病毒Office附件、恶意链接）、与耶路撒冷电子军队（JEArmy）的关联及社交媒体据点分布，及2020年针对以色列水利SCADA系统的攻击行动。
category: ai-security
tags:
- APT
- Gaza Cybergang
- 加沙黑客军团
- JEArmy
- 耶路撒冷电子军队
- 鱼叉式钓鱼
- SCADA
- 关键基础设施攻击
- 威胁情报
- 地缘政治网络战
date: '2025-01-20'
updated: '2026-11-23'
---

## 概述

**Gaza Cybergang**（加沙黑客军团，又称 Gaza 电子犯罪团伙）是一个自 **2012 年** 起持续活跃的高级持续性威胁（APT）组织，自 **2015 年第二季度** 起攻击活动显著加剧。该组织主要针对中东地区的政府实体、外交使馆、石油天然气行业、媒体新闻机构及政要外交官实施定向攻击，典型手法为结合高级社会工程学的鱼叉式钓鱼邮件，载荷为含宏病毒的 Office 附件或恶意链接。

安全厂商调查将其与 **耶路撒冷电子军队（JEArmy，Jerusalem Electronic Army）** 存在关联，后者在 Facebook、Instagram、WhatsApp、Twitter、Telegram 等主流社交平台均设有据点，并公开发布攻击成果截图。2020 年 4 月，以色列国家网络局（INCD）、计算机应急小组（CERT）及水务局联合披露，全国水利设施 SCADA 系统遭受协同攻击，疑似由该组织发动，属地缘政治博弈下的关键基础设施渗透行动。

> **关联阅读**：[[critical-infrastructure-cyber-attack-trends]] 记录了以色列水利设施 SCADA 攻击事件、加沙黑客军团归因及地缘政治网络战趋势；[[syrian-electorian-army-golden-rat-papapanda-apt]] 对比了叙利亚电子军（SEA）及其 APT 分支的移动端 RAT 与水坑攻击手法。

---

## 历史时间线

| 时间节点 | 事件描述 |
|----------|----------|
| **2012 年** | 组织首次被观测到活跃，初期攻击目标集中于巴勒斯坦及周边地区的政府、媒体实体。 |
| **2015 年 Q2** | 攻击频次与复杂度显著上升，目标扩展至石油天然气、外交使团、高价值政要。 |
| **2015–2019 年** | 持续开展针对中东地区政府、能源、媒体的鱼叉式钓鱼活动，积累大量情报资产。 |
| **2020 年 4 月 17–18 日** | 以色列全国水利设施（污水处理厂、泵站、污水处理设施）SCADA 系统遭协同攻击，INCD 发布安全警报要求立即更改控制系统密码、减少互联网暴露面、更新控制器固件。 |
| **2020 年 4 月 23 日** | 以色列 CERT 与水务局跟进发布预警，强调 SCADA 已成黑客组织重点目标，需提高警惕。攻击未造成设施运营实质影响。 |
| **2020 年后** | 组织活动持续被威胁情报平台跟踪，社交媒体据点（JEArmy）仍发布攻击截图，显示持续运作能力。 |

---

## 攻击目标画像

| 目标类别 | 典型实体 | 战略价值 |
|----------|----------|----------|
| **政府实体** | 各部委、地方行政机关、公共事业管理局 | 获取政策文件、人事档案、基础设施拓扑 |
| **外交使馆** | 驻外使领馆、领事业务系统 | 情报收集、外交通讯监控、人员行踪追踪 |
| **石油天然气** | 国有能源公司、管网运营商、炼化厂 SCADA | 工控系统侦察、物理破坏预置、勒索谈判筹码 |
| **媒体/新闻出版** | 国家通讯社、主流报刊、广播电视台 | 叙事影响力操控、虚假信息投放、记者通讯录窃取 |
| **政要/外交官** | 部长级官员、议会议员、高级外交官 | 个人隐私勒索、社交网络渗透、决策圈情报获取 |

> **防御侧写**：上述目标均属 **关键信息基础设施（CII）** 范畴，建议参考 [[beijing-new-infrastructure-security-plan-2020]]、[[industrial-internet-security-risk-framework]]、[[360-industrial-internet-security-brain]] 落实等保 2.0、工控安全分级分类、态势感知与主动防御体系。

---

## 核心 TTPs（战术、技术与流程）

### 初始访问：鱼叉式钓鱼
- **邮件伪造**：冒充政府公文、能源招标、媒体采访邀请、外交照会等高可信度诱饵。
- **社会工程**：利用 OSINT 收集目标人员关系、行程、项目关键词，定制化邮件内容，绕过安全意识培训。
- **载荷投递**：
  - **宏病毒 Office 附件**（.doc/.docm/.xls/.xlsm）：文档打开诱导启用宏，释放下载器或直接执行 Shellcode。
  - **恶意链接**：缩短 URL 或合法云存储（OneDrive、Google Drive）托管恶意文件，诱导凭证输入或驱动下载。

### 执行与持久化
- **宏/VBA 脚本**：`AutoOpen`、`Document_Open` 触发，调用 `WScript.Shell`、`PowerShell`、`MSHTA` 下载二阶段载荷。
- **计划任务/注册表 Run Key**：实现用户级/系统级持久化。
- **合法二进制滥用（LOLBins）**：`certutil`、`bitsadmin`、`regsvr32`、`mshta` 绕过应用白名单。

### 横向移动与凭证窃取
- **凭证导出**：`Mimikatz`、`LaZagne`、浏览器凭证存储读取、VPN/RDP 凭证收集。
- **Pass-the-Hash / Pass-the-Ticket**：利用域控 NTLM/Kerberos 凭证横向展开。
- **工控网络跳板**：从 IT 网络通过双网卡主机、VPN 网关、远程维护通道进入 OT 网段，定位 SCADA/HMI/历史服务器。

### 效果行动
- **SCADA 侵入**：修改水泵/阀门设定值、篡改历史数据、植入逻辑炸弹（特定时间/条件触发物理破坏）。
- **数据窃取**：压缩加密后通过 DNS 隧道、HTTPS C2、社交媒体私信信道外泄。
- **心理战/影响力操作**：通过 JEArmy 社交媒体账号发布攻击截图、内部文档，制造恐慌、干扰决策。

> **检测建议**：部署邮件沙箱宏行为分析、EDR 监控 Office 子进程异常、网络流量分析（NDR）识别 C2 信标、OT 网络深度包检测（DPI）捕获 Modbus/TCP、DNP3、S7comm 异常指令。参考 [[360-attack-defense-strategy-cyber-range]] 实战化演练方法论、[[360-real-combat-exercise-case-study]] 红蓝对抗案例。

---

## 基础设施与工具集

| 组件 | 说明 |
|------|------|
| **C2 域名/服务器** | 频繁更换，常使用动态 DNS（No-IP、DuckDNS）、合法云厂商（AWS、Azure、DigitalOcean）实例，隐藏真实归属。 |
| **恶意文档生成器** | 疑似使用商业化武器化框架（如 **Cobalt Strike** Artifact Kit、**Metasploit** Office 宏模块、**MacroPack**）快速产出变种。 |
| **远控后门** | 定制化 RAT（支持文件管理、键盘记录、屏幕监控、音频窃听、USB 传播），签名混淆、加密通讯。 |
| **凭证工具** | `Mimikatz`、`SharpDump`、`LaZagne`、浏览器解密脚本。 |
| **工控专用模块** | 针对 Siemens S7、Schneider Modbus、Rockwell EtherNet/IP 协议的侦察/指令注入脚本（疑似二次开发或引用开源工具如 `PLCScan`、`ICS-Exploit-Framework`）。 |

> **威胁情报关联**：可通过 [[360-quake-jarm-tls-fingerprinting]]、[[cobalt-strike-team-server-quake-scanning]] 利用 360 Quake 网络空间测绘识别 Cobalt Strike Team Server 指纹、JARM TLS 指纹，回溯历史解析记录发现关联基础设施；结合 [[360-security-brain-ai-cloud-threat-intelligence]] 威胁情报云生产 IOC 关联图谱。

---

## 归因与关联组织：JEArmy（耶路撒冷电子军队）

| 维度 | 说明 |
|------|------|
| **组织性质** | 伊斯兰黑客行动主义/准军事化网络组织，公开宣称支持巴勒斯坦事业，反以色列、反西方。 |
| **社交媒体据点** | **Facebook**、**Instagram**、**WhatsApp**、**Twitter (X)**、**Telegram** —— 发布攻击成果截图、内部文档、招募声明、技术教程。 |
| **与 Gaza Cybergang 关系** | 安全厂商研判为**同一实体的不同对外人设**，或 Gaza Cyergang 为核心技术单元，JEArmy 为宣传/招募/情报收集前端。两者共享目标库、武器库、C2 基础设施。 |
| **活动特征** | 高调宣示、心理战导向强、技术深度中等偏上（擅长社会工程与 Web 应用攻击，工控渗透能力近年快速补强）。 |

> **对比参考**：[[syrian-electronic-army-golden-rat-papapanda-apt]] 分析叙利亚电子军（SEA）及其 APT-C-27/APT-C-37 分支的移动端 RAT、水坑攻击与实战军事配合模式，二者在「黑客行动主义+国家意志代理」定位上高度相似。

---

## 典型战役：2020 年以色列水利 SCADA 攻击

### 攻击链复盘
```mermaid
graph LR
    A[情报收集: 水务局组织架构/供应商/维护门户] --> B[武器化: 定制钓鱼邮件+宏文档/恶意链接]
    B --> C[投递: 目标人员邮箱/社交媒体私信]
    C --> D[利用: 启用宏/点击链接 -> 下载 Loader]
    D --> E[安装: 远控后门+持久化]
    E --> F[横向: 凭证窃取 -> VPN/跳板机 -> OT 网段]
    F --> G[侦察: SCADA 拓扑/设备型号/固件版本/默认口令]
    G --> H[效果: 篡改泵站逻辑/植入逻辑炸弹/外泄配置文件]
    H --> I[宣示: JEArmy 社媒发布截图/声明]
```

### 影响评估
- **直接影响**：攻击被及时发现并阻断，**未造成供水中断、水质异常或设备物理损坏**。
- **战略影响**：暴露关键基础设施互联网暴露面过大、OT 网络边界防护薄弱、应急响应机制尚需磨合；推动以色列 INCD 发布全国性加固指令，加速 OT 安全合规进程。
- **地缘信号**：发生于以色列吞并约旦河西岸计划推进、戈兰高地与叙交火、空袭叙利亚 T-4 基地（伊朗目标）的军事紧张期，**网络攻击作为非动能报复/干扰手段的典型案例**。

> **纵深防御参考**：[[360-city-security-group-three-brains]] 城市安全大脑在社区防盗/养老看护场景的落地、[[5g-mobile-communication-security-challenges]] 5G 关键基础设施安全挑战、[[satellite-communication-security-threats-analysis]] 卫星通信链路安全、[[comtech-modem-edmac-replay-attack]] 卫星调制解调器重放攻击、[[iiot-smart-factory-lateral-movement-case-study]] IT/OT 横向移动实证。

---

## 地缘政治与战略意图研判

| 维度 | 分析 |
|------|------|
| **战略目标** | 1) 通过关键基础设施渗透制造社会恐慌、削弱政府公信力；2) 为实体军事行动创造窗口期（分散应急资源）；3) 积累工控资产图谱，为未来破坏性攻击预置立足点。 |
| **国家代理嫌疑** | 技术复杂度、持续运作资源、目标选择高度一致性指向**国家级资助或默许**；与哈马斯、伊斯兰圣战组织、伊朗网络力量（APT33/APT34/APT35 等）存在人员/技术/情报共享可能。 |
| **协同态势** | 近年观测到与 **伊朗 APT 体系（APT33/Elfin、APT34/OilRig、APT35/Charming Kitten）**、**叙利亚电子军（SEA/APT-C-27/37）**、**Gamaredon（俄乌冲突）** 在工控侦察工具、钓鱼模板、C2 基础设施上存在重叠，形成「反以/反西方」松散技术联盟。 |

> **关联组织画像**：[[apt33-elfin-iranian-apt-ics-targeting]]、[[zerocleare-wiper-malware-apt34]]、[[gamaredon-apt-ukraine-targeting]]、[[syrian-electronic-army-golden-rat-papapanda-apt]]、[[north-korea-apt-operations-south-korea]]、[[lotus-blossom-apt-group]]、[[apt-c-08-mobile-attack-analysis]]、[[darkhotel-apt-c-06-group-profile]]、[[golden-eagle-apt-c-34]]、[[apt-c-42-wellmess-magic-mouse]]、[[sowbug-apt-group-felismus-malware-analysis]]。

---

## 检测与防御建议

### 网络边界与邮件安全
1. **邮件网关**：启用宏脚本沙箱执行、URL 实时信誉查询、发件人 DMARC/SPF/DKIM 严格校验、异常附件类型拦截。
2. **威胁情报订阅**：接入商业/开源 IOC（C2 域名/IP、文件哈希、钓鱼模板特征），实时下发封锁策略。
3. **安全意识训练**：针对高价值人员（政要、工控工程师、外联办）开展实战化钓鱼演练，建立「报告可疑邮件零门槛」流程。

### 端点与身份防护
1. **EDR/XDR 部署**：全覆盖 IT 与 OT 终端（兼容老旧 Windows/XP/7/Server 2008），策略含 Office 子进程拦截、PowerShell 受限模式、凭证访问监控。
2. **特权访问管理（PAM）**：工控工程师、远程维护账号实施**即时提权、全程审计、会话录像**，禁用共享账号与默认口令。
3. **多因子认证（MFA）**：VPN、远程桌面、Web 管理后台、云控制台强制 MFA，杜绝单因子暴露。

### OT 网络纵深防御
1. **逻辑隔离**：IT/OT 网络**物理或逻辑严格分段**，单向导入数据（数据二极管/安全网关），禁止直接互访。
2. **工控协议深度检测**：部署 OT 专用 NDR/IDS，解析 Modbus/DNP3/S7comm/OPC UA，建立指令基线，告警异常写寄存器、强制输出、固件下载指令。
3. **资产测绘与漏洞管理**：定期运行 [[360-quake-jarm-tls-fingerprinting]]、[[360-quake-search-syntax-usage-tips]] 等网络空间测绘能力，发现互联网暴露的 PLC/HMI/SCADA Web 界面、远程维护端口；结合 [[cve-2020-5902-f5-big-ip-rce]]、[[cve-2020-6081-codesys-softplc-rce]] 等工控组件漏洞情报，优先修补高危暴露面。

### 应急响应与实战演练
1. **专项预案**：编制「工控勒索/破坏/数据窃取」分类预案，明确物理停机授权流程、备用人工操作程序、供水/供电保障预案。
2. **实战化红蓝对抗**：参考 [[360-attack-defense-strategy-cyber-range]]、[[360-real-combat-exercise-case-study]]、[[xctf-2019-finals-chongqing]]、[[diaoyucheng-cup-2020-cybersecurity-competition]]、[[fifth-space-intelligent-security-competition-2020]] 组织常态化实网攻防演练，引入工控仿真靶场（如 [[360-industrial-internet-security-brain]] 仿真沙盘），验证检测规则与响应时效。
3. **威胁狩猎**：建立以 ATT&CK 为基线的假设驱动狩猎流程，重点猎捕 `T1566.001`（鱼叉式钓鱼附件）、`T1059.005`（VBA）、`T1021.004`（Pass-the-Hash）、`T0866`（工控设备重编程）等技术。

---

## 交叉引用索引

| 知识页 | 关联说明 |
|--------|----------|
| [[critical-infrastructure-cyber-attack-trends]] | 以色列水利 SCADA 攻击首披露、加沙黑客军团归因、地缘政治网络战趋势综述 |
| [[syrian-electronic-army-golden-rat-papapanda-apt]] | 叙利亚电子军及 APT-C-27/37 移动端 RAT 与水坑攻击对比 |
| [[apt33-elfin-iranian-apt-ics-targeting]] | 伊朗 APT33 针对工控供应链的密码喷洒与横向移动 |
| [[zerocleare-wiper-malware-apt34]] | 伊朗 APT34 ZeroCleare 破坏性擦除恶意软件技术细节 |
| [[gamaredon-apt-ukraine-targeting]] | 俄乌冲突中 Gamaredon 武器化文档模板注入与动态 DNS C2 |
| [[360-industrial-internet-security-brain]] | 360 工业互联网安全大脑、6个1能力框架、ISC 2020 六大支柱方法论 |
| [[industrial-internet-security-risk-framework]] | 工业互联网五层次风险管理框架（可信/安全/可控/可对抗/可存活） |
| [[360-attack-defense-strategy-cyber-range]] | 360「知立打」战略、实网攻防靶场、训打评防控五维体系 |
| [[360-real-combat-exercise-case-study]] | 360 实网攻防演习全过程、蜜罐诱捕、本地安全大脑日志关联分析 |
| [[360-quake-jarm-tls-fingerprinting]] | 360 Quake JARM TLS 指纹识别 Cobalt Strike 等 C2 基础设施 |
| [[cobalt-strike-team-server-quake-scanning]] | Cobalt Strike Team Server 协议逆向指纹与会话表提取溯源 |
| [[360-security-brain-ai-cloud-threat-intelligence]] | 360 安全大脑威胁情报云、知识图谱、Anubis MaaS 溯源案例 |
| [[beijing-new-infrastructure-security-plan-2020]] | 北京新基建可信安全基础设施三大行动与 360 安全大脑对标 |
| [[5g-mobile-communication-security-challenges]] | 5G 关键基础设施 GTP 协议漏洞、数据泄露、物理世界风险 |
| [[satellite-communication-security-threats-analysis]] | 卫星通信数据裸奔、EDMAC 重放攻击、BlockStream 比特币卫星 CVE-2019-9690 |
| [[comtech-modem-edmac-replay-attack]] | Comtech 调制解调器 EDMAC 远程控制设计缺陷与重放攻击 |
| [[iiot-smart-factory-lateral-movement-case-study]] | IIoT 环境 IT/OT 横向移动实证：恶意设备+HMI 漏洞跨边界 |
| [[russia-georgia-cyber-conflict-case-study-2008-2019]] | 俄格冲突网络攻击演变：供应链渗透导致 1.5 万站点沦陷 |
| [[us-iran-cyber-operations-2019]] | 美伊 2019 两次秘密网络行动：摧毁伊朗革命卫队数据库、打击宣传能力 |
| [[360-city-security-group-three-brains]] | 360 三大安全大脑（国家级/城市/家庭）架构与落地案例 |
| [[tianjin-anti-fraud-center-achievements]] | 天津反诈中心战果、反诈号地铁专列、360 猎网平台协同 |
| [[360-liewang-platform-cybercrime-investigation]] | 360 猎网平台数字破冰专项、警企民协同打击电诈全链路 |
| [[sha-zhu-pan-fraud-analysis]] | 杀猪盘全链路作案手法、四大分工架构、360 猎网溯源实战 |
| [[daily-security-digest-20191118]] | 沙特阿美 IPO、NFC 芯片、SIM 卡交换等 2019.11.18 安全快讯 |
| [[2019-cybersecurity-year-review]] | 2019 年度十大事件：沙特阿美无人机袭击引发美伊网络对抗 |
| [[anubis-banking-trojan-maas-ecosystem]] | Anubis 银行木马 MaaS 生态：构建站、免杀、钓鱼页工业化、Bitbucket 滥用 |
| [[ginp-android-banking-malware-analysis]] | Ginp/Anubis 移动端银行木马演进、覆盖攻击、木马制作网站降低门槛 |

---

## 小结

Gaza Cybergang（加沙黑客军团）是一个**长期驻留、持续进化、具备工控渗透能力**的区域性 APT 组织，其核心特征为：

1. **目标明确聚焦**：政府、外交、能源、媒体、政要 —— 高价值情报与关键基础设施双轨并行。
2. **手法务实有效**：鱼叉式钓鱼+宏病毒/恶意链接为主，辅以高级社会工程，投入产出比高，难以被传统特征库完全覆盖。
3. **宣战声势造势**：配合 JEArmy 社交媒体矩阵放大攻击心理效果，服务于地缘政治博弈的认知战需求。
4. **工控能力补强快**：2020 年水利 SCADA 攻击显示其已具备从 IT 跳板进入 OT、侦察工控拓扑、下达物理影响指令的完整攻击链条。

防御侧需**从「防病毒」转向「防对抗」**：以资产测绘、边界收敛、身份零信任、OT 协议深度检测、实战化演练为五大支柱，构建「看得见、守得住、反得打」的关键基础设施主动防御体系。

## 来源

- [360数字安全-202001-202009_184](../sources/360数字安全-202001-202009_184.md)
