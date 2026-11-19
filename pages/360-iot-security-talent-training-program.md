---
title: 360 IoT安全人才培养计划 · 第一课课程回顾：IoT安全三抽象层与实战破解案例
description: 记录 360 IoT安全人才培养计划第一课核心内容：Larryxi 讲师介绍 IoT 安全三抽象层、常见攻击面、Top 10 漏洞及门锁/路由器/思科交换机三大实战破解案例，含免费发放
  360 路由器供学员实验
category: ai-security
tags:
- '360'
- IoT安全
- 人才培养
- IoT安全三抽象层
- Top 10漏洞
- 门锁破解
- 路由器破解
- 思科交换机破解
- 实战案例
- 免费硬件
- 微信归档
- 2018年
- Larryxi
date: '2018-09-13'
updated: '2026-11-19'
---

## 课程基本信息

| 项目 | 内容 |
|------|------|
| **课程名称** | 360 IoT安全人才培养计划 · 第一课：IoT安全技术分享 |
| **主办方** | 360安全应急响应中心 (360 SRC) |
| **讲师** | Larryxi (360 IoT安全研究员) |
| **授课时间** | 2018年9月13日 |
| **课程定位** | 计划启动首讲，建立 IoT 安全整体认知框架，拆解实战破解思路，配合实体硬件落地实验 |
| **配套资源** | **免费邮寄 360 路由器至参与高校**，供学员开展路由器破解实验 |

> 后续课程体系：[[360-iot-security-talent-training-program]]（第2-4讲完整沉淀：固件提取、漏洞挖掘、无线电逆向、黑客马拉松） | [[0w1club-iot-security-talent-training-program]]（0w1Club同类培训计划对比） | [[iot-security-talent-training-program]]（第1-9课完整体系含Chimay-Red环境）

---

## 核心知识框架：IoT 安全三大抽象层

Larryxi 从架构视角将 IoT 安全拆解为三个抽象层，分别对应不同技术域的攻防面：

```mermaid
graph TB
    subgraph Cloud[Cloud 云端层]
        C1[Web应用安全]
        C2[API接口安全]
        C3[云平台配置/权限]
        C4[数据存储/传输加密]
    end

    subgraph Device[Device 设备层]
        D1[固件安全]
        D2[硬件接口调试]
        D3[二进制漏洞挖掘]
        D4[启动链信任]
    end

    subgraph Mobile[Mobile 移动端层]
        M1[App客户端安全]
        M2[本地存储/通信加密]
        M3[逆向工程/混淆对抗]
        M4[权限滥用/组件暴露]
    end

    Cloud <-- MQTT/HTTP/CoAP --> Device
    Mobile <-- HTTPS/BLE/自有协议 --> Device
    Mobile <-- REST/gRPC --> Cloud
```

| 抽象层 | 核心技术域 | 典型攻击面 | 对应课程深化方向 |
|--------|------------|------------|------------------|
| **Cloud** | Web安全、云原生安全 | 未授权访问、注入、越权、配置错误、数据泄露 | 第2讲 Web/CGI 审计、第6讲云端渗透 |
| **Device** | 硬件安全、固件分析、二进制漏洞、无线电 | UART/JTAG/SPI 物理调试、固件解包/篡改、栈溢出/命令注入、射频重放/伪造 | **第2讲固件提取**、第3讲漏洞挖掘、**第4讲无线电逆向**、第5/7/9讲二进制进阶 |
| **Mobile** | 移动安全、逆向工程 | App 硬编码密钥、组件导出、中间人攻击、本地存储泄露 | 第8讲移动端审计 |

> 关联方法论：[[wireless-signal-reverse-engineering-iot]]（无线电五步法覆盖 Device 层射频面） | [[iot-firmware-security-issue-taxonomy]]（固件六大通用问题覆盖 Device 层固件面） | [[mobile-security-testing-guide]]（移动端测试指南覆盖 Mobile 层）

---

## IoT 安全常见攻击面全景

课程将攻击面按技术层级展开，形成「硬件→固件→通信→应用→云端」纵深覆盖：

| 攻击面层级 | 典型入口 | 核心技术 | 实战工具链 |
|------------|----------|----------|------------|
| **硬件物理** | UART/JTAG/SPI/I2C、芯片读取、总线监听 | 焊接/夹具、逻辑分析仪、编程器 | CH341A、Bus Pirate、Shikra、FT232H、Saleae |
| **固件层** | 固件获取、解包、篡改、重打包、烧写 | 文件系统识别、压缩/加密识别、符号恢复 | **Binwalk**、**firmware-mod-kit**、**sasquatch**、QEMU+GDB |
| **无线通信** | Sub-GHz/2.4G/5G、ZigBee/BLE/LoRa/WiFi | 调制识别、协议逆向、重放/伪造/干扰 | **HackRF One**、**CC1101**、**Ubertooth One**、GNU Radio、URH |
| **有线/网络** | 以太网、USB、串口、Web管理、TR-069、UPnP | 服务枚举、认证绕过、命令注入、栈溢出 | Nmap、Burp Suite、RouterSploit、自动化Fuzzing |
| **移动/云端** | App逆向、API测试、云配置审计 | 静态/动态分析、中间人、越权、数据泄露 | Frida、Objection、jadx、Postman、云厂商CLI |

> 实战参考：[[ft232h-spi-flash-firmware-extraction]]（硬件物理层固件提取） | [[binwalk-firmware-analysis]]（固件层解包分析） | [[wireless-signal-reverse-engineering-iot]]（无线通信层逆向） | [[chimay-red-vulnerability-analysis]]（网络服务层二进制漏洞）

---

## OWASP Top 10 IoT Vulnerabilities (课程引用版)

课程引用 OWASP IoT Top 10 作为基线清单，结合实战案例逐项拆解：

| 排名 | 漏洞类别 | 典型成因 | 第1讲案例映射 | 后续课程深化 |
|------|----------|----------|---------------|--------------|
| **1** | **弱/可猜测/硬编码密码** | 默认账号密码、调试后门、硬编码凭证 | 门锁破解：默认密码/调试接口 | 第2讲固件提取搜索凭证、第3讲认证绕过 |
| **2** | **不安全的网络服务** | 端口开放、明文协议、未授权访问 | 路由器破解：Web/CGI 未授权 | 第2讲服务枚举、第6讲协议分析 |
| **3** | **不安全的生态系统接口** | API/云端/移动端接口缺陷 | 思科交换机：管理接口漏洞 | 第6/8讲云端/移动端审计 |
| **4** | **缺乏安全更新机制** | 无签名验证、无加密传输、无回滚保护 | 固件篡改刷入演示 | 第2讲固件篡改、第5讲启动链信任 |
| **5** | **使用不安全/过时组件** | 第三方库未更新、已知 CVE 未修复 | 组件指纹识别 | 第2讲组件识别、FirmwareTotal平台 |
| **6** | **隐私保护不足** | 敏感数据明文存储/传输 | 配置文件泄露 WiFi 密码 | 第2讲配置审计、第8讲移动端存储 |
| **7** | **不安全的数据传输/存储** | 无加密/弱加密、密钥管理缺陷 | 固件中提取证书/私钥 | 第2讲证书提取、第4讲射频加密 |
| **8** | **缺乏设备管理/监控** | 资产未纳管、日志缺失、异常无感知 | 设备指纹识别 | 第6讲资产测绘、Quake平台 |
| **9** | **不安全的默认设置** | 开放危险服务、宽松权限、调试开启 | Telnet/SSH 默认开启 | 第2讲配置审计、第3讲加固基线 |
| **10** | **缺乏物理安全防护** | 调试接口暴露、存储介质可读 | UART/JTAG 物理访问 | 第2讲物理提取、第4讲近场攻击 |

> 工程化落地：[[firmwaretotal-iot-firmware-analysis-platform]]（自动化组件识别+漏洞影响面评估，覆盖 Top5/Top10） | [[quake-extended-threat-intelligence-application]]（资产测绘覆盖 Top2/Top8/Top9）

---

## 三大实战破解案例深度复盘

### 案例一：智能门锁破解 (物理+固件+协议组合攻击)

| 阶段 | 操作 | 关键技术点 | 工具/产出 |
|------|------|------------|-----------|
| **1. 物理接触** | 拆机定位 UART/JTAG、SPI Flash | 焊盘识别、波特率爆破、Bootloader 打断 | CH341A、Bus Pirate、逻辑分析仪 |
| **2. 固件获取** | SPI Flash 离线读取 / UART Dump | 完整镜像获取、Bootloader Shell | flashrom、U-Boot 命令 |
| **3. 固件分析** | Binwalk 解包 → 文件系统审计 | 默认密码、硬编码密钥、调试接口、配置泄露 | Binwalk、grep、strings、IDA/Ghidra |
| **4. 协议逆向** | 抓取蓝牙/ZigBee/Sub-GHz 通信 | 配对过程、加密算法、重放/伪造 | Ubertooth One、CC1101、HackRF、GNU Radio |
| **5. 综合利用** | 物理调试获取 Root → 篡改固件刷入 → 射频开锁 | 完整攻击链闭环 | 定制 Exploit、重打包固件 |

> 关联实战：[[ble-packet-capture-comparison]]（蓝牙抓包方案对比） | [[cc1101-subghz-reverse-engineering]]（Sub-GHz 协议逆向） | [[iot-firmware-backdoor-detection-analysis]]（固件后门检测）

### 案例二：路由器破解 (Web/CGI + 二进制漏洞) —— **配套免费 360 路由器实验**

> **计划福利**：360 SRC 免费向参与高校邮寄 360 路由器，学员可在实体设备上复现全流程。

| 阶段 | 操作 | 关键技术点 | 实验指导 |
|------|------|------------|----------|
| **1. 固件获取** | 官网下载 / 串口 Dump / SPI 读取 | 多渠道互补验证 | [[binwalk-firmware-analysis]] 完整解包流程 |
| **2. 攻击面枚举** | Web管理界面、CGI脚本、UPnP、TR-069、Telnet/SSH | 端口扫描、目录爆破、框架识别 | Nmap、Dirsearch、RouterSploit、WhatWeb |
| **3. 危险函数审计** | `system`/`popen`/`strcpy`/`sprintf` 交叉引用 | 命令注入、栈溢出、格式化字符串 | IDA/Ghidra + 脚本化批量搜索 |
| **4. 二进制逆向** | `httpd`/`cgi-bin/*.cgi`/`upnpd` 重点分析 | 认证逻辑、参数解析、边界检查 | MIPS/ARM 汇编、ROPgadget、QEMU+GDB 动态调试 |
| **5. 漏洞利用开发** | 构造 Payload → 远程验证 → 获取 Shell | ROP 链 / 命令注入 / 认证绕过 | Pwntools、自动化 Exploit 框架 |
| **6. 提交 360 SRC** | 漏洞报告规范化 → 5倍奖金兑换 | 证据链完整、修复建议 | [[360-src-vulnerability-handling-standards-v2]] |

> 实战环境搭建：[[chimay-red-vulnerability-analysis]]（MIPS/x86 双架构固件漏洞实战，含 QEMU+GDB 完整调试环境） | [[stack-overflow-fundamentals-tutorial]]（栈溢出原理入门） | [[rop-linux-x86-beginner-tutorial]]（ROP 链构造基础，可迁移至 MIPS）

### 案例三：思科交换机破解 (网络设备管理平面漏洞)

| 维度 | 详情 |
|------|------|
| **目标设备** | 企业级思科交换机 (Catalyst 系列 / Nexus 系列) |
| **攻击面** | Web 管理界面、SSH/Telnet、SNMP、Cisco Smart Install (SMI)、Cisco Discovery Protocol (CDP) |
| **典型漏洞类** | 认证绕过 (CVE-2018-0171 SMI)、命令注入、缓冲区溢出、信息泄露、默认凭证 |
| **利用思路** | 1. 扫描开放服务 (SMI 4786/TCP、HTTP/HTTPS、SNMP) 2. 未授权 SMI 命令执行加载恶意配置 3. Web 界面认证绕过获取特权 4. 固件篡改植入持久化后门 |
| **防御对抗** | 签名固件验证、Cisco IOS XE 完整性校验、NETCONF/YANG 模型化配置、Cisco Trust Anchor 模块 (TAm) |
| **课程价值** | 从消费级 IoT 扩展到 **企业级网络基础设施**，展示攻击面迁移能力、供应链视角 |

> 延伸研究：[[cve-2022-26134-confluence-ognl-rce-analysis]]（网络设备管理平面漏洞分析方法论迁移） | [[quake-cdn-asset-discovery-capabilities]]（网络设备资产测绘与指纹识别）

---

## 学习路径与技能图谱 (第1讲确立)

Larryxi 结合就业视角，给出 IoT 安全入门到进阶的技能树：

```mermaid
mindmap
  root((IoT安全技能树))
    基础底座
      Linux系统编程
      计算机网络(TCP/IP/协议分析)
      汇编语言(MIPS/ARM/x86)
      密码学基础
      Python/C/Go工程化能力
    硬件与固件
      电路原理/原理图/PCB阅读
      焊接/探针/逻辑分析仪
      UART/JTAG/SPI/I2C调试
      Binwalk/固件解包/文件系统
      QEMU用户/系统模式模拟
      IDA/Ghidra/radare2逆向
      交叉编译/工具链构建
    无线电与射频
      信号处理基础/调制解调
      SDR硬件(HackRF/CC1101/Ubertooth)
      GNU Radio/URH/Inspectrum
      协议逆向五步法
      重放/伪造/干扰/侧信道
    漏洞挖掘与利用
      静态分析/模式匹配/污点追踪
      动态调试/GDB脚本化
      Fuzzing(AFL++/LibFuzzer/协议Fuzzer)
      ROP/JOP/堆利用/类型混淆
      漏洞利用开发/武器化
    Web/移动/云端
      Web渗透测试标准流程
      App逆向/Frida/Hook/脱壳
      云原生安全/K8s/容器逃逸
      API安全/GraphQL/gRPC
    实战与工程化
      靶场搭建/自动化测试平台
      SRC漏洞挖掘/报告规范
      红蓝对抗/HVV/ATT&CK落地
      工具链开源/社区贡献
```

> 就业绿色通道：计划承诺「对展现优秀学习能力的同学提供就业绿色通道，各种 offer 任你挑」，后续课程通过 **黑客马拉松实战表现 + 五维人才画像** 进行选拔推荐。参考：[[security-team-hc-planning-work-quantification]]（人才画像评估体系）

---

## 课程配套资源与后续行动指南

### 免费硬件申领流程 (面向参与高校)
1. **高校报名** → 360 SRC 审核通过
2. **邮寄 360 路由器** (含电源、网线、快递单号通知)
3. **学员分组领取** → 登记设备 SN 码、建立台账
4. **实验阶段** → 按课程进度完成路由器破解实验
5. **成果提交** → 漏洞报告/实验笔记/Exploit 代码 → 360 SRC 评审 → 奖励兑换

### 同步学习资源包
| 资源类型 | 获取方式 | 核心内容 |
|----------|----------|----------|
| **课程幻灯片** | 360 SRC 群文件/网盘链接 | 三抽象层模型、攻击面全景、Top10 映射、三案例完整拆解 |
| **实验手册** | 配套发放 | 360 路由器破解步骤、固件下载链接、工具链安装脚本、常见报错解决 |
| **靶场环境** | 内网/云端部署 | 预置漏洞的固件镜像、QEMU 虚拟机模板、自动化评分脚本 |
| **参考书单** | 课程末尾推荐 | 《IoT攻击面与防御》《固件安全分析实战》《软件定义无线电》《汇编语言逆向工程》 |

### 后续课程衔接 (按计划时间线)

| 课次 | 主题 | 核心产出 | 关联页面 |
|------|------|----------|----------|
| **第2讲** | 固件提取与软件漏洞挖掘 | 多渠道固件获取、Binwalk实战、IoT vs 传统漏洞差异、路由器实战流程 | [[360-iot-security-talent-training-program]] (已深度沉淀) |
| **第3讲** | 固件漏洞挖掘实战 | CVE-2018-17068/5767/5367 复现、优秀作业展示 | [[360-iot-security-talent-training-program]] |
| **第4讲** | 无线电信号逆向与伪造 | 五步法、CC1101自制、便携审计平台、成都站黑客马拉松 | [[360-iot-security-talent-training-program]]、[[wireless-signal-reverse-engineering-iot]] |
| **第5-9讲** | 专题深化 | 二进制进阶、移动端审计、云端渗透、供应链、Chimay-Red实战 | [[iot-security-talent-training-program]] |

---

## 关键要点回顾

1. **三抽象层模型** 将 IoT 安全结构化为 Cloud/Device/Mobile，分别映射 Web/固件硬件/移动端技术栈，建立全景认知框架
2. **攻击面纵深覆盖** 从物理硬件到云端应用形成完整杀伤链，工具链标准化 (CH341A/Binwalk/HackRF/IDA/QEMU/Frida)
3. **OWASP IoT Top 10** 作为基线清单，配合三大实战案例逐项落地，形成「理论→工具→实战→提交」闭环
4. **门锁破解** 展示物理+固件+射频组合攻击，覆盖硬件调试、固件篡改、协议逆向全技能栈
5. **路由器破解** 作为**核心实验环境**，免费发放 360 路由器至高校，Web/CGI/二进制漏洞全流程复现，直连 360 SRC 奖励体系 (5倍奖金)
6. **思科交换机破解** 将视野从消费级 IoT 扩展至企业级网络基础设施，体现攻击面迁移与供应链视角
7. **技能图谱与就业通道** 明确基础→专精→工程化→实战的成长路径，以黑客马拉松实战表现为核心选拔依据
8. **合规底线**：所有攻击研究、固件获取、公网验证**必须在授权范围内**，遵守《网络安全法》等法规

---

## 交叉引用导航

- **同计划核心页面**：[[360-iot-security-talent-training-program]] (第2-4讲完整沉淀) | [[0w1club-iot-security-talent-training-program]] (0w1Club同类计划) | [[iot-security-talent-training-program]] (第1-9课完整体系)
- **固件提取与分析工具链**：[[ft232h-spi-flash-firmware-extraction]] | [[binwalk-firmware-analysis]] | [[firmwaretotal-iot-firmware-analysis-platform]] | [[iot-firmware-security-issue-taxonomy]]
- **二进制漏洞利用技能树**：[[chimay-red-vulnerability-analysis]] | [[stack-overflow-fundamentals-tutorial]] | [[rop-linux-x86-beginner-tutorial]] | [[buuctf-pwn-writeup-collection]]
- **无线电逆向与硬件生态**：[[wireless-signal-reverse-engineering-iot]] | [[0w1club-hardware-atlas]] | [[cc1101-subghz-reverse-engineering]] | [[raspberry-pi-zero-w-badusb]]
- **360 SRC 奖励与实战平台**：[[360-src-vulnerability-handling-standards-v2]] | [[360bugcloud-vulnerability-response-platform]] | [[360-src-dragon-boat-festival-2023]]
- **实战案例库**：[[360-netlab-fiber-router-zero-day-botnet-exploitation]] | [[draytek-vigor-zero-day-command-injection-analysis]] | [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]]

---

> 本页面基于 360安全应急响应中心微信公众号归档文章《IoT安全人才培养 · 第一课课程回顾》(2018-09-13) 结构化沉淀，整合 Larryxi 讲师介绍的 IoT 安全三抽象层、常见攻击面、Top 10 漏洞及门锁/路由器/思科交换机三大实战破解案例，含免费发放 360 路由器供学员实验等核心信息，旨在构建可检索、可关联、可复用的 IoT 安全人才培养知识库起始节点。

## 来源

- [360安全应急响应中心-201408-202303_162](../sources/360安全应急响应中心-201408-202303_162.md)
- [360安全应急响应中心-201408-202303_163](../sources/360安全应急响应中心-201408-202303_163.md)
