---
title: 301在路上安全快报第86期：万豪数据泄露、Verily隐私质询、Zeus Sphinx疫情钓鱼、丰田车载漏洞、Edge密码监控、.COM涨价、TLS弃用推迟、AMD
  GPU文件被窃
description: 301在路上微信公众号2020年4月7日发布的第86期安全快报，汇总万豪520万客户数据泄露、美参议员质询Verily新冠筛查隐私、Zeus
  Sphinx借疫情传播银行木马、丰田雷克萨斯车载系统漏洞、微软Edge新增密码监控功能、.COM域名批发价年涨7%、微软因疫情推迟TLS 1.0/1.1弃用、AMD
  GPU核心文件被窃等八大安全热点事件。
category: ai-security
tags:
- 301在路上
- 安全快报
- 数据泄露
- 新冠疫情
- 钓鱼攻击
- 车联网安全
- 浏览器安全
- 域名安全
- TLS
- 硬件安全
- 2020年
- 4月
date: 2020-04-07
updated: '2026-11-24'
---

## 万豪国际再曝大规模客户数据泄露 520 万用户受影响

万豪国际（Marriott）于 2020 年 3 月 31 日披露旗下连锁酒店发生又一起客户数据泄露事件。事件发生于 2020 年 1 月中旬，至 2 月下旬才被发现，涉及两名员工的登录凭据被滥用，导致 **520 万客户信息泄露**。泄露字段包括性别、生日、单位、会员账户积分、电话、邮件、邮寄地址及姓名等，暂未发现驾照号、银行卡信息、PIN 码或护照信息外泄。万豪已封堵漏洞，并将为受影响客户提供个人信息监控服务。

> **背景关联**：这并非万豪首次大规模失陷。2019 年初其喜达屋预订系统泄露多达 3.83 亿客户信息，含 500 万未加密护照号。此类连锁酒店数据泄露凸显酒店行业在**供应链安全**与**内部威胁**管控上的系统性短板。
> - [[privacy-data-leakage-blackmarket-analysis]] 隐私泄露黑产链条分析
> - [[insider-threat-courier-waybill-data-leakage]] 内部威胁：中信银行快递单数据泄露案例
> - [[real-name-authentication-privacy-crisis-2015]] 实名认证漏洞引发的隐私危机复盘

## 美国参议员联名质询 Verily 新冠筛查网站隐私合规

新泽西州参议员 Robert Menendez、加州参议员 Kamala Harris 等五位民主党参议员致信 Alphabet 旗下生命科学部门 Verily CEO Andy Conrad，就其上线两周的新冠筛查网站提出隐私担忧。该网站允许用户自测是否需要前往检测站，参议员要求 Verily 在 4 月 6 日前回复数据收集范围、共享对象、保留期限及合规保障等关键问题。

> **疫情背景下的隐私合规**：全球抗疫催生大量健康码、追踪应用，数据合规成为监管焦点。Verily 案例折射出**公共卫生数据收集与个人隐私保护**的张力。
> - [[cisa-ncsc-joint-alert-covid19-2020]] 美英联合预警：新冠主题网络攻击与隐私风险
> - [[remote-work-security-covid19-20200210]] 疫情期远程办公安全威胁全景
> - [[zoom-security-incidents-2020]] Zoom 连环安全事件与隐私争议
> - [[360-fenghuo-lab-fake-loan-app-fraud-analysis]] 360烽火实验室：疫情期假冒借贷APP诈骗分析

## Zeus Sphinx 银行木马借「COVID-19 付款」诱饵定向攻击英语国家

IBM 与 FireEye 发现针对美国、加拿大、澳大利亚的钓鱼活动：邮件主题为「COVID-19付款」，附件为受密码保护的 Word 文档「COVID 19救济金」，诱导用户启用宏下载 **Zeus Sphinx** 银行木马。同期 FireEye 还捕获针对金融服务从业者的「企业内部补助金和贷款指南」钓鱼邮件，窃取 Microsoft 账户凭据。

> **勒索软件与银行木马的疫情变种**：攻击者利用公众对疫情补贴的渴望实施社工钓鱼，Zeus Sphinx 作为经典银行木马家族持续进化。
> - [[anubis-banking-trojan-maas-ecosystem]] Anubis 银行木马 MaaS 生态深度解析
> - [[ginp-android-banking-malware-analysis]] Ginp Android 银行木马演进与覆盖攻击技术
> - [[nemty-ransomware-technical-analysis]] Nemty 勒索病毒 RaaS 模式与 RDP 爆破传播
> - [[wannaren-ransomware-analysis]] WannaRen 勒索病毒溯源与 360 解密大师应急响应
> - [[360-security-awareness-ransomware]] 勒索病毒家族演进、传播向量与防御体系

## 丰田雷克萨斯车载 AVN 系统曝蓝牙与诊断功能漏洞 可远程攻击 CAN 总线

基恩安全实验室研究人员在 2017 款雷克萨斯 NX300 的 AVN（音频、视觉和导航）系统中发现安全缺陷，该系统亦用于 LS、ES 等车型。攻击者可利用蓝牙和车辆诊断接口破坏 AVN 及内部 CAN 网络、电子控制单元（ECU）。丰田已在生产线修复并为在售车辆推送 OTA 更新。

> **车联网安全攻击面持续扩大**：智能座舱、V2X 通信引入大量无线接口，蓝牙、诊断端口、远程信息处理（T-Box）均成入口。
> - [[automotive-security-fundamentals]] 车联网安全基础：ENISA 报告、V2X 威胁建模、UN R155/ISO 21434 合规
> - [[360-automotive-security-strategy]] 360 智能网联汽车安全年度报告与「新盔甲」方案
> - [[mercedes-benz-360-partnership-2019]] 梅赛德斯-奔驰与 360 Sky-Go 团队协作修复 19 个车载漏洞
> - [[mercedes-benz-mbux-vulnerabilities-2021]] 奔驰 MBUX 系统 5 个 RCE 漏洞详情
> - [[5g-mobile-communication-security-challenges]] 5G 时代关键基础设施与车联网融合安全挑战

## 微软 Edge 新增「密码监控」功能 暗网凭证泄露实时预警

微软宣布 Edge 浏览器将推出 **密码监控器**：若用户通过自动填充保存的凭证在暗网被检测到泄露，将实时弹窗警告。旨在缓解用户跨站复用密码导致的「凭证填充」攻击风险。功能将在未来几个月通过内部渠道逐步上线。

> **浏览器层面的身份保护**：Edge 跟进 Chrome、Firefox 等引入泄露预警，体现浏览器厂商从「存储管理」向「主动防御」转型。
> - [[360-security-guard-lateral-movement-protection]] 360安全卫士横向渗透防护：内网凭证窃取与横向移动阻断
> - [[badusb-hid-attack-arduino-leonardo]] BadUSB 物理社工攻击与凭证窃取实战
> - [[360-local-security-brain]] 360本地安全大脑：全视之眼 0day 雷达与自动化响应

## ICANN 批准 .COM 域名批发价未来四年每年涨 7% 至 2024 年达 10.29 美元

ICANN 通过 Verisign 的 .COM 注册协议修订，允许其自 2021 年起每年上调 7% 批发价（现价 7.85 美元），四年后将达 10.29 美元。Verisign 将获数十亿美元额外净利润，ICANN 获 2000 万美元。尽管 95% 的 9000 条公众意见反对涨价，ICANN 仍维持原决议。

> **域名基础设施定价权争议**：.COM 作为核心互联网资源，价格上调将传导至终端用户，引发注册商、注册局、ICANN 多方博弈，折射**关键互联网资源治理**的利益分配难题。

## 微软因新冠疫情推迟 TLS 1.0/1.1 弃用时间表

原计划 2020 上半年默认禁用 TLS 1.0/1.1，现调整为：
- **新版 Edge (Chromium)**：不早于 Edge 84（2020 年 7 月）禁用
- **IE 11 及旧版 Edge (EdgeHTML)**：自 2020 年 9 月 8 日起默认禁用

微软称调整旨在减轻疫情期间组织维护旧系统的压力，给予更多迁移缓冲期。

> **协议降级与遗留系统风险**：TLS 1.0/1.1 存在 BEAST、POODLE 等已知弱点，延迟弃用虽缓解兼容性痛点，但也延长了中间人攻击、降级攻击的窗口期。
> - [[360-quake-jarm-tls-fingerprinting]] 360 Quake JARM TLS 指纹识别与 C2 溯源
> - [[cve-2020-5902-f5-big-ip-rce]] F5 BIG-IP TMUI 认证绕过 RCE 漏洞分析（涉及 TLS 协议栈解析差异）

## 黑客窃取 AMD GPU 核心设计文件 含 Navi 10/21 与 Xbox Series X 代号「Arden」

黑客声称窃取 AMD 多款 GPU 相关文件，含 Navi 10 架构、即将推出的 Navi 21 及代号「Arden」的 GPU 设计文件（用于微软 Xbox Series X）。黑客索价 5 万-10 万美元并称已收到出价。AMD 已启动外部专家调查并报警处理。

> **硬件知识产权与供应链安全**：芯片设计文件属于高价值商业机密，一旦泄露将导致竞争劣势、侧信道分析辅助攻击、仿冒芯片流入供应链等连锁风险。
> - [[360-unicorn-team-smart-lock-vulnerability-research]] 360 独角兽团队：智能门锁漏洞挖掘与供应链共治、芯片级侧信道/故障注入攻防
> - [[critical-infrastructure-cyber-attack-trends]] 关键基础设施网络攻击趋势：供应链投毒、硬件级植入、国家级 APT 溯源

## 往期精彩回顾

- [[daily-security-digest-20200410]] 第89期：Elasticsearch 数据擦除、BEC 攻击激增、FBI FISA 合规审计、MBR 恶意软件、BGP 劫持、Key Ring 泄露、Google 移动性报告、FCC 6GHz 频段
- [[daily-security-digest-20200420]] 第99期：德国政府钓鱼诈骗、Q1 DDoS 趋势、Cognizant 遭 Maze 勒索、Win10 补丁故障、接触者追踪数字鸿沟、伊朗 APT 数据泄露、Firefox 内存占用、PoetRAT 攻击 SCADA
- [[daily-security-digest-20200426]] 核心动态：Facebook 剑桥分析案和解、工信部推进 IPv6 改造、WhatsApp 起诉 NSO Group、Sophos XG 零日在野利用、NIST 物联网挑战赛、任天堂账号泄露、Skype 钓鱼、Win10 补丁蓝屏

---

> **来源**：301在路上微信公众号「快报⁸⁶」原文归档  
> **归档时间**：2020-04-07  
> **知识库交叉引用**：本页已关联隐私泄露、疫情网络安全、银行木马、车联网安全、浏览器防御、域名治理、TLS 协议演进、硬件供应链安全等核心知识页面，形成可检索、可演进的结构化情报节点。

## 来源

- [360数字安全-202001-202009_257](../sources/360数字安全-202001-202009_257.md)
