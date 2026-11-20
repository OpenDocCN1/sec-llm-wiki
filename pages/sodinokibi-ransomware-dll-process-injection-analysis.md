---
title: Sodinokibi/REvil 勒索病毒新变种 DLL 进程注入技术分析
description: 深度分析 Sodinokibi/REvil 勒索病毒最新变种采用 DLL 文件形式配合进程注入技术规避检测的技术细节，涵盖样本形态变化、注入机制、Payload
  部署及防御对抗策略。
category: program-analysis
tags:
- Sodinokibi
- REvil
- Ransomware
- DLL Injection
- Process Injection
- Malware Analysis
- EDR Evasion
- Threat Intelligence
date: '2019-11-25'
updated: '2026-11-21'
---

## 概述

2019 年 11 月底，安全研究人员捕获到 **Sodinokibi（REvil）勒索病毒** 的最新变种样本。该变种呈现显著特征：**样本均为 DLL 文件而非传统 EXE 可执行程序**，通过**进程注入** 将核心加密逻辑注入合法进程执行，以规避静态查杀与行为监控。此技术演进标志着该勒索软件家族在免杀对抗层面的进一步升级。

> **背景链接**：Sodinokibi 于 2019 年 4 月首次在国内被发现，5 月 24 日在意大利通过 RDP 暴力破解大规模传播，被视为 GandCrab 的接班人。详见 [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] 中的早期攻击活动复盘。

## 样本形态演变

### 从 EXE 到 DLL 的战略转变

| 特征 | 早期版本 | 最新变种（2019-11） |
|------|----------|---------------------|
| 文件类型 | PE EXE | PE DLL |
| 执行方式 | 直接运行 | 依赖加载器/注入器加载 |
| 部署形态 | 落地执行 | 内存驻留，配合进程注入 |
| 静态特征 | 易被特征库匹配 | 核心逻辑剥离，单独 DLL 难以直接触发 |

**技术推测**：攻击者预先生成一批核心 Payload DLL，后续通过下发 Loader/Injector 实现动态加载，形成"核心代码与加载器分离"的模块化投递链。

## 进程注入技术实现分析

### 注入流程重构

```mermaid
graph TD
    A[初始访问/Loader 执行] --> B[解密/释放 Core Payload DLL]
    B --> C[枚举目标进程]
    C --> D[OpenProcess 获取句柄]
    D --> E[VirtualAllocEx 分配内存]
    E --> F[WriteProcessMemory 写入 DLL 路径/Shellcode]
    F --> G[CreateRemoteThread / NtCreateThreadEx / QueueUserAPC 触发加载]
    G --> H[目标进程上下文执行加密逻辑]
```

### 关键技术点

1. **目标进程选择**：倾向于高权限、常驻、白名单进程（如 `svchost.exe`、`explorer.exe`、`lsass.exe` 等），降低 EDR 告警概率
2. **内存分配与写入**：使用 `VirtualAllocEx` + `WriteProcessMemory` 经典组合，或结合 `NtMapViewOfSection` 实现 Section 映射注入
3. **执行触发方式**：
   - `CreateRemoteThread` + `LoadLibrary`（经典但易被监控）
   - `NtCreateThreadEx` 绕过用户态 Hook
   - `QueueUserAPC` 配合 `NtTestAlert` 实现异步执行
   - **Reflective DLL Injection (RDI)**：DLL 自带加载器，无需磁盘落地，详见 [[aceldr-technical-analysis]] 中的 RDI/sRDI/Donut 技术体系
4. **模块隐藏**：注入后通过 PEB 链表卸载、修改模块属性、抹除 PE 头等手法隐藏模块痕迹，参考 [[pe-manual-mapping-loader-implementation]] 与 [[phantom-dll-hollowing-technique]]

### 与通用进程注入/镂空技术的对比

| 技术类别 | 典型代表 | 核心区别 | 检测对抗重点 |
|----------|----------|----------|--------------|
| 经典 DLL 注入 | `CreateRemoteThread` + `LoadLibrary` | 依赖磁盘 DLL，易被文件监控捕获 | 监控 `LoadLibrary` 调用、远程线程创建 |
| 反射式注入 (RDI) | Donut、sRDI | 纯内存加载，无磁盘落地 | 内存扫描 PE 结构、VAD 节点异常 |
| 进程镂空 | Process Hollowing、Doppelganging、Ghosting、Herpaderping | 替换合法进程镜像 | Sysmon Event ID 25、镜像路径与内存不一致 |
| **Sodinokibi 新变种** | **DLL 注入 + 模块隐藏** | **核心 Payload 为独立 DLL，配合 Loader 投递** | **行为链关联：Loader 释放 DLL → 进程注入 → 高风险 API 调用** |

详细对比见 [[process-injection-tampering-techniques]] 与 [[aceldr-technical-analysis]]。

## 核心 Payload (DLL) 行为特征

### 加密逻辑特征
- 采用 **AES-256 + RSA-2048** 混合加密（文件级 AES，密钥由 RSA 保护）
- 遍历本地/网络共享驱动器，跳过系统关键目录（`Windows`、`Program Files` 等）
- 文件加密后重命名追加随机扩展名，生成勒索记录（`README.[ext].txt`）
- 删除卷影副本 (`vssadmin delete shadows`)、禁用恢复模式、清除事件日志

### 反分析与免杀手法
- **字符串加密/动态解密**：关键字符串（API 名、路径、勒索信息）运行时解密
- **API 动态解析**：通过 PEB 遍历导出表 + 哈希比对获取函数地址，规避 IAT 静态分析，见 [[pe-export-table-internals]] 与 [[shellcode-analysis-techniques]]
- **调试器检测**：`NtGlobalFlag`、`BeingDebugged`、硬件断点检测、时序检测
- **沙箱/虚拟机检测**：CPU 核心数、内存大小、MAC 地址厂商、注册表制品、特定进程名
- **延迟执行/环境感知**：通过 `GetTickCount` 时间差、鼠标移动检测、特定文件/注册表存在性判断真实环境

## 检测与防御对抗策略

### 静态检测层面
- **DLL 文件特征**：熵值异常、区段属性异常（如 `.text` 可写）、导入表极少/为空、导出函数单一（如仅导出 `DllEntryPoint`）
- **YARA 规则构建**：结合加密常量、勒索记录模板、特定 API 调用序列（`CryptAcquireContext` → `CryptGenKey` → `CryptEncrypt`）

### 动态行为监控
| 监控点 | 事件来源 | 关键指标 |
|--------|----------|----------|
| 进程创建/注入 | Sysmon Event ID 1/8/10 | 非签名进程打开高权限进程、`WriteProcessMemory` 跨进程写入、`CreateRemoteThread` 目标为系统进程 |
| 模块加载 | Sysmon Event ID 7 | 非磁盘路径模块加载、模块路径与磁盘文件不一致、PE 头特征异常 |
| 文件系统活动 | Sysmon Event ID 11/23/26 | 大量文件重命名、高频 `WriteFile`、`DeleteFile`、勒索记录写入 |
| 注册表操作 | Sysmon Event ID 12/13 | 修改启动项、禁用恢复、清除日志相关键值 |
| 网络连接 | Sysmon Event ID 3 | 向 C2 域名/IP 发送心跳、上传加密密钥 |

### 内存扫描与 EDR 对抗
- **内存扫描规避**：该变种通过 DLL 注入而非进程镂空，内存中保留目标进程原有镜像完整性，仅增加额外模块。需结合 [[memory-scanning-tools-evasion-techniques]] 中 Hunt-Sleeping-Beacons、BeaconHunter、Moneta、pe-sieve 等工具的检测原理（VAD 遍历、PE 头校验、模块链表一致性、YARA 内存扫描）部署针对性规则。
- **PPL (Protected Process Light) 绕过**：若注入目标为 PPL 进程（如 `MsMpEng.exe`），需处理 `CreateProcess` `bInheritHandles=FALSE` 限制，参考 [[ppl-injection-createprocess-bof-fix]] 与 [[windows-token-nerfing-pplguard-trusted-labels]]。
- **Argument Spoofing**：命令行与镜像路径分离对抗进程创建监控，见 [[argument-spoofing-edr-evasion]]。

### 网络层面溯源与阻断
- **C2 通信特征**：HTTP/HTTPS 请求、特定 User-Agent、Cookie 参数、证书指纹复用（参考 [[bazarloader-conti-ransomware-technical-analysis]] 中 Conti/BazarLoader 的 C2 指纹画像方法）
- **威胁情报关联**：结合 [[0x6270-hvv-vulnerability-threat-intelligence]]、[[360-quake-extended-threat-intelligence-application]] 等平台的 IoC 订阅与主动测绘能力，批量发现关联基础设施。

## 事件响应与处置建议

1. **隔离与遏制**：断网隔离受感染主机，阻断横向移动与 C2 通信
2. **内存取证**：使用 `procdump`/`comae`/`volatility` 导出目标进程内存，提取注入 DLL 样本，还原加密密钥（若未释放私钥）
3. **样本溯源**：提取 DLL 导出函数、加密常量、PDB 路径、编译时间戳、代码签名证书等归因指标
4. **恢复策略**：优先离线备份恢复；无备份时评估是否存在解密工具（No More Ransom 项目）、影子副本残留、文件恢复工具
5. **根因修复**：修补初始入口（RDP 强认证/禁用、VPN 漏洞补丁、钓鱼邮件网关拦截、供应链组件更新）
6. **全网排查**：基于 IoC（文件哈希、IP/域名、注册表键值、Mutex 名称）开展全网扫描，清理残留 Loader 与注入痕迹

## 关联知识页面

- [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] — REvil/Sodinokibi 早期 Pulse Secure VPN 攻击活动复盘
- [[process-injection-tampering-techniques]] — 进程镂空/篡改五大技术原理对比与 Sysmon 检测规避
- [[aceldr-technical-analysis]] — PE 不落地执行技术体系：RDI、sRDI、Donut、Process Doppelganging/Ghosting/Herpaderping
- [[phantom-dll-hollowing-technique]] — Phantom DLL Hollowing 模块隐藏与内存注入技术
- [[pe-manual-mapping-loader-implementation]] — PE 手动映射加载器完整实现（导入表修复、重定位、模块隐藏）
- [[memory-scanning-tools-evasion-techniques]] — 主流内存扫描工具检测原理与 UDRL 规避实现对抗效果
- [[ppl-injection-createprocess-bof-fix]] — PPL 进程注入 `bInheritHandles` 限制绕过与 BOF 方案
- [[argument-spoofing-edr-evasion]] — Argument Spoofing 对抗 EDR 进程创建监控
- [[bazarloader-conti-ransomware-technical-analysis]] — Conti/BazarLoader C2 基础设施指纹画像与威胁情报生产流程
- [[360-quake-extended-threat-intelligence-application]] — 360 Quake 空间测绘批量发现勒索软件 C2 基础设施实战
- [[cobalt-strike-4.7-bof-internals]] — Cobalt Strike 4.7 BOF 内部实现与 PPL 注入规避内存扫描案例
- [[windows-token-nerfing-pplguard-trusted-labels]] — Token Nerfing 攻击原理、PPLGuard 缓解方案与 Trusted Labels 机制

## 时间线摘要

| 时间 | 事件 |
|------|------|
| 2019-04 | Sodinokibi 首次在国内被捕获 |
| 2019-05-24 | 意大利发现 RDP 传播活动，大规模感染 |
| 2019-11 | 捕获首批 **DLL 形态** 变种样本，确认采用进程注入部署核心 Payload |
| 2019-11-后续 | 预判将通过 Loader/Injector 下发 DLL 进行持续传播 |

## 结语

Sodinokibi/REvil 向 **DLL + 进程注入** 模式的演进，体现了勒索软件家族在**模块化交付、免杀对抗、内存驻留**三个维度的工程化成熟度提升。防御端需从单点文件查杀转向**行为链关联分析、内存完整性校验、进程注入全链路监控、威胁情报驱动的主动测绘与溯源**的纵深防御体系。

## 来源

- [360数字安全-201909-202001_094](../sources/360数字安全-201909-202001_094.md)
