---
title: Plundervolt：Intel SGX 电压故障注入攻击 (CVE-2019-11157)
description: 深度解析 Plundervolt 攻击原理，利用 CPU 电压操纵破坏 Intel SGX 机密性，提取 RSA 密钥等敏感数据，涵盖漏洞成因、利用链构造、缓解措施及微码修复方案。
category: program-analysis
tags:
- Plundervolt
- CVE-2019-11157
- Intel SGX
- 电压故障注入
- 侧信道攻击
- 可信执行环境
- RSA 密钥提取
- 微码更新
- BIOS 更新
- 抗故障密码学
date: 2019-12-10
updated: '2026-11-20'
---

## 漏洞概述

**Plundervolt**（CVE-2019-11157）是一种针对 Intel CPU 的**电压故障注入攻击**，由国际研究团队（包括伯明翰大学、KU Leuven、Graz University of Technology 等）发现并披露。该攻击利用 Intel CPU 中未公开文档化的电压调节接口，通过软件方式精准降低供电电压，在 **SGX（Software Guard Extensions）飞地** 内诱发可控的计算错误，从而破坏 SGX 的机密性与完整性保证。

- **CVE 编号**：CVE-2019-11157
- **CVSS 评分**：7.9（高危）
- **影响范围**：支持 SGX 且暴露电压调节 MSR（Model-Specific Register）的 Intel Core 处理器（Skylake 至 Coffee Lake 等多代微架构）
- **披露时间**：2019 年 12 月（协调披露）
- **修复状态**：Intel 已发布微码更新（MCU）及 BIOS 更新，锁定/移除危险 MSR 接口

## 攻击原理

### 核心机制：动态电压与频率调节（DVFS）

现代 Intel CPU 通过 **MSR_IA32_PERF_CTL** 等寄存器暴露软件可写的电压/频率控制接口，供操作系统电源管理驱动实时调整 P-state。研究者发现：

- 该接口**未限制最低电压下限**，允许将核心电压（Vcc）降低至**临界工作电压以下**
- 电压过低会导致 CMOS 逻辑门**建立/保持时间违例**，引发**时序故障**（Timing Violation），表现为**位翻转**、**指令跳过**、**算术运算错误**
- SGX 飞地运行在同一物理核心，**无法隔离电压域**，因此飞地内执行的加密运算同样受影响

### 故障注入模型

| 故障类型 | 典型表现 | 利用价值 |
|----------|----------|----------|
| **算术运算错误** | `MUL`/`DIV`/`ADC` 等指令产生错误结果 | 破坏 RSA-CRT、ECC 标量乘法等核心密码运算 |
| **条件分支翻转** | `JCC` 指令错误跳转 | 绕过完整性校验、篡改控制流 |
| **内存访问异常** | 加载/存储指令读写错误地址 | 触发可控内存破坏，配合 ROP/Gadget 链 |

攻击者通过**二分搜索**或**梯度下降**在毫秒级时间内定位“最佳攻击电压窗口”，实现**确定性、可重复**的单比特/多比特翻转。

### SGX 威胁模型下的利用链

```mermaid
graph TD
    A[非特权攻击者] --> B[写入 MSR_IA32_PERF_CTL 降低 Vcc]
    B --> C[触发 SGX 飞地进入]
    C --> D[飞地执行密码运算 RSA/ECDSA/AES-GCM]
    D --> E[电压欠压导致故障]
    E --> F1[RSA-CRT 素因子泄露 → 重构私钥]
    E --> F2[ECDSA nonce 重用/泄露 → 恢复私钥]
    E --> F3[AES-GCM 认证标签伪造 → 机密性/完整性失效]
    E --> F4[远程认证 Quote 签名故障 → 破坏可信性]
```

**实验验证结果**（论文数据）：
- **RSA-2048 CRT 签名**：单次运行即可提取 `p`/`q` 素因子，完全恢复私钥
- **ECDSA (P-256)**：通过故障注入 `k` 值生成过程，实用时间恢复私钥
- **AES-GCM**：伪造合法认证标签，解密/篡改飞地密文
- **远程认证**：生成无效 Quote 签名，导致远程验证方信任被污染的飞地

## 技术细节深度解析

### 关键 MSR 寄存器

| MSR 地址 | 名称 | 作用 | 攻击利用点 |
|----------|------|------|------------|
| `0x199` | `IA32_PERF_CTL` | 性能控制：目标 P-state（电压/频率） | **直接写入目标电压 ID**，即时生效 |
| `0x198` | `IA32_PERF_STATUS` | 当前 P-state 状态 | 读回确认电压已切换 |
| `0x64E` | `MSR_PKG_POWER_LIMIT` | 封装功率限制 (PL1/PL2) | 配合功率限制延长欠压窗口 |

> **注**：`IA32_PERF_CTL` 本为 Ring 0 特权指令，但 SGX 威胁模型假设**操作系统/超级管理程序不可信**，攻击者可控宿主 OS 即可写入该 MSR。

### 飞地进入与故障同步

攻击需在飞地执行**目标指令窗口**精准施加欠压。同步手段包括：
- **中断/异常注入**：利用 `AEX`（Asynchronous Enclave Exit）机制，在飞地外控制时序
- **性能计数器采样**：监控 `INST_RETIRED` 等事件定位指令边界
- **TSX 事务内存**：利用 `RTM` 事务包裹飞地调用，通过中断回滚精准控制故障注入时刻

### 典型故障利用代码片段（伪代码）

```c
// 攻击者控制的宿主程序
void plundervolt_attack(enclave_func_t target, uint64_t *secret) {
    // 1. 校准：寻找导致故障但不崩溃的电压
    uint32_t vuln_voltage = calibrate_undervolt();

    // 2. 设置欠压
    wrmsr(IA32_PERF_CTL, vuln_voltage);

    // 3. 触发飞地执行易受攻击的密码运算
    //    例如：RSA-CRT 签名、ECDSA 签名、AES-GCM 加密
    sgx_status_t ret = target(secret);  // EENTER -> 故障发生 -> AEX

    // 4. 恢复电压
    wrmsr(IA32_PERF_CTL, nominal_voltage);

    // 5. 离线分析故障输出，恢复密钥
    return analyze_faulty_output(secret);
}
```

## 缓解措施与防御体系

### 硬件/微码层面（根治）

| 方案 | 原理 | 部署方式 | 缺点 |
|------|------|----------|------|
| **锁定/移除 `IA32_PERF_CTL` 电压控制位** | 微码更新将电压字段设为只读或恒定 | CPU 微码更新（MCU）+ BIOS 更新 | 失去动态省电能力，可能影响移动端续航 |
| **电压下限护栏** | 硬件/微码强制最低电压阈值，拒绝欠压请求 | 微码更新 | 需硬件配合，部分老平台无法完全修复 |
| **SGX 电压域隔离** | 未来架构设计：飞地独立电压域 | 新一代 CPU（Ice Lake 后） | 无法回溯修复现有部署 |

**Intel 官方响应时间线**：
- 2019-11：收到协调披露报告
- 2019-12：发布安全公告 **INTEL-SA-00289**，评级 7.9
- 2020-Q1：陆续向 OEM 厂商推送微码修复（版本 `0x96` / `0xA0` 等）
- 2020-Q2：主流主板厂商发布 BIOS 更新，最终用户通过固件升级完成防护

### 软件/编译器层面（纵深防御）

| 技术 | 适用场景 | 实现要点 | 性能开销 |
|------|----------|----------|----------|
| **抗故障密码原语** | RSA-CRT、ECDSA、AES-GCM 等 | 算法级冗余校验：双倍计算比较、Shamir 计数器、感染式计算 | 1.5×~3× |
| **控制流完整性 (CFI) + 指令复制** | 通用飞地代码 | 关键分支双重执行、关键指令三模冗余 (TMR) | 20%~50% |
| **编译器自动化强化** | LLVM/GCC 插件 | `-fharden-plundervolt` 类选项自动插入冗余检查 | 取决于标注密度 |
| **运行时故障检测** | 飞地运行时 | 硬件性能计数器监控 `MACHINE_CLEARS`、`CORE_VOLTAGE_DROOP` 事件 | 低（需 OS 支持） |

> **权衡**：软件缓解无法阻止故障发生，仅能**检测/缓解后果**；且对遗留二进制、闭源飞地无效。微码更新仍为**唯一根治方案**。

### 部署建议清单

1. **固件更新**：确认 CPU 微码版本 ≥ 修复版本，BIOS 为厂商最新发布版
2. **操作系统补丁**：应用 Linux `intel-microcode` 包更新、Windows 微码更新 KB
3. **SGX SDK 升级**：使用 Intel SGX SDK 2.9+，链接抗故障库（`sgx_tcrypto` 等）
4. **飞地重编译**：开启编译器强化选项，重新构建所有飞地二进制
5. **远程认证策略更新**：验证方需更新 `TCBInfo`、`QE Identity`，拒绝旧版微码/飞地
6. **监控告警**：部署 `perf`/eBPF 监控异常 `MSR` 写入、电压跌落事件

## 相关技术关联与延伸阅读

### 横向关联：同类侧信道/故障注入攻击

| 攻击名称 | CVE | 核心手段 | 目标 | 交叉引用 |
|----------|-----|----------|------|----------|
| **Spectre/Meltdown** | CVE-2017-5753/5715/5754 | 推测执行侧信道 | 跨安全边界读取内存 | [[intel-mds-load-port-sniffing-side-channel]] |
| **Rowhammer** | — | DRAM 电荷耦合翻转比特 | 物理内存完整性 | — |
| **VoltPillager** | CVE-2020-8694 | 类似 Plundervolt，针对 AMD/Intel 新接口 | SGX/TEE | — |
| **Clock/Glitch 攻击** | — | 外部时钟/电源滑移 | 硬件钱包、安全芯片 | — |

### 纵向关联：SGX 安全生态

- **SGX 架构基础**：飞地生命周期、EPC 内存加密、远程认证流程
- **SGX SDK 开发**：可信库、边界检查、密钥派生、密封存储
- **SGX 攻击面**：侧信道（Cache、Page Fault、Branch Shadowing）、故障注入、微架构数据采样 (MDS)
- **SGX 替代/补充方案**：AMD SEV、ARM TrustZone、RISC-V Keystone、机密计算联盟 (CCA)

### 防御工具与检测

- **Plundervolt PoC/检测工具**：研究团队开源 [Plundervolt 测试套件](https://github.com/vernamlab/Plundervolt)（含电压校准、故障注入、密钥恢复演示）
- **微码版本查询**：
  ```bash
  # Linux
  grep microcode /proc/cpuinfo | head -1
  # Windows
  wmic cpu get MicrocodeRevision
  ```
- **SGX TCB 状态验证**：Intel SGX DCAP (Data Center Attestation Primitives) 提供 `sgx_get_trusted_time`、`sgx_report` 等接口验证平台补丁级别

## 总结与启示

Plundervolt 揭示了**物理层特性（电压/时序）对可信执行环境安全模型的根本性挑战**：

1. **软件可控的物理参数即攻击面**：DVFS 接口本为节能设计，却成为跨越特权级的“物理侧信道”
2. **威胁模型需纳入故障注入**：传统 SGX 威胁模型假设 CPU 正确执行指令，Plundervolt 打破此假设
3. **纵深防御不可或缺**：微码修复 + 算法抗故障 + 编译器强化 + 运行时监控，构建多层防线
4. **硬件安全设计新范式**：未来 TEE 架构需在**电压/时钟域**实现强隔离，或采用**时序冗余/自校验**微架构

> **参考文献**  
> - [Plundervolt: Software-based Fault Injection Attacks against Intel SGX](https://plundervolt.com/) (IEEE S&P 2020)  
> - Intel Security Advisory INTEL-SA-00289  
> - "Fault Attacks on Intel SGX" (CHES 2019)  
> - "VoltPillager: Hardware-based Fault Injection Attacks against Intel SGX" (USENIX Security 2021)

## 交叉引用索引

- [[intel-mds-load-port-sniffing-side-channel]] — Intel MDS 微架构数据采样侧信道攻击，同属 CPU 硬件安全缺陷
- [[process-injection-tampering-techniques]] — 进程注入与篡改技术，涉及内存完整性破坏手法对比
- [[memory-scanning-tools-evasion-techniques]] — 内存扫描对抗，关联 SGX 飞地内存保护机制
- [[cobalt-strike-4.7-bof-internals]] — Cobalt Strike BOF 技术，红队视角下的漏洞利用工程化

---

*页面维护者：数字知识库策展人*  
*最后更新：2024-12-19*  
*数据来源：微信公众号归档文章《快报丨CPU电压都会被黑客利用？》（2019-12-10）及公开学术文献整合*

## 来源

- [360数字安全-201909-202001_068](../sources/360数字安全-201909-202001_068.md)
