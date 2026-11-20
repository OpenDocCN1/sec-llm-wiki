---
title: GALLIUM APT组织针对全球电信行业的JBoss漏洞利用与横向移动攻击画像
description: 沉淀微软披露的GALLIUM威胁组织针对全球电信公司利用未修补JBoss漏洞、配合Mimikatz凭证导出实施横向移动的攻击战术、技术与程序（TTPs）分析
category: ai-security
tags:
- APT
- GALLIUM
- 威胁情报
- JBoss漏洞
- Mimikatz
- 横向移动
- 电信行业
- 微软威胁情报
date: 2019-12-20
updated: '2026-11-20'
---

## 概述

微软威胁情报团队（MSTIC）披露，**GALLIUM** 威胁组织自 2018 年至 2019 年中期间持续针对全球电信行业开展定向攻击活动。该组织利用互联网暴露面上未修补的 **JBoss 应用服务器漏洞** 作为初始访问向量，攻破边界后通过 **Mimikatz** 等通用凭证导出工具窃取域凭证，进而实施横向移动与持久化控制。

> **核心定位**：GALLIUM 属于典型的**国家级 APT 组织**，目标高度聚焦电信基础设施，战术特征为「漏洞利用入口 + 凭证窃取横向 + 长期潜伏窃密」。

## 攻击链复盘

### 初始访问：JBoss 未授权访问/反序列化漏洞

| 要素 | 详情 |
|------|------|
| **目标组件** | JBoss Application Server（WildFly 前身） |
| **典型漏洞** | CVE-2017-12149 (JBoss 反序列化 RCE)、JMX/JBoss 管理控制台未授权访问、HTTP Invoker 反序列化等 |
| **利用方式** | 扫描互联网暴露的 JBoss 管理端口（8080/9990/4447 等），利用已知 PoC 直接部署 WebShell 或执行系统命令 |
| **受害面** | 全球多家电信运营商的边缘业务系统、计费平台、增值业务门户等基于 Java EE 的中间件集群 |

> **关联背景**：JBoss 歷史高危漏洞长期存在于资产清单盲区，结合[[360-quake-cdn-asset-discovery-capabilities|网络空间测绘]]可快速定位暴露面，攻击者常将其作为「低成本、高成功率」的初始入口。

### 凭证获取：Mimikatz 及变体工具链

- **核心工具**：`mimikatz.exe`、`sekurlsa::logonpasswords`、`lsadump::dcsync` 等模块
- **执行场景**：
  1. 拿到 JBoss 进程上下文（通常以 `SYSTEM` 或高权限服务账号运行）
  2. 通过 `procdump`/`comsvcs.dll` 导出 `lsass.exe` 内存转储
  3. 离线或在线解析获取明文密码、NTLM Hash、Kerberos Ticket
- **横向移动凭证**：优先收集域管理员、服务账号、数据库账号凭证，构建「凭证图谱」

> **技术关联**：Mimikatz 在内网渗透中的标准化用法详见[[kerberos-golden-ticket-attack-mimikatz-implementation|Kerberos 黄金票据攻击与 Mimikatz 实现细节]]。

### 横向移动与持久化

| 战术 | 技术手段 (MITRE ATT&CK) | 观测到的具体行为 |
|------|--------------------------|------------------|
| **横向移动** | T1021.004 Pass the Hash / T1021.005 Pass the Ticket | 利用窃取的 NTLM Hash/Kerberos Ticket 通过 `PsExec`、`WMI`、`SMB`、`RDP` 等协议向域控、数据库服务器、计费系统扩散 |
| **持久化** | T1505.003 WebShell / T1556.002 Password Filter / T1050 New Service | 在 JBoss 部署目录植入 JSP/ASPX WebShell；在域控注册恶意 Security Support Provider (SSP) 或 Password Filter DLL |
| **防御规避** | T1070.004 File Deletion / T1027 Obfuscated Files | 使用时间戳篡改、文件名伪装（如 `sqlservr.exe`）、PowerShell 编码命令清理痕迹 |
| **发现/收集** | T1083 File Discovery / T1005 Data from Local System | 定向搜索 CDR（通话详单）、HLR/VLR 数据、SIGTRAN 信令日志、核心网配置文件 |

## 威胁画像与归因特征

| 维度 | 评估结论 |
|------|----------|
| **活跃周期** | 2018 年初 ~ 2019 年中（高强度），此后转入低频隐蔽期 |
| **目标行业** | **电信运营商**为核心，覆盖移动、固网、卫星、宽带等全业务链条 |
| **目标地域** | 全球多个国家/地区，呈现「战略情报收集」而非单一地缘政治指向 |
| **攻击基础设施** | 利用合法云服务商（AWS/Azure/DigitalOcean）搭建 C2 中转，域名采用动态 DNS、Fast Flux 技术 |
| **工具集特征** | 「生存于土地」为主：Mimikatz、PowerShell、WMI、PsExec、开源扫描器（Nmap、Masscan），极少投放定制化恶意样本 |
| **操作安全 (OPSEC)** | 严格限制交互时间窗口、使用跳板主机链路、定期轮换 C2 IP、清理 Windows 事件日志（Security/System/PowerShell Operational） |

## 检测与响应建议

### 资产暴露面收敛（预防左移）
- **网络空间测绘持续监测**：接入[[360-quake-cdn-asset-discovery-capabilities|360 Quake]]/[[360-quake-search-syntax-usage-tips|Quake 搜索语法]]，定期扫描全网资产的 JBoss 管理端口（8080/9990/4447/8083/8443 等），识别未授权访问、弱口令、已知 CVE 暴露
- **补丁管理**：建立中间件组件版本台账，JBoss/WildFly 升级至 7.2.0+ / 10.1.0+ 并启用 Elytron 安全框架，禁用旧版 Legacy Security Realm
- **网络分段**：将中间件管理界面置于独立 VLAN，仅允许堡垒机/运维平台单向访问，禁止直通互联网

### 凭证保护与横向移动阻断
| 措施 | 实施要点 |
|------|----------|
| **启用 Credential Guard** | Windows 10/Server 2016+ 开启 VBS + HVCI，将 LSASS 隔离于 VTL-1，阻断 Mimikatz 直接读取内存 |
| **限制 NTLM 认证** | 组策略配置「Network security: Restrict NTLM: NTLM authentication in this domain」为「Deny all」，强制 Kerberos |
| **部署 LAPS** | 本地管理员密码解决方案（LAPS）为每台主机生成唯一、定期轮换的本地管理员密码，消除横向移动的「万能钥匙」 |
| **监控异常认证** | SIEM 关联 `Event ID 4624 (Logon Type 3/9/10)`、`4672 (Special Privileges)`、`4688 (Process Creation: mimikatz/sekurlsa/lsadump)`、`5140 (Network Share Access)`，建立「凭证复用」告警模型 |

### 应用层 WebShell 与持久化检测
- **文件完整性监控 (FIM)**：对 JBoss 部署目录（`standalone/deployments/`、`domain/servers/*/deployments/`）实施实时哈希比对，告警新增/修改 `.jsp`、`.war`、`.class` 文件
- **流量行为分析**：NDR/流量镜像识别「短连接高频心跳」、「非业务时段大流量上传」、「HTTP Header 异常（User-Agent 为空/含 PowerShell 特征）」等 WebShell 通讯模式
- **内存马/无文件检测**：结合 EDR 针对 `java.exe`/`jboss-modules.jar` 进程的 `java.lang.Runtime.exec`、`ProcessBuilder.start`、JNI `RegisterNatives` 等敏感 API 调用进行 Hook 审计

### 威胁狩猎与情报融合
- **IOC 回溯**：利用[[360-quake-jarm-tls-fingerprinting|JARM TLS 指纹]]、[[cobalt-strike-team-server-quake-scanning|Cobalt Strike Team Server 指纹]]对历史流量/日志进行全量回溯，发现潜在关联 C2 基础设施
- **ATT&CK 映射**：将观测到的 TTPs 映射至 [[apt-detection-deployment-strategy|APT 检测部署策略]] 中的检测规则库，构建「GALLIUM 专用检测包」
- **情报共享**：加入 ISAC/ISAO 或[[360-liewang-platform-cybercrime-investigation|360 猎网平台]]等威胁情报共享社区，获取最新 GALLIUM 基础设施变更、工具链演进情报

## 时间线关键节点（公开披露）

| 时间 | 事件 | 来源 |
|------|------|------|
| 2018 Q1 | 首批电信运营商检测到 JBoss 漏洞利用痕迹，关联 GALLIUM 基础设施 | 微软 MSTIC 内部遥测 |
| 2018 Q3 | 活动高峰期，全球至少 12 家 Tier-1 运营商受影响 | 行业 ISAC 通报 |
| 2019-06 | 微软官方博客发布《GALLIUM: Targeting global telecom》披露详细 TTPs | Microsoft Threat Intelligence Blog |
| 2019-12 | 360 安全大脑微信公众号刊发《时报|新泽西最大医院系统遭勒索软件攻击》文末附带 GALLIUM 预警摘要 | 本页面归档文章 |

## 关联知识库页面

- [[apt-c-08-mobile-attack-analysis]] — APT-C-08（蔓灵花）移动端攻击分析，对比不同 APT 组织的初始访问偏好
- [[kerberos-golden-ticket-attack-mimikatz-implementation]] — Mimikatz 核心模块原理与黄金票据构造细节
- [[360-quake-cdn-asset-discovery-capabilities]] — 网络空间测绘在资产暴露面发现中的实战能力
- [[360-quake-search-syntax-usage-tips]] — Quake 搜索语法速查，用于快速定位 JBoss 等高危组件
- [[cobalt-strike-team-server-quake-scanning]] — Cobalt Strike C2 基础设施指纹识别与溯源方法
- [[apt-detection-deployment-strategy]] — 组织部署 APT 检测能力的选型指南与成熟度模型
- [[360-2019-ransomware-annual-review]] — 2019 勒索软件态势回顾，理解同期威胁背景
- [[daily-security-digest-20191220]] — 同期每日安全看点，含 APT-C-08 等其他 APT 动态

## 小结

GALLIUM 案例再次印证：**「已知漏洞 + 弱凭证管理 + 缺乏纵深检测」仍是关键信息基础设施面临的顶级风险组合**。电信行业作为国家关键信息基础设施（CII）核心节点，需从**资产暴露面收敛、凭证体系零信任重构、应用层运行时防护、威胁狩猎常态化**四个维度构建针对 APT 的纵深防御体系。

## 来源

- [360数字安全-201909-202001_057](../sources/360数字安全-201909-202001_057.md)
