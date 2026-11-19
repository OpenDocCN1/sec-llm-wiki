---
title: 360 IoT安全人才培养计划 · 课程体系全景与核心实战沉淀
description: 系统沉淀360 IoT安全人才培养计划核心课程内容：第2讲固件提取多渠道获取与Binwalk解包实战、IoT与传统漏洞挖掘差异（架构体系、保护机制缺失）、路由器实战漏洞挖掘流程及360
  SRC奖励机制；第4讲无线电信号逆向五步法、硬件选型、CC1101自制、便携审计平台工程化；第3讲优秀作业展示（CVE-2018-17068/5767/5367复现）及成都站黑客马拉松线下实战全景。
category: program-analysis
tags:
- '360'
- IoT安全
- 人才培养
- 固件安全
- 二进制漏洞挖掘
- Binwalk
- 固件提取
- 无线电安全
- SDR
- HackRF
- CC1101
- 信号逆向
- 便携审计平台
- CVE-2018-17068
- CVE-2018-5767
- CVE-2016-5367
- 黑客屋
- 黑客马拉松
- 成都站
- 360 SRC
- 微信归档
date: '2018-10-11'
updated: '2026-11-19'
---

## 计划基本信息

| 项目 | 内容 |
|------|------|
| **计划名称** | 360 IoT安全人才培养计划 |
| **主办方** | 360安全应急响应中心 (360 SRC) |
| **核心定位** | 面向高校学员的系统化IoT安全人才培养，采用「线上授课 + 线下黑客马拉松 + 实战靶场 + 奖励机制」四位一体模式 |
| **课程序列** | 第1讲：IoT安全入门 → **第2讲：固件提取与软件漏洞挖掘** → 第3讲：固件漏洞挖掘实战 → **第4讲：无线电信号逆向与伪造** → 第5讲：固件二进制漏洞挖掘进阶 → 第6-9讲：专题深化 |
| **时间跨度** | 2018年10月 — 2019年 (多城市巡回落地) |
| **配套资源** | 免费邮寄IoT实体设备至高校、360 SRC漏洞奖励计划联动、黑客屋挑战题、黑客马拉松线下赛 |

> 关联课程体系：[[0w1club-iot-security-talent-training-program]]（0w1Club同类培训计划，含第5课预告与第4课作业展示） | [[iot-security-talent-training-program]]（第1-9课完整体系，含Chimay-Red实验环境搭建） | [[360bugcloud-vulnerability-response-platform]]（360BugCloud漏洞响应平台，支撑SRC奖励兑现）

---

## 第2讲：固件提取与软件漏洞挖掘 (2018-10-11)

> **讲师**：Chu  
> **授课时间**：2018年10月11日  
> **核心目标**：掌握固件多渠道获取、Binwalk解包实战、IoT漏洞挖掘与传统漏洞挖掘的核心差异、路由器实战漏洞挖掘全流程

### IoT设备攻击面与组成分析

IoT设备攻击面广泛，涵盖硬件、固件、通信协议、云端/APP、Web管理界面等多层面。与传统安全相比，IoT安全涉及面更广、架构更多（MIPS、ARM、PPC、X86等），对于初学者呈现「黑盒」状态，但通过系统化方法论可逐层剖析。

```mermaid
graph TD
    A[IoT设备攻击面] --> B[硬件层: UART/JTAG/SPI/I2C/芯片读取]
    A --> C[固件层: 文件系统/二进制/配置/证书]
    A --> D[无线通信: Sub-GHz/2.4GHz/5GHz/ZigBee/BLE/LoRa]
    A --> E[有线通信: 以太网/USB/串口]
    A --> F[Web/APP/云端: 管理界面/API/云平台]
    A --> G[供应链: 组件复用/第三方库/Bootloader]
```

### 固件获取四大渠道实战

| 获取渠道 | 典型场景 | 核心工具/方法 | 优势 | 局限 |
|----------|----------|---------------|------|------|
| **官方渠道下载** | 厂商官网固件升级页面、FTP服务器、CDN | 浏览器/爬虫/wget、FOFA/ZoomEye/360 Quake资产测绘定位下载链接 | 无需物理接触、版本完整、批量自动化 | 依赖厂商公开、加密固件需额外解密 |
| **存储芯片离线读取** | SPI Flash (Winbond 25Q系列)、NAND Flash、eMMC | **CH341A/RT809H编程器**、Bus Pirate、Shikra、flashrom、FT232H/FT2232H | 物理级获取、绕过一切软件保护、可获取完整镜像 | 需拆机、焊接/夹具、BGA芯片需植锡、风险较高 |
| **通讯串口交互** | UART Console、Bootloader交互、U-Boot打断进入Shell | USB转TTL (CP2102/CH340/FT232)、screen/minicom/PuTTY、波特率爆破 | 实时调试、可动态观察启动流程、获取Shell | 需找到焊盘/接口、部分设备关闭/加密、权限受限 |
| **硬件调试接口** | JTAG/SWD、ISP/ICSP、eJTAG | J-Link、ST-Link、OpenOCD、Bus Blaster、Segger、Black Magic Probe | 硬件级断点调试、寄存器/内存实时读写、裸机分析 | 接口常被锁死/熔断、需昂贵调试器、反调试保护 |

> 实战参考：[[ft232h-spi-flash-firmware-extraction]]（FT232H+flashrom SPI固件提取全流程） | [[nodemcu-esp8266-firmware-lua-tutorial]]（ESP8266固件刷入与Lua开发） | [[raspberry-pi-zero-w-badusb]]（树莓派Zero W硬件调试与BadUSB双路线）

### Binwalk固件解包实战核心技能

**Binwalk** 是IoT固件分析的「瑞士军刀」，集成文件系统识别、提取、熵分析、签名扫描、操作码搜索等功能。

#### 核心命令速查表

| 命令 | 说明 | 典型场景 |
|------|------|----------|
| `binwalk -Me firmware.bin` | **递归提取** (-M) 并 **自动解压** (-e) 所有已知文件系统/压缩格式 | 首选全自动提取、生成 `_firmware.bin.extracted/` 目录 |
| `binwalk -B firmware.bin` | 扫描 **常见操作码/指令序列** (如MIPS/ARM函数序言) | 定位二进制代码段、辅助确定架构、寻找加载地址 |
| `binwalk -E firmware.bin` | **熵分析** 可视化 (输出 PNG/原始数据) | 识别加密/压缩段、区分代码/数据/证书/密钥区域 |
| `binwalk -R "pattern" firmware.bin` | 正则搜索 **字符串/魔数/证书/密钥** | 快速定位证书、私钥、硬编码凭证、配置标记 |
| `binwalk --dd='.*' firmware.bin` | 根据文件类型 **自动提取所有嵌入文件** (需配合-e) | 深度提取嵌套固件、证书链、脚本、配置文件 |

#### 典型解包流程实战

```bash
# 1. 识别固件基本信息
file firmware.bin
binwalk firmware.bin

# 2. 全自动递归提取 (最常用)
binwalk -Me firmware.bin
# 输出目录: _firmware.bin.extracted/
# 结构: squashfs-root/ (根文件系统) | kernel/ | u-boot/ | certificates/ | ...

# 3. 手动处理未识别段落
dd if=firmware.bin of=unknown_part bs=1 skip=$OFFSET count=$SIZE
# 针对自定义压缩/加密: 结合逆向分析解压缩/解密脚本 (Python/C)

# 4. 文件系统挂载与分析
# squashfs: unsquashfs -d fs squashfs.img
# jffs2/yaffs2: 需模拟MTD设备挂载 (modprobe mtdblock/mtdram)
# ubifs: ubi_reader / jefferson 工具链
```

#### 进阶技巧：针对加密/自定义固件
- **加密固件识别**：熵值接近 8.0、无文件系统魔数、Binwalk 无有效签名
- **解密入口定位**：Bootloader/U-Boot 阶段解密函数 (AES/XOR/自定义) → 逆向还原算法/密钥
- **动态调试辅助**：QEMU 用户模式/系统模式运行固件 → GDB 断点在解密函数 → Dump 解密后内存镜像
- **工具链**：`firmware-mod-kit`、`fmk`、`sasquatch` (非标准squashfs)、`jefferson` (JFFS2) 、`ubi_reader` (UBIFS)

> 关联平台：[[firmwaretotal-iot-firmware-analysis-platform]]（360 FirmwareTotal自动化固件分析平台，支持大规模固件批量解包、组件识别、漏洞影响面评估） | [[iot-firmware-security-issue-taxonomy]]（IoT固件六大通用安全问题分类学）

### IoT漏洞挖掘 vs 传统漏洞挖掘：核心差异深度解析

| 维度 | 传统漏洞挖掘 (x86/x64 Linux/Windows) | IoT漏洞挖掘 (嵌入式设备) | 差异带来的挑战与机遇 |
|------|----------------------------------------|---------------------------|----------------------|
| **指令集架构** | x86/x64 占绝对主导，工具链极度成熟 (IDA/Ghidra/OD/x64dbg/WinDbg) | **MIPS (大/小端)、ARM (32/64)、PPC、ARC、Xtensa、RISC-V** 共存，工具链适配度参差不齐 | 需掌握多架构汇编、调用约定、栈帧布局；Ghidra/IDA 多架构支持好，但调试器生态弱 (QEMU+GDB为主) |
| **保护机制** | **ASLR/DEP/NX/Stack Canary/CFG/ACG/CET/Shadow Stack** 多层纵深防御，绕过难度高 | **普遍缺失**：无ASLR (固定加载地址)、无NX (栈可执行)、无Canary、无PIE、无RELRO、甚至无MMU (uClinux) | **利用门槛极低**：栈溢出直接跳Shellcode/ROP极简、命令注入无过滤、信息泄露随处可见；但也意味着防御加固空间巨大 |
| **运行环境** | 标准Linux/Windows用户态、丰富库函数、动态链接、进程隔离 | **裸机/RTOS (FreeRTOS/ThreadX/μC/OS) /精简Linux (uClinux/OpenWrt)**、静态链接多、BusyBox单二进制、多进程共享地址空间 | 静态分析需处理大量库函数内联/裁剪；动态调试依赖QEMU模拟全系统/用户模式，外设模拟不全 |
| **二进制特征** | ELF/PE标准格式、动态链接库分离、符号表常保留 (strip后仍有动态符号) | **ELF为主但高度定制**：uClibc/musl而非glibc、静态链接导致体积大、符号表常完全剥离、自定义段/加密段 | 符号恢复依赖FLIRT签名/函数识别/字符串交叉引用；BusyBox/applets 复用特征明显 |
| **漏洞类型分布** | 内存破坏 (UAF/Type Confusion/堆溢出) 占比高、逻辑漏洞次之 | **栈溢出、命令注入、路径遍历、未授权访问、弱口令、明文存储、证书硬编码** 等「低级」漏洞大量存在 | 经典技术 (ROP/Ret2libc/栈迁移) 依然高效；Fuzzing 需适配架构与外设；配置审计/固件静态扫描 ROI 极高 |
| **调试与利用开发** | 本地调试器附加、远程GDB Server、丰富Exploit模板 (pwntools/ROPgadget/one_gadget) | **QEMU用户模式 (-g) + GDB-multiarch** 为主、系统模式模拟整机、真机JTAG/UART调试、跨架构Shellcode编写 | 调试环境搭建是核心门槛：根文件系统库依赖解决、动态链接路径映射、端口映射、信号处理差异 |
| **补丁与验证** | 厂商发布补丁、包管理器更新、验证环境一致 | **厂商常不更新/EOL、用户不会升级、固件签名验证阻碍修改验证**、需重新打包烧写验证 | 漏洞生命周期极长、在野利用持续；验证需物理设备或高保真模拟；FirmwareTotal等平台可辅助影响面评估 |

> **核心结论**：IoT漏洞挖掘**不在于技术深度，而在于广度与工程化**——多架构适配、缺失保护下的利用稳健性、固件自动化处理管线、真机/高保真模拟验证环境搭建。掌握《逆向工程核心原理》中多架构汇编基础是前提。

### 路由器实战漏洞挖掘全流程复现 (以某路由器为例)

#### 步骤 1：固件获取与解包
```bash
# 官方下载
wget http://router.vendor.com/firmware/v1.2.3.bin
# 解包
binwalk -Me v1.2.3.bin
cd _v1.2.3.bin.extracted/squashfs-root
```

#### 步骤 2：攻击面枚举与入口点定位
```bash
# 1. Web管理界面分析
find . -name "*.cgi" -o -name "*.lua" -o -name "*.php" -o -name "*.asp" | head -20
# 2. 网络服务枚举
grep -r "listen\|bind\|socket" --include="*.conf" --include="*.ini" --include="*.sh" .
# 3. 危险函数搜索 (命令注入/栈溢出/格式化串)
grep -r "system\|popen\|execl\|strcpy\|sprintf\|printf" --include="*.c" --include="*.cpp" .
# 4. 认证/授权逻辑审计
grep -r "auth\|login\|session\|token\|password" --include="*.lua" --include="*.cgi" .
```

#### 步骤 3：二进制逆向重点目标
| 目标二进制 | 典型功能 | 审计重点 |
|------------|----------|----------|
| `httpd` / `boa` / `lighttpd` | Web服务器主程序 | CGI分发、请求解析、认证绕过、路径规范化 |
| `cgi-bin/*.cgi` | 具体业务处理 (如 `hedwig.cgi`、`ping.cgi`) | 参数获取、未过滤拼接命令、缓冲区边界检查 |
| `upnpd` / `miniupnpd` | UPnP服务 | SOAP解析、NewInternalClient等参数长度校验 |
| `tr069_client` / `cwmpd` | TR-069管理 | XML解析、参数设置、命令执行接口 |
| `dnsmasq` / `hostapd` / `wpa_supplicant` | 网络协议栈 | 解析逻辑、缓冲区处理、认证绕过 |

#### 步骤 4：动态调试环境搭建 (QEMU + GDB)
```bash
# 1. 复制 qemu-mips-static 到根文件系统 (用户模式调试)
cp $(which qemu-mips-static) ./squashfs-root/
# 2. 解决动态链接库路径
export LD_LIBRARY_PATH=./squashfs-root/lib:./squashfs-root/usr/lib
# 3. 启动 GDB Server (目标: hedwig.cgi)
qemu-mips-static -g 1234 ./squashfs-root/usr/bin/hedwig.cgi
# 4. 另一终端连接
gdb-multiarch ./squashfs-root/usr/bin/hedwig.cgi
(gdb) target remote localhost:1234
(gdb) set solib-search-path ./squashfs-root/lib
(gdb) set architecture mips:3000  # 或 mips:isa32r2 等
```

#### 步骤 5：漏洞触发与利用开发
- **命令注入类**：构造恶意参数 (如 `ping 127.0.0.1; telnetd -l /bin/sh -p 2323 &`) → Burp Suite/HTTPie 发送 → 验证 Shell 反弹
- **栈溢出类**：确定偏移 → 搜索 ROP Gadget (ROPgadget/ROPper) → 构造 ROP 链调用 `system("/bin/sh")` 或 `mprotect` + Shellcode → 编写 Pwntools/Python Exploit
- **认证绕过类**：分析会话管理/Token生成/密码比对逻辑 → 寻找硬编码凭证/默认密钥/逻辑缺陷

#### 步骤 6：远程验证与 360 SRC 提交
```bash
# 本地验证通过后，在授权范围内远程验证
python3 exploit.py 192.168.1.1
# 获取 Shell 后收集证据: 版本信息、进程列表、文件系统快照
# 提交至 360 SRC: https://sec.360.cn
# 按漏洞等级兑换奖励 (高危漏洞单个可达万元级，计划期间享5倍奖金)
```

> 实战案例库：[[chimay-red-vulnerability-analysis]]（MIPS/x86双架构固件漏洞实战，含IDA/radare2/gdb/gef/pwndbg工具链完整环境搭建） | [[stack-overflow-fundamentals-tutorial]]（栈溢出原理、EBP/ESP/EIP、ROP链构造入门） | [[rop-linux-x86-beginner-tutorial]]（Linux x86 ROP入门，原理可迁移至MIPS） | [[buuctf-pwn-writeup-collection]]（栈溢出/ROP/ret2libc/堆利用等实战Writeup集合） | [[360-src-dragon-boat-festival-2023]]（360 SRC奖励机制与节日运营活动参考）

### 360 SRC 奖励机制与人才激励

| 奖励维度 | 标准规则 | 培养计划加成 |
|----------|----------|--------------|
| **漏洞等级定价** | 低危 100-500元 / 中危 500-2000元 / 高危 2000-10000元 / 严重 10000-50000元+ | **全周期 5 倍奖金** (高危单个可达 5 万元级) |
| **首发/独家奖励** | 首发额外 20% / 独家额外 50% | 叠加计算 |
| **黑客马拉松专项** | 线下赛 48 小时实时评分、去重、确认 | 现金奖励 + 证书 + 360周边 + 人气奖 (360手机+路由器套装) |
| **黑客屋挑战题** | 2 道高难度附加题，首解奖 360安全路由 | 赛后延长接受挑战 (网盘链接: `https://yunpan.360.cn/surl_yHcrf4DyU58` 提取码: `7171`) |
| **人才画像评估** | 无 | 48小时实战表现 → 五维画像 (挖掘能力/工具链/协作/抗压/文档) → 深度培养/实习/入职推荐 |

> 关联页面：[[360bugcloud-vulnerability-response-platform]]（360BugCloud漏洞响应平台，支撑SRC奖励兑现与漏洞全生命周期管理） | [[security-team-hc-planning-work-quantification]]（安全团队HC规划与工作量化，参考人才画像评估体系）

---

## 第4讲：无线电信号逆向与伪造 (2018-12-20) —— 摘要与关联

> **讲师**：曾颖涛 (UnicornTeam无线安全研究员)  
> **核心产出**：标准化五步法、硬件选型表、CC1101自制全流程、便携审计平台工程化设计、攻防矩阵  
> **线下配套**：2018-11-30 成都站黑客马拉松 (48小时、6款实物靶场、10支战队、全程直播)

> 详细教学大纲、硬件参数表、寄存器配置、CC1101驱动代码、便携平台架构设计、黑客马拉松完整赛制见 **核心详情页**：[[360-iot-security-talent-training-program]] (现有页面已深度沉淀第4讲全内容)

### 关键知识点速览 (避免重复，建立索引)

| 模块 | 核心内容 | 关联实战页 |
|------|----------|------------|
| **SDR硬件选型** | 电视棒入门 → **HackRF One核心** → LimeSDR/bladeRF进阶 → Ubertooth One蓝牙专用 → **CC1101低成本自制** | [[0w1club-hardware-atlas]] (社团设备清单含HackRF/Ubertooth/Proxmark3) |
| **信号逆向五步法** | 频段确认/IQ捕获 → 调制识别 → 协议逆向 → 攻击验证 → 报告输出 | [[wireless-signal-reverse-engineering-iot]] (标准化方法论全景) |
| **CC1101自制** | SPI接线/寄存器配置/SmartRF Studio → 中断/轮询双模式解码 → 重放/伪造/暴力破解闭环 | [[badusb-hid-attack-arduino-leonardo]] (HID攻击原理与双平台对比，可迁移至CC1101触发) |
| **便携审计平台** | ESP32-S3主控 + CC1101/nRF52840/RC522 + Web前端 + 攻击模块库 + 插件系统 | [[raspberry-pi-zero-w-badusb]] (树莓派Zero W双技术路线：P4wnP1/USB Gadget) |
| **攻防矩阵** | 嗅探/重放/伪造/干扰/暴力破解/侧信道/固件漏洞 → 四位一体防御 (加密/认证/新鲜性/抗干扰) | [[iot-firmware-backdoor-detection-analysis]] (固件后门检测与无线配置关联) |
| **第3讲作业展示** | CVE-2018-17068/5767/5367 复现全流程 (固件解包→IDA/Ghidra→QEMU+GDB→ROP/命令注入) | [[chimay-red-vulnerability-analysis]] (第9课Chimay-Red双架构实战，工具链复用) |
| **成都站黑客马拉松** | 48小时实战、6款360智能硬件、5倍奖金、黑客屋附加题、人气投票、锦鲤抽奖 | [[360-netlab-fiber-router-zero-day-botnet-exploitation]] (实战漏洞挖掘产出的僵尸网络关联分析) |

---

## 第3讲优秀作业展示：三枚关键漏洞复现标准化框架

> **学员**：厦门理工学院 - 南溟同学  
> **导师点评**：独立完成环境搭建、认真完成漏洞复现、分析与利用，并尝试对公网受影响主机进行测试  
> **导师建议**：MIPS 反编译目前尚无相对完美的解决方案，建议还是多学习汇编知识，对以后的成长很有帮助

### 漏洞对比速览表

| CVE编号 | 影响组件 | 漏洞类型 | 严重度 | 典型设备 | 利用条件 | 核心利用链 |
|---------|----------|----------|--------|----------|----------|------------|
| **CVE-2018-17068** | GPON/EPON光猫Web界面 | **命令注入** (ping/traceroute参数未过滤) | Critical (9.8) | 多款光纤路由器/光猫 | 无需认证/低权限 | `; telnetd -l /bin/sh -p 2323 &` → 反弹Shell |
| **CVE-2018-5767** | D-Link DIR-8xx `hedwig.cgi` | **栈缓冲区溢出** (POST参数无长度检查strcpy) | Critical (9.8) | DIR-816L/825/842/882/895L等 | 无需认证、LAN/WAN可达 | ROP调用 `system("/bin/sh")` → 远程Root Shell |
| **CVE-2016-5367** | Netgear R7000等 `httpd` UPnP处理 | **栈缓冲区溢出** (SOAP `NewInternalClient` strcpy) | Critical (9.8) | R7000/R6400/R6300v2/R6250/R6100等 | 启用UPnP(默认开启)、LAN侧 | 栈可执行直接跳Shellcode / ROP调用 `system()` |

### 标准化复现流程 (以 CVE-2018-5767 为例)

#### 固件获取与解包
```bash
wget http://ftp.dlink.com/.../DIR816L_FW_v1.06.bin
binwalk -Me DIR816L_FW_v1.06.bin
ls _DIR816L_FW_v1.06.bin.extracted/squashfs-root/
```

#### 目标二进制定位与静态分析
```bash
find . -name "hedwig.cgi"
file hedwig.cgi  # ELF 32-bit LSB executable, MIPS, MIPS32 rel2 version 1
# IDA Pro / Ghidra 打开
# 关键函数：处理登录POST、strcpy调用点、栈帧布局
# 交叉引用：strings "username" "password" "login" → 定位处理逻辑
```

#### 漏洞根因还原 (伪代码)
```c
void handle_login(char *post_data) {
    char username[64], password[64];
    sscanf(post_data, "username=%[^&]&password=%s", username, password); // 无长度限制
    char buf[128];
    strcpy(buf, username);    // 溢出点1: username覆盖buf(128) + fp(4) + ra(4) = 136字节控制$ra
    strcpy(buf + 64, password); // 溢出点2: password可控更多
}
```

#### QEMU动态调试环境
```bash
cp $(which qemu-mips-static) ./squashfs-root/
export LD_LIBRARY_PATH=./squashfs-root/lib:./squashfs-root/usr/lib
qemu-mips-static -g 1234 ./squashfs-root/usr/bin/hedwig.cgi
# GDB连接
gdb-multiarch ./squashfs-root/usr/bin/hedwig.cgi
(gdb) target remote localhost:1234
(gdb) set solib-search-path ./squashfs-root/lib
(gdb) b *0x0040xxxx  # strcpy后/函数返回前
```

#### 保护机制检测
```bash
checksec --file=./squashfs-root/usr/bin/hedwig.cgi
# 典型输出: NX启用、ASLR部分(PIE否)、Canary否、RELRO Partial
# MIPS 32位 ASLR熵低(通常8-10bit)，可暴力破解或信息泄露绕过
```

#### Exploit开发 (ROP链)
```python
from pwn import *
context.arch = 'mips'; context.endian = 'big'
elf = ELF('./hedwig.cgi')
libc = ELF('./squashfs-root/lib/libc.so.0')  # 或 uclibc

offset = 132  # username覆盖$ra
# ROPgadget搜索: lw $ra, offset($sp); jr $ra / move $t9, $v0; jalr $t9
# 信息泄露绕过ASLR (如有) → 构造Payload → 发送HTTP POST
```

#### 远程验证与公网测试 (授权前提)
```bash
python3 exploit.py 192.168.1.1
# 使用 zoomeye/fofa/360quake 资产测绘定位目标 (合法授权范围内)
```

> 交叉参考：[[360-netlab-fiber-router-zero-day-botnet-exploitation]] (CVE-2018-17068在野利用完整攻击链分析) | [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] (ARM栈溢出/UAF/堆利用对比) | [[d3ctf-2021-d3dev-qemu-escape-writeup]] (QEMU逃逸进阶)

---

## 成都站黑客马拉松线下实战全景 (2018-11-30)

| 维度 | 详情 |
|------|------|
| **活动名称** | 360 SRC 黑客马拉松 · 成都站 · IoT漏洞挖掘大奖赛 |
| **时间地点** | 2018-11-30 18:00 — 12-02 19:00 (48小时) / 成都东方广场假日酒店 |
| **参赛规模** | 9所高校、10支战队 (从计划参与高校选拔) |
| **靶场环境** | 6款360智能硬件实物设备、真实固件、真实网络环境 |
| **赛制核心** | 48小时不间断漏洞挖掘、实时提交评审、专家实时评分去重确认 |
| **奖励体系** | **5倍漏洞奖金** + 团队排名奖 + **黑客屋首解奖(360安全路由)** + **人气王奖(每人360手机+路由器)** + **最红锦鲤(3499元产品大礼包)** |
| **特设环节** | **黑客屋附加题** (2道高难度IoT挑战题，本届无战队夺取附加分) |
| **同步直播** | 48小时不间断全程直播，公众实时观摩攻防过程 |
| **成果沉淀** | 多枚真实高危漏洞 (RCE/认证绕过/信息泄露) → 产品安全迭代 → 漏洞案例库 → 教学成果验证 → 运营SOP标准化 |

> 赛事意义：**「线下实战先行，线上方法论沉淀后发」**，形成「实战发现问题 → 理论总结方法 → 工程化固化工具」正向循环，检验第1-3讲教学转化率，反哺第4讲及后续课程内容调整。

---

## 知识关联图谱与延伸学习路径

### 核心依赖知识页 (已存在)
| 知识页 | 关联点 | 学习价值 |
|--------|--------|----------|
| [[0w1club-iot-security-talent-training-program]] | 0w1Club同类培训体系对比 | 跨社区课程设计差异、作业展示互补 |
| [[iot-security-talent-training-program]] | 第1-9课完整体系 | Chimay-Red实验环境、咕咕机打印安全等进阶内容 |
| [[wireless-signal-reverse-engineering-iot]] | 无线信号逆向标准化五步法 | 方法论深度、SDR选型、协议逆向、攻击验证 |
| [[0w1club-hardware-atlas]] | 社团硬件设备清单与租借 | HackRF/Ubertooth/树莓派/Proxmark3获取路径 |
| [[raspberry-pi-zero-w-badusb]] | 便携平台主控备选方案 | 树莓派Zero W + P4wnP1/USB Gadget HID双路线 |
| [[chimay-red-vulnerability-analysis]] | 第3/9课固件漏洞实战 | MIPS/x86双架构、QEMU调试、IDA/radare2/gdb工具链 |
| [[stack-overflow-fundamentals-tutorial]] / [[rop-linux-x86-beginner-tutorial]] | 栈溢出/ROP基础 | 漏洞利用开发核心技能、可迁移至MIPS/ARM |
| [[buuctf-pwn-writeup-collection]] | PWN实战Writeup集合 | 栈溢出/ROP/ret2libc/堆利用等技术巩固 |
| [[firmwaretotal-iot-firmware-analysis-platform]] | 360固件自动化分析平台 | 固件获取→漏洞挖掘→无线配置提取工程化支撑 |
| [[iot-firmware-security-issue-taxonomy]] | IoT固件六大安全问题分类 | 系统性理解固件层面无线相关漏洞成因 |

### 推荐延伸学习路径

#### 路径 A：无线安全研究员 (深度技术)
1. 夯实基础：完成五步法实操 10+ 种协议 (PT2262 → nRF24L01 → ZigBee → 滚动码 → LoRa → WiFi 802.11)
2. 硬件工程化：自制 **便携审计平台 v2.0** (集成 HackRF/CC1101/nRF52840/RC522/ESP32-S3、PCB打板、外壳设计、固件开发)
3. 协议逆向进阶：攻克 **私有滚动码** (KeeLoq变种/HCS加密/厂商自定义)、**ZigBee/Thread/Matter安全模式**、**LoRaWAN Join过程**、**WiFi 802.11w/PMF绕过**
4. 漏洞挖掘：**射频芯片驱动/协议栈Fuzzing** (AFL++ QEMU模式+真机插桩)、**侧信道分析** (功耗/电磁/故障注入)、**基带固件逆向** (高通/联发科/展锐基带)
5. 红队落地：**物理渗透套件** (便携平台+BadUSB+RFID克隆+社工工具包)、**近场攻击实战** (红队演练/HVV/授权渗透测试)

#### 路径 B：IoT固件/漏洞研究员 (固件+无线双栖)
1. 固件逆向精通：[[chimay-red-vulnerability-analysis]] 全流程 → [[iot-security-talent-training-program]] 第7/9课 → [[d3ctf-2021-d3dev-qemu-escape-writeup]] (QEMU逃逸)
2. 无线配置提取：从固件中静态提取 **射频寄存器配置、同步字、加密密钥、频跳序列**、动态调试验证
3. 跨域联动：固件漏洞(RCE) → 植入无线攻击模块(CC1101/HackRF控制) → 实现 **有线入口+无线横向** 组合攻击链
4. 自动化平台：集成 **FirmwareTotal + SDR自动化扫描 + 协议解码器 + PoC生成** 的端到端漏洞挖掘管线

#### 路径 C：安全工程师/红队实战 (工程化落地)
1. 工具链集成：将便携平台、CC1101脚本、HackRF命令封装为 **红队工具箱模块** (Cobalt Strike BOF/Aggressor Script/Sliver扩展/自定义C2插件)
2. 攻击标准化：建立 **无线攻击SOP** (侦察→建模→武器化→投递→利用→持久化→清理)、**证据留存规范**
3. 蓝队对抗：部署 **RF入侵检测** (USRP/HackRF监听异常发射、频谱基线偏差告警)、**蜜罐设备** (模拟脆弱协议诱捕攻击者)、**物理层溯源** (TDOA定向、发射器指纹识别)

---

## 关键要点回顾

1. **固件获取四渠道互补**：官方下载(批量) + 芯片读取(物理级) + 串口交互(动态) + 调试接口(硬件级)，工具链标准化 (CH341A/Bus Pirate/FT232H/J-Link/QEMU)
2. **Binwalk是核心生产力工具**：`-Me` 全自动提取、`-B` 指令扫描、`-E` 熵分析、`-R` 正则搜索，配合 `firmware-mod-kit`/`sasquatch`/`jefferson` 处理非标准格式
3. **IoT漏洞挖掘核心差异 = 多架构 + 缺保护 + 静态链接 + 定制环境** → 利用门槛低、自动化ROI高、调试环境搭建是核心门槛、**汇编阅读能力是核心竞争力** (导师建议)
4. **路由器实战流程标准化**：固件解包 → 攻击面枚举 → 危险函数/逻辑审计 → 二进制逆向重点目标 → QEMU+GDB动态调试 → Exploit开发 → 360 SRC提交 (5倍奖金)
5. **CC1101是低成本Sub-GHz研究神器**：10-20元、SPI配置寄存器、硬件包处理(同步字/CRC/白化)、GPIO波形/中断双模式解码、可集成进便携平台
6. **便携审计平台 = MCU + 多射频前端 + WiFi AP + Web前端**，工程化落地是能力跃迁关键 (ESP32-S3主控、模块化插件架构、PWA离线缓存)
7. **无线安全风险四大核心**：嗅探/重放/伪造/干扰，防御需「加密+认证+新鲜性+抗干扰」四位一体
8. **第3课漏洞复现标准化框架**：固件解包 → IDA/Ghidra静态分析 → QEMU+GDB动态调试 → ROP/命令注入利用开发 → 远程验证
9. **黑客马拉松 = 选拔+培养+沉淀+复制闭环**：48小时实战、真实靶场、专家实时评审、五维人才画像、漏洞案例库、运营SOP
10. **跨课程知识迁移**：固件逆向辅助协议还原、硬件调试复用于射频前端带板、利用开发技能迁移至攻击工具链
11. **合规底线**：所有攻击研究、公网测试、工具开发**必须在授权范围内**，遵守《网络安全法》《计算机信息网络国际联网安全保护管理办法》等法规

---

## 交叉引用导航

- **同系列核心页面**：[[0w1club-iot-security-talent-training-program]] | [[iot-security-talent-training-program]] | [[360-iot-security-talent-training-program]] (第4讲深度页)
- **固件提取与分析工具链**：[[ft232h-spi-flash-firmware-extraction]] | [[firmwaretotal-iot-firmware-analysis-platform]] | [[iot-firmware-security-issue-taxonomy]] | [[iot-firmware-backdoor-detection-analysis]]
- **二进制漏洞利用技能树**：[[stack-overflow-fundamentals-tutorial]] | [[rop-linux-x86-beginner-tutorial]] | [[chimay-red-vulnerability-analysis]] | [[buuctf-pwn-writeup-collection]] | [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]]
- **无线信号逆向与硬件生态**：[[wireless-signal-reverse-engineering-iot]] | [[0w1club-hardware-atlas]] | [[raspberry-pi-zero-w-badusb]] | [[badusb-hid-attack-arduino-leonardo]] | [[ble-packet-capture-comparison]] | [[nrf-sniffer-ble-setup-guide]]
- **360 IoT 实战案例库**：[[360-netlab-fiber-router-zero-day-botnet-exploitation]] | [[draytek-vigor-zero-day-command-injection-analysis]] | [[360-src-dragon-boat-festival-2023]] | [[360bugcloud-vulnerability-response-platform]]
- **红蓝对抗与工程化落地**：[[redteam-hw-opsec-guidelines]] | [[cobalt-strike-external-c2-smb-beacon]] | [[internal-network-pivoting-techniques]] | [[security-team-hc-planning-work-quantification]]

---

> 本页面基于 360安全应急响应中心微信公众号归档文章《IoT安全人才培养 · 第二课课程回顾》(2018-10-11) 及既有页面《360 IoT安全人才培养计划 · 第4讲“无线电信号逆向与伪造”详细教学大纲与实战沉淀》结构化融合沉淀，整合第2讲固件提取多渠道获取、Binwalk解包实战、IoT与传统漏洞挖掘差异、路由器实战漏洞挖掘流程及360 SRC奖励机制，第4讲无线电五步法/硬件选型/CC1101自制/便携平台工程化，第3讲优秀作业三枚CVE复现标准化框架，成都站黑客马拉松线下实战全景，旨在构建可检索、可关联、可复用的 IoT 安全人才培养知识库核心节点。

## 来源

- [360安全应急响应中心-201408-202303_162](../sources/360安全应急响应中心-201408-202303_162.md)
