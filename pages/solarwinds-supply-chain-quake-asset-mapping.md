---
title: SolarWinds 供应链攻击后遗留资产与 WebShell 后门全网测绘实战复盘
description: 基于 360 Quake 网络空间测绘平台对 SolarWinds Orion 供应链攻击事件后遗留资产进行全网测绘、版本分布统计与 WebShell
  后门抽样排查的实战案例复盘。涵盖后门技术原理分析、全球资产存活分布、版本指纹识别、Windows Server 环境统计及响应建议。
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- SolarWinds
- 供应链攻击
- WebShell
- 资产测绘
- 版本指纹识别
- 威胁情报
- 应急响应
- 红蓝对抗
date: '2021-01-15'
updated: '2026-11-19'
---

## 事件背景

2020 年 12 月 13 日，SolarWinds 公司 Orion 平台软件被曝存在供应链后门（SUNBURST），数百家美国核心组织机构遭国家级 APT 组织入侵。事件披露后，微软与域名服务商接管锁定了相关 C&C 域名，攻击者失去对主后门的控制能力。但 360 威胁情报中心研判指出：除核心后门程序外，攻击者在 SolarWinds 服务器中还预置了 **WebShell 后门组件** 作为备用持久化通道。

SolarWinds 服务全球 30 万家客户，失陷服务器可能仍广泛分布于网络空间。360 Quake 团队联合 360 高级威胁研究分析中心，利用全网测绘能力对 SolarWinds Orion 资产展开系统性排查与分析。

## WebShell 后门技术原理分析

### 植入位置与触发机制

SolarWinds Orion 平台的 Web 控制台与 IIS 无缝绑定，攻击者可从外网直接访问。后门植入于 **Logo 图片处理组件**（原厂功能：根据网络请求返回管理平台 Logo 图片），文件路径为 `Orion/LogoImageHandler.ashx`。

### 后门代码特征

在原功能基础上新增四个 HTTP 请求参数：

| 参数名 | 作用 |
|--------|------|
| `codes` | 传入任意自定义代码 |
| `clazz` | 指定类名 |
| `method` | 指定方法名 |
| `args` | 传入方法参数 |

攻击者通过 HTTP 请求传入的任意代码，经后门动态编译执行，实现任意代码执行（RCE）。

### 检测特征指纹

请求 `Orion/LogoImageHandler.ashx` 时，响应 `Content-Type` 被强制设置为 `text/plain`，此特征可用于批量扫描识别。

> 关联阅读：[[webshell-comprehensive-guide]] 了解 WebShell 核心概念、分类体系与检测对抗技术；[[php-webshell-fundamentals-chopper-analysis]] 查看 PHP 一句话木马原理与客户端连接流程对比。

## 全网资产存活情况测绘

### 测绘语法与数据来源

使用 360 Quake 搜索语法：`app:"Solarwinds-orion"`

- **一年内资产数据**：3,146 条
- **独立 IP 数量**：1,414 个

> 关联阅读：[[360-quake-search-syntax-usage-tips]] 掌握 Quake Favicon 哈希搜索、Body 特征检索、Response Header 指纹识别三大核心资产发现技术；[[src-asset-collection-vulnerability-hunting-workflow]] 学习 SRC 漏洞挖掘全流程资产收集方法论。

### 国家级分布

全球视野下，美国地区存在安全隐患的 SolarWinds 服务器数量最多，国内亦存在少量隐患资产。

### 版本分布统计

| 版本 | 受影响资产数 | 备注 |
|------|-------------|------|
| 2019.4 | 485 | 搜索语法：`app:"Solarwinds-orion" AND response:"2019.4"` |
| 2020.2.1 | 218 | 搜索语法：`app:"Solarwinds-orion" AND response:"2020.2.1"` |

> 关联阅读：[[gitlab-version-fingerprinting-static-assets]] 学习利用静态资源哈希进行版本指纹识别的通用技术链路；[[pan-os-globalprotect-version-detection-etag]] 查看通过 HTTP 响应头 ETag/Last-Modified 进行版本指纹识别的实战案例。

### 底层 Windows Server 环境分布

探测结果显示 SolarWinds 服务器环境前四位为：

1. **Windows Server 2016**
2. **Windows Server 2012**（含 IIS 8.0 / 8.5）
3. **Windows Server 2008**
4. **Windows Server 2003**

> 关联阅读：[[supply-chain-attack-fundamentals]] 系统梳理供应链攻击核心概念、软硬件固件三大攻击形式及典型案例（含 SolarWinds、XcodeGhost、UnityGhost 等）。

## WebShell 后门抽样排查结果

结合 `Content-Type: text/plain` 特征，对全球 SolarWinds Orion 平台进行抽样分析，**发现多台疑似被植入 WebShell 后门的服务器**。部分后门服务器列表已在原报告中脱敏展示。

> 关联阅读：[[security-incident-response-webshell-case-study]] 学习 WebShell 应急响应标准化六阶段流程与实战检查清单；[[backdoor-persistence-techniques]] 查看渗透测试中常见的后门持久化技术分类与实战手法。

## 总结与防御建议

### 核心结论

1. **全网仍存大量隐患资产**，以美国地区为主，国内亦有分布
2. **C&C 被接管 ≠ 威胁解除**，攻击者预置的 WebShell 等备用后门仍可被利用实施再次入侵
3. **老旧 Windows Server 版本占比高**（含 2003/2008 已停止主流支持版本），补丁管理与加固难度大

### 应急响应建议

| 措施 | 说明 |
|------|------|
| **资产自查** | 使用 `app:"Solarwinds-orion"` 语法在 Quake/FOFA/ZoomEye 等测绘平台排查本组织资产 |
| **版本核对** | 重点核查 2019.4 与 2020.2.1 版本，确认是否已打官方补丁 |
| **WebShell 排查** | 检查 `Orion/LogoImageHandler.ashx` 文件完整性，验证 `Content-Type` 响应特征 |
| **流量监测** | 部署 NIDS/流量分析系统监控异常 HTTP 请求（含 `codes/clazz/method/args` 参数） |
| **主机加固** | 升级 Windows Server 至受支持版本，启用 AppLocker/WDAC 限制非预期代码执行 |
| **威胁情报订阅** | 关注 360 Quake 等平台的持续化监控与聚合分析能力，及时获取新增受影响资产告警 |

> 关联阅读：[[360-quake-attacker-oriented-features]] 了解 Quake 一键蜜罐排除、批量检索、聚合分析等红蓝对抗实战能力；[[quake-aggregation-analysis-enhancement]] 查看聚合分析功能在泛微 OA 等实战中的多维度画像应用；[[redteam-hw-opsec-guidelines]] 学习 HVV/红队演练全流程 OPSEC 作战守则。

## 交叉引用索引

| 相关主题 | 页面链接 | 关联说明 |
|----------|----------|----------|
| 360 Quake 搜索语法与实战技巧 | [[360-quake-search-syntax-usage-tips]] | 本案例核心测绘工具与语法参考 |
| 供应链攻击基础与典型案例 | [[supply-chain-attack-fundamentals]] | SolarWinds 事件在供应链攻击谱系中的定位 |
| WebShell 综合指南 | [[webshell-comprehensive-guide]] | 后门原理、分类、检测对抗体系 |
| SRC 资产收集与漏洞挖掘工作流 | [[src-asset-collection-vulnerability-hunting-workflow]] | 从资产测绘到漏洞验证的标准化方法论 |
| GitLab 版本指纹识别技术 | [[gitlab-version-fingerprinting-static-assets]] | 静态资源哈希版本识别通用技术路线 |
| PAN-OS GlobalProtect 版本探测 | [[pan-os-globalprotect-version-detection-etag]] | HTTP 响应头版本指纹识别实战案例 |
| WebShell 应急响应实战讨论 | [[security-incident-response-webshell-case-study]] | 外部报告 WebShell 入侵的标准化处置流程 |
| 后门持久化技术大全 | [[backdoor-persistence-techniques]] | Web 类、系统类、容器类等七大类持久化手法 |
| 360 Quake 红蓝对抗实战能力 | [[360-quake-attacker-oriented-features]] | 蜜罐识别、批量检索、聚合分析等增强功能 |
| Quake 聚合分析功能深度解析 | [[quake-aggregation-analysis-enhancement]] | 多维度分类聚合画像在实战中的应用 |
| 红队演练 OPSEC 守则 | [[redteam-hw-opsec-guidelines]] | 环境隔离、工具指纹清洗、C2 隐匿等作战规范 |

## 参考资料

1. 360 威胁情报中心《SolarWinds 供应链攻击揭秘报告》
2. 360 Quake 网络空间测绘平台实测数据（2021-01）
3. 原文归档：`http://mp.weixin.qq.com/s?__biz=Mzk0NzE4MDE2NA==&mid=2247483824&idx=1&sn=30718b74180abf011e46612db6ef180f`

---

> 本页面基于 360 Quake 微信公众号归档文章整理，旨在沉淀供应链攻击后遗留资产测绘与 WebShell 排查的实战方法论，供威胁情报分析、资产测绘、应急响应等场景参考。

## 来源

- [360Quake空间测绘-202011-202304_78](../sources/360Quake空间测绘-202011-202304_78.md)
