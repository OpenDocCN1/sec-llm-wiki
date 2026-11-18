---
title: 360 Quake 面向攻击者/渗透测试人员的核心功能特性
description: 深度解析 360 Quake 网络空间测绘平台面向攻击者与渗透测试人员的核心功能：一键资产狩猎（Body/DOM/Favicon 相似性匹配）、HTTP
  状态码一键过滤（400/401/403/404 等）、蜜罐识别、TLS 证书提取、APT 主动探测、产品组件指纹识别及一键排除 CDN，配合可视化指纹识别提升狩猎效率。
category: ai-security
tags:
- 360 Quake
- 网络空间测绘
- 攻击面管理
- 渗透测试
- 资产发现
- 蜜罐识别
- TLS 证书
- APT 探测
- 指纹识别
- CDN 排除
- HTTP 状态码过滤
date: 2023-08-15
updated: '2026-11-19'
---

## 概述

360 Quake（克韦）是 360 推出的网络空间测绘平台，定位面向 **Attacker（攻击者/渗透测试人员）** 的实战化工具。其核心设计理念是“因为看见，所以安全”，强调通过主动测绘技术获取全网资产视野，辅助红队、渗透测试、攻击面管理等实战场景。本页面系统梳理 Quake 面向攻击视角的核心功能特性，并关联既有知识库中相关的 Quake 实战应用页面。

## 核心功能特性

### 一键资产狩猎

Quake 提供“一键 Hunting”功能，针对 HTTP 协议资产支持三种相似性匹配维度，帮助攻击者快速发现同类目标、变种资产或蜜罐诱饵。

| 匹配维度 | 说明 | 典型场景 |
|----------|------|----------|
| **Body 相同网页** | 基于响应正文内容的精确/模糊哈希比对 | 发现克隆站点、镜像站、未授权部署的相同应用 |
| **DOM 树相同网页** | 基于页面 DOM 结构树的相似度比对 | 绕过前端混淆/加密，识别同源前端框架、同类 CMS 模板 |
| **相同 Favicon** | 基于 `favicon.ico` 的哈希（如 MurmurHash3、MD5）比对 | 快速定位同厂商/同产品/同组织的分布式资产 |

> **数据规模**：Quake 已累计收集 **80,000,000+ 个 Favicon 特征**，构成大规模指纹库，支撑毫秒级相似资产检索。

**关联页面**：
- [[llm-asset-discovery-via-network-mapping]] — 利用 Quake 指纹识别语法发现公网暴露的 LLM/ChatGPT 资产实战方法论
- [[quake-github-pages-domain-takeover-detection]] — 结合 Quake 空间测绘引擎检测指向 GitHub Pages 且已被删除的域名，演示域名接管漏洞复现流程

### HTTP 状态码一键过滤

针对渗透测试侦察阶段大量返回 4xx 状态码（400 Bad Request、401 Unauthorized、403 Forbidden、404 Not Found 等）的无效资产，Quake 提供 **一键过滤** 能力：

- **开关式控制**：在检索页面右侧开启“过滤 4xx 状态码”选项，即时剔除客户端错误响应资产
- **效果直观**：开启前后资产数量对比显著，快速聚焦有效攻击面（2xx、3xx、5xx 等）
- **配合可视化指纹识别**：过滤后的资产列表结合 **具象化数据图像功能**，通过指纹图标一眼识别资产类型（Web 框架、CMS、网络设备、工控设备等），省时省力

> **实战价值**：在资产收集初期快速剔除噪音，降低人工排查成本，提升有效目标命中率。该功能于 2022 年 7 月上线，同期推出高级会员体验月卡活动（2022-07-27 至 2022-08-01）。

### 蜜罐识别

针对红队/渗透测试中常遇到的蜜罐干扰，Quake 内置多维蜜罐识别能力：

1. **HTTP 头部特征** —— 分析 `Server`、`X-Powered-By`、自定义头部等异常模式
2. **页面特征** —— 识别典型蜜罐前端模板、默认标题、错误页面指纹
3. **开放多种工控协议端口** —— 批量开放 Modbus、S7、OPC UA 等工控协议端口的异常特征
4. **工控协议 IP 是否属于云服务商** —— 交叉比对 IP 归属（AWS、Azure、阿里云、腾讯云等），判断是否为云端高交互蜜罐

**实战价值**：在攻击面侦察阶段快速剔除蜜罐噪音，降低暴露风险，提升有效目标命中率。

**关联页面**：
- [[quake-extended-threat-intelligence-application]] — Quake 在攻击面管理（ASM）中三空间映射框架与蜜罐/影子 IT 资产识别的落地场景

### TLS 证书提取

支持全网范围的 TLS 证书主动采集与解析，提取字段包括但不限于：

- **Subject / Issuer / SAN（Subject Alternative Names）**
- **有效期、签名算法、公钥算法与长度**
- **证书指纹（SHA-1 / SHA-256）**
- **证书透明度日志关联**

**应用场景**：
- 通过 SAN 字段横向扩展子域名/关联域名
- 证书指纹关联同一组织/同一攻击基础设施
- 发现过期、自签名、弱算法证书引发的安全风险

### APT 主动探测

Quake 具备 **主动测绘视角的 APT 基础设施识别能力**，弥补传统“威胁情报+沙箱”视角的盲区。

| 难点 | Quake 解决思路 |
|------|----------------|
| APT 服务器高度隐蔽，常见探测报文无回包 | 采用**非标准/低频/协议模拟**探测报文，降低触发防御机制概率 |
| 视野局限于已知 IOC | **全网主动扫描**，发现未公开的 C2、跳板、投递服务器 |

**优势**：视野更全面，可发现未被威胁情报平台收录的新基础设施，配合历史测绘数据回溯演变链条。

**关联页面**：
- [[apt-c-08-mobile-attack-analysis]] — 蔓灵花（APT-C-08）移动端攻击活动分析，可结合 Quake 主动探测发现关联基础设施
- [[north-korea-apt-operations-south-korea]] — 朝鲜 APT 组织长期行动复盘，Quake 可用于溯源关联 IP/域名/证书

### 产品组件指纹识别

内置 **产品/组件/框架/中间件** 多维指纹库，支持：

- Web 服务器、应用服务器、CMS、框架、数据库、运维面板、网络设备、工控设备等
- 版本级识别（如 `nginx 1.18.0`、`Apache Tomcat 9.0.54`、`ThinkPHP 5.1.41`）
- 组件组合画像（如 `Spring Boot 2.5 + H2 Database + Actuator`）

**输出格式**：结构化 JSON，便于后续自动化漏洞匹配、攻击面建模。

**关联页面**：
- [[spring-boot-actuator配置不当rce利用]] — Spring Boot Actuator 暴露端点结合 H2 Database RCE 利用链，Quake 指纹可快速定位此类资产
- [[h2-console-jndi注入rce利用]] — H2 Database 控制台未授权访问 + JNDI 注入 RCE，Quake 可批量发现暴露的 H2 Console

### 一键排除 CDN

针对 CDN 遮蔽真实源站 IP 的问题，提供 **一键 CDN 排除/源站溯源** 能力：

- 识别主流 CDN 厂商（Cloudflare、Akamai、CloudFront、阿里云 CDN、腾讯云 CDN 等）的边缘节点 IP 段
- 结合历史解析记录、SSL 证书关联、子域名枚举、邮件服务器记录、应用层泄露（如 `X-Forwarded-For`、`Server` 头、报错页面路径）多源溯源
- 输出疑似真实源站 IP 列表及置信度评分

## 实战工作流示例

```mermaid
flowchart LR
    A[目标组织/关键词] --> B[Quake 一键 Hunting\nFavicon/DOM/Body 相似性]
    B --> C[资产集合去重]
    C --> D[HTTP 状态码过滤\n剔除 4xx 无效资产]
    D --> E[蜜罐识别剔除]
    E --> F[TLS 证书提取\n横向扩展关联域名]
    F --> G[产品组件指纹识别\n版本+组合画像]
    G --> H[APT 主动探测\n发现隐蔽基础设施]
    H --> I[CDN 排除溯源\n获取真实源站 IP]
    I --> J[高价值攻击面清单]
```

## 交叉引用索引

| 页面 | 关联点 |
|------|--------|
| [[360-quake-naming-seismic-exploration-analogy]] | Quake 命名由来与地震勘探类比，理解其主动测绘技术 DNA |
| [[quake-device-fingerprint-login-restriction]] | Quake 平台自身的设备指纹与登录限制机制 |
| [[quake-extended-threat-intelligence-application]] | Quake 在 ASM 攻击面管理中的三空间映射与数据订阅服务 |
| [[quake-financial-anti-phishing-case-study]] | 基于 Quake 历史测绘数据的金融反钓鱼/品牌保护实战复盘 |
| [[quake-github-pages-domain-takeover-detection]] | 利用 Quake 检测 GitHub Pages 子域名接管漏洞 |
| [[llm-asset-discovery-via-network-mapping]] | 利用 Quake 指纹语法发现公网暴露的 LLM/ChatGPT 应用与 API |
| [[360-iot-security-wechat-archive-201908-202107]] | 360 IoT 安全公众号文章索引，含 Quake 相关 IoT 资产测绘内容 |
| [[360quake-space-mapping-wechat-archive-202011-202304]] | 360 Quake 空间测绘微信公众号 2020年11月至2023年4月文章索引，含 4xx 状态码过滤功能发布记录 |

## 小结

从发布之初，360 Quake 就明确面向 **Attacker（攻击者/渗透测试人员/红队）**，通过 **主动测绘+多维指纹+全网视野** 解决实战侦察阶段的核心痛点：资产发现不全、蜜罐干扰大、CDN 遮蔽源站、APT 基础设施隐蔽、组件版本难识别、**无效状态码资产噪音大**。新增的 **HTTP 状态码一键过滤** 与 **可视化指纹识别** 进一步强化了“快速聚焦有效攻击面”的能力。上述功能形成闭环，支撑从“种子目标”到“高价值攻击面清单”的全流程自动化/半自动化作业。

> **加入交流**：添加管理员微信 `quake_360`，备注“进群”受邀加入 QUAKE 官方交流群。

## 来源

- [360Quake空间测绘-202011-202304_34](../sources/360Quake空间测绘-202011-202304_34.md)
- 微信公众号文章：400消失术【赠QUAKE高级会员体验月卡~】（2022-07）
- [360Quake空间测绘-202011-202304_36](../sources/360Quake空间测绘-202011-202304_36.md)
