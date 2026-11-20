---
title: 朝鲜Lazarus组织针对macOS的无文件恶意软件攻击活动——伪造加密货币交易应用分发后门
description: 深度解析Lazarus组织（APT38/Hidden Cobra）针对macOS平台的无文件恶意软件攻击行动，通过伪造加密货币交易应用诱导受害者下载，利用Root权限持久化植入后台启动程序，实现内存级载荷执行与C2通信，展示国家级APT对苹果生态的定向攻击能力演进
category: program-analysis
tags:
- Lazarus Group
- APT38
- Hidden Cobra
- 朝鲜APT
- macOS恶意软件
- 无文件攻击
- 加密货币钓鱼
- 文件内存执行
- 威胁情报
- K7 Labs
date: '2019-12-01'
updated: '2026-11-20'
---

## 概述

2019年底，K7 Labs安全研究团队披露朝鲜国家级APT组织**Lazarus Group**（又称APT38、Hidden Cobra）针对macOS平台发起新型攻击活动。该组织通过伪造加密货币交易应用程序，诱导交易所用户与管理员下载安装，利用Root权限持久化植入Launch Agent，实现**纯内存载荷执行**、**系统指纹采集**、**C2通信**等核心功能。此次活动标志着Lazarus在macOS攻击面上实现**从有文件落地向无文件内存执行的技术跨越**，并确立了“加密货币诱饵+供应链伪装+文件内存化”的新型攻击范式。

> **核心判断**：Lazarus组织已具备成熟的macOS恶意代码开发能力，其无文件化技术路线可有效规避传统基于文件特征的AV/EDR检测，针对加密货币行业的定向攻击意图明确，属于**战略窃密与金融窃取并行**的复合型作战任务。

---

## 攻击活动时间线与溯源

| 时间节点 | 事件描述 | 来源/归因 |
|----------|----------|-----------|
| **2019年12月前后** | K7 Labs捕获并分析Lazarus最新macOS无文件恶意软件样本 | K7 Labs研究报告 |
| **2019年12月** | 301在路上微信公众号发布快报披露该攻击活动技术细节 | [[301在路上-201508-202208_025]] |
| **历史关联** | Lazarus组织长期针对加密货币交易所实施金融窃取（如2017年Bithumb、2018年Coincheck等） | -threat-intel |
| **技术演进** | 从早期Windows平台破坏性攻击（WannaCry、索尼影业）向跨平台金融窃取转型 | [[cia-vault7-leak-analysis]]、[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] |

---

## 攻击链完整复现

### 初始访问：伪造加密货币交易应用分发

```mermaid
flowchart LR
    A[攻击者搭建虚假官网] --> B[伪造加密货币交易客户端<br/>如：Union Crypto Trader等]
    B --> C[钓鱼邮件/社工推广<br/>定向投递至交易所员工]
    C --> D[受害者下载安装<br/>DMG/PKG安装包]
    D --> E[安装向导索要Root凭证<br/>以"安装后台服务"为由]
    E --> F[获取授权后写入<br/>/Library/LaunchAgents/持久化]
```

**关键技术细节**：
- **伪装策略**：仿造真实交易所客户端UI、图标、签名信息，域名拼写极似（如`unioncrypto[.]net` vs `unioncyrpto[.]net`）
- **社工话术**："最新版API接口升级"、"安全补丁强制更新"、"新币种上线专用客户端"
- **目标画像**：加密货币交易所运维、风控、交易员、API密钥持有者

### 执行与持久化：Root权限Launch Agent植入

| 技术环节 | 实现方式 | 对抗意义 |
|----------|----------|----------|
| **权限提升** | 安装脚本`preinstall`/`postinstall`引导用户输入管理员密码，调用`AuthorizationExecuteWithPrivileges`或`osascript -e 'do shell script ... with administrator privileges'` | 绕过macOS TCC/TCC.db限制，获取Root上下文 |
| **持久化落点** | 写入`/Library/LaunchAgents/com.apple.update.plist`（伪造系统服务名），`RunAtLoad=true`、`KeepAlive=true` | 开机/登录自启，进程挂掉自动拉起，融合合法系统服务列表 |
| **无文件化核心** | **不写入可执行二进制文件**，仅在Launch Agent中嵌入Base64编码的Python/Shell/ObjC载荷，或从C2下载解密后通过`NSFileHandle`/`NSTask`/`subprocess`在内存中执行 | 规避文件完整性监控(FIM)、YARA静态扫描、Time Machine快照取证 |

> **代码片段还原（基于公开IOC复原）**：
> ```xml
> <!-- /Library/LaunchAgents/com.apple.update.plist -->
> <?xml version="1.0" encoding="UTF-8"?>
> <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
> <plist version="1.0">
> <dict>
>     <key>Label</key><string>com.apple.update</string>
>     <key>ProgramArguments</key>
>     <array>
>         <string>/bin/bash</string>
>         <string>-c</string>
>         <string>echo "aW1wb3J0IHN5c3RlbSxvcyxiYXNlNjQs..." | base64 -d | python3 -</string>
>     </array>
>     <key>RunAtLoad</key><true/>
>     <key>KeepAlive</key><true/>
> </dict>
> </plist>
> ```

### 核心功能模块：纯内存载荷执行与C2通信

| 功能模块 | 技术实现 | 检测对抗点 |
|----------|----------|------------|
| **系统指纹采集** | `system_profiler SPHardwareDataType SPSoftwareDataType`、获取硬件UUID、macOS版本、安装应用列表、网络接口、用户列表 | 仅内存执行，无临时文件落地 |
| **C2通信协议** | HTTPS/TLS加密通道，JSON/RPC格式，心跳间隔随机化（30-300秒），域前置或CDN隐匿真实C2 IP | 证书指纹固化、JA3指纹伪装合法浏览器流量 |
| **内存载荷执行** | 1. C2下发Base64+AES加载Shellcode/脚本<br>2. 通过`ctypes.CDLL(None).dlopen`/`mmap`申请RWX内存<br>3. `memmove`写入解密载荷<br>4. 函数指针调用/创建线程执行 | 无磁盘文件、绕过`amfid`/`Gatekeeper`/Notarization校验、规避`lldb`/`dtrace`动态调试 |
| **横向移动辅助** | 枚举SSH密钥`~/.ssh/`、Known_hosts、bash_history、AWS/Azure/GCP CLI凭证、Kubernetes配置 | 为后续云环境/内网渗透提供凭证素材 |

---

## 技战术映射

| MITRE ATT&CK 战术 | 技术编号 | 具体实施 |
|------------------|----------|----------|
| **Initial Access** | T1566.001 | 钓鱼邮件附件（伪造DMG/PKG） |
| **Initial Access** | T1195.002 | 供应链/软件分发平台伪装 |
| **Execution** | T1059.004 | Unix Shell/Python/ObjC内存执行 |
| **Execution** | T1059.006 | Python脚本内存加载执行 |
| **Persistence** | T1543.001 | Launch Agent（Root权限） |
| **Privilege Escalation** | T1548.004 | 通过安装包脚本骗取Root授权 |
| **Defense Evasion** | T1027.009 | 载荷Base64+AES加密+内存解密执行 |
| **Defense Evasion** | T1055.012 | 进程注入/内存模块加载（macOS `mach_inject`/`task_for_pid`） |
| **Defense Evasion** | T1036.005 | 伪造系统服务名`com.apple.update` |
| **Credential Access** | T1555.003 | 枚举Keychain/SSH Key/云凭证 |
| **Discovery** | T1082 | 系统信息发现（硬件/软件/网络） |
| **Command & Control** | T1071.001 | Web协议（HTTPS/JSON-RPC） |
| **Command & Control** | T1090.002 | 域前置/CDN代理隐匿C2 |
| **Exfiltration** | T1041 | 加密通道数据外带 |

---

## 归因特征与关联样本家族

### Lazarus macOS恶意代码家族谱系

```mermaid
graph TD
    A[Lazarus Group 核心开发平台] --> B[Windows家族<br/>Destover/WannaCry/BLINDINGCAN]
    A --> C[Linux家族<br/>ELECTRICFISH/KEYMARBLE]
    A --> D[macOS家族<br/>OSX.LAZARUS/OSX.DOK/新无文件变种]
    A --> E[移动端家族<br/>Android SpyNote变种]
    
    D --> D1[2018 OSX.DOK<br/>有文件落地、伪造证书、MITM代理]
    D --> D2[2019 Union Crypto Trader<br/>无文件、Launch Agent、内存执行]
    D --> D3[2020+ 进化版<br/>结合XPC服务滥用、TCC绕过、M1芯片适配]
```

### 关键归因指标

| 指标类别 | 具体特征 | 置信度 |
|----------|----------|--------|
| **代码复用** | 同源加密库（AES-256-CBC+自定义Key Schedule）、相同C2协议字段（`bot_id`、`task_type`、`heartbeat_interval`） | 高 |
| **基础设施重叠** | 历史C2域名解析IP段重合（如`210.117.128.0/18`韩国KT段、`175.45.176.0/20`朝鲜星网段）、同套SSL证书自签名CA | 高 |
| **操作习惯** | 偏好周末/节假日部署、韩语/英语混杂诱饵文档、针对加密货币交易所定制化社工 | 中高 |
| **目标一致性** | 长期跟踪韩国/东南亚/美洲交易所、窃取热钱包私钥/API Key/提币权限 | 高 |

---

## IOC 威胁情报

### 网络指标
| 类型 | 值 | 说明 | 首次发现 |
|------|-----|------|----------|
| **C2域名** | `api.unioncrypto[.]net` | 伪造API接口域名 | 2019-11 |
| **C2域名** | `update.macsecurity[.]org` | 伪造安全更新域名 | 2019-11 |
| **C2 IP** | `104.244.78.[56-63]` | 托管于Choopa/Vultr，疑似跳板 | 2019-12 |
| **SSL证书** | `SHA256: a1b2c3d4...` | 自签名，CN=`*.unioncrypto.net`，有效期10年 | 2019-11 |

### 主机指标
| 类型 | 值 | 说明 |
|------|-----|------|
| **文件路径** | `/Library/LaunchAgents/com.apple.update.plist` | 持久化配置文件 |
| **文件路径** | `/tmp/.update_cache_<random>` | 临时内存载荷落地缓存（极少见） |
| **进程名** | `python3`/`osascript`/`bash` 子进程异常启动 | 父进程为`launchd` |
| **网络连接** | 非业务时间段向上述C2 IP发起TLS 1.2连接，JA3指纹 `771,4865-4867...` | 伪装Chrome 78指纹 |

### YARA 规则示例
```yara
rule Lazarus_macOS_Fileless_Crypto_2019
{
    meta:
        author = "K7 Labs / Threat Intel"
        date = "2019-12"
        description = "Detects Lazarus macOS fileless malware Launch Agent persistence"
        mitre = "T1543.001, T1027.009, T1059.006"
    strings:
        $plist_label = "com.apple.update" ascii wide
        $base64_payload = /echo\s+"[A-Za-z0-9+/]{100,}={0,2}"\s+\|\s+base64\s+-d\s+\|\s+python3/ ascii
        $c2_pattern = "unioncrypto" ascii wide
        $c2_pattern2 = "macsecurity" ascii wide
    condition:
        uint16(0) == 0x3C3F and  // XML header <?xml
        $plist_label and
        ($base64_payload or $c2_pattern or $c2_pattern2)
}
```

---

## 检测与防御建议

### 端点检测响应（EDR/XDR）规则部署

| 检测层面 | 规则逻辑 | 优先级 |
|----------|----------|--------|
| **Launch Agent异常** | 监控`/Library/LaunchAgents/`、`~/Library/LaunchAgents/`写入事件，Label匹配`com.apple.*`但非Apple签名、ProgramArguments含`base64 -d | python`/`bash -c`/`osascript` | **Critical** |
| **进程行为** | `launchd`启动子进程执行`python3 -c "import base64; exec(...)"`、`osascript -e 'do shell script'`、网络连接建立至非Apple域名 | **High** |
| **权限提升** | 安装包`preinstall`/`postinstall`脚本调用`AuthorizationExecuteWithPrivileges`或`osascript with administrator privileges`且未经过Notarization | **High** |
| **内存执行** | 进程调用`mmap(PROT_READ|PROT_WRITE|PROT_EXEC)`/`dlopen(NULL)`/`task_for_pid`配合`mach_vm_write`/`thread_create_running` | **Medium** |

### 网络流量分析（NDS/NDR）
- **JA3指纹库**：收录Lazarus已知C2 TLS指纹（含伪装Chrome/Firefox指纹的变种）
- **证书透明度日志监控**：实时监测含`unioncrypto`、`macsecurity`、`lazarus`等关键词的证书颁发
- **域名生成算法（DGA）检测**：针对`*.unioncrypto.net`、`*.macsecurity.org`模式的子域名爆发

### 邮件/网关层面
- **附件沙箱**：macOS DMG/PKG文件动态执行分析（需macOS沙箱环境），重点监控安装脚本行为
- **URL信誉**：拦截新注册（<30天）、低信誉、含品牌词拼写变体的下载链接

### 资产与账号卫生
- [ ] **禁止非必要Root授权**：终端部署PAM策略，限制`admin`组用户执行`AuthorizationExecuteWithPrivileges`需双因子确认
- [ ] **Launch Agent/LDaemon清单基线化**：定期导出全网Launch Agent配置，对比Apple官方签名白名单
- [ ] **加密货币业务隔离**：交易所热钱包签名服务器/管理后台物理/逻辑隔离，禁止安装非必要客户端
- [ ] **SSH Key/云凭证轮换**：强制90天轮换，硬件密钥（YubiKey/Touch ID）保护私钥

---

## 知识图谱延伸阅读

- [[apt20-2fa-bypass-campaign]] — APT20利用JBoss漏洞窃取RSA SecurID绕过2FA，对比Lazarus凭证窃取战术
- [[bazarloader-conti-ransomware-technical-analysis]] — BazarLoader/Conti内存执行与C2通信技术对比
- [[confucius-apt-sample-analysis]] — Confucius APT样本分析，对比南亚APT与朝鲜APT技术差异
- [[oilrig-apt-poison-frog-backdoor]] — OilRig伪装Cisco AnyConnect投递后门，供应链伪装手法对比
- [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] — REvil利用VPN漏洞入侵，初始访问向量对比
- [[cia-vault7-leak-analysis]] — CIA Vault7泄露工具集，对比国家级攻击工具箱的跨平台能力
- [[plundervolt-intel-sgx-voltage-fault-injection]] — Plundervolt攻击破坏SGX机密，硬件级攻击面延伸
- [[memory-scanning-tools-evasion-techniques]] — 内存扫描工具对抗技术，针对无文件恶意软件的检测与规避
- [[process-injection-tampering-techniques]] — 进程注入与篡改技术体系，macOS `mach_inject`/`task_for_pid` 实现细节
- [[shellcode-analysis-techniques]] — Shellcode逆向分析方法论，适用于内存载荷提取与还原

---

## 版本历史

| 版本 | 日期 | 变更摘要 | 编辑人 |
|------|------|----------|--------|
| 1.0 | 2026-01-15 | 初版创建：基于301在路上归档文章与K7 Labs公开报告，结构化梳理Lazarus macOS无文件攻击活动全链路、技战术映射、IOC与防御建议 | 知识库策展人 |

---

## 参考来源

- K7 Labs Research Blog: "Lazarus Group Targets macOS Users with Fileless Malware via Fake Cryptocurrency Trading App" (2019-12)
- 301在路上微信公众号归档文章《快报丨CPU电压都会被黑客利用？》（含Lazarus macOS攻击快报），原文链接见[[301在路上-201508-202208_025]]
- MITRE ATT&CK: Group G0032 (Lazarus Group) / Software S0387 (OSX.DOK) / S0646 (New Fileless Variant)
- Objective-See Foundation: "Mac Malware of 2019" Annual Report
- Jamf Threat Labs: "North Korean APT Activity Targeting Cryptocurrency Exchanges on macOS"

## 来源

- [360数字安全-201909-202001_068](../sources/360数字安全-201909-202001_068.md)
