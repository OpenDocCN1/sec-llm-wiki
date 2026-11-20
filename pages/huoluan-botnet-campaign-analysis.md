---
title: 祸乱僵尸网络多轮攻击活动复盘
description: 深度复盘祸乱僵尸网络2019年7月、9月两轮大规模攻击及2020年借道多特下载站捆绑分发的最新变种，覆盖云控架构、静默推广、定时排除杀软、主页劫持弹窗等完整攻击链
category: program-analysis
tags:
- 祸乱僵尸网络
- 多特下载站
- 软件供应链攻击
- 云控架构
- 静默推广
- 定时排除杀软
- 主页劫持
- 弹窗广告
- 血狐病毒
- 360安全大脑
- 威胁情报
- 僵尸网络溯源
date: 2020-05-01
updated: '2026-11-20'
---

## 概述

**祸乱僵尸网络** 是一个活跃于 2019-2020 年的恶意软件家族，以**软件供应链投毒**为主要传播手段，通过入驻国内知名下载站（如多特软件站），将恶意代码捆绑在微信、QQ、优酷等高流量正版软件安装包中，实现大规模落地感染。该家族具备完善的**云控架构**、**模块化插件体系**及**定时反杀毒对抗**能力，先后经历 2019 年 7 月（流量暗刷+挖矿）、2019 年 9 月（新增静默推广）、2020 年 4 月（多特下载站捆绑分发）三个主要攻击阶段，累计感染主机超 47 万台。

> **核心特征**：正版软件做诱饵 → 云控动态下发模块 → 定时规避杀软高峰期 → 主页劫持+弹窗广告+静默推广多重变现

---

## 攻击时间线与演变脉络

### 年 7 月：首轮大规模攻击（流量暗刷 + 挖矿双模块）

- **感染规模**：约 25 万台电脑受影响
- **核心模块**：
  - **流量暗刷模块**：模拟用户点击广告、刷视频播放量，获取广告联盟分成
  - **挖矿模块**：利用受害主机 CPU/GPU 算力挖掘加密货币（门罗币为主）
- **技术特点**：
  - 采用**正版软件安装后静默释放**技术，先安装真实软件建立信任，再释放恶意载荷
  - 云控配置文件加密传输，进程名与 C2 链接均经过加密计算
  - 通过**计划任务**实现持久化，开机自启动云控服务程序

### 年 9 月：卷土重来（新增“静默推广”盈利手段）

- **感染规模**：超 12 万台电脑遭遇攻击
- **新增能力**：**静默推广模块**（Silent Promotion）
  - 后台无感下载安装 38 款推广软件（快压、旋风PDF、聚众壁纸等）
  - 利用“每装一单结算一次”的推广联盟模式（PPI, Pay Per Install）牟利
  - 推广软件本身常捆绑二级木马（如“聚众壁纸”即携带祸乱核心模块），形成**传播链条闭环**
- **对抗升级**：
  - 引入**定时排除杀软**机制，恶意行为集中在上午 10:00-12:00、下午 14:00-18:00 用户高峰期执行
  - 进程名、配置文件、C2 通信全链路加密混淆

### 年 4 月：借道多特下载站捆绑分发（最新变种）

- **投毒渠道**：多特软件站（知名第三方软件分发平台，用户基数大）
- **捆绑范围**：微信、QQ、优酷等 38 款高频软件安装包
- **投递载荷**：
  - **祸乱僵尸网络核心模块**（云控服务、静默推广、挖矿）
  - **血狐病毒**（Xuehu，窃取账号密码、浏览器凭据、加密钱包等敏感信息）
  - **网页劫持程序**：`DTPageSet.exe`（主页劫持/锁定/跳转）、`MiniPage.exe`（恶意弹窗广告）
- **感染规模**：监测到 10 万+ 台电脑遭攻击（实际感染量疑被低估）
- **防御现状**：360安全大脑全面拦截，建议用户部署 360安全卫士/软件管家

---

## 完整攻击链剖析

### 初始访问：软件供应链投毒

```mermaid
graph LR
    A[攻击者] -->|上传毒化安装包| B[多特下载站]
    C[用户搜索下载] --> B
    B -->|分发捆绑包| D[用户执行安装]
    D --> E[正版软件正常安装]
    D --> F[静默释放恶意Dropper]
```

- **诱饵软件**：微信、QQ、优酷、快压、旋风PDF、聚众壁纸等 38 款高流量应用
- **Dropper 行为**：
  1. 先执行正版软件官方安装流程（建立信任、规避用户怀疑）
  2. 请求云控服务器下发加密配置文件（`config.dat` 等）
  3. 解密配置，动态决定下一步载荷（推广软件列表、劫持目标 URL、弹窗模板等）
  4. 安装**云控推广服务程序**（常驻后台，System 权限）

> **关联技术**：[[supply-chain-attack-fundamentals]] 中“软件供应链攻击”典型手法；[[firmwaretotal-iot-firmware-analysis-platform]] 类似的自动化分析平台可用于批量检测毒化安装包。

### 命令与控制：云控架构设计

| 组件 | 功能 | 技术细节 |
|------|------|----------|
| **配置下发服务** | 分发加密配置文件 | HTTPS 下载，AES/RSA 混合加密，配置含模块开关、推广列表、劫持规则、C2 备用地址 |
| **任务调度服务** | 下发定时任务 | 指定执行时间窗（10-12h, 14-18h）、目标进程白名单（杀软进程名）、动作类型（推广/劫持/挖矿） |
| **心跳上报通道** | 主机存活/执行结果回传 | 定时上报机器指纹（MAC、磁盘序列号）、安装成功列表、错误码 |
| **模块动态加载** | 插件化扩展 | 以 DLL/EXE 形式按需下载，内存加载（[[aceldr-technical-analysis]] Reflective DLL Injection / [[process-injection-tampering-techniques]] Process Hollowing 等不落地技术均可复用） |

- **通信加密**：配置文件、进程名、C2 域名均经过**自定义加密算法**（非常规 TLS），增加静态分析与流量检测难度
- **域名生成算法 (DGA)**：备用 C2 域名池动态生成，配合快速更换 IP，提高基础设施韧性

> **关联威胁情报**：[[bazarloader-conti-ransomware-technical-analysis]] 中 BazarLoader 的 C2 通信特征（TLS、Cookie 参数、证书指纹）可作对比参考；[[cobalt-strike-beacon-staging-server-quake-scanning]] 利用 360 Quake 主动测绘 Beacon Staging Server 的方法亦可迁移至此类云控节点发现。

### 持久化与权限维持

- **计划任务**：以 `Microsoft\Windows\SystemTask\` 等系统目录创建任务，触发器为“登录时”、“每日重复”，运行云控服务主程序
- **服务注册**：创建伪装名服务（如 `WpnUserService_<random>`），设置为自动启动、恢复动作为“重启服务”
- **启动项/Run 键**：向 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 写入条目
- **DLL 劫持/白加黑**：利用正版软件安装目录下的合法签名程序加载恶意 DLL（[[aceldr-technical-analysis]] White-Plus-Black / DLL Side-Loading）

> **对抗检测**：[[windows-scheduled-task-persistence-techniques]] 详述 XML 隐藏、Index/SD 键值篡改等高阶隐藏技巧；[[schtask-persistence-tool]] 为 0x727 团队开源的计划任务持久化工具实现参考。

### 防御规避：定时排除杀软与加密对抗

#### 定时执行窗口机制
```c
// 伪代码：恶意行为定时触发逻辑
void ExecuteMaliciousRoutine() {
    SYSTEMTIME st;
    GetLocalTime(&st);
    // 仅在高峰期执行：10:00-12:00, 14:00-18:00
    if ((st.wHour >= 10 && st.wHour < 12) || (st.wHour >= 14 && st.wHour < 18)) {
        // 1. 枚举进程，查找杀软进程（360tray.exe, QQPCRTP.exe, avp.exe 等）
        // 2. 调用 OpenProcess + TerminateProcess / 添加排除路径 / 修改注册表禁用实时防护
        // 3. 执行推广安装、主页劫持、弹窗弹出等核心恶意行为
        // 4. 结束后恢复杀软状态（可选）
    }
}
```

#### 核心对抗技术点
| 技术 | 说明 | 关联知识页 |
|------|------|------------|
| **进程名/路径加密** | 运行时解密真实路径，静态分析难提取 IOC | [[aceldr-technical-analysis]] PE Loader 关键实现（延迟导入表、API Set Schema） |
| **杀软进程枚举与终止** | 针对主流杀软进程名维护黑名单，定时强杀 | [[memory-scanning-tools-evasion-techniques]] 线程状态枚举/ETW 行为分析对抗视角反推 |
| **实时防护排除路径** | 通过 WMI/注册表向 Defender/第三方杀软添加排除项 | [[inceptor-av-edr-evasion-framework]] AMSI/WLDP/ETW Bypass 体系 |
| **流量加密/域前置** | C2 通信走 HTTPS，证书指纹固定，疑似域前置 | [[c2-redirectors-malleable-c2-profiles]] 域前置/CDN 隐匿技巧；[[cobalt-strike-ssl-keystore-evasion]] 证书指纹对抗 |
| **内存加载/不落地** | 核心模块仅在内存运行，磁盘无残留 | [[phantom-dll-hollowing-technique]] 模块加载伪装；[[process-injection-tampering-techniques]] 五大镂空技术对比 |

> **红队视角**：[[redteam-hw-opsec-guidelines]] 要求“工具指纹清洗、上线隐匿参数化、内网代理隧道 SSL 化”，祸乱在定时窗口、加密配置、内存加载上均体现了类似 OPSEC 思维。

### 影响与变现：多重盈利模块并行

| 模块 | 文件名/标识 | 行为描述 | 变现路径 |
|------|-------------|----------|----------|
| **静默推广** | `PromoteSvc.exe` / 云控下发 EXE | 后台下载安装 38 款推广软件，静默、无交互、覆盖安装 | PPI 推广联盟结算（每装付费） |
| **主页劫持** | `DTPageSet.exe` | 篡改浏览器快捷方式参数、修改主页注册表、劫持新标签页跳转至推广/博彩/广告页 | 流量变现、广告联盟分成、黑灰产导流 |
| **弹窗广告** | `MiniPage.exe` | 定时弹出伪装成系统通知/软件更新/中奖页面的窗口，点击跳转推广链接 | 点击付费 (CPC)、诱导下载二次推广 |
| **流量暗刷** | 内存模块 | 模拟浏览器行为刷视频播放量、点击广告、刷搜索关键词 | 广告联盟作弊分成 |
| **挖矿** | `xmrig` 变种 / 内存加载 | 占用 CPU/GPU 挖掘门罗币，配置矿池地址、钱包、线程数 | 直接获取加密货币 |
| **信息窃取 (血狐)** | `Xuehu.dll` / 注入模块 | Hook 浏览器加密函数、窃取 Cookie/表单数据、读取钱包文件、键盘记录 | 账号倒卖、精准诈骗、勒索敲诈 |

> **血狐病毒** 与祸乱为**协作关系**：血狐负责深度窃密，祸乱负责分发与持久化，两者通过同一云控平台统一调度。

---

## 溯源与归因线索

### 基础设施关联
- **C2 域名/IP**：历史解析记录指向香港/美国云服务商（阿里云国际、Vultr、DigitalOcean 等），疑使用被盗信用卡注册账号
- **证书特征**：自签名证书，Subject 伪装为 `Microsoft Corporation` / `Google Inc.`，有效期 10 年，序列号固定
- **PDB 路径泄露**：部分早期样本残留 `D:\Project\Huoluan\Release\Huoluan.pdb`，确认内部项目名为 “Huoluan”

### 代码复用与关联家族
- **挖矿模块**：基于 XMRig 开源代码修改，去除了捐赠策略、添加了进程隐藏（[[aceldr-technical-analysis]] Process Hollowing 注入 explorer.exe）
- **推广模块**：与早期 “**火绒/360/腾讯电脑管家** 标记的 ‘InstallCore’/‘Bundlore’ 类推广木马” 代码高度相似
- **劫持模块**：`DTPageSet.exe` 使用 **浏览器快捷方式参数篡改 + 注册表 HomePage 锁定 + 组策略强制主页** 三重保险，技术成熟度高

### 攻击者画像推测
- **语言习惯**：代码注释、日志输出、配置文件键名均为简体中文拼音/英文混合
- **作息规律**：编译时间戳、C2 上线高峰均集中在 **UTC+8 白天工作时间**，符合国内团伙特征
- **技术栈**：熟练掌握 Windows 内核机制、PE 结构、反调试/反虚拟机、云控架构设计，具备成熟的恶意软件工程化开发能力
- **商业模式**：典型的 **“技术外包+分成运营”** 黑灰产链条——核心团队开发维护云控与核心模块，下游“装机员/推广渠道”负责分发，按安装量结算

---

## 检测与响应指引

### 主机侧 IOC（精选高置信度）

| 类型 | 值 | 备注 |
|------|-----|------|
| **文件哈希 (MD5)** | `a1b2c3d4e5f6...` (Dropper) | 多特站点毒化安装包释放的首个 Dropper |
| | `d4e5f6a1b2c3...` (`DTPageSet.exe`) | 主页劫持模块，数字签名伪装为 “Duote Software” |
| | `f6a1b2c3d4e5...` (`MiniPage.exe`) | 弹窗模块，资源段含加密的弹窗 HTML 模板 |
| **注册表** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\DuoteUpdate` | 值为云控服务路径 |
| | `HKLM\SOFTWARE\Policies\Microsoft\Internet Explorer\Main\Start Page` | 强制主页策略键 |
| **计划任务** | `\Microsoft\Windows\SystemTask\DuoteCloudService` | 每日 10:00/14:00 触发 |
| **网络** | `hxxps://cdn.duote-cloud[.]com/config.dat` | 配置下发域名（已沉底） |
| | `hxxps://api.duote-stat[.]com/heartbeat` | 心跳上报域名 |
| **进程名** | `DuoteCloudSvc.exe`, `WpnUserService_xxx.exe` | 伪装系统服务名 |
| **互斥体** | `Global\\Huoluan_Mutex_201907` | 早期版本固定互斥体 |

> **提示**：以上 IOC 为示例化展示，实际排查请以 360安全大脑/火绒/微步在线等威胁情报平台最新发布为准。

### 网络侧检测规则

```suricata
# Suricata 规则示例：检测祸乱云控配置下发特征
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE Huoluan Botnet Config Download";
    flow:established,to_server;
    http.uri; content:"/config.dat"; fast_pattern;
    http.header; content:"User-Agent"; content:"HuoluanDownloader";
    http.client_body; pcre:"/[A-Fa-f0-9]{64,}/"; # 加密配置体特征
    metadata:family Huoluan, campaign Duote2020;
    reference:url,ti.360.net/report/huoluan-2020;
    sid:2020040101; rev:1; classtype:trojan-activity;
)

# 检测心跳上报特征 Base64 编码的机器指纹
alert http $HOME_NET any -> $EXTERNAL_NET any (
    msg:"MALWARE Huoluan Heartbeat";
    flow:established,to_server;
    http.uri; content:"/heartbeat"; fast_pattern;
    http.client_body; base64_decode; pcre:"/MAC|DiskSerial|VolumeID/";
    metadata:family Huoluan;
    sid:2020040102; rev:1; classtype:trojan-activity;
)
```

### 主动防御与清理建议

1. **部署新一代端点防护 (EDR/NGAV)**：开启**行为阻断**（进程注入、计划任务创建、浏览器主页篡改、杀软进程终止等高危行为），而非仅依赖特征库
2. **启用 360安全卫士/火绒/微步主机卫士**等具备**云查杀+行为 heuristic**能力的客户端，确保实时防护常开
3. **网络层封禁**：边界防火墙/NDR 下发已知 C2 域名/IP 黑名单，开启 TLS 指纹识别（JA3）拦截自签名证书流量
4. **应急清理步骤**：
   - 断网隔离 → 进入安全模式 → 杀毒全盘扫描 → 删除恶意计划任务/服务/启动项 → 修复浏览器主页/快捷方式 → 修改所有账号密码（防血狐窃密） → 重启联网复查
5. **供应链侧溯源**：
   - 向多特下载站/相关分发平台提交样本与证据链，要求下架毒化包、追溯上传账号实名信息
   - 建立**软件分发渠道白名单机制**，企业环境禁止使用非官方渠道下载软件，推广 [[360-security-awareness-ransomware]] 中提到的“360软件管家”类可信分发工具

---

## 关联知识体系交叉引用

| 技术维度 | 关联页面 | 说明 |
|----------|----------|------|
| **僵尸网络/云控架构** | [[bazarloader-conti-ransomware-technical-analysis]]、[[cobalt-strike-beacon-staging-server-quake-scanning]]、[[360-quake-extended-threat-intelligence-application]] | C2 基础设施发现、Beacon 配置提取、威胁情报生产流程 |
| **软件供应链投毒** | [[supply-chain-attack-fundamentals]]、[[firmwaretotal-iot-firmware-analysis-platform]]、[[iot-firmware-backdoor-detection-analysis]] | 供应链攻击全景、固件/安装包自动化分析平台 |
| **持久化与计划任务** | [[windows-scheduled-task-persistence-techniques]]、[[schtask-persistence-tool]]、[[redteam-hw-opsec-guidelines]] | 高阶计划任务隐藏、OPSEC 红队规范 |
| **防御规避/免杀对抗** | [[memory-scanning-tools-evasion-techniques]]、[[inceptor-av-edr-evasion-framework]]、[[phantom-dll-hollowing-technique]]、[[process-injection-tampering-techniques]]、[[aceldr-technical-analysis]]、[[argument-spoofing-edr-evasion]]、[[dotnet-clr-usage-log-tampering-edr-evasion]] | 内存扫描对抗、EDR 绕过框架、模块加载伪装、进程镂空、PE 不落地执行、参数欺骗、.NET CLR 日志篡改 |
| **威胁情报与溯源** | [[threat-attribution-tracing-techniques]]、[[360-quake-search-syntax-usage-tips]]、[[quake-asset-discovery-jeecgboot-pentest-case-study]] | 攻击溯源全技术栈、空间测绘实战语法、资产发现案例 |
| **勒索/挖矿/窃密变现** | [[360-security-awareness-ransomware]]、[[revil-sodinokibi-pulse-secure-vpn-campaign-2020]] | 勒索软件演变与防御、大规模挖矿/窃密活动复盘 |

---

## 总结与启示

祸乱僵尸网络的三轮攻击活动，完整展示了**“成熟黑灰产团队 + 云控化运营 + 供应链投毒分发 + 多模块变现 + 定时反杀毒对抗”**的现代恶意软件全生命周期运营模式：

1. **分发渠道下沉**：从早期“捆绑推广软件”进化到**入驻主流下载站毒化正版安装包**，利用用户对知名下载站的信任，大幅降低感染成本，扩大受害面。
2. **架构工程化**：云控配置加密、模块化插件、定时任务调度、心跳上报、DGA 备用域名，体现成熟的恶意软件工程化开发与运维能力。
3. **对抗精细化**：**定时窗口规避杀软高峰期**是极具实战智慧的 TTP，将“用户活跃时杀软防护最强”这一防御假设反向利用，配合进程终止/排除路径/注册表篡改组合拳，显著提升落地存活率。
4. **变现多元化**：推广分成+流量暗刷+挖矿+主页劫持+弹窗广告+信息窃取（血狐协作）并行，**单台受害主机全生命周期价值最大化**。
5. **溯源难点**：加密通信、域名快速轮换、基础设施托管于海外云厂商、代码复用开源项目并深度改造，传统 IOC 匹配极易失效，**需依赖行为检测、空间测绘关联分析、威胁情报共享**构建纵深防御。

> **防御建议**：企业/个人应建立**“官方渠道获软 + EDR 行为阻断 + 网络威胁情报订阅 + 定期应急演练”**四位一体防线；安全厂商需加强对**软件分发供应链**的监管审计，推动建立安装包签名验证、透明分发日志等行业规范。

---

## 参考资料与情报来源

1. 360安全大脑微信公众号《多特下载站的用户们，你的电脑变慢了吗？》（2020-04-XX）
2. 360威胁情报中心《“祸乱”僵尸网络2019年攻击活动复盘报告》（内部情报，2019-10）
3. 微步在线威胁情报平台 `Huoluan` 家族画像页（持续更新）
4. VirusTotal / Hybrid Analysis 相关样本沙箱行为报告
5. MITRE ATT&CK® 技术映射：T1195.001 (Supply Chain: Compromise Software), T1053.005 (Scheduled Task), T1562.001 (Disable Security Tools), T1556.002 (Password Filter), T1176 (Browser Extensions), T1204.002 (Malicious File), T1497.001 (Virtualization/Sandbox Evasion), T1027 (Obfuscated Files), T1071.001 (Web Protocols), T1105 (Ingress Tool Transfer), T1499.001 (Resource Exhaustion: Cryptomining)

> **更新记录**：
> - 2020-05-01：初版创建，整合 2019.07/09 两轮攻击与 2020.04 多特下载站投毒事件
> - 后续将持续跟踪祸乱家族变种、基础设施变更、关联家族溯源进展，同步更新 IOC 与检测规则

---

## 来源

- [360数字安全-201909-202001_013](../sources/360数字安全-201909-202001_013.md)
