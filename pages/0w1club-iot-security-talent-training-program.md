---
title: 0w1Club IoT安全人才培养计划第1讲优秀作业分享
description: 归档 0w1Club IoT安全人才培养计划第1讲优秀作业分享内容，涵盖三位学员对IoT安全的认知及大疆无人机破解思路实战复盘，包含固件提取、逆向分析、模糊测试、App脱壳、无线信号分析、GPS欺骗、社会工程学等技术方向。
category: program-analysis
tags:
- 0w1Club
- IoT安全
- 人才培养
- 固件分析
- 逆向工程
- 大疆无人机
- 模糊测试
- App脱壳
- 无线安全
- GPS欺骗
- 社会工程学
- AFL
- Binwalk
- IDA Pro
- 微信归档
date: 2018-10-25
updated: '2026-11-19'
---

# 0w1Club IoT安全人才培养计划第1讲优秀作业分享

## 概览

本页面归档 **0w1Club IoT安全人才培养计划** 第 1 讲（启动仪式后首次分享课）的优秀作业展示。三位来自不同高校的学员从 **IoT 安全认知**、**大疆无人机破解实战思路** 两大维度提交作业，涵盖固件层、Web/APP 层、无线/硬件层、社会工程学等完整攻击面分析。

> 系列课程后续归档：[[0w1club-iot-security-talent-training-program]]（第 2-5 课）、[[0w1club-iot-security-talent-training-program]]（第 6-9 课）、[[chimay-red-vulnerability-analysis]]（第 9 课实验环境）

---

## 作业要求回顾

> **IoT安全人才培养计划**：在每堂分享课结束后，同学们都会收到一份课后作业。我们将选取每次最优秀的三份作业进行公开分享与讲评，被选中的同学不仅可以获得小礼物，还将获得学期末优秀学员的考评加分。

**本期作业题目**：
1. 谈谈对 IoT 安全的认识
2. 如果有一台大疆无人机摆在你面前，你会如何破解？

---

## 优秀作业一：好奇怪啊~（中国海洋大学）

**当选原因**：*从攻击到防御有所思考，从踩点到实践有所套路。*

### IoT 安全认知

> 在如今互联网新兴时代，许多的智能家电等相关设备，开始在万物互联的模式下变得越来越智能，电子门锁，路由器，智能冰箱等相关设备由以前的单一化模式，在网络的纽带的支持下变得越来越智能，但是由于许多的设备厂家对互联网的技术要求不高，设备智能化的的过程中投入安全力度不大，以及在设备调试阶段为了寻求方便保留后门等，这些都给设备带来了一定的安全隐患。IoT安全是指在设备运行过程中，规避给使用者带来的风险，保护用户的隐私，防止黑客的攻击。作为安全人员不仅仅是应该从设备出发去分析设备运行的过程中出现的漏洞，同时应从攻击者出发去探究设备运行过程的攻击手段，从攻击与防守两个方面才能提高设备的安全性。

**核心观点**：
- 厂商安全投入不足、调试后门遗留是主要隐患来源
- 安全人员需具备 **攻防双视角**：既要分析设备漏洞，也要模拟攻击者思路
- 保护用户隐私、防止黑客攻击是核心目标

### 大疆无人机破解实战思路

| 步骤 | 技术动作 | 工具/方法 | 关键点 |
|------|----------|-----------|--------|
| 1 | 设备构造与运行原理调研 | 官方文档、开源资料、架构分析 | 确定编程语言、运行环境、指令集架构 |
| 2 | 源码获取与代码审计 | 开源社区、GitHub、厂商 SDK | 有源码优先走代码审计流程 |
| 3 | 动态调试与交互 | `gdb`、脚本自动化交互 | 有源码时可结合源码调试 |
| 4 | 固件获取（无源码场景） | 官网下载 / UART 串口连接 / Telnet 弱口令 / `nc` 传输 | 硬件级提取为兜底方案 |
| 5 | 固件解包与静态分析 | **Binwalk** 解包 → `netstat` 服务枚举 → 架构识别 → **IDA Pro** 逆向 | 重点关注大型二进制中的危险函数（`strcpy` 等） |
| 6 | 模糊测试辅助定位 | **AFL** 模糊测试 → 分析 Crash 样本 | 快速定位漏洞触发点 |

**讲师点评**：
> 1. 排版再仔细一点就更好了，赞赏你在 IoT 安全认识中防御的观点，这也是安全人员应具备的素质之一。
> 2. 知己知彼的源代码审计思路不错，但过程可能不易。可以看出你在软件安全方面的了解和探索深度，可以上手找找 IoT 的软件漏洞，绝对比想象中的简单。
> 3. 还可以多考虑、了解、学习无线、硬件、APP 安全方面的攻击思路，例如重放关键指令流量、GPS 欺骗等操作。

### 相关技术延伸

- 固件自动化分析平台：[[firmwaretotal-iot-firmware-analysis-platform]]
- 固件解包与模拟实战：[[chimay-red-vulnerability-analysis]]（含 QEMU/Firmadyne 环境搭建）
- 模糊测试入门与实战：[[fuzzing-fundamentals]]、[[fuzzing-gimp-aflpp-0day-discovery]]、[[fuzzing-course-sakura-training]]
- 逆向工程工具链：[[ida-pro-tips-plugins-python]]、[[ghidra-reverse-engineering-framework-introduction]]
- 硬件级固件提取：[[ft232h-spi-flash-firmware-extraction]]、[[0w1club-hardware-atlas]]

---

## 优秀作业二：zsx（福州大学）

**当选原因**：*攻击思路比较猥琐，同时也保持了信息安全人员的信任底线。*

### IoT 安全认知

> IoT安全是一门综合性安全技术。
>
> 从软件角度考虑，与传统客户端程序安全相比，事实上并没什么太大的差异。换句话说，总体的攻击思路并没什么大的差距。与PC相比，包括指令集（ARM/MIPS/其它）、操作系统（裁剪Linux/VxWorks/自研等）、文件系统、可执行环境（裁剪Linux通常使用Busybox等）均有不同，但实际上平台无关的技术仍然可以通用，譬如对Web云服务的渗透技术、命令执行的相关操作等。在网络上，包括ZigBee协议、BLE协议等一般也攻击不到PC，但实际上这和基于TCP/IP的攻击在基本思想上也是大同小异。
>
> 因为IoT设备的领域专一性，因此，对IoT攻击成功后造成的危害通常可能较大，譬如对智能家居进行断电，或是控制摄像头进行监视。另外，IoT攻击被发现的可能性较低，这也更容易让其成为黑客的目标。

**核心观点**：
- **技术本质同构**：IoT 与传统客户端/服务端安全攻击思路大同小异，平台无关技术可复用
- **差异点**：指令集（ARM/MIPS）、RTOS（VxWorks/裁剪 Linux）、BusyBox 环境、ZigBee/BLE 等专用协议
- **威胁特性**：危害后果放大（物理世界影响）、攻击隐蔽性强（长期潜伏难发现）

### 大疆无人机破解实战思路

```mermaid
flowchart TD
    A[入手点：手机 App] --> B1[逆向 App 脱壳]
    A --> B2[抓包分析通信协议]
    A --> B3[敏感操作重现与漏洞挖掘]
    C[无人机 WiFi 接入] --> D1[MITM 中间人劫持]
    C --> D2[明文协议字段推测]
    E[固件获取与解包] --> F[字符串定位服务进程 IDA 逆向]
    B3 & D1 & F --> G[综合利用尝试控制]
    H[社会工程学] --> I[宏病毒/钓鱼控制宿主机→USB 连接无人机]
    I --> J[参考案例: DJI Spark hijacking]
```

**技术细节拆解**：

| 攻击面 | 具体操作 | 关键技术点 |
|--------|----------|------------|
| **App 端** | 逆向脱壳 → 抓包协议分析 → 敏感接口挖掘 | 加固脱壳、中间人抓包、接口 Fuzzing |
| **无线端** | WiFi 接入 → MITM → 明文协议字段推测 | `ettercap`/`bettercap`、协议逆向 |
| **固件端** | 下载/提取固件 → Binwalk 解包 → IDA 逆向服务进程 | 字符串搜索定位关键逻辑、MIPS/ARM 汇编分析 |
| **社工端** | 宏病毒/钓鱼控制宿主机 → 经 USB 传播至无人机 | **DJI Spark hijacking** 真实案例印证 |

**讲师点评**：
> 1. 对 IoT 安全的认识基本到位，我也认为安全是大道相通或者说类似的，但是（见第3点）。
> 2. 攻击思路中规中矩哈，感兴趣也可以搜索了解一下无线方面的攻击面嘛。
> 3. 社工的思路（猥琐也很重要）令人眼前一亮，不过早已被我预料到，哈哈。攻击场景之一是社工控制电脑进而感染通过 USB 连接至电脑上的无人机设备，也确实有这样的案例：**DJI Spark hijacking**。

### 相关技术延伸

- App 脱壳与逆向：[[android-shelling-unshelling-techniques]]、[[android-sms-trojan-analysis-case-study]]
- 无线协议分析：[[ble-packet-capture-comparison]]、[[ble-smart-bracelet-protocol-analysis-attack]]、[[automotive-protocol-analysis-uart-ble]]
- MITM 与流量劫持：[[ettercap-arp-mitm-practical-guide]]、[[0w1club-week2-wifi-hijacking-arp-spoofing]]
- 社会工程学实战：[[phishing-website-creation-tutorial]]、[[qrljacking-qr-code-login-hijacking]]

---

## 优秀作业三：D0glrq@SYClover（成都信息工程大学）

**当选原因**：*对硬件安全有一定的热爱和坚持，实践方面也有些经验，是值得我们学习的。*

### IoT 安全认知（三维视角）

| 维度 | 核心内容 | 个人优势/短板 |
|------|----------|---------------|
| **硬件层** | 固件提取（SPI/UART/JTAG/烧录器） | ✅ 硬件开发背景，擅长物理提取调试<br>❌ 暂不涉及二进制逆向 |
| **Web 层** | 抓包分析逻辑、加密通信还原、身份认证绕过、首次配置信息泄露、源码审计 | 实战经验丰富 |
| **APP 层** | 脱壳看源码、XML 配置分析、协议还原 | ❌ SO 库逆向能力待补强 |

### 大疆无人机破解思路（基于 5 年航模行业经验 + 同事实测）

#### 无线电层面

| 攻击向量 | 可行性分析 | 实战要点 |
|----------|------------|----------|
| **GPS 欺骗** | 单模 GPS 易实施，双模（GPS+GLONASS/北斗）难度大 | SDR（HackRF/BladeRF）+ `gps-sdr-sim` 生成欺骗信号 |
| **信号调制解调分析** | MATLAB 等工具分析调制方式，突破较少 | 需深厚信号处理功底，属硬核射频逆向 |
| **重放/劫持发射信号** | **相对好实现**，2.4GHz 跳频可尝试 `nrf24l` 控制 | 许多小厂复用开源跳频算法，图传信号甚至可拿 Root |
| **WiFi 服务攻击** | **最好搞**，Telnet 多服务开放，目录遍历找控制程序 | 连入 WiFi → `nmap` 扫描 → 弱口令/未授权访问 → 逆向控制逻辑 |

#### 外部研究参考

> 阿里的谢君之前研究过，搜索关键字：谢君无人机
> 文章链接：`news.mydrivers.com/1/556/556687.htm`

**讲师点评**：
> 排版再细节一点就更完美了；可以看出该同学有实践有经验，自愧不如；软件层面也可以考虑交流学习下嘛，技多不压身或者拓宽视野；IoT安全的发展与防御方面也是值得思考的。

### 相关技术延伸

- 硬件调试与固件提取工具链：[[ft232h-spi-flash-firmware-extraction]]、[[0w1club-hardware-atlas]]（Proxymark3、Ubertooth One、树莓派租借）
- GPS 欺骗与 SDR 实战：[[satellite-communication-security-threats-analysis]]、[[comtech-modem-edmac-replay-attack]]
- 无线信号捕获与分析硬件选型：[[ble-packet-capture-comparison]]、[[nrf-sniffer-ble-setup-guide]]
- BadUSB/HID 攻击与硬件仿真：[[badusb-hid-attack-arduino-leonardo]]、[[raspberry-pi-zero-w-badusb]]
- 树莓派/ESP8266 低成本实验环境：[[nodemcu-esp8266-firmware-lua-tutorial]]、[[0w1club-week8-raspberry-pi-training]]

---

## 三位学员技术路线对比总结

| 维度 | 好奇怪啊~（中海大） | zsx（福大） | D0glrq@SYClover（成信大） |
|------|---------------------|-------------|---------------------------|
| **核心背景** | 软件安全/二进制分析 | 全栈渗透/协议分析 | 硬件开发/航模行业 |
| **IoT 认知侧重** | 攻防双视角、防御建设 | 技术本质同构、威胁放大 | 三维分层（硬/Web/APP） |
| **无人机破解主路径** | 固件提取→逆向→AFL模糊测试 | App逆向→MITM→固件逆向→社工 | 无线电(GPS/重放/WiFi)→行业经验 |
| **工具链特色** | Binwalk、IDA Pro、AFL、gdb | App脱壳、抓包、IDA、社工工具 | SDR、MATLAB、nrf24l、行业情报 |
| **讲师建议方向** | 补充无线/硬件/APP攻击面 | 深入无线攻击面、验证社工链 | 拓展软件逆向、关注防御建设 |

---

## 知识卡片：IoT 设备破解通用方法论（第 1 讲沉淀）

```text
【信息收集与攻击面建模】
□ 设备型号/固件版本/硬件架构（ARM/MIPS/Xtensa/PPC/AVR等）
□ 通信接口：WiFi/BLE/ZigBee/4G/LoRa/NB-IoT/UART/JTAG/SPI
□ 管理界面：Web后台/手机App/云平台API/串口CLI/Telnet/SSH
□ 供应链情报：厂商SDK/开源组件/历史CVE/同类设备漏洞

【固件层攻击链】
□ 获取：官网下载 / OTA抓包 / 硬件提取(SPI Flash/UART/JTAG) → [[ft232h-spi-flash-firmware-extraction]]
□ 解包：Binwalk / 手动分割 / 定制解包脚本
□ 静态分析：IDA Pro / Ghidra / radare2 → 字符串/导入表/危险函数/加密常量定位
□ 动态调试：QEMU用户模式/系统模式 + gdbserver/pwndbg → [[chimay-red-vulnerability-analysis]]
□ 全系统模拟：Firmadyne / FirmwareTotal平台 → [[firmwaretotal-iot-firmware-analysis-platform]]
□ 漏洞挖掘：AFL++/libFuzzer模糊测试 + 补丁对比 + 人工审计 → [[fuzzing-fundamentals]]

【应用层攻击链】
□ 手机App：脱壳(加固对抗) → 静态分析(JADX/IDA) → 动态调试(Frida/Xposed) → 接口枚举&越权 → [[android-shelling-unshelling-techniques]]
□ Web管理端：信息泄露/认证绕过/命令注入/SQLi/文件上传 → [[0w1club-ctf-re-writeup-beginner-challenges]]
□ 云端API：身份认证/授权逻辑/数据泄露/SSRF → [[api-business-logic-phone-enumeration]]

【无线/射频层攻击链】
□ 信号捕获：HackRF/BladeRF/RTL-SDR/Ubertooth One/CC2540/nRF Sniffer → [[ble-packet-capture-comparison]]
□ 协议逆向：调制识别 → 帧同步/编码/CRC → 字段语义 → 加密/认证算法 → [[automotive-protocol-analysis-uart-ble]]
□ 重放/注入/干扰：GNU Radio / Yard Stick One / 自制发射板(单片机+CC1101/nRF24L) → 本页作业三实战
□ 典型漏洞：滚动码重放 / GPS欺骗 / 定码克隆 / BLE配对绕过 / ZigBee重放 → [[mlps20-wireless-security-requirements]]

【物理/供应链/社工层】
□ 物理接口：UART/JTAG/SWD/U盘启动/按键组合进Recovery
□ 供应链：第三方组件版本滞后/硬编码凭证/公共固件复用 → [[firmware-component-reuse-risk-analysis]]
□ 社工钓鱼：宿主机植入 → USB/蓝牙传播至设备 → DJI Spark hijacking案例
```

---

## 文档来源

- 原文标题：`IoT安全人才培养计划第一课优秀作业分享`
- 发布平台：0w1Club 微信公众号
- 原文链接：[http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488093&idx=2&sn=c7d799c9cbb8212ecc7ffe9be8a11643](http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488093&idx=2&sn=c7d799c9cbb8212ecc7ffe9be8a11643)
- 归档日期：2018 年 10 月（第 1 讲分享时间）

---

## 系列课程导航

| 期数 | 主题 | 归档页面 |
|------|------|----------|
| 启动仪式 | 360 IoT安全生态守护计划·IoT安全人才培养正式启动 | 计划发布 |
| **第 1 讲** | **第 1 讲优秀作业分享（本页）** | **0w1club-iot-security-talent-training-program-lecture1** |
| 第 2 讲 | 固件分析与模拟实战 & 优秀作业展示 | [[0w1club-iot-security-talent-training-program]] |
| 第 3 讲 | 软件漏洞挖掘基础预告 & 第 2 课优秀作业 | [[0w1club-iot-security-talent-training-program]] |
| 第 4 讲 | 无线信号分析与逆向 & 优秀作业展示 | [[0w1club-iot-security-talent-training-program]] |
| 第 5 讲 | IoT设备固件二进制漏洞挖掘预告 & 第 4 课优秀作业 | [[0w1club-iot-security-talent-training-program]] |
| 第 6 讲 | 第六课预告：三位优秀实习生求职经验分享 | [[0w1club-iot-security-talent-training-program]] |
| 第 7 讲 | 第七课：路由器任意命令执行漏洞挖掘与简历指导 | [[0w1club-iot-security-talent-training-program]] |
| 第 9 讲 | 第九课：Chimay-Red漏洞分析实验环境搭建与实战 | [[chimay-red-vulnerability-analysis]] |

## 来源

- [360安全应急响应中心-201408-202303_167](../sources/360安全应急响应中心-201408-202303_167.md)
