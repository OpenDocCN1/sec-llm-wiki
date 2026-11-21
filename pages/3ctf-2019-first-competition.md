---
title: 首届3CTF网络安全职业技能大赛全纪录：从万人初赛到线下决赛
description: 详细记录2019年首届360杯网络安全职业技能大赛（3CTF）全流程：万人线上初赛题型分布、理论题与CTF夺旗赛况、500强晋级名单、自主研发竞赛平台亮相；线上复赛12道题目类型、Writeup审核机制、百强晋级名单及决赛奖励政策；决赛靶场渗透实况、前三名获奖选手、360网络安全大学人才培养战略与校企合作模式。
category: program-analysis
tags:
- 3CTF
- '360'
- 网络安全大赛
- CTF
- 人才培养
- 360网络安全大学
- 西安电子科技大学
- 攻防对抗
- 靶场环境
- 网络空间安全
date: 2019-10-19
updated: '2026-11-21'
---

## 概述

2019年，由陕西省委网信办指导、360集团主办、西安电子科技大学协办的**首届360杯网络安全职业技能大赛（3CTF）**正式启动。大赛历经**万人线上初赛（10月19日）**、**500强线上复赛（11月2日）**、**百强Writeup审核（11月5日）**，最终决出百强选手进入**11月30日线下决赛**。本次大赛以**培养优秀网络安全技术人才**为核心目标，旨在打造网络安全技术交流平台，打通人才培养与行业需求之间的沟通桥梁，为国家网络安全事业输送优秀人才。

## 赛事组织架构

| 角色 | 单位/人员 |
|------|-----------|
| 指导单位 | 陕西省委网信办 |
| 主办单位 | 360集团 |
| 协办单位 | 西安电子科技大学 |
| 评审组组长（决赛） | 秦涛（西安交通大学计算机系副教授） |
| 致辞嘉宾（决赛） | 杨超（西安电子科技大学网络空间安全学部副主任）、杜廷龙（360网络安全大学西安校区负责人） |

## 赛制与规则

### 选拔流程全景
1. **线上初赛（10月19日）**：万人参与，理论题+CTF夺旗双轨并行，决出500强。
2. **线上复赛（11月2日）**：500强选手同台竞技，9小时CTF夺旗，决出百强。
3. **Writeup审核（11月5日）**：评审组对参赛队员24小时内提交的Writeup进行审核，确定最终晋级名单。
4. **线下决赛（11月30日）**：百强选手集结西安，靶场渗透模式决出最终排名。

---

## 线上初赛详情（2019-10-19）

### 参赛规模与平台
- **参赛人数**：突破**万人**新高
- **竞赛平台**：360**自主研发**的「360网络安全攻防演练创新竞赛平台」
  - 基于360多年网络攻防技术与经验积累
  - 以实训、实战场景为基础，以人才培养和锻炼为核心开发
  - 具备学习、训练、比赛、实战模拟等功能

### 赛题体系与考察维度
初赛采用**理论题 + CTF夺旗**双轨制，总时长6小时（09:00-15:00）：

#### 理论题（09:00-10:00，共100道）
主要涉及六大知识域：
| 知识域 | 核心考点 |
|--------|----------|
| 计算机网络 | 协议栈、路由交换、网络架构 |
| 协议分析 | TCP/IP、HTTP/HTTPS、DNS、SMTP等协议深度解析 |
| Web安全 | OWASP Top 10、注入/XSS/CSRF/文件上传等漏洞原理 |
| 中间件安全 | Tomcat、Nginx、Apache、WebLogic、JBoss等配置与漏洞 |
| 系统安全 | Linux/Windows内核、权限模型、加固基线、入侵检测 |
| 主机防护 | 端点防护、HIDS/EDR原理、恶意代码查杀、免疫机制 |

> **理论题榜单前三**：
> - **第一名**：HeartSky（杭州电子科技大学）、iv4n（中国矿业大学）并列
> - **第二名**：FXTi（中国矿业大学）、吃饭去（在职人员）并列
> - **第三名**：L3the（中国矿业大学）

#### CTF夺旗题（10:00-15:00）
主要涉及五大技术方向：
| 技术方向 | 核心考点 | 关联知识页面 |
|----------|----------|--------------|
| Web安全 | SQL注入、XSS、文件上传、逻辑漏洞、SSRF、反序列化 | [[xd-security-pentest-basic-stage-notes]]、[[php-webshell-fundamentals-chopper-analysis]] |
| 数据包分析 | 流量还原、协议深度解析、异常流量识别、取证溯源 | [[ettercap-arp-mitm-practical-guide]]、[[usb-hid-traffic-forensics]] |
| 取证分析 | 磁盘/内存取证、日志审计、痕迹溯源、时间线重建 | [[xd-security-incident-response-notes]]、[[threat-attribution-tracing-techniques]] |
| 隐写术 | 图片/音频/视频隐写、盲水印提取、LSB/频域/文件结构隐写 | [[confession-puzzle-multi-layer-cipher-walkthrough]]、[[bailu-ctf-2023-writeup]] |
| 加解密编码 | 古典/现代密码、编码变换、密码攻击、密钥恢复 | [[hec-cup-2021-crypto-writeup]]、[[crypto-basics-xor-stream-cipher-tutorial]] |

### 赛况实时回顾
| 时间节点 | 关键事件 |
|----------|----------|
| 09:00 | 理论题开赛，万余名选手同场竞技 |
| 10:00 | 理论题结束，HeartSky与iv4n并列理论题最高分 |
| 10:39 | **iopr** 拿下CTF赛题**一血**，冲刺积分榜第一 |
| 10:51 | **吃饭去** 快速反击并开始领跑 |
| 11:32 | **f4ck** 通过CTF题反超积分第一，并保持2小时 |
| 14:03 | hghhgghhg、Milu、ThTsOd、少女始末旅行、哒君 奋力追赶，冲刺榜单首页 |
| 15:00 | 系统关闭，初赛结束。**吃饭去** 以**总积分838分**占据榜单首位 |
| 15:30 | 经评审组、竞赛组、平台组、会务组确认，**前500名榜单正式出炉** |

### 500强晋级名单
> 完整500强名单见赛事官方公告图片（文章末尾附三张名单截图）。500强选手将于11月2日进入复赛CTF夺旗战场。

---

## 线上复赛实况回顾（2019-11-02）

### 复赛题目体系（12道题目）
复赛题目覆盖CTF核心技术栈，具体类型涉及：
- **Web安全**
- **数据包分析**
- **取证分析**
- **隐写术**
- **加解密编码**
- **逆向工程**
- **PWN（二进制漏洞利用）**
- **移动APP安全**

> 赛中500强选手多次上演绝杀翻盘、拉锯领先，竞争极其激烈。

### 复赛考察维度对照表
| 技术方向 | 核心考察点 | 关联知识页面 |
|----------|------------|--------------|
| Web安全 | 注入、XSS、文件上传、逻辑漏洞等 | [[xd-security-pentest-basic-stage-notes]]、[[php-webshell-fundamentals-chopper-analysis]] |
| 数据包分析 | 流量还原、协议分析、异常检测 | [[ettercap-arp-mitm-practical-guide]]、[[usb-hid-traffic-forensics]] |
| 取证分析 | 磁盘/内存取证、日志审计、痕迹溯源 | [[xd-security-incident-response-notes]]、[[threat-attribution-tracing-techniques]] |
| 隐写术 | 图片/音频/视频隐写、盲水印提取 | [[confession-puzzle-multi-layer-cipher-walkthrough]]、[[bailu-ctf-2023-writeup]] |
| 加解密编码 | 古典/现代密码、编码变换、密码攻击 | [[hec-cup-2021-crypto-writeup]]、[[crypto-basics-xor-stream-cipher-tutorial]] |
| 逆向工程 | 反混淆、算法还原、虚拟机保护分析 | [[0w1club-ctf-re-writeup-beginner-challenges]]、[[android-shelling-unshelling-techniques]] |
| PWN | 栈/堆利用、ROP、沙箱逃逸、内核提权 | [[attack-defense-world-pwn-writeup]]、[[heap-overflow-principles-unlink-exploitation]] |
| 移动APP安全 | Android/iOS逆向、加固对抗、Hook框架 | [[android-launchanywhere-accountmanager-bypass]]、[[cycript-ios-runtime-analysis-modification]] |

### 晋级机制
- **比赛时长**：9小时
- **审核机制**：赛后24小时内提交Writeup，评审组审核确定百强名单（11月5日公布）
- **晋级结果**：最终排名前一百位的选手进入决赛，于11月30日线下决战

---

## 决赛实况记录（2019-11-30）

### 决赛环境与计分规则
- **靶场平台**：360综合靶场
- **环境模拟**：真实企业网络环境，部署相应网络设备、操作系统、服务等
- **攻击目标**：入口机器 → 横向渗透 → 完整攻击网络拓扑
- **Flag分值**：每个 Flag 1000 分
- **排名规则**：分值相同时，按提交 Flag 时间先后排名

### 决赛技术栈覆盖
360综合靶场模拟真实企业网络环境，覆盖：
- 网络设备配置与攻击面
- 操作系统漏洞利用
- 服务层横向移动技术
- 内网渗透完整攻击链

### 决赛考察能力维度
| 能力维度 | 对应技术点 | 关联实战页面 |
|----------|------------|--------------|
| 信息收集 | 资产发现、端口扫描、服务识别 | [[src-asset-collection-vulnerability-hunting-workflow]]、[[vulnerability-mining-recon-aiqicha-fofa]] |
| 漏洞利用 | 入口机器拿下、提权、凭证获取 | [[shiro-internal-penetration-case-study]]、[[vulnhub-doubletrouble-writeup]] |
| 横向移动 | 内网穿透、域控制、横向渗透 | [[internal-network-pivoting-techniques]]、[[xd-security-internal-network-penetration-notes-day67-68]] |
| 拓扑还原 | 网络拓扑映射、攻击路径复现 | [[cobalt-strike-beacon-staging-server-quake-scanning]]、[[360-quake-attacker-oriented-features]] |
| 实战效率 | Flag 提交时序、并行攻击能力 | [[xd-security-awd-competition-strategies]]、[[aiiod-awd-framework-analysis]] |

### 关键时间节点
| 时间节点 | 关键事件 |
|----------|----------|
| 赛后第11分钟 | 选手"吃饭去"拿下**一血** |
| 赛后30分钟 | 选手"请换个昵称试试吧"率先攻破第一台靶机，获6枚 Flag，持续领跑 |
| 赛中 | 选手"Dr_967"连续攻破第一台靶机，闯入前10名 |
| 下午16:00 | "请换个昵称试试吧"率先突破第二台靶机，最终锁定**冠军** |

### 获奖选手（前三名）
1. **冠军**：请换个昵称试试吧
2. **亚军**：Dr_967
3. **季军**：吃饭去

> 完整50强名单见赛事官方公告，前50名均获得奖金及企业 Offer 直通机会。

### 奖励政策
| 阶段 | 名次 | 奖励内容 |
|------|------|----------|
| **线下决赛** | 前4名 | 直接获得360 Offer，受邀上台分享攻击思路与方法 |
| **线下决赛** | 前50名 | 奖金、360联合多家企业提供的 Offer 直通车、360技能认证证书 |
| **线下决赛** | 前100名 | 晋级决赛资格，参与顶级靶场渗透实战 |

---

## 360网络安全大学：人才培养战略定位

### 核心使命
作为360集团旗下**面向网络安全领域人才培养的唯一官方机构**，360网络安全大学通过大赛实现：
- 激发大众对网络安全的兴趣
- 提升全民网络安全意识
- 提高社会对网络安全行业的关注
- 为国家网络安全人才培养提供有力支撑
- 健全网络安全人才培养体系建设

### 校企合作模式
杜廷龙（360网络安全大学西安校区负责人）表示，未来将继续同国内多所高校展开深度合作，通过以下模式实现**协同育人**：
- **共建学院专业**
- **提供实训教学环境**
- **开展师资培养**
- **整合双方优质资源**

### 战略背景
> "大安全时代已经到来，大到国家安全、基础设施安全，小到家庭安全，都会受到网络攻击的影响，最终牵动整个社会安全。" —— 杜廷龙

杨超教授指出：网络空间已成**第五空间**，建设网络强国需"聚天下英才而用之"，延揽、储备、锻炼网信领域特殊人才，挖掘培养有天赋的青少年网信人才。

---

## 行业影响与后续演进

### 安全人才生态布局
| 板块 | 代表性实践 | 关联页面 |
|------|------------|----------|
| 赛事选拔 | 3CTF、天府杯（360 Vulcan 团队夺冠） | [[360-vulcan-team-vulnerability-research]] |
| 威胁情报 | 360 Quake 网络空间测绘平台 | [[360-quake-attacker-oriented-features]]、[[360-quake-extended-threat-intelligence-application]] |
| 漏洞研究 | 360 Vulcan 团队 0day 挖掘、漏洞赏金项目 | [[360-vulcan-team-vulnerability-research]]、[[cve-2019-5544-vmware-openslp-rce]] |
| 工程化培训 | 360 技术训练营（容器技术专题） | [[360-tech-training-camp-9th-container-technology]] |
| 社区运营 | 360 SRC 白帽子激励（节日营销案例） | [[360-src-dragon-boat-festival-2023]] |

### 对标赛事对比
| 赛事 | 主办方 | 定位 | 备注 |
|------|--------|------|------|
| **3CTF** | 360 + 高校 | 职业技能大赛、人才选拔 | 首届2019年，初赛+复赛+决赛三阶段，侧重实战渗透 |
| **XCTF** | 百度/阿里/永信等 | 国际联赛、AWD模式 | [[xctf-2017-finals-writeup]]、[[xctf-nanjing-station-jiangsu-talent-forum]] |
| **强网杯** | 工信部/公安部 | 国家级、顶尖对抗 | 更高规格、国家队选拔 |

---

## 知识图谱交叉引用

### 生态体系
- [[360-vulcan-team-vulnerability-research]] — 360 Vulcan 团队漏洞研究体系与天府杯实战
- [[360-quake-attacker-oriented-features]] — 360 Quake 红蓝对抗实战能力
- [[360-src-hacker-house-iot-challenges-writeup]] — 360 SRC 黑客屋 IoT 实战挑战
- [[360-tech-training-camp-9th-container-technology]] — 360 技术训练营工程化培训
- [[360-vulpecker-2016-android-vulnerability-yearend-review]] — 360 Vulpecker 移动安全年终盘点

### CTF/竞赛体系
- [[xctf-2017-finals-writeup]] — XCTF 2017 总决赛 Gamebox 模式
- [[xctf-nanjing-station-jiangsu-talent-forum]] — XCTF 南京站人才培养论坛
- [[xd-security-awd-competition-strategies]] — AWD 赛制策略与蓝队防御体系
- [[0w1club-week11-crypto-re-pwn-training]] — 0w1Club 赛前密码学/逆向/PWN 培训

### 实战技术体系
- [[internal-network-pivoting-techniques]] — 内网横向移动、C2 隧道、凭证复用
- [[shiro-internal-penetration-case-study]] — Shiro RCE 实战内网渗透全链路
- [[vulnhub-doubletrouble-writeup]] — Shellshock + Dirty COW 提权靶机复现
- [[cobalt-strike-beacon-staging-server-quake-scanning]] — C2 基础设施测绘与威胁情报

---

## 结语

首届 3CTF 大赛通过**万人初赛（理论+CTF双轨） → 500强复赛（12道全栈题目） → Writeup审核 → 百强决赛（靶场渗透）**的完整赛制，构建了从基础理论筛选到实战技能验证的完整人才选拔链路。大赛不仅是一场技术竞技，更是 **360网络安全大学"以赛促训、以赛育人"战略的落地实践**。

值得关注的创新点：
1. **自主研发竞赛平台**：基于360实战攻防经验构建，集学习、训练、比赛、实战模拟于一体
2. **双轨制初赛设计**：理论题考察知识广度，CTF题考察实战深度，双维度画像选手能力
3. **产教融合闭环**：从高校选拔、企业培训、实战靶场到直通 Offer，打通人才供给与需求端

随着 5G、万物互联时代到来，网络空间安全人才缺口持续扩大，此类**实战化、产教融合**的选拔培养模式将成为行业主流。3CTF 作为 360 安全人才生态的重要入口，未来有望形成常态化赛事品牌，持续为国家网络安全事业输送高素质实战人才。

---

**相关阅读建议**：
- 关注 [[360-vulcan-team-vulnerability-research]] 了解 360 核心技术团队的 0day 实战能力
- 参考 [[xd-security-awd-competition-strategies]] 掌握 AWD 赛制下的攻防平衡策略
- 查阅 [[internal-network-pivoting-techniques]] 深化内网渗透横向移动技术栈
- 结合 [[360-quake-attacker-oriented-features]] 学习红蓝对抗中的资产测绘实战应用
- 复习初赛/复赛八大技术方向对应的核心知识页面，构建全栈 CTF 能力模型

## 来源

- [360数字安全-201909-202001_207](../sources/360数字安全-201909-202001_207.md)
