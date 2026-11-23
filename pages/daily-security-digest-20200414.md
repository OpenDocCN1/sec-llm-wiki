---
title: 每日安全快报第95期：Zoom凭证填充泄露50万账号、Sodinokibi转用Monero、TikTok HTTP明文传输等核心安全事件
description: 归档2020年4月14日301在路上微信公众号发布的每日安全快报第95期，涵盖Zoom账号暗网泄露、Sodinokibi勒索软件支付方式变更、TikTok
  HTTP明文传输漏洞、美国141万医生数据泄露、Quidd 400万用户数据泄露、Google/Apple联合推出接触者追踪API、SCUF Gaming 110万记录泄露等七大核心安全事件。
category: uncategorized
tags:
- 每日安全快报
- 301在路上
- Zoom
- 凭证填充
- Sodinokibi
- 勒索软件
- Monero
- TikTok
- HTTP明文传输
- 数据泄露
- 接触者追踪
- Google
- Apple
- 2020年4月
date: '2020-04-14'
updated: '2026-11-23'
---

## 概述

本页面沉淀「301在路上」微信公众号 2020 年 4 月 14 日发布的**每日安全快报第 95 期**原文内容。该期快报汇总了 7 起核心安全事件，涉及视频会议、勒索软件、短视频平台、医疗数据、数字收藏品市场、接触者追踪技术、游戏外设厂商等多个领域，折射出新冠疫情期间远程办公工具、数字身份、加密货币支付、移动应用安全等热点领域的威胁态势。

> **来源**：[301在路上微信公众号原文](http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247489226&idx=2&sn=c71d99f6722ec7a6d310b24d9c23ae05&chksm=9f8f86c2a8f80fd4ad765ade4e307826f447d40d7137bfd05d6d77ba94d9f50bf1e4a3195629&scene=126&sessionid=1681364957#rd)

---

## 核心事件详情

### Zoom 账号凭证填充攻击：超 50 万账号在暗网低价出售

- **事件性质**：凭证填充 / 账号泄露 / 地下黑市交易
- **影响规模**：超过 50 万个 Zoom 账号
- **攻击手法**：攻击者利用历史数据泄露中的用户名/密码组合，通过自动化工具尝试登录 Zoom（即**凭证填充 Credential Stuffing**），成功登录的账号被汇编成名单在暗网及黑客论坛出售。
- **定价情况**：单价不足 1 美分（约人民币 0.07 元），部分账号甚至免费赠送，用于“Zoom-bombing”（会议轰炸恶作剧）或获取黑客社区声誉。
- **情报来源**：网络安全情报公司 Cyble 与 BleepingComputer 共享信息。
- **安全启示**：
  - 企业/个人应启用**多因子认证 (MFA)** 防御凭证填充。
  - 避免跨平台复用密码，建议使用密码管理器生成唯一强密码。
  - 关注[[data-breach-45billion-chinese-platforms-analysis|大规模数据泄露事件]]中凭证复用引发的连锁风险。

### Eftpos 切入澳大利亚数字身份体系

- **事件性质**：数字身份 / 支付网络 / 政企合作
- **主体**：Eftpos（澳大利亚支付网络公司）
- **进展**：完成与 17 家澳企的概念验证 (PoC)，宣布解决方案即将进入测试阶段。
- **核心主张**：相比政府自建的数字身份方案，Eftpos 方案提供更顺畅、更快、更安全的入职体验（含政府服务），若获政府支持可快速落地，为金融科技带来显性收益。
- **背景关联**：数字身份认证是[[5g-messaging-rcs-technical-overview|5G 消息/RCS]]、[[app-information-service-management-regulation-2016|APP 合规]]等场景的基础设施，亦关乎[[china-mobile-sms-sim-swap-scam|SIM 卡换卡诈骗]]等账户劫持攻击的防御根基。

### Sodinokibi (REvil) 勒索软件转用 Monero（门罗币）替代比特币

- **事件性质**：勒索软件运营策略变更 / 加密货币匿名性对抗
- **变更内容**：
  - 停止接受比特币 (BTC) 支付，全面改用 **Monero (XMR)**。
  - 利用 Tor 匿名网络配合 Monero 的 CryptoNote 协议层混淆机制（环签名、隐形地址、RingCT），实现交易不可追踪、不可关联。
  - 为阻止受害者继续用 BTC，将 BTC 赎金提价 10%。
  - 为协助受害者支付赎金的“中介公司”提供折扣。
- **威胁情报价值**：
  - 勒索软件运营方主动规避区块链溯源能力成熟的信号。
  - Monero 成为主流勒索软件（如[[satan-ransomware-variant-analysis-2019|Satan 勒索病毒]]亦曾指定火币网/蓝灯/LocalBitcoins 等法币入金渠道）首选结算币种的趋势延续。
  - 防御侧需加强**加密货币交易所 KYC/AML 合规**、**链上溯源工具对 Monero 的盲区补齐**、以及[[threat-intelligence-service-enterprise-view|威胁情报服务]]对勒索支付基础设施的持续监测。

### TikTok HTTP 明文传输漏洞：CDN 资源未启用 HTTPS 致中间人攻击面

- **事件性质**：移动应用安全 / 传输加密缺失 / 中间人攻击 (MITM)
- **发现者**：Talal Haj Baktry 与 Tommy Mysk（专注热门 App 漏洞研究的双人组）
- **技术细节**：
  - TikTok Android/iOS 客户端（含最新版）仍通过 **HTTP 明文** 从 CDN 获取视频资源。
  - 攻击者可拦截观看历史、注入篡改视频内容（如伪造疫情虚假信息）。
  - 局域网入侵者可实施隐蔽 MITM，替换任意视频流。
- **前序关联**：该团队 3 月曾披露 iOS 剪贴板读取漏洞，显示 TikTok 客户端安全卫生水平存系统性短板。
- **修复建议**：全站强制 HTTPS、启用 Certificate Pinning、CDN 边缘节点配置 HSTS、客户端网络层拦截明文请求。

### 美国 141 万医生个人信息泄露：医疗从业者成定向钓鱼高价值目标

- **事件性质**：医疗数据泄露 / 定向钓鱼诱饵 / 疫情期高危人群
- **数据来源**：在线医疗预约平台 `qa.findadoctor.com`，于 2020-04-11 被窃。
- **泄露字段**：全名、性别、医院、位置、邮寄/诊所地址、国家、电话、执照号等。
- **威胁后续**：电话号码可用于**短信钓鱼**窃取财务凭证；结合医院/科室信息可制作高可信度**鱼叉式钓鱼**邮件。
- **行业关联**：医疗行业长期为勒索软件（如[[daily-security-digest-20200506|Toll 集团]]、[[daily-security-digest-20200519|澳大利亚邮政]]）与 BEC 攻击（如[[silver-terrier-bec-covid19-campaign|Silver Terrier 利用 COVID-19 主题]]）重点目标，数据泄露显著放大后续攻击面。

### Quidd 数字收藏品市场 400 万用户数据泄露：bcrypt 哈希密码尚存最后防线

- **事件性质**：Web 应用数据泄露 / 地下论坛流通 / 哈希保护缓解风险
- **平台简介**：Quidd —— 交易贴纸、卡片、玩具等数字收藏品的在线市场。
- **时间线**：
  - 2019 年发生泄露（具体时间未披露）。
  - 2019-10 与 2019-12 分别在黑客论坛、Pastebin 出现售卖广告。
  - 厂商未公开披露，亦未确认是否知情。
- **数据状态**：密码采用 **bcrypt** 哈希存储，非明文，增加了离线破解成本；但其余 PII（个人可识别信息）裸露。
- **教训**：
  - 即使密码哈希得当，**PII 聚合**仍可支撑[[automotive-owner-data-underground-market|社会工程学攻击]]、[[china-mobile-sms-sim-swap-scam|SIM Swap]] 等下游犯罪。
  - 企业需建立**数据泄露监测与应急响应机制**，缩短“知情-披露-通知”周期。

### Google 与 Apple 联合推出 COVID-19 接触者追踪 API：基于 BLE 的去中心化隐私保护方案

- **事件性质**：隐私计算 / 公共卫生技术 / 平台级 API 治理
- **技术架构**：
  - 系统级平台内置，使用 **Bluetooth Low Energy (BLE) 信标** 广播/扫描临时标识符。
  - **不收集 GPS 位置、不上传身份标识**，仅在设备本地判断“是否曾靠近确诊用户”。
  - 确诊者自愿上传密钥至健康机构服务器，其他设备下载匹配风险。
- **部署进度**：两阶段 —— 先发布 API 供官方公共卫生 App 调用，后直接集成至 iOS/Android 系统层（免装 App）。
- **隐私模型对比**：区别于韩国/新加坡/以色列等国采用的**中心化位置轨迹**模式，更接近 DP-3T/TCN 等去中心化协议提案。
- **治理启示**：
  - 平台级隐私基础设施可成“数字公共品”，但需解决**跨国互操作**、**假阳性/漏报率**、**任务蔓延**等治理难题。
  - 关联[[app-information-service-management-regulation-2016|APP 合规监管]]中用户信息最小化、目的限制原则的工程化落地。

### SCUF Gaming 游戏外设厂商 110 万记录裸库泄露：配置失误致赎金勒索

- **事件性质**：云存储配置错误 / 数据库裸奔 / 勒索留言 / 供应链社会工程学素材
- **泄露内容**：110 万条记录，含客户姓名、联系方式、支付信息、员工记录。
- **演变**：厂商发现后迅速关库，但数据已被恶意下载并留下赎金勒索信。
- **衍生风险**：
  - 客户数据 → **社会工程学/钓鱼/冒充客服**。
  - 员工记录 → **鱼叉式钓鱼**窃取内网凭证，横向移动。
- **根因**：安全基线缺失（未启用认证、未配置防火墙/安全组、未做资产巡检）。
- **关联最佳实践**：参考[[360-asset-security-management-service|资产全生命周期管理]]、[[360-tianxiang-asset-threat-management|天相资产威胁管理]]中“黑客视角全攻击面收集”思维，纳入云资产持续监测体系。

---

## 趋势研判与交叉洞察

| 维度 | 观察点 | 关联知识页 |
|------|--------|------------|
| **远程办公工具成攻击高地** | Zoom 凭证填充、会议劫持、客户端漏洞密集曝光 | [[daily-security-digest-20200108]]（Pulse Secure VPN 成 REvil 目标）、[[bluekeep-wild-exploitation-2019]]（远程桌面协议在野利用） |
| **勒索软件运营职业化、金融化** | Sodinokibi 引入 Monero、分级定价、中介折扣、品牌化运营 | [[satan-ransomware-variant-analysis-2019]]、[[daily-security-digest-20200506]]（Maze 勒索双重勒索）、[[mps-major-personal-info-theft-case]]（黑产完整链条） |
| **移动端传输加密卫生普遍不足** | TikTok HTTP 明文、早期多款主流 App 存在同类问题 | [[rcs-security-vulnerabilities-analysis]]（RCS 协议层缺陷）、[[5g-messaging-rcs-technical-overview]]（IMS 协议栈安全） |
| **医疗/高价值人群数据成精准攻击弹药** | 141 万医生数据 → 定向钓鱼、BEC、身份盗用 | [[silver-terrier-bec-covid19-campaign]]、[[automotive-owner-data-underground-market]]（PII 聚合下游犯罪） |
| **隐私增强技术（PET）进入大规模落地窗口期** | Google/Apple 接触者追踪 API 采用去中心化 BLE 方案 | [[app-information-service-management-regulation-2016]]、[[wechat-fraud-prevention-guide]]（隐私保护最小化原则） |
| **云配置错误仍是数据泄露第一大因** | SCUF Gaming、早期 Elasticsearch/MongoDB 裸库高频事件 | [[360-asset-security-management-service]]、[[daily-security-digest-20200422]]（费加罗报 74 亿记录 Elasticsearch 泄露） |

---

## 时间线摘要

```mermaid
timeline
    title 2020-04-14 每日安全快报第95期 核心事件时间线
    2020-04-11 : qa.findadoctor.com 医生数据库被窃
    2020-04-13 : Cyble 披露 50 万+ Zoom 账号暗网流通
    2020-04-13 : Sodinokibi 官方宣布全面切换 Monero
    2020-04-13 : TikTok HTTP 明文传输漏洞对外披露
    2020-04-10 : Google/Apple 官宣联合接触者追踪 API
    2019-10~12 : Quidd 数据泄露在地下论坛流通
    2020-04-早 : SCUF Gaming 数据库裸奔被下载勒索
```

---

## 参考与延伸阅读

- [[daily-security-digest-20191207]] —— 2019 年 12 月安全快报，含 Android StrandHogg、ABB 工控漏洞等
- [[daily-security-digest-20200108]] —— 2020 年 1 月安全快报，含 Microsoft Access 漏洞、伊朗主题钓鱼、REvil 瞄准 Pulse Secure VPN
- [[daily-security-digest-20200421]] —— 第 100 期，任天堂账户漏洞、Facebook 2.67 亿数据泄露、Google BeyondCorp 企业版
- [[daily-security-digest-20200422]] —— 法国费加罗报 74 亿记录泄露、Mozilla Firefox Private Relay、印度 Aarogya Setu 隐患
- [[daily-security-digest-20200424]] —— 第 101 期，WHO/盖茨基金会凭证泄露、NHS 机器学习预测、OpenSSL 高危 DoS、dForce 被盗 2500 万 USDT
- [[daily-security-digest-20200506]] —— Toll 集团勒索承认泄露、Synopsys OSSRA 报告、Google Play 下架 813 款蠕虫 App
- [[daily-security-digest-20200519]] —— Verizon DBIR 云配置错误趋势、德国宪法法院限制 BND、QNAP NAS 三漏洞
- [[data-breach-45billion-chinese-platforms-analysis]] —— 2023 年 45 亿条中文平台数据泄露深度复盘
- [[silver-terrier-bec-covid19-campaign]] —— Silver Terrier 利用 COVID-19 主题实施 BEC 投递 Lokibot
- [[threat-intelligence-service-enterprise-view]] —— 甲方视角剖析商业威胁情报服务四大结构性缺失
- [[360-asset-security-management-service]] —— 360 面向攻防演练的资产全生命周期管理与风险清理服务
- [[360-tianxiang-asset-threat-management]] —— 天相系统：黑客视角全攻击面资产收集 + 安全大脑威胁感知

---

## 页面维护说明

- **创建日期**：2020-04-14（原快报发布日）
- **沉淀日期**：2025-01-XX（知识库入库日）
- **维护策略**：本页面为历史快报归档页，不再更新事件进展；如需追踪后续演进，请跳转上文“参考与延伸阅读”链接的专题页面。
- **交叉引用原则**：仅引用知识库中已存在的页面（`[[wikilink]]`），若目标页面尚未建立，暂以纯文本标注，待后续补齐。

## 来源

- [360数字安全-202001-202009_221](../sources/360数字安全-202001-202009_221.md)
