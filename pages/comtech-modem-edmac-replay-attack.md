---
title: Comtech Modem EDMAC/EDMAC2 Replay Attack and BlockStream Bitcoin Satellite
  Vulnerability Analysis
description: Deep analysis of Comtech modem EDMAC/EDMAC2 remote control design flaws
  lacking physical address and time authentication, enabling replay attacks to disrupt
  satellite links via transparent transponder characteristics. Also covers BlockStream
  Bitcoin satellite unencrypted over-the-air data allowing forged transaction injection
  (CVE-2019-9690). Includes disclosure timeline where researcher Hao Jingli reported
  to Comtech on March 17, 2019 with no response, and supply chain risk assessment
  that more modem brands likely share the same physical address authentication gap.
category: ai-security
tags:
- Comtech
- EDMAC
- EDMAC2
- Replay Attack
- Satellite Communication
- BlockStream
- Bitcoin
- CVE-2019-9690
- Transparent Transponder
- 360 Security Research
- POC 2019
- Vulnerability Disclosure
- Supply Chain Risk
date: 2019-11-01
updated: '2026-11-21'
---

## 概述

本页面基于 360 安全研究院独角兽安全团队在 **POC 2019 韩国首尔黑客大会** 上的演讲内容《来自星星的危险》整理，重点剖析两大卫星通信安全缺陷：

1. **Comtech 调制解调器 EDMAC/EDMAC2 远程控制功能缺失物理地址认证与时间认证**，结合透明转发器“原样转发”特性，攻击者可通过重放攻击切断正常卫星链路。
2. **BlockStream 比特币卫星项目空口数据未加密**，攻击者可计算上行频率向卫星注入伪造比特币交易（CVE-2019-9690）。

此类漏洞揭示了卫星通信设备厂商在远程管理接口设计中普遍忽视认证与完整性保护的系统性问题。

**关键更新**：**2019 年 3 月 17 日**，研究员**郝经利**向 Comtech 官方报告上述漏洞，**至今未收到任何回复**。郝经利判断：**“此漏洞不仅仅存在于 Comtech 调制解调器中，猜测更多品牌的调制解调器的远程控制功能都没有做物理地址认证等安全措施”** —— 这指向整个卫星调制解调器供应链的系统性风险。

同期演讲还披露了 **群晖 Synology NAS 9 个漏洞**（由 360 Nirvan Team 陈千发现），已于 2019 年 11 月 5 日部分修复，形成同期会议的多维漏洞披露案例。

## 披露时间线

| 日期 | 事件 | 详情 |
|------|------|------|
| **2019-03-17** | 漏洞报告提交 | 郝经利通过官方渠道向 Comtech 报告 EDMAC/EDMAC2 远程控制缺失物理地址认证、时间认证，可导致重放攻击切断卫星链路 |
| **2019-03 中下旬** | BlockStream 漏洞验证 | 在北京 360 大厦成功接收并解码 **Telstar 18V** 下行比特币交易数据，**亚洲首个公开接收案例**；确认空口未加密、可伪造交易注入（后获 CVE-2019-9690） |
| **2019-11** | POC 2019 大会公开披露 | 在韩国首尔 POC 2019 安全大会演讲《来自星星的危险》中系统披露上述漏洞及卫星通信三大核心威胁面 |
| **2019-11-05** | 群晖 NAS 部分修复 | 同期披露的 Synology NAS 9 个漏洞，厂商官网公告已修复部分漏洞 |
| **至今** | 厂商响应 | Comtech **未就 EDMAC 漏洞作出任何回复或发布补丁**；BlockStream 漏洞已获 CVE 编号但修复进度不详 |

> **供应链风险判断（原话）**：  
> “我们认为，此漏洞不仅仅存在于 Comtech 调制解调器中，猜测更多品牌的调制解调器的远程控制功能都没有做物理地址认证等安全措施。”  
> —— **郝经利**，360 IoT 安全研究院研究员，POC 2019 / CIS2019 大会现场

**潜在受影响厂商（同类架构）**：Newtec、iDirect、Gilat、UHP、Advantech Wireless 等采用 “明文控制帧 + 透明转发器” 架构的主流卫星调制解调器厂商。

## 卫星通信网络基础

### 典型架构分类
- **点对点网络**：企业/军队远程组网
- **星状网**：中心站汇聚多个分站，广泛用于军队、互联网、电信业务
- **网状网**：节点间直接通信，抗毁性强

### 核心载荷：通信转发器
| 类型 | 原理 | 安全特性 |
|------|------|----------|
| **透明转发器（弯管/数字透明）** | 接收→LNA放大→混频变频→滤波→TWTA放大→发射，**不解调不处理基带数据** | 任何调制信号均可透传，攻击者只需匹配频率/参数即可注入/重放 |
| **再生转发器** | 接收→解调解码→基带处理/交换→重新调制→放大发射 | 星上处理可实施校验/加密，但受功耗/算力限制部署较少 |

> **关键洞察**：透明转发器因“不处理信号”成为主流（全球通信卫星主要载荷），但也导致**物理层无任何完整性/来源校验**，任何合法参数的信号均会被原样转发。

### 转发器频率转换特征（利用关键）
根据郝经利在 CIS2019 披露，**转发器转发差常为固定值**：
- **2225 MHz**（C 频段典型）
- **1748 MHz / 1750 MHz**（Ku/Ka 频段典型）

攻击者仅需获取**下行频率**，即可通过固定转发差反推**上行频率**，进而实施精准干扰或数据注入。

## 威胁面分析

### 三大核心威胁
1. **数据窃听（被动）**：利用未加密链路或弱加密，通过接收卡/调制解调器/SDR 解调获取 IP 流
2. **数据伪造（主动）**：计算上行频率，利用抛物面天线+BUC+LNB 向透明转发器注入伪造信号
3. **转发器资源窃取**：全球 **36% 转发器闲置**（2019 年卫星应用大会数据：出租率仅 64%），攻击者可私自组网（扩频技术隐蔽性强）

### 攻击实现路径
| 方案 | 设备 | 优势 | 局限 |
|------|------|------|------|
| 卫星数据接收卡 | PCI/PCIe DVB-S/S2 解调卡 + skynet/dvbsnoop | 低成本、易部署 | 仅被动接收 |
| 退役调制解调器 | Comtech 等二手设备 | 完整收发能力、参数配置灵活 | 设备昂贵、需精准参数 |
| SDR 软件无线电 | USRP/BladeRF + GNU Radio | 全频段可编程、协议栈可控 | 开发门槛高、实时性挑战 |

> **溯源难度**：窃听/短时攻击极难定位；持续干扰可通过无线电监测中心定向查找。

## Comtech EDMAC/EDMAC2 重放攻击深度剖析

### 漏洞成因
- **EDMAC/EDMAC2**：Comtech 专有远程控制协议，允许中心站远程配置分站调制解调器参数（频率、调制、编码等）
- **设计缺陷**：
  - **无物理地址认证**：控制帧不绑定发射端硬件标识（如 MAC、设备序列号）
  - **无时间认证/防重放**：控制帧无时间戳、序列号、Nonce，且不验证时效性
  - **透明转发器放大攻击面**：转发器对控制帧与业务帧一视同仁，原样转发

### 攻击链构造
```mermaid
sequenceDiagram
    participant Attacker
    participant Transparent_Transponder
    participant Target_Modem
    Attacker->>Transparent_Transponder: 录制合法中心站下发的 EDMAC 控制帧（如“关闭发射机”指令）
    Attacker->>Transparent_Transponder: 重放录制帧（同频率/调制/极化）
    Transparent_Transponder->>Target_Modem: 原样转发重放帧
    Target_Modem->>Target_Modem: 解析帧→执行指令→链路中断
```

### 利用条件
1. 获取目标链路通信参数（下行频率、符号率、调制方式、FEC、EDMAC 帧结构）
2. 具备上行发射能力（BUC+天线+功率计算，避免回退干扰）
3. 目标调制解调器开启 EDMAC/EDMAC2 远控功能（默认常开）

### 影响范围推测
> **“我们认为，此漏洞不仅仅存在于 Comtech 调制解调器中，猜测更多品牌的调制解调器的远程控制功能都没有做物理地址认证等安全措施。”** —— 360 安全研究院

同类厂商（Newtec、iDirect、Gilat、UHP、Advantech 等）若采用类似“明文控制帧+透明转发”架构，均面临同类重放风险。

## BlockStream 比特币卫星漏洞（CVE-2019-9690）

### 项目架构
- BlockStream 租用 **5 颗静止轨道卫星**（含 **Telstar 18V** 覆盖亚洲）
- 通过透明转发器广播比特币区块/交易数据，**空口未加密**
- 目标：为无互联网地区提供区块链同步通道

### 漏洞细节
| 要素 | 说明 |
|------|------|
| **CVE 编号** | CVE-2019-9690 |
| **根因** | 卫星链路层无加密、无完整性校验、无来源认证 |
| **攻击向量** | 计算 Telstar 18V 上行频率 → 构造伪造比特币交易/区块 → 高功率定向发射注入转发器 |
| **危害放大** | 接收节点多位于离线环境，**无法实时向主网验证交易有效性**，易导致双花、分叉、经济损失 |

### 实战验证
- **2019 年 3 月**，360 安全研究院在北京总部成功接收并解码 **Telstar 18V** 下行比特币交易数据，**亚洲首个公开接收案例**
- 验证了从参数获取、信号捕获、解调解码到数据还原的完整链路可行性

## 同期披露：群晖 Synology NAS 9 个漏洞

同场 POC 2019 大会上，360 **Nirvan Team** 研究员 **陈千** 首次公开 **Synology NAS 9 个漏洞**：
- 影响范围：广泛部署于中小企业与家庭（>80% 中小企业使用 NAS，市场年复合增长率 19.5%）
- 漏洞后果：DoS、文件删除、任意命令执行 → **勒索软件高危目标**
- 厂商响应：**2019-11-05 官网公告已修复部分漏洞**
- 研究员评价：“群晖 NAS 安全性还不错，但仍有改进空间”

## 交叉引用与关联研究

| 领域 | 关联页面 | 关联点 |
|------|----------|--------|
| 卫星通信安全体系 | [[satellite-communication-security-threats-analysis]] | 系统梳理转发器分类、威胁面、攻击路径，本页面为其具体漏洞实例深度剖析；同属 360 IoT 安全研究院输出（郝经利为共同作者） |
| 360 Netlab 研究成果 | [[360-netlab-fiber-router-zero-day-botnet-exploitation]] | 同属 360 安全研究院输出，展示其从 IoT 固件到空间资产的全谱系漏洞挖掘能力 |
| 射频/硬件安全工具链 | [[ft232h-spi-flash-firmware-extraction]]、[[nrf-sniffer-ble-setup-guide]] | 硬件级信号采集/注入工具（SDR、BUC/LNB、天线）是卫星攻击的物理前置 |
| 重放攻击通用模型 | [[wifi-security-bypass-techniques]]、[[0w1club-week2-wifi-hijacking-arp-spoofing]] | Wi-Fi ARP 欺骗/重放与卫星 EDMAC 重放同属“缺乏时序/身份认证的重放攻击”范式 |
| 供应链/固件通用缺陷 | [[firmware-component-reuse-risk-analysis]]、[[iot-firmware-backdoor-detection-analysis]] | 调制解调器固件中远控模块复用、缺乏安全开发生命周期（SDL）导致同类缺陷批量存在 |
| 同期会议其他漏洞 | — | Synology NAS 9 漏洞（陈千/360 Nirvan Team）形成 POC 2019 多维披露案例 |

## 防御与缓解建议

### 设备厂商层面
1. **强制认证**：EDMAC/EDMAC2 控制帧引入 **设备证书/预共享密钥 + 时间戳/序列号** 双因子认证
2. **加密控制通道**：采用 AES-GCM 或 ChaCha20-Poly1305 对控制帧加密认证（AEAD）
3. **默认关闭远控**：出厂默认禁用 EDMAC 远程配置，需物理按键/管理界面显式开启
4. **固件签名与安全启动**：防止固件被篡改植入后门控制指令

### 运营商/用户层面
1. **链路层加密**：业务流量采用 IPsec/IKEv2 或 MACsec，控制平面单独加密隧道
2. **频谱监测与指纹识别**：部署地面监测站，建立合法发射设备 RF 指纹库（相位噪声、调制误差向量 EVM 等），异常信号告警
3. **最小权限原则**：分站仅接受特定中心站 IP/MAC 的控制指令，配合防火墙策略下发

### 卫星平台层面（长期）
- **再生转发器普及**：星上解调处理可实施包级过滤、速率限制、异常流量丢弃
- **星载防火墙/IDS**：在数字透明/再生转发器中集成轻量级入侵检测模块

## 总结

Comtech EDMAC/EDMAC2 重放漏洞与 BlockStream 卫星空口明文漏洞，共同暴露了 **卫星通信“物理层开放、链路层无认证、应用层信任物理隔离”的根本性架构缺陷**。结合 **2019 年 3 月 17 日向 Comtech 报告至今无响应** 以及 **“更多品牌同存物理地址认证缺失”的供应链风险判断**，表明整个行业在远程管理接口安全上存在系统性欠账。随着低轨星座（Starlink、OneWeb、Kuiper）大规模部署，**射频侧安全将成为下一代空间网络的核心攻防高地**。建议：

- **纳入威胁建模**：将卫星链路视为“敌对网络”，而非“可信物理专线”
- **推动标准制定**：在 DVB-S2X、CCSDS 等标准中强制要求控制平面认证加密
- **建立空间资产测绘**：类似 [[iot-reconnaissance-information-gathering]]，构建全球卫星转发器参数、设备指纹、漏洞情报知识库

> **“卫星网络的威胁并非小事，卫星网络较多用于重要行业，带来的威胁更为严重。”** —— 360 IoT 安全研究院

## 来源

- [360-IoT安全-201908-202107_09](../sources/360-IoT安全-201908-202107_09.md)
- [360数字安全-201909-202001_105](../sources/360数字安全-201909-202001_105.md)
- [360数字安全-201909-202001_150](../sources/360数字安全-201909-202001_150.md)
