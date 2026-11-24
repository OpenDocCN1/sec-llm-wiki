---
title: 微软联合35国合作伙伴拆解全球最大僵尸网络Necurs
description: 详细记录微软数字犯罪部门（DCU）联合全球35个国家的执法机构、ISP、CERT及安全厂商，通过法律诉讼与技术拦截相结合的方式，拆解感染超900万台设备的全球最大垃圾邮件与恶意软件分发僵尸网络Necurs的技术细节、运作模式、拆解行动时间线及安全生态影响。
category: program-analysis
tags:
- Necurs
- Botnet
- Microsoft
- Takedown
- Cybercrime
- Spam
- Malware Distribution
- Threat Intelligence
- International Cooperation
- Digital Crimes Unit
date: 2020-03-12
updated: '2026-11-24'
---

## 概述

2020年3月，微软数字犯罪部门（Microsoft Digital Crimes Unit, DCU）宣布联合全球35个国家的合作伙伴（含执法机构、互联网服务提供商ISP、计算机应急响应小组CERT及网络安全公司），成功拆解 **Necurs** 僵尸网络。Necurs 是迄今观测到的全球最大规模垃圾邮件与恶意软件分发僵尸网络之一，累计感染设备超 **900万台**，长期占据全球垃圾邮件流量及恶意代码投递的主要来源地位。

本次行动采取 **"法律诉讼 + 技术沉降"** 双轨制：微软向美国法院申请法令控制 Necurs 核心 C2 域名生成算法（DGA）预测域名，切断僵尸主机与控制端通信；合作伙伴同步在网络层面拦截恶意流量、清理受感染终端，实现对该犯罪基础设施的系统性瘫痪。

## Necurs 僵尸网络技术画像

### 核心定位与演进历史
- **首次发现**：2012年，微软将运行同一恶意模块的感染主机群归类为 Necurs。
- **核心功能**：模块化加载器，主业务为 **垃圾邮件群发** 与 **恶意软件投递**（勒索软件、银行木马、RAT、挖矿程序等）。
- **架构特征**：
  - **多层 C2 架构**：顶层 C2 服务器下发指令，中间层代理节点转发流量，底层僵尸节点执行任务。
  - **域名生成算法 (DGA)**：采用基于时间种子的 DGA 每日生成大量候选域名，仅注册少量作为实际 C2，极大增加封锁与追踪成本。
  - **Rootkit 持久化**：早期版本植入内核驱动实现隐藏进程、文件、注册表键值，对抗杀毒软件查杀与手工取证。
  - **P2P 备用通道**：后期版本引入 P2P 协议作为 C2 失联时的备用命令下发通道，增强韧性。

### 业务模块化运作
| 模块 | 功能描述 | 典型载荷示例 |
|------|----------|--------------|
| **Spam Module** | 利用僵尸主机带宽发送海量垃圾邮件，含药品推销、股票诈骗、钓鱼链接、恶意附件 | Pump-and-dump 股票诈骗邮件、Dridex/TrickBot/LoadPoint 下载器附件 |
| **Downloader Module** | 受控主机定期从 C2 拉取二阶段恶意样本并执行 | Locky 勒索软件、GlobeImposter、Scarab、BitPaymer 等 |
| **Proxy Module** | 将受感染主机转为 SOCKS/HTTP 代理节点，供攻击者匿名化访问或租赁牟利 | 代理服务租赁市场（如 "ProxyGate"） |
| **DDoS Module** | 早期版本具备发起 HTTP Flood、SYN Flood 等攻击能力 | 针对竞争对手或拒不付费受害者的报复性攻击 |

### 规模与活跃度指标（拆解前）
- **累计感染量**：> 9,000,000 台（覆盖全球 190+ 国家/地区）。
- **日活跃节点**：峰值期约 500,000~1,000,000 在线僵尸主机。
- **垃圾邮件产能**：微软 58 天跟踪单台僵尸主机发送 **380 万封邮件**；推算全网日发送量达数亿封，占全球垃圾邮件总量显著份额。
- **恶意软件投递量**：曾是 Locky、Jaff、TrickBot、Dridex 等家族的首要投递渠道。

## 拆解行动技术细节

### 法律授权与域名沉降
1. **法院令申请**：微软 DCU 向美国东区弗吉尼亚联邦法院提起民事诉讼，依据《计算机欺诈与滥用法》(CFAA)、《电子通信隐私法》(ECPA)、《兰哈姆法》(商标侵权) 等法条，申请控制 Necurs DGA 预测域名。
2. **DGA 逆向与预测**：安全研究员逆向分析 Necurs 样本，还原其 DGA 算法（基于当前日期、固定种子、TLD 列表生成域名），预测未来 25 个月将生成的 **600 万+ 候选域名**。
3. **域名注册与沉降**：法院批准后，微软联合 Verisign、Public Interest Registry (PIR) 等注册局，将预测域名批量注册或重定向至微软受控沉降服务器。
4. **流量重定向与遥测**：僵尸主机解析 DGA 域名指向沉降 IP，微软实时采集感染主机 IP、地理分布、系统版本、模块版本等遥测数据，生成清理指引分发给各国 CERT/ISP。

### 技术拦截与清理协同
- **ISP 级流量阻断**：主要骨干网运营商在边界部署规则，拦截 Necurs 已知 C2 IP、DGA 域名解析请求、垃圾邮件特征流量。
- **终端清理工具分发**：微软通过 Windows Defender / Microsoft Safety Scanner 推送专项清理签名；合作厂商（如 ESET, Bitdefender, Kaspersky 等）同步发布专杀工具。
- **证据固化与归因**：执法机构同步对物理服务器、域名注册记录、加密货币钱包地址、代理租赁平台账户开展取证，锁定核心运营团伙身份（据称涉及俄罗斯/东欧犯罪集团）。

### 行动时间线
| 时间节点 | 关键事件 |
|----------|----------|
| **2012 年** | 微软首次发现并命名 Necurs 僵尸网络 |
| **2016-2019 年** | Necurs 活跃期，频繁更换 DGA 算法、引入 P2P、更新 Rootkit 对抗检测 |
| **2020 年 3 月 9 日** | 微软 DCU 官方博客公布拆解行动细节，宣布法律管辖令生效 |
| **2020 年 3 月 - 6 月** | 全球合作伙伴持续清理僵尸主机，监测 DGA 域名解析请求量骤降 >95% |
| **后续** | 微软持续维护沉降域名，防止攻击者通过算法更新或新注册域名重建 C2 |

## 影响评估与安全生态意义

### 直接打击效果
- **垃圾邮件流量断崖式下跌**：多家反垃圾邮件厂商监测显示，行动后全球垃圾邮件总量短期下降 **20%-30%**。
- **恶意软件投递链条中断**：Locky、TrickBot、Dridex 等家族在 Necurs 沉默期被迫寻找替代投递渠道（如 Emotet、ZLoader、Buer Loader），攻击成本显著上升。
- **感染主机清理加速**：沉降遥测数据输出的 IP 列表推动全球 ISP/CERT 批量通知用户清理，感染存量快速收敛。

### 战略防御启示
1. **"法律 + 技术" 双轨制成熟范式**：延续 2011 年 Rustock、2012 年 Kelihos、2013 年 Citadel、2014 年 ZeroAccess、2017 年 Necurs 子网络等系列行动，确立了跨国打击僵尸网络的标准化作战流程。
2. **DGA 预测性沉降成核心手段**：逆向 DGA 算法、法院授权预注册域名、长周期维护沉降基础设施，成为对抗域名快速变换型僵尸网络的最优解。
3. **公私伙伴关系 (PPP) 实战化**：微软牵头，执法授权、注册局配合、安全厂商共享情报、ISP 执行阻断、CERT 推动清理，形成完整闭环。
4. **犯罪基础设施即服务 受重创**：Necurs 作为 "Malware-as-a-Service" 核心分发平台的瘫痪，直接抬高了下游勒索软件、银行木马运营方的获客成本。

## 相关威胁情报关联

- **下游载荷家族**：[[bazarloader-conti-ransomware-technical-analysis]] (BazarLoader/Conti 投递链曾依赖 Necurs)、[[huoluan-botnet-campaign-analysis]] (祸乱僵尸网络曾通过 Necurs 传播)、TrickBot、Dridex、Locky 等。
- **同类拆解案例**：[[360-netlab-fiber-router-zero-day-botnet-exploitation]] (Moobot/Gafgyt/Fbot 利用路由器 0-day)、[[hoaxcalls-botnet-campaign]] (Hoaxcalls 多漏洞利用 DDoS 僵尸网络)。
- **技术对抗视角**：[[cobalt-strike-beacon-staging-server-quake-scanning]] (C2 基础设施测绘与拆解)、[[quake-aggregation-analysis-enhancement]] (资产聚合分析支撑僵尸网络资产发现)。

## 参考资料与延伸阅读
1. Microsoft Digital Crimes Unit Blog: "Disrupting Necurs: A global takedown of one of the world's largest botnets" (2020-03-09)
2. 微信公众号 "301在路上" 快报⁷¹ 归档文章 (本页面主要素材来源)
3. Bitdefender / ESET / Kaspersky 同期发布的 Necurs 专杀工具技术白皮书
4. FBI / Europol 联合新闻稿：国际执法行动协同细节
5. 相关学术论文： "Necurs: The Spam King's Rootkit" (Virus Bulletin 2016), "DGA-based Botnet Takedown: Legal and Technical Challenges" (USENIX Security 2021)

## 交叉引用索引
- [[bazarloader-conti-ransomware-technical-analysis]] — Conti 勒索组织通过 BazarLoader 投递，早期依赖 Necurs 分发渠道
- [[huoluan-botnet-campaign-analysis]] — 祸乱僵尸网络 2019-2020 年通过 Necurs 进行捆绑分发
- [[360-netlab-fiber-router-zero-day-botnet-exploitation]] — IoT 僵尸网络拆解对比参考
- [[cobalt-strike-beacon-staging-server-quake-scanning]] — C2 基础设施主动测绘与拆溱技术延伸
- [[quake-aggregation-analysis-enhancement]] — 网络空间测绘聚合分析支撑僵尸网络资产发现

## 来源

- [360数字安全-202001-202009_321](../sources/360数字安全-202001-202009_321.md)
