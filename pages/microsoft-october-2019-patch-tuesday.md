---
title: Microsoft October 2019 Patch Tuesday Vulnerability Summary
description: Summary of Microsoft October 2019 Patch Tuesday vulnerabilities including
  script engine RCE, Azure App Service, IIS, RDP, Excel, and information disclosure
  flaws.
category: uncategorized
tags:
- Microsoft
- Patch Tuesday
- '2019'
- RCE
- Information Disclosure
- Azure
- IIS
- RDP
- Excel
- 360CERT
date: '2019-10-09'
updated: '2026-11-21'
---
## 概述

2019 年 10 月 9 日，微软发布 10 月份例行安全更新（Patch Tuesday）。本次更新共包含 **59 个 CVE 漏洞**，其中 **9 个高危**、**49 个中危**。微软表示暂未发现有漏洞被公开利用或研究。360CERT 研判影响面广，建议用户及时安装补丁、开启自动更新。

## 高危漏洞详情

### 脚本引擎远程代码执行漏洞

涉及 VBScript 与 Chakra（Edge/IE JavaScript 引擎）两大脚本引擎，攻击成功可在当前用户权限下远程执行任意代码。

| CVE 编号 | 组件 | 备注 |
|----------|------|------|
| CVE-2019-1060 | VBScript |  |
| CVE-2019-1238 | VBScript |  |
| CVE-2019-1239 | VBScript |  |
| CVE-2019-1307 | Chakra |  |
| CVE-2019-1308 | Chakra |  |

### Azure App Service 远程代码执行漏洞

- **CVE-2019-1372**  
  虽归类为 RCE，实为沙箱逃逸/权限提升（EoP）。攻击者可在系统层级执行代码，突破 App Service 沙箱限制。

### IIS 服务器权限提升漏洞

- **CVE-2019-1465**  
  IIS 缓冲区溢出，攻击成功可获取 SYSTEM 权限，实现沙箱逃逸。

### Windows 10 Mobile 安全特性绕过

- **CVE-2019-1314**  
  Cortana 锁屏绕过，需物理接触设备，可从锁屏界面访问文件系统。

### RDP 客户端远程代码执行漏洞

- **CVE-2019-1333**  
  RDP 客户端漏洞，用户连接恶意 RDP 服务器即可触发，在当前用户权限下执行代码。

### Excel 远程代码执行漏洞

| CVE 编号 | 影响组件 |
|----------|----------|
| CVE-2019-1327 | Microsoft Excel |
| CVE-2019-1331 | Microsoft Excel |

攻击者诱导用户打开恶意 Excel 文档即可在用户权限下执行代码。

## 信息泄漏漏洞（9 个）

| CVE 编号 | 组件 | 影响 |
|----------|------|------|
| CVE-2019-1230 | Hyper-V | 信息泄漏 |
| CVE-2019-1313 | SQL Server Management Studio | 信息泄漏 |
| CVE-2019-1376 | SQL Server Management Studio | 信息泄漏 |
| CVE-2019-1334 | Windows 内核 | 信息泄漏 |
| CVE-2019-1337 | Windows 更新客户端 | 信息泄漏 |
| CVE-2019-1361 | Microsoft Graphics Components | 信息泄漏 |
| CVE-2019-1363 | Windows GDI | 信息泄漏 |
| CVE-2019-1369 | Open Enclave SDK | 信息泄漏 |

攻击者可利用上述漏洞读取内存敏感数据、文件内容或内核地址，辅助后续利用链构建。

## 修复建议

1. **优先使用 360安全卫士 一键更新**（360CERT 推荐）  
2. 保持 **Windows 自动更新开启**，或手动下载官方补丁包安装  
3. 服务器端建议在维护窗口统一部署、验证后再推广全网

### 开启 Windows 自动更新步骤

1. 开始菜单 → 控制面板  
2. 系统和安全 → Windows Update  
3. “启用或禁用自动更新” → 选择 “自动安装更新（推荐）”

## 时间线

- **2019-10-08** 微软官方发布安全公告  
- **2019-10-09** 360CERT 发布预警通告

## 相关资源与交叉引用

- 微软官方：[October 2019 Security Updates](https://portal.msrc.microsoft.com/en-us/security-guidance/releasenotedetail/2019-10-08)  
- 微软官方：[Security Update Guide](https://msrc.microsoft.com/update-guide)  
- Zero Day Initiative：[The October Security Update Review](https://www.zerodayinitiative.com/blog/2019/10/8/the-october-2019-security-update-review)  
- 360CERT 年度漏洞态势分析可参考 [[360-cert-2020-annual-vulnerability-report]]  
- 同期在野利用事件（BlueKeep 等）可参考 [[bluekeep-wild-exploitation-2019]]

## 标签索引

`#Microsoft` `#PatchTuesday` `#2019` `#RCE` `#信息泄漏` `#Azure` `#IIS` `#RDP` `#Excel` `#360CERT`

## 来源

- [360数字安全-201909-202001_224](../sources/360数字安全-201909-202001_224.md)
