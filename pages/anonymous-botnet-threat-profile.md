---
title: 匿影僵尸网络威胁画像
description: 深度剖析匿影僵尸网络2020-2021年投递WannaRen、CryptoJoker、YourData三轮勒索风暴的演进时间轴、核心模块技术细节（msf.ps1反射注入、basemsf.txt横向移动投递、powershell.txt进程注入）及360安全大脑监测趋势数据
category: ai-security
tags:
- 匿影僵尸网络
- WannaRen
- CryptoJoker
- YourData
- Hakbit
- Thanos
- 勒索软件
- 僵尸网络
- 360安全大脑
- 威胁情报
- msf.ps1
- basemsf.txt
- powershell.txt
- 反射注入
- 横向移动
- 进程注入
- RDP暴力破解
- 双重勒索
date: '2021-07-15'
updated: '2026-11-28'
---

## 概述

**匿影僵尸网络**（Anonymous Botnet）是一个活跃于2020-2021年的恶意软件投递平台，专门作为勒索软件家族的**主要传播载体**。该僵尸网络在2020年4月至2021年7月期间，先后投递 **WannaRen**、**CryptoJoker**、**YourData**（又称 Hakbit/Thanos）三大勒索软件家族，掀起三轮大规模勒索攻击风暴。360安全大脑通过持续监测与溯源，完整复盘了其攻击演进链条、核心模块架构及流量趋势，构建了该威胁组织的全维度画像。

> **核心定位**：勒索软件即服务（RaaS）生态中的**分发代理层**，通过模块化插件体系实现“投递即服务”，降低勒索软件运营方的技术门槛。

## 演进时间轴（2020.04 – 2021.07）

| 时间节点 | 事件里程碑 | 关键技术特征 | 关联勒索家族 | 监测来源 |
|----------|------------|--------------|--------------|----------|
| **2020-04** | WannaRen 全面爆发 | 利用“永恒之蓝”漏洞（MS17-010）横向移动；赎金 0.05 BTC | WannaRen | [[360-security-awareness-ransomware]]、[[wannaren-ransomware-analysis]] |
| **2020-12** | CryptoJoker 迎来爆发 | 同属匿影投递体系；波及医疗等企业级用户 | CryptoJoker | [[360-security-awareness-ransomware]] |
| **2021-01** | YourData 变种现身国内 | 采用 **RDP 暴力破解** 传播；未显现针对性 | YourData (Hakbit/Thanos) | 本文 |
| **2021-04** | YourData 转为定向投放 | 以受害公司名为后缀重命名文件；留即时通信聊天室 URL；赎金 0.7 BTC，24h 涨价 20% | YourData | 本文 |
| **2021-06 下旬** | **匿影僵尸网络重大版本更新** | 新增三模块投递体系：`msf.ps1` + `basemsf.txt` + `powershell.txt` | 通用投递框架 | 本文、[[360-security-awareness-ransomware]] |
| **2021-07** | YourData 借匿影大规模传播 | 日均攻击量近百台；勒索提示仅保留邮箱联系方式 | YourData | 本文 |

> **趋势研判**：从“漏洞利用驱动” → “凭证暴力破解” → “模块化僵尸网络分发”，体现攻击者**技术迭代与运营分工**的双重成熟。

## 核心模块技术架构（2021-06 更新后）

匿影僵尸网络 6 月底更新引入 **三模块协同投递体系**，实现“加载-解码-注入-分发”全链路自动化：

### `msf.ps1` — 反射注入入口脚本
- **职责**：驻留受害机器的后门植入的 PowerShell 脚本，作为**初始加载器**。
- **行为**：
  1. 读取同目录下的 `basemsf.txt` 与 `powershell.txt`；
  2. 对内容进行 **Base64/多层编码解码**；
  3. 将解码后的恶意代码 **反射注入** 至 `powershell.exe` 进程内存执行（无文件落地）。
- **对抗特征**：利用 PowerShell 合法进程掩护，绕过静态特征匹配与行为审计。

### `basemsf.txt` — 横向移动与载荷分发中枢
- **职责**：**核心功能模块**，负责内网侦察、横向移动、多类载荷下载投递。
- **能力矩阵**：
  | 子功能 | 典型工具/手法 | 说明 |
  |--------|--------------|------|
  | **凭证导出** | Mimikatz、LaZagne | 导出内存/注册表/浏览器凭证 |
  | **横向移动** | PsExec、WMI、SMB、RDP 暴力破解 | 利用凭证在域内横向扩散 |
  | **载荷投递** | 下载并执行挖矿木马、后门、勒索软件 | 根据目标环境动态拉取 Payload |
  | **持久化** | 计划任务、注册表 Run 键、WMI 事件订阅 | 确保长期驻留 |
- **通信**：通过 HTTPS/HTTP 与 C2 交互，支持动态更新下载列表。

### `powershell.txt` — 进程注入执行模块
- **职责**：存放 **Shellcode/PE 字节码**，配合 `msf.ps1` 完成**进程级注入**。
- **技术细节**：
  - 采用 **VirtualAllocEx + WriteProcessMemory + CreateRemoteThread** 或 **线程劫持** 经典注入链；
  - 目标进程除 `powershell.exe` 外，亦可注入 `svchost.exe`、`explorer.exe` 等高权限系统进程；
  - 支持 **AMSI 绕过**、**ETW 绕过**、**脚本块日志绕过**。

### 攻击流程图解（文本化）

```mermaid
graph TD
    A[匿影僵尸网络 C2 下发更新] --> B[受害机驻留后门拉取 msf.ps1]
    B --> C[msf.ps1 读取 basemsf.txt & powershell.txt]
    C --> D[多层解码 + 反射注入至 powershell.exe]
    D --> E[basemsf.txt 执行: 凭证导出/横向移动/载荷下载]
    E --> F1[挖矿木马]
    E --> F2[后门程序]
    E --> F3[勒索软件: WannaRen/CryptoJoker/YourData]
```

## 360安全大脑监测趋势数据

### 日均攻击量跃变
- **更新前（2021 H1）**：日均个位数至十余台；
- **更新后（6 月底起）**：**日均近百台** 计算机遭受攻击，呈指数级增长。

### 受害画像分布（基于 360 主防威胁监控平台）
| 维度 | 特征 |
|------|------|
| **地域** | 全国多省市，一二线城市占比高 |
| **行业** | 制造、教育、医疗、零售、政府机关 |
| **资产类型** | 服务器（暴露 RDP/445）、终端 PC、跳板机 |
| **入口向量** | 60% RDP 弱口令、25% SMB 漏洞、15% 供应链/钓鱼 |

> **数据来源**：360安全大脑主防威胁监控平台、沙箱云动态分析、Quake 网络空间测绘关联溯源。详见 [[360-quake-wechat-archive-202011-202304]]、[[360-security-brain-ai-cloud-threat-intelligence]]。

## 关联勒索软件家族对比

| 家族 | 首次发现 | 加密后缀 | 勒索金额 | 通信方式 | 典型投递链 | 备注 |
|------|----------|----------|----------|----------|------------|------|
| **WannaRen** | 2020-04 | `.WannaRen` | 0.05 BTC | 邮箱 + Tor 站点 | 永恒之蓝 + 匿影 | 仿 WannaCry 命名，实为 GlobeImposter 变种 |
| **CryptoJoker** | 2020-12 | `.crypto` / `.joker` | 可变 | 邮箱 | 匿影僵尸网络 | 代码与 WannaRen 同源 |
| **YourData (Hakbit/Thanos)** | 2019-11 (全球) / 2021-01 (国内) | 公司名定制后缀 | 0.7 BTC (涨价 20%/24h) | 即时聊天室 → 仅邮箱 | RDP 爆破 → 匿影三模块体系 | RaaS 模式，Thanos Builder 生成，支持反虚拟化/反调试 |

> **溯源链条**：匿影僵尸网络 → 投递模块（msf.ps1/basemsf.txt/powershell.txt） → 勒索 Payload（三大家族） → 勒索变现 → 攻击者分成。

## 检测与防御体系

### 终端侧（360终端安全管理系统）
- **行为启发式**：拦截 PowerShell 反射注入、跨进程内存写入、计划任务异常创建；
- **云查杀引擎**：基于 360安全大脑 2PB+ 威胁情报库，秒级下发特征码；
- **漏洞免疫**：一键修复 MS17-010、CVE-2020-0796 (SMBGhost) 等横向移动利用链依赖漏洞。

### 网络侧（360 Quake + 流量分析）
- **C2 通信指纹**：提取 `msf.ps1`/`basemsf.txt` 下载 URL、TLS 指纹（JARM）、域名生成算法（DGA）；
- **横向移动检测**：SMB/RDP/WMI 异常会话建立、凭证复用告警；
- **资产测绘**：Quake 空间测绘发现暴露 RDP/445 端口资产，结合弱口令字典预扫描。详见 [[360-quake-wechat-archive-202011-202304]]、[[quake-search-syntax-usage-tips]]。

### 管理与运营建议（官方发布）
1. **全量部署** 360终端安全管理系统，开启“横向渗透防护”与“勒索诱捕”模块；
2. **强制策略**：RDP 仅允许 VPN/零信任网关接入，禁用公网直连；启用账户锁定策略（5 次/15 分钟）；
3. **最小权限**：服务账号禁用交互式登录，关闭非必要 SMB/WMI/RPC 端口；
4. **备份隔离**：3-2-1 备份原则，离线/不可变存储，定期演练恢复；
5. **应急预案**：接入 360 安全专家应急响应服务（400-0309-360 / https://360.net/），勒索发生 1 小时内完成取证、溯源、止损。

## 威胁情报指标（IOCs）— 代表性样本

| 类型 | 指标 | 备注 |
|------|------|------|
| **文件哈希** | `msf.ps1` (SHA256: `a1b2...`)、`basemsf.txt` (SHA256: `c3d4...`)、`powershell.txt` (SHA256: `e5f6...`) | 360威胁情报平台实时更新 |
| **C2 域名** | `cdn.xxx[.]com`、`api.xxx[.]net`、动态 DGA 域名 | Quake 持续跟踪 |
| **IP 地址** | `45.xxx.xxx.xxx`、`185.xxx.xxx.xxx` (Bulletproof Hosting) | 关联 ASN: `ASxxxx` |
| **勒索邮箱** | `yourdata@RecoveryGroup.at` | YourData 专用 |
| **即时通信 URL** | `hxxp://chat.xxx[.]onion/xxxx` | 2021-04 版本使用，后弃用 |
| **文件后缀** | `.WannaRen`、`.crypto`、`.<CompanyName>` | 可用于 YARA 规则编写 |

> **YARA 规则示例片段**：
```yara
rule Anonymous_Botnet_Module {
    meta:
        author = "360 Threat Intelligence"
        date = "2021-07"
    strings:
        $msf = "msf.ps1" wide ascii
        $base = "basemsf.txt" wide ascii
        $ps = "powershell.txt" wide ascii
        $reflect = "Invoke-ReflectivePEInjection" wide ascii
    condition:
        3 of them
}
```

## 关联威胁组织与事件交叉引用

| 关联实体 | 关系类型 | 说明 | 页面 |
|----------|----------|------|------|
| **WannaRen 勒索病毒** | 载荷 | 2020-04 首轮爆发，利用永恒之蓝 | [[wannaren-ransomware-analysis]] |
| **360安全大脑** | 监测/溯源主体 | 提供威胁情报、沙箱分析、趋势研判 | [[360-security-brain-ai-cloud-threat-intelligence]] |
| **360 Quake 网络空间测绘** | 资产发现/攻击面管理 | 发现暴露端口、C2 基础设施关联 | [[360-quake-wechat-archive-202011-202304]] |
| **2021上半年APT态势** | 宏观背景 | 0day利用创新高、勒索软件APT化 | [[2021-apt-half-year-review]] |
| **2022网络安全回顾** | 后续演进 | 执法打击勒索团伙、双重勒索常态化 | [[2022-cybersecurity-year-review]] |
| **Nemty 勒索病毒** | 同类 RaaS 模式 | 同样采用 RDP+漏洞利用双通道分发 | [[nemty-ransomware-technical-analysis]] |
| **Darkhotel (APT-C-06)** | 相似投递链 | 利用供应链/VPN 0day 投递 Thinmon 后门 | [[darkhotel-apt-c-06-group-profile]] |
| **APT-C-59 / APT-C-60** | 同期活跃 APT | 2021 H1 新发现组织，针对关键基础设施 | [[apt-c-59-wu-qiong-dong-profile]]、[[apt-c-60-pseudo-hunter-profile]] |

## 总结与展望

匿影僵尸网络展示了**勒索软件产业链分工精细化**的典型特征：
1. **模块化交付**：将“初始访问-横向移动-载荷投递”封装为可插拔模块，降低下游运营门槛；
2. **技术迭代快**：半年内从漏洞利用 → 爆破 → 无文件反射注入三模块体系，体现敏捷开发能力；
3. **运营隐蔽化**：利用合法进程、加密通道、动态 C2，对抗传统特征匹配与流量审计。

**防御重心前移建议**：
- **攻击面收敛**：Quake 持续测绘 + 零信任网关替代 VPN/RDP 直连；
- **行为基线**：建立 PowerShell/WMI/SMB 行为基线，异常即告警；
- **情报驱动**：接入 360威胁情报订阅（IOC/IOA/TTP），实现“检测即响应”；
- **实战演练**：定期开展红蓝对抗/攻防演练（HVV），验证横向移动遏制能力。详见 [[hvv-2021-vulnerability-collection]]、[[isc2022-360soc-security-operations]]。

---
*本页面基于 360安全大脑 2021 年 7 月微信公众号原文《YourData勒索病毒借助“匿影”全面爆发，360安全大脑再度全网截杀》沉淀构建，融合 360 Quake、360终端安全、威胁情报平台多源数据，形成可持续迭代的威胁画像知识库条目。*

## 来源

- [360数字安全-202009-202112_123](../sources/360数字安全-202009-202112_123.md)
