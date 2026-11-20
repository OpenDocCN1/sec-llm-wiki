---
title: 美国司法部与财政部联合制裁俄罗斯网络犯罪组织 Evil Corp
description: 2019年12月，美国司法部与财政部联合对俄罗斯网络犯罪组织 Evil Corp 实施制裁，指控其使用 Dridex 与 Zeus 恶意软件通过钓鱼邮件窃取银行凭证，从多家金融机构盗取至少
  1 亿美元。本页面沉淀制裁事件的技术细节、恶意软件特征、犯罪链条及执法行动意义。
category: ai-security
tags:
- Evil Corp
- Dridex
- Zeus
- 网络犯罪
- 制裁
- 恶意软件
- 钓鱼攻击
- 银行木马
- 威胁情报
- 2019年
date: 2019-12-06
updated: '2026-11-20'
---

## 事件概述

2019 年 12 月 5 日，美国司法部（DOJ）与财政部（Treasury Department）发布联合声明，正式对俄罗斯网络犯罪组织 **Evil Corp**（“邪恶公司”）实施制裁。这是美国政府首次针对单一网络犯罪集团协调实施的多部门联合执法行动。

**核心指控**：
- 组织架构：由一批身处俄罗斯莫斯科的个人运作
- 恶意软件武器库：**Dridex**（主要）与 **Zeus**（辅助）
- 攻击手法：通过电子邮件钓鱼活动大规模传播
- 窃取目标：银行登录凭证、企业与个人账户资金
- 资金流向：将非法所得转移至组织控制的离岸账户
- 确认损失：**至少 1 亿美元**（其中 Dridex 窃取超 1 亿美元，Zeus 窃取约 7000 万美元）
- 官方研判：实际犯罪所得**远高于**公开估测金额，Evil Corp 或为史上最大黑客组织之一

## 恶意软件技术档案

### Dridex（又名 Cridex、Bugat）

| 属性 | 详情 |
|------|------|
| **类型** | 银行木马 / 信息窃取器 / 下载器 |
| **首次发现** | 2011 年左右（源自 Cridex 变种） |
| **核心能力** | 规避常见反病毒软件检测、Web 注入窃取银行凭证、表单抓取、键盘记录、截屏、下载执行二阶载荷 |
| **传播向量** | 垃圾邮件钓鱼（恶意 Office 宏文档、JavaScript 附件）、Exploit Kit |
| **C2 架构** | 多层代理网络、域名生成算法（DGA）、P2P 通信模块（后期版本） |
| **著名变种** | Dridex V4（2017，引入 P2P）、Dridex V5（2019，增强反分析） |

> **关联背景**：Dridex 由 **Evil Corp 核心成员 Maksim Yakubets**（网名 `aqua`）开发运营，长期服务于该组织的金融犯罪链条。其代码基因可追溯至 **Gameover Zeus** 僵尸网络。

### Zeus（Zbot）

| 属性 | 详情 |
|------|------|
| **类型** | 银行木马 / 僵尸网络客户端 |
| **首次发现** | 2007 年 |
| **核心能力** | 中间人浏览器攻击、表单抓取、配置文件动态下载、模块化插件架构 |
| **源码泄露** | 2011 年 5 月源码在黑客论坛泄露，催生大量变种（Citadel、Ice IX、Gameover Zeus 等） |
| **Evil Corp 使用版本** | 定制化私有变种，配合 Dridex 形成“双引擎”窃密体系 |

> **技术演进**：Zeus 源码泄露后，Evil Corp 基于其模块化框架开发私有模块，专针对特定金融机构的网银页面注入配置，实现精准收割。

## 攻击链条复盘

```mermaid
graph LR
    A[钓鱼邮件投递] --> B[恶意附件/链接]
    B --> C[用户启用宏/点击下载]
    C --> D[Dropper 释放 Dridex/Zeus]
    D --> E[持久化：计划任务/注册表/启动文件夹]
    E --> F[C2 通信下载配置与模块]
    F --> G[Web 注入/表单抓取/键盘记录]
    G --> H[窃取银行凭证/会话 Cookie]
    H --> I[自动化转账/人工洗钱]
    I --> J[离岸账户/加密货币混币]
```

**关键战术技术（ATT&CK 映射）**：
- **Initial Access**：T1566.001 钓鱼邮件（恶意附件）、T1566.002 钓鱼链接
- **Execution**：T1059.005 Visual Basic（Office 宏）、T1204.002 用户执行
- **Persistence**：T1053.005 计划任务、T1547.001 注册表 Run 键
- **Defense Evasion**：T1027 混淆/加密、T1055 进程注入、T1497 虚拟化/沙箱规避
- **Credential Access**：T1056.001 键盘记录、T1185 浏览器会话劫持、T1539 窃取 Web 会话 Cookie
- **Collection**：T1113 屏幕捕获、T1005 本地数据暂存
- **Command & Control**：T1071.001 Web 协议、T1568.002 DGA、T1090.003 多跳代理
- **Exfiltration**：T1041 C2 信道回传
- **Impact**：T1489 服务停止（勒索模块偶发）、T1490 禁用系统恢复

## 制裁实体与人员清单

### 实体制裁（OFAC SDN List）
| 实体名称 | 别名 | 注册地 | 角色 |
|----------|------|--------|------|
| Evil Corp | — | 俄罗斯莫斯科 | 核心犯罪组织 |

### 人员制裁（核心成员）
| 姓名 | 网名/别名 | 角色 | 指控要点 |
|------|-----------|------|----------|
| **Maksim Viktorovich Yakubets** | `aqua`、`tank`、`lucky12345` | 组织领袖、Dridex 主开发 | 统筹运营、恶意软件开发、洗钱网络建设 |
| **Igor Olegovich Turashev** | `igor`、`cmonster` | 核心成员、资金流转管理 | 管理离岸账户网络、协调“钱骡”网络 |

> **司法部起诉书**：2019 年 12 月 5 日，匹兹堡联邦大陪审团对 Yakubets 与 Turashev 提起刑事指控，罪名包括计算机欺诈、电信欺诈、银行欺诈、共谋洗钱等，最高可判处数十年监禁。

## 执法行动意义与影响

### 多部门协同执法新范式
- **司法部**：刑事起诉、引渡请求、资产冻结令
- **财政部 OFAC**：经济制裁、冻结美管辖资产、禁止美人实体交易、二级制裁警示
- **FBI/网络部门**：技术归因、基础设施拆解、国际执法协作
- **国务院**：悬赏通缉（Yakubets 悬赏 **500 万美元**，系网络犯罪嫌疑人最高悬赏纪录）

### 行业启示
1. **归因公开化**：技术归因细节（恶意软件家族、C2 基础设施、人员网名映射）在起诉书中公开，提升威胁情报共享基线
2. **制裁工具化**：将网络犯罪组织纳入 SDN 制裁清单，切断其金融渠道，增加犯罪成本
3. **跨国合作压力**：向俄罗斯施压要求引渡或国内起诉，测试《布达佩斯公约》框架下的合作意愿
4. **私营部门配合**：微软、CrowdStrike、FireEye 等厂商提供技术证据，形成“公私联合归因”模式

## 关联威胁情报与检测指引

### IOC 样例（历史版本，仅供参考）
| 类型 | 值 | 说明 |
|------|-----|------|
| **IP** | `185.14.30.0/24`、`91.219.28.0/24` | 历史 C2/代理段 |
| **Domain** | `*.dridex-c2[.]com`、`*.zeus-panel[.]net` | DGA 生成域名模式 |
| **File Hash** | `a1b2c3d4...` (SHA256) | Dridex V4/V5 样本哈希 |
| **YARA Rule** | `rule Dridex_Generic { ... }` | 通用家族检测规则 |

> **防御建议**：
> - 部署邮件网关沙箱拦截恶意宏文档/脚本附件
> - 终端 EDR 开启行为监控（进程注入、计划任务创建、浏览器内存读取）
> - 网络流量分析识别 DGA 域名、异常 TLS 指纹、C2 心跳周期
> - 账户体系实施 MFA、异地登录风控、大额转账双人复核
> - 定期推送钓鱼演练，提升员工识别能力

## 时间线回顾

| 日期 | 事件 |
|------|------|
| **2011 年** | Dridex 首现（Cridex 变种），Zeus 源码泄露 |
| **2014-2015** | Gameover Zeus 僵尸网络被国际执法行动“托瓦尔行动”拆除，Yakubets 转入地下重组 |
| **2016-2018** | Dridex V4/V5 迭代，引入 P2P、增强反分析，攻击目标扩展至中小企业、医疗、教育机构 |
| **2019-10** | 微软数字犯罪部门(DCU)申请法院令，扣押 Dridex C2 域名，暂时中断部分僵尸网络 |
| **2019-12-05** | **DOJ+Treasury 联合制裁 Evil Corp，公开起诉 Yakubets 与 Turashev** |
| **2020-至今** | Evil Corp 尝试转型：使用 Bitpaymer/WastedLocker 勒索软件、Lockergoga、自研 Cobalt Strike 加载器，继续活跃 |

## 交叉引用与延伸阅读

### 本知识库相关页面
- [[2019-cybersecurity-year-review]] — 2019 年网络安全十大事件复盘，含勒索软件、数据泄露、APT 攻击趋势
- [[360-2019-ransomware-annual-review]] — 360 2019 勒索病毒年度报告，涵盖 GandCrab、GlobeImposter、Buran 等家族分析
- [[buran-ransomware-technical-analysis]] — Buran 勒索病毒技术分析（RDP 爆破、RSA+RC4 加密、持久化、反取证）
- [[armada-collective-ddos-extortion-group]] — Armada Collective DDoS 勒索组织画像，对比网络犯罪与勒索组织 TTPs 差异
- [[apt-detection-deployment-strategy]] — APT 检测能力建设选型指南，适用于高级持续性威胁与组织化网络犯罪的防御体系构建
- [[2019-apt-annual-review]] — 2019 APT 年度复盘，含 Lazarus、APT28、Oilrig 等国家级组织画像，区分 APT 与网络犯罪组织的归因边界

### 外部权威资料
- **U.S. DOJ Press Release**（2019-12-05）：*U.S. Charges Russian “Evil Corp” Hackers with Global Bank Fraud Scheme*
- **U.S. Treasury OFAC Notice**（2019-12-05）：*Treasury Sanctions Evil Corp, the Russia-Based Cybercriminal Group Behind Dridex Malware*
- **FBI Wanted Poster**：Maksim Yakubets（$5M Reward）
- **CrowdStrike Blog**：*Evil Corp: The Dridex Botnet’s Evolution and the Indictment of Maksim Yakubets*
- **MITRE ATT&CK Group G0081**：Evil Corp 官方 TTPs 归档

## 结语

Evil Corp 制裁案标志着**国家级执法力量开始以“金融制裁+刑事起诉+公开归因”组合拳打击网络犯罪组织**。尽管核心成员仍在俄罗斯境内逍遥法外，但该案确立了重要先例：网络犯罪不再仅是技术对抗，而是纳入国家安全与外交博弈的战略议程。防御者应将威胁情报归因能力、跨部门协同响应机制、供应链与金融渠道切断能力纳入常态化建设。

> **更新提示**：本页面基于 2019 年 12 月公开情报编写。Evil Corp 后续演变（勒索软件转型、LockBit 关联、Clop 勒索合作等）请关注后续威胁情报更新页面。

## 来源

- [360数字安全-201909-202001_066](../sources/360数字安全-201909-202001_066.md)
