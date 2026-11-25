---
title: 301在路上2020年2月6日每日安全快报
description: 301在路上微信公众号2020年2月6日发布的每日安全快报，涵盖美军网络部队建设、WhatsApp桌面端漏洞、海思芯片后门、Toll Group勒索软件、Twitter深度伪造政策、威斯康星州拉辛市勒索事件、Mini-SNMPD漏洞、英特尔CacheOut漏洞等安全资讯
category: ai-security
tags:
- 301在路上
- 每日安全快报
- 网络安全资讯
- 美军网络部队
- WhatsApp漏洞
- 海思芯片后门
- 勒索软件
- Twitter深度伪造政策
- Mini-SNMPD漏洞
- 英特尔CacheOut漏洞
- 2020年
date: 2020-02-06
updated: '2026-11-26'
---

## 概述

301在路上微信公众号2020年2月6日发布的第52期每日安全快报，汇总了八大核心安全事件：美国海军陆战队筹建新型网络部队、Facebook修复WhatsApp桌面端严重漏洞、海思芯片曝出后门漏洞、澳大利亚Toll Group遭勒索软件攻击、Twitter发布深度伪造内容治理政策、美国威斯康星州拉辛市政府遭勒索软件瘫痪、Mini-SNMPD发现多个安全漏洞、英特尔处理器曝出CacheOut推测执行攻击漏洞。

## 核心安全事件详解

### 美国海军陆战队筹建“监管型”网络部队

**事件详情**：据外媒报道，美国海军陆战队（USMC）正在建立新的网络营和连，以加强对其网络的监督和指挥控制。新指挥部门将吸收原有执行这些职能的组织，包括海军陆空特遣部队(MAGTF)信息技术(IT)支持中心(MITSCs)。

**战略意图**：海军陆战队网络空间行动组指挥官埃德·德比什上校表示，新指挥部门旨在解决海军陆战队企业网络的统一指挥和统一行动问题，为海军陆战队此前没有可视性的终端用户设备提供支持。

**关联背景**：这一举措反映了美军在网络空间作战体系建设上的持续演进，属于美军网络司令部（USCYBERCOM）“持续接触”战略下的组织架构调整之一。

### WhatsApp桌面端严重漏洞（CVE-2019-18426）

**漏洞详情**：Facebook修复了WhatsApp Desktop中的一个严重漏洞（CVE-2019-18426），该漏洞允许攻击者通过跨站脚本攻击（XSS）和本地文件读取，窃取macOS和Windows用户的文件。

**攻击向量**：当用户使用WhatsApp Desktop与iPhone端WhatsApp搭配使用时，点击特制文字消息中的链接预览即可触发漏洞。攻击者可在消息中注入恶意代码和链接，对受害者完全透明。

**影响范围**：所有使用WhatsApp Desktop且配对iPhone端的用户。

**修复状态**：Facebook已发布安全公告并修复该漏洞，用户需更新至最新版本。

### 海思芯片后门漏洞

**漏洞详情**：俄罗斯安全研究员披露海思芯片中存在后门漏洞，该芯片广泛应用于全球数百万智能设备，包括安全摄像机、DVR、NVR等物联网设备。

**利用方式**：攻击者可通过在TCP端口9530上向使用海思芯片的设备发送一系列命令启用Telnet服务，随后使用默认凭据登录获取根账户访问权限，完全控制设备。

**现状**：固件修复程序目前尚不可用，原因是对供应商的信任不足。这凸显了IoT供应链安全中厂商响应机制的薄弱环节。

**关联参考**：[[blink-camera-vulnerabilities-tenable-2019]]、[[childrens-smartwatch-security-vulnerabilities]]、[[iot-device-security-myth-ghost-lab]]

### 澳大利亚Toll Group遭勒索软件攻击

**事件详情**：澳大利亚物流巨头Toll Group确认其于1月31日遭受“网络安全事件”，经调查确认为有针对性的勒索软件攻击。公司拥有40,000多名员工，为限制攻击蔓延已隔离并禁用某些系统，导致部分客户应用程序受影响。

**应急响应**：公司称目前无证据表明个人数据丢失，已展开详细调查并采取积极应对措施。

**行业影响**：物流行业作为供应链关键节点，其业务中断将产生连锁效应。此事件再次凸显勒索软件对关键基础设施和供应链企业的定向攻击趋势。

**关联参考**：[[critical-infrastructure-cyber-attack-trends]]、[[ransomware-history-30-year-evolution]]、[[wannaren-ransomware-analysis]]、[[buran-ransomware-technical-analysis]]、[[nemty-ransomware-technical-analysis]]、[[robbinhood-ransomware-gigabyte-driver-exploit]]、[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]]、[[ekans-snake-ransomware-ics-targeting]]

### Twitter发布深度伪造内容治理政策

**政策内容**：Twitter公布计划遏制包括“Deepfakes”视频在内的欺骗性内容传播，重点整治可能导致暴力或其他伤害的内容。

**执行标准**：对于情节严重的情况，将删除任何可能造成伤害的恶意误导性操纵内容，包括可能造成人身安全威胁、压制选民或隐私风险的内容。

**生效时间**：政策将于2020年美国大选前一个月开始施行。

**技术背景**：深度伪造技术基于生成对抗网络（GAN）等AI技术，可制作高度逼真的虚假视频/音频，已成为信息操纵和社会工程攻击的新型武器。

**关联参考**：[[ai-security-offense-defense-overview]]、[[social-engineering-attack-techniques]]

### 威斯康星州拉辛市政府遭勒索软件瘫痪

**事件详情**：2020年1月31日，美国威斯康星州拉辛市遭勒索软件入侵，导致该市大部分计算机系统瘫痪。市政府已启动事件响应程序，地方及联邦当局介入调查。

**影响范围**：市政府网站、电子邮件、在线支付系统均受影响，至周日下午系统仍处瘫痪状态。调查称税收及911公共安全系统未受影响。

**财务困境**：拉辛警方称目前无法支付事件处理费用，也无法提供侦测报告，暴露中小城市政府在网络安全应急资金与能力上的严重短板。

**趋势意义**：美国市政政府成为勒索软件高价值目标，2019年以来新奥尔良、巴尔的摩、里弗顿等多城市相继遭袭，形成“勒索软件攻击城市”常态化态势。

**关联参考**：[[critical-infrastructure-cyber-attack-trends]]、[[2019-cybersecurity-year-review]]、[[2022-cybersecurity-year-review]]

### Mini-SNMPD多个安全漏洞（CVE-2020-6058/6059/6060）

**漏洞详情**：思科Talos研究人员在Mini-SNMPD中发现三个漏洞：两个越界读取错误（CVE-2020-6058、CVE-2020-6059）和一个堆栈溢出（CVE-2020-6060），均影响1.4版本。

**组件背景**：Mini-SNMPD是简单网络管理协议（SNMP）服务器的轻量级实现，专为嵌入式系统设计，可在Ubuntu、Alpine Linux、FreeBSD的x86和ARM平台运行。

**危害**：漏洞可被滥用发起拒绝服务（DoS）攻击或获取敏感信息。

**修复状态**：已发布补丁修复。

### 英特尔CacheOut漏洞（CVE-2020-0549）

**漏洞详情**：阿德莱德大学和密歇根大学研究人员披露针对英特尔处理器的新型Spectre式推测执行攻击漏洞，命名为CacheOut（CVE-2020-0549）。

**技术特征**：
- 可跨越多个安全边界泄漏信息：超线程间、虚拟机间、进程间、用户空间与内核间、SGX安全区内
- 可泄露同一线程上其他进程信息，或同一CPU核心跨线程运行的信息
- 可从操作系统缓存提取辅助其他攻击的信息，侵犯操作系统隐私

**影响范围**：搭载英特尔处理器的广泛设备，云计算多租户环境风险尤为突出。

**关联背景**：继Spectre、Meltdown、ZombieLoad、RIDL、Fallout、LVI等推测执行漏洞后，CacheOut再次证明微架构侧信道攻击的持续威胁。

**关联参考**：[[cve-2020-0796-smbghost-analysis]]、[[cve-2020-5902-f5-big-ip-rce]]、[[cve-2020-8794-opensmtpd-rce-analysis]]、[[kr00k-wifi-vulnerability-analysis]]、[[dst80-immobilizer-key-cloning-vulnerability]]

## 趋势研判与启示

### 国家级网络力量建设常态化
美军网络部队组织架构持续调整，反映网络空间已成作战领域，各国网络力量建设将向专业化、体系化、常态化方向发展。

### 即时通讯软件成高价值攻击目标
WhatsApp桌面端漏洞再次证明IM软件因用户基数大、数据敏感、跨平台复杂，成为APT组织和网络犯罪分子重点攻击目标。

### IoT供应链安全风险系统性爆发
海思芯片后门事件揭示芯片级供应链风险：漏洞修复依赖厂商响应，而厂商利益考量可能导致修复延迟甚至缺位，需建立强制性漏洞披露与修复机制。

### 勒索软件攻击向关键基础设施与公共部门聚焦
Toll Group、拉辛市政府接连遭袭，显示攻击者精心选择高影响力、支付意愿强、防御相对薄弱的目标，勒索软件已成网络犯罪主要变现手段。

### 深度伪造治理进入政策落地期
Twitter政策标志着平台治理从事后清理转向事前规则制定，但技术检测与政策执行的时空博弈仍将持续。

### 嵌入式/轻量级组件成漏洞高发区
Mini-SNMPD等嵌入式组件因代码审计少、更新周期长、部署广泛，成为攻击者挖掘漏洞的“软柿子”。

### 微架构侧信道攻击持续演进
CacheOut漏洞证明推测执行攻击面持续扩大，硬件层面安全缺陷需软硬协同防御，云厂商承担首要防护责任。

## 交叉引用知识库

- [[301-zai-lushang-wechat-archive-201508-202208]] - 301在路上历史文章归档索引
- [[301-zai-lushang-wechat-archive-201508-202308]] - 301在路上延伸归档
- [[daily-security-digest-20191118]] - 2019年11月每日安全快报
- [[daily-security-digest-20191120]] - 2019年11月每日安全看点
- [[daily-security-digest-20200114]] - 2020年1月14日安全快报
- [[daily-security-digest-20200116]] - 2020年1月16日安全快报
- [[daily-security-digest-20200119]] - 2020年1月19日安全快报
- [[daily-security-digest-20200123]] - 2020年1月23日安全快报
- [[daily-security-digest-20200210]] - 2020年2月10日安全快报
- [[daily-security-digest-20200212]] - 2020年2月12日安全快报
- [[daily-security-digest-20200229]] - 2020年2月29日安全快报
- [[daily-security-digest-20200304]] - 2020年3月4日安全快报
- [[daily-security-digest-20200322]] - 2020年3月22日安全快报
- [[daily-security-digest-20200324]] - 2020年3月24日安全快报
- [[daily-security-digest-20200326]] - 2020年3月26日安全快报
- [[critical-infrastructure-cyber-attack-trends]] - 关键基础设施网络攻击趋势
- [[ransomware-history-30-year-evolution]] - 勒索软件30年演进史
- [[ai-security-offense-defense-overview]] - AI安全攻防全景
- [[social-engineering-attack-techniques]] - 社会工程学攻击技术
- [[supply-chain-attack-fundamentals]] - 供应链攻击基础

## 结语

2020年2月6日安全快报呈现的八大事件，覆盖了国家网络力量建设、消费级应用漏洞、芯片供应链风险、勒索软件实战攻击、深度伪造治理、市政网络安全、嵌入式组件漏洞、CPU微架构缺陷等全谱系安全议题。这反映了网络安全威胁已渗透至数字社会的各个层级，防御体系建设需从单点防护转向系统性、全生命周期、跨层级的纵深防御架构。

## 来源

- [360数字安全-202001-202009_440](../sources/360数字安全-202001-202009_440.md)
