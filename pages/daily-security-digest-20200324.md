---
title: 301在路上每日安全快报第74期：eBay/Amazon数据泄露、SMBv3蠕虫漏洞、CovidLock勒索软件、Turla APT新恶意软件、布尔诺医院网络攻击、FileTSAR取证工具、FUSE文件上传漏洞挖掘工具
description: 301在路上微信公众号2020年3月24日发布的第74期安全快报，汇总eBay/Amazon数百万用户数据泄露、SMBv3蠕虫漏洞(CVE-2020-0796)、CovidLock安卓勒索软件、Turla
  APT新恶意软件、布尔诺大学医院网络攻击、FileTSAR取证工具、FUSE文件上传漏洞挖掘工具等安全热点。
category: ai-security
tags:
- 301在路上
- 安全快报
- 数据泄露
- SMBv3
- CVE-2020-0796
- 勒索软件
- APT
- Turla
- 取证工具
- 文件上传漏洞
- 医疗网络安全
- COVID-19
date: 2020-03-24
updated: '2026-11-24'
---

## 概述

本期为 **301在路上** 微信公众号发布的第 74 期每日安全快报，发布日期为 2020 年 3 月 24 日。快报聚焦七大安全事件：跨境电商平台海量用户数据泄露、Windows SMBv3 协议蠕虫级漏洞、借新冠疫情传播的安卓勒索软件、俄罗斯关联 APT 组织 Turla 新恶意软件家族、捷克布尔诺大学医院遭网络攻击导致急诊手术推迟、普渡大学发布 FileTSAR 网络取证工具箱、韩国学者利用 FUSE 工具挖掘 23 款开源 Web 应用文件上传漏洞。此外附赠自由软件基金会 2019 年度自由软件奖获奖名单。

## eBay/Amazon 数百万欧洲用户数据泄露

- **事件规模**：研究人员发现一处配置错误的 Amazon AWS 数据库，暴露约 **800 万条记录**，涉及通过 Amazon、eBay、Shopify、PayPal、Stripe 等支付系统 API 收集的欧洲客户数据。
- **泄露字段**：姓名、送货地址、电子邮箱、电话号码、购买商品、付款信息、数千条 Amazon Marketplace Web Service (MWS) 查询记录、MWS 认证令牌、AWS 访问密钥 ID。
- **影响范围**：约半数记录来自英国，其余多为欧洲其他国家。由于单客户可能生成多条记录，受影响用户总数难以精确估算。
- **可能成因**：Comparitech 推测与提供跨境增值税分析服务的第三方公司有关。MWS API 可用于查询销售数据库，攻击者若获取认证令牌可进一步请求记录。
- **响应建议**：相关公司应立即轮换密码与密钥。Amazon 已于 2 月 8 日启动调查并推动关闭该数据库。

> 关联阅读：[[301-zai-lushang-wechat-archive-201508-202208]] 中 301在路上历史快报专题；[[privacy-data-leakage-blackmarket-analysis]] 关于数据泄露黑产链条分析。

## 自由软件基金会 2019 年度自由软件奖

- **社会公益项目奖**：**Let's Encrypt** 项目，旨在让每个网站都能启用加密。执行总监 Josh Aas 指出：“没有隐私就没有自由，确保 100% 加密与尊重隐私对自由健康的社会至关重要。”
- **自由软件进步奖**：**Jim Meyering**，知名自由软件程序员、维护者与作者。
- **杰出新自由软件贡献者奖**（新设）：**Clarissa Lima Borges**，巴西学生，参与多个 GNOME 应用可用性测试。

## FUSE 工具挖掘 23 款开源 Web 应用文件上传漏洞

- **发现**：韩国学者在 23 个开源 Web 应用（论坛、存储构建器、CMS）的文件上传机制中发现 **30 个漏洞**。
- **影响**：攻击者可利用文件上传表单植入恶意文件，实现代码执行、削弱安全配置或植入后门完全控制服务器。
- **工具**：**FUSE**——一种自动化渗透测试工具，专门检测 PHP 应用中的 **UFU（不受限制的文件上传）** 与 **UEFU（不受限制的可执行文件上传）** 漏洞。
- **测试时间**：2019 年 2 月。报告发布时部分项目已修复，但仍有项目未打补丁，潜在风险犹存。

> 关联技术：[[zzzphp-sql-injection-analysis]]、[[ecshop-414-sql-injection-analysis]] 等 CMS 漏洞审计案例；[[spring-boot-actuator配置不当rce利用]] 等框架层漏洞利用链。

## 捷克布尔诺大学医院遭网络攻击

- **时间**：COVID-19 爆发期间（2020 年 3 月中旬）。
- **后果**：医院被迫关闭整个 IT 网络，**推迟紧急手术**，急性患者转往圣安妮大学医院。儿童医院与妇产医院两个分院亦受影响。
- **攻击特征**：当地时间上午 5 点左右发起，广播系统循环播报“因网络安全，所有人员立即关闭计算机”。
- **响应**：捷克国家网络安全中心（NCSC）、捷克警察（NCOZ）及医院 IT 团队组成联合调查组，全力恢复网络运行。
- **关键地位**：该院是捷克最大的 COVID-19 检测实验室之一，检测能力是否受影响当时尚未明确。

> 关联背景：[[2020-chinc-360-medical-cybersecurity]] 医疗网络安全专题；[[360-medical-cybersecurity-new-normal-strategy]] 新常态下医疗安全建设；[[critical-infrastructure-cyber-attack-trends]] 关键基础设施攻击趋势。

## FileTSAR：普渡大学网络取证工具箱

- **全称**：File Selective Analysis and Reconstruction Toolkit (FileTSAR)。
- **功能**：捕获数据流，选择性重建文档、图像、电子邮件、VoIP 通话，辅助执法部门获取犯罪证据。
- **采用情况**：发布后全球 **100 余家执法机构** 申请获取该技术。

> 关联取证：[[007攻防实验室]] 流量分析与取证实战；[[0w1club-ctf-misc-writeup-steganography-traffic-analysis]] CTF 取证题目复盘。

## SMBv3 蠕虫漏洞 (CVE-2020-0796)

- **组件**：Windows 10 1903/1909 及对应版本 Windows Server 中的 **SMBv3 协议压缩功能**。
- **危害**：未经身份验证的攻击者可向 SMBv3 服务器发送特制数据包，实现 **远程代码执行 (RCE)**，具备蠕虫式传播潜力。
- **利用前置**：攻击者需配置恶意 SMBv3 服务器并诱导用户连接。
- **补丁状态**：微软在漏洞公告当天（补丁周二）**未发布修复补丁**，仅提供缓解措施。
- **缓解建议**：IT 管理员通过 PowerShell 禁用 SMBv3 压缩：
  ```powershell
  Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" -Name "DisableCompression" -Type DWord -Value 1 -Force
  ```

> 同期快报提及：[[daily-security-digest-20200316]] 已在 3 月 16 日期快报中介绍该漏洞分析；[[360-security-awareness-ransomware]] 勒索病毒防御体系中涉及 SMB 横向移动防护。

## Turla APT 组织新恶意软件家族

- **组织背景**：与俄罗斯关联的高级持续性威胁组织 **Turla**（又名 Snake、Uroburos），拥有庞大工具集并持续扩展。
- **时间线**：
  - 2019 年 9 月前：受害者被诱导安装 **Skipper** 恶意软件（最早见于 2017 年）。
  - 2019 年 9–11 月：恶意域名分发新型 **NetFlash** 下载器，释放二阶段后门 **PyFlash**。
- **PyFlash 特征**：
  - Turla **首个基于 Python 的后门**。
  - 使用 HTTP 与 C2 通信，接收 JSON 格式指令（下载文件、执行 Windows 命令、修改执行延迟）。
- **战术意义**：展示组织快速迭代工具链、规避检测的能力。

> 关联 APT 画像：[[apt-c-42-wellmess-magic-mouse]] 中提及 Turla 利用 HTTP 状态码隐蔽通信；[[golden-eagle-apt-c-34]] 另一俄语系 APT 组织画像；[[2019-apt-annual-review]] 2019 年 APT 趋势复盘。

## CovidLock 安卓勒索软件

- **伪装**：冒充“新冠疫情追踪器”诱导安装。
- **行为**：锁屏、修改设备密码（若无密码则自动设置）、索要 **100 美元等值 BTC** 赎金。
- **威胁**：拒付将窃取照片、联系人等敏感信息并部分泄露至网络。
- **背景**：疫情期移动端恶意软件激增典型案例，利用公众恐慌心理传播。

> 关联勒索软件演进：[[ransomware-history-30-year-evolution]] 全景复盘；[[wannaren-ransomware-analysis]] 同期 WannaRen 勒索病毒分析；[[360-security-awareness-ransomware]] 360 勒索病毒态势与防御。

## 交叉引用与延伸阅读

- **301在路上快报系列**：[[daily-security-digest-20200316]]、[[daily-security-digest-20200326]]、[[301-zai-lushang-wechat-archive-201508-202308]]
- **漏洞与威胁情报**：[[cve-digest-20200426]]、[[360-security-brain-ai-cloud-threat-intelligence]]、[[isc-2020-threat-intelligence-forum]]
- **医疗与关键基础设施安全**：[[2020-chinc-360-medical-cybersecurity]]、[[360-medical-federated-learning-security]]、[[critical-infrastructure-cyber-attack-trends]]
- **APT 组织画像**：[[apt-c-08-mobile-attack-analysis]]、[[lotus-blossom-apt-group]]、[[gamaredon-apt-ukraine-targeting]]
- **取证与工具**：[[007攻防实验室]]、[[cobalt-strike-team-server-quake-scanning]]、[[quake-search-syntax-usage-tips]]
- **勒索软件防御**：[[360-security-awareness-ransomware]]、[[nemty-ransomware-technical-analysis]]、[[buran-ransomware-technical-analysis]]
- **文件上传漏洞挖掘**：[[zzzcms-v1.7.5-audit]]、[[spring-cloud-config目录穿越漏洞]]、[[java-urlconnection-ssrf-protocol-bypass]]

---

> 本页面基于 301在路上微信公众号原文结构化沉淀，旨在构建可交叉引用的安全知识库条目。原文链接见文首描述。

## 来源

- [360数字安全-202001-202009_307](../sources/360数字安全-202001-202009_307.md)
