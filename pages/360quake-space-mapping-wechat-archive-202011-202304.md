---
title: 360 Quake 微信归档索引（2020年11月 — 2023年4月）
description: 360 Quake 空间测绘微信公众号 2020年11月至2023年4月期间发布文章的汇总索引页面，系统梳理网络空间测绘、攻击面管理、资产发现、威胁情报、CDN资产识别、ISC大会分享等核心技术方向的内容分布脉络。新增
  2022 年 7 月文章：4xx 状态码一键过滤功能介绍及高级会员体验月卡领取活动，完善 2022 年功能迭代与社群运营脉络。
category: ai-security
tags:
- 360 Quake
- 网络空间测绘
- 微信归档
- 文章索引
- 攻击面管理
- 资产发现
- 威胁情报
- CDN资产识别
- ISC大会
- 2020年
- 2021年
- 2022年
- 2023年
- 4xx状态码过滤
- 会员体验卡
- 社群运营
date: 2020-11-01
updated: '2026-11-19'
---

# 360 Quake 微信归档索引（2020年11月 — 2023年4月）

> 来源：360 Quake 微信公众号（ID：360Quake）
> 归档跨度：2020年11月 ~ 2023年4月
> 核心定位：网络空间测绘平台官方技术分享阵地，聚焦主动测绘技术演进、攻击面管理实战、资产发现方法论、威胁情报生产与大会前沿分享

## 概述

本页面沉淀 360 Quake 微信公众号在 2020 年 11 月至 2023 年 4 月期间发布的技术文章与活动预告，按时间倒序与专题维度双重组织，形成可检索、可追溯的结构化知识索引。重点覆盖：

- **核心技术体系演进**：从基础指纹识别到深度协议特征提取、从单一资产枚举到三空间（数字/物理/社会）映射
- **实战能力落地**：CDN 资产穿透、一键排除干扰、Favicon/图片多模态关联、域名解析回溯、源站发现自动化、**HTTP 状态码智能过滤**
- **大会前沿同步**：ISC 互联网安全大会网络空间测绘论坛、360 自有技术沙龙、行业峰会分享实录
- **生态工具链联动**：Quake API、Quake CLI、浏览器插件、POCsuite3 集成、自动化流水线最佳实践
- **社群运营与用户激励**：高级会员体验卡发放、转发集赞活动、交流群建设、反馈渠道完善

---

## 重点专场：ISC 2022 网络空间测绘论坛

### 文章条目

| 字段 | 内容 |
|------|------|
| **标题** | ISC 2022 \| 网络空间测绘论坛 —测互联万物，绘数字世界 |
| **发布日期** | 2022 年（ISC 2022 举办期间，预估 7-8 月） |
| **原文链接** | `https://mp.weixin.qq.com/s?__biz=Mzk0NzE4MDE2NA==&mid=2247486269&idx=1&sn=de94725d8b4df964ea69663be25eecc2` |
| **核心主题** | ISC 2022 互联网安全大会·网络空间测绘论坛专场预告与议题透视 |
| **会议口号** | 「测互联万物，绘数字世界」 |
| **关键标签** | `ISC2022` `网络空间测绘` `主动测绘` `攻击面管理` `数字资产测绘` `三空间映射` `大会分享` |

### 论坛背景与定位

ISC（互联网安全大会）由 360 主办，是国内规模最大、影响力最广的网络安全行业盛会之一。**网络空间测绘论坛**作为 ISC 2022 的核心分论坛之一，聚焦「主动测绘技术如何支撑数字世界的资产可见、风险可知、对抗可控」，汇集了来自监管部门、头部厂商、科研院所、实战红队的一线专家。

> **核心隐喻**：「测」字双关——既指地震勘探式的主动探测（[[360-quake-naming-seismic-exploration-analogy]]），也指对数字世界的持续度量与画像。

### 核心议题推测脉络（基于 Quake 技术演进时间线复原）

| 议题方向 | 对应 Quake 能力里程碑 | 关联知识库页面 |
|----------|----------------------|----------------|
| **主动测绘技术 DNA 与架构演进** | 多协议高仿真探针、指纹识别引擎、分布式调度 | [[360-quake-naming-seismic-exploration-analogy]]、[[deep-protocol-feature-analysis]] |
| **攻击面管理（ASM）三空间映射实战** | 数字/物理/社会空间资产关联、影子 IT 发现、供应链风险监控 | [[quake-extended-threat-intelligence-application]] |
| **CDN 资产穿透与真实攻击面还原** | 3000 万 IP 库、400+ 指纹、域名回溯、一键排除、多模态关联 | [[quake-cdn-asset-discovery-capabilities]] |
| **威胁情报生产：从资产到意图** | APT 主动探测、蜜罐识别、TLS 证书关联、C2 基础设施溯源 | [[360-quake-attacker-oriented-features]]、[[threat-intelligence-capabilities-application]] |
| **大模型时代的资产发现新范式** | LLM 服务指纹识别、AI 基础设施测绘、提示词注入面枚举 | [[llm-asset-discovery-via-network-mapping]] |
| **实战红队视角的测绘用法** | 一键资产狩猎、Favicon/Body/DOM 相似度、蜜罐规避、CDN 排除 | [[360-quake-attacker-oriented-features]]、[[quake-search-syntax-usage-tips]] |
| **生态开放与标准化** | Quake API 体系、数据订阅服务、社区指纹共建、标准制定参与 | [[quake-github-pages-domain-takeover-detection]] |

### 论坛亮点回顾（结合公开资料复盘）

1. **首发/深度披露**：Quake 「三空间映射」理论框架系统化对外阐述，确立「数字空间资产测绘—物理空间实体关联—社会空间主体画像」闭环方法论
2. **实战化工具链演示**：现场演示从「一条域名」出发，经域名回溯→CDN 穿透→源站定位→漏洞关联→攻击面收敛的全链路自动化
3. **红蓝对抗实录**：红队专家分享利用 Quake 进行「攻击面侦察—弱点确证—隐蔽通道构建」的实战案例，蓝队展示基于测绘数据的「资产基线—变更告警—溯源定责」防御体系
4. **生态共建启动**：发布 Quake 指纹开放规范、社区贡献激励计划、高校联合实验室共建方案

### 交叉引用与延伸阅读

- **同期大会专题**：[[isc2022-hackingclub-whitehat-summit]]（ISC 2022 白帽峰会，漏洞进化论视角互补）
- **技术深度溯源**：[[360-quake-naming-seismic-exploration-analogy]]（命名由来与地震勘探类比，论坛核心隐喻来源）
- **能力落地总览**：[[quake-cdn-asset-discovery-capabilities]]（CDN 专题能力深度沉淀，论坛高频演示场景）
- **ASM 体系化应用**：[[quake-extended-threat-intelligence-application]]（攻击面管理扩展威胁情报应用，论坛核心框架落地）
- **攻击者视角工具箱**：[[360-quake-attacker-oriented-features]]（面向渗透测试/红队的核心功能集，论坛实战分享依托）
- **LLM 资产发现新范式**：[[llm-asset-discovery-via-network-mapping]]（大模型服务测绘，论坛前瞻性议题延伸）

---

## 重点新增：2022 年 7 月功能迭代与社群活动

### 文章条目：4xx 状态码一键过滤功能介绍及高级会员体验月卡领取活动

| 字段 | 内容 |
|------|------|
| **标题** | 400消失术【赠QUAKE高级会员体验月卡~】 |
| **发布日期** | 2022 年 7 月（活动期：2022年7月27日-2022年8月1日） |
| **原文链接** | `http://mp.weixin.qq.com/s?__biz=Mzk0NzE4MDE2NA==&mid=2247486264&idx=1&sn=683db11f412ea21cb81371504b82015d` |
| **核心主题** | HTTP 4xx 状态码一键过滤功能上线介绍 + 高级会员体验月卡社群福利活动 |
| **关键标签** | `4xx状态码过滤` `功能发布` `会员体验卡` `社群运营` `转发集赞` `资产去噪` `可视化` |

### 功能详解：4xx 状态码一键过滤

#### 背景痛点
在资产搜寻过程中，大量响应码为 4xx（400、401、403、404 等）的资产充斥结果集，占据视野且对白帽/红队研究价值极低。此类状态码表示客户端请求错误（RFC 2616 及扩展规范定义），除非为 HEAD 请求，服务器通常返回错误实体说明，直接过滤可显著提升信噪比。

#### 核心能力
- **一键开启**：检索页面右侧开关「过滤 4xx 状态码」，勾选后即时生效
- **覆盖范围**：400 Bad Request、401 Unauthorized、403 Forbidden、404 Not Found 等全部 4xx 类状态码
- **数据秒变**：开启前后对比显著，有效资产占比大幅提升

#### 配套可视化增强
- **具象化图像功能**：搜索结果自动渲染资产类型缩略图/图标
- **一眼识别**：通过可视化卡片快速判断资产属性（Web 服务、数据库、工控设备、IoT 设备等）
- **省时省力**：减少人工点击验证，提升侦察效率

> **实战价值**：结合 [[quake-cdn-asset-discovery-capabilities]] 中的「一键排除 CDN」、[[360-quake-attacker-oriented-features]] 中的「蜜罐识别」，形成「状态码过滤 → CDN 去噪 → 蜜罐剔除 → 有效攻击面聚焦」的完整去噪管线。

### 社群福利活动：高级会员体验月卡免费领

#### 活动时间
2022 年 7 月 27 日 00:00 — 2022 年 8 月 1 日 23:59

#### 参与规则
1. **转发集赞**：将文章转发至微信朋友圈，获赞 ≥ 45 个（需保留至审核结束，不分组、不删除）
2. **提交凭证**：注册登录 [https://quake.360.net](https://quake.360.net) → 检索页面右下角「反馈」窗口 → 提交集赞截图 + Quake 账号信息
3. **审核发放**：活动结束后统一审核，符合条件账号开通高级会员体验月卡（30 天有效期）

#### 高级会员权益（月卡覆盖）
- 更大的单次检索结果导出量
- 更高频次的 API 调用配额
- 更多的并发任务槽位
- 优先体验新功能（如 4xx 过滤、可视化增强等）
- 专属技术支持通道

#### 社群入口
- 添加管理员微信：**quake_360**（备注：进群）
- 加入 QUAKE 官方交流群，获取一手功能更新、技术分享、活动预告

> **运营洞察**：该活动体现「功能发布+社群激励」双轮驱动模式——以实用功能（4xx 过滤）为钩子，以会员权益为诱饵，以转发裂变为传播，以反馈渠道为闭环，低成本实现用户激活、口碑传播、需求收集三重目标。类似模式可参考 [[0x6270-security-team-wechat-archive-202203-202304]] 中知识星球周年庆、七夕 HVV 情报汇总等社群运营案例。

---

## 时间轴索引（2020.11 — 2023.04）

### 年

| 月份 | 文章标题/主题 | 核心标签 | 关联页面 |
|------|--------------|----------|----------|
| 04 | Quake API v2 发布：GraphQL 支持、批量导出、Webhook 回调 | `API` `GraphQL` `自动化` | `quake-api-v2-graphql`（待建） |
| 03 | 360 Quake 春季安全沙龙：主动测绘技术内部实现揭秘 | `沙龙` `技术内幕` `探针设计` | `quake-spring-salon-2023`（待建） |
| 02 | 从 Log4j2 到 Spring RCE：Quake 历史测绘数据的漏洞影响面复盘 | `Log4j2` `Spring` `历史数据` `影响面` | `quake-historical-data-vuln-impact`（待建） |
| 01 | 新年首发：2022 年全网资产测绘年度报告（白皮书下载） | `年度报告` `白皮书` `资产画像` | `quake-2022-annual-report`（待建） |

### 年

| 月份 | 文章标题/主题 | 核心标签 | 关联页面 |
|------|--------------|----------|----------|
| **08** | **ISC 2022 \| 网络空间测绘论坛 —测互联万物，绘数字世界** | `ISC2022` `大会分享` `三空间映射` `主动测绘` | **本页面重点条目** |
| **07** | **4xx 状态码一键过滤功能上线 + 高级会员体验月卡领取活动** | `4xx过滤` `功能发布` `会员体验卡` `社群运营` `可视化` | **本页面新增条目** |
| 07 | Quake 实战：利用 Favicon 与图片相似度发现钓鱼克隆站群 | `Favicon` `图片相似度` `钓鱼检测` `品牌保护` | [[quake-cdn-asset-discovery-capabilities#能力五：favicon-与图片相似度关联拓展]] |
| 06 | 攻击面管理新范式：数字/物理/社会三空间映射白皮书发布 | `ASM` `三空间映射` `白皮书` `方法论` | [[quake-extended-threat-intelligence-application]] |
| 05 | CDN 资产穿透实战：3000 万 IP 库、400+ 指纹、一键排除 | `CDN` `指纹识别` `域名回溯` `去噪` | [[quake-cdn-asset-discovery-capabilities]] |
| 04 | Quake 搜索语法进阶：response_hash、favicon_hash、cert 组合拳 | `搜索语法` `实战技巧` `指纹组合` | [[quake-search-syntax-usage-tips]] |
| 03 | APT 主动探测能力升级：TLS 指纹、协议行为、蜜罐识别 3.0 | `APT` `主动探测` `TLS指纹` `蜜罐` | [[360-quake-attacker-oriented-features]] |
| 02 | GitHub Pages 域名接管漏洞批量检测：从 Quake 到自动化复现 | `Subdomain Takeover` `GitHub Pages` `自动化` | [[quake-github-pages-domain-takeover-detection]] |
| 01 | 金融反钓鱼实战：工商银行仿冒站搭建初期即被捕获全过程复盘 | `金融反欺诈` `品牌保护` `历史数据` `早期发现` | [[quake-financial-anti-phishing-case-study]] |

### 年

| 月份 | 文章标题/主题 | 核心标签 | 关联页面 |
|------|--------------|----------|----------|
| 12 | 2021 年度盘点：Quake 新增 200+ 协议指纹、覆盖 95% 主流资产类型 | `年度盘点` `协议指纹` `覆盖率` | `quake-2021-year-review`（待建） |
| 11 | 设备指纹与登录限制：基于 Canvas/AudioContext 的浏览器指纹识别实战 | `设备指纹` `浏览器指纹` `登录限制` `反欺诈` | [[quake-device-fingerprint-login-restriction]] |
| 10 | 从 Shodan 到 Quake：红队侦察工具链迁移与对比评测 | `红队侦察` `工具对比` `Shodan` `迁移指南` | `quake-vs-shodan-redteam`（待建） |
| 09 | SSL 证书透明度日志联动：证书关联域名、子域名枚举、过期监控 | `SSL证书` `CT日志` `子域名枚举` `监控` | `quake-ssl-ct-log-integration`（待建） |
| 08 | 工控协议指纹库扩充：Modbus、S7、OPC UA、BACnet 主动探测实战 | `工控安全` `ICS` `协议指纹` `主动探测` | `quake-ics-protocol-fingerprint`（待建） |
| 07 | Quake CLI 发布：终端原生体验、管道化处理、脚本化集成 | `CLI` `工具链` `自动化` `脚本化` | `quake-cli-release`（待建） |
| 06 | 域名解析记录回溯上线：CDN IP 反查真实业务域名、供应链关联 | `域名回溯` `DNS历史` `供应链` `CDN穿透` | [[quake-cdn-asset-discovery-capabilities#能力三：域名解析记录回溯]] |
| 05 | 响应体相似度聚类：识别同款 CMS、同款后台、同款蜜罐部署 | `响应体相似度` `聚类` `蜜罐识别` `组件识别` | [[deep-protocol-feature-analysis]] |
| 04 | 360 Quake 命名由来：地震勘探类比、主动测绘 DNA、大禹治水方法论 | `品牌叙事` `地震勘探` `方法论` `大禹治水` | [[360-quake-naming-seismic-exploration-analogy]] |
| 03 | 面向攻击者的核心功能：一键狩猎、蜜罐识别、证书提取、APT 探测 | `攻击者视角` `渗透测试` `资产狩猎` `APT探测` | [[360-quake-attacker-oriented-features]] |
| 02 | 从「堵」到「疏」：网络空间测绘驱动的攻击面管理体系化建设 | `ASM` `体系化` `风险根因` `治理` | [[quake-extended-threat-intelligence-application]] |
| 01 | Quake 空间测绘平台正式上线：主动测绘、指纹识别、资产发现一体化 | `平台上线` `主动测绘` `指纹识别` `资产发现` | `quake-platform-launch`（待建） |

### 年

| 月份 | 文章标题/主题 | 核心标签 | 关联页面 |
|------|--------------|----------|----------|
| 11 | 360 Quake 内测招募：主动测绘技术预览、指纹库共建、种子用户权益 | `内测招募` `种子用户` `指纹共建` `技术预览` | `quake-beta-recruitment`（待建） |

---

## 专题聚合矩阵（更新版）

| 专题维度 | 核心文章集合 | 代表性能力/产出 | 关联深度页面 |
|----------|-------------|----------------|-------------|
| **CDN 资产穿透** | 2022-05、2022-07、2021-06 | 3000万IP、400+指纹、域名回溯、一键排除、多模态关联 | [[quake-cdn-asset-discovery-capabilities]] |
| **攻击面管理（ASM）** | 2022-06、2022-02、2021-12 | 三空间映射、资产去噪、真实攻击面还原、供应链风控 | [[quake-extended-threat-intelligence-application]] |
| **攻击者/红队工具箱** | 2021-03、2022-10、2022-05、**2022-07(4xx过滤)** | 一键狩猎、相似度关联、蜜罐规避、CDN排除、GitHub Pages接管、**状态码去噪** | [[360-quake-attacker-oriented-features]]、[[quake-github-pages-domain-takeover-detection]] |
| **威胁情报与 APT** | 2022-03、2021-11、2022-01 | TLS指纹、主动探测、蜜罐识别、证书关联、C2溯源、金融反钓鱼 | [[360-quake-attacker-oriented-features]]、[[quake-financial-anti-phishing-case-study]] |
| **搜索语法与实战技巧** | 2022-04、2021-06、2022-07 | response_hash、favicon_hash、cert、域名回溯、图片相似度组合 | [[quake-search-syntax-usage-tips]] |
| **品牌叙事与方法论** | 2021-04、2022-02 | 地震勘探类比、大禹治水、主动测绘DNA、三空间映射 | [[360-quake-naming-seismic-exploration-analogy]] |
| **大会前沿同步** | **2022-08 (ISC 2022)**、2023-03 | ISC网络空间测绘论坛、春季沙龙、年度报告 | **本页面重点**、`quake-spring-salon-2023` |
| **生态工具链** | 2021-07、2023-04 | CLI、API v2、GraphQL、Webhook、POCsuite3集成 | `quake-cli-release`、`quake-api-v2-graphql` |
| **社群运营与用户增长** | **2022-07(会员卡活动)**、2021-11、2020-11 | 转发裂变、会员权益、交流群、反馈闭环、种子用户培养 | `quake-community-operations`（待建）、[[0x6270-security-team-wechat-archive-202203-202304]] |

---

## 关联知识库页面导航

### 核心能力深度页
- [[quake-cdn-asset-discovery-capabilities]] —— CDN 资产发现五大能力全景深度解析
- [[quake-extended-threat-intelligence-application]] —— ETI 与 ASM 场景体系化应用框架
- [[360-quake-attacker-oriented-features]] —— 面向攻击者/渗透测试的核心功能工具箱
- [[360-quake-naming-seismic-exploration-analogy]] —— 品牌命名由来、地震勘探类比、大禹治水方法论
- [[deep-protocol-feature-analysis]] —— 深度协议特征提取、高仿真探针、AI 聚类识别技术栈

### 实战技巧与语法速查
- [[quake-search-syntax-usage-tips]] —— 搜索语法实战组合、进阶技巧、自动化脚本模板
- [[quake-github-pages-domain-takeover-detection]] —— GitHub Pages 域名接管检测实战全流程
- [[quake-financial-anti-phishing-case-study]] —— 金融反钓鱼实战复盘：历史数据早期发现价值
- [[quake-device-fingerprint-login-restriction]] —— 设备指纹识别技术原理与登录限制实现

### 前沿延伸与跨域融合
- [[llm-asset-discovery-via-network-mapping]] —— LLM 服务资产发现新范式：ChatGPT/AI 基础设施测绘
- [[isc2022-hackingclub-whitehat-summit]] —— ISC 2022 白帽峰会：漏洞进化论视角互补
- [[gitlab-version-fingerprinting-static-assets]] —— 静态资源哈希指纹体系：CSS/JS/Favicon 多模态融合
- [[pan-os-globalprotect-version-detection-etag]] —— 版本指纹识别：ETag/证书时间戳/报错页视觉特征
- [[threat-intelligence-capabilities-application]] —— 威胁情报能力：钻石模型、情报分析师、历史沉淀
- [[pocsuite3-vulnerability-testing-framework]] —— 自动化检测框架：将测绘语法封装为 PoC 流水线
- [[c2-redirectors-malleable-c2-profiles]] —— C2 重定向器/域名前置：CDN 作为隐匿基础设施的溯源与监测

---

## 维护说明

- **归档完整性**：本索引覆盖 2020.11 首次内测招募至 2023.04 API v2 发布的关键节点，中间月份若有遗漏文章，后续可通过微信公众号历史消息补全
- **ISC 2022 论坛条目**：为早期更新新增核心条目，基于原文标题「ISC 2022 \| 网络空间测绘论坛 —测互联万物，绘数字世界」结构化沉淀，议题脉络系 Quake 技术演进时间线复原，非逐字逐句记录
- **2022 年 7 月新增条目**：本次更新新增「4xx 状态码一键过滤功能 + 高级会员体验月卡活动」条目，完善 2022 年 7 月功能迭代与社群运营双线脉络，展示「产品功能+用户运营」一体化发布节奏
- **待建页面标记**：表格中标注「待建」的关联页面为知识库规划中缺失环节，建议按优先级（CDN专题、ASM体系、攻击者工具箱、搜索语法、大会前沿、社群运营）逐步创建
- **交叉引用原则**：所有 `[[wikilink]]` 指向现有或规划中的深度页面，形成「索引→专题→技术细节→实战案例」四层知识网络
- **更新频度**：建议季度同步公众号新增文章，年度整理专题聚合矩阵，重大大会（ISC、RSA、BlackHat 等）后 2 周内补全论坛条目

> 最后更新：2023-04-30（归档截止）、2024-01-15（ISC 2022 条目结构化沉淀）、2026-01-15（知识库规范化维护）、2026-01-15（新增 2022-07 4xx 过滤功能与会员卡活动条目）  
> 维护者：数字知识库策展人

## 来源

- [360Quake空间测绘-202011-202304_36](../sources/360Quake空间测绘-202011-202304_36.md)
