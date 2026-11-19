---
title: Selfmite SMS蠕虫家族变种对比分析
description: 深度解析Selfmite.A与Selfmite.B两代短信蠕虫技术演进，揭示Selfmite.B远程C2动态控制传播链路、联系人窃取、广告变现等恶意行为全链路
category: program-analysis
tags:
- Selfmite
- SMS Worm
- Android Malware
- C2 Communication
- Mobile Security
- Threat Analysis
- 360 Security
date: 2024-01-15
updated: '2026-11-20'
---

## 概述

Selfmite 是一款伪装成 Google Plus 应用的 Android 短信蠕虫家族，最早于 2014 年 6 月被发现。本文对比分析了 Selfmite.A 与 Selfmite.B 两个主要变种的技术特征，重点揭示 **Selfmite.B 引入远程 C2 动态下发指令** 的关键演进，使其攻击手段更隐蔽、传播范围更广、危害更大。目前 360 手机卫士已可全面查杀该家族样本。

## Selfmite 家族变种技术对比

### Selfmite.A：静态硬编码传播链路

Selfmite.A 为家族早期变种，核心恶意行为为 **遍历联系人列表并向前 20 名联系人发送固定恶意链接**。

#### 关键技术特征
- **传播机制**：读取设备联系人，选取前 20 条记录群发短信
- **载荷投递**：恶意短链接 **硬编码在代码中**，无动态变更能力
- **触发条件**：本地逻辑直接触发，无外部交互依赖

```text
[图一] Selfmite.A 代码片段显示固定恶意 URL 字符串
```

#### 局限性
- 链接一旦失效或被拦截，传播链路彻底中断
- 无法根据运营策略调整发送内容、频率或目标范围
- 缺乏持久化运营与变现能力

---

### Selfmite.B：远程 C2 动态控制全链路

Selfmite.B 实现了 **从静态传播到动态运营的质变**，所有核心参数由云端下发，具备完整的恶意商业化闭环。

#### 核心架构演进：C2 指令下发体系

| 维度 | Selfmite.A | Selfmite.B |
|------|------------|------------|
| 短信内容 | 硬编码固定 | **C2 动态下发** |
| 目标联系人 | 前 20 条 | **全量联系人遍历** |
| 触发时间 | 本地即时触发 | **服务端指定调度** |
| 恶意链接 | 静态短链 | **动态短链 + 落地页切换** |
| 扩展功能 | 无 | 广告变现、流量劫持、持久化、反卸载 |

#### C2 通信流程复现

```mermaid
sequenceDiagram
    participant Victim as 受害设备
    participant C2 as C2 服务器
    Victim->>C2: HTTP POST 请求指令 (上传基础设备信息)
    C2-->>Victim: JSON 响应 {sms_content, short_url, config_flags...}
    Victim->>Contacts: 遍历全量联系人发送短信 (含动态短链)
    Victim->>C2: 上传完整联系人列表 (隐私窃取)
    Victim->>AdMob: 请求展示广告 (广告变现)
    Victim->>Browser: 静默打开指定 URL (流量刷量)
    Victim->>Launcher: 创建桌面快捷方式 (驻留入口)
    Victim->>C2: 定时上报心跳/状态 (持久化在线)
    Victim->>Notification: 推送广告通知 (二次触达)
    Victim->>DeviceAdmin: 激活设备管理器 (反卸载保护)
    Victim->>PlayStore: 唤醒 Google Play (诱导下载/刷量)
```

#### 恶意行为全景图谱

| 行为类别 | 具体动作 | 技术实现细节 | 攻击意图 |
|----------|----------|--------------|----------|
| **传播扩散** | 全量联系人群发短信 | `ContentResolver.query(ContactsContract.Contacts.CONTENT_URI)` + `SmsManager.sendTextMessage()` | 蠕虫式自复制扩散 |
| **隐私窃取** | 上传联系人列表 | 序列化联系人对象为 JSON，HTTP POST 至 C2 | 构建社工库、精准钓鱼、转卖黑产 |
| **广告变现** | 嵌入 AdMob 广告 SDK | `AdView.loadAd(AdRequest)` 在后台静默请求 | 刷广告展示/点击收益，黑产变现核心 |
| **流量劫持** | 静默打开浏览器访问指定 URL | `Intent.ACTION_VIEW` + 目标 URL，无用户感知 | 刷网站流量、广告联盟作弊、SEO 作弊 |
| **持久化驻留** | 创建多个桌面快捷方式 | `Intent.ACTION_INSTALL_SHORTCUT` 批量写入 Launcher 数据库 | 增加用户误触入口，配合 IP 地理定位投放下载页 |
| **C2 心跳** | 后台定时上报设备状态 | `AlarmManager` / `Handler` 循环任务 + HTTP 上报 | 维持僵尸网络在线率，便于指令下发 |
| **推广触达** | 通知栏推送广告 | `NotificationManager.notify()` 构造广告通知 | 绕过应用前台限制，强制曝光 |
| **反卸载** | 激活设备管理器 | `DevicePolicyManager.setActiveAdmin()` 请求权限 | 阻止用户卸载，获得系统级持久化 |
| **诱导下载** | 唤醒 Google Play 访问指定应用页 | `Intent(Intent.ACTION_VIEW, Uri.parse("market://details?id=..."))` | 刷应用下载量、好评率，ASO 作弊 |

> **注**：测试期间点击桌面快捷方式未触发跳转，据国外厂商分析，其会根据 **IP 地理位置** 动态决定落地行为（打开网页 / 下载 APK），体现运营侧的精细化投放策略。

---

## 演进趋势溯源：短信蠕虫家族时间线

Selfmite 并非孤例，短信蠕虫作为移动端传播经典模型，自 2012 年起持续演变：

| 家族 / 事件 | 发现时间 | 核心特征 | 关联标签 |
|-------------|----------|----------|----------|
| **Early SMS Worm** | 2012 | 首批利用短信群发传播的 Android 恶意代码 | `SMS Worm` `Early Stage` |
| **Selfmite.A** | 2014-06 | 硬编码链接、前 20 联系人、基础蠕虫逻辑 | `Static C2` `Selfmite` |
| **Selfmite.B** | 2014-H2 | **动态 C2、全量联系人、广告变现、持久化、反卸载** | `Dynamic C2` `Monetization` `Selfmite` |
| **“XX神器”短信蠕虫** | 2014 | 国内大规模爆发，社工诱导 + 短信群发，影响面极广 | `China Outbreak` `Social Engineering` |

> **防御启示**：短信蠕虫的核心传播向量始终是 **“社工诱导 + 短信群发 + 短链跳转”**，随着 C2 动态化、变现多元化、对抗升级，单纯依靠静态特征查杀已失效，需结合 **网络行为基线、C2 基础设施画像、隐私数据流向监测** 进行立体防御。

---

## 检测与缓解建议

### 终端侧防护
- 部署 **360 手机卫士** 等主动防御类安全软件，开启 “未知来源应用安装拦截”“短信发送监控”“设备管理器异常激活告警”
- 定期审查 **设备管理器列表**，撤销非必要应用的管理权限
- 关注 **通知栏权限**，禁止不明应用发送通知

### 网络侧溯源
- 收集样本中的 **C2 域名 / IP**，结合 [[360-quake-extended-threat-intelligence-application]] 等网络空间测绘平台进行关联分析，挖掘同基础设施样本
- 监测异常 **短信群发流量特征**（高频、同内容、含短链），关联运营商侧反垃圾体系拦截

### 用户侧习惯
- **不点击未知来源短信链接** 下载安装应用
- 仅从官方应用商店（Google Play、厂商应用市场）获取应用
- 定期备份通讯录，降低隐私窃取损失

---

## 交叉引用与延伸阅读

- [[android-sms-trojan-analysis-case-study]] — Android 短信拦截木马技术实现与 C2 溯源完整案例
- [[alipay-activity-hijacking-malware-analysis]] — 针对支付宝的 Activity 劫持木马，含短信控制与隐私窃取链路
- [[simjacker-sat-browser-vulnerability-analysis]] — SIM 卡浏览器漏洞实现远程定位与短信指令下发
- [[360-quake-extended-threat-intelligence-application]] — 基于 360 Quake 批量发现 C2 基础设施的威胁情报生产流程
- [[iot-firmware-backdoor-detection-analysis]] — IoT 固件后门检测中的 Telnet/隐藏界面/命令注入模式，对比移动端恶意代码持久化手法
- [[redteam-hw-opsec-guidelines]] — 红队演练中 C2 隐匿、上线隐匿、流量加密等对抗技术，可对照理解恶意软件 C2 设计思路

---

## 参考来源

- 原文：360 安全应急响应中心《移动安全 \| 短信蠕虫 Selfmite.B 分析报告》
- 发布平台：360 SRC 微信公众号 (qihusrc)
- 投稿邮箱：g-sec-src@360.cn

> 本页面由知识库策展人基于归档文章结构化整理，旨在沉淀移动恶意代码家族演进分析方法论，支撦威胁狩猎与移动安全研究。

## 来源

- [360安全应急响应中心-201408-202303_283](../sources/360安全应急响应中心-201408-202303_283.md)
