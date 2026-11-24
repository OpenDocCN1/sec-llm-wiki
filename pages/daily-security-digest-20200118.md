---
title: 360安全快报第58期：全球机场网站漏洞、IE零日补丁、Emotet疫情诱饵等安全热点
description: 360安全快报第58期归档，涵盖全球Top 100机场网站漏洞测试报告、微软为Win7补丁IE零日漏洞、Emotet利用疫情诱饵传播、Google
  Play清理600款广告欺诈应用、Win10更新故障、Android定位权限新政、Chrome 80深层链接隐私争议、美军DISA数据泄露等2020年1月核心安全事件。
category: ai-security
tags:
- 360安全快报
- 机场网站漏洞
- IE零日漏洞
- Emotet
- Google Play广告欺诈
- Windows 10更新故障
- Android定位权限
- Chrome 80深层链接
- DISA数据泄露
- 2020年1月
date: '2020-01-18'
updated: '2026-11-25'
---

## 概述

360安全快报第58期（2020年1月18日）聚焦全球关键基础设施安全、浏览器零日漏洞应急响应、疫情主题恶意软件传播、移动应用商店治理、操作系统更新质量、隐私合规新政、浏览器新功能隐私争议及政府机构数据泄露等八大安全热点。本期快报体现了2020年初网络安全威胁的多元化特征：从传统Web应用漏洞向供应链、移动端、隐私合规、地缘政治等维度全面扩散。

## 全球机场网站漏洞测试报告

### 核心发现

瑞士应用安全公司 **ImmuniWeb** 对全球100家最大机场官网开展安全测试，结果触目惊心：

| 指标 | 受影响数量/比例 | 说明 |
|------|----------------|------|
| 部署WAF | 45家 | 仍有过半未部署Web应用防火墙 |
| 存在严重可利用漏洞 | 71家 | 占比71%，可被黑客直接利用 |
| 违反GDPR合规 | 76家 | 占比76%，面临监管处罚风险 |
| AWS S3存储桶敏感数据公开 | 3家 | 云配置错误导致数据裸奔 |
| 使用过时Web组件 | 53家 | 供应链风险突出 |
| 使用过时CMS | 10家 | 内容管理系统未及时更新 |
| 使用含漏洞组件 | 38家 | 第三方依赖管理缺失 |
| 使用含漏洞CMS | 6家 | 核心框架存在已知漏洞 |

仅 **阿姆斯特丹史基浦机场、赫尔辛基-万塔机场、都柏林机场** 三家网站通过所有安全检测，被评为“非常健康”。

### 安全启示

- **关键基础设施Web资产暴露面大**：机场作为交通枢纽，其Web系统承载旅客信息、航班运营等敏感数据，漏洞密度远超行业平均水平
- **第三方组件供应链成主要攻击面**：过时组件、含漏洞依赖库占比高，印证[[critical-infrastructure-cyber-attack-trends]]中“供应链投毒、IT/OT融合安全”趋势
- **合规与安全并重**：GDPR违规比例高达76%，反映企业数据保护合规建设滞后，关联[[cybersecurity-review-measures-interpretation]]中关键信息基础设施合规要求
- **云配置错误成数据泄露主因**：3起AWS S3桶泄露再次验证[[us-birth-certificate-data-leak-2019]]等云存储误配置案例的普遍性

> 交叉引用：[[360-security-brain-ai-cloud-threat-intelligence]] 中360安全大脑对关键基础设施Web资产的持续监测能力；[[360-quake-extended-threat-intelligence-application]] 中攻击面管理（ASM）在发现此类暴露资产中的实战应用。

## 微软为Windows 7发布IE零日漏洞补丁

### 事件背景

尽管Windows 7和IE浏览器已于2020年1月14日停止主流支持，但因发现 **CVE-2020-0674**（IE JavaScript引擎ChakraCore漏洞）遭在野广泛利用，微软破例为Windows 7、8.1、10及Server 2008/2012/2019发布安全更新。

### 技术细节

- **漏洞类型**：脚本引擎内存破坏漏洞
- **攻击向量**：通过任何可承载HTML的应用程序（文档、PDF、邮件）触发
- **影响等级**：Windows 7/8.1/10 均为“严重”
- **利用状态**：已被黑客广泛用于定向攻击
- **补丁覆盖**：包含ESU（扩展安全更新）外的Win7系统

### 防御建议

1. 立即部署微软1月补丁日（Patch Tuesday）更新
2. 启用[[360-local-security-brain]]“免疫微补丁/虚拟补丁”能力，为无法立即修补系统提供0day防护
3. 关注[[360-2020-h1-pc-threat-top10]]中“VPN漏洞、远程办公安全、供应链攻击”等配合利用场景
4. 升级至Windows 10或加入ESU计划获取长期支持

> 交叉引用：[[360-security-guard-lateral-movement-protection]] 横向渗透防护可缓解漏洞利用后的内网扩散；[[cve-2020-0796-smbghost-analysis]] 同期SMBv3蠕虫漏洞形成双重暴露风险。

## Emotet恶意软件利用疫情诱饵传播

### 攻击链复盘

| 阶段 | 技术手法 | 诱饵主题 | 目标地区 |
|------|----------|----------|----------|
| 初始访问 | 鱼叉式钓鱼邮件 | 伪装WHO官方文件、日本残疾人福利服务通报 | 日本为重灾区 |
| 载荷投递 | 恶意文档宏/漏洞利用 | 诱导启用内容下载Emotet | 全球蔓延 |
| 持久化 | 注册表Run键、计划任务 | 模块化加载器架构 | 长期潜伏 |
| 横向移动 | SMB暴力破解、Admin$共享 | 窃取浏览器凭证、邮件联系人 | 内网扩散 |
| 二阶段载荷 | 下载TrickBot、Ryuk勒索软件 | 按目标价值投递 | 高价值目标定向 |

### 威胁情报关联

- Emotet连续4个月位居恶意软件排行第4，模块化设计使其成为**恶意软件即服务（MaaS）核心分发平台**
- 疫情主题社工诱饵有效性极高，利用公众恐慌心理绕过安全意识防线
- 日本作为首发重灾区，可能与APT组织针对性测试或犯罪集团市场试水有关

> 交叉引用：[[covid19-pandemic-cybersecurity-protection-guide]] 疫情期APT防御指南；[[social-engineering-attack-techniques]] 社会工程学攻击技术库中“COVID-19诱饵”分类；[[apt-c-08-mobile-attack-analysis]] 移动端APT攻击分析方法论；[[360-fenghuo-lab-fake-loan-app-fraud-analysis]] 疫情期假冒借贷APP诈骗同源手法。

## Google Play大规模清理广告欺诈应用

### 执法成果

- **下架应用**：近600款Android应用
- **累计安装量**：超45亿次
- **主要开发者来源**：中国、新加坡、印度
- **典型厂商**：猎豹移动（2018年11月曾被披露广告欺诈）
- **应用类型**：实用工具类、游戏类为主
- **处置措施**：禁止开发者进入Play Store及广告网络

### 技术特征

- **广告欺诈模式**：后台静默点击、虚假展示、点击注入、SDK劫持
- **权限滥用**：申请不必要的设备标识、位置、通讯录权限辅助画像
- **对抗检测**：代码混淆、动态加载、时间延迟触发、云控开关

### 治理趋势

Google逐应用人工审核+自动化扫描双轨制，标志着应用商店从“事后下架”向“准入门槛提升、运营期持续监测”转型。

> 交叉引用：[[ios-fleeceware-scam-sophos-report]] iOS端“吸费软件”订阅诈骗同类治理；[[ginp-android-banking-malware-analysis]] Android银行木马Anubis/Ginp通过Google Play投放案例；[[360-tianyu-mobile-security-brand]] 360天御SDK安全检测平台、个人信息收集合规检测平台为开发者提供合规自查能力。

## Windows 10累积更新KB4524244导致启动故障

### 故障现象

- 更新安装重启后卡在启动界面
- 强制关机重启后补丁消失，需多次检查更新重新下载
- 安装进度卡在94%无法完成
- 影响版本：Windows 10 1903/1909

### 微软响应

1. 确认问题严重性，暂时从Windows Update撤回该更新
2. 宣布与合作伙伴协作改进，延后发布修复版本
3. 未提供临时缓解措施，建议用户暂停更新

### 运维启示

- **更新质量保障机制失效**：自动化测试未覆盖启动路径关键场景
- **企业部署策略调整**：建议采用“先测后推”、分批灰度、保留回滚快照
- **第三方安全软件兼容性**：杀毒软件、EDR驱动可能加剧冲突

> 交叉引用：[[360-local-security-brain]] 本地安全大脑提供补丁合规性检测与漏洞免疫补丁能力；[[360-security-brain-bigdata-cloud]] 大数据云架构支撑海量终端补丁状态感知。

## Android定位权限新政：Google Play强制合规审查

### 政策要点

- **生效时间**：2020年5月
- **核心要求**：应用仅在“前台主动使用位置信息的功能”时请求定位权限
- **审核机制**：Google逐个审查，不合规应用下架
- **自查范围**：含Google自家应用

### 合规分类

| 场景 | 允许请求权限 | 典型案例 |
|------|-------------|----------|
| 导航/地图 | 前台精确/粗略定位 | Google Maps、滴滴出行 |
| 社交签到 | 前台粗略定位 | 微信、微博 |
| 天气/新闻 | 粗略定位（可选） | 天气通、今日头条 |
| 手电筒/计算器 | **禁止** | 无关功能强行索权 |

### 产业影响

- 广告SDK、数据分析SDK被迫剥离后台定位采集代码
- 开发者需重构权限请求流程，增加“使用中允许”运行时权限适配
- 推动[[contact-tracing-app-privacy-risks]]接触者追踪应用隐私合规基线落地

> 交叉引用：[[360-tianyu-mobile-security-brand]] 个人信息收集合规检测平台四大核心功能（权限分析、收集信息分析、集成SDK分析、隐私协议分析）直接支撑开发者自查；[[privacy-data-leakage-blackmarket-analysis]] 隐私泄露黑产分析中“后台位置数据出售给分析公司和广告商”链条将被切断。

## Chrome 80 ScrollToTextFragment深层链接隐私争议

### 功能原理

- **技术规范**：ScrollToTextFragment（文本片段滚动）
- **URL格式**：`https://example.com/#:~:text=目标文本`
- **行为**：浏览器自动滚动并高亮匹配文本
- **启用版本**：Chrome 80（2020年2月稳定版）

### 隐私风险分析

| 风险维度 | 说明 | 利用场景 |
|----------|------|----------|
| 兴趣画像 | 网站可知晓用户关注的具体文本段落 | 新闻阅读位置、法律条款关注点、医疗症状搜索 |
| 跨站关联 | 结合Referer、Cookie追踪用户浏览轨迹 | 广告网络构建更精准用户画像 |
| 敏感信息推断 | 从访问片段推断健康、政治、金融倾向 | 访问“HIV治疗”“破产法”“反对派领袖”片段 |
| 企业情报收集 | 竞对文档、招标文件关键条款定位访问 | 商业间谍、竞争情报分析 |

### 缓解措施

1. 网站部署`Referrer-Policy: no-referrer`或`strict-origin-when-cross-origin`
2. 敏感页面禁用文本片段锚点（CSP `navigate-to` 指令实验性支持）
3. 用户安装禁用该功能扩展或切换至Firefox/Safari（暂未实现）

> 交叉引用：[[doh-impact-enterprise-dns-security]] DoH加密DNS同样引发企业安全监控盲区，体现浏览器厂商“功能优先、隐私后置”策略冲突；[[360-security-brain-expert-cloud]] 专家云威胁情报生产需适配新型浏览器指纹变化。

## 美国国防信息系统局（DISA）数据泄露

### 事件概况

- **泄露时间窗口**：2019年5月—7月
- **发现披露时间**：2020年1月初
- **受影响实体**：DISA（隶属美军，约8000军事/承包商人员）
- **泄露数据类型**：社会安全号码（SSN）等PII
- **系统分级**：未披露是否涉及密级系统
- **官方响应**：发送通知信，提供信用监控服务，称无证据显示数据被滥用

### 安全启示

- **政府机构成高价值目标**：国家级APT、犯罪集团长期潜伏窃取人员档案
- **检测滞后性**：半年后才发现并通知，暴露态势感知盲区
- **供应链关联风险**：承包商系统可能成跳板
- **通知合规最低标准**：仅满足法律通知义务，缺乏主动威胁狩猎

> 交叉引用：[[critical-infrastructure-cyber-attack-trends]] 中“通信枢纽安全、邮件服务器攻击、云基础设施滥用”案例；[[apt-c-39-cia-vault7-attribution]] CIA Vault 7武器库针对美政府机构长期渗透归因分析；[[360-security-brain-ai-cloud-threat-intelligence]] APT攻击分析与溯源能力。

## 知识图谱交叉索引

| 主题 | 关联页面 | 关联说明 |
|------|----------|----------|
| 关键基础设施Web资产安全 | [[critical-infrastructure-cyber-attack-trends]]、[[360-quake-extended-threat-intelligence-application]] | 机场网站漏洞属典型关基Web暴露面，Quake ASM可持续监测 |
| IE/Windows零日应急响应 | [[360-2020-h1-pc-threat-top10]]、[[360-local-security-brain]]、[[cve-2020-0796-smbghost-analysis]] | 本地安全大脑提供虚拟补丁、免疫补丁、横向渗透防护全链路能力 |
| 疫情主题恶意软件/诈骗 | [[covid19-pandemic-cybersecurity-protection-guide]]、[[social-engineering-attack-techniques]]、[[pandemic-fraud-fake-epidemic-supplies]]、[[360-fenghuo-lab-fake-loan-app-fraud-analysis]] | 形成“疫情诱饵—社工钓鱼—恶意载荷—二阶段攻击”完整威胁情报画像 |
| 移动应用商店治理 | [[ios-fleeceware-scam-sophos-report]]、[[ginp-android-banking-malware-analysis]]、[[360-tianyu-mobile-security-brand]] | Google Play与Apple App Store双轨治理，360天御提供开发者合规自查工具链 |
| 操作系统更新供应链风险 | [[360-security-brain-bigdata-cloud]]、[[360-security-guard-lateral-movement-protection]] | 大数据云支撑补丁合规感知，横向渗透防护补足更新窗口期防护 |
| 隐私合规与权限治理 | [[contact-tracing-app-privacy-risks]]、[[privacy-data-leakage-blackmarket-analysis]]、[[eu-ai-regulation-framework]] | Android定位权限新政、Chrome深层链接争议、欧盟AI法案共同推动隐私保护立法技术双驱动 |
| 浏览器新功能安全评估 | [[doh-impact-enterprise-dns-security]]、[[360-security-brain-expert-cloud]] | DoH、ScrollToTextFragment等新标准需纳入企业威胁建模与浏览器指纹库更新 |
| 政府/军工机构数据泄露 | [[apt-c-39-cia-vault7-attribution]]、[[360-security-brain-ai-cloud-threat-intelligence]] | DISA泄露印证国家级APT长期潜伏窃密，安全大脑APT溯源能力成关键防御手段 |

## 附录：原文链接

- 360安全快报第58期原文：[http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247487961&idx=2&sn=075159839ae85e97f02e09e4eaf30a55](http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247487961&idx=2&sn=075159839ae85e97f02e09e4eaf30a55)

---

*本页面基于360安全快报第58期归档文章结构化沉淀，旨在构建可交叉引用、可演进的安全威胁情报知识库。如有遗漏或更新，欢迎补充完善。*

## 来源

- [360数字安全-202001-202009_378](../sources/360数字安全-202001-202009_378.md)
