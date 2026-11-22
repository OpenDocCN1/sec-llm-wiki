---
title: 2020年5月上旬安全快报：Toll集团勒索软件攻击承认数据泄露、Synopsys OSSRA报告开源组件风险激增、Google下架813款蠕虫软件、邮件技术公司遭Maze勒索软件二次攻击、Check
  Point 4月威胁指数AgentTesla/Drivex飙升、RiskBased Security Q1数据泄露量暴增273%创纪录
description: 汇总2020年5月上旬核心安全事件：澳大利亚物流巨头Toll集团勒索软件攻击承认数据泄露、Synopsys OSSRA报告揭示开源组件风险大幅上升、Google
  Play下架813款蠕虫软件、邮件技术公司7个月内二遭Maze勒索软件攻击、Check Point 4月威胁指数显示AgentTesla与Dridex攻击激增、RiskBased
  Security报告Q1数据泄露记录数暴增273%创历史新高。
category: uncategorized
tags:
- 安全快报
- 2020年5月
- 勒索软件
- 数据泄露
- 开源安全
- 蠕虫软件
- 威胁情报
- AgentTesla
- Dridex
- Maze勒索软件
- Toll集团
- Synopsys
- Google Play
- RiskBased Security
- Check Point
date: '2020-05-06'
updated: '2026-11-23'
---
## 概览

本期快报汇总 2020 年 5 月上旬六大核心安全事件，涵盖勒索软件攻击演进、开源供应链风险、移动端隐私威胁、勒索软件重复攻击、威胁态势指数变化及数据泄露宏观统计。整体呈现：**勒索软件从单纯加密转向「窃取+加密」双重勒索模式、开源组件成安全短板、COVID-19 成为社工诱饵主题、数据泄露规模因配置失误呈指数级增长** 四大趋势。

## 核心事件详情

### Toll 集团勒索软件攻击：从「无证据」到承认数据泄露

- **事件主体**：澳大利亚航运物流巨头 Toll Group
- **攻击性质**：勒索软件攻击（具体家族文中未披露）
- **关键转折**：
  - 初期声称「未发现数据被盗证据」
  - 后更新披露：攻击者访问单一企业服务器并下载数据
  - 泄露范围：现任/前任员工信息、企业客户商业协议细节
  - 未泄露：客户运营数据
- **趋势映射**：印证勒索软件向 **「双重勒索」**（窃取数据威胁公开 + 加密勒索）演进，参考 [[silver-terrier-bec-covid19-campaign]] 中 BEC 攻击链的数据窃取手法演变。

### Synopsys OSSRA 2020 报告：开源组件风险全面恶化

- **数据来源**：Synopsys CyRC 对 1,250+ 商业代码库审计
- **核心指标对比**：

| 指标 | 2020 年 | 2019 年 | 变化 |
|------|---------|---------|------|
| 含开源组件代码库占比 | 99% | - | 基线 |
| 组件过期超 4 年或 2 年无维护 | 91% | - | 高风险积压 |
| 含已知漏洞组件代码库占比 | 75% | 60% | **+15pp** |
| 含高危漏洞代码库占比 | 49% | 40% | **+9pp** |
| 开源组件占代码库总量 | 70% | - | 供应链依赖度高 |

- **启示**：开源治理需从「组件清单」推进到「全生命周期漏洞管理」，关联 [[software-download-station-supply-chain-attacks]] 供应链投毒案例中组件复用风险。

### Google Play 下架 813 款「蠕虫软件」

- **定义**：**Creepware（蠕虫软件）** — 非全功能间谍/跟踪软件，但可被滥用于跟踪、骚扰、欺诈、威胁
- **研究来源**：NYU、Cornell Tech、NortonLifeLock 联合论文《人际攻击的各种蠕虫》
- **治理动作**：Google 于 2019 年清理 813 款应用，论文 2020 年 5 月公开
- **意义**：应用商店开始针对「灰色地带」滥用型应用批量治理，区别于传统恶意软件分类。

### 邮件技术公司 7 个月内二遭 Maze 勒索软件攻击

- **攻击组织**：Maze 勒索软件团伙（擅长窃取数据后加密，实施双重勒索）
- **时间线**：前次攻击距今 7 个月
- **本次进展**：
  - 公司声明：第三方安全顾问协助在加密前阻断攻击
  - 当前证据显示数据访问范围有限
  - 调查仍在进行
- **警示**：**重复攻击目标**特征明显，Maze 等团伙建立「受害者档案库」实施二次敲诈，需参考 [[satan-ransomware-variant-analysis-2019]] 中勒索软件持久化运营模式。

### Check Point 2020 年 4 月全球威胁指数：AgentTesla 与 Dridex 飙升

#### 恶意软件 TOP 3 变动
| 排名 | 恶意软件 | 类型 | 影响组织占比 | 关键特征 |
|------|----------|------|--------------|----------|
| 1 | **Dridex** | 银行木马/下载器 | 4% | 3 月首进前十，4 月跃居首位 |
| 2 | **XMRig** | 加密货币挖矿 | - | 3 月榜首，4 月跌至第二 |
| 3 | **AgentTesla** | RAT/信息窃取 | 3% | **新变种窃取 Wi-Fi 密码、Outlook 凭证** |

#### COVID-19 相关攻击活动
- **诱饵主题**：「WHO 紧急通报：首例 COVID-19 疫苗人体测试结果更新」
- **载荷**：AgentTesla 新变种
- **手法**：利用全球热点事件 + 公众恐慌提高点击率
- **关联**：[[silver-terrier-bec-covid19-campaign]] 同期 Silver Terrier 利用 COVID-19 诱饵投递 Lokibot，印证 **疫情题材成通用社工模板**。

#### 漏洞利用 TOP 3
1. **MVPower DVR 远程代码执行** — 影响 46% 组织
2. **OpenSSL TLS/DTLS Heartbeat 信息泄露 (Heartbleed)** — 影响 41%
3. **HTTP Payload 命令行注入** — 影响 40%（含 DrayTek CVE-2020-8515 零日）

### RiskBased Security Q1 2020 数据泄露报告：泄露量暴增 273% 创纪录

- **核心悖论**：
  - 公开披露**事件数同比下降 42%**
  - 泄露**记录总数暴增 273%**，达 **84 亿条**（自 2005 年统计以来同期最高）
- **驱动因素**：
  1. **「超级泄露」单一事件贡献 51 亿条** — 配置错误的 ElasticSearch 集群
  2. **剔除该事件后，记录数仍同比增 48%**，平均每起事件泄露 85 万条
  3. **外部攻击为主导来源**
- **趋势研判**：
  - 2019 初「非法数据泄漏转卖潮」导致披露数临时性激增，2020 初趋势消失
  - **COVID-19 疫情干扰披露节奏**，预计后续披露量将回升至或超越 2019 水平
- **合规启示**：**仅满足合规/监管标准无法阻止泄露**，需建立资产级数据分类分级与泄露监测体系，参考 [[mps-major-personal-info-theft-case]] 50 亿条公民信息泄露案的黑产链条复盘。

## 趋势研判与交叉引用

| 趋势维度 | 本期佐证 | 关联知识页 |
|----------|----------|------------|
| **勒索软件双重勒索常态化** | Toll 承认窃数、Maze 二次攻击、Maze 窃取后加密模式 | [[satan-ransomware-variant-analysis-2019]]、[[silver-terrier-bec-covid19-campaign]] |
| **开源供应链成攻击主战场** | OSSRA: 75% 含已知漏洞、49% 含高危、91% 组件陈旧 | [[software-download-station-supply-chain-attacks]] |
| **疫情题材成通用社工模板** | AgentTesla 伪装 WHO 疫苗邮件、Silver Terrier 伪装疫情钓鱼 | [[silver-terrier-bec-covid19-campaign]] |
| **配置失误引发超级泄露** | 51 亿条 ElasticSearch 裸奔、平均单次泄露 85 万条 | [[mps-major-personal-info-theft-case]]、[[data-breach-45billion-chinese-platforms-analysis]] |
| **信息窃取型恶意软件上位** | AgentTesla(窃 Wi-Fi/Outlook)、Dridex(银行凭证)双双入围 TOP3 | [[thallium-apt37-group-profile]] APT 窃密手法对比 |

## 时间轴定位

- **发布日期**：2020-05-06
- **前序快报**：[[daily-security-digest-20200108]]（2020-01-08）
- **后序快报**：[[daily-security-digest-20200519]]（2020-05-19）
- **同期重大事件**：ISC 2020 系列论坛（[[isc-2020-city-security-forum]]、[[isc-2020-critical-infrastructure-forum]]、[[isc-2020-xdr-analysis-detection-forum]]）于 5 月中旬召开，本期快报为大会威胁态势背景参考。

## 参考来源

- 原文微信公众号文章（文中含 12 张图表，已归档）
- 外媒报道：Toll Group 声明、Synopsys OSSRA 报告、Google Play 下架公告、邮件技术公司声明、Check Point Research 4 月威胁指数、RiskBased Security Q1 2020 数据泄露报告

## 来源

- [360数字安全-202001-202009_162](../sources/360数字安全-202001-202009_162.md)
