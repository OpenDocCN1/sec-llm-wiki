---
title: 三菱电机遭受网络攻击导致自卫队装备竞标信息疑似外泄
description: 日本三菱电机公司遭受大规模网络攻击，导致与自卫队装备品试制相关的竞标信息（含性能指标、评估标准等注意信息）可能外泄。防卫装备厅正评估对安全保障的影响，三菱电机此前曾否认防卫基础设施信息泄露。
category: ai-security
tags:
- 三菱电机
- 网络攻击
- 信息泄露
- 日本自卫队
- 防卫装备厅
- 竞标信息
- 关键基础设施安全
- 供应链安全
- 威胁情报
- 301在路上
date: 2020-01-23
updated: '2026-11-25'
---

## 事件概述

2020年1月，日本防卫省披露，**三菱电机公司**遭受大规模网络攻击，导致与**自卫队装备品试制**相关的竞标信息可能已外泄。泄露信息包含试制品所需性能指标及竞标评估标准等被标记为「注意信息」的敏感内容。三菱电机在该竞标中未中标，合同由其他企业签署。防卫装备厅正在详细调查此次泄露对国家安全保障的具体影响。

## 事件时间线

| 时间 | 关键节点 |
|------|----------|
| 2020-01-20 | 三菱电机发布公告称遭受大规模网络攻击，**否认**防卫及电力等社会基础设施信息发生泄露 |
| 2020-01-23 | 日本防卫省正式披露：竞标信息**可能已外泄**，防卫装备厅承认「可能起因于当时的攻击」 |
| 事发后 | 防卫装备厅表示：「根据开发的不同阶段，性能可能发生变化，正在详查对安全保障方面的影响」 |

## 核心影响分析

### 泄露信息性质与分级
- **信息类型**：自卫队装备品试制竞标文件
- **敏感等级**：「注意情報」—— 需谨慎处理的敏感信息
- **具体内容**：
  - 试制品所需性能指标（规格参数、技术指标）
  - 竞标评估标准（评分体系、技术门槛、价格权重）

### 安全保障影响评估维度
防卫装备厅正从以下维度开展影响研判：
- **技术参数暴露风险**：性能指标泄露可能使潜在对手掌握装备技术边界
- **采购流程完整性**：评估标准外泄可能影响后续招标公平性及供应链安全
- **关联系统牵连**：三菱电机作为防卫/电力基础设施核心供应商，其内网失陷可能波及在役系统维护数据

### 供应链安全启示
- **核心供应商成高价值目标**：防卫工业基础企业成为APT组织重点攻击对象
- **竞标阶段成弱环节**：投标准备期涉及大量敏感技术文档流转，防护往往弱于生产环境
- **否认声明的时效性**：企业早期基于可见证据的「无泄露」判断，可能因攻击者潜伏窃取而失效

## 关联威胁情报背景

### APT组织针对防卫供应链的攻击模式
此类攻击常见于国家级APT组织，典型特征包括：
- **长期潜伏**：攻击者在目标网络持续驻留数月甚至数年
- **定向窃取**：精准定位竞标文档、技术图纸、测试报告等高价值资产
- **多跳转移**：通过跳板服务器、云存储、合法服务（如GitHub、OneDrive）外泄数据

> 相关APT组织画像可参考：[[darkhotel-apt-c-06-group-profile]]、[[apt-c-06-darkhotel-group-profile]]、[[transparent-tribe-apt-group-profile]]、[[lotus-blossom-apt-group]]

### 关键基础设施供应链攻击趋势
三菱电机事件印证了全球关键基础设施面临的供应链威胁演进：
- **从生产网向办公网/研发网渗透**：利用IT/OT边界防护薄弱实施横向移动
- **竞标/采购环节成新攻击面**：招投标平台、供应商门户、技术交流会议成为情报收集切入点
- **否认-承认的信息战博弈**：受害方早期声明常因取证深度不足而被后续证据推翻

> 详细趋势分析见：[[critical-infrastructure-cyber-attack-trends]]、[[industrial-internet-security-risk-framework]]

## 防御与响应建议

### 针对防卫/关基企业的专项加固
1. **竞标敏感文档全生命周期管控**
   - 文档分级分类与水印溯源
   - 离线/隔离环境编制核心技术标书
   - 投标文件传输加密与访问审计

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

## 同期安全态势关联（2020年1月23日快报其他事件）

同期《301在路上》安全快报还记录了多起关基/供应链安全事件，形成威胁态势共振：
- **伊朗通信网络遭DDoS攻击导致全国性断网** → 国家级基础设施抗压能力测试
- **马斯特里赫特大学支付30比特币赎金解密（TA505组织）** → 勒索软件盯上教育/科研机构知识资产
- **51.5万台设备Telnet凭证泄露（DDoS僵尸网络升级）** → 物联网设备成攻击基础设施主要来源
- **LF Energy发布开放智能电网平台GXF** → 电力行业开源供应链安全治理新挑战
- **Edison邮件应用出售用户收件箱数据** → 供应链下游数据合规风险

> 完整快报见：[[daily-security-digest-20200123]]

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
- 日本防卫省/防卫装备厅官方声明
- 三菱电机2020-01-20网络攻击披露公告

## 来源

- [360数字安全-202001-202009_424](../sources/360数字安全-202001-202009_424.md)
