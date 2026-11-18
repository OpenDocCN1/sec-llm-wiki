---
title: 'Fuzzing GIMP with AFL++: Instrumentation, Persistent Mode & CVE-2016-4994
  Discovery'
description: 完整记录使用 AFL++ 对 GIMP 进行插桩编译、持久化模式配置、崩溃分析并挖掘 CVE-2016-4994 等 0day 漏洞的实战过程，涵盖
  afl-clang-fast 插桩、ASAN 开启、插件清理、持久化模式 exit 函数配置、多实例并行 fuzzing 及崩溃样本分类。
category: program-analysis
tags:
- AFL++
- GIMP
- Fuzzing
- CVE-2016-4994
- Persistent Mode
- ASAN
- 0day
- Vulnerability Discovery
- Instrumentation
- Crash Analysis
date: '2024-01-15'
updated: '2026-11-18'
---

## 概述

本页面记录了使用 **AFL++** 对 **GIMP (GNU Image Manipulation Program)** 进行模糊测试的完整实战流程，从环境搭建、插桩编译、持久化模式配置到崩溃样本分析，最终发现 **CVE-2016-4994** 及其相邻编号的多个 0day 漏洞。文章源自微信公众号归档，作者在完成 fuzzing 101 实验室练习过程中意外挖掘到该漏洞。

## 插桩编译 GIMP

### 编译器选型与 ASAN 开启

使用 AFL++ 提供的插桩编译器 **`afl-clang-fast`** 与 **`afl-clang-fast++`** 对 GIMP 源码进行编译，并同时启用 **AddressSanitizer (ASAN)** 以增强内存错误检测能力。

```bash
# 示例环境变量设置
export CC=afl-clang-fast
export CXX=afl-clang-fast++
export AFL_USE_ASAN=1
```

### 清理干扰插件

编译完成后，**必须删除 GIMP 自带的部分插件**，否则这些插件在运行时会报错，导致目标程序异常退出，干扰 fuzzing 进程。

> 典型现象：插件加载失败、控制台报错、进程非预期终止。

![插件清理示意](../Images/874d06bec401487dff6a1a410e4904f2.png)

## 持久化模式配置

### 为何需要 Persistent Mode

默认的 `fork()` 模式每次执行都需重新初始化进程，开销大。**持久化模式** 让目标程序在单次进程生命周期内循环处理多个测试用例，显著提升吞吐量。

### 关键点：必须添加 `exit` 函数

在实现持久化循环时，**必须显式调用 `exit()` 或 `_exit()` 结束每一轮迭代**，否则在 **console 模式** 下会导致 fuzzer 卡住，所有测试用例均判定为 **超时 (Timeout)**。

```c
// 伪代码示例
while (__AFL_LOOP(1000)) {
    // 处理输入
    process_input(__AFL_FUZZ_TESTCASE_BUF, __AFL_FUZZ_TESTCASE_LEN);
    // 必须显式退出本轮循环
    exit(0);
}
```

![持久化模式配置前后对比](../Images/28471747a5f201f746c3719d5de5ecdf.png)
![控制台卡死现象](../Images/ef993c737a1bea37fd6836a5676a0b86.png)

## Fuzzing 执行与崩溃分析

### 多实例并行策略

为最大化 CPU 利用率，启动多个 AFL++ 实例（`-M` 主节点 / `-S` 从节点），单机一晚即可产出崩溃样本。

```bash
# 主节点
afl-fuzz -i seeds -o findings -M main -- ./gimp @@

# 从节点 (可开多个)
afl-fuzz -i seeds -o findings -S secondary1 -- ./gimp @@
```

### 崩溃样本收集与去重

AFL++ 将唯一崩溃样本存放于 `findings/default/crashes/` 目录，配合 `afl-cmin` 进行去重，再结合 ASAN 报告、GDB 回溯、栈帧分析定位漏洞根因。

### 发现的漏洞

| 发现顺序 | CVE 编号 | 备注 |
|----------|----------|------|
| 1 | **CVE-2016-4994** | 核心漏洞，经官方确认 |
| 2 | CVE-2016-XXXX | 疑似同一代码区域相邻漏洞 |
| 3 | CVE-2016-XXXX | 同上 |

![崩溃样本概览](../Images/b34f89f2084914bdfb7ce888a440bc5b.png)
![ASAN 报告示例](../Images/ebd0d78725482647c20f725e94177a94.png)
![CVE-2016-4994 确认](../Images/7f9e9308fbd004e0a4764b36f6ceb3e7.png)
![相邻 CVE 1](../Images/a050a29e8c0c089aec0ccbec17d0c370.png)
![相邻 CVE 2](../Images/5693be7dc53677e14008e04c0a45cceb.png)

## 关键经验总结

| 环节 | 关键动作 | 避坑指南 |
|------|----------|----------|
| **编译** | `CC=afl-clang-fast CXX=afl-clang-fast++ AFL_USE_ASAN=1` | 编译后务必清理有问题的插件目录 |
| **持久化** | 实现 `__AFL_LOOP` 循环 + **显式 `exit(0)`** | 缺少 `exit` 会导致 console 模式全量超时 |
| **并行** | 多核启动 `-M`/`-S` 实例 | 种子语料库需预先精简、去重 |
| **分析** | `afl-cmin` 去重 → ASAN + GDB 定位 | 关注同一代码区域的连续 CVE 编号 |

## 后续工作：自研 Rust Fuzzer

作者计划以此为基础，**使用 Rust 从零编写一套 Fuzzer**，目标对象为 **`win32calc.exe` (Windows 计算器)**，探索跨平台、无源码场景下的模糊测试能力。

> 相关技术栈：Rust、Windows Internals、Intel PT / DynamoRIO / Frida 插桩、结构化异常处理 (SEH)、MiniDump 写入与分析。

## 交叉引用与延伸阅读

- [[heap-overflow-principles-unlink-exploitation]] — 堆溢出原理与 Unlink 利用，辅助理解 GIMP 此类图像处理库常见的堆漏洞成因。
- [[v8-turbofan-changeint32toint64-1day-analysis]] — JIT 编译器漏洞分析方法论，可迁移至 GIMP 脚本引擎（Script-Fu / Python-Fu）的模糊测试。
- [[memory-scanning-tools-evasion-techniques]] — 内存扫描对抗视角，理解 ASAN 与 AFL++ 运行时如何协同检测内存破坏。
- [[cve-id-application-guide]] — CVE 编号申请全流程，适用于将挖掘出的 0day 规范化披露。
- [[0w1club-training-shellshock-cgi-exploitation]] — 同属 0w1Club 归档实战系列，展示从漏洞复现到完整攻击链构造的方法论。

## 附录：常用命令速查

```bash
# 1. 插桩编译 + ASAN
CC=afl-clang-fast CXX=afl-clang-fast++ AFL_USE_ASAN=1 ./configure --disable-shared && make -j$(nproc)

# 2. 种子语料库最小化
afl-cmin -i seeds_raw -o seeds_min -- ./gimp @@

# 3. 启动主从节点
afl-fuzz -i seeds_min -o sync_dir -M main -- ./gimp @@
afl-fuzz -i seeds_min -o sync_dir -S worker1 -- ./gimp @@

# 4. 崩溃去重与初步分析
afl-cmin -i sync_dir/default/crashes -o crashes_unique -- ./gimp @@
for f in crashes_unique/*; do ./gimp "$f" 2>&1 | head -30; done

# 5. ASAN 符号化还原栈帧
export ASAN_SYMBOLIZER_PATH=/usr/bin/llvm-symbolizer
./gimp crash_sample 2>&1
```

---

> **注**：本页面基于微信公众号归档文章整理，原文链接已失效。图片路径保持原样，实际部署时需替换为本地资源或 CDN 地址。CVE-2016-4994 详细技术细节可参考 MITRE/NVD 官方记录或 GIMP 官方安全公告。

## 来源

- [3072-201906-202301_02](../sources/3072-201906-202301_02.md)
