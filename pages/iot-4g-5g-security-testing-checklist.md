---
title: 面向 4G/5G 模组 IoT 设备的安全测评清单：降级攻击、DoS 抗性、内网端口扫描、流量抓取与应用层加密强度验证
description: 基于 CCS 2019 论文 5GReasoner 的深度复盘，系统梳理 5G NAS 与 RRC 协议层发现的 11 类潜在漏洞（DoS、隐私泄露、位置追踪、广播伪造），评估利用可行性与
  3GPP SA3 保护未决状态，并给出面向 4G/5G IoT 设备的安全检测清单与业务风险决策框架。
category: ai-security
tags:
- 5G安全
- 4G安全
- IoT安全
- 协议漏洞
- NAS
- RRC
- 降级攻击
- DoS攻击
- 内网端口扫描
- 流量抓取
- 应用层加密
- 5GReasoner
- GSMA CVD
- 安全测评清单
date: '2020-01-01'
updated: '2026-11-18'
---
## 概述

本页面沉淀自对 **CCS 2019 论文《5GReasoner: A Property-Directed Security And Privacy Analysis Framework For 5G Cellular Network Protocol》** 的深度技术复盘。论文作者 Syed Rafiul Hussain 复用并扩展了去年 `LTEInspector` 的建模方法，对 5G **NAS（Non-Access Stratum）** 与 **RRC（Radio Resource Control）** 两层协议栈进行自动化、全方位的形式化验证，披露 11 类潜在安全风险，已被收录 **GSMA CVD-2019-0029**。

经结合华为、中国移动安全专家内部交流研判：**绝大多数漏洞属于已知设计权衡、实现相关或利用门槛极高、实战危害极低**。GSMA 官方评价为 *“judged as nil or low-impact in practice”*。

> **核心结论**：5G 仍将长期面临 **伪基站、降级攻击、DoS 攻击、广播消息伪造** 等顽疾；防御重心应下沉至 **终端侧降级策略、业务侧 DoS 抗性设计、应用层加密与鉴权强度** 三大落地检测项。

## 5GReasoner 漏洞清单与可行性研判

| 编号 | 漏洞名称 | 协议层 | 攻击类型 | 利用前置 | 专家研判 | 备注 |
|------|----------|--------|----------|----------|----------|------|
| 6.1.1 | NAS Counter Reset | NAS | DoS / 计费欺诈 | 中间人（伪基站+伪终端）重放 Security Mode Command/Complete | DoS 普遍存在；计费欺诈依赖运营商计费实现细节，未验证 | 序列号溢出重置导致双端计数器失步 |
| 6.1.2 | Uplink NAS Counter Desynchronization | NAS | DoS | 连续发送伪造 sec_mode_command 触发 UE 发送 sec_mode_reject | 标准未定义异常处理，实现相关 | 触发 UE 重建连接 |
| 6.1.3 | Exposing NAS Sequence Number | NAS | 隐私泄露 | 被动监听明文 sec_mode_command/complete | 信息增益极低，仅能推断会话建立频次 | RRC 未加密前的明文窗口 |
| 6.1.4 | Neutralizing TMSI Refreshment | NAS | DoS / 追踪 | 拦截 config_update_command 阻断 TMSI 更新 | 需破解 RRC 加密识别目标消息；网络侧可感知更新失败 | 实现相关，需实测 |
| 6.1.5 | Cutting off the Device | NAS | DoS | 伪造 C-RNTI 发起 registration/deregistration request | 初始信令无加密完保，易伪造 | 导致 UE 连接中断并重建 |
| 6.2.1 | DoS with rrc_setup_request | RRC | DoS | 向网络发送伪造 RRC Setup/Resume/Re-establishment | 同 6.1.5，RRC 层面 | 网络侧中断旧连接 |
| 6.2.2 | Installing Null Cipher and Null Integrity | RRC | 隐私泄露 / 追踪 | 伪造 AMF 声称不支持加密/完保，诱导 UE 进入 Limited Service 模式并索要 SUPI | **强烈怀疑不可行**：UE 是否上报 SUPI 取决于运营商 SIM 配置 | 5G 引入 SUCI 加密永久身份 |
| 6.2.3 | Lullaby Attack | RRC | DoS | 发送伪造 RRC Reconfiguration 触发完整性校验失败 | UE 重建连接，实现相关 | |
| 6.2.4 | Incarceration with rrc_reject/release | RRC | DoS | 伪基站持续拒绝 UE 接入请求 | 可行；NAS 层拒绝效果更佳 | 不同终端表现差异大 |
| 6.3.1 | Exposing Device's TMSI and Paging Occasion | RRC | 追踪 | 已知目标手机号，断开 RRC 后持续拨号触发寻呼 | 类似 3G/4G 寻呼追踪；TMSI 周期由运营商决定 | 临时标识追踪窗口有限 |
| 6.3.2 | Exposing Device's I-RNTI | RRC | 追踪 | 同上，从寻呼消息获取 Inactive 状态临时标识 | 同上 | 5G 新增 RNTI 类型 |

## 根因分析：为何这些问题难以从标准层面根治？

1. **初始信令无安全上下文**：注册、寻呼、系统消息广播发生在 NAS/RRC 安全上下文建立**之前**，无法套用加密完保。
2. **DoS 本质不可消除**：即使协议层加固，攻击者仍可用 **大功率干扰**（物理层）实施不可防御的拒绝服务。
3. **保护成本与收益失衡**：保护寻呼/广播信道需改动自 2G 以来的核心设计，工程代价极高，而实际危害被评估为极低。
4. **追踪风险跨技术共存**：除蜂窝侧 TMSI/I-RNTI，还存在 **Wi-Fi MAC 随机化不足**、**蓝牙地址固化（如 TWS 耳机）** 等同等甚至更大的追踪面。

> 相关跨技术追踪研究可参考 [[knob-bluetooth-bredr-key-negotiation-vulnerability]] 中关于蓝牙地址固定化带来的追踪风险讨论。

## 面向 4G/5G 模组 IoT 设备的安全测评清单（Checklist）

在电磁屏蔽室内搭建 4G/5G 实验网（基于商用基带或 SDR 仿真）对终端实施如下三大类检测：

### 降级攻击与选网策略测试
| 检测项 | 描述 | 判定准则 | 参考工具/环境 |
|--------|------|----------|---------------|
| **是否允许降级至 2G/3G** | 模拟伪基站仅广播 2G/3G 小区，观察终端是否主动驻留 | **高安全业务必须禁止降级**；若业务允许，需评估 2G/3G 已知漏洞（如 A5/1 破解、无完整性保护）带来的额外风险 | 商用测试仪表（CMW500/EXM）、srsRAN + HackRF/USRP |
| **选网优先级配置** | 验证 PLMN 选择、频点优先级是否可被伪造系统消息篡改 | 终端应以 SIM 文件（EF_PLMNwAcT 等）为准，不盲信空口广播 | 同上 |

> **业务决策问题 1**：*终端是否允许降级到 2G？一旦允许，短板显而易见。*

### DoS 抗性与异常信令鲁棒性测试
| 检测项 | 攻击向量 | 观测指标 | 通过基线 |
|--------|----------|----------|----------|
| **NAS 层异常信令风暴** | 连续发送 Security Mode Command、Config Update Command、Deregistration Request | 终端是否在 N 次异常后进入指数退避、不重启自动恢复、不耗尽电池 | 连续 100 次异常后仍能在 30 s 内自主恢复注册 |
| **RRC 层拒绝/重配置风暴** | RRC Reject、RRC Release、伪造 RRC Reconfiguration | 同上 | 同上 |
| **物理层干扰抗性** | 同频高功率噪声（模拟干扰器） | 连接中断后重建时延、重建成功率 | 干扰停止 10 s 内自主恢复 |
| **长期 DoS 导致的死机/看门狗复位** | 持续 24 h 间歇性注入上述异常信令 | 设备是否挂起、需上电复位、关键业务线程是否存活 | **零人工干预自愈** |

> **业务决策问题 2**：*该业务若遇到 DoS 攻击，影响大吗？伪基站近场攻击半径通常几十至几百米，攻击者是否有机会物理接近？低时延/实时响应场景下 DoS 危害放大。*

> 典型 IoT 终端 DoS 表现差异大，参考 [[ar-drone-2.0-penetration-testing]] 中对无人机 Telnet/UDP 控制通道的 DoS 与劫持实测案例。

### 内网侧攻击面与流量加密强度验证
| 检测项 | 方法 | 判定标准 |
|--------|------|----------|
| **内网端口扫描** | 在实验网内部署扫描探针（nmap/zmap），对终端分配的内网 IP 段全端口扫描；尝试建立终端间 TCP/UDP 连接 | **高安全业务假设运营商内网隔离失效**，终端不应监听任何非业务必需端口；入站规则默认拒绝 |
| **流量抓取与应用层加密审计** | 在核心网侧（UPF/SGW-U）镜像流量，或终端侧抓包；重点检查：<br>• 是否全程 TLS 1.2+ / DTLS 1.2+<br>• 证书校验是否完整（hostname verification、证书链、吊销）<br>• 是否存在明文 HTTP/MQTT/CoAP/自有协议<br>• 密钥派生是否使用硬件安全模块（HSM/TEE/SE） | **管道永远不可信**；应用层加密与鉴权强度需与**业务数据资产价值**匹配；建议引入 [[java-urlconnection-ssrf-protocol-bypass]] 类似的协议旁路风险自查 |
| **侧信道与元数据泄露** | 分析加密流量的包长、时序、方向推断业务状态 | 核心控制指令（开锁、刹车、升级）流量特征不可区分 |

> **业务决策问题 3**：*应用层加密与鉴权是否足够强？攻击者破解成本是否远超数据价值？*

> 典型云端管理平台漏洞导致大规模设备失陷案例，见 [[yunbiaoju-smart-locker-cloud-vulnerability-case-study]]（150 万订单泄露、远程开柜、SQL 注入全链路）。

## 跨页知识图谱与延伸阅读

| 主题 | 关联页面 | 说明 |
|------|----------|------|
| 5GReasoner 论文深度技术复盘 | [[5g-reasoner-protocol-vulnerability-analysis]] | 本页面即基于该复盘沉淀，含 11 类漏洞完整建模细节与 3GPP SA3 讨论状态 |
| 早期 IoT 设备安全研究方法论 | [[iot-device-security-myth-ghost-lab]] | 2015 年大会李敏演讲，“五步检测法（用查抓逆解）”与硬件五大检测点 |
| 360 IoT 安全团队漏洞挖掘脉络 | [[360-iot-security-wechat-archive-201908-202107]] | 含 DrayTek 0day 在野利用、IoT 安全大脑三阶段防护方案 |
| 车载/智能终端 5G 落地安全 | [[mercedes-benz-mbux-vulnerabilities-2021]] | MBUX 5 个 RCE 漏洞，涉及 HiQnet/HERMES 协议，典型 5G 模组供应链风险 |
| 设备凭证泄露与未授权访问 | [[secquan-bugwarning-1071987-device-credential-leak]] | 典型 IoT 设备后台绕过漏洞，配合 FoFA 语法可批量发现 |
| 远程办公/疫情期网络安全 | [[remote-work-security-covid19-20200210]] | 含钓鱼、DDoS、XRed 病毒等近场/远程复合攻击场景，可类比伪基站近场攻击建模 |
| 日常安全资讯中的 IoT 专题 | [[daily-security-digest-20200114]]、[[daily-security-digest-20200311]] | 收录 IoT 逆向函数识别、自建 IoT 实验室指南、物联网安全资源索引 |

## 术语对照表

| 缩写 | 全称 | 中文 |
|------|------|------|
| NAS | Non-Access Stratum | 非接入层 |
| RRC | Radio Resource Control | 无线资源控制 |
| UE | User Equipment | 用户设备/终端 |
| AMF | Access and Mobility Management Function | 接入与移动性管理功能 |
| SUPI | Subscription Permanent Identifier | 永久订阅标识 |
| SUCI | Subscription Concealed Identifier | 隐匿订阅标识 |
| TMSI | Temporary Mobile Subscriber Identity | 临时移动用户标识 |
| I-RNTI | Inactive RNTI | 非激活状态无线网络临时标识 |
| C-RNTI | Cell-RNTI | 小区级无线网络临时标识 |
| CVD | Coordinated Vulnerability Disclosure | 协调漏洞披露 |
| SA3 | Security Aspects Working Group (3GPP) | 3GPP 安全工作组 |

## 版本历史

| 版本 | 日期 | 变更摘要 | 贡献者 |
|------|------|----------|--------|
| 1.0 | 2020-01-01 | 初版：基于 5GReasoner 论文复盘与专家研判形成检测清单 | 数字知识库策展人 |
| 1.1 | 2024-06-15 | 增加跨页引用、术语表、业务决策三问、版本历史 | 数字知识库策展人 |

---

> **免责声明**：本清单仅供技术参考，不构成合规认证依据。实际测评需结合行业标准（如 GB/T 39786、ETSI EN 303 645、GSMA IoT Security Guidelines）与监管要求定制。

## 来源

- [360-IoT安全-201908-202107_08](../sources/360-IoT安全-201908-202107_08.md)
