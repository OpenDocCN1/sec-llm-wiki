---
title: 360 Quake 网络空间测绘在 BazarLoader C2 基础设施批量发现中的实战应用
description: 基于 360 Quake 网络空间测绘引擎，通过 HTTP 响应指纹关联技术批量发现 Conti 勒索组织使用的 BazarLoader
  木马 C2 控制服务器，沉淀从样本溯源到全网资产测绘的完整威胁情报生产流程。
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- 威胁情报
- BazarLoader
- Conti 勒索组织
- C2 基础设施
- 批量发现
- 指纹关联
- 勒索软件
- 实战案例
date: 2021-10-15
updated: '2026-11-19'
---

## 概述

本页面记录 360 安全大脑团队利用 **360 Quake 网络空间测绘引擎**，对 **Conti 勒索组织** 使用的 **BazarLoader 木马** C2（Command & Control）基础设施进行批量发现与分析的完整实战案例。文章展示了从恶意样本动态分析提取网络特征，到构造 Quake 检索语法实现全网 C2 资产关联，再到多维度统计分析（国家分布、VPS 运营商、证书特征、端口协议分布）的威胁情报生产全链路。

> **核心价值**：演示了网络空间测绘在 APT/勒索软件威胁情报生产中的实战落地能力，为组织快速识别已失陷资产、阻断 C2 通信通道提供了可复用的技术方法论。

## 背景：Conti 勒索组织与 BazarLoader 木马

### Conti 勒索组织画像

- **首次出现**：2019 年 10 月
- **运营模式**：RaaS（Ransomware-as-a-Service）+ 双重勒索（加密文件 + 窃取数据威胁公开）
- **攻击规模**：声称成功攻击 150+ 次，勒索金额超 1.8 亿美元
- **核心工具链**：BazarLoader（初始加载器） → BazarBackdoor（后门） → Cobalt Strike（C2 框架） → 勒索软件载荷

### BazarLoader 技术特征

| 特征维度 | 详情 |
|----------|------|
| **编程语言** | C++ |
| **发现时间** | 2020 年 4 月 |
| **通信机制** | 区块链 DNS + .bazar 域名（早期）；后转为 IP 直连 HTTPS |
| **持久化方式** | 注册表 Run 键值 + `regsvr32` 执行 DLL |
| **投递向量** | 恶意邮件附件（Excel 宏、ZIP 压缩包）、社会工程学诱饵（DocuSign 伪装、版权侵权主题） |
| **典型攻击活动** | "BazarCall"（2021 夏季）、"Sleet Images Evidence.ZIP"（7 月初）、TA551/Shathak 英语邮件投递（7 月底） |

### 样本动态分析关键 IOC

```text
# 初始下载
hxxps://pawevi[.]com/lch5.dll → 保存为 C:\Users\[username]\tru.dll

# C2 通信 IP（样本中观测）
104.248.174.225:443  # BazarBackdoor 下载源
35.165.197.209:443   # C2 主控
3.101.57.185:443     # C2 备用

# 进程注入链
Excel 宏启动 → regsvr32 执行 DLL → svchost.exe 注入 → 下载 Cobalt Strike → rundll32 执行
```

### 后利用阶段典型行为

- **域内侦察**：大量使用 `adfind.exe` 枚举用户、计算机、OU、组、信任关系、子网
- **横向移动**：凭证导出 + 弱口令喷射 + 公开漏洞利用（EternalBlue/ZeroLogon/PrintNightmare）
- **权限提升**：域控制器组策略推送恶意载荷
- **C2 框架**：Cobalt Strike（SMB Beacon、HTTP/S Beacon、External C2）

> 相关技术背景：[[cobalt-strike-external-c2-smb-beacon]]、[[c2-redirectors-malleable-c2-profiles]]、[[covenant-c2-framework-analysis]]、[[internal-network-penetration-notes-day69-70]]、[[shiro-internal-penetration-case-study]]、[[listed-company-penetration-test-case-study]]

## BazarLoader 网络流量特征画像

### 连通性探测阶段

```http
# DNS 查询 Windows 更新服务器（测试网络连通性）
# HTTP 请求遥测地址
GET https://microsoft.com/telemetry/update.exe
```

### C2 通信阶段

| 特征 | 详情 |
|------|------|
| **传输协议** | TLSv1.2 over TCP 443 |
| **HTTP 状态码** | 404 Not Found（故意返回，隐藏真实服务） |
| **Server 头** | `nginx` |
| **响应体** | 空（Content-Length: 0） |
| **robots.txt** | `User-agent: *\nDisallow: /` |
| **Cookie 参数** | 用于会话标识与指令下发控制 |

### 指纹关键字段提取

通过对样本通流量的抓包分析，提取出以下高保真指纹特征：

| 指纹类型 | 字段 | 值 |
|----------|------|-----|
| **HTTP 头部顺序哈希** | `header_order_hash` | `1b876ee75382d9b7962d454d3dfc5dd6` |
| **HTML 响应体哈希** | `html_hash` | `d41d8cd98f00b204e9800998ecf8427e` (空响应体 MD5) |
| **状态行特征** | `response` | `HTTP/1.1 404 Not found` |
| **Server 头** | `Server` | `nginx` |

> **技术说明**：`header_order_hash` 为 HTTP 响应头所有 Key 按顺序拼接后的 MD5，可用于识别特定 Web 服务器配置指纹；`html_hash` 为响应体 MD5，空响应体固定为 `d41d8cd98f00b204e9800998ecf8427e`。

## Quake 检索语法构造与批量发现

### 核心检索语法

```quake
header_order_hash:"1b876ee75382d9b7962d454d3dfc5dd6" AND html_hash:"d41d8cd98f00b204e9800998ecf8427e" AND response:"HTTP/1.1 404 Not found" AND Server:"nginx"
```

### 检索结果统计

| 指标 | 数值 |
|------|------|
| **全网独立 C2 IP 总数** | 473 |
| **HTTPS 协议 C2 数** | 313 |
| **HTTP 协议 C2 数** | 160 |
| **主要开放端口** | 80、443、8080 |

> **Quake 检索技巧参考**：[[quake-search-syntax-usage-tips]]、[[quake-cdn-asset-discovery-capabilities]]、[[src-asset-collection-vulnerability-hunting-workflow]]、[[arl-continuous-asset-monitoring-fingerprint-detection]]

## C2 基础设施多维度画像分析

### 国家/地区分布（Top 6）

| 排名 | 国家/地区 | C2 IP 数量 | 占比 | 备注 |
|------|-----------|------------|------|------|
| 1 | 美国 | 139 | 29.4% | 目标主要为美企，C2 就近部署规避地理围栏检测 |
| 2 | 德国 | 87 | 18.4% | 欧洲核心枢纽，数据中心资源丰富 |
| 3 | 保加利亚 | 82 | 17.3% | 低成本 VPS、监管相对宽松，APT 组织常用 |
| 4 | 荷兰 | 37 | 7.8% | 欧洲网络枢纽，隐私保护法律有利 |
| 5 | 法国 | 25 | 5.3% | - |
| 6 | 新西兰 | 21 | 4.4% | 远程跳板，流量溯源困难 |

> **威胁情报洞察**：C2 部署国家与受害目标国家高度重合（美国占比最高），体现「就近部署、降低延迟、规避跨境流量审计」的运营策略。

### VPS 运营商与 IP 段聚类分析

#### 典型 C 段聚类案例

| 国家 | C 段 | IP 数量 | 运营商 | 运营商画像 |
|------|------|---------|--------|------------|
| 美国 | 162.33.178.0/24 | 12 | 亚马逊云 (AWS) | 全球最大云厂商，实例部署自动化程度高 |
| 美国 | 162.33.179.0/24 | 42 | 亚马逊云 (AWS) | **单 C 段最大聚类**，疑似批量脚本化开机 |
| 美国 | 162.33.177.0/24 | 22 | 亚马逊云 (AWS) | - |
| 美国 | 23.160.193.0/24 | 11 | NetInformatik Inc. | 美国中型托管商 |
| 新西兰 | 103.208.86.0/24 | 15 | Zappie Host LLC | 专注 SSD VPS，新西兰/南非机房 |
| 保加利亚 | 31.13.195.0/24 | 12 | Neterra Ltd. | 保加利亚主流电信/云服务商 |
| 保加利亚 | 87.120.8.0/24 | 18 | Neterra Ltd. | - |

#### 运营商汇总统计

| 运营商 | C2 IP 数量 | 核心特征 |
|--------|------------|----------|
| 亚马逊云 (AWS) | 86 | 弹性计算、API 自动化部署、全球可用区覆盖 |
| Neterra Ltd. | 79 | 东欧骨干网运营商，提供 VPS/专线/卫星业务 |
| Zappie Host LLC | 19 | 低成本 SSD VPS，新西兰/南非双机房 |
| MivoCloud SRL | 19 | 摩尔多瓦云服务商，OVH 体系关联 |

> **运营特征**：高度依赖 **云厂商 API 自动化批量开机**、**同 C 段密集分布**、**跨国混合部署**，典型「基础设施即代码」运维模式。

### TLS 证书特征分析

| 特征项 | 观测结果 | 意义 |
|--------|----------|------|
| **签名类型** | 100% 自签名 | 无需 CA 审核，快速生成，易批量化 |
| **Common Name (CN)** | 全部不可解析/随机字符串 | 无真实域名绑定，纯 IP 通信 |
| **证书国家字段** | 与 C2 物理部署国家**高度不一致** | 故意伪造元数据，干扰证书指纹溯源 |
| **生成方式** | 批量化脚本生成 | 序列号、有效期、Subject 字段高度相似 |

> **对抗启示**：传统基于证书指纹/域名的 C2 发现在此场景失效，需结合 **HTTP 应用层指纹 + TLS 握手特征 + IP 信誉** 多维关联。

### 端口与协议分布

| 端口 | 协议 | C2 数量 | 战术目的 |
|------|------|---------|----------|
| 443 | HTTPS (TLSv1.2) | 313 | 流量加密，绕过 DPI/IDS 关键字匹配，混入正常 Web 流量 |
| 80 | HTTP | 160 | 兼容性备用，部分环境仅放行 80/443 |
| 8080 | HTTP/HTTPS | 少量 | 代理/替代端口，规避端口层面封锁 |

> **检测对抗**：HTTPS 加密传输 + 标准 Web 端口 + 404 伪装响应 + nginx 通用 Server 头 = **高隐蔽性 C2 通道**。

## 威胁情报产出与防御应用

### 产出物清单

| 产出类型 | 内容 | 应用场景 |
|----------|------|----------|
| **C2 IP 列表** | 473 个独立 IP（含端口/协议） | 防火墙/边界网关封锁、流量审计规则命中 |
| **C 段聚类清单** | 7 个高密度 C 段 + 运营商归属 | 威胁狩猎范围收敛、关联资产发现 |
| **指纹特征库** | header_order_hash、html_hash、Server、状态行 | Quake/ZoomEye/FOFA 周期性回溯扫描 |
| **证书指纹库** | 自签名证书 Subject/Serial/公钥指纹 | TLS 握手阶段拦截、JA3S 指纹匹配 |
| **攻击链 TTP 映射** | MITRE ATT&CK 标签化 | 威胁建模、检测规则编写、红蓝对抗复盘 |

### MITRE ATT&CK 映射（节选）

| 技术 ID | 技术名称 | 本案例体现 |
|---------|----------|------------|
| T1566.001 | Phishing: Spearphishing Attachment | 恶意 Excel/Zip 邮件投递 |
| T1059.005 | Command and Scripting: Visual Basic | Excel 宏执行 |
| T1105 | Ingress Tool Transfer | 下载 BazarLoader DLL、Cobalt Strike |
| T1547.001 | Boot or Logon Autostart Execution: Registry Run Keys | 注册表持久化 |
| T1218.010 | Signed Binary Proxy Execution: Regsvr32 | `regsvr32` 执行 DLL |
| T1055.001 | Process Injection: Dynamic-link Library Injection | `svchost.exe` 注入 |
| T1071.001 | Application Layer Protocol: Web Protocols | HTTP/HTTPS C2 通信 |
| T1573.001 | Encrypted Channel: Symmetric Cryptography | TLSv1.2 加密通道 |
| T1008 | Fallback Channels | 多 IP/端口/协议备用通道 |
| T1018 | Remote System Discovery | `adfind.exe` 域内枚举 |
| T1021.004 | Lateral Movement: Pass the Hash | 凭证复用横向移动 |
| T1486 | Data Encrypted for Impact | 勒索加密 |

> **防御建议**：
> 1. **边界封锁**：导入 473 C2 IP 至防火墙/威胁情报平台（TIP）黑名单
> 2. **流量审计**：部署 JA3/JA3S 指纹检测 + HTTP 头部顺序哈希匹配规则
> 3. **主机侧**：监控 `regsvr32.exe`/`rundll32.exe` 非标准路径执行、Excel/Word 启动子进程（`cmd.exe`/`powershell.exe`/`regsvr32.exe`）
> 4. **威胁狩猎**：周期性在 Quake/FOFA/Shodan 回溯指纹，发现新增 C2 资产
> 5. **证书透明度监控**：关注自签名证书批量生成特征，结合 CT 日志发现关联基础设施

## 技术方法论总结：从样本到全网资产的关联分析流程

```mermaid
flowchart TD
    A[恶意样本获取] --> B[动态沙箱/流量分析]
    B --> C[提取网络层 IOC: IP、域名、URL]
    C --> D[深度流量特征提取: HTTP头顺序、响应体Hash、Server头、状态码、证书指纹]
    D --> E[构造 Quake/FOFA/Shodan 检索语法]
    E --> F[全网资产回溯扫描]
    F --> G[去重聚类: IP、C段、ASN、证书、指纹]
    G --> H[多维画像: 地理、运营商、协议、端口、证书]
    H --> I[威胁情报产出: IOC清单、TTP映射、检测规则]
    I --> J[防御部署: 边界封锁、流量审计、主机监控、周期狩猎]
    J --> K[反馈循环: 新样本/新指纹 → 回到步骤D]
```

### 关键技术要点

| 环节 | 核心技术 | 难点与对策 |
|------|----------|------------|
| **特征提取** | HTTP 头部顺序哈希、响应体 Hash、TLS 证书指纹、JA3/JA3S | 加密流量无法看明文 → 侧重握手阶段/应用层元数据特征 |
| **检索语法构造** | 多字段 AND 组合、Hash 精确匹配、正则模糊匹配 | 假阳性控制 → 组合 3+ 个高保真特征、人工复核抽样 |
| **聚类分析** | C 段/ASN/运营商/证书相似度/指纹相似度 | 资源规模大 → 引入图数据库/向量检索加速关联 |
| **画像刻画** | 地理归属、Whois 历史、被动 DNS、历史漏洞关联 | 数据源碎片化 → 建立统一资产画像数据模型 |

## 交叉引用：相关知识页面

### Quake 网络空间测绘体系

- [[quake-cdn-asset-discovery-capabilities]] - CDN 资产发现能力
- [[quake-search-syntax-usage-tips]] - 检索语法实战技巧
- [[arl-continuous-asset-monitoring-fingerprint-detection]] - ARL 持续化监控与指纹识别（含 Quake 集成）
- [[src-asset-collection-vulnerability-hunting-workflow]] - SRC 资产收集与漏洞挖掘工作流（含 Quake）
- [[gitlab-version-fingerprinting-static-assets]] - GitLab 版本指纹识别（Quake 实战）
- [[kubernetes-penetration-testing]] - K8s 渗透测试（Quake 资产测绘）
- [[pan-os-globalprotect-version-detection-etag]] - PAN-OS 版本指纹检测（Quake 统计）
- [[zimbra-attack-surface-analysis]] - Zimbra 攻击面分析（Quake 资产统计）
- [[zimbra-soap-api-post-exploitation]] - Zimbra 后渗透（Quake 资产测绘）

### C2 基础设施与红队工程

- [[cobalt-strike-external-c2-smb-beacon]] - Cobalt Strike External C2 与 SMB Beacon
- [[c2-redirectors-malleable-c2-profiles]] - C2 重定向器与 Malleable C2 Profile
- [[covenant-c2-framework-analysis]] - Covenant C2 框架分析
- [[internal-network-penetration-notes-day69-70]] - 内网渗透 Day69-70（C2 隧道、代理）
- [[listed-company-penetration-test-case-study]] - 上市公司渗透测试实战（C2 对接）

### 威胁情报与溯源

- [[0x6270-hvv-vulnerability-threat-intelligence]] - 0x6270 HVV 威胁情报汇总
- [[threat-attribution-tracing-techniques]] - 威胁溯源追踪技术
- [[cve-2021-21974-vmware-esxi-slp-heap-overflow]] - ESXiArgs 勒索攻击威胁情报
- [[firmwaretotal-iot-firmware-analysis-platform]] - FirmwareTotal 固件分析平台（360 安全大脑）
- [[dr-iot-iot-security-assessment-methodology]] - Dr.IoT 安全测评方法论（360）

### 勒索软件与 APT 攻击链

- [[shiro-internal-penetration-case-study]] - Shiro RCE 到 Cobalt Strike 内网渗透全链路
- [[log4j2-rce-reproduction]] - Log4Shell 供应链攻击与威胁情报
- [[supply-chain-attack-fundamentals]] - 供应链攻击基础（含勒索软件投递）

## 参考资料与原始链接

- 原文微信公众号文章：`360 Quake` / `网络空间测绘C2 BazarLoader 的发现与研究`
- The DFIR Report: [BazarLoader and the Conti Leaks](https://thedfirreport.com/2021/10/04/bazarloader-and-the-conti-leaks/)
- TRIA.GE 沙箱分析报告: [210716-v4jh8hf6ea](https://tria.ge/210716-v4jh8hf6ea/behavioral2)
- Cyware 分析: [BazarLoader - A Malware with Nastiest Tricks](https://cyware.com/research-and-analysis/bazarloader-a-malware-with-nastiest-tricks-0ef1)
- Unit 42: [BazarLoader Network Reconnaissance](https://unit42.paloaltonetworks.com/bazarloader-network-reconnaissance/)
- 360 CERT 预警: [详情](https://cert.360.cn/warning/detail?id=8d113d8786af993a847bfc2e98c92ac6)

### 核心 IOC 速查

| 类型 | 值 | 备注 |
|------|-----|------|
| IP:C2 | `3.101.57.185:443` | 样本观测主控 |
| IP:C2 | `104.248.174.225:443` | BazarBackdoor 下载源 |
| IP:C2 | `35.165.197.209:443` | 样本观测备用 |
| URL | `hxxps://pawevi[.]com/lch5.dll` | 初始载荷下载 |
| Hash | `header_order_hash: 1b876ee75382d9b7962d454d3dfc5dd6` | Quake 检索指纹 |
| Hash | `html_hash: d41d8cd98f00b204e9800998ecf8427e` | 空响应体 MD5 |

---

**标签**：`360 Quake` `网络空间测绘` `威胁情报` `BazarLoader` `Conti` `C2基础设施` `批量发现` `指纹关联` `勒索软件` `实战案例`

## 来源

- [360Quake空间测绘-202011-202304_37](../sources/360Quake空间测绘-202011-202304_37.md)
