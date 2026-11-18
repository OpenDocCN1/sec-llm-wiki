---
title: GitLab 版本指纹识别：基于 CI/CD 静态资源哈希与 360 Quake 测绘的实战方法论
description: 系统梳理利用 GitLab CI/CD 编译产物的 CSS 静态资源哈希作为版本指纹，结合 360 Quake 全网测绘实现精准版本识别与漏洞受影响资产快速定位的完整技术链路。
category: program-analysis
tags:
- GitLab
- 版本指纹识别
- 静态资源哈希
- 360 Quake
- 网络空间测绘
- 漏洞资产定位
- CI/CD
- CVE-2021-22205
- 被动式指纹识别
- 资产测绘
date: 2024-01-15
updated: '2026-11-18'
---

## 概述

GitLab 作为基于 Ruby on Rails 构建的开源代码托管平台，拥有庞大的用户基数与快速的版本迭代周期。近年来披露的高危漏洞（如 CVE-2021-22205）多限定于特定版本区间，精准识别公网暴露的受影响版本成为攻防双方的核心需求。本文档沉淀一种**基于 GitLab CI/CD 编译产物的 CSS 静态资源哈希作为版本指纹，结合 360 Quake 全网测绘平台实现批量版本识别与漏洞资产快速定位**的完整技术链路。

该方法属于**被动式指纹识别**范畴，无需主动发送探测包，仅通过分析 HTTP 响应正文中静态资源引用路径中的哈希值，建立「哈希 → 版本」映射表，再利用网络空间测绘引擎的全量响应数据进行模式匹配，具备**无交互、覆盖面广、误报率低**等工程化优势。

## 核心原理

### GitLab CI/CD 静态资源编译机制

GitLab 内置持续集成系统，每当代码仓库发生变更（合并请求、版本发布等），CI 流水线会触发静态资源编译作业。编译产物（CSS、JS 等）采用**内容寻址命名**：文件名包含基于文件内容计算的哈希值（如 `application-a0c92bafde7d93e87af3bc2797125cba613018240a9f5305ff949be8a1b16528.css`）。

- **确定性**：同一版本源码编译产出的静态资源哈希在所有部署实例中完全一致
- **唯一性**：版本间代码差异导致哈希值截然不同，天然形成版本指纹
- **公开性**：前端页面引用这些资源时，哈希值直接暴露在 HTTP 响应正文的 `<link rel="stylesheet" href="/assets/application-<hash>.css">` 等标签中

### Quake 网络空间测绘能力

[[deep-protocol-feature-analysis]] 中详述的 360 Quake 平台具备：
- **全协议主动测绘**：支持 HTTP/HTTPS 深度响应采集，保留完整响应正文
- **指纹识别引擎**：内置 `app:"GitLab代码托管平台"` 等应用指纹规则，可快速过滤目标资产
- **全文检索语法**：支持 `response:"<pattern>"` 对响应正文进行精准模式匹配
- **资产分布可视化**：按国家、端口、协议等维度聚合统计

## 技术实现链路

### 基准指纹库构建（离线阶段）

#### 目标版本镜像获取

从 Docker Hub 拉取官方 `gitlab/gitlab-ce` 镜像，覆盖需识别的版本范围（建议包含所有受影响版本区间的边界版本）：

```bash
# 示例：拉取 CVE-2021-22205 影响范围内的关键版本
docker pull gitlab/gitlab-ce:11.11.4-ce.0
docker pull gitlab/gitlab-ce:13.8.7-ce.0
docker pull gitlab/gitlab-ce:13.8.8-ce.0  # 修复版本
```

#### 静态资源哈希提取脚本

在容器内部署路径 `/opt/gitlab/embedded/service/gitlab-rails/public/assets` 存放编译后的公共静态资源。批量提取 CSS 文件哈希映射表：

```bash
#!/usr/bin/env bash
# extract_gitlab_fingerprints.sh
# 用法: ./extract_gitlab_fingerprints.sh tags.txt > fingerprints.csv

assetdir="/opt/gitlab/embedded/service/gitlab-rails/public/assets"
tags_file="$1"

while IFS= read -r tag; do
    # 启动临时容器提取文件名，避免污染宿主环境
    filename=$(docker run --rm --entrypoint ls "gitlab/gitlab-ce:${tag}" "${assetdir}" 2>/dev/null \
        | grep -E '^application-.*\.css$' \
        | grep -v '\.gz$' \
        | head -n1)
    if [[ -n "${filename}" ]]; then
        # 解析哈希段: application-<hash>.css
        hash="${filename#application-}"
        hash="${hash%.css}"
        echo "${tag},${hash}"
    fi
done < "${tags_file}"
```

#### 指纹映射表示例

| GitLab 版本 | CSS 文件哈希 (SHA-256 截取) | 完整文件名 |
|-------------|----------------------------|------------|
| 13.7        | a0c92bafde7d93e87af3...    | /assets/application-a0c92bafde7d93e87af3bc2797125cba613018240a9f5305ff949be8a1b16528.css |
| 13.4        | 969119f639d0837f445a...    | /assets/application-969119f639d0837f445a10ced20d3a82d2ea69d682a4e74f39a48a4e7b443d5e.css |
| 13.3        | 455d114267e5992b858f...    | /assets/application-455d114267e5992b858fb725de1c1ddb83862890fe54436ffea5ff2d2f72edc8.css |
| 13.1        | 4abc4e078df940750569...    | /assets/application-4abc4e078df94075056919bd59aed6e7a0f95067039a8339b8f614924d8cb160.css |
| 13.0        | c8d8d30d89b00098edab...    | /assets/application-c8d8d30d89b00098edab024579a3f3c0df2613a29ebcd57cdb9a9062675558e4.css |
| 12.7        | bec9544b57b8b2b515e8...    | /assets/application-bec9544b57b8b2b515e855779735ad31c3eacf65d615b4bfbd574549735111e7.css |
| 12.6        | aeddf31361633b3d1196...    | /assets/application-aeddf31361633b3d1196c6483f25c484855e0f243e7f7e62686a4de9e10ec03b.css |
| 12.4        | 3407a4fd892e9d5024f3...    | /assets/application-3407a4fd892e9d5024f3096605eb1e25cad75a8bf847d26740a1e6a77e45b087.css |
| 12.3        | def1880ada798c68ee01...    | /assets/application-def1880ada798c68ee010ba2193f53a2c65a8981871a634ae7e18ccdcd503fa3.css |
| **11.11**   | **5440e2dd89d3c803295c...**| **/assets/application-5440e2dd89d3c803295cc924699c93eb762e75d42178eb3fe8b42a5093075c71.css** |

> **工程化建议**：将指纹库维护为版本控制仓库（JSON/CSV 格式），配合 CI 自动化更新新版本指纹，形成可复用的**指纹即代码**资产。

### 全网资产测绘与匹配（在线阶段）

#### Quake 搜索语法组合

```text
# 1. 定位所有 GitLab 实例（应用指纹预过滤）
app:"GitLab代码托管平台"

# 2. 精准匹配特定版本指纹（响应正文全文检索）
app:"GitLab代码托管平台" AND response:"/assets/application-5440e2dd89d3c803295cc924699c93eb762e75d42178eb3fe8b42a5093075c71.css"

# 3. 批量匹配多版本（正则/多条件组合）
app:"GitLab代码托管平台" AND (response:"application-5440e2dd" OR response:"application-4abc4e07" OR response:"application-c8d8d30d")
```

#### 实战案例：CVE-2021-22205 受影响资产定位

**漏洞影响范围**：`11.9 <= GitLab (CE/EE) < 13.8.8`

**操作步骤**：
1. 使用指纹库提取该区间内所有次版本的 CSS 哈希
2. 构造 Quake 批量搜索查询（或通过 API 分页检索）
3. 聚合去重统计各版本暴露资产数量

**实测结果示例**（以 11.11 版本为例）：
- 搜索语法：`app:"GitLab代码托管平台" AND response:"/assets/application-5440e2dd89d3c803295cc924699c93eb762e75d42178eb3fe8b42a5093075c71.css"`
- 命中资产数：**3,922 个**公网暴露实例
- 地理分布：中国、美国、德国位居前三（与 GitLab 全球用户分布一致）

> **优势对比**：传统基于 `/help` 页面版本号、Meta 标签、Cookie 前缀等特征的识别方式，易受管理员隐藏配置、反向代理改写、前端定制化影响；而**静态资源哈希由编译链路决定，极难被运维层面篡改**，抗干扰能力显著更强。

### 结果后处理与运营化

| 处理环节 | 关键动作 | 工具/接口 |
|----------|----------|-----------|
| 资产去重 | 基于 IP:Port 去重，关联 SSL 证书 Subject CN 验证 | Quake API 导出 + 本地脚本 |
| 版本聚类 | 将哈希映射回版本，生成「版本 → 资产列表」报表 | 指纹库 Join 查询 |
| 漏洞关联 | 对接 CVE/NVD 数据库，自动标记受影响版本资产 | 内部漏洞管理平台 / [[0x727-bugreporter-automated-report-platform]] |
| 变更监测 | 定时任务对比历史快照，发现新增/下线/版本升级实例 | Quake API 定时拉取 + Diff 逻辑 |
| 通报推送 | 生成受影响资产清单，推送至资产负责人/漏洞管理平台 | Webhook / 邮件 / IM 机器人 |

## 进阶技术与对抗考量

### 多哈希特征融合提升鲁棒性

单一 CSS 文件哈希在极少数情况下可能因前端构建配置微调而变更。建议**联合提取多类静态资源哈希**构建复合指纹：

| 资源类型 | 典型路径模式 | 稳定性评估 |
|----------|--------------|------------|
| 主样式表 | `/assets/application-<hash>.css` | ⭐⭐⭐⭐⭐ 核心指纹 |
| 应用脚本 | `/assets/application-<hash>.js` | ⭐⭐⭐⭐ 高 |
| 语言包 | `/assets/locale/<lang>-<hash>.js` | ⭐⭐⭐ 中（多语言站点可能差异） |
| 图标字体 | `/assets/fontawesome-<hash>.woff2` | ⭐⭐⭐⭐ 高（第三方库升级才变） |

**复合匹配策略**：`(CSS哈希匹配) AND (JS哈希匹配 OR 字体哈希匹配)` → 显著降低哈希碰撞/变更导致的漏报率。

### 处理反向代理与 CDN 场景

- **路径重写**：部分部署在子路径（如 `/gitlab/`）下，需在搜索模式中放宽路径前缀：`response:"application-<hash>.css"`（不限定 `/assets/` 前缀）
- **CDN 缓存**：Quake 采集的是边缘节点响应，静态资源通常长期缓存，**哈希值不受影响**
- **HTTPS 证书关联**：结合 [[iot-reconnaissance-information-gathering]] 中的 SSL 证书 Subject/Subject Alternative Name 字段，辅助确认资产归属

### 版本边界模糊地带处理

- **RC/预发布版本**：Docker Hub 提供 `rc` 标签镜像，纳入指纹库可覆盖灰度发布实例
- **企业版 (EE) 与社区版 (CE)**：静态资源编译流程共享，**指纹通用**，无需区分版本类型
- **补丁版本微调**：仅修复安全补丁的微版本（如 13.8.7 → 13.8.8）通常不涉及前端代码，**哈希保持不变**；需结合其他特征（如 API 端点行为差异）进一步区分

## 关联知识体系交叉引用

| 领域 | 关联页面 | 关联点说明 |
|------|----------|------------|
| 网络空间测绘 | [[deep-protocol-feature-analysis]] | Quake 深度协议特征提取、指纹识别引擎架构、AI 辅助聚类分析 |
| 资产测绘实战 | [[iot-reconnaissance-information-gathering]] | ZoomEye/Quake/Nmap/SNMP 多源侦察链路、资产确权方法论 |
| 漏洞资产关联 | [[cve-2022-36537-r1soft-zk-rce]] | Pocsuite3 自动化利用 + Quake 全网影响面测绘闭环案例 |
| 固件供应链指纹 | [[firmwaretotal-iot-firmware-analysis-platform]] | FirmwareTotal 组件级指纹与版本映射思路的跨域借鉴 |
| 威胁情报平台 | [[0x6270-hvv-vulnerability-threat-intelligence]] | HVV 期间漏洞情报收集、资产受影响评估、应急响应协同 |
| 自动化报告生成 | [[0x727-bugreporter-automated-report-platform]] | 将识别结果自动化生成漏洞通报/资产清单报告 |
| 红队侦察工具链 | [[info-gathering-tools-collection]] | SpiderFoot/ReconSpider 等 OSINT 框架集成 Quake API 的实践 |

## 工程化落地清单

- [ ] **指纹库 CI/CD 化**：GitHub Actions 定时拉取新版镜像、提取哈希、跑测试、发布 Release
- [ ] **Quake API 客户端封装**：支持分页、限流重试、结构化输出（JSON/CSV/Parquet）
- [ ] **版本-漏洞知识图谱**：维护 `CVE → 影响版本区间 → 指纹集合` 映射，新漏洞披露即时生成检索任务
- [ ] **资产台账关联**：引入 CMDB 资产所有者字段，实现「漏洞 → 版本 → 资产 → 责任人」全链路触达
- [ ] **误报/漏报反馈闭环**：人工复核样本标注，持续优化指纹选择策略与匹配阈值
- [ ] **历史快照版本管理**：Quake 结果入湖（ClickHouse/Elasticsearch），支持时间旅行查询与趋势分析

## 参考资料

1. 原文来源：360 Quake 团队微信公众号《使用 quake 识别 GitLab 版本》
2. GitLab 官方文档：[Asset pipeline / Webpack compilation](https://docs.gitlab.com/ee/development/webpack.html)
3. 360 Quake 搜索语法手册：[Quake Help Center](https://quake.360.net/help)
4. CVE-2021-22205 详情：[NVD Entry](https://nvd.nist.gov/vuln/detail/CVE-2021-22205)
5. Docker Hub GitLab 官方镜像：[gitlab/gitlab-ce](https://hub.docker.com/r/gitlab/gitlab-ce)

---

> **法律与合规提示**：本文档所述技术仅授权用于**授权范围内的资产测绘、漏洞影响评估、攻击面管理**等防御性安全工作。未经明确书面授权，严禁对非授权目标实施任何形式的扫描、探测或利用。使用 360 Quake 等测绘平台时，请遵守其服务条款与《网络安全法》等法律法规要求。

## 来源

- [360Quake空间测绘-202011-202304_11](../sources/360Quake空间测绘-202011-202304_11.md)
