---
title: SkyWrapper：AWS 凭证泄露检测工具
description: 记录 CyberArk 开源工具 SkyWrapper：通过检测 AWS 临时令牌（ASIA）发行异常峰值，反推长期访问密钥（AKIA）是否泄露，生成
  Excel 报表辅助排查云环境凭证滥用与横向移动痕迹。
category: program-analysis
tags:
- AWS
- Credential Leak
- Cloud Security
- CyberArk
- SkyWrapper
- STS
- ASIA Token
- AKIA Key
- Threat Detection
- Incident Response
date: '2023-04-13'
updated: '2026-11-23'
---

## 概述

**SkyWrapper** 是由安全公司 **CyberArk** 开源发布的一款 AWS 云环境凭证泄露检测工具。其核心思路是：监控 AWS Security Token Service (STS) 颁发的临时安全凭证（临时令牌，ID 前缀为 `ASIA`）的生成频次与模式，一旦发现某长期访问密钥（长期密钥，ID 前缀为 `AKIA`）在短时间内关联生成了异常大量的临时令牌，即可判定该 `AKIA` 密钥极大概率已泄露或被攻击者利用。

工具以 **Excel 电子表格** 形式输出报表，列出所有当前活跃的临时令牌及其对应的源 `AKIA` 密钥，帮助安全团队快速定位凭证滥用源头、追踪横向移动路径、开展应急响应。

## 背景：AWS 凭证泄露攻击链

### 常见泄露场景
- 开发人员将 `AKIA`/`SK` 硬编码在应用源代码中，并推送至公开 Git 仓库
- CI/CD 构建日志、配置文件、容器镜像中意外包含明文凭证
- 第三方供应链组件、开源库中嵌入窃取凭证的恶意代码

### 攻击者利用模式
1. **自动化扫描**：攻击者通过爬虫扫描 GitHub、GitLab、Docker Hub 等公开资源，批量提取泄露的 `AKIA` 密钥
2. **持久化访问**：利用 `sts:AssumeRole` 或 `sts:GetSessionToken` API，将长期密钥转换为大量短期临时凭证（`ASIA`），规避长期密钥被轮换/吊销后的失效风险
3. **横向移动**：使用临时凭证枚举 IAM 角色、S3 存储桶、EC2 实例、RDS 数据库等资源，窃取数据、部署挖矿程序、建立后门

> 交叉引用：[[apt20-2fa-bypass-campaign]] 中 APT20 组织即通过窃取 VPN 凭证与 RSA SecurID 软令牌实现持久化访问；[[internal-network-pivoting-techniques]] 详细记录了凭证导出后的横向移动技术栈。

## SkyWrapper 工作原理

### 核心检测逻辑
| 实体 | ID 前缀 | 生命周期 | 典型用途 |
|------|---------|----------|----------|
| **长期访问密钥** | `AKIA...` | 长期（除非轮换） | IAM 用户/角色的永久凭证，泄露风险最高 |
| **临时安全凭证** | `ASIA...` | 短期（15 分钟~36 小时） | STS 颁发，用于跨账号访问、联合身份、应用临时授权 |

**检测模型**：
```
正常基线：单个 AKIA 关联的 ASIA 发行量随业务波动平稳
异常峰值：某 AKIA 在短时窗口（如 1 小时）内关联生成 >> 基线数量的 ASIA
推断结论：该 AKIA 极大概率已被攻击者自动化脚本批量调用 STS API 滥用
```

### 数据收集来源
- **AWS CloudTrail 事件日志**：记录所有 `AssumeRole`、`GetSessionToken`、`GetFederationToken` 等 STS API 调用
- **IAM Credential Report**：列出账号下所有 IAM 用户的密钥状态（活跃/非活跃、最后轮换时间）
- **AWS Config / Security Hub**：资源合规配置变更记录

### 输出报表结构（Excel）
| 列名 | 说明 |
|------|------|
| `AccessKeyId` | 长期密钥 ID (AKIA...) |
| `UserName` | 关联的 IAM 用户名 |
| `SessionTokenCount` | 统计周期内生成的临时令牌总数 |
| `UniqueRegions` | 临时令牌请求来源的唯一 AWS 区域数 |
| `FirstSeen / LastSeen` | 首次/末次观测到异常活动的时间戳 |
| `AssumedRoles` | 通过 `AssumeRole` 切换的目标角色 ARN 列表 |
| `RiskScore` | 基于频次、地域分布、目标角色敏感度计算的风险评分 |

## 部署与使用

### 前置条件
- AWS 账号具备 **SecurityAudit** 托管策略或同等 `cloudtrail:LookupEvents`、`iam:GetCredentialReport` 权限
- Python 3.7+ 环境，依赖 `boto3`、`pandas`、`openpyxl`

### 安装步骤
```bash
git clone https://github.com/cyberark/SkyWrapper.git
cd SkyWrapper
pip install -r requirements.txt
```

### 运行示例
```bash
# 扫描最近 24 小时 CloudTrail 事件，输出报表至 ./output/
python sky_wrapper.py \
  --profile default \
  --region us-east-1 \
  --hours 24 \
  --output ./output/sky_wrapper_report.xlsx
```

### 参数说明
| 参数 | 说明 |
|------|------|
| `--profile` | AWS CLI 配置文件名 |
| `--region` | CloudTrail 日志所在区域（通常为 us-east-1 全球服务） |
| `--hours` | 回溯时间窗口（小时） |
| `--output` | Excel 报表输出路径 |
| `--threshold` | 自定义异常阈值（默认基于统计学动态计算） |

## 实战排查流程

1. **获取报表** → 打开 Excel，按 `RiskScore` 降序排列
2. **确认高危 AKIA** → 重点关注 `SessionTokenCount` 突增、跨多 Region 请求、目标角色含 `AdministratorAccess`/`PowerUserAccess` 的记录
3. **关联 CloudTrail 原始事件** → 筛选 `eventSource: sts.amazonaws.com` 且 `userIdentity.accessKeyId == <AKIA>` 的事件，还原攻击者调用时间线、源 IP、User-Agent
4. **应急处置** →
   - 立即 `MakeInactive` 或 `Delete` 泄露的 `AKIA` 密钥
   - 撤销该密钥颁发的所有活跃临时会话（通过 IAM 控制台或 `aws iam revoke-session`）
   - 轮换受影响服务账号的所有长期密钥，部署密钥扫描器（如 `git-secrets`、`truffleHog`）清理代码库残留
5. **溯源取证** → 结合 VPC Flow Logs、GuardDuty Findings、WAF 日志，判断是否发生数据外泄、恶意资源创建、权限提升等后续行为

> 交叉引用：[[threat-attribution-tracing-techniques]] 提供了从 IP 定位、流量回溯到恶意样本分析的完整溯源方法论；[[security-incident-response-webshell-case-study]] 给出了 Webshell 应急响应的标准化六阶段流程，可迁移至云凭证泄露场景。

## 典型检出案例（公开情报归纳）

| 场景 | 异常特征 | 根因 |
|------|----------|------|
| **CI/CD Token 泄露** | 某 `AKIA` 在 30 分钟内从 15 个不同国家 IP 请求 `GetSessionToken` | GitHub Actions 日志意外打印了 `AWS_ACCESS_KEY_ID` |
| **供应链投毒** | 多个无关联 `AKIA` 同时向同一恶意 Role ARN 发起 `AssumeRole` | 开源库植入窃取环境变量并回传的代码 |
| **内部人员滥用** | 运维人员 `AKIA` 在非工作时间批量生成临时凭证访问生产 S3 | 权限过大且无 MFA 约束，内部人员违规操作 |

## 局限性与互补方案

| 局限 | 互补方案 |
|------|----------|
| 依赖 CloudTrail 日志完整性（需开启多区域、数据事件记录） | 开启 **CloudTrail Lake** 或 **Athena** 分区表，保障日志不可篡改与长期留存 |
| 无法检测攻击者直接使用泄露的 `AKIA` 调用非 STS API（如 `s3:ListBuckets`） | 接入 **AWS GuardDuty**、**Amazon Detective** 或第三方 **CSPM** 平台（Wiz、Orca、Prowler）做全 API 调用基线建模 |
| 仅覆盖 AWS 原生 IAM 凭证，不覆盖联合身份、SSO、工作负载身份 | 结合 **AWS IAM Access Analyzer**、**CloudTrail Insights** 统一分析所有身份类型 |

## 相关工具生态

| 工具 | 定位 | 交叉引用 |
|------|------|----------|
| **Prowler** | AWS 安全审计自动化框架，含 IAM 密钥轮换、过度权限检查 | — |
| **ScoutSuite** | 多云配置审计，支持 AWS/Azure/GCP 资源清单与合规基线 | — |
| **CloudTracker** | 基于 CloudTrail 识别过度权限 IAM 角色/用户 | — |
| **git-secrets / truffleHog / detect-secrets** | 代码仓库敏感信息预提交/历史扫描 | [[github-code-leakage-incident-response]] |
| **AWS IAM Access Analyzer** | 持续分析资源策略、发现外部共享与未使用权限 | — |

## 最佳实践建议

1. **最小权限原则**：为 CI/CD、服务账号仅授予必要的 `sts:AssumeRole` 目标角色，禁用 `GetSessionToken`、`GetFederationToken`
2. **强制 MFA**：所有拥有长期密钥的 IAM 用户必须启用 MFA，且 `AssumeRole` 策略条件要求 `aws:MultiFactorAuthPresent: true`
3. **密钥轮换自动化**：使用 **AWS Secrets Manager Rotation** 或 **HashiCorp Vault** 托管应用密钥，生命周期 ≤ 90 天
4. **持续监控告警**：将 SkyWrapper 纳入日常巡检作业（如每 4 小时跑一次），异常触发 SNS → ChatOps（Slack/钉钉/企业微信）→ SOAR 自动化拉取上下文
5. **蜜罐凭证部署**：在代码库、内网文件服务器、Wiki 页面植入**无权限**的诱饵 `AKIA`，一旦被调用即触发高优先级告警

> 交叉引用：[[redteam-hw-opsec-guidelines]] 中提到的“工具指纹清洗、上线隐匿、日志反取证”视角可反向指导蓝队部署蜜罐凭证与高保真日志审计；[[cobalt-strike-external-c2-smb-beacon]] 记录的 SMB Beacon 横向移动技术在云环境中可映射为跨账号 Role 信任链滥用。

## 参考资源

- **GitHub 仓库**：<https://github.com/cyberark/SkyWrapper>
- **CyberArk 官方博客**：<https://www.cyberark.com/resources/threat-research-blog/sky-wrapper-detecting-aws-credential-theft>
- **AWS STS 官方文档**：<https://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html>
- **AWS CloudTrail 事件参考**：<https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference.html>
- **MITRE ATT&CK Cloud Matrix**：`T1528` (Steal Application Access Token), `T1550.001` (Use Alternate Authentication Material: Application Access Token), `T1078.004` (Valid Accounts: Cloud Accounts)

---

> 本页面基于 360 安全快报归档文章整理，聚焦 SkyWrapper 工具原理、部署与实战排查流程，交叉引用知识库现有云安全、凭证窃取、横向移动、应急响应等专题页面，形成可落地的 AWS 凭证泄露检测响应知识体系。

## 来源

- [360数字安全-202001-202009_214](../sources/360数字安全-202001-202009_214.md)
