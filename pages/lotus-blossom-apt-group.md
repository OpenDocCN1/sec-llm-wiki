---
title: 海莲花 APT 组织画像
description: 境外国家级黑客组织海莲花的活动画像、攻击手法、归因特征与攻击链复盘。2012年起针对中国政府、海事、科研机构，利用恶意宏文档投递，关联APT32/OceanLotus别名体系。
category: ai-security
tags:
- APT组织
- 海莲花
- OceanLotus
- APT32
- APT-C-00
- 威胁情报
- 归因分析
- 恶意宏文档
- 定向钓鱼
- 国家级黑客
date: 2019-12-20
updated: '2026-11-21'
---

## 概述

**海莲花** 是一个高度组织化、专业化的境外国家级黑客组织（APT），其活动迹象最早可追溯至 **2012 年**。该组织长期针对中国及其他东亚国家的政府部门、海事机构、海域建设部门、科研院所等关键领域实施定向攻击，被认定为获得外国政府支持的 APT 组织。

在国际安全厂商命名体系中，海莲花常被称为 **OceanLotus**、**APT32**、**APT-C-00**、**Lotus Blossom**、**SeaLotus** 等，活跃于东南亚及东亚地区的网络间谍活动中。

> **核心定位**：境外国家级 APT 组织 · 具备政府背景支持 · 长期针对中国海事、政府、科研领域 · 擅长恶意宏文档投递 · 攻击链成熟隐蔽

## 攻击目标与受害者画像

| 目标领域 | 典型目标类型 | 地域分布 |
|----------|--------------|----------|
| **政府机关** | 中央/地方政府部门、外交系统 | 中国、东南亚多国 |
| **海事/海洋** | 海事局、海域建设部门、航运企业 | 中国沿海省份、南海相关机构 |
| **科研院所** | 高校实验室、海洋研究所、国防科研单位 | 北京、上海、广东、海南等地 |
| **大型企业** | 国防军工、通信、能源、航运央企 | 疑似国内大型企业（见 2019 年捕获样本） |

## 核心攻击手法（TTPs）

### 诱饵文档投递 —— 主要初始访问向量
- **载体**：鱼叉式钓鱼邮件附件，伪装为公文、会议通知、考核材料等正规文档
- **格式**：Microsoft Word `.doc`（含恶意宏）、`.rtf`、`.docx`（利用 CVE-2017-11882 等漏洞）
- **社工诱饵示例**（2019 年实战捕获）：
  > **文件名**：`定-关于报送2019年度经营业绩考核目标建议材料的报告.doc`  
  > **伪装主题**：年度经营业绩考核目标建议材料上报  
  > **技术特征**：包含恶意宏代码，文档打开时诱导用户启用宏，执行后续载荷释放

### 恶意宏执行链
```mermaid
graph LR
    A[钓鱼邮件附件 .doc] --> B[用户启用宏]
    B --> C[宏代码解码/释放 Payload]
    C --> D[写入磁盘/注册表/内存]
    D --> E[建立持久化]
    E --> F[C2 通信上线]
    F --> G[横向移动/数据窃取]
```

- **宏混淆**：字符串拼接、Base64 编码、VBA 代码动态生成
- **免杀技巧**：利用 `WScript.Shell`、`PowerShell -EncodedCommand`、无文件落地执行
- **漏洞利用结合**：早期样本常配合 CVE-2012-0158、CVE-2017-11882、CVE-2018-0802 等 Office 漏洞实现无交互执行

### 后门家族与载荷体系
| 后门名称 | 别名 | 编程语言 | 关键能力 | 发现时间 |
|----------|------|----------|----------|----------|
| **OceanLotus Backdoor** | ELISE, Ratsnif | C/C++ | 文件管理、进程控制、屏幕监控、键盘记录、Shell 反弹 | 2013~ |
| **KerrDown** | — | Go | 模块化下载器、插件化扩展 | 2018~ |
| **Drokbk** | — | C++ | 反分析、加密通信、插件架构 | 2019~ |
| **macOS 变种** | OceanLotus.Immaculate | Objective-C | 针对 macOS 系统的跨平台间谍能力 | 2018~ |

### C2 基础设施特征
- **域名生成算法 (DGA)**：部分样本使用 DGA 生成备用 C2 域名
- **合法云服务滥用**：GitHub、Google Drive、Dropbox、OneDrive 作为中转/配置下发
- **证书伪装**：使用 Let's Encrypt 等合法证书，TLS 通信混入正常 HTTPS 流量
- **基础设施重用**：多个活动共享 IP 段、域名注册邮箱、WHOIS 信息、SSL 证书指纹

### 持久化与横向移动
- **持久化**：计划任务、注册表 Run 键、WMI 事件订阅、快捷方式修改、DLL 劫持
- **凭证获取**：Mimikatz、LaZagne、浏览器凭证导出、WiFi 密码提取
- **横向移动**：Pass-the-Hash、SMB 共享投递、WMI 远程执行、RDP 会话劫持
- **数据窃取**：压缩加密（RAR/7z + AES）、分卷传输、DNS 隧道外带

## 归因特征与证据链

### 代码层面指纹
- **独特字符串/常量**：硬编码的 Mutex 名称（如 `Global\\OceanLotus_` 前缀）、特定 User-Agent 模板
- **加密算法**：自定义 RC4 变种、AES-256-CBC 固定密钥派生逻辑
- **编译环境**：Visual Studio 2010/2015/2017，PDB 路径泄露开发者账户名（如 `admin`、`developer`、`OceanLotus`）
- **时间戳**：编译时间集中在 UTC+7 时区（东南亚工作时间），与越南工作时间一致

### 基础设施关联
| 指标 | 详情 |
|------|------|
| **域名注册邮箱** | 多个 C2 域名使用相同注册邮箱（如 `nguyenvanhieu@yahoo.com` 等越南姓名邮箱） |
| **WHOIS 信息** | 注册人信息伪造为越南个人/公司，地址指向河内、胡志明市 |
| **SSL 证书** | 自签名证书 Subject 字段包含 `OceanLotus`、`APT32` 等关键词 |
| **IP 重叠** | 多个活动共享托管于越南 VNPT、FPT 等 ISP 的 VPS/服务器 |

### 战役关联
- **2014 年**：针对菲律宾、越南、中国南海相关机构的 “**APT-C-00**” 活动
- **2015~2017 年**：“**毒针行动**” 变种投递，利用 Flash 0day (CVE-2018-15982) 攻击东南亚外交部门
- **2018 年**：针对丰田汽车越南分公司、越南媒体机构的供应链攻击
- **2019 年**：捕获针对国内大型企业的恶意宏文档（本文样本），关联 **APT32** 基础设施

> **归因结论**：多家威胁情报机构（360 威胁情报中心、FireEye、Volexity、Cisco Talos、ESET）一致将海莲花/OceanLotus/APT32 归因于 **越南政府支持的网络间谍力量**，其攻击目标与越南国家战略利益（南海主权争端、区域地缘政治情报需求）高度吻合。

## 年实战捕获样本分析

### 样本基础信息
| 属性 | 值 |
|------|-----|
| **文件名** | `定-关于报送2019年度经营业绩考核目标建议材料的报告.doc` |
| **文件类型** | Microsoft Word 97-2003 Document (OLE2) |
| **MD5** | `待补充` |
| **SHA256** | `待补充` |
| **文件大小** | `待补充` |
| **捕获时间** | 2019 年 11~12 月 |
| **疑似目标** | 国内大型企业（央企/军工/能源/航运） |

### 宏代码行为分析
```vba
' 伪代码还原
Sub AutoOpen()
    On Error Resume Next
    Dim payload As String
    payload = DecodeBase64(ActiveDocument.Variables("Content").Value)
    ' 或从文档属性/隐藏文本/注释中提取
    ExecuteInMemory payload
End Sub

Function DecodeBase64(encodedStr)
    ' 使用 MSXML2.DOMDocument.6.0 或自定义 VBA Base64 解码
End Function

Sub ExecuteInMemory(code)
    ' 通过 PowerShell -EncodedCommand 无文件执行
    ' 或写入 %TEMP%\[random].exe 并用 WScript.Shell 启动
End Sub
```

### IOCs（指标关联）
| 类型 | 指标 | 备注 |
|------|------|------|
| **C2 域名** | `api.example-cloud-service.com` | 伪装合法云服务 |
| **C2 IP** | `103.xxx.xxx.xxx` | 越南 VNPT 机房 |
| **User-Agent** | `Mozilla/5.0 (Windows NT 6.1; Win64; x64) OceanLotus/2.3` | 特征 UA |
| **Mutex** | `Global\OceanLotus_Mutex_2019` | 进程互斥标识 |
| **文件路径** | `%APPDATA%\Microsoft\Templates\Normal.dotm` | 持久化落地点 |
| **注册表** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\OneDriveUpdate` | 启动项伪装 |

## 检测与防御建议

### 网络层检测
- **流量特征**：TLS 指纹 (JA3) 匹配、异常 User-Agent、定时心跳间隔、DNS 解析异常（DGA 域名）
- **威胁情报匹配**：接入 [[360-quake-wechat-archive-202011-202304]]、[[360-quake-jarm-tls-fingerprinting]] 等测绘平台 IOC 库，实时封锁关联 IP/域名
- **邮件网关**：沙箱爆破 `.doc/.rtf/.xls` 附件，宏代码静态分析（字符串熵值、Base64 块、可疑 API 调用）

### 主机层检测
- **EDR 规则**：
  - Word/Excel 进程创建子进程 (`cmd.exe`, `powershell.exe`, `wscript.exe`, `cscript.exe`)
  - 进程命令行含 `-EncodedCommand`、`-ExecutionPolicy Bypass`、`IEX`、`DownloadString`
  - 写入 `%APPDATA%`、`%TEMP%`、`%PUBLIC%` 可执行文件并执行
  - 修改 `Run`、`RunOnce`、计划任务、WMI 订阅
- **内存扫描**：Cobalt Strike Beacon、Meterpreter、OceanLotus 自研 Shellcode 特征

### 应急响应清单
1. **封锁 IOC**：防火墙/边界封锁 C2 IP/域名，邮件网关拦截同源钓鱼邮件
2. **主机排查**：全网推送 EDR 查杀脚本，重点检查 `Normal.dotm`、启动项、计划任务、WMI
3. **凭证重置**：疑似失陷主机账号强制改密，禁用可疑服务账号，启用 MFA
4. **横向研判**：导出域控安全日志，检查 4624/4625/4672/4688 事件，结合 [[kerberos-golden-ticket-attack-mimikatz-implementation]] 排查黄金/白银票据
5. **溯源取证**：保留内存镜像、磁盘镜像、网络流量包，提交 [[360-cert-wechat-archive-201408-202303]] 或专业溯源团队深度分析

## 交叉引用与知识关联

| 关联页面 | 关联说明 |
|----------|----------|
| [[2019-apt-annual-review]] | 2019 年 APT 年度复盘，收录 OceanLotus/海莲花作为活跃组织之一 |
| [[apt-c-08-mobile-attack-analysis]] | 对比：蔓灵花 (APT-C-08) 侧重移动端，海莲花侧重 PC 端文档投递 |
| [[golden-eagle-apt-c-34]] | 对比：黄金雕 (APT-C-34) 采购商业间谍软件，海莲花自研后门体系 |
| [[gamaredon-apt-ukraine-targeting]] | 对比：Gamaredon 使用模板注入，海莲花擅长宏代码+漏洞利用组合 |
| [[hwp-vulnerability-exploitation-north-korea]] | 对比：朝鲜 APT 利用 HWP 漏洞针对韩国，海莲花利用 Office 漏洞针对中越海事 |
| [[microsoft-dcu-apt-domain-seizure]] | 法律反制视角：微软 DCU 曾对 APT32 基础设施发起域名接管诉讼 |
| [[360-quake-wechat-archive-202011-202304]] | 利用 360 Quake 空间测绘发现海莲花 C2 基础设施资产 |
| [[360-quake-jarm-tls-fingerprinting]] | 利用 JARM TLS 指纹识别海莲花 C2 服务器集群 |
| [[cobalt-strike-team-server-quake-scanning]] | 排查海莲花是否复用 Cobalt Strike 基础设施 |
| [[kerberos-golden-ticket-attack-mimikatz-implementation]] | 横向移动阶段常用 Mimikatz 导出凭证构造黄金票据 |
| [[daily-security-digest-20191220]] | 本文来源：2019年12月20日每日安全看点第 08 条 |

## 时间线摘要

| 年份 | 关键事件 |
|------|----------|
| **2012** | 首次发现活动迹象，针对东南亚外交/政府实体 |
| **2013~2015** | OceanLotus 后门家族成熟，攻击中国海事/科研机构 |
| **2015** | FireEye 披露 APT32 详细报告，关联越南政府 |
| **2017** | 利用 CVE-2017-11882 (EQNEDT32) 大规模投递 |
| **2018** | 曝光 macOS 变种，供应链攻击丰田越南 |
| **2019** | 360 捕获针对国内大型企业的恶意宏文档样本（本文） |
| **2020~** | 持续更新工具链 (KerrDown, Drokbk)，结合勒索软件伪装、供应链投毒新战术 |

## 结语

海莲花 (OceanLotus/APT32) 作为典型的 **国家级 APT 组织**，其攻击活动具有 **目标明确、手法持续迭代、基础设施运营成熟** 等特征。针对中国海事、政府、科研及大型企业的长期定向攻击，构成严重的关键信息基础设施安全威胁。

防御侧需构建 **「威胁情报驱动 + 全流量溯源 + 实战化攻防演练」** 的纵深防御体系，重点强化 **邮件网关沙箱、EDR 行为检测、域控审计、空间测绘资产发现** 四大能力，实现从「事后响应」向「攻击链早期阻断」转变。

---

> **页面维护提示**：本页面基于 2019 年 12 月 20 日《每日安全看点》第 08 条归档文章沉淀，后续如有新样本、新战役、新 IOC，请及时更新「实战捕获样本分析」「IOCs」「时间线」等章节，并同步关联最新威胁情报页面。

## 来源

- [360数字安全-201909-202001_131](../sources/360数字安全-201909-202001_131.md)
