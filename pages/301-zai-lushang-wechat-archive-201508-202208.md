---
title: 301在路上 微信归档 - Woobuntu 开源白帽桌面系统安装指南 (2015)
description: 301在路上微信公众号2015年发布的Woobuntu开源中文白帽桌面系统安装指南文章条目，详细记录基于Xubuntu的安全测试桌面环境搭建全流程，包含显卡驱动、软件源、自启动服务、Metasploit、Docker、Terminal/Vim/Firefox配置等实战配置细节，补充2015年安全工程师桌面环境搭建实战资料。
category: program-analysis
tags:
- 301在路上
- 微信归档
- Woobuntu
- 白帽桌面系统
- 安全工程师环境
- Xubuntu
- Metasploit
- Docker
- Kali Linux
- 渗透测试工具集成
- 2015年
date: '2015-11-01'
updated: '2026-11-17'
---

## 概述

本页面沉淀 **301在路上** 微信公众号（作者：杨蔚，ID：a301zls）2015 年发布的文章《Woobuntu—开源中文白帽桌面系统安装指南》。该文章系统记录了 **Woobuntu**——一款基于 Ubuntu/Xubuntu 定制的开源中文白帽桌面系统——的安装全流程与后续配置优化指南。

Woobuntu 定位为 **安全工程师开箱即用的桌面渗透测试环境**，预集成 Metasploit、Wireshark、Firefox 安全插件、Conky 系统监控、Cairo-Dock 等工具，并针对终端配色、Vim、用户目录映射、Docker 等进行了深度定制。本文作为 2015 年国内安全从业者「自建桌面攻击平台」的典型实证资料，保留了当时主流工具链版本选择、集成取舍逻辑（如拒绝集成 Metasploit Community 版）、以及自启动服务管理等工程化细节。

> **历史定位**：2015 年前后，Kali Linux 尚未完全取代 BackTrack 成为绝对标准，国内安全圈仍普遍存在「基于 Ubuntu 二次定制安全桌面」的实践。Woobuntu 代表了该阶段「白帽子自制武器库」的典型形态，其集成选型（Metasploit Framework 版 vs Community 版、拒绝自启动服务、Docker 化 Kali 复用）折射出早期红队工程化思维的雏形。

---

## 安装流程全记录

### 基础安装向导
- **基础发行版**：推荐 **Xubuntu**（文档以此为例），亦可选择 GNOME/KDE 等其他 Ubuntu 衍生版
- **启动模式**：
  - 「试用 Xubuntu」：Live CD/USB 模式，重启后数据不保留
  - 「安装 Xubuntu」：落盘安装
- **语言与时区**：选择简体中文，时区点击世界地图选择 **Shanghai**
- **分区策略**：支持与 Windows 双系统共存
- **联网更新**：若已联网，安装程序自动执行 `apt-get update` 及语言包更新；可选择「跳过」（镜像已预集成输入法）

### 核心安装后配置清单

| 配置项 | 操作路径 / 命令 | 说明 |
|--------|----------------|------|
| **显卡驱动** | 菜单 → 设置 → 附加驱动 | 选择对应显卡专有驱动 |
| **软件源修改** | 菜单 → 设置 → 软件与更新 / `vim /etc/apt/sources.list` | 镜像预装 `vim`，中文源速度已可接受 |
| **Conky 系统监控** | 修改 `~/.conkyrc` 自定义样式/内容（可接入 RSS、天气等）<br>自启动：设置 → 会话与启动 → 添加 `conky` | 桌面右侧透明资源监视器，**默认不自启** |
| **Cairo-Dock 托盘** | 设置 → 会话与启动 → 添加 `cairo-dock` | 桌面底部托盘，含天气插件等，**默认不自启** |
| **OpenSSH Server** | `service ssh start` / `service ssh stop` | 仅提醒手动管理，**默认不自启** |
| **Metasploit Framework** | 菜单图标启动 `msfconsole` **或**<br>`source /etc/profile.d/rvm.sh && cd /opt/woobuntu/metasploit-framework && ./msfconsole` | 默认集成 **Framework 版（Git 源码版）**，受 Ruby 版本限制**必须在安装目录下运行**，不可全局调用 |
| **Metasploit Community 版** | 安装文件在 `/opt/woobuntu` 目录下 | **默认不集成**；优点：全局 `msfconsole`、内置 PostgreSQL；缺点：更新需注册、注册为服务自启、新建可登录 `postgre` 用户 |
| **LAMP 环境** | `apt-get install apache2 php5 mysql-server php5-mysql` | 无需下载直接安装（镜像已缓存包）；**默认不预装**，因 MySQL/Apache2 会自启且需手动设 root 密码 |
| **Terminal 优化** | 滚动策略：新内容输出时不滚动<br>历史保留：999999 行<br>字体：文泉驿等宽微米黑<br>调色板与 Vim 配色微调 | 解决快速滚动无法回看问题；征求配色方案/.vimrc 推荐 |
| **Firefox 安全插件** | 预装：Hackbar、Firebug、Tamper Data 等<br>不满意可 `firefox -p` 新建 Profile | 具体插件列表见源码 |
| **用户目录映射** | 桌面直接映射为用户主目录（`~/Desktop` = `$HOME`） | 免去 `cd 桌面` 烦恼；如需恢复默认，删源码中 `user-dirs` 配置 |
| **Wireshark 权限** | 菜单中提供「以 root 运行」入口；标准入口非 root | 非 root 模式需按官方文档建 `wireshark` 组并加入当前用户 |
| **Docker 安装** | `wget -qO- https://get.docker.com/ \| sh` | 一键安装脚本 |
| **Docker 化 Kali** | `docker pull kalilinux/kali-linux-docker`<br>`docker run --name=lxj616 --cap-add=ALL --privileged=true -t -i kalilinux/kali-linux-docker /bin/bash` | 仅基础系统，工具需自装；推荐作者定制版：`docker pull lxj616/docker-kali-custom-tools`（已去除报错的 SDR 部分，其余工具全集成） |

---

## 工程化设计亮点与取舍逻辑

### 「拒绝自启动」作为默认安全基线
> **原文**：「Woobuntu预编译镜像中的内置工具均设置为不会自动启动，所有脚本内安装的服务均取消了自动启动」

- **设计意图**：避免未授权服务暴露攻击面、减少启动资源占用、符合「最小权限/最小服务」原则
- **实践映射**：Conky、Cairo-Dock、OpenSSH、Metasploit Community 版 PostgreSQL、MySQL、Apache2 均**显式取消自启**，交由使用者按需启用

### Metasploit 版本选择：Framework 版 vs Community 版

| 维度 | Framework 版（默认集成） | Community 版（可选安装） |
|------|------------------------|-------------------------|
| **来源** | Git 源码编译 | 官方安装包 |
| **运行方式** | 必须 `cd` 至安装目录执行 `./msfconsole` | 任意目录直接 `msfconsole` |
| **数据库** | 需自行配置 PostgreSQL | 内置免配置 PostgreSQL |
| **更新机制** | `git pull` 直接更新 | 需注册账号更新 |
| **自启动风险** | 无 | **注册为系统服务开机自启** |
| **用户污染** | 无 | **新建可登录 `postgre` 用户** |
| **Woobuntu 决策** | ✅ 默认集成 | ❌ 默认拒绝，用户自装 |

> **核心判断**：「最不能忍受的缺点是新建了一个叫postgre的可登陆用户，因此Woobuntu默认拒绝集成metasploit的community版本」

### Docker 作为环境复用层：Kali 容器化实践
- **基础镜像**：`kalilinux/kali-linux-docker`（官方最小版）
- **定制镜像**：`lxj616/docker-kali-custom-tools`（作者维护，去除 SDR 报错模块，集成其余工具）
- **运行参数**：`--cap-add=ALL --privileged=true` 赋予完整权限，适配需特权的渗透工具
- **扩展场景**：DVWA 一键搭建、Minecraft 服务端等，建议去 Docker Hub 检索

> **前瞻性**：2015 年即提出「不光是kali，以后就可以欢快地玩docker了」，预判容器化作为红队工具链交付标准形态的趋势。

### 开发者体验微调：Terminal 与 Vim
- **滚动行为**：输出新内容时**不自动滚动**，保留上下文可读性
- **历史容量**：999999 行，支撑长会话审计
- **字体**：文泉驿等宽微米黑，中英文等宽对齐
- **配色征求**：公开征集调色板/配色方案/.vimrc 插件推荐，体现社区共建心态

---

## 交叉引用与知识图谱关联

### 301在路上系列内部关联
- [[301-zai-lushang-wechat-archive-201508-202208]] — 301在路上微信归档总索引页（2015-2022），本条目作为 2015 年安全工程师桌面环境搭建实战资料的补充条目
- [[301-security-team-building-first-season]] — 安全团队建设第一季：B轮企业首位安全人员入职时的桌面环境标准化参考
- [[security-engineer-recruitment-requirements]] — 安全工程师招聘要求：实战环境搭建能力作为核心技能考察点

### 渗透测试桌面/工具链专题
- [[kali-linux-penetration-testing-platform]] — Kali Linux 渗透测试平台（建议建立：从 BackTrack 到 Kali 演进、工具预装策略、定制镜像构建）
- [[metasploit-framework-basics-tutorial]] — Metasploit Framework 基础教程：Framework 版与 Community 版区别、Ruby 环境依赖、数据库集成、msfconsole 启动参数
- [[docker-container-security-fundamentals]] — Docker 容器安全基础：`--privileged` `--cap-add=ALL` 高权限容器风险、红队工具容器化交付、Kali Docker 官方镜像使用指南
- [[cobalt-strike-4.7-bof-internals]] — Cobalt Strike BOF 内部实现：后渗透框架与桌面工具链的协同演进
- [[redteam-hw-opsec-guidelines]] — 红队演练 OPSEC 守则：桌面环境隔离、工具指纹清洗、非自启动服务最小化暴露面

### 具体工具深度页面
- [[wireshark-packet-analysis-guide]] — Wireshark 报文分析指南（建议建立：root/非 root 运行差异、用户组配置、解密 SSL、导出对象）
- [[ssh-hardening-guide]] — SSH 服务加固指南（建议建立：禁用密码登录、密钥管理、端口修改、Fail2Ban 联动）
- [[vim-security-configuration]] — Vim 安全配置与插件推荐（建议建立：.vimrc 安全加固、代码审计插件、语法高亮方案）
- [[firefox-security-extensions]] — Firefox 安全扩展库（建议建立：Hackbar/Firebug/Tamper Data 现代替代品、Burp Suite 插件联动、配置文件隔离）

### 容器化红队工具链专题
- [[docker-kali-custom-image-build]] — Docker 定制 Kali 镜像构建实战（建议建立：基于 `kalilinux/kali-linux-docker` 增量安装工具、去除报错模块、多架构构建、发布到 Docker Hub）
- [[containerized-red-team-toolkit]] — 容器化红队工具箱设计模式（建议建立：工具分层/基础镜像复用/权限最小化/数据持久化/离线打包分发）

---

## 版本记录

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| v1.0 | 2026-11-17 | 初版：基于 301在路上 2015 年归档文章构建，结构化记录 Woobuntu 安装全流程、工程化取舍逻辑、Docker 化 Kali 复用实践，建立交叉引用网络 |

---

> **维护提示**：本页面为 **单篇文章深度沉淀页**，归属于 `301-zai-lushang-wechat-archive-201508-202208` 总索引下的 2015 年条目。文中提及的软件版本（PHP5、Metasploit Framework 版、Kali Docker 早期镜像）均为 2015 年历史快照，**不可直接用于生产环境**；现代安全桌面建设请参考 Kali Linux 官方滚动更新版、Docker 官方镜像库、Metasploit 官方安装器等当前维护渠道。Woobuntu 项目现状未知，若有后续演进信息请补全至本页或新建演进史页面。

## 来源

- [301在路上-201508-202208_230](../sources/301在路上-201508-202208_230.md)
