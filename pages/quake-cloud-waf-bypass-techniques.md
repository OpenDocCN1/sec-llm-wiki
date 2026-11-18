---
title: 360 Quake 云 WAF 绕过实战技术体系
description: 系统梳理利用 360 Quake 网络空间测绘引擎通过页面特征、证书特征、子域名碰撞等手段发现源站真实 IP 绕过云 WAF 的完整实战方法论，涵盖四大核心技术路线及扩展思路。
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- 云 WAF
- WAF 绕过
- 源站 IP 发现
- 证书特征关联
- 子域名碰撞
- Host 碰撞
- 资产测绘
- 实战技术
date: '2024-01-15'
updated: '2026-11-19'
---

## 云 WAF 简介与绕过原理

云 WAF（Web 应用防火墙）是 WAF 的一种云端部署模式，通过 DNS 调度技术将网络流量牵引至云端清洗中心，过滤恶意流量后回传至后端真实应用服务器。**绕过云 WAF 的核心前提是**：管理员未配置「仅允许云 WAF 回源访问」的访问控制策略，导致源站真实 IP 仍暴露在公网中，可被直接访问。

> 交叉引用：该原理与 [[quake-cdn-asset-discovery-capabilities]] 中「一键排除 CDN 干扰、域名解析记录回溯」的资产发现逻辑同构，均利用配置疏漏暴露真实基础设施。

## 实战技术体系四大核心路线

### 页面特征检索绕过

**技术逻辑**：提取目标站点页面唯一静态资源特征（如特定 JS/CSS/图片路径、版权信息、特征字符串），在 Quake 中检索该特征，直接定位源站真实 IP。

**实战流程**：
1.  使用 [[arl-continuous-asset-monitoring-fingerprint-detection]] 中提及的 WAF 探测工具（如 `Wwaf`）确认目标存在云 WAF
2.  通过 Burp Suite 抓包分析响应头/体，提取云 WAF 厂商特征（如「宇」字样特征）
3.  选取站点特有静态资源路径（如 `/static/js/app.xxxx.js`）作为 Quake 检索关键词
4.  检索结果中非 CDN IP 即为疑似源站 IP
5.  验证：对比原域名与源站 IP 访问 `/id=1 and 1=1` 等测试载荷，观察是否触发 WAF 拦截

**工具链关联**：
- WAF 指纹识别：`Wwaf`（GitHub: ox01024/Wwaf）
- 流量分析：Burp Suite
- 资产测绘：360 Quake

### 证书特征关联绕过

**技术逻辑**：利用 SSL/TLS 证书的唯一性（指纹、序列号、Subject/ Issuer 字段），检索使用同一证书的所有资产 IP，其中直连的非 CDN IP 即为源站。

**实战流程**：
1.  在 Quake 中使用证书字段检索语法（如 `cert:"subject.cn=example.com"` 或证书 SHA1 指纹）
2.  导出所有解析到该证书的 IP 资产
3.  剔除已知 CDN IP 段，保留直连响应的 IP
4.  同 3.1 步骤验证 WAF 绕过效果

**技术延伸**：该方法与 [[quake-search-syntax-usage-tips]] 中「Favicon 相似度关联」「JSONP 蜜罐检测语法模型」同属「基础设施指纹关联」范畴，可组合使用提高发现率。

### 子域名资产碰撞 + Host 头绕过

**技术逻辑**：大型门户网站常存在「主域名上云 WAF、子域名直连源站」的配置不一致。子域名与主域名解析至同一源站 IP 时，可通过 Host 头碰撞验证源站归属。

**实战流程**：
1.  Quake 检索目标主域名的子域名资产（语法：`domain:example.com` 或 `domain.suffix:example.com`）
2.  导出子域名列表，提取解析 IP 并去重
3.  使用 Burp Suite Intruder 模块（`Pitchfork`/`Cluster bomb` 模式）对去重 IP 列表发起 Host 头碰撞：
    - 请求目标：候选 IP
    - Host 头：原主域名（`Host: www.example.com`）
    - 观察响应长度、状态码、特征内容判断是否命中源站
4.  验证：直接访问命中 IP 的敏感路径（如 `/a.mdb`），对比原域名 WAF 拦截情况

**关键技巧**：
- Host 碰撞详细操作参考 [[burpsuite-basics-tutorial]] 中 Intruder 四大模式原理对比
- 子域名枚举工具链可结合 [[src-asset-collection-vulnerability-hunting-workflow]] 中 OneForAll、ARL、Chaos、RapidDNS 等

### 扩展思路与组合打法

#### 子域名 C 段扩展碰撞
当子域名直接解析 IP 未命中源站时，将候选 IP 扩展为 `/24` C 段，批量进行 Host 碰撞。**注意**：已确认为 CDN IP 的网段应排除，避免无效探测。

#### 地理定位「北极寻找企鹅」法
已知目标源站大致地理位置（如 IDC 机房城市）时，利用 Quake 导出该地区所有 IP 资产（可排除已知云厂商、CDN IP 段），结合 Host 碰撞 + 子域名 C 段扩展组合探测。该思路本质为**「资产空间缩减 + 特征碰撞」**，适用于高隐匿目标。

## 技术对比与选型建议

| 技术路线 | 适用场景 | 优势 | 局限 | 推荐优先级 |
|----------|----------|------|------|------------|
| 页面特征检索 | 站点有独特静态资源/前端框架指纹 | 精准度高、直接定位、验证简单 | 需站点有可提取特征；CDN 回源可能修改路径 | ⭐⭐⭐⭐⭐ |
| 证书特征关联 | 站点使用自签名/独享证书、证书未在 CDN 复用 | 关联性强、可发现同证书资产群 | 共享证书/Let's Encrypt 等通用证书关联度低 | ⭐⭐⭐⭐ |
| 子域名碰撞 | 大型站点、多业务线、子域名管理松散 | 发现面广、可批量挖掘旁站漏洞 | 需子域名与主站同源站；Host 碰撞需处理 SNI/虚拟主机配置 | ⭐⭐⭐⭐⭐ |
| C 段/地理扩展 | 上述方法均失效、目标高隐匿 | 兜底方案、可发现极隐蔽资产 | 噪音大、耗时长、易触发蜜罐/告警 | ⭐⭐⭐ |

## 实战工具链整合

```mermaid
graph LR
    A[目标确认] --> B{WAF探测}
    B -->|Wwaf/指纹识别| C[云WAF厂商识别]
    C --> D1[页面特征提取]
    C --> D2[证书指纹提取]
    C --> D3[子域名枚举]
    D1 --> E1[Quake特征检索]
    D2 --> E2[Quake证书检索]
    D3 --> E3[Quake子域名检索]
    E1 --> F[候选源站IP]
    E2 --> F
    E3 --> G[子域名IP去重]
    G --> H[Burp Host碰撞]
    H --> F
    F --> I[WAF绕过验证]
    I -->|失败| J[C段扩展/地理扩展]
    J --> H
```

**核心工具矩阵**：
| 阶段 | 工具/平台 | 关键能力 |
|------|-----------|----------|
| WAF 探测 | `Wwaf`、WhatWAF、识云 | 指纹识别、厂商定位 |
| 特征提取 | Burp Suite、浏览器 DevTools | 静态资源路径、响应头、证书详情 |
| 资产检索 | **360 Quake** | 全网资产测绘、多维语法、批量导出 |
| 子域名枚举 | OneForAll、ARL、Chaos、RapidDNS、Subfinder | 多源聚合、持续监控 |
| 碰撞验证 | Burp Intruder、ffuf、httpx、自建脚本 | Host 头篡改、并发控制、特征匹配 |
| 绕过验证 | sqlmap、自定义 Payload、浏览器 | 真实攻击载荷测试、WAF 拦截对比 |

## 防御视角建议

1.  **源站访问控制**：安全组/防火墙策略限制仅允许云 WAF 回源 IP 段访问源站端口（80/443/8080 等）
2.  **证书隔离**：源站使用独立证书，避免与 CDN/云 WAF 共享证书导致指纹关联
3.  **子域名统一接入**：所有子域名强制接入云 WAF，消除「裸奔」子域名
4.  **响应特征抹除**：源站响应头移除 `Server`、`X-Powered-By` 等版本信息；错误页面定制化，避免特征泄露
5.  **蜜罐部署**：在疑似源站 IP 段部署高交互蜜罐，捕获 Host 碰撞、C 段扫描等侦察行为，关联 [[quake-search-syntax-usage-tips]] 中 JSONP 蜜罐检测思路反制侧写
6.  **持续资产监控**：接入 [[arl-continuous-asset-monitoring-fingerprint-detection]] 类持续化监控平台，实时发现新增暴露资产

## 关联知识页面

- [[360-quake-extended-threat-intelligence-application]] — Quake 威胁情报生产实战：从样本溯源到 C2 基础设施批量发现
- [[quake-cdn-asset-discovery-capabilities]] — Quake CDN 资产发现核心能力：3000 万级 IP 库、400+ 指纹、Favicon 相似度关联
- [[quake-search-syntax-usage-tips]] — Quake 搜索语法实战技巧：分词辅助、JSONP 蜜罐检测、Favicon 检索、VMware SSTI 资产统计
- [[src-asset-collection-vulnerability-hunting-workflow]] — SRC 漏洞挖掘全流程：子域名枚举、持续化监控、指纹快速匹配、Quake/ARL/Chaos 工具链组合
- [[arl-continuous-asset-monitoring-fingerprint-detection]] — ARL 灯塔系统持续化监控与自定义指纹接入，含 Quake 在线资产搜集集成
- [[burpsuite-basics-tutorial]] — Burp Suite Intruder 四大爆破模式原理与 Host 碰撞实战配置
- [[firmwaretotal-iot-firmware-analysis-platform]] — 固件供应链视角的资产测绘与漏洞影响面评估，方法论可迁移至 Web 资产发现

## 结语

利用 360 Quake 绕过云 WAF 的本质是**「资产测绘视角下的配置审计」**。四大核心路线（页面特征、证书特征、子域名碰撞、地理/C段扩展）覆盖了从精准打击到兜底枚举的完整谱系。实战中建议**组合使用、交叉验证**，并结合 Burp Suite 等工具完成从「资产发现」到「绕过验证」的闭环。防御侧应建立「源站零信任访问控制 + 持续资产监控 + 蜜罐反制」的纵深体系，将攻击面收敛至最小。

## 来源

- [360Quake空间测绘-202011-202304_41](../sources/360Quake空间测绘-202011-202304_41.md)
