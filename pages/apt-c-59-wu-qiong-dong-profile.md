---
title: APT-C-59（芜琼洞）组织2021年攻击行动全景剖析
description: 深度解析APT-C-59（芜琼洞）组织2021年上半年针对东亚东南亚政府、智库、媒体、医疗等行业的攻击行动，涵盖CVE-2021-26411等0day漏洞利用、云盘投毒、鱼叉邮件等多种投递手段，完整攻击链技术细节、恶意载荷分析、归因特征与IOC情报。
category: ai-security
tags:
- APT-C-59
- 芜琼洞
- APT攻击
- 威胁情报
- 0day漏洞
- CVE-2021-26411
- 云盘投毒
- 鱼叉式钓鱼
- DLL劫持
- 白利用
- vmnat.exe
- 360高级威胁研究院
- 东亚东南亚
- 政府智库
- 医疗行业
- 媒体行业
- 归因分析
- IOC
date: 2021-06-15
updated: '2026-11-27'
---

## 概述

**APT-C-59（芜琼洞）** 是 360 高级威胁研究院在 2021 年上半年发现并命名的一个新 APT 组织。该组织最早攻击活动可追溯至 2020 年 8 月，主要针对 **东亚和东南亚地区** 的 **政府、智库、媒体、医疗** 等多个行业。其显著特征包括：

- 多次使用 **0day 漏洞**（如 CVE-2021-26411、浏览器伪协议 0day）
- 采用 **云盘投毒**、**鱼叉邮件** 等多元化投递手段
- 习惯利用 **vmnat.exe（VMware 组件）** 白文件进行 **DLL 劫持** 实现持久化与载荷加载
- 恶意载荷具备 **配置文件驱动**、**多层加密（XOR 0x5a + AES）**、**插件化下载执行** 等模块化设计
- 编译时间、PDB 路径、Cryptcat 残留字符串等暴露攻击者作息规律与身份线索

> **归因依据**：攻击行动未与已知 APT 组织关联，且两次行动均使用 0day，故编号为 APT-C-59，代号“芜琼洞”。

## 2021年上半年APT整体态势背景

根据 360 高级威胁研究院发布的《2021年上半年全球高级持续性威胁（APT）研究报告》：

- 全球公开报告数量 **492 篇**，涉及 APT 组织 **90 个**，首次披露组织 **17 个**，均超过去年同期
- **0day 漏洞利用数量已超过去年全年总和，达到历史新高**
- 勒索攻击呈现 **APT化趋势**，关键基础设施成为重点目标
- 境外 APT 组织针对中国攻击持续活跃，较去年同期大幅上升
- 360 累计发现 **46 个其他国家背景的 APT 组织**，监测到 **3600 多次对中国的国家级网络攻击**
- 上半年捕获曾对中国发起攻击的组织 **12 个**，其中首次发现 **2 个：APT-C-59（芜琼洞）、APT-C-60（伪猎者）**
- 针对中国的攻击重点行业：**政府、科研、国防军工**，其中来自东亚、南亚、东南亚的 APT 组织最为活跃
- **4 月南亚、东南亚疫情严重加剧期间，APT-C-59 等组织针对中国医疗卫生机构攻击异常活跃**
- ICT 供应链攻击威胁升级，出现针对中介招标代理机构的新型供应链攻击

## 攻击行动时间线

| 时间 | 投递方式 | 利用漏洞/手段 | 目标行业 | 备注 |
|------|----------|---------------|----------|------|
| 2020.08 | 浏览器伪协议 0day | 未公开 0day | 中国相关单位、越南地区 | 最早观测活动 |
| 2021.01 | 鱼叉邮件（含恶意链接） | **CVE-2021-26411**（IE 脚本引擎 0day） | 智库 | 与另一已知 APT 组织同期利用同一 0day |
| 2021.03 | 内部云盘投毒 | 恶意安装包替换（威速视频会议、Mythicsoft 文件搜索工具） | 媒体 | 攻击者已获云盘站点控制权或关键用户凭据 |
| 2021.05 | 鱼叉邮件（伪装邮箱安全升级通知） | 恶意插件安装包（DLL 劫持） | 医疗 | 伪装网易邮箱插件，利用 vmnat.exe 白文件 |

## 核心攻击技术细节

### 载荷投递方式深度解析

#### CVE-2021-26411 0day 漏洞利用（2021.01）
- **漏洞类型**：Internet Explorer 脚本引擎内存破坏漏洞
- **利用方式**：鱼叉邮件嵌入恶意链接，受害者点击触发浏览器漏洞落地
- **同期利用情况**：该 0day 在同一时间窗口内被 **另一已知 APT 组织** 同步利用，表明漏洞情报可能在黑灰产渠道流转或多方独立发现
- **关联参考**：[[apt-c-06-darkhotel-group-profile]] 中 Darkhotel 亦擅长利用浏览器 0day（如 CVE-2020-0674、CVE-2019-17026）

#### 云盘投毒（2021.03）
- **攻击面**：目标单位私有云盘站点（`https://yp.oa.xxx.cn/yunpan/index.php/apps/files/`）
- **前置条件**：攻击者已获云盘站点管理权限或核心用户凭据（需身份认证才能访问）
- **投毒对象**：办公环境常用软件安装包
  - 威速视频会议 `launcher_setup.exe`
  - Mythicsoft FileLocator Pro 8.5 `FileLocator Pro 8.5 Build 2912.exe` 及便携版 `FileLocatorProPortable.exe`
- **篡改手法**：保持图标、版本信息、数字签名等元数据一致；执行时释放正常安装包迷惑用户，后台静默运行恶意载荷
- **统一标识**：所有恶意安装包文件末尾均存在字符串 **`INTELHIPERPROJEC`**

| 产品 | 文件名 | MD5 | 编译时间 | 原安装包 MD5 |
|------|--------|-----|----------|--------------|
| 威速视频会议 | launcher_setup.exe | 95590e42eb5962ee579f3a75bd2d4f1d | 2021/1/19 19:19 | DDF4DCBD7139C2908F099B3B8B48E7EF |
| 威速视频会议 | launcher_setup.exe | d2ea8a53e5db1b1d78bdc08d66bc1cf6 | 2021/2/10 9:34 | DDF4DCBD7139C2908F099B3B8B48E7EF |
| Mythicsoft 文件搜索 | FileLocator Pro 8.5 Build 2912.exe | 0782A0D6313FBB19A61D1FDC59234812 | 2021/2/10 9:34 | 1F880A42EF85C626CB7263DC94A52C97 |
| Mythicsoft 文件搜索 | FileLocator Pro 8.5 Build 2912.exe | DA74F7B01965321E3DE86BEB59130B74 | 2021/1/19 19:19 | 1F880A42EF85C626CB7263DC94A52C97 |
| Mythicsoft 便携版 | FileLocatorProPortable.exe | 29F84B0C138F0A8C3B1F6C9A43911984 | 2021/2/10 9:34 | C3BAF093EAAF2098E080CB18A4D331DF |

#### 鱼叉邮件投递恶意插件（2021.05）
- **社工诱饵**：伪造“邮件客户端安全升级通知”
- **伪装目标**：网易邮箱正常插件
- **安装路径**：`C:\Program Files (x86)\Common Files\Netease\Webmail\plugins\`
- **恶意文件组成**：
  - `netcmplugin.dat`（配置文件）
  - `shfolder.dll`（劫持 DLL）
  - `npLBPlugin.dll`（后门核心模块）
  - 其余为正常文件用于掩护
- **执行链**：`nmplugin_setup.exe`（自解压）→ 释放文件 → `netcmplugin.exe`（实际为 **vmnat.exe**，VMware 签名白文件） → **DLL 劫持加载 `shfolder.dll`** → 加载 `npLBPlugin.dll` 后门
- **白利用特征**：`vmnat.exe` 拥有合法 VMware 数字签名，属于典型 **Living-off-the-Land Binaries (LOLBins)** 滥用案例

### 恶意载荷模块化架构分析

#### 后门核心模块（npLBPlugin.dll 等）
**功能**：信息收集上传、配置文件驱动执行、屏幕截图、文件释放执行、命令执行响应

**HTTP 通信协议结构**（multipart/form-data）：

| 阶段 | Content-Disposition 字段 | 含义 |
|------|--------------------------|------|
| 信息回传 | `name="link0"` 值 `P` / `name="info0"` 值 `xxx_2021` / `name="file"` 文件数据 | 受害者基础信息、系统文件列表等 |
| 压缩包下载请求 | `name="link0"` 值 `T` / `name="info0"` 值 `xxx_2021` | 请求下载后续载荷包 |
| 屏幕截图上传 | `name="link0"` 值 `I` / `name="info0"` 值 `xxx_2021` / `name="file"` 图片数据 | 定时截屏上传 |
| 命令执行响应 | `name="link0"` 值 `D` / `name="info0"` 值 `xxx_2021` | 命令执行结果回传 |

**本地配置文件字段**：

| 字段 | 说明 |
|------|------|
| `Cloud-Protection_CENTER` / `CENTER_T` | 加密字符串，通讯时间间隔 |
| `CENTER_P` | 加密字符串，C2 地址 |
| `CENTER_D` | 0/1，是否创建持久化计划任务 |
| `FILES` / `COUNT` | 压缩包内附加文件数量 |
| `FILE_x` | 文件释放路径映射 |
| `CON_CH` | T/F，是否重设 C2 与通讯间隔 |
| `SCREEN` | T/F，是否上传屏幕截图 |
| `AR` | 索引，为指定文件创建计划任务 |
| `EXECUTION` | 索引，执行 `forfiles.exe /p c:\windows\system32 /m notepad.exe /c` 启动指定文件 |

#### 多层加密体系
| 层级 | 算法 | 密钥/参数 | 用途 |
|------|------|-----------|------|
| 字符串混淆 | XOR 0x5a | 固定单字节 | 代码中敏感字符串加密，**家族重要特征** |
| 配置文件解密 | XOR 3 字节异或表 | 动态生成 | 远程下载配置文件解密 |
| 通信流量加密 | AES-256-CBC | Key: `472560CE0B4f755c126c9e54254f22DD` (MD5 of `dT3&8Ho7u@*aU^!O`)<br>IV: `0x00 * 16` | 受害者信息上传、压缩包下载、截图上传 |

> **注意**：不同样本 AES Key 大小写可能变化，但 Key 派生逻辑固定。

#### 白利用持久化与插件化下载器链
```
压缩包释放 → C:\ProgramData\Comms\VMWare\*
       ↓
SHFOLDER.DLL（通过计划任务 \Microsoft\Windows\NetTrace\GatherNetworkInfo 实现持久化）
       ↓
早期版本：直接加载下载器
最新版本：映射系统 adsnt.dll → 将下载器填充至映射内存 → 执行（内存级加载，无落地文件）
       ↓
下载器 → HTTPS 获取 C2 → 下载插件模块 → **注册表存储插件映像** → 反射加载执行
```
- **通信谨慎**：全程 HTTPS，插件映像仅存在注册表与内存，**磁盘无落地文件**，对抗取证分析
- **技术关联**：此类 **白文件 DLL 劫持 + 计划任务持久化 + 内存加载插件** 模式在 [[apt-c-06-darkhotel-group-profile]]、[[apt-c-42-wellmess-magic-mouse]]、[[thinmon-backdoor-framework-technical-analysis]] 中均有类似变体

#### 反弹 Shell 辅助模块（VMCret.exe）
- **来源**：基于 **Cryptcat**（加密版 Netcat，`http://cryptcat.sourceforge.net/info.php`）二次开发
- **修改点**：硬编码连接 IP、硬编码执行 `cmd.exe`
- **调试字符串**：多处以 `Intel x86/64 uplink` 开头，暂无已知攻击关联
- **定位**：非主攻击链核心模块，早期行动中亦出现类似样本，疑为应急备用通道

## 归因特征与攻击者画像

### 编译时间作息分析
统计所有样本编译时间，活跃时段集中在 **UTC+8 至 UTC+9 时区** 正常工作时间（约 09:00-19:00），符合 **中国临近地区（东亚/东南亚）作息**。

### 代码与元数据泄露的身份线索
| 线索类型 | 内容 | 推断价值 |
|----------|------|----------|
| PDB 路径 | `D:\5. Source\BR\Mulan\Mulan\Release\Win32Project.pdb` | 项目代号“Mulan”，目录结构暗示版本化管理流程 |
| Cryptcat 调试残留 | `#wangshaoliu`、`#superbit_host`、`#NONPROFIT_JP` | 疑似开发者昵称/主机名/项目标签，`_JP` 可能关联日语环境或伪装 |

### 基础设施关联
- C2 域名托管于动态 DNS 服务（`mooo.com`、`.sh` 等）
- 部分 C2 IP 与历史[[apt-c-06-darkhotel-group-profile]]、[[apt-c-42-wellmess-magic-mouse]] 基础设施无直接重叠，但**战术手法高度趋同**（0day 利用、白利用、内存加载）

## IOC 情报汇总

### 网络指标
| 类型 | 值 | 备注 |
|------|-----|------|
| C2 IP:Port | 62.112.8.79:13 | |
| | 37.120.140.233:65505 | |
| | 190.2.147.128:80 | |
| | 88.150.227.110:80 | |
| | 66.70.220.100:25/443/65505 | 多端口复用 |
| | 89.38.99.11:80/8443 | |
| C2 域名 | common.js.ftp.sh | |
| | hao.360.mooo.com | 伪装 360 域名 |
| | itoxtlthpw.com | |
| C2 URL | https://common.js.ftp.sh/ee/en.html | |
| | http://hao.360.mooo.com/cloud/360log/safemon.php | 伪装 360 日志上报路径 |
| | http://190.2.147.128/sangfor/cloud/edrTL.php | 伪装深信服 EDR 路径 |
| | http://itoxtlthpw.com/html/act/license.php | |

### 样本哈希（SHA256/MD5）
```text
# 恶意安装包
95590e42eb5962ee579f3a75bd2d4f1d
d2ea8a53e5db1b1d78bdc08d66bc1cf6
0782A0D6313FBB19A61D1FDC59234812
DA74F7B01965321E3DE86BEB59130B74
29F84B0C138F0A8C3B1F6C9A43911984

# 后门/下载器/插件模块
7fbdf64d370f60c1b375989579a9466f
64a44595dbe1c19d1a666ea92b80e2ea
fe39b7713f040e839f54edc42af7b63a
63b80446ff4cefa9db70f6cdffaa6a05
256fddb1ba3742b68935fa0b2af433d5
```

### 文件系统工件
- 释放目录：`C:\ProgramData\Comms\VMWare\*`
- 插件安装目录：`C:\Program Files (x86)\Common Files\Netease\Webmail\plugins\`
- 计划任务路径：`\Microsoft\Windows\NetTrace\GatherNetworkInfo`
- 特征字符串：文件末尾 `INTELHIPERPROJEC`

### 注册表工件
- 插件映像存储键值（下载器写入，具体路径随样本变化）

## 检测与防御建议

### 网络层面
- **流量特征**：HTTPS 连接至上述 C2 IP/域名；multipart/form-data 上传含 `link0`/`info0` 固定字段；AES 加密载荷固定包头结构（固定编码+时间戳+填充字节+AES 密文）
- **域名伪装**：警惕 `hao.360.mooo.com`、`/sangfor/cloud/` 等伪装安全厂商路径的域名/URI
- **空间测绘关联**：可通过 [[360-quake-wechat-archive-202011-202304]]、[[cobalt-strike-team-server-quake-scanning]] 等网络空间测绘能力回溯关联基础设施

### 终端层面
- **白利用监控**：重点监控 `vmnat.exe`、`netcmplugin.exe` 等 VMware 签名程序的异常子进程、DLL 加载（特别是 `shfolder.dll`、`adsnt.dll`）、计划任务创建
- **路径异常**：`C:\ProgramData\Comms\VMWare\`、`C:\Program Files (x86)\Common Files\Netease\Webmail\plugins\` 非标准路径释放可执行文件
- **计划任务**：`\Microsoft\Windows\NetTrace\GatherNetworkInfo` 被修改添加 Action
- **注册表异常**：大量二进制数据写入非标准键值（插件映像存储）

### 邮件与供应链
- **鱼叉邮件**：警惕“安全升级通知”、“补丁安装”主题邮件，附件为自解压安装包
- **云盘投毒**：强化内部云盘/文件服务器访问控制、完整性校验（哈希比对）、软件分发签名验证流程

### 威胁狩猎
- **YARA 规则构建要素**：
  - 字符串 `INTELHIPERPROJEC`
  - XOR 0x5a 解密后的敏感字符串（C2 域名、配置字段名）
  - Cryptcat 调试字符串 `Intel x86/64 uplink`、`#wangshaoliu`
  - PDB 路径 `Mulan\Mulan\Release\Win32Project.pdb`
  - AES Key 常量 `472560CE0B4f755c126c9e54254f22DD`

## 关联 APT 组织对比

| 组织 | 代号/编号 | 典型 0day | 白利用偏好 | 目标地区/行业 | 关联页面 |
|------|-----------|-----------|------------|---------------|----------|
| **APT-C-59** | 芜琼洞 | CVE-2021-26411、浏览器伪协议 0day | vmnat.exe (VMware) | 东亚/东南亚·政府/智库/媒体/医疗 | **本页** |
| **APT-C-06** | Darkhotel | CVE-2020-0674、CVE-2019-17026、CVE-2017-11882 | 多样（Office、浏览器、VPN 客户端） | 东亚/全球·政府/酒店/供应链 | [[apt-c-06-darkhotel-group-profile]]、[[darkhotel-apt-c-06-group-profile]] |
| **APT-C-42** | WellMess/魔鼠 | VPN 客户端 0day 供应链 | Go/.NET 双平台、HTTP 状态码 C2 | 全球·疫苗研发/政府/供应链 | [[apt-c-42-wellmess-magic-mouse]] |
| **APT-C-55** | Kimsuky | HWP 漏洞、宏/VBS | 云盘中转、失陷服务器作测试场 | 朝鲜半岛·政府/智库/军事 | [[apt-c-55-kimsuky-group-profile]]、[[hwp-vulnerability-exploitation-north-korea]] |
| **APT-C-34** | 黄金雕 | Hacking Team RCS、NSO Pegasus 采购 | 物理 USB 投递、无线电监听 | 中亚/俄语系·政府/军事 | [[golden-eagle-apt-c-34]] |
| **APT-C-01** | 毒云藤 | CVE-2017-11882 | Poison Ivy/ZxShell/gh0st RAT | 中国·政府/国防/航天/科研 | [[apt-c-01-poison-cloud-vine-profile]] |

> **趋势观察**：APT-C-59 与 Darkhotel、WellMess 等组织在 **0day 获取能力、白利用持久化、内存级插件加载** 等战术上高度趋同，反映出高级威胁行动者工具链趋同化、模块化、商品化（或共享上游供应商）的态势。

## 参考与致谢
- 报告来源：360 高级威胁研究院微信公众号原文《2021年上半年全球高级持续性威胁（APT）研究报告》
- 360 高级威胁研究院隶属 360 政企安全集团，专注高级威胁发现、防御、处置与研究，曾率先捕获“双杀”“双星”“噩梦公式”等多起 0day 在野攻击，独家披露多个国家级 APT 组织高级行动
- 相关威胁情报已汇聚至 [[360-security-brain-ai-cloud-threat-intelligence]]、[[360-cert-wechat-archive-201408-202303]] 等知识库

---

**标签**：#APT-C-59 #芜琼洞 #APT攻击 #威胁情报 #0day漏洞 #CVE-2021-26411 #云盘投毒 #鱼叉式钓鱼 #DLL劫持 #白利用 #vmnat.exe #360高级威胁研究院 #东亚东南亚 #政府智库 #医疗行业 #媒体行业 #归因分析 #IOC

## 来源

- [360数字安全-202009-202112_041](../sources/360数字安全-202009-202112_041.md)
