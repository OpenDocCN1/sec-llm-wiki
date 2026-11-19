---
title: 360 SRC 黑客屋互动挑战赛 IoT 安全题目完整解析
description: 详细记录 360 SRC 黑客屋互动挑战赛中两道 IoT 安全题目的完整解题过程：STM32F103 RTOS 固件任务枚举分析与 Lua
  脚本反调试逆向破解，涵盖嵌入式固件逆向、RTOS 任务结构识别、Lua 虚拟机改造分析及反调试对抗技术。
category: program-analysis
tags:
- 360 SRC
- IoT 安全
- 固件分析
- STM32F103
- RTOS
- 逆向工程
- Lua
- 反调试
- CTF Writeup
- 黑客屋
date: 2019-01-02
updated: '2026-11-19'
---
# 360 SRC 黑客屋互动挑战赛 IoT 安全题目完整解析

## 概述

本页面整理自 360 安全应急响应中心（360 SRC）微信公众号发布的《黑客屋互动答案揭晓》文章。该活动于 2019 年首个工作日发布，复盘了此前布置的两道 IoT 安全有奖作业题。两道题目分别聚焦于 **嵌入式固件 RTOS 任务枚举** 与 **Lua 脚本反调试逆向破解**，考察选手在 IoT 安全领域的逆向分析基本功与实战对抗能力。

> **来源**：360 SRC 微信公众号《黑客屋互动答案揭晓》（发布时间约 2019-01-02）
> **出题部门**：360 无线电安全研究部、360 PC 安全产品事业部

---

## 题目一：IoT 设备固件分析 - RTOS 任务枚举

### 题目描述

附件提供 `stm32f103_reverse.bin` 固件文件（基于 STM32F103 芯片）及芯片参考手册。固件运行某款在国内外 IoT 设备中广泛使用的 RTOS。要求：**分析该固件中 RTOS 创建了多少个 Task，并给出每个 Task 的入口地址。**

### 考察要点

- **嵌入式处理器架构理解**：ARM Cortex-M3 (STM32F103) 存储映射、向量表、栈指针初始化。
- **技术文档阅读能力**：查阅 STM32F103 参考手册确定 Flash 基址、中断向量表偏移。
- **RTOS 内核结构识别**：任务控制块 (TCB) 结构、任务创建函数特征、任务链表遍历。
- **逆向分析工具使用**：IDA Pro / Ghidra 等反汇编工具加载 Raw Binary、基址设置、函数识别。

### 解题思路参考

详细技术复现可参考看雪论坛帖子：[STM32F103 RTOS 固件逆向分析](https://bbs.pediy.com/thread-247140.htm)

核心步骤：
1.  **确定固件加载基址**：STM32F103 Flash 起始地址为 `0x08000000`。在 IDA/Ghidra 中加载 Binary 时设置基址为 `0x08000000`。
2.  **定位复位向量与初始化代码**：向量表首项为初始栈指针 (MSP)，次项为复位向量。跟踪复位处理函数，找到系统初始化、`main` 函数入口。
3.  **识别 RTOS 类型**：通过字符串、函数命名风格（如 `xTaskCreate`, `vTaskStartScheduler`）或 TCB 结构特征判断 RTOS 类型（极大概率为 **FreeRTOS**）。
4.  **定位任务创建点**：搜索 `xTaskCreate` 或同等创建任务的 API 调用点。参数中包含任务入口函数指针、任务名称、栈大小、优先级、任务句柄指针等。
5.  **提取任务入口地址**：静态分析所有 `xTaskCreate` 调用站点，提取第一个参数（任务入口函数地址）。
6.  **验证任务数量**：结合调试器动态调试（如 J-Link + OpenOCD + GDB）或静态交叉引用确认无动态创建遗漏。

### 标准答案

固件共创建 **6 个 Task**，入口地址分别为：

| Task 序号 | 入口地址 |
| :--- | :--- |
| Task 1 | `0x080029CE` |
| Task 2 | `0x08003076` |
| Task 3 | `0x08002F54` |
| Task 4 | `0x080033D4` |
| Task 5 | `0x08003384` |
| Task 6 | `0x08003E28` |

> **注意**：地址为 Flash 绝对地址（基址 `0x08000000` + 偏移）。原文答案省略了 `0x08` 前缀，此处补全为完整 32 位地址。

### 出题人

**360 无线电安全研究部 - 郑玉伟老师**

### 关联知识页面

- [[iot-firmware-security-issue-taxonomy]] - IoT 固件安全通用问题分类体系
- [[firmwaretotal-iot-firmware-analysis-platform]] - 360 FirmwareTotal 固件自动化分析平台
- [[chimay-red-vulnerability-analysis]] - Chimay-Red 路由器固件漏洞双架构逆向实战
- [[nodemcu-esp8266-firmware-lua-tutorial]] - NodeMCU/ESP8266 Lua 固件开发与调试
- [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] - 西湖论剑 IoT Pwn 题目堆利用复现
- [[0w1club-iot-security-talent-training-program]] - 0w1Club IoT 安全人才培养计划课程体系

---

## 题目二：求 Data - Lua 脚本反调试逆向破解

### 题目描述

提供一张疑似程序运行截图或界面图片（原文含两张图片，分别展示疑似输入框界面与代码片段）。要求绕过反调试/反分析机制，定位核心注册校验算法，计算出正确的 `data` (Key)。

### 考察要点

- **反调试/反分析对抗**：检测调试器、定时器检测、完整性校验、异常处理器注册、指令混淆/花指令。
- **Lua 虚拟机内部机制**：Lua 字节码格式、原型结构、指令集、垃圾回收、闭包实现。
- **定制化 Lua 引擎逆向**：识别魔数修改、指令码映射表重排、操作数编码变更、自定义加密指令。
- **字节码反编译/还原**：编写或改造反编译器（如 luadec, unluac, ChunkSpy）适配修改版引擎，还原高层逻辑。
- **算法逆向与密钥计算**：理解校验逻辑（可能涉及加密、哈希、数学运算），编写脚本爆破或推导 Key。

### 解题思路

1.  **初步侦察与脱壳/去保护**：
    *   使用 PEiD/Detect It Easy 识别壳/保护。
    *   动态调试 (x64dbg/OllyDbg) 定位 `IsDebuggerPresent`、`CheckRemoteDebuggerPresent`、`NtQueryInformationProcess`、Timing Check、硬件断点检测等反调试点。
    *   通过修改 PEB `BeingDebugged` 标志、Hook API、修改时间戳、硬件断点单步绕过等手段实现透明调试。

2.  **定位 Lua 核心逻辑**：
    *   搜索 Lua 关键字符串（`Lua 5.x`、`loadstring`、`pcall`、错误消息）。
    *   追踪 `luaL_loadbufferx` / `lua_load` 等加载字节码的入口。
    *   发现字节码头部魔数 (`\x1bLua`) 被修改，或版本号、指令码映射表 (`OpCode` map) 被打乱。

3.  **分析定制 Lua VM**：
    *   逆向 `luaV_execute` 主循环，建立修改后的 OpCode 与标准 OpCode 映射关系。
    *   分析自定义指令实现（如自定义加密/解密指令、混淆控制流指令）。
    *   导出内存中的字节码块（Proto 结构），修复魔数与头部字段。

4.  **反编译与算法还原**：
    *   修改开源反编译器源码（如 `unluac` 或 `luadec`），适配新的 OpCode 映射表。
    *   反编译出 Lua 源码，核心逻辑通常为：`input -> 变换/加密 -> 与硬编码常量比对`。
    *   逆向变换算法，计算满足条件的 `input` (即 `data`)。

5.  **验证提交**：将计算出的 Key 输入程序验证。

### 标准答案

**ED0146463E42C6335A6F99798FE23BDB**

### 出题人

**360 PC 安全产品事业部 - 林岳川老师**

### 关联知识页面

- [[0w1club-ctf-re-writeup-beginner-challenges]] - 0w1Club RE 方向题解合集（含反调试、混淆、脚本逆向）
- [[android-shelling-unshelling-techniques]] - Android 加固与脱壳技术（含 Lua 等脚本语言保护对抗）
- [[inceptor-av-edr-evasion-framework]] - Inceptor 免杀框架（含 Shellcode 加载、反调试、混淆）
- [[shellcode-analysis-techniques]] - Shellcode 逆向分析方法论（PEB 遍历、API Hashing、动态调试）
- [[tls-anti-debugging-techniques]] - TLS 回调反调试技术原理与绕过实战

---

## 活动奖励与总结

### 获奖规则

文章发布时，原文评论区点赞最高的参与者可获得 **360 SRC 黑客马拉松比赛同款卫衣** 一件。

### 技术价值总结

| 维度 | 题目一：RTOS 任务枚举 | 题目二：Lua 反调试逆向 |
| :--- | :--- | :--- |
| **核心领域** | 嵌入式固件安全 / 实时操作系统内核 | 移动/桌面客户端安全 / 脚本虚拟机保护 |
| **基础知识** | ARM Cortex-M 架构、链接脚本、内存映射、FreeRTOS 内核结构 | Lua 5.x 虚拟机实现、字节码格式、编译器原理 |
| **核心技能** | 静态二进制分析、Raw Binary 加载、数据结构识别、交叉引用分析 | 反调试对抗、动态调试、VM 逆向、指令集映射重建、反编译器改造 |
| **工具链** | IDA Pro / Ghidra, OpenOCD + GDB, J-Link | x64dbg / OllyDbg, IDA Pro, Python (脚本自动化), unluac/luadec 源码 |
| **实战意义** | IoT 设备固件零基础分析入口、攻击面枚举（任务即攻击面） | App 加固方案评估、脚本逻辑保护强度测试、威胁情报样本分析 |

---

## 交叉引用索引

### 相关技术体系
- [[360-netlab-fiber-router-zero-day-botnet-exploitation]] - 360 Netlab IoT 僵尸网络追踪与 0-day 分析
- [[360-quake-attacker-oriented-features]] - 360 Quake 红蓝对抗实战能力
- [[firmwaretotal-iot-firmware-analysis-platform]] - 360 FirmwareTotal 固件自动化分析平台
- [[dr-iot-iot-security-assessment-methodology]] - 360 Dr.IoT 安全测评方法论

### IoT 固件逆向实战
- [[chimay-red-vulnerability-analysis]] - Chimay-Red 固件漏洞 x86/MIPS 双架构逆向
- [[iot-firmware-backdoor-detection-analysis]] - IoT 固件后门检测与大规模分析
- [[iot-firmware-security-issue-taxonomy]] - IoT 固件安全问题分类学
- [[nodemcu-esp8266-firmware-lua-tutorial]] - ESP8266 Lua 固件开发调试

### 逆向工程与反调试进阶
- [[0w1club-ctf-re-writeup-beginner-challenges]] - 0w1Club RE 入门到进阶题解
- [[tls-anti-debugging-techniques]] - TLS 反调试原理与 x64dbg 绕过
- [[inceptor-av-edr-evasion-framework]] - Inceptor 免杀框架反调试模块
- [[shellcode-analysis-techniques]] - Shellcode 逆向核心技术
- [[aceldr-technical-analysis]] - PE 不落地执行与反射加载技术

### CTF 与竞赛 Writeup
- [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] - 西湖论剑 IoT Pwn 堆利用
- [[mtctf-2021-pwn-writeup]] - MTCTF 2021 Pwn 堆利用专题
- [[buuctf-pwn-writeup-collection]] - BUUCTF Pwn 题目合集
- [[attack-defense-world-pwn-writeup]] - 攻防世界 PWN 入门题解

---

## 附录：原文图片引用说明

原文包含四张关键图片，因版权及存储限制未直接内嵌，内容描述如下：
1.  **活动横幅图**：360 SRC "IoT World" 黑客屋互动答题活动标识。
2.  **题目一界面截图**：包含题目描述文本、附件下载提示、出题人信息及参考链接二维码。
3.  **题目二图片 1**：疑似目标程序运行界面，含输入框 "Please Input Data:" 及 "Check" 按钮。
4.  **题目二图片 2**：IDA Pro 反汇编视图片段，显示疑似 Lua VM 指令分发循环或字节码加载处理代码（含 `luaL_loadbuffer` 等特征字符串）。
5.  **获奖公示图**：微信后台评论区点赞最高用户截图及卫衣实物图。

> **提示**：完整技术细节建议参考看雪论坛原帖 (pediy.com/thread-247140.htm) 及 360 SRC 后续技术分享文章。

## 来源

- [360安全应急响应中心-201408-202303_153](../sources/360安全应急响应中心-201408-202303_153.md)
