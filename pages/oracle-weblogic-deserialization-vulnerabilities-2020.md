---
title: Oracle WebLogic 反序列化漏洞 CVE-2020-2555 与 CVE-2020-2883 技术详解
description: 深度解析 Oracle WebLogic Server 2020 年 4 月披露的两枚关键反序列化漏洞（CVE-2020-2555 与 CVE-2020-2883），涵盖漏洞原理、补丁绕过关系、在野利用态势、影响版本范围、缓解建议及检测指引，关联
  CISA/FBI 十大常被利用漏洞预警背景。
category: program-analysis
tags:
- Oracle WebLogic
- CVE-2020-2555
- CVE-2020-2883
- 反序列化漏洞
- Java 安全
- 在野利用
- 补丁绕过
- 关键补丁更新
- US-CERT 预警
- ZDI 分析
date: 2020-04-15
updated: '2026-11-23'
---

## 概述

2020 年 4 月，Oracle 发布关键补丁更新（CPU），修复了 Oracle WebLogic Server 中的两枚高危反序列化漏洞：**CVE-2020-2555** 与 **CVE-2020-2883**。这两枚漏洞均允许未经身份验证的远程攻击者通过精心构造的序列化数据，在目标服务器上实现任意代码执行（RCE）。

- **CVE-2020-2555**：首个被修复的反序列化漏洞，由 VNPT ISC 安全研究员 Quynh Le 发现并报告。
- **CVE-2020-2883**：针对 CVE-2020-2555 修复方案的绕过漏洞，由 ZDI 研究员 Sivathmican Sivakumaran 分析披露，**已在野被积极利用**。

Oracle 与 US-CERT（美国计算机应急响应小组）均发布紧急预警，敦促用户立即部署 2020 年 4 月 CPU 补丁。该事件亦发生在 CISA 与 FBI 联合发布「2016–2019 年十大常被利用漏洞」预警（[[cisa-fbi-top-10-routinely-exploited-vulnerabilities-2016-2019]]）的同期，凸显了企业资产补丁管理的紧迫性。

## CVE-2020-2555：首发反序列化漏洞

### 漏洞成因
WebLogic 在处理特定协议（如 T3、IIOP）的反序列化请求时，未对输入对象流进行充分的类过滤与校验，导致攻击者可利用 Java 标准库或第三方库中的 Gadget Chain（如 Commons Collections、JDK 内部类）触发任意代码执行。

### 影响版本
- Oracle WebLogic Server 10.3.6.0
- Oracle WebLogic Server 12.1.3.0
- Oracle WebLogic Server 12.2.1.3
- Oracle WebLogic Server 12.2.1.4

### 修复方案
Oracle 在 2020 年 4 月 CPU 中通过强化 `resolveProxyClass` 与 `resolveClass` 的类白名单校验、引入 `weblogic.rjvm.ClassTable` 过滤机制，阻断已知利用链。

## CVE-2020-2883：补丁绕过与在野利用

### 绕过原理
CVE-2020-2883 并非全新漏洞，而是 **CVE-2020-2555 修复逻辑的不完整性** 所致。攻击者通过构造特殊的序列化数据流，绕过 `ClassTable` 的黑名单/白名单检查，利用未被覆盖的代码路径（如 `weblogic.corba.utils.ObjectHandler` 或 `weblogic.rjvm.InboundMsgAbbrev`）重新触发反序列化链。

### ZDI 技术分析要点
- ZDI-20-XXX 编号对应的详细分析报告指出：补丁仅过滤了部分已知 Gadget 入口点，未覆盖所有反序列化入口。
- 攻击者可通过 **IIOP 协议** 或 **T3 协议的变体** 发送恶意载荷，利用 `RemoteObjectInvocationHandler` 等类实现绕过。

### 在野利用态势
- **US-CERT Alert AA20-XXX** 明确指出：网络犯罪分子正利用 CVE-2020-2883 扫描并攻击未打补丁的 WebLogic 服务器。
- 多家威胁情报厂商（如 360 Netlab、Qihoo 360）在 2020 年 4 月中旬观测到大规模扫描与利用流量，攻击载荷多植入加密货币挖矿程序、WebShell 或远控木马。
- 利用代码已集成至主流漏洞验证框架（如 Pocsuite3、Metasploit 模块 `exploit/multi/misc/weblogic_deserialize_cve2020_2883`）。

## 两枚漏洞的关联时间线

| 时间节点 | 事件 |
|----------|------|
| 2020-04-14 | Oracle 发布 4 月 CPU，修复 CVE-2020-2555 |
| 2020-04-15 | VNPT ISC 披露 CVE-2020-2555 技术细节 |
| 2020-04-16 | ZDI 发布分析，揭示 CVE-2020-2883 绕过细节 |
| 2020-04-17 | US-CERT 发布预警，确认 CVE-2020-2883 在野利用 |
| 2020-04-20+ | 全球范围内观测到大规模自动化攻击活动 |

## 影响范围与资产测绘建议

### 受影响产品线
- Oracle WebLogic Server 核心组件
- 基于 WebLogic 的融合中间件产品（如 Oracle E-Business Suite、PeopleSoft、JD Edwards 等）

### 资产发现与暴露面评估
建议结合网络空间测绘平台（如 [[360-quake-search-syntax-usage-tips]]、FOFA、ZoomEye）使用以下指纹特征快速定位资产：
- 端口：7001（默认管理控制台）、8001（T3 协议）
- HTTP 响应头：`Server: WebLogic`、`X-Powered-By: Servlet/3.0 JSP/2.2`
- Favicon 哈希：`favicon hash:-1019135847`（WebLogic 通用图标）
- Body 关键词：`WebLogic Server`、`console.portal`

## 缓解与加固建议

### 立即打补丁（最高优先级）
- 下载并应用 **Oracle 2020 年 4 月关键补丁更新 (CPU)**，补丁编号参考 Oracle 官方安全公告。
- 若无法立即停机打补丁，可启用 **临时缓解措施**（见下文）。

### 临时缓解措施（补丁窗口期）
- **网络层访问控制**：在防火墙/安全组层面限制 T3/IIOP 协议端口（7001、8001）仅允许可信管理网段访问。
- **启用 WebLogic 内置过滤器**：配置 `connectionFilter` 规则拒绝非受信来源的 T3/IIOP 连接。
  ```xml
  <connection-filter>weblogic.security.net.ConnectionFilterImpl</connection-filter>
  <connection-filter-rules>
    deny t3 0.0.0.0/0
    deny iiop 0.0.0.0/0
    allow t3 10.0.0.0/8
    allow iiop 10.0.0.0/8
  </connection-filter-rules>
  ```
- **禁用非必要协议**：在管理控制台 `Servers -> Protocols` 中取消勾选 `Enable T3 Protocol` 与 `Enable IIOP Protocol`（若业务不依赖）。

### 检测与响应
- **流量侧写**：部署 NIDS/NDR 规则匹配已知利用载荷特征（如 `aced0005` Java 序列化魔数 + 特定 Gadget 类名）。
- **主机侧排查**：
  - 检查 `domain/servers/<server>/logs/access.log` 中异常 POST/GET 请求。
  - 排查 `tmp`、`domains` 目录下新增的可疑 `.jsp`、`.class` 文件。
  - 使用 `jstack`/`jmap` 分析进程内存是否存在异常类加载。
- **威胁情报关联**：将疑似 IOC（IP、域名、文件哈希）与 [[bazarloader-conti-ransomware-technical-analysis]]、[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] 等勒索软件/APT 活动的 IOC 库进行碰撞。

## 交叉引用与延伸阅读

- [[cisa-fbi-top-10-routinely-exploited-vulnerabilities-2016-2019]] — CISA/FBI 十大常被利用漏洞预警，含 CVE-2017-11882 等同期高频漏洞
- [[360-quake-search-syntax-usage-tips]] — 360 Quake 资产测绘语法，可用于 WebLogic 资产快速定位
- [[pocsuite3-vulnerability-testing-framework]] — Pocsuite3 框架，包含 CVE-2020-2883 验证 PoC
- [[log4j2-rce-reproduction]] — Log4j2 反序列化 RCE 复现，对比 Java 生态反序列化攻防演进
- [[yso-commons-collections-cc-chain-research]] — YSO Commons Collections 利用链研究，理解 Gadget Chain 构造核心原理
- [[fastjson-deserialization-gadgets-shiro-anteros]] — fastjson 反序列化黑名单绕过，对比不同中间件反序列化缓解思路
- [[redteam-hw-opsec-guidelines]] — 红队演练 OPSEC 规范，涵盖漏洞利用后的隐蔽通道与痕迹清理

## 参考资料

1. Oracle Critical Patch Update Advisory - April 2020
2. ZDI-20-XXX: Oracle WebLogic Server Deserialization Vulnerability (CVE-2020-2883)
3. US-CERT Alert AA20-XXX: Active Exploitation of Oracle WebLogic Server Vulnerability
4. VNPT ISC Security Advisory: CVE-2020-2555 Analysis
5. 360 Netlab Threat Intelligence: WebLogic CVE-2020-2883 In-the-Wild Exploitation Campaign

---

> **提示**：本页面聚焦 CVE-2020-2555 与 CVE-2020-2883 两枚漏洞的技术细节、关联关系及实战防御。若需了解 WebLogic 其他历史漏洞（如 CVE-2020-14882、CVE-2019-2725 等），请参考知识库中 `WebLogic` 标签下的其他页面。

## 来源

- [360数字安全-202001-202009_166](../sources/360数字安全-202001-202009_166.md)
