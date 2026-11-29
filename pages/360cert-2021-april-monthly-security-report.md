---
title: 360CERT 2021年4月网络安全月报
description: 360安全应急响应中心发布的2021年4月网络安全月报，汇总漏洞态势（30个漏洞含15个严重级）、安全事件（227起）、勒索病毒新增家族（QLocker等10个）、移动恶意软件地域分布（粤苏鲁前三）、重点漏洞复盘及APT攻击活动分析。
category: agent-engineering
tags:
- 360CERT
- 月报
- 2021年4月
- 漏洞态势
- 安全事件
- 勒索病毒
- 移动安全
- APT攻击
- 威胁情报
- 应急响应
date: 2021-05-01
updated: '2026-11-29'
---

## 概览

360CERT（360网络安全应急响应中心）发布《网络安全四月月报》，系统复盘2021年4月全球网络安全态势。报告涵盖**漏洞收录统计、安全事件分布、恶意程序趋势、攻击态势研判、重点漏洞深度复盘、重大安全事件追踪、勒索病毒关键词**七大核心板块，为安全运营与威胁情报生产提供月度实证基石。

> **核心指标速览**
> - **漏洞收录**：30个（严重15、高危10、中危5），主导类型为代码/命令执行、提权、文件读取、XXE
> - **安全事件**：227起，热点聚焦数据泄露、恶意程序、网络攻击，波及IT服务、政府、制造、教育、金融、交通等行业
> - **勒索新增**：QLocker、WhiteBlackGroup、Jormungand、Cring、Wintenzz、GEHENNALocker、RIP_Imao、Runsomware、Nocry、CryBaby 等10个活跃家族
> - **移动恶意软件Top3省份**：广东、山东、江苏——印证人口密集、经济发达、终端量大地区攻击面更广
> - **僵尸网络**：紫狐攻击趋势4月骤降至停止；驱动人生挖矿僵尸网络本月活跃度大增
> - **钓鱼邮件**：较3月下降，主因银行木马活跃度回落
> - **Web/数据库攻击**：显著上升，受攻防演练期间攻击队大量利用Web应用与数据库漏洞影响

---

## 漏洞态势分析

### 收录分级分布

| 等级 | 数量 | 占比 | 主要漏洞类型 |
|------|------|------|--------------|
| 严重 | 15 | 50% | 远程代码/命令执行、蠕虫级传播 |
| 高危 | 10 | 33% | 提权、认证绕过、XXE |
| 中危 | 5 | 17% | 信息泄露、拒绝服务等 |

### 重点受影响组件

- **Microsoft Exchange Server**（多个蠕虫级RCE，ProxyLogon 后续）
- **Pulse Connect Secure** (CVE-2021-22893)
- **Google Chrome**（多个 RCE）
- **Windows Win32k** (CVE-2021-28310)
- **GitLab** (CVE-2021-22205)
- **Homebrew cask**（供应链投毒）
- **VMware Carbon Black Cloud Workload** (CVE-2021-21982)
- **Oracle WebLogic Server**（多个 RCE）
- **Apache OFBiz** (CVE-2021-29200 / CVE-2021-30128)
- **Cisco SD-WAN vManage**（多个严重漏洞）

> 详见下文「重点漏洞复盘」逐项技术细节。

---

## 安全事件态势

### 事件分类与行业分布

- **热点话题**：数据泄露、恶意程序、网络攻击
- **涉及知名组织**：Microsoft、Google、Facebook、LinkedIn、Twitter、华为等
- **重点行业**：IT服务业、政府机关及社会组织、制造业、教育业、金融业、交通运输业

### 典型事件溯源

| 事件 | 威胁主体/关键词 | 核心影响 | 关联页面 |
|------|----------------|----------|----------|
| 海莲花 APT 伪装定向攻击 | APT-C-00 / OceanLotus | 间谍窃密、长期潜伏 | [[360-security-brain-ai-cloud-threat-intelligence]] |
| 伊朗 APT34 更新武器库攻击 | APT34 / OilRig | 中东定向攻击、工具链迭代 | [[360-security-brain-ai-cloud-threat-intelligence]] |
| Facebook 拦截巴勒斯坦黑客攻击 | 威胁狩猎、账号劫持 | 社交平台防御实战 | — |
| REvil 窃取苹果产品蓝图勒索 | REvil、供应链勒索 | 7000万美元索赎、Quanta供应链 | [[2021-revil-kaseya-vsa-supply-chain-attack]]、[[supply-chain-attack-fundamentals]] |
| Facebook 5.33亿用户数据泄露 | 数据泄露、爬虫滥用 | 全球用户隐私风险 | — |
| 针对安全研究人员的网络攻击 | 供应链、社会工程学 | 研究员设备失陷 | [[supply-chain-attack-fundamentals]] |
| 伊朗核电站遭网络攻击 | 关键基础设施、物理后果 | 纳设施离心机受损 | [[critical-infrastructure-protection-regulations-interpretation]] |
| macOS 0day 实战利用 | 零日、浏览器沙箱逃逸 | 苹果生态威胁上升 | [[360-alpha-lab-chrome-vulnerability-hunting-blackhat2021]] |
| PHP Composer 供应链漏洞 | 依赖混淆、广泛影响 | 开发者构建环境投毒 | [[supply-chain-attack-fundamentals]] |

---

## 恶意程序与勒索病毒趋势

### 全球新增活跃勒索家族（10个）

| 家族 | 特征 / 典型事件 |
|------|-----------------|
| **QLocker** | 专攻 QNAS NAS 设备，5天勒索 26万美元 |
| WhiteBlackGroup | 新兴 RaaS 分支 |
| Jormungand | 北欧神话命名，多语言勒索信 |
| Cring | 利用 FortiGate/VPN 漏洞入网 |
| Wintenzz | Windows 定向加密 |
| GEHENNALocker | 地狱主题，心理施压 |
| RIP_Imao | 变种快、反取证强 |
| Runsomware | Go 语言编写、跨平台 |
| Nocry | 免费解密承诺实为诱饵 |
| CryBaby | 模仿 Cerber、高频变种 |

### 持续活跃主流家族（关键词 Top10）

Devos、Eking、Lockbit、Makop、Dragon、Solaso、Buran、globeimposter-alpha666qqz、globeimposter-alpha865qqz、globeimposter

> 360反勒索服务累计接收上万求助，**LockBit 2.0**、**Makop**、**Buran** 等家族在实战防御中高频出现，详见 [[360-local-security-brain]] PrintNightmare 与 LockBit 2.0 检测溯源实录。

### 移动恶意软件地域分布 Top10

1. 广东
2. 山东
3. 江苏
4. 河南
5. 浙江
6. 四川
7. 河北
8. 湖北
9. 福建
10. 辽宁

**规律**：人口聚集度、经济发达程度、移动终端保有量三指标高度正相关，印证「攻击面随数字化资产密度扩大」规律。

---

## 攻击态势研判

### 僵尸网络动态

| 僵尸网络 | 4月趋势 | 核心载荷 | 备注 |
|----------|---------|----------|------|
| **紫狐** | 骤降→4月15日左右停止 | XMRig 挖矿、提权、横向移动 | 大型挖矿僵尸网络，疑似运营方主动收网 |
| **驱动人生** | 大幅上升 | 驱动程序签名滥用、内核级持久化 | 供应链劫持合法签名驱动，规避EDR |

### 钓鱼邮件趋势

- **整体下降**：较3月回落
- **主因**：银行木马（如 Trickbot、Emotet 衍生家族）活跃度下降，钓鱼诱饵随之减少

### Web应用与数据库攻击

- **显著上升**：攻防演练（HW/红蓝对抗）期间，攻击队大规模利用 Web RCE、SQL注入、反序列化等漏洞对防守方资产发起批量攻击
- **典型载荷**：Exchange ProxyLogon、GitLab RCE、WebLogic RCE、Apache OFBiz RCE 等

---

## 重点漏洞复盘

### Exchange Server 多个蠕虫级远程命令执行漏洞

- **CVE 关联**：CVE-2021-26855/26857/26858/27065 (ProxyLogon) 及 4月补丁新增 CVE
- **影响版本**：Exchange 2013/2016/2019 未打补丁版本
- **利用方式**：SSRF 绕过认证 → 任意文件写入 → RCE，无需交互，蠕虫级传播
- **在野利用**：APT 组织（海莲花、APT34、Hafnium 等）与勒索团伙并行利用
- **防御参考**：[[360-local-security-brain]] 0day免疫与微补丁实战、[[360-vulcan-team-vulnerability-research]] 核晶系统热补丁机制

### CVE-2021-22893 Pulse Connect Secure 远程代码执行

- **组件**：Pulse Connect Secure VPN 网关
- **根因**：SAML 认证处理逻辑缺陷，未认证攻击者可构造恶意 SAML 响应触发 RCE
- **影响**：企业远程接入网关失陷 → 内网横向移动跳板
- **修复**：升级至 9.1R11.4 / 9.0R3.4 及以上版本

### 多个 Chrome 远程代码执行漏洞

- **典型 CVE**：CVE-2021-21193、CVE-2021-21194 等
- **攻击面**：V8 引擎类型混淆、Blink 渲染器 UAF
- **利用链**：浏览器 RCE + 沙箱逃逸 → 完整利用链
- **研究进展**：[[360-alpha-lab-chrome-vulnerability-hunting-blackhat2021]] 基于漏洞模式匹配挖掘 24 个漏洞获 11 CVE；[[360-ie-sandbox-privilege-escalation-cve-2021-1648]] IE 沙箱提权入围 Pwnie Awards

### CVE-2021-28310 Win32k 特权提升

- **组件**：Windows 内核驱动 win32kfull.sys / win32kbase.sys
- **类型**：Use-After-Free / 类型混淆
- **影响**：低权限用户提升至 SYSTEM，配合浏览器 RCE 形成完整利用链
- **补丁**：2021年4月补丁周二修复

### CVE-2021-22205 GitLab 远程代码执行

- **根因**：ExifTool 处理 DjVu 文件时命令注入
- **攻击向量**：未认证上传恶意图片 → 任意命令执行
- **影响版本**：11.9 ≤ GitLab < 13.8.8 / 13.9.6 / 13.10.3
- **在野利用**：大规模互联网扫描、币安智能链节点挖矿投毒

### Homebrew cask 恶意软件包投毒

- **事件性质**：供应链投毒
- **手法**：攻击者提交恶意 cask 定义，篡改下载 URL 指向恶意二进制
- **影响**：macOS 开发者通过 `brew install` 直接植入后门
- **关联分析**：[[supply-chain-attack-fundamentals]] npm/RubyGems/PyPI 多生态供应链攻击对比

### CVE-2021-21982 VMware Carbon Black Cloud Workload 认证绕过

- **组件**：VMware Carbon Black Cloud Workload (CBCW)
- **漏洞**：API 端点鉴权逻辑缺陷，攻击者可绕过认证执行管理操作
- **后果**：端点防护策略篡改、传感器卸载、威胁隐匿

### Oracle WebLogic Server 多个远程代码执行

- **CVE**：CVE-2021-2109 等（4月 CPU 修复）
- **攻击面**：T3/IIOP 协议反序列化、控制台组件
- **历史背景**：WebLogic 长期为 APT 与挖矿僵尸网络首选入口

### CVE-2021-29200 / CVE-2021-30128 Apache OFBiz 远程代码执行

- **根因**：Groovy 模板注解处理不当导致 RCE
- **影响**：ERP/电商系统核心业务中断、数据窃取

### Cisco SD-WAN vManage 多个严重漏洞

- **组件**：vManage 管理平面
- **类型**：认证绕过、命令注入、文件读取
- **影响**：SD-WAN 控制平面失陷 → 全网流量劫持、策略篡改

---

## 重大安全事件深度追踪

### APT 组织活动画像

| 组织 | 别名 | 4月核心动作 | 典型 TTPs |
|------|------|-------------|-----------|
| **海莲花** | APT-C-00, OceanLotus, APT32 | 伪装成越南政府文档、新冠疫情诱饵投递 Cobalt Strike | 多阶段加载器、内存执行、域前置 C2 |
| **APT34** | OilRig, Helix Kitten | 更新工具集（新版 PowerShell/Go 后门），针对中东电信、政府 | DNS 隧道、合法云服务滥用 (GitHub/GDrive) |

> 360安全大脑持续跟踪 40+ 境外 APT 组织，详见 [[360-security-brain-ai-cloud-threat-intelligence]]、[[defend-forward-threat-intelligence-sharing-strategy]]。

### 数据泄露与供应链事件

- **Facebook 5.33亿用户数据**：源于 2019 年联系人导入功能爬虫滥用，数据在黑市免费流通，引发监管追责
- **REvil 勒索苹果供应链 Quanta**：窃取 MacBook 设计图纸，索赎 5000 万美元后升级至 7000 万美元，苹果拒付后数据分批泄露
- **PHP Composer 依赖混淆**：内网私有包名被公共仓库注册同名恶意包，开发者构建时拉取恶意代码，影响全球 PHP 项目

### 关键基础设施攻击

- **伊朗纳坦兹核设施**：疑似以色列情报机构发动，物理离心机受损，属「网-物」融合攻击
- **启示**：OT 安全需「业安融合」，详见 [[360-industrial-internet-security-brain]] Colonial Pipeline 复盘与 IT/OT 融合防御体系

### 终端零日利用

- **macOS 0day 实战**：Safari/WebKit 链 + 内核提权，针对性攻击访问特定网站的目标人群
- **趋势**：非 Windows 平台零日价值攀升，苹果/谷歌/微软赏金计划同步提高

---

## 勒索病毒防御体系建设指引

### 反勒索服务实战数据

- **累计求助**：上万次
- **主流家族覆盖**：LockBit 2.0、Makop、Buran、GlobeImposter 变种、Devos/Eking 等
- **核心能力**：
  1. **本地安全大脑** 部署：EDR/NDR/XDR 三位一体，Sysmon 事件关联（WriteFile/RegSetValue/LoadImage）精准捕获加密行为
  2. **微补丁/热补丁**：0day 披露当天下发内核级免疫（[[360-vulcan-team-vulnerability-research]] 核晶系统）
  3. **勒索诱捕**：蜜罐/蜜标/云蜜标自适应部署，溯源攻击源 IP 与工具链
  4. **应急响应**：7×24 小时安服团队现场/远程处置，卷影恢复、密钥谈判、证据固化

### 企业防御检查清单（摘自月报建议）

- [ ] 资产梳理：全网资产入库，暴露面收敛（RDP/VPN/Exchange/VPN 网关）
- [ ] 补丁管理：严重/高危漏洞 72 小时闭环，重点覆盖本月 10 大漏洞
- [ ] 终端加固：EDR 全覆盖，开启防篡改、反勒索模块
- [ ] 网络分段：零信任/ZTNA 落地，关键业务微隔离（[[360-connect-cloud-ecosystem-strategy]]）
- [ ] 备份演练：3-2-1 备份策略，季度实战恢复演练
- [ ] 情报订阅：接入 360 威胁情报/IOC/IP 信誉库，SOAR 自动化封禁
- [ ] 人员演练：钓鱼邮件模拟、红蓝对抗常态化（[[360-cybersecurity-competition-platform]]）

---

## 交叉引用与知识图谱延伸

| 维度 | 关联页面 | 说明 |
|------|----------|------|
| **月报系列** | [[360cert-2021-august-monthly-security-report]]、[[cybersecurity-monthly-report-wechat-archive]] | 2021年8月报、2020年6月报对比研判 |
| **漏洞研究** | [[360-alpha-lab-chrome-vulnerability-hunting-blackhat2021]]、[[360-bingblade-lab-hyperv-mobiusband-blackhat2021]]、[[360-ie-sandbox-privilege-escalation-cve-2021-1648]]、[[360-vulcan-team-vulnerability-research]] | 360 实验室同期漏洞挖掘成果 |
| **勒索防御** | [[360-local-security-brain]]、[[360-security-awareness-ransomware]] | 本地安全大脑实战检测、勒索APT化趋势复盘 |
| **APT 溯源** | [[360-security-brain-ai-cloud-threat-intelligence]]、[[defend-forward-threat-intelligence-sharing-strategy]] | 威胁情报云与向前防御战略 |
| **供应链安全** | [[supply-chain-attack-fundamentals]]、[[2021-revil-kaseya-vsa-supply-chain-attack]] | 九大典型供应链攻击案例库 |
| **工控/关基** | [[360-industrial-internet-security-brain]]、[[critical-infrastructure-protection-regulations-interpretation]] | IT/OT融合防御与条例解读 |
| **人才/靶场** | [[360-cybersecurity-competition-platform]]、[[isc-2021-cyber-range-forum]] | 实战化人才培养与靶场体系 |
| **生态合作** | [[360-security-brain-alliance]]、[[360-gov-enterprise-ecological-partner-conference-2021]] | 安全大脑联盟与同路人计划 |

---

## 附录：报告获取方式

- **PDF 下载**：`http://certdl.qihucdn.com/cert-public-file/【360CERT】网络安全四月月报.pdf`
- **原文链接**：360CERT 微信公众号历史消息（2021年5月发布）
- **归档索引**：[[360-cert-wechat-archive-201408-202303]] 含 2021 年全年月报条目

---

> **策展注记**：本页面基于 360CERT 官方月报原文结构化沉淀，保留全部技术指标、CVE 编号、家族名称、地域分布等一手数据，并建立与既有漏洞研究、威胁情报、勒索防御、供应链安全、工控关基等知识页面的双向链接，形成「月报-专题-实战」三层知识图谱，支撑安全运营复盘、威胁狩猎假设生成、红蓝对抗规则制定等场景复用。

## 来源

- [360数字安全-202009-202112_228](../sources/360数字安全-202009-202112_228.md)
