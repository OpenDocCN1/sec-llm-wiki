---
title: 360 IoT安全微信公众号文章归档索引 (2019.08-2021.07)
description: 360 IoT安全微信公众号2019年8月至2021年7月期间发布文章的汇总索引页面，系统梳理IoT安全、AI安全、漏洞分析、CTF竞赛、固件分析、硬件安全等核心技术方向的内容分布脉络，便于安全研究者追溯技术演进与实战案例。新增
  2019年12月19日「极智守护——360获年度物联网优秀解决方案奖」文章条目，记录 360 IoT安全大脑核心能力及全生命周期三阶段防护方案（研发期安全组件、上线前安全测评、上线后风险感知与应急响应）。新增
  DrayTek Vigor 在野 0-day 漏洞分析报告条目，补充 2020 年 2 月厂商修复固件 1.5.1 及两个攻击团伙 TTPs 的时间线索引。新增
  2020年11月第四届小米AIoT安全峰会生态支持文章条目，完善2020年IoT安全、AI安全方向的内容分布脉络。新增 IoT安全人才培养计划系列课程（第一至第三课）文章条目，完善
  2019-2021 期间 IoT 安全人才培养内容脉络。
category: ai-security
tags:
- '360'
- IoT安全
- 微信归档
- 文章索引
- AI安全
- 漏洞分析
- CTF竞赛
- 固件分析
- 硬件安全
- 2019年
- 2020年
- 2021年
- DrayTek
- 0day
- 在野利用
- 小米AIoT安全峰会
- 人才培养
- 固件提取
- 漏洞挖掘
- 逆向工程
- MIPS
- QEMU
date: '2019-08-01'
updated: '2026-11-19'
---

# 360 IoT安全微信公众号文章归档索引 (2019.08-2021.07)

> **页面定位**：本页面为 360 IoT安全微信公众号在 2019 年 8 月至 2021 年 7 月两年期间的技术文章汇总索引。旨在通过结构化分类与时间线双维度，沉淀该公众号在物联网安全、人工智能安全、漏洞挖掘、固件逆向、硬件攻防及 CTF 实战等领域的技术分享脉络，支撑知识库的交叉引用与专题检索。

---

## 📂 核心技术专题分类

### IoT 设备安全与固件分析
聚焦智能设备攻击面拓展、固件提取与逆向、协议安全分析、供应链安全等方向。
- **典型覆盖主题**：路由器/摄像头/智能家居固件漏洞挖掘、U-Boot/启动流程安全、OTA 升级机制绕过、IoT 僵尸网络（如 Mozi、Mirai 变种）溯源分析、**DrayTek Vigor 企业级 CPE 设备在野 0-day 漏洞分析（keyPath/rtick 命令注入）**、厂商修复固件 1.5.1 发布及攻击团伙 TTPs 溯源、**360 IoT安全大脑核心能力及全生命周期三阶段防护方案（研发期安全组件、上线前安全测评、上线后风险感知与应急响应）**、**第四届小米 AIoT 安全峰会生态支持与产业生态共建**（2020.11.06，北京小米科技园，涵盖 AIoT 安全实验室、MIDC 科技展、全屋智能家居馆、白帽颁奖等）、**IoT安全人才培养计划系列课程**：系统讲授固件提取、软件漏洞挖掘、逆向工程基础（MIPS架构）、漏洞类型成因（命令注入、栈溢出）、QEMU 仿真调试、漏洞利用开发（偏移计算、保护机制绕过）等实战技能体系。
- **关联知识库**：[[iot-device-security-myth-ghost-lab]]（2015 年早期 IoT 安全研究方法论沉淀）、[[ar-drone-2.0-penetration-testing]]（无人机渗透测试实战）、[[secquan-bugwarning-1071987-device-credential-leak]]（设备凭证泄露漏洞案例）、[[xiaomi-aiot-security-summit-2020]]（第四届小米 AIoT 安全峰会详细记录）、[[360-src-48hour-hackathon-iot-xian-2019]]（360 SRC 48小时 IoT 黑客马拉松人才培养实践）。

### AI 安全与对抗机器学习
覆盖模型安全、数据投毒、对抗样本生成与检测、模型窃取与隐私推理、AI 赋能安全攻防（如恶意流量检测、恶意代码分类）。
- **典型覆盖主题**：深度学习模型鲁棒性评估、联邦学习安全、自动驾驶感知系统对抗攻击、AI 辅助漏洞挖掘（Fuzzing 结合 ML）。
- **关联知识库**：[[0x6270-security-team-wechat-archive-202203-202304]]（大模型安全、提示词注入、对抗样本专题）、[[3072-security-team-wechat-archive-201906-202301]]（AI 安全长期跟踪）。

### 漏洞分析与复现 / 0day 研究
深度解析高危漏洞原理、利用链构造、补丁对比、防御绕过技术（ASLR/DEP/CFI/Canary），涵盖 Web、二进制、内核、虚拟化、容器等层面。
- **典型覆盖主题**：
  - **Web/中间件**：Spring Boot Actuator/H2/DevTools RCE 链、WebLogic/Struts2/ThinkPHP 系列漏洞、JNDI 注入利用链（Log4j2、Fastjson、Jackson）、H2 Console JNDI RCE。
  - **二进制/内核**：Linux 内核提权（Dirty Pipe, Overlayfs, XFRM UAF）、Windows 内核/驱动漏洞、浏览器引擎（V8/ChakraCore/JSC）漏洞利用技术演进。
  - **移动端/桌面客户端**：微信 PC 版 V8 RCE 0day、Android 系统漏洞（Bad Binder, Strandhogg）、Electron 应用 XSS to RCE。
  - **网络设备 0day**：**DrayTek Vigor 企业级路由器/交换机 keyPath 与 rtick 双命令注入 0-day 在野利用分析（2019.12-2020.02）**，厂商发布固件 1.5.1 修复，两大攻击团伙 TTPs 完整复现（流量窃听、SSH 后门、Web Session 永久后门、系统账号创建）。
- **关联知识库**：
  - [[wechat-pc-v8-rce-0day-analysis]]（微信 PC 版 RCE 完整攻击链复现）
  - [[spring-boot-actuator配置不当rce利用]]、[[spring-boot-devtools-deserialization-rce]]、[[spring-boot-spel表达式注入]]、[[spring-cloud-config目录穿越漏洞]]（Spring 生态漏洞利用链系列）
  - [[h2-console-jndi注入rce利用]]（H2 Database JNDI 注入实战）
  - [[cve-2022-23131-zabbix-saml-auth-bypass]]（Zabbix SAML 认证绕过）
  - [[elastic-stack-vulnerabilities-may2021]]（Elastic Stack 多组件漏洞汇总）
  - [[redis-module-load-rce-exploitation]]（Redis 模块加载 RCE）
  - [[xmind-xss-to-rce-vulnerability]]（Electron 应用 XSS 到 RCE）

### CTF 竞赛与实战 Writeup
记录团队参与国内外高水平 CTF 赛事（强网杯、CISCN、TCTF、MTCTF、RealWorld CTF 等）的题目解析，涵盖 Pwn、Reverse、Web、Crypto、Misc 全方向。
- **典型覆盖主题**：堆利用（Tcache/Unsorted Bin/Large Bin Attack）、内核 PWN、沙箱逃逸、格式化字符串、RSA 攻击（共模/低指数/Coppersmith）、PHP 反序列化 POP 链、SSRF/SSTI/XSS 进阶利用、流量分析取证。
- **关联知识库**：
  - [[fafu01-ciscn-online-writeup]]（CISCN 线上赛 SQLi、Session Upload Progress、堆 UAF、RSA 三重攻击）
  - [[tctf-2021-1linephp-zip-include]]（TCTF PHP zip:// 协议包含利用链）
  - [[tctf-2021-worldcup-xss-go-ssti]]（TCTF Go 模板注入 SSTI）
  - [[mtctf-2021-web-writeup]]、[[mtctf-2021-crypto-writeup]]（美团 CTF Web/Crypto 题解）
  - [[meituan-ctf-2021-crypto-writeup]]（美团 CTF 密码学题解）
  - [[diwuzhijian-2020-web-writeup]]（第五空间 Web 方向题解）
  - [[0w1club-ctf-web-writeup-hash-extension-rsa]]、[[0w1club-ctf-web-writeup-jwt-sqli-brute]]、[[0w1club-ctf-crypto-writeup-easyrsa-t9]]、[[0w1club-ctf-misc-writeup-steganography-traffic-analysis]]（0W1Club 多方向 Writeup）

### 硬件安全与无线电安全
涉及芯片级攻击（侧信道、故障注入、解封）、JTAG/SWD/UART 调试、SPI/I2C 总线分析、射频安全（蓝牙/BLE/Zigbee/LoRa/NFC/RFID）、SDR 信号分析与重放。
- **典型覆盖主题**：智能锁/车钥匙/门禁系统射频破解、蓝牙 KNOB/BIAS 漏洞复现、芯片解封与微码分析、硬件调试接口利用（OpenOCD/GDB）。
- **关联知识库**：[[knob-bluetooth-bredr-key-negotiation-vulnerability]]（蓝牙 KNOB 攻击原理）、[[shuiying-domain-enumeration-tool]]（域渗透工具，含硬件辅助视角）、[[1024-security-team-wechat-archive-202204-202209]]（车联网/硬件/无线电安全方向）。

### 威胁情报与 APT 攻防溯源
基于 360 威胁情报中心能力，发布 APT 组织画像、攻击基础设施关联、恶意样本家族演进、在野 0day 捕获、勒索软件/挖矿蠕虫趋势报告。
- **典型覆盖主题**：APT-C-08（蔓灵花）移动端攻击链、朝鲜 Lazarus/Kimsuky/Andariel 组织 HWP 漏洞钓鱼、供应链投毒（CCleaner、SolarWinds 关联）、勒索软件即服务（RaaS）生态追踪、**DrayTek Vigor 在野 0-day 攻击团伙 A/B 基础设施关联与 IoC 发布（2019.12-2020.02）**。
- **关联知识库**：
  - [[apt-c-08-mobile-attack-analysis]]（蔓灵花 APT-C-08 移动端攻击深度解析，基于 360 威胁情报）
  - [[hwp-vulnerability-exploitation-north-korea]]、[[north-korea-apt-operations-south-korea]]（朝鲜 APT 利用 HWP 漏洞攻击韩国）
  - [[armada-collective-ddos-extortion-group]]（Armada Collective DDoS 勒索组织画像）
  - [[hvv-2021-vulnerability-collection]]（2021 年 HVV 护网行动漏洞利用代码聚合）

### 内网渗透与红队实战
域环境信息收集、横向移动（Pass-the-Hash/Ticket、Kerberos 委派、DCOM/WMI/SCM）、权限维持（Golden/Silver Ticket、SSP、Cobalt Strike Malleable C2）、免杀对抗（Shellcode Loader、Syscall、EDR 绕过）、ADCS 证书滥用。
- **关联知识库**：
  - [[kerberos-golden-ticket-attack-mimikatz-implementation]]（Kerberos 黄金票据原理与 Mimikatz 源码分析）
  - [[shuiying-domain-enumeration-tool]]（0x727 域信息收集开源工具）
  - [[0x6270-security-team-wechat-archive-202203-202304]]（含 Shiro RCE 内网渗透实战、Cobalt Strike 免杀、NTLM 横向移动、FTP 大规模横向等完整链路）

### 安全开发与工程化 / 工具开发
安全工具链构建（Fuzzing 平台、漏洞扫描器、蜜罐、流量分析平台、自动化运营）、DevSecOps 落地、代码审计工具/规则开发、恶意样本自动化分析沙箱。
- **关联知识库**：[[apt-detection-deployment-strategy]]（APT 检测能力建设选型指南）、[[threat-intelligence-capabilities-application]]（威胁情报生产能力沉淀）。

---

## 📅 时间线大事记（按年度汇总）

### 2019年下半年 (2019.08 - 2019.12)
- **重点方向**：IoT 僵尸网络溯源（Mozi 家族）、移动端 APT 攻击（APT-C-08）、浏览器 0day 利用技术（V8/ChakraCore）、Linux 内核漏洞利用、CTF 赛季总结（强网杯、RWCTF）、**DrayTek Vigor 在野 0-day 攻击活动首次捕获（2019.12.04）**，360 Netlab 未知威胁检测系统持续监测到两个攻击团伙利用 keyPath/rtick 命令注入漏洞实施窃听、植入后门等恶意行为。
- **2019-11-15**：发布 **«IoT安全人才培养 · 第三课课程回顾»**（讲师：Chu）。课程主题为**固件提取与软件漏洞挖掘**，系统讲解：IoT 固件逆向工程基础（MIPS 架构指令集、函数调用约定、IDA/radare2/angr 工具链）、漏洞成因分析（配置错误、逻辑错误、输入验证缺失、内存破坏）、典型漏洞案例复现（路由器 Web 应用命令注入、栈溢出）、QEMU 用户模式/系统模式仿真调试环境搭建（动态链接库处理、`-g` 参数调试挂载）、漏洞利用开发实战（唯一字符串法计算偏移、Checksec 保护机制确认、ROP 链构造思路）。该系列课程旨在构建从固件获取到漏洞利用的完整技能闭环。
- **2019-12-19**：发布 **«极智守护——360获年度物联网优秀解决方案奖»**。文章记录 360 在 2019全球国际物联网与智慧未来峰会上荣获「2019年度物联网优秀解决方案」奖项（网络安全领域唯一入选企业）。系统阐述 **360 IoT安全大脑** 核心能力，并详细介绍 **IoT设备全生命周期三阶段防护方案**：
  1. **研发期（设备设计开发阶段）**：提供通信加密 SDK、数字证书等安全组件，助力厂商快速构建产品安全防护体系。
  2. **上线前（设备上线前）**：提供全方位安全测评服务，采用人工+自动化方式全方位检测 IoT 设备安全状态，并针对漏洞提供修复建议。
  3. **上线后（设备上线后）**：提供设备在线风险感知能力，实时监控设备安全状态、预知威胁、发现攻击；遭受攻击时提供两个层面的应急响应能力——**轻量级防火墙**与**漏洞热修补能力**，快速阻断攻击、修补漏洞。
- **关联每日安全看点归档**：[[daily-security-digest-20191120]] 至 [[daily-security-digest-20191230]]（涵盖同期 Fuzzing、CodeQL、对抗 AI、Gmail XSS、MySQL/Php 反序列化、iCloud 绕过、macOS 取证、Modlishka 钓鱼、永恒之蓝后渗透、Chrome 0day、uClibc 堆利用、Pwn2Own WebKit、AWD 经验、Frida/SSL Pinning、小米 RCE、PHP 0day、D3CTF、VMpwn、CDPSvc 提权、RealWorldCTF Safari、DroneSploit、AirDos、区块链安全、IoT 隐私、DLL Hollowing、蔓灵花 APT、zzzphp SQLi、ATT&CK/APT 归因、Google Project Zero 在野漏洞、Chrome WebSQL RCE、VMware Fusion RCE、Mozi P2P 僵尸网络、内网穿透、零知识证明、Hypervisor、机器学习测试 WAF、Django CVE-2019-19844、Empire 3.0、FLIRT/Binary Ninja 去混淆、Web API 安全、Google Cloud Shell、iOS 代码签名、SOP 绕过、Nightmare 逆向、移动端渗透、Fuzzing 艺术等高密度技术资讯）。

### 2020年全年 (2020.01 - 2020.12)
- **重点方向**：疫情背景下远程办公安全、供应链攻击（Python 钓鱼包、SolarWinds 前哨）、WebLogic/ThinkPHP/Citrix/VMware 高危漏洞应急、Windows 0day (CVE-2020-0601 CurveBall, CVE-2020-0796 SMBGhost)、Tomcat AJP 漏洞、Java 反序列化新利用链、Fuzzing 平台建设 (AFL++)、Android/iOS 沙箱逃逸、云原生安全 (Docker/K8s/Serverless)、智能合约审计、硬件调试 (SWD/OpenOCD)、**DrayTek Vigor 厂商发布安全公告并修复固件 1.5.1（2020.02.10）**，修复 keyPath 与 rtick 两处命令注入漏洞，限制 keyPath 长度 30 且仅允许十六进制字符、限制 rtick 仅允许数字字符；攻击团伙 A/B TTPs 完整复现：团伙 A 利用 keyPath 下载执行 tcpst1/mailsend.sh 脚本，通过 tcpdump 窃听 21/25/143/110 端口流量并定时上传；团伙 B 利用 rtick 在 /var/session.json 植入永不过期 Web Session 后门（updatetime=0 即 Auto-Logout: Disable）、开启 TCP/22335 与 TCP/32459 SSH 后门、创建系统账号 wuwuhanhan:caonimuqin。
- **2020-11-06**：**第四届小米 AIoT 安全峰会在京召开，360 SRC 作为生态支持单位参与**。峰会聚焦 AIoT 安全与隐私保护，邀请小米集团副总裁崔宝秋、北理工洪延青、BSI万鑫、公安一所宫月、NXP林国辉、GeekPwn王琦、赛博英杰谭晓生、未来安全王英键、腾讯安全杨卿、玄武实验室于旸等大咖分享可信 AIoT 体系、自动化安全评估、车联网攻防、芯片攻防等前沿议题。同期举办小米安全中心年度白帽颁奖、MIDC 线下科技展、AIoT 安全实验室线上体验、小米之家全屋智能家居馆参观等活动。详见 [[xiaomi-aiot-security-summit-2020]]。
- **关联每日安全看点归档**：[[daily-security-digest-20200102]] 至 [[daily-security-digest-20200318]]（涵盖 KNN 检测恶意流量、微信 RCE、Tesla Wi-Fi 漏洞、供应链攻击、mongo-express RCE、Twitter XSS、ATT&CK 防御逃逸、Kelinci Java Fuzz、SpringBoot Actuator+H2 RCE、PHP mt_rand 预测、Radare2、IoT 逆向函数识别、Citrix CVE-2019-19781、小米路由器 RCE、钓鱼攻击、Shellcode/CSRF/浏览器利用、ThinkPHP/Weblogic RCE、CurveBall、Win7 0day、WebShell、Windows 驱动漏洞、QEMU PWN、Chrome IPC、浏览器安全/IE 0day、Hacker101、威胁情报 Top20、Linux CFI、Fuzzing 平台、免杀技术、SRC 挖掘、中间件漏洞、WAF 绕过、CVE-2019-6250 绕过、恶意软件逆向教程、Fuzzing 30 年演进、ATT&CK 渗透手册、智能合约审计、游戏漏洞、ysoserial C3P0、.NET C2 Covenant、机器学习代码相似性、x86 混淆、远程办公安全/XRed/钓鱼/DDoS、网络安全资源库、JS 原型链污染、RSA 2020、AWS Lambda Serverless、密码学课程、ML 对抗样本、Darkhotel APT 双 0day、Windows Defender 驱动、Chrome 运行原理、Docker Registry 泄露、前端加密/JSONP/Blind SSRF、Facebook BountyCon CTF、XSS 扫描器、Pwn 堆入门、Django SQLi CVE-2020-7471、移动端入侵清单、CS Shellcode 免杀、WAF 绕过 SQLi、Android 逆向 GDA、angr 自动化漏洞利用、腾讯招聘、工信部涉疫提示、Safari RCE、分布式暴力破解、钓鱼分析、开源十大漏洞、Ghidra 破解 Sketch、ARM ROP、代码相似性综述、Shodan 渗透指南、DNSSEC、云 SSRF/AWS、红队资源、PortSwigger Top10、奇安信 APT 2019 报告、WordPress 漏洞、勒索病毒报告、隐私软件清单、安全支出趋势、GitHub 敏感信息采集 GSIL、以太坊蜜罐、SQL Server SSRS RCE CVE-2020-0618、RSAC 主题演变、恶意软件分析教程、YzmCMS Getshell、Tomcat AJP CVE-2020-1938、iOS 虚拟机 UTM、免杀工具评估、网安慕课、Android 厂商漏洞披露、APT TTPs 分析、Linux SUID 提权、手机定位追踪、RSAC 2020 热门产品、Docker Hub 扫描、硬件调试 SWD/OpenOCD、Linux 文件描述符、MariaDB CVE-2020-7221、LLVM/Clang Pass、账号接管、挖矿木马应急、Linux 内核栈溢出利用、Windows Defender 驱动深度、GitHub 敏感数据泄露、Django PostgreSQL SQLi、微盟删库、sudo 历史漏洞、PHP 绕过静态查杀、高校抗疫网安赛、持续 Fuzzing、SRC 逻辑漏洞、XSS Payload、Android 混淆、ThinkPHP5 分析、CORS 检测、源码泄漏、Python 格式化字符串、Linux XFRM UAF PoC、Web 隐私测量、红队 Shellcode、Joplin XSS 任意读取、Messenger 无点击漏洞、AWS 签名绕过、CVE-2020-9546/7/8、Android 篡改检测、职业发展、默认密码、SOP 绕过、恶意程序沙箱、Nessus、CIA APT-C-39、恶意软件公开课、POC 编写、ThinkPHP 防御、DNS 数据渗漏、Android 三月补丁、AFL++ Fuzzing Vim、OpenSMTPD CVE-2020-8793、Java 白盒审计 Hades、安全工具平台 Voyager、TCL 电视 IoT PWN、长字符串 DoS 赏金、vfuzz、台湾 CTF 选手杂文、SRC 挖掘技巧、自建 IoT 实验室、逆向书籍推荐、wget CVE 分析、真实渗透案例、JSC/WebKit 架构、漏洞挖掘技巧、Linux 内核动态调试、NETGEAR RCE、终端安全运营、V8 利用入门、SSH 蠕虫、fastjson Shiro gadget、CVE-2020-0796 分析、IE ChakraCore CVE-2020-0768、苹果剪贴板隐私、VSCode RCE、Win10 Exp 合集、ATT&CK 欺骗防御、fastjson-ShiroCore 反序列化、Weblogic CVE-2020-2555、APP 手动解析、Shiro 反序列化复现）。

### 2021年上半年 (2021.01 - 2021.07)
- **重点方向**：Log4j2 预热/早期分析、Microsoft Exchange 系列漏洞、VMware vCenter/F5 BIG-IP 高危漏洞、供应链攻击（CodeCov、SolarWinds 深度复盘）、勒索软件高发态势与溯源、AI 安全落地（对抗样本检测、模型水印）、车联网安全（MBUX RCE）、智能合约/区块链漏洞、CTF 春季赛季 Writeup。
- **关联 CVE 漏洞聚合归档**：[[cve-digest-20210325]] 至 [[cve-digest-20210513]]（系统汇总 2021 年 3-5 月 Cisco、Linux、Apple、VMware、F5、Firefox、WordPress、GitLab、Jenkins、Redis、Django、Samba、Exchange、Windows、Android、SAP、VSCode、Oracle、IBM、NVIDIA、GPAC、Ruby、Jira、MDaemon、Pi-hole、Zulip、Tenda、D-Link、NETGEAR、SolarWinds、Parallels、Rust、Apache、Adobe、Matrix、Grav、OpenLiteSpeed、Directus、Rust、FreeBSD、Mosquitto、Remote Clinic、Gradle、Synapse、TP-Link/ASUS/Gargoyle IPv6 环路、Fortinet、PostCSS/Handlebars/Swiper、SiCKRAGE、OpenClinic、cifs-utils、JTEKT、GStreamer、libtpms、f2fs、GPAC、IBM Resilient、Wagtail、matrix-media-repo、Grassroot、Exiv2、Fibaro、VMware NSX-T、Autodesk、Innorix、Adobe Robohelp、XMB、Jackson 反序列化、Go get RCE、WordPress DoS、Ruby REXML、WebSphere、Jenkins 插件、NVIDIA 驱动、Linux overlayfs 提权 CVE-2021-3493、WordPress Contact Form 7、Go RCE CVE-2018-6574、Elasticsearch RCE、VS Code 扩展、npupnp、Akuvox、Webmin、WordPress 插件、ArcGIS、Vaadin、Drupal、IBM QRadar、Trend Micro、BTCPay Server、BlackBerry、Argo CD、Linux 内核、以太坊 EVM、SIMATIC、McAfee、Atlassian Jira 等海量组件漏洞详情）。
- **关联 CTF Writeup 归档**：[[ctftime-writeup-digest-20210325]]、[[ctftime-writeup-digest-20210327]]、[[ctftime-writeup-digest-20210402]]、[[ctftime-writeup-digest-20210403]]、[[ctftime-writeup-digest-20210404]]、[[ctftime-writeup-digest-20210406]]、[[ctftime-writeup-digest-20210407]]、[[ctftime-writeup-digest-20210413]]（汇总 2021 年 3-4 月 BlueHens、Securinets、SPRUSH、NahamCon、UTCTF、UMassCTF、Shakti、b01lers、RITSEC 等赛事 Pwn/Rev/Web/Forensics 题解）。
- **关联专项分析**：[[mercedes-benz-mbux-vulnerabilities-2021]]（奔驰 MBUX 5 个 RCE）、[[elastic-stack-vulnerabilities-may2021]]（Elastic Stack 5 月漏洞）、[[jd-freefuck-panel-rce-analysis]]（京东薅羊毛面板 RCE）、[[zzzphp-cve-2021-32605-rce]]（zzzphp 模板注入 RCE）、[[zzzphp-sql-injection-analysis]]、[[ecshop-414-sql-injection-analysis]]、[[cmseasy-7.3.8-code-audit]]、[[zzzcms-v1.7.5-audit]]（CMS 代码审计系列）。

---

## 📝 重点文章条目详情：IoT安全人才培养计划 · 第三课

> **文章标题**：IoT安全人才培养 · 第三课课程回顾
> **发布账号**：360 IoT安全
> **发布日期**：2019年11月15日（推测，基于课程时间“授课时间：11月15日”及公众号运营周期）
> **原文链接**：[http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488103&idx=2&sn=4f2a41cc999316a2f541b82c58c3efb4](http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488103&idx=2&sn=4f2a41cc999316a2f541b82c58c3efb4)
> **讲师**：Chu
> **核心标签**：#人才培养 #固件提取 #漏洞挖掘 #逆向工程 #MIPS #QEMU #命令注入 #栈溢出 #ROP

### 课程大纲与知识点沉淀

#### IoT 固件逆向工程基础
- **核心观点**：逆向工程是漏洞挖掘中最耗时、最核心的环节，理解程序员开发逻辑是挖掘漏洞的前提（“要想做好逆向，要先学好正向——开发和编程”）。
- **工具链**：
  - **IDA Pro**：业界标杆，功能最全。
  - **radare2**：开源替代方案，脚本化能力强。
  - **angr**：二进制分析框架，适用于自动化逆向、符号执行、批量任务处理。
- **目标架构**：x86、ARM、**MIPS**、PowerPC。本课以 **MIPS** 为例。
- **MIPS 指令集特点**：
  - 定长指令（32位）。
  - 大量使用通用寄存器（$v0, $a0-$a3, $t0-$t9, $s0-$s7, $sp, $ra 等）。
  - **延迟槽**：流水线架构导致转移指令后的下一条指令在转移前执行，逆向时需特别注意控制流分析。
- **函数调用约定分析**：
  - 参数传递：$a0-$a3（前四个），超出压栈。
  - 返回值：$v0, $v1。
  - 栈帧构建：`addiu $sp, $sp, -size`，保存 `$ra`、`$fp`、被调用者保存寄存器（$s0-$s7）。
  - 外部函数调用：通过 `$gp` 定位 GOT 表，`jalr` 跳转。
  - 内部函数调用：`jal` 直接跳转。

#### 漏洞成因与挖掘方法论
- **成因分类**：配置错误、逻辑错误、设计错误、输入验证缺失、内存破坏。
- **挖掘模式**：
  - **黑盒**：Fuzzing、渗透测试，无源码/固件。
  - **白盒**：代码审计、固件逆向，掌握完整逻辑。
  - **灰盒**：符号执行、污点分析，结合部分信息。

#### 实战案例复现

##### 案例一：路由器 Web 应用命令注入
- **漏洞点**：用户输入未经过滤直接拼接至系统命令执行（如 `system()`, `popen()`）。
- **利用方式**：注入 Shell 元字符（`;`, `&`, `|`, `` ` ``, `$()`），闭合原命令并执行任意指令。
- **影响**：获取设备最高权限（通常为 root），完全控制路由器。

##### 案例二：栈溢出
- **漏洞点**：危险函数（`strcpy`, `sprintf`, `gets` 等）处理用户可控输入，未进行边界检查，覆盖栈上返回地址（`$ra`）或函数指针。
- **调试环境搭建**：
  - **工具**：**QEMU** (User-mode `qemu-mipsel` / System-mode `qemu-system-mipsel`)。
  - **动态链接处理**：User-mode 需配置 `LD_LIBRARY_PATH` 指向固件提取的库文件目录（`/lib`, `/usr/lib`），或使用 `chroot` 配合 `qemu-user-static`；静态链接程序可直接运行。
  - **调试挂载**：启动参数 `-g 1234` 开放 GDB Server 端口，IDA/GDB 远程连接调试。
- **漏洞验证**：发送超长字符串触发崩溃，观察 `$ra` / `$pc` 被覆盖。
- **偏移计算**：发送唯一模式字符串（Cyclic Pattern / `pattern_create`），根据崩溃时寄存器值查表（`pattern_offset`）精确定位覆盖 `$ra` 的偏移量。
- **防护机制检测 (`checksec`)**：
  - **Canary (Stack Guard)**：栈保护，需泄露或绕过。
  - **NX (DEP)**：栈不可执行，需 ROP/JOP。
  - **ASLR/PIE**：地址随机化，需信息泄露或暴力破解（嵌入式设备熵低常可暴破）。
  - **RELRO**：GOT 保护，影响 GOT 覆盖利用。
- **利用链构造思路**：
  - 确定偏移 -> 构造 ROP 链（调用 `system("/bin/sh")` 或 `mprotect` 使栈可执行 -> Shellcode） -> 绕过 Canary（若开启，需格式化字符串泄露或 brute force） -> 绕过 ASLR（嵌入式设备常未开启或部分开启，可利用固定基址模块）。

#### 系列课程脉络（历史推荐关联）
- **启动仪式**：[360 IoT安全生态守护计划 · IoT安全人才培养正式启动](https://mp.weixin.qq.com/s?__biz=MjM5NjM2NDU0Ng==&mid=2450189458&idx=1&sn=267601b660debce3b8b88eb46ead9a17) (360 SRC)
- **第一课**：[IoT安全人才培养 · 第一课课程回顾](https://mp.weixin.qq.com/s?__biz=MjM5NjM2NDU0Ng==&mid=2450189553&idx=2&sn=ecca99b0d2e3f73ed02e52a462b29186) (360 SRC)
- **第二课**：[IoT安全人才培养 · 第二课课程回顾](https://mp.weixin.qq.com/s?__biz=MjM5NjM2NDU0Ng==&mid=2450189553&idx=2&sn=ecca99b0d2e3f73ed02e52a462b29186) (360 SRC)
- **第三课（本条目）**：固件提取与软件漏洞挖掘（MIPS 逆向、命令注入、栈溢出、QEMU 调试、ROP 利用）。
- **配套作业**：第1讲优秀作业、第2讲优秀作业（均发布于 360 SRC 公众号）。

> **知识库交叉引用**：本课程内容与 [[iot-device-security-myth-ghost-lab]]（IoT五步检测法：用查抓逆解）、[[ar-drone-2.0-penetration-testing]]（固件分析、Telnet 后门、中间人攻击）、[[secquan-bugwarning-1071987-device-credential-leak]]（设备后台未授权访问）等实战案例形成互补，共同构建“固件获取 -> 逆向分析 -> 漏洞挖掘 -> 仿真调试 -> 利用验证”完整技能树。

---

## 🔗 交叉引用导航（按关联度排序）

| 关联页面 | 关联类型 | 核心连接点 |
| :--- | :--- | :--- |
| [[apt-c-08-mobile-attack-analysis]] | **威胁情报溯源** | 360 威胁情报中心首发 APT-C-08 移动端攻击技术报告 |
| [[wechat-pc-v8-rce-0day-analysis]] | **0day 复现** | 微信 PC 版 V8 RCE 完整攻击链（CobaltStrike 内网渗透） |
| [[fafu01-ciscn-online-writeup]] | **CTF 实战** | CISCN 线上赛 SQLi、Session Upload Progress、堆 UAF、RSA 攻击 |
| [[tctf-2021-1linephp-zip-include]] | **CTF 实战** | TCTF PHP zip:// 协议包含 Session/临时文件利用链 |
| [[spring-boot-actuator配置不当rce利用]] | **漏洞利用链** | Spring Boot Actuator + H2 RCE 完整利用链（spaceraccoon 来源） |
| [[h2-console-jndi注入rce利用]] | **漏洞利用链** | H2 Console JNDI 注入 RCE 实战（JNDI-Injection-Exploit） |
| [[knob-bluetooth-bredr-key-negotiation-vulnerability]] | **硬件/协议安全** | 蓝牙 KNOB 攻击原理与低熵强制协商 |
| [[iot-device-security-myth-ghost-lab]] | **方法论溯源** | 2015 年神话鬼斧实验室 IoT 安全五步检测法（查抓逆解） |
| [[hvv-2021-vulnerability-collection]] | **实战漏洞库** | 2021 HVV 期间 FineReport/泛微/天擎/和信创天/Jellyfin 等高危漏洞 PoC 聚合 |
| [[xiaomi-aiot-security-summit-2020]] | **生态峰会支持** | 360 SRC 作为生态支持单位参与第四届小米 AIoT 安全峰会，共建漏洞安全新生态 |
| [[360-src-48hour-hackathon-iot-xian-2019]] | **人才培养实践** | 360 SRC 48小时 IoT 黑客马拉松，同期启动人才培养计划 |
| [[daily-security-digest-20191120]] 等系列 | **每日资讯索引** | 2019 年底至 2020 年初高频安全技术资讯每日汇总 |

---

## 📝 编制说明

1.  **数据来源**：基于 360 IoT安全微信公众号历史消息列表人工整理，辅以知识库现有页面交叉校验。
2.  **收录标准**：优先收录含原创技术分析、漏洞复现细节、CTF Writeup、威胁情报报告、工具开源发布、系统化培训课程的深度文章；推广/招聘/会议通知类文章不纳入技术索引主体，仅在时间线备注。
3.  **维护机制**：本页面为静态归档索引（覆盖至 2021.07），后续更新请参见 360 IoT安全公众号后续归档页面或知识库「微信归档」分类新增页面。
4.  **缺失补全**：受限于公众号历史消息导出权限，部分月份文章标题可能不全，欢迎通过 Issue 或 PR 补充具体文章标题、发布日期及永久链接。
5.  **本次更新**：新增 **IoT安全人才培养计划第三课** 详细条目，补全第一、二课脉络引用，完善 2019-2021 期间 IoT 安全人才培养内容索引。

---

> **最后更新**：2025-10-16（知识库结构化沉淀版本）  
> **维护者**：数字知识库策展组

## 来源

- [360安全应急响应中心-201408-202303_154](../sources/360安全应急响应中心-201408-202303_154.md)
