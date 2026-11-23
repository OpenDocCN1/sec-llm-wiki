---
title: Thinmon后门框架技术深度解析：深信服VPN劫持战役新变种分析
description: 深度剖析Darkhotel (APT-C-06) 组织在2020年疫情期间利用深信服VPN升级劫持投放的Thinmon后门最新变种，重点解析其通过劫持旧版打印机驱动TPWinPrn.dll实现DLL劫持持久化、解密云端下发Sangfor_tmp_1.dat并多方式加载执行的完整攻击链技术细节。
category: ai-security
tags:
- APT-C-06
- Darkhotel
- Thinmon
- 后门框架
- DLL劫持
- TPWinPrn.dll
- Sangfor_tmp_1.dat
- 深信服VPN
- 供应链攻击
- 威胁情报
- 360安全大脑
- ATT&CK
date: 2024-01-15
updated: '2026-11-23'
---

## 概述

**Thinmon** 是 Darkhotel（APT-C-06）组织长期秘密部署的模块化后门框架。2020 年 3-4 月疫情期间，[[360-security-brain-ai-cloud-threat-intelligence|360安全大脑]] 捕获到该组织利用**深信服 SSL VPN 客户端自动升级逻辑缺陷**，劫持升级程序 `SangforUD.exe` 投放 Thinmon 最新变种，定向攻击中国驻外机构及北京、上海政府单位。此次战役中，Thinmon 变种展现了新的持久化与加载技术：**劫持旧版打印机驱动 `TPWinPrn.dll` 实现 DLL 劫持持久化**、**解密云端下发 `Sangfor_tmp_1.dat` 并以加载、线程启动、进程注入三种方式执行**。

> **关键定位**：该变种延续了 Thinmon “插件化、按需加载、内存级解密” 的核心架构，但在持久化落地与二阶段载荷加载上采用了更隐蔽、更针对性的技术手法，专为长期潜伏、情报窃取及横向渗透设计。

## 攻击战役背景

### 时间线

| 时间节点 | 事件 | 技术特征 |
|----------|------|----------|
| 2020 年 3 月初 | 攻击者入侵深信服 VPN 服务器，篡改升级配置与程序 | 利用 VPN 服务端漏洞（版本 M6.3 R1，2014 年发布）获取权限，替换升级组件 |
| 2020 年 3 月中旬 | 大规模投放恶意升级包，中国驻外机构首批中招 | 受害用户启动 VPN 客户端触发自动更新，下载执行后门 `SangforUD.exe` |
| 2020 年 4 月初 | 攻击态势蔓延至北京、上海政府单位 | 360 安全大脑监测到大量 VPN 服务器失陷、终端设备被控 |
| 2020 年 4 月 3 日 | 360 向深信服报告漏洞（SRC-2020-281） | 厂商确认并启动应急响应 |
| 2020 年 4 月 6 日 | 深信服发布安全公告及修复方案 | 升级服务器版本、限制管理端口访问、强化账号保护 |

### 攻击链完整还原

```mermaid
graph TD
    A[攻击者入侵 VPN 服务器] --> B[替换升级配置 XML 与 SangforUD.exe]
    B --> C[用户启动 VPN 客户端触发自动更新]
    C --> D[下载执行恶意 SangforUD.exe]
    D --> E[创建线程访问 C&C 下载 Shellcode]
    E --> F[第一阶段 Shellcode：采集信息上传]
    F --> G[第二阶段 Shellcode：部署持久化组件]
    G --> H[劫持 TPWinPrn.dll 实现 DLL 劫持]
    H --> I[加载核心后门 thinmon.dll]
    I --> J[解密云端 Sangfor_tmp_1.dat]
    J --> K[三种方式启动 DAT 载荷]
    K --> L[建立隐蔽 C2 通道，执行间谍功能]
```

> **影响规模**：已失陷 VPN 服务器超 200 台，大量终端设备被控。受害单位覆盖中国驻外机构、外贸企业、新闻媒体、大型国企、高等院校及政府部门。

## Thinmon 变种技术深度解析

### 初始访问：深信服 VPN 升级劫持（供应链投毒）

#### 漏洞成因
深信服 SSL VPN 客户端启动连接服务器时，**默认触发升级行为**：
- 客户端从 VPN 服务器固定位置读取升级配置文件
- 下载并执行 `SangforUD.exe` 升级程序
- **仅做版本号比对，无签名验证、哈希校验、完整性检查**

#### 攻击者操作
1. 利用 VPN 服务端漏洞（老旧版本 M6.3 R1 存在已知漏洞）拿下服务器权限
2. 篡改升级配置文件，指向恶意 `SangforUD.exe`
3. 伪造签名信息（与正常升级程序签名对比高度相似），规避用户察觉
4. 受害用户启动 VPN 即自动执行后门

> **关联页面**：[[sangfor-vpn-update-hijack-darkhotel-2020|深信服 VPN 更新劫持 Darkhotel 2020 战役详细复盘]]、[[darkhotel-apt-c-06-group-profile|Darkhotel (APT-C-06) 组织画像]]

### 第一阶段 Shellcode：信息收集与上报

恶意 `SangforUD.exe` 启动后创建线程，访问远程 C&C 下载第一阶段 Shellcode，功能包括：
- 获取终端 IP、MAC 地址、系统版本、进程列表等软硬件信息
- 信息打包加密上传至 C&C 服务器
- 根据服务端返回决定是否投放第二阶段载荷

### 第二阶段 Shellcode：持久化部署——**TPWinPrn.dll DLL 劫持**

#### 技术细节
| 步骤 | 操作 | 说明 |
|------|------|------|
| 1 | 修改注册表 | 将 `HKLM\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\Version-3\` 下相关键值指向恶意路径 |
| 2 | 投放旧版打印机驱动 | 释放存在已知 DLL 劫持缺陷的 `TPWinPrn.dll`（老版本白文件）到系统目录 |
| 3 | 投放核心后门 | 释放 `thinmon.dll`（恶意载荷）到同目录，文件名伪装为正常打印组件 |
| 4 | 触发加载 | 打印机服务启动时加载 `TPWinPrn.dll`，因 DLL 搜索顺序劫持加载同目录下的 `thinmon.dll` |

#### 为何选择 TPWinPrn.dll？
- **古老组件**：早期打印机驱动，默认以 SYSTEM 权限运行，且长期未更新
- **已知劫持缺陷**：未使用安全加载路径（如 `SetDllDirectory`、`SafeDllSearchMode`），易被同目录恶意 DLL 劫持
- **高隐蔽性**：打印服务合法、常驻、重启自启，极难被常规安全软件查杀
- **持久性强**：注册表修改生存期长，重装驱动难以清除

> **ATT&CK 映射**：T1574.001 (DLL Search Order Hijacking)、T1505.003 (Web Shell/服务端植入变体)、T1547.012 (Print Processors)

### 核心后门组件：thinmon.dll

#### 架构延续性
沿用 Thinmon 框架核心设计：
- **模块化插件体系**：功能模块以加密二进制形式落地临时目录（`%TEMP%\~tmpXXXX.tmp`）
- **内存级解密加载**：调度模块按需从仓库读取、仅在内存解密映射、用完即卸载清理
- **多层加密封装**：外层 RC4/AES-256-CBC，内层自定义字节置换 + 64 字节异或循环表（与 2018 年“双杀”漏洞利用样本算法完全一致）

#### 关键功能模块
| 模块 | 功能 | 技术特征 |
|------|------|----------|
| 屏幕截图 | 定时/事件驱动/即时指令捕获全屏/指定窗口/多显示器 | `BitBlt`/`PrintWindow` 规避桌面钩子，LZNT1/JPEG 压缩分块上传 |
| 文件窃取 | 扫描 Office、HWP（韩语）、CAD、邮件数据库、源代码等 | Volume Shadow Copy 读取锁定文件，AES-256+RC4 双层加密打包外泄 |
| 键盘记录 | 低级键盘钩子 + 上下文丰富（窗口标题、进程、输入法、剪贴板） | SQLite 加密数据库本地存储，定期上传清理 |
| 远控/横向移动 | **复用 Metasploit `metsrv.dll` (Meterpreter Server)** | 反射式加载、TLV 协议、内置 psexec/wmi/smb/rdp 模块、`autoroute` 内网路由 |
| 反取证 | 内存镜像卸载、句柄擦除、日志清理、卷影副本删除 | 任务完成即焚，最小化磁盘足迹 |

> **重大发现**：远控模块直接嵌入 Metasploit Framework 核心组件 `metsrv.dll`（2018 年中编译版本），通过 Shellcode 手动映射、修复 IAT、调用 `Init` 入口实现零成本成熟后渗透能力。详见 [[thinmon-backdoor-framework-technical-analysis#远程监控--远控插件--meterpreter-组件复用|Thinmon 框架技术深度解析：Meterpreter 复用分析]]。

### 二阶段载荷：Sangfor_tmp_1.dat 解密与多方式执行

#### 文件特征
- **文件名**：`Sangfor_tmp_1.dat`（伪装为 VPN 临时文件）
- **来源**：云端 C&C 下发，非本地生成
- **加密**：多层加密（外层 RC4，内层自定义算法），密钥由 C&C 会话协商生成

#### 解密流程
```c
// 伪代码还原
BYTE* decrypt_Sangfor_tmp_1(BYTE* enc_data, size_t len, BYTE* session_key) {
    // 1. RC4 解密外层
    BYTE* layer1 = rc4_decrypt(enc_data, len, session_key);
    // 2. 自定义字节置换 + 64字节异或表解密内层
    BYTE* plain = custom_decrypt(layer1, len);
    return plain; // 最终为 PE 文件或 Shellcode
}
```

#### 三种启动执行方式（由 C&C 指令动态选择）

| 方式 | 技术实现 | 适用场景 | 隐蔽性 |
|------|----------|----------|--------|
| **1. 直接加载** | `LoadLibrary` / 手动映射解密后的 PE 到当前进程空间 | 权限充足、无需跨进程 | 中（当前进程内存可疑模块） |
| **2. 线程启动** | `CreateThread` / `QueueUserAPC` 执行解密后的 Shellcode 入口点 | 需快速执行、避免 PE 头落地 | 高（纯内存执行，无模块加载痕迹） |
| **3. 进程注入** | `OpenProcess` + `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` 注入到 `svchost.exe`/`explorer.exe`/`lsass.exe` 等系统进程 | 需长期驻留、规避父进程监控、提权 | 极高（寄生合法进程，关联性弱） |

> **动态选择策略**：C&C 根据目标环境（杀软类型、权限级别、进程白名单）下发指令选择最优方式，体现**“按需加载、环境自适应”**的高级武器化工程思想。

#### DAT 载荷功能
解密后的 `Sangfor_tmp_1.dat` 为最终执行体，实现：
- 与 C2 建立加密隧道（HTTPS/DNS-over-HTTPS/WebSocket over TLS，域前置合法云存储）
- 接收指令调度上述功能模块（截图、窃文、键盘、远控、横向）
- 定期心跳、断点续传、流量混淆（伪装正常业务 API 请求）

## 威胁归因：Darkhotel (APT-C-06)

### 证据链
1. **核心算法同源**：64 字节异或循环解密表与 2018 年“双杀”漏洞利用样本、**Lucker/Retro 早期家族**逐字节一致
2. **插件代码关联**：Thinmon 插件与 Lucker 早期版本在 CFG、导出函数表、目标文件扩展名（含 `.hwp`）高度相似（匹配度 >92%）
3. **命名规范关联**：核心模块导出名（`StartRoutine`、`PluginEntry`、`GetConfig`）与后期 **Ramsay** 组件命名风格、参数约定一致，Ramsay 业界公认归因 Darkhotel
4. **基础设施关联**：C2 域名、IP、证书指纹与 Darkhotel 历史活动重叠；利用韩国成人网站水坑投放、伪装 `QuickTimeInstaller.exe` 手法一致

> **归因结论**：Thinmon 是 Darkhotel 组织 **2017-2020 年核心主力后门框架**，此次战役为其利用疫情远程办公窗口期、针对中国驻外机构及政府单位的定向间谍行动。

### 历史武器库关联
| 漏洞 | 利用时间 | 关联行动 |
|------|----------|----------|
| CVE-2018-8174 (双杀) | 2018.04 | 瞄准商贸政府机构 |
| CVE-2019-17026 / CVE-2020-0674 (双星) | 2020.02 | Win7 停服窗口期攻击 |
| **深信服 VPN 升级劫持** | **2020.03** | **本次战役，首次捕获完整 Thinmon 变种** |

## ATT&CK 战术技术映射（本次战役核心子集）

| 战术 | 技术编号 | 技术名称 | 本战役实现细节 |
|------|----------|----------|----------------|
| Initial Access | T1195.002 | 供应链攻击：软件更新劫持 | 劫持深信服 VPN 服务器升级通道，替换 `SangforUD.exe` |
| Execution | T1059.001 | PowerShell / T1059.003 Windows Command Shell | Shellcode 通过命令行/脚本辅助部署持久化组件 |
| Execution | T1106 | 原生 API / Shellcode | 多阶段 Shellcode 直接在内存执行，无磁盘落地 |
| Persistence | T1574.001 | DLL 搜索顺序劫持 | **劫持 TPWinPrn.dll 加载 thinmon.dll** |
| Persistence | T1505.003 | 服务端植入 | VPN 服务器植入恶意升级逻辑 |
| Privilege Escalation | T1068 | 利用漏洞提权 | 利用 VPN 服务端漏洞、打印机服务 SYSTEM 权限 |
| Defense Evasion | T1027.009 | 嵌入载荷加密 | 插件/DAT 多层加密、内存解密、Shellcode 无文件执行 |
| Defense Evasion | T1562.001 | 禁用安全工具 | 入侵安全软件总控下发卸载指令（历史手法） |
| Credential Access | T1003.001 | LSASS 内存凭证转储 | Meterpreter `kiwi` (Mimikatz) 模块 |
| Discovery | T1083 | 文件与目录发现 | 文件窃取插件全盘扫描 + VSS 读取 |
| Collection | T1113 | 屏幕捕获 | 定时/事件驱动多显示器截图 |
| Collection | T1056.001 | 键盘记录 | 低级钩子 + 上下文丰富化 |
| Collection | T1005 | 归档收集 | AES+RC4 双层加密分卷打包 |
| Command & Control | T1071.001 | Web 协议 | HTTPS/DoH/WebSocket over TLS |
| Command & Control | T1090.003 | 多跳代理：域前置 | OneDrive/Google Drive/GitHub Pages 作为 C2 中转 |
| Lateral Movement | T1021.004 | Pass the Hash / SMB | Meterpreter `psexec`/`smb` 模块 |
| Exfiltration | T1041 | C2 信道外泄 | 同通道复用、分块上传、断点续传 |

> 完整映射可用于红蓝对抗复盘、检测规则覆盖率评估（[[360-real-combat-exercise-case-study|360 实网攻防演习]] 已纳入此类评估体系）。

## 检测与防御建议

### 网络层检测
1. **VPN 升级异常监控**：
   - 监控 VPN 客户端进程（`SangforUD.exe`）发起的非标准下载、异常证书指纹、非官方域名连接
   - 校验升级包签名、哈希、版本号单调递增
2. **C2 通道发现**：
   - 非业务时段终端向云存储 API（OneDrive、Google Drive、GitHub）大量小文件上传
   - 利用 [[360-quake-extended-threat-intelligence-application|360 Quake 空间测绘]] 定期扫描资产暴露面，发现被劫持的升级服务器
3. **威胁情报融合**：接入 Darkhotel 相关 IoC（C2 域名/IP、证书指纹、文件哈希、异或表特征），关联 [[360-security-brain-bigdata-cloud|360安全大脑大数据云]]、[[honeypot-fingerprinting-quake-scanning|蜜罐指纹库]] 告警

### 主机层检测
| 检测点 | 方法 | 工具/能力 |
|--------|------|-----------|
| **TPWinPrn.dll 劫持** | 监控打印服务加载模块，校验 `TPWinPrn.dll` 签名、路径、哈希；检测同目录异常 `thinmon.dll` | EDR 模块加载监控、Sysmon Event ID 7、YARA 规则 |
| **临时目录高熵加密文件** | 定期计算 `%TEMP%`、`%APPDATA%` 近期文件熵值，结合 `~tmp*.tmp` 命名模式告警 | 主机传感器、YARA |
| **内存中反射加载 Meterpreter** | 扫描进程 VAD 节点，识别无磁盘映射 PE、`metsrv.dll` 导出函数特征 | EDR 内存扫描、[[isc2022-360soc-security-operations|XDR 跨域关联]] |
| **异常进程链** | `VPNClient.exe` → `cmd.exe`/`powershell.exe`/`rundll32.exe` 启动不明模块 | 行为基线、Sysmon Event ID 1/8/10 |
| **Sangfor_tmp_1.dat 解密执行** | 监控大文件读取后内存中出现 PE 特征、Shellcode 执行、跨进程注入 | 微内核/Hypervisor 级监控、API Hook |

### 供应链完整性保障
1. **升级服务器零信任加固**：应用白名单、FIM 文件完整性监控、仅授权双签名包分发（厂商私钥+运维私钥）
2. **客户端自我保护**：关键进程 PPL/ELAM 保护、升级前本地哈希/证书链/版本号校验
3. **灰度发布与熔断**：小比例灰度、全链路可观测、异常指标触发自动熔断

### 组织级响应
- 建立 APT 专项狩猎小组，以 Thinmon 为样本开展紫队演练（[[360-real-combat-exercise-case-study|实网攻防]] 常态化）
- 关键资产（外贸、涉外、媒体、国企）纳入重点防护名单，部署 NTA、HIDS、欺骗防御纵深体系
- 供应商安全准入：要求核心软件供应商提供 SDLC 安全白皮书、SBOM、渗透测试报告、应急响应 SLA

## 关联知识页面

- **威胁组织画像**：[[darkhotel-apt-c-06-group-profile|Darkhotel (APT-C-06) 组织画像]]、[[golden-eagle-apt-c-34|黄金雕 APT-C-34]]、[[lotus-blossom-apt-group|海莲花 OceanLotus/APT32]]、[[syrian-electronic-army-golden-rat-papapanda-apt|叙利亚电子军 SEA/APT-C-27/APT-C-37]]
- **同期战役详细复盘**：[[sangfor-vpn-update-hijack-darkhotel-2020|深信服 VPN 更新劫持 Darkhotel 2020 战役详细复盘]]
- **Thinmon 框架核心技术**：[[thinmon-backdoor-framework-technical-analysis|Thinmon 后门框架技术深度解析（架构/插件/加密/Meterpreter 复用）]]
- **APT 检测体系**：[[apt-detection-deployment-strategy|APT检测部署策略]]、[[critical-infrastructure-cyber-attack-trends|关键基础设施攻击趋势]]
- **360 安全大脑核心能力**：[[360-security-brain-ai-cloud-threat-intelligence|威胁情报云与知识库驱动AI架构]]、[[360-security-brain-bigdata-cloud|大数据云架构]]、[[360-security-brain-expert-cloud|安全专家云]]
- **空间测绘与溯源**：[[360-quake-extended-threat-intelligence-application|Quake 攻击面管理]]、[[cobalt-strike-team-server-quake-scanning|Cobalt Strike Team Server 溯源]]、[[honeypot-fingerprinting-quake-scanning|蜜罐指纹识别]]
- **实战演练与运营**：[[360-real-combat-exercise-case-study|实网攻防演习案例]]、[[isc2022-360soc-security-operations|ISC 2022 SOC 安全运营保障]]、[[360-src-vulnerability-handling-standards-v2|360 SRC 漏洞处理标准 V2.0]]

## 参考资料

1. 360安全大脑，《惊雷！中国驻外机构正遭受攻击！深信服VPN设备成境外国家级黑客突破口》，2020-04
2. 360安全大脑，《Darkhotel（APT-C-06）组织最新活动——Thinmon攻击揭秘》，2020-04
3. MITRE ATT&CK® Framework v10+, Technique Mappings
4. Metasploit Framework Source Code, `metsrv.dll` Implementation Analysis
5. 深信服安全公告，《关于 Sangfor SSL VPN 客户端升级漏洞的安全公告》（SRC-2020-281），2020-04-06

---

> **知识库维护提示**：本页面聚焦 2020 年深信服 VPN 劫持战役中 Thinmon 变种的 **TPWinPrn.dll DLL 劫持持久化** 与 **Sangfor_tmp_1.dat 多方式加载执行** 两大新技术特征；Darkhotel 组织完整画像、历史行动全谱系、Thinmon 框架通用架构设计（模块化/加密/插件调度）将在关联页面展开；供应链攻击通用防御模型、DLL 劫持检测规则库、Meterpreter 内存检测规则、ATT&CK 覆盖率评估模板等防御侧资产可作为子页面沉淀，形成 **「威胁画像-技术剖析-检测规则-响应剧本」四位一体** 知识簇。

## 来源

- [360数字安全-202001-202009_012](../sources/360数字安全-202001-202009_012.md)
- [360数字安全-202001-202009_249](../sources/360数字安全-202001-202009_249.md)
