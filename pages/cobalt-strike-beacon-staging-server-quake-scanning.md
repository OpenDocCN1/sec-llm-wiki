---
title: 360 Quake 主动测绘发现并解析 Cobalt Strike Beacon Staging Server
description: 深度解析 360 Quake 网络空间测绘平台如何通过主动测绘技术发现并解析 Cobalt Strike Beacon Staging Server，涵盖
  Staging Server 原理、Checksum8 校验码算法、Beacon 配置提取字段详解、C2 节点关联分析方法及实战 IoC 数据统计。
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
date: 2023-05-15
updated: '2026-11-19'
---

## 概述

本文记录 360 Quake 网络空间测绘平台对 **Cobalt Strike Beacon Staging Server** 的主动发现、指纹识别、配置解析与 C2 基础设施关联分析的完整技术链路。Quake 团队将开源 NSE 脚本的校验码生成算法集成至扫描引擎，突破默认伪装 404 页面的隐匿机制，成功提取 Beacon Stage 并深度解析配置字段，最终建立 `app:"CobaltStrike-Beacon服务端"` 与 `app:"Cobalt Strike团队服务器"` 双指纹识别体系，产出 777 个独立 Cobalt Strike IP 与 781 个 Beacon C2 地址的威胁情报数据。

> 交叉引用：[[360-quake-extended-threat-intelligence-application]]、[[360-quake-search-syntax-usage-tips]]、[[360-quake-v4.3.0-release-features]]、[[360-quake-attacker-oriented-features]]、[[quake-aggregation-analysis-enhancement]]、[[quake-asset-discovery-jeecgboot-pentest-case-study]]、[[solarwinds-supply-chain-quake-asset-mapping]]、[[bazarloader-conti-ransomware-technical-analysis]]

---

## 一、Beacon 与 Staging Server 原理

### Beacon 定位

**Beacon** 是 Cobalt Strike 运行在目标主机上的 Payload，通过隐蔽信道与 Team Server 通信，实现长期控制。其投递方式包括：
- 嵌入可执行文件
- 添加至 Word 文档（宏/漏洞利用）
- 利用主机漏洞直接传递

> 相关背景：[[cobalt-strike-external-c2-smb-beacon]]、[[cobalt-strike-powershell-stager-analysis]]、[[cobalt-strike-4.7-bof-internals]]、[[cobalt-strike-ssl-keystore-evasion]]、[[c2-redirectors-malleable-c2-profiles]]、[[shiro-internal-penetration-case-study]]、[[jumbo-internal-penetration-cheatsheet]]、[[internal-network-pivoting-techniques]]、[[0x727-cobalt-strike-aggressor-script-toolkit]]、[[memory-scanning-tools-evasion-techniques]]、[[ppl-injection-createprocess-bof-fix]]、[[windows-token-nerfing-pplguard-trusted-labels]]、[[covenant-c2-framework-analysis]]、[[0x6270-penetration-test-case-study-2023]]、[[listed-company-penetration-test-case-study]]

### Staging Server 分阶段加载机制

为适应 Payload 体积过大或不同攻击场景，Cobalt Strike 采用 **分阶段投递**：

| 阶段 | 组件 | 说明 |
|------|------|------|
| Stage 1 | **Stager** | 体积小巧的初始 Payload，负责连接 Staging Server 下载后续阶段 |
| Stage 2 | **Stage** | 体积较大、功能完整的 Beacon 核心模块 |

**关键约束**：访问 Stage 的 URL 必须通过 **Checksum8 校验码** 验证，否则返回伪装的 404 页面（`Content-Length: 0`、`Content-Type: text/plain`、无 `Server` 与 `Connection` 头），导致常规扫描器无法识别。

---

## 二、Checksum8 校验码算法与 Stage 获取

### 算法来源

校验码生成算法源自公开 NSE 脚本（`grab_beacon_config.nse`），Quake 团队将其移植至扫描引擎。

### 校验码生成逻辑（伪代码）

```python
def generate_checksum8(input_bytes: bytes) -> str:
    """
    生成 8 字节校验码，支持 32 位与 64 位 Payload 区分。
    实际实现参考 rapid7/metasploit-framework uri_checksum.rb
    及 whickey-r7/grab_beacon_config.nse
    """
    # 具体实现细节见参考链接，此处略去完整代码
    pass
```

> 参考实现：[[cobalt-strike-powershell-stager-analysis]]（含 CyberChef 解码管道）、[[shellcode-analysis-techniques]]（Shellcode 静态提取）、[[dotnettojscript-technique-loader-extraction]]（Equation Native 对象提取）

### Stage 下载流程

1. 对目标 IP 发送基线请求，确认返回伪装 404 特征
2. 计算 Checksum8，拼接至 URL 路径（如 `/<checksum8>`）
3. 重新请求，若返回二进制 Stage 文件（非 404），确认为 Beacon Staging Server
4. 将 Stage 文件交由解析模块提取配置

---

## 三、Beacon 配置深度解析字段详解

Quake 集成 **JPCERT/CC Volatility 插件 `cobaltstrikescan`**（2018 年发布）的解析逻辑，对下载到的 Stage 进行静态配置提取。核心字段如下：

### 通用配置结构（x86 / x64 双架构）

```json
{
  "x86": { ... },
  "x64": { ... }
}
```

### 关键字段对照表

| 字段 | 说明 | 典型值示例 |
|------|------|------------|
| `payloadtype` | Beacon 类型标识 | `Beacon 类型` |
| `port` | 监听端口 | `80`、`443`、`8080`、`8443`、`5985`、`3306`、`7777`、`8888` |
| `sleeptime` | 默认心跳间隔（毫秒） | `60000`（1 分钟） |
| `c2_server` | **C2 服务器地址及 URL 路径**（核心关联字段） | `153.92.127.212`、`kinging.ysan.ml`、`yambanetsdev.net` |
| `user_agent` | HTTP 请求 User-Agent | `Mozilla/5.0...` 或空 |
| `post_uri` | POST 请求 URI | `/submit.php` |
| `jitter` | 睡眠抖动率（百分比） | `0` |
| `pipename` | SMB Beacon 管道名称 | `msagent_<random>` 或 `NULL` |
| `maxdns` | DNS 隧道主机名最大长度 | `255` |
| `dns_idle` | 无任务时返回的空闲 IP | `0.0.0.0`（避免 Bogon 地址） |
| `dns_sleep` | 单次 DNS 请求前强制睡眠（毫秒） | `0` |
| `method1` / `method2` | HTTP 方法 | `GET` / `POST` |
| `usescookies` | 是否使用 Cookie | `1` |
| `spawnto_x86` / `spawnto_x64` | 注入目标进程路径 | `%windir%\\syswow64\\rundll32.exe` / `%windir%\\sysnative\\rundll32.exe` |
| `proxy_type` | 代理类型 | `IE settings` |
| `process_inject_*` | 进程注入参数组（权限、分配方法、存根、转换等） | `PAGE_EXECUTE_READWRITE`、`NULL`、`0`、`F\xa0úã\x03äÒmaÿÆ£G\xadïV` |
| `publickey` | 公钥（用于加密通信） | 空或 Base64 编码公钥 |

> 进程注入技术细节：[[process-injection-tampering-techniques]]、[[aceldr-technical-analysis]]、[[phantom-dll-hollowing-technique]]、[[argument-spoofing-edr-evasion]]、[[dotnet-clr-usage-log-tampering-edr-evasion]]、[[inceptor-av-edr-evasion-framework]]

### 解析结果在 Quake 中的呈现

- 搜索语法：`app:"CobaltStrike-Beacon服务端"`
- 点击端口详情 → `beacon协议` Tab 查看完整 JSON 配置
- 同时保留 `app:"Cobalt Strike团队服务器"` 指纹，形成双层识别体系

---

## 四、C2 节点提取与关联分析

从 777 个独立 Cobalt Strike IP 解析出的 781 个 Beacon C2 地址（独立 IP 580 个、独立域名 201 个）中，观测到以下关联模式：

### 模式一：C2 直指自身 IP（最常见）

绝大多数 Beacon 的 `c2_server` 即为 Team Server 公网 IP。

### 模式二：同一 IP 多端口，C2 配置不同

> 例：`103.138.12[.]53` 存在多端口监听，各端口 `c2_server` 指向不同地址。  
> **研判**：可能为单 Team Server 配置多 Listener，或同一物理服务器部署多实例。

### 模式三：多 Cobalt Strike IP 共用同一 C2 域名/IP

> 例：多个 Beacon IP 的 `c2_server` 均指向 `skyler.shacknet.biz` 或 `199.217.117.184`。  
> **研判**：
> - Team Server 具备多出口 IP（多网卡/多 EIP）
> - 或存在多 Team Server 共享重定向器/域名前置基础设施

> 相关技术：[[c2-redirectors-malleable-c2-profiles]]、[[http-proxy-tunneling-goproxy-netsh]]、[[pystinger-socks4-proxy-webshell-pivoting]]、[[smb-named-pipe-c2-communication]]、[[named-pipe-smb-detection-sysmon]]

### 模式四：单 Cobalt Strike IP 关联多个不同 C2

> 例：搜索 `app:"CobaltStrike-Beacon服务端" AND response:"153.92.127.212"` 可发现同一 Beacon IP 下发多个 C2 地址。  
> **研判**：攻击者配置了 **多级 C2 备选/故障转移**，或使用负载均衡分发流量。

### 模式五：C2 域名为新 IoC，VT 等平台未标记

> 201 个独立域名中，绝大多数在 VirusTotal 等威胁情报平台**未被判黑**，属于高价值首发 IoC。

---

## 五、Quake 检索语法与实战复现

### 基线特征语法（发现候选目标）

```text
response:"HTTP/1.1 404 Not Found" AND 
response:"Content-Type: text/plain" AND 
response:"Content-Length: 0" AND 
NOT response:"Server: " AND 
NOT response:"Connection: "
```

### 成果语法（直接获取已解析资产）

```text
app:"CobaltStrike-Beacon服务端"
```

### 进阶关联查询示例

| 场景 | 语法 |
|------|------|
| 关联特定 C2 IP | `app:"CobaltStrike-Beacon服务端" AND response:"153.92.127.212"` |
| 筛选特定端口 | `app:"CobaltStrike-Beacon服务端" AND port:"443"` |
| 结合域名 IoC | `app:"CobaltStrike-Beacon服务端" AND response:"kinging.ysan.ml"` |
| 团队服务器指纹 | `app:"Cobalt Strike团队服务器"` |

> 检索技巧参考：[[360-quake-search-syntax-usage-tips]]、[[360-quake-v4.3.0-release-features]]、[[quake-aggregation-analysis-enhancement]]、[[arl-continuous-asset-monitoring-fingerprint-detection]]、[[src-asset-collection-vulnerability-hunting-workflow]]、[[pan-os-globalprotect-version-detection-etag]]、[[zimbra-attack-surface-analysis]]、[[zimbra-soap-api-post-exploitation]]、[[kubernetes-penetration-testing]]

---

## 六、实战 IoC 统计摘录（截至文章发布）

| 指标 | 数量 |
|------|------|
| 独立 Cobalt Strike Beacon IP | 777 |
| Beacon C2 地址总数 | 781 |
| 其中独立 IP | 580 |
| 其中独立域名 | 201 |

### 部分 IoC 样本（脱敏展示）

| Beacon IP | Port | C2 Address |
|-----------|------|------------|
| 83.242.96.163 | 80 | 83.242.96.163 |
| 47.242.148.4 | 80 | 47.242.148.4 |
| 218.253.251.118 | 8443 | 218.253.251.118 |
| 5.34.181.12 | 5985 | 5.34.181.12 |
| 47.105.180.183 | 80 | kinging.ysan.ml |
| 185.244.149.152 | 443 | yambanetsdev.net |
| 46.148.26.246 | 443 | 199.217.117.184 |
| 153.92.127.204 | 443 | io.amscloud.xyz |
| 142.54.188.26 | 443 | agturnfa.com |
| 45.153.243.215 | 443 | amajai-technologies.support |
| 185.225.19.125 | 443 | nguyenlieu.gratekey.com |
| 100.26.209.220 | 443 | cdn.az.gov |

> ⚠️ **注意**：C2 节点为攻击者手工配置，可能包含内网 IP、白名单域名或诱饵地址，**不可直接作为 100% 判黑依据**，需结合流量行为、样本关联、历史威胁情报综合研判。

### 获取全量 IoC

- Quake 系统：<https://quake.360.cn> 搜索 `app:"CobaltStrike-Beacon服务端"` 导出
- 监管/企事业单位可联系 360 政企安全销售获取结构化威胁情报包

---

## 七、参考资料与工具链

| 类别 | 链接 | 说明 |
|------|------|------|
| 官方文档 | <https://blog.cobaltstrike.com/2016/06/22/talk-to-your-children-about-payload-staging/> | Payload Staging 机制官方博客 |
| 漏洞回顾 | <https://research.nccgroup.com/2020/06/15/striking-back-at-retired-cobalt-strike-a-look-at-a-legacy-vulnerability> | 早期版本漏洞分析 |
| 校验码实现 | <https://github.com/rapid7/metasploit-framework/blob/master/lib/rex/payloads/meterpreter/uri_checksum.rb> | Metasploit Checksum8 参考实现 |
| Volatility 插件 | <https://blogs.jpcert.or.jp/en/2018/08/volatility-plugin-for-detecting-cobalt-strike-beacon.html> | JPCERT/CC cobaltstrikescan |
| Malleable C2 | <https://www.cobaltstrike.com/help-malleable-c2> | 官方流量混淆配置指南 |
| 团队服务器普查 | <https://blog.cobaltstrike.com/2019/02/19/cobalt-strike-team-server-population-study/> | Cobalt Strike 团队服务器互联网普查 |
| 配置解析器 | <https://github.com/Sentinel-One/CobaltStrikeParser/blob/master/parse_beacon_config.py> | Sentinel-One Python 解析器 |
| NSE 脚本 | <https://github.com/whickey-r7/grab_beacon_config/blob/main/grab_beacon_config.nse> | 原始校验码生成与抓取脚本 |
| Stageless 对比 | <https://blog.cobaltstrike.com/2016/06/15/what-is-a-stageless-payload-artifact/> | 无阶段加载制品说明 |
| 补充分析 | <http://blog.leanote.com/post/snowming/62ec1132a2c9> | 中文社区补充分析 |

---

## 八、小结与展望

> **「网络空间测绘，始于资产，但不止于资产。」** —— 360 Quake 团队

本次工作展示了 **主动测绘 + 协议深度解析 + 配置关联分析** 的完整威胁情报生产闭环：
1. **突破隐匿**：识别伪装 404 的 Staging Server
2. **还原配置**：提取 Beacon 全字段配置（含 C2、注入参数、管道名、证书等）
3. **关联溯源**：通过 `c2_server` 字段聚类发现基础设施复用、多级 C2、域名前置等攻击者运营模式
4. **情报产出**：输出高价值首发 IoC，支撑 HVV/红蓝对抗/态势感知等实战场景

未来 Quake 将持续扩展 **C2 框架指纹库**（Cobalt Strike、Covenant、Sliver、Metasploit、Brute Ratel 等），深化 **流量行为与配置静态特征的双向验证**，并探索 **AI 辅助的异常 C2 基础设施自动发现**，为防御者提供更前置的视野。

> 相关前沿：[[deep-protocol-feature-analysis]]、[[360-quake-extended-threat-intelligence-application]]、[[0x6270-hvv-vulnerability-threat-intelligence]]、[[0x6270-knowledge-planet-team]]、[[redteam-hw-opsec-guidelines]]、[[cobalt-strike-external-c2-smb-beacon]]、[[covenant-c2-framework-analysis]]

## 来源

- [360安全应急响应中心-201408-202303_184](../sources/360安全应急响应中心-201408-202303_184.md)
