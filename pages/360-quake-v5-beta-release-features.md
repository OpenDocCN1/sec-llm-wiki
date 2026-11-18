---
title: 360 Quake V5.0 Beta 版本发布：设计语言重塑与核心功能优化详解
description: 详细记录 360 Quake V5.0 Beta 版本的全新设计语言与功能优化：简约视觉风格、新用户检索引导与高级语法示例、信息分类布局重构、收藏语句内嵌搜索框、经典/列表双视图切换、产品组件指纹聚合、IP
  详情历史快照与 OCR 识别、模糊搜索补充、专题交互从三步简化至两步、报告模块更名为研究、IP 归属高精定位至 2km 粒度等核心特性。
category: ai-security
tags:
- 360 Quake
- 网络空间测绘
- V5.0 Beta
- 产品迭代
- UI 重设计
- 检索引导
- 双视图模式
- IP 高精定位
- OCR 识别
- 攻击面管理
date: 2023-03-15
updated: '2026-11-19'
---

## 概述

360 Quake 网络空间测绘平台于 2023 年初推出 **V5.0 Beta 版本**，此次迭代以「真正解决用户问题」为核心驱动，综合大量用户反馈，从 **设计语言** 与 **功能优化** 两大维度展开重构。新版本通过统一布局与组件建立一致的视觉表达，强化关键信息聚焦，重新分配内容分类与聚合逻辑，并为不同层级用户提供差异化引导机制，显著提升平台的包容性与检索效率。

> **体验入口**：登录 Quake 平台后，点击右上角 **「NEW BETA」** 按钮即可跳转体验；或直接访问 `https://beta.quake.360.cn/quake/welcome`。

---

## 设计语言：简约视觉与交互式理念

### 统一视觉体系
- **简约视觉风格**贯穿全平台，通过统一「布局」「组件」建立一致的视觉表达，降低认知负荷。
- **交互式设计理念**：聚焦关键信息、重新分配内容分类与聚合、增加友好可见的使用引导机制。

### 新用户检索引导与高级语法示例
针对初次使用用户，检索列表页引入 **人性化引导推荐**：
- **热门搜索**、**检索引导** 助力快速达成首次检索。
- 基础引导不足时，点击 **「更多高级语法」** 一键跳转对应帮助文档。
- 检索列表初次进入即触发常用功能帮助引导（交互式高亮提示）。

> 该机制与后续 V5.2 版本推出的 **智能语法推荐** 形成演进脉络，详见 [[quake-intelligent-syntax-recommendation]]。

---

## 核心功能优化

### 信息分类布局重构（检索结果页）
- **左右分区明确**：左侧数据聚合（筛选项）与右侧列表内容明确分区，信息相关性更强。
- **IP/域名字段优化**：字段信息重组为 **基础信息**、**网站信息**、**证书字段** 三大维度。
- **全局导出按钮强调化**：由弱按钮升级为强调型，显著降低寻找成本。
- **一键排除干扰信息**：常用筛选条件调整为开关样式，当前选择状态直观可见。

### 收藏语句内嵌搜索框
- **收藏/历史检索条件**并入搜索框内部，支持即时保存与快速调用，取消原独立收藏列表，操作路径缩短。

### 经典/列表双视图切换
- 提供 **经典模式**（卡片式）与 **列表模式**（表格式）双视角呈现检索数据，用户可按偏好任意切换，兼顾概览与细节对比需求。

### 产品组件指纹聚合
- 结果列表中新增 **产品组件图标**，点击即可一键聚合查看该组件的全部资产记录，便于指纹层面的横向关联分析。

> 该能力与 [[quake-cdn-asset-discovery-capabilities]] 中的 CDN 指纹库、[[quake-aggregation-analysis-enhancement]] 的多维聚合分析形成协同。

### IP 详情历史快照与 OCR 识别
- **历史快照一览**：IP 详情页集成历史快照时间轴，过往测绘记录无遗漏。
- **OCR 文字内容识别**：快照画面支持 OCR 文字提取，**一键复制** 识别结果，大幅提升取证与溯源效率。

### 模糊搜索补充
- 针对 **无特定检索目标** 的探索性场景，新增模糊搜索入口，降低检索门槛，适配资产发现早期的广撒网需求。

### 专题交互从三步简化至两步
- 以 **效率** 为核心指标，将原专题交互流程由三步压缩至两步，在保持逻辑清晰前提下实现更顺畅的自然操作体验。

### 报告模块更名为「研究」
- **语义澄清**：原「报告」模块正式更名为 **「研究」**，避免用户将「自动生成报告」的认知与「安全研究文章」混淆。
- **内容定位**：Quake 依托独有数据资源与技术引擎，针对网络空间重要组件及漏洞安全等级进行聚类分析，定期输出安全研究文章。
- **自动报告功能**：官方说明正在研发中，后续将补全自动化报告能力。

### IP 归属高精定位至 2km 粒度
- **数据层融合**：结合网络空间测绘数据与地理信息，实现 **以地理信息为第一视角的反查**。
- **定位精度**：IP 高精定位粒度达到 **2km**。
- **地图交互筛选**：通过地图绘制操作可达成 ASN、运营商、归属信息、端口等多维筛选。
- **权限控制**：该功能面向 **高级用户及以上权限** 开放。
- **战略定位**：高精定位反查数据是 **基础测绘数据的扩充**，支撑城市级资产测绘与监管合规场景。

> 该能力与 [[quake-city-asset-mapping-regulatory]] 的城市级资产测绘方法论、[[quake-extended-threat-intelligence-application]] 的三空间映射框架形成强关联。

---

## 版本演进脉络与关联页面

| 版本/专题 | 核心更新 | 关联知识页面 |
|-----------|----------|--------------|
| **V5.0 Beta**（本页） | UI 重设计、新手引导、布局重构、双视图、指纹聚合、历史快照+OCR、模糊搜索、专题两步化、报告→研究、IP 2km 高精定位 | — |
| V5.1 | 产品层级图分析可视化、检索列表帮助提示抽屉、Response 检索与分词、聚合分析、API 范例更新 | [[360-quake-attacker-oriented-features]] |
| V5.2 | 智能语法推荐（协议深度识别）、检索语法升级、Response 检索优化、API 免费额度调整、积分机制优化 | [[quake-intelligent-syntax-recommendation]] |
| V5.3 | 跳转记录、域名去重、CDN 排除、任务调度优化 | [[quake-search-syntax-usage-tips]] |
| V5.5 | 最新版本更新汇总 | [[360quake-space-mapping-wechat-archive-202011-202304]] |
| 核心理论奠基 | 《网络空间测绘技术的实践与思考》（2021）、SMDN 概念、三大应用领域演进模型 | [[cyberspace-surveying-mapping-theory-framework]] |
| 命名溯源 | 地震勘探类比、大禹治水「堵不如疏」方法论 | [[360-quake-naming-seismic-exploration-analogy]] |

---

## 实战场景映射

| 场景 | V5.0 Beta 关键能力 | 后续版本增强 |
|------|-------------------|--------------|
| **新手上手** | 热门搜索/检索引导/高级语法跳转/列表页交互式引导 | V5.1 抽屉式帮助提示、V5.2 智能语法推荐 |
| **资产精准发现** | 双视图切换、指纹聚合、模糊搜索、IP/域名字段三维重组 | V5.2 协议深度识别推荐、V5.3 跳转记录/CDN排除 |
| **攻击面管理/溯源** | 历史快照+OCR、IP 2km 高精定位、地图交互筛选（ASN/运营商/端口） | [[quake-city-asset-mapping-regulatory]] 城市级持续监测、[[quake-extended-threat-intelligence-application]] 三空间映射 |
| **漏洞应急响应** | 专题两步化、研究模块（安全研究文章） | V5.1 聚合分析、[[quake-aggregation-analysis-enhancement]] 多维画像 |
| **品牌/反钓鱼监控** | 历史快照对比、OCR 取证 | [[quake-financial-anti-phishing-case-study]] 实战案例 |
| **供应链/影子 IT 发现** | 指纹聚合、IP 高精定位反查 | [[quake-extended-threat-intelligence-application]] 大数据库泄露风险/供应链内控 |

---

## 小结

V5.0 Beta 版本通过 **设计语言统一化**、**信息架构重构**、**交互路径极简化** 三大手段，解决了旧版「使用场景复杂、主次不清、认知压力大」的痛点。新版在保持深度用户高级检索能力（高级语法、API、聚合分析）的同时，大幅降低了新用户门槛，并引入 **历史快照 OCR**、**IP 2km 高精定位** 等差异化数据能力，为攻击面管理、资产测绘、应急响应、品牌保护等实战场景提供了更高效的工具链支撑。

> 「~ Happy hunting by using 360-Quake ~」

---

## 交叉引用索引

- 平台综合归档：[[360quake-space-mapping-wechat-archive-202011-202304]]
- 理论奠基文献：[[cyberspace-surveying-mapping-theory-framework]]
- 品牌命名溯源：[[360-quake-naming-seismic-exploration-analogy]]
- V5.1 面向攻击者特性：[[360-quake-attacker-oriented-features]]
- V5.2 智能语法推荐：[[quake-intelligent-syntax-recommendation]]
- 检索语法实战技巧（含 V5.1-V5.3 演进）：[[quake-search-syntax-usage-tips]]
- 聚合分析增强：[[quake-aggregation-analysis-enhancement]]
- CDN 资产发现能力：[[quake-cdn-asset-discovery-capabilities]]
- 城市级资产测绘与监管：[[quake-city-asset-mapping-regulatory]]
- 设备指纹登录限制：[[quake-device-fingerprint-login-restriction]]
- 扩展威胁情报应用：[[quake-extended-threat-intelligence-application]]
- 金融反钓鱼实战：[[quake-financial-anti-phishing-case-study]]
- GitHub Pages 域名接管检测：[[quake-github-pages-domain-takeover-detection]]
- LLM 资产发现实战：[[llm-asset-discovery-via-network-mapping]]
- 360 IoT 安全微信归档：[[360-iot-security-wechat-archive-201908-202107]]

## 来源

- [360Quake空间测绘-202011-202304_64](../sources/360Quake空间测绘-202011-202304_64.md)
