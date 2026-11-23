---
title: 301在路上安全快报第79期：英国印刷商Doxzoo AWS S3桶泄露美英军事机密、美司法部打击COVID-19疫苗诈骗、俄罗斯拟禁发行加密货币、TA505针对德企投递木马简历、Finastra遭勒索软件攻击、Windows
  Defender扫描跳过漏洞、LILIN DVR三个零日漏洞被僵尸网络利用半年、Firefox为访问抗疫政府站点恢复TLS 1.0/1.1支持
description: 301在路上微信公众号2020年3月发布的第79期安全快报，汇总英国印刷商Doxzoo云存储配置错误泄露军事机密、美国司法部首次打击新冠疫苗诈骗网站、俄罗斯央行拟禁止加密货币发行、TA505组织针对德国企业投递木马简历、金融科技公司Finastra遭勒索软件攻击、Windows
  Defender扫描跳过项目漏洞、LILIN DVR三个零日漏洞被多个僵尸网络秘密利用超六个月、Firefox为保障疫情信息访问恢复TLS 1.0/1.1支持等八大安全热点事件。
category: ai-security
tags:
- 301在路上
- 安全快报
- 数据泄露
- 供应链攻击
- 云存储配置错误
- 网络诈骗
- 新冠疫情
- 加密货币监管
- APT攻击
- 勒索软件
- 浏览器安全
- 物联网安全
- 零日漏洞
- 僵尸网络
- TLS协议
date: '2020-03-12'
updated: '2026-11-24'
---

## 概述

本期安全快报为301在路上微信公众号第79期，发布于2020年3月中旬。内容涵盖云存储配置错误导致的军事机密泄露、疫情背景下的网络诈骗打击、加密货币监管政策变化、APT组织定向攻击、金融领域勒索软件事件、杀毒软件功能缺陷、物联网设备零日漏洞长期被利用、浏览器安全策略为公共卫生危机妥协等八个维度的安全热点事件，反映了2020年3月网络安全威胁态势在疫情催化下的多样性与复杂性。

## 英国印刷商Doxzoo AWS S3桶泄露美英军事机密

### 事件概况
英国文档打印装订公司Doxzoo因使用的AWS S3存储桶未受保护，暴露343 GB数据，含270,000多条记录，可能影响10万+用户。泄露数据包含美国和英国军方内部文件（部分为机密级）、印度/尼日利亚/斯里兰卡相关文件，以及众多知名客户（大学、《财富》500强企业、军事分支机构）的打印作业。

### 泄露数据详情
- **军事敏感文件**：美英两国内部军事文档，含机密资料
- **客户打印作业**：大学、跨国企业、军事机构的文档打印记录
- **个人身份信息**：涉及10万+用户的个人数据

### 根因分析
云存储桶配置错误（Public Access），属于典型的**云基础设施误配置**导致的数据泄露。第三方供应商（印刷商）的安全失效导致上游核心机构数据外溢，印证了供应链攻击面向云服务配置管理薄弱环节延伸的趋势。

### 关联洞察
参考[[critical-infrastructure-cyber-attack-trends]]中关于云基础设施滥用与供应链攻击的复盘，以及[[301-data-security-internet-finance]]对数据供应链安全的分析。[[us-birth-certificate-data-leak-2019]]、[[elasticsearch-2-7b-email-leak-2019]]同属AWS S3/云存储误配置导致的大规模泄露案例。

## 美国司法部打击COVID-19疫苗诈骗网站

### 事件概况
美国司法部在联邦法院提起首例行动，打击利用COVID-19疫情实施在线欺诈的网站。该网站谎称提供世卫组织疫苗试剂盒，仅收4.95美元运费，实则窃取受害者信用卡信息。

### 指控与行动
- **罪名**：电信欺诈
- **司法部表态**：将动用一切政府资源迅速采取行动、予以惩处
- **诈骗套路**：利用公众对疫情的恐慌与混乱，伪装官方疫苗分发渠道实施财务诈骗

### 威胁情报价值
疫情主题已成为社会工程学攻击的核心诱饵。参考[[covid19-pandemic-fraud-schemes]]中360安全大脑统计的疫情期诈骗趋势（3243例有效举报、同比增47%），以及[[cisa-ncsc-joint-alert-covid19-2020]]美英联合发布的疫情网络安全警报。

## 俄罗斯拟禁止发行加密货币

### 政策动向
俄罗斯央行法律事务负责人Alexey Guznov透露，即将发布的《数字资产法案》将包含禁止发行和销售加密货币的条款。央行从金融稳定、反洗钱、消费者保护三个维度论证合法化运营风险。

### 条款细节
- 禁止机构组织加密货币发行与流通推广
- 明确违反禁令的法律责任
- **但承认无法禁止个人持有比特币等加密货币**，持有本身不予惩罚

### 行业背景
俄罗斯监管态度趋严，与全球主要经济体加密资产监管框架构建同步。参考[[bayrob-group-cybercrime-sentencing-2019]]、[[evil-corp-sanctions-2019]]中涉及加密货币的网络犯罪洗钱链条分析。

## TA505针对德企投递木马简历

### 攻击画像
- **组织**：TA505（疑与俄罗斯有关）
- **目标**：德语区企业人力资源部门
- **时间**：2019年6月开始持续
- **载体**：伪造求职邮件，附带恶意简历附件（通过vodafonemail.de发送）

### 攻击链技术细节
1. **初始访问**：简历文件内嵌脚本，运行后下载后续载荷，采集主机指纹（安装程序、计算机名、域信息）
2. **凭据窃取**：从浏览器、邮件客户端、Cookie、信用卡数据中收集保存凭据
3. **防御规避**：杀死任务主机与DLL主机进程
4. **数据外泄**：窃取凭据打包上传至C2服务器
5. **持久化**：创建计划任务作为心跳信标
6. **痕迹清理**：BAT文件删除入侵痕迹

### 威胁情报关联
TA505长期活跃于金融犯罪与勒索软件分发领域。参考[[darkhotel-apt-c-06-group-profile]]、[[apt-c-08-mobile-attack-analysis]]、[[gallium-apt-telecom-targeting]]等APT组织画像分析方法论，以及[[ransomware-history-30-year-evolution]]中TA505分发Dridex/Clop勒索软件的历史关联。

## Finastra遭勒索软件攻击导致服务中断

### 事件概况
英国金融科技公司Finastra遭遇网络攻击，被迫下线部分服务器，服务中断。公司回应特征表明为**勒索软件攻击**。Finastra为全球核心银行系统供应商，客户含多家大型银行。

### 影响评估
- 供应链风险：核心银行IT供应商失陷可能波及下游金融机构
- 数据泄露风险：勒索软件双重勒索模式下客户敏感数据面临外泄威胁
- 业务连续性：金融基础设施关键节点中断的系统性风险

### 关联案例
参考[[ransomware-history-30-year-evolution]]、[[buran-ransomware-technical-analysis]]、[[nemty-ransomware-technical-analysis]]、[[wannaren-ransomware-analysis]]、[[360-security-awareness-ransomware]]中勒索软件家族演进、技术特征与应急响应体系。[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]]展示供应链入口（VPN漏洞）被勒索组织利用的实战案例。

## Windows Defender扫描跳过漏洞

### 现象描述
Windows Defender更新后出现"Items Skipped During Scan"（扫描过程中跳过项目）提示，扫描几分钟即结束并报告"未发现威胁"。不确定跳过的是哪些项目，亦不排除提示为误报但实际扫描已完成的可能性。

### 技术影响
- 杀毒核心功能可靠性存疑
- 企业端点防护基线失效风险
- 微软官方尚未发布详细技术说明与修复时间表

### 关联防御体系
参考[[360-local-security-brain]]中360本地安全大脑对Win7停服后提供免疫补丁/虚拟补丁的实践，以及[[360-security-guard-lateral-movement-protection]]依托威胁情报的横向渗透防护能力，对单一厂商端点防护失效的补充防御思路。

## LILIN DVR三个零日漏洞被僵尸网络秘密利用超半年

### 漏洞详情
LILIN数字视频录像机（DVR）存在三个零日漏洞，至少三个僵尸网络运营商在2020年2月官方修复前已秘密利用超6个月：

| 漏洞编号 | 类型 | 利用方式 |
|----------|------|----------|
| 1 | NTPUpdate进程命令注入 | 注入并执行系统命令 |
| 2 | 硬编码凭证（root/icatch99、report/8Jg0SR8K50） | 通过FTP配置同步执行命令 |
| 3 | 硬编码凭证（同前） | 通过NTP服务配置执行命令 |

### 设备与攻击面
- **设备定位**：企业网络内汇聚CCTV/IP摄像头视频流的存储设备
- **暴露面**：直接连接企业内网，攻破后可横向移动
- **僵尸网络利用**：纳入僵尸网络用于DDoS、代理、进一步渗透

### 物联网安全启示
- 硬编码凭证、未授权命令执行是IoT设备通病
- 长期在野零日利用凸显**漏洞感知与资产测绘滞后**
- 参考[[iot-device-security-myth-ghost-lab]]、[[iot-security-certification-landscape-china]]、[[blink-camera-vulnerabilities-tenable-2019]]、[[childrens-smartwatch-security-vulnerabilities]]物联网设备安全现状分析
- [[critical-infrastructure-cyber-attack-trends]]、[[fsb-contractor-fronton-botnet-case-2019]]中Mirai/Fronton等IoT僵尸网络演进脉络
- [[360-quake-jarm-tls-fingerprinting]]、[[quake-cdn-asset-discovery-capabilities]]网络空间测绘对暴露设备的发现能力

## Firefox为访问抗疫政府站点恢复TLS 1.0/1.1支持

### 背景与决策
Firefox 74（3月初发布）默认禁用TLS 1.0/1.1，但Mozilla随即在后续版本恢复支持。**原因**：众多政府发布COVID-19信息的官方网站仍运行旧版TLS，禁用导致公众无法访问关键疫情信息。

### 技术权衡
- **安全性妥协**：已知弱协议（BEAST、POODLE等攻击风险）重新启用
- **可用性优先**：公共卫生危机下信息触达优先于传输层安全基线
- **临时性措施**：Mozilla声明恢复时间未定，旨在过渡期保障访问

### 行业趋势对比
主流浏览器厂商（Mozilla、Google、Apple、Microsoft）原计划2020上半年全面弃用TLS 1.0/1.1。疫情导致时间表被迫调整。参考[[doh-impact-enterprise-dns-security]]、[[5g-mobile-communication-security-challenges]]中传输层安全演进与企业网络监控盲区分析，以及[[rsac-2020-cybersecurity-trends-analysis]]零信任架构下TLS检测的重要性。

## 知识关联图谱

| 事件分类 | 核心实体/标签 | 关联知识页面 | 关联维度 |
|----------|--------------|--------------|----------|
| 云存储误配置数据泄露 | Doxzoo、AWS S3、军事机密、供应链 | [[critical-infrastructure-cyber-attack-trends]]、[[301-data-security-internet-finance]]、[[us-birth-certificate-data-leak-2019]]、[[elasticsearch-2-7b-email-leak-2019]] | 云基础设施安全基线、第三方风险管理、供应链攻击面 |
| 疫情主题网络诈骗 | 美国司法部、COVID-19、疫苗诈骗、电信欺诈 | [[covid19-pandemic-fraud-schemes]]、[[cisa-ncsc-joint-alert-covid19-2020]]、[[social-engineering-attack-techniques]] | 社会工程学诱饵演进、执法打击协作、威胁情报预警 |
| 加密货币监管政策 | 俄罗斯央行、数字资产法案、禁止发行、反洗钱 | [[bayrob-group-cybercrime-sentencing-2019]]、[[evil-corp-sanctions-2019]]、[[critical-infrastructure-cyber-attack-trends]] | 网络犯罪洗钱链条、监管框架构建、金融稳定风险 |
| APT定向攻击 | TA505、木马简历、凭据窃取、德国企业 | [[darkhotel-apt-c-06-group-profile]]、[[apt-c-08-mobile-attack-analysis]]、[[gallium-apt-telecom-targeting]]、[[zerocleare-wiper-malware-apt34]] | 攻击链技术解析、归因分析方法论、威胁情报画像 |
| 金融供应链勒索攻击 | Finastra、核心银行系统、双重勒索、服务中断 | [[ransomware-history-30-year-evolution]]、[[buran-ransomware-technical-analysis]]、[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]]、[[360-security-awareness-ransomware]] | 勒索家族演进、供应链入口利用、应急响应体系、金融基础设施韧性 |
| 端点防护功能缺陷 | Windows Defender、扫描跳过、可靠性危机 | [[360-local-security-brain]]、[[360-security-guard-lateral-movement-protection]]、[[360-security-brain-ai-cloud-threat-intelligence]] | 多层防御补充、威胁情报驱动防护、本地安全大脑兜底能力 |
| 物联网零日长期在野利用 | LILIN DVR、三个零日、僵尸网络、硬编码凭证 | [[iot-device-security-myth-ghost-lab]]、[[iot-security-certification-landscape-china]]、[[blink-camera-vulnerabilities-tenable-2019]]、[[critical-infrastructure-cyber-attack-trends]]、[[fsb-contractor-fronton-botnet-case-2019]]、[[360-quake-jarm-tls-fingerprinting]] | IoT设备安全通病、漏洞感知滞后、网络空间测绘发现能力、僵尸网络演进 |
| 浏览器安全策略妥协 | Firefox、TLS 1.0/1.1、COVID-19政府站点、可用性优先 | [[doh-impact-enterprise-dns-security]]、[[5g-mobile-communication-security-challenges]]、[[rsac-2020-cybersecurity-trends-analysis]] | 传输层安全基线演进、企业网络监控适配、零信任下的TLS检测需求 |

## 回顾与展望

本期快报八个事件勾勒出2020年3月疫情催化下的网络安全威胁全景：

1. **云配置错误成泄露主因**：Doxzoo案例再证供应链上游云资源配置管理是数据安全薄弱环节，需建立跨组织的云安全基线审计机制
2. **疫情重塑威胁图谱**：诈骗诱饵、浏览器策略、远程办公攻击面（参考[[remote-work-security-covid19-20200210]]）三大维度同步变异，威胁情报需具备"危机感知-快速画像-动态调整"能力
3. **APT攻击工程化、商业化**：TA505利用HR招聘流程投递木马，展示社会工程学与自动化载荷投递的成熟结合，防御需从边界转向身份与行为分析
4. **金融基础设施供应链成高价值目标**：Finastra事件警示核心金融IT供应商纳入关键基础设施保护范畴，实施分级分类防护
5. **基础安全组件可靠性挑战**：Windows Defender扫描缺陷暴露单点防护风险，纵深防御与多引擎交叉验证必要性凸显
6. **IoT零日长期隐蔽利用常态化**：LILIN DVR案例揭示资产发现、漏洞感知、固件更新全链路滞后，网络空间测绘与自动化资产管理迫在眉睫
7. **安全基线与公共利益的动态博弈**：Firefox恢复弱协议支持折射安全策略在极端场景下的弹性调整需求，标准制定与实施需预留应急通道

---

> 来源：301在路上微信公众号，第79期安全快报，2020-03
> 归档索引：[[301-zai-lushang-wechat-archive-201508-202208]]、[[301-zai-lushang-wechat-archive-201508-202308]]
> 同期快报：[[daily-security-digest-20191118]]、[[daily-security-digest-20200101]]、[[daily-security-digest-20200326]]（第81期）等历史期次

## 来源

- [360数字安全-202001-202009_278](../sources/360数字安全-202001-202009_278.md)
- [360数字安全-202001-202009_284](../sources/360数字安全-202001-202009_284.md)
