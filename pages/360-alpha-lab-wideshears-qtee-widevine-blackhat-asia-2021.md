---
title: 360 Alpha Lab Black Hat Asia 2021：Wideshears 攻陷 QTEE 上的 Widevine
description: 360 Alpha Lab 在 Black Hat Asia 2021 发表「Wideshears」议题，首次在五年内攻破高通 QTEE
  上的 Widevine TA，实现可信执行环境代码执行与密钥泄露
category: program-analysis
tags:
- 360 Alpha Lab
- Black Hat Asia 2021
- Wideshears
- QTEE
- Widevine
- TrustZone
- TEE
- 可信执行环境
- 高通
- 漏洞挖掘
- 赵奇
date: '2021-05-07'
updated: '2026-11-29'
---

## 概述

2021 年 5 月 4 日至 7 日，**Black Hat Asia 2021**（亚洲黑帽大会）在线上举行。作为全球信息安全行业最高盛会之一，Black Hat 大会议题通过率不足 20%，入选即代表安全研究人员技术实力的最高认可。

**360 Alpha Lab（阿尔法实验室）** 漏洞挖掘与利用资深工程师 **赵奇** 发表主题为 **《Wideshears：研究与攻陷 QTEE 上的 Widevine》** 的演讲，**首次在五年内攻破高通 QTEE 上的 Widevine TA**，实现可信执行环境（TEE）代码执行，并从高通保管密钥、指纹等重要数据的 SFS 文件系统中泄露加密信息。

## 技术背景

### TrustZone 与 TEE

在 Android 平台上，**TrustZone** 是单独创建出来用于可信计算的模块。许多 Android 设备和嵌入式系统使用 **TEE（Trusted Execution Environment，可信执行环境）** 实现安全功能，涵盖指纹、密码、人脸识别、支付等核心场景。TEE 分析难度高、代码不开源，一旦出现问题危害极大。

### QTEE 与 Widevine

- **QTEE**：高通公司 TrustZone 技术的实现。在 QTEE 上运行具有较高安全需求的应用（TA），即便 Android 系统本身被攻陷，其中的应用仍能安全运行。
- **Widevine**：运行在 QTEE 上的安全需求极高的 TA（可信应用），负责 DRM 等核心内容保护功能。

> 相关技术背景可参考：[[qualcomm-qsee-trustzone-tee-vulnerabilities]]《高通 QSEE/TrustZone/TEE 关键漏洞深度解析》

## 核心成果

### Wideshears 攻击链

1. **漏洞挖掘**：在 Widevine 代码实现中发现一系列漏洞
2. **代码执行**：触发 Widevine TA 中的代码执行，攻破 TEE 隔离边界
3. **密钥泄露**：从高通 SFS（Secure File System）文件系统中提取加密密钥、指纹等敏感数据

### 里程碑意义

- **历史性突破**：近五年来针对高通 QTEE 的首次同类利用
- **目标价值极高**：Widevine 作为核心 DRM 组件，攻破难度大、影响面广
- **补全研究空白**：此前学术界与工业界针对 Kinibi、TEEGRIS、OP-TEE 等 TEE 平台研究较多，QTEE 长期缺乏公开利用研究

## Alpha Lab 战绩回顾

360 Alpha Lab 长期致力于主流系统漏洞挖掘与利用，拥有丰富的 Android 系统、浏览器等方向实战经验，在国内外斩获多项荣誉：

| 成就类别 | 代表性成果 |
|----------|------------|
| 国际顶级奖项 | Pwnie Awards “史诗级成就”大奖 |
| 厂商致谢 | 发现 400+ 谷歌、高通等厂商漏洞并获公开致谢，多次获单独致谢 |
| 谷歌 ASR 最高奖 | “穿云箭”系列漏洞，斩获 112,500 美元最高奖金 |
| 谷歌 VRP 最高奖 | “梯云纵”系列漏洞，斩获 201,337 美元历史最高奖金 |
| 安卓内核通杀 | “水滴”漏洞，获谷歌 14,000 美元奖励 |
| 世界黑客大赛 | 10 次 Pwn2Own、天府杯等单项冠军 |
| 顶会演讲 | 多次受邀 Black Hat、USENIX、Defcon、CanSecWest、HITB、CodeBlue、PacSec、HITCON 等发表议题 |

> 另一 360 Alpha Lab 顶会成果可参考：[[360-alpha-lab-pixel-tiyunzong-exploit-chain]]《macOS 蓝牙零点击漏洞组合 "Bluewave"》  
> 360 在 Chrome VRP 的持续领跑：[[2021-chrome-vrp-top20-360-achievement]]《2021 Chrome VRP 榜单：360 包揽榜首，李超成中国首位登顶者》

## 行业影响与意义

- **提升 TEE 安全研究门槛**：证明 QTEE 并非不可攻破，推动厂商加固 TEE 实现
- **推动产业链重视供应链安全**：芯片级 TEE 安全直接影响上层 DRM、支付、生物识别等核心业务
- **树立中国安全团队国际话语权**：在 Black Hat 等顶级舞台持续输出原创高难度研究，展示中国漏洞挖掘实力

## 相关知识页面交叉引用

- [[qualcomm-qsee-trustzone-tee-vulnerabilities]] - 高通 QSEE/TrustZone/TEE 漏洞深度解析（CheckPoint、Zimperium 研究）
- [[360-alpha-lab-pixel-tiyunzong-exploit-chain]] - 360 Alpha Lab macOS 蓝牙零点击漏洞 "Bluewave"
- [[2021-chrome-vrp-top20-360-achievement]] - 360 在 2021 Chrome VRP 榜单的统治力
- [[bluewave-macos-bluetooth-vulnerabilities]] - Bluewave 漏洞技术细节补充页
- [[firmwaretotal-iot-firmware-analysis-platform]] - 360 FirmwareTotal 固件分析平台，支撑 IoT/TEE 供应链安全研究
- [[iot-firmware-security-issue-taxonomy]] - IoT 固件安全问题分类学，含 TEE/TrustZone 相关威胁建模

## 时间线

| 日期 | 事件 |
|------|------|
| 2021-05-04 至 05-07 | Black Hat Asia 2021 在线举办 |
| 2021-05-07 | 360 微信公众号发布议题宣传文章 |
| 2021-05 | Wideshears 议题细节在安全社区传播，推动 QTEE 安全研究热度 |

## 参考资料

- 360 微信公众号原文：《360亮相Black Hat 2021黑帽峰会：研究与攻陷Android可信执行环境上的安全应用》
- Black Hat Asia 2021 官方日程：Wideshears: Researching and Exploiting Widevine on QTEE
- 赵奇过往演讲：Pwn2Own、天府杯、Black Hat、Defcon 等会议公开资料

## 来源

- [360数字安全-202009-202112_235](../sources/360数字安全-202009-202112_235.md)
