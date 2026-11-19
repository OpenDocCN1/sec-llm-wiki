---
title: 360 Quake 微信归档 202011-202304
description: 360 Quake 网络空间测绘微信公众号 2020年11月至2023年4月期间发布文章的汇总索引页面，涵盖网络空间测绘、主动测绘技术、Cobalt
  Strike 基础设施溯源、攻击面管理、威胁情报生产等核心技术内容，建立可交叉引用的结构化知识入口。
category: ai-security
tags:
- 360 Quake
- 网络空间测绘
- 微信归档
- 文章索引
- Cobalt Strike
- 威胁情报
- 攻击面管理
- 主动测绘
- C2 溯源
- 2020年
- 2021年
- 2022年
- 2023年
date: 2020-11-01
updated: '2026-11-19'
---

## 归档说明

本页面为 360 Quake 网络空间测绘微信公众号（原 360 空间测绘）2020 年 11 月至 2023 年 4 月期间发布技术文章的结构化归档索引。每篇文章均提炼核心技术点、检索语法、实战案例及交叉引用，便于安全研究人员追溯技术脉络、复用检测逻辑与溯源方法论。

> **公众号信息**：360 Quake 网络空间测绘 | 360 空间测绘  
> **时间跨度**：2020-11 ~ 2023-04  
> **核心专题**：网络空间测绘引擎迭代、Cobalt Strike/红队基础设施溯源、攻击面管理 (ASM)、HVV 实战能力、云 WAF 绕过与源站发现、供应链攻击资产测绘、蜜罐指纹识别、CDN 资产穿透、JARM TLS 指纹应用

---

## 文章目录（按时间倒序）

| 日期 | 标题 | 核心标签 | 详细页面 / 锚点 |
|------|------|----------|-----------------|
| 2023-04-?? | 浅析 CobaltStrike Beacon Staging Server 扫描与配置解析 | Cobalt Strike, Staging Server, Checksum8, Beacon 配置, C2 溯源, 威胁情报 | [[#article-202304-cobaltstrike-staging]] |
| 2022-??-?? | 360 Quake V5.0 Beta 版本功能全解析 | 产品迭代, UI 重设计, 检索引导, 双视图模式, IP 高精定位, OCR 识别 | [[360-quake-v5-beta-release-features]] |
| 2022-??-?? | 基于 360 Quake 的 CDN 资产发现与攻击面管理实战 | CDN 资产发现, 指纹识别, 域名解析回溯, Favicon 相似度, 一键排除 CDN | [[quake-cdn-asset-discovery-capabilities]] |
| 2022-??-?? | 利用 360 Quake 绕过云 WAF 发现源站 IP 实战 | 云 WAF 绕过, 源站 IP, 证书关联, 历史解析记录, 实战案例 | [[quake-cloud-waf-bypass-techniques]] |
| 2022-??-?? | SolarWinds 供应链攻击资产测绘与 WebShell 排查 | 供应链攻击, 资产测绘, WebShell 排查, 关联分析, 历史快照 | [[solarwinds-supply-chain-quake-asset-mapping]] |
| 2021-??-?? | 360 Quake 聚合分析功能升级与泛微 OA 实战案例 | 聚合分析, 泛微 OA, 漏洞关联, 可视化, 实战案例 | [[quake-aggregation-analysis-enhancement]] |
| 2021-??-?? | 360 Quake 资产测绘定位 Jeecg-Boot 边缘资产渗透实战 | 资产测绘, Jeecg-Boot, 边缘资产, 渗透测试, 攻击面管理 | [[quake-asset-discovery-jeecgboot-pentest-case-study]] |
| 2021-??-?? | 蜜罐指纹识别与 360 Quake 全网测绘：19 种蜜罐、36 万+ 服务画像 | 蜜罐指纹, SSH/MySQL/Telnet/Web 蜜罐, Cowrie/Kippo/HFish, 全网分布 | [[honeypot-fingerprinting-quake-scanning]] |
| 2021-??-?? | 360 Quake 搜索语法实战技巧：Response 检索、中文分词、批量查询 | 搜索语法, Response 检索, 中文分词, IP/域名批量, 端口响应分析 | [[360-quake-search-syntax-usage-tips]] |
| 2020-11-?? | 360 Quake JARM TLS 指纹集成与 Cobalt Strike/JDK 关联测试 | JARM, TLS 指纹, Cobalt Strike, JDK 版本, 威胁情报, 主动测绘 | [[360-quake-jarm-tls-fingerprinting]] |

---

## 重点文章详细沉淀

### <a id="article-202304-cobaltstrike-staging"></a> 浅析 CobaltStrike Beacon Staging Server 扫描与配置解析

**发布时间**：2023 年 4 月  
**原文链接**：http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488079&idx=1&sn=d042a847b721b977383949b869a02649&chksm=c2f56d66f582e470ee9de3f8882a53cad52d9d156a9c3c36dfc0c4d0d8901b85bf33cec49c89&scene=126&sessionid=1681377422#rd  
**专题页面**：[[cobalt-strike-beacon-staging-server-quake-scanning]]

#### 核心技术点

1. **Beacon Staging Server 工作原理**  
   Cobalt Strike 采用分阶段投递机制：Stager（小体积初始载荷）植入目标后连回 Staging Server 下载 Stage（完整 Beacon Payload）。访问 Stage URL 需通过 `checksum8` 校验，否则返回伪装的 404 页面（无 `Server`/`Connection` 头，`Content-Length: 0`），常规扫描器难以识别。

2. **Checksum8 校验码算法还原**  
   基于公开 NSE 脚本还原算法，通过拼接校验码到 URL（如 `/<checksum>/`）即可下载真实 Stage 文件。算法逻辑涉及 Payload 架构（x86/x64）、校验码生成规则，已集成至 Quake 主动测绘引擎。

3. **Quake 主动测绘检索语法**  
   - **初筛语法**（定位疑似 Staging Server）：
     ```
     response:"HTTP/1.1 404 Not Found" AND response:"Content-Type: text/plain" AND response:"Content-Length: 0" AND NOT response:"Server: " AND NOT response:"Connection: "
     ```
   - **成果检索语法**（直接查询已识别资产）：
     ```
     app:"CobaltStrike-Beacon服务端"
     ```

4. **Beacon 配置深度解析字段**  
   Quake 基于 JPCERT/CC Volatility 插件 `cobaltstrikescan` 与 Sentinel-One `CobaltStrikeParser` 解析 Stage 文件，提取 40+ 字段，核心字段示例：

   | 字段 | 说明 | MITRE ATT&CK 映射 |
   |------|------|-------------------|
   | `payloadtype` | Beacon 架构 | — |
   | `c2_server` | C2 地址及 URL 路径 | T1071.001 |
   | `user_agent` | HTTP 请求 UA | T1071.001 |
   | `spawnto_x86/x64` | 注入目标进程 | T1055 |
   | `process_inject_*` | 进程注入参数组 | T1055 |
   | `pipename` | SMB Beacon 管道名 | T1021.002 |
   | `port` / `sleeptime` / `jitter` | 通信参数 | T1071, T1029 |

   > 完整字段列表见专题页 [[cobalt-strike-beacon-staging-server-quake-scanning#beacon-配置深度解析字段]]。

5. **C2 节点关联分析现象**  
   对 777 个 Cobalt Strike 独立 IP、781 个 Beacon C2 地址（独立 IP 580 个、独立域名 201 个）分析发现：
   - C2 多为团队服务器自身 IP，部分使用域名
   - 同 IP 不同端口配置不同 C2，可定位真实 IP、推测多 C2 配置
   - 多 Cobalt Strike IP 共用同一 C2，暗示基础设施复用或多团队共享
   - 单 IP 使用多个不同 C2，体现冗余与分发策略
   - 多数 C2 域名为新 IoC，VT 等平台未标记

6. **IoC 样本节选**  
   | CobaltStrike Beacon IP | Port | Beacon C2 Address |
   |------------------------|------|-------------------|
   | 83.242.96.163 | 80 | 83.242.96.163 |
   | 47.242.148.4 | 80 | 47.242.148.4 |
   | 47.105.180.183 | 80 | kinging.ysan.ml |
   | 185.244.149.152 | 443 | yambanetsdev.net |
   | 46.148.26.246 | 443 | 199.217.117.184 |
   | 153.92.127.204 | 443 | io.amscloud.xyz |
   | 100.26.209.220 | 443 | cdn.az.gov |

   > 完整 IoC 可在 Quake 系统（https://quake.360.cn）搜索 `app: "CobaltStrike-Beacon服务端"` 导出。C2 为攻击者手工配置，不保证 100% 判黑依据（如内网 IP、白名单域名）。

#### 知识沉淀要点

1. **主动测绘突破伪装服务**：通过算法还原主动触发真实响应，而非被动依赖 Banner/指纹，显著提升红队基础设施发现率。
2. **配置字段即战术画像**：`spawnto`、`process_inject_*`、`pipename`、`c2_server` 等字段直接映射 MITRE ATT&CK 技术，可用于威胁画像与检测规则编写。
3. **C2 拓扑关联分析**：IP-端口-域名三元组关联揭示基础设施复用、多层代理、冗余部署等运维模式，支撑攻击归因与资产收敛。
4. **IoC 时效性与判黑谨慎**：新域名未被 VT 标记，说明攻击者基础设施轮换快；需结合上下文研判。
5. **工程化产出闭环**：Quake 将扫描识别、配置解析、字段入库、检索语法、聚合分析完整产品化，形成「发现-解析-检索-分析-输出」闭环。

#### 交叉引用与延伸阅读

- **Quake 核心能力页面**：
  - [[360-quake-search-syntax-usage-tips]] — 搜索语法与实战技巧
  - [[360-quake-extended-threat-intelligence-application]] — 基于 HTTP 指纹关联批量发现 Conti/BazarLoader C2
  - [[360-quake-attacker-oriented-features]] — HVV/红蓝对抗场景下的五大实战能力增强
  - [[quake-aggregation-analysis-enhancement]] — 聚合分析功能升级与泛微 OA 实战案例
  - [[solarwinds-supply-chain-quake-asset-mapping]] — SolarWinds 供应链攻击资产测绘与 WebShell 排查

- **Cobalt Strike 核心技术页面**：
  - [[cobalt-strike-beacon-staging-server-quake-scanning]] — 本文专题页：Beacon Staging Server 扫描与配置解析详解
  - [[cobalt-strike-external-c2-smb-beacon]] — External C2 与 SMB Beacon 通信模型、横向移动、流量融合
  - [[cobalt-strike-powershell-stager-analysis]] — PowerShell Stager 载荷解密、CyberChef 管道、grab_beacon_config 工具
  - [[cobalt-strike-ssl-keystore-evasion]] — SSL 证书重签名绕过蓝队指纹识别
  - [[cobalt-strike-4.7-bof-internals]] — BOF 加载器内部实现、Relocation 处理、PPL 进程注入绕过
  - [[0x727-cobalt-strike-aggressor-script-toolkit]] — 0x727 团队 Aggressor Script 工具包
  - [[internal-network-pivoting-techniques]] — 内网横向移动、凭据导出、代理配置、SpawnReflectiveC2 域前置
  - [[shiro-internal-penetration-case-study]] — Shiro RCE 初始访问、Cobalt Strike 免杀上线、NTLM 凭证导出、FTP 横向移动、威胁溯源

- **威胁情报与攻击溯源**：
  - [[bazarloader-conti-ransomware-technical-analysis]] — BazarLoader 投递链、持久化、C2 通信特征、内网渗透战术、Quake 批量发现 C2
  - [[threat-attribution-tracing-techniques]] — 攻击溯源手法体系：IP 定位、钓鱼邮件反查、VPS 渗透溯源、恶意样本沙箱、主机入侵取证、流量回溯
  - [[jsonp-honeypot-detection]] — JSONP 劫持蜜罐识别与 Quake 批量发现方法论

---

## 专题聚类导航

### 网络空间测绘引擎迭代
- [[360-quake-v5-beta-release-features]] — V5.0 Beta 全新设计语言与功能优化
- [[360-quake-v4.3.0-release-features]] — v4.3.0 收藏订阅、批量 IP、RDP 深度识别、CLI 工具
- [[360-quake-naming-seismic-exploration-analogy]] — 命名溯源：地震勘探类比与「堵不如疏」方法论
- [[360-quake-jarm-tls-fingerprinting]] — JARM TLS 指纹集成与 Cobalt Strike/JDK 关联测试

### 攻击面管理 (ASM) 与资产测绘实战
- [[360-quake-extended-threat-intelligence-application]] — 数字/物理/社会三空间映射框架、攻击面数据订阅服务
- [[quake-cdn-asset-discovery-capabilities]] — 3000 万级 CDN 独立 IP、400+ CDN 指纹、域名解析回溯、Favicon 相似度
- [[quake-github-pages-domain-takeover-detection]] — GitHub Pages 域名接管检测与复现
- [[quake-financial-anti-phishing-case-study]] — 金融反钓鱼：工商银行仿冒站点早期捕获复盘
- [[quake-intelligent-syntax-recommendation]] — V5.2 智能语法推荐：协议深度识别驱动自动化语法生成

### 红队基础设施溯源与威胁情报
- [[cobalt-strike-beacon-staging-server-quake-scanning]] — Beacon Staging Server 扫描、Checksum8、配置解析、C2 关联分析
- [[cobalt-strike-team-server-quake-scanning]] — Team Server 客户端-服务端交互协议逆向、会话表提取、受控主机 IP 溯源
- [[honeypot-fingerprinting-quake-scanning]] — 19 种蜜罐五大指纹技术、369161 条蜜罐服务全网分布画像
- [[bazarloader-conti-ransomware-technical-analysis]] — Conti/BazarLoader C2 批量发现、HTTP 指纹关联方法论

### HVV/红蓝对抗实战能力
- [[360-quake-attacker-oriented-features]] — 五大实战能力：资产收敛、漏洞感知、蜜罐识别、C2 溯源、供应链排查
- [[isc2022-360soc-security-operations]] — ISC 2022 亿级流量元宇宙大会安全运营保障实战
- [[360-real-combat-exercise-case-study]] — 360 集团实网攻防演习全过程复盘

### 云安全与供应链攻击排查
- [[quake-cloud-waf-bypass-techniques]] — 利用 Quake 绕过云 WAF 发现源站 IP
- [[solarwinds-supply-chain-quake-asset-mapping]] — SolarWinds 供应链攻击资产测绘与 WebShell 排查
- [[quake-asset-discovery-jeecgboot-pentest-case-study]] — 资产测绘定位 Jeecg-Boot 边缘资产渗透实战

---

## 更新记录

- **2025-01-XX**：创建归档索引页面，整合 202011-202304 期间核心文章，建立专题聚类导航与交叉引用网络
- **2026-11-19**：新增 2023 年 4 月文章《浅析 CobaltStrike Beacon Staging Server 扫描与配置解析》详细条目，完善 Cobalt Strike 溯源专题交叉引用
- 后续可补充：Quake 后续版本迭代功能、新增检索语法、新实战案例、蜜罐指纹库更新等

---

*本页面基于 360 Quake 微信公众号公开文章整理，旨在构建结构化、可交叉引用的知识库条目。原文版权归 360 Quake 团队所有。如需引用请注明来源。*

## 来源

- [360安全应急响应中心-201408-202303_184](../sources/360安全应急响应中心-201408-202303_184.md)
