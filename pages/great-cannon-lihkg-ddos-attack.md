---
title: LIHKG 论坛遭「网络大炮」劫持 HTTP JS 脚本发动 DDoS 攻击全过程分析
description: 记录 2019 年 LIHKG 论坛遭「网络大炮」劫持 HTTP JS 脚本发动 DDoS 攻击全过程，对比 2015 年 GitHub
  攻击，分析 HTTPS 对劫持的缓解作用及峰值 15 亿次/小时请求规模
category: program-analysis
tags:
- Great Cannon
- 网络大炮
- LIHKG
- DDoS
- HTTP 劫持
- JS 脚本劫持
- HTTPS 缓解
- 2019 年攻击
- GitHub 对比
- AT&T Cybersecurity
date: 2019-12-01
updated: '2026-11-20'
---

## 概述

2019 年，香港连登讨论区（LIHKG）成为继 2015 年 GitHub 之后，第二个遭遇「网络大炮」大规模 DDoS 攻击的知名网站。AT&T Cybersecurity 发布报告披露，攻击者劫持访问两个流行 JavaScript 脚本的 HTTP 请求，将其替换为恶意脚本，将大量无辜用户的浏览器变为「肉鸡」向 LIHKG 发动洪水攻击。攻击高峰期 LIHKG 每小时请求量突破 **15 亿次**。报告指出，若相关脚本资源采用 HTTPS 传输，该类路径劫持将无法生效。

## 攻击背景与时间线

| 时间节点 | 事件描述 |
|----------|----------|
| **2015 年 3 月** | GitHub 遭遇首例公开确认的「网络大炮」攻击，劫持百度统计、百度联盟等 HTTP JS 资源发起 DDoS。 |
| **2019 年下半年** | LIHKG 论坛在香港反修例运动期间持续遭受大规模 DDoS 攻击。 |
| **2019 年 11 月** | AT&T Cybersecurity 发布分析报告，确认为「网络大炮」攻击，披露技术细节。 |

## 攻击技术原理

### 网络大炮 运作机制
- **部署位置**：位于中国国家级骨干网关的旁路设备，具备对特定 HTTP 流量进行镜像、修改、注入的能力。
- **触发条件**：用户访问任意包含目标 JS 脚本引用的 HTTP 页面（非 HTTPS）。
- **劫持流程**：
  1. 受害用户访问嵌入目标 JS 的普通 HTTP 网页。
  2. 骨干网关旁路设备识别到目标 JS URL 请求。
  3. 设备拦截请求，返回恶意 JS 代码而非原始库文件。
  4. 恶意 JS 在受害者浏览器执行，高频向 LIHKG 发起 HTTP 请求（GET/POST），形成 DDoS。

### 被劫持的 JS 资源
报告指出为 **两个流行的第三方 JavaScript 库**（具体库名未在公开报告中明确披露），广泛嵌入于大量中文网站，覆盖面极广。

### 恶意载荷行为
- 利用 `XMLHttpRequest` / `fetch` 向 LIHKG 域名发送大量请求。
- 请求频率极高，单客户端可达每秒数十次。
- 请求特征：伪造 Referer、User-Agent，绕过基础 WAF 规则。

## 对比：2015 年 GitHub 攻击 vs 2019 年 LIHKG 攻击

| 维度 | 2015 GitHub 攻击 | 2019 LIHKG 攻击 |
|------|------------------|-----------------|
| **攻击目标** | GitHub 两个反审查项目页面 | LIHKG 论坛全站 |
| **劫持资源** | 百度统计 `hm.js`、百度联盟 `cpro.js` 等 | 两个流行第三方 JS 库（未公开名称） |
| **攻击规模** | 峰值流量约 2.5 Tbps | 峰值 **15 亿次/小时** 请求（应用层洪水） |
| **持续时间** | 约 5 天 | 持续数周，呈波浪式高峰 |
| **缓解措施** | GitHub 强制全站 HTTPS、接入 CDN 清洗 | LIHKG 启用 HTTPS、接入抗 DDoS 服务、封锁恶意 UA/IP |
| **根因确认** | 由公民实验室、GreatFire 等联合分析确认为「网络大炮」 | AT&T Cybersecurity 独立验证确认为同一套设备 |

## HTTPS 对劫持的缓解作用分析

### 为什么 HTTPS 能阻断「网络大炮」
1. **完整性保护**：TLS 记录层对内容加密并附带 MAC，中间设备无法在不被检测的情况下修改响应体。
2. **服务器认证**：浏览器验证证书链，旁路设备无法伪造合法证书（除非拥有 CA 根证书私钥或用户安装了恶意根证书）。
3. **混合内容策略**：现代浏览器在 HTTPS 页面中默认阻止加载 HTTP 子资源（Mixed Content Blocking），进一步切断劫持路径。

### 实际部署建议
- **全站强制 HTTPS**：启用 HSTS（`Strict-Transport-Security`）、预加载列表。
- **资源完整性校验**：对关键第三方 JS 启用 **SRI (Subresource Integrity)**，`<script src="..." integrity="sha384-...">`。
- **CSP 策略**：`Content-Security-Policy: script-src 'self' https://trusted.cdn.example;` 限制脚本来源。
- **第三方库本地化/托管至可信 CDN**：减少对不可控 HTTP 源的依赖。

## 攻击规模量化：峰值 15 亿次/小时

- **请求速率**：约 **41.6 万 QPS**（Queries Per Second）。
- **带宽估算**：若平均请求 1 KB，仅应用层流量即达 **~3.3 Gbps**；含 TCP/IP 头、TLS 开销、重传，实际骨干网占用更高。
- **僵尸池规模**：依托劫持 JS 的广泛分布，瞬时参与攻击的独立 IP 估计达 **数十万级**（去重后）。
- **防御压力**：传统基于 IP 的限流、黑名单失效；需依赖行为分析、JS 挑战、人机验证、边缘清洗集群。

## 防御与应急响应建议

### 网站运营方
1. **全链路 HTTPS + HSTS + SRI**：消除 HTTP 明文资源被劫持的攻击面。
2. **接入高防 CDN / 抗 DDoS 服务**：将清洗能力前置至边缘节点（如 [[360-quake-attacker-oriented-features]] 所述的红蓝对抗实战能力）。
3. **应用层特征提取**：结合 [[deep-protocol-feature-analysis]] 中的深度协议特征技术，识别恶意 JS 生成的异常请求指纹。
4. **应急预案**：预置降级方案（静态缓存、只读模式、验证码挑战）。

### 网络运营商 / 骨干网
- 部署 **BGP FlowSpec / RTBH** 快速黑洞引流。
- 建立跨运营商 **DDoS 威胁情报共享机制**（参考 [[0x6270-hvv-vulnerability-threat-intelligence]] 威胁情报共享模式）。

### 终端用户 / 浏览器厂商
- 浏览器强制 **Mixed Content Blocking**（Chrome 79+ 默认阻止 HTTPS 页面加载 HTTP JS）。
- 推广 **DoH / DoT** 防止 DNS 劫持配合攻击。

## 相关知识页面交叉引用

- [[supply-chain-attack-fundamentals]] — 供应链攻击基础知识库，其中收录「LIHKG 网络大炮 JS 劫持」作为第三方库劫持典型案例
- [[nexusguard-q3-2019-ddos-report-analysis]] — 2019 Q3 DDoS 威胁报告，同期 DNS 放大、IoT 僵尸网络趋势对比
- [[360-netlab-fiber-router-zero-day-botnet-exploitation]] — 360 Netlab 披露的在野 0-day 僵尸网络利用，展示同期 DDoS 生态另一面
- [[deep-protocol-feature-analysis]] — 360 Quake 深度协议特征技术，可用于识别恶意 JS 生成的异常 HTTP 指纹
- [[360-quake-attacker-oriented-features]] — 360 Quake 红蓝对抗实战功能，含蜜罐识别、批量检索、聚合分析等可用于攻击溯源
- [[bazarloader-conti-ransomware-technical-analysis]] — 威胁情报视角下的 C2 基础设施测绘与关联分析方法论

## 参考资料

1. AT&T Cybersecurity, *"Great Cannon Strikes Again: LIHKG DDoS Attack Analysis"*, 2019-11.
2. The Citizen Lab, *"China's Great Cannon"*, 2015-04.
3. GreatFire.org, *Technical Analysis of the GitHub Attack*, 2015.
4. LIHKG 官方公告《关于近期 DDoS 攻击的说明及应对措施》, 2019.

---

> **知识库维护提示**：本页面聚焦「网络大炮」应用层 HTTP JS 劫持 DDoS 攻击技术细节与缓解方案，供红蓝对抗、威胁情报、Web 安全加固场景引用。如需补充网络层清洗、溯源取证、法律归属等维度，请在对应专题页面扩展并在此添加交叉引用。

## 来源

- [360数字安全-201909-202001_082](../sources/360数字安全-201909-202001_082.md)
