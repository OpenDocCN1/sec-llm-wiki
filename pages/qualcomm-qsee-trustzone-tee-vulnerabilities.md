---
title: 高通 QSEE/TrustZone TEE 漏洞深度解析：CheckPoint 与 Zimperium 研究揭示的亿级设备影响
description: 深度解析 CheckPoint 与 Zimperium 研究团队发现的高通 QSEE (Qualcomm Secure Execution
  Environment) 关键漏洞。涵盖基于 ARM TrustZone 的 TEE 架构安全性、CVE-2019-14041 竞争条件导致 TrustZone
  指针滥用、CVE-2019-14040 内核内存映射 use-after-free 实现 Root 权限提升、CheckPoint 逆向工程与模糊测试发现的多个
  CVE、受影响设备范围（Pixel、三星、小米、LG 等亿级 Android 设备）、漏洞利用原理、厂商修复时间线及缓解措施，构建移动 SoC 可信执行环境防护知识体系。
category: program-analysis
tags:
- Qualcomm
- QSEE
- TrustZone
- TEE
- ARM
- CVE-2019-10574
- CVE-2019-14040
- CVE-2019-14041
- CheckPoint
- Zimperium
- 模糊测试
- 逆向工程
- 移动安全
- 可信执行环境
- 硬件安全
- 竞争条件
- Use-After-Free
- 提权
date: 2019-11-21
updated: '2026-11-23'
---

## 概述

2019 年下半年，网络安全公司 **CheckPoint** 与 **Zimperium zLabs** 先后发布研究报告，披露 **高通芯片 QSEE (Qualcomm Secure Execution Environment)** 存在多个严重安全漏洞。QSEE 是基于 **ARM TrustZone** 技术实现的 **TEE (Trusted Execution Environment，可信执行环境)**，被称为高通芯片的“安全世界”，负责保护设备中最敏感的数据：私有加密密钥、密码、信用卡/借记卡凭证、指纹等生物识别信息。

据 **360 数字安全** 2019 年 11 月 21 日快报引用外媒报道，Zimperium 披露的两个漏洞（CVE-2019-14040、CVE-2019-14041）影响所有搭载高通芯片组的 Android 设备，可被利用为恶意应用提供完整的 Root 权限。CheckPoint 此前披露的研究则通过逆向工程与模糊测试发现 7 个漏洞，影响范围覆盖 **Pixel、LG、小米、索尼、HTC、OnePlus、三星** 等主流厂商的手机、平板及 IoT 设备，**受影响设备达亿级规模**。

高通发言人声明表示相关漏洞已被修复，建议用户及时下载补丁。

## 技术背景：ARM TrustZone 与 QSEE 架构

### ARM TrustZone 技术原理

ARM TrustZone 是所有 Cortex-A 类处理器的基本功能，通过 ARM 架构安全扩展引入，创建隔离的虚拟安全环境，为丰富系统提供机密性和完整性。支持 TrustZone 的芯片运行在两个世界：

| 世界 | 称呼 | 权限 | 典型组件 |
|------|------|------|----------|
| **Normal World** | 普通世界 / 非安全世界 | 低特权 | Android OS、驱动程序、普通应用、Root 权限进程 |
| **Secure World** | 安全世界 / 可信世界 | 高特权 | QSEE、Trustlets (可信应用)、硬件加密引擎、安全存储 |

![TrustZone组件](../Images/e4908a9b538efac358c11650c8cfb275.png)

### QSEE 在 TrustZone 中的定位

- **QSEE** 是高通对 **GlobalPlatform TEE 规范** 的具体实现之一
- 运行在 **EL3 (Monitor Mode)** 或 **Secure EL1**，硬件隔离于 Normal World
- 核心职责：
  1. **敏感数据存储**：加密密钥、生物特征模板、支付凭证
  2. **可信应用托管**：为 Trustlets 提供隔离执行环境
  3. **信任链锚点**：验证启动链、固件签名、Trustlet 签名
  4. **硬件抽象**：统一管理加密加速器、安全时钟、防回滚计数器

> **关键隔离特性**：即使 Normal World 获得 Root 权限，也无法直接访问 Secure World 内存、寄存器或外设。跨世界通信仅通过 **SMC (Secure Monitor Call)** 指令经由 Monitor 层中转。

## Zimperium zLabs 研究：CVE-2019-14040 与 CVE-2019-14041

### 漏洞概况

| 漏洞编号 | 类型 | 影响组件 | 核心成因 | 利用结果 | 披露时间线 |
|----------|------|----------|----------|----------|------------|
| **CVE-2019-14041** | 竞争条件 | 缓冲区更新函数 / TrustZone 接口 | 缓冲区更新函数通过指针发送至 TrustZone 时存在竞态 | TrustZone 指针滥用，打破隔离边界 | 2019-07-31 报告，2019-08-04 PoC 提交 |
| **CVE-2019-14040** | Use-After-Free (UAF) | 内核内存映射 | 内核内存映射对象生命周期管理缺陷，先释放后使用 | 内核任意代码执行，配合 CVE-2019-14041 实现完整 Root 提权 | 同上 |

> **攻击链逻辑**：攻击者首先利用 **CVE-2019-14041** 的竞争条件，操纵发送给 TrustZone 的缓冲区指针，实现对 Secure World 内存引用的篡改或信息泄露；随后触发 **CVE-2019-14040** 的内核 UAF，劫持内核控制流，结合 TrustZone 侧的指针滥用，完成从 Normal World 应用层到 Kernel 再到 Secure World 的完整提权链，最终获得 **Root 权限** 并绕过 TEE 保护。

### CVE-2019-14041 详情：TrustZone 指针竞争条件

**漏洞位置**：Normal World 与 Secure World 交互的缓冲区更新函数（可能位于 QSEE 通信驱动 `qseecom` 或 Trustlet 代理层）。

**根因分析**：
1.  Normal World 通过共享内存缓冲区与 TrustZone 交换数据，缓冲区地址通过指针传递给 SMC 处理程序。
2.  更新缓冲区指针/长度的函数缺乏原子性保护或锁机制。
3.  攻击者在 Normal World 创建两个线程：线程 A 反复调用合法的 SMC 请求；线程 B 在竞争窗口期内修改共享内存指针指向恶意构造的内存区域（如内核敏感结构体、TrustZone 代码段）。
4.  TrustZone 处理程序使用已被篡改的指针进行读写，**导致 TrustZone 读取/写入攻击者可控内存**，打破硬件隔离语义。

**利用原语**：
- **TrustZone 任意地址读/写**（受限于 SMC 处理程序逻辑）
- **绕过 TrustZone 输入验证**，注入恶意命令参数
- **泄露 Secure World 指针/地址布局**，绕过 KASLR/TEE ASLR

### CVE-2019-14040 详情：内核内存映射 Use-After-Free

**漏洞位置**：内核驱动中负责管理共享内存映射的对象生命周期代码（如 `ion` 分配器、QSEE 共享内存驱动 `qseecom` 中的 `vm_area_struct` 管理）。

**根因分析**：
1.  内核创建共享内存映射对象供 Normal World 与 QSEE 通信。
2.  在特定错误路径或并发释放场景下，映射对象被释放（`kfree`/`vfree`），但文件描述符或驱动上下文中仍保留悬空指针。
3.  攻击者触发释放后，通过堆喷射（Heap Spraying）重新占用该内存块，构造伪造的 `vm_area_struct` 或 `file_operations` 结构体。
4.  后续驱动操作（如 `mmap`、`ioctl`、页错误处理）引用悬空指针，**导致内核控制流劫持**。

**利用原语**：
- **内核任意代码执行 (KASLR Bypass + RIP Control)**
- **修改 `cred` 结构体提权至 Root**
- **禁用 SELinux / 写保护绕过 (CR0.WP / PXN / PAN)**

### 组合利用链：从 App 到 Root 到 TrustZone 绕过

```mermaid
graph TD
    A[恶意 App (Normal World)] --> B[触发 CVE-2019-14041 竞争条件]
    B --> C[篡改发送给 TrustZone 的共享内存指针]
    C --> D[TrustZone 使用恶意指针 读写/泄露 Secure World 数据]
    A --> E[触发 CVE-2019-14040 内核 UAF]
    E --> F[内核堆喷射 劫持控制流]
    F --> G[获取 Kernel Root 权限 修改 cred]
    G --> H[加载内核模块/修补内核 内存]
    H --> I[利用 TrustZone 指针控制 绕过/植入 Trustlet]
    I --> J[完全控制设备 持久化 APT]
```

## CheckPoint 研究：逆向工程与模糊测试发现的漏洞群

### 研究方法论

#### Secure World 逆向工程

研究团队完成了对高通 QSEE 操作系统的**全量逆向分析**，包括：

- **固件提取**：从设备分区（如 `tz`, `rpm`, `modem`）获取 QSEE 镜像
- **文件系统解析**：识别 `.mdt` (Trustlet 容器)、`.b00-.bxx` (ELF 段)、签名证书链
- **内核模块分析**：QSEE 微内核、IPC 机制、内存管理、能力权限模型
- **Trustlet 接口还原**：SMC 调用约定、共享内存缓冲区、命令码分发表

#### 定向模糊测试框架

针对 QSEE 与 Trustlet 交互面设计专用 Fuzzer，在三星、LG、摩托罗拉实体设备上测试：

```c
// 伪代码：Trustlet Fuzzing 主循环
while (true) {
    trustlet = select_target(); // dxhdcp2, sec_store, authnr 等
    input = mutate(valid_command_structure); // 变异命令码、共享内存布局、指针、长度
    smc_call(trustlet.uuid, input); // 通过 SMC 注入
    if (detect_crash()) save_crash_case(input); // 监控 QSEE 崩溃、Watchdog 复位
}
```

**测试环境**：三星 Galaxy S8/S9、LG G7、Moto Z3 等，配合 JTAG/UART 调试接口捕获崩溃上下文。

### 发现的漏洞清单

| 漏洞标识 | 影响组件 | 厂商 | 厂商漏洞编号 | CVE 编号 | 状态 |
|----------|----------|------|--------------|----------|------|
| **dxhdcp2** | HDCP 密钥管理 | 三星 | LVE-SMP-190005 | — | 已修复 |
| **sec_store** | 安全存储 | 三星 | SVE-2019-13952 | — | 已修复 |
| **authnr** | 认证服务 | 三星 | SVE-2019-13949 | — | 已修复 |
| **esecomm** | eSE 通信 | 三星 | SVE-2019-13950 | — | 已修复 |
| **kmota** | 密钥管理/OTA | 三星 | — | CVE-2019-10574 | 已修复 |
| **tzpr25** | TrustZone 保护寄存器 | 三星 | — | — | 已确认 |
| **prov** | Provisioning 流程 | 摩托罗拉 | — | — | 修复中 |

> **漏洞类型推测**：命名模式暗示涉及 **HDCP 密钥管理** (`dxhdcp2`)、**安全存储** (`sec_store`)、**认证服务** (`authnr`)、**eSE 通信** (`esecomm`)、**密钥管理/OTA** (`kmota`)、**TrustZone 保护寄存器** (`tzpr25`)、**Provisioning 流程** (`prov`)。均为 **内存破坏** 或 **逻辑越权**，可导致 Secure World 代码执行或信任链绕过。

### 跨设备 Trustlet 移植技术

研究人员实现了从另一设备加载 Trustlets 的技术，只需将 `.mdt` 文件中的**哈希表、签名和证书链**替换为目标设备制造商 Trustlets 的对应数据：

```text
原始 Trustlet (.mdt) 结构：
+------------------+
| ELF Header       |
| Program Headers  |
| .text / .data    |
| Hash Table       | ← SHA-256 of segments
| Signature        | ← RSA-2048/PSS over Hash Table
| Certificate Chain| ← OEM Root CA → Intermediate → Leaf
+------------------+

移植步骤：
1. 解析目标设备同类 Trustlet 的 Hash Table / Signature / Cert Chain
2. 将源 Trustlet 对应三段替换为目标设备提取的数据
3. 重新计算 Hash Table（若段未修改则保持不变）
4. 通过漏洞绕过签名验证加载修改后的 Trustlet
```

这一技术突破了厂商级的信任边界，使得在某一品牌设备上发现的 Trustlet 漏洞可**直接移植复用**至其他品牌设备，极大扩大了攻击面。

## 攻击向量与 APT 不可检测利用场景

由于 QSEE 运行在硬件隔离的 Secure World (EL3/Secure EL1)、**高于操作系统内核和 Hypervisor**，传统的安全监控手段（EDR、AV、系统审计日志）**完全不可见** Secure World 内部活动。攻击者利用上述漏洞可实现：

| 攻击能力 | 技术实现 | 安全影响 |
|----------|----------|----------|
| **在 Normal World 执行 Trustlet** | 劫持 SMC 分发表，将 Trustlet 入口点映射至用户态可执行内存 | 绕过硬件隔离，直接调用加密/签名服务 |
| **加载修补后的 Trustlet 到 QSEE** | 伪造 Trustlet 签名验证逻辑，或替换证书链哈希 | 植入恶意可信应用，持久化驻留 Secure World |
| **绕过高通信任链** | 篡改 `sec_store`/`kmota` 验证 Bootloader/Trustlet 签名的逻辑 | 解锁 Bootloader、刷入非官方固件、降级攻击 |
| **跨厂商 Trustlet 移植** | 替换 `.mdt` 中的哈希表、签名、证书链为目标厂商值 | 复用漏洞 Trustlet 攻击不同品牌设备 |
| **提取全盘加密密钥/生物特征** | 直接调用 `sec_store` 导出密钥派生函数 | 离线破解 FDE、伪造指纹解锁、支付欺诈 |

### APT 持久化与隐匿特性

1. **持久化驻留**：恶意 Trustlet 植入 QSEE 后，即使重刷系统分区、格式化用户数据、甚至更换操作系统，只要 TrustZone 固件未更新，植入体依然存活。
2. **密钥窃取零痕迹**：直接调用硬件加密引擎导出密钥，不留内存残留、不触发系统调用审计。
3. **绕过安全启动验证**：篡改 `kmota`/`sec_store` 验证逻辑，实现 Bootloader 解锁、降级攻击、刷入恶意固件，且不触发防回滚计数器。
4. **跨设备持久化框架**：结合 Trustlet 跨厂商移植技术，构建**平台无关的 APT 持久化武器库**。

> **检测盲区**：目前主流移动端安全方案（Google Play Protect、厂商自带安全中心、第三方 EDR）均缺乏对 Secure World 运行时完整性的验证能力。仅可通过**固件版本对比**、**Trustlet 签名白名单校验**、**硬件调试接口 (JTAG/SWD) 物理检测**发现异常。

## 影响范围评估

| 维度 | 详情 |
|------|------|
| **受影响 SoC** | 骁龙 820/821/835/845/855 等主流旗舰平台 |
| **受影响设备** | Google Pixel 系列、三星 Galaxy S7-S10/Note 系列、小米 6/8/Mix 系列、LG G6-G8/V30-V40、OnePlus 5/6/7 系列、索尼 XZ 系列、HTC U11/U12、Moto Z 系列等 |
| **设备类型** | 智能手机、平板电脑、IoT 模组、车载娱乐系统、VR/AR 头显 |
| **地理分布** | 全球，Android 生态占比 > 40% 的高通芯片设备 |
| **攻击前置条件** | 本地代码执行权限（恶意 App、ADB、浏览器 RCE 等）+ 触发漏洞的 SMC 调用能力 |

## 厂商响应与缓解时间线

| 时间节点 | 事件 | 来源 |
|----------|------|------|
| **2019-07-31** | Zimperium zLabs 向高通报告 CVE-2019-14040/14041 | Zimperium 报告 / 360 快报 |
| **2019-08-04** | Zimperium 向高通提交 PoC | Zimperium 报告 |
| **2019-09 (约一个月后)** | 高通向 Android 供应商发送补丁程序 | 360 快报 |
| **2019-11-14** | CheckPoint 公开披露 QSEE Fuzzing 研究报告 (7 个漏洞) | CheckPoint Blog |
| **2019-11 周内** | 三星发布 11 月安全补丁，修复 6 个 SVE 漏洞 | 三星安全公告 |
| **2019-11 周内** | 高通发布安全公告，向 OEM 推送 QSEE 修复二进制 (含 CVE-2019-10574) | 高通安全公告 |
| **2019-11 周内** | LG 发布修复补丁 | LG 安全公告 |
| **2019-11-21** | 360 数字安全快报披露 Zimperium 与 CheckPoint 双重漏洞信息，提醒用户及时下载补丁 | 360 数字安全 |
| **2019-12** | 摩托罗拉确认 `prov` 漏洞，计划在后续版本修复 | 摩托罗拉安全公告 |
| **2020-02** | 高通发布 2 月安全公告，巩固修复 (文中提及 "February security bulletin") | 高通安全公告 |
| **2020-Q1** | 大多数主流设备通过 OTA 推送含修复的安全补丁级别 | 厂商 OTA 记录 |

> **残留风险**：
> - 低端/老旧设备停止安全更新，**永久暴露**
> - 定制 ROM / Root 社区可能无法同步专有 QSEE 固件
> - Supply-chain 攻击：预装恶意 Trustlet 的设备在出厂前已被植入

## 防御与检测建议

### 设备厂商 (OEM/ODM)

1. **强制安全启动链**：Bootloader → TZ/TrustZone → QSEE → Trustlet 逐级验证签名，启用 **Rollback Protection** (RPMB/防回滚计数器)
2. **Trustlet 权限最小化**：每个 Trustlet 仅持有完成功能所需的最小能力 (Capability-based Security)
3. **QSEE 硬化**：
   - 启用 **PAN/UAO** (Privileged Access Never / User Access Override)
   - 部署 **Control Flow Integrity (CFI)**、栈保护、堆元数据完整性校验
   - SMC 入口参数严格边界检查，拒绝非规范共享内存指针
   - **并发安全**：所有共享内存指针/长度更新必须原子化或加锁，消除竞争条件 (CVE-2019-14041 类)
   - **内存生命周期管理**：引入 RCU (Read-Copy-Update) 或引用计数严格管理共享映射对象，防止 UAF (CVE-2019-14040 类)
4. **固件加密与混淆**：QSEE 镜像加密存储，运行时解密至 Secure RAM，增加逆向成本
5. **建立漏洞应急响应 SLA**：Critical 级漏洞 30 天内向所有在役设备推送补丁

### 安全研究员 / 红队

- **Fuzzing 靶向**：[[fuzzing-fundamentals]] 中的变异策略可迁移至 Trustlet 接口
- **固件提取实战**：参考 [[ft232h-spi-flash-firmware-extraction]]、[[iot-firmware-backdoor-detection-analysis]] 获取 QSEE 镜像
- **动态调试**：JTAG/SWD + [[qemu-qom-internals-analysis]] 模拟 Secure World 执行环境
- **跨厂商漏洞变体挖掘**：利用 [[firmware-component-reuse-risk-analysis]] 中的组件复用线索，定位同源代码库
- **内核 UAF 利用技术**：参考 [[heap-overflow-principles-unlink-exploitation]]、[[linux-kernel-hardening-mechanisms]] 理解内核堆利用与缓解

### 终端用户 / 企业管理员

1. **及时安装系统安全补丁**，关注“安全补丁级别”日期（应不早于 2019-11 或 2020-02）
2. **避免 Root / 解锁 Bootloader**，破坏信任链完整性
3. **启用设备加密与强认证**（PIN/密码优于纯生物识别）
4. **MDM 策略**：禁止安装未签名应用、监控 SafetyNet/Play Integrity 认证状态

## 相关知识页面交叉引用

| 主题 | 页面 | 关联说明 |
|------|------|----------|
| **模糊测试基础与实战** | [[fuzzing-fundamentals]] | CheckPoint 使用的核心漏洞发现技术 |
| **堆溢出与 Unlink 利用** | [[heap-overflow-principles-unlink-exploitation]] | 内核 UAF 利用原语的理论基础 |
| **Linux 内核硬化机制** | [[linux-kernel-hardening-mechanisms]] | PAN/UAO/CFI/KPTI 等缓解措施详解 |
| **IoT 固件安全问题分类** | [[iot-firmware-security-issue-taxonomy]] | QSEE 固件属于 TEE 组件，面临供应链复用风险 |
| **固件组件复用风险** | [[firmware-component-reuse-risk-analysis]] | 同一 QSEE 代码库跨厂商复用导致影响面放大 |
| **Android 加固与脱壳** | [[android-shelling-unshelling-techniques]] | Trustlet 亦属加固对象，逆向技术互通 |
| **移动应用加固厂商格局** | [[mobile-app-protection-vendor-landscape]] | 厂商级 TEE 保护方案对比 |
| **IoT 安全人才培养体系** | [[iot-security-talent-training-program]] | 包含 TrustZone/TEE 逆向实验环境搭建 |
| **硬件调试接口提取固件** | [[ft232h-spi-flash-firmware-extraction]] | 获取 QSEE 镜像的物理手段 |
| **供应链攻击基础** | [[supply-chain-attack-fundamentals]] | 预装恶意 Trustlet 属供应链攻击范畴 |
| **QEMU 虚拟化逃逸** | [[d3ctf-2021-d3dev-qemu-escape-writeup]] | TEE 虚拟化隔离失效的类比研究 |
| **竞争条件漏洞分析** | [[race-condition-vulnerability-analysis]] | CVE-2019-14041 成因的通用理论模型 |

## 结语

CheckPoint 与 Zimperium 对高通 QSEE 的研究揭示了 **移动 SoC 可信执行环境** 在**代码复杂度增长、跨厂商复用、专有固件闭源审计困难、并发与内存管理缺陷**等现实压力下的系统性脆弱性。ARM TrustZone 作为硬件隔离基石，其安全性**高度依赖于 Secure World 软件栈（QSEE/Trustlets）的代码质量与补丁响应速度**。

**核心启示**：

1. **硬件隔离 ≠ 绝对安全**：TrustZone 仅提供边界，内部逻辑漏洞（竞争条件、UAF）可导致“安全世界”沦陷。
2. **专有 TEE 实现需开源审计**：GlobalPlatform TEE 规范未强制实现细节，厂商自研组件成为盲区。
3. **模糊测试必须覆盖 SMC/Trustlet 接口**：传统 OS Fuzzing 遗漏 Secure World 攻击面。
4. **补丁分发链路是最后一道防线**：亿级设备的修复覆盖率直接决定实际危害规模。
5. **跨厂商 Trustlet 移植技术改变威胁模型**：单一设备漏洞可演变为全生态武器化利用。
6. **内核与 TEE 协同攻击**：CVE-2019-14040/14041 演示了 Normal World Kernel 与 Secure World 协同提权的新攻击面。

未来防御方向应聚焦于：**TEE 微内核形式化验证、Trustlet 能力最小化、硬件辅助 CFI/MTE、跨厂商统一漏洞响应 SLA、以及面向 Secure World 的持续化模糊测试基础设施建设**。

---

> **参考来源**：
> - CheckPoint Research Blog: "The Road to Qualcomm TrustZone Apps Fuzzing" (2019-11-14)
> - Zimperium zLabs Blog/Advisory: "Qualcomm QSEE Privilege Escalation Vulnerabilities" (CVE-2019-14040, CVE-2019-14041)
> - The Hacker News / 外媒报道 (引用自 360 数字安全 20191121 快报)
> - ARM TrustZone Architecture Specification
> - GlobalPlatform TEE System Architecture v1.2
> - 厂商安全公告：三星 SVE-2019-13949/50/52、高通 CVE-2019-10574 / CVE-2019-14040 / CVE-2019-14041、LG、Motorola
> - 360数字安全 20191121 每日安全看点 (来源文档: `360数字安全-201909-202001_111.md` 等)

## 来源

- [360数字安全-201909-202001_111](../sources/360数字安全-201909-202001_111.md)
- [360数字安全-201909-202001_120](../sources/360数字安全-201909-202001_120.md)
- [360数字安全-201909-202001_131](../sources/360数字安全-201909-202001_131.md)
- [360数字安全-201909-202001_137](../sources/360数字安全-201909-202001_137.md)
- [360数字安全-202001-202009_210](../sources/360数字安全-202001-202009_210.md)
