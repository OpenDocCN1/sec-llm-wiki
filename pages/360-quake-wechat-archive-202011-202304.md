---
title: 360 Quake 微信归档 202011-202304：Cobalt Strike Beacon Staging Server 扫描与配置解析
description: 记录 360 Quake 团队微信公众号发布的技术文章《浅析 CobaltStrike Beacon Staging Server 扫描》，详细介绍通过主动测绘技术发现并解析
  Cobalt Strike Beacon Staging Server 的原理、Checksum8 校验码算法、Beacon 配置提取字段、C2 节点关联分析方法及实战
  IoC 数据统计。
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- Cobalt Strike
- Beacon
- Staging Server
- C2 基础设施
- 威胁情报
- 主动测绘
- Checksum8
- 红队工具
date: 2020-11-01
updated: '2026-11-19'
---

## 文章概况

- **来源**：360 Quake 网络空间测绘微信公众号
- **发布时间**：2020 年 11 月 - 2023 年 4 月期间（具体发布时间以文章为准）
- **原文链接**：http://mp.weixin.qq.com/s?__biz=Mzk0NzE4MDE2NA==&mid=2247483756&idx=1&sn=4e48f8f4b724b5dc723c7cec04f5a34e
- **归档页面**：[[360-quake-wechat-archive-202011-202304]]
- **专题页面**：[[cobalt-strike-beacon-staging-server-quake-scanning]]

## 核心内容

### Beacon Staging Server 工作原理

Cobalt Strike 为适应不同攻击场景、防止 Payload 过大，采用分阶段投递机制：
- **Stager**：体积小巧的初始 Payload，植入目标主机后连回 Staging Server
- **Stage**：体积较大、功能完整的 Beacon Payload，存放在 Staging Server 上
- **校验机制**：访问 Stage 的 URL 需通过 `checksum8` 算法校验，否则返回伪装的 404 页面

> 默认情况下访问 Staging Server 仅返回伪装的 404 页面（`HTTP/1.1 404 Not Found`、`Content-Type: text/plain`、`Content-Length: 0`、无 `Server` 与 `Connection` 头），常规扫描器难以识别。

### Checksum8 校验码算法

源自公开 NSE 脚本，用于生成 Stage 下载 URL 的校验参数：

```python
def checksum8(s):
    """生成 32/64 位 Payload 对应的校验码"""
    # 算法实现细节见原文图片
    pass
```

通过拼接校验码到 URL（如 `/<checksum>/`），即可下载真实的 Stage 文件而非 404 页面。

### Quake 主动测绘检索语法

**初筛语法**（定位疑似 Staging Server）：

```
response:"HTTP/1.1 404 Not Found" AND response:"Content-Type: text/plain" AND response:"Content-Length: 0" AND NOT response:"Server: " AND NOT response:"Connection: "
```

**成果检索语法**（直接查询已识别资产）：

```
app:"CobaltStrike-Beacon服务端"
```

### Beacon 配置深度解析字段

Quake 对下载的 Stage 文件进行解析（基于 JPCERT/CC Volatility 插件 `cobaltstrikescan` 与 Sentinel-One `CobaltStrikeParser`），提取字段示例：

| 字段 | 说明 | 示例值 |
|------|------|--------|
| `payloadtype` | Beacon 类型 | `x86` / `x64` |
| `port` | 监听端口 | `8080` |
| `sleeptime` | 心跳间隔(ms) | `60000` |
| `c2_server` | C2 服务器地址及 URL 路径 | `192.168.1.100:8080/submit.php` |
| `user_agent` | HTTP 请求 User-Agent | `Mozilla/5.0 ...` |
| `post_uri` | POST 请求路径 | `/submit.php` |
| `jitter` | 睡眠抖动率 | `0` |
| `pipename` | SMB Beacon 管道名 | `msagent_XX` |
| `spawnto_x86/x64` | 注入目标进程 | `%windir%\sysnative\rundll32.exe` |
| `process_inject_*` | 进程注入参数组 | `PAGE_EXECUTE_READWRITE` 等 |
| `publickey` | 公钥 | `<base64>` |

> 完整字段列表见原文 JSON 示例，涵盖 x86 与 x64 双架构配置。

### C2 节点关联分析现象

通过对 777 个 Cobalt Strike 独立 IP、781 个 Beacon C2 地址（独立 IP 580 个、独立域名 201 个）的分析，发现以下模式：

1. **C2 多为团队服务器自身 IP**，部分使用域名连接
2. **同 IP 不同端口配置不同 C2**，可用于定位真实 IP、推测多 C2 配置
3. **多 Cobalt Strike IP 共用同一 C2 地址**，暗示团队服务器多 IP 或多团队服务器共享基础设施
4. **单 Cobalt Strike IP 使用多个不同 C2**，体现冗余与分发策略
5. **多数 C2 域名为新 IoC**，VT 等平台未标记

### 部分 IoC 样本（节选）

| CobaltStrike Beacon IP | Port | Beacon C2 Address |
|------------------------|------|-------------------|
| 83.242.96.163 | 80 | 83.242.96.163 |
| 47.242.148.4 | 80 | 47.242.148.4 |
| 47.105.180.183 | 80 | kinging.ysan.ml |
| 185.244.149.152 | 443 | yambanetsdev.net |
| 46.148.26.246 | 443 | 199.217.117.184 |
| 153.92.127.204 | 443 | io.amscloud.xyz |
| 100.26.209.220 | 443 | cdn.az.gov |
| ... | ... | ... |

> 完整 IoC 可在 Quake 系统（https://quake.360.cn）搜索 `app: "CobaltStrike-Beacon服务端"` 导出。C2 为攻击者手工配置，不保证 100% 判黑依据（如内网 IP、白名单域名）。

## 交叉引用与延伸阅读

### Quake 相关页面
- [[360-quake-wechat-archive-202011-202304]] — 360 Quake 微信归档总索引
- [[360-quake-search-syntax-usage-tips]] — Quake 搜索语法与实战技巧（Favicon 哈希、Body 特征、Response Header 指纹）
- [[360-quake-extended-threat-intelligence-application]] — 基于 HTTP 指纹关联批量发现 Conti/BazarLoader C2
- [[360-quake-attacker-oriented-features]] — HVV/红蓝对抗场景下的五大实战能力增强
- [[360-quake-v4.3.0-release-features]] — v4.3.0 版本功能更新（收藏订阅、批量 IP、RDP 深度识别、CLI 工具）
- [[quake-aggregation-analysis-enhancement]] — 聚合分析功能升级与泛微 OA 实战案例
- [[quake-asset-discovery-jeecgboot-pentest-case-study]] — 资产测绘定位 Jeecg-Boot 边缘资产实战
- [[quake-cloud-waf-bypass-techniques]] — 利用 Quake 绕过云 WAF 发现源站 IP
- [[solarwinds-supply-chain-quake-asset-mapping]] — SolarWinds 供应链攻击资产测绘与 WebShell 排查

### Cobalt Strike 核心技术页面
- [[cobalt-strike-beacon-staging-server-quake-scanning]] — 本文专题页：Beacon Staging Server 扫描与配置解析详解
- [[cobalt-strike-external-c2-smb-beacon]] — External C2 与 SMB Beacon 通信模型、横向移动、流量融合
- [[cobalt-strike-powershell-stager-analysis]] — PowerShell Stager 载荷解密、CyberChef 管道、grab_beacon_config 工具
- [[cobalt-strike-ssl-keystore-evasion]] — SSL 证书重签名绕过蓝队指纹识别
- [[cobalt-strike-4.7-bof-internals]] — BOF 加载器内部实现、Relocation 处理、PPL 进程注入绕过
- [[0x727-cobalt-strike-aggressor-script-toolkit]] — 0x727 团队 Aggressor Script 工具包（Mimikatz、Bloodhound、FRP、PrintSpooler、SpawnReflectiveC2 等）
- [[internal-network-pivoting-techniques]] — 内网横向移动、凭据导出、代理配置、SpawnReflectiveC2 域前置
- [[shiro-internal-penetration-case-study]] — Shiro RCE 初始访问、Cobalt Strike 免杀上线、NTLM 凭证导出、FTP 横向移动、威胁溯源

### 威胁情报与攻击溯源
- [[bazarloader-conti-ransomware-technical-analysis]] — BazarLoader 投递链、持久化、C2 通信特征、内网渗透战术、Quake 批量发现 C2
- [[threat-attribution-tracing-techniques]] — 攻击溯源手法体系：IP 定位、钓鱼邮件反查、VPS 渗透溯源、恶意样本沙箱、主机入侵取证、流量回溯
- [[jsonp-honeypot-detection]] — JSONP 劫持蜜罐识别与 Quake 批量发现方法论

### 相关工具与参考链接（原文 0x09 节）
- Cobalt Strike 官方博客：[Payload Staging](https://blog.cobaltstrike.com/2016/06/22/talk-to-your-children-about-payload-staging/)
- NCC Group：[Striking Back at Retired Cobalt Strike](https://research.nccgroup.com/2020/06/15/striking-back-at-retired-cobalt-strike-a-look-at-a-legacy-vulnerability)
- Metasploit `uri_checksum.rb`：[GitHub](https://github.com/rapid7/metasploit-framework/blob/7a6a124272b7c52177a540317c710f9a3ac925aa/lib/rex/payloads/meterpreter/uri_checksum.rb)
- JPCERT Volatility 插件：[Volatility Plugin for Detecting Cobalt Strike Beacon](https://blogs.jpcert.or.jp/en/2018/08/volatility-plugin-for-detecting-cobalt-strike-beacon.html)
- Malleable C2 官方文档：[Cobalt Strike Help](https://www.cobaltstrike.com/help-malleable-c2)
- Cobalt Strike Team Server 人口统计：[Team Server Population Study](https://blog.cobaltstrike.com/2019/02/19/cobalt-strike-team-server-population-study/)
- Sentinel-One CobaltStrikeParser：[parse_beacon_config.py](https://github.com/Sentinel-One/CobaltStrikeParser/blob/master/parse_beacon_config.py)
- grab_beacon_config NSE 脚本：[GitHub](https://github.com/whickey-r7/grab_beacon_config/blob/main/grab_beacon_config.nse)
- Stageless Payload 介绍：[What is a Stageless Payload Artifact?](https://blog.cobaltstrike.com/2016/06/15/what-is-a-stageless-payload-artifact/)
- Leanote 笔记：[Beacon 配置解析](http://blog.leanote.com/post/snowming/62ec1132a2c9)

## 知识沉淀要点

1. **主动测绘突破伪装服务**：通过算法还原（Checksum8）主动触发真实响应，而非被动依赖 Banner/指纹，显著提升红队基础设施发现率。
2. **配置字段即战术画像**：`spawnto`、`process_inject_*`、`pipename`、`c2_server` 等字段直接映射 MITRE ATT&CK 技术（T1055、T1573、T1021 等），可用于威胁画像与检测规则编写。
3. **C2 拓扑关联分析**：IP-端口-域名三元组关联揭示基础设施复用、多层代理、冗余部署等运维模式，支撑攻击归因与资产收敛。
4. **IoC 时效性与判黑谨慎**：新域名未被 VT 标记，说明攻击者基础设施轮换快；C2 为手工配置，存在内网 IP/白名单域名干扰，需结合上下文研判。
5. **工程化产出**：Quake 将扫描识别、配置解析、字段入库、检索语法（`app:"CobaltStrike-Beacon服务端"`）、聚合分析完整产品化，形成「发现-解析-检索-分析-输出」闭环。

## 更新记录

- 2025-01-XX：创建页面，整合原文结构、配置字段表、IoC 样本、交叉引用网络
- 后续可补充：Quake 后续版本对 Beacon 解析的增强、新增字段、关联检测规则等

---
*本页面基于 360 Quake 微信公众号归档文章整理，旨在构建结构化、可交叉引用的知识库条目。原文版权归 360 Quake 团队所有。*

## 来源

- [360Quake空间测绘-202011-202304_81](../sources/360Quake空间测绘-202011-202304_81.md)
