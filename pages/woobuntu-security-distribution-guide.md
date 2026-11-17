---
title: Woobuntu 2015 首个 Beta 版发布公告：历史背景、原始工具集与乌云社区分发细节
description: 补充 Woobuntu 2015 年首个 Beta 版发布公告的历史背景、原始工具集清单（Metasploit/BeEF/arachni/MITMF/aircrack-ng
  等）及通过乌云社区分发的早期运营细节，沉淀首个面向中文白帽社区的开源安全桌面发行版诞生记录。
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

**Woobuntu**（乌云白帽桌面系统）是国内首个面向中文白帽社区定制的开源安全测试桌面发行版，基于 **Ubuntu 15.10 (Wily Werewolf)** 构建，由乌云白帽子 **lxj616** 主导开发，于 **2015 年 11 月下旬** 通过 **301在路上** 微信公众号向 **乌云社区内部** 开放 Beta 公测。

本页面沉淀首版发布公告的原始信息：历史背景、完整工具集清单、乌云社区专属分发机制、设计理念与对标 Kali Linux 的差异化定位，为后续版本演进（如 2015 年 11 月 21 日发布的安装指南版本）提供史料基线。

> 交叉引用：[[woobuntu-security-distribution-guide]] 记录了后续发布的完整安装部署与实战配置指南；[[301-zai-lushang-wechat-archive-201508-202208]] 收录了 301在路上 微信归档中该文章的索引条目。

---

## 历史背景与发布节点

| 维度 | 详情 |
|------|------|
| **发布时间** | 2015 年 11 月下旬（微信文章图片时间戳 `1448110376` 对应 2015-11-21） |
| **发布渠道** | 301在路上 微信公众号（微信 ID：`a301zls`） |
| **作者/主导** | 乌云白帽子 **lxj616**（授权发布，版权归白帽子及社区） |
| **目标受众** | 乌云社区内部白帽子、安全研究人员、渗透测试工程师 |
| **基础发行版** | Ubuntu 15.10 (Wily Werewolf)，衍生自 Xubuntu 桌面环境 |
| **版本标识** | `woobuntu-current-amd64.iso`（Beta 公测版） |
| **校验和** | SHA256: `f6fa95f893b28f4fa3e59059b39ba68c` |
| **源码托管** | GitHub 私有仓库（通过微信回复获取地址） |
| **社区讨论** | 乌云 Wiki 专题页：`http://wiki.wooyun.org/wooyun:woobuntu` |
| **分发口号** | “完全免费、开源，高手自取所需，新手开箱即用” |

### 发布公告核心摘录

> **前言：** 基于 Ubuntu 15.10 的 Woobuntu beta 版今日面向乌云社区内部开放公测！  
> 预编译的安装镜像下载地址：微信公众号回复『镜像下载』转发朋友圈后，即可获得。  
> 源代码项目 github 地址：微信公众号回复『镜像下载』转发朋友圈后即可获得。  
> 注：安装方式和 Ubuntu 一模一样，连名字和壁纸都没有换。

---

## 原始工具集清单（Beta 版预装）

发布公告按功能域分类列出的预装工具集，涵盖 Web 安全、框架级利用、无线破解、移动/嵌入式编译环境四大维度。

### Web 安全测试套件

| 工具/组件 | 说明 | 集成形态 |
|-----------|------|----------|
| **Firefox** | 预装配置好 Web 安全测试插件 | 即用型浏览器 Profile |
| **Chromium** | 备选渲染引擎，配合 Burp 代理 | 系统预装 |
| **sqlmap** | 自动化 SQL 注入利用 | 命令行直接可用 |
| **Burp Suite** | Web 应用安全测试代理平台 | 集成于 Firefox 代理配置 |
| **其它插件** | 编码转换、XSS 测试、请求篡改等 | Firefox 插件预装 |

> 交叉引用：[[woobuntu-security-distribution-guide#Firefox-预装安全插件]] 记录了后续版本中 Hackbar、Firebug、Tamper Data 等具体插件清单。

### 重量级安全框架

| 框架 | 定位 | 备注 |
|------|------|------|
| **Metasploit Framework** | 漏洞利用与后渗透核心框架 | 预装配置好，含 `msfconsole`/`msfvenom` |
| **BeEF (Browser Exploitation Framework)** | 浏览器端攻击框架 | 专注 Client-Side 攻击面 |
| **Arachni** | Web 应用安全扫描器 | Ruby 编写，支持分布式扫描 |
| **MITMF (Man-In-The-Middle Framework)** | 中间人攻击自动化框架 | 整合 ARP/DNS/HTTP 注入等模块 |
| **BDF** | 疑为内部/辅助工具（公告未展开） | 配合扫描器-Exploit-中间人链路 |

> 交叉引用：[[metasploit-framework-basics-tutorial]]、[[0x727-cobalt-strike-aggressor-script-toolkit]]、[[internal-network-pivoting-techniques]] 均涉及 MSF 与后渗透协作；[[0w1club-training-shellshock-cgi-exploitation]] 记录 Shellshock 复现中 MSF 实战用法。

### 无线安全与破解工具集

| 工具/组件 | 类别 | 说明 |
|-----------|------|------|
| **Aircrack-ng 系列** | 无线破解核心套件 | `airmon-ng`/`airodump-ng`/`aireplay-ng`/`aircrack-ng` 全家桶 |
| **Wifite** | 自动化无线破解脚本 | Python 编写，集成多种攻击模式 |
| **Seclists 字典** | 密码字典集合 | Top 100 / 1000 / 10000 常用弱口令字典 |
| **Hostapd-wpe** | 无线钓鱼/邪恶双生 | 支持 PEAP/MSCHAPv2/EAP-TTLS 等企业级认证钓鱼 |

> 交叉引用：[[0w1club-week2-wifi-hijacking-arp-spoofing]]、[[wifi-security-bypass-techniques]]、[[badusb-hid-attack-arduino-leonardo]] 均涉及无线/物理攻击面工具链；[[0w1club-hardware-atlas]] 记录 Proxmark3、Ubertooth One 等配套硬件。

### 移动/嵌入式编译环境

| 环境 | 用途 | 备注 |
|------|------|------|
| **Android 编译环境** | AOSP/ROM 编译、固件分析 | 源码约 27 GB，因百度云限制未预装源码 |
| **OpenWrt 编译环境** | 路由器固件定制、IoT 设备分析 | 直接解压源码即可 `make menuconfig` |

> 公告注：“因为源码 27 个 G，百度云禁止这么大文件上传，所以正在想其他办法”。

---

## 乌云社区分发与早期运营细节

### 分发机制：社交裂变 + 社区白名单

| 环节 | 机制 | 目的 |
|------|------|------|
| **获取入口** | 微信公众号回复关键词 `镜像下载` | 限定乌云关注用户 |
| **传播条件** | 需转发文章至朋友圈 | 社交裂变扩大社区影响力 |
| **校验分发** | 公告直接给出 SHA256 校验值 | 防篡改、确保镜像完整性 |
| **源码获取** | 同一入口获取 GitHub 地址 | 开源透明、鼓励二次开发 |
| **社区讨论** | 引导至乌云 Wiki 专题页 | 沉淀技术讨论、收集反馈 |

### 运营定位差异化（对标 Kali Linux）

公告明确列出四大“Ubuntu 幸福感”差异点：

1. **中文输入法与 Linux Headers 开箱即用** —— 避免 Kali 常见的输入法缺失、内核头文件缺失导致 VMware Tools/显卡驱动编译失败。
2. **软件源持续更新** —— 直接继承 Ubuntu 主流仓库，`apt update/upgrade` 即可获得最新补丁，无需等待发行版专用源同步。
3. **办公文档兼容** —— 预装/可直接安装 LibreOffice 等，打开 `.doc/.xls` 无障碍。
4. **娱乐与开发并重** —— 可自行安装 Steam 玩 Dota2，同时内置 Android/OpenWrt 编译工具链。

> 设计理念：**“然而，Woobuntu 仍然是一个 Ubuntu”** —— 保持上游兼容，拒绝过度定制导致的维护负债。

### 开源共建邀请

> “想必各路 Linux 大神一定对预装的工具不尽满意，您可以直接获取 Woobuntu 的构建代码，从中删除您不喜欢的安全工具配置、亦或者增加您想要的功能，再或者直接从中复制您想要的工具在自己的系统中安装。  
> Woobuntu 完全免费、开源，如果您支持我们的项目，可以在 Github 上提交代码，或者直接在社区内发帖讨论，我们会根据您的体验优化 Woobuntu 的设计。”

---

## 技术规格与镜像元数据

| 项目 | 数值/说明 |
|------|-----------|
| **镜像文件名** | `woobuntu-current-amd64.iso` |
| **架构** | x86_64 (amd64) |
| **基础系统** | Ubuntu 15.10 (Wily Werewolf) / Xubuntu 桌面 |
| **内核版本** | 4.2.x (Ubuntu 15.10 默认) |
| **SHA256** | `f6fa95f893b28f4fa3e59059b39ba68c` |
| **安装方式** | 标准 Ubuntu Ubiquity 安装向导，支持双系统 |
| **桌面环境** | Xfce (Xubuntu 默认) |
| **预装语言** | 简体中文（含输入法框架） |
| **默认账户** | 安装向导创建，无预设默认密码 |
| **服务自启策略** | 所有内置工具/服务默认**关闭开机自启**（最小化攻击面） |

> 后续安装指南版本（[[woobuntu-security-distribution-guide]]）细化了 Conky、Cairo-Dock、OpenSSH 等可选自启服务的按需启用方法。

---

## 版本演进时间线（早期）

| 时间节点 | 版本/事件 | 关键变更 | 来源 |
|----------|-----------|----------|------|
| **2015-11-21** | **Beta 公测版发布** | 首个面向乌云社区的公开镜像，含完整工具集 | 本页面（发布公告） |
| **2015-11-21** | **安装指南发布** | 301在路上发布《Woobuntu—开源中文白帽桌面系统安装指南》 | [[woobuntu-security-distribution-guide]] |
| **2015-12 后** | 迭代优化 | 根据社区反馈调整工具集、修复驱动、完善文档 | 乌云 Wiki 讨论帖 |

---

## 交叉引用索引

| 页面 | 关联点 |
|------|--------|
| [[woobuntu-security-distribution-guide]] | 后续完整安装部署与实战配置指南（同源文档后续版本） |
| [[301-zai-lushang-wechat-archive-201508-202208]] | 301在路上微信归档索引，含本文条目 |
| [[metasploit-framework-basics-tutorial]] | MSF 基础操作、PostgreSQL 配置、msfvenom 免杀 |
| [[0x727-cobalt-strike-aggressor-script-toolkit]] | CS Aggressor Script 与 MSF 会话传递、内网代理 |
| [[internal-network-pivoting-techniques]] | MSF/CS 会话传递、frp/SOCKS 代理横向移动 |
| [[0w1club-week2-wifi-hijacking-arp-spoofing]] | Aircrack-ng/Wifite 实战、Wireshark 抓包验证 |
| [[wifi-security-bypass-techniques]] | 无线渗透测试全链路：隐藏 SSID/MAC 绕过、WPA2 破解、邪恶双生 |
| [[0w1club-hardware-atlas]] | Proxmark3/Ubertooth One/树莓派等硬件租借与适配 |
| [[docker-container-security-fundamentals]] | Docker/K8s 安全机制、容器逃逸、集群渗透 |
| [[frp内网渗透应用]] | frp 结合 MSF/CS 的内网穿透实战 |
| [[pystinger-socks4-proxy-webshell-pivoting]] | WebShell SOCKS4 代理内网穿透 |
| [[http-proxy-tunneling-goproxy-netsh]] | goproxy + netsh HTTP 代理隧道 |
| [[0w1club-training-shellshock-cgi-exploitation]] | Shellshock (CVE-2014-6271) 复现与 Dirty COW 提权链 |
| [[xd-security-privilege-escalation-notes-day58-64]] | Dirty COW (CVE-2016-5195) 容器逃逸实战细节 |
| [[cookie-security-fundamentals]] | Cookie 同源策略、HttpOnly/Secure 属性 |
| [[websocket-vulnerabilities-analysis]] | WebSocket XSS 与 CSWSH 劫持检测 |
| [[360-browser-rce-vulnerabilities-2016]] | 浏览器 RCE 漏洞案例与攻击面风险提示 |

---

## 结语

Woobuntu 2015 Beta 版的发布标志着**国内首个面向中文白帽社区、基于主流 Ubuntu LTS/临时版本深度定制的开源安全桌面发行版**正式进入公共视野。其核心贡献在于：

1. **工具集成的“开箱即用”工程化** —— 将 Metasploit、BeEF、Arachni、MITMF、Aircrack-ng 等重量级框架与散装脚本（Wifite、Hostapd-wpe）打包预配置，消除新手环境搭建摩擦。
2. **“仍是一个 Ubuntu”的上游兼容策略** —— 保留软件源活性、中文输入法、办公娱乐兼容，避免 Kali 早期常见的驱动/内核头文件/输入法三大痛点。
3. **社区驱动的分发与共建模式** —— 依托乌云社区与 301在路上微信渠道，通过社交裂变分发、SHA256 校验分发、GitHub 开源共建、Wiki 讨论反馈，形成“发布-反馈-迭代”闭环。

后续版本（如安装指南版）在保持工具集核心不变的基础上，细化了**服务自启最小化、Metasploit Framework 版与 Community 版选装策略、Docker Kali 容器化补全、终端/Vim/Firefox 安全加固、Wireshark 双权限模式**等工程化细节，形成了可复现、可审计的渗透测试与 CTF 实战桌面基线。

本页面沉淀的首版发布原始信息，为后续版本演进、工具集变迁、社区运营模式研究提供了第一手史料基线。

---

## 来源

- 301在路上微信公众号文章《Woobuntu—开源中文白帽桌面系统开源Beta公测》（2015-11-21 发布，作者 lxj616，授权发布）
- 文章原始链接：`http://mp.weixin.qq.com/s?__biz=MzIwMTQ2NzY4NA==&mid=400760038&idx=1&sn=ffd0e1ad00abe2d7b6343eb240ba803d`
- 乌云 Wiki 专题页：`http://wiki.wooyun.org/wooyun:woobuntu`
- [301在路上-201508-202208_231](../sources/301在路上-201508-202208_231.md)
