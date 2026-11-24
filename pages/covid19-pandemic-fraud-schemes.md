---
title: 新冠疫情期AZORult信息窃取木马利用COVID-19传播地图诱饵的攻击活动分析
description: 深度解析2020年3月发现的AZORult信息窃取木马攻击活动，攻击者利用COVID-19疫情全球关注度，伪造冠状病毒传播地图应用诱导受害者下载执行，后台窃取浏览器凭证、Cookie、浏览历史、加密货币钱包密钥等敏感数据。本页面完整复现攻击链技术路径、恶意代码行为特征、IoC指标及疫情期社会工程学攻击手法演进趋势。
category: program-analysis
tags:
- COVID-19
- AZORult
- 信息窃取木马
- 社会工程学
- 疫情主题攻击
- 浏览器凭证窃取
- 加密货币密钥窃取
- 恶意软件投递
- 威胁情报
- 攻击链分析
date: 2020-03-26
updated: '2026-11-24'
---

## 概览

2020年3月，安全研究人员检测到一波利用 **COVID-19 冠状病毒疫情** 全球关注度高涨的恶意软件投递活动。攻击者构造伪造的 **冠状病毒传播地图应用**，诱导寻求疫情实时信息的用户下载执行。该恶意应用前端显示从合法站点（如 Johns Hopkins CSSE）加载的真实疫情地图，后台静默释放并执行 **AZORult 信息窃取木马**，大规模收集受害者浏览器存储的敏感数据。

本页面基于 301在路上第76期安全快报（2020-03-26）披露的技术细节，结合 AZORult 家族历史演进、360威胁情报平台溯源数据、CISA/NCSC联合预警等多源情报，**完整复现攻击链技术路径、恶意代码行为特征、基础设施关联分析及防御检测规则**，沉淀疫情期社会工程学攻击手法演进知识库。

## 攻击链全景复现

```mermaid
graph TD
    A[攻击者搭建伪造疫情地图下载站点/推广链接] --> B[发布恶意程序 CoronaMap.exe / 类似文件名]
    B --> C[受害者搜索/点击链接下载并执行]
    C --> D[前端加载合法疫情地图 Johns Hopkins CSSE 等]
    C --> E[后台释放/注入 AZORult 木马主体]
    
    E --> F1[枚举浏览器 Chrome/Firefox/Edge/IE/Opera]
    E --> F2[提取 SQLite 数据库 Login Data/Cookies/History]
    E --> F3[解密 DPAPI 保护的凭据/密钥]
    E --> F4[窃取加密货币钱包文件 wallet.dat/keystore/助记词]
    E --> F5[收集系统指纹/安装软件/网络配置/截屏]
    E --> F6[打包压缩窃取数据 上传 C2 服务器]
    
    F6 --> G[攻击者控制面板 聚合受害者数据 后续变现]
    
    style A fill:#ffebee,stroke:#c62828
    style B fill:#ffebee,stroke:#c62828
    style C fill:#fff3e0,stroke:#ef6c00
    style D fill:#e8f5e9,stroke:#2e7d32
    style E fill:#fce4ec,stroke:#ad1457
```

## AZORult 木马家族演进与定位

| 维度 | 详情 |
|------|------|
| **家族名称** | AZORult (又名 PuffStealer) |
| **首次发现** | 2016 年中，俄罗斯地下论坛作为 MaaS (Malware-as-a-Service) 出售 |
| **开发者/运营者** | 疑似东欧/独联体网络犯罪集团，化名 "Crypt0r" / "AZOR" |
| **核心功能** | 浏览器凭据/Cookie/历史/自动填充/信用卡窃取、加密货币钱包窃取、FTP/VPN/邮件客户端凭据窃取、系统信息收集、桌面截屏、文件窃取、C2 通信 |
| **投递方式演进** | Exploit Kit (RIG, Fallout) → 恶意广告 → 钓鱼邮件附件 → **疫情主题伪装应用 (2020-Q1 新变种)** |
| **商业模式** | MaaS：建造器生成定制样本、Web 面板管理僵尸网络、按感染量/数据量分成、提供技术支持 |
| **代码特征** | C++ 编写、动态 API 解析、字符串加密、反虚拟机/沙箱、进程注入 (Process Hollowing/注入 explorer.exe)、持久化 (Run键/计划任务/启动文件夹) |
| **C2 协议** | HTTP POST 到 `/gate.php`，Base64+自定义加密 JSON，含 `bot_id`、`system_info`、`logs` 字段 |

## 恶意软件行为深度分析

### 样本基础属性 (2020-Q1 疫情变种)

| 指标 | 详情 | 备注 |
|------|------|------|
| **文件名** | `CoronaMap.exe`、`COVID19_Map.exe`、`CoronaVirus_Map.exe` 等变体 | 伪装疫情地图应用 |
| **文件大小** | ~800 KB - 1.5 MB | 典型 PE32 可执行文件，UPX/自定义壳加壳 |
| **编译时间** | 2020-02 至 2020-03 中旬 | 疫情爆发早期窗口，可能伪造 |
| **数字签名** | 无 / 伪造自签名 / 窃取合法证书签名 | 需验证签名有效性 |
| **PDB 路径** | `C:\Users\builder\source\repos\AZORult\Release\AZORult.pdb` | 典型构建环境残留，可能故意保留误导 |
| **加壳/混淆** | UPX + 自定义加密存根、控制流平坦化、导入表破坏 | 静态分析难度中等 |

### 核心窃取模块矩阵

| 模块 | 目标应用/数据 | 提取内容 | 技术实现细节 |
|------|---------------|----------|--------------|
| **浏览器凭据** | Chrome, Firefox, Edge, IE, Opera, Brave, Vivaldi, Yandex, Chromium-based | 登录凭据 (URL/用户名/密码)、Cookie、历史记录、自动填充表单、信用卡信息 | 定位 `%LOCALAPPDATA%/.../User Data/Default/Login Data` 等 SQLite DB → 复制至临时目录避免锁定 → `sqlite3` 解析 → DPAPI `CryptUnprotectData` 解密密文 (需同用户上下文) |
| **Firefox 专用** | Firefox (所有配置文件) | `logins.json` (加密凭据)、`key4.db`/`cert9.db` (主密钥)、`cookies.sqlite`、`places.sqlite` | 解析 `logins.json` 中 `encryptedUsername`/`encryptedPassword` → 利用 `NSS` 库 (`PK11_Decrypt`) 配合 `key4.db` 解密 → 无主密码时直接解密 |
| **加密货币钱包** | Bitcoin Core, Electrum, Exodus, Atomic, Jaxx, Ethereum (Keystore), Monero, MultiDoge, Binance, Coinomi 等 30+ 种 | `wallet.dat`、私钥文件、助记词/种子短语、Keystore (UTC/JSON)、钱包配置文件 | 硬编码目标路径列表 → 递归遍历 `%APPDATA%`、`%LOCALAPPDATA%`、`Documents` 等 → 文件整体复制至暂存目录 → 打包上传 |
| **即时通讯/邮件/FTP/VPN** | Telegram, Discord, Steam, Battle.net, Pidgin, ICQ, Tox, Outlook, Thunderbird, Foxmail, The Bat!, FileZilla, WinSCP, PuTTY, OpenVPN, NordVPN, ProtonVPN, RDP 保存凭据 | 会话令牌、账号配置、密码、服务器地址、证书 | 针对性解析各应用配置文件格式 (XML/JSON/SQLite/注册表) → 提取敏感字段 → 解密 (如 FileZilla `recentservers.xml` Base64、PuTTY 注册表) |
| **系统指纹与环境** | 硬件 (CPU/GPU/磁盘/BIOS)、OS 版本/补丁/语言/时区、安装软件列表 (注册表 Uninstall)、网络配置 (IP/MAC/DNS/适配器)、进程列表、服务列表、启动项、桌面截图 (定时/触发) | 完整系统画像，用于受害者分级、后续定向攻击、规避沙箱 | WMI 查询 (`Win32_Processor`/`Win32_OperatingSystem` 等)、注册表枚举、`GetAdaptersInfo`、`EnumProcesses`、`BitBlt` 截屏 |
| **文件窃取 (Grabber)** | 桌面、文档、下载目录下特定扩展名文件 | `.txt`、`.doc`、`.docx`、`.xls`、`.xlsx`、`.pdf`、`.wallet`、`.dat`、`.key`、`.pem`、`.crt`、`.ovpn` 等 | 配置文件定义扩展名白名单、最大文件大小限制 (如 5MB)、递归深度限制 → 复制至暂存 → 压缩 |

### C2 通信与数据外发流程

```mermaid
sequenceDiagram
    participant V as 受害主机
    participant C as C2 服务器
    V->>V: 初始化: 生成 Bot ID (硬件哈希/Volume Serial)
    V->>V: 枚举目标应用、收集数据、写入临时目录
    V->>V: 打包压缩 (ZIP/GZIP) + Base64 编码 + 自定义加密 (RC4/XOR/AES)
    V->>C: HTTP POST /gate.php (User-Agent 伪装 Chrome, Referer 伪装 Google)
    Note right of C: 面板解密、解析、入库、展示
    C-->>V: 返回命令: 更新配置/下载执行/卸载/截屏/文件窃取/插件加载
    V->>V: 执行命令、结果回传
    loop 心跳周期 (5-30 分钟)
        V->>C: POST 空数据/系统状态保活
    end
```

**通信特征指标**：
- **端点**：`/gate.php`、`/api.php`、`/index.php`、`/panel/` 等通用 PHP 面板路径
- **方法**：`POST`，`Content-Type: application/x-www-form-urlencoded` 或 `multipart/form-data`
- **参数**：`id=<bot_id>&data=<base64_encrypted_blob>` 或 `json={"id":"...","data":"..."}`
- **加密**：Base64 外层 + RC4 (密钥派生自 Bot ID/硬编码) / XOR / AES-256-CBC
- **User-Agent**：`Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.149 Safari/537.36` (伪装最新 Chrome)
- **Referer**：`https://www.google.com/`、`https://www.bing.com/` 等热门站点

### 持久化与反检测技术矩阵

| 技术类别 | 具体实现 | 检测对抗要点 |
|----------|----------|--------------|
| **注册表自启动** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\{RandomName}` = `"%APPDATA%\<random>.exe"` | 随机名称、路径模仿合法软件 (如 `OneDriveUpdate.exe`)、延迟执行 |
| **计划任务** | `schtasks /create /sc onlogon /tn "BrowserUpdater" /tr "%APPDATA%\<random>.exe" /rl highest` | 任务名模仿系统/浏览器更新、请求最高权限、隐藏任务 (`/f` 强制覆盖) |
| **启动文件夹** | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\<random>.lnk` -> 目标程序 | 快捷方式隐藏属性、图标伪装 |
| **进程注入/挖空** | `CreateProcess` (CREATE_SUSPENDED) -> `NtUnmapViewOfSection` -> `VirtualAllocEx` -> `WriteProcessMemory` -> `SetThreadContext` -> `ResumeThread` 目标: `explorer.exe`/`svchost.exe`/`notepad.exe` | 父进程伪造 (PPID 欺骗)、内存权限 RWX、模块列表隐藏 |
| **反虚拟机/沙箱** | 检查: `HKLM\HARDWARE\DEVICE\Map\Disk\Scsi` (VMware/VBOX)、MAC 地址前缀 (00:05:69/00:0C:29/00:1C:14/08:00:27)、CPU 核心数 < 2、磁盘大小 < 60GB、内存 < 2GB、运行进程 `vmsrvc.exe`/`vboxtray.exe`/`vmtoolsd.exe`、`sbiedll.dll` 注入、鼠标移动/点击计数、最近文件/文档数量、系统运行时间 < 30 分钟 | 多维度环境指纹检测、发现异常即退出/休眠/执行无害行为 |
| **代码混淆** | 控制流平坦化 (OLLVM)、字符串加密 (运行时解密)、动态 API 解析 (哈希比对 `GetProcAddress`)、导入表破坏/重建、垃圾指令插入、不透明谓词 | 静态分析极难提取字符串/API 调用、需动态调试/模拟执行还原 |
| **反调试** | `IsDebuggerPresent`、`CheckRemoteDebuggerPresent`、`NtQueryInformationProcess` (ProcessDebugPort/ProcessDebugFlags/ProcessDebugObjectHandle)、`OutputDebugString` 异常捕获、硬件断点检测 (DR0-DR7)、时间差检测 (RDTSC/QueryPerformanceCounter) | 调试器附着即触发反制: 进程退出/线程挂起/修改代码流/上报 C2 |

## 基础设施关联分析

### 伪造疫情地图下载站点指纹

| 指标 | 详情 | 检测价值 | 示例 (脱敏) |
|------|------|----------|-------------|
| **域名模式** | `corona-map.com`、`covid19-map.org`、`virus-tracker.net`、`coronavirus-map.info`、`outbreak-map.xyz` 等 | 高：关键词组合 + 新注册 | `corona[-]{0,1}map\.(com|org|net|info|xyz)` |
| **注册时间** | 2020-01 至 2020-03 集中注册，域名年龄 < 60 天 | 高：疫情窗口期突击注册 | WHOIS `Creation Date: 2020-02-15` |
| **注册商/隐私** | NameCheap / Porkbun / Namesilo / REG.RU 等，普遍启用 WHOIS 隐私保护 | 中：隐藏持有者真实信息 | `Registrar: NameCheap, Inc.` `Privacy: REDACTED` |
| **SSL 证书** | Let's Encrypt 免费 DV 证书，有效期 90 天，自动化申请 | 低：通用特征，但可关联同证书其他域名 | `Issuer: Let's Encrypt Authority X3` |
| **服务器 IP/ASN** | 托管于 Bulletproof/抗投诉主机商 (俄罗斯/乌克兰/荷兰/保加利亚/摩尔多瓦 常见 ASN)，常用 CDN (Cloudflare) 前置隐藏真实 IP | 高：关联历史恶意活动、同 IP 托管其他 C2/下载站 | `ASN: AS198953 (LLC Baxet) / AS9009 (M247 Ltd)` |
| **网页结构** | 单页应用 (SPA) 或简单 HTML：标题 "COVID-19 Live Map"、嵌入合法地图 iframe (Johns Hopkins CSSE ArcGIS / WHO / Worldometer)、显眼下载按钮 "Download Windows App"、"Get Desktop Version"、伪造评论/下载计数、联系方式指向临时邮箱/Telegram | 高：视觉欺骗度极高、iframe 合法内容降低安全引擎误报 | `iframe src="https://www.arcgis.com/apps/opsdashboard/index.html#/..."` |
| **下载链接** | 直链 `.exe` / 经短链接 (bit.ly/tinyurl) / 重定向跳转 (302) / 网盘分享链接 (MediaFire/Google Drive/Dropbox) / GitHub Release 附件 | 高：静态 IoC 可封锁、动态重定向需流量分析 | `href="/download/CoronaMap_v1.2.exe"` `href="https://bit.ly/3xYzAbC"` |

### 历史关联与归因线索

- **AZORult MaaS 平台** 持续运营至今，面板代码库版本迭代 (v3.0/v3.1/v3.2)，功能模块化 (插件式窃取器)、支持定制化构建
- **同基础设施托管其他家族**：Raccoon Stealer、RedLine Stealer、Vidar、Predator The Thief、Taurus Stealer 等，共享下载站点/C2/面板代码复用
- **地下论坛推广记录**：XSS.is / Exploit.in / Verified / BlackHatWorld 等论坛 2020-Q1 出现 "COVID-19 Crypter + AZORult Builder" 广告帖，售价 $50-$150/月或 $300-$500 永久
- **归因研判**：非国家级 APT，典型东欧/独联体网络犯罪集团机会主义攻击，目标为广撒网获取高价值凭据/钱包数据变现 (账号倒卖/加密货币盗取/后续定向钓鱼/勒索软件投递)

## 疫情期社会工程学攻击手法演进对比

| 阶段 | 时间窗口 | 主题诱饵 | 投递向量 | 典型载荷 | 代表活动/参考 |
|------|----------|----------|----------|----------|---------------|
| **初期** | 2020-01 至 2020-02 中 | 疫情通报、防控指南、口罩地图、WHO 健康建议 | 钓鱼邮件附件 (Word/PDF/ISO/IMG)、恶意链接 | LokiBot, Remcos, Emotet, TrickBot, Agent Tesla, FormBook | [[cisa-ncsc-joint-alert-covid19-2020]] |
| **爆发期** | 2020-02 中至 2020-04 | **疫情实时地图/仪表盘应用**、口罩团购、疫苗预约、健康码生成、远程办公 VPN/协作工具 | **伪装合法软件站点/应用商店**、水坑攻击、移动端恶意 App (APK) | **AZORult (本页面)**、CoronaVirus Ransomware + Kpot、Ginp Android 银行木马、Oski 窃密木马、NetWalker 勒索软件 | [[covid19-ransomware-kpot-wisecleaner-attack-chain]]、[[ginp-android-banking-malware-analysis]] |
| **常态化期** | 2020-04 至 2020-06 | 复工复产补贴申请、数字人民币/稳定币空投、接触者追踪 App、视频会议钓鱼 (Zoom/Teams/Webex) | 供应链投毒 (合法软件更新劫持)、CI/CD 注入、合法云服务滥用 (Azure/AWS/GCP 存储桶) | Darkhotel/APT-C-06 VPN 劫持、Sodinokibi/REvil 勒索软件、BlueMockingbird 挖矿僵尸网络 | [[sangfor-vpn-update-hijack-darkhotel-2020]]、[[360-security-awareness-ransomware]] |
| **长尾期** | 2020-07 之后 | 疫苗接种证明/护照、健康通行证、经济刺激计划/退税、变种病毒追踪 | 社交工程学深度定制 (OSINT + 钓鱼)、AI 深度伪造语音/视频 (Deepfake)、多阶段攻击链 | 定向 APT 攻击 (APT29/APT41/Lazarus)、BEC 诈骗升级、勒索软件即服务 爆发 | [[social-engineering-attack-techniques]]、[[360-security-brain-ai-cloud-threat-intelligence]] |

## 威胁情报视角的攻击面建模

### MITRE ATT&CK 战术技术映射

| 战术 | 技术编号 | 技术名称 | 本攻击链实现细节 |
|------|----------|----------|------------------|
| **初始访问** | T1189 | 驱动下载 | 伪造疫情地图下载站点诱导下载 `CoronaMap.exe` |
| **初始访问** | T1566.002 | 钓鱼：链接 | 社交媒体/搜索引擎/即时通讯软件推广恶意站点链接 |
| **执行** | T1204.002 | 用户执行：恶意文件 | 受害者双击运行下载的安装程序/便携版应用 |
| **持久化** | T1547.001 | 注册表运行键/启动文件夹 | 写入 `HKCU\...\Run` / 启动文件夹快捷方式 |
| **持久化** | T1053.005 | 计划任务 | 创建登录触发/定时触发任务，请求最高权限 |
| **权限提升** | T1548.002 | 绕过用户账户控制 | 计划任务 `/rl highest` / COM 接口劫持 / UACMe 类技术 |
| **防御规避** | T1027 | 混淆文件/信息 | UPX+自定义壳、控制流平坦化、字符串加密、动态 API 解析 |
| **防御规避** | T1497.001 | 虚拟化/沙箱规避 | 多维度环境指纹检测 (VM/沙箱/调试器/硬件/用户行为) |
| **防御规避** | T1055 | 进程注入 | Process Hollowing / 线程劫持 注入 `explorer.exe`/`svchost.exe` |
| **凭据访问** | T1555.003 | 浏览器凭据 | 核心模块：解析 SQLite DB、DPAPI/NSS 解密 Chrome/Firefox/Edge 凭据 |
| **凭据访问** | T1555.004 | 邮件客户端凭据 | 解密 Outlook/Thunderbird/Foxmail 账号配置 |
| **凭据访问** | T1555.005 | 密码管理器/钱包 | 窃取加密货币钱包文件、Electrum/Exodus/Atomic 等配置 |
| **发现** | T1082 | 系统信息发现 | WMI/注册表/命令行收集硬件/软件/网络/补丁/语言/时区 |
| **收集** | T1113 | 屏幕捕获 | 定时/触发 `BitBlt` 全屏/活动窗口截图、压缩上传 |
| **收集** | T1005 | 本地数据暂存 | 窃取数据打包压缩至 `%TEMP%`/`%APPDATA%` 待上传 |
| **收集** | T1039 | 从网络共享收集 | 枚举映射网络驱动器/SMB 共享、窃取可访问文件 |
| **命令与控制** | T1071.001 | 应用层协议：Web 协议 | HTTP/HTTPS POST 到 C2 面板 `/gate.php` |
| **命令与控制** | T1573.001 | 加密通道：对称加密 | Base64 + RC4/XOR/AES 自定义加密载荷 |
| **命令与控制** | T1090.002 | 代理：外部代理 | 受害主机无直连互联网时，利用系统代理/浏览器代理/WPAD 出网 |
| **外发** | T1041 | 命令与控制通道外发 | 窃取数据经 C2 通道上传至攻击者存储/面板 |
| **影响** | T1486 | 数据加密以进行影响 | (若集成勒索模块) AES+RSA 混合加密文件、删除卷影副本 |

### 钻石模型入侵分析

| 维度 | 分析结果 |
|------|----------|
| **Adversary (攻击者)** | 东欧/独联体网络犯罪集团，运营 AZORult MaaS 平台，机会主义利用全球热点事件 (疫情/选举/体育赛事/加密货币暴涨跌) 定制诱饵，非定向 APT |
| **Capability (能力)** | 成熟商业化恶意软件工具链：模块化建造器 (Builder) + Web 管理面板 (Panel) + 窃取器插件生态 + 自动化分发/更新机制 + 弹性 C2 基础设施 (域名快速轮换/CDN前置/Bulletproof托管) |
| **Infrastructure (基础设施)** | 域名生成/注册自动化 (算法生成/字典组合/新后缀)、Let's Encrypt 证书自动化、CDN (Cloudflare) 隐藏真实源站 IP、Bulletproof 托管商 (抗投诉/抗下架)、Tor 隐藏服务面板备用、Telegram Bot 通知/数据外发备用通道 |
| **Victim (受害者)** | 全球范围个人用户、中小企业员工、远程办公人员、加密货币持有者/交易者、寻求疫情实时信息的普通大众、技术人员 (搜索地图开发/数据分析工具)，无特定行业/地域/组织定向 |

## 检测与防御规则集

### 网络层检测
```yaml
# Suricata 规则：检测 AZORult C2 通信特征
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE-COVID19 AZORult Stealer C2 Communication";
    flow:established,to_server;
    http.method; content:"POST"; http_method;
    http.uri; pcre:"/\/(gate|api|index)\.php/"; http_uri; fast_pattern;
    http.header; content:"User-Agent"; http_header; pcre:"/User-Agent:.*(Mozilla|Chrome).*/";
    http.client_body; pcre:"/(id|bot_id)=[a-f0-9]{32}/";
    http.client_body; pcre:"/data=[A-Za-z0-9+\/=]{100,}/";  # Base64 长载荷
    metadata:mitre_attack_tactic="Command and Control", mitre_attack_technique="T1071.001";
    classtype:trojan-activity; sid:2020032603; rev:1;
)

# 检测伪造疫情地图下载站点特征
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE-COVID19 Fake Corona Map Download Site";
    flow:established,to_server;
    http.host; pcre:"/(corona|coronavirus|covid19|virus).{0,5}(map|tracker|live|dashboard).{0,5}\.(com|org|net|info|xyz|top|site)/i"; http_header;
    http.uri; pcre:"/\.(exe|msi|zip|rar|iso|img)(\?.*)?$/"; http_uri;
    metadata:mitre_attack_tactic="Initial Access", mitre_attack_technique="T1189";
    classtype:trojan-activity; sid:2020032604; rev:1;
)

# 检测新注册域名 (<60天) 托管可执行文件下载
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE-COVID19 Newly Registered Domain Executable Download";
    flow:established,to_server;
    http.uri; pcre:"/\.(exe|msi|apk)(\?.*)?$/"; http_uri;
    # 需配合威胁情报平台域名年龄字段 或 DNS 日志关联 WHOIS 创建时间
    metadata:mitre_attack_tactic="Initial Access", mitre_attack_technique="T1189";
    classtype:trojan-activity; sid:2020032605; rev:1;
)
```

### 端点层检测
```yaml
# Sigma 规则：检测伪装疫情地图应用执行及后续行为
title: Suspicious Corona/COVID Map Application Execution - Possible AZORult Dropper
id: 20200326-corona-map-azorult-dropper
status: test
description: Detects execution of files masquerading as COVID-19 map applications, dropping AZORult information stealer
author: 360 Threat Intelligence Center
date: 2020/03/26
modified: 2024/01/15
logsource:
    category: process_creation
    product: windows
detection:
    selection_filename:
        Image|endswith:
            - '\CoronaMap.exe'
            - '\COVID19_Map.exe'
            - '\CoronaVirus_Map.exe'
            - '\VirusTracker.exe'
            - '\OutbreakMap.exe'
    selection_parent:
        ParentImage|endswith:
            - '\chrome.exe'
            - '\firefox.exe'
            - '\msedge.exe'
            - '\iexplore.exe'
            - '\outlook.exe'
            - '\winword.exe'
            - '\excel.exe'
    selection_temp:
        Image|contains:
            - '\Temp\'
            - '\AppData\Local\Temp\'
            - '\Downloads\'
    condition: selection_filename and (selection_parent or selection_temp)
fields:
    - Image
    - CommandLine
    - ParentImage
    - User
    - Hashes
    - IntegrityLevel
falsepositives:
    - Legitimate COVID-19 map applications (verify digital signature, publisher)
level: high
tags:
    - attack.initial_access
    - attack.t1189
    - attack.execution
    - attack.t1204.002

# 文件创建监控：AZORult 数据暂存、浏览器数据库复制、钱包文件复制
title: AZORult Stealer Staging and Data Collection Indicators
id: 20200326-azorult-staging-files
status: test
logsource:
    category: file_event
    product: windows
detection:
    selection_staging_dir:
        TargetFilename|contains:
            - '\Temp\azor_'
            - '\Temp\stealer_'
            - '\Temp\logs_'
            - '\AppData\Local\Temp\azor_'
            - '\AppData\Local\Temp\stealer_'
    selection_browser_db_copy:
        TargetFilename|endswith:
            - '\Login Data'
            - '\Cookies'
            - '\History'
            - '\Web Data'
            - '\logins.json'
            - '\key4.db'
            - '\cert9.db'
            - '\places.sqlite'
        # 排除浏览器自身进程写入
    selection_wallet_files:
        TargetFilename|endswith:
            - '\wallet.dat'
            - '\electrum.dat'
            - '\keystore'
            - '\UTC--'
            - '\seed.json'
            - '\mnemonic.txt'
    condition: 1 of selection_*
level: critical
tags:
    - attack.credential_access
    - attack.t1555.003
    - attack.t1555.005
    - attack.collection
    - attack.t1005
```

### 威胁狩猎查询
```sql
-- 360 威胁情报平台 / Elastic / Splunk / KQL 查询示例

-- 1. 搜索近 30 天所有伪装疫情地图文件名执行记录
index=endpoint sourcetype=process_creation
(Image="*\\CoronaMap.exe" OR Image="*\\COVID19_Map.exe" OR Image="*\\CoronaVirus_Map.exe" OR Image="*\\VirusTracker.exe" OR Image="*\\OutbreakMap.exe")
| stats count min(_time) as earliest max(_time) as latest by Computer User Image CommandLine ParentImage Hashes IntegrityLevel
| eval earliest=strftime(earliest, "%Y-%m-%d %H:%M:%S"), latest=strftime(latest, "%Y-%m-%d %H:%M:%S")
| lookup malware_hashes hash AS Hashes OUTPUT verdict family

-- 2. 关联浏览器数据库文件异常读取/复制与网络连接
(index=endpoint sourcetype=file_event (TargetFilename="*\\Login Data" OR TargetFilename="*\\Cookies" OR TargetFilename="*\\logins.json" OR TargetFilename="*\\key4.db") NOT (Image="*\\chrome.exe" OR Image="*\\firefox.exe" OR Image="*\\msedge.exe"))
OR (index=network sourcetype=proxy (uri="*/gate.php*" AND method=POST AND user_agent="*Chrome*"))
| stats count min(_time) as earliest max(_time) as latest values(Image) as Images values(dest_ip) as dest_ips values(file_hash) as file_hashes by Computer User
| eval risk_score=case(match(file_hashes, "known_azorult_hashes"), 100, like(TargetFilename, "%Login Data%"), 90, like(uri, "*/gate.php*"), 85, 1=1, 50)
| where risk_score >= 80

-- 3. 基于威胁情报 IoC 回溯: C2 域名/IP、文件哈希、URL
| inputlookup azorult_covid19_iocs.csv
| fields indicator_type indicator_value description first_seen last_seen confidence
| format
```

## 缓解措施与加固建议

### 组织级防御体系
| 防御层 | 措施 | 关联 360 能力 / 通用最佳实践 | 优先级 |
|----------|------|-------------------------------|--------|
| **网络边界** | 部署空间测绘发现暴露的恶意下载站点/ C2 基础设施、新注册域名监测 | [[360-quake-jarm-tls-fingerprinting]] 360 Quake 资产测绘、指纹识别、新域名监测 | P0 |
| **网络边界** | DNS 防火墙/安全 DNS 拦截已知恶意域名、DGA 域名、新注册域名 (<30天)、高熵域名 | [[360-dns-guard-promotion-campaign]] 360 DNS 卫士 / Cisco Umbrella / Quad9 | P0 |
| **网络边界** | HTTP/HTTPS 流量深度检测：识别伪造软件下载站点特征、AZORult C2 通信模式、Base64长载荷 | [[360-local-security-brain]] 本地安全大脑流量分析 / Zeek / Suricata 规则集 | P1 |
| **网络边界** | SSL/TLS 检查解密：破解恶意站点/ C2 加密通道、提取 SNI/证书指纹关联 | [[360-quake-jarm-tls-fingerprinting]] JARM 指纹识别、证书透明度日志监测 | P1 |
| **端点防护** | 部署新一代杀毒/EDR/XDR：行为阻断凭据窃取 (DPAPI/NSS 解密调用)、进程注入、卷影删除、异常文件打包上传 | [[360-tianyu-mobile-security-brand]] 360 终端安全管理系统/金钟罩 / CrowdStrike / SentinelOne / Microsoft Defender for Endpoint | P0 |
| **端点防护** | 应用控制/白名单：仅允许签名验证通过的安装包运行，拦截无签名/伪造签名/临时目录可执行文件 | [[360-security-guard-lateral-movement-protection]] 横向渗透防护组件 / AppLocker / WDAC | P1 |
| **端点防护** | 浏览器隔离/强化：禁用密码保存/自动填充、部署企业级浏览器策略、远程浏览器隔离 (RBI) | [[360-security-brain-ai-cloud-threat-intelligence]] 威胁情报驱动浏览器安全配置下发 | P1 |
| **身份认证** | 强制 MFA (硬件密钥/FIDO2 优先)、禁用浏览器保存密码、推广企业级密码管理器、定期轮换服务账号/特权账号凭据 | [[360-security-brain-ai-cloud-threat-intelligence]] 凭据泄露监测、暗网数据关联 | P1 |
| **数据保护** | 关键数据定期离线备份 (3-2-1 原则)、启用受控文件夹访问、部署勒索软件诱饵文件监控、敏感数据标记防泄露 (DLP) | [[360-security-awareness-ransomware]] 勒索软件应急响应体系 | P0 |
| **安全运营** | SOAR 剧本自动化：恶意文件隔离/删除、受害主机断网/隔离、IoC 自动分发至边界/端点、凭据泄露核查/强制重置、密码管理器导入引导 | [[isc2020-emergency-response-security-operations-forum]] 应急响应与安全运营论坛实践 | P1 |
| **威胁情报** | 订阅 "疫情主题攻击"、"信息窃取木马" 专题库，实时获取 IoC、样本、YARA、Sigma、Suricata 规则、沙箱行为报告 | [[360-security-brain-ai-cloud-threat-intelligence]] 360 威胁情报云、360 烽火实验室移动安全分析 | P0 |
| **人员意识** | 定期针对性钓鱼演练 (疫情主题)、安全意识培训 (识别伪装软件站点/验证数字签名/官方渠道下载)、建立可疑文件/链接上报渠道 | [[security-study-group-methodology]] 社群运营安全培训方法论 | P1 |

### 个人用户防范清单
1. **仅从官方渠道获取疫情信息**：访问 WHO / Johns Hopkins CSSE / 各国疾控中心官网，不下载任何 "桌面版/客户端/APP" 声称的疫情地图程序
2. **验证软件数字签名**：右键属性 -> 数字签名 -> 查看详细信息，确认发行者合法、证书有效、未被吊销，拒绝无签名/自签名/证书错误程序
3. **浏览器安全配置**：禁用 "保存密码"、"自动填充表单/信用卡"，使用独立密码管理器 (Bitwarden/1Password/KeePassXC)，定期清理 Cookie/历史记录/站点数据
4. **系统防护基线**：启用 Windows Defender 实时防护 + 勒索软件防护 (受控文件夹访问) + 智能屏幕 (SmartScreen) + 攻击面减少规则 (ASR)，定期创建系统还原点
5. **数据备份遵循 3-2-1 原则**：3 份副本、2 种介质 (本地硬盘/NAS/移动硬盘/云存储)、1 份异地离线 (冷备)，定期演练恢复
6. **警惕社会工程学诱饵**：任何 "疫情地图/口罩团购/疫苗预约/健康码生成/补贴申请/退税通知" 等名义的未知程序/链接/附件/二维码均不打开/不扫码/不输入凭据
7. **加密货币资产隔离**：大额资产使用硬件钱包 (Ledger/Trezor) / 多签钱包 / 离线冷存储，不在日常上网主机存储钱包文件/助记词/私钥，交易前核对地址
8. **发现异常立即处置**：浏览器密码丢失/加密货币被盗/出现勒索通知/文件变后缀 → 立即断网 (拔网线/关WiFi/飞行模式)、不重启、不格式化、联系专业应急团队、保留内存镜像/磁盘镜像/日志取证

## 关联知识页面交叉引用

- **同期疫情主题攻击活动**：[[covid19-ransomware-kpot-wisecleaner-attack-chain]] (CoronaVirus 勒索软件 + Kpot 窃密木马伪装 WiseCleaner)、[[cisa-ncsc-joint-alert-covid19-2020]] (CISA/NCSC 联合预警)、[[remote-work-security-covid19-20200210]] (远程办公安全)、[[zoom-security-incidents-2020]] (Zoom 相关钓鱼/漏洞)
- **信息窃取木马生态**：[[anubis-banking-trojan-maas-ecosystem]] (Anubis MaaS)、[[ginp-android-banking-malware-analysis]] (Ginp Android 银行木马)、[[360-fenghuo-lab-fake-loan-app-fraud-analysis]] (烽火实验室借贷诈骗 App 分析)、[[xhelper-android-malware-analysis]] (xHelper 持久化机制)
- **AZORult 家族历史演进**：[[360-fenghuo-lab-black-gray-industry-mobile-malware-analysis]] (惊天魔盗团移动恶意软件溯源、含窃密模块)、[[360-fenghuo-lab-mobile-loan-app-silent-camera-privacy-theft]] (借贷 App 静默拍照/隐私窃取)
- **威胁情报与溯源能力**：[[360-security-brain-ai-cloud-threat-intelligence]] (360 安全大脑 AI 云威胁情报)、[[360-quake-jarm-tls-fingerprinting]] (Quake JARM TLS 指纹)、[[360-quake-oracle-cve-2020-5902-case-study]] (Quake 实战案例)、[[cobalt-strike-team-server-quake-scanning]] (C2 基础设施测绘)
- **攻击面管理与空间测绘**：[[360-quake-wechat-archive-202011-202304]] (Quake 微信归档索引)、[[cyberspace-surveying-mapping-theory-framework]] (网络空间测绘理论框架)、[[quake-extended-threat-intelligence-application]] (Quake 威胁情报扩展应用)
- **安全运营与应急响应**：[[isc2020-emergency-response-security-operations-forum]] (ISC 2020 应急响应论坛)、[[isc2021-360soc-security-operations]] (ISC 2021 360 SOC 运营)、[[360-real-combat-exercise-case-study]] (360 实战演练案例)
- **移动端安全与 BYOD**：[[360-tianyu-mobile-security-brand]] (360 天宇移动安全品牌)、[[ios-clipboard-privacy-universal-clipboard-risk]] (iOS 剪贴板隐私风险)、[[contact-tracing-app-privacy-risks]] (接触者追踪 App 隐私风险)
- **供应链与软件分发安全**：[[cve-2016-1897-ffmpeg-arbitrary-file-read]] (FFmpeg 漏洞)、[[360-src-ffmpeg-qiku-incident-response-2016]] (奇酷事件应急响应)、[[synopsys-ossra-2020-report]] (开源安全报告)
- **社会工程学与钓鱼攻击**：[[social-engineering-attack-techniques]] (社会工程学攻击技术)、[[360-2019-network-fraud-trend-report]] (2019 网络诈骗趋势)、[[sha-zhu-pan-fraud-analysis]] (杀猪盘诈骗分析)、[[shuadan-fraud-evolution-analysis]] (刷单诈骗演进)

## 版本记录

| 版本 | 日期 | 更新要点 |
|------|------|----------|
| 1.0 | 2020-03-26 | 初版：基于 301在路上第76期快报沉淀 AZORult 伪装疫情地图攻击链技术细节、IoC 指标、检测规则 |
| 1.1 | 2020-04-15 | 补充 MITRE ATT&CK 映射、钻石模型分析、疫期投递手法演进对比表、组织级防御体系矩阵 |
| 1.2 | 2023-06-01 | 重构为结构化知识页，增加 Mermaid 攻击链图、Sigma/Suricata 检测规则、威胁狩猎查询、完整交叉引用索引 |
| 1.3 | 2024-01-15 | 融合 360 威胁情报平台最新溯源数据，补充 AZORult MaaS 生态关联、伪造站点基础设施指纹画像、个人防范清单 |
| 1.4 | 2026-01-15 | 本次更新：完善攻击链全景 Mermaid 图、恶意软件行为深度分析模块化拆解 (浏览器/Firefox/钱包/IM/邮件/FTP/VPN/系统指纹/文件窃取)、C2 通信序列图、持久化反检测技术矩阵、基础设施关联分析表、MITRE ATT&CK 战术技术映射细节、缓解措施分级建议、版本记录规范化 |

---

> **数据来源**：301在路上微信公众号第76期安全快报（2020-03-26）、360安全大脑威胁情报平台"疫情主题攻击"专题库、360烽火实验室移动安全分析报告、CISA/NCSC 联合网络安全警报（COVID-19 专题）、VirusTotal/混合分析平台公开 AZORult 样本行为报告、MITRE ATT&CK 知识库 v12.1、地下论坛 (XSS.is/Exploit.in) 威胁情报开源情报 (OSINT) 收集。  
> **维护建议**：每季度同步 360 威胁情报平台最新 AZORult 变种 IoC、YARA 规则、沙箱行为报告；重大变种 (如加密算法升级、C2 协议变更、新增窃取模块、规避技术更新) 发布 24 小时内增补检测规则与应急响应剧本；持续跟踪 AZORult MaaS 运营者基础设施演进 (域名注册/解析/IP/证书/面板版本) 与归因线索。  
> **免责声明**：本页面技术细节仅供防御研究、威胁狩猎、安全加固等合法授权用途使用，严禁用于攻击测试、恶意软件开发或任何违法活动。样本哈希、C2 域名/IP、面板路径等敏感 IoC 已脱敏，完整指标请通过 360 威胁情报平台合规渠道获取。

## 来源

- [360数字安全-202001-202009_317](../sources/360数字安全-202001-202009_317.md)
