---
title: Sshworm Linux挖矿木马技术分析与威胁情报
description: 详细记录Sshworm Go语言挖矿木马的技术特征、传播方式、持久化机制及IOC指标，基于360安全大脑威胁情报分析报告整理
category: ai-security
tags:
- Sshworm
- 挖矿木马
- Go语言恶意软件
- Linux安全
- SSH暴力破解
- 横向移动
- 持久化机制
- IOC指标
- 360安全大脑
- 威胁情报
date: '2020-04-11'
updated: '2026-11-28'
---

## 概述

**Sshworm** 是一款针对 Linux 系统的挖矿木马，由 **360安全大脑** 于 2020 年 4 月首次捕获并披露。该木马使用 **Go 语言** 编译，主模块项目名为 `Sshworm`，主要通过 **SSH 暴力破解** 方式在内网横向传播，感染主机后植入挖矿程序占用计算资源，严重影响业务正常运行。

> **威胁等级**：高危  
> **攻击向量**：SSH 弱口令爆破、内网横向扩散  
> **影响平台**：Linux x86/x64  
> **归属组织**：未知黑产团伙  
> **发现时间**：2020 年 4 月  
> **溯源单位**：360安全大脑、360威胁情报中心

## 技术特征分析

### 编程语言与架构

- **开发语言**：Go (Golang)
- **编译目标**：Linux ELF 可执行文件（32位/64位双版本）
- **项目名称**：`Sshworm`（源码工程名，由此命名）
- **模块化设计**：主挖矿模块 + 传播脚本 + 持久化脚本

### 文件系统 IOC 指标

#### 恶意文件路径

| 路径 | 说明 |
|------|------|
| `/tmp/xmr` | 临时挖矿配置/载荷 |
| `/tmp/xmr00` | 临时挖矿载荷变体 |
| `/tmp/config.json` | 挖矿配置文件（矿池、钱包、参数） |
| `/tmp/secure.sh` | SSH 加固/持久化脚本 |
| `/tmp/auth.sh` | SSH 认证配置脚本 |
| `/usr/.work/work32` | **32位主挖矿模块**（核心载荷） |
| `/usr/.work/work64` | **64位主挖矿模块**（核心载荷） |

#### 创建的目录

| 目录 | 用途 |
|------|------|
| `/usr/.work` | 存放主挖矿模块的隐藏工作目录 |
| `/root/.ssh` | SSH 密钥目录（植入攻击者公钥） |

#### 篡改的系统文件

| 文件 | 篡改内容 |
|------|----------|
| `/root/.ssh/authorized_keys` | **写入攻击者 SSH 公钥**，实现免密长期访问 |
| `/etc/rc.d/rc.local` | 写入开机自启动命令 |
| `/var/spool/cron/root` | 写入定时任务（每小时执行挖矿程序） |
| `/var/spool/cron/crontabs/root` | 写入定时任务（crontabs 兼容路径） |

> **关键判断**：`authorized_keys` 被写入攻击者公钥，意味着**攻击者可随时免密登录受控主机**，属于典型的**持久化后门**行为。

## 持久化机制

### 定时任务

木马向两个 crontab 路径写入定时任务，保证跨发行版兼容：

```bash
# 32位系统
0 * * * * root /usr/.work/work32

# 64位系统
0 * * * * root /usr/.work/work64
```

- **执行频率**：每小时第 0 分钟
- **权限上下文**：root 用户
- **存活保障**：双路径写入覆盖主流 Linux 发行版（CentOS/RHEL 用 `/var/spool/cron/root`，Debian/Ubuntu 用 `/var/spool/cron/crontabs/root`）

### 开机自启动

- 修改 `/etc/rc.d/rc.local` 添加启动命令，确保重启后自动拉起挖矿进程。

### SSH 免密后门

- 创建 `/root/.ssh` 目录（若不存在）
- 向 `/root/.ssh/authorized_keys` **追加攻击者公钥**
- **影响**：攻击者可绕过密码认证，直接以 root 身份登录，形成**隐蔽持久化通道**

### 防火墙规则操纵

木马执行以下 `iptables` 命令，放行 **8017 端口** 所有方向流量：

```bash
iptables -I INPUT  -p tcp --dport 8017 -j ACCEPT
iptables -I OUTPUT -p tcp --sport 8017 -j ACCEPT
iptables -I PREROUTING -t nat -p tcp --dport 8017 -j ACCEPT
```

- **端口用途**：推测为 C2 通信、矿池连接或反弹 Shell 端口
- **规则位置**：插入链首（`-I`），优先于默认拒绝规则生效

## 传播与横向移动

### 初始入侵向量

- **SSH 暴力破解**：针对互联网暴露的 22 端口，使用弱口令字典爆破 root/普通用户账号
- **凭证复用**：利用泄露的凭证库进行撞库尝试

### 内网横向扩散

感染单台主机后，木马执行以下扩散动作：

1. **同网段扫描**：枚举内网存活主机，识别开放 22 端口目标
2. **SSH 爆破/密钥尝试**：
   - 继续弱口令爆破
   - 利用已窃取的 SSH 私钥/`authorized_keys` 免密横向移动
3. **投递载荷**：通过 SSH 远程执行命令，在新受害机写入相同文件集合并建立持久化

> **关联技术**：此类 **SSH 蠕虫式横向移动** 手法常见于 [[docker-api-unauthorized-access-cryptojacking-campaign|Docker API 未授权挖矿]]、[[apt-c-42-wellmess-magic-mouse|APT-C-42 WellMess]] 等攻击活动中，属于 Linux 环境下的标准化横向移动 TTP。

## 挖矿行为特征

### 矿池配置

- 配置文件 `/tmp/config.json` 包含：
  - 矿池地址（IP/域名 + 端口）
  - 钱包地址（XMR/门罗币等匿名币）
  - 算法参数（如 `cn/r`, `rx/0` 等 CryptoNight/RandomX 变体）
  - 线程数、CPU 亲和性等性能调优参数

### 资源占用策略

- 以 root 权限运行，独占 CPU 核心
- 可根据宿主机核心数动态调整线程数
- 部分变体具备**进程隐藏**、**CPU 限制**、**进程守护**功能

## 检测与应急响应指引

### 主机侧排查清单

| 检查项 | 命令/方法 | 异常特征 |
|--------|-----------|----------|
| 可疑进程 | `ps -ef \| grep -E 'work32\|work64\|xmr'` | 发现 `/usr/.work/work32/64` 进程 |
| 可疑文件 | `ls -la /usr/.work/ /tmp/xmr* /tmp/config.json` | 存在上述 IOC 文件 |
| 定时任务 | `crontab -l -u root` / `cat /var/spool/cron/root` | 含 `/usr/.work/work32/64` 条目 |
| SSH 后门 | `cat /root/.ssh/authorized_keys` | 存在非授权公钥 |
| 启动项 | `cat /etc/rc.d/rc.local` | 含挖矿启动命令 |
| 网络连接 | `netstat -antp \| grep 8017` / `ss -antp \| grep 8017` | 8017 端口 ESTABLISHED/LISTEN |
| 防火墙 | `iptables -L -n \| grep 8017` | 存在放行 8017 规则 |
| CPU 占用 | `top` / `htop` | 单进程长期占用 90%+ CPU |

### 网络侧检测

- **流量特征**：
  - 对外 TCP 连接：非标准端口（如 8017、矿池常用 3333/4444/5555/7777/8888/9999）
  - Stratum 协议特征（JSON-RPC over TCP，含 `mining.subscribe`, `mining.authorize`, `mining.submit`）
  - 定期心跳、提交算力结果
- **威胁情报匹配**：
  - 矿池域名/IP 与已知恶意矿池列表比对（[[360-quake-wechat-archive-202011-202304|360 Quake]]、[[360-security-brain-ai-cloud-threat-intelligence|360安全大脑威胁情报]]）
  - C2 基础设施关联分析（[[cobalt-strike-team-server-quake-scanning|Cobalt Strike Team Server 溯源]] 方法论可迁移）

### 清理与加固步骤

1. **隔离主机**：断网或安全组限制出站流量
2. **终止进程**：`kill -9 <PID>` 结束 work32/work64 及关联脚本进程
3. **删除恶意文件**：
   ```bash
   rm -rf /usr/.work /tmp/xmr /tmp/xmr00 /tmp/config.json /tmp/secure.sh /tmp/auth.sh
   ```
4. **清理持久化**：
   - `crontab -r -u root` 并检查 `/var/spool/cron/root`、`/var/spool/cron/crontabs/root`
   - `sed -i '/work32\|work64/d' /etc/rc.d/rc.local`
   - 编辑 `/root/.ssh/authorized_keys` 删除非授权公钥
5. **恢复防火墙**：
   ```bash
   iptables -D INPUT -p tcp --dport 8017 -j ACCEPT
   iptables -D OUTPUT -p tcp --sport 8017 -j ACCEPT
   iptables -D PREROUTING -t nat -p tcp --dport 8017 -j ACCEPT
   ```
6. **修改凭证**：
   - 重置 root 及所有用户密码，启用强密码策略
   - 部署 SSH 密钥认证，**禁用密码登录** (`PasswordAuthentication no`)
   - 修改 SSH 端口、限制登录 IP、配置 `AllowUsers`/`DenyUsers`
7. **补丁与加固**：
   - 更新系统内核、OpenSSH、软件包至最新版
   - 部署 [[360-security-guard-lateral-movement-protection|360安全卫士横向渗透防护]]、[[360-endpoint-security-xinchuang-compatibility|360终端安全管理系统]] 等防护软件
   - 开启审计：`auditd` 监控关键文件变更、`/var/log/secure` 登录审计

## 威胁情报关联与溯源线索

### 关联恶意软件家族

| 家族 | 相似点 | 差异点 |
|------|--------|--------|
| [[buran-ransomware-technical-analysis|Buran 勒索病毒]] | 同为 Linux 定向投毒，均修改 crontab/rc.local | Buran 为勒索加密，Sshworm 为挖矿 |
| [[nemty-ransomware-technical-analysis|Nemty 勒索病毒]] | RaaS 模式、RDP/漏洞利用传播 | Nemty 为 Windows 靶向，Sshworm 为 Linux |
| [[wannaren-ransomware-analysis|WannaRen 勒索病毒]] | 利用永恒之蓝/SSH 传播 | WannaRen 为勒索+蠕虫，Sshworm 纯挖矿蠕虫 |
| [[docker-api-unauthorized-access-cryptojacking-campaign|Docker API 挖矿]] | 同为容器/服务器挖矿，均植入 XMRig 类矿工 | 攻击面不同（Docker API vs SSH） |

### 基础设施关联分析

- **矿池域名/IP**：可通过 [[360-quake-wechat-archive-202011-202304|360 Quake]] 空间测绘反查同矿池其他受害主机
- **SSH 公钥指纹**：提取 `authorized_keys` 中公钥指纹，关联历史攻击活动（[[apt-c-42-wellmess-magic-mouse|APT-C-42]] 亦使用 SSH 密钥横向移动）
- **8017 端口**：全网扫描开放 8017 端口的主机，发现潜在受害资产
- **Go 语言编译特征**：Go 编译器版本、构建路径、符号表残留可用于样本聚类

### 归因研判

- **攻击动机**：牟利型挖矿（门罗币等匿名币）
- **技术水平**：中等（Go 语言跨平台、模块化、标准化持久化、防火墙操纵）
- **组织形式**：疑似黑产挖矿团伙，非 APT 组织（无复杂 0day、无定向钓鱼、无长期潜伏窃密）
- **地域特征**：暂无明确地理归属指标，需结合 C2 基础设施 WHOIS、语言环境、时区进一步分析

## 防御体系建设建议

### 纵深防御分层

| 防御层 | 措施 | 关联能力 |
|--------|------|----------|
| **边界** | 封锁非业务必要的 22/8017 等高危端口对外暴露；部署 [[360-quake-wechat-archive-202011-202304|360 Quake]] 资产测绘持续发现影子资产 | 攻击面管理 (ASM) |
| **网络** | 流量侧检测 Stratum 矿池协议、异常 SSH 爆破行为；部署 [[360-attack-deception-defense-service|攻击欺骗防御/蜜罐]] 诱捕扫描者 | 威胁感知、欺骗防御 |
| **主机** | 部署 [[360-endpoint-security-xinchuang-compatibility|360终端安全管理系统]]/EDR，引擎查杀矩阵覆盖 Sshworm 及变种；开启 [[360-security-guard-lateral-movement-protection|横向渗透防护]] | 终端防护、横向移动阻断 |
| **应用** | SSH 加固：密钥登录+禁用密码+端口修改+Fail2Ban/denyhosts 动态封禁；容器环境加固 Docker API 认证 | 身份认证、容器安全 |
| **运维** | 定期巡检 crontab/rc.local/authorized_keys/可疑进程；建立基线核查机制 | 安全基线、合规审计 |
| **情报** | 接入 [[360-security-brain-ai-cloud-threat-intelligence|360安全大脑威胁情报]]、[[360-quake-wechat-archive-202011-202304|360 Quake]] 矿池/C2 情报订阅，实时封禁恶意 IP/域名 | 威胁情报驱动防御 |

### 安全运营建议

1. **建立 Linux 服务器资产台账**，纳入统一管控平台
2. **实施最小权限原则**：非必要不开 root 远程登录，sudo 审计
3. **开展定期红蓝对抗/渗透测试**，重点验证 SSH、Docker API、Web 应用等入口防护有效性
4. **建立挖矿木马应急预案**，明确排查、清理、溯源、复盘流程
5. **关注威胁情报动态**，及时更新 IOC 库、检测规则、防护签名

## 交叉引用知识库

- [[360-security-brain-ai-cloud-threat-intelligence|360安全大脑威胁情报云与AI云架构]]
- [[360-quake-wechat-archive-202011-202304|360 Quake网络空间测绘微信归档索引]]
- [[360-attack-deception-defense-service|360攻击欺骗防御服务]]
- [[360-endpoint-security-xinchuang-compatibility|360终端安全信创兼容适配]]
- [[360-security-guard-lateral-movement-protection|360安全卫士横向渗透防护]]
- [[docker-api-unauthorized-access-cryptojacking-campaign|Docker API未授权访问挖矿活动分析]]
- [[buran-ransomware-technical-analysis|Buran勒索病毒技术分析]]
- [[nemty-ransomware-technical-analysis|Nemty勒索病毒技术分析]]
- [[wannaren-ransomware-analysis|WannaRen勒索病毒分析]]
- [[apt-c-42-wellmess-magic-mouse|APT-C-42 WellMess/魔鼠组织画像]]
- [[cobalt-strike-team-server-quake-scanning|Cobalt Strike Team Server指纹识别与溯源]]
- [[honeypot-fingerprinting-quake-scanning|蜜罐指纹识别与Quake测绘]]
- [[quake-extended-threat-intelligence-application|Quake扩展威胁情报应用]]
- [[linux-deserialization-fundamentals|Java反序列化基础]]（对比不同语言生态的攻击面）

## 时间线摘要

| 时间 | 事件 |
|------|------|
| 2020-04 | 360安全大脑首次捕获 Sshworm 样本 |
| 2020-04-11 | 360官方发布紧急预警通报（本文来源） |
| 2020-04 后续 | 360终端安全管理系统发布查杀规则，全网免疫部署 |
| 2020-Q2 | 威胁情报平台更新 IOC，Quake 新增指纹识别规则 |

## 参考来源

- 360安全大脑微信公众号：《Linux挖矿木马来袭，360安全大脑紧急预警》（2020-04-11）
- 360终端安全管理系统产品白皮书
- 360 Quake 空间测绘平台实测数据
- 相关威胁情报内部研判报告

---

> **标签**：`Sshworm` `Go语言恶意软件` `Linux挖矿木马` `SSH暴力破解` `横向移动` `持久化` `定时任务` `SSH后门` `防火墙规则篡改` `门罗币挖矿` `360安全大脑` `威胁情报` `应急响应` `安全运营`

## 来源

- [360数字安全-202009-202112_106](../sources/360数字安全-202009-202112_106.md)
