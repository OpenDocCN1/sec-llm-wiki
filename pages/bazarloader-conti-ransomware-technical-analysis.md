---
title: BazarLoader Conti 勒索组织技术深度解析：投递链、持久化、C2 通信与内网渗透战术
description: 深度解析 Conti 勒索组织 BazarLoader 木马的投递链（钓鱼邮件、恶意宏）、持久化机制（注册表、regsvr32）、C2 通信特征（TLS、Cookie
  参数、证书指纹）及内网渗透战术（adfind 信息收集、横向移动、Cobalt Strike 上线、域控接管），并结合 360 Quake 网络空间测绘技术批量发现
  C2 基础设施的实战流程与威胁情报产出。
category: program-analysis
tags:
- BazarLoader
- Conti
- 勒索软件
- C2基础设施
- 网络空间测绘
- 360 Quake
- Cobalt Strike
- 内网渗透
- 威胁情报
- 持久化
date: 2021-10-04
updated: '2026-11-19'
---
## 概述

Conti 勒索组织自 2019 年 10 月首次出现以来，采用 **RaaS（Ransomware-as-a-Service）** 运营模式与 **双重勒索** 策略（文件加密 + 数据窃取威胁公开），截至 2021 年已攻击 150 余次、勒索金额超 1.8 亿美元。其核心加载器 **BazarLoader**（C++ 编写，2020 年 4 月首现）具备模块化设计，支持下载部署后续载荷（如 BazarBackdoor、Cobalt Strike）、窃取敏感数据，并通过 **区块链 DNS（Bazar 域）** 与 C2 通信，极大增强了基础设施的抗封锁能力。

本页面系统沉淀 BazarLoader 全攻击链技术细节，并结合 **360 Quake 网络空间测绘引擎** 从单样本溯源扩展至全网 C2 基础设施批量发现的完整威胁情报生产流程，形成可复用的「样本分析 → 特征提取 → 全网关联 → 画像分析 → 情报落地」知识闭环。

## 一、BazarLoader 投递链与初始访问

### 社会工程学钓鱼邮件活动

2021 年夏季观测到三大主要投递活动：

| 活动名称 | 诱饵主题 | 载荷形式 | 关键 IOC |
|----------|----------|----------|----------|
| **BazarCall** | 伪装业务通知邮件 | 含恶意宏的 Office 文档 | 邮件诱导点击下载恶意文件 |
| **Sleet Images Evidence.ZIP** | 侵权/版权投诉 | ZIP 压缩包内含恶意 Excel | 2021-07 上旬 |
| **TA551 (Shathak)** | 英语商务邮件 | 恶意 Excel 电子表格 | 2021-07 下旬 |

### 恶意宏执行与载荷释放流程

```mermaid
graph TD
    A[受害者打开恶意 Excel 并启用宏] --> B[宏释放新 Sheet 显示诱导内容]
    B --> C[从 hxxps://pawevi[.]com/lch5.dll 下载 BazarLoader DLL]
    C --> D[保存为 C:\Users\[username]\tru.dll]
    D --> E[regsvr32 执行 DLL 实现持久化]
    E --> F[BazarLoader 通过 443 端口从 104.248.174.225 下载 BazarBackdoor]
    F --> G[BazarBackdoor HTTPS C2 通信至 104.248.166.170]
    G --> H[注入 svchost.exe 下载 Cobalt Strike Beacon]
    H --> I[C:\Users\<user>\AppData\Local\Temp 落地]
    I --> J[rundll32 触发 Beacon 上线]
```

**关键技术点**：
- **DLL 伪装 EXE**：`lch5.dll` 实际为 DLL，通过 `regsvr32` 执行实现无文件落地执行特征规避
- **多阶段加载**：BazarLoader → BazarBackdoor → Cobalt Strike，每阶段独立 C2 通信，增强抗分析能力
- **进程注入目标**：`svchost.exe` 系统进程，隐匿恶意网络行为

> 交叉引用：[[shellcode-analysis-techniques]] 详述 Cobalt Strike Beacon Shellcode 逆向分析方法论；[[cobalt-strike-external-c2-smb-beacon]] 覆盖 SMB Beacon 与 External C2 通信模型。

## 二、持久化机制与权限维持

### 注册表持久化

```registry
; 样本通过 regsvr32 执行 DLL 时写入的注册表键值（典型 COM 组件注册路径）
HKCU\Software\Classes\CLSID\{GUID}\InprocServer32 = "C:\Users\[username]\tru.dll"
HKCU\Software\Classes\CLSID\{GUID}\InprocServer32\ThreadingModel = "Apartment"
```

### 计划任务与启动项补强

实战中常结合 **SchTask** 计划任务实现多层持久化，参考 [[schtask-persistence-tool]] 与 [[windows-scheduled-task-persistence-techniques]] 中的 XML 隐藏、Index/SD 键值篡改等高阶技巧。

## 三、C2 通信特征与流量指纹

### 网络连通性测试阶段

| 行为 | 目的 | IOC |
|------|------|-----|
| DNS 解析 `windows.update.com` | 测试网络连通性 | 合法域名伪装 |
| HTTP GET `https://microsoft.com/telemetry/update.exe` | 伪装合法遥测流量 | User-Agent 伪装为 Windows Update 客户端 |

### 正式 C2 通信阶段

**观测到的 C2 IP 与端口**：
- `104.248.174.225:443`（BazarBackdoor 下载）
- `104.248.166.170:443`（BazarBackdoor C2）
- `35.165.197.209:443`
- `3.101.57.185:443`

**协议与加密特征**：
- **TLSv1.2** 加密传输，规避企业内网流量审计设备（IDS/IPS、防火墙 DPI）
- **Cookie 参数控制 C2 指令下发**：HTTP 请求头中 `Cookie` 字段携带会话标识与指令编码
- **自签名证书批量生成**：Common Name 不可解析，证书国家与 C2 IP 归属国不一致，证书指纹可作为聚类特征

> 交叉引用：[[cobalt-strike-ssl-keystore-evasion]] 详述 SSL 证书指纹识别与重签名对抗；[[c2-redirectors-malleable-c2-profiles]] 覆盖 Malleable C2 Profile 流量混淆配置。

### 端口与协议分布统计（473 个 C2 IP 样本）

| 协议 | 独立 IP 数 | 占比 | 战术意图 |
|------|------------|------|----------|
| HTTPS (443) | 313 | 66% | 流量加密隐匿，降低检出率 |
| HTTP (80) | 142 | 30% | 兼容性备用、混淆正常 Web 流量 |
| HTTP (8080) | 18 | 4% | 代理/替代端口，绕过防火墙策略 |

## 四、内网渗透战术与横向移动

### 域内信息收集（adfind 批量枚举）

```batch
:: 用户、计算机、OU、组、信任关系、子网、GPO 全维度收集
adfind.exe -f "(objectcategory=person)" > ad_users.txt
adfind.exe -f "objectcategory=computer" > ad_computers.txt
adfind.exe -f "(objectcategory=organizationalUnit)" > ad_ous.txt
adfind.exe -sc trustdmp > trustdmp.txt
adfind.exe -subnets -f (objectCategory=subnet) > subnets.txt
adfind.exe -f "(objectcategory=group)" > ad_group.txt
adfind.exe -gcb -sc trustdmp > trustdmp.txt
```

> 交叉引用：[[xd-security-internal-network-penetration-notes-day67-68]] 系统讲解域信息收集与 Bloodhound 攻击面建模。

### 凭证获取与横向移动组合拳

| 技术 | 工具/模块 | 说明 |
|------|-----------|------|
| **本地凭证导出** | Mimikatz / Cobalt Strike `hashdump` | `sekurlsa::logonpasswords` |
| **NTLM Relay / Pass-the-Hash** | Impacket `ntlmrelayx` / `psexec.py` | 结合 [[internal-network-pivoting-techniques]] 中 atexec、SMB Beacon 横向上线 |
| **漏洞利用横向** | EternalBlue (MS17-010)、ZeroLogon (CVE-2020-1472)、PrintNightmare (CVE-2021-34527) | 高价值目标优先（IT 管理员工作站、域控） |
| **隧道代理** | FRP / chisel / Cobalt Strike SOCKS4a | 多层代理穿透分段网络，参考 [[frp内网渗透应用]] 与 [[xd-security-internal-network-penetration-notes-day69-70]] |

### 域控接管与勒索部署

获取域管/域控权限后，通过 **组策略 (GPO)** 向全域主机下发：
1. 勒索软件加载器（加密文件）
2. 数据窃取脚本（压缩上传敏感目录）
3. 清理痕迹脚本（删除日志、清除影子副本、禁用恢复模式）

> 交叉引用：[[redteam-hw-opsec-guidelines]] 覆盖红队演练全流程 OPSEC 规范；[[named-pipe-smb-detection-sysmon]] 详述 Sysmon Event ID 17/18 检测 SMB 命名管道横向移动。

## 五、360 Quake 网络空间测绘批量发现 C2 基础设施

### 单样本特征提取 → 全网关联溯源流程

```mermaid
flowchart LR
    A[样本沙箱动态分析\n提取 C2 IP: 3.101.57.185] --> B[Quake 资产测绘\n搜索 ip:\"3.101.57.185\"]
    B --> C[观测 HTTP 响应指纹特征\n1. HTTP/1.1 404 Not Found\n2. Server: nginx\n3. robots.txt: User-agent: * Disallow: /]
    C --> D[构造 header_order_hash 与 html_hash\nheader_order_hash: 1b876ee75382d9b7962d454d3dfc5dd6\nhtml_hash: d41d8cd98f00b204e9800998ecf8427e]
    D --> E[Quake 全网检索语法\nheader_order_hash:\"1b876ee75382d9b7962d454d3dfc5dd6\" AND\nhtml_hash:\"d41d8cd98f00b204e9800998ecf8427e\" AND\nresponse:\"HTTP/1.1 404 Not found\" AND\nServer: nginx]
    E --> F[获取 473 个独立 C2 IP\n批量产出威胁情报]
```

**关键指纹字段说明**：
- `header_order_hash`：HTTP 响应头所有 Key 按序拼接后的 MD5，固定 Header 顺序是特定 Web 服务器/框架的强特征
- `html_hash`：HTTP Body 的 MD5，空页面（404）Body 为空，MD5 固定为 `d41d8cd98f00b204e9800998ecf8427e`

> 交叉引用：[[360-quake-extended-threat-intelligence-application]] 详述该实战案例完整流程；[[arl-continuous-asset-monitoring-fingerprint-detection]] 覆盖 ARL 持续化监控与自定义指纹接入；[[quake-search-syntax-usage-tips]] 沉淀 Quake 搜索语法实战技巧。

### C2 基础设施画像分析

#### 国家/地区分布 Top 6

| 排名 | 国家/地区 | C2 IP 数 | 占比 | 战术解读 |
|------|-----------|----------|------|----------|
| 1 | 美国 | 139 | 29.4% | 目标多为美企，同国 C2 降低跨境流量告警 |
| 2 | 德国 | 87 | 18.4% | 欧洲核心枢纽，数据中心资源丰富 |
| 3 | 保加利亚 | 82 | 17.3% | 低成本 VPS、宽松监管、东欧网络出口 |
| 4 | 荷兰 | 37 | 7.8% | 阿姆斯特丹互联网交换中心，带宽优势 |
| 5 | 法国 | 25 | 5.3% | 同欧盟数据合规掩护 |
| 6 | 新西兰 | 21 | 4.4% | 远程地理位置干扰溯源定位 |

> **值得关注**：摩尔多瓦、保加利亚等小国亦有部署，体现运营者刻意分散地理风险。

#### VPS 运营商与 C 段聚集特征

| 运营商 | 国家 | C2 IP 数 | 典型 C 段 | 备注 |
|--------|------|----------|-----------|------|
| **Amazon (AWS)** | 美国 | 86 | 162.33.177.0/24、162.33.178.0/24、162.33.179.0/24、23.160.193.0/24 | 专业云服务、API 自动化部署、弹性 IP 池 |
| **Zappie Host LLC** | 新西兰 | 19 | 103.208.86.0/24 | 商用级 SSD VPS、低价促销 |
| **MivoCloud SRL** | 罗马尼亚/摩尔多瓦 | 19 | - | OVH 体系下游、批量 VPS 供应 |
| **Neterra Ltd.** | 保加利亚 | 79 | 31.13.195.0/24、87.120.8.0/24 | 东欧骨干网运营商、自有光纤骨干 |

**战术启示**：
- **同 C 段聚集**：单次批量采购连续 IP，便于自动化部署脚本循环配置
- **大厂云混淆**：AWS IP 信誉度高，易绕过基于 IP 信誉的封锁策略
- **区域性运营商深度绑定**：Neterra 占保加利亚 C2 近 96%，提示运营者与当地服务商存在长期合作或账号囤积

#### 证书指纹聚类特征

- **全量自签名**：无 CA 信任链，证书主体（CN）均为不可解析的随机字符串
- **批量生成特征**：证书有效期、密钥长度、签名算法高度一致
- **国家不一致**：证书 `C`（国家）字段与 C2 IP 归属国频繁错位（如 IP 在美国，证书 `C=DE`），干扰基于证书归属地的溯源

> 交叉引用：[[gitlab-version-fingerprinting-static-assets]] 类似利用静态资源哈希做版本指纹；[[pan-os-globalprotect-version-detection-etag]] 利用 ETag/Last-Modified 做版本指纹识别。

## 六、威胁情报落地与防御建议

### IOC 清单（持续更新）

| 类型 | 值 | 标签 | 来源 |
|------|-----|------|------|
| IPv4 | 3.101.57.185 | BazarLoader C2 | 样本动态分析 |
| IPv4 | 104.248.174.225 | BazarBackdoor 下载源 | 样本动态分析 |
| IPv4 | 35.165.197.209 | BazarLoader C2 | 样本动态分析 |
| IPv4 | 104.248.166.170 | BazarBackdoor C2 | 样本动态分析 |
| Domain | pawevi.com | 载荷投递域名 | 样本静态分析 |
| File Path | C:\Users\[username]\tru.dll | BazarLoader 落地路径 | 行为分析 |
| File Path | C:\Users\<user>\AppData\Local\Temp\*.dll | Cobalt Strike Beacon 落地路径 | 行为分析 |
| Registry | HKCU\Software\Classes\CLSID\{GUID}\InprocServer32 | COM 组件持久化 | 行为分析 |
| Tool | adfind.exe | 域内信息收集 | 实战观测 |
| Tool | Cobalt Strike Beacon | 后渗透框架 | 实战观测 |

### 检测与阻断策略

| 防御层面 | 措施 | 参考实现 |
|----------|------|----------|
| **网络层** | 封锁上述 C2 IP/域名；部署 TLS 指纹识别（JA3/JA3S）匹配 BazarLoader ClientHello 特征；启用 HTTP Header 顺序哈希（`header_order_hash`）与 Body 哈希（`html_hash`）联合规则 | [[360-quake-extended-threat-intelligence-application]]、[[deep-protocol-feature-analysis]] |
| **主机层** | 监控 `regsvr32.exe`、`rundll32.exe` 非标准路径加载 DLL；审计计划任务创建（Event ID 4698）与 COM 组件注册（Sysmon Event ID 12/13/14）；部署内存扫描规则检测 Cobalt Strike Beacon 特征（睡眠掩码、管道名、Malleable Profile 指纹） | [[memory-scanning-tools-evasion-techniques]]、[[schtask-persistence-tool]]、[[windows-scheduled-task-persistence-techniques]] |
| **身份与访问** | 强制 MFA、禁用 NTLMv1、启用 LSA Protection（RunAsPPL）、部署 Tiered Administration 模型限制域管横向移动 | [[xd-security-internal-network-penetration-notes-day67-68]]、[[windows-token-nerfing-pplguard-trusted-labels]] |
| **应急响应** | 建立「BazarLoader/Conti」专项狩猎规则包：adfind 批量执行检测、Cobalt Strike 管道命名模式（`msagent_*`、`postex_*`）、PrintNightmare/ZeroLogon 利用链关联告警 | [[threat-attribution-tracing-techniques]]、[[security-incident-response-webshell-case-study]] |

### 威胁情报共享与协作

- **STIX/TAXII 格式推送**：将 C2 IP、域名、文件哈希、TTP 映射至 MITRE ATT&CK（T1566.001、T1059.005、T1547.001、T1071.001、T1021.002、T1486 等）
- **ISAC/ISAO 圈层同步**：金融、能源、医疗等重点行业优先推送
- **持续化监控**：接入 [[arl-continuous-asset-monitoring-fingerprint-detection]] 体系，配置 Quake/ARL 定时任务，新增 C2 IP 自动入库、告警、下发封锁策略

## 七、参考资料与延伸阅读

1. The DFIR Report: [BazarLoader and the Conti Leaks](https://thedfirreport.com/2021/10/04/bazarloader-and-the-conti-leaks/)
2. Tria.ge 沙箱分析报告: [210716-v4jh8hf6ea](https://tria.ge/210716-v4jh8hf6ea/behavioral2)
3. Cyware Research: [BazarLoader - A Malware with Nastiest Tricks](https://cyware.com/research-and-analysis/bazarloader-a-malware-with-nastiest-tricks-0ef1)
4. Unit 42: [BazarLoader Network Reconnaissance](https://unit42.paloaltonetworks.com/bazarloader-network-reconnaissance/)
5. 360CERT 预警通告: [详情](https://cert.360.cn/warning/detail?id=8d113d8786af993a847bfc2e98c92ac6)
6. [[360-quake-extended-threat-intelligence-application]] — 360 Quake 批量发现 BazarLoader C2 实战全记录
7. [[cobalt-strike-external-c2-smb-beacon]] — Cobalt Strike SMB Beacon 与 External C2 通信模型深度解析
8. [[internal-network-pivoting-techniques]] — 0x727 Aggressor Script 工具包横向移动模块实战
9. [[memory-scanning-tools-evasion-techniques]] — 主流内存扫描工具检测原理与 UDRL 规避技术对抗
10. [[threat-attribution-tracing-techniques]] — 威胁溯源技术体系与反溯源对抗实战

---
*页面维护：数字知识库策展人 | 最后更新：2024-12-19 | 版本：1.0*

## 来源

- [360Quake空间测绘-202011-202304_37](../sources/360Quake空间测绘-202011-202304_37.md)
