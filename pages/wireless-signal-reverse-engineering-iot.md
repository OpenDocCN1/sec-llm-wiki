---
title: IoT 无线电信号逆向工程全流程解析
description: 系统梳理 IoT 无线电信号逆向工程全流程：频段确认与信号采集、调制方式识别、芯片协议指纹匹配（PT2262 等）、便携式 SDR 审计平台架构、低成本
  CC1101 研发板搭建与解码实现、典型攻击面（嗅探、重放、干扰、爆破）及防御对策。基于 360 IoT 安全人才培养计划第四课归档文章整理，融入讲师曾颖涛实战经验、特斯拉/沃尔沃/别克/雪佛兰车锁漏洞案例、黑客马拉松
  IoT 漏洞挖掘赛黑客屋附加题实战场景。
category: program-analysis
tags:
- IoT安全
- 无线电安全
- SDR
- 信号逆向
- CC1101
- PT2262
- 便携式审计平台
- 360 IoT人才培养
- 硬件安全
- 射频分析
- 黑客马拉松
- 车锁安全
date: 2018-12-20
updated: '2026-11-19'
---

## 概述

本页面系统沉淀 **360 IoT 安全人才培养计划第四课「无线电信号逆向与伪造」**（讲师：曾颖涛，授课时间：2018年12月20日 20:00）的核心知识体系。课程从 SDR 硬件选型、信号采集分析流程、芯片协议指纹识别、便携式审计平台架构设计、低成本 CC1101 研发板搭建，到典型攻击面与防御对策，构建了 IoT 无线电信号逆向工程的完整实战知识链路。

> **归档来源**：360 IoT 安全生态守护计划 · IoT 安全人才培养第四课课程回顾  
> **讲师简介**：曾颖涛——UnicornTeam 无线安全研究员；神话行动1期学员；HITB、BlackHat、DEFCON、Xkungfoo 安全会议演讲者。HackKEY、HackCube、Chimera 等攻防安全演示产品研发者。曾发现特斯拉、沃尔沃、别克、雪佛兰等多款汽车无线车锁程序的多个安全漏洞并被美国 Jalopnik 汽车评测博客、WIRED、央视等知名媒体报道。  
> **关联培训体系**：[[360-iot-security-talent-training-program]]、[[0w1club-iot-security-talent-training-program]]、[[iot-security-talent-training-program]]

---

## 课程核心议程

1. **无线电相关硬件介绍** —— SDR 硬件选型对比（HackRF One / CC1101 / BladeRF / LimeSDR / USRP 等）
2. **如何逆向无线电射频信号** —— 信号分析完整流程：频段确认 → 调制识别 → 协议指纹匹配 → 便携平台搭建 → 重放/干扰/爆破攻击面
3. **无线电安全中的防御攻击手段** —— 攻防对抗全景
4. **如何打造一款属于自己的攻击设备** —— CC1101 低成本研发板解码实现要点

---

## SDR 硬件选型与对比

课程首要环节是熟悉主流 SDR 硬件设备的性能边界与适用场景，为后续信号采集奠定硬件基础。

| 设备 | 核心芯片/架构 | 频段范围 | 带宽 | 收发能力 | 价格区间 | 典型适用场景 |
|------|--------------|----------|------|----------|----------|--------------|
| **电视棒 (RTL-SDR)** | RTL2832U | ~24–1766 MHz | ~2.4 MHz | 仅接收 | 几十元 | 入门学习、低频/亚 GHz 信号嗅探、ADS-B、气象卫星 |
| **HackRF One** | MAX2837 + LMS6002D | 1 MHz – 6 GHz | 20 MHz | 半双工收发 | ~1000–1500 元 | 宽频段覆盖、发射测试、逆向工程、RFID/WiFi/蓝牙/LoRa 分析 |
| **LimeSDR** | LMS7002M | 100 kHz – 3.8 GHz | 61.44 MHz | 全双工收发 | ~2000+ 元 | 高带宽场景、LTE/5G 研究、MIMO 实验 |
| **BladeRF** | LMS6002D | 300 MHz – 3.8 GHz | 56 MHz | 全双工收发 | ~3000+ 元 | 高性能收发、蜂窝网络仿真 |
| **OpenBT** | CC2564B | 2.4 GHz | - | 蓝牙专用 | 低 | 蓝牙协议分析、BLE 抓包 |
| **USRP 系列** | 多款子板可选 | DC – 6 GHz+ | 高达 200 MHz+ | 全双工收发 | 万元级 | 科研级、协议栈开发、物理层算法验证 |
| **CC1101 模块** | CC1101 | 315/433/868/915 MHz | ~200 kHz | 半双工收发 | ~¥15–25 | 低成本亚 GHz 协议解码、固定码/滚动码攻击、便携平台集成 |

**关键选型指引**：
- **零成本入门** → 电视棒（仅接收，无法发射，频段不覆盖 2.4/5 GHz WiFi）
- **性价比首选** → HackRF One（覆盖主流 IoT 频段、支持发射、社区生态成熟）
- **高带宽/全双工需求** → LimeSDR / BladeRF / USRP
- **极低成本研发/量产原型** → CC1101 模块 + MCU（本课重点实战方向）

> **交叉引用**：[[0w1club-hardware-atlas]] 记录了 Proxymark3、Ubertooth One 等硬件设备的租借与实战部署细节；[[ble-packet-capture-comparison]]、[[nrf-sniffer-ble-setup-guide]] 专门对比 BLE 抓包硬件方案。

---

## 信号逆向分析标准流程

### 频段确认与信号采集

**核心步骤**：
1. **频段搜索**：使用 HDSDR / GQRX / SDR# 等频谱分析软件，在疑似频段（常见：315 MHz、433 MHz、868 MHz、915 MHz、2.4 GHz）扫描
2. **触发捕获**：按下遥控器/发射端，观察频谱瀑布图中出现的**明显波动/脉冲特征**，锁定中心频点
3. **采样记录**：以合适采样率（≥ 2× 信号带宽，典型 2–8 MS/s）录制 IQ 基带数据（.wav / .cfile / .iq 格式）

> **工具链**：HDSDR (Windows)、GQRX (Linux/macOS)、SDR# (Windows)、Universal Radio Hacker (跨平台分析)、inspectrum (波形可视化)

### 调制方式识别

通过时域波形、频谱特征、星座图判断调制类型：

| 调制类型 | 时域特征 | 频谱特征 | 常见 IoT 场景 |
|----------|----------|----------|---------------|
| **ASK/OOK** | 包络幅度跳变（开/关） | 载波两侧对称边带 | 简单遥控、RFID、车库门、PT2262/2272 编码芯片 |
| **FSK/GFSK** | 频率在两/多个离散值间跳变 | 多个离散频谱线 | 智能家居、蓝牙 LE、ZigBee、LoRa (CSS) |
| **PSK/QPSK** | 相位突变 | 相对宽带、恒定包络 | WiFi、高速率数传 |
| **LoRa (CSS)** | 线性调频扫频 | 特征性“锯齿”频谱 | 远距离低功耗广域网 (LPWAN) |

**实战技巧**：
- 使用 **inspectrum** 导入 IQ 数据，调整符号率滑块，观察眼图/星座图是否“睁开”
- 利用 **Universal Radio Hacker** 的自动调制识别与解码插件
- 对比已知协议特征库（如 RFC 4868、IEEE 802.15.4、LoRa PHY 规范）

### 芯片协议指纹匹配（以 PT2262 为例）

**PT2262/PT2272/SC2262/HS2260/EV1527/HT6P20B 等编码芯片特征**：
- **编码方式**：三态编码（0、1、浮空/同步），每位由**两个脉冲**组成
- **波形模板**：
  - `0` → `短高 + 长低` (01)
  - `1` → `长高 + 短低` (10)
  - `浮空/同步` → `短高 + 短低` (00) 或同步头（长低电平）
- **帧结构**：前导码/同步头 + 地址码 (通常 20–24 位) + 数据码 (4–8 位) + 结束位

**指纹匹配实战步骤**：
1. 在 URH / inspectrum 中以**高时间分辨率**查看单个脉冲宽度
2. 测量**短脉冲宽度 (T)** 与**长脉冲宽度 (3T~4T)**，计算波特率 ≈ 1/(4T)
3. 按 PT2262 “两脉冲一比特”规则人工/脚本解码，验证地址码固定性（同一遥控器地址码不变）
4. 构建**特征指纹库**：{芯片型号, 波特率, 脉冲宽度比, 帧长, 同步头模式, 编码映射表}

> **关联页面**：[[automotive-protocol-analysis-uart-ble]] 涉及 PulseView 波形分析与协议逆向；[[usb-hid-traffic-forensics]] 记录 UART/USB HID 流量取证中的波形识别技巧；[[cicv-2022-crypto-forensics-writeup]] 包含 UART 协议波形反转识别实战。

---

## 便携式 SDR 审计平台架构

课程展示了一款 **3 cm × 3 cm 正方形** 的便携式无线电安全审计平台原型（HackCube 系列），核心架构如下：

```
┌─────────────────────────────────────┐
│         便携式审计平台 (Cube)        │
├─────────────────────────────────────┤
│  RF 前端: CC1101 / CC1120 / SX127x  │  ← 多频段射频收发模块 (Sub-GHz / 2.4 GHz)
│  MCU:   ESP32 / STM32F4 / RP2040    │  ← WiFi/BLE + 实时信号处理
│  电源:  LiPo + 充电管理 IC           │  ← 电池供电，支持便携作业
│  存储:  MicroSD / SPI Flash          │  ← 采样数据本地存储
└─────────────────────────────────────┘
                │
                ▼ WiFi AP 模式 (热点)
┌─────────────────────────────────────┐
│         Web 审计界面 (手机/PC)       │
├─────────────────────────────────────┤
│  • 频谱实时瀑布图 (WebSocket + Canvas)│
│  • 信号录制/回放/解码可视化          │
│  • 固定码/滚动码攻击模块             │
│  • RFID/WiFi/蓝牙 协议模糊测试       │
│  • HID 模拟 (BadUSB) 物理渗透载荷    │
└─────────────────────────────────────┘
```

**核心能力矩阵**：

| 能力域 | 支持协议/目标 | 实现方式 |
|--------|--------------|----------|
| **亚 GHz 信号审计** | PT2262/2272、EV1527、HT6P20B、滚动码 (KeeLoq/HCS) | CC1101 寄存器配置 + MCU 实时解调/解码 |
| **RFID/NFC** | 125 kHz (EM4100)、13.56 MHz (ISO 14443/15693) | PN532 / RC522 模块扩展 |
| **WiFi/蓝牙** | 802.11 b/g/n、BLE 4.x/5.x | ESP32 原生 MAC/PHY 或外挂 CYW43439 |
| **HID 物理渗透** | 键盘/鼠标/大容量存储模拟 | USB Device Gadget (Linux) / TinyUSB (裸机) |
| **自动化攻击** | 重放、爆破、干扰、滚动码预测 | 内置攻击脚本库 + 定时任务调度 |

> **同类实践**：[[raspberry-pi-zero-w-badusb]] 记录树莓派 Zero W 基于 P4wnP1 / USB Gadget 实现 BadUSB 的两条技术路线；[[0w1club-hardware-atlas]] 收录树莓派 3、Bad USB、Proxymark3 等设备租借与实战部署；[[badusb-hid-attack-arduino-leonardo]] 对比 Arduino Leonardo 与树莓派 Zero W 两大主流 BadUSB 平台。

---

## 低成本 CC1101 研发板搭建与解码实现

### 硬件 BOM (约 ¥30–50)

| 组件 | 型号/规格 | 单价(约) | 说明 |
|------|-----------|----------|------|
| MCU 开发板 | Arduino Nano / Pro Mini / STM32F103C8T6 (Blue Pill) | ¥10–20 | SPI 主控，GPIO 中断 |
| 射频模块 | CC1101 模块 (含天线、匹配网络) | ¥15–25 | 315/433/868/915 MHz 可选 |
| 连接线 | 杜邦线 (母对母/公对公) | ¥2 | SPI + GDO0/GDO2 引脚 |
| 可选 | 0.96" OLED (SSD1306) | ¥8 | 现场显示频点/解码结果 |

**接线参考 (Arduino + CC1101)**：

| CC1101 引脚 | Arduino 引脚 | 功能 |
|-------------|--------------|------|
| VCC | 3.3V | 供电 (严禁 5V) |
| GND | GND | 地 |
| SCK | D13 | SPI 时钟 |
| MISO | D12 | SPI 主入从出 |
| MOSI | D11 | SPI 主出从入 |
| CSN | D10 | SPI 片选 |
| GDO0 | D2 (INT0) | 发射/接收同步中断 |
| GDO2 | D3 (INT1) | 接收数据/载波检测中断 |

### CC1101 关键寄存器配置流程

通过 SPI 依次写入以下核心寄存器 (参考《CC1101 Data Sheet》)：

```c
// 典型 433 MHz ASK/OOK 配置示例 (波特率 ~4.8 kbps)
writeReg(IOCFG2,   0x0D);  // GDO2: 串行数据输出
writeReg(IOCFG0,   0x06);  // GDO0: 发射/接收临界点
writeReg(FIFOTHR,  0x07);  // FIFO 阈值
writeReg(PKTLEN,   0xFF);  // 无限长包 (由 MCU 分帧)
writeReg(PKTCTRL1, 0x04);  // 无地址检查、CRC 自动校验
writeReg(PKTCTRL0, 0x05);  // 变长包、白噪声抑制
writeReg(FSCTRL1,  0x0C);  // 频率合成器校准
writeReg(FREQ2,    0x10);  // 433.92 MHz 基频 (高字节)
writeReg(FREQ1,    0xB0);  // 中字节
writeReg(FREQ0,    0x71);  // 低字节
writeReg(MDMCFG4,  0xCA);  // 带宽 58 kHz, DR 高位
writeReg(MDMCFG3,  0x83);  // 波特率低位
writeReg(MDMCFG2,  0x13);  // ASK/OOK, 曼彻斯特关闭, 同步字模式
writeReg(MDMCFG1,  0x22);  // FEC 关闭, 预同步字数
writeReg(MDMCFG0,  0xF8);  // 信道间距
writeReg(DEVIATN,  0x00);  // ASK 无频偏
writeReg(MCSM1,    0x30);  // CCA 模式, RX 后回 IDLE
writeReg(MCSM0,    0x18);  // 自动校准, RX/TX 超时
writeReg(FOCCFG,   0x1D);  // 频偏补偿
writeReg(BSCFG,    0x1C);  // 位同步配置
writeReg(AGCCTRL2, 0xC7);  // AGC 增益控制
writeReg(AGCCTRL1, 0x00);
writeReg(AGCCTRL0, 0xB2);
writeReg(WOREVT1,  0x87);  // 低功耗唤醒事件
writeReg(WOREVT0,  0x6B);
writeReg(WORCTRL,  0xFB);
writeReg(FREND1,   0xB6);  // 前端配置
writeReg(FREND0,   0x10);
writeReg(FSCAL3,   0xEA);  // 频率合成器校准
writeReg(FSCAL2,   0x2A);
writeReg(FSCAL1,   0x00);
writeReg(FSCAL0,   0x1F);
writeReg(TEST2,    0x88);  // 测试寄存器 (厂商建议值)
writeReg(TEST1,    0x31);
writeReg(TEST0,    0x09);
strobe(SRX);  // 进入接收模式
```

> **调试提示**：使用 SmartRF Studio (TI 官方) 可视化生成寄存器表，按频段/调制/波特率导出 C 数组。

### 解码实现：轮询 vs 中断

#### 方案 A：轮询解码 (适合简单帧、低占空比)
```c
void loop() {
  if (digitalRead(GDO2_PIN) == HIGH) {  // 检测到载波/数据
    uint32_t start = micros();
    while (digitalRead(GDO2_PIN) == HIGH) {
      // 记录高电平持续时间
    }
    uint32_t high_us = micros() - start;
    // 同样测量低电平
    // 根据 脉宽比 判断 0/1/同步
    // 移位累积至 frame_buffer
    // 帧长满足 -> 校验地址码 -> 触发回调
  }
}
```

#### 方案 B：中断解码 (推荐，实时性强、CPU 占用低)
```c
volatile uint32_t last_edge_us = 0;
volatile uint8_t  edge_state = 0;  // 0=等待上升沿, 1=测量高电平, 2=测量低电平
volatile uint32_t pulse_widths[MAX_PULSES];
volatile uint8_t  pulse_idx = 0;

void IRAM_ATTR gdo2_isr() {
  uint32_t now = micros();
  uint32_t width = now - last_edge_us;
  last_edge_us = now;
  
  if (edge_state == 0) {  // 上升沿
    if (digitalRead(GDO2_PIN)) { edge_state = 1; }
  } else if (edge_state == 1) {  // 下降沿，高电平结束
    pulse_widths[pulse_idx++] = width;
    edge_state = 2;
  } else {  // 上升沿，低电平结束
    pulse_widths[pulse_idx++] = width;
    edge_state = 1;
  }
  
  if (pulse_idx >= MAX_PULSES) {
    // 触发帧处理任务 (设标志位，主循环处理)
    frame_ready = true;
  }
}

void setup() {
  attachInterrupt(digitalPinToInterrupt(GDO2_PIN), gdo2_isr, CHANGE);
}

void loop() {
  if (frame_ready) {
    decode_pt2262(pulse_widths, pulse_idx);
    pulse_idx = 0;
    frame_ready = false;
  }
}
```

**PT2262 解码核心逻辑**：
```c
bool decode_pt2262(uint32_t *widths, uint8_t count) {
  const uint16_t T_short = 350;   // 经测量得出的短脉冲基准 (us)
  const uint16_t T_long  = 1100;  // 长脉冲基准
  const uint16_t THRESH  = (T_short + T_long) / 2;
  
  uint32_t addr = 0, data = 0;
  uint8_t bit_pos = 0;
  
  for (uint8_t i = 0; i + 1 < count; i += 2) {
    uint16_t high = widths[i];
    uint16_t low  = widths[i+1];
    
    uint8_t bit_val;
    if (high < THRESH && low > THRESH)       bit_val = 0;  // 01
    else if (high > THRESH && low < THRESH)  bit_val = 1;  // 10
    else if (high < THRESH && low < THRESH)  bit_val = 2;  // 00 (同步/浮空)
    else continue;  // 噪声
    
    if (bit_val == 2) {  // 同步头检测
      bit_pos = 0;
      addr = data = 0;
      continue;
    }
    
    if (bit_pos < 20) {  // 假设 20 位地址码
      addr = (addr << 1) | bit_val;
    } else if (bit_pos < 24) {  // 4 位数据码
      data = (data << 1) | bit_val;
    }
    bit_pos++;
    
    if (bit_pos == 24) {
      // 完整帧接收完成
      if (addr == TARGET_ADDR) {
        on_button_pressed(data);
      }
      return true;
    }
  }
  return false;
}
```

---

## 典型攻击面与实战利用链

### 信号嗅探 — 被动监听
- **原理**：射频信号广播特性，覆盖半径内任意接收机均可捕获
- **风险**：固定码遥控器每次发射**相同波形**，单次嗅探即可复制完整控制权
- **实施**：CC1101/HackRF 持续监听目标频点 → 自动触发录制 → 解码提取地址+数据码
- **检测对抗**：无法从物理层防范，仅可通过**加密/滚动码**提升破解成本

### 信号重放 — 主动复现
- **原理**：将采集到的 IQ 基带数据/解码后的比特流，重新调制发射
- **两种实现路径**：
  - **波形级重放**：HackRF/BladeRF `hackrf_transfer -t replay.iq -f 433920000 -s 8000000` — 保真度最高，含调制细节
  - **符号级重放**：MCU + CC1101 按协议时序重新编码发射 — 灵活性高，可篡改数据位
- **典型目标**：车库门、电动卷帘门、无线插座、简易安防报警器、**汽车无线车锁（特斯拉/沃尔沃/别克/雪佛兰等）**

### 干扰攻击 — 拒绝服务
- **连续波 (CW) 干扰**：发射单一载波频率，提高噪声本底，阻塞接收机 AGC/解调
- **噪声干扰**：发射宽带白噪声或伪随机序列，覆盖目标带宽
- **协议感知干扰**：仅在目标设备同步头/前导码时窗发射干扰，功耗低、隐蔽性强
- **防御**：频跳 (FHSS)、扩频 (DSSS/LoRa CSS)、前向纠错 (FEC)、RSSI 异常告警

### 爆破攻击 — 遍历地址/密钥空间
- **固定码地址爆破**：PT2262 典型 20 位地址空间 = 2^20 ≈ 100 万组，按 10 ms/帧 → ~3 小时全遍历
- **滚动码预测/同步窗口利用**：KeeLoq/HCS 算法逆向、侧信道攻击、重放窗口滑动攻击
- **加速手段**：多 CC1101 并行、FPGA 并行编码/发射、GPU 侧信道分析

---

## 防御对策体系

| 防御层面 | 措施 | 适用场景 | 实现成本 |
|----------|------|----------|----------|
| **物理层** | 频跳扩频 (FHSS) / 直接序列扩频 (DSSS) / LoRa CSS | 工业远程控制、智能电表、车钥匙 | 高 (需专用芯片/协议栈) |
| **链路层** | 滚动码 (KeeLoq, HCS, AES-CTR) + 同步窗口 + 重放计数器 | 车钥匙、车库门、高端安防 | 中 (成熟方案库可移植) |
| **链路层** | 轻量级认证加密 (AES-CCM, ChaCha20-Poly1305) | BLE 安全连接、ZigBee 3.0、Thread | 中 (MCU 需硬件加速) |
| **应用层** | 指令完整性校验 (序列号 + MAC) + 幂等性设计 | 智能家居指令下发、OTA 升级 | 低 (软件实现) |
| **系统层** | 射频环境监测 (RSSI/CRC 错误率统计) + 异常告警 | 基站/网关侧集中防御 | 低 (固件升级即可) |
| **供应链** | 安全启动 + 固件签名 + 防回滚 + 调试口永久关闭 | 防止固件提取/逆向/植入后门 | 中 (需芯片级支持) |

**最小可行性防御清单 (针对存量设备)**：
1. **固件升级引入滚动码**：将固定码升级为基于 AES-CTR 的 32 位滚动计数器
2. **接收端去重窗口**：维护最近 N 个计数器值，拒绝重放
3. **RSSI 阈值告警**：连续检测到异常强干扰信号 → 上报云端/本地蜂鸣
4. **物理防拆**：外壳开盖触发擦除密钥/锁定设备

---

## 第3讲优秀作业展示：固件漏洞复现实战

课程回顾了第3讲「固件二进制漏洞挖掘」（讲师：陈千）的优秀作业——**厦门理工学院 南溟同学** 的完整复现流程，涵盖三个 CVE：

| CVE 编号 | 影响组件 | 漏洞类型 | 复现关键点 |
|----------|----------|----------|------------|
| **CVE-2018-17068** | 特定路由器固件 | 栈溢出 / 命令注入 | 环境搭建、固件解包、IDA Pro 静态分析、QEMU 模拟动态调试、ROP 链构造 |
| **CVE-2018-5767** | 特定摄像头固件 | 认证绕过 / RCE | 固件提取、Web 界面逆向、认证逻辑缺陷分析、Payload 构造 |
| **CVE-2016-5367** | 特定 IoT 设备固件 | 缓冲区溢出 | MIPS 架构下的漏洞定位、Shellcode 编写、利用链稳定性优化 |

**导师点评**：独立完成环境搭建、认真完成漏洞复现、分析与利用，并尝试对公网受影响主机进行测试。  
**导师建议**：MIPS 反编译目前尚无相对完美的解决方案，建议还是多学习汇编知识，对以后的成长很有帮助。

> **关联页面**：[[iot-security-talent-training-program]] 记录 0w1Club IoT 人才培养计划第 1-9 课课程体系；[[chimay-red-vulnerability-analysis]] 基于第九课 Chimay-Red 漏洞分析实验环境搭建；[[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] 西湖论剑 2020 IoT 闯关赛 pwn3 实战。

---

## 黑客马拉松 IoT 漏洞挖掘赛：黑客屋附加题实战场景

### 活动背景
2018年12月初，从参与 IoT 安全人才培养计划的高校中选拔出 10 支战队，进行了**黑客马拉松线下 IoT 漏洞挖决赛**。比赛特设 **黑客屋** 附加题环节，因题目难度较高，并无战队夺取这 20 分附加分。

### 题目公开与资源下载
- **下载地址**：https://yunpan.360.cn/surl_yHcrf4DyU58 （提取码：7171）
- **题目数量**：2 道
- **活动时间**：2018年12月18日 — 2018年12月30日

### 奖励机制
| 奖励类型 | 奖品 | 获取条件 |
|----------|------|----------|
| **首位正确完成 2 道题** | **360 安全路由** | 提交题号+思路+答案，经验证首位正确者 |
| **评论区点赞最多** | **黑客马拉松同款纪念卫衣** | 在文章下评论互动，点赞数最高者 |

### 提交方式（三选一均有效）
1. 微信公众号后台发消息
2. 邮箱：security@360.cn
3. 文章下留言

> **实战意义**：黑客屋附加题模拟真实 IoT 设备固件/射频环境，要求参赛者在受限时间内完成固件逆向、协议分析、漏洞利用全链路，是检验「无线电信号逆向 + 固件漏洞挖掘」综合实战能力的高阶场景。

---

## 知识图谱交叉引用索引

### 同源培训体系
- [[360-iot-security-talent-training-program]] — 360 IoT 安全人才培养计划全课程体系沉淀 (含第 3 课固件漏洞挖掘、第 4 课无线电逆向)
- [[0w1club-iot-security-talent-training-program]] — 0w1Club IoT 安全人才培养计划 (滚动码逆向、无线信号解码发射实验)
- [[iot-security-talent-training-program]] — 0w1Club 第 1–9 课课程体系与 Chimay-Red 实验环境

### 硬件与射频分析工具链
- [[0w1club-hardware-atlas]] — 社团硬件设备清单 (Proxymark3、Ubertooth One、HackRF、树莓派等)
- [[ble-packet-capture-comparison]] — 四大 BLE 抓包方案对比 (Ubertooth One、CC2540、Hollong、nRF Sniffer)
- [[nrf-sniffer-ble-setup-guide]] — nRF Sniffer + Wireshark 环境部署与解密实战
- [[raspberry-pi-zero-w-badusb]] — 树莓派 Zero W BadUSB 双路线部署 (P4wnP1 / USB Gadget)
- [[badusb-hid-attack-arduino-leonardo]] — Arduino Leonardo vs 树莓派 Zero W BadUSB 实战对比

### 协议逆向与波形取证实战
- [[automotive-protocol-analysis-uart-ble]] — UART 波形反转识别、Bluetooth LE SMP Legacy Pairing 解密
- [[usb-hid-traffic-forensics]] — USB HID 键盘/鼠标报告描述符解析、摩斯码/维吉尼亚密码破解
- [[cicv-2022-crypto-forensics-writeup]] — 扩展维吉尼亚密码破解、66 层嵌套 ZIP 取证、UART/蓝牙协议分析
- [[can-bus-reverse-engineering-icsim-tutorial]] — ICSim + can-utils CAN 总线逆向实战 (二分法定位帧 ID)

### IoT 固件与供应链安全
- [[iot-firmware-security-issue-taxonomy]] — IoT 固件六大通用安全问题分类学 (Web 漏洞、供应链漏洞、证书泄露等)
- [[iot-firmware-backdoor-detection-analysis]] — 摄像头/路由器固件后门模式 (Telnet 隐匿、隐藏 Web 界面、魔法包激活)
- [[firmware-component-reuse-risk-analysis]] — BusyBox/OpenSSL 组件复用导致的跨厂商漏洞感染链
- [[firmwaretotal-iot-firmware-analysis-platform]] — 360 FirmwareTotal 自动化固件分析平台能力与实战案例
- [[chimay-red-vulnerability-analysis]] — Chimay-Red 路由器固件漏洞在 x86/MIPS 双架构下的静态/动态分析

### 红队物理渗透与无线攻击
- [[comtech-modem-edmac-replay-attack]] — 卫星调制解调器 EDMAC 重放攻击与 BlockStream 比特币卫星数据伪造
- [[satellite-communication-security-threats-analysis]] — 卫星通信转发器威胁面 (窃听/伪造/资源窃取) 与 SDR 攻击路径

---

## 附录：常用工具速查表

| 类别 | 工具 | 平台 | 核心功能 |
|------|------|------|----------|
| **频谱分析/采集** | HDSDR | Win | 实时频谱、瀑布图、IQ 录制/回放 |
| | GQRX | Linux/macOS | SDR 硬件统一前端、解调音频输出 |
| | SDR# (SDRSharp) | Win | 插件生态丰富、频谱记录 |
| | HackRF Tools | 跨平台 | `hackrf_transfer` 采集/回放、`hackrf_info` 设备检测 |
| **波形分析/解码** | Universal Radio Hacker | 跨平台 | 调制识别、协议逆向、Fuzzing、PT2262/EV1527 内置解码器 |
| | inspectrum | 跨平台 | 高性能波形可视化、符号率自动估计、眼图/星座图 |
| | PulseView (sigrok) | 跨平台 | 逻辑分析仪前端、协议解码器 (UART/SPI/I2C/Manchester/NRZ 等) |
| | RFCat / YARD Stick One | Linux | 基于 CC1111 的 Sub-GHz 收发、交互式 Python Shell |
| **固件/协议逆向** | FirmwareTotal | Web | 固件自动化提取、组件识别、漏洞匹配 |
| | binwalk | Linux | 固件解包、文件系统提取、签名扫描 |
| | Ghidra / IDA Pro | 跨平台 | 反编译/反汇编、协议处理函数定位 |
| **攻击框架** | RFcat + RfCat-GUI | Linux | 交互式 Sub-GHz 攻击 (重放/爆破/干扰) |
| | KillerBee | Linux | ZigBee/IEEE 802.15.4 攻击套件 |
| | BtleJuice | 跨平台 | BLE 中间人攻击框架 |
| | Wireshark + plugins | 跨平台 | 802.15.4/ZigBee/Bluetooth/DECT 协议解析 |

---

## 版本历史

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| 1.0 | 2018-12-20 | 初稿：基于 360 IoT 第四课归档文章整理，融入讲师曾颖涛实战经验、车锁漏洞案例、黑客屋挑战题 |
| 1.1 | 2024-01-15 | 补全 CC1101 寄存器配置细节、中断解码代码模板、攻击面对比表、防御清单；新增交叉引用索引 |
| 1.2 | 2026-11-19 | 结构化重组：增加课程核心议程、第3讲作业展示表格、黑客马拉松黑客屋实战场景详情、奖励机制表；完善讲师简介与车锁漏洞案例关联 |

---

**维护提示**：本页面作为 IoT 无线电信号逆向工程的**方法论沉淀页**，后续可扩展：滚动码 (KeeLoq/HCS) 算法逆向与侧信道攻击、LoRa/LoRaWAN 物理层安全分析、Wi-Fi/蓝牙/BLE 协议栈模糊测试、SDR 硬件 Trojan 检测与供应链完整性验证等专题。

## 来源

- [360安全应急响应中心-201408-202303_158](../sources/360安全应急响应中心-201408-202303_158.md)
