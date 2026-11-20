---
title: OilRig APT 伪装 Cisco AnyConnect 投递 Poison Frog 后门技术分析
description: 深度解析伊朗 OilRig (APT34) 威胁组织利用 PowerShell 脚本将恶意软件伪装成合法 Cisco AnyConnect
  VPN 客户端，投递 Poison Frog 后门的完整攻击链、样本特征与检测对抗细节。
category: program-analysis
tags:
- OilRig
- APT34
- Poison Frog
- Cisco AnyConnect
- PowerShell
- 后门
- 威胁情报
- APT 攻击
- 恶意软件分析
- 红队工具
date: 2020-01-02
updated: '2026-11-20'
---

## 概述

伊朗威胁组织 **OilRig**（又称 **APT34**、**HELIX KITTEN**、**COBALT GYPSY** 等）近期被观测到利用精心伪装的 **Cisco AnyConnect** VPN 客户端安装程序，通过 PowerShell 脚本投递其武器库中最强大的后门之一——**Poison Frog**。该后门具备完整的 C2 面板、服务端组件，且其 PowerShell Payload 曾在多起高关注度网络攻击活动中被复用。

本页面沉淀该攻击活动的完整技术链：从伪装投递载体、多阶段加载器、Poison Frog 后门核心功能，到变种样本（清理器 PE、双通道 PowerShell 脚本）的溯源分析，形成可供威胁狩猎、检测规则编写与红蓝对抗复盘的结构化知识基线。

## 攻击链全景

```mermaid
flowchart LR
    A[伪装 Cisco AnyConnect 安装包] --> B[PowerShell 下载器/释放器]
    B --> C[Poison Frog 后门核心模块]
    C --> D[C2 面板通信]
    C --> E[横向移动 / 凭证窃取 / 数据外泄]
    B --> F[清理器 PE 样本]
    B --> G[双通道 DNS/HTTP PowerShell 脚本]
```

### 初始访问：伪装 Cisco AnyConnect

- **伪装策略**：攻击者将恶意代码打包进外观、签名信息均模仿合法 Cisco AnyConnect VPN 客户端的安装程序，利用受害者对企业级 VPN 软件的信任降低警惕。
- **投递向量**：钓鱼邮件附件、水坑攻击下载链接、或通过供应链污染的第三方软件分发站点。
- **关联技术**：[[phishing-website-creation-tutorial]]、[[supply-chain-attack-fundamentals]]

### 执行与加载：PowerShell 多阶段脚本链

| 阶段 | 样本类型 | 核心行为 | 对抗特征 |
|------|----------|----------|----------|
| Stage 1 | PowerShell 下载器 | 从 C2 拉取 Base64 编码的后续 Payload，内存解码执行 | 无文件落地、AMSI 绕过、命令行混淆 |
| Stage 2 | PowerShell 释放器 | 释放 Poison Frog 核心模块（PE/DLL/脚本），建立持久化 | 计划任务、注册表 Run 键、WMI 事件订阅 |
| Stage 3 | 清理器 PE (C 语言) | 仅删除包含后门 PowerShell 脚本的文件，属「反取证/清理」功能模块 | 无网络通信、单一功能、易被忽视 |
| Stage 4 | 双通道 PowerShell 脚本 | 同时包含 DNS 隧道与 HTTP 通道的 Poison Frog 变种，通信通道冗余 | 域生成算法 (DGA)、证书钉扎、流量混淆 |

> **技术细节**：PowerShell 脚本大量使用 `-EncodedCommand`、字符串拼接、变量名随机化、调用 .NET 反射 (`System.Reflection.Assembly::Load`) 实现内存加载，规避静态特征匹配。可参考 [[cobalt-strike-powershell-stager-analysis]]、[[shellcode-analysis-techniques]] 中的 PowerShell 解密与内存加载分析方法。

### Poison Frog 后门核心能力

- **C2 面板**：提供 Web 管理界面，支持多受害者分组、任务下发、日志审计、文件管理、屏幕监控等运营化操作。
- **通信协议**：
  - **HTTP/HTTPS**：标准 RESTful API，流量混淆于正常 Web 流量中。
  - **DNS 隧道**：通过 TXT/AAAA 记录传输指令与数据，适用于严格出站策略环境。
- **功能模块**：
  - 系统信息收集（主机名、IP、AV 列表、补丁级别）
  - 进程/服务/计划任务枚举与操控
  - 文件上传/下载/执行/删除
  - 凭证导出（LSASS 内存、SAM、浏览器存储）
  - 横向移动（SMB/WMI/WinRM/PTH/PTT）
  - 代理/端口转发（SOCKS/HTTP/TCP 隧道）
  - 插件化扩展架构（支持动态加载 .NET Assembly / PowerShell 脚本）
- **持久化**：注册表、计划任务、WMI、COM 劫持、服务创建、DLL 搜索顺序劫持等多重备份。

> **对抗检测**：Poison Frog 的 PowerShell Payload 曾在多起高关注攻击中复用，表明 OilRig 维护成熟的武器化流水线。其流量特征可纳入 [[deep-protocol-feature-analysis]]、[[bazarloader-conti-ransomware-technical-analysis]] 等威胁情报关联分析体系。

### 变种样本溯源

| 样本类型 | 文件特征 | 关键行为 | 溯源价值 |
|----------|----------|----------|----------|
| 清理器 PE | C 语言编译、无签名、体积 < 50 KB、导入表极简 | 遍历指定目录，匹配文件名/内容特征删除后门脚本 | 证明攻击者具备「部署-清理」全生命周期运维能力 |
| 双通道 PS 脚本 | 两段超长 Base64 字符串，分别解码为 DNS/HTTP 通信模块 | 启动时并行建立两条 C2 通道，心跳间隔随机化 | 展示通道冗余设计，提升生存时间 |

## IoC 与检测建议

### 文件指标
- 伪装 Cisco AnyConnect 安装包（SHA256 需结合具体样本）
- 清理器 PE（典型字符串：`DeleteBackdoorScripts`、`PoisonFrogCleaner`）
- 双通道 PowerShell 脚本（特征：同时包含 `Resolve-DnsName`/`Invoke-WebRequest` 且变量名高度混淆）

### 网络指标
- C2 域名/IP（需结合威胁情报平台动态更新）
- DNS 隧道特征：高频 TXT/AAAA 查询、子域名熵值高、TTL 短
- HTTP 通信特征：User-Agent 模仿合法软件、Cookie/Header 携带加密 Token、响应体为 Base64/加密二进制

### 主机行为指标
- `powershell.exe` 以非交互、编码命令启动，父进程为安装程序或 `cmd.exe`
- 计划任务创建、注册表 `Run`/`RunOnce` 写入、WMI `__EventFilter`/`__EventConsumer` 绑定
- 进程注入（目标：`svchost.exe`、`dllhost.exe`、`wmiprvse.exe` 等系统进程）
- LSASS 内存读取（`OpenProcess` + `MiniDumpWriteDump` / `sekurlsa::logonpasswords`）

### 检测规则方向
1. **命令行审计**：启用 PowerShell Script Block Logging (Event ID 4104) + 模块日志 (4103)，匹配 `-EncodedCommand`、`Invoke-Expression`、`[Reflection.Assembly]::Load` 等高危模式。
2. **ETW/AMSI**：部署 [[memory-scanning-tools-evasion-techniques]] 中提及的 `Hunt-Sleeping-Beacons`、`BeaconHunter` 等内存扫描工具，配合 AMSI 回调捕获解码后的脚本内容。
3. **网络流量**：结合 [[deep-protocol-feature-analysis]] 的深度协议特征，对 DNS/HTTP 异常熵值、证书指纹、JA3/JA3S 指纹进行聚类告警。
4. **威胁情报关联**：将 IoC 接入 [[360-quake-extended-threat-intelligence-application]]、[[bazarloader-conti-ransomware-technical-analysis]] 等平台，实现 C2 基础设施历史关联与资产暴露面评估。

## 防御与缓解

| 层面 | 措施 | 说明 |
|------|------|------|
| **边界** | 封禁已知 C2 IP/域名、DNS 隧道检测、SSL 检查解密 | 结合 [[c2-redirectors-malleable-c2-profiles]] 理解重定向器拓扑，避免误封合法 CDN |
| **主机** | 应用控制、PowerShell 受限语言模式、AMSI 强制开启、EDR 内存保护 | 参考 [[windows-kernel-callback-injection-defense]]、[[argument-spoofing-edr-evasion]] 等内核/用户态防御技术 |
| **凭证** | LSASS 保护 (RunAsPPL)、凭证防护、定期轮换服务账号密码 | 关联 [[mimikatz-sekurlsa-pth-internals]]、[[windows-token-nerfing-pplguard-trusted-labels]] 理解凭证窃取与防护对抗 |
| **横向移动** | SMB 签名强制、WMI/WinRM 最小权限、网络微隔离、管理员分级 | 参见 [[internal-network-pivoting-techniques]]、[[shiro-internal-penetration-case-study]] 实战横向移动路径 |
| **应急响应** | 纳入 [[security-incident-response-webshell-case-study]] 标准化流程，重点排查伪装 VPN 客户端的安装记录、计划任务、PowerShell 运行日志 | |

## 关联知识页面

- [[critical-infrastructure-cyber-attack-trends]] —— 关键基础设施攻击趋势中提及 OilRig 活动
- [[cobalt-strike-powershell-stager-analysis]] —— PowerShell Stager 解密与 C2 溯源方法论
- [[shellcode-analysis-techniques]] —— Shellcode/内存加载器逆向分析核心技术栈
- [[deep-protocol-feature-analysis]] —— 深度协议特征提取与威胁感知体系
- [[bazarloader-conti-ransomware-technical-analysis]] —— 同类后门 C2 基础设施关联分析实战
- [[memory-scanning-tools-evasion-techniques]] —— 内存扫描检测工具与 UDRL 规避对抗
- [[internal-network-pivoting-techniques]] —— 内网横向移动与 C2 通道建立实战技术
- [[supply-chain-attack-fundamentals]] —— 供应链投毒攻击面与防御体系
- [[phishing-website-creation-tutorial]] —— 钓鱼投递载体制作与防范
- [[c2-redirectors-malleable-c2-profiles]] —— C2 重定向器与流量混淆配置

## 时间线与归因参考

| 时间 | 事件 | 来源 |
|------|------|------|
| 2016~至今 | OilRig 持续针对中东、欧美能源、政府、金融、电信等领域 | 多家威胁情报厂商公开报告 |
| 2019-12 | 发现伪装 Cisco AnyConnect 投递 Poison Frog 新活动 | 本归档文章（微信公众号「301在路上」/ 安全客等） |
| 2020-01 | 安全社区披露清理器 PE 与双通道 PowerShell 变种 | 同期威胁情报分享 |

> **归因提示**：OilRig 归属伊朗，技术特征包括大量使用 PowerShell、DNS 隧道、开源工具二次开发（如 `Invoke-PSImage`、`Nishang`、`PowerSploit` 模块）、武器化流水线成熟。但归因始终存在「伪旗」风险，建议结合 [[threat-attribution-tracing-techniques]] 多维溯源。

## 结语

OilRig 利用伪装 Cisco AnyConnect 投递 Poison Frog 的攻击链，展示了 APT 组织在「初始访问」阶段对合法软件供应链信任的滥用，以及在「命令与控制」阶段对多通道冗余、内存无文件、运营化面板的成熟运用。防御者需从**资产清单、边界流量深度解析、主机行为基线、威胁情报闭环**四个维度构建纵深检测体系，并在红蓝对抗演练中复现该攻击链验证防御有效性。

## 来源

- [360数字安全-201909-202001_029](../sources/360数字安全-201909-202001_029.md)
