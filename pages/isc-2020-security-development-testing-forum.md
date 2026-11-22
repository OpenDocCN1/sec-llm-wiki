---
title: ISC 2020 安全开发与测试论坛核心议题沉淀
description: 沉淀 ISC 2020 第八届互联网安全大会安全开发与测试论坛四大核心议题：软件成分分析（SCA）治理开源供应链、DevSecOps 安全测试工具链落地、IAST
  替代 SAST/DAST 实现自动化测试、蓝队视角七大安全测试方法体系（扫描刺探、漏洞利用、社工投递、凭据盗窃、内网横向、权限提升、后门隧道）。
category: program-analysis
tags:
- ISC 2020
- 安全开发
- 安全测试
- DevSecOps
- SCA
- IAST
- SAST
- DAST
- 蓝队
- 红蓝对抗
- 软件供应链安全
- 软件成分分析
- 安全左移
date: 2020-08-13
updated: '2026-11-22'
---
# ISC 2020 安全开发与测试论坛核心议题沉淀

> 本页面基于第八届互联网安全大会（ISC 2020）技术日「安全开发与测试论坛」微信公众号归档文章整理。论坛由杭州安恒信息技术股份有限公司高级副总裁袁明坤担任嘉宾主席，汇聚深圳开源互联网安全技术有限公司、华泰证券、安全玻璃盒（杭州孝道科技）、安恒信息分子实验室等机构资深专家，围绕软件供应链治理、DevSecOps 工程化落地、交互式应用安全测试（IAST）技术选型、蓝队实战化测试方法论四大维度展开深度探讨。

## 论坛概况

- **大会背景**：ISC 2020 首次采用「万人在线」云会议模式，技术日设安全开发与测试论坛。
- **核心命题**：网络安全红蓝博弈加剧，安全开发与测试作为「模拟修罗场」，是构建系统应用内生安全的起始点。
- **参会嘉宾**：
    - 王颉（深圳开源互联网安全技术有限公司副总经理、英国拉夫堡大学网络安全博士）
    - 刘国隆（华泰证券信息安全专家、IAPP-CIPT）
    - 徐锋（安全玻璃盒/杭州孝道科技有限公司联合创始人、CTO）
    - 徐礼（杭州安恒信息技术股份有限公司分子实验室负责人）

---

## 议题一：软件成分分析（SCA）治理开源供应链安全

**主讲人**：王颉 | **核心观点**：开源技术使用已成大势，但安全漏洞、许可证合规、知识产权侵权、运维技术债等风险迫在眉睫，**SCA 是治理开源供应链的核心手段**，需在 SDLC 全生命周期实施持续监测、评估、缓解、维护，并将治理左移至开发立项与准入阶段。

### 核心风险图谱
| 风险维度 | 典型表现 | 治理对策 |
| :--- | :--- | :--- |
| **安全风险** | 开源组件已知漏洞（CVE）被利用、传递性依赖引入零日漏洞 | SCA 持续扫描、SBOM 生成、漏洞优先级排序、补丁管理自动化 |
| **合规风险** | 许可证冲突（GPL 传染性）、商业用途限制、出口管制 | 许可证策略引擎、合规准入网关、法律审查流程固化 |
| **技术风险** | 组件停止维护、版本锁定导致升级困难、依赖地狱 | 组件健康度评分、自动化升级建议、架构治理 |
| **供应链风险** | 上游源码投毒、构建管道劫持、依赖混淆攻击 | 签名验证、可复现构建、[[supply-chain-attack-fundamentals\|供应链攻击基础防范]]、[[firmware-component-reuse-risk-analysis\|固件组件复用风险分析]] |

### SCA 在 SDLC 中的「四持续」落地模型
1.  **持续监测**：集成至 IDE、Git Hook、CI/CD 流水线、制品库、运行时环境，全链路覆盖。
2.  **持续评估**：基于 CVSS、EPSS、组件流行度、业务关键性、可达性分析（Reachability）进行风险量化。
3.  **持续缓解**：自动生成升级 PR、虚拟补丁、运行时防护（RASP/IAST）、异常流量阻断。
4.  **持续维护**：建立组件资产台账（[[firmwaretotal-iot-firmware-analysis-platform\|FirmwareTotal 固件分析平台]]思路延伸至应用层）、定期复盘策略有效性。

### 治理左移关键动作
- **立项准入**：建立开源组件「白/灰/黑名单」库，引入前需安全评估与架构评审。
- **外包管控**：合同约束交付件需附带 SBOM 与 SCA 扫描报告，验收纳入安全质量门禁。
- **开发者赋能**：IDE 插件实时提示风险、自动修复建议、合规替代组件推荐。

> **关联洞察**：开源治理不仅是工具部署，更是[[security-team-hc-planning-work-quantification\|安全团队工具平台化与数据驱动汇报]]的重要抓手，需纳入[[web-app-security-review-checklist\|Web 应用安全评审清单]]的需求与设计阶段。

---

## 议题二：DevSecOps 安全测试工具链分析与实践

**主讲人**：刘国隆 | **核心观点**：以「纵深防御」思路贯穿 SDLC，通过「工具链」串联各阶段安全活动，设置「安全质量门禁」，实现从「救火」到「赋能」的转变。**开源组件漏洞扫描（SCA）是投入产出比最高（四两拨千斤）的安全活动。**

### SDLC 阶段安全活动与工具链映射表

| SDLC 阶段 | 核心安全活动 | 典型工具类型 | 质量门禁示例 |
| :--- | :--- | :--- | :--- |
| **需求/设计** | 威胁建模、安全需求分析、架构评审 | 威胁建模工具、检查清单 | 高危威胁无缓解方案不得进入开发 |
| **编码** | 安全编码规范、IDE 静态检查、敏感信息扫描 | SAST、SCA (IDE 插件)、Secrets 扫描 | 严重/高危漏洞密度超阈值阻断提交 |
| **构建** | 依赖检查、容器镜像扫描、IaC 扫描 | SCA、容器安全扫描器、IaC 扫描器 | 存在关键漏洞/配置错误的制品不入库 |
| **测试** | 动态扫描、交互式测试、API 安全测试、渗透测试 | DAST、IAST、API Fuzzing、渗透测试平台 | 高危漏洞未修复不得发布预发/生产 |
| **发布/部署** | 基线核查、漂移检测、运行时防护注入 | 配置审计、RASP/IAST Agent、WAF 规则分发 | 生产环境合规基线 100% 通过 |
| **运维/响应** | 漏洞应急响应、攻击检测溯源、持续监测 | SOC/SIEM、威胁情报、[[arl-continuous-asset-monitoring-fingerprint-detection\|ARL 持续资产监控]] | SLA 内完成关键漏洞修复闭环 |

### 落地关键：效率与共识
- **精简自动化**：拒绝「扫描即正义」，聚焦高置信度规则、可达性分析、自动化修复 PR，减少开发等待时间。
- **观念转变**：推动管理层与业务达成共识——**安全是产品增值属性而非负担**，将安全指标纳入研发 OKR/KPI。

> **工程化参考**：[[sqlmap-api-automation\|SQLMap API 自动化批量扫描]]、[[pocsuite3-vulnerability-testing-framework\|POCsuite3 漏洞测试框架]]、[[observerward-0x727-web-fingerprint-tool\|ObserverWard 指纹识别]] 均为工具链节点的典型实现。

---

## 议题三：IAST 推动应用安全测试自动化——替代 SAST/DAST 的最佳实践

**主讲人**：徐锋 | **核心观点**：DevSecOps 广泛接纳背景下，**IAST（交互式应用安全测试）凭借「数据流全链路可视」与「代码级定位」双重优势，可替代传统 SAST 与 DAST，成为自动化安全测试的核心引擎。**

### SAST / DAST / IAST 核心对比

| 维度 | SAST (静态) | DAST (动态) | IAST (交互式/被动式) |
| :--- | :--- | :--- | :--- |
| **原理** | 源码/字节码模式匹配、数据流分析 | 黑盒发包、响应差异分析 | Agent 插桩、运行时 Hook、被动监测流量与内部状态 |
| **优势** | 覆盖全代码、早期介入、定位行号 | 真实运行环境、验证可利用性、无需源码 | **漏洞形成的完整数据流传播链**、**精确代码位置**、**零误报趋近**、**覆盖业务逻辑漏洞** |
| **劣势** | 高误报、难覆盖框架魔法/反射/动态加载、不懂业务逻辑 | 高漏报、定位困难、后期介入、扫描慢、需维护扫描配置 | 需部署 Agent、语言/框架支持矩阵限制、对性能有微小影响 |
| **适用场景** | 代码提交门禁、开源组件审计 | 上线前验收、黑盒渗透、第三方系统评估 | **CI/CD 集成自动化回归**、**开发自测**、**蓝队实战化验证**、[[huoxian-security-wechat-archive-2023\|洞态 IAST]] 落地场景 |

### IAST 赋能「开发自修」闭环
1.  **证据链完整**：报告包含 HTTP 请求入口 -> 控制器 -> Service -> DAO -> SQL/命令拼接的完整调用栈与变量值变化。
2.  **定位精准**：直达漏洞代码行，甚至标识污点来源参数（如 `request.getParameter("id")`）。
3.  **修复指导**：基于漏洞类型自动推荐修复代码片段（如参数化查询、编码转义、白名单校验）。

### 思维与流程转型（比工具更关键）
- **安全左移实质**：安全团队从「扫描发报告」转型为「构建安全能力平台、输出安全 SDK/规范/自动化修复工具」。
- **开发履责**：开发对安全缺陷负责，安全提供「一键复现、一键修复」的工具链支撑。

---

## 议题四：DevSecOps 落地中的安全测试推进——蓝队视角七大实战测试方法

**主讲人**：徐礼 | **核心观点**：安全测试演进终点是**模块化、自动化、实战化**。站在蓝队防御视角，模拟真实攻击链（ATT&CK），构建七大测试方法体系，验证「防护监测」有效性，实现安全建设方法论与最佳实践「珠联璧合」。

### 安全测试演进四阶段
1.  **工具扫描期**：依赖商用/开源扫描器，覆盖面窄、误报高、无业务逻辑理解。
2.  **人工测试期**：专家渗透测试，深度高但不可复制、不可规模化、周期长。
3.  **自动化平台期**：流程编排、任务调度、报告聚合，解决「跑得动」问题。
4.  **模块化检测期（目标）**：**原子化攻击能力模块化**（如凭据窃取模块、横向移动模块）、**检测规则模块化**、**场景化组合编排**，支撑持续验证。

### 蓝队视角七大安全测试方法体系

| 编号 | 测试方法 | 核心验证目标 | 典型技术/工具 (TTPs) | 关联知识库页面 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **扫描刺探** | 防护监测对**资产发现、端口服务识别、漏洞扫描、目录爆破**等侦察行为的识别与封禁能力 | Nmap、Masscan、[[info-gathering-tools-collection\|信息收集工具集]]、[[src-asset-collection-vulnerability-hunting-workflow\|SRC 资产收集工作流]]、[[arl-continuous-asset-monitoring-fingerprint-detection\|ARL 持续监控]] | [[info-gathering-tools-collection]], [[src-asset-collection-vulnerability-hunting-workflow]], [[arl-continuous-asset-monitoring-fingerprint-detection]] |
| **2** | **漏洞利用** | 防护监测对**已知漏洞 (N-day/1-day)、零日漏洞 (0-day) 利用载荷、WebShell 投递、反序列化链**的检出与阻断能力 | [[vulnerability-platform-strategic-shift\|漏洞平台军火库]]、[[cve-id-application-guide\|CVE 申请与利用]]、[[log4j2-rce-reproduction\|Log4j2]]、[[struts2-memory-shell-injection\|Struts2 内存马]]、[[fastjson-deserialization-gadgets-shiro-anteros\|Fastjson 反序列化]] | [[vulnerability-platform-strategic-shift]], [[log4j2-rce-reproduction]], [[struts2-memory-shell-injection]], [[fastjson-deserialization-gadgets-shiro-anteros]] |
| **3** | **社工投递** | 终端防护、邮件网关、沙箱、用户安全意识对**钓鱼邮件、恶意宏、伪装软件、水坑攻击、二维码登录劫持**的拦截与上报能力 | [[phishing-website-creation-tutorial\|钓鱼网站制作]]、[[social-engineering-attack-techniques\|社会工程学攻击技术]]、[[qrljacking-qr-code-login-hijacking\|QRLJacking]]、[[office-macro-evasion\|Office 宏免杀]]、[[excel-4-macro-xlm-evasion\|Excel 4.0 宏]] | [[phishing-website-creation-tutorial]], [[social-engineering-attack-techniques]], [[qrljacking-qr-code-login-hijacking]], [[excel-4-macro-xlm-evasion]] |
| **4** | **凭据盗窃** | EDR、杀软、LSASS 保护 (PPL)、日志审计对 **Mimikatz、Lsassy、Procdump、注册表抓取、DPAPI 解密、浏览器凭据、SSH Key、历史记录** 的检出与阻断能力 | [[mimikatz-sekurlsa-pth-internals\|Mimikatz PtH 原理]]、[[mimikatz-source-code-architecture-golden-ticket-audit\|黄金票据]]、[[ppldump-userland-ppl-bypass-evasion\|PPLDump 绕过]]、[[windows-token-nerfing-pplguard-trusted-labels\|Token Nerfing 与 PPLGuard]]、[[credential-stuffing-password-hygiene\|撞库与凭据卫生]] | [[mimikatz-sekurlsa-pth-internals]], [[mimikatz-source-code-architecture-golden-ticket-audit]], [[ppldump-userland-ppl-bypass-evasion]], [[windows-token-nerfing-pplguard-trusted-labels]], [[credential-stuffing-password-hygiene]] |
| **5** | **内网横向** | 网络隔离、主机防火墙、流量分析、身份认证体系对 **PtH/PtT、SMB/WMI/RPC/WinRM/SSH 复用、Kerberos 委派攻击、ACL 滥用、端口转发/隧道技术** 的感知与遏制能力 | [[internal-network-pivoting-techniques\|内网穿透技术]]、[[smb-named-pipe-c2-communication\|SMB 命名管道 C2]]、[[named-pipe-smb-detection-sysmon\|Sysmon 管道检测]]、[[xd-security-internal-network-penetration-notes-day67-68\|横向移动实战]]、[[xd-security-internal-network-penetration-notes-day69-70\|代理隧道与 NTLM Relay]]、[[jumbo-internal-penetration-cheatsheet\|Jumbo 备忘录]]、[[frp内网渗透应用\|frp]]、[[iox-proxy-protocol-evasion\|iox]] | [[internal-network-pivoting-techniques]], [[smb-named-pipe-c2-communication]], [[named-pipe-smb-detection-sysmon]], [[xd-security-internal-network-penetration-notes-day67-68]], [[xd-security-internal-network-penetration-notes-day69-70]], [[jumbo-internal-penetration-cheatsheet]], [[frp内网渗透应用]], [[iox-proxy-protocol-evasion]] |
| **6** | **权限提升** | 内核补丁、配置加固、最小权限原则、进程保护 (PPL) 对 **内核漏洞、服务配置错误、DLL 劫持、令牌窃取、计划任务、启动项、驱动加载、容器逃逸** 的防御与告警能力 | [[xd-security-privilege-escalation-notes-day58-64\|提权技术体系]]、[[cve-2022-0847-dirty-pipe-linux-kernel-privilege-escalation\|DirtyPipe]]、[[vulnhub-doubletrouble-writeup\|Dirty COW 复现]]、[[ppl-injection-createprocess-bof-fix\|PPL 注入绕过]]、[[windows-scheduled-task-persistence-techniques\|计划任务持久化]]、[[docker-container-security-fundamentals\|容器逃逸]] | [[xd-security-privilege-escalation-notes-day58-64]], [[cve-2022-0847-dirty-pipe-linux-kernel-privilege-escalation]], [[vulnhub-doubletrouble-writeup]], [[ppl-injection-createprocess-bof-fix]], [[windows-scheduled-task-persistence-techniques]], [[docker-container-security-fundamentals]] |
| **7** | **后门隧道** | 流量基线、威胁狩猎、SSL 检测、DNS/HTTP/SMB/ICMP/DNS 隧道识别、内存马/WebShell/Rootkit 检出对 **C2 通信、持久化控制、数据外泄** 的感知与切断能力 | [[backdoor-persistence-techniques\|后门持久化技术]]、[[cobalt-strike-external-c2-smb-beacon\|CS External C2/SMB Beacon]]、[[http-proxy-tunneling-goproxy-netsh\|HTTP/SOCKS 隧道]]、[[pystinger-socks4-proxy-webshell-pivoting\|pystinger]]、[[c2-redirectors-malleable-c2-profiles\|C2 重定向与 Malleable Profile]]、[[memory-scanning-tools-evasion-techniques\|内存扫描对抗]]、[[phantom-dll-hollowing-technique\|Phantom DLL Hollowing]] | [[backdoor-persistence-techniques]], [[cobalt-strike-external-c2-smb-beacon]], [[http-proxy-tunneling-goproxy-netsh]], [[pystinger-socks4-proxy-webshell-pivoting]], [[c2-redirectors-malleable-c2-profiles]], [[memory-scanning-tools-evasion-techniques]], [[phantom-dll-hollowing-technique]] |

### 实施建议：从「点」到「链」的持续验证
- **原子能力模块化**：将上述七大类技术拆解为原子化测试用例（如「PtH 攻击-使用 Mimikatz+sekurlsa::pth」），纳入测试用例库。
- **场景化编排**：基于 ATT&CK 矩阵，组合原子用例构建「初始访问->凭据窃取->横向移动->持久化」完整攻击链场景。
- **紫队协作**：红队执行攻击，蓝队实时验证检测规则触发情况、响应流程有效性、遥测数据完整性，形成「攻-检-改」闭环。
- **度量体系**：覆盖率（技术覆盖/场景覆盖）、检出率、平均检出时间 (MTTD)、平均响应时间 (MTTR)、规则有效期管理。

> **方法论溯源**：该七大方法体系与 [[xd-security-incident-response-notes\|XD安全应急响应笔记]]、[[threat-attribution-tracing-techniques\|威胁溯源技术]]、[[redteam-hw-opsec-guidelines\|HW 红队 OPSEC 规范]] 中的攻击战术高度对齐，可作为[[security-study-group-methodology\|安全学习小组]]实战化训练大纲。

---

## 知识图谱交叉引用总览

| 论坛核心主题 | 关联知识库核心页面 | 关联知识库实战/工具页面 |
| :--- | :--- | :--- |
| **SCA / 软件供应链** | [[supply-chain-attack-fundamentals]], [[firmware-component-reuse-risk-analysis]], [[github-code-leakage-incident-response]] | [[firmwaretotal-iot-firmware-analysis-platform]], [[notepadpp-camellia-supply-chain-incident]], [[solarwinds-supply-chain-quake-asset-mapping]] |
| **DevSecOps / 工具链 / SDL** | [[web-app-security-review-checklist]], [[php-application-security-hardening]], [[code-audit-art-series-intro]] | [[sqlmap-api-automation]], [[pocsuite3-vulnerability-testing-framework]], [[observerward-0x727-web-fingerprint-tool]], [[arl-continuous-asset-monitoring-fingerprint-detection]] |
| **IAST / RASP / 运行时防护** | [[huoxian-security-wechat-archive-2023]] (洞态 IAST 技术栈) | [[huxin-jing-xss-active-defense-tool]] (护心镜 XSS 主动防御), [[memory-scanning-tools-evasion-techniques]] (内存扫描对抗视角) |
| **蓝队测试 / 紫队 / 持续验证** | [[attck-framework-enterprise-defense]], [[xd-security-incident-response-notes]], [[threat-attribution-tracing-techniques]] | 详见上表「七大方法」关联列 |

---

## 结语

ISC 2020 安全开发与测试论坛系统性地揭示了当时国内头部厂商与金融甲方在**软件供应链治理、DevSecOps 工程化落地、IAST 技术选型、蓝队实战化测试体系建设**四大方向的共识与实践：

1.  **治理前置**：SCA 不只是扫描器，是贯穿 SDLC 的持续治理体系，核心在于「左移」与「自动化闭环」。
2.  **工具链即流程**：DevSecOps 成功的关键不在于买了多少工具，而在于将安全活动「原子化、标准化、门禁化」嵌入研发流水线，并解决「效率与共识」难题。
3.  **IAST 为王**：在追求「开发自测、自动化回归、零误报」的当下，IAST 凭借运行时数据流可视化优势，成为替代 SAST/DAST 的核心引擎。
4.  **实战化验证**：安全建设最终靠「打」出来。蓝队视角的七大测试方法（侦察、利用、社工、凭据、横向、提权、隧道）构建了对标 ATT&CK 的持续安全验证框架，是从「合规有文档」走向「实战有防御」的关键跃迁。

> **引用建议**：本页面可作为[[program-analysis\|程序分析]]分类下「安全开发测试方法论」专题的索引页，配合上表交叉引用网络，支撑从战略认知到战术工具的全链路知识检索。

## 来源

- [360数字安全-202001-202009_032](../sources/360数字安全-202001-202009_032.md)
