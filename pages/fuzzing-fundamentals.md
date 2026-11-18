---
title: Fuzzing 基础知识体系
description: 系统梳理模糊测试核心概念、三大分类（变异/生成/进化）、攻击面分析方法论（以 PDF 解析器为例）及 Crash 检测三种核心策略，形成模糊测试入门知识页。
category: program-analysis
tags:
- Fuzzing
- 模糊测试
- 漏洞挖掘
- Mutation
- Generation
- Evolutionary Fuzzing
- 攻击面分析
- Crash 检测
- PDF 解析器
- AFL
- libFuzzer
date: 2024-01-15
updated: '2026-11-18'
---

## Fuzzing 概述

**Fuzzing（模糊测试）** 是一种自动化软件测试技术，通过向目标程序输入大量随机、畸形或半结构化数据，监测程序异常行为（如崩溃、内存越界、断言失败等）以发现安全漏洞。

一个典型的 Fuzzer 核心流程包含四大组件：

1. **测试用例生成** —— 产生变异或基于规则构造的输入数据
2. **用例记录与复现信息保存** —— 记录输入种子、执行路径、环境状态等
3. **目标程序接口适配** —— 将测试用例通过标准输入、文件、网络协议等方式传递给被测程序
4. **Crash 检测与分类** —— 识别程序异常终止、超时、内存错误等故障信号

> Fuzzing 的本质是**自动化的输入空间探索**，配合代码覆盖率反馈引导，最大化触达未测代码路径。

---

## Fuzzing 三大分类

按测试用例生成策略与反馈机制，Fuzzing 可划分为三大类：

### Mutation-based Fuzzing（基于变异的模糊测试）

- **核心思想**：从一组有效种子输入出发，通过位翻转、字节插入/删除、块拼接、算术变异、字典替换等策略生成畸形样本。
- **特点**：
  - 无需深度理解目标格式/协议，上手快
  - 依赖种子质量，易陷入局部最优（覆盖率瓶颈）
  - 典型工具：**AFL/AFL++**、libFuzzer、honggfuzz
- **适用场景**：二进制程序无源码、文件格式复杂、协议逆向成本高

> [[fuzzing-gimp-aflpp-0day-discovery]] 实战记录了使用 AFL++ 对 GIMP 进行插桩编译、持久化模式配置并挖掘 CVE-2016-4994 的完整流程。

### Generation-based Fuzzing（基于生成的模糊测试）

- **核心思想**：基于目标文件格式规范（如 RFC、ISO 标准）或协议定义，构建语法/结构模型，按规则合成符合语法但语义异常的测试用例。
- **特点**：
  - 能生成高语义有效性样本，深度触达解析逻辑
  - 需编写详细 Grammar/Schema，前期投入大
  - 典型工具：Peach Fuzzer、Sulley、Nautilus（结合语法生成与覆盖率反馈）
- **适用场景**：协议实现测试（HTTP、TLS、SMB）、结构化文件格式（PDF、XML、Office）

### Evolutionary Fuzzing（进化型/反馈驱动模糊测试）

- **核心思想**：引入**代码覆盖率反馈**作为适应度函数，通过遗传算法（选择、交叉、变异）迭代优化种子队列，自动探索高覆盖率路径。
- **关键技术**：
  - **插桩编译**（Compile-time Instrumentation）：LLVM SanitizerCoverage、GCC `-fsanitize-coverage`
  - **二进制插桩**（Binary Instrumentation）：QEMU 模式、DynamoRIO、Intel PT
  - **种子调度算法**：AFL 的 `havoc`/`splice`、AFL++ 的 `power schedules`、MOpt-AFL 的粒子群优化
- **代表工具**：AFL/AFL++、libFuzzer、honggfuzz、WinAFL
- **演进方向**：
  - **Directed Greybox Fuzzing (DGF)**：如 AFLGo、Beacon，指向特定目标函数/漏洞模式
  - **Stateful Protocol Fuzzing**：如 AFLNet、StateAFL，建模有状态协议
  - **Hybrid Fuzzing**：结合符号执行（如 QSYM、Driller）解决路径约束难题

> [[fuzzing-course-sakura-training]] 推荐了 sakura 师傅的 Fuzzing 课程体系，涵盖基础入门、浏览器 Fuzzing（含 CodeQL 静态分析结合）及内核 Fuzzing 专题。

---

## 攻击面分析方法论：以 PDF 解析器为例

针对复杂解析器（PDF、Office、浏览器引擎等），系统性的攻击面枚举可从以下四个维度切入：

### 标准文档与规范分析

- 深度阅读 **ISO 32000 (PDF 1.7/2.0)**、PDF Reference、相关扩展规范（如 JavaScript API、XFA、嵌入文件流）
- 关注高复杂度结构：对象流、交叉引用表、增量更新、加密处理器、签名验证、3D 注释、RichMedia
- 梳理**解析器必须处理的状态机分支**，识别边界条件与未定义行为

### 目标程序安装包与组件枚举

通过逆向安装包、动态加载监控、字符串搜索，识别解析器依赖的第三方库与内置引擎：

| 组件类型 | 典型示例 | 攻击面特征 |
|----------|----------|------------|
| 色彩管理引擎 | Adobe Color Engine (ACE)、Little CMS | ICC Profile 解析、色彩空间转换溢出 |
| XSLT/XML 处理 | libxslt、MSXML | XPath 表达式求值、实体展开、模板递归 |
| JavaScript 引擎 | SpiderMonkey、V8、JavaScriptCore | JIT 优化逻辑、GC 机制、类型混淆 |
| 字体渲染 | FreeType、Adobe CoolType | Glyph 解析、Hinting 指令、CFF/Type1 解析 |
| 图像解码 | libjpeg、libpng、OpenJPEG (JP2) | 压缩流解码、元数据处理、渐进式渲染 |
| 多媒体/3D | Flash、U3D、PRC | 脚本交互、网格数据解析、动画状态机 |

> **实战技巧**：在 GitHub 搜索 `pdf test suite`、`pdf corpus`、`pdf samples` 可获取大量现成测试语料库（如 `pdfcorpus`、`cario-test-suite`、`mozilla/pdf.js` 测试集）。

### 开源同类组件代码审计与 Fuzzing 迁移

- 寻找功能对等的开源实现：`poppler`、`pdfium`、`mupdf`、`pdf.js`、`qpdf`
- 对开源组件执行 **代码审计** 或运行 **AFL/libFuzzer** 挖掘漏洞
- 将生成的高覆盖率 Crash 样本**迁移测试**至闭源目标程序（Adobe Reader、Foxit、Chrome PDFium 等）
- 迁移流程：
  ```
  开源组件 Fuzzing → Crash 样本收集 → 最小化/去重 → 闭源目标验证 → 漏洞确认
  ```

### 历史漏洞情报与补丁对比

- 监控安全公告源：**Adobe APSB**、**ZDI**、**Project Zero**、**Microsoft MSRC**、**CVE/NVD**
- 关注近 2-3 年高危漏洞聚类模块（如 `CoolType`、`JavaScript API`、`XFA`）
- 补丁对比：获取补丁前后二进制，通过 **BinDiff**/**Diaphora** 定位修复点，推导触发条件与变种挖掘方向

---

## Crash 检测三大核心策略

Crash 检测直接决定 Fuzzing 效率与漏洞发现率，需在**检测精度**与**执行吞吐**间权衡：

### 调试器附着检测 —— 最高精度，最低吞吐

- **原理**：以调试器身份启动或附着目标进程，捕获 `EXCEPTION_DEBUG_EVENT`、`CREATE_PROCESS_DEBUG_EVENT` 等调试事件
- **优势**：
  - 自动获取完整调用栈、寄存器上下文、内存布局
  - 支持即时断点分析、条件断点、内存监视
- **劣势**：
  - 进程启动/附着开销大，单次执行延迟毫秒级
  - 多进程/子进程场景需递归调试（`DebugActiveProcess` + `DEBUG_PROCESS` 标志）
- **典型实现**：
  - Windows: `cdb`/`windbg` + `!exploitable`、WinAppDbg、PyDbg
  - Linux: `gdb` + Python API、rr 记录回放
- **适用阶段**：Crash 复现、Root Cause 分析、漏洞评级

### 进程存活监测 —— 高吞吐，中等精度

- **原理**：父进程通过 `waitpid`/`WaitForSingleObject` 监控子进程退出码、信号（`SIGSEGV`、`SIGABRT`、`SIGFPE`、`SIGBUS`）
- **优势**：零侵入、无额外开销、支持超高并发
- **劣势**：
  - 无法区分 Crash 类型（空指针解引用 vs 栈溢出 vs 堆溢出）
  - 无法捕获**未导致进程终止**的内存错误（Heap OOB Read、Use-After-Free 但未触发释放）
- **增强手段**：
  - 配合 **ASAN/MSAN/TSAN/UBSAN** 编译插桩，将内存错误转为进程中止
  - 启用 **Core Dump** 自动保存现场供事后分析
- **典型实现**：AFL/AFL++ 默认模式、honggfuzz、libFuzzer

### 超时检测 —— 发现逻辑死循环/阻塞

- **原理**：设定执行时间上限（如 AFL 默认 1000ms），超时即判定为异常并强制终止进程
- **捕获场景**：
  - 正则回溯灾难、解析器无限递归、死锁/活锁
  - 故意构造的资源耗尽（巨大分配、深度嵌套对象）
- **局限**：
  - 误报率高（大文件合法解析可能超时）
  - 需二次验证区分真漏洞与性能问题
- **工程实践**：
  - AFL 通过 `hang` 计数器记录超时样本，配合 `afl-cmin` 去重后人工复核
  - 结合 **代码覆盖率增量** 判断：超时且覆盖新边缘 → 高优先级分析

---

## 工具生态与实战参考

| 类别 | 工具/框架 | 核心特性 | 适用场景 |
|------|-----------|----------|----------|
| **覆盖率引导 (CGF)** | AFL/AFL++、libFuzzer、honggfuzz、WinAFL | 编译期插桩、QEMU 模式、持久化模式 | 通用二进制/源码 Fuzzing |
| **结构感知/语法生成** | Nautilus、Grammarinator、Protobuf Mutator | Grammar-based、Protobuf 定义驱动 | 协议、复杂文件格式 |
| **混合/符号执行辅助** | QSYM、Driller、SymCC、Fuzzolic | 约束求解突破路径条件 | 深层逻辑、魔数校验 |
| **状态化协议** | AFLNet、StateAFL、BooFuzz、Peach | 状态机建模、消息序列生成 | TLS、SMB、HTTP/2、DTLS |
| **内核/驱动** | syzkaller、TriforceAFL、kAFL、Moonshine | 系统调用描述、VM 快照恢复 | Linux/Windows/macOS 内核 |
| **浏览器引擎** | Fuzzilli、Dharma、CodeQL + Fuzzing | JS/Was引擎专用、AST 变异 | V8、SpiderMonkey、JavaScriptCore |
| **分布式/云原生** | ClusterFuzz、OSS-Fuzz、FuzzBench | 任务调度、语料共享、基准测试 | 大规模持续 Fuzzing |

---

## 学习路径建议

1. **入门**：阅读《Fuzzing: Brute Force Vulnerability Discovery》、AFL/AFL++ 官方文档、libFuzzer 教程
2. **实操**：搭建 [[fuzzing-gimp-aflpp-0day-discovery]] 同款环境，复现 CVE-2016-4994
3. **进阶**：学习 LLVM SanitizerCoverage/PCGuard 插桩原理、AFL++ 种子调度算法、QSYM 混合执行流程
4. **专精**：选择方向深耕——内核、浏览器、协议、固件、AI 模型
5. **工程化**：部署 OSS-Fuzz/ClusterFuzz 持续集成流水线，建立 Crash 去重、Root Cause 自动化、补丁验证闭环

---

## 相关页面

- [[fuzzing-course-sakura-training]] —— Fuzzing 系统化课程推荐（基础/浏览器/内核）
- [[fuzzing-gimp-aflpp-0day-discovery]] —— AFL++ 实战 GIMP 挖掘 CVE-2016-4994 全流程复现
- [[heap-overflow-principles-unlink-exploitation]] —— 堆溢出原理与 Unlink 利用，理解 Fuzzing 发现的堆漏洞成因
- [[v8-turbofan-changeint32toint64-1day-analysis]] —— V8 JIT 编译器漏洞分析，浏览器 Fuzzing 典型成果
- [[d3ctf-2021-d3dev-qemu-escape-writeup]] —— QEMU 虚拟设备漏洞挖掘，结合模拟器 Fuzzing 思路
- [[binary-ninja-ollvm-deobfuscation]] —— 逆向混淆代码辅助 Fuzzing 种子构造与漏洞分析
- [[memory-scanning-tools-evasion-techniques]] —— 内存扫描对抗视角理解 Crash 样本在红队场景下的利用转化

---

## 参考资料

1. Black Hat Asia 2017: *Dig Into The Attack Surface Of PDF And Gain 100 CVEs In 1 Year* — <https://www.blackhat.com/docs/asia-17/materials/asia-17-Liu-Dig-Into-The-Attack-Surface-Of-PDF-And-Gain-100-CVEs-In-1-Year.pdf>
2. F-Secure: *15 Minute Guide to Fuzzing* — <https://www.f-secure.com/en/consulting/our-thinking/15-minute-guide-to-fuzzing>
3. Wikipedia: *Attack Surface* — <https://en.wikipedia.org/wiki/Attack_surface>
4. Böhme et al.: *Directed Greybox Fuzzing* (TSE 2019) — <https://mboehme.github.io/paper/TSE19.pdf>
5. h0mbre: *Fuzzing Like A Caveman* — <https://h0mbre.github.io/Fuzzing-Like-A-Caveman>
6. AFL++ 官方文档 — <https://aflplus.plus/docs/>
7. libFuzzer 官方教程 — <https://llvm.org/docs/LibFuzzer.html>
8. OSS-Fuzz 项目 — <https://github.com/google/oss-fuzz>
9. ClusterFuzz 架构设计 — <https://github.com/google/clusterfuzz>
10. *Fuzzing: Brute Force Vulnerability Discovery* — Sutton, Greene, Amini (2007)

## 来源

- [3072-201906-202301_20](../sources/3072-201906-202301_20.md)
