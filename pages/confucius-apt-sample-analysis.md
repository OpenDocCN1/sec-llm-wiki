---
title: Confucius APT组织恶意样本逆向分析与C&C流量特征提取
description: 深度分析Confucius APT组织最新恶意DLL样本，涵盖XOR 0x1D解密、Base64编码、反调试对抗、路径依赖执行、VB宏/PowerShell投递链还原，以及C&C通信协议特征提取（分隔符#$#*、终止符iqaz）全流程实战记录。
category: program-analysis
tags:
- Confucius APT
- 恶意样本分析
- 逆向工程
- C&C流量分析
- XOR解密
- 反调试
- VB宏
- PowerShell
- IDA Pro
- x64dbg
date: 2024-01-15
updated: '2026-11-18'
---

## 概述

本文记录对 **Confucius APT** 组织一枚较新恶意 DLL 样本的完整逆向分析过程，核心目标为提取 C&C 地址与通信流量特征。样本通过 Word 文档携带 VB 宏投递，经 PowerShell 落地执行 DLL，运行时存在路径依赖与反调试机制。分析过程结合静态（IDA Pro）与动态（x64dbg）手段，成功还原 XOR 0x1D 字符串解密、Base64 编码、自定义分隔符 `#$#*` 与终止符 `iqaz` 的 C&C 通信协议。

> **参考情报**：[NSFOCUS 博客 - Confucius APT 巴基斯坦行动分析](http://blog.nsfocus.net/aptconfuciuspakistanibo/)

## 样本基础信息

| 属性 | 值 |
|------|-----|
| 样本类型 | DLL (32位) |
| 导出函数 | `version` |
| 投递载体 | Word 文档 (VB Macro) |
| 落地方式 | PowerShell 脚本写入磁盘并调用 `rundll32.exe` |
| 核心加密 | XOR 0x1D (字符串) + Base64 (流量) |
| C&C 分隔符 | `#$#*` |
| C&C 终止符 | `iqaz` |

## 静态分析：字符串解密与关键特征发现

### XOR 0x1D 字符串加密

样本大量使用 XOR 0x1D 对敏感字符串进行加密保护。在 IDA Pro 中定位解密函数，通过脚本批量解密可还原关键字符串：

```python
# IDA Python 解密示例
def xor_decrypt(data, key=0x1D):
    return ''.join(chr(b ^ key) for b in data)
```

解密后可见以下关键特征：
- **系统环境检测**：获取 Windows 版本、计算机名、DLL 路径
- **C&C 地址**：硬编码在解密字符串中
- **通信协议字段**：`first ping`、`send` 等日志标识

### 代码混淆与反分析技术

样本采用以下混淆手段增加静态分析难度：
- **大量 `mov` 指令填充**：打乱控制流图
- **结构化异常处理 (SEH) 滥用**：利用 `try/except` 分散代码块，干扰反编译器生成伪代码
- **关键逻辑隐藏在异常处理器中**：需动态调试配合日志函数梳理真实流程

> 相关技术参考：[[0w1club-ctf-re-writeup-beginner-challenges]] 中的花指令、反调试对抗分析；[[inceptor-av-edr-evasion-framework]] 中的 OLLVM 控制流平坦化对抗。

## 动态调试：环境搭建与反调试绕过

### 调试命令行配置

由于样本为 DLL，需通过 `rundll32.exe` 加载导出函数 `version` 进行调试：

```bash
"C:\Windows\SysWOW64\rundll32.exe" "C:\Path\To\1.dll",version
```

### 反调试机制识别

静态分析发现样本调用 `IsDebuggerPresent`、`CheckRemoteDebuggerPresent` 等反调试 API。但动态调试时，**异常触发于反调试检查之前**，通过栈回溯定位异常函数，发现其包含**路径字符串替换逻辑** —— 样本执行依赖特定磁盘路径。

### 投递链还原：VB 宏 → PowerShell → DLL 落地

为获取正确启动路径，需还原上游投递链：

1. **Word 文档 VB 宏提取**：使用 `oletools` 或手动提取 VBA 代码
2. **VB 脚本解密**：宏中包含混淆字符串，解密后得到 PowerShell 命令
3. **PowerShell 脚本分析**：负责从远程下载 DLL 至特定目录，并调用 `rundll32.exe` 执行

> 相关技术参考：[[android-sms-trojan-analysis-case-study]] 中的恶意代码投递链溯源；[[threat-attribution-tracing-techniques]] 中的恶意样本沙箱与流量分析方法论。

### 修正调试环境

根据 PowerShell 脚本中的落地路径，在 x64dbg 中设置正确的工作目录与命令行参数，成功绕过路径校验，样本正常运行至网络通信阶段。

## C&C 通信协议逆向与流量特征提取

### 关键函数定位

通过日志函数（样本自带 `log` 功能）梳理逻辑流程：
1. `GetModuleFileName` 获取 DLL 路径
2. `GetComputerName` 获取主机名
3. 构造首包 (`first ping`) 发送至 C&C
4. 进入心跳/指令循环

在 `send` 调用处下断点，捕获发送缓冲区内容。

### 通信协议结构

| 字段 | 说明 | 示例 |
|------|------|------|
| 加密层 | XOR 0x1D + Base64 双层编码 | - |
| 分隔符 | 字段分隔 | `#$#*` |
| 终止符 | 包结束标识 | `iqaz` |
| 字段内容 | 计算机名、用户名、系统版本、进程列表等 | `DESKTOP-ABC#$#*User#$#*Win10#$#*...iqaz` |

### 流量特征提取成果

```
# 网络层特征
目标 IP: <C&C_IP>
目标端口: 80/443 (HTTP/HTTPS)
协议: TCP

# 应用层特征 (解密后)
POST /<path> HTTP/1.1
Host: <C&C_Domain>
Content-Type: application/octet-stream
Body: <Base64(XOR_0x1D(字段1#$#*字段2#$#*...iqaz))>

# IDS/IoC 规则建议
- URL 路径模式匹配
- Body 中固定分隔符 #$#* 与终止符 iqaz
- User-Agent 可能伪造为合法浏览器
- 通信间隔规律性 (心跳包)
```

> 相关技术参考：[[c2-redirectors-malleable-c2-profiles]] 中的 Malleable C2 Profile 流量混淆配置；[[smb-named-pipe-c2-communication]] 中的 SMB Beacon 通信模型；[[cobalt-strike-external-c2-smb-beacon]] 中的 External C2 通信规范。

## 完整攻击链复现图谱

```mermaid
graph LR
    A[Word 文档<br/>VB Macro] -->|解密| B[PowerShell 脚本]
    B -->|下载落地| C[恶意 DLL<br/>特定路径]
    C -->|rundll32.exe| D[导出函数 version]
    D -->|路径校验| E[反调试检查]
    E -->|通过| F[环境信息收集]
    F -->|XOR+Base64| G[C&C 首包 first ping]
    G -->|心跳/指令| H[持久化控制]
```

## 检测与防御建议

### 主机层面
- **路径监控**：关注 `rundll32.exe` 从非常用目录 (如 `%TEMP%`、`%APPDATA%`) 加载 DLL
- **进程命令行审计**：记录 `rundll32.exe` 完整命令行，包含导出函数名 `version`
- **内存扫描**：检测 XOR 0x1D 解密存根、Base64 编码缓冲区、分隔符 `#$#*` 特征串
- **行为基线**：`GetComputerName` + `GetVersionEx` + 网络连接的组合调用

### 网络层面
- **流量特征匹配**：HTTP Body 中 Base64 解码后含 `#$#*` 与 `iqaz`
- **域名/IP 威胁情报**：关联 Confucius APT 历史 C&C 基础设施
- **SSL 检测**：若使用 HTTPS，需部署 SSL 检查或端点 EDR 捕获明文

### 邮件/文档层面
- **宏检测**：拦截包含 `AutoOpen`/`Document_Open` 且执行 PowerShell 的 Word 文档
- **沙箱动态执行**：提取宏 -> 解密 PowerShell -> 模拟下载 -> 行为分析

## 工具与脚本复用清单

| 阶段 | 工具/脚本 | 用途 |
|------|-----------|------|
| 静态分析 | IDA Pro + IDAPython | 字符串解密、控制流梳理、交叉引用分析 |
| 动态调试 | x64dbg | 断点下设、内存dump、寄存器/栈回溯 |
| 宏提取 | `olevba` / `oletools` | Word 文档 VBA 宏提取与解混淆 |
| 网络抓包 | Wireshark | C&C 通信流量捕获与协议还原 |
| 流量复现 | Python (requests/pyCrypto) | 构造符合协议的心跳包/指令包 |

## 关联知识页面

- [[threat-attribution-tracing-techniques]] - 威胁溯源与恶意样本分析方法论
- [[inceptor-av-edr-evasion-framework]] - 免杀框架对抗技术 (OLLVM、反调试、内存规避)
- [[c2-redirectors-malleable-c2-profiles]] - C2 基础设施隐匿与流量混淆
- [[pe-manual-mapping-loader-implementation]] - PE 手动映射与内存加载技术
- [[android-sms-trojan-analysis-case-study]] - 移动端恶意样本投递链与 C2 溯源实战
- [[aceldr-technical-analysis]] - PE 不落地执行技术 (反射式加载、进程镂空)
- [[memory-scanning-tools-evasion-techniques]] - 内存扫描检测原理与 UDRL 规避实现

## 总结

本次分析完整复现了 Confucius APT 样本从**文档投递**到**DLL 执行**、再到**C&C 通信**的全链路。核心突破点在于：
1. 通过 **日志函数** 穿透混淆还原逻辑主干
2. **栈回溯** 定位路径依赖异常，倒推投递链修正调试环境
3. **动态捕获发送缓冲区** 结合静态解密算法，提取应用层协议特征

提取的 IoC (分隔符 `#$#*`、终止符 `iqaz`、XOR 0x1D、Base64 双层编码) 可直接用于流量检测规则编写与威胁狩猎。后续可结合 [[c2-redirectors-malleable-c2-profiles]] 中的重定向器部署与 [[memory-scanning-tools-evasion-techniques]] 中的内存规避技术，进一步研究该组织基础设施演进与对抗升级趋势。

## 来源

- [3072-201906-202301_01](../sources/3072-201906-202301_01.md)
