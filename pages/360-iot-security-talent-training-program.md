---
title: 360 IoT安全人才培养计划 · 第三课：固件提取与软件漏洞挖掘
description: 系统沉淀360 IoT安全人才培养计划第三课课程体系，聚焦MIPS架构逆向工程、QEMU用户态/系统态调试、命令注入与栈溢出漏洞实战利用链构造，涵盖IDA/radare2/angr工具链、漏洞成因分析、保护机制绕过及Exploit开发全流程。
category: program-analysis
tags:
- '360'
- IoT安全
- 人才培养
- 固件安全
- 逆向工程
- MIPS
- QEMU
- 命令注入
- 栈溢出
- 漏洞挖掘
- 微信归档
date: '2018-11-15'
updated: '2026-11-19'
---

## 课程概览

**360 IoT安全人才培养计划**第三课由讲师 **Chu** 主讲，主题为 **「固件提取与软件漏洞挖掘」**。本课在前两课固件获取、硬件调试基础上，进一步深入软件层面：以 **MIPS 架构** 为切入点，系统讲解逆向工程核心工具链、典型漏洞成因与挖掘方法论，并结合 **QEMU 动态调试** 完成命令注入与栈溢出两大漏洞的完整利用链复现。

> 关联课程体系：[[0w1club-iot-security-talent-training-program]]（第五课预告与第四课作业展示） | [[iot-security-talent-training-program]]（第1-9课完整体系，含Chimay-Red实验环境搭建）

---

## 核心知识模块

### 逆向工程基础与工具链

#### 核心定位
> 「逆向工程在漏洞挖掘里面最重的一项工作，大部分时间都是花在这个环节。要想做好逆向工程，就要先学好正向——也就是开发和编程。」

#### 常用工具矩阵

| 工具 | 定位 | 核心优势 |
|------|------|----------|
| **IDA Pro** | 业界标杆反汇编/反编译器 | 图形化交互、FLIRT签名、IDAPython脚本生态、多架构支持 |
| **radare2** | 开源逆向框架 | 免费开源、命令行/脚本模式、支持海量架构、可嵌入CI/CD |
| **angr** | 符号执行/自动化分析平台 | 二进制符号执行、自动化漏洞发现、CTF/批量分析首选 |

#### 目标架构：MIPS
本课以 **MIPS** 为例（其他常见：x86、ARM、PowerPC），重点解析：
- **定长指令集**（32位）
- **大量通用寄存器**（$zero, $at, $v0-$v1, $a0-$a3, $t0-$t9, $s0-$s7, $k0-$k1, $gp, $sp, $fp, $ra）
- **分支延迟槽**：流水线设计导致跳转指令后一条指令**必然执行**，影响控制流分析

> 交叉参考：[[chimay-red-vulnerability-analysis]]（MIPS/x86双架构固件漏洞实战，含IDA/radare2/gdb/gef/pwndbg工具链）

---

### MIPS 汇编实战解析

#### Hello World 编译产物
展示典型栈帧建立、寄存器保存、系统调用（`syscall`/`sys_write`）流程。

#### 函数调用约定
- **参数传递**：$a0-$a3（前4个），超出压栈
- **返回值**：$v0-$v1
- **被调用者保存**：$s0-$s7，$gp，$sp，$fp，$ra
- **延迟槽指令**：常置 `nop` 或提前加载的有效指令

#### 内部/外部函数调用对比
- **外部调用**：通过 PLT/GOT 间接跳转，涉及动态链接重定位
- **内部调用**：`jal` 直接跳转，返回地址存入 `$ra`

---

### 漏洞成因体系与挖掘方法论

#### 漏洞根因分类
| 类别 | 典型场景 |
|------|----------|
| 配置错误 | 默认口令、开放调试端口、不安全默认配置 |
| 逻辑错误 | 认证绕过、越权访问、业务流程缺陷 |
| 设计错误 | 协议缺陷、加密算法选型不当 |
| **输入验证缺失** | **命令注入、SQL注入、路径遍历** |
| **内存破坏** | **栈溢出、堆溢出、UAF、格式化字符串** |

#### 挖掘视角
- **黑盒**：Fuzzing、协议模糊测试、Web扫描器
- **白盒**：代码审计、静态分析（SAST）、符号执行（angr）
- **灰盒**：动态污点追踪、插桩辅助Fuzzing（AFL++/QEMU模式）

> 核心思想：「理解漏洞挖掘漏洞，要理解的是程序员的开发逻辑，逆向过程本质是还原这套逻辑。」

---

### 实战漏洞一：命令注入

#### 漏洞原理
应用将用户可控输入**未过滤/未转义**直接拼接至系统命令字符串，经 `system()`/`popen()`/`execve()` 执行。攻击者注入 shell 元字符（`;`, `&`, `|`, `` ` ``, `$()` 等）实现任意命令执行。

#### 案例：某路由器 Web 管理接口
```c
// 伪代码还原
char cmd[256];
snprintf(cmd, sizeof(cmd), "ping -c 4 %s", user_input); // 无过滤
system(cmd);
```
- **利用载荷**：`127.0.0.1; telnetd -l /bin/sh -p 2323 &`
- **影响**：获取路由器 root shell，完全控制设备

#### 防护与绕过
| 防护措施 | 绕过思路 |
|----------|----------|
| 关键字过滤 | 大小写混淆、编码绕过、命令替换（`{cat,flag}`） |
| 字符长度限制 | 短命令链、下载远程脚本执行 |
| 禁用高危函数 | 寻找替代执行函数、利用环境变量注入（LD_PRELOAD） |

---

### 实战漏洞二：栈缓冲区溢出

#### 漏洞成因
```c
void vulnerable(char *input) {
    char buf[64];
    strcpy(buf, input); // 无长度检查
}
```
- 经典危险函数：`strcpy`/`strcat`/`sprintf`/`gets`/`scanf("%s")`
- MIPS 下栈帧布局：局部变量 → `$fp` → `$ra`（返回地址）

#### 利用前置：偏移定位
1. 生成唯一模式字符串（`cyclic`/`pattern_create`）
2. 触发崩溃，读取 `$pc`/`$ra` 值
3. 计算偏移：`offset = pattern_offset($pc_value)`

#### 保护机制检测
| 机制 | 检测方法 | 绕过策略 |
|------|----------|----------|
| **NX/DEP** | `readelf -l` 查看 `GNU_STACK` 标志 | ROP/JOP、ret2libc、mprotect() 修改内存属性 |
| **ASLR** | 多次运行观察基址变化 | 信息泄露、部分覆盖、暴力破解（32位可行） |
| **Stack Canary** | 栈帧中检测 `gs` cookie | 格式化字符串泄露、栈读越界 |
| **PIE/RELRO** | `checksec` / `readelf -d` | GOT覆盖（Partial RELRO）、ret2dlresolve |

> 工具链：`checksec`、`pwntools.ELF`、`ROPgadget`、`ROPper`、`one_gadget`

---

### QEMU 动态调试实战

#### 两大运行模式

| 模式 | 适用场景 | 关键点 |
|------|----------|--------|
| **用户模式** (`qemu-mips`) | 单个ELF二进制、依赖库完整 | 需处理动态链接：`LD_LIBRARY_PATH` 指向目标根文件系统 `/lib`；静态链接二进制可直接运行 |
| **系统模式** (`qemu-system-mips`) | 完整固件镜像、内核模块、多进程交互 | 需内核镜像 + rootfs（ext2/squashfs），`-nographic -append "console=ttyS0"` |

#### 调试接入流程
```bash
# 用户模式 + GDB Server
qemu-mips -g 1234 ./target_binary
# 另一终端
gdb-multiarch ./target_binary
(gdb) target remote localhost:1234
(gdb) b *vulnerable_function
(gdb) c
```

#### 关键调试技巧
- **动态链接库符号加载**：`set solib-search-path /path/to/rootfs/lib`
- **断点设置**：地址断点、条件断点、监视点（`watch *$sp`）
- **内存布局查看**：`info proc mappings`、`vmmap`（pwndbg/gef）

---

### 完整利用链构造方法论

#### 栈溢出 Exploit 开发步骤
1. **确认漏洞**：长字符串触发崩溃，观察 `$ra` 被覆盖
2. **计算偏移**：`cyclic` 定位精确字节数
3. **检测保护**：`checksec` 获取 NX/ASLR/Canary/PIE/RELRO 状态
4. **信息泄露**（如需绕过ASLR）：格式化字符串、栈读越界、GOT泄露
5. **构造 ROP 链**：
   - 搜索 gadgets：`ROPgadget --binary target --ropchain`
   - 典型链：`mprotect(stack, RWX) → read(0, stack, size) → jmp stack`
   - 或 `ret2libc`：`system("/bin/sh")` + `exit()`
6. **Payload 编码**：避免坏字符（`\x00` `\x0a` `\x0d` `/` 等），必要时编码器处理
7. **远程验证**：`pwntools` 远程交互，获取 shell

#### 命令注入 Exploit 要点
- 确定注入点参数、过滤规则、命令执行上下文
- 构造最小化可靠载荷（反弹 shell、下载器、启动 telnetd/sshd）
- 处理输出回显/无回显场景（盲注技巧：时间延迟、DNS外带、文件写入）

---

## 实验环境与工具清单

| 类别 | 工具/资源 | 用途 |
|------|-----------|------|
| **静态分析** | IDA Pro / radare2 / angr | 反汇编、控制流图、符号执行 |
| **动态调试** | QEMU (user/system) + gdb-multiarch | 固件二进制动态运行、断点调试 |
| **漏洞利用开发** | pwntools / ROPgadget / one_gadget / checksec | 偏移计算、ROP链生成、保护检测、远程交互 |
| **辅助工具** | cyclic / pattern_create / pattern_offset / pwndbg / gef | 偏移定位、内存布局可视化 |
| **目标固件** | 路由器/摄像头固件镜像（本课未公开具体型号） | 实战靶标 |

> 进阶实验环境参考：[[chimay-red-vulnerability-analysis]]（完整Chimay-Red固件、x86/MIPS双架构、IDA/radare2/gdb/gef/pwndbg/pwntools全工具链）

---

## 课程脉络定位

| 课次 | 主题 | 核心产出 |
|------|------|----------|
| 第1课 | 固件获取与基础分析 | 固件下载、解包、文件系统提取 |
| 第2课 | 硬件调试接口 | UART/JTAG/SPI 物理访问、Bootloader 交互 |
| **第3课** | **固件提取与软件漏洞挖掘** | **MIPS逆向、QEMU调试、命令注入/栈溢出实战** |
| 第4课 | 滚动码/无线信号分析 | RFID/Sub-GHz 信号逆向、翻转攻击 |
| 第5课 | 固件二进制漏洞挖掘进阶 | 深度漏洞挖掘方法论、自动化分析 |
| 第7课 | CVE-2017-3193 复现 | 优秀作业展示 |
| 第8课 | 咕咕机打印安全研究 | 云打印协议分析 |
| 第9课 | Chimay-Red 漏洞分析实验 | 完整环境搭建、静态/动态分析、利用开发 |

---

## 交叉引用与延伸阅读

- **同系列课程**：[[0w1club-iot-security-talent-training-program]] | [[iot-security-talent-training-program]]
- **MIPS 固件实战**：[[chimay-red-vulnerability-analysis]] | [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]]（ARM栈溢出/UAF/堆利用对比）
- **QEMU 调试进阶**：[[d3ctf-2021-d3dev-qemu-escape-writeup]]（QEMU PCI设备MMIO OOB逃逸）
- **栈溢出/ROP 体系**：[[stack-overflow-fundamentals-tutorial]] | [[rop-linux-x86-beginner-tutorial]] | [[buuctf-pwn-writeup-collection]]
- **命令注入/SSRF/RCE 利用链**：[[ssrf-bypass-techniques]] | [[linux-command-injection-octal-printf-bypass]] | [[cve-2019-16920-dlink-command-injection-analysis]]
- **IoT 固件安全平台**：[[firmwaretotal-iot-firmware-analysis-platform]] | [[iot-firmware-security-issue-taxonomy]] | [[dr-iot-iot-security-assessment-methodology]]
- **360 IoT 生态**：[[360-netlab-fiber-router-zero-day-botnet-exploitation]] | [[draytek-vigor-zero-day-command-injection-analysis]] | [[iot-firmware-backdoor-detection-analysis]]

---

## 关键要点回顾

1. **逆向是漏洞挖掘的基石** —— 必须读懂程序员的开发逻辑
2. **MIPS 架构特性**（定长指令、寄存器丰富、延迟槽）直接影响静态分析与动态调试策略
3. **工具链组合拳**：IDA/radare2 做静态，angr 做自动化，QEMU+GDB 做动态验证
4. **漏洞利用不是单步到位** —— 偏移计算 → 保护检测 → 信息泄露 → ROP/ret2libc → 编码绕坏字符 → 远程稳定利用
5. **QEMU 用户模式** 是调试单个二进制的最高效路径，**系统模式** 适合全固件多进程交互场景
6. **命令注入与栈溢出** 代表 IoT 设备最典型的两大漏洞族类，覆盖「输入验证缺失」与「内存破坏」两大根因

---

> 本页面基于 0w1Club 微信归档文章《IoT安全人才培养 · 第三课课程回顾》结构化沉淀，旨在构建可检索、可关联、可复用的 IoT 安全人才培养知识库节点。

## 来源

- [360安全应急响应中心-201408-202303_154](../sources/360安全应急响应中心-201408-202303_154.md)
