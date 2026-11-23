---
title: Bluewave：macOS 蓝牙零点击漏洞组合分析
description: 360 Alpha Lab 发现的 macOS 蓝牙零点击漏洞组合 Bluewave，影响多版本 macOS，可获取 ROOT 权限并实现连锁攻击，苹果官方致谢并奖励
  75,000 美元赏金。
category: program-analysis
tags:
- 360 Alpha Lab
- macOS
- 蓝牙安全
- 零点击漏洞
- Bluewave
- CVE-2019-8853
- 远程代码执行
- 权限提升
- 漏洞挖掘
- 威胁情报
date: 2020-05-01
updated: '2026-11-24'
---

## 概述

**Bluewave** 是由 360 Alpha Lab 团队发现并报告的一组 macOS 蓝牙协议栈零点击（Zero-Click）远程代码执行漏洞组合。该漏洞组合包含 5 个漏洞，其中 **CVE-2019-8853** 为核心漏洞。攻击者无需任何用户交互，仅需目标设备开启蓝牙即可实现远程利用，获取系统最高 ROOT 权限，并可通过蓝牙连接关系发起蠕虫式连锁攻击。

苹果官方于 2020 年 3 月发布安全更新修复该漏洞组合，并在两份安全通告（[HT211100](https://support.apple.com/zh-cn/HT211100)、[HT210919](https://support.apple.com/en-us/HT210919)）中公开致谢 360 Alpha Lab，授予漏洞赏金 **75,000 美元**。

## 漏洞核心特性

### 零点击无交互利用
- 无需用户点击、授权或交互任何弹窗
- 仅需受害设备**开启蓝牙功能**即可触发
- 属于典型的“零号感染源”型漏洞

### 蠕虫式连锁传播（Bluewave 命名由来）
- 蓝牙进程在所有操作系统中均拥有**高权限（ROOT 级）**
- 设备间通过蓝牙配对建立信任关系
- 攻破一台设备后，可将其作为跳板，向周围已配对的 macOS 设备发起攻击
- 攻击面呈波浪式扩散，形成“蓝牙僵尸网络”潜力

### 权限后果严重
- 成功利用可直接获得 **ROOT 进程权限**
- 可实现：敏感信息窃取、隐私数据回传、任意恶意代码执行、内核级进一步攻击

## 影响版本范围

| macOS 版本 | 影响状态 |
|------------|----------|
| macOS Mojave 10.14.6 | ✅ 受影响 |
| macOS High Sierra 10.13.6 | ✅ 受影响 |
| macOS Catalina 10.15.2 | ✅ 受影响 |
| macOS Catalina 10.15.3 | ⚠️ 仅 CVE-2019-8853 受影响 |

> 360 Alpha Lab 补充确认：CVE-2019-8853 影响范围延伸至 macOS Catalina 10.15.3。

## 时间线与响应

```mermaid
timeline
    title Bluewave 漏洞响应时间线
    2019-12 : 360 Alpha Lab 确认漏洞可利用，向苹果提交完整报告
    2020-03 : 苹果发布安全更新修复漏洞组合
    2020-03 : 苹果官方发布 HT211100 / HT210919 致谢 360 Alpha Lab
    2020-03 : 授予漏洞赏金 75,000 美元
```

## 技术细节溯源（公开信息汇总）

### 攻击面：蓝牙协议栈
- 蓝牙协议栈运行在内核态或高权限系统进程中
- 解析复杂数据包格式（L2CAP、SDP、ATT 等），历史上高危漏洞频发
- 零点击特性源于蓝牙协议的**自动连接、自动配对、服务发现**机制

### 利用链构想（基于公开描述推测）
1. **恶意蓝牙帧构造** → 触发蓝牙协议栈解析逻辑缺陷
2. **内存破坏/类型混淆** → 越界读写或 UAF
3. **ROP/JOP 链构造** → 绕过 PAC、KTRR 等内核缓解措施
4. **内核任意读写原语** → 修改 cred 结构提权至 ROOT
5. **Payload 投递** → 部署持久化后门、窃取钥匙串、截获蓝牙流量
6. **横向移动** → 枚举已配对设备 MAC 地址，重复步骤 1-5

> 详细技术细节尚未由 360 Alpha Lab 公开披露，以上为基于漏洞类型的典型利用路径推测。

## 缓解与修复建议

### 官方补丁
- **立即升级**至苹果发布的最新安全版本：
  - macOS Catalina 10.15.4 及以上
  - macOS Mojave 2020-002 安全更新
  - macOS High Sierra 2020-002 安全更新

### 临时缓解措施（打补丁前）
1. **关闭蓝牙** —— 最直接有效的阻断手段
2. **取消不必要的设备配对** —— 减少攻击面
3. **开启“隐身模式”** —— 降低被主动扫描发现概率
4. **监控异常蓝牙连接日志** —— `Console.app` 过滤 `bluetoothd` 关键字

## 关联 CVE 与参考链接

| CVE 编号 | 描述 | 影响版本补充 |
|----------|------|--------------|
| CVE-2019-8853 | 核心零点击 RCE，蓝牙数据包解析缺陷 | 10.15.3 亦受影响 |
| CVE-2019-8854 | 蓝牙权限提升/信息泄露 | 同套组合 |
| CVE-2019-8855 | 蓝牙内存破坏 | 同套组合 |
| CVE-2019-8856 | 蓝牙逻辑缺陷 | 同套组合 |
| CVE-2019-8857 | 蓝牙拒绝服务/信息泄露 | 同套组合 |

- 苹果官方致谢页面：[HT211100 (中文)](https://support.apple.com/zh-cn/HT211100) / [HT210919 (英文)](https://support.apple.com/en-us/HT210919)
- 360 官方公众号原文：[蓝牙成“零号感染源”，或将吞噬整个苹果！](http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247488798&idx=3&sn=2ac51a9dadd438a35acc487d9e34d0e5)

## 交叉引用与延伸阅读

### Alpha Lab 相关漏洞研究
- [[360-alpha-lab-pixel-tiyunzong-exploit-chain]] — 360 Alpha Lab 发现统信 UOS 本地提权漏洞获官方致谢
- [[360-vulcan-team-vulnerability-research]] — 360 Vulcan 团队 MSRC 漏洞挖掘战绩
- [[360-netlab-fiber-router-zero-day-botnet-exploitation]] — 360 Netlab 披露光纤路由器 0-day 命令注入被僵尸网络在野利用

### 蓝牙安全与协议分析
- [[ble-packet-capture-comparison]] — BLE 空口抓包方案对比（Ubertooth One、CC2540、nRF Sniffer 等）
- [[ble-smart-bracelet-protocol-analysis-attack]] — BLE 智能手环协议逆向与任意消息推送实战
- [[nrf-sniffer-ble-setup-guide]] — nRF Sniffer + Wireshark 抓包环境搭建与配对流量解密
- [[0w1club-hardware-atlas]] — 0w1Club 硬件设备清单含 Ubertooth One 蓝牙抓包设备

### 零点击/近场攻击面扩展
- [[apple-imageio-zero-click-vulnerability-2020]] — Apple Image I/O 零点击漏洞（影响 iOS/macOS/watchOS/tvOS）
- [[cve-2016-4631-apple-imageio-tiff-rce]] — Apple ImageIO TIFF 解析零交互 RCE（类 Stagefright）
- [[simjacker-sat-browser-vulnerability-analysis]] — Simjacker：SIM 卡 S@T Browser 远程定位零点击攻击

### 红队视角：蓝牙作为横向移动通道
- [[badusb-hid-attack-arduino-leonardo]] — FIN7 APT 利用 BadUSB HID 攻击投递后门
- [[raspberry-pi-zero-w-badusb]] — 树莓派 Zero W 实现 BadUSB 两大技术路线（P4wnP1 / USB Gadget HID）
- [[usb-hid-traffic-forensics]] — USB HID 流量取证与键盘/鼠标报告描述符分析

## 小结

Bluewave 漏洞组合展示了**近场无线协议栈**作为“零号感染源”的毁灭性潜力：零交互、高权限、蠕虫传播三大特性叠加，使其成为移动办公时代最棘手的攻击面之一。事件也再次印证了 **360 Alpha Lab** 在操作系统底层、近场通信、硬件供应链等前沿攻防领域的持续研究能力。

> **防御启示**：任何拥有高权限、自动解析非受信数据的系统服务（蓝牙、NFC、Wi-Fi Direct、UWB 等）均应纳入**受攻击面建模**与**模糊测试**常态化覆盖范围；终端侧应提供“单键关闭所有近场无线电”能力，降低暴露窗口期。

---

*页面维护者：数字知识库策展人*  
*最后更新：2025-01-15*  
*数据来源：360 Alpha Lab 微信公众号归档文章、苹果官方安全通告*

## 来源

- [360数字安全-202001-202009_275](../sources/360数字安全-202001-202009_275.md)
