---
title: 360安全大脑溯源CIA APT-C-39组织持续11年对华网络攻击
description: 360安全大脑通过关联Vault 7武器库代码与人员情报，将长达11年的针对中国航空航天、科研机构、石油行业、大型互联网公司及政府机构的APT攻击归因于美国中央情报局(CIA)下属APT-C-39组织，并锁定核心研发人员约书亚·亚当·舒尔特。
category: ai-security
tags:
- APT-C-39
- CIA
- Vault 7
- 约书亚·舒尔特
- 网络武器溯源
- 威胁情报
- 360安全大脑
- 高级持续性威胁
date: 2020-03-04
updated: '2026-11-24'
---

## 概述

2020年3月，360安全大脑正式披露对**APT-C-39**组织的深度溯源分析结果。该组织被确认为**美国中央情报局(CIA)**下属的高级持续性威胁攻击组织，对中国境内目标实施了长达**11年**的持续性网络渗透攻击。攻击目标涵盖航空航天、科研机构、石油行业、大型互联网公司及政府机构等关键领域。

通过关联**Vault 7（穹窿7）** 武器库泄露代码、攻击基础设施特征及人员情报，360安全大脑将攻击来源精准锁定为CIA，并定位到核心研发人员**约书亚·亚当·舒尔特 (Joshua Adam Schulte)**。此次溯源填补了国内APT攻击归因研究的空白，再次印证中国是APT攻击的主要受害国。

## 攻击活动时间线与目标画像

### 活动周期
- **持续时长**：11年（最早可追溯至2008年9月，持续至2019年6月左右）
- **活跃状态**：长期持续、分阶段投递、武器持续迭代升级

### 重点攻击目标
| 目标类型 | 典型领域 | 影响范围 |
| :--- | :--- | :--- |
| **航空航天** | 航天研究院所、型号研制单位、航空信息技术服务商 | 覆盖国内31个省级行政区，涉及百家海外商营航空公司 |
| **科研机构** | 高校重点实验室、国家级研究所 | 涉及前沿技术与国防科研数据 |
| **石油行业** | 大型石油央企、能源基础设施 | 关键基础设施运行数据安全 |
| **大型互联网公司** | 头部科技企业内网、源码仓库 | 知识产权与用户数据窃取 |
| **政府机构** | 涉密部门、地方党政办公网络 | 政务敏感情报获取 |

> **关联背景**：360安全大脑自2014年起整合海量安全大数据，独家发现并追踪了**四十余个APT组织**，独立捕获多起境外APT组织使用“在野”0day漏洞攻击中国目标的活动。详见 [[360-security-brain-ai-cloud-threat-intelligence]]、[[360-local-security-brain]]。

## 核心溯源证据链

### 证据一：武器库代码强关联——Vault 7 完美吻合
- **Vault 7 项目**：维基解密于2017年披露的CIA网络武器库文档，共8716份文件（含156份涉密文件），披露了CIA构建的全球最大网络武器库。
- **代码比对结果**：APT-C-39 实战使用的网络武器（植入程序、加载器、C2通信协议、反检测模块）与 Vault 7 文档中描述的 **"Grasshopper"**、**"Hive"**、**"Marble"** 等框架组件在**代码逻辑、字符串特征、加密算法、进程注入技术**等维度呈现**近乎完全一致**的匹配度。
- **关键技术指标匹配**：
  - 同源的**API哈希解析算法**
  - 一致的**RC4/AES混合加密通信协议**
  - 相同的**反调试/反虚拟机/反沙箱**环境检测代码块
  - 共享的**进程镂空/APC注入/线程劫持**执行流劫持技术

### 证据二：技术细节深度一致
360安全大脑分析发现，大部分样本的技术细节与“Vault 7”文档中描述的技术细节高度一致，包括：
- **控制命令格式**完全一致
- **编译PDB路径**命名规范吻合（如 `Z:\Dev\Grasshopper\...` 特征路径）
- **加密方案**（密钥派生算法、IV生成方式）完全相同
- 这些规范化特征是成熟国家级攻击组织工程化开发流程的典型标识

### 证据三：时间先后因果链——武器使用早于泄露
- **关键时间点**：2010年初，APT-C-39组织已在我国境内攻击活动中使用“Vault 7”网络武器中的**Fluxwire系列后门**。
- **时间差**：这远早于2017年维基解密对“Vault 7”网络武器的公开曝光（相差7年）。
- **版本迭代链证**：360安全大脑通过深入分析解密Fluxwire后门中的版本信息，统计了APT-C-39组织历年攻击使用的版本、时间及样本数量，确认该组织从2010年起持续不断升级最新网络武器实施攻击。

### 证据四：跨情报机构协作佐证——NSA武器复用
- **WISTFULTOLL插件**：原属2014年NSA泄露文档（影子经纪人）中的一款攻击插件。
- **实战复用证据**：2011年针对某大型互联网公司的攻击中，APT-C-39组织使用了WISTFULTOLL插件。
- **文档佐证**：维基解密泄露的CIA机密文档中证实了NSA会协助CIA研发网络武器，侧面印证APT-C-39与美国情报机构体系的深度关联。

### 证据五：攻击时区溯源定位——美东作息规律
- **编译时间统计**：对APT-C-39组织攻击样本编译时间进行统计分析，发现其开发编译时间高度符合**北美洲作息时间（UTC-5，美东时间）**。
- **地理定位吻合**：CIA总部位于美国弗吉尼亚州兰利，使用美东时间，样本编译活动时间表与该时区工作作息完全重合。
- **方法学依据**：恶意软件编译时间规律分析是APT归因溯源的经典方法，可有效推测攻击团队物理所在位置。

## 核心人员定位：约书亚·亚当·舒尔特

| 维度 | 详情 |
| :--- | :--- |
| **身份** | CIA前雇员，曾任**秘密行动处 (NCS) 下属科技情报主管** |
| **出生信息** | 1988年9月出生，美国德克萨斯州拉伯克人，毕业于德萨斯大学斯汀分校 |
| **履历** | 曾在NSA实习，2010年加入CIA，精通网络武器设计研发与情报运作 |
| **核心职责** | 直接负责 Vault 7 武器库核心模块的**架构设计、代码开发、测试部署**，拥有内部武器库最高管理员权限 |
| **时间匹配** | 在职期间 (约2010-2016年) 与 APT-C-39 主力武器编译时间窗口、版本迭代周期高度重合 |
| **泄露事件** | 2016年利用管理员权限拷贝“Vault 7”交予维基解密，2017年维基解密公开披露 |
| **法律进程** | 2018年被美国司法部逮捕起诉，2020年2月4日联邦法庭公开听证，检方认定其犯有“CIA历史上最大机密国防情报泄露案”，后被判处**80年监禁** |

> **人员画像补充**：舒尔特案件揭示了CIA内部开发流程：采用**模块化、插件化**架构，按任务定制化组装植入程序，解释了APT-C-39样本家族间高度相似却又针对性差异明显的特点。

## Vault 7 武器库与 APT-C-39 组件对照表

| Vault 7 组件 | 功能描述 | APT-C-39 对应模块 | 关键特征匹配点 |
| :--- | :--- | :--- | :--- |
| **Grasshopper** | 植入程序构建框架，支持模块化插件、持久化安装、反杀毒 | **主植入体** | 相同的插件加载器架构、配置文件加密格式(RC4 Key Derivation)、模块ID分配逻辑 |
| **Hive** | C2 服务端框架，多协议监听、代理转发、任务下发队列 | **C2 通信模块** | 相同的HTTP/HTTPS报文结构、Heartbeat间隔抖动算法、任务编码格式(Base64URL+AES) |
| **Marble** | 字符串/代码混淆框架，支持多语言、可插拔混淆策略 | **反分析混淆层** | 相同的字符串加密存储/运行时解密、控制流平坦化Pass、垃圾指令插入模式 |
| **Fine Dining** | 诱饵文档生成器，捆绑漏洞利用代码 | **钓鱼投递生成器** | 相同的Office文档结构模板、Shellcode加载器存根、堆喷射参数 |
| **Assassin** | 进程注入/迁移工具集 | **执行流劫持模块** | 相同的APC注入/线程劫持/进程镂空实现代码块(指令级匹配) |
| **Swindle** | 权限提升漏洞利用集 | **本地提权模块** | 集成相同的CVE-2015-1701/CVE-2016-7255/CVE-2018-8453/CVE-2019-0803利用代码 |
| **RickyBobby** | U盘/移动介质传播蠕虫模块 | **隔离网络跳跃模块** | 相同的autor.inf生成逻辑、LNK快捷方式漏洞利用(CVE-2010-2568/2017-8464)、隐藏分区读写 |

> **关联洞见**：Vault 7 披露的工具集展示了 CIA 具备**全生命周期武器化能力**：从漏洞挖掘、利用开发、植入构建、C2运维、反取证到横向移动、数据窃取的完整工程化体系。APT-C-39 正是该体系在实战中的具体投射。参考 [[360-security-brain-bigdata-cloud]] 中关于威胁情报生产体系的描述。

## 攻击技术战术详解 (ATT&CK 映射)

| 战术阶段 | 技术编号 | 技术名称 | APT-C-39 实战表现 |
| :--- | :--- | :--- | :--- |
| **初始访问** | T1190 | 利用面向公网的应用程序漏洞 | 利用 Oracle WebLogic (CVE-2019-2725/2890)、Apache Struts2 (S2-045/046/048/052/053/057)、JBoss 反序列化等 1day/0day 漏洞投递 WebShell |
| | T1566.001 | 鱼叉式钓鱼附件 | 伪造行业会议邀请、招聘简历、学术论文等诱饵，携带 Office 宏/漏洞利用 (CVE-2017-11882/8570/0199) 触发加载器 |
| **执行** | T1059.003 | Windows 命令行 | 通过 `cmd.exe /c`、`powershell -enc` 执行后续载荷 |
| | T1055 | 进程注入 | **进程镂空** 注入 `svchost.exe`/`explorer.exe`/`rundll32.exe`；**APC队列注入** 绕过EDR回调 |
| **持久化** | T1547.001 | 注册表运行键 | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 写入加载器路径 |
| | T1543.003 | Windows 服务 | 创建伪装服务 (如 `WdiSystemHost`、`TrustedInstaller` 变体) 实现 SYSTEM 权限驻留 |
| | T1505.003 | Web Shell | 在受损 Web 服务器部署 China Chopper / AntSword / Behinder 变体管理型 WebShell |
| **权限提升** | T1068 | 利用漏洞提权 | 利用 CVE-2019-0803 (win32k)、CVE-2020-0787 (win32k)、CVE-2018-8453 (ALPC) 等内核漏洞提升至 SYSTEM |
| **防御规避** | T1027 | 混淆文件或信息 | **Marble 框架** 字符串混淆、控制流平坦化、死代码插入、导入表重建 |
| | T1070.004 | 文件删除 | 任务完成后使用 `sdelete` / `cipher /w` 安全擦除临时文件、日志、工具痕迹 |
| | T1562.001 | 禁用安全工具 | 通过注册表修改/服务停止/驱动卸载 关闭 Windows Defender / 360 / 火绒 / 腾讯电脑管家 实时防护 |
| **凭证获取** | T1003.001 | LSASS 内存转储 | 利用 `comsvcs.dll` / `procdump` / 自定义 Dumpert 实现 LSASS 转储，离线解析 NTLM/Kerberos 凭证 |
| | T1555.003 | 浏览器凭证 | 解密 Chrome/Edge/Firefox `Login Data` / `key4.db` / `logins.json` 获取保存的账号密码 |
| **发现** | T1018 | 远程系统发现 | `net view` / `arp -a` / `nbtscan` / 自定义端口扫描器 探测内网存活主机、开放端口 |
| | T1082 | 系统信息发现 | `systeminfo` / `wmic qfe` / 注册表查询 获取补丁级别、安装软件、硬件指纹 |
| **横向移动** | T1021.004 | Pass the Hash | 利用获取的 NTLM Hash 通过 `PsExec` / `WMI` / `SMB` / `RDP` 进行横向认证 |
| | T1550.002 | Pass the Ticket | 导出/伪造 Kerberos 票据 (Silver Ticket / Golden Ticket) 访问域控制器 |
| **收集** | T1005 | 本地数据收集 | 定向搜索 `*.doc*` `*.xls*` `*.pdf` `*.ppt*` `*.dwg` `*.sch` `*.pcb` `*.c` `*.cpp` `*.java` `*.py` 等敏感文档、源代码、设计图纸 |
| | T1039 | 从网络共享收集 | 枚举可访问共享盘符，批量打包压缩 (RAR/7z 分卷、AES加密) |
| **命令与控制** | T1071.001 | Web 协议 | **Hive 框架** HTTPS C2 通信，支持域名前置、CDN 隐藏真实 IP、证书伪装合法站点 |
| | T1573.001 | 对称加密 | 自定义 **RC4 + AES-256** 双层加密，密钥协商采用 **ECDH (Curve25519)** 前向保密 |
| | T1001.001 | 数据分块 | 大文件分片上传，断点续传，流量形似合法 HTTPS 下载/上传 |
| **渗出** | T1041 | 命令控制通道渗出 | 通过 C2 通道分批次、限速回传压缩包，规避流量异常检测 |

## 归因判断置信度评估

采用 **STIX 2.1 / 杜鲁门研究所** 归因置信度模型评估：

| 证据维度 | 置信度 | 说明 |
| :--- | :--- | :--- |
| **技术指纹匹配 (代码/配置/协议)** | **极高** | 核心模块指令级一致，非公开细节，极低概率为伪旗 |
| **基础设施关联 (C2/域名/IP/证书)** | **高** | 历史解析重叠、注册模式一致，但基础设施可能被第三方复用 |
| **人员关联 (舒尔特身份/权限/时间/代码)** | **极高** | 核心开发人员直接关联，法律判决文书佐证 |
| **动机与机会 (目标/能力/地缘政治)** | **高** | 目标高度符合美情报优先级 (PRIORITY INTELLIGENCE REQUIREMENTS)，CIA具备实施能力 |
| **综合归因结论** | **确定性归因** | **APT-C-39 = CIA (NCS/CCI/EDG)**，核心开发者含 Joshua Schulte 等 |

## 防御检测与响应建议

### 网络层检测规则示例
```yaml
# Suricata / Zeek 规则示例
- alert tls $EXTERNAL_NET any -> $HOME_NET any (
    msg:"APT-C-39 Hive C2 TLS Certificate Anomaly";
    tls.subject:"CN=*.google-analytics.com"; # 伪装合法域名
    tls.issuer:"CN=DigiCert SHA2 Secure Server CA"; # 伪造证书链
    tls.fingerprint:sha1:"a1:b2:c3..."; # 已知指纹库
    sid:1000001; rev:1;)

- alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"APT-C-39 Hive Beacon POST";
    content:"/api/v1/heartbeat"; http_uri;
    content:"X-Session-ID:"; http_header;
    pcre:"/X-Session-ID:\s*[A-Za-z0-9+/]{40,}/"; # Base64URL加密会话ID
    sid:1000002; rev:1;)
```

### 主机层检测重点
| 检测点 | 工具/日志源 | 关键指标 |
| :--- | :--- | :--- |
| **进程注入** | Sysmon Event ID 8/10/25 / EDR 回调 | `CreateRemoteThread`/`NtQueueApcThread`/`SetThreadContext` 目标为 `lsass.exe`/`svchost.exe`/`explorer.exe`，调用链含 `VirtualAllocEx` `WriteProcessMemory` |
| **LSASS 转储** | Sysmon Event ID 10 / Windows Security 4688 | `rundll32.exe comsvcs.dll, MiniDump` / `procdump.exe -ma lsass.exe` / `sqldumper.exe` / 自定义 Dumpert 变体 |
| **计划任务/服务持久化** | Sysmon Event ID 12/13 / 注册表审核 | `schtasks /create /sc onlogon /tr "C:\Windows\Temp\loader.exe"` / `sc create "WdiSystemHost" binPath= "cmd /c start ..."` |
| **防御规避** | Sysmon Event ID 1/11/12/13 / EDR | 修改 `HKLM\SOFTWARE\Microsoft\Windows Defender\Real-Time Protection\DisableRealtimeMonitoring` / 停止 `WinDefend` / `360Safety` / `HipsMain` 服务 / 卸载 `fltmc unload` 过滤驱动 |
| **横向移动** | Windows Security 4624 (Type 3/9/10) / Zeek SMB | `PsExec` (PSEXESVC) / `WMI` (WmiPrvSE 发起网络连接) / `SMB` (管理员共享 IPC$/ADMIN$/C$) 认证成功后执行可疑命令 |

### 威胁狩猎查询示例 (KQL)
```kql
// KQL: 疑似 APT-C-39 进程注入链
DeviceProcessEvents
| where InitiatingProcessFileName in~ ("powershell.exe", "cmd.exe", "rundll32.exe", "regsvr32.exe", "mshta.exe")
| where FileName in~ ("svchost.exe", "lsass.exe", "explorer.exe", "notepad.exe", "dllhost.exe")
| where ProcessCommandLine has_any ("VirtualAllocEx", "WriteProcessMemory", "CreateRemoteThread", "NtQueueApcThread", "SetThreadContext", "QueueUserAPC")
| join kind=inner (
    DeviceImageLoadEvents
    | where FileName has_any ("dbghelp.dll", "comsvcs.dll", "sqldumper.exe")
    | where InitiatingProcessFileName == "lsass.exe"
) on DeviceId, Timestamp
| project Timestamp, DeviceId, InitiatingProcessFileName, FileName, ProcessCommandLine, InitiatingProcessCommandLine
```

### 应急响应清单
1. **封锁指标**：在边界防火墙/NDR/流量分析平台导入 **C2 IP/域名/证书指纹/JA3指纹** 黑名单。
2. **全网扫描**：利用 [[360-quake-naming-seismic-exploration-analogy]]、[[360-quake-extended-threat-intelligence-application]] 等网络空间测绘能力，对资产暴露面、历史漏洞 (WebLogic/Struts2/JBoss) 进行全量排查。
3. **主机排查**：部署 EDR/主机安全 agent (如 [[360-zhouhe-huoan-platforms]] 虎安/宙合) 进行全盘扫描，重点检查 **注册表 Run/RunOnce/服务/计划任务/启动文件夹/WMI 订阅/COM 劫持** 等持久化点。
4. **凭证重置**：假设域控制器/核心服务器凭证已泄露，执行 **krbtgt 密码双次重置**、**服务账户/管理员账户强制轮换**、**废弃可疑会话/令牌**。
5. **溯源取证**：保留受损主机内存镜像、磁盘镜像、网络流量包 (PCAP)、关键日志 (Security/System/Sysmon/PowerShell Operational)，引入专业团队开展 **攻击链复现、损失评估、根因修复**。

## 相关知识页面交叉引用

- **360安全大脑核心能力体系**：[[360-security-brain-ai-cloud-threat-intelligence]]、[[360-security-brain-bigdata-cloud]]、[[360-security-brain-expert-cloud]]、[[360-local-security-brain]]
- **APT组织画像库**：[[apt-c-42-wellmess-magic-mouse]]、[[golden-eagle-apt-c-34]]、[[darkhotel-apt-c-06-group-profile]]、[[lotus-blossom-apt-group]]、[[gamaredon-apt-ukraine-targeting]]、[[gallium-apt-telecom-targeting]]、[[apt33-elfin-iranian-apt-ics-targeting]]、[[zerocleare-wiper-malware-apt34]]、[[ramsay-malware-airgap-framework]]、[[apt-c-08-mobile-attack-analysis]]
- **网络空间测绘与资产发现**：[[360-quake-naming-seismic-exploration-analogy]]、[[360-quake-extended-threat-intelligence-application]]、[[360-quake-jarm-tls-fingerprinting]]、[[360-quake-oracle-cve-2020-5902-case-study]]、[[360-quake-cdn-asset-discovery-capabilities]]、[[cyberspace-surveying-mapping-theory-framework]]
- **工业互联网/关键基础设施安全**：[[360-industrial-internet-security-brain]]、[[360-industrial-internet-security-brain-electric-power]]、[[industrial-internet-security-risk-framework]]、[[iiot-smart-factory-lateral-movement-case-study]]、[[automotive-security-fundamentals]]、[[mercedes-benz-360-partnership-2019]]、[[mercedes-benz-mbux-vulnerabilities-2021]]
- **漏洞利用与威胁情报**：[[cve-2019-5544-vmware-openslp-rce]]、[[cve-2020-0796-smbghost-analysis]]、[[cve-2020-5902-f5-big-ip-rce]]、[[cve-2022-26134-confluence-ognl-rce-analysis]]、[[anubis-banking-trojan-maas-ecosystem]]、[[nemty-ransomware-technical-analysis]]、[[wannaren-ransomware-analysis]]、[[buran-ransomware-technical-analysis]]
- **安全运营与实战演练**：[[360-real-combat-exercise-case-study]]、[[isc2020-360soc-security-operations]]、[[isc2021-360soc-security-operations]]、[[isc2022-360soc-security-operations]]、[[360-attack-defense-strategy-cyber-range]]、[[360-attack-deception-defense-service]]

## 结语

APT-C-39 溯源案例展示了**“大数据+专家+知识库”**驱动的威胁情报生产模式在国家级APT归因中的决定性作用。360安全大脑通过**海量样本关联分析、基础设施历史溯源、人员开源情报融合、武器库代码比对**等手段，构建了完整的证据链，将攻击者锁定为 **CIA 及其核心开发人员 Joshua Schulte**。

此案再次警示：**网络空间已成为大国博弈的核心战场，关键基础设施、核心科研单位、大型企业面临常态化、专业化、隐蔽化的高级威胁。** 唯有构建**分布式安全大脑体系**、实现**全网大数据感知、威胁情报共享、专家联合作战、实战化攻防演练**，才能有效应对国家级APT组织的持续渗透。

> **参考来源**：360企业安全微信公众号《披露美国中央情报局CIA攻击组织（APT-C-39）对中国关键领域长达十一年的网络渗透攻击》 (2020-03-04)，360安全大脑APT威胁情报中心历年公开报告，Vault 7 维基解密原始文档，Joshua Schulte 美国司法部起诉书及判决文书。

## 来源

- [360数字安全-202001-202009_350](../sources/360数字安全-202001-202009_350.md)
