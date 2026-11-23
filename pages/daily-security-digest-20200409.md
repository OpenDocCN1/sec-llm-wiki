---
title: 301在路上每日安全快报第88期：SOS Online Backup泄露、IPv4拍卖、Firefox 0day、Twitter缓存泄露、Zoom加密争议、Chrome
  SameSite回滚、Safari零日、Magecart MakeFrame
description: 归档2020年4月9日301在路上微信公众号发布的每日安全快报第88期，涵盖云备份配置错误泄露1.35亿记录、互联网先驱Jun Murai拍卖1470万IPv4地址、Firefox两个严重0day漏洞修复、Twitter私信缓存泄露风险、Zoom加密虚假宣传、Chrome暂时回滚SameSite
  Cookie、Safari相机劫持零日漏洞获赏7.5万美元、Magecart Group 7新型窃取器MakeFrame等八大安全热点事件。
category: uncategorized
tags:
- 301在路上
- 每日安全快报
- 数据泄露
- Elasticsearch配置错误
- IPv4地址拍卖
- Firefox零日漏洞
- Twitter隐私
- Zoom安全
- SameSite Cookie
- Safari漏洞
- Magecart
- 供应链攻击
- 2020年4月
date: '2020-04-09'
updated: '2026-11-23'
---

## 概述

本页面沉淀「301在路上」微信公众号 2020 年 4 月 9 日发布的 **每日安全快报第 88 期** 内容。该期快报汇总了云备份配置错误导致大规模数据泄露、IPv4 地址稀缺性引发的高价值拍卖、浏览器零日漏洞与隐私缺陷、视频会议软件加密宣传争议、Cookie 安全策略紧急回滚、苹果 Safari 相机劫持零日漏洞高额奖励、以及 Magecart 攻击组织新型窃取器等八大核心安全事件，折射出 2020 年新冠疫情期间远程办公激增背景下的安全威胁全景。

## 核心事件详情

### SOS Online Backup Elasticsearch 配置错误泄露 1.35 亿记录

**事件概况**：号称「世界最安全的在线备份」服务商 SOS Online Backup 因 Elasticsearch 数据库配置错误，导致约 **1.35 亿条客户信息记录** 暴露在公网，包含 70 GB 账户元数据（架构、参数、描述、管理元数据），覆盖其云服务全方位。

**关键点**：
- 研究团队 vpnMentor 发现并披露
- 非孤例：前不久加拿大云备份商 Data Deposit Box 亦遭类似泄露，27 万份个人文档外泄
- Gartner 预测：到 2025 年，**99% 的云安全问题将源于客户自身配置错误**，配置错误将持续为数据泄露首因

**关联洞察**：云资产配置管理与持续监测的重要性凸显，参考 [[360-asset-security-management-service]] 中关于攻防演练场景下的资产全生命周期管理与漏洞管理能力。

---

### 互联网先驱 Jun Murai 拍卖 1470 万 IPv4 地址

**事件概况**：IPv6 倡导者、日本互联网之父 **Jun Murai** 宣布出售逾 **1400 万个 IPv4 地址**（约 1470 万），收益将以信托基金形式用于提升亚太地区互联网服务、缩小数字鸿沟。

**市场价值**：
- 单个 IPv4 地址价格 20–30 美元
- 总估值 **2.94–4.41 亿美元**，预计筹资约 **3 亿美元**
- 一次性释放如此大量未用地址前所未见，除 Google、Facebook 等巨头外，有线通信、跨国运营商亦将激烈竞争

**意义**：若收益能助力 IPv6 部署、缩小数字鸿沟并增强互联网整体安全性，将被视为成功范式。

---

### Firefox 修复两个严重 0day 漏洞（CVE-2020-6819 / CVE-2020-6820）

**事件概况**：Mozilla 紧急发布 **Firefox 74.0.1** 与 **Firefox ESR 68.6.1**，修复内存管理中的两个 **use-after-free** 严重漏洞，攻击者可借此在浏览器上下文执行任意代码。

**关键点**：
- 官方优先推送补丁，事后再展开调查
- 建议所有用户立即更新
- 2020 年 Mozilla 第二次修复 Firefox 0day（1 月曾修复针对中日用户的漏洞）

**关联背景**：浏览器零日漏洞高频出现，凸显浏览器安全对抗常态化；可参考 [[360-src-browser-generic-vulnerability-reward-policy-2017]] 了解厂商侧漏洞奖励规则演进。

---

### Twitter 私信缓存泄露风险（Firefox 启发式缓存缺陷）

**事件概况**：Twitter 官方披露，**Firefox 启发式缓存机制** 导致用户在公用/共享电脑上使用 Firefox 访问 Twitter 时，下载归档或收发私信等非公开信息可能在登出后仍残留浏览器缓存（缓存期 7 天）。

**根因分析**：
- Twitter 未为私信响应添加 `Cache-Control: no-store` 指令
- 其他浏览器在 `Content-Disposition` 存在时会禁用启发式缓存，**Firefox 未禁用**
- 反映厂商跨浏览器缓存行为测试缺失的普遍现象

**防护建议**：避免在公共设备登录敏感账户；定期清理浏览器缓存；开发端需显式设置敏感接口缓存控制头。

---

### Zoom 加密方案虚假宣传遭实锤

**事件概况**：加拿大多伦多大学公民实验室逆向工程发现，**Zoom 宣称的「AES-256 端到端加密」不实**：
- 实际仅在 **ECB 模式** 下使用 **AES-128** 密钥
- 密钥由 Zoom 服务器生成，**部分密钥来自中国服务器**
- 其「端到端加密」定义与业界标准定义存在显著差距

**背景**：疫情致使 Zoom 使用量暴增，安全性受高度关注。同期快报 [[daily-security-digest-20200414]] 亦记录 Zoom 凭证填充导致账号暗网泄露事件。

---

### Chrome 暂时回滚 SameSite Cookie 策略

**事件概况**：Chrome 工程总监 Justin Schuh 宣布 **暂时回滚 SameSite Cookie 强制策略**，以保障疫情期间提供基础服务（银行、在线购物、政府、医疗）网站的稳定性。

**权衡逻辑**：
- SameSite 旨在禁用第三方 Cookie，提升隐私与安全
- 但强制启用导致部分站点崩溃，影响民生服务连续性
- Google 承诺后续恢复推进

**技术关联**：Cookie 安全属性演进与 Web 兼容性博弈，参考 [[http3-quic-protocol-security-analysis]] 中关于协议演进与部署兼容性的讨论。

---

### Safari 相机劫持零日漏洞，苹果支付 7.5 万美元奖励

**事件概况**：安全研究员 **Ryan Pickren** 通过模糊测试发现 Safari **7 个零日漏洞**，涉及 URI 解析、Web 源管理、安全上下文初始化，**其中 3 个可诱骗用户访问恶意站点进而劫持摄像头**。苹果共支付 **75,000 美元** 奖励。

**启示**：
- 零日漏洞挖掘仍是高投入高回报领域
- 浏览器复杂攻击面（解析器、源策略、上下文隔离）持续暴露新缺陷
- 厂商 Bug Bounty 机制有效激励白帽披露，可对比 [[360-src-8th-anniversary-thank-you-2020]] 中 360 SRC 八周年社区运营与奖励体系演进。

---

### Magecart Group 7 新型窃取器 "MakeFrame" 感染至少 19 网站

**事件概况**：威胁组织 **Magecart Group 7** 开发新型数据收集器 **MakeFrame**，于 1 月 24 日首现，已发现多版本（从明文 JS 到加密混淆，含开发调试版及版本号），通过注入受害站点窃取支付数据。

**技术特征**：
- RiskIQ 确认三种不同混淆版本共存
- 攻击者持续迭代以绕过检测、扩大受害面
- 典型 **Magecart 供应链/表单劫持** 攻击模式

**关联威胁**：Web 供应链攻击持续升级，参考 [[software-download-station-supply-chain-attacks]] 中软件下载站投毒案例，及 [[hotel-pms-security-vulnerabilities]] 关于第三方供应链风险的系统性分析。

## 同期快报交叉引用

本期为第 88 期，前后期快报已归档，形成 2020 年 4–5 月安全态势连续观测序列：
- [[daily-security-digest-20200414]] 第 95 期：Zoom 凭证填充、Sodinokibi 勒索软件、TikTok 明文传输、Google/Apple 接触者追踪 API
- [[daily-security-digest-20200421]] 第 100 期：任天堂账户漏洞、Facebook 2.67 亿数据泄露、IoT 僵尸网络、Google BeyondCorp、Sandboxie 开源
- [[daily-security-digest-20200422]]：费加罗报 74 亿记录泄露、Firefox Private Relay、印度 Aarogya Setu 隐患、OpenSSL PoC、气隙数据窃取、Roblox 内部威胁
- [[daily-security-digest-20200424]] 第 101 期：WHO/盖茨基金会凭证泄露、NHS 机器学习、IBM IDRM 零日、OpenSSL DoS、恶意机器人流量、FCC 频段争议、dForce DeFi 被盗归还
- [[daily-security-digest-20200506]]：Toll 集团勒索泄露、Synopsys OSSRA 报告、Google Play 下架蠕虫应用、Maze 勒索再袭、AgentTesla/Dridex 激增、Q1 数据泄露创新高
- [[daily-security-digest-20200519]]：Verizon DBIR 云配置错误趋势、德国 BND 监控限制、澳大利亚邮政事件、Sanixer 凭证贩卖、QNAP NAS 漏洞、澳数字健康机构泄露

早期快报亦可参考：[[daily-security-digest-20191207]]、[[daily-security-digest-20200108]]。

## 知识沉淀与启示

| 维度 | 观察 | 启示 |
|------|------|------|
| **云配置安全** | 连续两起云备份商 ES 配置错误泄露 | 资产发现、配置审计、持续监测需纳入常态化运营；参考 [[360-asset-security-management-service]] 实践 |
| **IPv4 稀缺经济** | 单次拍卖 3 亿美元量级 | 地址资源货币化加速 IPv6 部署动力；数字鸿沟治理可引入市场机制 |
| **浏览器 0day 常态化** | Firefox 月级 0day 修复、Safari 高额奖励 | 浏览器成核心攻击面；厂商需强化 SDL、Fuzzing、沙箱隔离；白帽生态建设关键 |
| **隐私工程缺失** | Twitter 缓存头缺失、Zoom 加密虚宣 | 隐私合规需落实到工程细节（Cache-Control、加密模式、密钥管理）；第三方审计必要 |
| **供应链攻击进化** | Magecart MakeFrame 多版本迭代 | Web 依赖链监测、完整性校验、CSP 策略部署成刚需 |
| **危机期安全权衡** | Chrome 回滚 SameSite 保民生服务 | 安全策略推进需评估业务连续性影响，建立分级回滚机制 |

## 相关页面

- [[301-in-road-wechat-archive-index]] （待建立，301在路上微信归档总索引）
- [[cloud-security-trust-model]] 云安全信任模型与配置管理演进
- [[360-asset-security-management-service]] 360 资产安全管理服务实践
- [[360-src-browser-generic-vulnerability-reward-policy-2017]] 浏览器漏洞奖励规则
- [[360-src-8th-anniversary-thank-you-2020]] SRC 社区运营与白帽激励
- [[software-download-station-supply-chain-attacks]] 软件供应链投毒案例
- [[hotel-pms-security-vulnerabilities]] 第三方供应链风险系统性分析
- [[http3-quic-protocol-security-analysis]] 协议演进与部署兼容性
- 系列快报：[[daily-security-digest-20191207]]、[[daily-security-digest-20200108]]、[[daily-security-digest-20200414]]、[[daily-security-digest-20200421]]、[[daily-security-digest-20200422]]、[[daily-security-digest-20200424]]、[[daily-security-digest-20200506]]、[[daily-security-digest-20200519]]

---

> 页面来源：301在路上微信公众号「快报⁸⁸丨‘世界最安全的在线备份’提供商遭数据泄露」原文归档整理。  
> 更新日期：2020-04-09 | 维护者：数字知识库策展人

## 来源

- [360数字安全-202001-202009_248](../sources/360数字安全-202001-202009_248.md)
