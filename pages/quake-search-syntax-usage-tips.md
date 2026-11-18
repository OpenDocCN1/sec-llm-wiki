---
title: 360 Quake 空间测绘引擎进阶搜索语法与实战技巧
description: 系统梳理 360 Quake 空间测绘引擎的进阶搜索语法与实战技巧：name:unknown 识别未知协议、response_hash 精确匹配响应特征、隐藏产品‘扫描黑洞’溯源蜜罐、空响应
  MD5 检测对抗行为、多端口 OR/AND 检索、批量搜索清空、域名通配符差异等
category: program-analysis
tags:
- 360 Quake
- 网络空间测绘
- 搜索语法
- unknown 服务
- response_hash
- 隐藏产品标记
- 空响应检测
- 多端口检索
- 通配符
- 批量清空
- 实战技巧
- 资产测绘
- 协议识别
- 蜜罐识别
date: '2023-04-01'
updated: '2026-11-18'
---

## 概述

本页面整合自 360 Quake 微信公众号归档文章《一些内部未公开的小蜜蜜》，系统沉淀 Quake 搜索语法实战技巧，形成可落地的空间测绘语法速查与实战指引。内容覆盖未知协议识别、响应特征精确匹配、隐藏产品标记溯源、空响应对抗检测、多端口组合检索、批量搜索清空、域名通配符差异等核心进阶用法。

> 关联页面：[[360quake-space-mapping-wechat-archive-202011-202304]]、`[[iot-reconnaissance-information-gathering]]`、`[[gitlab-version-fingerprinting-static-assets]]`、`[[cve-2022-36537-r1soft-zk-rce]]`、`[[pan-os-globalprotect-version-detection-etag]]`

---

## 一、未知协议识别：`name:unknown`

### 语法说明

使用 `name:unknown` 可检索系统中无法识别协议类型的服务数据。这类“未识别”协议数量不少，具有相当研究价值。

### 实战价值

- 发现 Quake 尚未收录的协议指纹
- 识别非标准端口运行的已知服务
- 通过反馈功能或官方微信（quake_360）提交新协议特征，完善指纹库

### 典型场景

![unknown 服务检索示例](../Images/deecaefad47615e332fa65afebab21f2.png)

> **提示**：若在 unknown 结果中发现已知协议，建议主动反馈以扩充指纹库覆盖面。

---

## 二、响应特征精确匹配：`response_hash`

### 语法说明

`response_hash:"<MD5值>"` 实现**完全匹配**（非包含关系）检索，可一键定位所有返回完全相同响应内容的目标。

### 典型用例

```plaintext
response_hash:"b5f3729e5418905ad2b21ce186b1c01d"
```

上述哈希对应软银（SoftBank）专用特征响应，可能为专有协议标识或特定设备指纹。

### 权限提示

该语法目前仅终身用户可用，尚未公开开放。

### 实战延伸

- 配合 `name:unknown` 反向溯源：先用 unknown 发现异常响应 → 计算其 response_hash → 全网精确匹配同类目标
- 适用于设备指纹识别、蜜罐特征溯源、僵尸网络 C2 统一响应检测

---

## 三、隐藏产品标记溯源：`product:"扫描黑洞"`

### 发现背景

系统内置非公开产品条目“扫描黑洞”，有专门英文名称，非随意录入。但产品库中直接检索该名称结果为零，说明为内部标记用途。

### 特征画像

| 特征 | 表现 |
|------|------|
| 端口数量 | 极多，覆盖大量常见/非常见端口 |
| 协议识别 | 多为 unknown 或无响应信息 |
| 行为模式 | 消耗扫描性能、模拟全开放端口 |

### 判定结论

初步判定为**蜜罐**或**扫描对抗设施**（如 Tarpit、无限端口模拟器），体现网络空间测绘的对抗性本质。

### 实战建议

- 资产收集阶段排除此类 IP，避免干扰统计
- 红队侦察时识别并绕过，防止暴露扫描特征
- 蓝队部署时可参考此类特征构建欺骗防御体系

> 关联页面：`[[iot-firmware-backdoor-detection-analysis]]`（蜜罐/后门检测视角）

---

## 四、空响应检测对抗行为：`response_hash:"d41d8cd98f00b204e9800998ecf8427e"`

### 原理说明

MD5 值 `d41d8cd98f00b204e9800998ecf8427e` 为**空字符串**的 MD5。端口扫描显示开放，但对所有探针均无响应（暂无数据），非权限问题。

### 检索语法

```plaintext
response_hash:"d41d8cd98f00b204e9800998ecf8427e"
```

### 安全含义

排除“扫描黑洞”干扰后，此类 IP 至少表明存在**主动对抗行为**或**特定目的部署**（如：仅接受特定协议/特定源 IP 的连接、故意丢弃探测包、非标准协议栈），具有进一步研究价值。

### 典型场景

- 定向攻击的跳板机/中转节点（仅响应 C2 流量）
- 工控设备/物联网设备的非标准管理端口
- 红队基础设施的隐蔽监听端口

---

## 五、实用技巧合集

### 多端口组合检索

#### 语法

```plaintext
ports: "80,8080,443"
```

#### 逻辑差异

| 数据类型 | 逻辑关系 | 说明 |
|----------|----------|------|
| 服务数据 | OR（并集） | 任一端口匹配即返回该服务记录 |
| 主机数据 | AND（交集） | 需同时开放所有指定端口才返回该主机记录 |

#### 实战应用

- 快速定位 Web 管理界面常见端口组合
- 筛选同时开放 HTTP/HTTPS/代理端口的主机（可能为负载均衡、CDN 节点、多服务主机）

### 批量搜索清空

#### 问题现象

- 搜索结果残留上一次内容
- 简单语句无结果但预期应有数据

#### 根因

“您的操作太快了”导致前端状态未重置，后端仍处理旧请求。

#### 解决方法

在批量搜索界面点击 **“清空”** 功能，强制进行一次真·重新检索。

![批量搜索清空按钮](../Images/fbe2c1135b7babdd620046f169f2db67.png)

### 域名通配符差异

#### 两种写法对比

| 写法 | 匹配示例 | 说明 |
|------|----------|------|
| `domain:*.baidu.com` | `www.baidu.com`、`api.baidu.com` | 标准子域名通配，匹配“点分隔的完整标签” |
| `domain:*baidu.com` | `www.baidu.com`、`testbaidu.com`、`xbaidu.com` | 模糊后缀匹配，**不限制点分隔**，覆盖面更广 |

#### 关键注意事项

> **特别注意：不要加引号，别问原理问就是超纲题**

#### 实战建议

- 资产收集初期用 `*baidu.com` 广撒网，发现关联域名
- 确认核心域名后用 `*.baidu.com` 精准枚举子域名
- 结合 `[[gitlab-version-fingerprinting-static-assets]]` 中 Favicon Hash + Quake 联动思路，可进一步关联同组织资产

---

## 六、综合实战工作流示例

### 蜜罐/对抗设施排查流程

```mermaid
flowchart TD
    A[目标 IP 段] --> B{name:unknown 检索}
    B -->|发现异常响应| C[计算 response_hash]
    C --> D[response_hash 精确匹配全网同类]
    D --> E{是否为扫描黑洞 product}
    E -->|是| F[标记为蜜罐/对抗设施 排除]
    E -->|否| G[人工分析 响应特征/协议]
    G --> H[判定: 真实服务 / 定向监听 / 非常规部署]
    A --> I[response_hash:空响应MD5 检索]
    I --> J[排除黑洞后 剩余为主动对抗节点]
```

### 资产收集增强组合

```plaintext
# 1. 广域资产发现
domain:*target.com

# 2. 精准子域名枚举
domain:*.target.com

# 3. 核心端口服务识别
domain:target.com ports:"80,443,8080,8443"

# 4. 未知协议排查
domain:target.com name:unknown

# 5. 空响应对抗节点识别
domain:target.com response_hash:"d41d8cd98f00b204e9800998ecf8427e"

# 6. 特征响应溯源 (需终身用户)
# response_hash:"<已知特征MD5>"
```

---

## 七、参考与延伸阅读

| 页面 | 关联点 |
|------|--------|
| [[360quake-space-mapping-wechat-archive-202011-202304]] | Quake 微信归档索引、语法速查总表 |
| [[iot-reconnaissance-information-gathering]] | IoT 设备信息收集中 Quake/ZoomEye 协同使用 |
| [[gitlab-version-fingerprinting-static-assets]] | GitLab 版本指纹识别结合 Quake 全网测绘 |
| [[cve-2022-36537-r1soft-zk-rce]] | CVE-2022-36537 影响资产通过 Quake 测绘分析 |
| [[pan-os-globalprotect-version-detection-etag]] | PAN-OS GlobalProtect 版本检测结合 Quake 资产分布 |
| [[iot-firmware-backdoor-detection-analysis]] | 固件后门/蜜罐检测视角的对抗特征分析 |
| [[deep-protocol-feature-analysis]] | 360 Quake 深度协议特征技术体系（高仿真请求、高信息熵响应、多维特征关联） |

---

## 八、变更记录

| 日期 | 版本 | 变更说明 |
|------|------|----------|
| 2023-04-01 | 1.0 | 初始版本：整合《一些内部未公开的小蜜蜜》全文，结构化沉淀 7 大进阶技巧并建立交叉引用 |

---

> **社群入口**：添加管理员微信 **quake_360**，备注“进群”受邀加入 QUAKE 交流群。

## 来源

- [360Quake空间测绘-202011-202304_25](../sources/360Quake空间测绘-202011-202304_25.md)
