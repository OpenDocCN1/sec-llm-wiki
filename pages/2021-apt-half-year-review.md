---
title: 2021年上半年全球APT攻击态势研究报告
description: 360高级威胁研究院发布的2021年上半年全球APT攻击态势研究报告，披露492份公开报告、90个APT组织、17个新发现组织，0day利用创历史新高，勒索软件APT化威胁关键基础设施，境外APT针对中国政府、国防军工、科研教育持续高强度攻击，新增APT-C-59、APT-C-60两个组织画像。
category: ai-security
tags:
- APT攻击
- 威胁情报
- 360高级威胁研究院
- 0day漏洞
- 勒索软件
- 关键基础设施安全
- 供应链攻击
- APT-C-59
- APT-C-60
- 2021年
date: '2021-07-01'
updated: '2026-11-27'
---

## 概述

2021年上半年，全球高级持续性威胁（APT）整体形势依然严峻。360高级威胁研究院发布《2021年上半年全球高级持续性威胁（APT）研究报告》，系统复盘上半年全球APT攻击态势。报告显示：**全球公开报告数量492篇，涉及APT组织90个，首次披露组织17个**，无论报告数量还是组织数量均超过去年同期。

报告指出，APT攻击活动重点关注政治、经济等时事热点，目标主要针对政府、国防军工、科研等行业领域。围绕“新冠疫情”的攻击活动继续处于高位；上半年利用的**0day漏洞数量已超过去年全年总和，达到历史新高**；针对美国最大燃油管道运营商和爱尔兰卫生服务部门的勒索攻击事件，体现出**勒索攻击不断APT化**的发展趋势，勒索威胁逐渐上升到事关国家安全的层面。

## 全球攻击态势核心发现

### 报告与组织规模创新高

| 指标 | 2021年上半年 | 同比趋势 |
|------|-------------|---------|
| 公开报告数量 | 492篇 | 大幅增加 |
| 涉及APT组织 | 90个 | 大幅增加 |
| 首次披露组织 | 17个 | 新增 |

### 0day漏洞利用爆发

- 上半年攻击活动中利用的0day漏洞数量**超过去年全年总和**，创历史新高
- **Exchange 0day漏洞攻击爆发**，中国亦是主要受害者之一
- 典型案例：[[cve-2021-26411]] 等0day被APT-C-59等组织在野利用

### 勒索软件APT化威胁关键基础设施

- **勒索攻击APT化**：高级威胁技术、定向攻击手段层出不穷
- **关键基础设施成为核心目标**：美国最大燃油管道运营商、爱尔兰卫生服务部门遭重创
- **双重勒索成主流**：信息泄露+加密勒索，危害加剧
- 相关家族演进：[[ransomware-history-30-year-evolution]]、[[wannaren-ransomware-analysis]]、[[nemty-ransomware-technical-analysis]]、[[buran-ransomware-technical-analysis]]

### APT组织与安全机构正面对抗升级

- 境外APT组织 **APT-C-26** 针对安全研究人员发起社会工程学定向攻击
- 该攻击活动至少筹划了一年以上，体现对抗升级趋势

## 针对中国地区的APT攻击态势

### 总体特征

- 境外APT组织针对中国攻击**持续活跃，较去年同期大幅上升**
- 360累计发现**46个其他国家背景的APT组织**，监测到**3600多次**对中国的国家级网络攻击
- 上半年捕获到曾对中国地区发起攻击的组织**12个**，其中**首次发现2个**：
  - **APT-C-59 (芜琼洞)**：详见 [[apt-c-59-wu-qiong-dong-profile]]
  - **APT-C-60 (伪猎者)**：新增组织画像

### 重点攻击目标行业

```mermaid
pie title 2021上半年中国地区受影响行业分布
    "政府" : 35
    "教育/科研" : 30
    "国防军工" : 15
    "医疗卫生" : 10
    "媒体" : 5
    "其他" : 5
```

- **政府、教育、科研是重灾区**，受攻击影响占整体超七成
- **医疗、媒体威胁凸显**：4月南亚、东南亚疫情反弹期间，APT-C-00、APT-C-08、APT-C-59等组织针对医疗卫生机构攻击异常活跃
- **高等学校攻击实则瞄准国防军工和科技创新体系**：通过横向领域渗透实现对目标行业攻击

### 地区来源分布

- 来自**东亚、南亚和东南亚**的APT组织针对中国攻击最为活跃
- 典型组织画像：
  - [[apt-c-01-poison-cloud-vine-profile]] (毒云藤)
  - [[apt-c-06-darkhotel-group-profile]] / [[darkhotel-apt-c-06-group-profile]] (Darkhotel)
  - [[apt-c-08-mobile-attack-analysis]] (蔓灵花)
  - [[apt-c-55-kimsuky-group-profile]] (Kimsuky)
  - [[lotus-blossom-apt-group]] (海莲花/APT-C-00)
  - [[sidewinder-apt-android-exploitation-cve-2019-2215]] (SideWinder/响尾蛇)

## 重点攻击战场形势分析

### 城市数字化转型下APT威胁加剧

- 针对**城市区域性**的攻击威胁持续不断
- 万物互联下，**智慧城市攻击面持续扩大**
- 相关建设参考：[[360-city-security-group-new-infrastructure-strategy]]、[[beijing-new-infrastructure-security-plan-2020]]

### ICT供应链攻击威胁进一步升级

1. **优先针对目标行业头部供应商**
2. **新型供应链攻击**：针对**中介招标代理机构**的攻击愈发频繁
- 典型案例：[[sangfor-vpn-update-hijack-darkhotel-2020]] (深信服VPN供应链劫持)
- 供应链安全参考：[[software-download-station-supply-chain-attacks]]、[[industrial-internet-security-risk-framework]]

### 时事热点跟进攻击高频化

上半年针对时事热点的跟进频次和细分粒度明显超过去年同期，涉及热点事件多达十多起：
- 3月个税申报
- 6月航天热点
- 疫情防控、疫苗接种
- 两会期间等

### 攻击手法演进

| 攻击手法 | 特征描述 | 典型关联 |
|---------|---------|---------|
| 仿冒邮箱钓鱼 | 仿冒目标单位邮箱系统，社工窃取账号密码 | [[social-engineering-attack-techniques]] |
| 0day在野利用 | Exchange等高危漏洞大规模利用 | [[cve-2021-26411]] |
| 勒索APT化 | 定向投递+横向移动+双重勒索 | [[ransomware-history-30-year-evolution]] |
| 供应链投毒 | 劫持更新通道、中介代理机构 | [[sangfor-vpn-update-hijack-darkhotel-2020]] |

## 360高级威胁研究院能力支撑

**360高级威胁研究院**是360政企安全集团核心能力支持部门，由资深安全专家组成，专注高级威胁的发现、防御、处置和研究。核心战果：

- 全球范围内率先捕获**双杀**、**双星**、**噩梦公式**等多起业界知名0day在野攻击
- 独家披露多个国家级APT组织高级行动
- 赢得业内外广泛认可，为360保障国家网络安全提供有力支撑

相关技术体系：
- [[360-security-brain-ai-cloud-threat-intelligence]] (威胁情报云)
- [[360-quake-jarm-tls-fingerprinting]] (网络空间测绘溯源)
- [[360-vision-facial-recognition-security-ecosystem]] (关键基础设施防护)
- [[isc-2020-threat-intelligence-forum]] (威胁情报驱动安全能力建设)

## 形势研判与建议

### 后疫情时代挑战

- 疫情加速全球政治经济格局重塑，世界经济重心东移趋势日显
- 大国博弈更加激烈，**国家级网络攻击数量、活跃度、技战术复杂度或将超过以往**
- “十四五”开局之年，数字经济进入新发展阶段，网络安全建设面临新挑战

### 防御建议方向

1. **构建实战化攻防演练体系**：参考 [[360-attack-defense-strategy-cyber-range]] “知立打”战略
2. **强化关键基础设施防护**：[[360-industrial-internet-security-brain-electric-power]] 电力行业实践
3. **提升威胁情报感知与溯源能力**：[[360-quake-extended-threat-intelligence-application]] ASM三空间映射
4. **深化供应链安全治理**：[[cybersecurity-review-measures-interpretation]] 网络安全审查合规
5. **推进城市数字化转型安全**：[[360-city-security-group-new-infrastructure-strategy]] 双体系闭环
6. **强化人才培养与生态共建**：[[360-k12-cybersecurity-talent-cultivation]]、[[360-northeastern-university-talent-base]]

## 交叉引用索引

### APT组织画像库
- [[apt-c-59-wu-qiong-dong-profile]] (本报告新增)
- [[apt-c-01-poison-cloud-vine-profile]]
- [[apt-c-06-darkhotel-group-profile]] / [[darkhotel-apt-c-06-group-profile]]
- [[apt-c-08-mobile-attack-analysis]]
- [[apt-c-39-cia-vault7-attribution]]
- [[apt-c-42-wellmess-magic-mouse]]
- [[apt-c-55-kimsuky-group-profile]]
- [[apt28-fancy-bear-gru-unit-26165-profile]]
- [[apt33-elfin-iranian-apt-ics-targeting]]
- [[lotus-blossom-apt-group]]
- [[sidewinder-apt-android-exploitation-cve-2019-2215]]
- [[transparent-tribe-apt-group-profile]]
- [[gamaredon-apt-ukraine-targeting]]
- [[gallium-apt-telecom-targeting]]

### 360核心安全能力
- [[360-security-brain-ai-cloud-threat-intelligence]]
- [[360-security-brain-bigdata-cloud]]
- [[360-security-brain-expert-cloud]]
- [[360-quake-extended-threat-intelligence-application]]
- [[360-attack-deception-defense-service]]
- [[360-security-guard-lateral-movement-protection]]

### 相关年度报告对比
- [[2019-apt-annual-review]] (2019年度APT复盘)
- [[2022-cybersecurity-year-review]] (2022年度网络安全回顾)
- [[360-2019-ransomware-annual-review]] (2019勒索病毒年度报告)

### 关键基础设施防护实践
- [[360-industrial-internet-security-brain-electric-power]]
- [[5g-mobile-communication-security-challenges]]
- [[automotive-security-fundamentals]]
- [[360-medical-cybersecurity-new-normal-strategy]]

## 来源

- [360数字安全-202009-202112_041](../sources/360数字安全-202009-202112_041.md)
