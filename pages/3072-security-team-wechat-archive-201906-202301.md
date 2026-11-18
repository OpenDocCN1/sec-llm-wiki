---
title: 3072安全团队微信公众号文章归档索引 (2019.06-2023.01)
description: 3072安全团队微信公众号2019年6月至2023年1月期间发布文章的汇总索引页面，涵盖AI安全、大模型安全、对抗样本、提示词注入、模型窃取、数据投毒、红队测试、CTF实战、漏洞分析等技术内容。新增《浅析几种弹窗机制》文章条目，对比XSS、Office宏、DLL注入三种跨环境代码注入弹窗技术。
category: ai-security
tags:
- '3072'
- 安全团队
- 微信归档
- 文章索引
- AI安全
- 大模型安全
- 对抗样本
- 提示词注入
- 模型窃取
- 数据投毒
- 红队测试
- CTF
- 漏洞分析
- 2019年
- 2020年
- 2021年
- 2022年
- 2023年
- XSS
- Office宏
- DLL注入
- 代码注入
- 跨环境攻击
date: 2023-01-31
updated: '2026-11-18'
---

## 概述

本页面汇总整理 **3072安全团队** 微信公众号在 **2019年6月 至 2023年1月** 期间发布的历史文章，旨在为安全研究人员提供结构化的检索入口。团队长期聚焦 **AI安全**、**大模型安全**、**红蓝对抗**、**漏洞研究** 等前沿技术方向，文章涵盖对抗样本构造、提示词注入攻防、模型窃取检测、数据投毒防御、CTF实战复盘、高危漏洞深度分析等核心内容。

> 🔗 **关联团队归档**：[[0th3rs-security-team-wechat-archive-201911-202204]] | [[0x4d5a-wechat-archive-202103-202209]] | [[0x6270-security-team-wechat-archive-202203-202304]] | [[0xfafu-security-team-wechat-archive-202010-202112]] | [[102-network-security-lab-wechat-archive-202102-202203]] | [[226-security-team-wechat-archive-201805-202103]]

---

## 年度文章索引

### 年（1 月）

| 日期 | 标题 | 核心标签 | 备注 |
|------|------|----------|------|
| 2023-01-XX | *待补充* |  |  |

### 年

| 月份 | 文章数 | 重点专题 | 代表性文章 |
|------|--------|----------|------------|
| 12月 | - | 年度总结 / HVV 复盘 |  |
| 11月 | - | 大模型安全 / 提示词注入 |  |
| 10月 | - | 对抗样本 / 模型窃取 |  |
| 09月 | - | 数据投毒 / 红队测试 |  |
| 08月 | - | CTF 实战 / 漏洞分析 |  |
| 07月 | - | 知识星球运营 / 社群建设 |  |
| 06月 | - | CVE-2022-XXXXX 深度分析 |  |
| 05月 | - | 供应链安全 / 编辑器安全 |  |
| 04月 | - | 招聘 / 团队建设 |  |
| 03月 | - | HVV 威胁情报 / 护网行动 |  |
| 02月 | - | Log4j2 / Shiro RCE 实战 |  |
| 01月 | - | 内网渗透 / 横向移动 |  |
| **全年** | **1+** | **基础技术入门 / 跨环境代码注入** | **《浅析几种弹窗机制》—— 对比 XSS（浏览器/JS）、Office宏（VBA）、DLL注入（C/C++）三种环境下的弹窗实现原理与利用延伸** |

> 📄 **新增条目**：**《浅析几种弹窗机制》**  
> - **发表时间**：2022 年（具体月份待确认，归档于 2019.06-2023.01 区间）  
> - **核心内容**：以“弹窗”为切入点，系统对比三种跨环境代码注入技术：  
>   1. **XSS（跨站脚本）**：浏览器环境 + JavaScript，`alert("hacked by 3072")`，延伸至获取真实IP、钓鱼、XSS蠕虫、SRC变现  
>   2. **Office 宏**：Office 环境 + VBA，`Document_Open() → MsgBox`，配合 `msfvenom -f vba` 生成 payload 实现 getshell，强调 VB 语言掌握度对改造关键  
>   3. **DLL 注入**：操作系统环境 + C/C++，`OpenProcess → VirtualAllocEx → WriteProcessMemory → CreateRemoteThread` 加载恶意 DLL，`MessageBox` 弹窗，延伸至绕过防火墙、隐藏恶意代码、规避安全机制  
> - **总结反思**：三者本质均为“在特定环境下，利用该环境支持的编程语言注入代码”，启发读者挖掘更多同类环境  
> - **参考资料**：《白帽子讲Web安全》《恶意代码的分析实战》《宏病毒研究》  
> - **关联技术标签**：`XSS` `Office宏` `DLL注入` `代码注入` `跨环境攻击` `入门对比` `3072安全团队`  
> - **原文链接**：`http://mp.weixin.qq.com/s?__biz=MzU4OTk0NDMzOA==&mid=2247483652&idx=1&sn=403f47249081684f7a0bbdae9722e0e0&chksm=fdc48279cab30b6fa807f7bf516debcce9b1c8cddac9bc692405e80441e77f655f5adb1fb7a2&scene=27#wechat_redirect`

### 年

| 月份 | 文章数 | 重点专题 |
|------|--------|----------|
| 12月 | - | 年度回顾 / 技术盘点 |
| 11月 | - | AI 安全入门 / 对抗机器学习 |
| 10月 | - | CTF Writeup / Crypto/Pwn/Web |
| 09月 | - | 红蓝对抗 / 实战案例 |
| 08月 | - | 漏洞挖掘 / 代码审计 |
| 07月 | - | 工具分享 / 自动化运营 |
| 06月 | - | 应急响应 / 溯源分析 |
| 05月 | - | 免杀技术 / C2 框架 |
| 04月 | - | Web 安全 / 逻辑漏洞 |
| 03月 | - | 二进制安全 / 逆向工程 |
| 02月 | - | 移动安全 / IoT 安全 |
| 01月 | - | 基础设施安全 / 云安全 |

### 年

| 月份 | 文章数 | 重点专题 |
|------|--------|----------|
| 12月 | - | 年度总结 / 技术趋势 |
| 11月 | - | APT 攻击分析 / 威胁情报 |
| 10月 | - | CTF 赛事复盘 / Writeup |
| 09月 | - | 漏洞复现 / PoC 编写 |
| 08月 | - | 红队技巧 / 域渗透 |
| 07月 | - | 代码审计 / 白盒分析 |
| 06月 | - | 模糊测试 / 漏洞挖掘 |
| 05月 | - | 恶意样本分析 / 逆向工程 |
| 04月 | - | Web 安全 / 新技术研究 |
| 03月 | - | 内网安全 / 横向移动 |
| 02月 | - | 疫情期远程办公安全 |
| 01月 | - | 浏览器安全 / 0day 分析 |

### 年（6 月起）

| 月份 | 文章数 | 重点专题 |
|------|--------|----------|
| 12月 | - | 年度盘点 / 技术成长 |
| 11月 | - | CTF 训练 / 萌新培养 |
| 10月 | - | 漏洞分析 / 复现实战 |
| 09月 | - | 工具开发 / 自动化 |
| 08月 | - | 团队招新 / 方向介绍 |
| 07月 | - | 暑期训练营 / 知识总结 |
| 06月 | - | 团队成立 / 初始规划 |

---

## 核心技术专题分类

### AI 安全与大模型安全
- **对抗样本**：生成方法、防御机制、迁移攻击、物理世界对抗
- **提示词注入**：越狱技术、上下文窃取、指令覆盖、防御绕过
- **模型窃取**：API 侧信道、模型提取攻击、水印验证、知识产权保护
- **数据投毒**：训练集污染、后门植入、清洗检测、鲁棒训练
- **大模型红队**：RLHF 攻击、多模态注入、Agent 劫持、评测基准

> 关联页面：[[0x6270-security-team-wechat-archive-202203-202304]]（含大模型安全专题） | [[0xfafu-security-team-wechat-archive-202010-202112]]（AI安全起步期） | [[102-network-security-lab-wechat-archive-202102-202203]]（AI安全实战）

### 红蓝对抗与实战攻防
- **HVV 护网行动**：威胁情报汇总、应急响应、溯源取证、蓝队建设
- **红队实战**：初始访问、权限维持、横向移动、数据窃取、痕迹清理
- **C2 框架**：Cobalt Strike、Sliver、Mythic、自研 C2 开发
- **免杀对抗**：Shellcode 加载、内存注入、系统调用、EDR 绕过
- **内网渗透**：域控制、Kerberos 委派、ACL 攻击、证书滥用

> 关联页面：[[0x6270-security-team-wechat-archive-202203-202304]]（Shiro RCE 内网渗透、Log4j2 复现、安服实战） | [[226-security-team-wechat-archive-201805-202103]]（Webug 靶场、社区运营）

### 漏洞研究与代码审计
- **CVE 深度分析**：根因分析、利用链构造、补丁对比、变种挖掘
- **组件漏洞**：WebLogic、Struts2、Fastjson、Shiro、Log4j2、Spring 系列
- **CMS/框架漏洞**：ThinkPHP、ECShop、zzzphp、zzzcms、CmsEasy
- **二进制漏洞**：堆利用、UAF、类型混淆、竞态条件、内核提权
- **0day 跟踪**：在野利用、威胁狩猎、缓解措施、检测规则

> 关联页面：[[cmseasy-7.3.8-code-audit]] | [[ecshop-414-sql-injection-analysis]] | [[zzzphp-cve-2021-32605-rce]] | [[zzzphp-sql-injection-analysis]] | [[zzzcms-v1.7.5-audit]] | [[h2-console-jndi注入rce利用]] | [[spring-boot-actuator配置不当rce利用]] | [[spring-boot-devtools-deserialization-rce]] | [[spring-cloud-config目录穿越漏洞]] | [[tctf-2021-1linephp-zip-include]] | [[tctf-2021-worldcup-xss-go-ssti]]

### CTF 竞赛与技能提升
- **Crypto**：RSA 攻击、格密码、侧信道、密码学协议分析
- **Pwn/Reverse**：堆利用、ROP/JOP、虚拟机逆向、固件分析
- **Web**：SQLi、XSS、SSRF、反序列化、模板注入、逻辑漏洞
- **Misc/Forensics**：流量分析、隐写术、取证溯源、区块链安全
- **AWD/Attack-Defense**：服务加固、流量监控、自动化打击、得分策略

> 关联页面：[[0w1club-ctf-crypto-writeup-easyrsa-t9]] | [[0w1club-ctf-misc-writeup-steganography-traffic-analysis]] | [[0w1club-ctf-web-writeup-hash-extension-rsa]] | [[0w1club-ctf-web-writeup-jwt-sqli-brute]] | [[0w1club-ctf-writeup-2019]] | [[0w1club-first-ctf-writeup-2018]] | [[diwuzhijian-2020-web-writeup]] | [[fafu01-ciscn-online-writeup]] | [[meituan-ctf-2021-crypto-writeup]] | [[mtctf-2021-crypto-writeup]] | [[mtctf-2021-web-writeup]] | [[vulnhub-sunset-decoy-ctf-writeup]]

### 训练营与人才培养
- **萌新培养体系**：Web 注入、栈溢出/ROP、Wireshark/ARP 中间人、逆向入门
- **铁三训练营**：知识总结征稿、社区共建、CISP 衔接、就业通道
- **积分制管理**：培训/比赛/宣传/博客四维度、奖品兑换体系
- **博客建设与征稿**：投稿激励、内容共建、技术沉淀

> 关联页面：[[0w1club-week10-web-injection-training]] | [[0w1club-week7-stack-overflow-rop-training]] | [[0w1club-week8-wireshark-arp-mitm-training]] | [[0w1club-tiesan-training-camp]] | [[0w1club-wechat-archive-201707-201903]] | [[0w1club-wechat-archive-201908-202207]]

---

## 高频标签云

`AI安全` `大模型安全` `对抗样本` `提示词注入` `模型窃取` `数据投毒` `红队测试` `CTF` `漏洞分析` `代码审计` `内网渗透` `免杀技术` `C2框架` `HVV` `威胁情报` `应急响应` `供应链安全` `零日漏洞` `逆向工程` `二进制利用` `Web安全` `密码学` `隐写术` `流量分析` `模糊测试` `社区运营` `人才培养` `知识星球` `招聘` `XSS` `Office宏` `DLL注入` `代码注入` `跨环境攻击` `入门对比`

---

## 相关资源导航

| 资源类型 | 说明 |
|----------|------|
| **微信公众号** | 3072安全团队（历史文章阅读入口） |
| **知识星球** | 团队深度技术分享、漏洞预警、工具发布 |
| **微信交流群** | 面向粉丝与星球用户的技术讨论社群 |
| **GitHub/码云** | 团队开源工具、PoC 脚本、训练靶场 |
| **CTFtime** | 团队战队参赛记录与 Writeup 链接 |

---

## 维护说明

- 本索引基于公开微信文章编制，如有遗漏或误差，欢迎补正
- 文章标题、日期以公众号历史消息为准
- 专题分类随技术演进动态调整
- 交叉引用页面（`[[wikilink]]`）均为本知识库现有条目

> **最后更新**：2023-01-31  
> **维护者**：数字知识库策展人  
> **数据来源**：3072安全团队微信公众号历史消息

## 来源

- [3072-201906-202301_24](../sources/3072-201906-202301_24.md)
