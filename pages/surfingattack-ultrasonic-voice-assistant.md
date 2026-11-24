---
title: SurfingAttack：超声波无声激活语音助手攻击技术分析
description: 深度解析 SurfingAttack 攻击技术原理：利用超声波编码语音命令无声激活手机数字助手，在 17 种设备中成功控制 15 台，及防御缓解建议。源自
  301在路上 安全快报第 65 期归档。
category: uncategorized
tags:
- SurfingAttack
- 超声波攻击
- 语音助手安全
- 移动安全
- 零点击攻击
- 2020年
- 学术研究
- 301在路上
date: '2020-03-15'
updated: '2026-11-24'
---

## 概述

**SurfingAttack** 是一种利用超声波（Ultrasound）传输编码语音命令，在用户完全无感知的情况下无声激活并控制智能手机语音助手（如 Google Assistant、Siri、Bixby 等）的攻击技术。该研究于 2020 年在加利福尼亚举行的**网络与分布式系统安全研讨会（NDSS Symposium）**上发表，揭示了语音助手在物理层面的侧信道攻击面。

> **核心特征**：非接触、隐蔽性强、无需解锁设备、可穿透固体介质（桌面、玻璃等）传播。

## 攻击原理

### 超声波调制与注入
- 攻击者将恶意语音指令（如“拨打电话”、“发送短信”、“读取通知”、“开启门锁”）调制到 **20kHz 以上超声频段**，超出人耳听觉范围（通常 20Hz–20kHz）。
- 利用**压电换能器（PZT）**或商用超声波扬声器，将调制信号通过固体介质（桌面、金属、玻璃）耦合传播至目标手机底部的麦克风阵列。

### 语音助手接收与执行
- 手机麦克风因**非线性效应**将超声信号解调回可听频段，语音识别管道误判为合法用户语音。
- 由于多数语音助手在锁屏状态下仍响应特定热词（"Hey Google"、"Hey Siri"），攻击可在**设备锁屏、用户离桌**场景下触发。

### 攻击链条
1. **指令构造** → 文本转语音（TTS）生成语音命令
2. **超声调制** → 频谱上移至 20kHz+，功率放大
3. **介质耦合** → 将换能器贴合桌面/支架，利用固体传声
4. **设备拾音** → 手机麦克风非线性解调还原指令
5. **助手执行** → 语音助手识别热词并执行敏感操作
6. **回显窃取** → 可选：通过助手回放语音反馈（如读取验证码）配合超声接收器回传

## 影响范围

研究团队对 **17 款主流智能手机/平板** 实测，**15 款受影响**：

| 厂商 | 受影响机型（示例） | 备注 |
|------|-------------------|------|
| Google | Pixel 1/2/3, Pixel XL | 全系中招 |
| Motorola | Moto Z4, Moto G5 |  |
| Samsung | Galaxy S7, S9, A10e | **Note 10+ 免疫**（麦克风阵列设计差异） |
| Xiaomi | Mi 8, Mi 5, Redmi 6A |  |
| Huawei | P30 Lite, Honor View 10 | **Mate 9 免疫** |
| Apple | iPhone 5/5s/6/6 Plus, iPad 2018 | 通过 `Hey Siri` 触发 |
| Others | OnePlus 5T, Nokia 3.1 |  |

> **免疫机制推测**：三星 Note 10+ 与华为 Mate 9 可能采用了**麦克风阵列波束成形**、**超声滤波器**或**软件端频谱异常检测**，有效抑制了超声解调分量。

## 防御与缓解建议

### 用户侧
1. **禁用锁屏语音唤醒**  
   - Android：设置 → Google → 账号服务 → 搜索、助手与语音 → 语音 → Voice Match → 关闭“Hey Google”  
   - iOS：设置 → Siri 与搜索 → 关闭“允许‘嘿 Siri’”或“按侧边按钮唤醒 Siri”
2. **启用“仅解锁时响应”**  
   部分厂商提供“设备解锁后才允许助手执行敏感操作”选项。
3. **物理隔离**  
   使用**吸音/隔声垫**（如泡沫硅胶垫）垫在手机底部，切断固体传声路径。
4. **关注安全更新**  
   厂商可通过固件推送**超声频段滤波**、**麦克风非线性校准**、**热词检测阈值加固**等缓解补丁。

### 厂商/平台侧
- **麦克风硬件级带通滤波**：在 20kHz 以上引入陡峭衰减。
- **软件端频谱完整性校验**：检测输入音频能量在超声段异常集中，拒绝识别。
- **多麦克风波束成形**：利用空间分集抑制来自桌面耦合方向的信号。
- **敏感操作二次确认**：涉及支付、开锁、发送验证码等高危指令强制要求生物识别或解锁确认。

## 研究背景与学术价值

- **发表会议**：NDSS Symposium 2020（Network and Distributed System Security Symposium）
- **研究团队**：来自 **Michigan State University**、**University of Nebraska-Lincoln**、**Chinese Academy of Sciences** 等机构联合完成。
- **同类工作对比**：
  - *DolphinAttack*（2017, USENIX Security）：首创超声语音注入，但需近距离空气传播，功率大、易被察觉。
  - *SurfingAttack* 创新点：**固体介质耦合传播**，功率需求降低 20dB+，隐蔽性显著提升；系统性评估 17 机型，给出免疫机型分析。

## 同期安全快讯（第 65 期摘录）

本快报同期还报道了以下安全事件，供上下文参考：

1. **MediaTek-SU 漏洞（CVE-2020-0069）**：联发科芯片组权限提升漏洞，恶意应用无需 Root 即获 SUPERUSER 权限。 → [[mediatek-su-vulnerability-cve-2020-0069]]
2. **APT34（伊朗）新活动**：使用更新版 Karkoff 植入物攻击黎巴嫩政府 Exchange 服务器。
3. **ProtonMail 推出 DKIM 密钥管理测试版**：强化自定义域名邮件防伪造能力。
4. **Thoma Bravo 以 39 亿美元收购 Sophos**：网络安全并购大案。
5. **Checkpoint 发布恶意软件沙箱规避技术百科全书**：开放 GitHub 社区共建。
6. **Microsoft Edge 80+ 新增 PUA（潜在不需要应用）下载阻拦**。
7. **英国火车站免费 Wi-Fi 泄露 1.46 亿记录（含 1 万用户邮箱/行程）**：配置错误导致 Elasticsearch 无认证暴露。

## 相关知识页面交叉引用

- [[mediatek-su-vulnerability-cve-2020-0069]] — 同期快报提及的联发科芯片提权漏洞详细分析
- [[daily-security-digest-20200305]] / [[daily-security-digest-20200325]] / [[daily-security-digest-20200330]] — 301在路上 同期每日安全快报系列，提供 2020 年 3 月威胁态势全景
- [[mobile-security]]（待建） — 移动端安全攻防技术专题汇总
- [[acoustic-side-channel-attacks]]（待建） — 声学侧信道攻击技术谱系（含 DolphinAttack、SurfingAttack、LightCommands 等）

## 参考来源

- 301在路上 微信公众号，「快报⁶⁵丨 Android将全面修复Media Tek-SU漏洞」，原文链接见归档。
- NDSS 2020 论文：*SurfingAttack: Interactive Hidden Attack on Voice Assistants Using Ultrasonic Guided Waves*。
- 厂商安全公告：Google Android Security Bulletin 2020-03、三星/华为/小米等厂商后续固件更新说明。

---
*本页面基于 301在路上 安全快报第 65 期归档内容结构化沉淀，旨在为移动安全研究人员、红蓝对抗演练参与者、隐私合规从业者提供可检索、可关联的知识基线。*

## 来源

- [360数字安全-202001-202009_347](../sources/360数字安全-202001-202009_347.md)
