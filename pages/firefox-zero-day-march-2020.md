---
title: Firefox 74.0.1 紧急修复两个严重 Use-After-Free 零日漏洞及 Twitter 私信缓存残留问题
description: Mozilla 于 2020 年 3 月发布 Firefox 74.0.1 与 ESR 68.6.1 紧急修复 CVE-2020-6819
  与 CVE-2020-6820 两个严重 use-after-free 零日漏洞，同期披露 Firefox 启发式缓存机制导致 Twitter 私信在共享电脑上残留泄露的隐私问题。
category: uncategorized
tags:
- Firefox
- 零日漏洞
- CVE-2020-6819
- CVE-2020-6820
- use-after-free
- Twitter
- 启发式缓存
- 隐私泄露
- Mozilla
- 2020年3月
date: '2020-04-09'
updated: '2026-11-23'
---
## 事件概览

2020 年 3 月下旬，Mozilla 连续发布 Firefox 74.0.1 与 Firefox ESR 68.6.1 两个紧急安全版本，修复 **CVE-2020-6819** 与 **CVE-2020-6820** 两个被评级为“严重”的 **use-after-free（使用后释放）** 零日漏洞。这两个漏洞均存在于 Firefox 的内存空间管理逻辑中，攻击者可利用它们在浏览器上下文中执行任意代码。与此同时，Twitter 官方披露：Firefox 的 **启发式缓存** 机制在特定条件下会将用户的非公开信息（私信、下载的数据存档）缓存至磁盘长达七天，导致在公用/共享电脑上登出后隐私数据仍可被后续使用者恢复。

> 该事件最早由 **301在路上** 微信公众号于 2020 年 4 月 9 日发布的「每日安全快报第 88 期」汇总披露，详见 [[daily-security-digest-20200409]]。

---

## 漏洞技术细节

| CVE 编号 | 严重性 | 漏洞类型 | 影响版本 | 修复版本 | 简述 |
|----------|--------|----------|----------|----------|------|
| CVE-2020-6819 | Critical | Use-After-Free | Firefox < 74.0.1<br>Firefox ESR < 68.6.1 | Firefox 74.0.1<br>Firefox ESR 68.6.1 | 内存管理逻辑错误，释放后的对象指针被再次引用，可导致任意代码执行 |
| CVE-2020-6820 | Critical | Use-After-Free | Firefox < 74.0.1<br>Firefox ESR < 68.6.1 | Firefox 74.0.1<br>Firefox ESR 68.6.1 | 另一处内存释放后引用缺陷，攻击面与利用方式与 CVE-2020-6819 类似 |

- **攻击向量**：诱导用户访问精心构造的恶意网页，触发浏览器引擎中的 UAF 条件，实现远程代码执行（RCE）。
- **在野利用**：Mozilla 发布公告时明确表示“已知在野利用”，属典型 **零日** 场景。
- **修复策略**：官方优先推送补丁，后续再开展根因分析与变体排查。这是 2020 年 Mozilla 第二次针对 Firefox 发布零日补丁（首次为 1 月的 Firefox 72.0.1，修复针对中日用户的定向攻击漏洞）。

> 同期 360-CERT 发布的《2020 年度安全漏洞年报》将浏览器漏洞列为五大重点剖析视角之一，详见 [[360-cert-2020-annual-vulnerability-report]]。

---

## Twitter 私信缓存残留问题

### 根因分析

1. **Firefox 启发式缓存**：当 HTTP 响应头缺少显式缓存控制指令（如 `Cache-Control: no-store`）时，Firefox 会根据 `Last-Modified`、`ETag` 等启发式算法决定缓存响应，**默认缓存期限为 7 天**。
2. **Twitter 侧配置缺失**：私信接口及数据存档下载接口的响应头**未包含 `no-store` 指令**，仅设置了 `Content-Disposition: attachment`。
3. **跨浏览器差异**：Chrome、Safari 等主流浏览器在检测到 `Content-Disposition: attachment` 时会**禁用启发式缓存**；Firefox 则**仍按启发式规则缓存**，导致私信明文、存档压缩包落盘。

### 影响范围

- **场景**：用户在**公用/共享电脑**（网吧、图书馆、办公共享机）上使用 Firefox 登录 Twitter，执行“下载数据存档”或“收发私信”操作。
- **后果**：登出甚至关闭浏览器后，缓存文件仍保留在磁盘，后续使用者可通过浏览器缓存目录或取证工具恢复隐私内容。
- **持续时间**：最长 7 天（启发式缓存 TTL）。

### 修复与缓解

| 方向 | 措施 |
|------|------|
| **Twitter 侧** | 为所有非公开接口补充 `Cache-Control: no-store, must-revalidate` 等强制不缓存头部。 |
| **Firefox 侧** | 社区讨论在 `Content-Disposition: attachment` 场景下默认禁用启发式缓存，但截至公告暂未发布配置变更。 |
| **用户侧** | <ul><li>共享环境优先使用“隐私/无痕模式”</li><li>会话结束手动清除缓存（`about:preferences#privacy` → “清除数据”）</li><li>部署组策略/企业策略强制 `browser.cache.disk.enable = false`</li></ul> |

> 该问题属于 **“浏览器缓存策略与网站缓存头部配置不匹配”** 的典型类别，同类风险广泛存在于金融、医疗、办公协作等敏感业务站点。

---

## 同期安全热点（快报第 88 期其余条目）

| 事件 | 关键点 | 交叉引用 |
|------|--------|----------|
| SOS Online Backup Elasticsearch 配置错误泄露 1.35 亿记录 | 云备份厂商自称“最安全”却因配置失误暴露元数据 | [[daily-security-digest-20200409]] |
| Jun Murai 拍卖 1470 万 IPv4 地址 | 估值 3–4.4 亿美元，收益用于缩小亚太数字鸿沟 | — |
| Zoom 加密宣传与实现不符 | 宣称 AES-256 E2E，实为 AES-128 ECB 且密钥由 Zoom 服务器（含中国节点）生成 | [[pokemon-go-security-case-study]]（同期 DDoS 事件） |
| Chrome 暂时回滚 SameSite Cookie 强制策略 | 为保障疫情期间银行、医疗、政府等基础服务站点稳定性 | — |
| Apple 支付 $75,000 奖励 Safari 相机劫持零日链 | 研究员 Ryan Pickren 发现 7 个漏洞，3 个可劫持摄像头 | [[bluekeep-wild-exploitation-2019]]（同期零日利用） |
| Magecart Group 7 新型窃取器 “MakeFrame” | 至少 19 站点中招，多版本混淆迭代，供应链投毒特征明显 | [[software-download-station-supply-chain-attacks]]（供应链攻击对比） |

---

## 防御建议与最佳实践

1. **浏览器及时更新**  
   - 启用 Firefox 自动更新或手动检查 `关于 Firefox`，确保 ≥ 74.0.1 / ESR 68.6.1。  
   - 企业环境通过 WSUS/Intune/策略模板批量推送。

2. **缓存策略加固**  
   - **服务端**：所有涉及 PII、认证凭据、业务敏感数据的接口**必须**返回 `Cache-Control: no-store, private, max-age=0` 等显式指令。  
   - **客户端**：共享设备强制使用隐私模式；组策略设置 `browser.cache.disk.enable = false`、`browser.cache.memory.enable = false`。

3. **零日应急响应流程**  
   - 建立“浏览器/客户端零日补丁 24 小时内全网推送” SLA。  
   - 引入 **EDR/XDR** 监控浏览器进程异常内存分配、Shellcode 执行等行为（参考 [[isc-2020-xdr-analysis-detection-forum]]）。

4. **供应链与第三方组件审计**  
   - 定期扫描前端依赖库、CDN 资源完整性（SRI），防范 Magecart 类窃取器注入。  
   - 关注 [[software-download-station-supply-chain-attacks]] 类供应链投毒手法演进。

---

## 时间线摘要

| 日期 | 事件 |
|------|------|
| 2020-01 | Firefox 72.0.1 修复首个 2020 年零日（针对中日用户定向攻击） |
| 2020-03-25 | Jun Murai 宣布拍卖 IPv4 地址块 |
| 2020-03-下旬 | Mozilla 发布 Firefox 74.0.1 / ESR 68.6.1 修复 CVE-2020-6819、CVE-2020-6820 |
| 2020-04-02 | Twitter 官方博客披露 Firefox 启发式缓存导致私信残留 |
| 2020-04-09 | 301在路上「每日安全快报第 88 期」汇总上述事件 |

---

## 相关知识页面

- [[daily-security-digest-20200409]] — 本事件首发来源快报全文归档
- [[360-cert-2020-annual-vulnerability-report]] — 2020 年浏览器漏洞年度态势分析
- [[bluekeep-wild-exploitation-2019]] — 同期在野零日利用对比（BlueKeep）
- [[isc-2020-xdr-analysis-detection-forum]] — XDR 对浏览器进程异常行为的检测实战
- [[software-download-station-supply-chain-attacks]] — Magecart 类供应链投毒深度复盘
- [[pokemon-go-security-case-study]] — 同期 Zoom/DDoS/隐私等热点聚合视角

---

## 参考资料

1. Mozilla Security Advisories: [MFSA2020-11](https://www.mozilla.org/en-US/security/advisories/mfsa2020-11/), [MFSA2020-12](https://www.mozilla.org/en-US/security/advisories/mfsa2020-12/)
2. Twitter Privacy Blog: “Keeping your data private on shared computers” (2020-04-02)
3. 301在路上微信公众号：「快报⁸⁸丨‘世界最安全的在线备份’提供商遭数据泄露」 (2020-04-09)
4. CVE-2020-6819 / CVE-2020-6820 官方条目 (NVD)
5. vpnMentor Research Report: SOS Online Backup Data Leak
6. Jun Murai IPv4 Auction Announcement (2020-03-25)
7. Citizen Lab Report: “Move Fast & Roll Your Own Crypto” (Zoom 加密分析)
8. Chromium Blog: “Temporarily rolling back SameSite Cookie changes” (2020-04-07)
9. Forbes: “Apple Paid $75,000 For Safari Zero-Days” (2020-04-08)
10. RiskIQ Blog: “Magecart Group 7’s New Skimmer: MakeFrame” (2020-04)

--- 

*页面维护者：数字知识库策展人*  
*最后更新：2025-08-15*

## 来源

- [360数字安全-202001-202009_248](../sources/360数字安全-202001-202009_248.md)
