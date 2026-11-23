---
title: 2020年Elasticsearch未授权访问大规模数据擦除攻击活动分析
description: 分析2020年3月下旬至4月上旬发生的针对Elasticsearch服务器的自动化攻击活动：攻击者利用未授权访问漏洞，通过扫描脚本删除数据并创建nightlionsecurity.com索引，全球超15000台服务器受影响。
category: ai-security
tags:
- Elasticsearch
- 未授权访问
- 数据擦除
- 自动化攻击
- nightlionsecurity
- 威胁情报
- 2020年
date: 2020-04-10
updated: '2026-11-23'
---

## 事件概述

2020年3月下旬至4月上旬，安全社区监测到一起大规模针对 Elasticsearch 服务器的自动化攻击活动。攻击者利用大量 Elasticsearch 实例默认开放、未配置认证的弱点，通过自动化扫描脚本批量入侵、擦除数据，并在受害集群中创建名为 `nightlionsecurity.com` 的空索引留痕。据外媒报道，短短两周内全球**超过 15,000 台服务器**受影响，事件已通报执法部门并引发安全厂商持续跟踪分析。

该事件由 **301在路上** 微信公众号于 2020年4月10日发布的「安全快报第89期」首次汇总披露，属于典型的**未授权访问导致的破坏性攻击**，而非勒索或窃密。[[daily-security-digest-20200410]]

## 攻击技术细节

### 攻击向量：未授权访问
- **根因**：Elasticsearch 默认绑定 `0.0.0.0:9200`，若未启用 Security Features（X-Pack 安全认证、TLS、IP 白名单等），任意来源均可直接通过 REST API 执行增删改查操作。
- **历史背景**：此类「裸库」问题由来已久，2019年即曝出 27 亿记录 Elasticsearch 裸库泄露事件，[[2019-cybersecurity-year-review]] 归档中已有记录；[[elasticsearch-2-7b-email-leak-2019]] 亦为同类配置失误导致的数据泄露案例。

### 自动化脚本行为链
1. **资产发现**：脚本利用 ZMap/Masscan 等高速扫描器，或直接调用 Shodan/Censys/ZoomEye/FOFA/360 Quake 等网络空间测绘引擎 API，批量拉取开放 9200 端口且无认证的 Elasticsearch 实例列表。
2. **连接验证**：发送 `GET /` 或 `GET /_cat/indices?v` 确认集群可写。
3. **数据擦除**：遍历索引执行 `DELETE /<index_name>`，或直接 `POST /_all/_delete_by_query` 清空文档；部分脚本会先 `PUT /_snapshot` 尝试备份再删除，但本活动以**直接销毁**为主。
4. **留痕标记**：创建空索引 `PUT /nightlionsecurity.com`，并在索引中写入文档（如 `{ "message": "nightlionsecurity.com" }`），意图将攻击归咎于同名安全公司（Night Lion Security），实施**虚假旗帜**误导溯源。
5. **脚本鲁棒性缺陷**：观测到 `nightlionsecurity.com` 索引也出现在未被擦除的完整集群中，说明脚本在并发控制、异常重试逻辑上存在缺陷，未实现严格的「仅擦除后创建」原子性。

### 指标关联（IOCs）
| 类型 | 值 | 备注 |
|------|------|------|
| 索引名 | `nightlionsecurity.com` | 主要留痕特征 |
| 端口 | `9200` (HTTP), `9300` (Transport) | 默认端口 |
| 协议 | HTTP/REST | 明文交互，易被蜜罐捕获 |
| 关联域名 | `nightlionsecurity.com` | 真实安全公司官网，被冒名顶替 |

## 影响范围评估

- **受害规模**：>15,000 台服务器（按外媒引用安全团队统计），覆盖云厂商托管实例、企业自建集群、开发测试环境等。
- **数据损失**：因 Elasticsearch 常用作日志/指标/全文检索存储，数据具高度时效性与非结构化特征，**难以精确量化丢失记录条数**；且多数受害者无快照备份，数据几乎不可恢复。
- **行业分布**：未见定向针对特定行业，**机会主义扫描**特征明显，凡公网暴露未授权实例皆在打击范围。
- **次生风险**：
  - 业务中断：依赖 ES 做核心检索/分析的服务直接瘫痪。
  - 合规违规：若集群存储个人信息/日志审计数据，擦除行为可能构成《网络安全法》《GDPR》等法规下的「破坏数据完整性」违规。
  - 溯源干扰：虚假旗帜可能导致威胁情报平台误判归因，干扰后续协同防御。

## 归因与调查进展

- **虚假旗帜分析**：`nightlionsecurity.com` 为美国合法安全公司 Night Lion Security 官网域名，该公司已公开声明**与攻击无关**，并协助社区分析脚本样本。
- **攻击者画像**：
  - 技能等级：中低（脚本逻辑简单、并发控制差、留痕显眼）。
  - 动机：可能为**破坏快感、脚本小子炫技、或测试自动化破坏能力**；无勒索赎金、窃密外发、部署挖矿/僵尸网络等获利行为。
  - 基础设施：未观测到固定 C2，脚本可能为一次性投递，利用公共扫描结果直接并发攻击。
- **执法与厂商响应**：
  - 多国 CERT/CSIRT 发布预警，建议立即关闭公网 9200/9300、启用认证、配置快照策略。
  - 360 Quake、ZoomEye、FOFA 等测绘平台上线「Elasticsearch 未授权专题」，支持一键排查资产；[[360-quake-oracle-cve-2020-5902-case-study]] 展示了测绘平台在漏洞感知中的实战价值。
  - 社区发布开源检测/修复脚本（如 `elasticsearch-hardening`、Logstash pipeline 自动加密备份）。

## 防御与加固建议

### 网络层隔离
- **禁止公网直连**：安全组/防火墙仅允许可信应用服务器/跳板机访问 9200/9300。
- **VPC/私有网络部署**：云托管 ES（AWS ES/OpenSearch、阿里云 ES、Elastic Cloud）默认置于私有子网，通过 PrivateLink/VPC Peering 接入。

### 认证与授权
- **启用原生安全**：Elasticsearch 6.8+/7.1+ 免费提供 Basic License 安全功能（用户名/密码、TLS、RBAC、IP 过滤）。
- **最小权限账号**：应用层使用仅具 `read/write` 特定索引权限的服务账号，禁用 `superuser` 直连。

### 数据韧性
- **快照策略**：配置 `SLM` (Snapshot Lifecycle Management) 定时备份至对象存储（S3/OSS/GCS/MinIO），并验证恢复演练。
- **跨集群复制 (CCR)**：关键业务建立异地只读副本集群，实现 RPO≈0。

### 监控与告警
- **审计日志**：开启 `xpack.security.audit.enabled`，采集鉴权失败、索引删除、用户创建等高危操作，接入 SIEM/日志平台实时告警。
- **蜜罐部署**：在内网部署高交互 ES 蜜罐（如 `ESPot`、`ElasticHoney`），捕获内网横向扫描行为。[[honeypot-fingerprinting-quake-scanning]]

### 资产持续发现
- 纳入**攻击面管理 (ASM)** 流程，利用 360 Quake、FOFA、ZoomEye 等引擎定期巡检 `port:9200 && protocol:elasticsearch && !auth` 资产，自动下发工单整改。[[quake-extended-threat-intelligence-application]]

## 关联事件与演进趋势

| 时间 | 事件 | 核心特征 | 关联页面 |
|------|------|----------|----------|
| 2019-11 | 27 亿记录 Elasticsearch 裸库泄露 | 配置失误导致数据泄露，非破坏性 | [[2019-cybersecurity-year-review]], [[elasticsearch-2-7b-email-leak-2019]] |
| 2020-03~04 | **本事件：nightlionsecurity 擦除活动** | 自动化扫描+破坏+虚假旗帜 | — |
| 2020-05~ | Docker API 未授权挖矿僵尸网络 | 同类「未授权访问+自动化利用」，但载荷为挖矿 | [[docker-api-unauthorized-access-cryptojacking-campaign]] |
| 2021-05 | Elastic Stack 多漏洞披露 (CVE-2021-22135 等) | 官方组件漏洞，非配置问题 | [[elastic-stack-vulnerabilities-may2021]] |
| 2022~ | 勒索组织转向 ES 集群加密勒索 | 从「擦除」演进为「加密+勒索」，获利模式成熟 | [[ransomware-history-30-year-evolution]] |

**趋势研判**：
1. **自动化对抗常态化**：扫描-利用-破坏/获利链路已工具化、平台化（如勒索即服务 RaaS 集成 ES 攻击模块）。
2. **虚假旗帜成标配**：攻击者常留下知名安全公司/研究员名称、政治口号、加密货币地址等干扰溯源。
3. **云原生配置审计成必选**：CSPM (Cloud Security Posture Management) 工具需内置 ES 未授权、快照缺失、TLS 未启用等检查项。
4. **蜜罐与测绘联动**：高交互蜜罐捕获 0day/利用链，配合全网测绘快速评估影响面，成为主动防御核心能力。[[360-local-security-brain]], [[360-quake-jarm-tls-fingerprinting]]

## 知识图谱交叉引用

- **同类未授权访问活动**：[[docker-api-unauthorized-access-cryptojacking-campaign]], [[apache-flink-unauthenticated-jar-upload-rce]], [[redis-module-load-rce-exploitation]]
- **Elasticsearch 历史漏洞与泄露**：[[elasticsearch-2-7b-email-leak-2019]], [[elastic-stack-vulnerabilities-may2021]], [[cve-digest-20210423]]
- **网络空间测绘在资产发现中的应用**：[[360-quake-oracle-cve-2020-5902-case-study]], [[quake-extended-threat-intelligence-application]], [[360-quake-jarm-tls-fingerprinting]]
- **勒索/破坏性恶意软件演进**：[[ransomware-history-30-year-evolution]], [[wannaren-ransomware-analysis]], [[buran-ransomware-technical-analysis]], [[nemty-ransomware-technical-analysis]]
- **蜜罐指纹识别与主动防御**：[[honeypot-fingerprinting-quake-scanning]], [[360-attack-deception-defense-service]], [[360-local-security-brain]]
- **关键基础设施攻击趋势**：[[critical-infrastructure-cyber-attack-trends]], [[industrial-internet-security-risk-framework]]

## 时间线摘要

| 日期 | 里程碑 |
|------|--------|
| 2020-03-24 前后 | 首批攻击活动被观测到 |
| 2020-04-10 | 301在路上「安全快报第89期」公开披露，全球安全社区广泛转载 |
| 2020-04 中下旬 | 多家测绘平台上线专题检测，CERT/CSIRT 发布预警通告 |
| 2020-05 起 | 攻击活动逐渐平息，但未授权 ES 实例持续被纳入各类自动化利用框架（挖矿、勒索、数据窃取） |

## 参考资料归档

> 本页面核心事实来源于 301在路上微信公众号 2020-04-10 发布的「安全快报第89期」，[[daily-security-digest-20200410]] 已建立结构化归档索引。相关技术细节补充引用自同期安全厂商博客、CERT 通告及网络空间测绘平台公开报告，均已在知识库中建立对应页面交叉引用。

## 来源

- [360数字安全-202001-202009_244](../sources/360数字安全-202001-202009_244.md)
