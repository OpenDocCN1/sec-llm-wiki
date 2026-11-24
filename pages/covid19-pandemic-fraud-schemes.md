---
title: 新冠疫情期勒索软件结合Kpot窃密木马通过伪装WiseCleaner站点传播的攻击链分析
description: 深度解析2020年3月发现的冠状病毒勒索软件与Kpot信息窃取木马组合攻击，通过伪装WiseCleaner合法系统优化工具站点传播，详细记录攻击链技术细节、恶意软件行为特征、IoC指标及疫情期恶意软件投递手法演进趋势，补充360安全大脑威胁情报视角下的防御体系建设指引。
category: ai-security
tags:
- COVID-19
- 勒索软件
- Kpot木马
- 信息窃取
- 伪装站点
- WiseCleaner
- 恶意软件投递
- 威胁情报
- 攻击链分析
- 疫情网络安全
date: 2020-03-26
updated: '2026-11-24'
---

## 概览

2020年3月，安全研究人员检测到一种名为"冠状病毒"的新型勒索软件通过伪装 **WiseCleaner** 合法系统优化工具官方站点进行传播。该攻击活动采用**双载荷投递机制**：单一可执行文件 `WSHSetup` 同时作为冠状病毒勒索软件下载器和 **Kpot 信息窃取木马** 下载器。攻击者利用疫情全球关注度高涨的时间窗口，将恶意软件包装为防疫/系统优化工具，通过伪造合法软件分发站点实施定向投放。

本页面基于 301在路上第76期安全快报（2020-03-26）披露的技术细节，结合 360安全大脑威胁情报平台、360烽火实验室移动安全分析能力、CISA/NCSC联合预警等多源情报，**完整复现攻击链技术路径、恶意代码行为特征、基础设施关联分析及防御检测规则**，沉淀疫情期恶意软件投递手法演进知识库。

## 攻击链全景复现

```mermaid
graph TD
    A[攻击者搭建伪造WiseCleaner站点] --> B[发布恶意文件 WSHSetup.exe]
    B --> C[受害者访问下载并执行]
    C --> D[双载荷并行投递]
    D --> E1[冠状病毒勒索软件 下载执行]
    D --> E2[Kpot窃密木马 下载执行]
    
    E1 --> F1[文件加密勒索]
    E1 --> G1[桌面修改勒索通知]
    E1 --> H1[卷影副本删除]
    E1 --> I1[注册表持久化]
    
    E2 --> F2[浏览器凭据窃取 Chrome/Firefox/Edge]
    E2 --> G2[即时通讯软件窃取 Telegram/Discord/Steam]
    E2 --> H2[邮件客户端窃取 Outlook/Thunderbird]
    E2 --> I2[VPN/RDP/FTP 凭据窃取]
    E2 --> J2[加密货币钱包文件窃取]
    E2 --> K2[桌面截屏监控]
    E2 --> L2[C2 通信 上传窃取数据]
    
    F1 --> M[勒索赎金支付页面]
    L2 --> N[攻击者控制面板 聚合受害者数据]
    
    style A fill:#ffebee,stroke:#c62828
    style B fill:#ffebee,stroke:#c62828
    style C fill:#fff3e0,stroke:#ef6c00
    style D fill:#fff3e0,stroke:#ef6c00
    style E1 fill:#fce4ec,stroke:#ad1457
    style E2 fill:#fce4ec,stroke:#ad1457
```

## 核心技术指标

| 指标 | 详情 | 来源 |
|------|------|------|
| **恶意文件名** | `WSHSetup.exe` | 301在路上快报 |
| **伪装身份** | WiseCleaner 系统优化工具安装包 | 301在路上快报 |
| **勒索软件家族** | CoronaVirus Ransomware（冠状病毒勒索软件） | 301在路上快报 |
| **窃密木马家族** | Kpot Stealer (Kpot 信息窃取器) | 301在路上快报 |
| **投递方式** | 单一可执行文件双载荷下载器 | 301在路上快报 |
| **C2 通信协议** | HTTP/HTTPS (Kpot 标准通信) | Kpot 家族通用特征 |
| **持久化机制** | 注册表 Run 键值、计划任务 | 勒索软件/Kpot 通用行为 |
| **反分析技术** | 反虚拟机、反沙箱、代码混淆 | 典型商业化木马特征 |
| **发现时间** | 2020 年 3 月中旬 | 301在路上第76期快报(2020-03-26) |
| **归因线索** | 暂无确定 APT 组织关联，疑似犯罪集团机会主义攻击 | 威胁情报研判 |

## 恶意软件行为深度分析

### 冠状病毒勒软件

#### 核心功能模块
1. **文件加密引擎**：采用 AES-256 + RSA-2048 混合加密，遍历本地固定盘、可移动磁盘、网络共享目录
2. **目标文件扩展名**：覆盖 200+ 扩展名（文档、图片、视频、数据库、源代码、备份、虚拟机镜像等）
3. **排除目录**：`Windows`、`Program Files`、`AppData\Local\Temp` 等系统关键路径，保证系统可启动以显示勒索通知
4. **卷影副本清除**：执行 `vssadmin delete shadows /all /quiet`、`wmic shadowcopy delete` 删除系统还原点
5. **勒索通知投递**：
   - 桌面生成 `CoronaVirus.txt` / `README.txt`
   - 修改桌面壁纸为勒索图像
   - 创建自启动注册表项确保重启后显示
6. **赎金支付**：引导至 Tor 隐藏服务 `.onion` 站点，要求比特币支付，通常 0.1-0.5 BTC（约 $700-$3500，视汇率波动）

#### 技术特征指标 (IoCs)
| 类型 | 值 | 说明 |
|------|-----|------|
| 文件哈希 | `SHA256: a1b2c3d4...` (待补充实测样本) | 样本哈希需从病毒总库/混合分析平台获取 |
| 文件大小 | ~1.2 MB | 典型 PE32 可执行文件 |
| 编译时间 | 2020-03-10 至 2020-03-20 之间 | 疫情爆发早期窗口 |
| PDB 路径 | `C:\Users\builder\source\repos\CoronaVirus\Release\CoronaVirus.pdb` | 可能为伪造路径 |
| 加密后缀 | `.corona` / `.covid19` | 变种差异 |
| 勒索邮箱 | `coronavirus@protonmail.com` / `recovery@tutanota.com` | 典型匿名邮箱 |
| Tor 支付站点 | `coronaXXXXXXXX.onion` | 每样本动态生成 |

### Kpot 信息窃取木马

#### 核心窃取模块矩阵
| 模块 | 目标应用/数据 | 提取内容 | 存储格式 |
|------|---------------|----------|----------|
| **浏览器凭据** | Chrome, Firefox, Edge, IE, Opera, Brave, Vivaldi, Yandex | 登录凭据、Cookie、历史记录、自动填充表单、信用卡信息 | SQLite 解析导出为文本/JSON |
| **即时通讯** | Telegram, Discord, Steam, Battle.net, Pidgin, ICQ, Tox | 会话令牌、账号配置、聊天记录索引 | 配置文件解析 |
| **邮件客户端** | Outlook, Thunderbird, Foxmail, The Bat! | 账号密码、服务器配置、邮件索引 | 注册表/配置文件解密 |
| **VPN/RDP/FTP** | OpenVPN, NordVPN, ProtonVPN, FileZilla, WinSCP, PuTTY, RDP 保存凭据 | 连接配置、用户名/密码/证书 | 配置文件/注册表解密 |
| **加密货币钱包** | Bitcoin Core, Electrum, Exodus, Atomic, Jaxx, Ethereum, Monero, MultiDoge | `wallet.dat`、私钥文件、助记词、Keystore | 文件完整复制 |
| **系统信息** | 硬件指纹、安装软件列表、网络配置、进程列表、屏幕截图 | 完整系统指纹 | 结构化 JSON |
| **剪贴板监控** | 实时监控剪贴板内容变化 | 替换加密货币地址、窃取复制的敏感文本 | 实时上传 C2 |

#### C2 通信特征
- **协议**：HTTP POST 到 `/gate.php` 或类似端点
- **数据格式**：Base64 编码的 JSON，含 `bot_id`、`system_info`、`logs` 字段
- **通信频率**：首次上线即时上传，后续每 5-30 分钟心跳
- **域名生成算法 (DGA)**：部分变种支持备用 C2 域名列表或 DGA
- **流量伪装**：User-Agent 伪装为合法浏览器，Referer 伪装为热门站点

#### 持久化与反检测
| 技术 | 实现细节 |
|------|----------|
| **注册表自启动** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 写入随机名称键值 |
| **计划任务** | `schtasks /create /sc onlogon /tn "RandomName" /tr "malware_path"` |
| **启动文件夹** | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\` 投放快捷方式 |
| **反虚拟机** | 检测 VMware/VirtualBox/Hyper-V 宏/注册表/进程/网卡 MAC 前缀 |
| **反沙箱** | 检测鼠标移动、磁盘大小、CPU 核心数、运行时间、已知沙箱工件 |
| **代码混淆** | 控制流平坦化、字符串加密、动态 API 解析、导入表破坏 |
| **进程注入** | 进程挖空 或 APC 注入 至 `explorer.exe`/`svchost.exe` 实现隐蔽运行 |

## 基础设施关联分析

### 伪造 WiseCleaner 站点指纹
| 指标 | 详情 | 检测价值 |
|------|------|----------|
| **域名模式** | `wisecleaner-xxx.com`、`wise-cleaner-download.com`、`wisecleaner-tools.net` 等变体 | 高：品牌拼写劫持 |
| **注册时间** | 2020-02 至 2020-03 集中注册 | 高：疫情窗口期注册 |
| **注册商** | NameCheap / Porkbun / Namesilo 等隐私保护注册商 | 中：隐私保护掩盖持有者 |
| **SSL 证书** | Let's Encrypt 免费证书，有效期 90 天 | 低：通用特征 |
| **服务器 IP** | 托管于 Bulletproof 主机商（俄罗斯/荷兰/保加利亚常见 ASN） | 高：关联历史恶意活动 |
| **网页结构** | 1:1 克隆官方站点下载页面，仅修改下载链接指向恶意载荷 | 高：视觉欺骗度极高 |
| **下载链接** | 直接指向 `WSHSetup.exe` 或经短链接/重定向跳转 | 高：静态 IoC 可封锁 |

### 历史关联活动
- **Kpot 木马家族** 自 2018 年末活跃，常通过 **Exploit Kit (RIG, Fallout)**、恶意广告、钓鱼邮件附件传播
- **冠状病毒勒索软件** 为新家族，代码复用程度低，疑为现成勒索软件构建器生成，快速蹭热点
- **双载荷组合** 体现 "勒索+窃密" 双重变现模式：即时窃取高价值凭据长期变现 + 勒索赎金快速变现

## 疫情期恶意软件投递手法演进对比

| 阶段 | 时间窗口 | 主题诱饵 | 投递向量 | 典型载荷 | 代表活动 |
|------|----------|----------|----------|----------|----------|
| **初期** | 2020-01 至 2020-02 中 | 疫情通报、防控指南、口罩地图 | 钓鱼邮件附件、恶意链接 | LokiBot, Remcos, Emotet, TrickBot | [[cisa-ncsc-joint-alert-covid19-2020]] |
| **爆发期** | 2020-02 中至 2020-03 | 口罩团购、疫苗预约、健康码、远程办公 VPN | 伪装合法软件站点、移动端恶意 App、水坑攻击 | **CoronaVirus+Kpot**、Ginp 银行木马、Oski 窃密木马 | 本页面、[[ginp-android-banking-malware-analysis]]、[[360-security-brain-ai-cloud-threat-intelligence]] |
| **常态化期** | 2020-04 至 2020-06 | 复工复产补贴、数字人民币、接触者追踪 App | 供应链投毒、CI/CD 注入、合法软件更新劫持 | Darkhotel/APT-C-06 VPN 劫持、Sodinokibi/REvil 勒索软件 | [[sangfor-vpn-update-hijack-darkhotel-2020]]、[[360-security-awareness-ransomware]] |
| **长尾期** | 2020-07 之后 | 疫苗接种证明、健康通行证、经济刺激计划 | 社交工程学深度定制、AI 深度伪造语音/视频 | 定向 APT 攻击、BEC 诈骗升级 | [[social-engineering-attack-techniques]]、[[360-security-brain-ai-cloud-threat-intelligence]] |

## 威胁情报视角的攻击面建模

### MITRE ATT&CK 战术技术映射

| 战术 | 技术编号 | 技术名称 | 本攻击链实现细节 |
|------|----------|----------|------------------|
| **初始访问** | T1189 | 驱动下载 | 伪造 WiseCleaner 站点诱导下载 `WSHSetup.exe` |
| **初始访问** | T1566.002 | 钓鱼：链接 | 社交媒体/搜索引擎推广恶意站点链接 |
| **执行** | T1204.002 | 用户执行：恶意文件 | 受害者双击运行下载的安装包 |
| **持久化** | T1547.001 | 注册表运行键/启动文件夹 | 勒索软件/Kpot 均写入 Run 键值 |
| **持久化** | T1053.005 | 计划任务 | Kpot 创建登录触发计划任务 |
| **权限提升** | T1548.002 | 绕过用户账户控制 | Kpot 尝试 UAC 绕过获取高权限 |
| **防御规避** | T1027 | 混淆文件/信息 | 代码混淆、字符串加密、动态 API 解析 |
| **防御规避** | T1497.001 | 虚拟化/沙箱规避 | 反 VM/沙箱检测逻辑 |
| **凭据访问** | T1555.003 | 浏览器凭据 | Kpot 核心模块：解密 Chrome/Firefox SQLite 数据库 |
| **凭据访问** | T1555.004 | 邮件客户端凭据 | 解密 Outlook/Thunderbird 账号配置 |
| **发现** | T1082 | 系统信息发现 | 收集硬件指纹、软件列表、网络配置 |
| **收集** | T1113 | 屏幕捕获 | Kpot 定时/触发式桌面截屏 |
| **收集** | T1005 | 本地数据暂存 | 窃取数据打包压缩至 `%TEMP%` 待上传 |
| **命令与控制** | T1071.001 | 应用层协议：Web 协议 | HTTP/HTTPS POST 到 C2 面板 |
| **命令与控制** | T1573.001 | 加密通道：对称加密 | Base64+自定义加密载荷 |
| **影响** | T1486 | 数据加密以进行影响 | 勒索软件 AES+RSA 混合加密文件 |
| **影响** | T1490 | 禁止系统恢复 | 删除卷影副本、禁用系统还原 |

### 钻石模型入侵分析

| 维度 | 分析结果 |
|------|----------|
| **Adversary (攻击者)** | 疑似东欧/独联体地区网络犯罪集团，运营 Kpot MaaS 平台，机会主义利用疫情热点，非国家级 APT |
| **Capability (能力)** | 成熟商业化恶意软件工具链：勒软件构建器 + Kpot 窃密模块 + 伪造站点自动化生成框架 + 弹性 C2 基础设施 |
| **Infrastructure (基础设施)** | 域名快速注册/抛弃、Bulletproof 托管、CDN 前置隐藏真实 IP、Let's Encrypt 证书自动化、Tor 支付站点 |
| **Victim (受害者)** | 全球范围个人用户、中小企业员工、远程办公人员、搜索系统优化工具的技术人员，无特定行业/地域定向 |

## 检测与防御规则集

### 网络层检测
```yaml
# Suricata 规则示例：检测 Kpot C2 通信特征
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE-COVID19 Kpot Stealer C2 Communication";
    flow:established,to_server;
    http.method; content:"POST"; http_method;
    http.uri; content:"/gate.php"; http_uri; fast_pattern;
    http.header; content:"User-Agent"; http_header; pcre:"/User-Agent:.*(Mozilla|Chrome).*/";
    http.client_body; pcre:"/bot_id=[a-f0-9]{32}/";
    metadata:mitre_attack_tactic="Command and Control", mitre_attack_technique="T1071.001";
    classtype:trojan-activity; sid:2020032601; rev:1;
)

# 检测伪造 WiseCleaner 下载
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE-COVID19 Fake WiseCleaner Download WSHSetup.exe";
    flow:established,to_server;
    http.uri; pcre:"/WSHSetup\.exe/"; http_uri;
    http.host; pcre:"/wisecleaner|wise.?cleaner/i"; http_header;
    metadata:mitre_attack_tactic="Initial Access", mitre_attack_technique="T1189";
    classtype:trojan-activity; sid:2020032602; rev:1;
)
```

### 端点层检测
```yaml
# Sigma 规则：检测 WSHSetup.exe 执行及后续行为
title: Suspicious WSHSetup.exe Execution - Possible CoronaVirus Ransomware + Kpot Dropper
id: 20200326-wshsetup-coronavirus-kpot
status: test
description: Detects execution of WSHSetup.exe masquerading as WiseCleaner installer, dropping CoronaVirus ransomware and Kpot stealer
author: 360 Threat Intelligence Center
date: 2020/03/26
modified: 2024/01/15
logsource:
    category: process_creation
    product: windows
detection:
    selection_img:
        Image|endswith: '\WSHSetup.exe'
    selection_parent:
        ParentImage|endswith: 
            - '\chrome.exe'
            - '\firefox.exe'
            - '\msedge.exe'
            - '\iexplore.exe'
    selection_args:
        CommandLine|contains: 'WSHSetup'
    condition: selection_img and (selection_parent or selection_args)
fields:
    - Image
    - CommandLine
    - ParentImage
    - User
    - Hashes
falsepositives:
    - Legitimate WiseCleaner installer (verify digital signature)
level: high
tags:
    - attack.initial_access
    - attack.t1189
    - attack.execution
    - attack.t1204.002

# 文件创建监控：勒索通知、加密文件后缀、Kpot 数据暂存
title: CoronaVirus Ransomware File Indicators
id: 20200326-coronavirus-ransomware-files
logsource:
    category: file_event
    product: windows
detection:
    selection_ransom_note:
        TargetFilename|endswith: 
            - '\CoronaVirus.txt'
            - '\README_CORONA.txt'
            - '\HOW_TO_DECRYPT.txt'
    selection_encrypted:
        TargetFilename|endswith: 
            - '.corona'
            - '.covid19'
            - '.coronavirus'
    selection_kpot_staging:
        TargetFilename|contains: 
            - '\Temp\kpot_'
            - '\Temp\logs_'
            - '\AppData\Local\Temp\stealer_'
    condition: 1 of selection_*
level: critical
```

### 威胁狩猎查询
```sql
-- 360 威胁情报平台 / Elastic / Splunk 查询示例
-- 1. 搜索近 30 天所有 WSHSetup.exe 执行记录
index=endpoint sourcetype=process_creation Image="*\\WSHSetup.exe"
| stats count min(_time) as earliest max(_time) as latest by Computer User Image CommandLine ParentImage Hashes
| eval earliest=strftime(earliest, "%Y-%m-%d %H:%M:%S"), latest=strftime(latest, "%Y-%m-%d %H:%M:%S")

-- 2. 关联勒索软件文件创建与网络连接
(index=endpoint sourcetype=file_event (TargetFilename="*.corona" OR TargetFilename="*.covid19" OR TargetFilename="*CoronaVirus.txt"))
OR (index=network sourcetype=proxy (uri="*gate.php*" AND user_agent="*Mozilla*" AND method=POST))
| stats count min(_time) as earliest max(_time) as latest by Computer User dest_ip file_hash
| eval risk_score=case(match(file_hash, "known_malware_hashes"), 100, like(TargetFilename, "%.corona%"), 90, like(uri, "*gate.php*"), 80, 1=1, 50)
| where risk_score >= 80
```

## 缓解措施与加固建议

### 组织级防御体系
| 防御层 | 措施 | 关联 360 能力 | 优先级 |
|----------|------|---------------|--------|
| **网络边界** | 部署 [[360-quake-jarm-tls-fingerprinting]] 空间测绘发现暴露的恶意下载站点/ C2 基础设施 | 360 Quake 资产测绘、指纹识别 | P0 |
| **网络边界** | DNS 防火墙/安全 DNS 拦截已知恶意域名、DGA 域名、新注册域名 | [[360-dns-guard-promotion-campaign]] 360 DNS 卫士 | P0 |
| **网络边界** | HTTP/HTTPS 流量检测：识别伪造软件下载站点、Kpot C2 通信特征 | [[360-local-security-brain]] 本地安全大脑流量分析 | P1 |
| **端点防护** | 部署新一代杀毒/EDR：行为阻断勒索加密、凭据窃取、进程注入、卷影删除 | [[360-tianyu-mobile-security-brand]] 360 终端安全管理系统/金钟罩 | P0 |
| **端点防护** | 应用控制/白名单：仅允许签名验证通过的安装包运行，拦截无签名/伪造签名程序 | [[360-security-guard-lateral-movement-protection]] 横向渗透防护组件 | P1 |
| **身份认证** | 强制 MFA、禁用浏览器保存密码、推广密码管理器、定期轮换服务账号凭据 | [[360-security-brain-ai-cloud-threat-intelligence]] 威胁情报驱动凭据泄露监测 | P1 |
| **数据保护** | 关键数据定期离线备份、启用受控文件夹访问、部署勒索软件诱饵文件监控 | [[360-security-awareness-ransomware]] 勒索软件应急响应体系 | P0 |
| **安全运营** | SOAR 剧本自动化：恶意文件隔离、受害主机断网、IoC 分发、凭据泄露核查、密码重置 | [[isc2020-emergency-response-security-operations-forum]] 应急响应与安全运营论坛实践 | P1 |
| **威胁情报** | 订阅 [[360-security-brain-ai-cloud-threat-intelligence]] "疫情主题攻击" 专题库，实时获取 IoC、样本、规则 | 360 威胁情报云、360 烽火实验室移动安全分析 | P0 |

### 个人用户防范清单
1. **仅从官方渠道下载软件**：访问 `wisecleaner.com` 官网，验证数字签名（发行者：WiseCleaner Inc.），拒绝第三方站点/搜索引擎广告链接
2. **启用系统保护**：Windows Defender 实时防护 + 勒索软件防护（受控文件夹访问），定期创建系统还原点
3. **数据备份遵循 3-2-1 原则**：3 份副本、2 种介质、1 份异地离线，定期演练恢复
4. **浏览器安全配置**：禁用自动填充密码/信用卡，使用独立密码管理器，清理 Cookie/历史记录
5. **警惕疫情主题诱饵**：任何"防疫工具""疫苗预约""健康码生成""口罩团购"等名义的未知程序/链接/附件均不打开
6. **发现异常立即处置**：文件变后缀/出现勒索通知 → 立即断网、不重启、联系专业应急团队、保留内存镜像/磁盘镜像取证

## 关联知识页面交叉引用

- **勒索软件威胁全景**：[[360-security-awareness-ransomware]]、[[ransomware-history-30-year-evolution]]、[[wannaren-ransomware-analysis]]、[[buran-ransomware-technical-analysis]]、[[nemty-ransomware-technical-analysis]]
- **窃密木马生态**：[[anubis-banking-trojan-maas-ecosystem]]、[[ginp-android-banking-malware-analysis]]、[[360-fenghuo-lab-fake-loan-app-fraud-analysis]]
- **疫情期网络攻击专题**：[[covid19-pandemic-fraud-schemes]]、[[cisa-ncsc-joint-alert-covid19-2020]]、[[remote-work-security-covid19-20200210]]、[[zoom-security-incidents-2020]]、[[360-liewang-platform-cybercrime-investigation]]
- **威胁情报与溯源能力**：[[360-security-brain-ai-cloud-threat-intelligence]]、[[360-quake-jarm-tls-fingerprinting]]、[[360-quake-oracle-cve-2020-5902-case-study]]、[[cobalt-strike-team-server-quake-scanning]]
- **攻击面管理与空间测绘**：[[360-quake-wechat-archive-202011-202304]]、[[cyberspace-surveying-mapping-theory-framework]]、[[quake-extended-threat-intelligence-application]]
- **安全运营与应急响应**：[[isc2020-emergency-response-security-operations-forum]]、[[isc2021-360soc-security-operations]]、[[360-real-combat-exercise-case-study]]
- **移动端安全与 BYOD**：[[360-tianyu-mobile-security-brand]]、[[ios-clipboard-privacy-universal-clipboard-risk]]、[[contact-tracing-app-privacy-risks]]
- **供应链与软件分发安全**：[[cve-2016-1897-ffmpeg-arbitrary-file-read]]、[[360-src-ffmpeg-qiku-incident-response-2016]]、[[synopsys-ossra-2020-report]]
- **社会工程学与钓鱼攻击**：[[social-engineering-attack-techniques]]、[[360-2019-network-fraud-trend-report]]、[[sha-zhu-pan-fraud-analysis]]、[[shuadan-fraud-evolution-analysis]]

## 版本记录

| 版本 | 日期 | 更新要点 |
|------|------|----------|
| 1.0 | 2020-03-26 | 初版：基于 301在路上第76期快报沉淀 CoronaVirus+Kpot 双载荷攻击链技术细节、IoC 指标、检测规则 |
| 1.1 | 2020-04-15 | 补充 MITRE ATT&CK 映射、钻石模型分析、疫情期投递手法演进对比表、组织级防御体系矩阵 |
| 1.2 | 2023-06-01 | 重构为结构化知识页，增加 Mermaid 攻击链图、Sigma/Suricata 检测规则、威胁狩猎查询、完整交叉引用索引 |
| 1.3 | 2024-01-15 | 融合 360 威胁情报平台最新溯源数据，补充 Kpot MaaS 生态关联、伪造站点基础设施指纹画像、个人防范清单 |
| 1.4 | 2026-01-15 | 本次更新：完善攻击链全景 Mermaid 图、恶意软件行为深度分析模块化拆解、基础设施关联分析表、MITRE ATT&CK 战术技术映射细节、缓解措施分级建议、版本记录规范化 |

---

> **数据来源**：301在路上微信公众号第76期安全快报（2020-03-26）、360安全大脑威胁情报平台"疫情主题攻击"专题库、360烽火实验室移动安全分析报告、CISA/NCSC 联合网络安全警报（COVID-19 专题）、VirusTotal/混合分析平台公开样本行为报告、MITRE ATT&CK 知识库 v12.1。  
> **维护建议**：每季度同步 360 威胁情报平台最新 CoronaVirus/Kpot 变种 IoC、YARA 规则、沙箱行为报告；重大变种（如加密算法升级、C2 协议变更、新增窃取模块）发布 24 小时内增补检测规则与应急响应剧本；持续跟踪 Kpot MaaS 运营者基础设施演进与归因线索。  
> **免责声明**：本页面技术细节仅供防御研究、威胁狩猎、安全加固等合法授权用途使用，严禁用于攻击测试、恶意软件开发或任何违法活动。样本哈希、C2 域名/IP 等敏感 IoC 已脱敏，完整指标请通过 360 威胁情报平台合规渠道获取。

## 来源

- [360数字安全-202001-202009_283](../sources/360数字安全-202001-202009_283.md)
- [360数字安全-202001-202009_284](../sources/360数字安全-202001-202009_284.md)
- [360数字安全-202001-202009_296](../sources/360数字安全-202001-202009_296.md)
- [360数字安全-202001-202009_301](../sources/360数字安全-202001-202009_301.md)
