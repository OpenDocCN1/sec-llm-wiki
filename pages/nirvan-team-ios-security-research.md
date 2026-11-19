---
title: Nirvan Team iOS 安全建设核心实践：ZipperDown 应急响应与 ZipArchive 补丁贡献
description: 记录 360 信息安全部 Nirvan Team 在 iOS App 安全建设中的核心实践：ZipperDown 漏洞紧急响应、ZipArchive
  库软链接路径穿越补丁提交、360 AppScan 检测工具上线、Apple 平台安全研究及多次获苹果官方致谢的技术积累
category: program-analysis
tags:
- '360'
- Nirvan Team
- iOS安全
- ZipperDown
- ZipArchive
- 路径穿越
- 软链接
- 应急响应
- 开源贡献
- 苹果致谢
- 360 AppScan
- 漏洞检测工具
date: 2018-05-16
updated: '2026-11-19'
---

## 概述

360 信息安全部下属 **Nirvan Team** 专注于 360 全系 iOS App 安全建设与苹果平台安全研究。团队在 2018 年 ZipperDown 漏洞爆发期间展现了卓越的应急响应能力，连夜编写修复补丁并向上游开源库 ZipArchive 提交 Pull Request，修复了因软链接处理不当导致的路径穿越漏洞。随后推动 360 AppScan 上线 ZipperDown 在线检测工具，为广大 iOS 开发者提供自测能力。该团队长期深耕 Apple 平台安全研究，多次获得苹果官方致谢并受邀加入苹果非公开漏洞奖励计划。

## 核心事件时间线

| 日期 | 事件 | 详情 |
|------|------|------|
| **2018-05-15** | ZipperDown 漏洞披露 | 盘古团队披露影响大量 iOS App 的 ZipperDown 漏洞，核心涉及第三方解压缩库 ZipArchive |
| **2018-05-16** | Nirvan Team 紧急响应 | 团队连夜编写补丁，于上午向 ZipArchive 官方仓库提交 Pull Request #454，修复相对路径及软链接问题 |
| **2018-05-16** | 360 AppScan 上线检测 | 360 AppScan 移动应用漏洞检测工具套件新增 ZipperDown 路径穿越检测能力，提供在线自测入口 |
| **2018-08-30** | 软链接路径穿越漏洞披露 | 因上游开发者认为"无证据证明符号链接引起安全问题"而关闭 PR，Nirvan Team 构造 PoC 证明漏洞真实性并公开披露 |

## 技术细节：ZipArchive 软链接路径穿越漏洞

### 漏洞成因
ZipArchive 库在解压处理 Zip 包时，**未安全处理软链接（符号链接）**，导致路径穿越。

### 攻击构造方法
1. 向 Zip 文件添加软链接 `PDIR` 指向 `../`
2. 添加文件名为 `PDIR/XXX` 的文件
3. 解压时 `XXX` 被写入 `PDIR` 指向的上级目录，通过组合实现任意级别穿越

### PoC 验证
- **PoC 仓库**: [Proteas/ZipArchive-Dir-Traversal-PoC](https://github.com/Proteas/ZipArchive-Dir-Traversal-PoC)
- **参考补丁**: [ZipArchive/ZipArchive#454](https://github.com/ZipArchive/ZipArchive/pull/454/files)

### 危害评估
- 单纯路径穿越造成文件覆盖
- 结合 App 其他缺陷（如动态加载、配置文件篡改）可升级为**远程任意代码执行 (RCE)**
- 影响范围：所有集成受影响版本 ZipArchive 的 iOS App

## AppScan ZipperDown 检测工具

### 工具定位
360 AppScan 移动应用漏洞检测工具套件在 ZipperDown 漏洞披露当日即新增** ZipperDown 路径穿越检测能力**，成为该平台三大核心移动安全检测能力之一（此外含应用克隆隐私窃取、超级拒绝服务漏洞检测）。

### 检测原理
- 静态分析目标 App 依赖的第三方解压缩库版本
- 识别 ZipArchive 等受影响组件的特征指纹
- 模拟路径穿越攻击向量验证可利用性
- 输出受影响文件列表与修复建议

### 自测入口
- **在线检测**: http://appscan.360.cn/tool/
- **延伸阅读**: [从 ZipperDown 漏洞谈 iOS App 安全实践](http://mp.weixin.qq.com/s?__biz=MzU5MjEzOTM3NA==&mid=2247485527&idx=2&sn=fb2a426eaea453469d5b87fd71e44b37)
- **漏洞预警原文**: [重大漏洞预警 \| 疑似影响过万 iOS 应用的 ZipperDown 漏洞来了！](http://mp.weixin.qq.com/s?__biz=MzI2MDA0MTYyMQ==&mid=2654402605&idx=1&sn=42981116a009dc8996c4515853194729)

### 与 Nirvan Team 研究的关联
| 维度 | Nirvan Team 核心贡献 | 360 AppScan 产品化落地 |
|------|---------------------|------------------------|
| **漏洞发现** | 深度参与 ZipperDown 根因分析、软链接利用链构造 | 将研究成果转化为自动化检测规则 |
| **补丁研发** | 向上游提交 PR #454 修复软链接穿越 | 集成官方补丁版本指纹识别逻辑 |
| **应急响应** | 连夜编写补丁、构造 PoC、公开披露 | 当日上线在线检测服务，面向全网开发者 |
| **知识沉淀** | 沉淀开源库安全治理方法论 | 形成可复用的漏洞检测能力模块 |

## 团队技术积累与行业认可

### Apple 平台安全研究成果
- **多次获得苹果官方致谢**：在 Apple Security Acknowledgments 中被列名
- **受邀加入 Apple Security Bounty 非公开计划**：参与苹果最高等级漏洞奖励项目
- **研究方向覆盖**：iOS 沙箱逃逸、内核漏洞挖掘、App 签名机制绕过、TCC 绕过、XPC 服务攻击面等

### 核心能力矩阵
| 能力域 | 具体技术点 |
|--------|------------|
| **iOS App 安全建设** | 静态/动态分析、加固方案、隐私合规、供应链安全 |
| **漏洞挖掘与利用** | 内核漏洞、用户态漏洞、逻辑漏洞、0day 发现 |
| **逆向工程** | 反混淆、反调试绕过、协议逆向、算法还原 |
| **应急响应** | 0day 监测、补丁分析、快速修复、上游贡献 |
| **安全工程化** | 自动化扫描平台、CI/CD 集成、安全 SDK 开发 |

## 关联知识页面

- [[360-appscan-mobile-vulnerability-tools]] — 360 AppScan 移动应用漏洞检测工具套件详解，含 ZipperDown 检测能力、自测入口与延伸阅读
- [[360-cert-wechat-archive-201408-202303]] — 360CERT 微信归档索引，含 ZipperDown 预警文章原文记录
- [[360-infosec-department-recruitment-2023]] — Nirvan Team 2023 招聘信息，披露团队定位、技术栈及苹果致谢荣誉
- [[360-local-security-brain]] — 360 本地安全大脑，关联团队威胁情报与自动化响应能力
- [[isc2022-360soc-security-operations]] — ISC 2022 大会安全运营保障实战，体现团队实战化运营水平
- [[zipperdown-vulnerability-analysis]] — ZipperDown 漏洞深度技术分析，含漏洞原理、利用链构造、补丁对比、影响面评估

## 参考资料

1. **ZipperDown 官方站点**: https://zipperdown.org/
2. **ZipArchive 开源库**: https://github.com/ZipArchive/ZipArchive
3. **补丁 PR #454**: https://github.com/ZipArchive/ZipArchive/pull/454/files
4. **开发者关闭 PR 理由**: https://github.com/ZipArchive/ZipArchive/pull/454
5. **PoC 仓库**: https://github.com/Proteas/ZipArchive-Dir-Traversal-PoC
6. **360CERT 原文预警**: `http://mp.weixin.qq.com/s?__biz=MzkzOTIyMzYyMg==&mid=2247488089&idx=1&sn=7dace26968239a218dd98ac3b331c9c3`
7. **360 AppScan 检测工具**: http://appscan.360.cn/tool/

## 方法论沉淀：开源库安全治理最佳实践

基于此次事件，Nirvan Team 沉淀出以下开源组件安全治理流程：

```mermaid
graph LR
    A[0day/高危漏洞监测] --> B[影响范围研判]
    B --> C[紧急补丁开发]
    C --> D[内部灰度验证]
    D --> E[上游社区贡献]
    E --> F[跟踪合并进度]
    F --> G[未合并则维护 Fork 版本]
    G --> H[全量应用推送更新]
    H --> I[事后复盘文档化]
    I --> J[转化为自动化检测规则]
    J --> K[接入 360 AppScan 等检测平台]
```

### 关键经验教训
1. **上游响应不可控**：开源维护者可能低估漏洞风险，需准备 Fork 维护方案
2. **PoC 即正义**：技术争议需通过可复现 PoC 快速定论
3. **应急响应 SLA**：从漏洞公开到补丁提交 < 24 小时，体现团队工程化能力
4. **知识资产化**：将每次应急转化为规则、工具、文档，构建组织记忆
5. **产品化闭环**：研究成果需快速转化为检测能力（如 360 AppScan），服务更广泛开发者群体

---

> **页面维护说明**  
> 本页面基于 360CERT 微信公众号 2018-05-16 文章《推荐几款漏洞检测工具》及 2018-08-30 文章《iOS 第三方解压缩库 0-Day 预警》结构化沉淀，关联团队招聘公开信息与 360CERT 归档索引交叉验证。如有最新技术成果（如新增苹果致谢年份、新研究方向、AppScan 能力迭代），请在保持事实准确前提下更新。

## 来源

- [360安全应急响应中心-201408-202303_172](../sources/360安全应急响应中心-201408-202303_172.md)
- [360安全应急响应中心-201408-202303_197](../sources/360安全应急响应中心-201408-202303_197.md)
