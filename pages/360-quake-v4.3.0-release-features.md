---
title: 360 Quake v4.3.0 版本核心功能更新详解
description: 系统梳理 360 Quake 网络空间测绘平台 v4.3.0 版本的五大核心功能更新：收藏与订阅体系、批量 IP 地址搜索、搜索历史记录、RDP
  深度协议识别增强（含 JARM 指纹与 OCR）、Quake CLI 命令行工具试用版发布。
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- 资产测绘
- 收藏订阅
- 批量IP搜索
- 搜索历史
- RDP深度识别
- JARM指纹
- OCR识别
- CLI工具
- 威胁情报
- 红蓝对抗
date: 2020-12-18
updated: '2026-11-19'
---

## 概述

360 Quake 网络空间测绘系统于 2020 年 12 月发布 v4.3.0 重磅更新，推出五大核心功能模块，旨在解决安全从业者在资产持续监控、批量侦察、历史复用、协议深度识别及命令行自动化等实战场景中的痛点。本版本更新标志着 Quake 从「一次性检索工具」向「持续化资产监测与自动化作战平台」演进。

> 原文来源：360 Quake 微信公众号《360Quake网络空间测绘系统v4.3.0重磅更新》（2020-12-18）

---

## 一、收藏与订阅体系

### 搜索收藏

用户可对任意搜索语法一键收藏，收藏记录汇总于「个人中心 → 收藏订阅」。每条收藏提供：

- **变动历史弹窗**：逐条展示数量增减时间线
- **图表信息**：绘制历史变化趋势曲线，直观研判资产增减态势

> 适用场景：HVV 期间持续监控特定指纹资产变动、供应链资产周期性巡检、攻击面管理中核心资产漂移告警。

### 收藏规则语法（`rule:`）

引入 `rule:` 关键词，将冗长查询语法压缩为自定义短标签，实现**个人级语法复用**：

```
# 原始复杂语法
port:"8888" AND cert:"奇虎科技" AND city_cn:"北京" AND status_code:"200" AND powered_by:"PHP/7.0.11"

# 收藏后直接使用
rule:"abc"
```

- 规则归属用户私有，跨账号不冲突
- 支持在任意搜索框直接调用，降低重复构造成本

### 订阅推送机制

在收藏基础上增加订阅维度：

| 维度 | 选项 |
|------|------|
| 频率 | 每日 / 每周 / 每月 |
| 触达 | 站内信 / 邮件 |

个人中心支持对订阅任务的编辑、启停控制。不同角色（普通/高级/企业）可订阅收藏数量分级，形成分级运营体系。

> 关联页面：[[360-quake-attacker-oriented-features]] 中「一键批量 IP 归属查询」与订阅机制可组合实现「资产收集 → 持续监控 → 变更告警」全链路闭环。

---

## 二、批量 IP 地址搜索

### 批量检索入口

所有搜索输入框新增「IP 批量搜索」按钮，支持两种输入模式：

1. **文件上传**：支持文本文件批量导入
2. **直接输入**：多行粘贴 IP/网段（CIDR）

单次上限 1000 条，官方说明为「先上线观察反馈，后续调整」，大规模需求建议调用 API 接口。

### 批量搜索与收藏联动

批量搜索弹窗提供「收藏并检索」按钮，检索完成后自动生成收藏记录，后续可通过订阅机制持续跟踪该 IP 列表的端口/协议/指纹变动。

结果页右上角新增「选取收藏列表」下拉，支持在已有 IP 清单上快速发起二次检索。

### 基于批量 IP 的二次发掘

工作流：
1. 选中一个已收藏的 IP 列表（作为作用域）
2. 在搜索框追加特征语法（如 `port:"3389" AND protocol:"rdp"`）
3. 仅在该 IP 集合内命中，实现「范围限定 + 特征筛选」的精准侦察

> 关联页面：[[src-asset-collection-vulnerability-hunting-workflow]] 中「在线资产搜集（Chaos、RapidDNS、360 Quake）」与本功能可形成「外部资产拉取 → Quake 批量验证 → 收藏订阅监控」的标准化 SRC 侦察流水线。

---

## 三、搜索历史记录

### 即时回调

搜索框聚焦时默认下拉最近搜索历史，支持一键复用，减少重复输入。

### 全量归档

个人中心 → 搜索历史提供完整时间轴视图，支持按时间/关键词检索历史语法。

### 隐私控制

提供「关闭历史记录」开关，开启后后台清空既有记录并停止新记录写入，满足红队演练、敏感目标侦察的 OPSEC 需求。

> 关联页面：[[redteam-hw-opsec-guidelines]] 中「工具指纹清洗与流量加密」一节，搜索历史清理属于浏览器/平台侧痕迹清理的重要补充。

---

## 四、RDP 深度协议识别增强

Quake 在「探索 → 图形化服务测绘」已支持 RDP/VNC/X11 截图识别，v4.3.0 在响应层（Response）进一步深化协议解析，新增以下字段：

### 协议内容深度解析

| 字段 | 示例值 | 说明 |
|------|--------|------|
| 协议版本 | `Version: 10.0.14393` | Windows 构建版本 |
| 操作系统 | `OS: Windows 10` | 直接识别 OS 类型 |
| NetBIOS 计算机名 | `Netbios Computer Name: TRANSIP-VPS` | 内网主机名 |
| NetBIOS 域名 | `Netbios Domain Name: TRANSIP-VPS` | 域环境判断依据 |
| FQDN | `Fqdn: TRANSIP-VPS` | 完全限定域名 |
| DNS 域名 | `Dns Domain Name: TRANSIP-VPS` | DNS 域后缀 |
| 系统时间 | `System Time: 2020-12-18 11:50:47.209537` | 时区/时钟偏移分析 |

### SSL/TLS 指纹体系

- **SSL 证书**：完整证书链解析
- **SSL/TLS 握手包**：ClientHello/ServerHello 明文特征
- **JARM 指纹**：`2ad2ad16d2ad2ad22c2ad2ad2ad2adfd9c9d14e4f4f67f94f0359f8b28f532`  
  用于 TLS 服务端配置聚类识别，配合 [[jsonp-honeypot-detection]] 中蜜罐指纹库可快速排除高交互蜜罐。

### RDP 图像与 OCR 文字识别

- **截图获取**：登录界面/桌面快照
- **OCR 结构化提取**：Windows 用户名、头像、背景文字等
- **搜索语法支持**：`rdp.ocr:"Peter"` 直接命中用户名为 Peter 的 RDP 服务

> 实战价值：  
> 1. **凭证喷射前置侦察** —— 批量枚举存在特定用户名的 RDP 资产  
> 2. **蜜罐甄别** —— 真实主机通常有真实用户名/头像，蜜罐多为默认/空  
> 3. **资产画像丰富** —— 结合 NetBIOS/DNS/FQDN 还原内网拓扑  

> 关联页面：[[deep-protocol-feature-analysis]] 中「高仿真请求构造 → 高信息熵响应采集 → 多维度特征关联分析」方法论，RDP 深度识别正是该方法论在单一协议上的极致落地。

---

## 五、Quake CLI 命令行工具（试用版）

### 定位与获取

- **项目地址**：GitHub 开源发布（文中隐去链接）
- **分发形式**：预编译可执行二进制，原生支持 Windows / Linux
- **版本策略**：试用版先行，后续迭代完善

### 核心功能矩阵

| 功能 | 说明 |
|------|------|
| 域名/子域名查询 | `quake domain -t example.com` |
| IP/网段查询 | `quake ip -t 192.168.1.0/24` |
| 端口/关键词原始搜索 | `quake search -q 'port:"3389"'` |
| 自定义正则高亮（`-f`） | 任意正则匹配响应体并终端高亮 |

### 实战示例：Exchange 内部版本提取

```bash
quake search -q 'product:"Microsoft Exchange"' -f 'Version:\s*(\d+\.\d+\.\d+\.\d+)'
```

- `-f` 支持完整 PCRE 正则，捕获组自动高亮
- 可用于版本指纹批量采集、组件清单自动化生成

> 自动化集成建议：  
> 1. 配合 [[pocsuite3-vulnerability-testing-framework]] 将 CLI 输出作为 POC 目标输入  
> 2. 接入 CI/CD 流水线实现「资产拉取 → 指纹识别 → 漏洞验证」全自动闭环  
> 3. 结合 [[arl-continuous-asset-monitoring-fingerprint-detection]] 的持续化监控架构，CLI 充当「采集探针」角色

---

## 六、版本迭代脉络与生态定位

| 版本 | 核心主题 | 关键能力增量 |
|------|----------|--------------|
| v4.3.0 (2020-12) | **持续化监控 × 自动化作战** | 收藏订阅、批量 IP、搜索历史、RDP 深度识别、CLI |
| v5.0 Beta (2021) | **UI 重构 × 新用户引导** | 双视图模式、专题交互简化、IP 高精定位 |
| v5.2 (2021) | **智能化检索 × API 开放** | 智能语法推荐、Response 检索优化、API 免费额度 |
| v5.3 / v5.5 (2022) | **攻击面管理 × 红蓝对抗** | 蜜罐排除、C段查询、聚合分析、CDN排除、跳转链路 |

> 完整版本时间线见 [[360quake-space-mapping-wechat-archive-202011-202304]]。

---

## 七、最佳实践组合拳

| 场景 | 功能组合 | 产出 |
|------|----------|------|
| **HVV 蓝方资产巡检** | 批量 IP 导入 → 收藏 → 每日订阅邮件 → RDP OCR 发现弱口令账号 | 资产变更零遗漏、高危服务即时感知 |
| **红方目标侦察** | CLI 批量拉取子域名/IP → 本地去重 → 搜索历史留痕 → 关闭历史记录清理痕迹 | 自动化侦察、OPSEC 可控 |
| **威胁情报溯源** | JARM 指纹聚类 → 关联 SSL 证书/NetBIOS → 研判 C2 基础设施指纹 | [[360-quake-extended-threat-intelligence-application]] 风格的全网关联分析 |
| **供应链资产监控** | 收藏规则语法（`rule:`）封装复杂指纹 → 订阅推送 → 聚合分析多维画像 | [[quake-aggregation-analysis-enhancement]] 落地 |

---

## 八、参考与延伸阅读

- [[360-quake-attacker-oriented-features]] —— HVV/红蓝对抗场景下的五大实战能力增强
- [[360-quake-extended-threat-intelligence-application]] —— BazarLoader/Conti C2 基础设施批量发现实战
- [[360-quake-search-syntax-usage-tips]] —— Favicon/Body/Response Header 三大指纹检索技术体系
- [[quake-aggregation-analysis-enhancement]] —— 聚合分析功能升级与泛微 OA 实战语法
- [[quake-asset-discovery-jeecgboot-pentest-case-study]] —— 图标哈希定位边缘资产至 Getshell 完整复盘
- [[quake-cloud-waf-bypass-techniques]] —— 四大核心技术路线绕过云 WAF 发现源站
- [[deep-protocol-feature-analysis]] —— 深度协议特征技术体系（高仿真请求、高信息熵响应、AI 多维关联）
- [[jsonp-honeypot-detection]] —— JSONP 蜜罐指纹识别与批量发现方法论
- [[src-asset-collection-vulnerability-hunting-workflow]] —— SRC 漏洞挖掘全流程方法论（含 360 Quake 资产搜集定位）
- [[arl-continuous-asset-monitoring-fingerprint-detection]] —— ARL 持续化监控架构与自定义指纹接入
- [[redteam-hw-opsec-guidelines]] —— 红队演练 OPSEC 全流程守则
- [[pocsuite3-vulnerability-testing-framework]] —— PoC 编写与自动化验证框架，可消费 CLI 输出
- [[360quake-space-mapping-wechat-archive-202011-202304]] —— 360 Quake 微信归档索引，含完整版本迭代时间线

---

> 页面维护提示：本页面基于 2020-12-18 官方公众号文章整理，后续版本新增功能（如 v5.0+ 的智能语法推荐、Response 检索优化、专题研究报告等）请在对应版本页面补充，本页保持 v4.3.0 版本快照语义不变。

## 来源

- [360Quake空间测绘-202011-202304_77](../sources/360Quake空间测绘-202011-202304_77.md)
