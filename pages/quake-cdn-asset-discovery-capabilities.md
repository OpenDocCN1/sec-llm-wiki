---
title: 360 Quake CDN 资产发现核心能力体系
description: 系统梳理 360 Quake 网络空间测绘引擎的 CDN 资产发现核心能力：3000 万级 CDN 独立 IP 数据库、400+ CDN
  产品指纹库、域名解析记录回溯、一键排除 CDN 干扰、Favicon 与图片相似度关联拓展等实战功能，形成可落地的 CDN 攻击面识别与资产测绘知识页。
category: ai-security
tags:
- 360 Quake
- 网络空间测绘
- CDN 资产发现
- 攻击面管理
- 资产测绘
- 指纹识别
- 域名解析回溯
- Favicon 相似度
- 一键排除 CDN
date: '2024-01-15'
updated: '2026-11-19'
---

## 概述

360 Quake 作为 360 旗下的网络空间测绘引擎，在 CDN 资产发现领域构建了完整的核心能力体系。通过多年的数据积累与技术沉淀，Quake 实现了从海量 IP 数据库建设、精准指纹识别、域名解析回溯、干扰排除到关联拓展的全链路 CDN 资产测绘能力，为红队侦察、攻击面管理、漏洞影响面评估等场景提供强力支撑。

## 核心能力矩阵

### 万级 CDN 独立 IP 数据库

Quake 经过多年持续采集与去重，建立了总数超过 **3000 万** 的 CDN 独立 IP 数据库，近一年的检索结果仍保持该量级。

- **查询语法**：`type:cdn`
- **数据价值**：覆盖主流云厂商、CDN 服务商、企业自建 CDN 节点，为后续指纹识别与资产关联提供基础地址空间
- **维护机制**：持续更新的扫描调度体系，保证 IP 库的时效性与完整性

> 关联页面：[[quake-search-syntax-usage-tips]] 中详细记录了 Quake 搜索语法与分词功能实战用法，可结合 `type:cdn` 进行精准检索。

### 400+ CDN 产品指纹库

指纹库收录 **400 余种** CDN 产品特征，涵盖 HTTP 响应头、HTML 特征、证书字段、报错页面等多维度指纹，最大程度减少漏报与误报。

- **识别维度**：
  - `Server` / `Via` / `X-Cache` 等响应头字段
  - 页面特征码（版权信息、错误页面模板、JS 变量名）
  - TLS 证书颁发者、Subject Alternative Names
  - 端口服务 Banner 信息
- **覆盖范围**：阿里云 CDN、腾讯云 CDN、七牛云、又拍云、Cloudflare、Akamai、Fastly、CloudFront 等国内外主流厂商，以及企业自建 Nginx/OpenResty/ATS 等边缘节点
- **更新机制**：指纹库采用社区共建 + 专家维护模式，新厂商上线、版本迭代时同步补齐

> 关联页面：[[arl-continuous-asset-monitoring-fingerprint-detection]] 介绍了 ARL 在持续化监控与指纹识别中的实战部署，可参考其自定义指纹接入思路；[[observerward-0x727-web-fingerprint-tool]] 记录了 0x727 开源的 ObserverWard 指纹识别工具与社区化指纹库 FingerprintHub。

### 域名解析记录回溯

针对 CDN 资产“IP 价值低、域名价值高”的特性，Quake 在返回 `type:cdn` 类型 IP 时，同步给出该 IP **最近一条域名解析记录**。

- **技术实现**：结合被动 DNS 数据集（Passive DNS）与主动解析验证，建立 IP→域名的时序映射表
- **输出字段**：解析域名、记录类型（A/CNAME）、TTL、首次/最近观测时间
- **实战价值**：
  - 快速定位目标真实业务入口，绕过 CDN 边缘节点直达源站逻辑
  - 发现同 IP 共享的多租户域名，拓展攻击面
  - 配合历史解析记录分析 CDN 切换、源站迁移等运维事件

> 关联页面：[[src-asset-collection-vulnerability-hunting-workflow]] 系统梳理了 SRC 漏洞挖掘全流程方法论，其中在线子域名枚举、持续化监控与指纹快速匹配环节可直接复用 Quake 的域名回溯能力。

### 一键排除 CDN 干扰

在资产收集与漏洞扫描阶段，CDN 节点往往引入大量噪音。Quake 在 **V5.3 版本**（2022 年发布）中上线 **一键排除 CDN** 功能，支持在检索结果中直接过滤 `type:cdn` 资产。

- **功能来源**：QUAKE V5.3 版本更新中“悄悄上线”的小功能，旨在解决平台扫描到大量 CDN 节点数据在用户使用过程中产生干扰的问题
- **核心逻辑**：用户开启后，从检索结果中过滤掉 CDN 节点数据，减少干扰，便于快速筛选潜在无效资产
- **持续优化**：官方明确表示后续将持续优化识别准确性与多样性
- **使用场景**：
  - 资产梳理：仅保留非 CDN 资产，聚焦真实暴露面
  - 漏洞验证：排除 CDN 缓存、WAF 拦截导致的误判
  - 统计分析：获取纯净的源站 IP 分布画像
- **操作方式**：Web 界面勾选“排除 CDN”或 API 参数 `exclude_cdn=true`

> 关联页面：[[deep-protocol-feature-analysis]] 深度解析了 360 Quake 的深度协议特征技术体系，其中高仿真请求构造与高信息熵响应采集可辅助 CDN 与源站的精准区分。

### Favicon 与图片相似度关联拓展

利用 Web 页面的视觉特征（Favicon、Logo、UI 组件截图）计算感知哈希（pHash/dHash），实现跨 IP、跨域名、跨 CDN 厂商的资产关联。

- **技术流程**：
  1. 采集目标主页/登录页/控制台页的 Favicon 与关键截图
  2. 计算感知哈希值，建立特征索引库
  3. 全网扫描数据中匹配相似度阈值（默认 ≥ 90%）的资产
  4. 聚合输出：同组织部署在不同 CDN 厂商、不同地区的边缘节点分布
- **典型场景**：
  - 识别企业多云部署的 CDN 分发节点
  - 发现影子 IT 资产（测试环境、废弃环境复用相同 UI 资源）
  - 溯源钓鱼站点、仿冒页面（复制 Favicon 与页面结构）
- **输出维度**：相似度分数、匹配图片类型、关联域名/IP、CDN 厂商标签

> 关联页面：[[gitlab-version-fingerprinting-static-assets]] 介绍了利用 GitLab CI/CD 编译产物的 CSS 静态资源哈希作为版本指纹，结合 360 Quake 实现精准版本识别，思路与 Favicon 相似度关联互补。

## 实战工作流示例

```mermaid
flowchart TD
    A[目标组织/域名] --> B[Quake 检索 type:cdn 获取 CDN 边缘节点 IP]
    B --> C[域名解析回溯获取真实业务域名]
    C --> D[一键排除 CDN 干扰 聚焦源站/非 CDN 资产]
    D --> E[Favicon/截图相似度拓展 发现多云/影子资产]
    E --> F[指纹识别确认 CDN 厂商与版本]
    F --> G[关联漏洞库 评估影响面]
    G --> H[输出资产测绘报告]
```

## 典型应用场景

| 场景 | 核心能力组合 | 产出价值 |
|------|-------------|---------|
| **红队侦察·攻击面收敛** | `type:cdn` + 域名回溯 + 排除 CDN | 快速剥离 CDN 保护层，定位真实源站与管理后台 |
| **漏洞影响面评估（如 Log4j2、Struts2、CVE-2022-22954）** | 指纹库 + IP 数据库 + Quake 统计 API | 分钟级统计全网受影响 CDN 节点数量、厂商分布、地域分布 |
| **供应链资产监控** | Favicon 相似度 + 指纹识别 + 持续化监控 | 发现供应商/子公司复用相同 UI 组件部署在不同 CDN 的影子资产 |
| **钓鱼/仿冒站点溯源** | 图片相似度 + 域名回溯 + 历史解析记录 | 关联同一套页面模板部署的多个恶意域名，聚类归属同一攻击团伙 |
| **合规资产梳理** | 全量 CDN IP 导出 + 域名映射表 | 生成符合等保 2.0/关保要求的对外暴露资产清单 |

## 与生态工具联动

| 工具/平台 | 联动方式 | 典型玩法 |
|-----------|---------|---------|
| **ARL 资产侦察灯塔系统** | 导入 Quake CDN IP 列表作为种子资产，配置持续化监控 | 结合 [[arl-continuous-asset-monitoring-fingerprint-detection]] 实现 CDN 资产的周度指纹复核与变更告警 |
| **OneForAll / Chaos / RapidDNS** | 子域名枚举结果去重后，交叉比对 Quake CDN IP 库 | 区分直接解析到源站的子域名与走 CDN 的子域名，分层制定扫描策略 |
| **Pocsuite3** | 批量导入 Quake 导出的非 CDN 目标列表，执行 PoC 验证 | 参考 [[cve-2022-36537-r1soft-zk-rce]]、[[pan-os-globalprotect-version-detection-etag]] 中的自动化检测脚本模式 |
| **ObserverWard / FingerprintHub** | 将 Quake 识别的 CDN 指纹规则同步至社区指纹库 | 补齐开源指纹库对新兴 CDN 厂商的覆盖盲区 |
| **360 Quake API / CLI** | 程序化调度：定时拉取 `type:cdn` 增量数据，推送至内部资产平台 | 构建企业级 CDN 资产感知中台，支撑攻防演练、HVV 期间的实时态势感知 |

## 最佳实践建议

1. **分层扫描策略**：先用 `type:cdn` 全量拉取 CDN 边缘节点，再通过域名回溯定位业务域名，最后对非 CDN 资产进行深度扫描，避免在 CDN 层面浪费扫描配额。
2. **指纹库版本化管理**：导出 Quake 指纹库快照（JSON/YAML），纳入内部指纹库版本控制，配合 ARL/ObserverWard 实现指纹的灰度发布与回滚。
3. **相似度阈值调优**：Favicon 相似度建议 ≥ 95% 用于确权同一组织资产；85%-95% 用于发现 UI 框架复用（如同款 CMS、同款堡垒机界面），需人工复核。
4. **历史解析记录留存**：定期导出 Quake 返回的域名解析记录，建立 IP-域名时序数据仓库，支撑 CDN 切换事件回溯、源站迁移研判。
5. **跨引擎交叉验证**：将 Quake CDN 资产结果与 FOFA、ZoomEye、Hunter、Shodan 等引擎交叉比对，消除单一引擎盲区，提升资产全量率。

## 相关知识页面索引

- **Quake 搜索语法与实战技巧**：[[quake-search-syntax-usage-tips]]
- **深度协议特征技术体系**：[[deep-protocol-feature-analysis]]
- **ARL 持续化资产监控与指纹识别**：[[arl-continuous-asset-monitoring-fingerprint-detection]]
- **SRC 漏洞挖掘侦察阶段方法论**：[[src-asset-collection-vulnerability-hunting-workflow]]
- **ObserverWard Web 指纹识别工具**：[[observerward-0x727-web-fingerprint-tool]]
- **GitLab 静态资源哈希版本指纹识别**：[[gitlab-version-fingerprinting-static-assets]]
- **Log4j2 RCE 复现与资产测绘**：[[log4j2-rce-reproduction]]
- **VMware Workspace ONE Access SSTI 漏洞影响评估**：[[cve-2022-22954-vmware-workspace-one-access-ssti]]
- **R1Soft ZK Framework RCE 资产测绘**：[[cve-2022-36537-r1soft-zk-rce]]
- **PAN-OS GlobalProtect 版本指纹识别**：[[pan-os-globalprotect-version-detection-etag]]
- **Zimbra 攻击面分析与后渗透**：[[zimbra-attack-surface-analysis]]、[[zimbra-soap-api-post-exploitation]]
- **MySQL JDBC Driver RCE 技术分析**：[[mysql-jdbc-driver-rce-technique]]
- **Kubernetes 渗透测试与资产测绘**：[[kubernetes-penetration-testing]]

## 更新日志

| 版本 | 日期 | 变更摘要 |
|------|------|---------|
| 1.1 | 2026-11-19 | 补充 QUAKE V5.3 版本更新中「一键排除 CDN」功能的发布背景、核心逻辑与持续优化路线，完善功能详情描述 |
| 1.0 | 2024-01-15 | 初始版本：系统梳理 360 Quake CDN 资产发现五大核心能力，补充实战工作流、应用场景、生态联动与最佳实践，建立交叉引用索引 |

---

> **来源归档**：微信公众号「360QUAKE」文章《QUAKE V5.3 版本更新 - 文末附进技术交流群【暗号】》
> **交流群**：添加管理员微信 `quake_360` 备注“进群”加入 QUAKE 技术交流群
> **文件名**：`quake-cdn-asset-discovery-capabilities.md`
> **分类**：`ai-security`

## 来源

- [360Quake空间测绘-202011-202304_59](../sources/360Quake空间测绘-202011-202304_59.md)
