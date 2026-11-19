---
title: 360WatchAD：360零刻团队开源的域安全入侵感知系统
description: 360WatchAD 是 360 信息安全中心 0kee Team 自主开发、业界首个开源的域安全入侵感知系统。通过采集域控事件日志与 Kerberos
  流量，覆盖信息探测、凭证盗取、横向移动、权限提升、权限维持、防御绕过六大攻击战术的检测能力，为基于 Windows 域的企业内网提供高级域渗透活动的感知与预警。
category: ai-security
tags:
- '360'
- 0kee Team
- 域安全
- 入侵感知
- 开源工具
- Kerberos
- ATT&CK
- 横向移动
- 权限维持
- 红蓝对抗
- HVV
date: '2019-10-26'
updated: '2026-11-19'
---

## 概述

**360WatchAD** 是 360 公司面对高级域渗透活动威胁背景下，由 **360 信息安全中心 0kee Team** 自主研发并于 **2019 年 10 月 26 日** 正式对外开源的域安全入侵感知系统。它是国内域安全检测领域的开拓性产品，定位于企业内部安全防线的最后关键一环，旨在赋予企业针对公司级高级域渗透活动的感知与预警能力，加固基于 Windows 域构建的办公网安全。

- **开源地址**：https://github.com/0Kee-Team/WatchAD
- **适用环境**：基于 Windows 域构建的企业内网
- **核心数据源**：域控服务器上的 **安全事件日志** 与 **Kerberos 协议流量**

## 工作原理

360WatchAD 在所有域控服务器上部署轻量级数据收集终端，实时采集事件日志与 Kerberos 流量，经检测引擎多维分析后产出高质量告警。检测手段包括：

| 检测手段 | 说明 |
|----------|------|
| **特征匹配** | 基于已知攻击模式的规则匹配 |
| **Kerberos 协议深度解析** | 对 Kerberos 流量进行协议层面的异常行为识别 |
| **历史行为基线** | 结合实体历史行为建立基线，发现偏离 |
| **敏感操作审计** | 监控高权限账户、关键对象的异常操作 |
| **蜜罐账户诱捕** | 部署诱饵账户捕获未授权访问尝试 |

> **部署特点**：仅在域控安装 Agent，不改变现有网络架构，无侵入式部署，负载极低；兼容 Windows Server 2008 及以上所有版本。

## 检测能力矩阵（覆盖 MITRE ATT&CK 六大战术）

### 信息探测
- 使用 SAMR 查询敏感用户组 / 敏感用户
- 蜜罐账户活动监控
- PsLoggedOn 信息收集行为

### 凭证盗取
- **Kerberoasting**（流量层面检测）
- **AS-REP Roasting**
- 远程 Dump 域控密码

### 横向移动
- 账户爆破
- 显式凭据远程登录
- 目标域控的远程代码执行
- 未知文件共享名访问
- **Kerberos 票据加密方式降级**（流量）
- **异常的 Kerberos 票据请求**（流量）

### 权限提升
- ACL 修改
- **MS17-010** 攻击检测
- 新增组策略监控
- **NTLM 中继** 检测
- 基于资源的约束委派权限授予检测
- 攻击打印机服务 **SpoolSample**
- 未知权限提升手法
- **MS14-068** 攻击检测（流量）
- **Kerberos 约束委派滥用**（流量）

### 权限维持
- **AdminSDHolder** 对象修改
- **DCShadow** 攻击检测
- **DSRM** 密码重置
- 组策略委派权限授予检测
- Kerberos 约束委派权限授予检测
- 敏感用户组修改
- 域控新增系统服务 / 计划任务
- **SIDHistory** 属性修改
- **万能钥匙** - 主动检测 / 被动检测（流量）
- **黄金票据** 检测（流量） —— 详见 [[kerberos-golden-ticket-attack-mimikatz-implementation]]

### 防御绕过
- 事件日志清空
- 事件日志服务被关闭

## 核心优势

1. **检测覆盖广、准确度高**  
   覆盖内网攻击杀伤链大部分常见手法，从横向移动到权限维持全链路监控；多维数据关联分析确保攻击者无法绕过；告警质量高，每条对应实威胁，便于运营人员快速响应。

2. **兼容性好、轻量化部署**  
   仅需在域控安装 Agent，零网络架构变更，零侵入；CPU/内存占用极低；支持 Win2008 起全版本；部署仅需三步：装 Agent → 通网络 → 配检测引擎。

## 典型应用场景

### 场景一：抵御高级域渗透威胁
- **痛点**：企业往往不知已被内网渗透，核心资产（用户数据、高管账号、机密邮件、战略文档）面临失窃风险。**内网安全重要性远大于边界业务安全**——业务入侵影响几台服务器，内网沦陷影响全公司。
- **价值**：全方位监控域渗透活动，时间线还原攻击者完整行动，**既能及时发现入侵，又能评估失陷程度**（是否攻入域控、是否获取高管账号、具体失陷主机等）。

### 场景二：攻防演习（HVV / 红蓝对抗）
- **痛点**：攻击者一旦突破边界，传统边界设备失效；国内长期缺乏有效检测内网域渗透的产品；事后靠人工分析日志还原攻击路径费时费力且效果差。
- **价值**：
  - 实时检测内网域渗透活动
  - 灵活自定义域控日志分析，记录全用户行为画像
  - 覆盖绝大多数已知关键攻击手法
  - **实战中不仅能报警，还能还原攻击路径、展示手法细节、给出应对建议，助防守方占先机**  
  相关实战案例可参考 [[360-real-combat-exercise-case-study]]、[[isc2021-360soc-security-operations]]、[[isc2022-360soc-security-operations]]、[[hvv-2021-vulnerability-collection]]。

## 开源共建生态

项目采用 **GitHub Issue + PR** 双轨社区治理：

| 参与方式 | 适用场景 |
|----------|----------|
| **提交 Issue** | 建议新增检测手法（附复现步骤）、反馈高频误报（日均 >10 条） |
| **提交 PR** | 直接贡献新检测模块代码、优化现有模块降低误报 |

> 成为贡献者即可加入 0kee Team 开源共建行列，共同完善域安全检测规则库。

## 关联知识图谱

- **团队与组织**：[[360-cert-wechat-archive-201408-202303]]、[[360-infosec-department-recruitment-2023]]、[[360-local-security-brain]]、[[360-zhouhe-huoan-platforms]]
- **威胁检测与响应**：[[apt-detection-deployment-strategy]]、[[360-real-combat-exercise-case-study]]、[[isc2021-360soc-security-operations]]、[[isc2022-360soc-security-operations]]
- **红蓝对抗与 HVV**：[[hvv-2021-vulnerability-collection]]、[[isc2022-hackingclub-whitehat-summit]]
- **Kerberos 攻击与检测**：[[kerberos-golden-ticket-attack-mimikatz-implementation]]
- **网络空间测绘与资产发现**：[[360-quake-jarm-tls-fingerprinting]]、[[360-quake-v5-beta-release-features]]、[[quake-extended-threat-intelligence-application]]
- **SRC 与白帽生态**：[[360src-2020-white-hat-hero-ranking]]、[[360src-2021-white-hat-hero-ranking]]、[[360src-2022-annual-award-ceremony-metaverse]]、[[360-src-xsafe-plan-vulnerability-rewards]]

## 版本历史与里程碑

| 时间 | 事件 |
|------|------|
| 2019-10-26 | 360WatchAD 正式开源，发布于 360 信息安全中心微信公众号 |
| 2019-10-26 | GitHub 仓库 https://github.com/0Kee-Team/WatchAD 上线 |
| 后续 | 持续通过社区 Issue/PR 迭代检测规则，扩展覆盖 ATT&CK 技术矩阵 |

## 参考资料

1. 360 信息安全中心微信公众号原文：《业界首个开源域安全入侵感知系统——360WatchAD》（2019-10-26）  
2. GitHub 仓库：https://github.com/0Kee-Team/WatchAD  
3. MITRE ATT&CK 企业矩阵：https://attack.mitre.org/matrices/enterprise/  
4. 相关实战演练复盘：[[360-real-combat-exercise-case-study]]、[[isc2021-360soc-security-operations]]、[[isc2022-360soc-security-operations]]

## 来源

- [360安全应急响应中心-201408-202303_112](../sources/360安全应急响应中心-201408-202303_112.md)
