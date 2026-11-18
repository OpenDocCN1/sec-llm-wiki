---
title: 360 Quake 空间测绘：GlobalProtect PAN-OS 版本检测与全网资产分布实战（2020-2023）
description: 记录 360 Quake 微信归档中关于 GlobalProtect PAN-OS 版本检测方法的文章条目，详解利用 ETag/Last-Modified
  响应头中的十六进制时间戳反推 PAN-OS 发布版本的技术原理，配合 Pocsuite3 自动化检测框架，并披露全网测绘实战数据：116,898 独立 IP、185
  万服务条目，按国家/省份分布统计，完善 2020-2023 期间 Quake 技术分享脉络。新增 2022-11-23 测绘引擎技巧分享直播预告条目。
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- GlobalProtect
- PAN-OS
- 版本指纹识别
- ETag
- Last-Modified
- Pocsuite3
- CVE-2020-2021
- CVE-2020-2034
- CVE-2021-3064
- 资产测绘
- 漏洞风险评估
- 空间测绘语法
- 微信归档
- 直播预告
- 技巧分享
date: 2022-07-01
updated: '2026-11-18'
---

# 360 Quake 空间测绘：GlobalProtect PAN-OS 版本检测与全网资产分布实战（2020-2023）

> 来源：360 Quake 空间测绘微信公众号文章《GlobalProtect门户的PAN-OS版本检测方法》
> 发布时间：2022 年 7 月（推测，基于归档序列）
> 关联归档：[[360quake-space-mapping-wechat-archive-202011-202304]]

## 概述

本页面沉淀 360 Quake 微信归档中关于 **GlobalProtect 门户 PAN-OS 版本检测方法** 的技术分享文章。文章核心贡献在于：

1. **检测原理创新**：利用 GlobalProtect 门户 HTTP 响应头中 `ETag` 或 `Last-Modified` 字段携带的十六进制时间戳，反推 PAN-OS 版本发布日期，进而关联历史高危漏洞（CVE-2020-2021、CVE-2020-2034、CVE-2021-3064）影响版本，实现**无需认证的远程版本指纹识别与漏洞风险评估**。
2. **工程化落地**：基于 **Pocsuite3** 漏洞测试框架编写自动化检测脚本，支持精准匹配与模糊匹配（±1/2 天容差），批量化处理全网资产。
3. **全网测绘实证**：使用 Quake 空间测绘语法 `app:"PaloAlto-GlobalProtect"` 进行全网资产普查，获得 **116,898 独立 IP、1,854,078 服务条目** 的规模化分布数据，并按国家/省份维度统计 TOP 5 分布，为攻击面管理（ASM）与供应链风险治理提供量化基线。

该条目是 2020-2023 期间 Quake 技术分享脉络中**版本指纹识别、自动化检测框架集成、全网测绘数据落地**三大主线的重要交汇节点。

## 微信归档文章索引（2020-11 ~ 2023-04）

> 本节汇总 360 Quake 微信公众号在 2020 年 11 月至 2023 年 4 月期间发布的主要文章条目，按时间倒序排列，便于溯源检索。

| 发布时间 | 文章标题 | 类型 | 核心看点 | 关联页面 |
|----------|----------|------|----------|----------|
| 2023-03 | 金融反钓鱼实战：利用 Quake 历史数据回溯捕获仿冒工行钓鱼站 | 实战案例 | 历史数据回溯、LLM 资产发现、钓鱼站画像 | [[quake-financial-anti-phishing-case-study]]、[[llm-asset-discovery-via-network-mapping]] |
| 2022-12 | 堵不如疏：利用 360 Quake 网络空间测绘数据看清风险根因 | 方法论升级 | 从堵漏到疏导、数据库泄露 35 万+ 量化、数据订阅商业化 | [[360quake-space-mapping-wechat-archive-202011-202304#堵不如疏：利用-360-quake-网络空间测绘数据看清风险根因]] |
| **2022-11-23** | **B站直播｜360Quake测绘引擎技巧分享～** | **直播预告** | **Quake 语法基础、协议深度识别、信息聚合、漏洞挖掘/资产搜集/资产跟踪分析实战技巧** | **本页面新增条目** |
| 2022-07 | GlobalProtect 门户的 PAN-OS 版本检测方法 | 技术深度 | ETag/Last-Modified 时间戳版本指纹、Pocsuite3 自动化、全网 11w+ 资产实证 | **本页面核心深度解读** |
| 2021-03 | 测绘中的深度协议特征技术：重塑网络安全防护的新视角 | 技术架构 | HTTP/DOM/JS/重定向链多维特征、AI 聚类分析（K-means/CNN/NLP/时序/图网络） | [[deep-protocol-feature-analysis]] |
| 2020-11 | Quake 公众号创刊号：空间测绘定位与指纹识别基础能力 | 创刊号 | 空间测绘定位、指纹识别基础能力发布 | [[360quake-space-mapping-wechat-archive-202011-202304]] |

### 2022-11-23 直播预告详情

**文章标题**：B站直播｜360Quake测绘引擎技巧分享～  
**发布时间**：2022 年 11 月中旬（直播前）  
**直播时间**：**2022 年 11 月 23 日 18:00**  
**直播地址**：http://live.bilibili.com/26430278  
**分享主题**：**360 Quake 测绘引擎技巧分享**  
**分享大纲**：
- 以 Quake 丰富的语法为基础
- 协议深度识别技术解析
- 信息聚合方法论
- Quake 在漏洞挖掘、资产搜集、资产跟踪与分析中的实际应用
- 实用技巧分享

**分享者**：**孙爱民**  
- 人称「村里第一个『黑客』」
- 物联网安全研究员、漏洞赏金猎人
- 初创公司技术负责人
- 技术方向：代码审计、IoT 安全、高效摸鱼、Python 开发、漏洞情报、漏洞挖掘、逆向工程

**活动奖励**：
- 直播前转发文章至微信朋友圈，扫码参加抽奖
- 获奖名额 16 人，随机免费送奖品池 3-5 件奖品
- 联系微信：`quake_360`（备注验证），符合要求寄送奖品

**社群入口**：
- 添加管理员微信：`quake_360`，备注「进群」
- 邀请加入 QUAKE 交流群

> 该直播是 Quake 官方首次系统性对外分享测绘引擎实战技巧，配合后续 12 月「堵不如疏」方法论文章与 2023 年 3 月金融反钓鱼实战，形成「技巧分享 → 方法论升级 → 实战落地」的完整输出闭环。

## 检测原理：从 ETag 时间戳到 PAN-OS 版本映射

### 核心发现

向 GlobalProtect 门户（典型路径 `/global-protect/login.esp`）发送 HTTP HEAD 请求，响应头中存在 `ETag` 或 `Last-Modified` 字段：

```bash
$ curl -skI https://example.com/global-protect/login.esp
ETag: "6ed55e85022f"
```

`ETag` 最后 8 字符 `5e85022f` 为**十六进制 Unix 时间戳**，十进制为 `1585775151`，转换为人类可读时间：

```bash
$ date -d @1585775151
```

得到的日期即为该 PAN-OS 版本的**发布日期或修订日期**。结合官方版本发布时间表（`version-table.txt`），即可反推具体版本号。

### 版本映射表示例

| PAN-OS 版本 | 发布日期 |
|-------------|----------|
| 7.0.1       | Jul 3 2015 |
| 8.1.14      | 2020-03-31 (对应时间戳 1585775151) |
| 9.1.3       | 2020-07-?? |
| ...         | ... |

### 实战判定示例

某目标 `ETag` 对应日期为 `2020-03-31`，映射版本为 **8.1.14**。根据漏洞影响版本表：

| CVE 编号 | 影响版本范围 | 8.1.14 是否受影响 |
|----------|--------------|-------------------|
| CVE-2020-2021 | PAN-OS 8.1.* < 8.1.15 | **是** |
| CVE-2020-2034 | PAN-OS 8.1.* < 8.1.15 | **是** |
| CVE-2021-3064 | PAN-OS 8.1.* < 8.1.17 | **是** |

**结论**：该目标存在认证绕过、命令注入、远程代码执行三类高危漏洞风险，需立即修补。

> 技术细节深度解析见：[[pan-os-globalprotect-version-detection-etag]] —— 专门页面详细记录 ETag/Last-Modified 字段解析、时间戳转换、版本映射表构建、精准/模糊匹配算法、Pocsuite3 脚本完整实现及运行结果示例。

## 自动化检测实现：基于 Pocsuite3 框架

### 核心代码模块

1. **版本表加载**  
   解析 `version-table.txt`，构建 `{版本号: 发布日期(date对象)}` 字典。

```python
def load_version_table(version_table: str) -> dict:
    with open(version_table, "r") as f:
        entries = [line.strip().split() for line in f.readlines()]
    return {" ".join(e[1:]), datetime.strptime(e[0], "%b %d %Y").date() for e in entries}
```

2. **日期匹配算法**  
   支持精准匹配（n=0）与模糊匹配（n=±1, ±2 天），返回匹配版本列表及精度标识。

```python
def check_date(version_table: dict, target_date: datetime.date) -> list:
    matches = []
    for n in [0, 1, -1, 2, -2]:
        nearby_date = target_date + timedelta(days=n)
        versions = [v for v, d in version_table.items() if d == nearby_date]
        if not versions: continue
        precision = "exact" if n == 0 else "approximate"
        matches.append({"date": nearby_date, "versions": versions, "precision": precision})
    return matches
```

3. **HTTP 探测与头部提取**  
   发送请求，优先解析 `ETag`，回退 `Last-Modified`，提取时间戳并调用匹配函数。

4. **Pocsuite3 集成**  
   继承 `POCBase` 类，实现 `_verify`/`_attack` 方法，标准化输出 JSON 结果，支持批量扫描、结果导出。

### 运行效果

脚本输出包含：目标 URL、提取的时间戳、转换日期、匹配版本列表、匹配精度、关联 CVE 编号、风险等级。

> 框架使用详情见：[[pocsuite3-vulnerability-testing-framework]] —— Pocsuite3 安装、目录结构、PoC 编写规范、自动化扫描模式、结果导出格式等工程化指南。

## 全网测绘实战数据：Quake 空间测绘语法与分布统计

### 测绘语法

```text
app: "PaloAlto-GlobalProtect"
```

### 核心规模指标

| 指标 | 数值 | 说明 |
|------|------|------|
| **独立 IP 数量** | **116,898** | 全网暴露 GlobalProtect 门户的唯一 IP 地址数 |
| **服务条目总数** | **1,854,078** | 含多端口、多协议、多虚拟主机的服务实例总数 |
| **测绘引擎** | 360 Quake | IPv4/IPv6 全空间覆盖，2 小时/轮全网扫描周期 |

### 全球国家分布 TOP 5

| 排名 | 国家/地区 | 服务条目数 | 占比估算 |
|------|-----------|------------|----------|
| 1 | 美国 | 693,523 | ~37.4% |
| 2 | 中国 | 119,222 | ~6.4% |
| 3 | 德国 | 66,272 | ~3.6% |
| 4 | 澳大利亚 | 64,492 | ~3.5% |
| 5 | 印度 | 55,982 | ~3.0% |

> 美国遥遥领先，符合 Palo Alto Networks 主流市场分布；中国位列第二，反映大型企业、金融、运营商、政务等关键行业广泛部署。

### 中国国内省份分布 TOP 5

| 排名 | 省份/直辖市/特区 | 服务条目数 | 备注 |
|------|------------------|------------|------|
| 1 | 台湾 | 43,831 | 占国内总量 36.8%，高度集中 |
| 2 | 北京 | 20,384 | 首都政企、互联网头部厂商密集 |
| 3 | 广东 | 13,676 | 粤港澳大湾区经济活跃度高 |
| 4 | 上海 | 13,522 | 金融、跨国企业总部集中 |
| 5 | 香港 | 13,493 | 国际金融中心、数据中心密集 |

> 台湾地区数量显著高于大陆省份，可能与早期网络建设、特定行业合规要求、设备采购习惯等因素相关，值得结合 [[quake-financial-anti-phishing-case-study|金融反钓鱼实战]] 中的地域化资产画像进一步分析。

## 漏洞关联与风险评估矩阵

### 核心 CVE 影响版本对照表

| CVE 编号 | 漏洞类型 | CVSS 评分 | 影响版本范围（节选） | 修复版本基线 |
|----------|----------|-----------|----------------------|--------------|
| CVE-2020-2021 | 认证绕过 | 9.8 (Critical) | 8.1.* < 8.1.15, 9.0.* < 9.0.9, 9.1.* < 9.1.3, 8.0.* | ≥ 8.1.15 / 9.0.9 / 9.1.3 |
| CVE-2020-2034 | OS 命令注入 | 9.8 (Critical) | 7.1.*, 8.0.*, 8.1.* < 8.1.15, 9.0.* < 9.0.9, 9.1.* < 9.1.3 | 同上 |
| CVE-2021-3064 | 远程代码执行 | 9.8 (Critical) | 8.1.* < 8.1.17 | ≥ 8.1.17 |

### 风险评估流程

```mermaid
flowchart LR
    A[Quake 测绘<br>app:PaloAlto-GlobalProtect] --> B[批量 HTTP HEAD<br>提取 ETag/Last-Modified]
    B --> C[十六进制时间戳<br>→ 发布日期]
    C --> D[版本映射表匹配<br>精准/模糊]
    D --> E[关联 CVE 影响版本<br>判定是否受影响]
    E --> F[风险分级输出<br>Critical/High/Medium]
    F --> G[资产归属关联<br>CMDB/供应链图谱]
    G --> H[整改工单自动生成<br>ASM 闭环]
```

> 该流程是 [[quake-extended-threat-intelligence-application|Quake 赋能扩展威胁情报（ETI）与攻击面管理（ASM）]] 五大场景中「资产发现与漏洞关联」场景的典型实例。

## 技术脉络定位：2020-2023 Quake 分享演进中的里程碑

| 时间节点 | 主题 | 核心贡献 | 关联页面 |
|----------|------|----------|----------|
| 2020-11 | Quake 公众号创刊 | 空间测绘定位、指纹识别基础能力发布 | [[360quake-space-mapping-wechat-archive-202011-202304]] |
| 2021-03 | 深度协议特征技术 | HTTP/DOM/JS/重定向链多维特征提取、AI 聚类分析 | [[360quake-space-mapping-wechat-archive-202011-202304#测绘中的深度协议特征技术：重塑网络安全防护的新视角（2023-03）]] |
| **2022-07** | **GlobalProtect PAN-OS 版本检测** | **响应头时间戳版本指纹、Pocsuite3 自动化、全网 11w+ 资产实证** | **本页面核心深度解读** |
| **2022-11-23** | **测绘引擎技巧分享直播** | **Quake 语法/协议识别/信息聚合实战技巧首次系统性公开分享** | **本页面新增归档条目** |
| 2022-12 | 堵不如疏：测绘数据看清风险根因 | 方法论升级：从堵漏到疏导、数据库泄露 35 万+ 量化、数据订阅商业化 | [[360quake-space-mapping-wechat-archive-202011-202304#堵不如疏：利用-360-quake-网络空间测绘数据看清风险根因]] |
| 2023-03 | 金融反钓鱼实战 | 历史数据回溯捕获仿冒工行钓鱼站、LLM 资产发现 | [[quake-financial-anti-phishing-case-study]]、[[llm-asset-discovery-via-network-mapping]] |

**本条目关键定位**：
- ✅ **首个**将「响应头隐蔽字段」转化为「版本指纹」的实战案例（2022-07 文章）
- ✅ **首个**完整集成 Pocsuite3 框架实现批量化版本检测的工程化落地（2022-07 文章）
- ✅ **首个**披露 GlobalProtect 全网资产规模（11w+ IP、185w+ 服务）及地域分布的量化基线（2022-07 文章）
- ✅ **首次**系统性对外分享测绘引擎实战技巧的公开直播（2022-11-23 直播）
- 🔗 为后续「数据订阅商业化」「ASM 平台化」「LLM 资产发现」提供核心技术原语与数据支撑

## 实战应用场景与衍生价值

### 攻击面管理（ASM）持续监测
- 将 `app:"PaloAlto-GlobalProtect"` 纳入**资产发现基线规则库**，配合 Quake API 实现每日/每周增量发现
- 新增资产自动触发版本检测 → 风险分级 → CMDB 关联 → 整改工单流转

### 供应链风险治理
- 监测三方供应商/外包运维环境暴露的 GlobalProtect 门户版本
- 结合 [[insider-threat-courier-waybill-data-leakage|内部威胁导致的面单数据泄露]] 等供应链案例，建立「版本落后=准入不合规」的量化考核指标

### 红蓝对抗/渗透测试前置侦察
- 红队：目标资产收集阶段快速识别低版本 PAN-OS 入口，优先攻击 CVE-2021-3064 RCE
- 蓝队：蜜罐部署伪造 ETag 时间戳，诱导攻击者暴露意图；部署 [[pan-os-globalprotect-version-detection-etag#检测对抗与绕过建议|版本指纹混淆]] 策略

### 合规审计支撑
- 等保 2.0 / 关基条例 / 数据安全法要求的「网络设备版本管理」「漏洞生命周期管理」自动化取证
- 导出 Quake 历史测绘快照作为「持续监测」合规证据链

### 威胁情报融合
- 结合 [[apt-c-08-mobile-attack-analysis|APT-C-08 移动端攻击分析]] 中的 C2 基础设施画像，关联 GlobalProtect 作为跳板/代理的潜在利用
- 融入 [[hvv-2021-vulnerability-collection|HVV 期间漏洞利用代码聚合]]，预置 PAN-OS 系列漏洞利用模块

## 维护与演进建议

| 维度 | 当前状态 | 后续演进方向 |
|------|----------|--------------|
| **版本映射表** | 静态 `version-table.txt` 手工维护 | 接入 Palo Alto Networks 官方 RSS/安全公告 API 自动更新；增加 EOL 版本标记 |
| **匹配算法** | ±2 天线性容差 | 引入语义版本比较库（semver）、发布周期统计模型（贝叶斯推断发布窗口） |
| **协议覆盖** | 仅 HTTP/HTTPS `/global-protect/login.esp` | 补充 GlobalProtect Gateway SSL VPN 端口（443/TCP 及 UDP 4501）、SAML/Clientless 入口 |
| **指纹维度** | 单一 ETag/Last-Modified | 融合 SSL 证书指纹、HTML 页面静态资源哈希、错误页面特征、JS 版本变量等多维指纹（参考 [[gitlab-version-fingerprinting-static-assets|GitLab 静态资源哈希指纹]] 思路） |
| **输出对接** | 控制台/JSON 文件 | 标准化 STIX 2.1 / OpenIOC / CycloneDX 格式，直连 SOAR/TIP/ASM 平台 |
| **商业化数据产品** | 文章披露首单头部大厂 | 细分「版本风险评分订阅」「历史暴露轨迹回溯」「供应链关联图谱」分级数据包 |

## 关联知识库页面

- [[360quake-space-mapping-wechat-archive-202011-202304]] — 360 Quake 空间测绘微信公众号 2020年11月-2023年4月文章归档总索引
- [[pan-os-globalprotect-version-detection-etag]] — PAN-OS GlobalProtect 版本指纹识别技术深度解析（本条目核心技术详情页）
- [[pocsuite3-vulnerability-testing-framework]] — Pocsuite3 漏洞测试框架安装、PoC 编写、自动化扫描工程化指南
- [[quake-extended-threat-intelligence-application]] — Quake 赋能扩展威胁情报（ETI）五大场景与攻击面管理（ASM）三空间映射框架
- [[quake-financial-anti-phishing-case-study]] — 基于 Quake 历史测绘数据捕获仿冒工商银行钓鱼站点全过程实战案例
- [[llm-asset-discovery-via-network-mapping]] — 利用网络空间测绘发现暴露的 LLM 服务与镜像站点方法论
- [[apt-c-08-mobile-attack-analysis]] — APT-C-08（蔓灵花）移动端攻击分析，关联 APT 溯源技术体系中的测绘数据应用
- [[hvv-2021-vulnerability-collection]] — 2021 年 HVV 期间漏洞利用代码聚合，关联实战中的资产发现与漏洞验证
- [[insider-threat-courier-waybill-data-leakage]] — 内部威胁导致的面单数据泄露产业链分析，供应链风险视角的互补案例
- [[gitlab-version-fingerprinting-static-assets]] — GitLab CI/CD 静态资源哈希版本指纹识别技术，多维指纹融合思路参考
- [[360-quake-naming-seismic-exploration-analogy]] — 360 Quake 命名来源与地震勘探类比深度解析，呼应空间测绘方法论隐喻

## 维护说明

- 本页面聚焦**核心技术文章的深度沉淀**（2022-07 GlobalProtect 版本检测）与**归档索引的维护**（含 2022-11-23 直播预告等条目），形成「深度解读页 + 归档索引页」双层结构
- 核心数据点（116,898 IP、1,854,078 服务条目、国家/省份 TOP 5 分布、三大 CVE 影响版本）为 2022-07 文章原文披露，后续如有官方更新（如季度报告、白皮书、Quake 官方博客复盘），建议同步修正
- 技术细节（完整代码、版本映射表全量、Pocsuite3 插件化封装、对抗绕过技巧）已迁移至专题页 [[pan-os-globalprotect-version-detection-etag]]，本页保留架构性描述与交叉引用
- 商业化进展（新增客户、数据包分级定价、API SLA 指标）若后续公开披露，可在「实战应用场景与衍生价值」章节追加里程碑记录
- 归档索引表随新文章发现持续追加，保持时间倒序，便于溯源检索

> 最后更新：2022-07（核心技术文章发布期推测）、2022-11-23（直播预告条目）、2026-01-20（知识库沉淀维护）  
> 维护者：数字知识库策展人

## 来源

- [360Quake空间测绘-202011-202304_19](../sources/360Quake空间测绘-202011-202304_19.md)
- [360Quake空间测绘-202011-202304_22](../sources/360Quake空间测绘-202011-202304_22.md)
