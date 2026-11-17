---
title: Woobuntu 开源中文白帽桌面系统详细指南：安装部署、核心设计理念、十大特性清单与 Docker 加载 Kali 替代方案
description: 系统沉淀 Woobuntu 2015 年首个面向中文白帽社区的开源安全桌面发行版完整档案，涵盖详细安装指南、核心设计理念、十大特性清单、Docker
  加载 Kali 替代方案及乌云社区协作机制，补充首版 Beta 公测公告的工程化落地细节。
category: program-analysis
tags:
- Woobuntu
- 白帽桌面系统
- Xubuntu
- Ubuntu 15.10
- Metasploit
- BeEF
- Arachni
- MITMF
- Aircrack-ng
- Wifite
- Hostapd-wpe
- 乌云社区
- 301在路上
- lxj616
- 安全工具集成
- 渗透测试环境
- 历史版本
date: 2015-11-21
updated: '2026-11-17'
---
## 概述

**Woobuntu**（乌云白帽桌面系统）是国内首个面向中文白帽社区定制的开源安全测试桌面发行版，基于 **Ubuntu 15.10 (Wily Werewolf)** 构建，由乌云白帽子 **lxj616** 主导开发，于 **2015 年 11 月下旬** 通过 **301在路上** 微信公众号向 **乌云社区** 发布。

本页面整合首版发布公告与后续安装指南，系统记录：核心设计理念（解决 Kali 中文痛点、保留 Ubuntu 易用性）、十大特性清单、完整工具集成清单、Docker 加载 Kali 替代方案、乌云社区协作机制，为首个面向中文白帽社区的开源安全桌面发行版建立完整档案基线。

> 交叉引用：[[woobuntu-security-distribution-guide]] 记录了首版 Beta 公测发布公告的历史背景、原始工具集与分发细节；[[301-zai-lushang-wechat-archive-201508-202208]] 收录了 301在路上 微信归档中该文章的索引条目。

---

## 核心设计理念：从痛点出发的工程化取舍

### 0x00 直面 Kali Linux 的中文用户痛点

作者 lxj616 列举了六大 Kali 实战阻碍点，直接驱动 Woobuntu 的诞生：

| 痛点编号 | 具体表现 | 对白帽子的影响 |
|----------|----------|----------------|
| 1 | 安装选中文后无中文输入法，终端需敲 `cd 桌面` | 日常操作摩擦极大 |
| 2 | 默认 root 登录导致 Chrome、VLC 无法运行 | 主流工具不可用，需额外折腾 |
| 3 | 无 Office 套件，截图/代码无法直接写入文档 | 报告撰写流程断裂 |
| 4 | 缺失 linux-headers，VirtualBox 增强功能装不上 | 虚拟化环境集成失败 |
| 5 | 官方软件源下载速度极慢 | 依赖安装/更新效率低下 |
| 6 | 复制国内源需增强工具包，陷入“先有鸡还是先有蛋”死循环 | 环境引导极其困难 |

> 核心洞察：**Kali 面向国际专业渗透测试人员，预设 root 权限、精简桌面、英语环境；中国白帽子需要“开箱即用的中文桌面 + 完整工具链 + 上游软件源活性”。**

### 0x01 直面 Ubuntu 的安全研究痛点

| 痛点编号 | 具体表现 | 对安全研究的影响 |
|----------|----------|------------------|
| 1 | Unity 桌面全局 Dash 反直觉，菜单缺失 | 命令行依赖度高的研究者体验差 |
| 2 | 预装大量非安全垃圾软件 | 系统臃肿、攻击面扩大 |
| 3 | 核心工具（如 msfconsole）缺失，手动部署繁琐 | 环境准备成本过高 |

### 0x03 Woobuntu 的理想：最小化定制成本的“可编程发行版”

> **“既然人们对系统‘预装软件’褒贬不一，为何不给出一个干净系统 + 简单可修改的自动化安装脚本，让各人取所需？能力强的白帽子真正想要的，是‘可自定义预装软件、定制过程极简、脚本可分享’的操作系统。”**

五大设计目标：

1. **完全开源**：提供文档教导如何注释掉不需要的工具（行首加 `#`）
2. **自动化构建镜像**：仅 MySQL 密码等极少交互需手动设置，提供预编译镜像供参考
3. **中文白帽强化初始化**：输入法、编码、字体、终端预设全链路优化
4. **海量安全工具集成 + 自动化初始化配置**：含 Android/OpenWrt 编译环境免配置编译 WooyunWifi、Woophone 代码
5. **仍是一个 Ubuntu**：支持双系统、虚拟机、U 盘启动、滚动升级、Steam 娱乐、二次构建自定义镜像

---

## 十大特性清单（0x04 官方摘录与结构化补充）

| 序号 | 特性 | 详细说明 | 交叉引用 |
|------|------|----------|----------|
| **1** | **核心安全工具预装 + 图形化启动器** | Wine QQ、Chromium、Metasploit Community、BeEF、Burp Suite、edb-debugger、无线破解全家桶（Aircrack-ng 套件）、Top 100/1000/10000 字典，多数 GUI 工具集成应用菜单启动器 | [[metasploit-framework-basics-tutorial]], [[0x727-cobalt-strike-aggressor-script-toolkit]], [[0w1club-week2-wifi-hijacking-arp-spoofing]], [[wifi-security-bypass-techniques]] |
| **2** | **海量常用安全工具 + 开发环境免配置** | sqlmap、nmap、arachni 等（详见源码），Android/OpenWrt 编译环境开箱即用，直接 `make menuconfig` | [[android-shelling-unshelling-techniques]], [[ft232h-spi-flash-firmware-extraction]], [[nodemcu-esp8266-firmware-lua-tutorial]] |
| **3** | **中文交互深度优化** | 取消“桌面”文件夹（免 `cd 桌面`）、Vim 轻度配置、Terminal 预设色彩/快捷键、文泉驿微米黑字体、locale/输入法全链路修正 | [[0w1club-week2-wifi-hijacking-arp-spoofing]], [[cookie-security-fundamentals]] |
| **4** | **Firefox 安全插件预装 + 随上游更新** | 集成编码转换、XSS 测试、请求篡改等插件，随 Ubuntu 软件源自动更新 | [[woobuntu-security-distribution-guide#Firefox-预装安全插件]] |
| **5** | **restricted-extras + 中文输入法集成进安装包** | 避免安装时下载海量包卡顿；懒人可跳过下载，勤快者等待更新版本 | — |
| **6** | **LAMP 组件预下载未安装** | php5、mysql-server、php5-mysql 离线包就绪，联网/不联网均可按需安装 | — |
| **7** | **Wooyun 生态编译环境零配置** | WooyunWifi (OpenWrt)、Woophone (CM 12.1) 源码编译环境预置，源码包后续提供（约 27 GB） | [[0w1club-hardware-atlas]], [[can-bus-reverse-engineering-icsim-tutorial]] |
| **8** | **保持 Ubuntu 原生兼容性** | 直接 `apt upgrade`、装 Steam 玩 Dota2、用 Woobuntu 脚本再构建自定义镜像 | [[docker-container-security-fundamentals]], [[frp内网渗透应用]] |
| **9** | **多形态启动支持** | 光盘/U 盘/虚拟机/乌云手机 USB 伪造光驱启动 | [[0w1club-hardware-atlas]] |
| **10** | **脚本级定制专属镜像** | 修改安装脚本 → 生成个人专属 ISO（“妈妈，我有自己的操作系统了”） | [[security-study-group-methodology]] |

> 官方注：“只是列举关键特性，其他特性请阅读源代码，因为不是所有特性都能公开说。”

---

## 完整工具集成清单（按功能域分类）

### Web 安全测试套件

| 工具/组件 | 版本/形态 | 集成细节 | 交叉引用 |
|-----------|-----------|----------|----------|
| **Firefox** | Ubuntu 源最新 | 预装 Hackbar、Firebug、Tamper Data、User-Agent Switcher、Wappalyzer 等安全插件 | [[woobuntu-security-distribution-guide#Firefox-预装安全插件]] |
| **Chromium** | Ubuntu 源最新 | 配合 Burp 代理证书预导入 | — |
| **Burp Suite** | Community/Pro 预装 | Java 运行环境就绪，代理端口 8080 预配置 | [[0x727-cobalt-strike-aggressor-script-toolkit]] |
| **sqlmap** | GitHub 最新 | 命令行直接可用，含 tamper 脚本全集 | [[sqlmap-comprehensive-guide]], [[sqlmap-api-automation]] |
| **Arachni** | Ruby Gem 预装 | Web 漏洞扫描器，支持分布式扫描 | — |
| **BeEF** | GitHub 最新 | 浏览器利用框架，预配置 Hook 页面 | [[0x727-cobalt-strike-aggressor-script-toolkit]] |

### 重量级利用与后渗透框架

| 框架 | 版本策略 | 备注 | 交叉引用 |
|------|----------|------|----------|
| **Metasploit Framework** | Community 版预装（含 `msfconsole`/`msfvenom`） | PostgreSQL 数据库自动初始化，`msfdb init` 已执行 | [[metasploit-framework-basics-tutorial]], [[internal-network-pivoting-techniques]] |
| **MITMF** | GitHub 最新 | 中间人攻击自动化：ARP/DNS/HTTP 注入、SSLstrip、BeEF 注入 | [[0w1club-week2-wifi-hijacking-arp-spoofing]], [[ettercap-arp-mitm-practical-guide]] |
| **BDF** | 内部/辅助工具 | 配合扫描器-Exploit-中间人链路（公告未展开） | — |

### 无线安全与破解工具集

| 工具/组件 | 类别 | 关键能力 | 交叉引用 |
|-----------|------|----------|----------|
| **Aircrack-ng 套件** | 无线破解核心 | `airmon-ng`/`airodump-ng`/`aireplay-ng`/`aircrack-ng` 全家桶 | [[0w1club-week2-wifi-hijacking-arp-spoofing]], [[wifi-security-bypass-techniques]] |
| **Wifite** | 自动化破解脚本 | Python 编写，集成 WEP/WPA/WPS 多模式攻击 | [[wifi-security-bypass-techniques]] |
| **Seclists 字典** | 密码字典集合 | Top 100/1000/10000 常用弱口令 | [[credential-stuffing-password-hygiene]] |
| **Hostapd-wpe** | 无线钓鱼/邪恶双生 | 支持 PEAP/MSCHAPv2/EAP-TTLS 企业级认证钓鱼 | [[wifi-security-bypass-techniques]], [[badusb-hid-attack-arduino-leonardo]] |

### 移动/嵌入式编译环境

| 环境 | 用途 | 状态说明 | 交叉引用 |
|------|------|----------|----------|
| **Android 编译环境** | AOSP/ROM 编译、固件分析 | 源码约 27 GB，因百度云限制未预装源码，环境工具链就绪 | [[android-shelling-unshelling-techniques]], [[game-reverse-engineering-course-materials]] |
| **OpenWrt 编译环境** | 路由器固件定制、IoT 设备分析 | 直接解压源码即可 `make menuconfig` | [[ft232h-spi-flash-firmware-extraction]], [[can-bus-reverse-engineering-icsim-tutorial]] |

### 系统级优化与开发工具

| 组件 | 优化内容 | 交叉引用 |
|------|----------|----------|
| **桌面环境** | Xfce (Xubuntu 默认)，轻量、低内存占用 | [[0w1club-week8-raspberry-pi-training]] |
| **终端** | 预设色彩主题、快捷键、透明度、滚动缓冲区 | — |
| **Vim** | 语法高亮、行号、缩进、编码修正轻度配置 | — |
| **字体** | 文泉驿微米黑等中文字体全套 | — |
| **输入法** | fcitx + 谷歌拼音/搜狗拼音预装配置 | — |
| **编译工具链** | build-essential、git、python3-pip、golang、rustc 等 | [[zig-cc-cross-compilation-guide]] |

---

## Docker 加载 Kali 替代方案（0x05 官方技术路线）

> **“因为 Ubuntu 是 Linux，所以你可以用 Docker 来加载 Kali，比虚拟机效率高多了。尽管 Woobuntu 已集成大量安全工具，如果你就是喜欢 Kali，用 Ubuntu+Docker 比 Windows+虚拟机更省资源。”**

### 技术原理与优势对比

| 维度 | Windows + VMware/VirtualBox 跑 Kali | Ubuntu (Woobuntu) + Docker 跑 Kali |
|------|--------------------------------------|-----------------------------------|
| **资源开销** | 完整 Guest OS 内核、内存固定分配、磁盘预占用 | 共享宿主内核、内存按需分配、分层存储极致精简 |
| **启动速度** | 分钟级（BIOS/GRUB/系统初始化） | 秒级（容器即进程） |
| **工具复用** | 宿主/客体工具链隔离，文件传输需共享目录/网络 | 宿主直接挂载卷、网络命名空间可共享、二进制可直接调用 |
| **快照/回滚** | VM 快照巨大、创建慢 | Docker 镜像分层、Commit 极快、Registry 分发标准化 |
| **网络模式** | NAT/桥接/Host-only 受限 | host/bridge/macvlan/none 灵活，配合 `frp`/`goproxy` 无缝内网穿透 | [[frp内网渗透应用]], [[http-proxy-tunneling-goproxy-netsh]], [[pystinger-socks4-proxy-webshell-pivoting]] |

### 实战部署示例

```bash
# 1. 安装 Docker (Woobuntu 已预装 docker.io，若无则)
sudo apt update && sudo apt install -y docker.io
sudo systemctl enable --now docker

# 2. 拉取官方 Kali 镜像 (滚动更新)
docker pull kalilinux/kali-rolling

# 3. 交互式启动，挂载宿主工具目录、共享网络
docker run -it --rm \
  --network host \
  -v /opt/tools:/opt/tools \
  -v /home/user/work:/work \
  kalilinux/kali-rolling /bin/bash

# 4. 容器内即可直接使用 msfconsole、sqlmap、nmap 等工具
#    宿主 Woobuntu 的 metasploit-framework 与容器内 Kali 工具可互补
```

### 进阶：自定义 Kali 工具镜像 (Dockerfile)

```dockerfile
FROM kalilinux/kali-rolling
LABEL maintainer="woobuntu@wooyun.org"

# 安装额外工具
RUN apt update && apt install -y --no-install-recommends \
    bloodhound \
    crackmapexec \
    impacket-scripts \
    && rm -rf /var/lib/apt/lists/*

# 复用宿主 Metasploit 数据库 (通过卷挂载 /root/.msf4)
WORKDIR /work
ENTRYPOINT ["/bin/bash"]
```

> 交叉引用：[[docker-container-security-fundamentals]] 记录 Docker/K8s 安全机制、容器逃逸、集群渗透；[[cobalt-strike-external-c2-smb-beacon]] 涉及容器化 C2 基础设施部署。

---

## 乌云社区协作机制（0x07 官方运营模式）

### 社区支持三大支柱

| 支柱 | 具体机制 | 目的 |
|------|----------|------|
| **讨论反馈** | 乌云 Wiki 专题页：`http://wiki.wooyun.org/wooyun:woobuntu` | 沉淀技术讨论、收集 Bug/Feature Request |
| **代码共建** | GitHub 托管源码，鼓励 Fork → 修改安装脚本 → Pull Request | “想增加工具或调整配置，直接发 PR” |
| **缺陷上报** | GitHub Issues 或乌云社区发帖 | 透明化缺陷管理、社区协同修复 |

### 社交裂变分发策略（首版 Beta）

| 环节 | 机制 | 效果 |
|------|------|------|
| **获取入口** | 微信公众号回复关键词 `镜像下载` | 限定乌云关注用户，沉淀私域流量 |
| **传播条件** | 需转发文章至朋友圈 | 社交裂变扩大社区影响力 |
| **完整性校验** | 公告直接给出 SHA256: `f6fa95f893b28f4fa3e59059b39ba68c` | 防篡改、确保镜像完整性 |
| **源码获取** | 同一入口获取 GitHub 地址 | 开源透明、鼓励二次开发 |

### 开源共建邀请原文

> “想必各路 Linux 大神一定对预装的工具不尽满意，您可以直接获取 Woobuntu 的构建代码，从中删除您不喜欢的安全工具配置、亦或者增加您想要的功能，再或者直接从中复制您想要的工具在自己的系统中安装。  
> Woobuntu 完全免费、开源，如果您支持我们的项目，可以在 Github 上提交代码，或者直接在社区内发帖讨论，我们会根据您的体验优化 Woobuntu 的设计。”

---

## 游戏与娱乐体验（0x06 官方实测建议）

| 场景 | 推荐方案 | 资源建议 |
|------|----------|----------|
| **大型游戏 (Dota2/CS:GO 等)** | 保留 Windows 分区，重启切换 | 双系统方案最稳 |
| **轻度娱乐/测试** | Woobuntu 虚拟机 (VMware/VirtualBox) | 分配 2GB 内存即可流畅运行 Xfce + 多数工具 |
| **编译 Android/OpenWrt** | 虚拟机内存 ≥ 8GB，建议宿主直通 CPU 核心 | 编译内存压力大 |
| **多浏览器标签页** | 虚拟机内存适当增加 (4GB+) | 内存按需扩容 |

> 核心论点：**Xfce 轻量级桌面在虚拟机中比 GNOME/KDE 流畅得多，Woobuntu 适合作为“日常安全研究主力 + 轻度娱乐”的混合环境。**

---

## 技术规格与镜像元数据

| 项目 | 数值/说明 |
|------|-----------|
| **镜像文件名** | `woobuntu-current-amd64.iso` |
| **架构** | x86_64 (amd64) |
| **基础发行版** | Ubuntu 15.10 (Wily Werewolf) / Xubuntu 桌面 |
| **内核版本** | 4.2.x (Ubuntu 15.10 默认) |
| **SHA256** | `f6fa95f893b28f4fa3e59059b39ba68c` |
| **安装向导** | 标准 Ubiquity，支持双系统、全盘加密、LVM |
| **桌面环境** | Xfce 4.12 (Xubuntu 默认) |
| **预装语言** | 简体中文 (fcitx + 谷歌拼音/搜狗拼音) |
| **默认账户** | 安装向导创建，无预设默认密码 |
| **服务自启策略** | 所有内置工具/服务默认**关闭开机自启** (最小化攻击面) |
| **软件源** | 默认 Ubuntu 主流源 + 阿里云/清华镜像加速 (sources.list 预配置) |

---

## 版本演进时间线（早期）

| 时间节点 | 版本/事件 | 关键变更 | 来源页面 |
|----------|-----------|----------|----------|
| **2015-11-21** | **首版设计理念与特性公告** | 301在路上发布本文，系统阐述设计动机、十大特性、Docker 替代方案、社区协作机制 | 本页面 |
| **2015-11-21** | **Beta 公测版发布** | 首个面向乌云社区的公开镜像，含完整工具集、SHA256 校验、社交裂变分发 | [[woobuntu-security-distribution-guide]] |
| **2015-11-21** | **安装指南发布** | 301在路上发布《Woobuntu—开源中文白帽桌面系统安装指南》 | [[woobuntu-security-distribution-guide]] |
| **2015-12 后** | 社区驱动迭代 | 根据 Wiki 反馈调整工具集、修复驱动、完善文档、补充 Android/OpenWrt 源码分发方案 | 乌云 Wiki 讨论帖 |

---

## 交叉引用索引

| 页面 | 关联点 |
|------|--------|
| [[woobuntu-security-distribution-guide]] | 首版 Beta 公测发布公告：历史背景、原始工具集清单、乌云社区分发机制 |
| [[301-zai-lushang-wechat-archive-201508-202208]] | 301在路上微信归档索引，含本文与安装指南条目 |
| [[metasploit-framework-basics-tutorial]] | MSF 基础操作、PostgreSQL 配置、msfvenom 免杀、ProFTPd 实战 |
| [[0x727-cobalt-strike-aggressor-script-toolkit]] | CS Aggressor Script 与 MSF 会话传递、内网代理、BOF 开发 |
| [[internal-network-pivoting-techniques]] | MSF/CS 会话传递、frp/SOCKS 代理横向移动、atexec/PrintSpooler |
| [[0w1club-week2-wifi-hijacking-arp-spoofing]] | Aircrack-ng/Wifite 实战、Wireshark 抓包验证、ARP 欺骗全链路 |
| [[wifi-security-bypass-techniques]] | 无线渗透测试全链路：隐藏 SSID/MAC 绕过、WPA2 破解、邪恶双生 |
| [[0w1club-hardware-atlas]] | Proxmark3/Ubertooth One/树莓派/Bad USB 等硬件租借与适配 |
| [[docker-container-security-fundamentals]] | Docker/K8s 安全机制、容器逃逸、集群渗透、C2 基础设施容器化 |
| [[frp内网渗透应用]] | frp 结合 MSF/CS 的内网穿透实战、Socks5/多级隧道/RDP 转发 |
| [[pystinger-socks4-proxy-webshell-pivoting]] | WebShell SOCKS4 代理内网穿透、stinger_server/client 部署 |
| [[http-proxy-tunneling-goproxy-netsh]] | goproxy + netsh HTTP 代理隧道、DMZ 主机代理转发 |
| [[0w1club-training-shellshock-cgi-exploitation]] | Shellshock (CVE-2014-6271) 复现与 Dirty COW 提权链 |
| [[xd-security-privilege-escalation-notes-day58-64]] | Dirty COW (CVE-2016-5195) 容器逃逸实战细节与编译执行 |
| [[cookie-security-fundamentals]] | Cookie 同源策略、HttpOnly/Secure 属性、路径覆盖攻击 |
| [[websocket-vulnerabilities-analysis]] | WebSocket XSS 与 CSWSH 劫持检测、Burp Suite 实战 |
| [[360-browser-rce-vulnerabilities-2016]] | 浏览器 RCE 漏洞案例与攻击面风险提示 |
| [[android-shelling-unshelling-techniques]] | Android 加固四代演进、脱壳工具链 (dexdump/frida-dexdump/DumpDex/FDex2) |
| [[ft232h-spi-flash-firmware-extraction]] | FT232H + flashrom SPI 固件提取实战、Winbond W25Q32 适配 |
| [[can-bus-reverse-engineering-icsim-tutorial]] | ICSim + can-utils CAN 总线逆向、二分法定位帧 ID、Python 自动化 |
| [[nodemcu-esp8266-firmware-lua-tutorial]] | NodeMCU/ESP8266 固件刷入、ESPlorer Lua 开发、WiFi AP 热点搭建 |
| [[game-reverse-engineering-course-materials]] | 游戏逆向系统化课程：加壳脱壳、代码保护、反调试、PE 结构 |
| [[zig-cc-cross-compilation-guide]] | zig cc 跨平台交叉编译替代 GCC/Clang、Go CGO 多架构构建 |
| [[credential-stuffing-password-hygiene]] | 弱口令/撞库攻击直播平台案例、后台长期潜伏数据泄露 |
| [[ettercap-arp-mitm-practical-guide]] | Ettercap 图形界面 ARP 中间人攻击全流程：投毒、IP 转发、凭证嗅探 |
| [[security-study-group-methodology]] | 0w1Club 零基础安全学习小组组建全流程：预备群筛选、笔记准入制、月度交付 |
| [[badusb-hid-attack-arduino-leonardo]] | Arduino Leonardo 实现 BadUSB HID 攻击：PowerShell 执行、文档搜集外发 |
| [[cobalt-strike-external-c2-smb-beacon]] | CS External C2、SMB Beacon、分布式 Team Server、流量融合技巧 |

---

## 结语

Woobuntu 2015 版本的发布标志着**国内首个面向中文白帽社区、基于主流 Ubuntu 临时版本深度定制的开源安全桌面发行版**正式进入公共视野。其核心贡献在于：

1. **工具集成的“开箱即用”工程化** —— 将 Metasploit、BeEF、Arachni、MITMF、Aircrack-ng 等重量级框架与散装脚本 (Wifite、Hostapd-wpe) 打包预配置，消除新手环境搭建摩擦。
2. **“仍是一个 Ubuntu”的上游兼容策略** —— 保留软件源活性、中文输入法、办公娱乐兼容，避免 Kali 早期常见的驱动/内核头文件/输入法三大痛点。
3. **Docker 原生替代方案** —— 以容器化方式加载 Kali 工具集，实现资源隔离与宿主工具链互补，超越传统虚拟机重资源模式。
4. **社区驱动的分发与共建模式** —— 依托乌云社区与 301在路上微信渠道，通过社交裂变分发、SHA256 校验分发、GitHub 开源共建、Wiki 讨论反馈，形成“发布-反馈-迭代”闭环。
5. **可编程发行版愿景** —— 安装脚本即配置即代码，白帽子可通过注释/增行定制专属镜像，实现“我的操作系统我做主”。

后续安装指南版在保持工具集核心不变的基础上，细化了**服务自启最小化、Metasploit Framework 版与 Community 版选装策略、Docker Kali 容器化补全、终端/Vim/Firefox 安全加固、Wireshark 双权限模式**等工程化细节，形成了可复现、可审计的渗透测试与 CTF 实战桌面基线。

本页面沉淀的首版设计理念、十大特性、完整工具清单、Docker 替代方案与社区协作机制，为后续版本演进、工具集变迁、社区运营模式研究提供了第一手技术档案基线。

## 来源

- [301在路上-201508-202208_232](../sources/301在路上-201508-202208_232.md)
