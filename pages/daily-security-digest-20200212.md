---
title: 301在路上2020年2月12日每日安全快报
description: 301在路上微信公众号2020年2月12日发布的第51期每日安全快报，涵盖CIA Crypto AG间谍门、Mac恶意软件超越Windows、Google
  Play Protect拦截数据、Emotet利用WiFi传播、NSA Python教材公开、CipherTrace加密货币犯罪报告、Bitbucket托管恶意软件、微软2月补丁周二等八大核心安全事件。
category: ai-security
tags:
- 301在路上
- 安全快报
- CIA
- Crypto AG
- 间谍活动
- Mac恶意软件
- Google Play Protect
- Emotet
- WiFi传播
- NSA
- Python教材
- CipherTrace
- 加密货币犯罪
- Bitbucket
- 微软补丁周二
- 2020年
date: '2020-02-12'
updated: '2026-11-25'
---

## CIA Crypto AG 间谍门事件

### 历史最大规模情报行动曝光

《华盛顿邮报》与德国 ZDF 联合披露：瑞士加密设备制造商 **Crypto AG** 遭 CIA 与西德情报机构 (BND) 秘密控制数十年。该行动代号先后为 **Thesaurus** 与 **Rubicon**，CIA 内部报告称其为「情报界的世界政变」。

> 全世界许多国家都依赖于瑞士公司 Crypto AG 制造的加密设备保护通信安全。但它们不知道的是，数十年来，Crypto AG 已被 CIA 和西德的情报机构秘密控制，控制了该公司的情报机构纂改了加密设备使他们能更容易的破解加密信息。

**核心影响**：
- 超 120 个国家曾使用 Crypto AG 设备
- 目标国在不知情下支付高额采购费，实则将最高机密通信暴露给美德情报机构
- 2020-02-10 瑞士政府吊销 Crypto AG 出口许可证，正式终结该情报行动

**关联阅读**：[[apt-c-39-cia-vault7-attribution]] — CIA Vault 7 武器库归因分析，另一视角的 CIA 网络间谍活动复盘

---

## Mac 恶意软件威胁超越 Windows

### Malwarebytes 2020 年恶意软件现状报告关键发现

防病毒厂商 Malwarebytes 报告显示：**Mac 平台单端点检出威胁数 (11 个) 首次超过 Windows (5.8 个)**。

| 指标 | 2018 年 | 2019 年 | 变化 |
|------|---------|---------|------|
| Mac 单端点威胁数 | 4.8 | 11.0 | +129% |
| Windows 单端点威胁数 | — | 5.8 | — |

**成因分析**：
1. **市场份额增长** 使 Mac 成为更具吸引力的攻击目标
2. **macOS 内置防护** 对广告软件 (Adware) 与潜在有害程序 (PUP) 打击力度不足，导致此类「边界程序」大量渗透

**关联阅读**：[[360-2019-mobile-security-annual-report]] — 360 2019 移动安全年度报告，提供跨平台恶意软件趋势对比视角

---

## Google Play Protect 拦截数据

### 年度防护效能统计

- **拦截非官方来源恶意应用安装**：19 亿+ 次
- **日均扫描应用量**：1000 亿+ 次 (较前代翻倍)
- **扫描速度提升** 反映 Android 设备存储容量增长与应用生态扩张

---

## Emotet 僵尸网络新传播向量：WiFi 横向移动

### 技术细节

Emotet (被认为是最危险的恶意程序之一) 新增 **WiFi 传播模块**，攻击链如下：

1. **侦察**：调用 `wlanAPI` 枚举周边 WiFi 网络的 SSID、信号强度、加密类型 (WPA/WPA2 等)
2. **暴力破解**：使用常见弱口令字典尝试认证
3. **内网侦察**：认证成功后枚举该网络下所有非隐藏设备
4. **凭证喷射**：使用第二组密码字典攻击设备登录凭证

**关联阅读**：
- [[emotet-malware-analysis]] — Emotet 技术深度分析 (若存在)
- [[apt-c-06-darkhotel-group-profile]] — Darkhotel APT 组织同样利用供应链与 0day 实施定向攻击，可对比不同威胁主体的传播策略差异

---

## NSA Python 培训教材公开

### 事件背景

软件工程师 **Chris Swenson** 通过 FOIA 申请促使 NSA 发布内部 Python 培训文档 (COMP 3321)。文档内容涵盖：
- Python 语法基础
- 实用标准库模块介绍
- 适用场景：自动化任务、Web 应用开发、高等数学研究
- 实操练习项目

**意义**：展示国家级情报机构对 Python 生态的重视程度，也为安全研究人员提供官方视角的 Python 安全编码参考。

---

## CipherTrace 2019 加密货币犯罪报告

### 核心数据

| 指标 | 2018 年 | 2019 年 | 同比变化 |
|------|---------|---------|----------|
| 总损失金额 | $1.74B | $4.5B+ | +160% |
| 黑客攻击损失 | — | 下降 66% | — |
| 诈骗/内盗损失 | — | 增长 5 倍+ | — |

**趋势洞察**：攻击面从「技术型入侵」转向「社会工程学+内部人员作案」，监管科技 (RegTech) 与链上溯源能力成为防御重点。

**关联阅读**：[[privacy-data-leakage-blackmarket-analysis]] — 隐私泄露与黑产链条分析，含加密货币相关洗钱路径

---

## Bitbucket 被滥用托管恶意盗版软件

### Cybereason 披露详情

- **下载量**：50 万+ 次
- **攻击手法**：多账号上传 Adobe Photoshop 等商业软件破解版，捆绑恶意载荷
- **恶意家族**：Predator、Azorult、Evasive Monero Miner、STOP Ransomware 等
- **窃取目标**：邮箱凭证、敏感用户信息、加密货币钱包、CPU/GPU 算力挖矿
- **现状**：Bitbucket 已清理相关仓库

**供应链安全启示**：代码托管平台正成为恶意软件分发新通道，需加强二进制文件静态分析与行为沙箱检测。

**关联阅读**：[[software-download-station-supply-chain-attacks]] — 2345 多特下载站供应链投毒案例，同类「合法平台分发恶意代码」攻击模式对比

---

## 微软 2020 年 2 月补丁周二

### 修复概况

- **总计修复漏洞**：99 个
- **高危漏洞**：11 个
- **已披露 0day 修复**：IE 脚本引擎内存破坏漏洞 (CVE-2020-0674)
- **高危集中领域**：
  - IE 脚本引擎远程代码执行
  - RDP 远程桌面协议服务
  - LNK 快捷方式解析
  - Media Foundation 组件

**同期 Adobe 安全更新**：修复 Flash Player 等产品漏洞

**关联阅读**：
- [[cve-2020-0674-ie-zero-day]] — CVE-2020-0674 IE 0day 详细分析 (若存在)
- [[daily-security-digest-20200226]] — 2020-02-26 每日安全看点含 Windows Defender 驱动深度剖析，可关联补丁后的防护能力验证

---

## 相关页面

- [[daily-security-digest-20200211]] - 2020-02-11 每日安全看点
- [[daily-security-digest-20200213]] - 2020-02-13 每日安全看点
- [[daily-security-digest-20200214]] - 2020-02-14 每日安全看点
- [[daily-security-digest-20200217]] - 2020-02-17 每日安全看点
- [[daily-security-digest-20200218]] - 2020-02-18 每日安全看点
- [[daily-security-digest-20200220]] - 2020-02-20 每日安全看点
- [[daily-security-digest-20200221]] - 2020-02-21 每日安全看点
- [[daily-security-digest-20200224]] - 2020-02-24 每日安全看点
- [[daily-security-digest-20200225]] - 2020-02-25 每日安全看点
- [[daily-security-digest-20200226]] - 2020-02-26 每日安全看点
- [[daily-security-digest-20200227]] - 2020-02-27 每日安全看点
- [[apt-c-06-darkhotel-group-profile]] - Darkhotel (APT-C-06) 组织画像与双 0day 攻击分析
- [[360-2019-mobile-security-annual-report]] - 360 2019 移动安全年度报告
- [[privacy-data-leakage-blackmarket-analysis]] - 隐私泄露与黑产链条分析
- [[software-download-station-supply-chain-attacks]] - 软件下载站供应链投毒攻击案例

## 来源

- [0th3rs安全团队-201911-202204_083](../sources/0th3rs安全团队-201911-202204_083.md)
- [360数字安全-202001-202009_418](../sources/360数字安全-202001-202009_418.md)
