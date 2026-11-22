---
title: 2020年5月上旬核心安全动态汇总
description: 汇总2020年5月上旬核心安全动态：银行业网络攻击激增238%、Turla组织新型COMpfun恶意软件、NSA远程办公安全指南、Firebase配置错误泄露用户数据、Stadler遭勒索软件攻击、IDSA身份相关泄露调查报告
category: ai-security
tags:
- 每日安全快报
- 银行业网络攻击
- APT攻击
- Turla组织
- COMpfun恶意软件
- NSA安全指南
- 远程办公安全
- Firebase配置错误
- 数据泄露
- 勒索软件
- Stadler
- 身份安全
- IDSA
- 2020年
date: 2020-05-08
updated: '2026-11-23'
---

## 概述

本页面汇总2020年5月上旬（5月8日前后）发布的核心安全动态，涵盖金融行业威胁态势、APT组织新工具、远程办公安全指引、云配置错误风险、制造业勒索软件攻击及身份安全现状调查六大专题。数据来源于VMware Carbon Black、卡巴斯基实验室、美国国家安全局（NSA）、Comparitech、外媒报道及身份定义安全联盟（IDSA）等权威机构发布的报告与披露。

## 银行业网络攻击激增238%与COVID-19相关

### 核心发现
- **攻击增幅**：2020年2月至4月，针对银行的网络攻击激增 **238%**，时间线与COVID-19全球大流行高度重合。
- **受调对象**：VMware Carbon Black《现代银行抢劫案报告》第三版基于 **25家主要金融机构CISO** 的信息编制。
- **同比增长**：**80%** 的受访金融机构表示过去12个月网络攻击增加，同比增长 **13%**。

### 背景关联
- 疫情导致金融服务快速数字化转型，攻击面扩大。
- 远程办公模式引入新的身份认证与终端防护挑战。
- 关联阅读：[[360-2020-h1-pc-threat-top10]] 中关于“远程办公安全”“VPN漏洞”“钓鱼邮件”三大趋势的分析。

## Turla组织新型COMpfun恶意软件：利用HTTP状态码实现C2通信

### 技术细节
- **发现时间**：2019年11月首次捕获，2020年5月由卡巴斯基披露技术细节。
- **攻击目标**：欧洲多国外交机构。
- **归属组织**：**Turla（图拉）**，俄语系国家级APT组织，长期从事网络间谍活动，擅长使用非标准、创新技术构建恶意软件。
- **创新机制**：COMpfun新版本通过 **HTTP状态码** 控制受感染主机，而非传统的HTTP响应体，隐蔽性极强，难被常规流量检测设备识别。

### 威胁画像关联
- Turla历来利用供应链投毒、水坑攻击、0day漏洞等手段，参考 [[apt-c-42-wellmess-magic-mouse]] 中APT-C-42供应链入侵手法的对比。
- 俄罗斯APT组织对关键基础设施与政府机构的持续渗透态势，见 [[critical-infrastructure-cyber-attack-trends]] 与 [[2019-apt-annual-review]]。

## NSA发布远程办公安全指南：端到端加密与多因素认证成核心基线

### 指南核心要求
1. **端到端加密**：采用经过良好测试的标准算法实现。
2. **多因素身份验证 (MFA)**：强制验证用户身份。
3. **精准访问控制**：允许管理员精确控制谁可加入协作会话。
4. **隐私政策审查**：企业需核查供应商是否将数据出售给第三方、敏感信息能否从服务器安全删除。

### 主流工具评估结论
- NSA对 **Cisco Webex、Signal、Microsoft Teams** 等主流工具评估发现：**无一服务满足所有要求**。
- **Signal 与 Wickr** 最接近基线，但均未公开接受第三方审计。
- 企业需以NSA指南为基准，自行决策优先保障的安全功能。

### 实践参考
- 疫情期远程办公安全最佳实践汇总：[[remote-work-security-covid19-20200210]]。
- 360安全大脑针对横向渗透、钓鱼攻击、零日漏洞的防护体系：[[360-security-guard-lateral-movement-protection]]、[[360-2020-h1-pc-threat-top10]]。

## Firebase配置错误导致4.8%应用泄露用户数据，累计安装量超42亿次

### 事件规模
- **受影响比例**：使用Google Firebase的移动应用中 **4.8%** 存在安全配置错误。
- **安装量**：存在配置错误的应用被Android用户安装 **42.2亿次**。
- **暴露数据**：用户个人信息、访问令牌、数据库内容等，**无需密码或任何身份验证即可访问**。
- **写权限风险**：11,730个公开暴露的数据库中，甚至拥有写权限，攻击者可注入恶意消息、破坏数据库。
- **用户信息泄露**：4,282个应用泄露用户信息，数据库URL可被Bing等搜索引擎检索。

### 厂商响应
- Google发言人表示正在着力解决该问题。

### 云安全配置审计启示
- 云存储误配置已成数据泄露主因，参考 [[elasticsearch-2-7b-email-leak-2019]]、[[us-birth-certificate-data-leak-2019]] 等同类案例。
- 攻击面管理视角下的资产发现与持续监测：[[quake-extended-threat-intelligence-application]]、[[360-quake-oracle-cve-2020-5902-case-study]]。

## Stadler铁路车辆制造商遭勒索软件攻击，数据外流与加密双重勒索

### 事件经过
- **受害主体**：Stadler（国际铁路车辆建设公司）。
- **攻击手法**：攻击者渗透IT网络，植入恶意软件，**窃取数据后加密系统**，采用“双重勒索”模式。
- **勒索要求**：索要巨额赎金，威胁公开被盗数据以施压。
- **应急响应**：Stadler立即采取遏制措施，聘请外部安全专家调查，已有数据备份并努力恢复系统。
- **法律行动**：已向图尔高检察官报案，调查进行中。

### 行业趋势映射
- 制造业/关键基础设施成勒索软件重点目标，参考 [[360-2019-ransomware-annual-review]] 中LockerGoga、MegaCortex、Ryuk等家族攻击企业案例。
- 关键基础设施防护体系建设：[[360-industrial-internet-security-brain]]、[[industrial-internet-security-risk-framework]]。

## IDSA调查：79%组织过去两年遭遇身份相关安全漏洞

### 调查概况
- **发布机构**：身份定义安全联盟（IDSA）。
- **调查对象**：502名IT安全与身份决策者。
- **调查时间**：2020年4月在线调查。
- **报告名称**：“身份安全进行时”。

### 关键数据
- **94%** 的组织曾在某个时间点遭遇身份相关入侵。
- **79%** 的组织表示 **过去两年内至少遭受一次** 身份相关入侵。
- 身份相关入侵已与网络攻击一样常见，成为核心风险面。

### 防御启示
- 身份成新边界，零信任架构落地迫在眉睫。
- 关联阅读：[[360-connect-cloud-ecosystem-strategy]] 中零信任架构（ZTNA、SDP、SASE）实践；[[isc-2020-cloud-security-forum]] 黄宇鸿零信任架构详解。

## 交叉引用索引

| 专题 | 关联知识页面 | 说明 |
|------|--------------|------|
| APT组织与威胁情报 | [[2019-apt-annual-review]]、[[apt-c-42-wellmess-magic-mouse]]、[[critical-infrastructure-cyber-attack-trends]] | 俄语系APT攻击链、供应链投毒、关键基础设施渗透态势 |
| 勒索软件演进与防御 | [[360-2019-ransomware-annual-review]]、[[buran-ransomware-technical-analysis]]、[[nemty-ransomware-technical-analysis]] | 2019-2020年主要家族技术特征、RaaS模式、解密对抗 |
| 远程办公安全体系 | [[remote-work-security-covid19-20200210]]、[[360-2020-h1-pc-threat-top10]]、[[360-security-guard-lateral-movement-protection]] | 疫情期威胁画像、横向渗透防护、VPN/RDP加固 |
| 云配置错误与数据泄露 | [[elasticsearch-2-7b-email-leak-2019]]、[[us-birth-certificate-data-leak-2019]]、[[quake-extended-threat-intelligence-application]] | 云存储裸库、攻击面管理自动化发现 |
| 零信任与身份安全 | [[360-connect-cloud-ecosystem-strategy]]、[[isc-2020-cloud-security-forum]]、[[360-new-generation-security-capability-framework]] | ZTNA/SDP/SASE架构、身份管理演进、新一代安全能力框架 |
| 工业/制造业网络安全 | [[360-industrial-internet-security-brain]]、[[industrial-internet-security-risk-framework]]、[[isc-2020-industrial-internet-security-forum]] | 工业互联网安全大脑、五层次风险框架、ISC论坛实录 |

## 时间线摘要

| 日期 | 事件 | 来源/机构 |
|------|------|-----------|
| 2020-02 至 04 | 银行业网络攻击激增238% | VMware Carbon Black |
| 2019-11 (披露于2020-05) | Turla组织COMpfun新变种利用HTTP状态码C2 | 卡巴斯基实验室 |
| 2020-04 | NSA发布远程办公安全指南 | 美国国家安全局 |
| 2020-05 | Firebase配置错误影响42亿次安装应用 | Comparitech |
| 2020-05 | Stadler遭双重勒索攻击，数据外流加密并行 | 外媒报道 / Stadler官方声明 |
| 2020-04 | IDSA发布“身份安全进行时”调查报告 | 身份定义安全联盟 |

## 参考来源

- VMware Carbon Black《现代银行抢劫案报告》第三版
- 卡巴斯基实验室 Turla COMpfun 技术分析报告
- NSA《选择和安全使用协作服务的指南》
- Comparitech Firebase 安全配置审计报告
- Stadler 官方声明及外媒跟进报道
- IDSA “身份安全进行时” 调查报告 (2020年4月)

---  
*本页面由归档文章自动沉淀生成，旨在构建可交叉引用的结构化安全知识库。*

## 来源

- [360数字安全-202001-202009_147](../sources/360数字安全-202001-202009_147.md)
