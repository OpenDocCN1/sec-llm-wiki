---
title: Gamaredon APT组织针对乌克兰政府军事目标的持续网络间谍活动
description: 俄罗斯国家级APT组织Gamaredon利用武器化文档模板注入技术，对乌克兰政府、军事、外交及执法部门实施长期定向钓鱼攻击，攻击链包含VBA宏、VBScript持久化、动态DNS
  C2基础设施，体现网络行动与实体军事行动的深度融合趋势
category: ai-security
tags:
- Gamaredon
- APT
- 俄罗斯
- 乌克兰
- 网络间谍
- 鱼叉式钓鱼
- 模板注入
- 威胁情报
- C2基础设施
- 地缘政治网络战
date: 2019-12-01
updated: '2026-11-20'
---

## 概述

俄罗斯国家级APT组织 **Gamaredon**（又称 "Gamaredon Group"、"Primitive Bear"、"ACTINIUM"）自2013年起持续针对乌克兰开展网络间谍活动。2019年10月以来，威胁情报公司 **Anomali** 披露该组织新一轮攻击活动，目标锁定乌克兰政府官员、军事人员、外交官及执法部门。攻击利用 **武器化文档模板注入** 技术，通过鱼叉式钓鱼邮件投递恶意 DOCX 文档，结合 VBA 宏、VBScript 持久化机制及动态 DNS C2 基础设施，实施多阶段选择性载荷投放。此活动再次印证 **网络行动与实体军事行动深度融合** 的地缘政治网络战新常态。

> 关联背景：2019年APT攻击趋势显示地缘政治驱动下的国家级攻击常态化，详见 [[2019-apt-annual-review]] 中关于 APT28 干扰乌克兰大选、供应链攻击常态化等趋势分析。

## 攻击组织画像

### Gamaredon 组织概况

| 属性 | 详情 |
|------|------|
| **别名** | Gamaredon Group、Primitive Bear、ACTINIUM、Shitter |
| **归属** | 俄罗斯联邦安全局（FSB）关联，公认国家级赞助 |
| **首次发现** | 2013年 |
| **主要目标** | 乌克兰政府、军事、外交、执法、智库等关键实体 |
| **核心 TTPs** | 鱼叉式钓鱼、模板注入、动态 DNS C2、受感染域名复用、ccTLD 滥用 |
| **关键披露** | Palo Alto Networks (2017)、Cybaze-Yoroi ZLab (2019夏)、Anomali (2019秋)、CERT-UA (2019) |

### 基础设施特征

- **C2 基础设施**：大量使用动态 DNS 服务（如 no-ip、duckdns 等）作为命令控制服务器，便于快速变更 IP 规避封锁
- **域名策略**：利用受感染合法域名、俄罗斯/乌克兰国家代码顶级域名（`.ru`、`.ua`）、俄罗斯托管服务商分发恶意软件
- **载荷分发**：恶意文档不直接包含宏，而是通过模板注入从远程下载含宏的 `.dot` 模板文件，降低静态检测率

> 同类基础设施分析方法论可参考 [[360-quake-jarm-tls-fingerprinting]] 中的 TLS 指纹识别与 C2 溯源技术，以及 [[cobalt-strike-team-server-quake-scanning]] 的 Team Server 指纹提取实战。

## 攻击链技术解析

### 整体感染流程

```mermaid
graph LR
    A[鱼叉式钓鱼邮件] --> B[武器化 DOCX 诱饵文档]
    B --> C[模板注入：远程下载 .dot 模板]
    C --> D[VBA 宏自动执行]
    D --> E[写入 VBScript 至启动文件夹]
    E --> F[持久化：修改注册表禁用宏警告]
    E --> G[重启后 HTTP GET 请求动态 DNS C2]
    G --> H{目标价值评估}
    H -- 高价值目标 --> I[投放二阶段有效载荷]
    H -- 低价值目标 --> J[自我清理删除痕迹]
```

### 关键技术细节

#### 武器化文档模板注入
- **诱饵文档内容**：针对性强，涉及第聂伯罗（Dnipro）控制系统军事事务、非政府组织 Detector Media 报告、乌克兰外交部公文
- **模板注入机制**：文档打开时自动从远程 URL 下载 `.dot` 模板文件（包含恶意 VBA 宏），利用 Word 合法功能绕过宏安全策略
- **优势**：文档本身不含宏代码，规避静态特征检测；远程模板可动态更新、按目标投放差异化载荷

#### VBA 宏与 VBScript 协同持久化
- **VBA 宏行为**：
  - 将 VBScript 文件写入用户启动文件夹（`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\`）
  - 修改注册表 `HKCU\Software\Microsoft\Office\<version>\Word\Security\AccessVBOM` 等键值，禁用宏安全警告
- **VBScript 行为**：
  - 系统重启后自动执行
  - 向动态 DNS C2 发起 HTTP GET 请求，获取加密的二阶段载荷
  - 实现「仅高价值目标投放载荷」的选择性攻击策略

#### 选择性载荷投放与反取证
> Anomali 报告原文："Only when the attacker determines that the currently infected target warrants a second-stage payload will the file be sent; otherwise, the file deletion will continue in its loop to delete evidence of the attacker's activity."

- **目标画像机制**：通过首阶段信息收集（系统信息、用户身份、网络环境等）判断目标价值
- **证据清理**：非核心目标持续执行文件删除循环，擦除攻击痕迹，增加溯源难度
- **运作纪律**：体现国家级 APT 组织的谨慎 OPSEC（作战安全）素养

## 威胁情报关联与归因分析

### 多源情报印证时间线

| 时间 | 机构/报告 | 核心发现 |
|------|-----------|----------|
| 2017 | Palo Alto Networks | 首次命名 "Gamaredon Group"，披露针对乌克兰攻击细节 |
| 2019 夏 | Cybaze-Yoroi ZLab | 发现疑似 Gamaredon 关联活动，发布《东欧的俄罗斯阴影：乌克兰国防部战役》 |
| 2019 秋 | CERT-UA | 将多起针对乌军事/执法部门攻击归因于 Gamaredon |
| 2019-10+ | Anomali | 披露新攻击波，确认模板注入技术、选择性载荷投放、动态 DNS C2 |

### TTPs 一致性验证
- **动态 DNS C2**：贯穿 2017-2019 所有活动
- **受感染域名/ccTLD 滥用**：基础设施复用模式稳定
- **鱼叉式钓鱼 + 诱饵文档**：核心初始访问向量未变
- **目标集高度重合**：乌克兰政府、军事、执法、外交四大核心垂直领域

> 归因分析方法论可参考 [[hwp-vulnerability-exploitation-north-korea]] 中朝鲜 APT 利用 HWP 漏洞的归因链条分析，以及 [[gallium-apt-telecom-targeting]] 的电信行业 APT 战术技术程序画像。

## 地缘政治背景与战略意图

### 网络行动与实体军事的融合

文章指出：**"就俄罗斯而言，它的网络行动有时是为了配合武装部队的活动。"** 这一观点与 2019 年全球网络安全态势高度吻合：

1. **情报准备战场**：长期潜伏收集军事部署、指挥体系、后勤补给等战术情报
2. **战时协同效应**：网络攻击可配合实体进攻实现「软杀伤+硬打击」叠加（如 2022 年俄乌冲突前夕的擦除恶意软件攻击、Viasat 卫星通信瘫痪）
3. **灰色地带博弈**：低烈度持续网络渗透构成「低于战争门槛」的战略消耗

> 2022 年网络安全回顾中详细记录了俄乌冲突引发的破坏性擦除恶意软件浪潮，详见 [[2022-cybersecurity-year-review]]。

### 战略价值评估

| 维度 | 评估 |
|------|------|
| **情报价值** | 极高：覆盖乌克兰核心决策链条（外交-军事-执法） |
| **技术成熟度** | 高：模板注入、选择性投放、反取证一体化工具链 |
| **作战纪律** | 严：目标画像、载荷分级、痕迹清理体系化 |
| **战略意图** | 长期战略情报搜集 + 危机时刻网络协同作战准备 |

## 防御检测与缓解建议

### 检测规则方向

| 检测层面 | 关键指标 (IOCs/行为) |
|----------|----------------------|
| **邮件网关** | 含 `.docx` 附件的针对性邮件、发件人域名伪造、诱饵主题关键词（军事、外交、执法） |
| **终端 EDR** | Word 进程 (`WINWORD.EXE`) 发起网络连接下载 `.dot` 文件、VBA 宏写入启动文件夹 VBScript、注册表修改宏安全设置 |
| **网络流量** | 动态 DNS 域名解析请求、非标准端口 HTTP 通信、C2 心跳周期性请求 |
| **威胁情报** | 已知 Gamaredon C2 域名/IP/证书指纹、恶意文档哈希、模板 URL 模式 |

### 缓解措施

1. **禁用/限制模板注入**：组策略禁止 Word 自动加载远程模板（`Block HTTP/HTTPS URLs in document templates`）
2. **宏安全策略**：强制启用「禁用所有宏并不通知」、仅允许受信任位置签名宏
3. **启动项监控**：监控 `%Startup%` 目录新增 `.vbs`/`.js`/`.ps1` 脚本
4. **动态 DNS 封锁**：网络层面封锁已知恶意动态 DNS 提供商域名，或实施 DNS 沉降
5. **针对性钓鱼演练**：针对涉密/关键岗位人员开展实战化模拟演练，提升识别能力
6. **威胁狩猎**：利用 [[360-quake-jarm-tls-fingerprinting]] 等空间测绘能力主动发现内网资产异常通信

## 关联知识库页面

- [[2019-apt-annual-review]] — 2019 年 APT 攻击趋势全景，含地缘政治驱动、供应链攻击常态化等宏观背景
- [[2019-cybersecurity-year-review]] — 2019 年十大标志性安全事件，含 APT28 干扰乌克兰大选
- [[gallium-apt-telecom-targeting]] — 微软披露 GALLIUM 组织针对电信行业的 JBoss 漏洞利用与横向移动 TTPs
- [[apt-c-08-mobile-attack-analysis]] — 蔓灵花 (APT-C-08) 移动端攻击链分析，对比不同 APT 组织技术特征
- [[hwp-vulnerability-exploitation-north-korea]] — 朝鲜 APT 利用 HWP 漏洞定向钓鱼韩国目标的完整利用链
- [[microsoft-dcu-apt-domain-seizure]] — 微软 DCU 利用法律手段接管 APT28 (Fancy Bear) 等组织恶意域名基础设施
- [[360-quake-jarm-tls-fingerprinting]] — JARM TLS 指纹识别技术在 C2 基础设施溯源中的应用
- [[cobalt-strike-team-server-quake-scanning]] — Cobalt Strike Team Server 指纹提取与全网资产发现实战
- [[2022-cybersecurity-year-review]] — 2022 年俄乌冲突网络战复盘：擦除恶意软件、卫星通信瘫痪、云身份安全新战场
- [[2020-cybersecurity-predictions]] — CYFIRMA 2020 预测：地缘政治网络战、国家级黑客组织动态、黑客即服务模式

## 参考资料

1. Anomali, "Russian Gamaredon Hackers Back Targeting Ukraine Officials", SecurityWeek, 2019
2. Cybaze-Yoroi ZLab, "The Russian Shadow in Eastern Europe: Ukrainian MoD Campaign", Yoroi Blog, 2019
3. Palo Alto Networks Unit 42, "Gamaredon Group Toolset Evolution", 2017
4. CERT-UA, "Threat Reports on Gamaredon Activities", 2019
5. 零日情报局微信公众号，"瞄准乌克兰政府和军事网络，俄罗斯APT黑客团体再发新攻击", 2019-12

---

*本页面基于零日情报局微信公众号归档文章沉淀，结合威胁情报公开报告交叉验证构建。旨在为 APT 威胁画像、攻击链建模、防御规则编写提供结构化知识基座。*

## 来源

- [360数字安全-201909-202001_074](../sources/360数字安全-201909-202001_074.md)
