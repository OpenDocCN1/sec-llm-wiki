---
title: 2020上半年PC端网络安全威胁Top 10盘点
description: 360安全大脑发布的2020年上半年度PC端网络安全威胁十大趋势盘点，涵盖勒索病毒、挖矿蠕虫、钓鱼邮件、VPN漏洞、远程会议风险、隔离网络突破、横向渗透、供应链污染、虚拟机逃逸、BadUSB攻击等核心威胁及防御建议
category: ai-security
tags:
- 360安全大脑
- PC端安全
- 威胁情报
- 勒索病毒
- 挖矿木马
- 钓鱼邮件
- VPN漏洞
- 远程办公安全
- 隔离网络突破
- 横向渗透
- 供应链攻击
- 虚拟机逃逸
- BadUSB
- 2020年
date: 2020-07-01
updated: '2026-11-22'
---

# 2020上半年PC端网络安全威胁Top 10盘点

> 来源：360安全大脑微信公众号，2020年7月发布

## 概述

2020年上半年，受全球疫情影响，网络攻击活动显著活跃。360安全大脑梳理监测数据，提炼出针对PC端的十大网络安全威胁趋势：勒索病毒持续领跑、挖矿蠕虫与驱动类木马高位运行、钓鱼邮件借疫情之势、VPN与远程协作软件成新攻击面、隔离网络突破技术现身、横向渗透手法标准化、供应链污染配合感染型病毒、虚拟机逃逸免杀新招、BadUSB变形虫物理社工攻击。本页面结构化沉淀十大威胁技术细节、典型案例及360安全大脑防御建议，并与既有威胁情报、漏洞分析、红蓝对抗等知识页建立交叉引用。

## 威胁榜单详解

### TOP 1 勒索病毒独占鳌头

**核心趋势**
- 变种常态化、增长不可收拾，近两年制造门槛持续降低（PHP、Python、脚本语言均可编写）
- **RaaS（勒索软件即服务）模式盛行**，暗网与地下论坛供应商增多，攻击成本大幅降低
- 攻击目标从C端全面转向大型B端企业，动辄数百万美元赎金

**典型家族与增长态势**
- GandCrab家族一年半获利20亿美元，激励新家族涌现
- 上半年占比最高家族增长曲线呈指数级上升

**关联知识**
- [[360-2019-ransomware-annual-review|2019勒索病毒年度复盘]]：GandCrab、GlobeImposter、Crysis、Buran、LockerGoga、MegaCortex、Ryuk等家族技术演进
- [[buran-ransomware-technical-analysis|Buran勒索病毒技术分析]]：RDP爆破手动投毒、RSA+RC4混合加密、注册表持久化、卷影删除、日志清理全链路
- [[nemty-ransomware-technical-analysis|Nemty勒索病毒分析]]：RaaS运营模式、与JSWorm关联、RDP暴力破解与RIG EK双传播链
- [[360-security-awareness-ransomware|勒索病毒防范指引]]：Stop、Phobos、GlobeImposter三大家族占比超七成、跨境下载破解软件为主感染途径、360解密大师支持800+家族免费解密

### TOP 2 挖矿、蠕虫与驱动类传统木马屹立涛头

**挖矿木马**
- 主流形态：PowerShell无文件攻击
- 活跃家族：驱动人生木马（DTLMiner）、匿影、BlueHero、MyKings
- 特征：更新频率高、混淆严重、活跃度受虚拟货币价格影响
- DTLMiner三次重大更新分别加入：疫情主题邮件蠕虫模块、SMBGhost漏洞检测攻击模块，更新节点与重大漏洞披露/EXP公布高度同步
- 利用武器库：蠕虫级漏洞、文档类漏洞、远程命令执行类服务器漏洞，实现大规模“AOE范围伤害”

**驱动类木马**
- 上半年感染量达370万，较2019年下半年显著增长
- 盈利模式：劫持浏览器主页、流量暗刷
- 代表家族：麻辣香锅、祸乱
- 传播渠道：系统激活工具、装机盘、私服微端、下载站（“后花园”）
- 对抗升级：更新周期缩短、黑名单转白名单机制（仅允许系统模块加载）、利用时间戳/签名限制杀软驱动加载

**关联知识**
- [[360-nirvan-team-synology-nas-vulnerabilities-poc2019|Nirvan Team Synology NAS漏洞披露]]：挖矿/勒索软件攻击面分析
- [[critical-infrastructure-cyber-attack-trends|关键基础设施网络攻击趋势]]：挖矿木马在能源、制造行业横向传播实例

### TOP 3 钓鱼邮件攻击趁火打劫

**攻击背景**
- 疫情恐慌构造“天时地利”，COVID-19、Coronavirus、nCov等关键词攻击全球激增
- 360安全大脑拦截响尾蛇、海莲花、Kimsuky、Lazarus、Patchwork等多个境外APT组织疫情主题样本

**伪装手法**
- 伪造世卫组织安全建议、疫情通报、疫苗申请、补助计划
- 社会工程学诱导点击带毒附件，植入远控/窃密木马
- DTLMiner将“COVID-19”制成邮件蠕虫大范围传播

**典型APT组织画像**
- [[apt-c-08-mobile-attack-analysis|APT-C-08蔓灵花]]：移动端APT攻击链条与C2基础设施
- [[darkhotel-apt-c-06-group-profile|Darkhotel (APT-C-06)]]：Thinmon后门框架、供应链投毒/水坑攻击/VPN劫持
- [[golden-eagle-apt-c-34|黄金雕 (APT-C-34)]]：中亚俄语系组织、Hacking Team/NSO军火采购、物理USB投递、无线电监听
- [[lazarus-group-apt-operations|Lazarus Group朝鲜APT]]：Dtrack恶意软件、域控渗透、MBR Wiper破坏性载荷、针对印度核电站/航天机构
- [[gamaredon-apt-ukraine-targeting|Gamaredon]]：武器化文档模板注入、VBA宏/VBScript持久化、动态DNS C2

**关联知识**
- [[sha-zhu-pan-fraud-analysis|杀猪盘诈骗全链路分析]]：钓鱼邮件在电信诈骗初始接入中的作用
- [[360-liewang-platform-cybercrime-investigation|360猎网平台反诈实战]]：拦截疫情主题钓鱼邮件、协助公安溯源打击

### TOP 4 VPN安全隐患异军突起

**远程办公催生攻击面**
- 仓促上线VPN成为企业内网访问核心入口，脆弱性长期被诟病
- 上半年国内外VPN漏洞攻击事件高发，多个境外APT组织以VPN缺陷为跳板发起大规模攻击

**典型攻击链**
1. 弱口令爆破/漏洞利用入侵VPN服务器
2. 劫持VPN升级流程下发远控木马
3. 员工居家升级客户端时木马顺势植入
4. 窃取内网账号密码，直达核心资产与敏感数据

**关联知识**
- [[doh-impact-enterprise-dns-security|DoH协议对企业DNS安全的影响]]：加密流量绕过传统VPN/防火墙检测
- [[remote-work-security-covid19-20200210|疫情期远程办公安全最佳实践]]：八条企业/个人防护建议
- [[360-enterprise-security-wechat-archive-2020|360企业安全2020年档案]]：七夕防诈宣传周、信创版浏览器、ISC 2020医疗网络安全方案

### TOP 5 远程会议与即时通讯暗藏危机

**Zoom等软件典型风险**
- 弱口令/默认配置下未受邀加入会议 → 信息泄漏
- 早期版本未实现真正端到端加密、算法强度弱
- 多个高危漏洞被披露并被恶意利用
- 会议视频数据存放于公开可访问的AWS存储桶，自动命名规则导致可被搜索下载
- 远程视频软件被捆绑WebMonitor远控、CoinMiner挖矿木马传播

**关联知识**
- [[360-iot-security-wechat-archive-201908-202107|360 IoT安全档案]]：视频会议设备固件安全、供应链风险
- [[360-tianxun-wireless-intrusion-defense|360天巡无线入侵防御]]：企业级无线热点监测、非法热点屏蔽、外部入侵预警

### TOP 6 “隔离网络突破”另辟蹊径

**Ramsay恶意软件技术复盘（ESET披露，360跟踪分析）**
- 目标：物理隔离网络（保密网/专网/特种网）
- 核心媒介：可移动磁盘（U盘）、PDF/DOC/EXE文件
- 攻击流程：
  1. 钓鱼邮件投递漏洞附件 → 感染员工外网电脑
  2. 下发定制版感染隔离网木马 → 通过U盘/文件在内网扩散
  3. 利用管理员与员工工作接触（共享文件/U盘）感染管理员设备
  4. 管理员将受感染U盘插入隔离网设备 → 隔离网失陷
  5. 木马在隔离网内横向扩散、窃密、写入U盘/带指令文档
  6. 数据随U盘带出 → 外网驻留程序提取上传给攻击者

**隐蔽性与威胁**
- 全流程利用USB/文档常见媒介，极高隐蔽性
- 目标多为政企机构，虽仍在研发阶段但不容小觑

**关联知识**
- [[critical-infrastructure-cyber-attack-trends|关键基础设施攻击趋势]]：震网病毒内鬼U盘投递细节、物理隔离网络突破历史案例
- [[360-security-brain-ai-cloud-threat-intelligence|360安全大脑威胁情报云]]：多源数据融合溯源APT攻击链

### TOP 7 横向渗透技术靡然成风

**统计数据**
- 上半年累计拦截横向渗透攻击 **150万+ 次**

**典型手法与案例**
| 手法 | 典型恶意软件/组织 | 技术细节 |
|------|------------------|----------|
| WMI远程执行 | MyKings僵尸网络 | 远程执行WMI进行横向渗透 |
| PsExec | GlobeImposter勒索病毒 | 利用PsExec横向移动 |
| WinRM服务 | 通用 | 远程管理服务滥用 |
| 启动目录植入 | 通用 | 拷贝病毒到自启动目录，重启/登录触发 |
| 远程创建服务 | 通用 | SCM远程安装服务 |
| 远程计划任务 | 通用 | SchTasks/AT远程调度 |
| 远程注册表操作 | 通用 | 修改Run键值、Image File Execution Options |
| 远程COM接口调用 | 通用 | DCOM横向移动 |
| 远程PowerShell | 通用 | Enter-PSSession/Invoke-Command |

**APT与挖矿木马融合趋势**
- 海莲花（OceanLotus）自2019年起多次攻击中使用 **WMI远程执行 + PowerShell调用COM** 组合
- DTLMiner、Tor2Mine、MyKings等挖矿木马集成横向渗透模块：WMI/SMB/SSH/数据库/RDP弱口令爆破 + 永恒之蓝/BlueKeep/SMBGhost漏洞利用

**关联知识**
- [[isc-2020-vulnerability-research-forum|ISC 2020漏洞研究论坛]]：360 Vulcan Team虚拟机逃逸0day、华为Windows打印驱动UMPD Callback攻击面
- [[360-vulcan-team-vulnerability-research|360 Vulcan Team漏洞研究]]：天府杯13秒破解QEMU-KVM、CVE-2019-5544 ESXi OpenSLP堆溢出利用链
- [[cve-2019-5544-vmware-openslp-rce|CVE-2019-5544 VMware ESXi RCE]]：堆喷、堆风水、任意地址写、栈地址泄露、RIP控制完整利用链

### TOP 8 供应链污染配合感染型病毒打出“组合拳”

**Peviru感染型病毒（2020年5月首捕）**
- 双重感染能力：可执行文件 + **某编程语言（X语言）编译环境**
- 后果：用户编译的所有程序均被感染
- 投放手法：供应链污染 → 将携带病毒的开发工具植入X语言官方论坛
- 后续利用：通过前期部署的恶意软件下发勒索病毒，形成“供应链污染 → 感染型病毒持久化 → 二次投递勒索”组合拳

**关联知识**
- [[critical-infrastructure-cyber-attack-trends|关键基础设施攻击趋势]]：软件供应链投毒（SolarWinds/CCleaner/ASUS LiveUpdate等历史案例）、APT33针对ICS供应链密码喷洒
- [[comtech-modem-edmac-replay-attack|卫星通信调制解调器供应链风险]]：Comtech EDMAC漏洞、BlockStream比特币卫星CVE-2019-9690
- [[360-src-xsafe-plan-vulnerability-rewards|360 SRC X·Safe计划]]：覆盖核心客户端产品的漏洞奖励与供应链安全建设

### TOP 9 搭建虚拟机躲避查杀独创怪招

**RagnarLocker勒索软件虚拟机免杀技术**
- 部署完整Oracle VirtualBox环境，将49KB勒索体存入Windows XP虚拟映像（micro.vdi）
- 加密全过程在虚拟机内完成，宿主机杀软“无感”
- 执行链：
  1. GPO Task运行远程MSI（msiexec.exe）
  2. MSI释放旧版VirtualBox安装程序 + XP映像
  3. 关闭反病毒服务/进程
  4. 将宿主机本地盘、可移动设备、网络设备映射进虚拟机
  5. 启动虚拟机 → 勒软位于XP启动目录自动执行 → 加密共享物理机数据
  6. 删除卷影副本防恢复
- 实战案例：攻击葡萄牙跨国能源巨头EDP（世界第四大风电商），勒索1580 BTC（约1100万美元）

**关联知识**
- [[360-vulcan-team-vulnerability-research|360 Vulcan Team虚拟机逃逸研究]]：QEMU-KVM/ESXi逃逸0day、天府杯实战、ISC 2020技术分享
- [[cve-2019-5544-vmware-openslp-rce|CVE-2019-5544 ESXi逃逸]]：OpenSLP堆溢出利用链技术细节
- [[isc-2020-cyber-range-forum|ISC 2020网络靶场论坛]]：攻方视角实战体系、钻石模型与杀伤链应用

### TOP 10 变形虫（BadUSB）攻击花式钓鱼

**溯源与定义**
- 2013年斯诺登曝光NSA“水蝮蛇一号”（COTTONMOUTH-I）：植入微型电脑的特制U盘，离线修改数据
- 2014年Black Hat大会柏林研究员现场演示：任意USB设备（U盘/鼠标/键盘）绕过安全软件实施攻击 → 360安全大脑命名为**“变形虫”**

**2020上半年实战案例**
- 3月，美某酒店员工收到“Best Buy”回馈信：含50美元购物卡 + USB驱动器（称含购物清单）
- 实为BadUSB：编程为USB键盘，利用系统默认信任HID设备特性，插入即模拟键盘执行恶意代码控制主机

**风险数据**
- Google反欺诈实验：随机丢弃287个U盘，135人捡拾插入 → **上钩率45%**
- USB设备形态多样（键盘/鼠标/充电宝/数据线/转接头），伪装性强、免驱兼容、防不胜防

**关联知识**
- [[360-iot-security-wechat-archive-201908-202107|360 IoT安全档案]]：UnicornTeam ID暴力穷举原型、键盘击键射频传输装置、物理安全攻击面
- [[360-tianxun-wireless-intrusion-defense|360天巡无线入侵防御]]：企业级WIDS/WIPS、非法热点屏蔽、外部入侵拦截

## 360安全大脑防御建议与产品能力

### 通用防护建议
1. **部署360安全卫士**（http://weishi.360.cn/）：多引擎拦截恶意攻击
2. **安装360文档卫士**（软件管家下载）：实时防御勒索病毒文件加密
3. **中毒后自助解密**：访问 http://lesuobingdu.360.cn 识别家族 → 功能大全搜索安装“360解密大师” → 一键扫描恢复（已支持800+家族免费解密）
4. **养成安全下载习惯**：官网/360软件管家等正规渠道；被拦截的陌生软件勿运行、勿加信任

### 独家防护能力
- **横向渗透防护**：全视域洞察，阻断病毒木马内网横向传播扩散
- **变形虫（BadUSB）防护**：实时捕捉USB设备恶意行为，HID伪装识别与拦截

### 底层支撑体系
| 能力层 | 核心组件 | 关联知识页 |
|--------|----------|------------|
| 威胁感知 | 360安全大脑、全视之眼0day漏洞雷达、冰刃安全虚拟机(ILSVM)、多维沙箱 | [[360-local-security-brain|本地安全大脑架构详解]] |
| 情报生产 | 威胁情报云、知识库驱动AI云、四朵云架构、神经元系统 | [[360-security-brain-ai-cloud-threat-intelligence|威胁情报云与AI云架构]]、[[360-security-brain-bigdata-cloud|大数据云架构]]、[[360-security-brain-expert-cloud|安全专家云]] |
| 自动化响应 | 360SOC、宙合(NDR)、虎安(EDR/CWPP)、XDR编排 | [[360-zhouhe-huoan-platforms|宙合与虎安SaaS平台]]、[[isc2021-360soc-security-operations|ISC 2021安全运营实战]]、[[isc2022-360soc-security-operations|ISC 2022元宇宙安保]] |
| 空间测绘 | 360 Quake、JARM TLS指纹、CDN资产发现、攻击面管理(ASM) | [[360-quake-wechat-archive-202011-202304|Quake档案]]、[[360-quake-jarm-tls-fingerprinting|JARM指纹]]、[[quake-extended-threat-intelligence-application|ASM三空间映射]] |
| 漏洞管理 | 360 SRC、X·Safe计划、漏洞处理标准V1/V2、棱堡计划 | [[360-src-xsafe-plan-vulnerability-rewards|X·Safe计划]]、[[360src-vulnerability-handling-standards-v2|漏洞处理标准V2]]、[[360-src-lengbao-plan-2021-winter|棱堡计划]] |

## 交叉引用索引

### 威胁情报与APT画像
- [[360-2019-ransomware-annual-review|2019勒索病毒年度报告]]
- [[apt-c-08-mobile-attack-analysis|APT-C-08蔓灵花移动攻击]]
- [[darkhotel-apt-c-06-group-profile|Darkhotel APT-C-06 Thinmon后门]]
- [[golden-eagle-apt-c-34|黄金雕 APT-C-34]]
- [[lazarus-group-apt-operations|Lazarus朝鲜APT核电站攻击]]
- [[gamaredon-apt-ukraine-targeting|Gamaredon乌克兰定向钓鱼]]
- [[apt33-elfin-iranian-apt-ics-targeting|APT33伊朗工控供应链攻击]]
- [[zerocleare-wiper-malware-apt34|ZeroCleare伊朗APT34破坏性恶意软件]]

### 漏洞利用与红蓝对抗
- [[cve-2019-5544-vmware-openslp-rce|ESXi OpenSLP堆溢出逃逸]]
- [[cve-2020-1350|Windows DNS Server蠕虫漏洞]]
- [[isc-2020-vulnerability-research-forum|ISC 2020漏洞研究论坛]]
- [[360-vulcan-team-vulnerability-research|Vulcan Team虚拟机逃逸0day]]
- [[critical-infrastructure-cyber-attack-trends|关键基础设施攻击趋势与震网病毒内鬼投递]]

### 远程办公与供应链安全
- [[remote-work-security-covid19-20200210|疫情期远程办公安全实践]]
- [[doh-impact-enterprise-dns-security|DoH加密流量绕过企业监控]]
- [[comtech-modem-edmac-replay-attack|卫星通信供应链漏洞]]
- [[360-src-xsafe-plan-vulnerability-rewards|X·Safe计划供应链漏洞奖励]]

### 360安全大脑体系化能力
- [[360-local-security-brain|本地安全大脑：全视之眼、ILSVM、SOC平台、实战案例]]
- [[360-security-brain-ai-cloud-threat-intelligence|威胁情报云与知识库驱动AI云]]
- [[360-zhouhe-huoan-platforms|宙合NDR与虎安EDR/CWPP]]
- [[360-quake-wechat-archive-202011-202304|Quake网络空间测绘]]
- [[isc2022-360soc-security-operations|ISC 2022亿级流量元宇宙安保实战]]

### 行业监管与标准
- [[china-cryptography-law-2019|密码法与关键基础设施保护]]
- [[isc-2020-mlps20-forum|等保2.0与关键信息基础设施论坛]]
- [[360-new-generation-security-capability-framework|新一代安全能力框架：四大认知、八大方法论、十大基础设施]]
- [[360-attack-defense-strategy-cyber-range|知立打战略与实网攻防靶场]]

## 时间线与版本记录

| 日期 | 事件 |
|------|------|
| 2020-07 | 360安全大脑发布《疫情夜幕下的2020：上半年度PC端网络安全威胁Top 10盘点》 |
| 2020-05 | 首次捕获Peviru感染型病毒，溯源供应链污染投放链路 |
| 2020-03 | 美国酒店BadUSB物理社工攻击实战案例发生 |
| 2020上半年 | DTLMiner三次重大更新（疫情邮件蠕虫、SMBGhost漏洞利用模块） |
| 2020上半年 | RagnarLocker虚拟机免杀攻击葡萄牙EDP能源集团 |
| 2020上半年 | 横向渗透拦截量累计150万+，海莲花APT采用WMI+COM组合手法 |

---

> 本页面基于360安全大脑微信公众号原文结构化沉淀，所有技术细节、统计数据、案例均忠实还原原文，不做推测性扩展。交叉引用指向知识库中已存在的相关页面，便于威胁情报、漏洞分析、红蓝对抗、安全运营等专题的关联检索与深度研判。

## 来源

- [360数字安全-202001-202009_090](../sources/360数字安全-202001-202009_090.md)
