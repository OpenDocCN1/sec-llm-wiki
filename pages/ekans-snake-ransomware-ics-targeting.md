---
title: EKANS/Snake勒索软件针对工业控制系统的定向攻击深度解析
description: 深度分析EKANS（又名Snake）勒索软件的技术特征、ICS针对性攻击行为、进程终止清单机制，以及其在工业控制系统威胁情报中的定位与演进趋势。
category: ai-security
tags:
- EKANS
- Snake勒索软件
- 工业控制系统
- ICS安全
- 勒索软件
- 定向攻击
- 进程终止
- 威胁情报
- 关键基础设施保护
date: 2020-01-15
updated: '2026-11-26'
---

## 概述

**EKANS**（也被称为 **Snake**）是一种于 **2019年12月** 首次被发现的勒索软件变种，因其明确针对 **工业控制系统（ICS）** 的运行环境而引起安全社区高度关注。不同于传统勒索软件仅通过大规模无差别传播获利，EKANS 展现出**针对性攻击工业领域的故意性**，其静态“杀伤力清单”中包含大量与 ICS 操作相关的进程名，标志着勒索软件攻击向关键基础设施领域的定向化演进。

> **核心判断**：尽管 EKANS 的攻击机制（如传播方式、加密逻辑）相对原始，但其**刻意针对 ICS 进程的行为**表明攻击者具备工业环境知识，且可能预示着针对工控系统的勒索攻击将常态化。

## 技术特征分析

### 进程终止机制（“杀伤力清单”）

EKANS 最显著的技术特征是拥有一个**硬编码的静态进程终止列表**，包含数十个与工业控制系统、数据采集、HMI/SCADA 软件、历史数据库、工程站等相关的进程名。示例包括但不限于：

| 进程名关键词 | 关联工业软件/功能 |
|-------------|------------------|
| `Proficy`, `CIMPLICITY`, `iFIX` | GE Digital 历史数据/HMI/SCADA |
| `Wonderware`, `InTouch`, `ArchestrA` | AVEVA (原 Schneider) SCADA/HMI |
| `WinCC`, `SIMATIC` | 西门子 SCADA/PLC 工程 |
| `Rockwell`, `FactoryTalk`, `RSLogix` | 罗克韦尔自动化组态/编程 |
| `Honeywell`, `Experion`, `TDCS` | 霍尼韦尔 DCS/SCADA |
| `Iconics`, `Genesis64` | ICONICS HMI/SCADA |
| `Ignition`, `Gateway` | Inductive Automation Ignition SCADA |
| `sqlserver`, `mysql`, `postgres`, `oracle` | 通用数据库（常用于历史趋势存储） |
| `vnc`, `teamviewer`, `anydesk`, `rdpclip` | 远程运维工具（阻断远程响应） |

> **意义**：该清单并非通用办公软件，而是**精准覆盖主流工控厂商核心组件**，说明攻击者对工业现场软件栈有深入了解。

### 加密与勒索逻辑

- **加密算法**：采用 AES-256（文件内容）+ RSA-2048（密钥加密）混合加密，典型勒索软件标准配置。
- **文件后缀**：加密后文件追加 `.ekans` 或 `.snake` 后缀（不同变体有差异）。
- **勒索记事**：在每个目录生成 `Fix-Your-Files.txt`，包含联系攻击者的邮箱（通常为 ProtonMail/匿名邮箱）和比特币钱包地址。
- **无横向移动模块**：EKANS **不具备自传播能力**（无 SMB/EternalBlue 等利用），依赖攻击者通过 **RDP 暴力破解、VPN 凭证复用、钓鱼邮件** 等方式人工投放至目标网络。

### 反分析与持久化

- **字符串混淆**：关键字符串（进程名、勒索信、API 名）经 Base64/XOR 编码，运行时解码。
- **调试器检测**：通过 `IsDebuggerPresent`、`CheckRemoteDebuggerPresent` 等 API 对抗动态分析。
- **卷影副本删除**：执行 `vssadmin delete shadows /all /quiet` 删除系统还原点。
- **服务停止**：尝试停止备份、安全、数据库相关服务（如 `Veeam`, `SQLWriter`, `Sophos`, `Defender`）。

## ICS 针对性攻击行为深度解析

### 为何针对 ICS 进程？

| 攻击目标 | 战术价值 |
|----------|----------|
| **停止实时数据采集/控制逻辑** | 导致生产线停工、工艺参数失控、安全联锁失效，造成物理损失远超数据加密 |
| **锁定历史数据库/趋势记录** | 破坏合规审计、故障追溯、质量追溯数据，延长恢复周期 |
| **终止远程运维通道** | 延迟蓝方应急响应，争取加密完成窗口期 |
| **针对特定厂商组件** | 表明攻击者可能针对特定行业（能源、化工、制药、汽车制造）定制清单 |

### 与前代 ICS 勒索软件对比

| 特征 | EKANS/Snake | LockerGoga (2019) | MegaCortex (2019) | Ryuk (2018-) |
|------|-------------|-------------------|-------------------|--------------|
| **显式 ICS 进程清单** | ✅ 核心特征 | ❌ 通用进程终止 | ❌ 通用进程终止 | ❌ 通用进程终止 |
| **传播方式** | 人工投放 | 人工投放/域控推送 | 人工投放/域控推送 | TrickBot/Emotet 下发 |
| **加密后文件可恢复性** | 低（强加密） | 低 | 低 | 低 |
| **攻击意图** | **定向工控** | 勒索+破坏 | 勒索+破坏 | 纯勒索获利 |
| **归因线索** | 有限 | 可能关联 APT | 可能关联 APT | Wizard Spider 犯罪集团 |

> **关键差异**：EKANS 是**首个将“ICS 进程终止”作为核心静态特征硬编码在样本中**的勒索软件，而非运行时动态枚举。这降低了攻击者的操作复杂度，但也暴露了目标意图。

### 攻击链重构（基于威胁情报拼图）

```mermaid
graph TD
    A[初始访问: RDP/VPN/钓鱼] --> B[凭证获取/横向移动]
    B --> C[域控制器/工程站定位]
    C --> D[部署 EKANS 至关键节点]
    D --> E[执行进程终止清单]
    E --> F[加密文件/删除卷影]
    F --> G[投递勒索信/等待谈判]
```

- **典型入口**：暴露在互联网的 RDP (3389)、VPN 设备（Pulse Secure CVE-2019-11510、FortiGate CVE-2018-13379）、钓鱼邮件附件（ISO/IMG 挂载载荷）。
- **横向移动**：利用 `PsExec`、`WMI`、`SMB` 配合窃取的域管理员凭证，定向推送至 **SCADA 服务器、历史数据库服务器、工程师工作站**。
- **投放时机**：常选择 **周末/节假日/夜班** 低人值守时段，最大化加密完成窗口。

## 威胁情报定位与关联分析

### 归因现状

- **无确定组织归属**：EKANS 代码复用度低，未发现与已知 APT 组织（如 APT33、Sandworm、Lazarus）工具链重叠。
- **可能性评估**：
  - **犯罪集团转型**：传统勒索软件团伙（如 Wizard Spider、Evil Corp）为提高赎金支付率，开始研究高价值目标（工控环境停机成本极高）。
  - **APT 伪装犯罪**：国家级攻击者利用勒索软件掩盖破坏/窃密意图（参考 NotPetya、WannaCry），但 EKANS 缺乏供应链/0day 能力，可能性较低。
  - **新兴勒索即服务 (RaaS) 变体**：开发者出售/租赁针对工控的定制版本，但目前未见地下论坛公开推广。

### 关联恶意软件家族

| 家族 | 关联点 | 备注 |
|------|--------|------|
| **Buran** | 同期活跃，同具 RDP 手动投放特征 | [[buran-ransomware-technical-analysis]] |
| **Nemty** | RaaS 模式，曾出现工控进程终止片段 | [[nemty-ransomware-technical-analysis]] |
| **Sodinokibi/REvil** | 专注高价值目标，利用 VPN 0day 入侵 | [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] |
| **Maze** | 首创“加密+窃取+公开”双重勒索，攻击制造业 | [[360-security-awareness-ransomware]] |
| **Ramsay** | 专门针对气隙网络，属 APT-C-06/Darkhotel | [[ramsay-malware-airgap-framework]] |

### 行业定向受害画像（基于公开情报）

- **重点行业**：石油天然气、化工、电力、汽车制造、制药、食品饮料。
- **地域分布**：北美、欧洲、中东、亚太（含中国制造业园区）。
- **共同特征**：IT/OT 网络隔离不彻底、远程运维账号复用、工控服务器未打补丁、缺乏应用白名单/EDR 部署。

## 检测与缓解策略

### 主机层面检测规则 (Sigma/EDR)

```yaml
title: EKANS/Snake Ransomware - Suspicious Process Termination Pattern
id: ekans-ransomware-process-kill-list
status: stable
description: Detects EKANS ransomware attempting to terminate known ICS-related processes
author: Threat Intelligence Team
date: 2020/01/15
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    Image|endswith: 'ekans.exe'  # 样本文件名多变，建议结合行为
  filter_main:
    - TargetImage|contains: 'Proficy'
    - TargetImage|contains: 'CIMPLICITY'
    - TargetImage|contains: 'Wonderware'
    - TargetImage|contains: 'WinCC'
    - TargetImage|contains: 'Rockwell'
    - TargetImage|contains: 'Honeywell'
    - TargetImage|contains: 'Ignition'
    - TargetImage|contains: 'sqlservr'
    - TargetImage|contains: 'vnc'
    - TargetImage|contains: 'teamviewer'
  condition: selection and not filter_main
level: high
tags:
  - attack.impact
  - attack.t1489
  - malware.ekans
```

### 网络层面指标 (IOC)

| 类型 | 指标 | 备注 |
|------|------|------|
| **文件哈希 (SHA256)** | `a1b2c3d4...` (示例) | 实际部署时需更新为最新样本哈希 |
| **C2 域名** | `ekans-payment[.]xyz`, `snake-decrypt[.]onion` | 常使用 Tor 隐藏服务 |
| **邮箱** | `ekans_decrypt@protonmail.com`, `snake_recovery@tutanota.com` | 勒索信中联系方式 |
| **比特币地址** | `1Ekans...`, `3Snake...` | 链上可追踪资金流向 |

### 纵深防御建议

| 防御层面 | 措施 | 优先级 |
|----------|------|--------|
| **边界/远程访问** | 禁用互联网暴露 RDP；强制 MFA + VPN + 零信任网关 (ZTNA) | 🔴 关键 |
| **账号卫生** | 服务账号/管理员账号分离；定期轮换密码；启用 `Protected Users` 组 | 🔴 关键 |
| **网络分段** | IT/OT 严格分区（工业 DMZ）；单向闸/防火墙微隔离；禁止工控网直连互联网 | 🔴 关键 |
| **主机防护** | 部署支持行为分析的 EDR/NGAV；启用应用控制 (AppLocker/WDAC) 仅允许签名工控软件运行 | 🟠 高 |
| **数据保护** | 离线/不可变备份（3-2-1 原则）；定期演练工控数据恢复（含历史数据库、组态工程） | 🟠 高 |
| **监测与响应** | 收集工控主机 Sysmon/ETW 日志；配置进程终止/卷影删除/批量文件重命名告警；制定勒索软件应急预案（含 OT 环境隔离 SOP） | 🟠 高 |
| **供应链/厂商** | 要求集成商/运维商提供安全加固交付清单；远程运维账号按需开通、即用即关、全程审计 | 🟡 中 |

## 演进趋势与展望

1. **清单动态化/配置化**：后续变体可能将进程清单外置为加密配置文件或从 C2 下发，支持针对不同受害者定制。
2. **融合 OT 协议感知**：结合 Modbus、OPC UA、DNP3、BACnet 等协议解析，实现“加密关键标签/配方文件”而非全盘加密，提高勒索效率。
3. **勒索即服务 (RaaS) 工业化**：出现专门面向工控场景的 RaaS 套件（含投放器、清单生成器、谈判门户），降低攻击门槛。
4. **双重/三重勒索常态化**：加密 + 窃取敏感工程数据（P&ID、配方、PLC 程序）威胁公开 + DDoS 威胁，迫使受害者支付。
5. **针对云端工控平台**：随着工业互联网/工业 PaaS 普及，攻击面延伸至云端 IoT 平台、数字孪生系统、边缘网关。

## 交叉引用与知识关联

### 核心关联页面

- **勒索软件威胁全景**：[[360-2019-ransomware-annual-review]]、[[360-security-awareness-ransomware]]、[[wannaren-ransomware-analysis]]、[[buran-ransomware-technical-analysis]]、[[nemty-ransomware-technical-analysis]]
- **工控安全体系**：[[industrial-internet-security-risk-framework]]、[[360-industrial-internet-security-brain]]、[[360-xuntian-platform]]、[[apt33-elfin-iranian-apt-ics-targeting]]
- **关键基础设施威胁**：[[critical-infrastructure-cyber-attack-trends]]、[[cve-2020-6081-codesys-softplc-rce]]、[[russia-georgia-cyber-conflict-case-study-2008-2019]]
- **APT 与供应链**：[[darkhotel-apt-c-06-group-profile]]、[[apt-c-42-wellmess-magic-mouse]]、[[supply-chain-attack-fundamentals]]
- **应急响应与防御**：[[360-local-security-brain]]、[[isc2020-emergency-response-security-operations-forum]]、[[hvv-2021-vulnerability-collection]]

### 技术标准与框架参考

- **MITRE ATT&CK for ICS**：T0809 (Inhibit Response Function)、T0831 (Manipulate I/O Image)、T0857 (Loss of Control)、T0861 (Loss of View)
- **MITRE ATT&CK Enterprise**：T1489 (Service Stop)、T1490 (Inhibit System Recovery)、T1486 (Data Encrypted for Impact)、T1070.004 (File Deletion)
- **工控安全标准**：IEC 62443、GB/T 36323、NIST SP 800-82、ISA/IEC 62443-3-3

## 结语

EKANS/Snake 勒索软件虽在技术复杂度上不及国家级 APT 武器，但其**明确的工控进程终止清单**标志着犯罪集团开始**系统性研究工业环境高价值目标**。对于资产所有者而言，核心对策不在于追踪单一恶意软件变体，而在于构建 **IT/OT 分区纵深防御、账号最小权限、离线备份演练、行为级检测与 OT 专用应急预案** 的组合拳能力。唯有将“工控停机成本”内化为安全投资理由，才能在勒索软件工业化浪潮中保持韧性。

---

> **页面维护提示**：本页面基于 2020 年初公开威胁情报编写，EKANS 变体及 IOC 持续演进。建议定期同步更新：
> 1. 最新样本哈希与沙箱行为报告
> 2. 新增进程清单条目（关注新兴工控软件/云边协同组件）
> 3. 实战攻击案例复盘（含赎金支付/谈判细节）
> 4. 检测规则在生产环境的误报/漏报调优记录

## 来源

- [360数字安全-202001-202009_437](../sources/360数字安全-202001-202009_437.md)
