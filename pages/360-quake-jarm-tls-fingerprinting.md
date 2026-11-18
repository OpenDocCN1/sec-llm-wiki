---
title: 360 Quake JARM TLS 指纹识别：原理、集成与实战关联性测试
description: 深度解析 JARM TLS 服务端指纹原理、在 360 Quake 中的集成实现、与 Cobalt Strike 及 JDK 版本的关联性测试，阐明
  JARM 反映的是 TLS 协议栈特征而非上层应用唯一标识，提供 Quake 中的搜索语法与会员查看能力说明。
category: ai-security
tags:
- 360 Quake
- JARM
- TLS指纹
- 网络空间测绘
- Cobalt Strike
- JDK版本
- 威胁情报
- 主动测绘
date: '2020-12-08'
updated: '2026-11-19'
---

## 概述

JARM（TLS 服务端主动指纹）是一种通过发送精心构造的 Client Hello 包、采集 Server Hello 响应差异来生成服务端 TLS 配置指纹的技术。360 Quake 团队将其集成至底层识别引擎 Vscan 的协议深度识别流程，实现了全网范围的 JARM 指纹采集与检索。本页面系统梳理 JARM 工作原理、Quake 集成细节、与 Cobalt Strike 及 JDK 版本的实测关联性，并给出 Quake 搜索语法与会员权限说明。

## JARM 核心原理

### TLS 握手与指纹生成逻辑

JARM 利用 TLS 握手协商过程的特性：服务端根据客户端发送的 Client Hello 中的参数（TLS 版本、加密套件、扩展列表等）返回差异化的 Server Hello。通过主动发送 10 组特定排列的 Client Hello，提取服务端在加密套件选择、协议版本协商、ALPN 协议、扩展列表等字段上的响应差异，最终按固定算法哈希生成 62 位十六进制指纹。

### 组 Client Hello 设计要点

- 不同 TLS 版本顺序（TLS 1.3/1.2/1.1/1.0）
- 加密套件从弱到强排序、或打乱顺序
- 扩展列表组合变化（含/不含 ALPN、supported_groups 等）
- 目的：最大化触发服务端 TLS 协议栈的差异化决策逻辑

### 指纹哈希算法（jarm_hash）

- 前 30 字符：由 10 次响应中的 **加密套件 ID** 与 **TLS 版本** 经 `cipher_bytes`、`version_byte` 编码拼接
- 后 32 字符：由 10 次响应中的 **ALPN 协议** 与 **扩展列表** 拼接后 SHA-256 截取

> 详细代码级解析见原文 2.3 节“JARM工具代码分析”。

## Quake 集成实现

### 数据采集与存储

- Quake 底层扫描引擎 Vscan 在协议深度识别阶段自动发送 10 组 JARM 探测包
- 解析 Server Hello 字段生成指纹，追加至端口响应文本末尾（格式：`JARM:xxxxxxxxxxxxxxx`）
- 完整 TLS 握手过程与解析字段（含 `server_certificates` 指纹）存于 `tls协议` 窗口

### 检索语法与会员权限

| 用户等级 | 可用能力 |
|---|---|
| 注册用户 | 在 **端口响应** 文本末尾查看 JARM 指纹字符串 |
| 高级会员 / 终身会员 / 企业会员 | 在 **TLS-JARM** 协议深度识别窗口查看结构化解析数据；支持 `response:"JARM:xxx"` 全文检索 |

**检索示例**  
```text
response:"JARM:07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1"
```

> 更多高级检索技巧见 [[360-quake-search-syntax-usage-tips]]。

## 实战关联性测试：Cobalt Strike 与 JDK 版本

### 原文提供的 Cobalt Strike JARM 清单

原文作者（Salesforce）给出了一份 C2 与 JARM 对应表，其中 Cobalt Strike 对应指纹为 `07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1`。

### Quake 全网验证结果

- 搜索该指纹得到 **2338 个独立 IP**
- TOP 5 应用分布：
  1. Cobalt Strike 团队服务器 —— 1,137
  2. CobaltStrike Beacon 服务端 —— 373
  3. Tomcat Web 服务器 —— 40
  4. WebLogic 应用服务器 —— 21
  5. WordPress CMS —— 14

**结论**：该指纹**非 Cobalt Strike 独有**，Tomcat、WebLogic、WordPress 等开启 TLS 的 Web 应用同属该指纹簇。

### 本地环境对照实验

| 环境 | JDK 版本 | 应用 | JARM 指纹 |
|---|---|---|---|
| 本地 | 11.0.9.1 | Cobalt Strike 4.0 | `07d2ad16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1` |
| 本地 | 11.0.9.1 | Tomcat 9.0.41 | **相同** |
| 本地 | 1.8.0_212 | Cobalt Strike 4.0 | `07d2ad16d21d21d07c07d2ad07d21d9b2f5869a6985368a9dec764186a9175` |
| 本地 | 1.8.0_212 | Tomcat 9.0.41 | **相同** |

**核心发现**：JARM 与 **JDK 版本（底层 TLS 协议栈实现）强相关**，与上层应用（Cobalt Strike / Tomcat / WebLogic）弱相关。多 JDK 版本测试结果一致印证此规律。

### 开放数据集

Quake 团队已将部分 Cobalt Strike 服务器的 JARM 数据开源，仅供研究参考，**不作为精准威胁情报**：

> 仓库地址：https://github.com/360quake/CobaltStrike-JARM

## 正确认识 JARM 的定位与价值

### 不能做的事

- ❌ **直接判定上层应用身份**（如“此指纹即为 Cobalt Strike”）
- ❌ **作为唯一指纹用于资产确权**

### 能做的事

- ✅ **TLS 协议栈版本/配置聚类**：结合已知 JDK 版本对应指纹，反推公网服务运行环境（如识别运行在 JDK 11.0.9.1 的 ElasticSearch、JDK 11.05 的 WebLogic）
- ✅ **辅助威胁狩猎**：与证书、HTTP 标头、端口响应等多维特征交叉验证
- ✅ **方法论启发**：主动发包 → 差异化响应 → 特征提取 → 聚类分析，这一范式可推广至其他协议（SSH、RDP、MQTT 等）

> “基于主动测绘的威胁情报正在各个方向落地生根。通过对主动测绘数据各个维度的统计、分析信息，能够提供新的防护思路。” —— 引自 *A Red Teamer Plays with JARM*

## 交叉引用与延伸阅读

- [[360-quake-naming-seismic-exploration-analogy]] — Quake 命名由来与地震勘探类比
- [[360-quake-v5-beta-release-features]] — Quake V5.0 Beta 版本功能全景
- [[360-quake-search-syntax-usage-tips]] — Quake 检索语法进阶与隐藏功能
- [[cobalt-strike-team-server-quake-scanning]] — Cobalt Strike Team Server 协议逆向与 Quake 溯源实战
- [[quake-extended-threat-intelligence-application]] — Quake 在攻击面管理（ASM）中的三空间映射与数据订阅
- [[honeypot-fingerprinting-quake-scanning]] — 基于 Quake 的蜜罐指纹识别与全网测绘
- [[llm-asset-discovery-via-network-mapping]] — 利用 Quake 发现公网暴露的 LLM/ChatGPT 资产

## 参考资料

1. Salesforce Engineering: *Easily Identify Malicious Servers on the Internet with JARM*  
   https://engineering.salesforce.com/easily-identify-malicious-servers-on-the-internet-with-jarm-e095edac525a
2. JARM 开源工具：https://github.com/salesforce/jarm
3. Cobalt Strike 官方博客：*A Red Teamer Plays with JARM*  
   https://blog.cobaltstrike.com/2020/12/08/a-red-teamer-plays-with-jarm/

## 来源

- [360Quake空间测绘-202011-202304_80](../sources/360Quake空间测绘-202011-202304_80.md)
