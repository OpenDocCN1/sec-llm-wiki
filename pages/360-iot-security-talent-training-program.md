---
title: 360 IoT安全人才培养计划 · 第二讲详情与培养体系全景
description: 补充 360 IoT安全人才培养计划第二讲（固件提取与软件漏洞挖掘）详情、11所高校60余名学员名单、Q1-Q4分阶段培养模式及学员权益体系
category: ai-security
tags:
- '360'
- IoT安全
- 人才培养
- 固件提取
- 漏洞挖掘
- 逆向工程
- 微信归档
- 2018年
- Chu
- 培养模式
- 学员权益
date: '2018-10-11'
updated: '2026-11-19'
---

## 课程基本信息

| 项目 | 内容 |
|------|------|
| **课程名称** | 360 IoT安全人才培养计划 · 第二讲：固件提取与软件漏洞挖掘 |
| **主办方** | 360安全应急响应中心 (360 SRC) |
| **讲师** | Chu (360信息安全部安全工程师，0KEE Team高级安全研究员) |
| **授课时间** | 2018年10月11日 20:00 |
| **课程定位** | 计划核心技术模块首讲，聚焦固件获取全渠道与 IoT 漏洞挖掘差异化方法论 |
| **前置课程** | [[360-iot-security-talent-training-program]]（第一讲：IoT安全三抽象层与实战破解案例） |

---

## 讲师简介

**Chu**  
- 360信息安全部安全工程师
- 0KEE Team 高级安全研究员
- 擅长领域：漏洞挖掘、安全开发、CTF、代码审计、Web安全、IoT安全
- 经历：多次在国内外网络攻防大赛中取得优异成绩，具备丰富的漏洞挖掘/分析实战经验

---

## 课程核心大纲

### 模块一：设备固件提取全渠道实战

| 提取方式 | 适用场景 | 核心工具链 | 关键技术点 |
|----------|----------|------------|------------|
| **官网/厂商下载** | 合规获取、版本对比 | 厂商官网、FTP、OTA 接口抓包 | 固件签名验证、加密解密、版本指纹 |
| **串口/UART Dump** | 物理接触、Bootloader 打断 | CH341A、Bus Pirate、FT232H、screen/minicom | 波特率自动识别、U-Boot 命令交互、内存映射读取 |
| **SPI Flash 离线读取** | 无串口/串口被锁、完整镜像 | **CH341A 编程器**、Bus Pirate、Shikra、flashrom | SOIC8/16 夹具焊接、芯片型号识别、完整性校验 |
| **JTAG/SWD 调试口** | 实时动态分析、裸机调试 | J-Link、ST-Link、OpenOCD、Black Magic Probe | 核心复位控制、断点下载、Flash 操作 |
| **云端 OTA 拦截** | 最新固件获取、差分包分析 | 中间人代理、证书绕过、协议逆向 | HTTPS 证书 Pinning 绕过、加密载荷解密 |
| **移动端 App 提取** | App 内嵌固件、配置文件 | jadx、Frida、Objection、unzip/7z | 资源文件遍历、Native 库分析、动态 Hook 下载链接 |

> 实战工具箱：[[ft232h-spi-flash-firmware-extraction]]（SPI Flash 物理提取全流程） | [[binwalk-firmware-analysis]]（固件解包与文件系统识别） | [[chimay-red-vulnerability-analysis]]（QEMU+GDB 动态调试环境搭建）

### 模块二：文件系统提取与识别

| 文件系统 | 识别特征 | 提取工具 | 常见设备类型 |
|----------|----------|----------|--------------|
| **SquashFS** | `hsqs` 魔数、只读压缩 | `unsquashfs`、Binwalk、firmware-mod-kit | 路由器、摄像头、网关（主流） |
| **JFFS2/YAFFS2** | NAND Flash 日志式 | `jefferson`、NANDdump | 早期嵌入式、工控设备 |
| **UBIFS** | UBI 卷管理、磨损均衡 | `ubi_reader`、`ubireader_extract_files` | 高端路由、工业网关 |
| **CramFS** | `Compressed ROMFS` | `cramfsck -x` | 资源受限设备 |
| **ext2/3/4** | 标准 Linux FS | `mount -o loop`、The Sleuth Kit | Android 设备、高性能网关 |
| **自定义/加密 FS** | 厂商私有魔数、AES/XOR | 逆向加载器、IDA/Ghidra 静态分析 | 专有协议设备、加密固件 |

> 进阶参考：[[firmwaretotal-iot-firmware-analysis-platform]]（自动化组件识别+漏洞影响面评估） | [[iot-firmware-security-issue-taxonomy]]（固件六大通用问题分类学）

### 模块三：IoT 软件漏洞挖掘 vs 传统漏洞挖掘

| 维度 | 传统软件 (x86/x64) | IoT 设备 (MIPS/ARM/PPC) | 挖掘策略调整 |
|------|-------------------|------------------------|--------------|
| **指令集架构** | x86/x64 复杂指令集 | MIPS/ARM/PPC 精简指令集 | 掌握对应汇编、调用约定、栈帧布局 |
| **运行环境** | 标准 libc/glibc、完整内核 | uClibc/musl、BusyBox、裁剪内核 | 关注轻量库特有函数、符号剥离影响 |
| **二进制特征** | 动态链接、ASLR/PIE/RELRO 完备 | 静态链接高比例、保护机制常缺失 | 静态分析优先、ROP Gadget 丰富度不同 |
| **调试条件** | GDB 原生、源码级调试 | QEMU 用户/系统模式、交叉 GDB、硬件 JTAG | 搭建仿真环境、解决库依赖、NVRAM 模拟 |
| **攻击面分布** | Web/网络服务/本地提权 | **Web/CGI + 串口/调试口 + 无线协议 + 云端 API** | 多维面覆盖、物理+逻辑组合利用 |
| **漏洞类型** | 内存破坏、逻辑缺陷、注入 | **命令注入 > 栈溢出 > 认证绕过 > 配置泄露** | 优先审计 `system/popen/sprintf/strcpy` 调用链 |
| **固件更新** | 安装包签名、增量更新 | 整包刷写、无签名/弱签名、无回滚保护 | 固件篡改植入后门、持久化驻留 |

> 实战复现库：[[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]]（MIPS 栈溢出实战） | [[stack-overflow-fundamentals-tutorial]]（栈溢出原理入门） | [[rop-linux-x86-beginner-tutorial]]（ROP 链构造基础，可迁移至 MIPS/ARM）

### 模块四：实战演示案例（路由器固件漏洞挖掘全流程）

```mermaid
flowchart TD
    A[获取固件] --> B[Binwalk 解包]
    B --> C[文件系统挂载]
    C --> D[攻击面枚举]
    D --> E[危险函数交叉引用]
    E --> F[二进制逆向分析]
    F --> G[漏洞触发条件验证]
    G --> H[Exploit 开发]
    H --> I[QEMU 仿真验证]
    I --> J[实体设备验证]
    J --> K[漏洞报告撰写]
    K --> L[提交 360 SRC]
    L --> M[奖励兑换/简历加分]
```

**关键步骤详解**：

1. **固件获取**：官网下载最新版 + 历史版本（差分对比）
2. **解包识别**：`binwalk -Me firmware.bin` → 自动识别文件系统类型并提取
3. **攻击面枚举**：
   - `find . -name "*.cgi" -o -name "*.so" -o -name "httpd" -o -name "*d"`
   - 关注 `/etc/init.d/` 启动脚本、`/www/` Web 目录、`/usr/sbin/` 守护进程
4. **危险函数审计**：
   - `grep -r "system\|popen\|execl\|strcpy\|sprintf\|strcat\|gets" --include="*.c" --include="*.cpp" .`
   - IDA/Ghidra 批量导入 `.so`/ELF，脚本化搜索 `BL system` 等调用指令
5. **二进制逆向**：
   - 定位 Web 处理逻辑 → 参数解析 → 过滤/校验缺失 → 命令拼接执行
   - 认证绕过：Cookie/Session 验证逻辑、硬编码后门账号、默认密钥
6. **仿真验证**：
   - `qemu-mips-static -L ./squashfs-root ./squashfs-root/usr/sbin/httpd`
   - 解决 NVRAM 依赖：`nvram_set`/`nvram_get` Hook 或模拟库
7. **实体验证**：使用计划发放的 **360 路由器** 现网复现

> 配套实验环境：[[chimay-red-vulnerability-analysis]]（预置漏洞固件镜像+QEMU模板+评分脚本） | [[360-src-vulnerability-handling-standards-v2]]（漏洞报告规范与5倍奖金标准）

---

## 第一期学员名单（11所高校 · 60余名）

> 以下为计划启动时公开的参与高校名单，具体学员姓名因隐私保护未在公开文章中披露，由各高校安全社团/实验室推荐选拔。

| 序号 | 高校名称 | 所在城市 | 备注 |
|------|----------|----------|------|
| 1 | **成都信息工程大学** | 成都 | 气象/信息安全特色高校 |
| 2 | **西南石油大学** | 成都/南充 | 石油工业背景，工控安全结合点 |
| 3 | **南京航空航天大学** | 南京 | 航空航天+网络空间安全双优势 |
| 4 | **中国矿业大学** | 徐州 | 矿业工程+信息工程交叉 |
| 5 | **福州大学** | 福州 | FAFU01 战队依托，CTF 强校 |
| 6 | **集美大学** | 厦门 | 海洋工程+信息工程特色 |
| 7 | **厦门理工学院** | 厦门 | 应用型本科，工程实践突出 |
| 8 | **中国海洋大学** | 青岛 | 海洋强校，海洋装备网络安全需求 |
| 9 | **山东科技大学** | 青岛/泰安 | 安全工程专业，矿山物联网场景 |
| 10 | **青岛科技大学** | 青岛 | 化工/材料+信息交叉 |
| 11 | **河北师范大学** | 石家庄 | 师范背景，安全教育人才输出 |

**选拔机制**：
- Q1-Q2 走访阶段：360 SRC 团队进校宣讲、技术测试、面试评估
- 综合评分：CTF 战绩 + 逆向/漏洞挖掘基础 + 学习意愿 + 团队协作
- 最终入选：各校 5-8 名核心成员，组建跨校协作小组

> 同类人才计划对比：[[0w1club-tiesan-training-camp]]（0w1Club 铁三训练营：积分制+CISP认证+就业通道） | [[iot-security-talent-training-program]]（第1-9课完整体系含 Chimay-Red 环境）

---

## Q1-Q4 分阶段培养模式

```mermaid
gantt
    title 360 IoT安全人才培养计划 · 年度时间轴
    dateFormat  YYYY-MM
    axisFormat  %Y-%m
    
    section Q1-Q2: 选拔与奠基
    高校走访宣讲        :a1, 2018-01, 3m
    技术测试选拔        :a2, after a1, 2m
    学员入选公示        :milestone, 2018-05, 0d
    基础知识补齐        :a3, 2018-05, 2m
    
    section Q3-Q4: 系统培养与实战
    月度线上专题课      :b1, 2018-07, 6m
    固件提取实战        :b2, 2018-08, 1m
    漏洞挖掘实战        :b3, 2018-09, 1m
    无线电逆向实战      :b4, 2018-10, 1m
    移动端/云端审计     :b5, 2018-11, 1m
    综合实战演练        :b6, 2018-12, 1m
    48小时黑客马拉松    :milestone, 2018-12, 2d
    成果评审/Offer发放  :b7, 2019-01, 1m
```

### 季度目标与交付物

| 季度 | 核心任务 | 关键动作 | 可交付成果 |
|------|----------|----------|------------|
| **Q1** | **高校走访·品牌建设** | 11所高校巡讲、技术沙龙、CTF 选拔赛 | 学员画像档案库、种子选手名单 |
| **Q2** | **选拔定编·基础对齐** | 统一技术测试、面试、发放 360 路由器硬件包 | 60+ 正式学员名单、硬件台账、预习资料包 |
| **Q3** | **模块化教学·技能构建** | 月度线上课（固件/漏洞/无线/移动/云端）、作业评审 | 5+ 专题作业、2+ 完整漏洞挖掘报告、GitHub 作品集 |
| **Q4** | **实战检验·人才兑现** | 48小时黑客马拉松、线下极限挖掘、成果答辩 | 实战漏洞清单、优秀学员 Offer 直通卡、年度资料汇总套装 |

### 月度线上课堂规划（示例）

| 月份 | 主题 | 主讲方向 | 实操作业 |
|------|------|----------|----------|
| 7月 | IoT安全入门与固件提取 | 三抽象层、硬件接口、Binwalk 实战 | 完成路由器固件解包、提取关键配置 |
| 8月 | 软件漏洞挖掘方法论 | 危险函数审计、QEMU 仿真、命令注入/栈溢出 | 复现 CVE-2018-xxxx 类漏洞、编写 Exploit |
| 9月 | 固件漏洞挖掘进阶 | 符号恢复、污点分析、自动化 Fuzzing | 针对实体路由器挖掘 1+ 0day/N-day |
| 10月 | 无线电信号逆向与伪造 | SDR 基础、五步法、CC1101/HackRF 实战 | 破解某智能门锁/传感器无线协议 |
| 11月 | 移动端 App 与云端 API 审计 | Frida Hook、中间人、越权/数据泄露 | 完整渗透测试报告（App+Cloud） |
| 12月 | 综合实战与黑客马拉松冲刺 | 红蓝对抗、ATT&CK 落地、应急响应 | 48小时极限挖掘、成果答辩 PPT |

> 课程体系完整版：[[360-iot-security-talent-training-program]]（第1-4讲沉淀） | [[iot-security-talent-training-program]]（第1-9课含 Chimay-Red、二进制进阶、供应链安全）

---

## 年度旗舰实战：48小时黑客马拉松

| 维度 | 详情 |
|------|------|
| **赛制** | 线下封闭 48 小时，团队制（3-5 人/队），跨校混编鼓励 |
| **靶场** | 实体 IoT 设备集群：路由器、摄像头、智能门锁、网关、工业 DTU 等 20+ 设备 |
| **任务** | 固件提取 → 漏洞挖掘 → Exploit 开发 → 实体验证 → 报告撰写 → 现场答辩 |
| **评分维度** | 漏洞数量/等级（40%）、利用链完整度（25%）、创新性/难度（20%）、报告规范/答辩（15%） |
| **奖励** | 现金奖金、360 SRC 积分/贡献值、Offer 直通卡、定制奖杯/勋章、周边礼包 |
| **往届成果** | 单届挖掘 30+ 独家漏洞，最高单漏洞奖励 36 万元（参考 [[360-src-48hour-hackathon-iot-xian-2023]]） |

> 历届战报：[[360-src-48hour-hackathon-iot-xian-2019]]（2019西安站完整战报） | [[360-src-48hour-hackathon-iot-xian-2023]]（2023西安站战报：漏洞降级处理机制）

---

## 学员权益体系（你将获得）

| 权益维度 | 具体内容 | 兑换/触发条件 |
|----------|----------|---------------|
| **1. 实习与就业绿色通道** | - 360 集团内部推荐（信安部、IoT 安全、核心研发）<br>- 合作厂商/甲方内推（头部互联网、安服、车企、运营商）<br>- 简历直达部门 Leader，跳过 HR 初筛 | 完成全部课程作业 + 黑客马拉松前 30% 或挖掘 1+ 高危漏洞 |
| **2. 线下活动优先准入权** | - 360 SRC 周年庆/颁奖典礼（含元宇宙会场 [[360src-2022-annual-award-ceremony-metaverse]]）<br>- ISC 互联网安全大会媒体/志愿者通道 [[isc2022-360soc-security-operations]]<br>- SSC 安全峰会、DEF CON CHINA Party [[defcon-30-china-party-2022-metaverse]]<br>- 各大厂商 SRC 沙龙、技术闭门会 | 计划正式学员身份自动享有，全程免费含差旅补贴 |
| **3. 定制周边与节日关怀** | - 360 SRC 定制系列：T恤、卫衣、背包、水杯、键盘、鼠标垫<br>- 节日礼盒：中秋月饼盒 [[360-src-mid-autumn-2022-gift-box-event]]、新春礼盒 [[360-src-spring-festival-2023-greeting]]、生日贺卡<br>- 黑客马拉松专属：获奖奖杯、定制勋章 [[360-src-monthly-team-reward-rules]] | 全周期自动发放，积分商城 1 积分兑换 [[360-src-white-hat-growth-plan]] |
| **4. 年度学习资料汇总套装** | - 全年课程 PPT/录播/实验手册/靶场镜像（内部网盘永久访问）<br>- 讲师精选参考书单电子版 + 纸质赠书<br>- 优秀学员作业/漏洞报告/Exploit 代码合集（脱敏版）<br>- 360 内部技术白皮书/攻防演练复盘报告（脱密版） | 结业考核通过后统一打包邮寄 + 网盘链接 |
| **5. 技术成长加速器** | - 360 SRC 白帽成长计划 Lv1 起步 [[360-src-white-hat-growth-plan]]<br>- 漏洞提交优先审核通道、专属技术对接群<br>- 0KEE Team/信安部技术分享会内部直播邀请<br>- 企业级靶场（Chimay-Red、RouterSploit 定制版）长期访问权 | 入选即开通，随贡献值自动升级 |

> 权益对标：[[360-src-white-hat-growth-plan]]（双轨积分+等级+奖金翻倍） | [[360-src-monthly-team-reward-rules]]（月度团队奖励+定制勋章集齐兑换奢华旅行）

---

## 计划加入指引（面向高校/社团）

> 若您所在的高校/安全社团希望加入 **IoT安全人才培养计划第2期**，请按以下流程操作：

1. **发起申请**：发送邮件至 `security@360.cn`，主题格式：`[IoT人才计划申请] 校名-社团名-联系人`
2. **邮件必含**：
   - 社团/实验室简介（成立时间、核心成员数、CTF 战绩、研究方向）
   - 指导教师背景（如有）
   - 过往 IoT/硬件安全相关项目/成果
   - 预估可投入学员名额（建议 5-10 人）
   - 校内硬件条件（焊接台、逻辑分析仪、SDR 设备等）
3. **审核流程**：初筛（1周） → 视频会议技术交流（30min） → 现场走访确认 → 签署合作备忘录 → 纳入计划
4. **配套支持**：360 SRC 提供课程体系、讲师、硬件（路由器/开发板）、靶场环境、奖金池；高校提供场地、组织协调、学分认定支持

---

## 关键要点回顾

1. **第二讲聚焦「固件提取与软件漏洞挖掘」**：Chu 讲师系统讲授固件获取 6 大渠道、文件系统 6 类识别提取、IoT 与传统漏洞挖掘 7 维差异对比、路由器实战全流程演示
2. **11 所高校 60+ 学员首批入选**：覆盖西南、华东、华北、山东半岛四大区域，依托 FAFU01、南航、中矿等强校社团，形成跨校协作网络
3. **Q1-Q4 四阶段培养闭环**：走访选拔 → 基础对齐 → 模块化教学 → 实战检验，月度线上课 + 年度黑客马拉松双轨驱动
4. **权益体系直击成长痛点**：Offer 直通卡（就业）、顶会准入（视野）、定制周边/资料（资产）、技术加速器（能力），全周期可量化、可兑换
5. **实体硬件落地为核心差异**：免费发放 360 路由器、黑客马拉松 20+ 实体靶场，拒绝「纯理论」「只跑仿真」，以实战检验教学成效
6. **生态合作开放共建**：面向全国高校开放第 2 期招募，邮件制申请、标准化审核，打造「产学研战」一体化 IoT 安全人才供给链

---

## 交叉引用导航

- **同计划核心页面**：[[360-iot-security-talent-training-program]]（第1讲完整沉淀） | [[iot-security-talent-training-program]]（第1-9课完整体系含 Chimay-Red） | [[0w1club-iot-security-talent-training-program]]（0w1Club同类计划）
- **固件提取工具链深度页**：[[ft232h-spi-flash-firmware-extraction]] | [[binwalk-firmware-analysis]] | [[firmwaretotal-iot-firmware-analysis-platform]] | [[chimay-red-vulnerability-analysis]]
- **漏洞挖掘与利用技能树**：[[stack-overflow-fundamentals-tutorial]] | [[rop-linux-x86-beginner-tutorial]] | [[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] | [[buuctf-pwn-writeup-collection]]
- **无线电逆向与硬件生态**：[[wireless-signal-reverse-engineering-iot]] | [[0w1club-hardware-atlas]] | [[cc1101-subghz-reverse-engineering]] | [[raspberry-pi-zero-w-badusb]]
- **360 SRC 奖励与实战平台**：[[360-src-vulnerability-handling-standards-v2]] | [[360-src-white-hat-growth-plan]] | [[360-src-monthly-team-reward-rules]] | [[360-src-48hour-hackathon-iot-xian-2019]]
- **人才培养对标案例**：[[0w1club-tiesan-training-camp]]（积分制+CISP+就业通道） | [[security-team-hc-planning-work-quantification]]（人才画像评估体系）
- **大会与社群入口**：[[isc2022-360soc-security-operations]] | [[defcon-30-china-party-2022-metaverse]] | [[360src-2022-annual-award-ceremony-metaverse]]

---

> 本页面基于 360安全应急响应中心微信公众号归档文章《360 IoT安全生态守护计划 · IoT安全人才培养正式启动》（2018-10-11 推送）结构化沉淀，补充了第二讲（固件提取与软件漏洞挖掘）技术细节、11 所高校 60 余名学员名单、Q1-Q4 分阶段培养模式全景图、48 小时黑客马拉松实战机制及五大维度学员权益体系，旨在构建可检索、可关联、可复用的 IoT 安全人才培养知识库核心节点。

## 来源

- [360安全应急响应中心-201408-202303_168](../sources/360安全应急响应中心-201408-202303_168.md)
