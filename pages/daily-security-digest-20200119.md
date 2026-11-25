---
title: 301在路上每日安全快报 2020-01-19：以色列选举应用泄露645万选民数据、路易斯安那州勒索软件应急响应、Bitbucket被滥用托管恶意软件、Realtek
  DLL劫持漏洞、Trello配置失误泄露数据、美防部发布CMMC 1.0框架
description: 301在路上微信公众号2020年1月19日发布的每日安全快报，汇总以色列选举应用Elector泄露645万选民数据、美国路易斯安那州因勒索软件攻击频发建立网络安全应急响应小组、黑客滥用Bitbucket云存储托管恶意软件感染超50万主机、Realtek修复Windows
  HD音频驱动DLL劫持漏洞CVE-2019-19705、Trello用户配置失误导致敏感数据泄露、美国国防部正式发布网络安全成熟度模型认证CMMC 1.0框架等核心安全事件。
category: ai-security
tags:
- 301在路上
- 每日安全快报
- 数据泄露
- 勒索软件
- 供应链攻击
- DLL劫持
- 配置失误
- CMMC
- 选举安全
- Bitbucket
- Realtek
- Trello
- 2020年
date: 2020-01-19
updated: '2026-11-26'
---

## 概述

本期快报为 301在路上 微信公众号 2020 年 1 月 19 日发布的每日安全快报（第 58 期），聚焦六大核心安全事件：以色列选举应用严重泄露选民隐私、美国路易斯安那州因勒索软件攻击频发启动全州级应急响应、攻击者滥用 Bitbucket 合法云存储平台分发恶意软件感染超 50 万主机、Realtek 修复 Windows 音频驱动 DLL 劫持漏洞、Trello 用户公开看板配置导致企业敏感数据被搜索引擎索引、美国国防部发布 CMMC 1.0 认证框架强化供应链安全基线。

## 以色列选举应用 Elector 泄露 645 万选民数据

### 事件详情
以色列报纸 *Haaretz* 披露，由第三方公司 Feed-b 开发运营的选举应用 **Elector** 存在严重配置缺陷，导致 **6,453,254 名** 以色列选民的完整个人信息在一段时间内处于无限制公开访问状态。泄露字段包括：
- 全名、身份证号
- 住址、性别、电话号码
- 选民自行提供的其他个人数据

### 根因分析
各政党为便于联络支持者、引导投票而推出选举类应用，但 Feed-b 管理不善，未对后端存储实施访问控制与加密保护。尽管事后迅速修复，但数据已面临被批量下载、撞库、精准画像等二次利用风险。

### 关联知识
- [[301-zai-lushang-wechat-archive-201508-202208]] 中记录了 301在路上 对选举安全、隐私合规的长期关注
- [[critical-infrastructure-cyber-attack-trends]] 指出关键基础设施（含选举系统）面临供应链攻击与配置失误双重威胁
- [[privacy-data-leakage-blackmarket-analysis]] 分析此类大规模公民数据泄露如何流入黑产链条

## 美国路易斯安那州因勒索软件攻击频发建立网络安全应急响应小组

### 事件背景
路易斯安那州近期多地政府相继遭遇勒索软件攻击，州长公开呼吁地方政府领导人重视数据保护，并宣布成立 **网络安全紧急响应小组**，成员包括：
- 技术服务办公室
- 国土安全部门
- 路易斯安那州警察
- 路易斯安那国民警卫队
- 大学安全专家团队

### 应对措施
- 寻求防范攻击的系统性方法，力争使该州成为网络安全领域标杆
- 承诺引导联邦拨款，在巴吞鲁日建设网络安全中心
- 推动全州范围内的威胁情报共享与应急演练常态化

### 关联知识
- [[360-2019-ransomware-annual-review]] 复盘 2019 年全球勒索软件趋势，含 GandCrab、Ryuk、Sodinokibi 等家族对政府机构的定向攻击
- [[ransomware-history-30-year-evolution]] 深度分析 DoppelPaymer 等勒索软件的双重勒索模式演进
- [[360-security-awareness-ransomware]] 沉淀 360 解密大师应急响应实战与防御指引体系

## 攻击者滥用 Bitbucket 托管恶意软件感染超 50 万主机

### 攻击手法
Cybereason 研究人员发现，黑客大量利用 **Bitbucket** 等合法代码托管平台存储恶意 Payload，通过伪装盗版商业软件（Adobe Photoshop、Microsoft Office 等）诱导用户下载执行。已确认投放的 7 类恶意软件：
| 恶意软件家族 | 类型 | 典型行为 |
|--------------|------|----------|
| Predator | 信息窃取 | 凭证收集、键盘记录 |
| Azorult | 信息窃取 | 浏览器数据、加密钱包窃取 |
| Evasive Monero Miner | 挖矿木马 | 隐蔽占用 CPU/GPU 算力 |
| STOP (Djvu) | 勒索软件 | 文件加密勒索 |
| Vidar | 信息窃取 | 表单自动填充、币圈钱包窃取 |
| Amadey bot | 僵尸网络 | 下载执行二阶段 Payload |
| IntelRapid | 间谍木马 | 系统侦察、横向移动辅助 |

### 影响规模
- 全球 **超 50 万台商用计算机** 被感染
- 新增感染量与损失仍在持续增长
- 主要受害群体：寻找盗版软件的个人用户与中小企业

### 关联知识
- [[software-download-station-supply-chain-attacks]] 分析 2345 等下载站供应链投毒的完整攻击链
- [[cobalt-strike-team-server-quake-scanning]] 论述合法云服务被滥用为 C2 基础设施的溯源方法
- [[synopsys-ossra-2020-report]] 揭示开源供应链中 75% 代码库含已知漏洞、49% 含高危漏洞的现状

## Realtek 修复 Windows HD 音频驱动 DLL 劫持漏洞 (CVE-2019-19705)

### 漏洞技术细节
- **组件**：Realtek Windows HD Audio 驱动程序包（版本 1.0.0.8855 及更早）
- **进程**：`RAVBg64.exe`（已签名的 HD 音频后台进程）
- **根因**：使用 Microsoft Visual Studio 2005 MFC 导致程序自动从当前工作目录 (CWD) 加载资源 DLL，且未验证 DLL 签名
- **利用条件**：攻击者需在可写目录植入同名恶意 DLL，诱导进程加载
- **影响**：持久化驻留、恶意软件植入、绕过签名校验与 EDR 检测

### 修复方案
Realtek 在 **8857 及更高版本** 的 HD Audio 驱动程序包中修复该问题，建议用户通过 Windows Update 或厂商官网更新驱动。

### 关联知识
- [[apt-c-06-darkhotel-group-profile]] 记录 Darkhotel (APT-C-06) 利用 DLL 劫持实现供应链攻击与持久化的多个实战案例
- [[thinmon-backdoor-framework-technical-analysis]] 深度剖析 Thinmon 后门通过劫持 `TPWinPrn.dll` 实现 DLL 劫持持久化的技术细节
- [[360-local-security-brain]] 介绍 360 本地安全大脑对 0day/1day 漏洞的微补丁/虚拟补丁免疫能力

## Trello 用户配置失误导致敏感数据被搜索引擎索引

### 泄露详情
Naked Security 报告指出，大量 Trello 用户错误将看板设置为 **Public（公开）**，导致以下敏感数据被 Google 等搜索引擎通过特殊 "dork" 语法直接检索：
- 员工姓名、住址、绩效评级
- 公司内部培训视频、流程文档
- 项目管理凭据、API Key 等凭证信息

### 根因与教训
- SaaS 协作平台默认权限模型易被误解
- 缺乏数据分级与访问控制审计机制
- 搜索引擎索引放大了配置失误的暴露面

### 关联知识
- [[elasticsearch-nightlionsecurity-wiping-campaign-2020]] 分析 Elasticsearch 裸库被自动化攻击擦除数据的类似暴露面管理失效案例
- [[quake-extended-threat-intelligence-application]] 论述 360 Quake 如何通过攻击面管理 (ASM) 发现影子 IT 资产与配置错误
- [[360-quake-cdn-asset-discovery-capabilities]] 介绍网络空间测绘在 CDN 资产发现与暴露面收敛中的实战能力

## 美国国防部发布 CMMC 1.0 框架强化供应链安全基线

### 框架核心内容
**网络安全成熟度模型认证 (CMMC) 1.0** 正式发布，要求至 **2026 年** 所有参与国防采购投标的承包商必须满足相应等级认证。框架采用 **五级认证模型**，聚焦网络安全实践与流程成熟度：

| 级别 | 定位 | 核心要求 |
|------|------|----------|
| Level 1 | 基础网络卫生 | 保护联邦合同信息 (FCI)，执行基础实践 (如 NIST 800-171 子集) |
| Level 2 | 中级网络卫生 | 文档化实践，保护受控非密信息 (CUI)，引入部分 NIST 800-171 控制 |
| Level 3 | 良好网络卫生 | 管理制度化，全面落实 NIST 800-171 110 项控制，建立资源保障机制 |
| Level 4 | 主动防御 | 评审测量实践，针对 APT 高级威胁，部署主动检测与响应能力 |
| Level 5 | 优化/渐进 | 持续优化，全生命周期标准化流程，具备高级威胁狩猎与自适应防御能力 |

### 保护对象
- **联邦合同信息 (FCI)**：非公开的政府合同相关信息
- **受控非密信息 (CUI)**：需保护但未定密的敏感信息（技术数据、人员档案等）

### 战略意图
通过分级认证替代此前的自我证明模式，消除国防工业基础 (DIB) 分包商层级间的安全短板，构建 **"纵深防御、供应链可信、合规可验证"** 的新型国防供应链安全生态。

### 关联知识
- [[cybersecurity-review-measures-interpretation]] 深度解读《网络安全审查办法》对关键信息基础设施供应链安全的合规要求
- [[360-attack-defense-strategy-cyber-range]] 记录 360 "知立打" 战略与实网攻防靶场在供应链安全验证中的实践
- [[360-new-generation-security-capability-framework]] 沉淀 360 新一代安全能力框架中 "十大基础设施作战体系" 对供应链风险的映射覆盖
- [[critical-infrastructure-cyber-attack-trends]] 分析供应链攻击成为关键基础设施威胁的核心趋势之一

## 小结与趋势研判

| 事件类别 | 核心启示 | 防御建议 |
|----------|----------|----------|
| 选举/政务应用数据泄露 | 第三方供应链成最大弱点 | 引入零信任架构，强制最小权限、持续验证、数据分级加密 |
| 勒索软件针对政府高频攻击 | 地方政府防护资源不足、应急能力薄弱 | 建立省/州级网络安全联防体系，引入威胁情报订阅与专家驻场服务 |
| 合法云平台被滥用分发恶意代码 | 信任边界模糊，传统信誉阻断失效 | 部署基于行为的沙箱检测、软件供应链完整性校验 (SBOM)、二进制相似性分析 |
| 驱动层 DLL 劫持漏洞长期存在 | 签名机制非万能，加载顺序缺陷长期未根治 | 推广 Windows Defender Application Control (WDAC)、启用内核模式代码签名 (KMCI) 强制策略 |
| SaaS 协作平台配置失误成泄露主因 | 影子 IT 与数据分级缺位 | 落地 CASB (Cloud Access Security Broker)、自动化配置审计、敏感数据发现与脱敏 |
| 国防供应链强制分级认证 (CMMC) | 合规从"自我证明"转向"第三方评估" | 提前对标 NIST 800-171/800-53，建立证据链管理平台，开展实战化红蓝对抗验证 |

## 交叉引用索引

- [[301-zai-lushang-wechat-archive-201508-202208]] — 301在路上 历年安全快报与深度专题归档总索引
- [[360-2019-ransomware-annual-review]] — 2019 年勒索软件年度态势复盘与家族画像
- [[software-download-station-supply-chain-attacks]] — 软件下载站供应链投毒攻击链深度复盘
- [[apt-c-06-darkhotel-group-profile]] — Darkhotel (APT-C-06) 利用 DLL 劫持与供应链攻击的完整 TTPs 画像
- [[quake-extended-threat-intelligence-application]] — 360 Quake 攻击面管理 (ASM) 三空间映射框架与实战案例
- [[cybersecurity-review-measures-interpretation]] — 《网络安全审查办法》核心条款与供应链合规实操指引
- [[360-new-generation-security-capability-framework]] — 360 新一代安全能力框架：四大认知、八大方法论、十大基础设施
- [[critical-infrastructure-cyber-attack-trends]] — 关键基础设施网络攻击四大演进趋势与实战案例库

## 来源

- [360数字安全-202001-202009_427](../sources/360数字安全-202001-202009_427.md)
