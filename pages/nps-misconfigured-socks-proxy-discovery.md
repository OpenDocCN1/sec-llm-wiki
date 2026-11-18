---
title: NPS 误配置 SOCKS5 代理全网发现与滥用复现
description: 记录利用 Quake 网络空间测绘发现全网误配置无认证的 NPS 服务器开放 SOCKS5 代理端口，通过 nmap 扫描与 pocsuite3
  验证确认可被滥用为多层跳板，包含美西 NPS 实例代理回国 IP 的完整复现链路及加固建议。
category: uncategorized
tags:
- NPS
- SOCKS5
- 内网穿透
- 代理滥用
- Quake
- 网络空间测绘
- pocsuite3
- nmap
- 多层代理
- 渗透测试
- 未授权访问
- 加固建议
date: 2024-01-15
updated: '2026-11-19'
---

## 概述

本页面沉淀一次真实的**全网 NPS（内网穿透代理服务器）误配置 SOCKS5 代理发现与滥用复现**过程。攻击者利用 **360 Quake** 网络空间测绘引擎，通过服务指纹与标题关键词定位开放 SOCKS 端口的 NPS 实例，结合 **nmap** 端口扫描与 **pocsuite3** 自动化验证，确认大量 NPS 服务器因未设置认证而沦为公开代理跳板。复现链路覆盖从资产发现、协议验证、多层代理溯源到地理位置关联的完整攻击面分析，并给出针对性加固建议。

> **核心发现**：全网约 36 万+ SOCKS 协议资产，其中 NPS 实例超 7 万（中国 6.2 万+、美国 8879、日本 2224）。实测美西 NPS 实例开放 19009 端口无认证 SOCKS5，代理出口 IP 落地中国广东，形成「攻击者 → 美西 VPS → NPS SOCKS5 → 广东出口」多层跳板链路。

## 背景与动机

### 渗透测试中的 IP 封禁痛点

在授权渗透测试或红队演练中，WAF 往往对恶意请求实施 **秒级封禁 IP**。常见应对手段包括：
- 自建 VPS 代理池（成本高、IP 易被标记）
- 手机飞行模式切换 IP（效率低、不稳定）
- **利用互联网上开放的公共/误配置代理**（零成本、IP 信誉好、溯源指向代理主而非攻击者）

> **优势**：即使被蓝队溯源，发现的也是代理服务器 IP；若再套一层代理（如 Tor），隐蔽性进一步增强。  
> ⚠️ **法律边界**：仅限**授权测试**范围内使用，未授权接入他人代理可能触犯《刑法》第 285 条「非法侵入计算机信息系统罪」。详见 [[security-practitioner-legal-compliance#授权测试的法律边界]]。

## 全网 SOCKS 协议资产画像

### Quake 搜索语法

```text
service:"socks"
```

### 统计概览（排除蜜罐、CDN 与去重后）

| 维度 | 数量 |
|------|------|
| 总记录数 | 360,000+ |
| 独立 IP | 246,000+ |

### 全球 Top 5 国家分布

1. 美国
2. 中国
3. 德国
4. 乌克兰
5. 法国

### 中国境内 Top 5 地区分布

1. 香港
2. 台湾
3. 江苏
4. 广东
5. 上海

> 数据来源：Quake 网络空间测绘平台。Quake 的深度协议特征分析能力可从「已知资产+协议深度特征」反推未知漏洞/配置缺陷，详见 [[deep-protocol-analysis-automated-vulnerability-discovery]]。

## 自动化验证框架：pocsuite3 实现

### 核心验证逻辑

```python
def _verify(self):
    result = {}
    host = urlparse(self.url).hostname
    port = urlparse(self.url).port
    socks = ['socks4', 'socks5']
    true_ip = self.get_true_ip()
    
    for sock in socks:
        proxy = '{sock}://{host}:{port}'.format(sock=sock, host=host, port=port)
        proxies = {'http': proxy, 'https': proxy}
        try:
            res_proxy = req.get('http://httpbin.org/ip', proxies=proxies, timeout=5).json()
            if res_proxy['origin'] != true_ip:
                result['socks'] = proxy
                result['proxy_ip'] = res_proxy['origin']
                break
        except Exception as e:
            pass
    return self.parse_output(result)

def get_true_ip(self):
    res_json = req.get('http://httpbin.org/ip').json()
    return res_json['origin']
```

### 批量扫描命令

```bash
python3 cli.py -r pocs/find_socks_proxy.py -f socks.txt --verify --threads 20
```

- **输入**：Quake 导出的 `socks.txt`（含 `host:port` 列表）
- **线程建议**：20 并发（过高易触发目标端口保护或本地连接耗尽）
- **部署建议**：挂载至境外 VPS 过夜跑批，次日获得海量可用代理池

> pocsuite3 为知道创宇开源的远程漏洞测试框架，支持 PoC/Exp 编写、批量验证、插件扩展，适合规模化代理可用性探测。

## 多层代理现象与 Tor 节点关联

### 现象观测

验证 `socks5://103.118.253.29:9100` 时，代理出口 IP 为 `109.70.100.27`，与代理服务器 IP 不一致。

### Quake 反查出口 IP

对 `109.70.100.27` 搜索，标记为 **Tor 出口节点**。

### 推断链路

```
攻击者 → 103.118.253.29:9100 (SOCKS5) → VPS 中转 → Tor 网络 → 109.70.100.27 (Tor 出口) → 目标
```

> 说明：攻击者常将自建 VPS 作为第一层跳板，转发至 Tor 网络实现多层匿名。此类「代理套代理」拓扑在红队实战中常见，溯源难度呈指数级上升。

## NPS 误配置专项挖掘

### NPS 简介

**NPS（A lightweight, high-performance, powerful intranet penetration proxy server）**，支持 TCP/UDP/SOCKS5/HTTP 全流量转发，自带 Web 管理端，常用于：
- 内网网站访问
- 本地支付接口调试
- SSH/远程桌面穿透
- 内网 DNS 解析
- **内网 SOCKS5 代理**（本文关注点）

> 官方仓库：https://github.com/ehang-io/nps

### Quake 定语法

```text
title:"nps"
```

### 全网 NPS 实例统计（近一年）

| 国家/地区 | 实例数 |
|-----------|--------|
| 中国 | 62,731 |
| 美国 | 8,879 |
| 日本 | 2,224 |
| 其他 | 若干 |

> 中国实例占比超 80%，与国内运维/开发广泛使用 NPS 做内网调试高度相关。

## 实战复现：美西 NPS 实例代理回国

### 步骤 1：定位目标

Quake 搜索 `title:"nps"` 筛选美国加州地区实例，锁定一台 **美西 VPS** 上运行的 NPS 管理端。

### 步骤 2：nmap 全端口扫描

```bash
nmap -p- -sS -T4 <target_ip>
```

**开放端口发现**：
- 10000、10002、10004、10009（疑似 NPS 管理/通信端口）
- **19009**（疑似临时开放的 SOCKS5 代理端口）

> NPS 典型用法：管理端固定端口，代理端口按需动态开放，常为高位端口（10000+）。

### 步骤 3：SOCKS5 可用性验证

使用 pocsuite3 验证脚本测试 19009 端口：

```
目标: socks5://<美西IP>:19009
代理出口 IP: 113.117.5.30
```

### 步骤 4：出口 IP 地理位置溯源

Quake 搜索 `113.117.5.30`，定位至 **中国广东省**。

### 完整跳板链路复现

```
攻击者 (任意地点)
    │
    ▼
美西 VPS (NPS Server) :19009 (SOCKS5 无认证)
    │
    ▼
中国广东 113.117.5.30 (NPS Client / 受控主机 / 出口节点)
    │
    ▼
目标系统 (看到的源 IP: 113.117.5.30)
```

### 关键证据链

| 环节 | 证据 |
|------|------|
| NPS 管理端暴露 | Quake `title:"nps"` 命中 |
| 代理端口开放 | nmap 发现 19009/open |
| 无认证可连 | pocsuite3 验证返回 `proxy_ip != true_ip` |
| 出口落地国内 | Quake 反查 `113.117.5.30` 定位广东 |
| 业务关联推测 | 疑似攻击者利用 NPS 将境内受控主机流量穿透至美西 VPS，再开放 SOCKS5 供远程使用 |

> 此类「内网穿透反向代理 + SOCKS5 开放」模式，本质是 **攻击者将受控内网主机作为出口节点暴露在公网**，极大拓宽了攻击面。

## 风险影响分析

| 风险维度 | 说明 |
|----------|------|
| **溯源误导** | 蓝队溯源锁定的为出口 IP（如广东 113.x），而非攻击者真实 IP |
| **跳板复用** | 同一 NPS 实例常控制多台内网主机，每台可开独立 SOCKS5 端口，形成代理池 |
| **地域伪装** | 境外攻击者可通过国内出口 IP 绕过地域封锁、信誉评分 |
| **合规风险** | 运维人员未加认证的 NPS 可能被判定为「未履行网络安全保护义务」（《网络安全法》第二十一条） |
| **横向移动** | 若 NPS 管理端同服部署其他服务，攻击者可从代理入口尝试内网横向，详见 [[iot-device-compromise-internal-penetration#横向移动与跳板利用]] |

## 加固与缓解建议

### 强制启用 SOCKS5 认证（最高优先级）

NPS 配置文件 `conf/nps.conf` 或 Web 管理端→客户端配置→代理设置：

```ini
# 启用 SOCKS5 用户名密码认证
socks5_username=strong_random_user
socks5_password=strong_random_pass_32chars
```

> 验证方式：`curl -x socks5://user:pass@ip:port http://httpbin.org/ip`

### 管理端口不直接暴露公网

- 仅允许运维 IP 白名单访问管理端（默认 8080/8024/443 等）
- 或通过 SSH 隧道/VPN 访问管理端

### 代理端口动态分配 + 防火墙收口

- 代理端口按需开启、用后即关
- 服务器防火墙/安全组仅放行管理白名单 IP 访问代理端口范围

### 启用 TLS 加密传输

NPS 支持 `bridge_type=websocket` + `certificate` 配置，防止流量被中间设备识别/劫持。

### 审计与告警

- 定期导出 NPS 连接日志，关注异常来源 IP、异常流量大小
- 对接 SIEM/日志平台（如 ELK），设置「新增代理端口」「非白名单 IP 连代理」告警
- 参考 [[ops-security-case-studies-301#自建流量抓包-suricata-elk-安全架构]]

### 资产自查脚本化

将上述 pocsuite3 验证脚本纳入**授权范围内**的定期资产自查流程，发现无认证代理立即整改。

## 交叉引用与延伸阅读

| 页面 | 关联点 |
|------|--------|
| [[deep-protocol-analysis-automated-vulnerability-discovery]] | Quake 深度协议特征分析方法论，支撑本文资产发现环节 |
| [[http3-quic-protocol-security-analysis]] | Quake 在 HTTP/3、QUIC 等新协议资产测绘上的应用 |
| [[iot-device-compromise-internal-penetration]] | 内网渗透中 IoT/OT 设备作为跳板、NPS 类工具横向移动的实战案例 |
| [[ops-security-case-studies-301]] | 运维安全案例库：VPN 漫游、.git 泄露、Zabbix 默认口令等，含流量分析架构 |
| [[security-practitioner-legal-compliance]] | 授权测试法律边界、SRC/第三方平台授权效力、书面授权协议要件 |
| [[cnvd-vulnerability-submission-certificate-case-study]] | FOFA/Quake 资产枚举、逻辑漏洞挖掘、CNVD 提交全流程实战 |
| [[auth-bypass-via-response-manipulation]] | 爱企查+FOFA 定位闭源系统、默认口令+响应篡改绕过认证的实战链路 |

## 结语

**「未授权的 SOCKS5 代理 = 公开的跳板」**。NPS 作为优秀的内网穿透工具，若配置不当（无认证、管理端直暴、代理端口常开），极易被 Quake 等测绘引擎批量发现并武器化。本文复现的「美西 NPS → 广东出口」链路，展示了攻击者如何以极低成本构建跨境、多层、高匿名的代理基础设施。

**防御核心**：**最小权限（强认证）+ 最小暴露（收口端口）+ 持续监测（资产自查）**。将上述加固措施纳入运维规范与红蓝对抗复盘清单，可显著降低被「踩代理」风险。

---

> **免责声明**：本页面仅供安全研究、授权渗透测试、资产自查与防御加固参考。未经授权扫描、连接、使用他人代理服务均属违法行为，请严格遵守《网络安全法》《刑法》及相关法规，在书面授权范围内开展工作。

## 来源

- [360Quake空间测绘-202011-202304_44](../sources/360Quake空间测绘-202011-202304_44.md)
