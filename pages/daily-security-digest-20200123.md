---
title: 301在路上每日安全快报第50期：三菱电机遭攻击致防卫装备竞标信息泄露、伊朗遭DDoS攻击断网、马斯特里赫特大学支付赎金给TA505、51.5万台设备Telnet凭证泄露、LF
  Energy发布智能电网平台GXF、ICANN征求.COM协议修订意见、Edison邮件应用出售用户收件箱数据、Chrome开始阻止混合内容下载
description: 301在路上微信公众号2020年1月23日发布的第50期每日安全快报，汇总八大核心安全事件：三菱电机网络攻击导致防卫装备竞标信息泄露、伊朗通信网络遭DDoS攻击断网、马斯特里赫特大学向TA505支付赎金、51.5万台设备Telnet凭证泄露、LF
  Energy发布智能电网平台GXF、ICANN征求.COM协议修订意见、Edison邮件应用出售用户收件箱数据、Chrome开始阻止混合内容下载。
category: ai-security
tags:
- 301在路上
- 安全快报
- 2020年
- 三菱电机
- 伊朗
- DDoS
- 马斯特里赫特大学
- TA505
- 勒索软件
- Telnet
- 凭证泄露
- LF Energy
- 智能电网
- ICANN
- .COM
- Edison
- 数据隐私
- Chrome
- 混合内容
date: '2020-01-23'
updated: '2026-11-25'
---

## 概述

本期快报为 **301在路上** 微信公众号 2020 年 1 月 23 日发布的第 50 期每日安全快报，聚焦全球范围内发生的八起核心安全事件，涵盖 **关键基础设施攻击**、**勒索软件实战**、**物联网凭证大规模泄露**、**智能电网安全平台发布**、**域名治理政策**、**移动应用隐私合规**、**浏览器安全机制升级** 等多个维度，反映 2020 年初网络威胁态势的多元化与复杂性。

---

## 核心事件详解

### 三菱电机遭网络攻击致日本防卫装备竞标信息泄露

- **事件主体**：日本三菱电机株式会社
- **影响范围**：与自卫队装备品试制相关的竞标信息（含性能指标、评估标准等“注意信息”）可能外泄
- **攻击时间线**：三菱电机于 2020 年 1 月 20 日披露遭受大规模网络攻击，初期否认防卫及基础设施信息泄露，后经防卫装备厅研判确认泄露源头为该次攻击
- **安全启示**：供应链上游核心厂商成为 APT 级攻击重点目标，关键基础设施与国防数据的**供应链安全**防护亟待强化  
  → 关联阅读：[[critical-infrastructure-cyber-attack-trends]]、[[apt-c-06-darkhotel-group-profile]]

### 伊朗通信网络遭 DDoS 攻击导致全国性断网

- **攻击类型**：分布式拒绝服务（DDoS）攻击
- **影响持续**：自当地时间 11:45 起，部分网络 1 小时恢复，部分耗时 7 小时
- **官方表态**：伊朗信息通信部门称已击退攻击，断网为主动防御措施
- **趋势意义**：国家级通信基础设施遭受大流量攻击，凸显 **DDoS 防护体系** 与 **网络韧性建设** 的紧迫性  
  → 关联阅读：[[5g-mobile-communication-security-challenges]]、[[bgp-hijack-rotelecom-2020]]

### 马斯特里赫特大学支付 30 枚比特币赎金给 TA505 组织

- **受害机构**：荷兰马斯特里赫特大学
- **勒索组织**：TA505（长期活跃的网络犯罪集团，擅长勒索软件运营）
- **赎金金额**：30 BTC（约 20 万欧元，支付时点汇率）
- **决策考量**：校方权衡后认为支付赎金成本低于从零重建整个 IT 系统（含邮件、终端）的代价
- **溯源协助**：安全公司 Fox-IT 协助恢复并归因至 TA505
- **防御启示**：勒索软件攻击呈现**“大猎物捕猎”**趋势，高校、医疗等机构成高价值目标，需建立**离线备份、应急演练、威胁情报订阅**三位一体防御体系  
  → 关联阅读：[[buran-ransomware-technical-analysis]]、[[wannaren-ransomware-analysis]]、[[360-2019-ransomware-annual-review]]

### 万台设备 Telnet 凭证在安全论坛公开泄露

- **泄露规模**：515,000+ 台服务器、家庭路由器、IoT 智能设备
- **泄露字段**：IP 地址、Telnet 用户名、明文密码
- **成因分析**：设备暴露不安全的 Telnet 端口（23/TCP）至公网，扫描器批量抓取
- **发布者动机**：DDoS 租赁服务维护者称已转向云服务器高输出模式，故公开僵尸网络列表
- **安全隐患**：可直接用于组建僵尸网络、发动 DDoS、横向渗透、隐私窃取  
  → 关联阅读：[[iot-device-security-myth-ghost-lab]]、[[ar-drone-2.0-penetration-testing]]、[[secquan-bugwarning-1071987-device-credential-leak]]

### LF Energy 发布开源智能电网平台 GXF

- **项目背景**：Linux 基金会旗下 LF Energy 项目，针对电力供应成为网络战首要目标的现实（乌克兰、美国电网均遭攻击先例）
- **平台定位**：可扩展、技术无关的工业物联网（IIoT）平台
- **核心能力**：电网运营商可安全采集数据、监控/控制/管理电网侧智能设备
- **代码来源**：荷兰配电运营商 Alliander 贡献的开放智能电网平台（OSGP）
- **战略价值**：推动能源互联网**供应链安全标准化**、**开源协作防御**  
  → 关联阅读：[[360-industrial-internet-security-brain-electric-power]]、[[industrial-internet-security-risk-framework]]

### ICANN 征求 .COM 协议修订第三版公众意见

- **治理主体**：ICANN（互联网名称与数字地址分配机构）
- **协议对象**：.COM 顶级域名注册管理机构协议拟议修订版本 3
- **关键角色**：Verisign 为唯一 .COM 注册管理机构
- **意义**：域名根区治理政策调整直接影响全球域名安全、价格、竞争格局，关注**供应链安全**视角下的域名基础设施可信度  
  → 关联阅读：[[cybersecurity-review-measures-interpretation]]

### Edison 邮件应用出售用户收件箱数据牟利

- **应用现状**：苹果 App Store 效率榜前 100 名
- **数据获取范围**：用户电子邮件收件箱完整内容
- **商业模式**：将衍生数据产品出售给金融、旅游、电商等领域客户（摩根大通文件佐证）
- **隐私合规缺口**：用户授权界面模糊，未充分告知数据商业化用途
- **同类案例**：Cleanfox、Slice 亦存在类似数据变现行为
- **监管启示**：移动应用**数据最小化、目的限制、知情同意**原则落地不力，需强化**个人信息保护法**执法与应用商店审核  
  → 关联阅读：[[ai-security-offense-defense-overview]]、[[contact-tracing-app-privacy-risks]]

### Chrome 开始阻止混合内容下载

- **推进方**：Google Chrome 安全团队
- **技术细节**：在“安全页面”（HTTPS）上阻止所有“非安全子资源”（HTTP）的下载，覆盖 Windows、macOS、Chrome OS、Linux 桌面端
- **分阶段计划**：
  1. Chrome 81：控制台警告
  2. Chrome 82：阻止可执行文件/压缩包下载
  3. Chrome 83：阻止所有混合内容下载
- **防御价值**：消除 HTTPS 页面中 HTTP 资源被篡改、注入恶意代码的攻击面，推动**全站 HTTPS** 与**内容安全策略（CSP）**落地  
  → 关联阅读：[[doh-impact-enterprise-dns-security]]、[[communication-tool-security-remote-work]]

---

## 趋势研判与防御建议

| 维度 | 观测趋势 | 建议行动 |
|------|----------|----------|
| **供应链/关基** | 核心制造商、能源设施成 APT 首选目标 | 落实《关键信息基础设施安全保护条例》，引入[[360-security-brain-ai-cloud-threat-intelligence]]威胁情报，开展实战化红蓝对抗 |
| **勒索软件** | 高价值组织（高校、医疗、制造）遭“定向加密+窃密双重勒索” | 部署离线不可变备份、EDR/XDR 联动响应，订阅[[360-security-awareness-ransomware]]家族画像库 |
| **IoT/弱口令** | Telnet/SSH/RDP 暴露公网成僵尸网络主要来源 | 强制修改默认凭证、关闭非必要端口、接入[[360-quake-extended-threat-intelligence-application]]攻击面管理平台持续测绘 |
| **数据隐私** | 移动应用超范围采集、转卖用户敏感数据成灰色产业链 | 推动 App 隐私合规审计，落实《个人信息保护法》分类分级保护，参考[[medical-data-security-breaches]]全生命周期治理模型 |
| **浏览器/客户端安全** | 主流浏览器强制升级混合内容阻断、加密 DNS、沙箱隔离 | 企业侧推行浏览器统一策略下发、禁用不安全插件、结合[[360-security-guard-lateral-movement-protection]]端侧横向移动防护 |

---

## 关联知识库索引

- 历期快报：[[daily-security-digest-20191118]]、[[daily-security-digest-20191120]]、[[daily-security-digest-20200114]]、[[daily-security-digest-20200116]]、[[daily-security-digest-20200118]]、[[daily-security-digest-20200212]]、[[daily-security-digest-20200229]]、[[daily-security-digest-20200304]]、[[daily-security-digest-20200322]]、[[daily-security-digest-20200324]]、[[daily-security-digest-20200326]]、[[daily-security-digest-20200407]]、[[daily-security-digest-20200410]]、[[daily-security-digest-20200420]]、[[daily-security-digest-20200426]]、[[daily-security-digest-20200508]]、[[daily-security-digest-20200509]]、[[daily-security-digest-20200520]]
- 专题页面：[[301-zai-lushang-wechat-archive-201508-202208]]、[[301-zai-lushang-wechat-archive-201508-202308]]、[[301-data-security-internet-finance]]

---

## 结语

第 50 期快报呈现的八起事件，从**国家级供应链渗透**到**高校勒索软件实战**，从**亿级 IoT 凭证裸奔**到**主流浏览器安全基线提升**，共同勾勒出 2020 年伊始网络威胁的**全域化、产业化、隐蔽化**特征。防御侧需从“单点合规”转向**“体系化对抗、情报驱动、持续运营”**的新范式，构建覆盖**资产测绘-漏洞管理-威胁检测-应急响应-溯源归因**的闭环能力。

> **来源**：301在路上微信公众号，《快报⁵⁰丨三菱公司遭网络攻击自卫队装备品信息或外泄》（2020-01-23）

## 来源

- [360数字安全-202001-202009_424](../sources/360数字安全-202001-202009_424.md)
