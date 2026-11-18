---
title: 开源蜜罐指纹识别与 360 Quake 全网测绘分析
description: 系统梳理 19 种开源蜜罐的五大指纹识别技术（协议响应特征、协议实现缺陷、Web 特征、上下文特征、Fuzz testing 特征），基于
  360 Quake 完成全网测绘，发现 369161 条蜜罐服务、72948 独立 IP，分析地理/ASN 分布与生命周期规律，附完整 Quake 搜索语法表。
category: ai-security
tags:
- 蜜罐
- 指纹识别
- 360 Quake
- 网络空间测绘
- 威胁情报
- 红队对抗
- SSH蜜罐
- MySQL蜜罐
- Telnet蜜罐
- Web蜜罐
- Fuzz testing
- Cowrie
- Kippo
- HFish
- Dionaea
- Glastopf
- Conpot
- 攻击面管理
date: '2021-01-15'
updated: '2026-11-19'
---

## 概述

本页面沉淀自 360 Quake 团队文章《浅析开源蜜罐识别与全网测绘》，系统梳理 **19 种开源蜜罐** 的指纹识别技术，并基于 **360 Quake 网络空间测绘引擎** 完成全网资产发现与分布分析。研究从红队攻击者视角出发，揭示默认配置下开源蜜罐的自我暴露特征，为攻击面管理、威胁情报生产及蜜罐部署加固提供实战参考。

> **核心发现**：互联网存在 **369,161 条蜜罐服务**、**72,948 个独立 IP**；中国台湾集中 1/3 以上蜜罐；ASN 多分布于云厂商与教育网；全年呈现 4/6/12 月三峰值；热点漏洞披露（如 CVE-2020-14882 WebLogic）会驱动蜜罐数量激增。

## 蜜罐分类与分析对象

### 交互层级分类

| 类型 | 特征 | 典型代表 |
|------|------|----------|
| **低交互蜜罐** | 模拟不完善的交互系统，甚至仅模拟响应；多为开源项目 | Kippo、Cowrie、Dionaea、Glastopf、Conpot、HFish 等 |
| **高交互蜜罐** | 提供真实易受攻击系统，攻击者难以察觉 | 真实服务组件构建、定制化部署 |

### 本次分析的 19 种开源蜜罐

Kippo、Cowrie、Dionaea、Conpot、Glastopf、HFish、HoneyPy、Amun、Nepenthes、SSHesame、OpenCanary、Kojoney2、ElasticHoney、ElasticPot、HoneyThing、WebLogic Honeypot、MySQL Honeypot、Rogue-MySql-Server、未知蜜罐（Fuzz testing 类）。

## 五大指纹识别技术体系

### 协议响应特征

部分蜜罐在模拟协议时，响应中包含固定不变的参数值，可组合查询定位。

**典型案例 —— Dionaea Memcached 协议**  
`version`、`libevent`、`rusage_user` 等参数固定不随机化。

| 蜜罐 | 协议 | 关键固定特征 |
|------|------|--------------|
| Dionaea | Memcached | version、libevent、rusage_user 固定 |
| Dionaea | SIP / SMB / HTTP / MSSQL / FTP | 各协议均有固定 Banner 或报文结构 |
| Conpot | HTTP / Modbus / S7 | 特定端口返回固定 Banner |
| Kojoney2 | SSH | 版本字符串固定 |
| SSHesame | SSH | 版本交互固定响应 |
| OpenCanary | 管理后台 | 默认页面特征 |
| HoneyThing | IoT (UPnP/TR-069) | 设备描述 XML 固定字段 |

> **Quake 语法示例**：`app:"Dionaea Memcached 蜜罐"`、`app:"Conpot Http 蜜罐"`

### 协议实现缺陷

蜜罐对协议栈实现不完整，发送特定异常请求可触发差异化响应。

#### SSH 协议 —— Kippo
- **缺陷**：仅支持 `SSH-2.0-X` 和 `SSH-1.99-X` 版本号格式；发送 `SSH-1.9-OpenSSH_5.9p1` 触发 `bad version 1.9` 报错并断连。
- **根因**：基于 Twisted 15.1.0 旧版本，版本号解析逻辑受限。
- **检测语法**：`app:"kippo 蜜罐"`

#### MySQL 协议 —— Rogue-MySql-Server 类
- **缺陷**：恶意 MySQL 服务器利用客户端连接时的文件读取机制（`LOAD DATA LOCAL`），窃取客户端任意文件（如 `/etc/passwd`）。
- **检测流程**：
  1. 伪造客户端连接蜜罐 MySQL 服务
  2. 发送查询请求
  3. 分析响应报文结构：`文件名长度+1 + \x00\x00\x01\xfb + 文件名`
- **检测语法**：`app:"MySQL蜜罐"`

#### Telnet 协议 —— HFish
- **缺陷**：默认无需认证；空命令/回车触发 `default` 模板，固定返回 `test` 字符串。
- **检测语法**：`app:"HFish蜜罐"`

### Web 显性特征

蜜罐 Web 界面包含特征文件、版本号、构建哈希等静态指纹。

| 蜜罐 | 端口/路径 | 关键特征 |
|------|-----------|----------|
| **HFish** | 8080 / WordPress 登录页 | 引入 `x.js` 记录爆破凭证；`app:"HFish蜜罐"` |
| **HFish** | 管理后台 | 默认后台路径特征；`app:"HFish蜜罐管理后台"` |
| **Glastopf** | 根路径 | 页面底部 `blog comments` 输入框；`app:"glastopf蜜罐"` |
| **Conpot HTTP** | 80/8080 | 特定 HTML 标题/元标签；`app:"Conpot Http 蜜罐"` |
| **HoneyPy HTTP** | 80 | 简易 HTTP 响应特征；`app:"Honeypy Http 蜜罐"` |
| **ElasticSearch 蜜罐** | 9200 | 伪造 ES 集群响应；`app:"elasticsearch蜜罐"` |
| **WebLogic 蜜罐** | 7001 | 伪造 WebLogic 控制台；`app:"weblogic蜜罐"` |

### 上下文特征

蜜罐运行时环境（文件系统、进程表、用户账号、时间戳）与真实系统存在本质差异。

#### Cowrie (SSH/Telnet)
- **Aisuru 变种检测逻辑**（2020-06）：
  - 主机名为 `localhost`
  - 所有进程启动时间集中在 6 月 22/23 日
  - 存在用户 `richard`（新版已改为 `phil`，主机名改为 `svr04`）
- **通用上下文差异**：
  - `cat /proc/meminfo` 多次执行返回**完全相同**内容（真实系统内存动态变化）
  - 文件系统布局、设备节点、网络接口高度模板化

#### HFish (SSH)
- **缺陷**：SSH 交互中直接回车触发 `default` 模板，固定输出 `test`（与 Telnet 行为一致）。

> **检测语法**：`app:"Cowrie telnetd蜜罐"`、`app:"HFish蜜罐"`

### Fuzz Testing 特征 (Anglerfish 类)

借用模糊测试思想，**响应任意端口 SYN**、**按协议特征永远返回“正确”响应**、**返回预定义/随机 Payload 库**。

| 特征 | 说明 |
|------|------|
| 全端口开放 | 对任意 TCP SYN 回应 SYN/ACK |
| 跨协议响应 | HTTP 端口同时响应 UPnP、Modbus 等协议 |
| Server 头异常 | `Server` 字段长度/数量异常，关键词堆砌 |
| 关键词自适应 | 响应中动态植入热点漏洞关键词（如 `weblogic`、`spring`、`thinkphp`） |

> **Quake 标记**：`app:"未知蜜罐"`  
> **参考**：360 Netlab zom3y3《通过 Anglerfish 蜜罐发现未知的恶意软件威胁》  
> **关联页面**：[[llm-asset-discovery-via-network-mapping]]（协议深度识别与指纹库建设方法论）

---

## Quake 全网测绘结果分析

### 资产规模
- **服务条目**：369,161
- **独立 IP**：72,948
- **覆盖蜜罐类型**：27 个 Quake App 标签（含 19 种开源蜜罐 + 管理后台 + 变种）

### 地理分布
| 维度 | TOP 地区 | 占比/备注 |
|------|----------|-----------|
| **国家/地区** | 中国台湾 | 约 1/3，全球第 1 |
| | 中国大陆 | 总量最多国家 |
| | 美国、德国、日本 | 次要分布 |
| **省份/州** | 台湾省 | 全球省份第 1 |
| | 广东、北京、江苏、浙江 | 大陆前列 |

> **关联页面**：[[quake-city-asset-mapping-regulatory]]（城市级资产测绘方法论）、[[quake-cdn-asset-discovery-capabilities]]（CDN 资产识别与排除干扰）

### ASN 分布 (全球 TOP 5)
| ASN | 组织类型 | 典型厂商 |
|-----|----------|----------|
| AS4134 / AS4837 / AS9808 | 骨干网/云厂商 | 中国电信/联通/移动 |
| AS45102 / AS56040 | 云服务商 | Alibaba Cloud, Tencent Cloud 等 |
| 教育网 ASN | 高校/科研网 | CERNET 等 |

> **解读**：蜜罐主要部署于云厂商公网 IP 段及高校教育网出口，符合“资产暴露面管理”部署场景。

### 生命周期规律
- **三大峰值月份**：4 月、6 月、12 月
- **驱动因素**：
  - **4/6 月**：高校毕设、网络攻防演练、HVV 前摸底
  - **12 月**：年度安全评估、红蓝对抗复盘
- **热点漏洞联动**：2020-10 CVE-2020-14882 (WebLogic) 披露后，11 月含 `weblogic` 关键词的 Fuzz 蜜罐显著激增。

> **关联页面**：[[cve-2022-26134-confluence-ognl-rce-analysis]]（Quake 实测漏洞资产分布）、[[quake-extended-threat-intelligence-application]]（三空间映射与持续监测）

---

## Quake 搜索语法完整表 (附录)

| 蜜罐名称 | Quake 搜索语法 |
|----------|----------------|
| STRUTSHONEYPOT | `app:"StrutsHoneypot"` |
| CONPOT HTTP 蜜罐 | `app:"Conpot Http 蜜罐"` |
| CONPOT MODBUS 蜜罐 | `app:"Conpot modbus 蜜罐"` |
| CONPOT S7 蜜罐 | `app:"Conpot s7 蜜罐"` |
| KIPPO 蜜罐 | `app:"kippo 蜜罐"` |
| HONEYPY HTTP 蜜罐 | `app:"Honeypy Http 蜜罐"` |
| HONEYPY ES 蜜罐 | `app:"Honeypy ES蜜罐"` |
| AMUN IMAP 蜜罐 | `app:"amun imap 蜜罐"` |
| AMUN HTTP 蜜罐 | `app:"amun http蜜罐"` |
| NEPENTHES NETBIOS 蜜罐 | `app:"Nepenthes netbios蜜罐"` |
| NEPENTHES FTP 蜜罐 | `app:"Nepenthes FTP 蜜罐"` |
| SSHESAME SSH 蜜罐 | `app:"sshesame ssh 蜜罐"` |
| OPENCANARY 蜜罐管理后台 | `app:"opencanary蜜罐管理后台"` |
| DIONAEA SIPD 蜜罐 | `app:"Dionaea sipd 蜜罐"` |
| DIONAEA SMBD 蜜罐 | `app:"Dionaea smbd 蜜罐"` |
| DIONAEA HTTP 蜜罐 | `app:"Dionaea Http 蜜罐"` |
| DIONAEA MSSQL 蜜罐 | `app:"Dionaea MSSQL 蜜罐"` |
| DIONAEA FTP 蜜罐 | `app:"Dionaea ftp 蜜罐"` |
| DIONAEA MEMCACHED 蜜罐 | `app:"Dionaea Memcached 蜜罐"` |
| KOJONEY SSH 蜜罐 | `app:"Kojoney SSH 蜜罐"` |
| WEBLOGIC 蜜罐 | `app:"weblogic蜜罐"` |
| MYSQL 蜜罐 | `app:"MySQL蜜罐"` |
| HFISH 蜜罐 | `app:"HFish蜜罐"` |
| HFISH 蜜罐管理后台 | `app:"HFish蜜罐管理后台"` |
| HONEYTHING 物联网蜜罐 | `app:"honeything物联网蜜罐"` |
| ELASTICSEARCH 蜜罐 | `app:"elasticsearch蜜罐"` |
| HOSTUS 蜜罐 | `app:"HostUS蜜罐"` |
| WHOISSCANME 蜜罐 | `app:"whoisscanme蜜罐"` |
| **未知蜜罐 (Fuzz)** | `app:"未知蜜罐"` |
| COWRIE TELNETD 蜜罐 | `app:"Cowrie telnetd蜜罐"` |
| GLASTOPF 蜜罐 | `app:"glastopf蜜罐"` |

### 三种检索渠道
1. **直接搜索**：上表语法，全用户可用
2. **全量聚合**：`type:"蜜罐"`（高级会员/终身会员）
3. **专题页**：Quake 控制台「专题」栏目一键查看
4. **命令行工具**：`quake_rs` CLI 批量识别 → [[quake-search-syntax-usage-tips]]（批量搜索/分词调试/隐藏功能）

---

## 实战启示与防御建议

### 红队视角（规避蜜罐）
- **指纹预检**：扫描前用 Quake 语法排除已知蜜罐 IP 段
- **协议探测**：发送异常版本号、畸形请求触发实现缺陷
- **上下文核验**：执行 `cat /proc/meminfo`、`ps aux`、`whoami` 多次对比动态性
- **跨服务一致性**：HTTP 端口不应响应 Modbus/UPnP 等非预期协议

### 蓝队视角（蜜罐加固与部署）
- **修改默认配置**：随机化 Banner、版本号、报文固定字段
- **完善协议栈**：补全异常分支处理，避免报错断连泄露指纹
- **动态上下文**：引入真实系统镜像、动态内存/进程/文件系统
- **流量混淆**：前置真实流量代理（如 Nginx/HAProxy），隐藏蜜罐直接暴露
- **持续监测**：接入 [[quake-extended-threat-intelligence-application]] 所述攻击面数据订阅，实时感知蜜罐被识别/被攻击状态

---

## 关联知识页面

- **360 Quake 核心能力**：
  - [[360-quake-naming-seismic-exploration-analogy]]（命名溯源与主动测绘 DNA）
  - [[360-quake-v5-beta-release-features]]（V5.0 UI/检索/指纹聚合重构）
  - [[360quake-space-mapping-wechat-archive-202011-202304]]（公众号文章索引与版本演进脉络）
  - [[quake-intelligent-syntax-recommendation]]（智能语法推荐与协议深度识别）
  - [[quake-search-syntax-usage-tips]]（批量搜索/分词/隐藏功能实战）
  - [[quake-cdn-asset-discovery-capabilities]]（CDN 资产发现与一键排除）
  - [[quake-city-asset-mapping-regulatory]]（城市级资产测绘合规实战）
  - [[quake-extended-threat-intelligence-application]]（三空间映射与数据订阅服务）
  - [[quake-financial-anti-phishing-case-study]]（金融反钓鱼实战案例）
  - [[quake-github-pages-domain-takeover-detection]]（GitHub Pages 域名接管检测）
  - [[quake-device-fingerprint-login-restriction]]（设备指纹登录限制机制）

- **红队基础设施溯源**：
  - [[cobalt-strike-team-server-quake-scanning]]（CS Team Server 协议逆向与会话表提取）

- **漏洞应急与资产分布**：
  - [[cve-2022-26134-confluence-ognl-rce-analysis]]（Quake 实测 Confluence RCE 全球资产分布）

- **LLM 资产枚举新范式**：
  - [[llm-asset-discovery-via-network-mapping]]（ChatGPT/LLM 公网资产指纹识别与攻击面管理）

---

## 参考文献

1. 石乐义, 李阳, 马猛飞. 蜜罐技术研究新进展[J]. 电子与信息学报, 2019(02).
2. 游建舟, 张悦阳, 吕世超, 等. 基于数据包分片的工控蜜罐识别方法[J]. 信息安全学报, 2019(03).
3. VETTERL A, CLAYTON R. Bitter harvest: Systematically fingerprinting low- and medium-interaction honeypots at internet scale. WOOT'18.
4. Honeypot 书籍第 9 章: http://books.gigatux.nl/mirror/honeypot/final/ch09lev1sec1.html
5. 360 Netlab《通过 Anglerfish 蜜罐发现未知的恶意软件威胁》: https://mp.weixin.qq.com/s/_hpJP6bTuoH-3cQtDawGOw
6. AVIRA《New Mirai variant Aisuru detects Cowrie opensource honeypots》: https://www.avira.com/en/blog/new-mirai-variant-aisuru-detects-cowrie-opensource-honeypots
7. HAL 文档: https://hal.archives-ouvertes.fr/hal-00762596/document
8. LNI Proceedings: https://subs.emis.de/LNI/Proceedings/Proceedings170/177.pdf
9. FreeBuf《工控蜜罐识别》: https://www.freebuf.com/articles/ics-articles/230402.html
10. Rogue MySQL 文件读取: http://russiansecurity.expert/2016/04/20/mysql-connect-file-read/
11-29. 各蜜罐 GitHub 仓库（Conpot、Cowrie、Dionaea、ElasticHoney、ElasticPot、Glastopf、HFish、HoneyThing、Kippo、Kojoney2、Nepenthes、OpenCanary、Rogue-MySql-Server、SSHesame、WebLogic Honeypot、Whoisscanme、Amun、HoneyPy、StrutsHoneypot）

---

> **页面维护提示**：本页数据基于文章发布时刻（约 2021 年初）的全网快照，最新蜜罐分布请以 Quake 实时检索结果为准。建议定期使用 `type:"蜜罐"` 刷新资产台账，并结合 [[quake-intelligent-syntax-recommendation]] 新增的协议指纹库迭代完善识别规则。

## 来源

- [360Quake空间测绘-202011-202304_76](../sources/360Quake空间测绘-202011-202304_76.md)
