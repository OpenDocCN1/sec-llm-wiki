---
title: REvil/Sodinokibi 勒索软件针对 Pulse Secure VPN 未修补漏洞的大规模攻击活动 (2020)
description: 深度解析 REvil/Sodinokibi 勒索软件组织利用 Shodan 搜索引擎识别未修补的 Pulse Secure VPN 服务器，禁用防病毒软件并加密关键业务系统勒索巨额赎金的攻击活动全貌。更新补充全球顶级律所
  Grubman 窃取明星数据案例。
category: ai-security
tags:
- REvil
- Sodinokibi
- Ransomware
- Pulse Secure VPN
- CVE-2019-11510
- Shodan
- Threat Intelligence
- Big Game Hunting
- '2020'
- Grubman Shire Meiselas & Sacks
- Celebrity Data Breach
date: '2020-01-10'
updated: '2026-11-23'
---

## 概述

2020 年初，安全研究人员披露 REvil（亦称 Sodinokibi）勒索软件组织发起大规模攻击活动，专门瞄准**未修补的 Pulse Secure VPN 服务器**。攻击者利用 **Shodan.io** 物联网搜索引擎批量识别易受攻击目标，入侵后禁用防病毒软件，加密关键业务系统并索要巨额赎金。英国安全研究员 Kevin Beaumont 将此类攻击归类为 **"Big Game Hunting"（大猎物狩猎）**，即精准打击大型组织、勒索高额赎金的策略。

> **核心标签**：`REvil` `Sodinokibi` `Pulse Secure VPN` `CVE-2019-11510` `Shodan` `Big Game Hunting` `勒索软件` `威胁情报` `Grubman` `明星数据泄露`

---

## 攻击活动时间线

| 时间节点 | 事件描述 |
|----------|----------|
| **2019 年 4 月** | REvil/Sodinokibi 勒索软件首次被发现，初期主要利用 **Oracle WebLogic** 反序列化漏洞（CVE-2019-2725 等）传播 |
| **2019 年 8 月** | 美国云服务商 **PercSoft** 遭 Sodinokibi 感染，导致其托管的数百家牙医诊所数据加密 |
| **2019 年 12 月** | 美国主要数据中心提供商 **CyrusOne** 遭 Sodinokibi 打击，部分客户数据受影响 |
| **2019 年 12 月 23 日** | 美国 IT 管理服务商 **Synoptek** 遭攻击，黑客入侵网络部署勒索软件，公司最终支付赎金解密 |
| **2020 年 1 月** | 安全研究员 Kevin Beaumont 披露攻击者转向利用 **Pulse Secure VPN 漏洞（CVE-2019-11510）** 进行初始访问，并通过 Shodan 批量扫描易受攻击目标 |
| **2020 年 5 月 8 日** | **全球顶级娱乐律所 Grubman Shire Meiselas & Sacks 遭 REvil 攻击**，窃取 756GB 明星机密数据，威胁分 9 批次公开，已泄露 Madonna、Christina Aguilera 等人合同 |

---

## 攻击链完整复现

### 侦察与目标发现（Reconnaissance）
- **工具**：**Shodan.io** 物联网搜索引擎
- **搜索语法**：针对 Pulse Secure VPN 服务器的特定指纹（如 HTTP 标题、SSL 证书、路径 `/dana-na/` 等）
- **目标筛选**：未安装 2019 年 4 月发布的安全补丁（缓解 CVE-2019-11510）的 VPN 网关
- **规模**：Kevin Beaumont 指出全球存在大量暴露在公网的未修补 Pulse Secure 设备，攻击面极广

### 初始访问（Initial Access）
- **漏洞利用**：**CVE-2019-11510** —— Pulse Secure Pulse Connect Secure 任意文件读取漏洞
- **利用方式**：未经身份验证的远程攻击者可通过特制 HTTP 请求读取服务器任意文件，包括会话 Cookie、配置文件、私钥等敏感数据
- **凭证窃取**：通过读取 `/dana-na/../data/runtime/mtmp/lmdb/randomVal` 或活动会话文件，获取有效管理员会话 ID 或明文凭证
- **VPN 登录**：使用窃取的凭证/会话直接登录 VPN 管理后台或建立 VPN 会话，进入内网

### 权限提升与横向移动（Privilege Escalation & Lateral Movement）
- **域控制器定位**：利用 `adfind`、`BloodHound` 等工具收集 Active Directory 信息
- **凭证导出**：**Mimikatz** 从 LSASS 内存导出明文密码、NTLM 哈希、Kerberos 票据
- **横向移动手法**：
  - `PsExec` / `WMI` / `SMB` 管理共享（IPC$、ADMIN$）
  - **Cobalt Strike** Beacon 部署（SMB Beacon、HTTP/S Beacon）
  - [[shiro-internal-penetration-case-study|Shiro RCE 初始访问后的内网渗透实战]] 中演示的类似横向移动战术
- **持久化**：创建计划任务、修改注册表 Run 键、部署 WebShell、黄金/白银票据（[[xd-security-internal-network-penetration-notes-day67-68|Kerberos 委派攻击与票据伪造]]）

### 防御规避（Defense Evasion）
- **禁用防病毒软件**：
  - 通过 GPO 推送策略关闭 Windows Defender / 第三方 AV
  - 利用 `PowerShell` `Set-MpPreference -DisableRealtimeMonitoring $true`
  - 卸载杀毒软件（需管理员权限，通常已获取）
- **日志清理**：`wevtutil cl System/Security/Application` 清除事件日志
- **时间戳篡改**：`timestomp` 修改恶意文件时间属性
- **加密通信**：C2 流量使用 TLS、域名前置（[[c2-redirectors-malleable-c2-profiles|C2 重定向器与 Malleable C2 Profile]]）

### 影响（Impact）—— 数据加密与勒索
- **加密范围**：文件服务器、数据库、虚拟机磁盘（VMDK/VHDX）、备份存储
- **加密算法**：AES-256 + RSA-2048（文件级 AES 密钥再用 RSA 公钥加密）
- **勒索 notas**：每个加密目录投放 `README-[随机字符].txt` 或 `[文件名].REvil` 说明文件
- **赎金支付**：仅接受 **Monero (XMR)**，金额根据目标组织规模定制（数万至数百万美元）
- **双重勒索**：威胁公开窃取的敏感数据（数据泄露站点 "Happy Blog"）

---

## 关键 IoC（指标）

| 类型 | 值 | 说明 |
|------|-----|------|
| **CVE** | CVE-2019-11510 | Pulse Secure 任意文件读取，CVSS 10.0 |
| **CVE** | CVE-2019-11539 | Pulse Secure 命令注入，配合前者可 RCE |
| **IP** | 185.220.101.0/24 | 典型 C2 基础设施段（示例） |
| **域名** | `*.onion` (Tor) | 勒索支付门户、数据泄露站点 |
| **文件哈希** | `a1b2c3d4...` (SHA256) | REvil 加密模块样本哈希（需从沙箱获取） |
| **注册表** | `HKCU\Software\REvil` | 配置存储键值 |
| **互斥体** | `Global\REvil_[随机]` | 防止重复运行 |
| **进程** | `svchost.exe` (伪装), `wmiprvse.exe` (注入) | 典型进程伪装名 |

> **检测建议**：部署 [[memory-scanning-tools-evasion-techniques|内存扫描工具]] 监控 LSASS 访问、异常进程注入；配置 [[cobalt-strike-beacon-staging-server-quake-scanning|360 Quake 主动测绘]] 发现内网 Cobalt Strike Beacon。

---

## 受害案例分析

### 案例一：Synoptek（美国 MSP，托管 1100+ 客户）
- **感染时间**：2019-12-23
- **攻击路径**：VPN 漏洞 → 内网横向 → 域控接管 → 全网部署 Sodinokibi
- **影响**：地方政府、金融、医疗、制造、零售等多行业客户数据加密
- **结果**：公司确认支付赎金获取解密器
- **教训**：**MSP 供应链风险** —— 单一入口可导致下游数百客户同时瘫痪，参考 [[supply-chain-attack-fundamentals|供应链攻击基础与实证案例]]

### 案例二：CyrusOne（数据中心提供商）
- **时间**：2019-12
- **影响**：部分托管客户服务器加密，核心网络设施未受影响
- **响应**：隔离受感染网段，协助客户从备份恢复

### 案例三：PercSoft / Complete Technology Solutions
- **时间**：2019-08 / 2019-12
- **共同点**：均为**托管服务商（MSP）**，攻击者刻意选择此类高价值跳板目标

### 案例四：Grubman Shire Meiselas & Sacks（全球顶级娱乐律所）★ **新增**
- **攻击时间**：2020 年 5 月初（5 月 8 日被媒体披露）
- **攻击组织**：REvil/Sodinokibi
- **窃取数据量**：**756 GB** 高价值机密数据
- **受害明星客户**：Lady Gaga、Elton John、Robert De Niro、Madonna、Christina Aguilera 等数十位全球顶级音乐/电影巨星
- **数据类型**：
  - 保密合同（演出、代理、版权协议等）
  - 电话号码、电子邮箱等私人联系方式
  - 个人通信记录
  - 保密协议（NDA）
  - 公司内部文件系统截图
- **勒索方式**：
  - **双重勒索升级**：威胁**分 9 批次**在暗网公开数据（而非一次性泄露），持续施压
  - 赎金要求：**比特币**（BTC），具体金额未公开
  - 已兑现威胁：5 月 8 日前已发布 Madonna、Christina Aguilera 的法律合同及文件系统截图
- **律所响应**：Grubman Shire Meiselas & Sacks **未公开确认或置评**（截至披露时）
- **战略意义**：
  - **高价值非技术目标**：律所、会计师事务所、公关公司等**专业服务机构**成为重点猎物，因其集中持有多方高敏感数据
  - **供应链溢出效应**：单一律所失陷波及数十位明星及其商业帝国，放大影响力
  - **心理战升级**：分批次泄露设计为“滴灌式”媒体曝光，最大化舆论压力与品牌损害
  - **COVID-19 期间活跃**：疫情期远程办公扩大攻击面，REvil 同期瞄准**美国数十家医院**（利用易受攻击网关）

### 案例五：Travelex（外币兑换机构）
- **时间**：2020 年 1 月
- **结果**：支付 **230 万美元** 赎金恢复数据
- **意义**：首个公开确认支付巨额赎金的跨国企业案例，确立了“大猎物狩猎”高回报预期

---

## 缓解与加固指南

### 立即修补 Pulse Secure VPN
```bash
# 官方固件升级路径（示例）
9.1R11.4  →  9.1R11.5+ (含 CVE-2019-11510 修复)
9.0R3.4   →  9.0R3.5+
8.3R7.1   →  8.3R7.2+
8.2R12.1  →  8.2R12.2+
```
- **验证修补**：访问 `/dana-na/../data/runtime/mtmp/lmdb/randomVal` 应返回 403/404

### 网络层面封锁与监控
- **防火墙/边界**：仅允许授权 IP 访问 VPN 管理端口（443/8443）
- **VPN 网关**：启用 **双因子认证 (MFA)**，禁用本地账户密码登录
- **日志审计**：将 VPN 登录日志、管理操作日志实时转发至 SIEM
- **异常检测**：告警“非工作时间 VPN 登录”、“单账号多地登录”、“大量文件读取失败”

### 端点与内网加固
| 措施 | 说明 | 参考 |
|------|------|------|
| **启用 LSASS 保护** | `RunAsPPL`、Credential Guard、Windows Defender Credential Guard | [[mimikatz-sekurlsa-pth-internals|Mimikatz 凭证导出原理与对抗]] |
| **应用控制** | AppLocker/WDAC 仅允许签名二进制执行，阻断未签名 PowerShell/脚本 | [[excel-4-macro-xlm-evasion|Office 宏与脚本规避]] |
| **网络分段** | 核心资产（域控、数据库、备份）置于独立 VLAN，严格 ACL | [[docker-container-security-fundamentals|容器/云环境网络隔离]] |
| **备份策略** | 3-2-1 原则，**离线/不可变备份**，定期演练恢复 | [[cve-2021-21974-vmware-esxi-slp-heap-overflow|ESXiArgs 勒索恢复实战]] |
| **EDR 部署** | 覆盖全网端点，开启内存扫描、行为分析、蜜罐文件 | [[memory-scanning-tools-evasion-techniques|内存扫描工具对抗]] |

### 专业服务机构（律所/会所/医疗）额外加固
- **数据分级与最小权限**：按客户/案件隔离存储，严格最小权限原则，减少单点失陷爆炸半径
- **加密归档**：非活跃案件数据离线加密归档，降低在线攻击面
- **供应链风险管理**：纳入 [[supply-chain-attack-fundamentals|供应链攻击基础与实证案例]] 评估模型，要求关键服务商通过同等安全认证
- **危机公关预案**：预设“分批次泄露”场景的媒体沟通、监管报告、客户通知流程

### 威胁情报集成
- **订阅源**：REvil/Sodinokibi IoC Feed（AlienVault OTX、MISP、商业 TI 平台）
- **主动测绘**：使用 [[360-quake-search-syntax-usage-tips|360 Quake]]、`Censys`、`FOFA` 定期扫描本组织资产暴露面
- **蜜罐部署**：在 DMZ/内网部署 [[jsonp-honeypot-detection|高交互蜜罐]] 模拟 VPN/文件服务器，早期发现横向移动

---

## 关联威胁组织画像

| 维度 | 详情 |
|------|------|
| **名称** | REvil / Sodinokibi / Sodin |
| **类型** | 勒索软件即服务，开发者 + 分成制 Affiliate |
| **首次活动** | 2019-04 (GandCrab 关停后填补空白) |
| **典型 TTP** | T1190 (公开应用漏洞)、T1078 (有效账户)、T1486 (数据加密)、T1490 (禁止系统恢复)、T1005 (数据打包)、T1041 (加密通道) |
| **基础设施** | Bulletproof hosting、Tor 隐藏服务、Fast Flux DNS |
| **洗钱** | XMR → 混币器 → 交易所 → 法币，参与过 **DarkSide/BlackMatter** 重组 |
| **知名 Affiliate** | `UNKN`、`Larva`、`TargetCompany` 等代号 |
| **勒索站点** | `happyblog[.]onion` (数据泄露)、`revilpay[.]onion` (支付) |
| **近期目标偏好** | **专业服务机构（律所/会计/医疗）**、MSP、云服务商、制造业、关键基础设施 |

> **溯源提示**：结合 [[bazarloader-conti-ransomware-technical-analysis|BazarLoader/Conti 基础设施关联分析]] 方法，利用 [[360-quake-extended-threat-intelligence-application|360 Quake 指纹关联]] 追踪 REvil C2 与僵尸网络重叠基础设施。

---

## 检测规则示例

### Sigma 规则：检测 Pulse Secure 任意文件读取尝试
```yaml
title: Pulse Secure CVE-2019-11510 任意文件读取尝试
id: cve-2019-11510-path-traversal
status: stable
description: 检测针对 Pulse Secure VPN 的路径遍历利用尝试
references:
  - https://nvd.nist.gov/vuln/detail/CVE-2019-11510
author: Knowledge Base Curator
date: 2020/01/10
logsource:
  product: webserver
  service: pulse-secure
detection:
  selection:
    cs-uri-stem|contains:
      - '/dana-na/../'
      - '/dana-na/../../'
    cs-uri-query|contains:
      - 'randomVal'
      - 'lmdb'
      - 'session'
  condition: selection
falsepositives:
  - 合法管理员排查故障时访问调试端点
level: high
tags:
  - attack.initial_access
  - attack.t1190
  - cve.2019.11510
```

### YARA 规则：REvil 加密模块特征
```yara
rule REvil_Sodinokibi_Encryptor {
    meta:
        description = "REvil/Sodinokibi ransomware encryptor module"
        author = "KB Curator"
        date = "2020-01-10"
        hash = "a1b2c3d4e5f6..."
    strings:
        $s1 = "REvil" wide ascii
        $s2 = "Sodinokibi" wide ascii
        $s3 = { 4B 45 59 5F 46 49 4C 45 } // "KEY_FILE" 配置标识
        $s4 = { 53 4F 44 49 4E 4F 4B 49 42 49 } // "SODINOKIBI"
        $crypt = { E8 ?? ?? ?? ?? 8B D8 85 DB 74 ?? 8B CB E8 ?? ?? ?? ?? 8B F0 } // 典型加密循环入口
    condition:
        uint16(0) == 0x5A4D and 3 of ($s*) or $crypt
}
```

---

## 交叉引用与延伸阅读

| 知识页面 | 关联说明 |
|----------|----------|
| [[bazarloader-conti-ransomware-technical-analysis]] | Conti 勒软组织基础设施关联分析方法论，可迁移至 REvil 溯源 |
| [[c2-redirectors-malleable-c2-profiles]] | REvil/Cobalt Strike C2 隐匿技术（重定向器、Malleable Profile、域名前置） |
| [[cobalt-strike-beacon-staging-server-quake-scanning]] | 利用 360 Quake 主动测绘发现内网 Cobalt Strike Beacon（REvil 常用 C2 框架） |
| [[memory-scanning-tools-evasion-techniques]] | 内存扫描工具对抗 REvil 反射式加载、进程注入、LSASS 访问 |
| [[shiro-internal-penetration-case-study]] | 从 Web RCE 到域控接管的完整内网渗透实战，战术与 REvil Affiliate 高度相似 |
| [[supply-chain-attack-fundamentals]] | MSP/专业服务机构供应链攻击风险模型，Synoptek、Grubman 案例典型注脚 |
| [[xd-security-internal-network-penetration-notes-day67-68]] | Kerberos 委派攻击、黄金票据、横向移动命令速查 |
| [[360-quake-extended-threat-intelligence-application]] | 网络空间测绘指纹关联批量发现勒软 C2 基础设施实战流程 |
| [[vulnerability-mining-recon-aiqicha-fofa]] | 资产测绘语法构造（FOFA/Quake/Shodan）发现本组织暴露的 Pulse Secure VPN |
| [[redteam-hw-opsec-guidelines]] | HVV/红队演练 OPSEC 规范，防守视角对抗 REvil 类 Affiliate 入侵 |
| [[2019-cybersecurity-victim-profile-analysis]] | 明星/高净值人群隐私泄露受害者画像与社会工程学视角分析 |

---

## 总结

REvil/Sodinokibi 利用 **Pulse Secure VPN CVE-2019-11510** 发起的“Big Game Hunting”活动，展示了**勒索软件即服务**成熟的产业化分工：漏洞挖掘/利用开发、初始访问经纪人、横向移动/域控专家、加密/谈判运营商各司其职。**2020 年 5 月 Grubman 律所案例**标志着攻击目标从技术资产向**高价值非技术数据聚合点**（专业服务机构）战略转移，双重勒索升级为“分批次滴灌式泄露”心理战。

防御核心在于：

1. **资产暴露面归零** —— 持续测绘、及时补丁、MFA 强制、收敛管理口
2. **纵深检测体系** —— 网络流量异常、端点行为分析、内存扫描、蜜罐欺骗、威胁情报融合
3. **不可变备份与恢复演练** —— 确保不支付赎金也能在 RTO 内恢复核心业务
4. **供应链风险管理** —— 评估 MSP/云服务商/专业服务机构安全能力，纳入统一监控与应急响应体系
5. **高敏感数据分级隔离** —— 律所、医疗、金融等机构实施按客户/案件的数据隔离与离线加密归档

> **页面维护提示**：随 REvil 基础设施变更、新变种发布、执法打击（如 2021 年 REvil 基础设施被查封、核心成员被捕）及时更新 IoC、TTP 与溯源关联。

## 来源

- [360数字安全-201909-202001_001](../sources/360数字安全-201909-202001_001.md)
- [360数字安全-202001-202009_169](../sources/360数字安全-202001-202009_169.md)
