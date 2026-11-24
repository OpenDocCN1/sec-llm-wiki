---
title: 360疫情期间网络安全防护全景指南
description: 360集团发布的疫情期间网络安全防护全景指南，面向公众、企业、一线单位三大群体给出分层防范建议，覆盖谣言识别、远程办公安全、APT防御、关键业务连续性及舆情管控
category: ai-security
tags:
- 360
- 疫情网络安全
- 远程办公安全
- APT防御
- 业务连续性
- 舆情监测
- 网络安全意识
- 360安全大脑
- 360网络安全大学
- 百城战疫
date: 2020-02-01
updated: '2026-11-25'
---
# 360疫情期间网络安全防护全景指南

## 概述

2020年初新冠疫情爆发，全国响应"宅家办公"号召，远程办公、在线教育、网络购物需求剧增。与此同时，不法分子利用疫情实施网络诈骗、传播谣言、窃取个人信息，甚至针对医疗、公安、政府等一线单位发动APT定向攻击。**360集团**基于自身人工智能、安全大数据及安全专家等关键技术能力，发起"[[360-city-security-group-three-brains|百城战疫]]"活动，并联合[[360-network-security-university-talent-cultivation|360网络安全大学]]上线[[360-cyberspace-security-education-cloud-platform|360网络空间安全教育云平台]]，推出《打赢网络疫情防控阻击战》系列微课，面向**公众、企业、一线单位**三大群体给出分层防范建议。

> 原文发布于360数字安全微信公众号，属于[[360-digital-security-wechat-archive-202001-202009|2020年1-9月文章归档]]范畴，与同期[[covid19-pandemic-fraud-schemes|疫情主题APT攻击防护]]、[[remote-work-security-covid19-20200210|远程办公安全实战]]、[[360-2020-h1-pc-threat-top10|2020上半年PC端威胁十大趋势]]等内容形成交叉引用知识体系。

---

## 一、 公众网络安全防护指南

### 核心威胁场景
- **疫情谣言传播**：通过网站、即时通讯、社群、视频媒体扩散虚假信息
- **疫情主题诈骗**：虚假销售口罩、防护服、假特效药，冒充医疗机构/红十字会募捐
- **远程办公/学习风险**：钓鱼邮件、恶意会议链接、账号凭证窃取

### 360防范建议（"三不一识别"）

| 维度 | 具体措施 |
|------|----------|
| **态度** | **不信谣、不传谣、不造谣** |
| **方法** | 掌握权威信息获取渠道（官方卫健委、权威媒体、[[360-liewang-platform-cybercrime-investigation|360猎网平台]]反诈预警） |
| **意识** | 认清造谣传谣需承担法律责任（《刑法修正案九》相关条款） |
| **识别** | 学会甄别[[pandemic-fraud-fake-epidemic-supplies|防疫物资诈骗六大典型手法]]、[[315-security-exposures|电信诈骗受害者画像与话术演进]] |

> 关联知识：[[social-engineering-attack-techniques|社会工程学攻击手法库]]中已收录疫情题材钓鱼、冒充熟人/权威身份、短信钓鱼等九大场景威胁情报。

---

## 二、 企业网络安全防护指南

### 核心威胁面
- **VPN/远程接入暴露面扩大**：弱口令、未打补丁、缺乏双因子认证
- **办公文档分发风险**：宏病毒、恶意模板、供应链投毒
- **APT定向攻击激增**：利用疫情主题鱼叉邮件、水坑攻击、0day漏洞
- **业务连续性挑战**：关键系统单点故障、数据备份缺失、应急预案缺位

### 360分层防护建议

#### 保障业务连续性
- 制定/演练**业务连续性计划 (BCP)**，明确RTO/RPO指标
- 关键系统部署**多活/容灾架构**，核心数据异地多副本备份
- 建立**应急响应流程**：监测→研判→处置→复盘闭环

#### 强化网络安全管理
- **VPN/远程接入硬化**：强制MFA、证书认证、最小权限、会话超时、全流量日志审计
- **终端统一管控**：[[360-security-guard-lateral-movement-protection|横向渗透防护]]、EDR部署、资产基线核查
- **零信任架构落地**：参考[[360-connect-cloud-ecosystem-strategy|连接云生态战略]]、SDP/软件定义边界、[[remote-work-security-covid19-20200210|360远程云盾甲/移动办公金钟罩]]双引擎方案

#### 数据全生命周期保护
- **文件加密管理**：敏感文档强制加密、水印溯源、外发审批
- **存储介质管控**：禁止私人网盘/U盘存储业务数据、NAS访问控制
- **通讯工具安全**：禁用非授权IM传输敏感信息、会议录制权限管控

#### 安全宣贯与意识培训
- 订阅[[360-cyberspace-security-education-cloud-platform|360网络空间安全教育云平台]]《打赢网络疫情防控阻击战》微课系列
- 定期发送钓鱼演练邮件、通报典型案例（如[[wannaren-ransomware-analysis|WannaRen勒索病毒]]、[[sidewinder-apt-android-exploitation-cve-2019-2215|SideWinder APT利用Android 0day]]）
- 建立**安全事件上报奖励机制**，鼓励员工报告可疑邮件/异常行为

> 实战参考：[[isc2020-emergency-response-security-operations-forum|ISC 2020应急响应与安全运营论坛]]、[[isc2021-360soc-security-operations|360 SOC实战运营体系]]、[[360-real-combat-exercise-case-study|实网攻防演习案例]]。

---

## 三、 一线单位（医疗/公安/交通/政府）网络安全防护指南

### 核心资产与风险
| 单位类型 | 核心系统 | 主要风险 |
|----------|----------|----------|
| 医疗部门 | 病患信息系统、HIS/EMR、远程会诊平台 | 患者隐私泄露、医疗服务中断、勒索软件加密病历 |
| 公安部门 | 对外发布平台、指挥调度、人口库 | 舆情失控、警情数据被窃、指挥链路被劫持 |
| 交通运输 | 协同指挥、防疫通行码、物流调度 | 通行码伪造、物流中断、关键基础设施瘫痪 |
| 各级政府 | 信息公开平台、政务云、视频会商 | 虚假通告发布、内网横向渗透、APT长期潜伏 |

### 360针对性防护建议

#### 关键业务系统业务连续性（最高优先级）
- **分级分类保护**：按等保2.0定级，核心系统达到三级/四级要求
- **实战化攻防演练**：引入[[360-attack-defense-strategy-cyber-range|知立打战略]]、[[360-cybersecurity-competition-platform|实网攻防靶场]]、红蓝对抗常态化
- **安全运营中心 (SOC) 建设**：接入[[360-local-security-brain|本地安全大脑]]、[[360-security-brain-bigdata-cloud|威胁情报云]]、[[360-zhouhe-huoan-platforms|宙合NDR/虎安EDR]]，实现7×24小时监测响应

#### 疫情机密信息严格保护
- **数据分级分类**：疫情上报数据、流调轨迹、核酸检测结果定为**核心机密**
- **全链路加密**：传输层TLS 1.3+国密、存储层透明加密、使用层水印/DRM
- **最小权限访问**：基于角色的访问控制 (RBAC) + 属性基访问控制 (ABAC)，操作全审计
- **物理与环境安全**：机房准入双人双锁、介质销毁留痕、供应链设备可信验证

#### 舆情实时监测与处置
- **全网监测**：接入[[360-quake-extended-threat-intelligence-application|360 Quake攻击面管理]]、社交媒体/短视频/论坛/境外媒体监测
- **分级预警机制**：
  - L1（一般）：负面舆情苗头，属地网信办/宣传部研判回应
  - L2（较大）：跨区域传播，市级联动辟谣+平台压降
  - L3（严重）：引发群体性事件/国际关注，省/国家级统一发声
- **证据固化取证**：区块链存证、电子证据链完整性保障

#### 定向攻击 (APT) 防范
- **威胁情报驱动**：订阅[[360-security-brain-ai-cloud-threat-intelligence|360安全大脑威胁情报]]、[[cisa-ncsc-joint-alert-covid19-2020|CISA/NCSC联合预警]]、[[darkhotel-apt-c-06-group-profile|Darkhotel/APT-C-06]]、[[apt-c-42-wellmess-magic-mouse|APT-C-42 WellMess]]等组织IoC/TTPs
- **主动防御体系**：
  - **蜜罐/蜜标部署**：[[360-attack-deception-defense-service|攻击欺骗防御服务]]，诱捕侦察/横向移动行为
  - **流量行为分析 (NDR)**：加密流量可视化、异常C2通信检测、隧道协议识别
  - **终端检测响应 (EDR)**：内存马、无文件攻击、凭证导出、横向移动全链路捕获
- **应急响应预案**：APT专项处置流程——封禁溯源→范围界定→清理加固→复盘报告

> 案例佐证：[[sangfor-vpn-update-hijack-darkhotel-2020|深信服VPN供应链劫持投放Thinmon后门]]、[[ramsay-malware-airgap-framework|Ramsay气隙跳跃框架]]、[[360-real-combat-exercise-case-study|2020两会/进博会安保实战]]。

---

## 四、 360支撑体系与生态协同

### 360安全大脑核心能力
- **数据规模**：250亿+样本、22万亿+日志、80亿+恶意域名、2EB+安全大数据（[[360-security-brain-bigdata-cloud|大数据云架构]]）
- **四朵云架构**：AI云、专家云、威胁情报云、大数据云（[[360-security-brain-expert-cloud|专家云]]、[[360-security-brain-ai-cloud-threat-intelligence|威胁情报云]]）
- **神经元系统**：感知器、漏洞众包、实战靶场、安全大数据、知识库、高级攻防专家（[[360-new-generation-security-capability-framework|新一代安全能力框架]]）

### 360网络安全大学与教育云平台
- **平台定位**：集教学、实训、竞赛、测评、认证、人才对接为一体的"网络空间安全教学航母"
- **疫情专题课程**：《打赢网络疫情防控阻击战》系列微课（含微课10《疫情电信诈骗三大典型手法及防范》、微课11《新型冠状病毒疫情网络定向攻击防护措施》——即本指南核心来源、微课12《从口罩中看舆情应对措施》）
- **生态合作**：1+X证书制度、产学合作协同育人、工控安全实验系统切入新工科（[[360-network-security-university-talent-cultivation|人才培养白皮书]]）

### 百城战疫行动实战成果
- **覆盖范围**：102城市、1万+社区、3000万+人口、84家合作伙伴
- **物资驰援**：超1亿元防疫物资（含[[360-city-security-group-three-brains|Wargaming跨国空中接力捐赠防护服]]）
- **免费服务套件**：社区防疫系统、远程办公协作、网络安保三大类七大免费产品
- **典型落地**：辽宁/重庆/广东/陕西/黑龙江等多省市党政单位实战部署，入选国家部委协会"社区防控产品清单（第一批）"

### 春耕行动赋能生态
- **首场线上研讨会**："35万亿新基建背后的新挑战"，六大业务线专家共议（[[360-spring-plowing-action-2020|春耕行动2020]]）
- **合作伙伴赋能计划**：三层防御架构（前场作战/中场支撑/后场赋能）、六大能力闭环、智能网联汽车安全实验室建设、安全大数据平台产品化（[[360-security-services-forum|安全服务论坛]]）

---

## 五、 关键交叉引用索引

| 主题 | 关联页面 | 核心价值 |
|------|----------|----------|
| **360安全大脑全景** | [[360-big-security-gov-enterprise-strategy-2019]]、[[360-security-brain-bigdata-cloud]]、[[360-new-generation-security-capability-framework]] | 战略架构、数据规模、能力框架、新基建映射 |
| **本地/云上安全大脑** | [[360-local-security-brain]]、[[360-cloud-security-brain-pengcheng-summit-2019]] | SOC工作平台、四朵云联动、自动化响应 |
| **远程办公/零信任** | [[remote-work-security-covid19-20200210]]、[[360-connect-cloud-ecosystem-strategy]]、[[360-tianyu-mobile-security-brand]] | SDP/ZTNA、移动零信任、DLP、威胁情报三板斧 |
| **APT威胁情报** | [[covid19-pandemic-fraud-schemes]]、[[darkhotel-apt-c-06-group-profile]]、[[apt-c-42-wellmess-magic-mouse]]、[[sidewinder-apt-android-exploitation-cve-2019-2215]] | 疫情主题APT画像、供应链劫持、气隙跳跃、移动端0day |
| **勒索软件防御** | [[360-security-awareness-ransomware]]、[[wannaren-ransomware-analysis]]、[[360-2019-ransomware-annual-review]] | 家族演进、解密大师服务数据、应急响应全流程 |
| **网络空间测绘/ASM** | [[360-quake-extended-threat-intelligence-application]]、[[360-quake-jarm-tls-fingerprinting]]、[[360-quake-oracle-cve-2020-5902-case-study]] | 三空间映射、JARM指纹、实战漏洞感知Oracle致谢案例 |
| **实战攻防/靶场** | [[360-attack-defense-strategy-cyber-range]]、[[360-real-combat-exercise-case-study]]、[[isc-2020-cyber-range-forum]] | 知立打战略、实网攻防纪录片、钻石模型/杀伤链攻方视角 |
| **人才培养/教育** | [[360-cyberspace-security-education-cloud-platform]]、[[360-network-security-university-talent-cultivation]]、[[360-k12-cybersecurity-talent-cultivation]] | 教育云平台、白皮书5个1框架、中学创新实验班 |
| **城市/行业安全** | [[360-city-security-group-three-brains]]、[[360-medical-cybersecurity-new-normal-strategy]]、[[360-industrial-internet-security-brain]] | 三大安全大脑、医疗新常态模型、工业互联网双轨策略 |
| **反诈/舆情/隐私** | [[360-liewang-platform-cybercrime-investigation]]、[[315-security-exposures]]、[[sha-zhu-pan-fraud-analysis]]、[[privacy-data-leakage-blackmarket-analysis]] | 猎网平台举报大数据、受害者画像、杀猪盘全链路、暗网黑市图谱 |

---

## 六、 结语

疫情既是网络安全的"压力测试"，也是**大安全战略**落地的实战练兵场。360通过"安全大脑+实战化攻防+人才生态+生态协同"四位一体模式，为公众、企业、一线单位提供了可落地、可度量、可持续的分层防护方案。核心启示：

1. **威胁情报前置**：从事后响应转向事前感知，以[[360-security-brain-ai-cloud-threat-intelligence|AI驱动威胁情报云]]为核心
2. **架构内生安全**：零信任、软件定义边界、欺骗防御、蜜罐诱捕成标配
3. **运营常态化**：SOC/XDR/SOAR闭环、红蓝对抗常态化、专家云赋能下沉
4. **生态共建共享**：百城战疫、春耕行动、教育云平台、开源众测（[[360bugcloud-vulnerability-response-platform|360BugCloud]]）、SRC激励（[[360-src-white-hat-growth-plan|白帽成长计划]]）

> 本页面为结构化知识沉淀，旨在通过交叉引用构建可导航、可演进的疫情期网络安全防御知识图谱。后续可延伸至**后疫情时代新常态安全建设**（[[360-medical-cybersecurity-new-normal-strategy|医疗]]、[[360-financial-security-solution|金融]]、[[360-education-security-solution|教育]]、[[360-industrial-internet-security-brain|工业互联网]]）、**数据安全全生命周期**（联邦学习/同态加密/数字水印——[[360-medical-federated-learning-security]]）、**关键基础设施保护条例/网络安全审查办法**合规落地（[[cybersecurity-review-measures-interpretation]]）等专题。

## 来源

- [360数字安全-202001-202009_363](../sources/360数字安全-202001-202009_363.md)
