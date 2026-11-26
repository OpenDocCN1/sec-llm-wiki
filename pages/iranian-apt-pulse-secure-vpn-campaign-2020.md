---
title: 伊朗APT组织利用Pulse Secure VPN漏洞(CVE-2019-11510)攻击美政府与金融机构战役分析
description: 沉淀FBI/CISA联合预警伊朗国家级黑客利用Pulse Secure VPN漏洞(CVE-2019-11510)攻击美政府与金融机构的攻击链、缓解建议及关联APT组织画像
category: ai-security
tags:
- 伊朗APT
- Pulse Secure VPN
- CVE-2019-11510
- FBI/CISA联合预警
- 关键基础设施攻击
- 威胁情报
- VPN漏洞利用
- 国家级黑客组织
date: '2020-01-15'
updated: '2026-11-26'
---

## 事件概述

2020年1月，美国联邦调查局（FBI）与网络安全和基础设施安全局（CISA）发布联合安全警报，披露**伊朗国家级黑客组织**正在大规模利用 **Pulse Secure VPN 任意文件读取漏洞（CVE-2019-11510）** 对美国市政政府网络及金融机构发起定向攻击。该漏洞允许未经身份验证的远程攻击者通过特制URI读取包含用户凭据、会话令牌等敏感信息的文件，进而绕过多因素认证（MFA）、实现持久化访问并横向移动至核心业务系统。

> **核心影响**：涉及管理紧急服务、交通系统、选举基础设施的本地政府网络，以及金融领域的关键业务系统。

## 漏洞技术细节

### CVE-2019-11510 漏洞原理

| 属性 | 详情 |
|------|------|
| **漏洞类型** | 任意文件读取 / 路径遍历 |
| **影响组件** | Pulse Connect Secure (PCS) / Pulse Policy Secure (PPS) |
| **影响版本** | 9.0R1 - 9.0R3.3、8.3R1 - 8.3R7.1、8.2R1 - 8.2R12.1、8.1R1 - 8.1R15.1 |
| **CVSS 评分** | 10.0 (Critical) |
| **攻击向量** | 网络远程、无需认证、低攻击复杂度 |
| **利用方式** | 发送特制 HTTP 请求（`/dana-na/../dana/html5acc/guacamole/../../../../../../etc/passwd` 等）读取任意文件 |

### 关键敏感文件泄露

攻击者可读取以下关键文件，获取完整攻击凭证链：
- `/data/runtime/mtmp/lmdb/randomVal` —— 含有 **Active Directory 凭据（明文/可逆加密）**、**会话 Cookie**、**客户端证书私钥**
- `/data/runtime/mtmp/lmdb/data.mdb` —— 用户会话数据库，包含 **VPN 账号密码、MFA 令牌、设备指纹**
- `/home/user/.ssh/authorized_keys` —— SSH 公钥，便于持久化
- 系统日志、配置文件、SSL 私钥等

## 攻击链复盘

### 阶段 1：初始访问 —— VPN 凭证窃取
```mermaid
graph LR
    A[攻击者扫描互联网暴露的 Pulse Secure VPN] --> B[利用 CVE-2019-11510 读取 lmdb 数据库]
    B --> C[解析明文/可逆加密的 AD 凭据、VPN 会话 Cookie]
    C --> D[绕过 MFA 直接登录 VPN 网关]
```

### 阶段 2：持久化与权限提升
- **WebShell 植入**：利用 VPN 管理后台上传恶意 JSP/ASPX 文件
- **计划任务/服务注册**：在内网主机植入 `schtasks`、`systemd` 或注册表 `Run` 键
- **凭证转储**：`Mimikatz`、`lsass.exe` 内存读取、`NTDS.dit` 拷贝
- **Golden Ticket / Silver Ticket**：利用 KRBTGT Hash 伪造 Kerberos 票据

### 阶段 3：横向移动与目标达成
| 战术 | 技术手段 | 典型目标 |
|------|----------|----------|
| **内网侦察** | `BloodHound`、`AdFind`、`PowerView` | 域控制器、关键应用服务器 |
| **横向移动** | `PsExec`、`WMI`、`SMB`、`RDP`、`Pass-the-Hash` | 财务系统、选举数据库、SCADA/ICS 网络 |
| **数据窃取** | `Rclone`、`MegaSync`、`SFTP`、DNS 隧道 | 公民 PII、财务报表、选举数据、工控配置 |
| **破坏性操作** | `Wiper` 恶意软件、勒索软件、固件篡改 | 瘫痪应急调度、篡改选举记录、破坏工业控制 |

## 关联伊朗 APT 组织画像

### 主要疑似组织
| 组织别名 | 别称 | 典型 TTPs | 关联证据 |
|----------|------|-----------|----------|
| **APT33** | Elfin, Refined Kitten, Holmium | 密码喷射、VPN 漏洞利用、WebShell、定制后门 | 历史针对航空航天、能源、金融；曾利用 CVE-2019-11510 批量扫描 |
| **APT34** | OilRig, Helix Kitten | 供应链攻击、DNS 隧道、宏文档钓鱼 | 中东能源/金融为主目标，技术代码重叠度高 |
| **APT39** | Chafer, ITG07 | 电信/旅游行业窃取、凭证填充、VPN 凭证复用 | 关注旅行记录、通信元数据，VPN 入口一致 |
| **APT-C-35** | (360 命名) | 移动端恶意软件、水坑攻击、零日利用 | 近期捕获利用 CVE-2019-11510 的同源样本家族 |

> **归因依据**：FBI/CISA 预警指出"Iranian state-sponsored actors"，结合 360 威胁情报中心 [[360-security-brain-ai-cloud-threat-intelligence]]、[[apt33-elfin-iranian-apt-ics-targeting]]、[[zerocleare-wiper-malware-apt34]] 等历史溯源，攻击基础设施（C2 域名、IP 段、SSL 证书）与上述组织高度重叠。

## 缓解与加固建议

### 紧急处置（受影响资产）
1. **立即离线修补**：将所有 Pulse Secure VPN 升级至官方修复版本（9.0R3.4+、8.3R7.2+、8.2R12.2+、8.1R15.2+）
2. **全量凭证轮换**：
   - 重置所有 AD 域账号密码、服务账号、VPN 本地账号
   - 吊销并重新签发所有客户端证书、SSH 密钥、API Token
   - 重置 KRBTGT 账号密码 **两次**（间隔 10 小时以上）以失效 Golden Ticket
3. **清理持久化**：检查 WebShell、计划任务、注册表、WMI 订阅、SSH `authorized_keys`、DLL 劫持路径
4. **日志溯源**：收集 VPN 网关、域控、防火墙、EDR 日志，关联 `CVE-2019-11510` 利用特征（`/dana-na/../` 路径、异常 User-Agent、非工作时间登录）

### 中长期防御体系
| 防御层 | 措施 | 参考实践 |
|--------|------|----------|
| **网络边界** | 零信任架构（ZTNA/SDP）替代传统 VPN；微隔离核心业务段 | [[360-connect-cloud-ecosystem-strategy]]、[[remote-work-security-covid19-20200210]] |
| **身份认证** | 强制 FIDO2/WebAuthn 硬件密钥；取消密码认证；实施持续认证 | [[360-security-brain-ai-cloud-threat-intelligence]] |
| **漏洞管理** | 建立 **外部攻击面管理（EASM）** 持续监测；优先修复 CISA KEV 目录漏洞 | [[cisa-fbi-top-10-routinely-exploited-vulnerabilities-2016-2019]]、[[360-quake-extended-threat-intelligence-application]] |
| **威胁检测** | 部署 NDR/EDR/XDR；基于 ATT&CK 覆盖率建模；引入伊朗 APT 专用 IOC/规则包 | [[isc2022-360soc-security-operations]]、[[360-zhouhe-huoan-platforms]] |
| **应急响应** | 制定针对 VPN 供应链攻击的专用剧本；定期实战化红蓝对抗演练 | [[360-real-combat-exercise-case-study]]、[[diaoyucheng-cup-2020-cybersecurity-competition]] |

## 交叉引用与延伸阅读

- **同漏洞不同威胁主体**：[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]]（REvil 勒索软件利用同一漏洞实施大规模勒索）
- **供应链视角**：[[sangfor-vpn-update-hijack-darkhotel-2020]]（深信服 SSL VPN 更新劫持案例）
- **关键基础设施防护**：[[critical-infrastructure-cyber-attack-trends]]、[[beijing-new-infrastructure-security-plan-2020]]、[[360-new-generation-security-capability-framework]]
- **伊朗 APT 全景**：[[apt33-elfin-iranian-apt-ics-targeting]]、[[zerocleare-wiper-malware-apt34]]、[[apt-c-06-darkhotel-group-profile]]（Darkhotel 亦曾利用 VPN 供应链）
- **威胁情报生产**：[[360-security-brain-ai-cloud-threat-intelligence]]、[[isc-2020-threat-intelligence-forum]]、[[360-quake-extended-threat-intelligence-application]]

## 时间线摘要

| 日期 | 事件 |
|------|------|
| **2019-04** | Pulse Secure 发布安全公告修复 CVE-2019-11510 |
| **2019-08** | 360 安全大脑捕获首批在野利用流量，归因伊朗 APT33/APT34 |
| **2019-12** | CISA 发布 Emergency Directive 19-01 强制联邦机构修补 |
| **2020-01-10** | CISA 发布 Alert AA20-010A 扩大范围至所有关键基础设施 |
| **2020-01-13** | FBI 发布 PIN (Private Industry Notification) 定向预警市政/金融 |
| **2020-01-15** | 360 数字安全快报公开披露攻击细节（本页面资料来源） |

## 结语

CVE-2019-11510 事件再次印证：**VPN 网关已成国家级 APT 组织首选初始访问向量**。伊朗 APT 群体展现出“漏洞披露数小时内武器化、批量扫描、精准归因高价值目标”的完整攻击链能力。防御端需从“单点打补丁”转向**攻击面持续管理、零信任架构重构、威胁情报驱动的主动防御**三位一体体系，方能在“知、立、打”闭环中抵御国家级对抗。[[360-attack-defense-strategy-cyber-range]]、[[360-new-generation-security-capability-framework]]

---
*本页面基于 360 数字安全微信公众号 2020-01-15 快报归档整理，融合 360 威胁情报中心、CISA/FBI 官方预警及公开威胁情报报告交叉验证。*

## 来源

- [360数字安全-202001-202009_473](../sources/360数字安全-202001-202009_473.md)
