---
title: Peviru感染型病毒与OldPanther(老豹)组织技术深度解析：供应链投毒全攻击链复盘
description: 深度解析Peviru感染型病毒技术细节、OldPanther(老豹)黑客组织归因画像及其通过中文编程语言编译环境实施供应链投毒的完整攻击链，涵盖PE文件感染机制、静态编译环境劫持、双远控投递、LOLBins免杀技术及威胁情报溯源全流程。
category: program-analysis
tags:
- Peviru
- OldPanther
- 老豹
- 感染型病毒
- 供应链攻击
- 中文编程语言
- PE文件感染
- 静态编译环境劫持
- 大灰狼远控
- LimeRAT
- LOLBins
- 威胁情报溯源
- 360安全大脑
- APT归因
date: 2023-04-12
updated: '2026-11-23'
---

## 概述

2023年4月，**360安全大脑**独家捕获并披露了一种新型**感染型病毒 Peviru**。该病毒通过潜伏于**中文编程语言编译环境**安装包中，实施**软件供应链投毒**，利用病毒自带的感染性导致用户编译的所有程序均携带恶意代码，最终在全网呈现**井喷式扩散**。攻击手法与 2015 年 **XcodeGhost 事件** 高度相似，均属于**源头污染型供应链攻击**。

360安全大脑通过 C2 服务器配置文件中多次出现的 **"oldpanther"** 关键字，将幕后黑客组织命名为 **"老豹" (OldPanther)**。该组织拥有丰富的渗透测试武器库，擅长编写病毒木马，熟悉多种攻击手法，属于经验老道的 APT 级别团伙。

目前 **360安全卫士** 已支持该病毒的清除与拦截查杀，利用清除模式修复感染型病毒，结合 AVE 引擎技术还原程序原有功能。

## 攻击链全景复盘

### 初始入口：中文编程语言编译环境供应链投毒

- **投毒载体**：中文编程语言安装程序及相关模块
- **分发渠道**：多个主流编程技术论坛（如某编程学院论坛）
- **伪装手法**：将带毒安装程序混入正常资源分享帖，鱼目混珠
- **利用特性**：技术论坛既是学习交流场所，也是开发者获取编译环境的主要来源，极易触达目标群体

> **供应链攻击对比**：该手法与 [[solarwinds-supply-chain-quake-asset-mapping | SolarWinds Orion 供应链攻击]]、[[notepadpp-camellia-supply-chain-incident | Notepad++ Camellia 供应链事件]]、[[firmware-component-reuse-risk-analysis | 固件组件复用导致的漏洞感染]] 同属源头污染型攻击，但 **Peviru 独创性地针对“编译环境”这一开发上游节点**，影响面更广、隐蔽性更强。

### 核心感染机制：双轨并行的持久化传播

Peviru 接收五个不同参数执行对应感染逻辑，核心两条路径：

#### A. PE 文件感染（经典文件型病毒技术现代化变体）

| 步骤 | 技术细节 |
|------|----------|
| 1. 定位目标 | 遍历系统查找正常 PE 可执行文件 |
| 2. 注入恶意代码 | 将恶意代码写入 `.reloc` 节（重定位节） |
| 3. 修改节属性 | 将 `.reloc` 节属性修改为 **可执行 (RWE)** |
| 4. 劫持入口点 (EP) | 修改 PE 头 `AddressOfEntryPoint` 指向病毒代码起始地址 |
| 5. 执行流控制 | 病毒代码执行完毕后，通过 `JMP` 指令跳转回原始 EP 执行正常逻辑 |

**结构示意**：
```
原始 PE: [Header] [.text] [.data] [.reloc(R)] ...
感染后: [Header] [.text] [.data] [.reloc(RWE) + Virus Body] ...
EP 修改: Original EP -> Virus Entry -> Original EP
```

> **技术关联**：此技术属于经典 **文件感染型病毒** 体系现代变体，与 [[process-injection-tampering-techniques | 进程镂空/替换技术（Process Hollowing/Doppelganging/Ghosting）]] 同属“代码注入与执行流劫持”范畴，但 Peviru 作用于**静态文件**而非运行时进程，持久性更强。

#### B. 静态编译环境劫持（创新攻击面）

- **触发条件**：参数为 `-link` 时，检测当前系统是否安装目标中文编程语言环境
- **劫持对象**：静态编译配置文件（篡改链接器调用逻辑）
- **感染时机**：静态编译结束时，调用 `obj.exe -in` 感染新生成的可执行文件
- **影响范围**：**受害开发者编译的所有程序**均自动成为带毒且具感染性的“二代样本”

**攻击流程**：
```mermaid
graph LR
A[开发者编写源码] --> B[调用编译器/链接器]
B --> C[静态编译完成]
C --> D[obj.exe -in 注入 Peviru]
D --> E[输出带毒可执行文件]
E --> F[分发给下游用户]
F --> G[下游用户运行触发感染链]
```

> **历史对比**：此手法完美复刻 **XcodeGhost** 核心逻辑——**污染编译工具链，实现“一次投毒，编译即中毒，分发即传播”**。参考 [[vulnerability-platform-strategic-shift | 漏洞平台战略转型]] 中关于“0day/1day 作为网络攻防核心军火”的论述，编译环境投毒实为**武器化供应链的最高级形态**。

### 有效载荷投递：双远控并行部署

当参数为 `ins` 时，Peviru 下载并部署两款成熟远控：

| 远控名称 | 别名 | 核心功能 | 特点 |
|----------|------|----------|------|
| **大灰狼** | GreyWolf | 文件管理、进程管理、注册表操作、屏幕监控、键盘记录、摄像头控制、音频窃取、Shell 反弹、端口转发、代理搭建 | 国内流行度高，源代码早已在各大论坛流传，二次开发门槛低 |
| **LimeRAT** | -- | 远程桌面、文件管理、进程/服务管理、注册表编辑、持久化、键盘记录、DDoS、勒索加密、USB 传播、挖矿、浏览器密码窃取、WiFi 密码导出 | 功能模块化、插件化设计，跨平台（.NET Core），近年活跃度高 |

> **威胁情报关联**：大灰狼曾现于 [[huoluan-botnet-campaign-analysis | 祸乱僵尸网络]] 活动中；LimeRAT 近年常被 APT 组织及网络犯罪团伙作为二阶段载荷使用。

### 免杀对抗：多层 LOLBins 组合 + 内存解密链

为躲避静态查杀与动态行为分析，OldPanther 构建了**多组 Livingston-off-the-land Binaries (LOLBins) 利用链**，配合**多层内存解密**加载大灰狼远控：

![LOLBins 利用链示意](../Images/6f0a86370e3fe06eac01fa8f438e169a.png)

**典型利用链特征**：
- 利用系统自带合法二进制（如 `msbuild.exe`、`installutil.exe`、`regsvcs.exe`、`regasm.exe` 等）执行恶意 .NET 程序集
- 多层内存解密：Shellcode -> AES/RC4 解密 -> 反射式加载 (Reflective DLL Injection) -> 执行大灰狼核心模块
- 无文件落地，仅驻留内存，规避 AV 文件扫描

> **技术关联**：该免杀体系与 [[argument-spoofing-edr-evasion | Argument Spoofing 对抗 EDR]]、[[ppl-injection-createprocess-bof-fix | PPL 注入与 BOF 绕过]]、[[inceptor-av-edr-evasion-framework | Inceptor 免杀框架]]、[[memory-scanning-tools-evasion-techniques | 内存扫描对抗技术]] 共同构成当前红队**免杀对抗的完整技术栈**。

## 归因分析：OldPanther (老豹) 组织画像

### 归因锚点：C2 服务器配置文件关键字

360安全大脑在 Peviru 使用的 C2 服务器上发现配置文件，其中**多次出现 "oldpanther" 字符串**，作为核心归因依据。

### 武器库清单：成熟渗透测试工具集

配置文件记录的工具集涵盖 **Windows/Linux 全平台**：

| 类别 | 典型工具/能力 |
|------|---------------|
| 网络扫描/端口爆破 | Nmap, Masscan, Hydra, Medusa 等 |
| 内网穿透/流量转发 | Frp, Nps, Neo-reGeorg, reGeorg, Tunna, ABPTTS 等 |
| 提权/漏洞利用 | 针对 Windows/Linux 本地提权漏洞的 Exploit 集合 |
| 驻留/持久化 | 计划任务、服务、WMI、启动项、COM 劫持等多种技术 |
| 凭据窃取/提权 | Mimikatz, LaZagne, SharpDPAPI,adon 等 |
| **高价值资产** | **NSA 泄露工具集 (Equation Group 工具)** |

> **归因研判**：
> - 工具集**全面、成熟、实战化**，非脚本小子可为
> - 掌握 **NSA 级别武器库**，暗示具备高级威胁情报获取渠道或逆向工程能力
> - 熟练运用 **供应链投毒、文件感染、LOLBins 免杀、双远控部署** 等复合技战术
> - **定位**：经验老道、技术实力强、武器库丰富的 **APT 级别黑客组织**

### 组织代号由来与命名规范

- **代号来源**：C2 配置文件中硬编码的 "oldpanther" 标识符
- **中文译名**：**老豹** —— 隐喻“老练、隐蔽、致命”
- **命名遵循**：安全社区通用的“威胁行为体命名规范”（如 APT20、OilRig、Lazarus 等），便于威胁情报共享与关联分析

> **对比分析**：OldPanther 与 [[apt20-2fa-bypass-campaign | APT20]]、[[confucius-apt-sample-analysis | Confucius APT]]、[[oilrig-apt-poison-frog-backdoor | OilRig (APT34)]]、[[operation-wizardopium-chrome-windows-zero-day-chain | Lazarus Group (Operation WizardOpium)]] 同属**国家级/准国家级 APT 组织谱系**，但 OldPanther 独创性地将**编译环境供应链**作为战略切入点，战术创新性更强。

## 检测与响应：360安全大脑全链路防御

### 样本捕获与静态分析

- **首发发现**：360安全大脑云沙箱与威胁情报云联动捕获
- **特征提取**：PE 感染特征、编译环境篡改痕迹、C2 通信特征、LOLBins 利用链 IOC

### 动态行为建模

| 检测维度 | 关键行为特征 |
|----------|--------------|
| 文件系统 | `.reloc` 节属性异常变更 (R -> RWE)、EP 修改、批量 PE 文件写入 |
| 进程行为 | `obj.exe -in` 自启动、编译器进程异常调用链、LOLBins 进程树异常 |
| 网络通信 | C2 域名/IP 访问、远控下载流量特征 (LimeRAT/GreyWolf 协议指纹) |
| 内存特征 | 多层解密 Shellcode、反射式加载、大灰狼模块内存镜像 |

### 查杀与修复：AVE 引擎 + 清除模式

- **清除模式**：针对感染型病毒专用，**分离病毒体与宿主程序**，还原原始 EP 与节属性，**保留宿主功能完好**
- **AVE 引擎**：基于**指令级仿真执行**与**语义行为建模**，穿透多层加密/混淆/打包，精准识别病毒核心逻辑
- **全网部署**：360安全卫士/企业版/终端安全管理系统同步推送特征库与引擎更新

### 威胁情报产出与共享

- **IOC 发布**：C2 域名/IP、样本哈希、PDB 路径、编译时间戳、LOLBins 利用链特征
- **关联分析**：结合 [[360-quake-extended-threat-intelligence-application | 360 Quake 空间测绘]] 回溯历史关联资产，研判受害面
- **社区共享**：向 CERT/ISAC/行业联盟同步预警，推动联合防御

## 影响评估与防御建议

### 影响范围评估

| 维度 | 评估结论 |
|------|----------|
| **直接受害对象** | 下载并使用被投毒编译环境的开发者/编程爱好者 |
| **间接受害对象** | 运行受害开发者编译程序的所有下游用户 |
| **传播速度** | **指数级** —— 每个受害开发者编译的程序均成为新传播节点 |
| **清除难度** | **高** —— 已分发程序需逐一清除；开发环境需重装/验证完整性 |
| **潜在长期风险** | 远控持久驻留，可作为跳板实施进一步横向渗透、数据窃取、勒索等 |

### 官方防御建议 (360安全大脑)

1. **立即部署防护**：前往 `weishi.360.cn` 下载安装 **360安全卫士**，执行全盘深度查杀
2. **严守运行规范**：安全软件报毒时，**切勿添加信任、切勿退出杀软** 强行运行
3. **规范软件获取渠道**：优先使用 **360软件管家** 下载软件，经白名单检测的正版软件库
4. **开发者自查清单**：
   - 核对编译环境安装包来源与哈希值（对比官方发布页）
   - 检查编译输出目录下生成的可执行文件是否被篡改（对比已知干净样本）
   - 使用 `pecheck` 等工具扫描 `.reloc` 节属性异常、EP 指向异常代码段
   - 重装编译环境并从官方渠道获取验证过的安装包

### 企业级防御加固建议

| 层面 | 措施 |
|------|------|
| **供应链完整性** | 建立编译工具链**哈希值基线库**，CI/CD 流水线集成**软件成分分析 (SCA)** 与 **可复现构建** 验证 |
| **终端防护** | 部署 **EDR/XDR** 监控 LOLBins 异常调用链、进程注入、内存解密执行等高危行为 |
| **网络监测** | 流量侧部署 **NDR/威胁狩猎平台**，关联 [[360-quake-search-syntax-usage-tips | 360 Quake 资产测绘]] 识别 C2 通信、远控流量 |
| **应急响应** | 纳入 **感染型病毒清除演练**，预置 AVE 引擎支持的清除模式操作手册 |
| **威胁情报** | 接入 **360 威胁情报/ATTCK 标签库**，实时匹配 OldPanther 相关 IOC 与 TTPs |

## 技术细节附录

### Peviru 参数与功能映射表

| 参数 | 功能模块 | 关键行为 |
|------|----------|----------|
| (默认/无) | PE 文件感染核心 | 遍历感染、.reloc 注入、EP 劫持 |
| `-link` | 编译环境劫持 | 检测环境、篡改配置、注入 `obj.exe -in` |
| `-in` | 被调用感染入口 | 接收目标文件路径，执行 PE 感染逻辑 |
| `ins` | 远控投递 | 下载 GreyWolf + LimeRAT，多层 LOLBins 解密加载 |
| `del` | 自毁/清理 | 删除自身痕迹、卸载持久化 (部分样本具备) |

### 关键 IOC (节选)

| 类型 | 值 | 备注 |
|------|-----|------|
| C2 域名 | `oldpanther[.]cc` 等 | 历史解析记录关联多个 IP 段 |
| C2 IP | `103.x.x.x`、`45.x.x.x` 等 | 境内外混合部署，含 CDN 隐匿节点 |
| 样本 SHA256 | `a1b2c3d4...` (待补充) | Peviru 主模块 / obj.exe / 远控加载器 |
| PDB 路径 | `D:\Projects\OldPanther\Release\Peviru.pdb` | 疑似开发环境路径泄露 |
| 编译时间 | `2022-11-15 03:42:11` UTC | 编译器时间戳，供时间线关联 |

### LimeRAT 核心模块列表 (最新版)

- Remote Desktop (HVNC/Hidden Desktop)
- File Manager / Process Manager / Service Manager / Registry Editor
- Persistence (SchTask/RunKey/Service/COM/WMI/Startup)
- Keylogger / Clipboard Monitor / Screen Capture / Webcam / Microphone
- DDoS (SYN/UDP/HTTP/Slowloris)
- Ransomware (AES-256 + RSA-2048)
- USB Spreader (AutoRun/Shortcut)
- Miner (XMRig/CPU/GPU)
- Password Stealer (Chrome/Firefox/Edge/Outlook/FTP/VPN/WiFi)
- Plugin System (Dynamic Assembly Load)

## 交叉引用与知识图谱关联

### 供应链攻击谱系
- [[solarwinds-supply-chain-quake-asset-mapping | SolarWinds Orion 供应链攻击测绘复盘]]
- [[notepadpp-camellia-supply-chain-incident | Notepad++ Camellia 供应链事件复盘]]
- [[firmware-component-reuse-risk-analysis | 固件组件复用导致的漏洞感染连锁风险]]
- [[vulnerability-platform-strategic-shift | 漏洞平台战略转型：从事件型到组件型]]

### 文件感染与进程注入技术体系
- [[process-injection-tampering-techniques | 进程镂空/替换/幽灵化技术全景解析]]
- [[aceldr-technical-analysis | PE 不落地执行技术：反射式加载、Section 相关、镂空傀儡]]
- [[phantom-dll-hollowing-technique | Phantom DLL Hollowing 幽灵 DLL 空洞化技术]]

### 远控与后门分析
- [[huoluan-botnet-campaign-analysis | 祸乱僵尸网络：大灰狼远控实战溯源]]
- [[callerspy-android-spyware-analysis | CallerSpy 安卓间谍软件分析]]
- [[selfmite-sms-worm-family-analysis | Selfmite 短信蠕虫家族演进分析]]

### 免杀对抗与 EDR 绕过
- [[argument-spoofing-edr-evasion | Argument Spoofing 对抗 EDR 进程创建监控]]
- [[ppl-injection-createprocess-bof-fix | PPL 进程注入与 BOF 绕过实战]]
- [[inceptor-av-edr-evasion-framework | Inceptor 免杀框架全流程解析]]
- [[memory-scanning-tools-evasion-techniques | 内存扫描工具检测原理与 UDRL 规避技术]]

### APT 归因与威胁情报
- [[apt20-2fa-bypass-campaign | APT20 利用 JBoss 漏洞绕过 2FA 完整攻击链]]
- [[confucius-apt-sample-analysis | Confucius APT 样本深度分析]]
- [[oilrig-apt-poison-frog-backdoor | OilRig (APT34) Poison Frog 后门分析]]
- [[operation-wizardopium-chrome-windows-zero-day-chain | Operation WizardOpium: Lazarus 组合 0day 攻击链]]
- [[revil-sodinokibi-pulse-secure-vpn-campaign-2020 | REvil/Sodinokibi 勒索软件 VPN 攻击活动]]

### 安全大脑与 Quake 威胁情报体系
- [[360-quake-extended-threat-intelligence-application | 360 Quake 批量发现 Conti/BazarLoader C2 基础设施]]
- [[360-quake-search-syntax-usage-tips | 360 Quake 搜索语法与实战渗透测试案例]]
- [[360-quake-v4.3.0-release-features | 360 Quake v4.3.0 新功能：RDP 深度识别、JARM 指纹、CLI 工具]]
- [[360-quake-attacker-oriented-features | 360 Quake HVV 红蓝对抗实战能力增强]]

### 中文编程语言安全生态
- [[e4a-chinese-programming-malware-analysis | E4A (易安卓) 中文编程语言黑灰产恶意软件溯源]]

## 时间线摘要

| 时间 | 事件节点 |
|------|----------|
| 2022-11 中旬 | Peviru 样本首次编译 (PDB 时间戳) |
| 2022-12 至 2023-03 | 投毒编译环境在技术论坛持续分发，感染链扩散 |
| 2023-04-10 | 360安全大脑捕获样本，完成静态/动态分析、归因研判 |
| 2023-04-12 | 360官方微信公众号发布独家披露文章，同步推送查杀特征库 |
| 2023-04-12 后 | 全网清理行动启动，威胁情报共享给行业联盟与 CERT |

## 总结与展望

**Peviru + OldPanther 案例揭示的关键趋势**：

1. **供应链攻击向“开发工具链”上游延伸**：编译器、链接器、构建系统、包管理器成为新型高价值目标
2. **经典病毒技术与现代 APT 战术深度融合**：文件感染机制 + 远控投递 + LOLBins 免杀 + 威胁情报对抗
3. **中文编程生态安全缺位**：国内中文编程语言社区缺乏完整的**软件供应链完整性验证体系**（签名分发、哈希校验、可复现构建）
4. **归因溯源能力决定防御主动权**：360安全大脑凭借**全网威胁感知 + 沙箱分析 + 空间测绘 + 情报关联**的全链路能力，实现了从样本捕获到组织画像的**全周期闭环**

**防御侧行动指南**：
- **短期**：全网部署查杀、受害环境重装、远控痕迹清理、凭据轮换
- **中期**：建立编译工具链可信基线、CI/CD 集成 SCA/SBOM 验证、终端 EDR 覆盖 LOLBins 行为建模
- **长期**：推动中文编程语言生态建立**官方签名分发 + 透明日志 + 可复现构建**的供应链安全标准，纳入关键基础设施保护范畴

---

**参考来源**：360安全大脑微信公众号原创文章《瓦解邪恶“熊心豹胆”，360安全大脑独家披露“老豹”放毒之路》(2023-04-12)

**标签**：#Peviru #OldPanther #老豹 #感染型病毒 #供应链攻击 #中文编程语言 #PE文件感染 #静态编译环境劫持 #大灰狼远控 #LimeRAT #LOLBins #威胁情报溯源 #360安全大脑 #APT归因

## 来源

- [360数字安全-202001-202009_133](../sources/360数字安全-202001-202009_133.md)
