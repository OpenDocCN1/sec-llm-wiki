---
title: 三菱电机遭大规模网络攻击致个人及客户信息疑似外泄
description: 日本三菱电机公司遭受大规模网络攻击，导致个人及客户信息可能外泄。经调查确认，受攻击的电脑和服务器中不包含防卫、电力、铁路等高机密基础设施信息。攻击手法巧妙，调查持续至今。
category: ai-security
tags:
- 三菱电机
- 网络攻击
- 信息泄露
- 关键基础设施安全
- 供应链安全
- 威胁情报
- APT攻击
- 日本自卫队
- 防卫装备厅
- 301在路上
date: 2020-01-23
updated: '2026-11-26'
---

## 事件概述

2020年1月，日本大型综合电机制造商**三菱电机**披露遭受大规模网络攻击，导致**个人及客户等信息可能外泄**。据公司内部调查发现，遭到非法访问的电脑和服务器中，**不包含关于防卫、电力、铁路等基础设施运用之类机密性高的信息**。攻击手法巧妙，调查工作自2019年6月发现可疑迹象以来持续至今。

## 事件时间线

| 时间节点 | 关键事件 |
|----------|----------|
| 2019年6月 | 三菱电机国内服务器等设备被发现可疑迹象 |
| 2019年6月后 | 公司实施内部调查，在总部、事业总部和总公司管理部门发现非法访问迹象 |
| 2020年1月20日 | 三菱电机发布公告承认遭受大规模网络攻击，否认防卫及基础设施机密泄露 |
| 2020年1月23日 | 301在路上微信公众号发布安全快报披露该事件 |
| 持续中 | 因攻击手法巧妙，调查仍在继续 |

## 核心影响分析

### 泄露信息范围
- **确认可能外泄**：个人信息、客户信息
- **经调查未受影响**：防卫、电力、铁路等社会基础设施相关的高机密信息
- **调查状态**：因攻击手法巧妙，全面影响评估仍在进行中

### 攻击特征研判
- **长期潜伏**：从2019年6月发现异常至公开披露长达7个月
- **横向移动**：波及总部、事业总部、总公司管理部门多个网络区域
- **规避检测**：攻击手法巧妙，导致调查周期延长，取证难度大
- **目标明确**：虽未窃取最高机密，但大规模窃取个人及客户数据表明具备数据窃取能力

## 关联威胁情报背景

### APT组织针对日企防卫供应链的攻击模式
此类攻击常见于国家级APT组织，典型特征包括：
- **长期驻留**：攻击者在目标网络持续潜伏数月甚至数年
- **定向窃取**：精准定位投标文档、技术图纸、测试报告等高价值资产
- **多跳转移**：通过跳板服务器、云存储、合法服务外泄数据

> 相关APT组织画像可参考：[[darkhotel-apt-c-06-group-profile]]、[[apt-c-06-darkhotel-group-profile]]、[[transparent-tribe-apt-group-profile]]、[[lotus-blossom-apt-group]]

### 关键基础设施供应链攻击趋势
三菱电机事件印证了全球关键基础设施面临的供应链威胁演进：
- **从IT向OT渗透**：利用IT/OT边界防护薄弱实施横向移动
- **核心供应商成高价值目标**：防卫工业基础企业成为APT组织重点攻击对象
- **否认-承认的信息战博弈**：受害方早期声明常因取证深度不足而被后续证据推翻

> 详细趋势分析见：[[critical-infrastructure-cyber-attack-trends]]、[[industrial-internet-security-risk-framework]]、[[360-industrial-internet-security-brain-electric-power]]

## 同期安全态势关联（2020年1月23日快报其他事件）

同期《301在路上》安全快报还记录了多起关基/供应链安全事件，形成威胁态势共振：
- **伊朗通信网络遭DDoS攻击导致全国性断网** → 国家级基础设施抗压能力测试
- **马斯特里赫特大学支付30比特币赎金解密（TA505组织）** → 勒索软件盯上教育/科研机构知识资产
- **51.5万台设备Telnet凭证泄露（DDoS僵尸网络升级）** → 物联网设备成攻击基础设施主要来源
- **LF Energy发布开放智能电网平台GXF** → 电力行业开源供应链安全治理新挑战
- **Edison邮件应用出售用户收件箱数据** → 供应链下游数据合规风险

> 完整快报见：[[daily-security-digest-20200123]]

## 防御与响应建议

### 针对防卫/关基企业的专项加固
1. **敏感文档全生命周期管控**
   - 文档分级分类与水印溯源
   - 离线/隔离环境编制核心技术文档
   - 文件传输加密与访问审计

2. **供应商安全准入与持续监测**
   - 核心供应商纳入安全大脑威胁感知体系
   - 定期开展实战化红蓝对抗演练
   - 建立供应链安全事件联合应急机制

3. **攻击溯源与归因能力建设**
   - 部署网络空间测绘与资产暴露面持续监测
   - 接入威胁情报平台实现IOC自动关联告警
   - 建立APT攻击战术技术（TTPs）本地化知识库

> 技术参考：[[360-security-brain-ai-cloud-threat-intelligence]]、[[360-quake-extended-threat-intelligence-application]]、[[isc-2020-threat-intelligence-forum]]

### 事件响应流程优化
- **早期披露审慎原则**：未完成全链路取证前，避免发布「无敏感数据泄露」的确定性结论
- **多方协同取证机制**：企业-CERT-行业监管-情报机构四方联动
- **影响评估量化模型**：建立「技术参数泄露-装备体系风险」的定量评估方法论

## 知识图谱交叉引用

| 领域 | 相关知识页面 |
|------|-------------|
| APT攻击溯源 | [[darkhotel-apt-c-06-group-profile]]、[[apt-c-06-darkhotel-group-profile]]、[[sangfor-vpn-update-hijack-darkhotel-2020]]、[[transparent-tribe-apt-group-profile]]、[[lotus-blossom-apt-group]] |
| 关键基础设施防护 | [[critical-infrastructure-cyber-attack-trends]]、[[industrial-internet-security-risk-framework]]、[[360-industrial-internet-security-brain]]、[[360-industrial-internet-security-brain-electric-power]] |
| 威胁情报与测绘 | [[360-security-brain-ai-cloud-threat-intelligence]]、[[360-quake-extended-threat-intelligence-application]]、[[isc-2020-threat-intelligence-forum]]、[[cyberspace-surveying-mapping-theory-framework]] |
| 供应链安全 | [[software-download-station-supply-chain-attacks]]、[[synopsys-ossra-2020-report]]、[[comtech-modem-edmac-replay-attack]] |
| 勒索软件与僵尸网络 | [[buran-ransomware-technical-analysis]]、[[nemty-ransomware-technical-analysis]]、[[wannaren-ransomware-analysis]]、[[fsb-contractor-fronton-botnet-case-2019]] |
| 安全运营与应急响应 | [[isc2020-emergency-response-security-operations-forum]]、[[isc2021-360soc-security-operations]]、[[360-attack-deception-defense-service]] |

## 参考来源
- 301在路上微信公众号：《快报⁵⁰丨三菱公司遭网络攻击自卫队装备品信息或外泄》（2020-01-23）
- 三菱电机2020-01-20网络攻击披露公告
- 日本防卫省/防卫装备厅后续跟进披露

## 来源

- [360数字安全-202001-202009_424](../sources/360数字安全-202001-202009_424.md)
- [360数字安全-202001-202009_471](../sources/360数字安全-202001-202009_471.md)
