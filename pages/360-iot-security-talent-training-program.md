---
title: 360 IoT安全人才培养计划 · 课程体系全景沉淀（第三课固件漏洞挖掘与第四课无线电信号逆向）
description: 系统沉淀360 IoT安全人才培养计划核心课程体系，重点归档第三课「固件提取与软件漏洞挖掘」（MIPS逆向、QEMU调试、命令注入/栈溢出实战）与第四课「无线电信号逆向与伪造」（SDR硬件选型、信号分析流程、便携审计平台构建、CC1101研发设备制作及安全风险分析），涵盖工具链、方法论、实战案例及跨课程知识关联。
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
- 无线电安全
- SDR
- HackRF
- CC1101
- 信号分析
- 便携审计平台
- 微信归档
date: '2018-11-15'
updated: '2026-11-19'
---

## 课程体系概览

**360 IoT安全人才培养计划** 由 360 安全应急响应中心发起，旨在通过系统化课程将 IoT 安全研究从固件获取、硬件调试、软件漏洞挖掘、无线信号分析、协议逆向等维度全链路覆盖。本页面聚焦 **第三课** 与 **第四课** 的技术深度沉淀，构建可检索、可关联、可复用的知识库节点。

> 关联课程体系：[[0w1club-iot-security-talent-training-program]]（第五课预告与第四课作业展示） | [[iot-security-talent-training-program]]（第1-9课完整体系，含Chimay-Red实验环境搭建）

---

## 第三课：固件提取与软件漏洞挖掘

**讲师**：Chu  
**核心定位**：从硬件层面转入软件层面，以 **MIPS 架构** 为切入点，系统讲解逆向工程核心工具链、典型漏洞成因与挖掘方法论，并结合 **QEMU 动态调试** 完成命令注入与栈溢出两大漏洞的完整利用链复现。

### 逆向工程基础与工具链

#### 核心理念
> 「逆向工程在漏洞挖掘里面最重的一项工作，大部分时间都是花在这个环节。要想做好逆向工程，就要先学好正向——也就是开发和编程。」

#### 常用工具矩阵

| 工具 | 定位 | 核心优势 |
|------|------|----------|
| **IDA Pro** | 业界标杆反汇编/反编译器 | 图形化交互、FLIRT签名、IDAPython脚本生态、多架构支持 |
| **radare2** | 开源逆向框架 | 免费开源、命令行/脚本模式、支持海量架构、可嵌入CI/CD |
| **angr** | 符号执行/自动化分析平台 | 二进制符号执行、自动化漏洞发现、CTF/批量分析首选 |

#### 目标架构：MIPS
- **定长指令集**（32位）
- **大量通用寄存器**（$zero, $at, $v0-$v1, $a0-$a3, $t0-$t9, $s0-$s7, $k0-$k1, $gp, $sp, $fp, $ra）
- **分支延迟槽**：流水线设计导致跳转指令后一条指令**必然执行**，影响控制流分析

> 交叉参考：[[chimay-red-vulnerability-analysis]]（MIPS/x86双架构固件漏洞实战，含IDA/radare2/gdb/gef/pwndbg工具链）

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

## 第四课：无线电信号逆向与伪造

**讲师**：曾颖涛  
**授课时间**：12月20日  
**核心定位**：从零开始构建无线电安全研究能力，覆盖 SDR 硬件选型、信号捕获分析、协议逆向、便携式审计平台工程化、低成本研发设备自制（CC1101），以及无线安全风险全景分析。

### SDR 硬件选型指南

| 硬件 | 价位 | 频段范围 | 带宽 | 收发 | 适用场景 | 优缺点 |
|------|------|----------|------|------|----------|--------|
| **电视棒 (RTL2832U)** | 几十元 | ~24-1766 MHz | ~2.4 MHz | 仅接收 | 入门学习、ADSB、FM、简单遥控分析 | 物美价廉，但无法发射、带宽小、频段不覆盖 WiFi/2.4G |
| **HackRF One** | ~1000元 | 1 MHz - 6 GHz | 20 MHz | 收发 | 绝大多数 IoT 设备频段覆盖、协议逆向、重放攻击 | 频段广、带宽足、开源生态好，动态范围一般 |
| **LimeSDR / LimeSDR Mini** | ~1000-2000元 | 100 kHz - 3.8 GHz | 61.44 MHz | 收发 | 高带宽场景、LTE/5G 研究、复杂调制分析 | 全双工、高带宽，驱动/固件稳定性需关注 |
| **bladeRF 2.0 micro** | ~2000元 | 47 MHz - 6 GHz | 56 MHz | 收发 | 专业级研发、高性能需求 | FPGA 资源丰富、延迟低，价格较高 |
| **USRP (B200/B210 等)** | 万元级 | 近直流 - 6 GHz | 56 MHz+ | 收发 | 科研/工程级、标准化开发、多通道相干 | 工业级性能、GNU Radio 原生支持，成本极高 |
| **OpenBT / Ubertooth One** | ~百元级 | 2.4 GHz ISM | 1-2 MHz | 收发(部分) | 蓝牙/BLE 抓包、协议分析 | 专用蓝牙研究、成本低，频段单一 |

> 选型建议：入门首选 **电视棒** 熟悉流程；进阶核心设备推荐 **HackRF One**（性价比、频段覆盖、社区资源最佳）；专项蓝牙研究配 **Ubertooth One**；工程化/高带宽选 **LimeSDR/bladeRF**。

### 信号分析标准流程

#### 频段确认与信号捕获
- **目标**：确认遥控/设备工作频点（常见：315 MHz、433 MHz、868 MHz、915 MHz、2.4 GHz）
- **工具**：`HDSDR` (Windows)、`Gqrx` (跨平台)、`SDR#`、`URH` (Universal Radio Hacker)
- **操作**：连接 SDR → 设置中心频率/采样率/增益 → 观察频谱瀑布图 → 按下遥控按键 → 捕获到明显波动/脉冲特征 → 记录中心频点、带宽、调制特征

#### 调制方式识别
- **ASK/OOK**：幅度键控/开关键控，包络检波即可看到明显脉冲序列（最常见于简单遥控）
- **FSK/GFSK**：频率键控，频谱呈现两个离散峰值跳变
- **PSK/QAM**：相位/正交幅度调制，星座图呈现多个离散点（WiFi、ZigBee、LoRa 等）
- **工具辅助**：`URH` 自动调制识别、`inspectrum` 交互式波形分析、`baudline` 频谱分析

#### 协议逆向与解码
- **波形提取**：将捕获的 IQ 数据导出（.cfile/.wav/.iq），用 `inspectrum`/`URH`/Python (`numpy`/`scipy`) 提取符号时序
- **脉冲特征分析**：测量高/低电平持续时间、前导码、同步头、数据位编码规则（如曼彻斯特、差分曼彻斯特、脉宽编码）
- **芯片/协议指纹匹配**：
  - **PT2262 / EV1527 / HS1527** 等固定码/学习码芯片：典型「前导码 + 地址码 + 数据码」结构，脉冲宽度固定比例（如 1:3 或 1:2）
  - **滚动码** 厂商私有协议：需捕获多帧对比，分析同步计数器、加密算法（KeeLoq 等）
  - **自定义协议**：结合固件逆向（第三课技能）还原编解码逻辑
- **自动化解码工具**：`rfcat`、`RfCat`、`yardstickone`、`URH` 內建解码器、自定义 Python 脚本

#### 攻击验证与利用
- **重放攻击**：直接回放捕获的 IQ 数据或解码后的数字波形（`HackRF` `tx` / `rfcat` `send`）
- **伪造/注入**：构造合法格式数据帧（修改地址码、命令码）→ 编码调制 → 发射
- **暴力破解**：针对地址码空间小（如 20-bit 固定码）的设备，遍历发射
- **干扰/阻断**：发射连续载波或噪声淹没目标频段

### 便携式无线安全审计平台构建

#### 设计目标
- **极致便携**：3 cm 级立方体，可随身携带、隐蔽部署
- **自组网交互**：内置 WiFi AP + Web Server，手机/电脑无需安装客户端即可通过浏览器操作
- **多模态覆盖**：Sub-GHz (315/433/868/915 MHz) + 2.4 GHz (WiFi/BLE/ZigBee) + RFID (125 kHz/13.56 MHz) + HID 模拟
- **低成本**：BOM 成本控制在百元级

#### 硬件架构
| 模块 | 选型示例 | 功能 |
|------|----------|------|
| **主控 MCU** | ESP32-S3 / Raspberry Pi Zero 2 W / STM32H7 + WiFi 模组 | 运行 Web Server、协调射频前端、处理协议栈 |
| **Sub-GHz 收发** | CC1101 / SX1278 (LoRa) / nRF24L01+ | 315/433/868/915 MHz 信号收发、调制解调 |
| **2.4 GHz 收发** | ESP32 自带 / nRF52840 / CC2531 | WiFi/BLE/ZigBee 抓包、注入、伪造 |
| **RFID** | RC522 (13.56 MHz) / RDM6300 (125 kHz) | 读取/克隆/模拟 RFID 卡片 |
| **HID 模拟** | ESP32-S3 / RP2040 / ATmega32U4 (Leonardo) | USB HID 键盘/鼠标模拟，物理渗透投递 Payload |
| **电源管理** | 18650 电池 + IP5306 / TP4056 + 升压 | 移动供电、充放电管理 |
| **外壳** | 3D 打印 / 亚克力激光切割 | 结构固定、天线集成 |

#### 软件栈
- **固件层**：FreeRTOS / Zephyr / Arduino 框架，驱动各射频前端，实现协议编解码（Nevon, `rc-switch`, `RFM69` 库等）
- **服务层**：MicroPython / ESP-IDF HTTP Server / `AsyncWebServer`，提供 REST API 与 WebSocket 实时交互
- **前端层**：Vue/React + PWA，单页面应用，支持离线缓存，功能模块化（频谱扫描、信号录制/回放、协议解码器、RFID 工具箱、HID Payload 生成器）
- **自动化脚本**：Python/`pwntools` 集成，支持批量扫描、暴力破解、Fuzzing 流程

> 实战参考：[[raspberry-pi-zero-w-badusb]]（树莓派 Zero W BadUSB 双技术路线）、[[0w1club-hardware-atlas]]（社团硬件设备清单与租借计划）

### CC1101 研发设备自制全流程

#### 为什么选 CC1101
- **成本极低**：裸片/模组仅 10-20 元
- **频段灵活**：300-348 MHz, 387-464 MHz, 779-928 MHz 软件可配
- **调制全面**：2-FSK, 4-FSK, GFSK, MSK, OOK, 灵活的数据包处理硬件（前导码、同步词、CRC、FIFO）
- **SPI 接口**：任意 MCU 均可驱动，Arduino/STM32/ESP32 均有成熟库（`ELECHOUSE_CC1101`, `RadioLib`）

#### 硬件连接 (Arduino/ESP32 为例)
```
CC1101       MCU (SPI)
VCC    ->    3.3V (严禁 5V!)
GND    ->    GND
SCK    ->    SCK (GPIO18/SCK)
MISO   ->    MISO (GPIO19/MISO)
MOSI   ->    MOSI (GPIO23/MOSI)
CSN    ->    GPIO5 (可选任意 GPIO)
GDO0   ->    GPIO2 (可选，发射/中断)
GDO2   ->    GPIO4 (可选，接收/中断)
```
> 注意：CC1101 为 3.3V 电平，5V MCU 需电平转换或限流电阻。

#### 寄存器配置关键参数 (通过 SPI 读写)
| 寄存器 | 典型配置 | 说明 |
|--------|----------|------|
| `IOCFG2` (GDO2) | `0x06` (串行数据输出) / `0x29` (接收 FIFO 阈值中断) | 配置引脚功能 |
| `IOCFG0` (GDO0) | `0x2E` (发射 FIFO 阈值中断) / `0x3F` (高阻) | 配置引脚功能 |
| `FREQ2/1/0` | 根据目标频率计算 (如 433.92 MHz -> `0x10`, `0xB0`, `0x71`) | 载波频率 |
| `MDMCFG4/3/2/1/0` | 数据率、调制格式、带宽、同步字模式 | 调制解调核心参数 |
| `DEVIATN` | 频偏设置 | FSK/GFSK 频偏 |
| `PKTCTRL0/1` | 数据包格式：前导码长度、同步字、CRC、白化、长度配置 | 数据包硬件处理 |
| `FSCTRL1/0` | 频率合成器校准 | 频率精度 |

#### 信号接收链路
1. 天线接收射频信号 → LNA → 下变频 → ADC
2. 数字下变频 → 信道滤波 → 解调器 (ASK/FSK) → 比特同步
3. **同步字检测** → 数据包处理 (长度校验、CRC、白化去除) → 数据写入 RX FIFO
4. **GDO2 引脚输出**：可配置为「同步字检测到」高电平、「接收 FIFO 达到阈值」中断、**解调后的原始数字波形 (Serial Data Out)** → MCU GPIO 捕获/中断处理

#### 信号发射链路
1. MCU 将数据字节写入 TX FIFO (SPI 写 `TXFIFO` 寄存器)
2. 触发发射命令 (`STX` 选通指令)
3. 硬件自动：前导码插入 → 同步字插入 → 白化 → CRC 计算 → 调制
4. **GDO0 引脚**：可配置为「发射 FIFO 阈值中断」或 **调制器输入数据 (调试用)**
5. PA 功放 → 天线发射

#### MCU 端解码实现策略
| 策略 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **轮询解码** | 主循环不断读取 GDO2 电平/时间戳，软件测量脉宽 | 简单、无中断冲突、适合简单协议 | CPU 占用高、易漏脉冲、实时性差 |
| **中断解码** | GDO2 配置为「同步字检测」或「边沿触发」中断，ISR 中记录时间戳/电平，主循环/任务处理协议解析 | 实时性强、CPU 效率高、支持复杂协议 | 中断嵌套处理复杂、需防抖/去抖、栈溢出风险 |
| **硬件包处理+中断** | 利用 CC1101 硬件同步字/CRC/长度校验，仅在「包接收完成」中断读取 FIFO 数据 | 最省 CPU、抗干扰强、数据完整性有保障 | 仅适配标准包格式、非标准/自定义协议需回退到波形捕获 |

#### 从嗅探到重放攻击闭环
1. **嗅探**：配置 CC1101 目标频率/调制/同步字 → 启动接收 → 捕获合法遥控帧 → 解析地址码/命令码
2. **重放**：将解析出的原始数据帧写入 TX FIFO → 发射 → 观察设备动作
3. **伪造**：修改命令码/地址码 → 编码 → 发射 → 验证设备响应
4. **暴力遍历**：针对固定码地址空间 (如 20-bit = 1,048,576 组)，脚本自动化发射遍历

### 无线安全风险全景分析

| 风险类别 | 攻击原理 | 典型影响 | 缺乏的防御机制 |
|----------|----------|----------|----------------|
| **信号嗅探/窃听** | 射频信号广播特性，周边设备均可接收；多数协议明文传输 | 敏感指令泄露、生活规律推演、密钥/地址码获取 | 链路层加密 (AES-CCM, 滚动码)、频跳 (FHSS)、扩频 (DSSS/LoRa) |
| **重放攻击** | 截获合法帧直接回放，接收端无新鲜性校验 | 非法开锁、关灯/开阀、重复执行关键操作 | 滚动码/计数器、时间戳、挑战-响应、一次性随机数 |
| **伪造/注入攻击** | 协议逆向后构造合法格式帧，修改控制字段 | 任意控制设备、越权操作、植入恶意指令 | 消息认证码 (MAC/CMAC)、数字签名、设备配对绑定 |
| **干扰/阻断 (DoS)** | 同频大功率连续波/噪声淹没合法信号 | 设备失联、报警失效、拒绝服务 | 频跳 (FHSS)、扩频增益、自适应功率控制、信道评估 (CCA) |
| **暴力破解** | 地址码/密钥空间小 (如 20-bit 固定码)，可在可接受时间内遍历 | 批量设备控制、绕过访问控制 | 足够大的密钥空间 (128-bit+)、速率限制、锁定机制 |
| **侧信道/物理层** | 功耗分析、电磁辐射、故障注入提取密钥 | 根密钥泄露、克隆设备 | 物理防篡改、恒定功耗设计、故障检测 |

> 防御核心原则：**「加密保密性 + 认证完整性 + 新鲜性防重放 + 物理层抗干扰」四位一体**。低成本设备至少应实现：滚动码/计数器 + 简易 MAC (如 CMAC-AES-128 截断) + CCA 监听前发射。

---

## 课程脉络定位与知识关联图

| 课次 | 主题 | 核心产出 | 关联知识页面 |
|------|------|----------|--------------|
| 第1课 | 固件获取与基础分析 | 固件下载、解包、文件系统提取 | [[firmwaretotal-iot-firmware-analysis-platform]] |
| 第2课 | 硬件调试接口 | UART/JTAG/SPI 物理访问、Bootloader 交互 | [[ft232h-spi-flash-firmware-extraction]], [[nodemcu-esp8266-firmware-lua-tutorial]] |
| **第3课** | **固件提取与软件漏洞挖掘** | **MIPS逆向、QEMU调试、命令注入/栈溢出实战** | [[chimay-red-vulnerability-analysis]], [[stack-overflow-fundamentals-tutorial]], [[rop-linux-x86-beginner-tutorial]] |
| **第4课** | **无线电信号逆向与伪造** | **SDR选型、信号分析流程、便携审计平台、CC1101自制、风险分析** | [[0w1club-hardware-atlas]], [[raspberry-pi-zero-w-badusb]], [[ble-packet-capture-comparison]], [[automotive-protocol-analysis-uart-ble]] |
| 第5课 | 固件二进制漏洞挖掘进阶 | 深度漏洞挖掘方法论、自动化分析 | [[iot-security-talent-training-program]], [[d3ctf-2021-d3dev-qemu-escape-writeup]] |
| 第7课 | CVE-2017-3193 复现 | 优秀作业展示 | [[iot-security-talent-training-program]] |
| 第8课 | 咕咕机打印安全研究 | 云打印协议分析 | - |
| 第9课 | Chimay-Red 漏洞分析实验 | 完整环境搭建、静态/动态分析、利用开发 | [[chimay-red-vulnerability-analysis]] |

### 跨领域知识迁移路径
- **固件逆向 (第3课) → 无线协议逆向 (第4课)**：设备固件中包含射频配置参数、协议编解码逻辑、密钥派生算法，静态分析可辅助无线信号快速定调制/协议
- **硬件调试 (第2课) → CC1101 调试**：UART/JTAG/SPI 物理接口技能直接复用于单片机与 CC1101 通信调试
- **漏洞利用开发 (第3课) → 无线攻击工具链开发**：ROP/Shellcode 技能迁移至 MCU 裸机编程、实时性攻击 Payload 构造
- **便携审计平台 (第4课) → 红队物理渗透**：HID 模拟 + Sub-GHz/2.4G 攻击 = 物理接触 + 远程无线双渗透路径，参考 [[badusb-hid-attack-arduino-leonardo]]

---

## 实验环境与工具清单汇总

| 类别 | 工具/资源 | 适用课次 | 用途 |
|------|-----------|----------|------|
| **SDR 硬件** | HackRF One / RTL-SDR / LimeSDR / Ubertooth One | 第4课 | 信号捕获、发射、协议研究 |
| **射频模组** | CC1101 / nRF24L01+ / SX1278 / RC522 | 第4课 | 低成本自制收发设备 |
| **MCU 开发板** | ESP32-S3-DevKit / Arduino Leonardo / STM32 Nucleo / RPi Zero 2 W | 第4课 | 主控、协议处理、Web服务、HID模拟 |
| **静态分析** | IDA Pro / radare2 / angr / Ghidra | 第3课 | 固件反汇编、控制流分析、符号执行 |
| **动态调试** | QEMU (user/system) + gdb-multiarch / pwndbg / gef | 第3课 | 固件二进制动态运行、断点调试 |
| **漏洞利用开发** | pwntools / ROPgadget / one_gadget / checksec / cyclic | 第3课 | 偏移计算、ROP链生成、保护检测、远程交互 |
| **无线分析软件** | URH / inspectrum / Gqrx / HDSDR / SDR# / baudline | 第4课 | IQ数据可视化、调制识别、协议解码、波形编辑 |
| **自动化/脚本** | Python (numpy/scipy/pyserial) / rfcat / RfCat / yardstickone | 第4课 | 批量扫描、暴力破解、Fuzzing、重放自动化 |
| **目标靶标** | 各类智能家居遥控/开关/门锁/传感器 / 路由器/摄像头固件镜像 | 第3/4课 | 实战演练对象 |

---

## 关键要点回顾

1. **逆向是漏洞挖掘的基石** —— 必须读懂程序员的开发逻辑 (第3课核心观点)
2. **MIPS 架构特性** (定长指令、寄存器丰富、延迟槽) 直接影响静态分析与动态调试策略
3. **工具链组合拳**：IDA/radare2 做静态，angr 做自动化，QEMU+GDB 做动态验证
4. **漏洞利用不是单步到位** —— 偏移计算 → 保护检测 → 信息泄露 → ROP/ret2libc → 编码绕坏字符 → 远程稳定利用
5. **SDR 硬件选型遵循「够用即买」**：入门 RTL-SDR，核心 HackRF One，专项 Ubertooth/LimeSDR
6. **无线信号分析标准化流程**：频段确认 → IQ捕获 → 调制识别 → 协议逆向 → 攻击验证
7. **便携审计平台 = MCU + 多射频前端 + WiFi AP + Web前端**，工程化落地是能力跃迁关键
8. **CC1101 是低成本 Sub-GHz 研究神器**：SPI 配置寄存器 → 硬件包处理 → GPIO 波形/中断双模式解码
9. **无线安全风险四大核心**：嗅探/重放/伪造/干扰，防御需「加密+认证+新鲜性+抗干扰」四位一体
10. **跨课程知识迁移**：固件逆向辅助协议还原、硬件调试复用于射频前端带板、利用开发技能迁移至攻击工具链

---

## 交叉引用与延伸阅读

- **同系列课程**：[[0w1club-iot-security-talent-training-program]] | [[iot-security-talent-training-program]]
- **固件漏洞实战**：[[chimay-red-vulnerability-analysis]] | [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] (ARM栈溢出/UAF/堆利用对比)
- **QEMU 调试进阶**：[[d3ctf-2021-d3dev-qemu-escape-writeup]] (QEMU PCI设备MMIO OOB逃逸)
- **栈溢出/ROP 体系**：[[stack-overflow-fundamentals-tutorial]] | [[rop-linux-x86-beginner-tutorial]] | [[buuctf-pwn-writeup-collection]]
- **SDR/无线安全硬件生态**：[[0w1club-hardware-atlas]] | [[raspberry-pi-zero-w-badusb]] | [[ble-packet-capture-comparison]] | [[nrf-sniffer-ble-setup-guide]]
- **协议逆向实战**：[[automotive-protocol-analysis-uart-ble]] | [[usb-hid-traffic-forensics]] | [[ble-smart-bracelet-protocol-analysis-attack]]
- **物理渗透/HID 攻击**：[[badusb-hid-attack-arduino-leonardo]] | [[phishing-website-creation-tutorial]]
- **IoT 固件安全平台**：[[firmwaretotal-iot-firmware-analysis-platform]] | [[iot-firmware-security-issue-taxonomy]] | [[dr-iot-iot-security-assessment-methodology]]
- **360 IoT 生态实战案例**：[[360-netlab-fiber-router-zero-day-botnet-exploitation]] | [[draytek-vigor-zero-day-command-injection-analysis]] | [[iot-firmware-backdoor-detection-analysis]]

---

> 本页面基于 0w1Club 微信归档文章《IoT安全人才培养 · 第三课课程回顾》与《IoT安全人才培养 · 第四课课程回顾》结构化沉淀，旨在构建可检索、可关联、可复用的 IoT 安全人才培养知识库核心节点。

## 来源

- [360安全应急响应中心-201408-202303_155](../sources/360安全应急响应中心-201408-202303_155.md)
