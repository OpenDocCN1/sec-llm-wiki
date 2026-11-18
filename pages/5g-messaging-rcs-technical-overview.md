---
title: 5G 消息（RCS 富媒体通信）技术概览与安全隐患分析
description: 系统梳理 5G 消息（RCS）的技术本质、与 VoLTE 的异同、双 IMS 协议栈部署模式、入网鉴权机制及终端厂商集成方案，并基于 SRLabs
  2019 BlackHat 报告深度解析五大类安全漏洞成因与利用链路，为后续安全分析提供协议层面的知识基线。
category: uncategorized
tags:
- 5G消息
- RCS
- 富媒体通信
- VoLTE
- IMS协议栈
- 入网鉴权
- 终端集成
- 安全漏洞
- SRLabs
- BlackHat
- 中间人攻击
- 短信拦截
- 用户跟踪
- DDoS
- 身份冒充
date: '2020-01-01'
updated: '2026-11-18'
---

## 5G 消息（RCS）技术本质与演进脉络

### 定义与标准来源
5G 消息是三大运营商联合推广的基于 **RCS（Rich Communication Services & Suite，富媒体通信）** 技术的新一代消息业务。其技术标准主要遵循：
- **GSMA PRD RCC.07**：《RCC.07 Rich Communication Suite 9.0 Advanced Communications Services and Client Specification v10.0》
- **3GPP TS 23.700**：《Study on support of the 5GMSG Service》（Release 17）

RCS 并非新技术，最早可追溯至 2007 年的飞信（Fetion），但早期实现受限于网络架构与终端能力，未能形成规模化商用。

### 与早期飞信（Feixin）的本质区别
| 维度 | 早期飞信（2G/3G 时代） | 5G 消息（RCS，4G/5G 时代） |
|------|------------------------|----------------------------|
| **承载网络** | 依赖电路域（CS）或早期分组域（PS）辅助 | 纯分组交换（PS）域，基于 LTE/5G SA 架构 |
| **终端能力** | 功能机/早期智能机，需下载独立客户端 | 原生融入手机短信/通讯录应用，无需额外安装 |
| **媒体类型** | 文本、简单图片、语音留言 | 高清图片/视频、位置、名片、卡片式交互、机器人服务等富媒体 |
| **互通性** | 仅飞信用户间互通 | 基于 MSISDN 的原生互通，未开通 RCS 的用户自动降级为短信送达 |
| **商业定位** | 运营商自营 IM 替代品 | 面向 A2P（应用到个人）商业消息、聊天机器人、富媒体营销的开放平台 |

### 网络演进背景：从 CSFB 到 VoLTE 再到 RCS
- **2G/3G**：电路交换（CS）域原生支持语音/短信。
- **4G LTE 初期**：全 IP 网络，无电路域 → **CSFB（Circuit Switched Fallback）** 回落 2G/3G 完成语音/短信。
- **VoLTE 商用**：引入 **IMS（IP Multimedia Subsystem）** 核心网，遵循 **GSMA IR.92** 标准，实现 4G 原生语音、短信、视频通话，提供 **QoS 保障**（专用 QCI=1 语音、QCI=5 信令）。
- **RCS 商用**：复用同一 IMS 核心网，**不提供 QoS 保障**（走默认 QCI=9 互联网 APN），支持 Wi-Fi 直连，定位为运营商版“微信/iMessage”OTT 产品。

## RCS 与 VoLTE 的协同与差异

### 业务能力对比：QoS 保障与接入方式
| 特性 | VoLTE | RCS |
|------|-------|-----|
| **核心网** | IMS（同一套） | IMS（同一套） |
| **QoS** | 保障（专用 EPS Bearer） | 无保障（默认互联网 Bearer） |
| **接入方式** | 仅蜂窝（LTE/5G） | 蜂窝 + Wi-Fi 双接入 |
| **业务范围** | 语音、视频通话、短信 | 富媒体消息、聊天机器人、文件传输、视频通话（可选） |
| **竞品** | 传统电话网 | 微信、WhatsApp、iMessage、Skype |

### 双 IMS 协议栈部署模式及其资源开销
早期终端常采用**双协议栈并存**架构：
- **VoLTE 协议栈**：集成在基带芯片固件中，由芯片厂商（高通、海思、联发科等）实现，走专用信令通道。
- **RCS 协议栈**：运行在应用处理器（AP）侧，作为独立 App 或系统服务，通过互联网 APN 接入 IMS。

**弊端**：
- 内存/CPU 双份占用，功耗显著上升。
- 信令重复处理（REGISTER、SUBSCRIBE、PUBLISH 等），核心网侧需维护两套用户状态。
- 业务体验割裂：视频通话可能同时出现在拨号器与消息应用中。

### 协议栈整合的终端厂商主流方案
为解决上述问题，主流终端厂商（华为、小米、OV、中兴、三星等）采用**单 IMS 协议栈聚合**方案，主要有两类实现路径：

| 方案类型 | 关键技术点 | 典型厂商倾向 |
|----------|------------|--------------|
| **基带暴露 API** | 基带固件提供 IMS 信令收发接口（如 `IMS_Stack_API`），AP 侧 RCS 服务通过 IPC 调用复用基带协议栈 | 高通方案主导，海思/联发科跟进 |
| **AP 侧聚合模块** | 在 AP 侧引入统一 IMS 信令聚合层（`IMS Signaling Aggregator`），将 VoLTE/RCS 信令统一分发、去重、状态机合并 | 部分自研基带厂商、开源 RCS 客户端（如 Google Jibe）适配层 |

**核心原则**：无论终端采用何种整合方式，**网络侧仅部署一套 IMS 核心网（CSCF、HSS、AS 等）**，实现 VoLTE 与 RCS 信令复用、用户画像统一。

### 统一 IMS 核心网下的业务协同逻辑
- **用户身份统一**：同一 IMPI/IMPU（IMS Public/Private Identity）同时服务 VoLTE 与 RCS。
- **服务连续性**：RCS 消息发送给未开通用户 → IMS AS 判断对端能力 → 自动降级为 **SMS over IP**（通过 IP-SM-GW 转发至 SMSC）或传统短信。
- **会话优先级**：VoLTE 语音/视频呼叫抢占 RCS 数据会话资源，保障通话质量。

## 入网注册与鉴权机制

### VoLTE 基于 IMS AKA 的鉴权流程
1. UE 发起 `REGISTER`（携带 IMPI）。
2. P-CSCF 转发至 S-CSCF，S-CSCF 向 HSS 请求认证向量（`RAND`、`AUTN`、`XRES`、`CK`、`IK`）。
3. S-CSCF 发送 `401 Unauthorized` + `WWW-Authenticate: Digest`（含 `RAND`、`AUTN`）。
4. UE 通过 USIM 运行 **AKA 算法** 计算 `RES`、`CK`、`IK`，校验 `AUTN` 合法性。
5. UE 回复 `REGISTER` + `Authorization: Digest`（含 `RES`）。
6. S-CSCF 核对 `RES` 与 `XRES`，通过则 `200 OK`，建立安全关联（可选 IPsec/IKEv2）。

### RCS 多元化鉴权方式
RCS 规范（RCC.07）允许**灵活的鉴权机制**，常见部署模式：
| 鉴权模式 | 凭证来源 | 传输安全 | 典型场景 |
|----------|----------|----------|----------|
| **SIP Digest + TLS** | 用户名/密码/域名（由运营商颁发或派生自 IMSI） | 强制 TLS（SIPS） | 标准合规部署 |
| **SIP Digest 无 TLS** | 同上 | 明文 + `nonce` 防重放 | 终端不支持 TLS 的早期版本 |
| **IMS AKA 复用** | 直接复用 VoLTE 的 `CK`/`IK` 派生密钥 | 复用 VoLTE 的 IPsec SA | 单协议栈整合终端 |
| **OAuth 2.0 / Token** | 运营商鉴权网关下发 Access Token | HTTPS/TLS | 与运营商统一身份平台打通 |

**关键风险点**：
- 非 TLS 模式下 `nonce` 若可预测或重复使用 → 重放攻击。
- 用户名/密码若硬编码在客户端配置文件（XML）中 → 客户端逆向或配置泄露导致凭证窃取。
- 独立注册导致**两套鉴权并存**，攻击面加倍。

### 独立注册带来的安全攻击面扩大
- VoLTE 与 RCS 可**独立注册、独立鉴权**，意味着攻击者仅需攻破任一注册链路即可获取 IMS 服务权限。
- RCS 注册常走**互联网 APN**，暴露在公网侧 P-CSCF 前，而 VoLTE 走专用 APN，相对隔离。
- 运营商若未在 P-CSCF/S-CSCF 侧实施**速率限制、异常注册检测、设备指纹校验**，易遭遇枚举、暴力破解、凭证填充。

## 产业生态与厂商支持现状

### 安卓阵营全面拥抱 RCS
- **Google**：2019 年宣布在 Messages 应用中集成 RCS，品牌 **Chat**，采用 Jibe 云平台托管。
- **中国主流厂商**：中兴、华为、三星、小米、vivo、OPPO 承诺 2020 年底前全系机型原生支持“5G 消息”。
- **GSMA RCS Universal Profile** 认证设备数已超千款，互通性显著提升。

### 苹果 iMessage 端到端加密与 RCS 的战略博弈
| 维度 | iMessage | RCS（当前标准） |
|------|----------|-----------------|
| **加密模型** | 端到端加密（E2EE），密钥由 Apple 管理，运营商不可见 | **无强制 E2EE**，消息在 IMS AS/网关以明文处理，运营商可合规合法获取 |
| **身份体系** | Apple ID + 电话号码双绑定 | 纯 MSISDN（电话号码） |
| **跨平台** | 仅 Apple 生态 | 理论全平台，但 Apple 拒绝实现 RCS 客户端 |
| **降级行为** | 发送给非 Apple 用户 → 绿色气泡短信（无加密） | 发送给非 RCS 用户 → 短信（无加密） |

**结论**：除非 RCS 标准强制引入 **MLS（Messaging Layer Security）** 或类似 E2EE 机制并被监管强制要求，否则 Apple 无动力主动接入。安卓用户与 iOS 用户通信仍将长期停留在 **SMS/MMS** 降级体验。

## 已披露安全漏洞全景复盘（基于 SRLabs BlackHat EU 2019）

SRLabs 在 2019 年 12 月 BlackHat Europe 演讲《Mobile Network Hacking: IP Edition》中，针对已商用 RCS 网络披露 **五大类漏洞**，均源于**配置失误、缺乏最小权限原则、协议扩展未加固**。

> 🔗 关联阅读：[[isp-traffic-hijacking-apk-replacement-case-study]]（运营商侧流量劫持与恶意热点中间人攻击手法对比）、[[china-mobile-sms-sim-swap-scam]]（SIM Swap 导致短信拦截的另一实战路径）

### 用户跟踪：SIP OPTIONS 群发枚举在线 IP 与粗略定位
- **攻击手法**：攻击者向目标网段/号段群发 `SIP OPTIONS` 请求（类似 SIP Ping）。
- **漏洞成因**：P-CSCF/S-CSCF **未对非注册用户的 OPTIONS 请求做速率限制或来源校验**，且响应中携带 UE 的 **公网 IP、Contact 头域（含 IP:Port）、GRUU** 等信息。
- **后果**：
  - 实时掌握用户在线/离线状态。
  - 通过 IP 地理库定位用户至城市/区级。
  - 为后续针对性攻击（如呼叫伪造、消息注入）建立目标画像。

### 身份冒充：SIP INVITE 伪造发起通话/消息
- **攻击手法**：攻击者合法注册后，构造 `From` 头域为受害者 IMPU/TEL URI 的 `SIP INVITE` 或 `MESSAGE` 请求发送至 S-CSCF。
- **漏洞成因**：S-CSCF **未校验 `From` 头域与已注册 IMPU 的绑定关系**，或未强制执行 **`P-Asserted-Identity` (PAI) 可信域验证**（RFC 3325）。
- **后果**：
  - 冒充受害者拨打视频/语音电话（被叫侧显示受害者号码）。
  - 发送伪造富媒体消息（含钓鱼链接、恶意卡片），绕过反垃圾过滤。

### 恶意欺诈：恶意热点劫持流量冒充受害者发送消息
- **攻击链路**：
  1. 受害者连接攻击者搭建的 **恶意 Wi-Fi 热点**（Evil Twin / Captive Portal）。
  2. 攻击者执行 **中间人劫持**（MITM），拦截 RCS 信令流量（SIP/MSRP/XCAP）。
  3. 解析出受害者的 **P-CSCF IP:Port、REGISTER Call-ID、认证凭证（若非 TLS）**。
  4. 攻击者从自身网络出口伪造源 IP（或复用受害者 IP，若 NAT 允许），向 P-CSCF 发送伪造 `MESSAGE`/`INVITE`。
- **核心依赖**：RCS 核心网侧**仅凭源 IP + 手机号/Call-ID 识别用户**，缺乏设备指纹、TLS 客户端证书、信令级完整性保护。
- **关联技术**：[[physical-social-engineering-case-study]] 中的恶意热点注入 JS 窃取凭证手法与此同构。

### 网站级 DDoS：MSRP 协议无文件大小上限与自动下载特性滥用
- **协议背景**：RCS 文件传输基于 **MSRP (Message Session Relay Protocol, RFC 4975)**，建立在 SIP 会话之上。
- **漏洞成因**：
  1. **无文件大小上限**：AS/MRF 未对 `Content-Length` 或 MSRP `Byte-Range` 做最大值限制。
  2. **自动下载**：终端客户端默认**自动接受并下载**入会 MSRP 文件（用户无感知）。
  3. **敏感信息泄露**：部分 `SIP INVITE`/`MSRP SEND` 携带 `Session-Token`、`Authorization` 等敏感头域。
- **攻击放大**：
  - 攻击者群发含大文件 URL 的 XML 富媒体消息（`application/vnd.gsma.rcs-ft-http+xml`）。
  - 成千上万终端并发下载 → 目标文件服务器带宽耗尽 → **反射型 DDoS**。
  - 同时窃取会话 Token 劫持用户 RCS 会话。

### 短信拦截与全权限接管：三条利用链路深度解析
此为**危害最高**的漏洞类，可实现**远程、无感知、全量短信拦截/监听**，直接威胁银行验证码、2FA、账号找回等核心安全依赖。

#### 链路一：XCAP 配置不当导致类 SS7 攻击
- **XCAP (XML Configuration Access Protocol, RFC 4825)**：用于 UE 管理服务配置（呼叫转移、短信过滤、呈现规则等），运行在 HTTP/HTTPS 之上。
- **漏洞成因**：XCAP 服务器（XCAP Server/Root）对 **`org.openmobilealliance.pres-rules`、`simservs`** 等文档**未强制鉴权、未校验请求者身份与文档所有者一致性**。
- **攻击效果**：攻击者直接修改受害者的 **`Communication Diversion`（通信转移）规则**，将 `SMS over IP` 转发至攻击者控制的 SIP URI → 实现类 SS7 转移短信的效果，但无需 SS7 网络接入，仅需 IP 互通。

#### 链路二：恶意热点注入 JS 窃取 Cookie → 拿 XML 配置文件（含凭证/证书）→ 暴力破解 IMSI+OTP 备选方案
**主链路（恶意热点 + JS 注入 + Cookie 重放）：**
1. 受害者连恶意热点 → 攻击者注入 JS 到受害者访问的 HTTP 页面（或劫持 HTTPS 证书透明度攻击）。
2. JS 窃取浏览器中运营商 **配置门户/自助服务网站的 Cookie/SessionID**（常为 `JSESSIONID`、`XCAP-Auth-Token`）。
3. 攻击者将受害者踢下热点（Deauth 攻击），迫使其回落 LTE 网络。
4. 攻击者携带窃取的 Cookie 直接访问运营商 **Config Server (XCAP Root)**，下载受害者的 **XML 配置文件**。
5. **XML 配置文件内容**：
   - `<credentials>`：用户名、密码（Base64 或明文）、客户端证书（PKCS#12）、私钥。
   - `<ims>`：IMPU、IMPI、P-CSCF 域名/IP、端口、传输协议（TCP/TLS/UDP）。
   - `<services>`：RCS 服务开关、SMS over IP 开关、VoLTE 开关。
6. 攻击者导入配置文件至任意 RCS 客户端/模拟器 → **完美克隆受害者 RCS 身份** → 开启 `SMS over IP` → 所有 IP-SM-GW 转发的短信优先送达攻击者端。

**备选链路（纯暴力破解，无需恶意热点）：**
1. **枚举有效 IMSI**：随机构造 IMSI 发送 `REGISTER`，观察 S-CSCF 返回 `200 OK` vs `403/404`，或利用 **IMSI Catcher（伪基站）** 空中截获。
2. **暴力破解 OTP**：运营商常发送 **6 位数字 OTP** 至短信/语音作为 RCS 首次注册二因子，若**无限制尝试次数、无时间窗口锁定、无设备绑定**，攻击者可离线/在线爆破（10^6 次，极易破解）。
3. 使用 `IMSI + OTP` 登录配置门户 → 下载 XML 配置文件 → 同主链路后续步骤。

#### 链路三：DNS 劫持至攻击者伪造 P-CSCF（带有效 SSL 证书）→ 透明中间人解密全链路流量
- **前提**：攻击者控制恶意热点 DNS，或通过 **DHCP Option 6/119** 推送恶意 DNS，或利用 **IPv6 RA/RDNSS** 投毒。
- **步骤**：
  1. 将 `pcscf.ims.mncXXX.mccYYY.3gppnetwork.org` 解析至攻击者服务器 IP。
  2. 攻击者服务器部署**合法 CA 签发的证书**（针对该域名，利用 ACME/DV 验证通过，或窃取运营商私钥，或利用证书透明度日志误签）。
  3. 受害者 UE 发起 `REGISTER` → TLS 握手通过（证书合法） → 建立加密隧道至攻击者。
  4. 攻击者解密信令，转发至真实 P-CSCF（建立第二条 TLS 连接）→ **全链路透明中间人**。
- **后果**：
  - 实时获取所有 SIP 信令、MSRP 文件内容、XCAP 配置读写。
  - 可注入任意 `MESSAGE`、`INVITE`、修改 `REGISTER` 参数、禁用 `SMS over IP` 等。
  - 受害者、运营商核心网**双方均无感知**。

### 核心根因：配置失误优先、安全投入滞后于部署效率
| 漏洞类别 | 根因归类 | 修复难度 | 典型缺失安全控制 |
|----------|----------|----------|------------------|
| 用户跟踪 | 配置失误 | 低 | SIP 方法速率限制、拓扑隐藏、OPTIONS 来源校验 |
| 身份冒充 | 配置失误 | 低 | `From`/PAI 校验、可信域列表、SIP 签名 |
| 恶意欺诈 | 架构缺陷+配置 | 中 | 设备指纹、TLS 客户端证书、信令完整性保护 |
| MSRP DDoS | 协议实现缺陷 | 中 | 文件大小/速率限制、用户确认下载、Token 最小权限 |
| 短信拦截/全权限接管 | **配置失误+凭证管理混乱+二因子薄弱** | **高** | XCAP 强鉴权、配置文件加密存储、OTP 限流/设备绑定、DNSSEC/DoH、证书透明度监控 |

> **核心启示**：RCS 将传统短信的**信令面（SS7/MAP）**暴露为**IP 面（SIP/HTTP/XCAP/MSRP）**，极大降低了攻击门槛（无需 SS7 接入、无需物理接近）。运营商在追求“快速商用、原生体验、全网互通”时，**普未同步构建与 IP 信令面匹配的零信任安全架构**，导致上述漏洞在多国商网中**批量存在、长期存活**。

## 交叉引用与延伸阅读

- [[china-mobile-sms-sim-swap-scam]] — SIM Swap 攻击链与短信劫持的另一实战视角，对比 RCS 短信拦截的异同。
- [[isp-traffic-hijacking-apk-replacement-case-study]] — 运营商侧流量劫持与恶意热点中间人攻击的手法溯源。
- [[physical-social-engineering-case-study]] — 恶意热点注入 JS 窃取凭证的物理社工实战复盘，技术原理与 RCS 配置窃取链路高度同构。
- [[auth-bypass-via-response-manipulation]] — 认证绕过通用手法（响应篡改、逻辑越权），可类比 RCS 注册鉴权绕过思路。
- [[vulnerability-rating-disputes-bug-bounty]] — 漏洞评级争议与白帽子权益维护，参考 RCS 漏洞上报定级实务。

---

> **文档维护说明**：本页面基于 2019-2020 年公开技术资料（GSMA 标准、3GPP 协议、SRLabs BlackHat 演讲、运营商白皮书）结构化沉淀。后续如有 RCS E2EE（MLS）、RCS Business Messaging (RBM) 安全规范、5G SA 网络切片隔离等演进，将持续补全。

## 来源

- [360-IoT安全-201908-202107_03](../sources/360-IoT安全-201908-202107_03.md)
