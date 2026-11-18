---
title: Fuzzing 课程推荐：Sakura 师傅 Fuzzing 实战训练营
description: 推荐 sakura 师傅的 Fuzzing 课程体系，涵盖 Fuzzing 基础入门、浏览器 Fuzzing（含 CodeQL 静态分析结合）及计划中的内核
  Fuzzing 专题，适合漏洞挖掘、二进制安全研究人员系统提升模糊测试实战能力。
category: program-analysis
tags:
- Fuzzing
- 模糊测试
- 浏览器安全
- CodeQL
- 内核安全
- 漏洞挖掘
- Sakura
- 微师
- 培训课程
date: '2024-01-15'
updated: '2026-11-18'
---

## 课程概览

Sakura 师傅推出的 **Fuzzing 实战训练营** 采用专题模块化设计，当前已发布两大核心专题，第三专题规划中：

| 专题 | 核心内容 | 适用阶段 |
|------|----------|----------|
| **Fuzzing 基础** | 模糊测试核心原理、工具链搭建、种子选择与变异策略、覆盖率引导、崩溃分类与去重、持久化模式等工程化落地 | 入门夯实 |
| **浏览器 Fuzzing** | JavaScript 引擎（V8/SpiderMonkey/JavaScriptCore）内部机制、JIT 编译器漏洞挖掘、DOM/渲染管线 Fuzzing、**CodeQL 变体挖掘与漏洞模式建模** | 进阶实战 |
| **内核 Fuzzing**（规划中） | Linux/Windows 内核攻击面枚举、Syzkaller/KAFL/Trinity 等框架深度定制、驱动/系统调用/文件系统/网络协议栈定向 Fuzzing、内核崩溃分析与利用链构造 | 高阶研究 |

> **定价策略**：单专题 **500 元**；**5–10 人团购** 享 **八折优惠**（优惠券限量 50 张，先到先得）。

## 学习路径建议

```mermaid
flowchart LR
    A[Fuzzing 基础] --> B[浏览器 Fuzzing + CodeQL]
    B --> C[内核 Fuzzing]
    A --> D[通用组件 Fuzzing<br/>ImageMagick / FFmpeg / OpenSSL]
    C --> E[虚拟机逃逸 / 虚拟化 Fuzzing]
    D --> E
```

- **零基础入门**：从「Fuzzing 基础」专题建立完整方法论，掌握 AFL++/LibFuzzer/Honggfuzz 三大主流框架对比与选型。
- **浏览器方向深耕**：结合 [[v8-issue-944062-gc-arbitrary-write]]、[[v8-turbofan-changeint32toint64-1day-analysis]]、[[google-ctf-2021-full-chain-v8-exploitation]] 等 V8 漏洞分析案例，理解 JIT 优化阶段的类型混淆、边界检查消除等根因模式；配合 CodeQL 编写变体查询，实现「漏洞挖掘 → 模式提取 → 规模化变体发现」闭环。
- **内核方向前瞻**：参考 [[cve-2022-0847-dirty-pipe-linux-kernel-privilege-escalation]]、[[linux-kernel-hardening-mechanisms]]、[[windows-kernel-callback-injection-defense]] 等内核漏洞与缓解机制页面，提前熟悉内核攻击面与现代缓解技术（KASLR/SMEP/SMAP/KPTI/CET 等），为内核 Fuzzing 专题做知识储备。

## 核心知识点交叉引用

### Fuzzing 基础与工程化
- [[fuzzing-gimp-aflpp-0day-discovery]] — AFL++ 持久化模式、ASAN 插桩、多实例并行、崩溃样本分类全流程实战
- [[heap-off-by-one-null-exploitation]]、[[heap-overflow-principles-unlink-exploitation]] — 堆漏洞利用原理，辅助理解 Fuzzing 发现的堆崩溃根因
- [[rop-linux-x86-beginner-tutorial]] — ROP 链构造，配合 Fuzzing 发现的控制流劫持漏洞完成利用验证

### 浏览器 / JavaScript 引擎 Fuzzing
- [[v8-issue-944062-gc-arbitrary-write]] — V8 GC Marking Bitmap 任意写利用链
- [[v8-turbofan-changeint32toint64-1day-analysis]] — TurboFan ChangeInt32ToInt64 类型混淆 1-day 分析
- [[google-ctf-2021-full-chain-v8-exploitation]] — V8 TypedArray OOB + MojoJS 沙箱逃逸全链路
- [[d3ctf-2021-d3dev-qemu-escape-writeup]] — QEMU PCI 设备 MMIO OOB 读写逃逸，对比浏览器沙箱逃逸思路

### 内核 Fuzzing 前置知识
- [[cve-2022-0847-dirty-pipe-linux-kernel-privilege-escalation]] — Linux splice/pipe 缓冲区匿名化导致任意只读文件覆盖
- [[linux-kernel-hardening-mechanisms]] — 内核编译期硬化、内存保护、CFI、侧信道缓解全景
- [[windows-kernel-callback-injection-defense]] — ObRegisterCallbacks 阻断进程注入的内核回调防御
- [[aceldr-technical-analysis]] — PE 不落地执行技术（RDI/Process Hollowing/Doppelganging），理解内核态 Shellcode 加载器设计

### 代码审计与静态分析结合（CodeQL）
- [[code-audit-art-series-intro]]、[[code-audit-global-protection-blindspots]]、[[code-audit-second-order-sqli]] — 白盒审计方法论，互补 Fuzzing 的黑盒局限
- [[fastjson-deserialization-gadgets-shiro-anteros]]、[[thinkphp5-deserialization-chain-analysis]] — 反序列化 Gadget 链挖掘，可迁移至 CodeQL 查询建模
- [[oasys-system-code-audit]] — MyBatis/Fastjson/文件上传/越权等典型漏洞审计实战，提供 CodeQL 规则编写素材

## 报名与获取方式

1. **平台**：微师（WeShi）
2. **团购联系人**：Sakura 师傅（微信/微师私信），领取八折优惠券（限量 50 张）
3. **适合人群**：
   - 想系统入门模糊测试的安全研究员
   - 从事浏览器/内核/虚拟化方向漏洞挖掘的红队/白帽子
   - 希望将 CodeQL 静态分析与动态 Fuzzing 结合提升挖洞效率的工程师

## 更新日志

| 日期 | 版本 | 说明 |
|------|------|------|
| 2024-01-15 | v1.0 | 初版发布，整理课程专题、定价、学习路径及交叉引用 |

---

> **提示**：内核 Fuzzing 专题尚在规划中，建议先完成前两专题学习，同步关注上文「内核 Fuzzing 前置知识」交叉引用页面夯实底层功力，做好知识储备等待新专题上线。

## 来源

- [3072-201906-202301_03](../sources/3072-201906-202301_03.md)
