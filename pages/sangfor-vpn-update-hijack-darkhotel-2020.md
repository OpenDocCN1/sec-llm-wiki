---
title: 深信服 VPN 客户端自动更新机制缺陷被 Darkhotel 利用的完整攻击链复盘
description: 深度复盘 2020 年 3-4 月 Darkhotel (APT-C-06) 利用深信服 SSL VPN 客户端自动更新逻辑缺陷，通过劫持升级程序
  SangforUD.exe 投递 Thinmon 多阶段后门，攻击中国驻外机构及北京、上海政府单位的完整攻击链：服务器失陷、配置篡改、恶意程序投递、Shellcode
  多阶段加载、打印机服务劫持持久化。
category: ai-security
tags:
- Darkhotel
- APT-C-06
- 深信服
- Sangfor
- SSL VPN
- 供应链攻击
- 自动更新劫持
- Thinmon
- 后门
- Shellcode
- 360安全大脑
- 2020年
date: 2020-04-06
updated: '2026-11-23'
---
## 概述

2020 年 3 月至 4 月初，**360 安全大脑**捕获并披露了一起针对中国驻外机构及国内政府单位的定向 APT 攻击活动。攻击者为半岛国家级黑客组织 **Darkhotel (APT-C-06)**，利用 **深信服 SSL VPN 客户端自动更新机制存在的逻辑缺陷**，在攻破 VPN 服务器后篡改升级配置文件并替换升级程序 `SangforUD.exe`，向 VPN 客户端投递 **Thinmon** 模块化后门框架，实现多阶段 Shellcode 加载、打印机服务劫持持久化及远程控制。

- **攻击时间窗口**：2020 年 3 月起持续至 4 月初
- **受影响范围**：超 200 台 VPN 服务器失陷，波及中国多处驻外机构、北京及上海相关政府单位
- **核心漏洞**：VPN 客户端启动连接时默认触发升级检查，仅做版本号比对，**未对下载程序进行签名验证、哈希校验或完整性检查**
- **恶意样本**：`SangforUD.exe` (伪装升级程序) → `Thinmon` 后门框架 (`thinmon.dll` + `Sangfor_tmp_1.dat`)
- **归因溯源**：360 安全大脑关联历史攻击链，确认为 Darkhotel (APT-C-06) 组织所为
- **厂商响应**：2020-04-03 360 报告漏洞 (SRC-2020-281)，2020-04-06 深信服发布安全公告并推送修复版本

> **交叉引用**：Darkhotel 组织画像与历史攻击活动详见 [[darkhotel-apt-c-06-group-profile]]；360 本地安全大脑对 VPN 木马的查杀能力详见 [[360-local-security-brain]]。

## 攻击时间线

| 日期 | 事件 |
|------|------|
| 2020-03 起 | 攻击者开始大规模攻破深信服 VPN 服务器，植入恶意升级配置与程序 |
| 2020-04-03 | 360 向深信服应急响应中心书面报告漏洞细节，厂商确认编号 SRC-2020-281 |
| 2020-04-06 | 深信服官方发布安全公告，启动漏洞响应，推送修复版本 |
| 2020-04-06 | 360 发布详细技术复盘文章（本文归档来源），发布修复建议与专杀工具 |

## 技术细节深度解析

### 漏洞成因：客户端自动更新逻辑缺陷

深信服 SSL VPN 客户端在建立连接时，默认从 VPN 服务器固定路径下载配置文件（含版本号与下载 URL），随后下载并执行 `SangforUD.exe` 完成升级。**关键缺陷**：

- 仅对比版本号，**无数字签名验证、无哈希校验、无完整性保护**
- 信任服务器下发的任意可执行文件，**假定服务器可信**
- 升级过程无用户交互、无提示，**静默执行**

```text
伪代码还原（图 2）：
1. 读取服务器配置文件获取 version、download_url
2. if server_version > local_version:
3.     download(download_url) -> SangforUD.exe
4.     execute(SangforUD.exe)   // 无任何校验
```

> **同类供应链攻击对比**：REvil/Sodinokibi 利用 Pulse Secure VPN (CVE-2019-11510) 投递勒索软件，详见 [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]]。

### 攻击链完整复现

```mermaid
graph TD
    A[攻破 VPN 服务器] --> B[篡改升级配置文件]
    B --> C[替换 SangforUD.exe 为恶意版本]
    C --> D[受害者启动 VPN 客户端]
    D --> E[客户端下载并执行恶意 SangforUD.exe]
    E --> F[释放 Thinmon 核心组件 thinmon.dll]
    F --> G[劫持打印机服务 TPWinPrn.dll 实现持久化]
    G --> H[加载解密 Sangfor_tmp_1.dat]
    H --> I[三种方式启动 DAT: 加载/线程/注入]
    I --> J[与 C2 交互执行恶意指令]
```

#### 恶意 `SangforUD.exe` 伪装细节
- **签名伪造**：攻击者模仿正常程序签名信息（公司名、产品名、版本号），普通用户难以察觉（图 1 对比）
- **行为一致**：保留原升级程序的正常安装流程，同时在后台启动后门加载器

#### Thinmon 后门框架多阶段加载机制（图 3-7）

| 阶段 | 组件 | 核心行为 | 技术特点 |
|------|------|----------|----------|
| **Stage 0** | `SangforUD.exe` (恶意) | 释放 `thinmon.dll` 到系统目录，修改注册表劫持打印机服务 | 利用老旧系统组件 `TPWinPrn.dll` 的 DLL 劫持缺陷，属“带漏洞的合法白文件”利用 |
| **Stage 1** | `thinmon.dll` (核心后门) | 创建线程访问 C2 下载 **Shellcode #1** 并执行 | Shellcode 纯内存执行，无文件落地 |
| **Stage 1 Shellcode** | 内存 Shellcode | 收集 IP、MAC、OS 版本、进程列表等指纹信息上传 C2 | 侦察阶段，决定后续投递策略 |
| **Stage 2** | C2 下发 **Shellcode #2** | 安装恶意 DLL 组件，解密加载 `Sangfor_tmp_1.dat` | `dat` 文件为真正功能模块，支持加载/线程启动/进程注入三种运行模式 |
| **Stage 3** | `Sangfor_tmp_1.dat` | 与 C2 交互，执行文件管理、屏幕监控、键盘记录、远程 Shell 等 | 模块化插件化设计，复用 Meterpreter 部分组件代码 |

> **Thinmon 框架深度分析**：模块化架构、插件体系、加密通信协议、Meterpreter 代码复用详见 [[thinmon-backdoor-framework-technical-analysis]]。

### 持久化技术：打印机服务 DLL 劫持

- **目标组件**：`TPWinPrn.dll` (旧版打印机驱动组件，存在已知 DLL 劫持缺陷)
- **手法**：
  1. 修改注册表 `HKLM\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\Version-3\` 相关键值
  2. 将恶意 `thinmon.dll` 重命名为 `TPWinPrn.dll` 放置于系统目录
  3. 重启打印机服务或等待系统重启触发加载
- **隐蔽性**：利用合法系统服务启动流程，白名单机制易放行，EDR 检测难度大

### C2 基础设施与通信

- **通信方式**：HTTPS + 自定义加密协议，Shellcode 与 DAT 文件均通过云端下发
- **域名/IP**：文章未公开完整 IoC，360 安全大脑已纳入威胁情报库实时拦截
- **关联历史**：Darkhotel 过往使用 Lurker、Retro、Collector、Ramsay 等武器库，**Ramsay 具备“跳跃气隙网络”能力** [[ramsay-malware-airgap-framework]]

## 归因分析：为何判定为 Darkhotel (APT-C-06)

1. **代码复用与风格一致**：Thinmon 框架与 Darkhotel 历年样本共享核心加密算法、C2 协议字段、错误码定义
2. **基础设施重叠**：C2 服务器 IP/域名与 2019 年“双星”0day 攻击活动 [[360-security-brain-ai-cloud-threat-intelligence]] 基础设施高度重合
3. **目标选择特征**：长期针对中国政府、外交、国防、高新技术企业，符合 Darkhotel 画像
4. **时间关联**：2020 年 3 月起活动激增，配合全球疫情远程办公窗口期
5. **360 历史追踪**：360 安全大脑自 2014 年起持续跟踪该组织，已关联 40+ APT 组织画像

> **组织完整画像**：Darkhotel 演进历程、核心武器库 (Lurker/Retro/Collector/Thinmon/Ramsay)、典型战役、归因证据链详见 [[darkhotel-apt-c-06-group-profile]]。

## 影响评估

| 维度 | 影响范围 |
|------|----------|
| **直接受害** | 200+ 台 VPN 服务器失陷，数千客户端植入后门 |
| **目标实体** | 中国多处驻外使领馆/机构、北京市及上海市多个政府部门 |
| **数据风险** | 内网文件窃取、屏幕监控、键盘记录、凭据导出、横向移动跳板 |
| **供应链隐患** | 同型号旧版本 (M6.3 R1 发布于 2014) 仍广泛部署，成批量攻击靶场 |
| **运维失误** | 受害单位将敏感配置信息置于公开可访问页面，辅助攻击者侦察 |

## 修复与缓解建议（360 官方发布）

1. **升级服务端**：管理员按厂商方案将 VPN 服务器升级至最新版本，修复已知漏洞
2. **限制管理端口**：禁止外网/非信任 IP 访问 VPN 管理控制台端口
3. **强化凭据**：管理员账号使用高强度密码，防暴力破解
4. **客户端防护**：避免连接不受信任的 VPN 服务器
5. **终端查杀**：全盘扫描并开启 360 安全卫士实时防护，已集成专杀特征库
6. **网络层拦截**：部署 360 本地安全大脑/宙合 NDR 识别 C2 通信异常 [[360-local-security-brain]][[360-zhouhe-huoan-platforms]]

## 启示与防御体系构建

### 供应链信任边界重构
- **客户端自更新必须强制签名验证 + 哈希校验 + 版本降级保护**
- **服务端分发文件需双签名 (厂商+运维方) 并引入透明日志审计**

### 远程办公安全新范式
- **零信任架构 (ZTNA/SDP) 替代传统 VPN** [[remote-work-security-covid19-20200210]]
- **设备指纹+动态准入+持续认证**，压缩攻击面
- **关键基础设施资产测绘与漏洞感知常态化** [[quake-extended-threat-intelligence-application]]

### APT 防御纵深体系
| 层级 | 能力 | 360 对应组件 |
|------|------|--------------|
| 威胁感知 | 全网空间测绘、IoC 实时订阅 | 360 Quake、威胁情报云 [[360-security-brain-ai-cloud-threat-intelligence]] |
| 端点防护 | 行为启发式、内存 Shellcode 捕获、DLL 劫持拦截 | 360 终端安全管理系统、本地安全大脑 [[360-local-security-brain]] |
| 网络检测 | 流量异常建模、C2 通信关联、横向移动识别 | 宙合 NDR、虎安 EDR [[360-zhouhe-huoan-platforms]] |
| 溯源响应 | 攻击链自动复现、取证证据链固化、专家协同 | 360 SOC、安全运营中心 [[isc2022-360soc-security-operations]] |

### 运维安全基线
- 定期清理过期组件 (如 `TPWinPrn.dll` 等旧版白文件)
- 管理后台强制 MFA、IP 白名单、操作审计日志上送 SIEM
- 敏感配置文件严禁公网可达，最小权限原则

## 相关知识页面交叉引用

| 页面 | 关联说明 |
|------|----------|
| [[darkhotel-apt-c-06-group-profile]] | Darkhotel 组织完整画像、武器库演进、历史战役 |
| [[thinmon-backdoor-framework-technical-analysis]] | Thinmon 后门框架模块化架构、插件体系、通信协议深度剖析 |
| [[360-local-security-brain]] | 本地安全大脑对 VPN 木马的捕获、查杀、免疫补丁能力 |
| [[360-security-brain-ai-cloud-threat-intelligence]] | 威胁情报云对 APT 攻击的感知、归因、知识图谱构建 |
| [[ramsay-malware-airgap-framework]] | Darkhotel 另一核心武器 Ramsay 的气隙跳跃能力 |
| [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] | 同期勒索软件组织利用 VPN 漏洞的供应链攻击对比 |
| [[remote-work-security-covid19-20200210]] | 疫情下远程办公安全威胁全景与零信任替代方案 |
| [[critical-infrastructure-cyber-attack-trends]] | 关键基础设施面临的供应链攻击、APT 渗透趋势演进 |
| [[quake-extended-threat-intelligence-application]] | 网络空间测绘在攻击面管理、资产发现中的实战应用 |
| [[isc2022-360soc-security-operations]] | 360 SOC 实战化安全运营保障体系与自动化响应能力 |

## 附录：IoC 与检测规则 (摘要)

> 完整 IoC 已纳入 360 威胁情报平台，企业用户可通过 360 Quake、本地安全大脑、宙合 NDR 订阅实时规则。

| 类型 | 示例 | 说明 |
|------|------|------|
| 文件哈希 (SHA256) | `恶意 SangforUD.exe`、`thinmon.dll`、`Sangfor_tmp_1.dat` | 360 病毒库已收录，支持云查杀 |
| C2 域名/IP | 多个动态域名、境外 VPS IP | 威胁情报库实时更新，建议封锁 |
| 注册表键值 | `HKLM\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\Version-3\*` 篡改 | 启用注册表审计策略监控 |
| 进程行为 | `spoolsv.exe` 加载非标准路径 DLL、异常网络连接 | EDR 行为规则拦截 |
| 网络流量 | HTTPS 非标准证书指纹、固定周期心跳、Shellcode 下载特征 | NDR/流量分析平台建模检测 |

---

**文档维护**：本页面基于 360 安全大脑 2020-04-06 微信公众号独家披露文章归档沉淀，后续如有厂商补丁详情、新变种分析、溯源报告将持续更新。

## 来源

- [360数字安全-202001-202009_249](../sources/360数字安全-202001-202009_249.md)
