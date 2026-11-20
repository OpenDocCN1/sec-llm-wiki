---
title: 每日安全看点 2019-12-31
description: 汇总2019年12月31日安全资讯：拉斯维加斯连续两年最易受攻击城市、Shitcoin Wallet恶意Chrome扩展窃币、Cloud
  Hopper供应链间谍行动、美国联邦网络战略成型、Ruckus路由器RCE漏洞、IDC报告近半数IoT设备威胁隐私、微软起诉朝鲜Thallium组织、特奥会邮箱被钓鱼利用。
category: ai-security
tags:
- 每日安全看点
- 2019年12月
- 城市网络安全
- 恶意浏览器扩展
- 供应链攻击
- 网络间谍
- 联邦网络战略
- 路由器漏洞
- IoT隐私
- APT组织
- 钓鱼攻击
date: 2019-12-31
updated: '2026-11-20'
---

## 概览

本期每日安全看点汇总了 2019 年 12 月 31 日的八条核心安全动态，涵盖城市网络安全评级、恶意浏览器扩展窃取加密货币、大规模供应链间谍行动、美国联邦网络战略制定进展、企业级路由器远程代码执行漏洞、IoT 设备隐私威胁调查、微软起诉朝鲜 APT 组织以及非营利组织邮箱被劫持实施钓鱼攻击等事件。

## 拉斯维加斯连续两年被评为“最易受黑客攻击城市”

美国安全服务公司 Coronet 发布年度报告，拉斯维加斯连续第二年位居“最易受黑客攻击城市”榜单首位。

### 核心成因
- **网络安全预算有限**：内华达州在网络安全投入不足
- **公共 WiFi 保护措施薄弱**：餐馆、酒店、赌场等场所的公共无线网络缺乏有效防护
- **攻击者意图**：窃取用户个人信息实施多类型数字欺诈，掌握信息越多，受害者损害越大

> 关联背景：城市级攻击面管理与公共 WiFi 安全可参考 [[360-quake-extended-threat-intelligence-application]] 中关于攻击面管理（ASM）的三空间映射框架，以及 [[360-local-security-brain]] 中本地安全大脑对公共网络威胁的感知能力。

## Shitcoin Wallet 恶意 Chrome 扩展窃取加密货币凭证

安全研究员 Harry Denley (MyCrypto 平台安全总监) 发现 “Shitcoin Wallet” Chrome 扩展包含恶意代码，面向以太坊（ETH）及 ERC20 代币用户。

### 两大风险向量
1. **私钥外泄**：扩展将用户创建/管理的所有钱包私钥发送至第三方域名 `erc20wallet[.]tk`
2. **主动注入窃取**：当用户访问五大主流加密货币管理平台时，扩展注入恶意 JavaScript，窃取登录凭据与私键并上传至同一域名

> 技术关联：浏览器扩展供应链安全与恶意代码注入分析，可参考 [[xmind-xss-to-rce-vulnerability]] 中 Electron 应用 XSS 到 RCE 的利用链思路，以及 [[wechat-pc-v8-rce-0day-analysis]] 中浏览器内核漏洞结合扩展机制的攻击面分析。

## Cloud Hopper：规模最大的供应链间谍行动之一

《华尔街日报》披露 “Cloud Hopper” 网络间谍行动，攻击者通过入侵云服务商（CGI Group、Tieto Oyj、IBM、HPE 等 10 余家）作为跳板，渗透其客户网络（力拓、飞利浦等），窃取大量知识产权与安全调查情报。

### 攻击模型
- **供应链攻击**：以受信任的服务提供商为切入点
- **跳板式横向移动**：云服务商 → 终端客户
- **长期潜伏窃密**：知识产权、安全调查细节等高价值情报

> 威胁情报关联：供应链攻击溯源与云服务商资产测绘可参考 [[cobalt-strike-team-server-quake-scanning]] 中利用 360 Quake 进行 C2 基础设施溯源的方法论，以及 [[quake-extended-threat-intelligence-application]] 中供应链风险监控场景。

## 美国联邦网络战略成型，最早 3 月定稿

美国联邦层面针对抵御网络攻击的战略报告接近完成，最早可能于 2020 年 3 月定稿。该战略自 2018 年设立由立法者与行业领袖组成的委员会后持续推进。

### 推进背景
- 2019 年美国多地学区、市政府遭勒索软件攻击（巴尔的摩、新奥尔良等）
- 关键基础设施与公共部门抗勒索能力亟待提升
- 联邦层面统筹协调机制迫在眉睫

> 政策趋势关联：国家级网络战略与关键基础设施防护可参考 [[2020-cybersecurity-predictions]] 中 360 专家与国际大咖对 2020 年关键基础设施、供应链安全、网络战等方向的预测，以及 [[cyberspace-surveying-mapping-theory-framework]] 中网络空间测绘支撑国家网络安全战略的学术框架。

## Ruckus Wireless 路由器存在 3 个严重 RCE 漏洞

Ruckus Wireless（全球已部署超 200 万台智能 Wi-Fi 系统）基于 Web 的管理界面中发现 3 个远程代码执行漏洞，攻击者可协同利用获取 root 权限，无需密码即可完全控制路由器。

### 影响与利用难度
- **影响面**：企业网络未加密流量监听、用户重定向至恶意站点、钓鱼窃取凭证
- **利用门槛**：需协同利用 3 个漏洞，实际利用难度较高
- **厂商响应**：Ruckus 为硅谷无线系统供应商，面向全球运营商、宽带商及企业

> 漏洞管理关联：网络设备 RCE 漏洞的资产发现与暴露面管理可参考 [[360-quake-cdn-asset-discovery-capabilities]] 中 CDN 与网络设备指纹识别能力，以及 [[360-quake-search-syntax-usage-tips]] 中针对特定厂商设备的批量搜索语法实战。

## IDC 调查：近半数全球运营 IoT 设备威胁用户隐私

IDC 对全球 8.15 亿运营中智能设备调查显示，近 50% 存在隐私威胁。涉及设备类型包括智能音箱、监控摄像头、智能电视、智能门锁、智能玩具等。

### 核心发现
- **规模巨大**：8.15 亿设备基数下的近半数风险设备
- **品类广泛**：覆盖音视频、门禁、娱乐等核心智能家居品类
- **隐私风险**：数据采集、传输、存储全链路存在合规与安全短板

> IoT 安全生态关联：IoT 设备安全守护与漏洞奖励计划可参考 [[360-src-iot-security-protection-plan]] 与 [[360-iot-security-grand-competition-2017]] 中 360 IoT 安全守护计划的设备测试、白帽招募与生态建设实践，以及 [[360-tianxun-wireless-intrusion-defense]] 中无线入侵防御系统对 IoT 设备异常行为的检测能力。

## 微软起诉朝鲜 Thallium APT 组织

微软于 2019 年 12 月 18 日向弗吉尼亚州东区联邦法院起诉 Thallium 组织（与朝鲜关联），法院授权微软控制该组织使用的 50 个域名。

### 攻击画像
- **活跃时间**：至少自 2010 年起
- **攻击手法**：鱼叉式网络钓鱼，滥用 Gmail、Yahoo、Hotmail 等合法服务
- **目标广泛**：政府官员、核扩散相关组织/个人、智库、大学、维和与人权组织等
- **法律手段**：通过民事诉讼实现基础设施接管与拆除

> APT 归因与法律反制关联：朝鲜 APT 组织攻击链与 HWP 漏洞利用可参考 [[hwp-vulnerability-exploitation-north-korea]] 与 [[north-korea-apt-operations-south-korea]] 中对 Lazarus、Kimsuky、Andariel 等组织的深度归因分析，以及 [[apt-c-08-mobile-attack-analysis]] 中移动端 APT 攻击基础设施溯源方法。

## 纽约特奥会邮箱被劫持实施定向钓鱼

纽约特奥会（服务 6.7 万+ 特殊运动员）邮件服务器于圣诞节前后遭入侵，攻击者利用其向历史捐赠者发送定向钓鱼邮件。官方确认仅联系信息泄露，财务数据未受影响。

### 事件特征
- **非营利组织成高价值目标**：捐赠者名单具备精准社工价值
- **邮箱劫持即服务**：合法发件人信誉用于绕过反垃圾邮件网关
- **响应机制**：及时通知受影响捐赠者，明确风险边界

> 社工攻击与邮件安全关联：钓鱼邮件攻击链与企业邮件防护可参考 [[social-engineering-attack-techniques]] 中 2019 年电信诈骗高频手法统计与攻击链复盘，以及 [[360-quake-financial-anti-phishing-case-study]] 中基于空间测绘数据的金融反钓鱼实战案例。

## 交叉引用索引

| 事件主题 | 关联知识页面 | 关联维度 |
|----------|--------------|----------|
| 城市网络安全评级 | [[360-local-security-brain]]、[[360-quake-extended-threat-intelligence-application]] | 攻击面管理、本地安全大脑 |
| 恶意浏览器扩展 | [[xmind-xss-to-rce-vulnerability]]、[[wechat-pc-v8-rce-0day-analysis]] | 扩展供应链、浏览器内核攻击面 |
| Cloud Hopper 供应链间谍 | [[cobalt-strike-team-server-quake-scanning]]、[[quake-extended-threat-intelligence-application]] | C2 溯源、供应链风险监控 |
| 联邦网络战略 | [[2020-cybersecurity-predictions]]、[[cyberspace-surveying-mapping-theory-framework]] | 战略预测、测绘支撑国策 |
| Ruckus 路由器 RCE | [[360-quake-cdn-asset-discovery-capabilities]]、[[360-quake-search-syntax-usage-tips]] | 网络设备资产发现、批量搜索实战 |
| IoT 隐私威胁 | [[360-src-iot-security-protection-plan]]、[[360-tianxun-wireless-intrusion-defense]] | IoT 守护计划、无线入侵防御 |
| 朝鲜 Thallium APT | [[hwp-vulnerability-exploitation-north-korea]]、[[north-korea-apt-operations-south-korea]]、[[apt-c-08-mobile-attack-analysis]] | APT 归因、攻击链、移动端溯源 |
| 非营利组织邮箱劫持 | [[social-engineering-attack-techniques]]、[[360-quake-financial-anti-phishing-case-study]] | 社工手法统计、空间测绘反钓鱼 |

## 同期每日安全看点归档

- [[daily-security-digest-20191230]] — 2019-12-30：Google XSS、Metasploit DoS、移动端渗透测试、Fuzzing 漏洞挖掘
- [[daily-security-digest-20200101]] — 2020-01-01：Travelex 勒索软件、星球大战钓鱼、供应链投毒、特斯拉自动驾驶、加密 DNS、小米摄像头、星巴克 API 泄露、汇丰异常扣费

---

*本页面基于 2019-12-31 每日安全看点原文归档整理，旨在构建可交叉引用的结构化安全知识库入口。*

## 来源

- [360数字安全-201909-202001_014](../sources/360数字安全-201909-202001_014.md)
