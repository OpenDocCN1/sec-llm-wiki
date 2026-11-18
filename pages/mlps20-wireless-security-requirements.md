---
title: 等保2.0（GB/T 22239-2019）无线安全合规条款梳理
description: 系统梳理等保2.0 标准中分散于通用要求与扩展要求（移动互联、物联网、工控）的无线安全合规条款，覆盖 WiFi、移动通信、ZigBee、NB-IoT/LoRa
  等典型场景，建立标准条款与技术实现的映射关系。
category: program-analysis
tags:
- 等保2.0
- GB/T 22239-2019
- 无线安全
- 合规
- WiFi
- 移动互联
- 物联网
- 工控安全
- ZigBee
- NB-IoT
- LoRa
date: 2024-01-15
updated: '2026-11-18'
---

## 概述

等级保护 2.0 标准（GB/T 22239-2019）自 2019 年 12 月 1 日正式实施，其条款结构采用 **分级（一至四级）+ 类别（通用要求 / 扩展要求）** 的二维矩阵。扩展要求包含 **云计算安全、移动互联安全、物联网安全、工业控制系统安全** 四大专项。

本页面旨在将标准中涉及 **无线通信安全** 的条款从上述矩阵中抽离、聚合，形成面向合规落地、技术选型、整改验收的结构化知识库。涵盖技术手段包括但不限于：

- **广域无线**：移动通信（2G/3G/4G/5G）、NB-IoT、LoRa、卫星通信
- **局域无线**：WiFi（802.11 系列）、蓝牙 / BLE、ZigBee（802.15.4）、自定义私有协议

> **来源归档**：微信公众号文章《精炼总结-等保2.0中无线安全有关的内容》（2019 年发布，作者整理自 GB/T 22239-2019 正式文本）。

---

## 一、通用要求层面的无线安全基线

### 条款定位
标准 **第 6 章「通用安全要求」→ 6.1 「安全物理环境」 / 6.2 「安全通信网络」 / 6.3 「安全区域边界」 / 6.4 「安全计算环境」 / 6.5 「安全管理制度」** 中，**「安全通信网络」** 以统一措辞覆盖有线与无线传输，未显性区分介质。需结合扩展要求与等保测评指南（如《网络安全等级保护测评要求》GB/T 25070-2019）细化无线专项判定点。

### 核心合规点映射表

| 标准条款 | 无线场景化解读 | 典型技术措施 | 交叉引用技术页 |
|----------|----------------|--------------|----------------|
| **网络架构划分** | 无线网络应划分为独立安全区域（如 DMZ、办公无线、生产无线、物联网无线），通过 VLAN/ACL/防火墙与有线核心网隔离 | 无线控制器（AC）下发 VLAN、基于角色的访问控制（RBAC）、AP 隔离模式 | [[0w1club-week2-wifi-hijacking-arp-spoofing]]（ARP 欺骗与隔离验证） |
| **通信传输保密性** | 无线链路必须启用强加密，禁止明文传输敏感数据 | WiFi：WPA3 / WPA2-Enterprise (AES-CCMP)；移动通信：IPsec / TLS 隧道；LoRa：AES-128 应用层加密 | [[wifi-security-bypass-techniques]]（WPA2 破解与加密降级风险） |
| **通信完整性** | 防止无线帧篡改、重放、注入 | 802.11w (PMF) 防止解关联攻击；DTLS / TLS 记录层完整性校验 | [[ble-packet-capture-comparison]]（BLE 抓包篡改验证） |
| **接入认证鉴权** | 所有无线终端接入前须强身份认证，支持账号唯一性、最小权限、动态凭证 | 802.1X (EAP-TLS/PEAP) + RADIUS；SIM/eSIM 认证（AKA/EAP-AKA'）；PSK 仅限非核心区并定期轮换 | [[0w1club-hardware-atlas]]（Proxmark3/Ubertooth One 射频侧认证分析） |
| **设备合规准入** | 接入终端需满足基线配置（补丁、杀毒、加密、禁用高危接口） | NAC/EDR 体检、移动设备管理（MDM/EMM）、IoT 设备指纹识别 | [[iot-reconnaissance-information-gathering]]（IoT 资产指纹识别） |
| **审计与监测** | 无线侧日志（认证、关联、漫游、异常帧）全量采集、集中存储、实时告警 | WIPS/WIDS、流量镜像至 SIEM、RF 频谱分析 | [[nrf-sniffer-ble-setup-guide]]（BLE 流量溯源取证） |
| **冗余与可用性** | 关键业务无线链路需双链路备份（如 WiFi+4G/5G、双频段、多 AP 重叠覆盖） | VRRP/HSRP、双 SIM 卡路由器、Mesh 组网 | — |

---

## 二、扩展要求：移动互联安全（侧重 WiFi/蜂窝办公场景）

### 条款来源
标准 **第 7 章「移动互联安全扩展要求」**，针对 **移动应用、移动终端、移动网络** 三要素，其中「移动网络」条款直接约束无线接入侧。

### 关键条款拆解

| 扩展条款编号 | 条款摘要 | 无线技术落地要点 | 典型场景 | 关联技术页 |
|--------------|----------|------------------|----------|------------|
| **移动网络-接入控制** | 移动办公网络接入应实施统一身份认证、终端安全状态检查、访问权限最小化 | • 802.1X + 证书/账号双因子<br>• 终端合规体检（越狱/Root 检测、加密存储、屏幕锁）<br>• 基于标签的微隔离（用户组、设备类型、地理位置） | 银行/政务内网 WiFi 办公、BYOD 场景 | [[0w1club-week2-wifi-hijacking-arp-spoofing]]（中间人攻击复现与防范） |
| **移动网络-传输加密** | 移动业务数据在无线链路及公网传输过程中应采用加密保护 | • WiFi：WPA3-Enterprise / WPA2-AES + 802.11w<br>• 蜂窝侧：APN 专网/VPN/IPsec/TLS 1.3<br>• 禁止 WEP、TKIP、WPA-PSK（弱口令） | 远程办公、现场作业人员 4G/5G 接入内网 | [[wifi-security-bypass-techniques]]（加密降级攻击案例） |
| **移动网络-边界防护** | 移动接入边界部署入侵防护、恶意代码检测、异常流量分析 | • 无线控制器/防火墙联动 WIPS 签名库（伪造 AP、解关联洪水、Krack、Dragonblood）<br>• DNS 隧道、ICMP 隧道、CoAP/HTTP 异常载荷检测 | 核心机房无线覆盖区、重要会议室 | [[iot-firmware-backdoor-detection-analysis]]（固件后门流量特征） |
| **移动终端-设备管理** | 纳管移动终端全生命周期：配置下发、应用分发、远程擦除、资产台账 | • MDM/UEM 统管 iOS/Android/鸿蒙<br>• 容器化隔离企业数据（Android Work Profile、iOS MDM Managed Apps）<br>• 定期合规扫描、自动隔离不合规设备 | 全员移动办公终端 | [[badusb-hid-attack-arduino-leonardo]]（物理接口风险延伸） |
| **移动应用-安全开发** | 移动 App 需通过安全测试（代码混淆、反调试、敏感信息不落地、证书绑定） | • 静态/动态/交互式测试（SAST/DAST/IAST）<br>• 网络层：Certificate Pinning、HSTS、CSP<br>• 存储层：Keystore/Keychain 加密、SQLCipher | 企业自研/外包移动应用 | [[android-shelling-unshelling-techniques]]（加固对抗视角） |

### 典型合规检查清单（三级及以上）

1. **无线网络架构图**含安全区域划分、AC/AP/防火墙/RADIUS/MDM 部署位置、VLAN 规划。
2. **认证策略文档**：EAP 类型、证书颁发吊销流程、账号密码复杂度、访客临时账号生命周期。
3. **加密套件清单**：WiFi（WPA3/AES）、VPN（IKEv2/AES-GCM）、TLS（1.3/1.2+前向保密）。
4. **WIPS 规则库版本**≤ 30 天、告警处置单据闭环率 100%。
5. **终端合规基线**覆盖率 100%、不合规自动隔离演练记录。
6. **应急预案**含伪造 AP、密钥泄露、大规模解关联攻击演练记录。

---

## 三、扩展要求：物联网安全（侧重 ZigBee/BLE/NB-IoT/LoRa/私有协议）

### 条款来源
标准 **第 8 章「物联网安全扩展要求」**，从 **感知层、网络层、平台层、应用层** 四层提出要求，**感知层与网络层**直指无线空口安全。

### 关键条款拆解

| 扩展条款编号 | 条款摘要 | 无线技术落地要点 | 典型场景 | 关联技术页 |
|--------------|----------|------------------|----------|------------|
| **感知层-设备身份认证** | 感知设备接入物联网平台前应进行双向身份认证，防止非法设备接入、设备克隆 | • X.509 证书/PSK/对称密钥烧录（安全元件 SE/TEE）<br>• ZigBee：Link Key/Install Code 入网、APS 级加密<br>• BLE：LE Secure Connections (ECDH P-256 + AES-CCM)<br>• NB-IoT/LoRa：设备唯一标识+密钥派生（如 LoRaWAN Join 过程） | 工厂 ZigBee 传感器网、智慧园区 BLE 资产标签、水表/燃气表 NB-IoT/LoRa 采集 | [[ble-smart-bracelet-protocol-analysis-attack]]（BLE 配对降级与重放）<br>[[cicv-2022-crypto-forensics-writeup]]（BLE SMP Legacy Pairing 破解） |
| **感知层-数据完整性与保密性** | 感知层无线传输的敏感数据应加密、完整性校验，防止窃听、篡改 | • ZigBee：NWK/APS 层 AES-128-CCM*<br>• BLE：LE 加密连接（AES-CCM）、应用层自加密<br>• LoRaWAN：AppSKey/NwkSKey 分层加密（AES-CTR/CMAC）<br>• 私有协议：强制应用层 AEAD（AES-GCM/ChaCha20-Poly1305） | 医疗可穿戴、智能门锁、工业遥测 | [[automotive-protocol-analysis-uart-ble]]（车载 BLE 协议逆向与加密验证） |
| **感知层-设备物理防篡改** | 关键感知设备应具备防物理拆解、防侧信道泄露、防固件提取能力 | • 安全启动、固件加密、调试口关闭/鉴权、JTAG/SWD 熔断<br>• 侧信道抗性（功耗/电磁/时序恒定化）<br>• 物理防拆触发密钥清零 | 智能电表、燃气表、门禁控制器 | [[ft232h-spi-flash-firmware-extraction]]（SPI 固件提取实战）<br>[[iot-firmware-backdoor-detection-analysis]]（固件后门检测） |
| **网络层-接入网络安全** | 物联网网关/边缘网关接入上行网络时应满足通用要求中的网络安全控制 | • 网关北向：IPsec/VPN/专线/TLS 互认<br>• 网关南向：协议转换时保持端到端安全语义（不解密转发）<br>• 网关自身：最小服务、定期补丁、安全日志上传 | 工业边缘网关、LoRaWAN Network Server、ZigBee Coordinator 网关 | [[frp内网渗透应用]]（内网穿透风险与管控） |
| **平台层-设备全生命周期管理** | 建立设备身份档案，支持注册、配置、固件升级（OTA）、注销、密钥轮换 | • OTA 签名验证（ECDSA/RSA）、增量加密、防回滚、灰度发布<br>• 证书/密钥生命周期自动化（过期预警、自动续期、吊销推送）<br>• 设备异常行为基线（心跳频率、流量基线、指令分布） | 百万级智能水表、分布式光伏监测终端 | [[usb-hid-traffic-forensics]]（OTA 固件包取证分析） |

### 典型技术栈合规对照表

| 无线技术 | 频段/速率 | 标准安全机制 | 等保 2.0 关注点 | 常见弱点与加固建议 |
|----------|-----------|--------------|------------------|---------------------|
| **ZigBee 3.0** | 2.4 GHz / 250 kbps | Install Code 派生 Link Key、APS AES-128-CCM*、Trust Center 链路密钥更新 | 入网过程防重放、密钥分发链路保护、Trust Center 单点故障 | 禁用默认全零 Install Code、强制唯一安装码、启用 APS 加密、TC 定期轮换链路密钥 |
| **BLE 5.x** | 2.4 GHz / 125 kbps~2 Mbps | LE Secure Connections (ECDH P-256)、AES-CCM、Privacy Feature (RPA) | 配对降级攻击、静态地址追踪、长期密钥 (LTK) 存储安全 | 强制 SC Only Mode、启用 RPA、LTK 写入 SE/TEE、应用层再加密 |
| **LoRaWAN 1.0.4/1.1** | Sub-GHz / 0.3~50 kbps | Join 过程 (AppKey 派生 NwkSKey/AppSKey)、AES-CTR 加密、AES-CMIC 完整性、Replay 计数器 | OTAA 重放、AppKey 泄露、计数器回绕、网关伪造 | 硬件安全模块 (HSM) 存 AppKey、严格单调计数器、网关 TLS 互认、ADR 策略审计 |
| **NB-IoT (Cat-NB1/NB2)** | Licensed Band / <250 kbps | NAS 完整性/加密 (128-EEA1/128-EIA1、可选 128-EEA2/128-EIA2)、SIM 认证 (AKA) | 信令平面 DoS、IMSI 捕获、NAS 降级、SIM 卡克隆 | 启用 5G AKA (EAP-AKA')、网络侧强制 128-EEA2/EIA2、eSIM/远程配置管理 |
| **私有 433/868/915 MHz** | Sub-GHz / 1~100 kbps | 无强制标准，全靠应用层设计 | **重点整改对象**：明文、定码、无重放保护、密钥硬编码 | 强制 AES-GCM/ChaCha20-Poly1305、设备唯一密钥派生、单调计数器/时间戳防重放、OTA 签名验证 |

---

## 四、扩展要求：工业控制系统安全（侧重 4G/5G/专网无线巡检、无线现场总线）

### 条款来源
标准 **第 9 章「工业控制系统安全扩展要求」**，聚焦 **生产控制网络、安全管理网络、无线通信网络** 三大网络域，**「无线通信网络」** 专节对无线接入提出专门约束。

### 关键条款拆解

| 扩展条款编号 | 条款摘要 | 无线技术落地要点 | 典型场景 | 关联技术页 |
|--------------|----------|------------------|----------|------------|
| **无线通信-网络隔离** | 工控无线网络应与办公网、互联网物理或逻辑隔离，禁止直连 | • 专用 APN/切片/VPN 专线接入调度中心<br>• 无线侧 VLAN 映射至工控安全区（DMZ/生产区）<br>• 禁止无线终端跨网段访问（ACL/防火墙微隔离） | 变电站 5G 巡检机器人、化工园区无线现场总线 (WirelessHART/ISA100.11a) | [[can-bus-reverse-engineering-icsim-tutorial]]（工控协议逆向视角） |
| **无线通信-接入认证** | 工控无线终端接入需双向强认证，支持证书/密钥硬件化存储 | • 设备侧：eSIM/SE/TPM 存证书/私钥、EAP-TLS/TTLS<br>• 网络侧：RADIUS 对接工控 PKI、设备指纹校验 (IMEI/IMSI/证书指纹) | 无线温压振动传感器、AGV/机器人、手持巡检终端 | [[automotive-security-fundamentals]]（车载网络认证机制参考） |
| **无线通信-传输加密** | 工控无线业务数据全程加密，密钥管理满足工控分级保护 | • 链路层：IPsec ESP (AES-GCM-256)、DTLS 1.3、WireGuard (ChaCha20-Poly1305)<br>• 应用层：Modbus/OPC UA over TLS、MQTT over TLS、CoAP over DTLS<br>• 密钥轮换：自动化、非中断、审计留痕 | 远程遥控、实时遥测、固件空中升级 (FOTA) | [[satellite-communication-security-threats-analysis]]（卫星链路加密参考） |
| **无线通信-可用性与实时性** | 关键控制回路无线化需满足确定性时延、抖动、丢包率指标，并具备双链路热备 | • 5G URLLC 切片 / TSN over WiFi 6 (802.11ax) / WirelessHART (TDMA)<br>• 双模组（5G+WiFi/4G+LoRa）无缝切换<br>• QoS 策略：控制流最高优先级、预留带宽 | 远程断路器合闸、闭环 PID 控制、安全联锁无线化 | — |
| **无线通信-监测审计** | 无线侧射频环境、连接状态、业务流量、异常事件全量审计，联动工控安全监测审计平台 | • 频谱监测：干扰源定位、非法发射源发现<br>• 协议解析：Modbus/OPC UA/Profinet 白名单、异常指令告警<br>• 终端纳管：资产台账、固件版本、证书状态、地理围栏 | 变电站无线巡检、轨旁无线监测、矿山人员定位 | [[iot-reconnaissance-information-gathering]]（工控无线资产测绘） |

### 工控无线典型架构合规参考模型

```
[工控生产区] ── 防火墙/安全隔离网闸 ── [工控无线接入区] ── 无线链路 ── [现场无线终端]
      │                                              │
      │                                              ├─ 5G 专网切片 (URLLC) ──> 巡检机器人/AGV
      │                                              ├─ WiFi 6 (802.11ax) + TSN ──> 无线 I/O、电机驱动
      │                                              ├─ WirelessHART/ISA100.11a ──> 现场仪表阀门
      │                                              └─ LoRaWAN (私有网关) ─────> 环境监测/资产定位
      │
      └─ [工控安全管理中心] ← 审计日志/告警/资产台账/密钥管理/固件分发平台
```

---

## 五、跨层级合规落地通用建议

### 密钥管理统一规范（贯穿通用/移动/物联/工控）
| 生命周期阶段 | 合规要求 | 技术实现参考 |
|--------------|----------|--------------|
| **生成** | 真随机源（硬件 TRNG）、算法强度 ≥ AES-128/ECDSA P-256/SM2/SM4 | HSM/SE/TEE/可信执行环境 |
| **分发** | 非对称加密传输或物理导入、防中间人、防侧信道 | 证书链验证、ECDH 密钥协商、物理接口鉴权 |
| **存储** | 明文不落盘、不进内存用户态、硬件隔离 | TPM 2.0 NV Index、Secure Enclave、StrongBox、SE050 |
| **使用** | 场景绑定（仅用于特定协议/方向/会话）、防重放、最小权限 | TLS 1.3 会话恢复票据、DTLS 记录层序列号、AEAD 关联数据绑定设备 ID |
| **轮换** | 周期 ≤ 90 天（敏感场景 ≤ 30 天）、非中断、旧密钥安全销毁 | 双密钥平滑切换、证书自动续期 (ACME/EST)、密钥派生函数 (HKDF) |
| **吊销/销毁** | 实时生效、证书吊销列表 (CRL/OCSP)、物理介质消磁/粉碎 | 自动化吊销推送、硬件安全模块零化指令 |

### 无线安全测评验收指引（映射 GB/T 25070-2019）
| 测评项目 | 覆盖条款 | 常用验证手段 | 通过判据 |
|----------|----------|--------------|----------|
| **无线网络架构核查** | 通用-网络架构、工控-隔离 | 现场拓扑走查、配置导出对比、VLAN/ACL 穿透测试 | 无线网络独立安全区、无违规直连互联网 |
| **认证鉴权实测** | 通用-接入控制、移动-接入、工控-认证 | 802.1X/EAP 流程抓包、证书链验证、凭证复用/暴力破解尝试 | 双向认证成功、弱凭证拒绝、证书吊销生效 |
| **加密套件扫描** | 通用-保密性、移动-加密、物联-完整性、工控-加密 | 无线抓包 (Wireshark/Aircrack-ng/Ubertooth)、TLS/SSL 扫描器 (testssl.sh) | 仅支持强套件、无降级、前向保密 |
| **WIPS/WIDS 告警验证** | 通用-监测、移动-边界、工控-监测 | 注入伪造 AP、Deauth 洪水、Krack/Dragonblood、恶意关联 | 告警触发 ≤ 1 分钟、自动阻断/定位、日志完整 |
| **终端合规体检** | 移动-设备管理、物联-生命周期 | MDM 推送合规策略、越狱/Root 检测、加密存储验证、OTA 签名校验 | 不合规终端自动隔离、OTA 篡改包拒绝安装 |
| **射频环境基线** | 物联-感知层、工控-监测 | 频谱仪/软件无线电 (HackRF/BladeRF) 全频段扫描、信号强度热力图 | 无未授权发射源、干扰源 ≤ 阈值、信道规划合规 |
| **固件/软件供应链** | 物联-防篡改、工控-可用性 | 固件提取 (SPI/JTAG/SWD)、签名验证、SBOM 生成、漏洞扫描 (CVE/CNVD) | 固件签名验证通过、无已知高危漏洞、版本可追溯 |

---

## 六、典型场景合规速查卡

| 场景 | 适用扩展要求 | 必选技术控制 | 关键测评证据 | 易漏项提示 |
|------|--------------|--------------|--------------|------------|
| **银行/政务 WiFi 办公** | 移动互联 | WPA3-Ent + 802.1X (EAP-TLS) + MDM + WIPS + 访客隔离 | RADIUS 日志、MDM 合规报表、WIPS 告警单 | 访客网未限速/隔离、证书吊销未联动 |
| **智慧工厂 ZigBee 传感网** | 物联网 | Install Code 唯一、APS 加密、TC 密钥轮换、网关北向 IPsec、OTA 签名 | 入网抓包、密钥台账、网关配置、OTA 升级记录 | 默认 Install Code、TC 单点、OTA 无签名 |
| **城市燃气 NB-IoT 智能表** | 物联网 | eSIM + 5G AKA、AppSKey/NwkSKey HSM 存储、应用层 AES-GCM、平台密钥轮换 | SIM 配置单、HSM 审计日志、平台密钥版本表 | 明文 AppKey 烧录、计数器回绕、无固件验签 |
| **变电站 5G 巡检机器人** | 工控 | 5G 专网切片 (URLLC) + 双模组热备 + 双向证书认证 + OPC UA over DTLS + 频谱监测 | 切片 SLA、切换测试报告、证书链、流量白名单、频谱基线 | 切片隔离未验证、证书过期未轮换、无射频干扰应急预案 |
| **医院 BLE 资产/人员定位** | 物联网/移动互联 | LE Secure Connections Only + RPA + 应用层加密 + 网关 TLS 互认 + 定位数据脱敏 | 配对抓包、RPA 切换验证、网关证书、脱敏规则 | Legacy Pairing 兼容、静态 MAC、定位数据明文上传 |

---

## 七、参考标准与配套资源

| 编号 | 文献 | 获取途径 |
|------|------|----------|
| **GB/T 22239-2019** | 网络安全等级保护基本要求 | [TC260 官网下载](https://www.tc260.org.cn/servlet/Download?path=GB&filename=2019-08-12/ab2fd140-0ea1-497c-a931-65034065cf48.doc) |
| **GB/T 25070-2019** | 网络安全等级保护测评要求 | TC260 / 全国信息安全标准化技术委员会 |
| **GB/T 28448-2019** | 网络安全等级保护定级指南 | 同上 |
| **GB/Z 38600-2020** | 工业控制系统安全分级保护实施指南 | 同上 |
| **GB/T 39786-2021** | 物联网安全分级保护基本要求 | 同上 |
| **YD/T 3707-2020** | 移动互联应用安全认证技术要求 | 通信工业标准 |
| **等保 2.0 标准解读** | 公安部三所权威解读 | [netinfo-security.org](http://netinfo-security.org/article/2019/1671-1122-19-2-77.html) |

---

## 八、关联知识库页面索引（按技术域聚类）

### 无线渗透与攻防验证
- [[0w1club-week2-wifi-hijacking-arp-spoofing]] — WiFi ARP 欺骗、中间人攻击实战与防范
- [[wifi-security-bypass-techniques]] — 隐藏 SSID、MAC 过滤、WPA2 破解、流量解密全链路
- [[ettercap-arp-mitm-practical-guide]] — Ettercap 图形化中间人攻击复现
- [[badusb-hid-attack-arduino-leonardo]] — BadUSB HID 攻击原理、平台对比、载荷投递
- [[raspberry-pi-zero-w-badusb]] — 树莓派 Zero W 双路线 BadUSB 部署 (P4wnP1 / USB Gadget)

### 射频与协议逆向分析
- [[0w1club-hardware-atlas]] — Proxmark3、Ubertooth One、CC2540 等射频硬件清单与租借
- [[ble-packet-capture-comparison]] — Ubertooth/CC2540/Hollong/nRF Sniffer 四大方案横评
- [[nrf-sniffer-ble-setup-guide]] — nRF52840/52832 + Wireshark Extcap 环境搭建
- [[ble-smart-bracelet-protocol-analysis-attack]] — BLE 手环抓包→逆向→任意消息推送全流程
- [[automotive-protocol-analysis-uart-ble]] — UART 波形反转、BLE SMP Legacy Pairing crackle 解密
- [[cicv-2022-crypto-forensics-writeup]] — 扩展维吉尼亚密码、66 层 ZIP、UART/USB HID/BLE SMP 综合实战
- [[usb-hid-traffic-forensics]] — USB HID 键盘/鼠标报告描述符取证、摩斯码解密、RLE 编码还原

### 物联网/工控固件与供应链安全
- [[iot-firmware-backdoor-detection-analysis]] — FirmwareTotal 大规模固件后门模式、BusyBox/OpenSSL 组件复用风险
- [[ft232h-spi-flash-firmware-extraction]] — FT232H + flashrom SPI 固件提取实战
- [[iot-reconnaissance-information-gathering]] — ZoomEye/Quake/Nmap/SNMP/rDNS 全流程资产测绘
- [[firmware-component-reuse-risk-analysis]] — 心脏滴血、BusyBox CVE 连锁影响量化
- [[can-bus-reverse-engineering-icsim-tutorial]] — ICSim + can-utils CAN 总线逆向实战 (二分法定位 ID)

### 移动端安全与加固对抗
- [[android-shelling-unshelling-techniques]] — Android 加固四代演进 (动态加载→不落地→指令抽离→虚机保护) 与脱壳工具链
- [[android-sms-trojan-analysis-case-study]] — 短信木马 Manifest 加固、持久化、SMTP 窃密、C2 溯源
- [[qq-sso-local-endpoint-credential-theft]] — QQ SSO 本地端口 4301 凭证窃取、Python EXE 免杀

### 红队基础设施与隐蔽通道 (无线延伸)
- [[cobalt-strike-external-c2-smb-beacon]] — External C2、SMB Beacon、命名管道横向、流量融合
- [[frp内网渗透应用]] — frp Socks5/多级隧道/Metasploit 代理/CTFd-Whale 集成
- [[pystinger-socks4-proxy-webshell-pivoting]] — pystinger Webshell→SOCKS4→Cobalt Strike 上线
- [[http-proxy-tunneling-goproxy-netsh]] — goproxy + netsh 端口转发打通 DMZ→内网

### 应急响应与溯源取证 (含无线侧)
- [[xd-security-incident-response-notes]] — ICMP/DNS/Netcat 隧道、CS/MSF 会话移交、Webshell 溯源、日志分析、自动化工具箱
- [[threat-attribution-tracing-techniques]] — IP 定位、钓鱼邮件反查、VPS 渗透溯源、样本沙箱、伪旗行动 (Vault 7)、伪基站+APK 逆向溯源
- [[security-incident-response-webshell-case-study]] — Webshell 应急六阶段标准化流程、多视角实战讨论

---

## 九、变更记录

| 版本 | 日期 | 变更摘要 | 编辑人 |
|------|------|----------|--------|
| 1.0 | 2024-01-15 | 初版：聚合等保 2.0 无线条款、四大场景合规映射、测评验收指引、关联页面索引 | 知识库策展人 |

---

> **维护提示**：等保标准体系持续演进（如 GB/T 22239-2024 征求意见稿、工信部《工业互联网安全分级保护基本要求》等），请定期跟踪 TC260 与行业主管部门发布的新版标准、测评指南及典型案例，同步更新本页面条款映射表与技术控制建议。

## 来源

- [360-IoT安全-201908-202107_11](../sources/360-IoT安全-201908-202107_11.md)
