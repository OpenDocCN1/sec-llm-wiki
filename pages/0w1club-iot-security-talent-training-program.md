---
title: 0w1Club IoT安全人才培养计划课程归档（第2-5课）
description: 系统归档0w1Club IoT安全人才培养计划第2-5课内容：第2课固件分析与模拟实战优秀作业展示（固件解包、QEMU/Firmadyne模拟、硬件级固件提取、多架构固件修复与逆向）、第3课预告（软件漏洞挖掘基础、IoT固件逆向实战）、第4课无线信号分析优秀作业、第5课预告（固件二进制漏洞挖掘）。
category: program-analysis
tags:
- 0w1Club
- IoT安全
- 人才培养
- 固件安全
- 二进制漏洞挖掘
- 固件分析
- 固件模拟
- 硬件安全
- 逆向工程
- 无线信号分析
- 滚动码
- QEMU
- Firmadyne
- 微信归档
date: 2018-11-15
updated: '2026-11-19'
---

# 0w1Club IoT安全人才培养计划课程归档（第2-5课）

## 课程系列概览

本页面归档 **0w1Club IoT安全人才培养计划** 第 2 至第 5 课的核心内容。该计划由 360 信息安全部支持，旨在通过系统化课程与实战作业培养 IoT 安全方向人才，覆盖固件提取、解包、模拟、逆向、漏洞挖掘、无线信号分析等完整技术链路。

> 系列课程主页：[[0w1club-iot-security-talent-training-program]]

---

## 第二课：固件分析与模拟实战 & 优秀作业展示

### 作业要求

- 对任意固件进行解包
- 使用 QEMU 模拟执行该固件中可执行文件，或尝试使用 Firmadyne 完整模拟该系统
- 对固件中可执行文件有针对性进行逆向工程、漏洞挖掘

### 优秀作业一：D-Link 路由器固件解包、QEMU 模拟与漏洞分析

- **作者**：Ronpa（中国矿业大学）
- **核心成果**：
  - 完整实践 D-Link 路由器固件解包流程（binwalk 提取 squashfs 文件系统）
  - 使用 QEMU 用户模式模拟执行固件中的 `httpd` 等二进制文件
  - 利用 IDA Pro 对 MIPS 架构 `httpd` 进行静态逆向，定位 `strcpy` 栈溢出漏洞点（`sub_400F9C` 等），分析攻击面
  - 展示从固件获取、解包、模拟执行到漏洞定位的完整分析链路

> **讲师点评**：认真实践固件解包，建议有时间可以了解下硬件相关知识，对以后的研究会很有帮助。参考网络上的文章能够完成漏洞的基本分析，可以看出你有逆向工程、漏洞挖掘功底。可以尝试对 IoT 设备软件进行漏洞挖掘，相信你会有所收获。

#### 相关技术延伸

- 固件自动化分析平台：[[firmwaretotal-iot-firmware-analysis-platform]]
- 固件通用安全问题分类：[[iot-firmware-security-issue-taxonomy]]
- 固件组件复用供应链风险：[[firmware-component-reuse-risk-analysis]]
- QEMU 用户模式/系统模式仿真实战：[[chimay-red-vulnerability-analysis]]
- MIPS/ARM 逆向工程入门：[[ghidra-reverse-engineering-framework-introduction]]、[[ida-pro-tips-plugins-python]]
- 模糊测试辅助漏洞挖掘：[[fuzzing-fundamentals]]、[[fuzzing-gimp-aflpp-0day-discovery]]

---

### 优秀作业二：硬件级固件提取、多架构固件修复与逆向分析

- **作者**：D0glrq@SYClover（成都信息工程大学）
- **核心成果**：
  - **硬件级固件提取**：实践网络打印机、读卡器、ESP8266 模块的 Flash 物理读取，对比烧录器（RT809F）、ST-Link/J-Link 等方案的成本与适用场景，详细记录探针与焊接座的操作细节。
  - **固件修复与多架构逆向**：
    - **Schneider NOE 771 (VxWorks, PPC)**：binwalk 解包后针对二进制文件修复加载地址，在 IDA 中指定 PPC 架构分析，尝试定位符号表与硬编码字符串辅助确定基址。
    - **Arduino Leonardo BadUSB (AVR/ATmega32u4)**：针对 CTF 题目「血月归来」固件，补充 ATmega32u4 架构插件，通过十六进制视图识别 `printf` 明文与算式逻辑，开展偏移量计算与逆向。
    - **ESP8266 WiFi 配置固件 (Xtensa)**：从 GitHub 获取 Xtensa 架构支持，在 IDA 中识别部分函数。
  - **读卡器 Flash 直接读取**：WinHex 直接解析卡号数据。

> **讲师点评**：对课程的实践也很认真、深入，可以看出你硬件基础很好，这对以后的研究有很大的帮助。遇到问题能够通过网络上的资源自主解决，并且能够举一反三，值得赞赏。好奇心强，这是个很棒的优点，希望你能保持。

#### 相关技术延伸

- 硬件调试与固件提取工具链：[[ft232h-spi-flash-firmware-extraction]]、[[0w1club-hardware-atlas]]（含 Proxymark3、Ubertooth One、树莓派租借）
- BadUSB/HID 攻击与硬件仿真：[[badusb-hid-attack-arduino-leonardo]]、[[raspberry-pi-zero-w-badusb]]
- 多架构固件逆向（PPC/MIPS/ARM/Xtensa/AVR）：[[chimay-red-vulnerability-analysis]]、[[ghidra-reverse-engineering-framework-introduction]]
- VxWorks 固件分析方法论：[[iot-firmware-security-issue-taxonomy]]（供应链视角）
- 低成本硬件实验环境：[[nodemcu-esp8266-firmware-lua-tutorial]]、[[0w1club-week8-raspberry-pi-training]]

---

### 优秀作业三：DIR822 固件提取、Firmadyne 全系统模拟与 MIPS 逆向入门

- **作者**：Edvison（成都信息工程大学）
- **核心成果**：
  - 从官网下载 D-Link DIR822 固件，binwalk 解包提取 squashfs-root 文件系统
  - QEMU 用户模式尝试执行 `cgibin`（因库依赖报错）
  - **成功部署 Firmadyne 完成全系统模拟**，实现固件在虚拟环境中的完整启动与交互
  - 使用 IDA Pro 分析 `cgibin`（32位 MIPS，无保护机制），开启 MIPS 汇编逆向学习

> **讲师点评**：固件提取完成度相对较高。已经可以初步运用 Firmadyne 对固件进行模拟，后续可以思考下无法运用 Firmadyne 的场景该如何去做。MIPS 汇编这一块我下节课会讲，可以提前整理一下不懂的问题课后提问。

#### 相关技术延伸

- Firmadyne 环境搭建与实战：[[firmwaretotal-iot-firmware-analysis-platform]]（平台化视角）、[[chimay-red-vulnerability-analysis]]（实验环境搭建章节）
- MIPS/ARM 汇编与动态调试：[[rop-linux-x86-beginner-tutorial]]（通用原理）、[[peda-buffer-overflow-analysis-guide]]（调试技巧迁移）
- 固件模拟失败时的替代方案：[[iot-firmware-security-issue-taxonomy]]（攻击面管理视角）

---

## 第三课预告：软件漏洞挖掘基础与 IoT 固件逆向实战

| 项目 | 内容 |
|------|------|
| **课题** | 软件漏洞挖掘基础 |
| **授课时间** | 11月15日 20:00 |
| **讲师** | Chu（360信息安全部安全工程师，0KEE Team高级安全研究员） |
| **核心内容** | IoT 固件中软件逆向基础；结合实际漏洞讲解面向 IoT 设备的漏洞挖掘、调试、漏洞防护措施及绕过，最终完成对漏洞的完整利用 |

### 讲师简介

Chu，360信息安全部安全工程师，0KEE Team高级安全研究员，擅长漏洞挖掘、安全开发，具备丰富的漏洞挖掘、分析经验，曾多次在国内外网络攻防大赛中取得优异成绩，擅长CTF、代码审计、Web安全、IoT等。

### 知识延伸：IoT 固件漏洞挖掘技术栈

- 固件逆向工程框架：[[ghidra-reverse-engineering-framework-introduction]]、[[ida-pro-tips-plugins-python]]
- 二进制漏洞挖掘方法论：[[fuzzing-fundamentals]]、[[fuzzing-course-sakura-training]]、[[heap-overflow-principles-unlink-exploitation]]、[[rop-linux-x86-beginner-tutorial]]
- 固件模拟与动态调试：[[chimay-red-vulnerability-analysis]]、[[d3ctf-2021-d3dev-qemu-escape-writeup]]（QEMU 逃逸视角）
- 典型 IoT 漏洞复现案例：[[cve-2019-16920-dlink-command-injection-analysis]]、[[chimay-red-vulnerability-analysis]]
- 代码审计与漏洞模式：[[code-audit-art-series-intro]]、[[code-audit-global-protection-blindspots]]

---

## 第四课：无线信号分析与逆向 & 优秀作业展示

第四课作业方向为 **无线信号分析与逆向**，两份优秀作业分别聚焦滚动码协议逆向与无线信号解码发射全流程实战。

### 优秀作业一：滚动码信号逆向分析

- **作者**：Nxe（山东科技大学）
- **核心成果**：
  - 对难度较高的滚动码信号进行尝试性分析
  - 逆向还原协议中各字段含义，逆向完成度高
  - 涵盖信号捕获、调制方式识别、时序分析、编码规则还原、加密算法推导全链路

> **讲师点评**：尝试分析了难度很高的滚动码信号值得鼓励，逆向得到协议中的各种含义逆向完成度很高，希望后面可以尝试发射信号进行实验。

#### 相关技术延伸

- 车载无线协议逆向实战：[[automotive-protocol-analysis-uart-ble]]
- BLE 设备协议分析与攻击：[[ble-smart-bracelet-protocol-analysis-attack]]
- RFID/近场通信安全：[[0w1club-hardware-atlas]]（含 Proxymark3 设备租借）
- 无线信号捕获硬件选型：[[ble-packet-capture-comparison]]、[[nrf-sniffer-ble-setup-guide]]
- USB HID 流量取证与信号还原：[[usb-hid-traffic-forensics]]

---

### 优秀作业二：无线信号解码与发射实验

- **作者**：王过年（成都信息工程大学）
- **核心成果**：
  - 尝试多种分析软件减少解码工作量
  - 使用单片机 + 超再生模块实现信号发射，验证解码正确性
  - 完整复现：信号采集 → 波形分析 → 协议解码 → 发射端硬件搭建 → 实测验证

> **讲师点评**：减少解码的工作量尝试了各种分析软件，尝试使用单片机加超再生模块发射信号值得学习，如果找不到测试环境可以购买无线门铃进行实验。

#### 相关技术延伸

- BadUSB/HID 攻击与硬件仿真：[[badusb-hid-attack-arduino-leonardo]]、[[raspberry-pi-zero-w-badusb]]
- 树莓派 Zero W 作为无线发射平台：[[0w1club-hardware-atlas]]、[[0w1club-week8-raspberry-pi-training]]
- 无线协议分析工具链：[[automotive-protocol-analysis-uart-ble]]、[[ble-packet-capture-comparison]]
- 低成本无线实验环境搭建：[[nodemcu-esp8266-firmware-lua-tutorial]]

---

## 第五课预告：IoT 设备固件二进制漏洞挖掘

| 项目 | 内容 |
|------|------|
| **课题** | IoT设备固件二进制漏洞挖掘 |
| **授课时间** | 1月24日 20:00 |
| **讲师** | 陈千（360信息安全部安全工程师） |
| **核心内容** | 固件重打包技巧、二进制程序漏洞挖掘常用方法与思路：模糊测试、工具静态审计、人工审计等 |

### 讲师简介

陈千，360 信息安全部安全工程师，长期围绕 IoT 设备开展安全研究，侧重二进制漏洞挖掘。曾在 NETGEAR、D-Link 等路由器，海康威视、大华、宇视科技等摄像头，西门子、施耐德、麦科等 PLC 设备，以及企业级交换机、防火墙中累计发现 40 余个漏洞。同时也是一名 CTF 爱好者。

### 知识延伸：固件漏洞挖掘相关技术栈

- 固件提取与分析平台：[[firmwaretotal-iot-firmware-analysis-platform]]
- 固件通用安全问题分类：[[iot-firmware-security-issue-taxonomy]]
- 固件组件复用供应链风险：[[firmware-component-reuse-risk-analysis]]
- 典型路由器固件漏洞实战：[[chimay-red-vulnerability-analysis]]、[[cve-2019-16920-dlink-command-injection-analysis]]
- 硬件调试与固件提取工具链：[[ft232h-spi-flash-firmware-extraction]]、[[0w1club-hardware-atlas]]
- 模糊测试基础与实战：[[fuzzing-fundamentals]]、[[fuzzing-gimp-aflpp-0day-discovery]]、[[fuzzing-course-sakura-training]]

---

## 系列课程历史回顾索引

| 期数 | 主题 | 备注 |
|------|------|------|
| 启动仪式 | 360 IoT安全生态守护计划·IoT安全人才培养正式启动 | 计划发布 |
| 第1讲 | 第1讲优秀作业分享 | 入门基础 |
| **第2讲** | **固件分析与模拟实战 & 优秀作业展示** | **本页新增内容** |
| **第3讲** | **软件漏洞挖掘基础预告 & 第2课优秀作业** | **本页新增内容** |
| 第4讲 | 无线信号分析与逆向 & 优秀作业展示 | 本页展示其优秀作业 |
| 第5讲 | IoT设备固件二进制漏洞挖掘预告 & 第4课优秀作业 | 固件二进制漏洞挖掘 |
| 第6讲 | 第六课预告：三位优秀实习生求职经验分享 | [[0w1club-iot-security-talent-training-program]] |
| 第7讲 | 第七课：路由器任意命令执行漏洞挖掘与简历指导 | [[0w1club-iot-security-talent-training-program]] |
| 第9讲 | 第九课：Chimay-Red漏洞分析实验环境搭建与实战 | [[chimay-red-vulnerability-analysis]] |

---

## 知识卡片：IoT 固件与无线安全学习路径建议

```text
【固件层面】
□ 固件获取：厂官网/网盘/硬件提取(SPI/UART/JTAG) → [[ft232h-spi-flash-firmware-extraction]]
□ 固件解包：binwalk/自定义脚本 → 文件系统提取
□ 静态分析：IDA Pro/Ghidra/radare2 逆向二进制 → [[chimay-red-vulnerability-analysis]]、[[ghidra-reverse-engineering-framework-introduction]]
□ 动态调试：QEMU 用户模式/系统模式仿真 + gdb/pwndbg → [[chimay-red-vulnerability-analysis]]
□ 全系统模拟：Firmadyne/FirmwareTotal 平台化分析 → [[firmwaretotal-iot-firmware-analysis-platform]]
□ 漏洞挖掘：Fuzzing(AFL++/libFuzzer) + 静态审计 + 补丁对比 → [[fuzzing-fundamentals]]、[[fuzzing-gimp-aflpp-0day-discovery]]
□ 供应链视角：组件版本滞后/复用风险评估 → [[firmware-component-reuse-risk-analysis]]、[[iot-firmware-security-issue-taxonomy]]

【无线/射频层面】
□ 信号捕获：HackRF/BladeRF/RTL-SDR/Ubertooth One/CC2540/nRF Sniffer → [[ble-packet-capture-comparison]]、[[nrf-sniffer-ble-setup-guide]]、[[0w1club-hardware-atlas]]
□ 协议逆向：调制识别 → 同步/编码/帧结构 → 加密/认证逻辑 → [[automotive-protocol-analysis-uart-ble]]、[[ble-smart-bracelet-protocol-analysis-attack]]
□ 重放/注入：GNU Radio/Yard Stick One/自制发射板(单片机+射频模块) → 本页作业二实战
□ 典型协议：滚动码/定码/蓝牙BLE/ZigBee/LoRa/NB-IoT → [[mlps20-wireless-security-requirements]]

【工程化实战】
□ 硬件租借/自购：树莓派/Arduino/ESP8266/ESP32/Proxymark3/Ubertooth → [[0w1club-hardware-atlas]]、[[nodemcu-esp8266-firmware-lua-tutorial]]
□ 靶场搭建：路由器/摄像头/智能家居实体设备 + 虚拟化仿真环境
□ 文档沉淀：Writeup/工具开源/漏洞上报(CNVD/CVE) → [[cve-id-application-guide]]
```

---

## 文档来源

### 第2、3课来源
- 原文标题：`IoT安全人才培养计划第三课预告&第二课优秀作业`
- 发布平台：0w1Club 微信公众号
- 原文链接：[http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488096&idx=1&sn=7ab924ddb0798c239b4f387520cf85ac](http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488096&idx=1&sn=7ab924ddb0798c239b4f387520cf85ac)
- 归档日期：2018 年 11 月（第三课授课日期为 11月15日）

### 第4、5课来源
- 原文标题：`IoT安全人才培养计划第五课预告&第四课优秀作业`
- 发布平台：0w1Club 微信公众号
- 原文链接：[http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488107&idx=1&sn=a9c148ea2c93064ee82d82e48d88ad6e](http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488107&idx=1&sn=a9c148ea2c93064ee82d82e48d88ad6e)
- 归档日期：2019 年 1 月（第五课授课日期为 1月24日）

## 来源
- [360安全应急响应中心-201408-202303_150](../sources/360安全应急响应中心-201408-202303_150.md)
- [360安全应急响应中心-201408-202303_164](../sources/360安全应急响应中心-201408-202303_164.md)
