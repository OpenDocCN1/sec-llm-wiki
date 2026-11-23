---
title: 2020年5月8日安全快报：RDP攻击激增、葡萄牙银行木马、中美5G声明、欧盟Cookie新规、CODESYS RCE、云剑2020行动、StorEnvy数据泄露
description: 汇总2020年5月8日安全快报核心动态：McAfee报告RDP攻击激增、葡萄牙新型银行木马传播、捷克与美国签署5G安全联合声明、欧盟更新Cookie同意指南禁用Cookie墙、CODESYS工控软件爆高危RCE漏洞、公安部部署云剑2020打击贷款诈骗、StorEnvy电商平台数据泄露超150万用户。
category: ai-security
tags:
- 每日安全快报
- RDP攻击
- 远程办公安全
- 银行木马
- 葡萄牙
- 5G安全
- 捷克美国声明
- Cookie隐私
- GDPR
- 欧盟指南
- CODESYS
- 工控漏洞
- RCE
- 云剑2020
- 电信诈骗
- 1069短信平台
- StorEnvy
- 数据泄露
- 2020年
date: 2020-05-08
updated: '2026-11-23'
---

## 概述

本页面沉淀2020年5月8日（快报¹⁰⁹）发布的七大核心安全动态，涵盖远程办公攻击面扩大、移动端金融恶意软件演进、关键基础设施5G安全博弈、隐私合规监管升级、工控系统高危漏洞、打击电信网络诈骗专项行动、电商平台大规模数据泄露等多维度威胁情报。数据来源于McAfee、外媒安全报道、欧盟监管机构指南、Cisco Talos漏洞披露、公安部官方通报及Hackread.com泄露追踪。

## McAfee报告：RDP端口攻击激增，远程办公成主要攻击面

### 核心数据
- **暴露端口激增**：2020年1月至3月，暴露于互联网的RDP端口数量从 **300万增至450万**，增幅50%。
- **攻击手法**：暴力破解、凭证填充、漏洞利用（如CVE-2019-0708 "BlueKeep"）三大主流方式。
- **凭证窃取地理分布**：被盗凭证最多的国家依次为 **中国、巴西、中国香港**。
- **地下市场繁荣**：RDP凭证在黑市交易量显著上涨，单价从几美元到数百美元不等。

### 背景关联
- 疫情导致企业仓促上线远程桌面服务，安全配置缺失（弱口令、未启用NLA、未绑定VPN/零信任网关）。
- 关联阅读：[[360-2020-h1-pc-threat-top10]] 中“VPN漏洞”、“远程办公安全”、“横向渗透”三大趋势分析；[[remote-work-security-covid19-20200210]] 疫情期远程办公安全最佳实践汇总；[[360-security-guard-lateral-movement-protection]] 360横向渗透防护机制。

## 葡萄牙新型银行木马：伪装Vodafone发票通过MSI投递，具备键盘记录与剪贴板窃取

### 攻击链复现
1. **诱饵**：恶意广告活动分发伪造Vodafone发票的垃圾邮件。
2. **首阶段载荷**：MSI（Microsoft Installer）文件，从Google Sites下载后续Payload并写入Windows启动文件夹实现持久化。
3. **核心功能**：
   - 浏览器凭证窃取（针对银行门户登录信息）
   - 剪贴板数据劫持
   - 键盘记录
   - C2通信上传窃取数据
4. **关联变种**：手法与2019年12月 **Lampion木马** 高度相似，仅分发方式不同（Lampion利用AWS S3存储桶+高度混淆VBS）。

### 威胁情报关联
- 移动端/桌面端银行木马持续演进，滥用合法云服务托管Payload。参考：[[ginp-android-banking-malware-analysis]] Android银行木马Ginp技术解析；[[sha-zhu-pan-fraud-analysis]] “杀猪盘”诈骗全链路与金融恶意软件生态；[[360-mobile-security-statistical-overview]] 360手机卫士移动威胁统计。

## 捷克与美国签署5G安全联合声明，重申“布拉格原则”排除高风险供应商

### 事件要点
- **签署主体**：捷克总理安德烈·巴比什与美国国务卿蓬佩奥远程签署。
- **核心承诺**：保护通信网络免受干扰、操纵，保障隐私与个人自由，确保5G经济红利安全释放。
- **政策延续**：支持2019年布拉格峰会制定的“5G安全原则”，捷克网络安全监管机构此前已就华为、中兴设备发出风险预警。

### 地缘政治与技术关联
- 5G供应链安全成为国家战略博弈核心。参考：[[5g-mobile-communication-security-challenges]] 5G三大安全挑战（GTP漏洞、数据泄露、关基攻击）；[[national-5g-security-strategy]] 周鸿祎两会国家5G安全战略提案；[[360-china-mobile-5g-partnership-2019]] 360与中国移动5G安全合作；[[world-5g-conference-2019-security-expert-consensus]] 世界5G大会安全专家共识。

## 欧盟更新Cookie同意指南：彻底禁止“Cookie墙”，滚动/刷屏不再视为同意

### 监管变化
1. **终结Cookie墙**：以“拒绝跟踪即无法访问内容”强迫用户同意的机制被认定为**无效同意**。
2. **明确行为不构成同意**：滚动页面、刷新网页、关闭横幅等被动行为**不得解释为同意**；监管指引指出若滚动可表示同意，同理也应可撤销同意，技术上无法区分意图。
3. **打击黑暗模式**：预选复选框、迷宫式菜单、隐藏拒绝按钮、不披露Tracker详情等诱导设计均属违规。
4. **合规现状堪忧**：研究显示仅 **11%** 的Cookie同意机制满足GDPR最低要求。

### 合规启示
- 隐私合规从“形式合规”转向“实质用户控制”。参考：[[ai-security-offense-defense-overview]] 生物识别隐私保护与多方治理框架；[[china-cryptography-law-2019]] 密码法与关键基础设施保护；[[301-zai-lushang-wechat-archive-201508-202308]] 301在路上隐私合规与个人信息保护观察。

## Cisco Talos披露CODESYS Control SoftPLC高危RCE漏洞（CVE-2020-6081，CVSS 9.9）

### 漏洞详情
- **影响组件**：CODESYS Control SoftPLC运行时系统（将PC/嵌入式设备转为符合IEC 61131-3的工业控制器）。
- **触发点**：`PLC_Task` 功能处理特制网络数据包时存在缓冲区溢出/逻辑缺陷，可导致 **未认证远程代码执行**。
- **影响面**：CODESYS软件被数十家工业方案商集成，数百款ICS产品受影响，覆盖能源、制造、水务等关键基础设施。
- **修复进度**：Talos于2020年2月初报告，厂商已发布修复版本。

### 工控安全关联
- 工控协议/运行时组件成APT与勒索软件重点目标。参考：[[360-industrial-internet-security-brain]] 360工业互联网安全大脑体系；[[isc-2020-industrial-internet-security-forum]] ISC 2020工业互联网安全论坛实录；[[critical-infrastructure-cyber-attack-trends]] 关键基础设施攻击趋势与邮件服务器成新靶点；[[cve-2019-5544-vmware-openslp-rce]] 虚拟化逃逸漏洞与工控环境风险。

## 公安部部署“云剑-2020”专项行动：打击贷款类电信诈骗，捣毁57个违法1069短信平台

### 行动战果
- **参与省市**：北京、河北、上海、江苏等15省市公安机关同步收网。
- **打击对象**：为贷款诈骗团伙提供服务的违法1069短信平台、**抓获嫌疑人798名**，扣押大量作案工具。
- **犯罪链条**：有资质1069平台违规层层转售/代理号码，通过发送“免抵押、免征信”诱导短信及诈骗App下载链接，成为犯罪关键环节。
- **涉案数据**：2020年3月以来关联诈骗案件 **669起，涉案金额1523万元**。

### 反诈体系关联
- 短信平台治理是切断诈骗触达链路核心。参考：[[360-liewang-platform-cybercrime-investigation]] 360猎网平台“数字破冰”五大计划与警企协同实战；[[bai-cheng-qian-xiao-fang-zha-pian-campaign]] 百城千校防诈骗校园行机制；[[tianjin-anti-fraud-center-achievements]] 天津反诈中心战果与地铁专列宣传；[[two-highs-cybercrime-judicial-interpretation-2019]] 两高司法解释落地“帮信罪”与跨境追捕。

## StorEnvy电商平台数据库泄露：150万+用户明文密码、邮箱、IP、订单详情在黑客论坛免费流传

### 泄露范围
- **数据量**：超过150万客户与商家记录。
- **敏感字段**：邮箱、明文密码、全名、用户名、IP地址、城市、性别、社交媒体资料链接、订单日期/编号/支付方式（无收货地址与支付卡数据）。
- **风险等级**：明文密码可直接用于撞库攻击、钓鱼定向投放、身份盗用；组合数据构建完整用户画像。

### 溯源与历史关联
- 疑似2019年8月泄露事件（传闻2300万凭证在暗网售卖）的后续扩散，官方当时未确认。
- 云存储误配置/数据库裸库持续成泄露主因。参考：[[elasticsearch-2-7b-email-leak-2019]] 12亿记录Elasticsearch裸库；[[us-birth-certificate-data-leak-2019]] AWS S3配置错误泄露75万出生证明；[[magento-marketplace-data-breach-2019]] Magento Marketplace供应链漏洞泄露；[[privacy-data-leakage-blackmarket-analysis]] 隐私泄露黑产链条与四大窃取渠道分析。

## 交叉引用索引

| 专题 | 关联知识页面 | 说明 |
|------|--------------|------|
| 远程办公/RDP安全 | [[360-2020-h1-pc-threat-top10]]、[[remote-work-security-covid19-20200210]]、[[360-security-guard-lateral-movement-protection]] | 疫情期攻击面扩大、横向渗透防护、VPN/RDP加固 |
| 金融恶意软件 | [[ginp-android-banking-malware-analysis]]、[[sha-zhu-pan-fraud-analysis]]、[[360-mobile-security-statistical-overview]] | 移动端银行木马技术演进、诈骗全链路、威胁统计 |
| 5G供应链安全 | [[5g-mobile-communication-security-challenges]]、[[national-5g-security-strategy]]、[[360-china-mobile-5g-partnership-2019]] | 协议漏洞、国家战略、运营商合作实践 |
| 隐私合规/GDPR | [[ai-security-offense-defense-overview]]、[[china-cryptography-law-2019]]、[[301-zai-lushang-wechat-archive-201508-202308]] | 生物识别治理、密码法、社区合规观察 |
| 工控/ICS漏洞 | [[360-industrial-internet-security-brain]]、[[isc-2020-industrial-internet-security-forum]]、[[critical-infrastructure-cyber-attack-trends]]、[[cve-2019-5544-vmware-openslp-rce]] | 工业安全大脑、论坛实录、关基攻击趋势、虚拟化逃逸 |
| 打击电信诈骗 | [[360-liewang-platform-cybercrime-investigation]]、[[bai-cheng-qian-xiao-fang-zha-pian-campaign]]、[[tianjin-anti-fraud-center-achievements]]、[[two-highs-cybercrime-judicial-interpretation-2019]] | 猎网平台实战、校园宣传、地市战果、司法解释 |
| 数据泄露溯源 | [[elasticsearch-2-7b-email-leak-2019]]、[[us-birth-certificate-data-leak-2019]]、[[magento-marketplace-data-breach-2019]]、[[privacy-data-leakage-blackmarket-analysis]] | 裸库案例、云配置错误、供应链漏洞、黑产分析 |

## 时间线摘要

| 日期 | 事件 | 来源/机构 |
|------|------|-----------|
| 2020-01 至 03 | 全球暴露RDP端口 300万→450万，攻击激增 | McAfee威胁研究报告 |
| 2020-04 下旬 | 葡萄牙新型银行木马通过伪造Vodafone发票MSI投递 | 外媒安全报道 |
| 2020-05-06 | 捷克与美国签署5G安全联合声明 | 捷克政府办公室/美国国务院 |
| 2020-05-04 | 欧盟发布更新版Cookie同意指南，禁用Cookie墙 | 欧盟数据保护委员会（EDPB） |
| 2020-05-06 | Cisco Talos披露CODESYS RCE漏洞（CVE-2020-6081） | Cisco Talos博客 |
| 2020-05 早期 | 公安部部署“云剑-2020”打击贷款诈骗，15省同步收网 | 公安部官方通报 |
| 2020-05 早期 | StorEnvy数据库在黑客论坛免费下载，150万+记录泄露 | Hackread.com独家追踪 |

## 参考来源

- McAfee Labs《COVID-19威胁报告：RDP攻击激增分析》（2020年4月）
- 外媒安全新闻：葡萄牙银行木马技术分析、捷克美5G声明、欧盟Cookie指南、CODESYS漏洞披露
- 公安部官网“云剑-2020”专项行动通报
- Hackread.com《StorEnvy Database Dumped on Hacker Forum》（2020年5月）

---  
*本页面由归档文章自动沉淀生成，旨在构建可交叉引用的结构化安全知识库。*

## 来源

- [360数字安全-202001-202009_175](../sources/360数字安全-202001-202009_175.md)
