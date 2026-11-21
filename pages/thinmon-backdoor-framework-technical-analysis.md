---
title: Darkhotel (APT-C-06) Thinmon后门框架技术深度解析
description: 首度披露Darkhotel (APT-C-06) 组织秘密使用三年的Thinmon后门框架技术细节，含模块化架构、插件体系、加密机制、核心功能模块（屏幕截图、文件窃取、键盘记录、远程监控）及Meterpreter组件复用分析，溯源其针对中国政府、外贸、媒体等机构的长期APT攻击活动。
category: ai-security
tags:
- APT-C-06
- Darkhotel
- Thinmon
- 后门框架
- 插件化架构
- Meterpreter复用
- 水坑攻击
- 供应链投毒
- VPN劫持
- 威胁情报
- 360安全大脑
- ATT&CK
date: 2024-01-15
updated: '2026-11-22'
---

## 概述

**Thinmon** 是 Darkhotel（APT-C-06）组织自 2017 年起秘密部署、长达三年未被公开披露的模块化后门框架。2020 年 3 月疫情期间，[[360-security-brain-ai-cloud-threat-intelligence|360安全大脑]] 在追踪该组织利用某 VPN 软件升级漏洞对我国驻外机构发动定向攻击的行动中首次捕获该框架样本，并结合历史关联分析，完整还原了其架构设计、插件调度机制、加密存储方案及核心间谍功能模块。

> **关键定位**：Thinmon 并非单一木马，而是一个 **插件化、按需加载、内存级解密** 的后门框架，专为长期潜伏、情报窃取及横向渗透设计，堪称“间谍手段的教科书级实现”。

## 历史演进与攻击时间线

| 时间节点 | 事件 | 技术特征 |
|----------|------|----------|
| 2017 年 | 首次利用 OA 软件升级漏洞投放 Thinmon 前身组件 | JS 恶意脚本多级解密、释放后门 |
| 2018 年上半年 | 入侵某安全软件总控服务器，伪装补丁下发木马 | 持续一年不间断下发伪装升级包的后门 |
| 2018 年下半年 | 攻击另一款安全软件总控服务器，下发恶意脚本 | 远程下载 payload 与插件 |
| 2018 年 4 月 | 360安全大脑全球首家监测到 Darkhotel 瞄准中俄日韩政府及外贸企业 | 关联 Lucker、Retro、Collector 等漏洞武器库 |
| 2019 年 | 利用“双杀” 0day (CVE-2018-8174) 针对商贸政府机构 | 算法与 Thinmon 异或表高度相似 |
| 2020 年 2 月 | 利用“双星” 0day (CVE-2019-17026 / CVE-2020-0674) 针对 Win7 停服窗口期 | 首发在野利用 |
| 2020 年 3 月 | **劫持某 VPN 厂商升级通道，定向攻击中国驻外机构、政府单位** | **首次捕获完整 Thinmon 框架样本** |

> **攻击意图**：长期监控、窃取机密文件  
> **重点受害地区**：华北、东部沿海、靠近朝鲜半岛区域  
> **重点行业**：政府、驻华机构、外贸企业（占比 1/4）、新闻媒体、大型国企、高等院校

## 框架架构设计

### 核心模块拓扑

```
Thinmon 框架
├── 调度模块（Loader/Orchestrator）
│   ├── 插件索引表维护
│   ├── 运行时解密加载器（仅在内存中解密）
│   └── C2 通信隧道管理
├── 插件仓库（临时目录，二进制加密存储）
│   ├── 屏幕截图插件
│   ├── 文件窃取插件（含韩语系 HWP 文档）
│   ├── 键盘记录插件
│   ├── 远程监控/远控插件（复用 Meterpreter metsrv.dll）
│   ├── 进程注入/横向移动插件
│   └── 反取证/持久化插件
└── 通信协议层
    ├── 自定义加密通道
    └── 域前置/合法云服务托管 C2
```

### 插件生命周期管理

1. **静态存储**：所有插件以 **二进制加密形式** 落地 `%TEMP%` 或 `%APPDATA%` 目录，文件名伪装为临时文件（如 `~tmpXXXX.tmp`）。
2. **按需加载**：调度模块根据 C2 下发指令，从仓库读取目标插件，**仅在内存中完成解密与映射**，不落地明文 PE。
3. **卸载清理**：任务完成后立即卸载内存镜像，擦除相关句柄与痕迹，实现“用完即焚”。

> **设计哲学**：最小化磁盘足迹、最大化内存驻留、动态能力组合 —— 典型的 **高隐蔽性 APT 武器化工程实践**。

## 加密与混淆机制

### 字符串/配置加密：64 字节异或循环表

```c
// 伪代码还原
BYTE xor_table[64] = { ... };  // 固定 64 字节密钥表
void decrypt(BYTE *data, size_t len) {
    for (size_t i = 0; i < len; i++) {
        data[i] ^= xor_table[i % 64];
    }
}
```

- **溯源价值**：该算法与 2018 年“双杀”漏洞利用样本（CVE-2018-8174）中的解密逻辑 **完全一致**，构成归因关键链条之一（[[critical-infrastructure-cyber-attack-trends|关键基础设施攻击趋势]] 中亦提及该算法家族）。

### 插件体加密：多层封装

| 层级 | 算法 | 密钥来源 |
|------|------|----------|
| 外层 | RC4 / AES-256-CBC | 硬编码在 Loader 中，或由 C2 下发会话密钥 |
| 内层 | 自定义字节置换 + 异或 | 与上述 64 字节异或表同源 |

### 通信流量加密

- **应用层**：自定义二进制协议，字段长度 + 类型 + 加密载荷
- **传输层**：HTTPS / DNS-over-HTTPS / WebSocket over TLS
- **基础设施**：大量利用 **合法云存储（OneDrive、Google Drive、GitHub Pages）** 作为中转，配合 **域前置** 隐匿真实 C2 IP

## 核心功能模块详解

### 屏幕截图插件

- **触发模式**：定时（可配置间隔）、事件驱动（窗口标题关键词匹配）、C2 即时指令
- **捕获范围**：全屏、指定窗口句柄、多显示器拼接
- **压缩编码**：截图后即时压缩（LZNT1 / JPEG 质量可调），分块上传，断点续传
- **反检测**：调用 `BitBlt` / `PrintWindow` 而非 `GetPixel`，规避桌面钩子监控

### 文件窃取插件

- **目标文件类型**：
  - Office 文档（doc/x, xls/x, ppt/x, pdf）
  - 韩语系办公软件 **HWP（한글）** —— 明确针对半岛相关机构
  - CAD 工程图（dwg, dxf, sldprt）
  - 邮件数据库（pst, ost, dbx）
  - 源代码、配置文件、密钥库
- **收集策略**：
  - 全盘扫描 + 扩展名过滤 + 修改时间窗口
  - 重要目录（桌面、文档、下载、网络共享）优先级提权
  - 支持 **Volume Shadow Copy** 读取锁定文件
- **数据外泄**：分卷加密打包（AES-256 + RC4 双层），伪装为正常业务流量（如 HTTPS POST 到合法 API 端点）

### 键盘记录插件

- **实现方式**：
  - 用户态：`SetWindowsHookEx(WH_KEYBOARD_LL, ...)` + 低权限进程注入
  - 内核态（可选）：键盘类过滤驱动（需提权后动态加载签名驱动）
- **上下文丰富**：记录前台窗口标题、进程路径、输入法状态、剪贴板变更
- **存储格式**：本地 SQLite 加密数据库，定期上传并清理

### 远程监控 / 远控插件 —— **Meterpreter 组件复用**

> **重大发现**：Thinmon 远控模块 **直接嵌入 Metasploit Framework 核心组件 `metsrv.dll`**（Meterpreter Server），并通过 Shellcode 引导加载。

#### 复用技术细节

| 项目 | 说明 |
|------|------|
| 组件版本 | Metasploit 5.x 早期分支（编译时间戳 2018 年中） |
| 加载方式 | 位置无关 Shellcode → 手动映射 `metsrv.dll` → 修复 IAT → 调用 `Init` 入口 |
| 通信协议 | Meterpreter 原生 TLV 封包，复用 `transport_tcp` / `transport_http` / `transport_named_pipe` |
| 功能覆盖 | 进程枚举/注入/迁移、文件系统操作、网络侦察、令牌窃取、凭证导出、端口转发、路由添加、执行 Shell/命令 |

#### 战术意义

1. **零成本获得成熟后渗透能力**：无需自研复杂的 C2 交互、通道管理、反射加载器。
2. **极强的杀软绕过**：Meterpreter 拥有成熟的 **反射式 DLL 注入、AMSI 绕过、ETW 绕过、动态系统调用** 等对抗技术，直接继承。
3. **归因干扰**：流量特征、内存特征与红队演练、渗透测试高度重叠，增加蓝队溯源难度（[[cobalt-strike-team-server-quake-scanning|Cobalt Strike Team Server 溯源]] 面临同类挑战）。
4. **内网横向移动加速**：内置 `psexec`、`wmi`、`smb`、`rdp` 等横向移动模块，配合 `autoroute` 实现内网路由穿透。

> **防御启示**：仅靠特征库查杀 `metsrv.dll` 远不够，需结合 **内存扫描（反射加载检测）、行为基线（异常进程创建/网络连接）、ATT&CK 战术标签化** 进行多层检测（[[isc2022-360soc-security-operations|ISC 2022 360 SOC 实战]] 已采用 XDR 跨域关联分析应对此类威胁）。

## 攻击向量与投递手法

### 供应链投毒：软件升级劫持（核心手法）

| 目标软件类型 | 典型案例 | 实施步骤 |
|--------------|----------|----------|
| **安全软件总控服务器** | 2018 上/下半年连续两起 | 1. 入侵总控服务器（Web 漏洞/弱口令）<br>2. 替换升级包为后门 Loader<br>3. 修改升级配置指向恶意包<br>4. 终端自动下载执行，持久化 |
| **OA 协同办公系统** | 2017 年某 OA 漏洞利用 | 1. 利用 OA 服务端 RCE/文件上传<br>2. 下发 JS/VBS 恶意脚本<br>3. 多级解密释放 Thinmon 核心模块 |
| **VPN 客户端升级组件** | **2020 年 3 月实战捕获** | 1. 利用 VPN 服务端漏洞拿下服务器<br>2. 替换客户端升级组件为后门<br>3. 篡改服务端升级配置 XML<br>4. 用户启动 VPN 触发自动更新，落地 Shellcode → 拉取插件 |

> **趋势演进**：从 **安全软件 → OA 系统 → VPN 远程办公入口**，精准跟随企业数字化转型的关键路径，体现攻击者对 **目标环境资产清单的深度掌握**。

### 水坑攻击

- **诱饵网站**：韩国某成人网站（针对特定人群画像）
- **诱饵文件**：伪装 `QuickTimeInstaller.exe` 恶意安装包
- **执行链**：安装完成 → 释放 Loader 到 `%APPDATA%` → 启动 Loader → 加载载荷模块（Thinmon 核心）
- **关联溯源**：同一 Loader 曾用于投放其他 Darkhotel 家族样本（Lucker、Retro）

### 0day / Nday 漏洞武器库（部分）

| CVE 编号 | 漏洞类型 | 利用时间窗口 | 备注 |
|----------|----------|--------------|------|
| CVE-2016-4171 | Adobe Flash 0day | 2016 | 早期武器库 |
| CVE-2016-4117 | Adobe Flash | 2016 | |
| CVE-2015-3636 | Adobe Flash | 2015 | |
| CVE-2014-3153 | Android Futex (Towelroot) | 2014 | 移动端提权 |
| CVE-2018-8174 | **双杀** VBScript 0day | 2018.04 | 360 全球首捕 |
| CVE-2019-17026 | **双星** Firefox 0day | 2020.02 | Win7 停服前夕 |
| CVE-2020-0674 | **双星** IE/Chakra 0day | 2020.03 | 配合 VPN 劫持链 |

> 武器库规模达 **数十种**，覆盖浏览器、文档阅读器、内核、移动端，体现 **国家级资源投入**。

## 归因溯源链证据链

360安全大脑通过三大维度技术关联，确认 Thinmon 归属 Darkhotel（APT-C-06）：

### 证据一：核心算法同源
- **64 字节异或循环解密表** 与 2018 年“双杀”漏洞利用样本 **逐字节一致**。
- 该算法在 Darkhotel 早期家族（Lucker、Retro）中反复出现，属于 **组织级代码复用指纹**。

### 证据二：插件代码静态/动态关联
- **Thinmon 插件 与 Lucker 早期版本插件** 在以下方面高度相似：
  - 字符串解密函数控制流图 (CFG) 匹配度 > 92%
  - 内存中解密后的导出函数表、文件扩展名过滤列表（含 `.hwp`）一致
  - 目标文件类型偏好完全重合：政府公文、邮件、CAD 图纸、韩语文档

### 证据三：导出函数名/模块命名规范关联
- Thinmon 核心模块导出名（如 `StartRoutine`, `PluginEntry`, `GetConfig`）与 **后期 Ramsay 组件** 导出名命名风格、参数约定一致。
- Ramsay 被业界广泛归因于 Darkhotel（APT-C-06），形成 **跨时间跨样本族的命名习惯指纹**。

> **归因结论**：Thinmon 是 Darkhotel 组织 **2017-2020 年核心主力后门框架**，承载了其对华长期间谍任务的主要技术支撑。

## ATT&CK 战术技术映射（节选）

| 战术 | 技术编号 | 技术名称 | Thinmon 实现细节 |
|------|----------|----------|------------------|
| Initial Access | T1195.002 | 供应链攻击：软件更新劫持 | 安全软件/OA/VPN 升级服务器入侵与替换 |
| Initial Access | T1189 | 驻留网站攻击 | 韩国成人网站水坑投放伪装安装包 |
| Execution | T1059.007 | JavaScript/JScript | OA 攻击链中多级 JS/VBS 解密加载器 |
| Execution | T1055.001 | 进程注入：动态链接库注入 | Meterpreter `migrate` / 反射式 DLL 注入 |
| Persistence | T1505.003 | Web Shell / 服务端植入 | 总控服务器植入恶意升级逻辑 |
| Persistence | T1547.001 | 注册表运行键 / 启动文件夹 | Loader 持久化落地 |
| Privilege Escalation | T1068 | 利用漏洞提权 | CVE-2014-3153 (Android) / 内核驱动漏洞 |
| Defense Evasion | T1027.009 | 加密/编码：嵌入载荷 | 插件二进制加密落地、内存解密、Shellcode 加载 |
| Defense Evasion | T1562.001 | 禁用安全工具 | 入侵安全软件总控下发卸载/禁用指令 |
| Credential Access | T1003.001 | 凭证转储：LSASS 内存 | Meterpreter `kiwi` (Mimikatz) 模块 |
| Discovery | T1083 | 文件与目录发现 | 文件窃取插件全盘扫描、Volume Shadow Copy |
| Collection | T1113 | 屏幕捕获 | 定时/事件驱动截图、多显示器支持 |
| Collection | T1056.001 | 键盘记录 | 低级键盘钩子 + 上下文丰富化 |
| Collection | T1005 | 归档收集的数据 | AES+RC4 双层加密分卷打包 |
| Command & Control | T1071.001 | Web 协议 | HTTPS / DoH / WebSocket over TLS |
| Command & Control | T1090.003 | 多跳代理：域前置 | 合法云存储/CDN 作为 C2 中转 |
| Lateral Movement | T1021.004 | Pass the Hash / SMB | Meterpreter `psexec` / `smb` 模块 |
| Exfiltration | T1041 | 命令与控制信道外泄 | 同 C2 通道复用、分块上传、断点续传 |

> 完整 ATT&CK 映射见 360安全大脑原报告附录，可用于 **红蓝对抗复盘、检测规则覆盖率评估**（[[360-real-combat-exercise-case-study|360 实网攻防演习]] 中已纳入此类评估体系）。

## 检测与防御建议

### 网络层检测

1. **流量异常关联**：
   - 监控 **非业务时间段** 服务器/终端向云存储 API（OneDrive、Google Drive、GitHub）的大量小文件上传
   - 检测 **VPN 客户端进程** 发起的非标准端口 HTTPS 连接、异常证书指纹
   - 利用 [[360-quake-extended-threat-intelligence-application|360 Quake 空间测绘]] 定期扫描资产暴露面，发现被劫持的升级服务器

2. **威胁情报融合**：
   - 接入 **Darkhotel 相关 IoC**（C2 域名、IP、证书指纹、文件哈希、异或表特征）
   - 关联 [[360-security-brain-bigdata-cloud|360安全大脑大数据云]]、[[honeypot-fingerprinting-quake-scanning|蜜罐指纹库]] 告警

### 主机层检测

| 检测点 | 方法 | 工具/能力 |
|--------|------|-----------|
| **内存中反射加载 Meterpreter** | 扫描进程内存 VAD 节点，识别无磁盘映射的 PE 模块、修复后的 IAT、`metsrv.dll` 导出函数特征 | EDR 内存扫描、[[isc2022-360soc-security-operations|XDR 跨域关联]] |
| **临时目录高熵加密文件** | 定期计算 `%TEMP%`、`%APPDATA%` 下近期创建文件的熵值，结合文件名伪装模式（`~tmp*.tmp`）告警 | 主机传感器、YARA 规则 |
| **异常进程链** | `VPNClient.exe` → `cmd.exe` / `powershell.exe` / `rundll32.exe` 启动不明模块 | 行为基线、Sysmon Event ID 1/8/10 |
| **键盘钩子/截图 API 调用** | 监控 `SetWindowsHookEx`、`BitBlt`、`PrintWindow` 调用上下文，关联非白名单进程 | 微内核/Hypervisor 级监控 |

### 供应链完整性保障

1. **升级服务器零信任加固**：
   - 服务器上线 **应用白名单、文件完整性监控 (FIM)、仅授权签名包分发**
   - 升级包 **强制双签名（厂商私钥 + 运维私钥）**，客户端验证双签名
2. **客户端自我保护**：
   - 关键进程 **PPL (Protected Process Light) / ELAM** 保护，防止注入篡改升级逻辑
   - 升级前 **本地哈希校验、证书链校验、版本号单调递增校验**
3. **灰度发布与熔断**：
   - 新版本升级包 **小比例灰度、全链路可观测**，异常指标（崩溃率、网络连接变化）触发自动熔断

### 组织级响应

- **建立 APT 专项狩猎小组**，以 Thinmon 为样本开展 **紫队演练**（[[360-real-combat-exercise-case-study|实网攻防]] 常态化）
- **关键资产（外贸、涉外、媒体、国企）纳入重点防护名单**，部署 **网络流量分析 (NTA)、主机入侵检测 (HIDS)、欺骗防御 (Deception)** 纵深体系
- **供应商安全准入**：要求核心软件供应商提供 **SDLC 安全白皮书、SBOM、渗透测试报告、应急响应 SLA**

## 关联知识页面

- **威胁组织画像**：[[golden-eagle-apt-c-34|黄金雕 APT-C-34]]、[[lotus-blossom-apt-group|海莲花 OceanLotus/APT32]]、[[syrian-electronic-army-golden-rat-papapanda-apt|叙利亚电子军 SEA/APT-C-27/APT-C-37]]、[[zerocleare-wiper-malware-apt34|ZeroCleare APT34]]
- **APT 检测体系**：[[apt-detection-deployment-strategy|APT检测部署策略]]、[[critical-infrastructure-cyber-attack-trends|关键基础设施攻击趋势]]
- **360 安全大脑核心能力**：[[360-security-brain-ai-cloud-threat-intelligence|威胁情报云与知识库驱动AI架构]]、[[360-security-brain-bigdata-cloud|大数据云架构]]、[[360-security-brain-expert-cloud|安全专家云]]
- **空间测绘与溯源**：[[360-quake-extended-threat-intelligence-application|Quake 攻击面管理]]、[[cobalt-strike-team-server-quake-scanning|Cobalt Strike Team Server 溯源]]、[[honeypot-fingerprinting-quake-scanning|蜜罐指纹识别]]
- **实战演练与运营**：[[360-real-combat-exercise-case-study|实网攻防演习案例]]、[[isc2022-360soc-security-operations|ISC 2022 SOC 安全运营保障]]、[[360-src-vulnerability-handling-standards-v2|360 SRC 漏洞处理标准 V2.0]]
- **同期威胁活动**：[[daily-security-digest-20191220|每日安全看点 20191220]]（提及 APT-C-08 蔓灵花）、[[apt-c-08-mobile-attack-analysis|APT-C-08 移动端攻击分析]]

## 参考资料

1. 360安全大脑，《Darkhotel（APT-C-06）组织最新活动——Thinmon攻击揭秘》，2020-04
2. MITRE ATT&CK® Framework v10+, Technique Mappings
3. Metasploit Framework Source Code, `metsrv.dll` Implementation Analysis
4. 360 高级威胁研究院历次 0day 捕获公告（双杀、双星、噩梦公式等）

---

> **知识库维护提示**：本页面聚焦 Thinmon 框架技术细节与归因分析，Darkhotel 组织完整画像、历史行动全谱系、关联恶意代码家族（Lucker/Retro/Collector/Ramsay 等）将在独立页面展开；供应链攻击通用防御模型、Meterpreter 内存检测规则库、ATT&CK 覆盖率评估模板等防御侧资产可作为子页面沉淀，形成 **「威胁画像-技术剖析-检测规则-响应剧本」四位一体** 知识簇。

## 来源

- [360数字安全-202001-202009_012](../sources/360数字安全-202001-202009_012.md)
