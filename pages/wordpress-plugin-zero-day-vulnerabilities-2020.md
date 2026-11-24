---
title: 2020年WordPress多款插件零日漏洞被批量利用攻击事件分析
description: 基于301在路上微信公众号快报归档，分析2020年3月曝光的针对WordPress插件零日漏洞的大规模自动化攻击活动，涉及3个正在野利用的零日漏洞，攻击者旨在创建管理员账户接管网站。同期快报还涵盖Apache
  Tomcat Ghostcat漏洞、Walgreens数据泄露、RailWorks勒索软件攻击、CIA Crypto AG窃密案、Wi-Fi 7标准进展、Emotet僵尸网络对抗及Straffic
  Elasticsearch数据泄露等安全事件。
category: program-analysis
tags:
- WordPress
- Zero-Day
- Plugin Vulnerability
- Mass Exploitation
- Security News
- '2020'
- Ghostcat
- CVE-2020-1938
- Emotet
- Elasticsearch
- Data Leak
date: '2020-03-02'
updated: '2026-11-24'
---

## 事件概述

2020年3月初，安全媒体「301在路上」发布快报（第64期），披露了一起针对 **WordPress 生态系统** 的大规模自动化攻击活动。攻击者利用 **3个 WordPress 插件中的零日漏洞**（0-day），批量攻击数千个网站，意图创建恶意管理员账户并完全接管目标站点。相关安全厂商已紧急发布补丁修复。

本次快报同期还收录了 Apache Tomcat **Ghostcat 漏洞 (CVE-2020-1938)**、美国沃尔格林药店 App 数据泄露、北美铁路供应商 RailWorks 勒索软件攻击、瑞士就 CIA 操控 Crypto AG 窃密提起刑事诉讼、Wi-Fi 7 (802.11be) 标准进展、Emotet 僵尸网络社区对抗行动、以色列 Straffic 公司 Elasticsearch 配置错误导致 4900 万邮箱泄露等安全事件。

## WordPress 插件零日漏洞批量利用攻击详情

### 攻击活动特征
- **攻击规模**：针对成千上万的 WordPress 网站发起自动化攻击。
- **漏洞类型**：3 个 WordPress **插件** 中的 **零日漏洞**（0-day），即攻击发生时厂商尚未发布官方补丁。
- **攻击目的**：利用漏洞在目标站点 **创建管理员账户**，进而 **接管网站** 控制权。
- **影响组件**：WordPress 核心程序未受影响，风险集中在特定第三方插件。
- **响应状态**：相关 WordPress 安全公司（如 Wordfence、Sucuri 等典型厂商，原文未指名）专家已报告漏洞细节，**安全团队已发布安全更新修复漏洞**。

### 技术分析与利用链（基于原文重构）
原文未披露具体插件名称、漏洞类型（如 SQL注入、XSS、文件上传、认证绕过等）及 CVE 编号。但根据“创建管理员账户”、“接管网站”及“插件零日”特征，典型利用链可能包含：
1.  **漏洞触发**：利用插件中未授权或低权限可达的代码执行/权限提升/账户创建逻辑缺陷。
2.  **账户植入**：在数据库 `wp_users` 表插入恶意管理员账户，或利用插件功能注册高权限用户。
3.  **持久化控制**：攻击者使用新建账户登录后台，植入 WebShell、篡改主题/插件代码、窃取数据或挂载恶意广告/SEO 链接。

> **注**：因原文为快报形式，技术细节极少。实际 2020 年 Q1 知名 WordPress 插件零日事件包括 **ThemeREX Addons**、**Profile Builder**、**WP Time Capsule** 等插件的认证绕过/任意文件上传漏洞，但本页面严格遵循“忠实原文、不虚构”原则，**不补充原文未提及的具体插件名或 CVE 编号**。

### 缓解建议（原文及通用最佳实践）
1.  **立即更新插件**：登录 WordPress 后台，检查并更新所有插件至最新版本（原文明确“安全团队已经发布安全更新”）。
2.  **审计管理员账户**：排查后台用户列表，删除不明来源的管理员账户。
3.  **部署 WAF/防火墙**：启用 Web 应用防火墙规则拦截已知攻击特征（如恶意用户注册请求、异常后台登录）。
4.  **最小权限原则**：移除不必要的插件，降低攻击面。
5.  **监控完整性**：使用文件完整性监控（FIM）工具检测核心文件及上传目录篡改。

## 同期快报其他重要安全事件交叉索引

本快报为安全资讯聚合形式，除 WordPress 攻击外，还记录了以下高价值事件，已在知识库建立专题页面：

| 事件主题 | 核心标签 | 知识库页面 | 关键信息 |
| :--- | :--- | :--- | :--- |
| **Apache Tomcat Ghostcat 漏洞** | `CVE-2020-1938`, `AJP`, `RCE`, `文件读取` | [[cve-2020-1938-ghostcat-tomcat-analysis]] | 影响 Tomcat 7/8/9 全版本，允许未授权读取 Webapp 文件；结合文件上传可 RCE。官方已发布 9.0.31、8.5.51、7.0.100 修复。 |
| **Walgreens 移动应用数据泄露** | `隐私泄露`, `处方信息`, `Android/iOS` | — | 内部应用错误导致用户姓名、处方详情、店铺编号、送货地址对其他用户可见。影响用户数未披露，Android 下载超 1000 万。 |
| **RailWorks 勒索软件攻击与数据泄露** | `勒索软件`, `供应链`, `PII泄露`, `北美铁路` | — | 铁路轨道供应商遭勒索攻击，现/离职员工及承包商 PII 疑似暴露。罕见“勒索后再曝数据泄露”案例。 |
| **瑞士就 CIA/Crypto AG 窃密提起刑事诉讼** | `CIA`, `BND`, `Crypto AG`, `供应链投毒`, `情报战` | [[cia-vault7-leak-analysis]] | 瑞士总检察长办公室审查刑事指控，指控美德情报机构长期通过控制加密设备厂商 Crypto AG 窃取各国机密通信。 |
| **Wi-Fi 7 (802.11be) 标准进展** | `Wi-Fi 7`, `802.11be`, `30 Gbps`, `定位感知` | — | 理论速率达 30 Gbps，支持更低延迟、更广覆盖，未来可用于物理位置/呼吸频率检测。 |
| **Emotet 僵尸网络社区对抗行动** | `Emotet`, `Cryptolaemus`, `IOC共享`, `威胁情报` | — | 安全研究人员组成 Cryptolaemus 团队，每日发布 C2 IP、垃圾邮件主题、样本哈希等 IOC，助力全球防御。 |
| **Straffic Elasticsearch 数据泄露** | `Elasticsearch`, `配置错误`, `4900万邮箱`, `140GB`, `PII` | [[elasticsearch-straffic-data-leak-2020]] | 以色列营销公司未受保护的 ES 数据库暴露姓名、邮箱、电话、地址、性别等敏感信息。专家判定为配置错误而非漏洞。 |

## 时间线摘要

| 时间 | 事件节点 |
| :--- | :--- |
| **2020-02下旬** | Apache Tomcat Ghostcat 漏洞 (CVE-2020-1938) 披露，官方发布补丁。 |
| **2020-03-02** | 瑞士总检察长办公室确认收到针对 CIA/Crypto AG 事件的刑事指控。 |
| **2020-03月初** | WordPress 插件零日漏洞被批量利用，安全厂商发布紧急修复。 |
| **2020-03月初** | Walgreens 向用户通报移动应用数据泄露事件。 |
| **2020-03月初** | RailWorks 确认遭受勒索软件攻击及数据泄露。 |
| **2020-03月初** | Straffic Elasticsearch 数据泄露被曝光，服务器已加固。 |
| **2020-03月初** | Emotet 对抗联盟 Cryptolaemus 持续发布每日 IOC。 |
| **2020年内** | Wi-Fi 7 (802.11be) 标准研制推进，物理层特性扩展至感知定位。 |

## 关联知识体系

- **Web 应用漏洞利用与防御**：[[php-code-execution-vulnerabilities]], [[php-file-inclusion-vulnerability]], [[sqlmap-comprehensive-guide]], [[web-cache-poisoning-techniques]]
- **CMS/框架安全审计**：[[thinkphp5-deserialization-chain-analysis]], [[struts2-memory-shell-injection]], [[oasys-system-code-audit]], [[wpvivid-backup-plugin-csrf-vulnerability]]
- **威胁情报与僵尸网络追踪**：[[necurs-botnet-takedown-2020]], [[hoaxcalls-botnet-campaign]], [[bazarloader-conti-ransomware-technical-analysis]], [[360-netlab-fiber-router-zero-day-botnet-exploitation]]
- **数据泄露应急响应**：[[elasticsearch-straffic-data-leak-2020]], [[github-code-leakage-incident-response]], [[security-incident-response-webshell-case-study]]
- **供应链安全与国家级攻击**：[[cia-vault7-leak-analysis]], [[supply-chain-attack-fundamentals]], [[operation-wizardopium-chrome-windows-zero-day-chain]], [[stuxnet-attack-timeline-insider-revelation]]

## 参考来源

- 微信公众号「301在路上」快报⁶⁴：`http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247488204&idx=3&sn=2bb08c9d65a23ca0f6e616b98bb02ea3&chksm=9f8f82c4a8f80bd24736a773d69ff6810bfc5fb5052bb76d6bea100d015859b79cefdcc49f80&scene=126&sessionid=1681364977#rd`
- 原文发布时间约为 2020 年 3 月初（文中明确 "3月2日" 为瑞士起诉 CIA 事件时间点，快报汇总通常为当周汇总）。

---
*本页面基于归档快报文章整理，聚焦 WordPress 插件零日攻击主题，同期事件建立交叉引用至知识库专题页面。严格遵循“忠实原文、不虚构”原则，未补充原文未披露的具体插件名称、CVE 编号或技术细节。*

## 来源

- [360数字安全-202001-202009_351](../sources/360数字安全-202001-202009_351.md)
