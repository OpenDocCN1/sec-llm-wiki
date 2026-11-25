---
title: 301在路上每日安全快报第57期：Jenkins漏洞致DDoS放大、燃气设施勒索软件攻击、Windows更新撤回、Titan密钥扩展、AdSense勒索、SafeDocs项目、FBI弱口令建议、Webroot威胁报告
description: 301在路上微信公众号2020年1月16日发布的第57期每日安全快报，汇总全球Jenkins服务器漏洞致DDoS放大攻击风险、美国天然气压缩设施遭勒索软件攻击关闭两天、微软撤回Windows
  10安全更新KB4524244、谷歌Titan安全密钥扩展至10国销售、AdSense广告主遭流量攻击勒索、BAE与DARPA合作SafeDocs恶意文档检测项目、FBI建议使用长密码短语替代复杂密码、Webroot
  2020威胁报告揭示钓鱼URL激增640%及Windows 7恶意软件激增等八大核心安全事件。
category: ai-security
tags:
- 301在路上
- 安全快报
- Jenkins
- CVE-2020-2100
- DDoS放大攻击
- 勒索软件
- 燃气设施
- 工控安全
- Windows 10
- KB4524244
- 补丁撤回
- Titan安全密钥
- FIDO
- AdSense
- 流量欺诈
- 勒索敲诈
- SafeDocs
- DARPA
- BAE Systems
- 恶意文档检测
- 弱口令
- FBI建议
- 密码短语
- Webroot
- 威胁报告
- 网络钓鱼
- Windows 7
- 2020年
date: 2020-01-16
updated: '2026-11-25'
---

## 概述

本页面沉淀 **301在路上** 微信公众号 2020 年 1 月 16 日发布的 **第 57 期每日安全快报**。该期快报聚焦基础设施安全、供应链攻击、身份认证演进、广告生态欺诈、文档安全、密码策略、威胁情报等七大维度，呈现 2020 年初网络安全威胁态势的多维切片。核心看点包括：Jenkins 反序列化漏洞引发 DDoS 放大攻击隐患、关键能源设施首现勒索软件导致物理停工、微软补丁质量危机引发信任危机、硬件安全密钥普及加速、广告生态新型勒索模式浮现、军方投入恶意文档检测研发、权威机构重塑密码策略指引、年度威胁报告量化钓鱼与系统迁移风险。

---

## 核心事件详情

### 全球约 1.2 万台 Jenkins 服务器存在漏洞可被利用发动 DDoS 放大攻击

**漏洞编号**：CVE-2020-2100  
**影响版本**：Jenkins v2.219 之前版本  
**受影响资产**：全球 12,802 台暴露在公网的 Jenkins 服务器  
**攻击向量**：基于 UDP 的 Jenkins Discovery 协议，放大倍数高达 100 倍  
**修复状态**：Jenkins v2.219 已修复，但大量实例未及时更新  
**预警机构**：美国国土安全部网络安全和基础设施安全局 (CISA) 发布应急威胁警报  

> **技术细节**：攻击者可向开放 UDP 33848 端口的 Jenkins 服务器发送伪造源 IP 的探测包，服务器会向受害者返回放大后的响应流量，形成反射型 DDoS 攻击。该漏洞源于 Jenkins 使用的 JGroups 组件在处理发现请求时缺乏速率限制和源地址验证。

**关联知识**：
- [[cve-digest-20200426]] 记录同期多组件漏洞聚合，含 Jenkins 相关漏洞
- [[360-security-brain-ai-cloud-threat-intelligence]] 分析 360 安全大脑对僵尸网络、DDoS 基础设施的威胁感知能力
- [[critical-infrastructure-cyber-attack-trends]] 梳理关键基础设施面临的放大攻击、反射攻击演进趋势

### 美国天然气压缩设施遭勒索软件攻击致关闭两天，IT/OT 网络双双沦陷

**事件性质**：首例公开披露的导致物理能源设施停工的勒索软件事件  
**攻击链路**：钓鱼邮件恶意链接 → IT 网络初始访问 → 横向移动渗透 OT 网络 → 勒索软件部署加密  
**影响范围**：IT 与 OT 网络均被加密，可编程逻辑控制器 (PLC) 未受影响，未失去物理控制权  
**连锁反应**：管道传输依赖性导致关联压缩设施联动停工  
**披露来源**：美国国土安全部 CICS 公告  

> **行业启示**：
> - IT/OT 边界防护失效，网络分段与单向隔离闸部署不足
> - 勒索软件从数据窃取转向物理停工敲诈，关键基础设施成高价值目标
> - [[360-2019-ransomware-annual-review]] 记录 2019 年 LockerGoga、MegaCortex、Ryuk 等勒索家族针对工业企业的手动投毒攻击链
> - [[industrial-internet-security-risk-framework]] 提出「深水排雷」五层次风险管理框架：可信、安全、可控、可对抗、可存活
> - [[360-industrial-internet-security-brain-electric-power]] 详述电力行业工控安全四层防护体系与 360 保姆式安全运营服务

### 微软因安装失败与功能崩溃撤回 Windows 10 安全更新 KB4524244

**补丁背景**：旨在修复卡巴斯基救援盘中发现的安全漏洞 (2019 年 4 月披露，卡巴斯基 8 月已自行修复)  
**故障现象**：安装失败、安装后特定功能崩溃  
**撤回决定**：微软在发现问题后主动撤回推送，暂停分发  
**厂商回应**：卡巴斯基声明升级问题与其软件无关，已完成兼容性验证  

> **供应链启示**：
> - 安全厂商与操作系统厂商的补丁联动测试机制缺失
> - 第三方安全组件触发的系统级补丁质量风险需纳入 SDL
> - [[360-local-security-brain]] 记录 360 本地安全大脑为停服 Win7 提供免 ESU 免疫补丁/虚拟补丁防护的实战案例
> - [[cve-2020-0796-smbghost-analysis]] 分析同期 SMBv3 蠕虫漏洞 (CVE-2020-0796) 与微软补丁应急响应流程

### 谷歌 Titan 安全密钥 (USB-C) 扩展至 10 国销售，推动硬件二次认证普及

**产品规格**：基于 FIDO 技术规范，内部固件由谷歌工程师开发，内部持续使用 8 个月后对外发售  
**扩展国家**：加拿大、法国、德国、日本、奥地利、意大利、西班牙、瑞士、英国 (含美国共 10 国)  
**定价策略**：40 美元/枚  
**形态差异**：USB 密钥需插入电脑端口认证；蓝牙密钥用于移动设备无线认证  
**生态意义**：硬件安全密钥从内部犒赏走向商业化普及，推动 FIDO2/WebAuthn 标准落地  

> **身份认证演进**：
> - [[360-connect-cloud-ecosystem-strategy]] 记录 360 连接云生态战略中的零信任架构、SDP、SASE 与身份管理演进
> - [[eu-ai-regulation-framework]] 梳理欧盟对高风险 AI 应用的强制性监管规则，含强认证要求
> - [[microsoft-dcu-apt-domain-seizure]] 分析微软 DCU 利用法律手段接管 APT 恶意域名基础设施，侧面印证强身份体系对抗账号劫持的价值

### AdSense 广告主遭遇新型勒索：威胁发送无效流量触发自动封号索要比特币赎金

**攻击模式**：勒索者发送邮件威胁向 AdSense 投放大量无效流量 → 触发 Google 反欺诈自动程序封禁账号 → 索要 5000 美元比特币赎金  
**利用机制**：广告平台自动化风控规则被武器化，成为「以封号为要挟」的勒索杠杆  
**行业痛点**：广告主缺乏申诉快速通道，自动化决策缺乏人工复核兜底  

> **欺诈生态关联**：
> - [[social-engineering-attack-techniques]] 系统沉淀社会工程学攻击手法知识库，含商业邮件欺诈 (BEC)、域名拼写劫持、风投基金诈骗等场景
> - [[360-2019-network-fraud-trend-report]] 分析兼职刷单诈骗受害者第一人称自述案例与话术演进
> - [[sha-zhu-pan-fraud-analysis]] 深度复盘杀猪盘诈骗全流程，含四阶段作案手法与受害者心理画像

### BAE 系统公司与 DARPA 合作启动 SafeDocs 项目，研发恶意电子文档检测技术

**项目目标**：防止电子文档产生漏洞、保护免遭网络战威胁  
**核心思路**：两类工具链 —— (1) 使用最安全语法导入数据文件；(2) 帮助开发者避免输入处理漏洞  
**根因分析**：电子文档故障/崩溃主因在于输入处理不当 (Parser Differential)  
**管理机构**：DARPA 信息创新办公室 (I2O)  

> **文档安全前沿**：
> - [[xmind-xss-to-rce-vulnerability]] 复现 XMind 从 XSS 到 RCE 的完整利用链，分析 Electron 架构根因
> - [[spring-boot-actuator配置不当rce利用]] 详述 Spring Boot Actuator 结合 H2 Database、JNDI 注入等多条 RCE 利用链
> - [[360-security-brain-ai-cloud-threat-intelligence]] 记录 360 安全大脑 AI 云架构下的恶意代码家族分类、沙箱建设与威胁情报生产

### FBI 建议使用长密码短语替代复杂短密码，重塑身份认证最佳实践

**核心观点**：密码越长，被破解几率越低；易记忆的长短语优于难记忆的复杂短密码  
**态度转变**：FBI 此前不太推荐密码管理器，但承认其收益远大于风险  
**风险提示**：密码管理器主密钥一旦泄露将导致全库沦陷，需配合 MFA 使用  
**行业共识**：NIST SP 800-63B 已废除复杂性要求，转向长度优先、拒绝已知弱密码字典、支持密码管理器  

> **凭证安全体系**：
> - [[du-mengmeng-workplace-security-series]] 360「杜懵懵职场记」漫画系列深度解析弱口令、凭证填充、撞库攻击等人为风险
> - [[360-security-awareness-ransomware]] 沉淀勒索病毒家族演进、传播向量、应急处置、防御体系全景
> - [[privacy-data-leakage-blackmarket-analysis]] 剖析数据泄露四大窃取渠道 (廉价购买、内部腐败、黑客攻击、供应链物理残留) 与三方协同治理框架

### Webroot 2020 威胁报告：钓鱼 URL 激增 640%，Windows 7 恶意软件激增，个人电脑感染率是商用电脑两倍

**数据规模**：分析 370 亿+ URL、8.42 亿+ 域名、40 亿+ IP、3100 万+ 移动应用、360 亿+ 文件行为记录  
**核心发现**：
- 2019 年钓鱼 URL 增长 640%，25% 托管在无恶意历史域名中
- 890 万 URL 托管密码窃取脚本
- 冒充目标 Top 5：Facebook、Microsoft、Apple、Google、PayPal、Dropbox
- 钓鱼分类 Top 5：社交媒体 (55%)、游戏 (50%)、Web 邮箱 (40%)、金融机构 (40%)、支付服务 (32%)
- 针对 Windows 7 的恶意软件显著激增 (停服后无补丁防护)
- 个人电脑感染几率是商用电脑的 2 倍 (企业级 EDR/策略管控生效)

> **威胁情报映射**：
> - [[360-2020-h1-pc-threat-top10]] 360 安全大脑发布 2020 上半年 PC 端十大威胁趋势，含勒索病毒、挖矿蠕虫、钓鱼邮件、VPN 漏洞等
> - [[covid19-pandemic-fraud-schemes]] 基于 360 安全大脑捕获的疫情主题 APT 定向攻击，梳理针对医疗/企业/个人的差异化威胁画像
> - [[360-quake-oracle-cve-2020-5902-case-study]] 记录 360 Quake 空间测绘精准感知 Oracle 自身 4 台 F5 设备存在 CVE-2020-5902 漏洞并协助修复

---

## 威胁态势综合研判

| 维度 | 观测要点 | 趋势判断 |
|------|----------|----------|
| **自动化基础设施武器化** | Jenkins、Docker API、Redis 等运维工具成 DDoS 反射放大器、挖矿跳板 | 资产暴露面管理 (ASM) 从「资产发现」向「持续验证、自动化修复」演进 |
| **勒索软件实体化伤害** | 能源设施物理停工、医疗系统瘫痪、法律事务所数据窃取勒索 | 关键基础设施保护从「合规达标」转向「实战化攻防演练、韧性建设」 |
| **补丁供应链信任危机** | 微软撤回补丁、卡巴斯基兼容性争议、第三方组件触发系统级故障 | 漏洞管理引入「补丁验证沙箱、灰度发布、应急回滚」工程化流程 |
| **强身份认证商业化落地** | FIDO2/WebAuthn 硬件密钥普及、大厂推行无密码认证、零信任架构依赖强身份 | 身份成为新边界，IdP、PAM、ZTNA 三位一体成企业安全架构标配 |
| **平台规则被武器化** | AdSense 自动封号、App Store 审核机制、社交平台封禁规则成勒索杠杆 | 平台治理需引入「申诉快速通道、人工复核兜底、规则透明度」机制 |
| **文档格式成攻击主战场** | Office、PDF、电子文档解析器漏洞频出、军方投入 SafeDocs 专项研发 | 「数据即代码」理念下，解析器安全、格式规范化、沙箱隔离成核心防御 |
| **密码策略范式转移** | NIST/FBI/微软统一转向长度优先、拒绝弱密码字典、支持管理器、强制 MFA | 凭证安全从「复杂度游戏」转向「长度熵值+二因子+行为分析」纵深防御 |
| **系统迁移风险量化** | Win7 停服后恶意软件激增、个人终端防护薄弱成供应链突破口 | 生命周期管理纳入风险模型，强制升级/隔离/虚拟补丁成合规刚性要求 |

---

## 知识图谱交叉引用索引

### 301在路上历史快报系列
- [[daily-security-digest-20191118]] — 2019-11-18 沙特阿美 IPO、苹果 NFC 开放、Magic 游戏数据泄露
- [[daily-security-digest-20191228]] — 2019-12-28 Switch 破解、Synoptek 勒索、Wyze 裸库、Mozilla CCPA
- [[daily-security-digest-20200101]] — 2020 元旦 Travelex 勒索、星球大战钓鱼、酷我供应链投毒、特斯拉自动驾驶事故
- [[daily-security-digest-20200113]] — 2020-01-13 ATT&CK 防御逃逸、Kelinci Java Fuzz、SpringBoot RCE 链
- [[daily-security-digest-20200114]] — 2020-01-14 IoT 逆向、Citrix CVE-2019-19781、小米路由器 RCE
- [[daily-security-digest-20200115]] — 2020-01-15 ThinkPHP/Weblogic RCE、CurveBall (CVE-2020-0601)
- [[daily-security-digest-20200117]] — 2020-01-17 WebShell、CurveBall PoC、Windows 驱动漏洞、QEMU PWN
- [[daily-security-digest-20200118]] — 360安全快报第58期：机场网站漏洞、IE 0day、Emotet、Google Play 广告欺诈
- [[daily-security-digest-20200229]] — 301在路上 2020-02-29 Kr00k Wi-Fi 漏洞、墨西哥政府网络攻击、OpenSMTPD RCE
- [[daily-security-digest-20200304]] — 301在路上第66期：新天地教会网站被黑、工信部数据安全监管、Let's Encrypt 吊销证书
- [[daily-security-digest-20200322]] — 第73期：公主邮轮数据泄露、911 DDoS 脆弱性、Auth0 Signals、Volusion 暗网售卡
- [[daily-security-digest-20200324]] — 第74期：eBay/Amazon 泄露、SMBv3 蠕虫、CovidLock 勒索、Turla APT
- [[daily-security-digest-20200326]] — 第76期：Intel LVI、Brave 投诉 Google、冠状病毒勒索+Kpot、5G 边缘计算
- [[daily-security-digest-20200407]] — 第86期：万豪 520 万泄露、Verily 隐私质询、Zeus Sphinx 银行木马、丰田漏洞
- [[daily-security-digest-20200410]] — 第89期：ES 数据擦除、BEC 激增、FBI FISA 违规、MBR 恶意软件、Rostelecom BGP 劫持

### 核心专题知识页
- **漏洞利用与补丁管理**：[[cve-digest-20200426]]、[[cve-2020-0796-smbghost-analysis]]、[[360-local-security-brain]]、[[vulnerability-platform-strategic-shift]]
- **关键基础设施与工控安全**：[[critical-infrastructure-cyber-attack-trends]]、[[industrial-internet-security-risk-framework]]、[[360-industrial-internet-security-brain]]、[[360-industrial-internet-security-brain-electric-power]]、[[ransomware-history-30-year-evolution]]
- **身份认证与零信任**：[[360-connect-cloud-ecosystem-strategy]]、[[microsoft-dcu-apt-domain-seizure]]、[[eu-ai-regulation-framework]]、[[360-security-guard-lateral-movement-protection]]
- **威胁情报与空间测绘**：[[360-quake-wechat-archive-202011-202304]]、[[360-quake-oracle-cve-2020-5902-case-study]]、[[360-security-brain-ai-cloud-threat-intelligence]]、[[cyberspace-surveying-mapping-theory-framework]]
- **社会工程学与欺诈生态**：[[social-engineering-attack-techniques]]、[[sha-zhu-pan-fraud-analysis]]、[[shuadan-fraud-evolution-analysis]]、[[360-2019-network-fraud-trend-report]]
- **文档安全与解析器漏洞**：[[xmind-xss-to-rce-vulnerability]]、[[spring-boot-actuator配置不当rce利用]]、[[spring-boot-devtools-deserialization-rce]]、[[spring-cloud-config目录穿越漏洞]]
- **勒索软件演进与防御**：[[360-2019-ransomware-annual-review]]、[[wannaren-ransomware-analysis]]、[[nemty-ransomware-technical-analysis]]、[[360-security-awareness-ransomware]]
- **密码策略与凭证安全**：[[du-mengmeng-workplace-security-series]]、[[privacy-data-leakage-blackmarket-analysis]]、[[security-talent-salary-benchmark]]

---

## 结语

第 57 期快报捕捉到 2020 年伊始网络安全威胁的七大特征向量：**自动化基础设施被武器化为攻击放大器、勒索软件跨越数字物理边界实体化伤害、补丁供应链信任链条出现系统性脆弱、硬件安全密钥推动强身份认证商业化落地、平台自动化规则被逆向武器化为勒索杠杆、军方投入专项研发应对文档格式解析器漏洞、权威机构重塑密码策略指引范式**。这些向量共同指向一个核心判断：安全建设必须从「合规驱动的单点防护」转型为「实战化对抗验证的体系化韧性构建」——即以安全大脑为中枢，融合空间测绘、威胁情报、攻防演练、应急响应、身份治理、数据安全、供应链管控七大能力域，构建可感知、可溯源、可对抗、可恢复的「大安全」防御纵深。这正是 301 在路、360 安全大脑等实践者持续倡导的战略内核。

---

## 来源

- [360数字安全-202001-202009_390](../sources/360数字安全-202001-202009_390.md)
- [360数字安全-202001-202009_394](../sources/360数字安全-202001-202009_394.md)
