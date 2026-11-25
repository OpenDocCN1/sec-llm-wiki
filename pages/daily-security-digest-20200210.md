---
title: 360安全快报 2020-02-10
description: 360安全快报2020年2月10日刊，涵盖中央网信办疫情个人信息保护通知、WHO面临网络攻击、美空军区块链合作、Android蓝牙漏洞CVE-2020-0022、Wacom隐私追踪、RobbinHood勒索软件利用技嘉驱动、人为错误导致90%数据泄露、屏幕亮度隐蔽通道等核心安全资讯。
category: ai-security
tags:
- 360安全快报
- 每日安全看点
- 疫情网络安全
- 个人信息保护
- WHO网络攻击
- 区块链安全
- Android漏洞
- CVE-2020-0022
- 蓝牙安全
- 隐私追踪
- 勒索软件
- RobbinHood
- 技嘉驱动漏洞
- 数据泄露
- 人为错误
- 隐蔽通道
- 屏幕亮度攻击
- 2020年2月
date: 2020-02-10
updated: '2026-11-26'
---

## 概述

本期 **360安全快报**（第58期）发布于 2020 年 2 月 10 日，正值新冠疫情暴发初期，全国大规模启动远程办公与在线教育。快报聚焦 **疫情背景下的个人信息保护合规**、**国际组织面临的网络威胁**、**新兴技术安全应用**、**移动端关键漏洞**、**供应链攻击利用合法驱动**、**数据泄露成因分析** 及 **物理侧信道新型攻击** 八大核心议题，体现了疫情期网络安全威胁的多样化与复杂化趋势。

> **关联专题**：疫情期间远程办公/教育安全实战建议详见 [[remote-work-security-covid19-20200210]]；360 百城战疫公益行动全景详见 [[360-hundred-cities-anti-epidemic]]。

---

## 核心资讯

### 中央网信办发布疫情个人信息保护通知

**来源**：中央网络安全和信息化委员会办公室  
**日期**：2020-02-09

通知明确 **疫情防控收集的个人信息不得用于其他用途**，任何单位和个人未经同意不得公开姓名、身份证号、电话、家庭住址等敏感信息（因联防联控且经脱敏处理除外）。收集机构需承担安全保护主体责任，采取严格管理与技术防护措施，防止信息被窃取、泄露。除卫生部门依法授权外，禁止借疫情防控名义未经同意收集个人信息。

**核心合规要点**：
- **目的限制**：仅限疫情防控、疾病防治使用
- **最小化收集**：非授权机构不得收集
- **安全保护义务**：收集方承担主体责任
- **脱敏公开**：联防联控需求下需脱敏处理
- **禁止挪用**：严禁用于商业推广、舆论管控等非防疫目的

**关联知识**：
- [[contact-tracing-app-privacy-risks]] — 接触者追踪应用隐私风险与合规基线
- [[privacy-data-leakage-blackmarket-analysis]] — 隐私泄露黑产链条与三方协同治理框架
- [[cybersecurity-review-measures-interpretation]] — 网络安全审查办法与关键信息基础设施保护
- [[china-cryptography-law-2019]] — 密码法对个人信息保护的支撑作用

---

### 世界卫生组织（WHO）面临大规模网络攻击与虚假信息攻势

**来源**：外媒综合报道  
**背景**：新型冠状病毒全球蔓延期间

WHO 除协调全球抗疫外，还需应对 **多源网络威胁**：
- **针对性网络攻击**：黑客组织利用疫情诱饵发起定向钓鱼、恶意软件投递
- **虚假信息泛滥**：伪造 WHO 名义传播谣言制造恐慌，社交平台治理效果有限
- **数字威胁升级**：攻击手法结合社会工程学，利用公众对疫情信息的焦虑心理

**威胁情报关联**：
- [[covid19-pandemic-fraud-schemes]] — 疫情主题 APT 定向攻击与分级防护方案
- [[social-engineering-attack-techniques]] — 社会工程学攻击手法全景库（含疫情诱饵 BEC、钓鱼页面、即时通讯冒充等 11 大场景）
- [[hawkeye-keylogger-covid19-shipping-phishing]] — 360安全大脑首拦截疫情主题钓鱼投递 HawkEye Keylogger 攻击链溯源
- [[pandemic-telecom-fraud-schemes]] — 疫情期电信网络诈骗核心类型与防范知识库

---

### 美国空军与区块链公司 Fluree 合作保障数据共享安全

**来源**：外媒报道  
**合作方**：Fluree（区块链数据管理初创公司）

美空军采用 Fluree 去中心化数据库实现 **军方内部及盟国间的安全、快速信息共享**，核心能力：
- **数据溯源**：追踪信息录入来源与访问权限变更
- **完整性验证**：快速确认数据库中任意记录的真实性与未篡改状态
- **跨域协作**：支撑美军各部门及海外盟军的安全数据互操作

**技术启示**：区块链在 **关键基础设施数据确权、审计溯源、多方可信协作** 场景的落地潜力。

**关联知识**：
- [[blockchain-security-fundamentals]] — 区块链安全基础与共识层/合约层/应用层威胁模型（待建立）
- [[critical-infrastructure-cyber-attack-trends]] — 关键基础设施攻击趋势与供应链投毒、IT/OT融合安全
- [[360-security-brain-ai-cloud-threat-intelligence]] — 360安全大脑威胁情报云与知识驱动决策

---

### Android 蓝牙组件关键漏洞 CVE-2020-0022

**来源**：外媒报道，德国 ERNW 研究团队发现，Google 2 月修复

**漏洞详情**：
- **编号**：CVE-2020-0022
- **影响版本**：Android 8.0/9.0 经确认可利用，早期版本疑似受影响
- **攻击向量**：**零交互**（无需用户干预），攻击者可在蓝牙范围内远程触发
- **潜在后果**：任意代码执行、构建 **蓝牙蠕虫** 实现自我传播
- **修复状态**：Google 已在 2 月安全补丁中修复

**技术关联**：
- [[knob-bluetooth-bredr-key-negotiation-vulnerability]] — KNOB 攻击（CVE-2019-9506）强制降级蓝牙加密熵至 1 字节
- [[kr00k-wifi-vulnerability-analysis]] — Kr00k (CVE-2019-15126) 导致数十亿 Wi-Fi 设备流量可被解密
- [[5g-mobile-communication-security-challenges]] — 5G/物联网时代无线协议栈攻击面扩大
- [[iot-device-security-myth-ghost-lab]] — IoT 设备安全检测方法论与硬件/固件/协议三维攻击面

---

### Wacom 绘图板驱动隐私追踪：记录用户全量应用启停行为

**来源**：软件工程师 Robert Heaton 披露

**发现细节**：
- **数据范围**：用户打开/关闭的 **每个应用程序** 名称、时间戳
- **收集机制**：官方驱动程序内嵌 Google Analytics 埋点
- **隐私政策**：模糊措辞，用户安装时可选择拒绝（非强制同意）
- **风险定性**：超出驱动功能必要范围的行为画像采集，属于 **过度收集**、**缺乏透明度**

**合规参考**：
- [[personal-information-protection-law-compliance]] — 个人信息保护法合规要点与最小化原则（待建立）
- [[ai-security-offense-defense-overview]] — 生物识别/行为数据不可撤销性带来的系统性风险
- [[contact-tracing-app-privacy-risks]] — 敏感行为数据采集的合规边界

---

### RobbinHood 勒索软件利用技嘉合法驱动 GDRV.SYS 实现内核级防御绕过

**来源**：外媒技术分析

**攻击链复盘**：
1. **初始立足**：攻击者进入受害网络内部
2. **合法驱动滥用**：部署技嘉主板合法驱动 `GDRV.SYS`（存在已知漏洞）
3. **内核提权**：利用驱动漏洞获取 **内核访问权限**
4. **禁用强制签名**：临时关闭 Windows 驱动签名强制策略
5. **加载恶意驱动**：安装自研恶意内核驱动 `RBNL.SYS`
6. **终结安全软件**：通过恶意驱动关闭杀毒软件/EDR 进程
7. **执行加密**：释放 RobbinHood 勒索模块加密文件

**核心启示**：**带签名的合法易受攻击驱动** 成为高级威胁绕过内核防护的“通行证”，需建立 **驱动信誉库**、**内核回调监控**、**易受攻击驱动封锁** 机制。

**关联知识**：
- [[buran-ransomware-technical-analysis]] — Buran 勒索病毒 RDP 爆破+RSA/RC4混合加密+卷影删除完整链
- [[nemty-ransomware-technical-analysis]] — Nemty RaaS 模式与 RDP/EK 双传播链
- [[wannaren-ransomware-analysis]] — WannaRen 勒索病毒应急响应与匿影团伙溯源
- [[360-security-awareness-ransomware]] — 勒索病毒家族演进、传播向量、应急处置、防御体系全景
- [[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] — REvil/Sodinokibi 利用 Pulse Secure VPN (CVE-2019-11510) 定向攻击

---

### 英国 CybSafe 分析：2019 年 90% 数据泄露源于人为错误

**来源**：CybSafe 对英国信息专员办公室 (ICO) 数据分析

**关键数据**：
- **总计上报**：2,376 起网络违规事件
- **人为错误占比**：**90%**（较前两年 61%、87% 显著上升）
- **首因向量**：**网络钓鱼** 占 45%，为最大单一原因
- **趋势研判**：远程办公普及、社工手法精细化、员工安全意识滞后于威胁演进

**防范建议**：
- 持续开展 **实战化钓鱼演练** 与 **情境化安全意识培训**
- 部署 **邮件安全网关**、**反钓鱼浏览器插件**、**MFA 强制认证**
- 建立 **数据分级分类** 与 **最小权限访问控制**，降低单点失误影响面

**关联知识**：
- [[315-security-exposures]] — 360数字安全3·15大数据反诈专题：受害者画像、疫情诈骗话术、渠道分布
- [[360-2019-network-fraud-trend-report]] — 兼职刷单诈骗受害者第一人称自述与心理变化轨迹
- [[shuadan-fraud-evolution-analysis]] — 刷单诈骗三代话术演进与传销式裂变机制
- [[sha-zhu-pan-fraud-analysis]] — 杀猪盘博士生被骗 25.7 万全过程复盘与四阶段手法拆解

---

### 屏幕亮度调制隐蔽通道：物理隔离环境数据窃取新技术

**来源**：《黑客新闻》报道，以色列本·古里安大学 Mordechai Guri 博士团队研究

**技术原理**：
1. **前置条件**：目标主机已植入恶意软件（供应链/物理/远程投递）
2. **编码调制**：恶意代码将敏感数据编码为字节流，通过 **微调屏幕亮度**（人眼不可见幅度）进行光学调制
3. **信号接收**：攻击者利用 **摄像头**（监控/手机/无人机）录制屏幕画面
4. **解码还原**：图像处理算法提取亮度时序信号，还原数据

**攻击特征**：
- **无需网络/物理接触**：突破气隙网络隔离
- **隐蔽性极强**：用户正常工作时亦不可察觉
- **带宽受限**：适用于密钥、凭证、少量文本等高价值小数据

**防御对策**：
- 物理遮挡/屏幕隐私滤光片
- 关键区域禁用摄像头设备
- 亮度异常波动监测软件（研究阶段）
- 严格的供应链/终端准入管控防恶意代码植入

**关联知识**：
- [[ramsay-malware-airgap-framework]] — Ramsay 恶意框架“跳跃气隙”能力归因 Darkhotel (APT-C-06)
- [[darkhotel-apt-c-06-group-profile]] — Darkhotel 十余年演进、供应链劫持、双星 0day、WPAD 提权全画像
- [[apt-c-06-darkhotel-group-profile]] — APT-C-06 核心武器库与典型攻击战役
- [[critical-infrastructure-cyber-attack-trends]] — 物理隔离网络突破、震网病毒、奥林匹克行动内鬼投递案例

---

## 趋势研判与防御启示

| 维度 | 观测信号 | 防御建议 |
|------|----------|----------|
| **合规与隐私** | 疫情催生大规模个人信息收集，监管明确目的限制与安全责任 | 落实最小化收集、脱敏处理、存储加密、访问审计、定期清理 |
| **社会工程学** | 疫情主题成钓鱼/诈骗/APT 通用诱饵，成功率显著提升 | 情境化意识培训+技术拦截（邮件/网页/IM 多层防御） |
| **供应链攻击** | 合法驱动/软件更新/硬件固件成高级威胁载体 | 建立软件物料清单 (SBOM)、驱动信誉库、更新完整性验证 |
| **勒索软件进化** | 内核级绕过、双重勒索、RaaS 产业化、定向高价值目标 | 纵深防御：边界/终端/网络/数据/备份/应急六层闭环 |
| **侧信道/物理攻击** | 光学/声学/电磁/热学隐蔽通道突破气隙隔离 | 关键区域物理管控、TEMPEST 标准、异常信号监测 |
| **移动/物联网漏洞** | 零交互蓝牙/基带/Wi-Fi 漏洞影响数十亿设备 | 自动化补丁推送、协议栈加固、设备全生命周期管理 |

---

## 关联页面索引

### 疫情网络安全专题
- [[remote-work-security-covid19-20200210]] — 远程办公/教育安全八条实战建议与事件复盘
- [[360-hundred-cities-anti-epidemic]] — 360 百城战疫公益行动全景（疫点通、战疫号码通、巡天平台等）
- [[covid19-pandemic-fraud-schemes]] — 疫情主题 APT/钓鱼/诈骗分级防护方案
- [[pandemic-telecom-fraud-schemes]] — 防疫用品虚假销售/虚假贷款/杀猪盘核心手法库
- [[pandemic-fraud-fake-epidemic-supplies]] — 网站克隆/钓鱼链接分发/社交平台传播攻击链复盘
- [[pandemic-charity-donation-fraud]] — 慈善诈骗手法、核查渠道、法律责任依据

### 漏洞与威胁情报
- [[cve-2020-0796-smbghost-analysis]] — SMBv3 蠕虫漏洞 (CVE-2020-0796) 深度分析
- [[cve-2020-5902-f5-big-ip-rce]] — F5 BIG-IP TMUI RCE (CVE-2020-5902) 技术细节
- [[knob-bluetooth-bredr-key-negotiation-vulnerability]] — KNOB 蓝牙密钥协商攻击 (CVE-2019-9506)
- [[kr00k-wifi-vulnerability-analysis]] — Kr00k Wi-Fi 流量解密 (CVE-2019-15126)
- [[apt-c-06-darkhotel-group-profile]] — Darkhotel (APT-C-06) 组织全画像与双星 0day 攻击链
- [[thinmon-backdoor-framework-technical-analysis]] — Thinmon 后门框架技术分析（深信服 VPN 供应链劫持）

### 勒索软件与数据泄露
- [[360-security-awareness-ransomware]] — 勒索病毒家族演进、传播向量、应急处置、防御体系全景
- [[buran-ransomware-technical-analysis]] — Buran 勒索病毒技术分析与内容创作者 NAS 实战案例
- [[nemty-ransomware-technical-analysis]] — Nemty RaaS 模式与 RDP/EK 双传播链
- [[wannaren-ransomware-analysis]] — WannaRen 勒索病毒应急响应与匿影团伙溯源
- [[privacy-data-leakage-blackmarket-analysis]] — 全球数据泄露态势、黑产链条、三方协同治理框架

### 社会工程学与反诈
- [[social-engineering-attack-techniques]] — 11 大场景社会工程学攻击手法全景库
- [[315-security-exposures]] — 3·15 大数据反诈：受害者画像、疫情诈骗话术、渠道分布
- [[shuadan-fraud-evolution-analysis]] — 刷单诈骗三代话术演进与传销式裂变机制
- [[sha-zhu-pan-fraud-analysis]] — 杀猪盘博士生被骗全过程复盘与四阶段手法拆解

### 关键基础设施与物理安全
- [[critical-infrastructure-cyber-attack-trends]] — 关键基础设施攻击趋势：隐蔽化、国家级对抗、太空/5G 蔓延
- [[ramsay-malware-airgap-framework]] — Ramsay 跳跃气隙能力归因 Darkhotel
- [[satellite-communication-security-threats-analysis]] — 卫星通信三大安全隐患与 Comtech/BlockStream 实战利用

---

## 同期安全快报导航

- [[daily-security-digest-20200118]] — 360安全快报 2020-01-18（机场网站漏洞、IE 0day、Emotet、Google Play 广告欺诈等）
- [[daily-security-digest-20200214]] — 每日安全看点 2020-02-14（Android 逆向、angr 自动化利用、工信部涉疫风险提示、Safari RCE、Kraken 分布式暴破）
- [[daily-security-digest-20200217]] — 每日安全看点 2020-02-17（疫情钓鱼分析、开源十大漏洞、ARM ROP、云环境 SSRF 防御）
- [[daily-security-digest-20200224]] — 每日安全看点 2020-02-24（Android 厂商漏洞披露对比、APT TTPs 分析、Linux SUID 提权、手机定位追踪隐私）

---

## 小结

本期快报呈现 **疫情期网络威胁的立体图谱**：从 **政策合规**（个人信息保护通知）到 **实战攻防**（WHO 被攻击、RobbinHood 内核绕过、屏幕亮度隐蔽通道），从 **供应链风险**（合法驱动滥用、Wacom 过度采集）到 **人为因素**（90% 泄露源于错误、钓鱼占 45%）。防御侧需构建 **「合规为基、情报为眼、技术为盾、演练为刃、人员为本」** 的动态安全运营体系，重点补齐 **远程办公边界防护**、**供应链完整性验证**、**内核级威胁感知**、**物理侧信道监测** 等新型能力短板。

## 来源

- 360安全快报 2020-02-10 期微信公众号原文归档
- [360数字安全-202001-202009_431](../sources/360数字安全-202001-202009_431.md)
