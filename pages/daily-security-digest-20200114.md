---
title: 301在路上2020年1月14日每日安全快报（第55期）
description: 301在路上微信公众号2020年1月14日发布的第55期每日安全快报，汇总美政府披露朝鲜Hidden Cobra七款恶意软件、苹果放弃iCloud端到端加密、微软KB4532693更新故障、Safari
  ITP隐私漏洞、ThemeGrill WordPress插件严重漏洞、FTCODE勒索软件新变种、Eclypsium固件安全报告、Chrome密码复制新功能等八大核心安全事件。
category: ai-security
tags:
- 301在路上
- 安全快报
- 朝鲜APT
- Hidden Cobra
- 苹果加密
- 微软补丁
- Safari漏洞
- WordPress漏洞
- 勒索软件
- 固件安全
- Chrome功能
date: 2020-01-14
updated: '2026-11-25'
---
## 概览

本期快报为301在路上微信公众号2020年1月14日发布的第55期每日安全快报，聚焦全球八大核心安全事件：美国政府联合披露朝鲜Hidden Cobra组织使用的七款恶意软件技术细节；苹果因FBI反对放弃iCloud端到端加密计划；微软承认KB4532693更新导致用户配置文件丢失、蓝屏等故障；谷歌研究人员发现Safari智能防跟踪（ITP）机制存在隐私泄露漏洞；ThemeGrill WordPress插件严重漏洞可导致网站内容归零；FTCODE勒索软件新变种增强密码窃取功能；Eclypsium发布固件安全报告揭示未签名固件普遍存在；Google Chrome新增密码复制功能防止旁人窥视。

## 核心事件详解

### 美国政府披露朝鲜Hidden Cobra七款恶意软件技术细节

**事件背景**：2020年1月10日，美国五角大楼、联邦调查局（FBI）和国土安全部（DHS）联合发布技术警报（TA20-010A），详细披露朝鲜黑客组织Hidden Cobra（又称Lazarus Group、APT38）使用的七款恶意软件技术指标（IOCs）。

**恶意软件清单**：
- **BISTROMATH**：全功能远程访问木马（RAT），支持文件上传/下载、进程注入、命令执行
- **SLICKSHOES**：下载器/启动器，用于部署二阶段载荷
- **CROWDEDFLOUNDER**：下载器，通过HTTP/HTTPS通信获取后续模块
- **HOTCROISSANT**：全功能RAT，具备键盘记录、屏幕捕获、文件管理功能
- **ARTFULPIE**：内存注入型下载器，无文件落地特性
- **BUFFETLINE**：C2通信代理工具，支持流量转发与隧道
- **CROWDEDFLOUNDER变体**：改进版下载器，增加反分析技术

**归因与影响**：美方认定Hidden Cobra与朝鲜政府相关，联合国报告估算该组织针对金融机构和加密货币交易所的攻击获利达20亿美元。技术细节包含文件哈希、C2服务器IP、域名、注册表键值、网络流量特征等，供防御部署检测规则。

> 关联阅读：[[north-korea-apt-operations-south-korea]] 深度复盘Lazarus组织攻击印度核电站与航天机构的Dtrack事件，含Hidden Cobra别名体系与归因证据链。

### 苹果放弃iCloud端到端加密计划

**事件经过**：路透社披露，两年多前苹果曾计划为iCloud备份引入端到端加密（E2EE），仅用户持有解密密钥，苹果无法访问。FBI以"将阻碍调查"为由强烈反对，苹果最终放弃该计划。

**现状与争议**：苹果在iOS设备加密问题上维持强硬立场（拒绝创建后门），但根据透明度报告，苹果仍在现行法律框架下向执法机构提供iCloud备份数据。此举引发隐私倡导者批评：云端备份成为执法获取用户数据的主要渠道，削弱端到端加密的安全承诺。

> 扩展视角：[[ios-clipboard-privacy-universal-clipboard-risk]] 分析iOS剪贴板跨设备同步导致的隐私泄露风险，形成苹果生态隐私攻击面全景。

### 微软KB4532693更新导致用户配置文件丢失等故障

**故障现象**：微软于1月14日承认KB4532693（2020-01累积更新）存在已知问题：用户登录后被分配临时配置文件，导致桌面文件、设置看似丢失；部分用户遭遇蓝屏（BSOD）或开机失败。

**临时缓解方案**：微软支持团队建议创建新本地账户，手动将文件从临时配置文件（`C:\Users\TEMP\AppData\Local\Microsoft\Windows\`）迁移至新账户，再删除临时账户。微软工程师团队正积极调查根因，尚未发布修复补丁。

**背景关联**：此前微软已撤回KB4524244（2019-12更新）因导致类似问题，连续两月累积更新出现质量事故，引发企业补丁管理策略重审。

### Safari智能防跟踪（ITP）机制存在隐私泄露漏洞

**漏洞详情**：谷歌安全研究团队发现Safari的ITP（Intelligent Tracking Prevention）隐私保护功能本身存在五类可利用的攻击向量，攻击者可推断用户浏览习惯、识别用户身份、绕过跨站跟踪限制。

**技术根因**：ITP通过维护用户交互的网站列表来决定Cookie策略，该列表的存储与访问机制泄露了用户浏览历史的侧信道信息。苹果已在Safari 13.0.4（2020-01-28发布）中修复相关问题（CVE-2020-3801等）。

> 关联背景：[[critical-infrastructure-cyber-attack-trends]] 记录浏览器隐私保护机制被武器化为攻击向量的趋势演进。

### ThemeGrill WordPress插件严重漏洞可导致网站内容归零

**漏洞组件**：ThemeGrill Demo Importer插件（随ThemeGrill商业主题预装），安装量超20万网站。

**漏洞机制**：旧版本插件未对`admin-ajax.php`端点的`reset_wizard`动作进行权限校验，未授权攻击者可发送特制载荷触发站点重置功能，将所有内容（文章、页面、媒体、设置）恢复为演示数据，相当于清空网站。

**修复建议**：立即更新至最新版本（1.3.4+），或禁用/删除该插件。WebARX报告显示攻击利用门槛极低，已观察到在野扫描活动。

> 生态关联：[[301-zai-lushang-wechat-archive-201508-202208]] 索引收录WordPress生态安全事件演进脉络。

### FTCODE勒索软件新变种增强密码窃取功能

**技术特征**：FTCODE最新变种（检测名1117.1）采用VBScript下载器投递，针对意大利语Windows用户定向传播。除加密文件勒索外，新增从主流浏览器（IE、Firefox、Chrome）及邮件客户端（Thunderbird、Outlook）窃取保存凭据功能，扫描默认存储路径并上传至C2服务器。

**演进趋势**：勒索软件向"双重勒索"（加密+窃取）演进，窃取凭据可用于横向移动、凭证填充攻击或在暗网售卖，增加受害者恢复成本与二次损失风险。

> 深度分析：[[360-security-awareness-ransomware]] 沉淀2019-2020年勒索软件家族演进、传播向量、应急处置与防御体系全景。

### Eclypsium固件安全报告：未签名固件问题普遍存在

**核心发现**：专注固件安全的Eclypsium发布报告指出，五年来（2015-2020）设备制造商仅部分解决固件签名问题：多数外设（网卡、WiFi模块、SSD控制器、USB控制器等）固件未签名；即使签名，多数仅在安装阶段验证，运行时加载驱动/固件时不校验签名完整性。

**攻击面**：攻击者可通过恶意固件植入实现持久化、规避EDR检测、感染供应链。报告呼吁参照HDD/SSD厂商做法：每次固件加载内存时强制验证签名，建立固件信任链。

> 供应链视角：[[360-iot-security-wechat-archive-201908-202107]] 记录FirmwareTotal自动化固件分析平台、GPON/DrayTek在野0day追踪等固件安全实战能力迭代。

### Chrome新增密码复制功能防止旁人窥视

**功能细节**：Chrome Canary版本新增"复制密码"右键菜单项，用户可在密码管理界面（`chrome://settings/passwords`）直接复制密码到剪贴板，无需点击"眼睛"图标显示明文，防止肩窥攻击。

**平台支持**：首发Windows 10平台，macOS/Linux支持计划未公布。该功能属于可用性与安全性平衡的典型改进，减少明文暴露时间窗口。

## 威胁情报指标汇总（IOCs）

| 事件 | 关键IOCs | 来源 |
|------|----------|------|
| Hidden Cobra恶意软件 | 7款恶意软件文件哈希、C2 IP/域名、注册表键值、YARA规则 | FBI/DHS/DoD联合警报TA20-010A |
| FTCODE新变种 | VBScript下载器哈希、C2服务器、Tor支付页面URL | ThreatLabZ分析报告 |
| ThemeGrill漏洞 | 受影响插件版本<1.3.4、利用载荷特征、重置后数据库状态 | WebARX披露 |
| Safari ITP漏洞 | CVE-2020-3801等、利用PoC逻辑、修复版本Safari 13.0.4 | Google Security Research |

## 防御建议与行动项

1. **部署Hidden Cobra检测规则**：将联合警报中的文件哈希、网络指标纳入EDR/NIDS/威胁情报平台，开展历史日志回溯排查。
2. **验证微软补丁质量**：建立补丁预发布验证流程，KB4532693建议暂缓部署至微软发布修复版本。
3. **更新ThemeGrill插件**：立即升级至1.3.4+或移除插件，检查网站是否遭篡改。
4. **启用浏览器隐私保护**：升级Safari至13.0.4+，Chrome启用"复制密码"功能减少明文暴露。
5. **固件供应链审计**：纳入Eclypsium建议的运行时固件签名验证要求，评估关键硬件供应商固件安全成熟度。
6. **勒索软件纵深防御**：部署凭据保护（Windows Defender Credential Guard）、限制VBScript/PowerShell执行、离线备份关键数据。

## 相关页面交叉引用

| 主题 | 关联页面 | 关联点 |
|------|----------|--------|
| 朝鲜APT组织画像 | [[north-korea-apt-operations-south-korea]] | Hidden Cobra/Lazarus别名、Dtrack恶意软件、归因证据链 |
| 勒索软件威胁全景 | [[360-security-awareness-ransomware]] | FTCODE演进、双重勒索模式、应急响应体系 |
| 固件供应链安全 | [[360-iot-security-wechat-archive-201908-202107]] | FirmwareTotal平台、在野固件0day追踪 |
| 苹果生态隐私风险 | [[ios-clipboard-privacy-universal-clipboard-risk]] | iCloud备份加密缺失、剪贴板跨设备同步泄露 |
| 微软补丁质量危机 | [[daily-security-digest-20200116]] | KB4524244撤回、连续更新事故、企业补丁策略 |
| 301在路上历史归档 | [[301-zai-lushang-wechat-archive-201508-202208]] | 2015-2023年安全快报全索引、核心知识脉络 |
| 前序每日快报 | [[daily-security-digest-20200113]] | ATT&CK防御逃逸、SpringBoot RCE、PHP mt_rand预测 |
| 后续每日快报 | [[daily-security-digest-20200115]] | ThinkPHP/Weblogic漏洞、CurveBall、Win7 0day阻击 |

## 时间线摘要

- **2020-01-10**：美FBI/DHS/DoD发布TA20-010A警报，披露Hidden Cobra七款恶意软件
- **2020-01-13**：路透社曝光苹果因FBI压力放弃iCloud端到端加密计划
- **2020-01-14**：微软承认KB4532693故障；谷歌披露Safari ITP漏洞；ThemeGrill漏洞公开
- **2020-01-14**：FTCODE新变种、Eclypsium固件报告、Chrome新功能同期见诸媒体
- **2020-01-14**：301在路上发布第55期快报汇总上述八大事件

## 来源

- [0th3rs安全团队-201911-202204_095](../sources/0th3rs安全团队-201911-202204_095.md)
- [360数字安全-202001-202009_396](../sources/360数字安全-202001-202009_396.md)
