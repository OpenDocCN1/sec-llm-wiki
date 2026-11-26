---
title: Telnet 凭证泄露事件：51.5 万余台 IoT 设备遭全网扫描与弱口令攻击
description: 2020年1月，国外安全论坛泄露 515,000 余台服务器、家用路由器及物联网设备的 Telnet 凭证（IP、用户名、密码），源自全网段扫描暴露的
  Telnet 端口。泄露者称已将 DDoS 服务从物联网僵尸网络升级为云服务器高输出模式，标志着 DDoS 攻击资源从低性能 IoT 设备向高性能云基础设施转移。
category: ai-security
tags:
- Telnet
- 凭证泄露
- 物联网安全
- 僵尸网络
- DDoS
- 端口扫描
- 301在路上
- 威胁情报
- 暴露面管理
date: '2020-01-23'
updated: '2026-11-26'
---

## 事件概述

2020 年 1 月 23 日，「301在路上」微信公众号第 50 期每日安全快报披露：一名黑客在国外安全论坛公开发布包含 **515,000 余台** 服务器、家用路由器和物联网“智能”设备 Telnet 服务凭证的数据列表。泄露数据包含设备 **IP 地址、Telnet 服务用户名及密码**，攻击者可直接利用这些凭证通过互联网远程控制设备。

该事件由 **360 安全大脑** 威胁情报体系捕获并收录于「301在路上」安全快报，凸显了 **Telnet 明文协议长期暴露公网** 导致的大规模凭证泄露风险，以及 **DDoS 攻击资源池从低性能 IoT 僵尸网络向高性能云服务器迁移** 的新趋势。

## 泄露详情

### 规模与范围
- **受影响设备数量**：515,000+ 台
- **设备类型**：服务器、家用路由器、物联网智能设备（摄像头、网关、智能家居终端等）
- **凭证字段**：IP 地址、Telnet 用户名、Telnet 密码（明文或弱加密）
- **地理分布**：全球范围，源自全网段扫描发现的暴露端口

### 数据来源
- **获取方式**：攻击者对 **整个 IPv4 网段** 进行扫描，探测开放的 **TCP 23 端口（Telnet 默认端口）**，尝试默认/弱口令或利用已知漏洞获取凭证
- **协议缺陷**：Telnet 协议**明文传输**，无加密、无完整性校验，极易被中间人窃听、暴力破解或凭证复用

### 泄露者动机与声明
泄露者系 **DDoS 租赁服务（Booter/Stresser）维护者**，公开列表的理由为：
> “已将 DDoS 服务从物联网僵尸网络升级为一种新模式，这种模式依赖于从云服务提供商那里租用高输出服务器。”

这标志着 **DDoS 黑产资源池发生质变**：
- **旧模式**：控制大量低性能、不稳定的 IoT 设备（Mirai、Satori 等僵尸网络典型模式）
- **新模式**：租用/劫持高带宽、高算力的 **云服务器（VPS、裸金属、容器实例）**，单节点攻击输出能力指数级提升，管理成本更低，隐蔽性更强

## 技术分析

### Telnet 协议固有风险
| 风险维度 | 说明 |
|----------|------|
| **明文传输** | 账号密码、命令、数据均明文，路径上任意节点可窃听 |
| **无强认证** | 仅支持用户名/密码，无 MFA、密钥、证书机制 |
| **历史包袱** | 大量早期网络设备、工控设备、IoT 设备出厂默认开启 Telnet，且不可关闭或用户不知情 |
| **扫描极易** | TCP 23 端口特征明显，ZMap、Masscan 等工具可在数分钟完成全网扫描 |

### 全网扫描与暴露面
- **扫描工具链**：ZMap / Masscan（快速扫描） → ZGrab / Banner 抓取（服务识别） → 字典爆破 / 漏洞利用（凭证获取）
- **暴露面常见来源**：
  - 家用路由器远程管理未关闭
  - IoT 设备调试端口未下线
  - 服务器运维违规开放 23 端口
  - 云厂商默认安全组放行 23 端口
- **持续化运营**：攻击者建立**定时扫描-入库-去重-验证**流水线，形成“凭证即服务”供应链

### 从 IoT 僵尸网络到云服务器的演进
```mermaid
graph LR
    A[全网 Telnet 扫描] --> B[51.5 万+ 凭证入库]
    B --> C1[传统 IoT 僵尸网络<br/>低带宽/不稳定/易清理]
    B --> C2[云服务器劫持/租用<br/>高带宽/稳定/隐蔽]
    C1 --> D[DDoS Booter 服务]
    C2 --> D
    D --> E[攻击目标]
    style C2 fill:#ffcccc,stroke:#ff0000
```
- **云服务器优势**：单 IP 带宽可达 1-10 Gbps，支持 BGP 多线、任意伪造源 IP、API 自动化部署
- **获取途径**：
  - 利用泄露凭证横向移动劫持云主机
  - 盗刷信用卡/身份证注册云账号
  - 暗网购买云账号/Shell 访问权
- **代表性家族**：**Kaiji (Go 语言)**、Mozi、Roboto 等开始大量感染云原生环境（Docker API、K8s API Server、云元数据服务）

## 影响与危害

### 设备被劫持风险
- **家用路由器**：DNS 劫持、流量劫持、内网渗透跳板、隐私窃取
- **物联网设备**：摄像头偷拍、智能家居控制权夺取、组建新僵尸网络
- **服务器**：数据窃取、勒索软件植入、挖矿、作为跳板攻击内网/其他目标

### DDoS 攻击能力升级
| 指标 | IoT 僵尸网络模式 | 云服务器高输出模式 |
|------|------------------|-------------------|
| 单节点带宽 | 10-100 Mbps | 1-10 Gbps |
| 攻击时长 | 分钟级（设备掉线） | 小时/天级（稳定在线） |
| 包构造能力 | 简单 SYN/UDP Flood | 复杂应用层攻击、TCP 状态耗尽、加密流量攻击 |
| 溯源难度 | 高（家庭 NAT） | 中（云厂商可溯源，但跨国协查难） |
| 成本 | 低（免费设备） | 中（租用/劫持成本）但 ROI 极高 |

### 供应链与关键基础设施威胁
- **供应链投毒**：通过劫持设备厂商/运维商账号，植入后门固件（参考 [[360-fenghuo-lab-fake-loan-app-fraud-analysis]]、[[software-download-station-supply-chain-attacks]]）
- **关键基础设施**：暴露 Telnet 的工控网关、电力终端、医疗设备可被直接控制（参考 [[critical-infrastructure-cyber-attack-trends]]、[[5g-mobile-communication-security-challenges]]）
- **云原生风险**：云服务器劫持后可攻击容器编排平台、服务网格、Serverless 函数（参考 [[docker-api-unauthorized-access-cryptojacking-campaign]]）

## 关联背景：同期安全快报其他要闻

本期「301在路上」第 50 期快报同期收录：
1. **三菱电机遭网络攻击**，自卫队装备竞标信息（性能指标、评估标准等“注意信息”）疑似外泄 → [[mitsubishi-electric-cyberattack-defense-bid-leak]]
2. **伊朗通信网络遭持续数小时 DDoS 攻击** 中断，官方称击退攻击
3. **马斯特里赫特大学** 遭 TA505 勒索软件攻击，支付 30 枚比特币（约 20 万欧元）赎金
4. **LF Energy 发布 GXF 智能电网平台**，基于 OSGP 开源，面向工业物联网安全管理 → [[industrial-internet-security-risk-framework]]
5. **ICANN 征求 .COM 协议修订意见**，Verisign 独家垄断地位引关注
6. **Edison 邮件应用** 出售用户收件箱数据给金融/旅游/电商客户
7. **Chrome 开始阻止混合内容下载**，分阶段禁用 HTTP 资源加载

## 防御建议与最佳实践

### 资产侧（设备厂商/运维方/用户）
1. **禁用 Telnet**，全面迁移至 **SSH（密钥认证）、HTTPS/Web Console、gRPC/mTLS**
2. **出厂默认安全**：强制修改默认密码、关闭不必要端口、启用安全启动/固件签名验证
3. **网络层隔离**：
   - 家庭/企业网关屏蔽 WAN 侧 23 端口
   - 云安全组/防火墙**默认拒绝** 23 端口入站
   - 采用 **零信任网络访问 (ZTNA)** 替代 VPN/跳板机 → [[360-connect-cloud-ecosystem-strategy]]
4. **持续暴露面管理**：
   - 接入 **360 Quake**、**ZoomEye**、**FOFA** 等空间测绘平台定期资产巡检 → [[360-quake-wechat-archive-202011-202304]]
   - 部署 **蜜罐（Cowrie、HFish、Dionaea）** 捕获 Telnet 扫描/爆破行为 → [[honeypot-fingerprinting-quake-scanning]]
   - 订阅 **威胁情报（360 安全大脑、微步在线、奇安信 TI）** 实时封禁恶意 IP → [[360-security-brain-ai-cloud-threat-intelligence]]

### 云厂商/服务提供商
1. **默认安全组收敛**：新购实例默认**关闭 22/23/3389/445 等高危端口**，需用户显式开放
2. **异常行为检测**：
   - 监控实例元数据服务异常访问（SSRF 劫持云凭证）
   - 识别大量出站 SYN/UDP Flood、异常 API 调用（DescribeInstances、RunInstances 批量开机）
3. **账号安全强制**：强制 MFA、AK/SK 定期轮换、禁止根账号日常操作
4. **滥用响应机制**：建立 7×24 小时 Abuse 处理流程，配合执法机关快速下线恶意实例

### 行业/国家层面
1. **推广 IPv6 + IPsec/SSL**：从协议层消除明文服务暴露
2. **关键基础设施保护条例** 落地：电力、金融、交通、医疗等行业强制要求**加密管理通道、禁用 Telnet**
3. **国际执法协作**：打击 DDoS Booter 服务、云账号黑市、凭证交易论坛（参考 [[evil-corp-sanctions-2019]]、[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]]）

## 交叉引用与相关知识页面

### 核心关联事件
- [[mitsubishi-electric-cyberattack-defense-bid-leak]] — 同期快报：防务供应链网络攻击导致竞标信息泄露
- [[critical-infrastructure-cyber-attack-trends]] — 关键基础设施攻击趋势：含 Mirai 变种、云服务器滥用、供应链渗透
- [[docker-api-unauthorized-access-cryptojacking-campaign]] — 云原生环境未授权访问导致挖矿/僵尸网络植入
- [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] — 勒索软件组织利用 VPN/云凭证实施大规模攻击

### Telnet / IoT 僵尸网络技术脉络
- [[ar-drone-2.0-penetration-testing]] — AR Drone 2.0 Telnet 后门、ARP 欺骗、UDP 劫持实战
- [[blink-camera-vulnerabilities-tenable-2019]] — Blink 摄像头硬编码凭证、中间人固件更新劫持
- [[childrens-smartwatch-security-vulnerabilities]] — SMA M2 儿童手表 API 枚举泄露、未授权配对监听
- [[iot-device-security-myth-ghost-lab]] — 2015 年早期 IoT 安全研究方法论（五步检测法、硬件五大检测点）
- [[360-iot-security-grand-competition-2017]] / [[360-iot-security-protection-plan]] / [[360-iot-security-wechat-archive-201908-202107]] — 360 IoT 安全守护计划、DEFCON 守擂、漏洞奖励、固件分析平台 FirmwareTotal
- [[honeypot-fingerprinting-quake-scanning]] — 19 种开源蜜罐 Telnet/SSH/HTTP 指纹识别与 360 Quake 全网测绘实战

### 僵尸网络演进与 DDoS 黑产
- [[5g-mobile-communication-security-challenges]] — 5G 时代万物互联放大攻击面，物理破坏与认知战风险
- [[armada-collective-ddos-extortion-group]] — Armada Collective 跨国 DDoS 勒索案例
- [[critical-infrastructure-cyber-attack-trends#俄罗斯fsb外包商泄露fronton物联网僵尸网络计划]] — FSB 外包商泄露 Fronton IoT 僵尸网络计划（Mirai 代码复用）
- [[nemty-ransomware-technical-analysis]] — Nemty 勒索软件 RaaS 模式、RDP 爆破与 RIG EK 双传播链

### 空间测绘与暴露面管理
- [[360-quake-wechat-archive-202011-202304]] — 360 Quake 网络空间测绘文章索引（Cobalt Strike 溯源、JARM TLS 指纹、CDN 资产发现）
- [[360-quake-jarm-tls-fingerprinting]] — JARM TLS 指纹识别 Cobalt Strike/JDK 版本
- [[360-quake-oracle-cve-2020-5902-case-study]] — Quake 发现 Oracle 自身 F5 BIG-IP 漏洞实战案例
- [[cyberspace-surveying-mapping-theory-framework]] — 360 学术论文：网络空间测绘理论框架（SMDN、无状态扫描、产品指纹、漏洞感知）

### 威胁情报与主动防御体系
- [[360-security-brain-ai-cloud-threat-intelligence]] — 360 安全大脑 AI 云架构、威胁情报云、知识库驱动防御
- [[360-local-security-brain]] — 本地安全大脑：全视之眼 0day 雷达、冰刃沙箱、三阶段攻击捕获、XDR/NDR/EDR 集成
- [[360-attack-deception-defense-service]] — 攻击欺骗防御：混合式蜜罐、云蜜标、自适应部署、精准溯源
- [[isc2020-threat-intelligence-forum]] / [[isc2021-360soc-security-operations]] / [[isc2022-360soc-security-operations]] — ISC 大会威胁情报论坛与 SOC 实战运营案例

---

> **知识库沉淀提示**：本页面基于「301在路上」2020-01-23 第 50 期安全快报原文结构化产出，聚焦 **Telnet 凭证大规模泄露** 与 **DDoS 资源池云化演进** 两大核心看点，交叉引用知识库内 **IoT 安全、空间测绘、僵尸网络演进、云原生威胁、主动防御体系** 等 20+ 相关页面，形成可追溯、可复用的结构化知识资产。后续可延展为「Telnet/明文协议暴露面治理专题」「DDoS Booter 服务溯源图谱」「云服务器劫持攻击链建模」等深度专页。

## 来源

- [360数字安全-202001-202009_424](../sources/360数字安全-202001-202009_424.md)
- [360数字安全-202001-202009_471](../sources/360数字安全-202001-202009_471.md)
