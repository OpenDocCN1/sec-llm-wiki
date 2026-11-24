---
title: LNK 快捷方式钓鱼攻击技术详解
description: 详细拆解利用 Windows 快捷方式（.lnk）实施钓鱼攻击的四大核心技巧：图标伪装欺骗、内嵌恶意脚本、超长命令行隐藏载荷、RELATIVE_PATH
  重定向劫持，并给出识别防范要点
category: program-analysis
tags:
- LNK
- 快捷方式
- 钓鱼攻击
- 社会工程学
- Windows安全
- 恶意脚本
- 360安全大脑
date: '2024-01-15'
updated: '2026-11-24'
---

## 概述

Windows 快捷方式（.lnk 文件）因其非可执行文件属性、高隐蔽性及用户惯性信任，成为钓鱼攻击的高利用载体。360安全大脑监测到大量利用 .lnk 文件实施的钓鱼攻击，攻击者结合社会工程学手段，通过图标伪装、脚本内嵌、命令行超长隐藏、RELATIVE_PATH 重定向等四大核心技巧，诱导用户点击执行恶意代码，植入远控木马、窃取隐私数据。

> **核心洞察**：著名黑客凯文·米特尼克在《欺骗的艺术》中指出“人为因素才是安全的软肋”。LNK 钓鱼攻击不依赖复杂漏洞利用，而是精准击中用户“以图标判断文件类型”的认知习惯，技术门槛低、成功率高、变种快。

---

## 技巧一：图标伪装欺骗（表里不一）

### 攻击原理
攻击者将恶意可执行文件（常修改后缀名伪装）与 .lnk 文件置于同一目录，将 .lnk 图标设置为常见文档（.docx）、文件夹、图片（.jpg）等受信图标，并修改文件名进一步伪装。用户双击“文档/文件夹”实则触发 .lnk 指向的恶意程序。

### 典型案例
| 伪装形式 | .lnk 图标/后缀 | 同目录恶意文件 | 实际执行命令示例 |
|----------|----------------|----------------|------------------|
| Word 文档 | .docx / Word 图标 | `svchost.rtf`（实为远控木马） | `cmd /c svchost.rtf` |
| 文件夹 | 文件夹图标 | `photo.jpg`（实为木马） | `cmd /c photo.jpg` |

### 识别要点
1. **右键查看属性 → “目标”栏**：检查目标路径是否指向预期文件，是否包含可疑命令（如 `cmd /c`、绝对路径指向同目录非常规后缀文件）。
2. **观察同目录文件**：是否存在同名但后缀异常、隐藏属性、体积异常的文件。
3. **文件大小异常**：正常 .lnk 仅几 KB，若体积过大（> 100 KB）极可能内嵌脚本或载荷。

### 关联防御
- 启用“显示文件扩展名”及“显示隐藏文件”系统设置
- 部署终端安全产品（如 [[360-security-guard-badusb-protection]] 等）拦截可疑 .lnk 执行行为

---

## 技巧二：内嵌恶意脚本（绵里藏针）

### 攻击原理
利用 .lnk “目标”字段支持命令行参数的特性，将完整恶意脚本（JScript、VBScript、PowerShell 等）直接嵌入 .lnk 文件，无需依赖外部文件。压缩包内仅含单一 .lnk 文件，解压后双击即执行。

### 典型载荷结构
```bat
%windir%\system32\cmd.exe /c <Base64编码/混淆后的恶意脚本>
```
脚本功能通常包括：释放后续载荷、建立持久化、窃取浏览器凭据/系统信息、连接 C2 下发指令。

### 识别要点
1. **文件体积异常大**：内嵌脚本导致 .lnk 体积远超正常范围（正常 1–4 KB，恶意常 > 50 KB 甚至数百 KB）。
2. **“目标”字段极长且含脚本特征**：出现 `eval`、`Execute`、`ActiveXObject`、`WScript.Shell`、`powershell -enc` 等关键字。
3. **图标与文件名不匹配**：如文件名 `Credit Card Back.jpg` 却使用 Word 图标。

### 关联技术
- 脚本混淆与反混淆技术参考 [[aceldr-technical-analysis]] 中的 PE 不落地执行、脚本加载器对抗分析
- 终端检测规则可匹配 .lnk 目标字段中的高危关键字模式

---

## 技巧三：超长命令行隐藏载荷（藏形匿影）

### 攻击原理
Windows 资源管理器“属性 → 目标”仅显示前 260 字符，但命令行最大长度为 4096 字符。攻击者在前 260 字符填充无害/诱饵命令（如启动 `mshta.exe` 无参数），真实恶意载荷置于 260 字符之后，利用环境变量解码、多层编码等手段进一步混淆。

### 典型隐藏流程
1.  前 260 字符：`cmd /v:on /c set "var=...& mshta.exe "`（看似无害）
2.  260 字符后：真实恶意命令（经环境变量展开、Base64 解码后执行 PowerShell/JScript 下载执行远控）
3.  伴随诱饵文档打开（如 `start decoy.pdf`）迷惑用户

### 识别要点
1. **导出完整命令行检查**：使用 `wmic path win32_shortcutfile get target` 或 PowerShell `Get-Item` 读取 `TargetPath` + `Arguments` 完整拼接。
2. **关注环境变量嵌套解码**：如 `set var=...& call %var%` 结构。
3. **沙箱动态执行捕获**：在受控环境运行 .lnk，监控进程树（`cmd → mshta/powershell/wscript → 网络连接/文件释放`）。

### 关联工具
- [[pocsuite3-vulnerability-testing-framework]] 可编写 PoC 批量提取 .lnk 完整命令行
- [[sysmon-event-id-1-process-creation]]（如有该页面）监控命令行超长、高熵参数的进程创建事件

---

## 技巧四：RELATIVE_PATH 重定向劫持（声东击西）

### 攻击原理
.lnk 文件结构中的 `RELATIVE_PATH` 字段（Link Resolution 机制）用于在目标路径失效时尝试相对路径修复。攻击者将 `Target` 指向不存在路径，设置 `RELATIVE_PATH` 为同目录下的恶意脚本（如 `DeviceConfigManager.vbs`）。用户点击 .lnk 时，系统自动解析并执行相对路径下的脚本。

### 文件结构示意
```text
[.lnk 文件]
  Target: C:\NonExistent\fake.exe
  RELATIVE_PATH: .\DeviceConfigManager.vbs
[同目录]
  DeviceConfigManager.vbs  ← 恶意脚本（下载执行木马、窃取信息等）
```

### 识别要点
1. **“目标”指向的文件不存在**：右键属性显示的目标路径在文件系统中找不到。
2. **同目录存在同名/相似名脚本文件**：.vbs、.js、.ps1、.bat 等可执行脚本。
3. **使用专用工具解析 .lnk 结构**：如 `lnkparse`、`LECmd`、`AnalyzeLNK` 提取 `RELATIVE_PATH` 字段对比。

### 关联分析
- 结合 [[internal-network-pivoting-techniques]] 中的横向移动载荷投递场景
- 终端 EDR 需解析 .lnk 完整 ShellLink 结构而非仅读取 `Target` 字段

---

## 综合防范体系

| 防御层面 | 措施 | 说明 |
|----------|------|------|
| **用户意识** | 禁止双击不明来源压缩包内的 .lnk/快捷方式 | 优先在资源管理器中查看文件详情、扩展名、大小 |
| **系统加固** | 开启“显示文件扩展名”“显示隐藏文件” | 降低图标伪装迷惑性 |
|              | 禁用/限制 `cmd.exe`、`wscript.exe`、`mshta.exe`、PowerShell 非交互执行 | 通过 AppLocker、SRP、Windows Defender Application Control |
| **终端检测** | 实时扫描 .lnk 文件：体积阈值、目标字段关键字、RELATIVE_PATH 异常 | 集成至 EDR/AV 引擎 |
|              | 进程创建监控：父进程为 `explorer.exe` 且命令行含超长/高熵参数的 `cmd/powershell/wscript/mshta` | 参考 [[argument-spoofing-edr-evasion]] 对抗思路反向建模检测 |
| **网络层面** | 邮件网关/网盘/IM 文件传输中转扫描 .lnk | 剥离压缩包、解析 .lnk 结构、静态特征匹配 |
| **应急响应** | 发现疑似 .lnk 钓鱼：隔离终端、提取 .lnk 完整结构、溯源同目录载荷、检索相似 IOC | 流程参考 [[security-incident-response-webshell-case-study]] 通用响应框架 |

---

## 交叉引用索引

- [[badusb-hid-attack-arduino-leonardo]] — 物理 HID 攻击与 .lnk 钓鱼同属“利用受信交互接口”的社会工程学范畴
- [[raspberry-pi-zero-w-badusb]] — 树莓派 BadUSB 可模拟键盘自动输入 .lnk 触发命令，形成物理+逻辑组合攻击
- [[360-security-guard-badusb-protection]] — 360 终端防护对 .lnk 恶意行为的查杀能力验证
- [[aceldr-technical-analysis]] — PE 不落地执行、反射加载器技术常作为 .lnk 后续载荷的免杀手段
- [[argument-spoofing-edr-evasion]] — 命令行参数欺骗与超长命令行隐藏载荷在对抗检测上有异曲同工之妙
- [[internal-network-pivoting-techniques]] — 内网横向移动中通过 .lnk 投递载荷的实战案例
- [[security-incident-response-webshell-case-study]] — 通用应急响应流程可复用于 .lnk 钓鱼事件处置
- [[pocsuite3-vulnerability-testing-framework]] — 批量扫描/验证 .lnk 恶意特征的自动化 PoC 编写框架

---

## 附录：.lnk 关键结构字段速查

| 字段 | 偏移/标识 | 安全意义 | 检测建议 |
|------|-----------|----------|----------|
| `TargetIDList` | Shell Item ID List | 目标对象绝对/相对路径 | 解析还原真实目标路径 |
| `LinkInfo` | 本地/网络卷信息 | 卷序列号、路径提示 | 关联卷序列号溯源源机器 |
| `StringData` | Name/RelativePath/WorkingDir/Arguments/IconLocation | **Arguments 超长隐藏载荷、RelativePath 重定向** | 完整提取所有字符串字段 |
| `ExtraData` | Block 结构（Beef0004 等） | 创建时间、图标索引、环境变量块 | 解析 `EnvironmentVariableDataBlock` 发现环境变量利用 |
| `ConsoleData` | 控制台属性 | 窗口大小、颜色等 | 低优先级，辅助画像 |

> **工具推荐**：`LECmd.exe -f <file.lnk> --json`、`AnalyzeLNK.py <file.lnk>`、`lnkparse.py` 均可导出完整结构用于自动化分析。

---

## 更新记录
- 2024-01-15：初版创建，基于 360安全大脑微信公众号归档文章整理四大核心技巧、识别要点、防范体系及交叉引用索引。

## 来源

- [360数字安全-202001-202009_311](../sources/360数字安全-202001-202009_311.md)
