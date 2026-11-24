---
title: 301在路上第67期安全快报：EMCOR遭Ryuk攻击、澳洲取消云认证、TLS 1.0/1.1弃用、Ledger钓鱼插件、国泰航空GDPR罚款、Visser
  Precision供应链攻击、澳洲国防部Citrix漏洞停摆、印度最高法院推翻加密货币禁令
description: 汇总2020年3月初301在路上微信公众号发布的第67期每日安全快报，涵盖财富500强企业EMCOR遭Ryuk勒索软件攻击、澳大利亚信号局取消云服务认证计划、主流浏览器即将弃用TLS
  1.0/1.1协议、Ledger硬件钱包遭遇Chrome钓鱼扩展、国泰航空因2018年数据泄露被罚50万英镑、Visser Precision供应链遭DoppelPaymer勒索攻击、澳大利亚国防部因Citrix漏洞关闭招募网络10天、印度最高法院推翻央行加密货币交易禁令等八大安全热点事件。
category: uncategorized
tags:
- 301在路上
- 安全快报
- 勒索软件
- Ryuk
- DoppelPaymer
- 供应链攻击
- GDPR
- 数据泄露
- TLS弃用
- 加密货币
- Citrix漏洞
- 云安全认证
- 钓鱼攻击
- 2020年
- 3月
date: 2020-03-05
updated: '2026-11-24'
---

## 概述

本页面沉淀自 **301在路上** 微信公众号 2020 年 3 月初发布的 **第 67 期每日安全快报**。该期快报汇总了全球范围内八起重点安全事件，涉及勒索软件攻击、云安全政策调整、协议弃用时间表、硬件钱包钓鱼、GDPR 执法罚款、供应链渗透、关键基础设施漏洞响应、加密货币监管司法裁决等多个维度，折射出 2020 年初网络安全威胁态势的多样性与复杂性。

> 关联阅读：[[daily-security-digest-20191207]]、[[daily-security-digest-20200108]]、[[daily-security-digest-20200325]]、[[daily-security-digest-20200330]]、[[daily-security-digest-20200409]]、[[daily-security-digest-20200414]]、[[daily-security-digest-20200421]]、[[daily-security-digest-20200422]]、[[daily-security-digest-20200424]]、[[daily-security-digest-20200506]]、[[daily-security-digest-20200519]]

---

## 事件一：财富 500 强 EMCOR 遭 Ryuk 勒索软件攻击

### 基本事实
- **受害实体**：EMCOR Group（美国工程与工业建筑服务商，财富 500 强）
- **攻击时间**：2020 年 2 月 15 日
- **攻击载荷**：Ryuk 勒索软件
- **影响范围**：部分 IT 系统受损，官网于攻击发生近三周后仍挂勒索感染公告
- **数据泄露情况**：公司声称未发现员工或客户数据被窃取证据
- **恢复状态**：正在恢复服务，未披露是否支付赎金或从备份恢复

### 背景与趋势
Ryuk 以「大猎物狩猎」著称，常针对大型企业定向投放。2019 年下半年起，多个勒索软件团伙（Maze、DoppelPaymer、Sodinokibi/REvil 等）引入「窃取数据+威胁公开」的双重勒索模式，EMCOR 主动澄清「未发现数据外泄」即为应对该趋势。

> 关联阅读：[[satan-ransomware-variant-analysis-2019]]、[[bluekeep-wild-exploitation-2019]]、[[daily-security-digest-20200414]]（Sodinokibi 支付方式变更）、[[daily-security-digest-20200506]]（Maze 勒索软件攻击 Toll 集团）

---

## 事件二：澳大利亚取消中央云服务认证计划 (CSCP)

### 政策变更
- **原机制**：澳大利亚信号局 (ASD) 运行中央云服务认证计划 (CSCP)，为政府采购云服务提供安全背书
- **变更诱因**：独立审查报告建议 2020 年 7 月起关闭 CSCP，转为「与业界共同设计的新云安全指导方针」
- **官方表述**：ASD 与数字转型机构称变更旨在「打开澳大利亚云市场，提供更广泛、安全、经济有效的云服务」
- **行业担忧**：澳大利亚信息产业协会 (AIIA) 担心停止安全评估会降低政府对云采纳的信心，且正值网络安全威胁上升、政府信任度低位期

### 启示
政府云采购认证体系从「事前准入」向「事中事后指导+市场化共治」转型，折射出各国在「安全合规」与「数字化转型速度」之间的博弈。

---

## 事件三：主流浏览器即将全面弃用 TLS 1.0/1.1

### 时间表与规模
- **弃用节点**：2020 年 3 月底（Chrome、Firefox、Edge、Safari 同步）
- **存量风险**：Netcraft 报告显示 **超 85 万网站** 仍依赖 TLS 1.0/1.1（含银行、政府、新闻、电信、电商、社区类站点）
- **技术根因**：TLS 1.0 (1996) 与 1.1 (2006) 使用弱加密套件，存在 BEAST、POODLE 等已知攻击面；TLS 1.2 (2008) 与 1.3 (2017) 提供 AEAD、前向保密、0-RTT 等现代特性

### 行动建议
1. 资产梳理：通过证书透明度日志、网络空间测绘（如 [[quake-cobaltstrike-clone-site-phishing-detection]]、[[http3-quic-protocol-security-analysis]]、[[deep-protocol-analysis-automated-vulnerability-discovery]]）全量识别存量站点
2. 兼容性测试：在预发环境验证 TLS 1.2/1.3 对老旧客户端（如嵌入式设备、老版 Java/Python 运行时）的影响
3. 证书更换：配合证书生命周期管理工具批量完成重签发与部署

---

## 事件四：Ledger 硬件钱包遭遇 Chrome 恶意扩展钓鱼

### 攻击手法
- **伪装对象**：官方配套应用「Ledger Live」
- **载体**：Chrome Web Store 上架的同名恶意扩展
- **诱导路径**：声称可在浏览器直接查余额、签交易，实则索要 **种子助记词 (Seed Phrase)**
- **后果**：攻击者获取种子即可完全控制钱包资产，绕过硬件钱包「离线签名、私钥不出设备」的物理隔离优势

### 防御要点
- 仅从官网下载桌面端/移动端 Ledger Live，Chrome 扩展非官方分发渠道
- 种子助记词**永不**输入到任何网页、扩展、表单中
- 硬件钱包屏幕确认交易细节时核对地址、金额，防范中间人篡改

> 关联阅读：[[tesla-china-payment-bypass-vulnerability-reward]]（支付逻辑漏洞与白帽奖励）、[[pokemon-go-security-case-study]]（虚拟货币诈骗与供应链攻击）

---

## 事件五：国泰航空因 2018 年数据泄露被英国 ICO 罚款 50 万英镑

### 违规事实
- **泄露规模**：全球约 **940 万** 旅客记录，含 **11.1 万** 英国居民
- **敏感字段**：姓名、护照号、出生日期、邮箱、电话、历史行程
- **时间线**：2018 年 3 月首次发现未授权访问，秋季公开，数月调查后 ICO 开罚
- **罚款依据**：GDPR 生效后发生，属英国《数据保护法 2018》管辖，50 万英镑为该法项下法定上限

### 合规启示
1. **发现即报告**：GDPR 第 33 条要求 72 小时内向监管机构通报，延迟披露将加重处罚
2. **数据最小化与加密**：护照、行程等高敏感字段应加密存储、严格访问控制
3. **供应链问责**：国泰航空系统由第三方维护，数据控制者仍需对处理者合规负责

---

## 事件六：Visser Precision 供应链遭 DoppelPaymer 勒索攻击

### 受害实体与影响
- **定位**：精密零部件供应商，客户包括 **Tesla、SpaceX、Boeing、Lockheed Martin** 等航天军工巨头
- **攻击载荷**：DoppelPaymer（具备数据窃取+加密双重勒索能力）
- **泄露样本**：已公开 Tesla 与 SpaceX 签署的 NDA（保密协议）等文件
- **响应**：公司称已恢复正常运营，仍在调查取证

### 供应链安全启示
- **攻击面下沉**：核心主机厂安全投入大，上游中小供应商成「最弱一环」
- **合同条款落地**：NDA 之外需在采购合同中写入最低安全基线、事件通报 SLA、审计权
- **持续监测**：引入外部攻击面管理 (EASM)、供应链威胁情报订阅，实时感知上游失陷

> 关联阅读：[[threat-intelligence-service-enterprise-view]]（甲方视角威胁情报诉求）、[[physical-social-engineering-case-study]]（物理渗透视角供应链风险）

---

## 事件七：澳大利亚国防部因 Citrix 漏洞关闭招募网络 10 天

### 漏洞背景
- **漏洞编号**：CVE-2019-19781 (Citrix ADC / Gateway 目录遍历 RCE)
- **披露时间**：2019 年 12 月中旬，ACSC 同期发布通告
- **受影响资产**：国防部队招募网络 (DFRN) 数据库，托管于 ManpowerGroup，存储新兵履历、心理健康等敏感信息
- **响应动作**：发现潜在漏洞一个月后关闭系统 10 天修补，暂无数据破坏证据

### 教训
1. **补丁时效性**：关键互联网资产需在 24-48 小时内完成应急修补或缓解措施部署
2. **资产清单盲区**：外包系统若未纳入统一资产管理与漏洞管理流程，极易形成「影子 IT」风险
3. **应急预案演练**：含外包方在内的联合应急演练可缩短决策链路

> 关联阅读：[[360-asset-security-management-service]]（资产全生命周期管理与攻防演练服务）、[[360-tianxiang-asset-threat-management]]（天相资产威胁漏洞管理系统）、[[ops-security-case-studies-301]]（运维安全案例：VPN 漫游、vCenter 陷落、Git 泄露、Zabbix 默认口令）

---

## 事件八：印度最高法院推翻央行加密货币交易禁令

### 裁决要点
- **禁令来源**：印度储备银行 (RBI) 2018 年 4 月通告，禁止银行等金融机构为加密货币业务提供服务
- **禁令理由**：消费者保护、市场完整性、反洗钱 (AML)
- **法院判词**：禁令手段「过度不成比例」，央行目标可通过「较少限制性的监管措施」实现（如 KYC/AML 专项规则、交易所牌照制、税务申报等）
- **影响**：印度加密货币交易所、区块链创业项目迎来政策窗口期，后续监管框架建设成焦点

### 行业参照
- **日本**：支付服务法 (PSA) 确立交易所注册制
- **美国**：FinCEN 将加密货币传输纳入 MSB 监管，SEC/CFTC 按证券/商品属性分工
- **中国**：2017 年 9 月叫停 ICO、切断法币交易通道，2021 年进一步明确挖矿与交易全面禁止

---

## 交叉引用索引

| 事件编号 | 核心实体/关键词 | 关联知识库页面 |
|----------|-----------------|----------------|
| 1 | Ryuk、勒索软件、大猎物狩猎 | [[satan-ransomware-variant-analysis-2019]]、[[daily-security-digest-20200414]]、[[daily-security-digest-20200506]] |
| 2 | 云安全认证、政府采购、ASD | — |
| 3 | TLS 1.0/1.1 弃用、Netcraft、证书管理 | [[http3-quic-protocol-security-analysis]]、[[deep-protocol-analysis-automated-vulnerability-discovery]]、[[quake-cobaltstrike-clone-site-phishing-detection]] |
| 4 | Ledger、硬件钱包、种子短语、Chrome 扩展钓鱼 | [[tesla-china-payment-bypass-vulnerability-reward]]、[[pokemon-go-security-case-study]] |
| 5 | GDPR、ICO、国泰航空、数据泄露通报 | — |
| 6 | DoppelPaymer、供应链攻击、Visser Precision、Tesla/SpaceX/Boeing | [[threat-intelligence-service-enterprise-view]]、[[physical-social-engineering-case-study]] |
| 7 | Citrix CVE-2019-19781、澳大利亚国防部、影子 IT、应急响应 | [[360-asset-security-management-service]]、[[360-tianxiang-asset-threat-management]]、[[ops-security-case-studies-301]] |
| 8 | 印度、加密货币、RBI、最高法院、监管比例原则 | — |

---

## 结语

第 67 期快报的八则新闻共同勾勒出 2020 年初安全图景的四大主线：
1. **勒索软件产业化**：从单纯加密向「窃取+勒索+供应链渗透」进化，企业与供应商同为目标
2. **协议与基础设施老化**：TLS 1.0/1.1、Citrix ADC 等广泛部署的遗留组件成为攻击高速公路
3. **监管执法常态化**：GDPR 罚款落地、印度司法审查监管比例、澳洲云认证改革，合规成本显性化
4. **信任锚点被针对**：硬件钱包种子、云认证背书、供应商 NDA、招募数据库——攻击者精准打击「信任链」最薄环节

建议安全团队以此为契机，开展 **资产全景梳理、供应链安全基线收敛、遗留协议淘汰计划、数据分级分类与泄露应急演练** 四项专项行动，并在董事会层面量化呈现上述风险的业务影响度。

---

## 版本历史
- v1.0 (2020-03-05)：初版归档，结构化八大事件并建立交叉引用
- 后续可补充：各事件后续进展（如 EMCOR 恢复细节、Visser Precision 取证报告、印度加密货币监管法案进展等）

## 来源

- [360数字安全-202001-202009_340](../sources/360数字安全-202001-202009_340.md)
