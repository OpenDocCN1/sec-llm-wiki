---
title: Michel Gaschet 研究揭露：微软大量子域名配置错误可被劫持
description: 安全研究员 Michel Gaschet 持续三年向微软报告 msn.com 和 microsoft.com 旗下数百个子域名因 DNS
  悬空记录（CNAME 指向已释放的 Azure 资源等）导致可被劫持，微软响应消极，多数仅默默修复部分子域而未系统性治理。本页整理其披露细节、技术成因、影响范围及交叉引用相关子域名接管攻击面管理知识。
category: program-analysis
tags:
- Microsoft
- Subdomain Takeover
- DNS Hijacking
- Michel Gaschet
- Vulnerability Research
- MSRC
- Asset Management
- Security Misconfiguration
- Azure
- Dangling DNS
date: '2020-02-20'
updated: '2026-11-25'
---

## 事件背景

2020 年初，安全研究员 **Michel Gaschet**（NIC.gp 安全研究员兼开发人员）向媒体（ZDNet）披露：他在过去三年（2017-2019）中持续向微软报告其主域名下存在大量配置错误的子域名，这些子域名的 DNS 记录（主要是 CNAME）指向已释放或未认领的云资源（如 Azure App Service、Storage Account、Traffic Manager 等），导致攻击者可在云服务商侧注册相同资源名称，**劫持子域名流量**，进而实施钓鱼、分发恶意软件、窃取凭证、破坏品牌声誉等攻击。

## 核心披露数据

| 报告时间 | 目标主域 | 可劫持子域数量 | 备注 |
| :--- | :--- | :--- | :--- |
| **2017 年** | `msn.com` | **21 个** | 早期批量报告，微软仅修复部分 |
| **2019 年** | `microsoft.com` | **142 个** | 大规模排查报告，微软大多忽略或静默修复 |
| **2019 年晚期** | `microsoft.com` | **117 个** | 补充列表，含多个高权重业务子域 |

> **Gaschet 原话**：*“在过去三年中，我一直在向微软报告带有错误配置的 DNS 记录的子域，但该公司要么忽略报告，要么就是默默地保护某些子域。”*

## 技术成因分析

### 子域名接管漏洞原理
- **根因**：DNS 记录（CNAME）指向的云资源（Azure Web Apps `*.azurewebsites.net`、Storage `*.blob.core.windows.net`、Traffic Manager `*.trafficmanager.net` 等）已被删除/释放，但 DNS 记录未同步清理（**悬空记录 / Dangling DNS**）。
- **利用条件**：攻击者在同一云平台以相同名称重新创建资源，即可接管该子域名的解析权，托管任意内容（钓鱼页、恶意下载、C2 服务器等）。
- **信任链滥用**：受害者信任 `*.microsoft.com` / `*.msn.com` 主域名的 TLS 证书、品牌声誉及浏览器同源策略，极大提升攻击成功率。

### 微软生态特有的放大因子
- **Azure 资源命名空间公共化**：`*.azurewebsites.net` 等全局唯一，释放后可被任意租户抢注。
- **内部 DevOps 流程缺陷**：项目下线、环境销毁、订阅迁移时，**未建立“DNS 清理”强制门禁**，导致大量遗留 CNAME。
- **跨团队资产管理碎片化**：数千子域分属不同业务组，缺乏统一资产清单与持续监测机制。

## 微软响应态度与行业影响

| 维度 | 表现 |
| :--- | :--- |
| **响应速度** | 多数报告无回复，或仅标记 “Won’t Fix” / “By Design” |
| **修复方式** | **静默逐个修复**（删除对应 CNAME），未批量扫描全量资产、未建立预防性流程 |
| **公开致谢** | 未在 MSRC 公开致谢名单中体现 Gaschet 的持续贡献 |
| **后续改进** | 事件曝光后，微软开始推广 **“Azure 资源锁”**、**“DNS 区域所有权验证”** 等缓解措施，但存量风险仍需持续清理 |

> **行业启示**：头部厂商同样面临 **“资产管理失控 → 攻击面暴露 → 响应机制失效”** 的系统性风险，**持续化资产测绘 + 自动化指纹识别 + 闭环修复流程** 才是根治之道。

## 交叉引用与延伸阅读

- [[microsoft-azure-subdomain-takeover-analysis]] — 深度解析 Azure 子域名接管技术原理、670+ 实战案例、检测脚本与缓解方案
- [[domain-registrar-security-guide]] — 域名/子域名劫持防范五大核心措施及 `corp.com` 经典案例
- [[src-asset-collection-vulnerability-hunting-workflow]] — SRC 漏洞挖掘全流程：子域名枚举、持续化监控、指纹快速匹配（OneForAll / ARL / 360 Quake / Chaos）
- [[quake-asset-discovery-jeecgboot-pentest-case-study]] — 360 Quake 资产测绘实战：Favicon 哈希定位边缘资产、指纹识别、漏洞挖掘闭环
- [[arl-continuous-asset-monitoring-fingerprint-detection]] — ARL 灯塔系统持续化资产监控、自定义指纹批量导入、0day/n-day 快速匹配
- [[c2-redirectors-malleable-c2-profiles]] — 红队视角：劫持子域搭建 C2 重定向器、域名前置、Malleable C2 Profile 流量混淆
- [[argument-spoofing-edr-evasion]] — 结合劫持子域投递 Payload 后的免杀对抗技术
- [[redteam-hw-opsec-guidelines]] — HVV/红队演练中利用受信子域的 OPSEC 实战守则

## 时间线摘要

| 日期 | 事件 |
| :--- | :--- |
| **2017** | Gaschet 首次向微软报告 21 个 `msn.com` 可劫持子域 |
| **2019 全年** | 持续报告 `microsoft.com` 共 142+117 个可劫持子域 |
| **2020-02** | ZDNet 独家报道，事件公开化，引发行业广泛关注 |
| **2020 后** | 微软加强 Azure 资源命名保护、推广 DNS 所有权验证、完善 MSRC 处理流程 |

## 检测与缓解清单（防御者视角）

1. **全量资产梳理**：使用 `subfinder`、`amass`、`OneForAll`、360 Quake / FOFA / Shodan 等枚举主域下所有子域。
2. **悬空记录扫描**：运行 `subjack`、`SubOver`、`dnstake` 等工具批量检测 CNAME 指向的云资源是否可注册。
3. **持续化监控**：接入 ARL / 灯塔系统或商业 ASM 平台，实现**新增子域自动指纹识别 + 存量子域定期复测**。
4. **流程左移**：
   - CI/CD 流水线集成 **“资源创建 → 同步添加 DNS”**、**“资源销毁 → 同步删除 DNS”** 双向门禁。
   - 启用 Azure **资源锁** 防止误删；配置 **Custom Domain 验证**（需 TXT 记录证明所有权）。
5. **应急预案**：建立“子域名劫持”专项应急响应剧本，含取证、下线、证书吊销、品牌公关等步骤。

## 参考来源

- ZDNet 原文报道（文中引用图片来源）
- Michel Gaschet 个人披露列表（GitHub Gist / 推特线索）
- MSRC 官方漏洞提交指南与历史公告

---

> **本页持续更新**：欢迎补充最新检测工具、云厂商缓解措施、实战案例及微软后续改进进展。

## 来源

- [360数字安全-202001-202009_390](../sources/360数字安全-202001-202009_390.md)
