---
title: Valorant Vanguard 内核级反作弊系统安全争议分析
description: 深度分析 Valorant 反作弊系统 Vanguard 的内核模式驱动架构引发的安全争议：内核驱动在 Windows 启动时加载，扩大攻击面、可能导致
  BSOD、无法应用常规缓解措施，且漏洞可波及整个操作系统。
category: program-analysis
tags:
- Valorant
- Vanguard
- 内核级反作弊
- Kernel Driver
- Windows 安全
- 攻击面扩大
- BSOD
- 漏洞缓解
- Riot Games
- Saleem Rashid
date: 2025-01-15
updated: '2026-11-23'
---

## 概述

拳头公司（Riot Games）旗下战术射击游戏 **Valorant** 在公测阶段引入了基于内核级驱动的 **Vanguard** 反作弊系统。该系统采用用户态客户端与内核态驱动相结合的架构，其中内核模式驱动程序在 **Windows 启动过程中加载**，这一设计引发了安全社区的广泛争议。

核心争议点在于：以最高权限运行的内核驱动不仅显著**扩大了系统攻击面**，还可能成为**蓝屏死机（BSOD）的潜在诱因**；更关键的是，内核模式下**无法应用用户态常规的漏洞缓解技术**（如 ASLR、DEP、CFG 等），一旦驱动存在漏洞，其影响可波及整个操作系统。

## 架构机制

### 双层运行模式

| 组件 | 运行层级 | 加载时机 | 权限级别 |
|------|----------|----------|----------|
| Vanguard 客户端 | 用户态 | 游戏启动时 | 标准用户权限 |
| 内核模式驱动 | 内核态 | Windows 启动过程 | SYSTEM / Ring 0 |

### 内核驱动加载流程

1. 系统启动早期阶段，Windows 内核加载 `vgk.sys`（Vanguard 内核驱动）
2. 驱动建立设备对象与符号链接，注册回调例程（进程创建、线程创建、镜像加载等）
3. 游戏启动时，用户态客户端通过 `DeviceIoControl` 与内核驱动通信
4. 驱动监控可疑行为：内存篡改、代码注入、调试器附加、系统调用 Hook 等

## 安全争议深度剖析

### 攻击面显著扩大

内核驱动的代码即攻击面。相比用户态程序：

- **驱动入口点暴露**：`DriverEntry`、派遣例程、IOCTL 处理函数均可被非特权进程触达
- **复杂解析逻辑**：驱动需解析游戏数据、网络包、文件系统元数据，增加逻辑缺陷概率
- **第三方依赖风险**：若引入第三方库（如压缩、加密、脚本引擎），引入供应链攻击面

> **对比参考**：类似架构的反作弊系统（BattlEye、EasyAntiCheat）历史上均曝出过内核驱动漏洞导致的提权利用链。可参考 [[linux-rootkit-lkm-techniques-detection-defense]] 中关于内核模块 Hook 与检测的分析思路。

### 无法应用常规缓解措施

用户态标准缓解技术在内核模式**失效或难以部署**：

| 缓解技术 | 用户态支持 | 内核态现状 | 原因 |
|----------|------------|------------|------|
| ASLR | ✅ 强制 | ⚠️ 部分支持 | 驱动基址随机化需开发者显式配置 `/DYNAMICBASE`，早期驱动常缺失 |
| DEP/NX | ✅ 强制 | ⚠️ 受限 | 内核池分配默认可执行，需显式 `NonPagedPoolNx` |
| CFG/CET | ✅ 编译器支持 | ❌ 不支持 | 内核无控制流防护机制，间接调用无验证 |
| 栈保护 (GS) | ✅ 默认开启 | ⚠️ 手动启用 | 需 `/GS` 编译，且内核栈溢出利用方式不同 |
| 任意代码防护 (ACG) | ✅ 进程级 | ❌ 不适用 | 内核无同等机制 |

> **技术背景**：Windows 内核缓解机制演进滞后于用户态，详见 [[windows-kernel-hardening-mechanisms]]。

### BSOD 与系统稳定性风险

内核驱动缺陷直接导致系统崩溃：

- **空指针解引用**：未校验用户传入指针
- **池损坏**：缓冲区溢出破坏内核堆元数据
- **死锁/超时**：不当同步导致 `DPC_WATCHDOG_VIOLATION` (0x133)
- **双重释放/释放后使用**：对象生命周期管理缺陷

实际案例：Vanguard 早期版本曾因文件系统过滤回调中的竞态条件触发 `SYSTEM_THREAD_EXCEPTION_NOT_HANDLED` (0x7E)，导致大量用户反馈蓝屏。

### 漏洞影响波及整个操作系统

内核驱动漏洞 = **全系统提权原语**：

- 任意内核读/写 → 修改 `EPROCESS` Token 实现提权
- 修改系统服务描述表 (SSDT) / IDT → 持久化 Rootkit
- 绕过 PatchGuard (Kernel Patch Protection) → 长期驻留
- 禁用安全产品回调 → 关闭 EDR/AV 保护

> **关联技术**：参考 [[process-injection-tampering-techniques]] 中内核级注入技术、[[ppl-injection-createprocess-bof-fix]] 中 PPL 进程防护绕过。

## 安全研究员观点

独立安全研究员 **Saleem Rashid** 在接受 *Ars Technica* 采访时明确指出：

> "只要有这么做的驱动程序，就有可能为计算机引入安全和可靠性问题。在此模式下，我们无法实施常规应用程序中可行的漏洞缓解方法。除了游戏本身，漏洞还可能导致整个操作系统的崩溃。"

这一观点反映了安全社区共识：**内核级反作弊以牺牲系统安全边界换取游戏公平性，属于高风险权衡**。

## 攻击场景推演

### 场景一：IOCTL 参数校验缺陷 → 任意内核读写

```c
// 典型漏洞模式
NTSTATUS DispatchIoctl(PDEVICE_OBJECT DeviceObject, PIRP Irp) {
    PIO_STACK_LOCATION irpSp = IoGetCurrentIrpStackLocation(Irp);
    if (irpSp->Parameters.DeviceIoControl.IoControlCode == IOCTL_READ_MEMORY) {
        PUSER_REQUEST req = Irp->AssociatedIrp.SystemBuffer;
        // 缺失 ProbeForRead/ProbeForWrite + MmIsAddressValid
        memcpy(req->OutputBuffer, req->KernelAddress, req->Size);  // 任意内核读
    }
}
```

利用链：打开设备句柄 → 发送恶意 IOCTL → 泄露内核基址 → 覆盖 `HalDispatchTable` / `CI.dll` 签名策略 → 加载未签名驱动 → 部署 Rootkit。

### 场景二：驱动签名绕过 → 恶意驱动加载

Vanguard 驱动需通过 WHQL 签名。若攻击者窃取跨签证书（如历史上的 `CVE-2020-0601` CurveBall）、或利用 `TestSigning` 模式、或通过已有漏洞禁用 `CI!g_CiOptions`，可加载任意恶意驱动。

### 场景三：供应链投毒 → 签名驱动植入后门

攻击拳头公司构建管道，在编译环节注入后门代码，经 WHQL 签名后随更新推送至数百万玩家机器。此类攻击已发生于 `CCleaner`、`SolarWinds` 等供应链事件。

> **参考**：[[supply-chain-attack-fundamentals]]、[[solarwinds-supply-chain-quake-asset-mapping]]。

## 防御与缓解建议

### 针对用户

| 措施 | 说明 | 局限性 |
|------|------|--------|
| 启用 HVCI (Hypervisor-Protected Code Integrity) | 强制内核代码完整性，阻止未签名/篡改驱动加载 | 需 CPU 支持 SLAT、Windows 10/11 Enterprise/Pro、可能与 Vanguard 冲突 |
| 使用独立游戏环境 | 虚拟机（GPU 直通）、双系统、专用物理机 | 成本高、性能损耗、反作弊可能检测虚拟化环境拒绝运行 |
| 监控驱动加载事件 | Sysmon Event ID 6、EDR 驱动加载回调 | 仅能事后发现，无法阻止合法签名驱动的漏洞利用 |
| 及时应用 Windows 更新 | 修补内核已知提权漏洞，升级 PatchGuard 版本 | 零日漏洞窗口期无法防御 |

### 针对厂商（Riot Games / Vanguard 团队）

1. **最小化内核代码**：仅保留核心监控逻辑（进程/线程/镜像回调），复杂解析下放用户态
2. **启用所有编译器缓解**：`/DYNAMICBASE /GUARD:CF /GS /sdl /kernel` 等
3. **严格 IOCTL 参数校验**：`ProbeForRead/Write` + `MmProbeAndLockPages` + `try/except` 结构化异常处理
4. **引入模糊测试**：针对驱动入口点持续化 Fuzzing，参考 [[fuzzing-fundamentals]]、[[fuzzing-gimp-aflpp-0day-discovery]]
5. **建立漏洞赏金计划**：面向内核驱动漏洞设立高额奖励，缩短修复窗口
6. **提供"非内核模式"选项**：如仅用户态监控 + 服务端行为分析，供安全敏感用户选择

## 行业影响与监管视角

- **企业环境冲突**：众多企业 EDR 策略禁止未经审计的内核驱动，导致 Valorant 无法在受管设备运行
- **隐私合规担忧**：内核驱动可枚举全系统进程、文件、网络连接，潜在违反 GDPR、CCPA 等数据最小化原则
- **反作弊军备竞赛**：作弊开发转向 DMA 设备、固件级 Rootkit、云游戏绕过，内核驱动边际收益递减

> **相关讨论**：[[thunderspy-thunderbolt-vulnerability-analysis]] 物理 DMA 攻击绕过内核监控、[[ppl-injection-createprocess-bof-fix]] PPL 保护进程注入技术演进。

## 交叉引用知识页

| 主题 | 页面 | 关联点 |
|------|------|--------|
| Windows 内核缓解机制 | [[windows-kernel-hardening-mechanisms]] | 内核态 ASLR/DEP/CFG 缺失分析 |
| 内核 RootKit 技术 | [[linux-rootkit-lkm-techniques-detection-defense]] | 驱动 Hook、对象隐藏、检测对抗 |
| 进程注入与篡改 | [[process-injection-tampering-techniques]] | 内核辅助注入、PPL 绕过 |
| 供应链攻击 | [[supply-chain-attack-fundamentals]] | 驱动签名投毒、构建管道污染 |
| 模糊测试驱动代码 | [[fuzzing-fundamentals]] | 驱动入口点 Fuzzing 方法论 |
| 内核回调防御 | [[windows-kernel-callback-injection-defense]] | `ObRegisterCallbacks` 防注入实践 |
| Token 操纵与 PPL | [[windows-token-nerfing-pplguard-trusted-labels]] | 内核提权后的权限维持与防御 |
| 系统调用内部机制 | [[windows-syscall-internals-sysenter-kifastcallentry]] | 驱动监控系统调用的底层原理 |

## 总结

Valorant Vanguard 的内核级反作弊架构体现了**安全与可用性的经典权衡困境**：

- **收益**：提高作弊门槛，延缓用户态作弊工具开发
- **代价**：引入内核攻击面、失效缓解机制、系统稳定性风险、隐私合规隐患

长期来看，**服务端权威校验 + 行为分析 + 硬件可信执行环境 (TEE/SEV-SNP) + 零信任架构** 才是可持续的反作弊演进方向。内核驱动应作为过渡性、可选的防御层，而非强制性的单一依赖。

---

> **文档来源**：基于 360 安全快讯微信公众号归档文章《快报⁹⁷丨“刷赞狂魔”病毒来袭，小心秒变“僵尸粉”！》中关于 Valorant Vanguard 反作弊系统的技术片段整理。
> **维护标识**：`program-analysis` 分类知识库，版本 1.0，最后更新 2025-01-15。

## 来源

- [360数字安全-202001-202009_214](../sources/360数字安全-202001-202009_214.md)
