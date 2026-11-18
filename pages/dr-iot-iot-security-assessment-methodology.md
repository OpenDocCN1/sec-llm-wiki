---
title: 360 Dr.IoT 物联网安全测评方法论：以「医生」视角做威胁建模、自动化工具链与人工分析结合、输出定制化体检报告
description: 沉淀 360 Dr.IoT 服务在无锡物联网博览会 VARA2019 大会上的分享内容，系统梳理其「治未病」的 IoT 安全测评方法论：以医生视角开展威胁建模、结合
  FirmwareTotal 自动化平台与人工深度分析、基于业务场景差异输出定制化体检报告而非合规认证，并对比现有认证体系与等保 2.0 分级思路。
category: program-analysis
tags:
- '360'
- Dr.IoT
- IoT安全
- 安全测评
- 威胁建模
- FirmwareTotal
- 固件分析
- 体检报告
- 等保2.0
- VARA2019
date: 2019-09-09
updated: '2026-11-18'
---

## 概览

360 Dr.IoT 是 360 安全研究院推出的 **物联网安全测评服务**，定位为 IoT 设备的「医生」：在威胁大规模爆发前（「**治未病**」）介入，通过 **威胁建模**、**自动化固件分析平台 (FirmwareTotal)** 与 **人工深度分析** 相结合，输出 **定制化体检报告**，而非标准化的合规认证证书。该方法论在第十二届信息安全漏洞分析与风险评估大会 (VARA2019) 及无锡世界物联网博览会上系统阐述。

## 核心理念：安全即「诊疗」

| 角色 | 隐喻 | 行为特征 |
|------|------|----------|
| **军人** | 攻击视角 | 发现漏洞即利用/打击 |
| **警察** | 合规视角 | 对照标准扣分罚款 |
| **保安** | 兜底视角 | 承诺「万无一失」，出事全责 |
| **医生** | **风险视角** | **体检→风险分级→给药方→由患者决策** |

> **类比**：安吉丽娜·朱莉因 BRCA1 基因缺陷预防性切除乳腺，但另一位有生育计划或经济受限的女性可能选择定期筛查而非手术。IoT 安全同理：**短信验证码虽弱，但无法全面禁用；网银大额转账则升级为 U 盾**。**业务场景决定风险偏好与治疗方案**。

## 方法论三大支柱

### 威胁建模：针对「异构设备」的攻击面画像

IoT 设备异构性极强：智能开关可能跑裸机单片机，路由器跑 Linux/ARM，车载单元跑 RTOS + Hypervisor。**同一品类（如智能门锁）在家庭、校园宿舍、酒店公寓三种场景下的威胁模型截然不同**。

- **家庭场景**：担心物理开锁、远程解锁、隐私窃取
- **校园宿舍**：宿舍楼已有门禁+值守，关注后台师生数据泄露、晚归管理便利性
- **酒店公寓**：关注临时密码泄露、批量开锁、运维后台越权

> **实践**：Dr.IoT 拿到样机后先跑通业务流程，绘制攻击面模型（如下图智能门禁系统示例），再逐面分析。
> ![智能门禁攻击面模型](../Images/3dd281fb03ee7523e89edf9566c20d88.png)

**交叉引用**：
- [[automotive-security-fundamentals]] 车联网威胁面与 CAN 总线攻击面分析
- [[iot-reconnaissance-information-gathering]] IoT 资产测绘与攻击面侦察全流程
- [[firmware-component-reuse-risk-analysis]] 固件供应链组件复用导致的连锁攻击面

### 自动化工具链：FirmwareTotal 平台赋能规模化扫描

针对固件层面的通用弱点（硬编码凭证、已知 CVE 组件、不安全配置、后门端口等），Dr.IoT 接入 **FirmwareTotal** 自动化分析平台：

- **大规模固件解包/解压/识别**（支持 20+ 压缩/文件系统格式）
- **组件指纹识别**：BusyBox、OpenSSL、Linux Kernel、第三方库版本自动匹配 CVE
- **敏感信息扫描**：私钥、硬编码账号/密码、云端 API Key
- **危险配置检测**：Telnet/ADB/调试端口开启、默认弱口令、不安全的 Web 管理界面
- **后门模式识别**：隐藏管理页面、魔法包触发、特定 URL 激活

> **实证**：对 D-Link CVE-2019-16920 命令注入漏洞，FirmwareTotal 重扫确认 **13 款 58 版本固件受影响**，远超厂商公告范围，揭示供应链代码复用导致影响面严重低估。

**交叉引用**：
- [[cve-2019-16920-dlink-command-injection-analysis]] D-Link 命令注入复盘与 FirmwareTotal 重扫细节
- [[iot-firmware-backdoor-detection-analysis]] 基于 FirmwareTotal 的大规模固件后门检测模式总结
- [[firmware-component-reuse-risk-analysis]] BusyBox/OpenSSL 组件版本滞后的供应链连锁风险量化

### 人工深度分析：覆盖自动化盲区的业务逻辑与复杂漏洞

自动化难以覆盖：
- **业务逻辑漏洞**：越权绑定、密码重置逻辑缺陷、支付金额篡改
- **协议层漏洞**：专有协议逆向、蓝牙/Zigbee/LoRa 通信安全
- **硬件物理攻击**：UART/JTAG/SPI 固件提取、侧信道、故障注入
- **复杂漏洞链**：多阶段利用、零日漏洞挖掘

> **团队分工**：自动化跑完基线 → 人工按攻击面模型逐项验证 → 结合业务场景做风险定级 → 形成报告。

**交叉引用**：
- [[ble-smart-bracelet-protocol-analysis-attack]] BLE 协议逆向与任意消息推送实战
- [[automotive-protocol-analysis-uart-ble]] UART 波形分析与蓝牙 SMP 配对流量解密
- [[ft232h-spi-flash-firmware-extraction]] SPI 闪存固件物理提取实操
- [[badusb-hid-attack-arduino-leonardo]] BadUSB/HID 物理攻击平台对比

## 报告交付：定制化「体检报告」而非「合格证」

### 与现有认证体系的差异定位

| 机构/服务 | 认证性质 | 侧重点 | 典型证书 |
|-----------|----------|--------|----------|
| **中国泰尔实验室** | 准入/合规 | 网络设备安全基线 | 路由器安全检测证书 |
| **中国信息安全测评中心** | 准入/合规 | 信息安全产品认定 | CNITSEC 证书 |
| **公安部一所检测中心** | 准入/合规 | 安防/门锁/报警国标 | GA374-2019 电子防盗锁 |
| **阿里云 IoT 认证** | 兼容性/可靠性 | 端到端软硬兼容 | Ali-C-xxxxx 证书 |
| **360 Dr.IoT** | **风险评估/咨询** | **业务场景化威胁建模+深度挖掘** | **定制化体检报告（无证书）** |

### 报告结构与决策支持

1. **资产与架构确认**：设备清单、网络拓扑、数据流向、信任边界
2. **威胁模型与攻击面矩阵**：STRIDE/LINDDUN 映射、场景化风险等级
3. **漏洞清单**：CVE 编号、CVSS 评分、复现步骤、影响范围、修复建议
4. **场景化风险研判**：结合客户业务（如校园宿舍后台数据>物理开锁）给出优先级
5. **治理路线图**：短期缓解、中长期架构加固、SDL 落地建议
6. **沟通确认会**：客户说明「无法修复/暂不修复」的业务理由，**决策权在客户**

> **等保 2.0 映射**：可参照 GB/T 22239-2019 对客体进行安全保护等级定级，指导资源投入优先级。

**交叉引用**：
- [[mlps20-wireless-security-requirements]] 等保 2.0 无线安全合规条款映射
- [[web-app-security-review-checklist]] SDLC 安全左移评审清单方法论

## 服务流程标准化

```mermaid
flowchart LR
    A[前期沟通: 业务架构/检测范围/交付标准] --> B[样机接收与环境搭建]
    B --> C[业务流程跑通与威胁建模]
    C --> D[FirmwareTotal 自动化固件扫描]
    C --> E[人工深度分析: 逻辑/协议/硬件/0day]
    D --> F[漏洞聚合与去重]
    E --> F
    F --> G[场景化风险定级与报告撰写]
    G --> H[交付报告与现场沟通会]
    H --> I[客户决策: 修复/缓解/接受风险]
    I --> J[可选: 修复复测与持续监测]
```

## 典型案例复盘：智能门锁「云丁/鹿客/360」合规悖论

- **2019-07**：云丁门锁通过公安部 GA374-2019 标准测试
- **2019-08**：消协测评 38 款智能门锁，**无一「完全合格」**，云丁鹿客、360 门锁均在列
- **启示**：单一标准无法覆盖所有攻击面；**合规≠安全**。Dr.IoT 报告会明确标注「满足 GA374 但仍存在 X/Y/Z 风险」，辅助客户做知情决策。

## 相关生态与工具链索引

| 维度 | 代表工具/平台 | 知识库页面 |
|------|---------------|------------|
| **固件自动化分析** | FirmwareTotal, FACT, binwalk, Firmwalker | [[cve-2019-16920-dlink-command-injection-analysis]], [[iot-firmware-backdoor-detection-analysis]] |
| **硬件调试/提取** | FT232H+flashrom, Bus Pirate, Shikra, JTAGulator | [[ft232h-spi-flash-firmware-extraction]], [[badusb-hid-attack-arduino-leonardo]] |
| **协议逆向/抓包** | Ubertooth One, nRF Sniffer, CC2540, HackRF, Wireshark | [[ble-packet-capture-comparison]], [[nrf-sniffer-ble-setup-guide]], [[automotive-protocol-analysis-uart-ble]] |
| **二进制/固件逆向** | Ghidra, IDA Pro, Binary Ninja, angro | [[ghidra-reverse-engineering-framework-introduction]], [[binary-ninja-ollvm-deobfuscation]] |
| **漏洞挖掘/模糊测试** | AFL++, libFuzzer, QEMU, Frida | [[fuzzing-gimp-aflpp-0day-discovery]], [[fuzzing-course-sakura-training]] |
| **威胁建模方法** | STRIDE, LINDDUN, PASTA, ATT&CK for IoT | [[web-app-security-review-checklist]], [[iot-reconnaissance-information-gathering]] |
| **合规/标准映射** | GB/T 22239-2019, GA374-2019, ETSI EN 303 645, NIST IR 8259 | [[mlps20-wireless-security-requirements]], [[automotive-security-fundamentals]] |

## 延伸阅读与社区资源

- **VARA2019 大会议题**：《IoT产品和业务风险评估的多样性和复杂性》
- **联系邮箱**：dr.iot@360.cn
- **360 Netlab 博客**：IoT 僵尸网络追踪、0day 披露（如 [[360-netlab-fiber-router-zero-day-botnet-exploitation]], [[draytek-vigor-zero-day-command-injection-analysis]]）
- **360 BugCloud**：开源漏洞响应平台 ([[360bugcloud-vulnerability-response-platform]])
- **0w1Club 硬件生态**：设备租借、培训、BadUSB 实战 ([[0w1club-hardware-atlas]], [[raspberry-pi-zero-w-badusb]])

## 版本历史

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| 1.0 | 2019-09-09 | 初版：沉淀 VARA2019 分享全文结构化笔记 |
| 1.1 | 2024-12-15 | 交叉引用知识库现有页面、补全 FirmwareTotal 实证案例、增加流程图与对比表 |

---
*页面维护者：数字知识库策展人 | 数据来源：360 Dr.IoT 团队微信公众号归档文章「做IoT安全的『医生』| 无锡物联网博览会归来」*

## 来源

- [360-IoT安全-201908-202107_13](../sources/360-IoT安全-201908-202107_13.md)
