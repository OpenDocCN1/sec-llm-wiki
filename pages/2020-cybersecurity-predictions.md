---
title: The Hacker News 2020 网络安全与网络犯罪五大趋势预测
description: 基于 The Hacker News 2020 年预测文章，结构化沉淀合规疲劳、供应链攻击激增、外部攻击面扩大、云配置错误、密码重用与钓鱼攻击等五大核心趋势，与
  CYFIRMA 预测报告形成多源对比视角，构建 2020 年代网络威胁认知框架。
category: ai-security
tags:
- The Hacker News
- 2020年网络安全预测
- 合规疲劳
- 供应链攻击
- 外部攻击面
- 云配置错误
- 密码重用
- 钓鱼攻击
- 网络犯罪趋势
date: 2020-01-01
updated: '2026-11-21'
---

## 概述

本页面基于 **The Hacker News** 于 2019 年 12 月发布的《2020 年全球网络安全和网络犯罪五大趋势预测》进行结构化沉淀。文章从合规监管、供应链风险、攻击面管理、云安全配置、身份认证与社工攻击五大维度，勾勒出 2020 年网络威胁的实战化图景。

与知识库现有页面 [[2020-cybersecurity-predictions]]（CYFIRMA 2020 年网络威胁预测报告）形成 **「威胁情报机构视角」与「安全媒体观察视角」的双源互证**，共同构建 2020 年代网络安全威胁认知框架的互补拼图。

---

## 一、合规疲劳将在安全专业人员中蔓延

### 核心观点

- **多重法规并行挤压**：CCPA（加州消费者隐私法案）、GDPR（欧盟通用数据保护条例）叠加，若美国 50 个州各自立法，企业将面临 **50+ 条重叠甚至相互矛盾** 的合规要求
- **处罚力度升级**：CCPA 最高罚款 **7,500 美元/故意违规**，2,500 美元/非故意违规，具备域外效力（无论加州居民身处何地均适用）
- **资源错配现实**：司法系统滞后、网络安全技能短缺、预算不足，导致安全团队 **「因噎废食」式放弃合规投入**

### 关键数据点

| 法规 | 核心要求 | 罚款上限 | 域外效力 |
|------|----------|----------|----------|
| **GDPR** | 数据主体权利、隐私设计、DPO 指定 | 全球营收 4% 或 2000 万欧元 | 是 |
| **CCPA** | 知情权、删除权、选择退出销售权、非歧视权 | 7,500 美元/故意违规 | 是（针对加州居民数据） |

### 防御启示

- 建立 **统一合规治理框架**，以最严格标准（GDPR）为基线覆盖衍生法规
- 引入 **自动化合规检查工具链**，将合规要求转化为可执行的技术控制策略
- 关注 **数据分类分级** 与 **数据流向地图** 建设，从源头降低合规范围

> **知识库关联**：[[insider-threat-courier-waybill-data-leakage]]（个人信息保护法合规映射）、[[real-name-authentication-privacy-crisis-2015]]（实名认证体系系统性漏洞与隐私危机）、[[360-financial-security-solution]]（金融行业 APT 威胁情报与合规驱动的安全运营体系）

---

## 二、第三方数据泄露将主导威胁格局（供应链攻击激增）

### 核心观点

- **供应链攻击同比激增 78%**（赛门铁克 2019 数据），成为数据泄露**主导攻击向量**
- **企业专业化分工的必然代价**：核心业务聚焦导致辅助流程大量外包，**第三方/四方供应商成为最薄弱环节**
- **供应商安全投入不足**：供应商自身处于动荡竞争中，难以提供「像样的网络安全和数据保护」
- **暴露窗口期极长**：IBM 报告 2019 年平均漏洞发现时间 **206 天**，往往由外部研究人员/媒体披露而非内部发现

### 典型攻击链

```mermaid
graph LR
    A[目标企业核心业务] --> B[外包给供应商 A/B/C]
    B --> C[供应商安全建设薄弱]
    C --> D[攻击者突破供应商边界]
    D --> E[横向移动至目标企业内网/数据]
    E --> F[窃取知识产权/商业机密/客户数据]
```

### 历史佐证案例（2019 年前后）

| 事件 | 供应商角色 | 影响范围 | 根因 |
|------|------------|----------|------|
| **Capital One 数据泄露** | AWS S3 配置错误（云服务商共享责任） | 1 亿美国人、600 万加拿大人 | 云存储桶配置不当 |
| **Elasticsearch 27 亿记录裸库** | 云存储误配置（第三方托管） | 腾讯/新浪/网易等邮箱数据 | 无认证访问控制 |
| **美国出生证明 75 万份泄露** | AWS S3 存储桶公开 | PII 敏感信息 | 云配置审计缺失 |
| **Event-Stream npm 供应链投毒** | 开源维护者账号劫持 | 千万级下游应用 | 依赖链完整性验证缺失 |

> **知识库关联**：
> - [[critical-infrastructure-cyber-attack-trends]]（供应链攻击向关键基础设施蔓延趋势深度分析）
> - [[cve-2016-1897-ffmpeg-arbitrary-file-read]]（FFmpeg 旧版本被重命名集成导致连锁漏洞，12 万 APP 扫描 5% 受影响）
> - [[360-appscan-mobile-vulnerability-tools]]（移动端供应链漏洞检测工具实战落地）
> - [[yunbiaoju-smart-locker-cloud-vulnerability-case-study]]（云镖局智能快递柜云平台未授权访问，150 万订单泄露）
> - [[quake-extended-threat-intelligence-application]]（攻击面管理三空间映射：供应链风险监控与数据库泄露风险发现年 35 万+ 实例）

### 防御建设方向

1. **供应商安全准入分级**：按数据敏感度/业务关键度分级，差异化安全要求
2. **SBOM（软件物料清单）强制化**：开源组件全生命周期治理、可复现构建、签名验证
3. **持续威胁暴露管理（CTEM）**：[[quake-extended-threat-intelligence-application]] 所述「攻击面数据订阅服务」监控供应商资产变更
4. **零信任架构下的供应链微隔离**：最小权限访问、持续验证、假设失陷建模

---

## 三、外部攻击面将继续扩大且不受控制

### 核心观点

- **攻击面定义外延**：外部攻击面 = **攻击者可从互联网访问的所有数字资产**（不仅含传统 Web/网络服务器，更含 REST API、Web Service、混合云应用、托管在外部平台的关键业务数据）
- **资产管理盲区**：传统资产入库良好，**新型数字资产「无人关注、无人维护、无人监控、无人防护」**」
- **IoT/云原生加速扩散**：IDG CSO Online 数据显示 **61% 组织 2019 年经历过 IoT 安全事件**
- **衍生风险面**：恶意应用、欺诈、钓鱼、非法占用网站（品牌劫持、域名抢注）进一步放大攻击面

### 资产类型与风险矩阵

| 资产类别 | 典型示例 | 常见风险 | 发现难度 |
|----------|----------|----------|----------|
| **传统资产** | Web 服务器、邮件网关、VPN 网关 | 已知漏洞、弱口令、证书过期 | 低（已纳入 CMDB） |
| **云原生资产** | S3 存储桶、Serverless 函数、K8s API Server、容器镜像仓库 | 配置错误、匿名访问、镜像投毒 | 中（跨账号/跨区域） |
| **API/微服务** | REST/gRPC/GraphQL 端点、Swagger 文档泄露 | BOLA/认证绕过/速率限制缺失/数据过度暴露 | 高（版本迭代快、文档不同步） |
| **IoT/OT 设备** | 网关、摄像头、PLC、智能门锁、工业路由器 | 固件漏洞、默认凭证、明文协议、供应链后门 | 极高（设备异构、无 Agent、跨网段） |
| **影子 IT / 品牌资产** | 遗忘子域名、测试环境、废弃项目、仿冒域名/钓鱼站点 | 子域名接管、信息泄露、品牌劫持、凭证钓取 | 高（需外部视角持续测绘） |

### 攻击面管理（ASM）落地路径

> **知识库关联**：
> - [[360-quake-wechat-archive-202011-202304]]（360 Quake 网络空间测绘威胁狩猎实战）
> - [[quake-cdn-asset-discovery-capabilities]]（CDN 资产发现与攻击面识别：3000 万级 CDN IP、400+ 指纹库、一键排除 CDN）
> - [[quake-github-pages-domain-takeover-detection]]（GitHub Pages 子域名接管检测实战）
> - [[quake-search-syntax-usage-tips]]（Quake 搜索语法实战：批量资产发现、证书字段检索、Favicon 关联拓展）
> - [[360-iot-security-wechat-archive-201908-202107]]（IoT 安全研究：在野 0day 追踪、固件安全自动化分析平台 FirmwareTotal）
> - [[honeypot-fingerprinting-quake-scanning]]（蜜罐指纹识别与全网测绘：36 万+ 蜜罐服务分布规律分析）

### 关键能力建设清单

- [ ] **全资产持续测绘**：无状态主动扫描 + 被动 DNS/证书/威胁情报融合
- [ ] **资产指纹识别与分类**：产品/版本/组件/配置/漏洞关联标签化
- [ ] **攻击面变更监控**：新增资产/端口/服务/证书/子域名/代码仓库实时告警
- [ ] **风险定级与闭环**：基于可利用性/资产价值/威胁情报的动态评分修复工单流转

---

## 四、云配置错误将暴露数十亿条记录

### 核心观点

- **云迁移加速**：Forbes 预测 2020 年企业 **83% 工作负载迁移上云**
- **责任共担模型认知偏差**：Gartner 指出 **95% 云安全故障由客户而非云厂商造成**
- **配置错误成首因**：2019 年重大数据泄露中，**很大一部分源于配置不当的云存储**
- **技能与工具滞后**：云安全技能培训、专职人员配备远远落后于上云速度

### 标杆案例：Capital One 数据泄露（2019 年 7 月）

| 维度 | 详情 |
|------|------|
| **攻击向量** | 配置错误的 AWS S3 存储桶（WAF 规则误配置导致 SSRF 访问元数据服务获取临时凭证） |
| **影响规模** | ~1 亿美国人、600 万加拿大人信用申请数据（含 14 万 SSN、8 万银行账号） |
| **直接损失** | Capital One 预估 1.5 亿美元；FBI 后续披露 **多达 30 个其他组织因同类配置不当受攻击** |
| **根因复盘** | 1) WAF 规则过度放行 2) IAM 角色过度授权 3) 缺乏 S3 公开访问持续审计 4) 元数据服务 IMDSv1 无强制令牌 |

### 云配置错误高频模式（MITRE ATT&CK for Cloud 映射）

| TTP 编码 | 技术名称 | 典型配置错误 | 检测思路 |
|----------|----------|--------------|----------|
| **T1530** | 云存储对象访问 | S3/OSS/COS 桶公开读/写、匿名访问策略 | CSPM 持续扫描、Bucket ACL/策略变更告警 |
| **T1078.004** | 云账户有效凭证 | 密钥泄露、过度授权 IAM 角色、未轮换访问密钥 | 云审计日志异常行为分析、权限边界强制 |
| **T1526** | 云服务发现 | 公开暴露的 K8s API Server、etcd、Consul、Redis、ES | 网络空间测绘持续资产发现、未授权访问探测 |
| **T1578.002** | 云基础设施配置修改 | 安全组大开、网络 ACL 放行、防火墙规则误删 | 基础设施即代码 合规策略、漂移检测 |
| **T1608.001** | 阶段能力：上传恶意镜像 | 容器镜像仓库匿名推拉、未签名镜像部署 | 镜像签名验证、准入策略、运行时保护 |

> **知识库关联**：
> - [[us-birth-certificate-data-leak-2019]]（AWS S3 误配置导致 75 万份出生证明泄露）
> - [[elasticsearch-2-7b-email-leak-2019]]（Elasticsearch 裸库暴露 27 亿邮箱、10 亿明文密码、80 万出生证明）
> - [[doh-impact-enterprise-dns-security]]（DoH 加密 DNS 导致企业云流量监控盲区）
> - [[360-zhouhe-huoan-platforms]]（宙合 NDR/虎安 EDR/CWPP 云原生安全运营平台体系）
> - [[isc2022-360soc-security-operations]]（ISC 2022 亿级流量元宇宙大会云原生安全运营保障实战）

### 云安全态势管理（CSPM）最小可行性实践

1. **基线合规**：CIS Benchmarks / 等保 2.0 云扩展要求 / NIST 800-53 映射规则集
2. **漂移检测**：IaC 状态与运行时状态持续对比、GitOps 变更审计
3. **最小权限强制**：权限边界、SCP、条件键、会话策略多层收敛
4. **数据安全态势管理（DSPM）**：敏感数据自动发现、分类、访问分析、加密验证
5. **云威胁检测与响应（CDR）**：审计日志实时流式分析、MITRE Cloud ATT&CK 覆盖、自动化遏制

---

## 五、密码重用与钓鱼攻击将激增

### 核心观点

- **凭证库海量积累**：ImmuniWeb 数据显示，《财富》500 强企业 **2100 万+ 有效凭证** 在暗网暴露（2019 年）
- **攻击者偏好「低成本高回报」**：**密码喷射、凭证填充、钓鱼** 远优于耗时 APT、昂贵 0day、复杂 SAP 漏洞利用
- **IAM 覆盖盲区**：即使核心系统部署了强密码策略、MFA、异常监控，**外围 SaaS（CRM/ERP/协作平台）、弹性公有云账号常被遗漏**
- **失效凭证仍有价值**：过期/无效密码可作为 **社会工程学素材**（构造钓鱼邮件、智能爆破字典、身份冒充诱饵）

### 攻击技术演进链

```mermaid
graph LR
    A[暗网凭证泄露库] --> B[凭证填充]
    A --> C[密码喷射]
    A --> D[钓鱼邮件定制化]
    B --> E[账户接管]
    C --> E
    D --> E
    E --> F[横向移动/数据窃取/勒索/供应链跳板]
    F --> G[新凭证获取] --> A
```

### 钓鱼攻击工业化特征

| 特征 | 说明 | 对抗难点 |
|------|------|----------|
| **模块化钓鱼套件** | PhaaS（Phishing-as-a-Service）提供页面克隆、证书申请、反检测、数据回传一体化 | 基础设施快速轮换、域名声誉逃逸 |
| **多渠道投递** | 邮件 + 短信 + 即时通讯 + 社交媒体 + 语音 + 二维码 | 单一渠道防御失效、用户认知负荷高 |
| **AI 增强诱饵** | LLM 生成高拟真度诱饵、Deepfake 语音/视频冒充高管、个性化上下文感知 | 传统特征匹配失效、需行为/语义分析 |
| **中间人钓鱼** | Evilginx2/Modlishka 反向代理窃取会话 Cookie、绕过 MFA | 合法域名 TLS 证书、用户无感知 |

> **知识库关联**：
> - [[sha-zhu-pan-fraud-analysis]]（杀猪盘诈骗全链路：四大分工架构、受害者画像、360 猎网平台反诈实战）
> - [[du-mengmeng-workplace-security-series]]（职场安全科普漫画：第 1 期「愿者上钩」钓鱼与撞库、第 3 期「百密一疏」弱口令与凭证填充、第 9 期「热祸招殃」移动端钓鱼防范）
> - [[daily-security-digest-20200101]]（星球大战主题钓鱼泛滥、酷我音乐供应链投毒）
> - [[360-liewang-platform-cybercrime-investigation]]（360 猎网平台：警企民协同打击网络诈骗、百城千校防诈骗）
> - [[bai-cheng-qian-xiao-fang-zha-pian-campaign]]（百城千校防诈骗启动仪式：6 万余师生参与、绿马甲志愿者队伍建设）
> - [[360-2019-network-fraud-trend-report]]（360 猎网平台 2 万条举报溯源：金融/交友/兼职诈骗三大高发领域、六大变种趋势）

### 身份威胁检测与响应（ITDR）建设要点

1. **凭证暴露持续监控**：暗网/代码托管/粘贴板/公开日志自动化爬取、去重、归属关联
2. **异常认证行为分析**：不可能旅行、新设备/ASN/地理位置、协议异常、令牌重放
3. **会话级风险评估**：Cookie/令牌异常、权限提升尝试、敏感操作越权
4. **自适应 MFA/零信任访问决策**：基于风险分数动态要求二因子、设备合规证明、微隔离授权
5. **钓鱼仿真与人员韧性度量**：红队钓鱼演练、点击率/上报率/凭证提交率追踪、定向强化培训

---

## 六、多源预测对比视角：The Hacker News vs CYFIRMA

| 预测维度 | The Hacker News（媒体观察视角） | CYFIRMA（威胁情报机构视角） | 互补融合结论 |
|----------|--------------------------------|----------------------------|--------------|
| **地缘政治驱动** | 隐性背景（供应链/合规源于贸易摩擦） | 显性核心：大国博弈→网络战常态化、新兴国家入局 | **地缘政治是深层推手，合规/供应链/攻击面是显性投射** |
| **威胁主体画像** | 网络罪商（低成本 ROI 驱动） | 国家级 APT + HaaS 商业化生态 | **国家级能力下放→网络犯罪工具化→攻击门槛降低→规模化爆发** |
| **供应链/第三方** | 核心趋势 #2：78% 增长、供应商安全投入不足 | 隐含于 HaaS/IAB、关键基础设施供应链渗透 | **供应链是「高投入低门槛」的最优跳板，兼具情报窃取与破坏双重价值** |
| **攻击面管理** | 核心趋势 #3：IoT/云/API/影子 IT 失控 | 隐含于 5G/IoT/AI 融合攻击面、空间测绘溯源 | **攻击面管理是「守内」前提，空间测绘是「知外」手段，需内外联动** |
| **云安全配置** | 核心趋势 #4：95% 客户责任、Capital One 案例 | 隐含于关键基础设施云迁移、云原生威胁 | **云配置错误是「共享责任模型认知偏差」与「技能滞后」的共振产物** |
| **身份与社工** | 核心趋势 #5：2100 万凭证、钓鱼工业化、MFA 绕过 | 隐含于 Deepfake 社工、鱼叉式钓鱼、初始访问代理 | **身份是新边界，凭证泄露是燃料，AI 增强社工是引爆器** |
| **新兴技术威胁** | 涉及较少（IoT/云为主） | 系统覆盖：5G/量子/AI/区块链/无人机/VR | **CYFIRMA 提供前瞻雷达，The Hacker News 聚焦当下落地风险** |
| **时间维度** | 2020 单年度操作性预测 | 战略周期（量子 2030+、地缘长周期） | **短期战术防御与长期战略建设双轨并行** |

### 验证闭环：2020-2023 实况回望

| 预测项 | 2020-2023 实况 | 验证结论 | 关键佐证 |
|--------|----------------|----------|----------|
| **合规疲劳** | GDPR/CCPA/LGPD/PIPL 叠加、Schrems II 导致跨境传输合规危机、各行业垂直法规细分 | **应验并加剧** | [[360-financial-security-solution]]（金融合规驱动安全运营）、[[insider-threat-courier-waybill-data-leakage]]（个人信息保护法合规映射） |
| **供应链攻击主导** | SolarWinds、Log4j2、Kaseya、CodeCov、MoveIT 连环爆发、SBOM 强制化（EO 14028）、SLSA 成主流 | **超预期爆发** | [[critical-infrastructure-cyber-attack-trends]]、[[cve-2016-1897-ffmpeg-arbitrary-file-read]]、[[quake-extended-threat-intelligence-application]] |
| **攻击面失控** | 远程办公/云原生/IoT 爆发式增长、ASM/Gartner Hype Cycle 进入生产成熟期、Quake/Shodan/Censys 商业化成熟 | **全面应验** | [[360-quake-wechat-archive-202011-202304]]、[[quake-cdn-asset-discovery-capabilities]]、[[360-iot-security-wechat-archive-201908-202107]] |
| **云配置错误** | 2020-2023 年前 5 大数据泄露中 3 起源于云配置错误、CSPM 市场年复合增长率超 25% | **持续主导** | [[us-birth-certificate-data-leak-2019]]、[[elasticsearch-2-7b-email-leak-2019]]、[[360-zhouhe-huoan-platforms]] |
| **凭证/钓鱼激增** | 勒索软件初始访问 80%+ 来自凭证复用/钓鱼/VPN 漏洞、PhaaS 产业化、AiTM 绕过 MFA 成标配 | **技术演进超预期** | [[sha-zhu-pan-fraud-analysis]]、[[du-mengmeng-workplace-security-series]]、[[360-2019-network-fraud-trend-report]] |

---

## 七、防御体系建设指引：从五大趋势到统一能力模型

### 统一防御能力地图

```mermaid
graph TB
    subgraph 战略层
        A[威胁情报驱动的风险治理] --> B[合规统一框架与自动化]
        A --> C[供应链安全免疫体系]
        A --> D[攻击面持续管理 ASM]
        A --> E[云安全态势管理 CSPM/DSPM]
        A --> F[身份威胁检测响应 ITDR]
    end

    subgraph 战术层
        B --> B1[数据分类分级/流向地图]
        B --> B2[策略即代码/合规即代码]
        C --> C1[供应商分级/SBOM/零信任准入]
        C --> C2[软件供应链完整性/可复现构建]
        D --> D1[全资产测绘/指纹/变更监控]
        D --> D2[风险定级/暴露面收敛/红蓝验证]
        E --> E1[基线合规/漂移检测/最小权限]
        E --> E2[云威胁检测 CDR/数据安全 DSPM]
        F --> F1[凭证暴露监控/异常认证/会话风险]
        F --> F2[自适应 MFA/钓鱼韧性/零信任访问]
    end

    subgraph 作战层
        G[统一安全运营平台 SOC] --> H[SOAR 自动化编排]
        G --> I[威胁狩猎/紫队演练]
        G --> J[实战化红蓝对抗]
        H --> K[检测规则/签名/基线自动下发]
        K --> L[EDR/NDR/XDR/身份/云/邮件/数据 联动响应]
    end

    L --> A
```

### 关键能力建设优先级矩阵（基于五大趋势交叉验证）

| 优先级 | 能力域 | 核心建设任务 | 关联趋势 | 知识库落地参考 |
|--------|--------|--------------|----------|----------------|
| **P0** | **攻击面管理 ASM** | 全资产持续测绘、指纹识别、变更监控、风险定级闭环 | #3 攻击面失控、#2 供应链、#4 云配置 | [[360-quake-wechat-archive-202011-202304]]、[[quake-cdn-asset-discovery-capabilities]]、[[quake-extended-threat-intelligence-application]] |
| **P0** | **身份威胁检测 ITDR** | 凭证暴露监控、异常认证分析、会话风险、自适应 MFA、钓鱼韧性 | #5 凭证/钓鱼、#2 供应链跳板 | [[sha-zhu-pan-fraud-analysis]]、[[du-mengmeng-workplace-security-series]]、[[360-liewang-platform-cybercrime-investigation]] |
| **P0** | **云安全态势 CSPM/DSPM** | 基线合规、漂移检测、最小权限、数据发现分类、CDR 威胁检测 | #4 云配置、#3 云资产攻击面 | [[us-birth-certificate-data-leak-2019]]、[[elasticsearch-2-7b-email-leak-2019]]、[[360-zhouhe-huoan-platforms]] |
| **P1** | **供应链安全免疫** | 供应商分级、SBOM 强制、可复现构建、签名验证、零信任微隔离 | #2 供应链主导、#3 影子 IT | [[critical-infrastructure-cyber-attack-trends]]、[[cve-2016-1897-ffmpeg-arbitrary-file-read]]、[[yunbiaoju-smart-locker-cloud-vulnerability-case-study]] |
| **P1** | **统一合规自动化** | 数据分类分级、流向地图、策略即代码、跨法规映射、持续审计 | #1 合规疲劳 | [[insider-threat-courier-waybill-data-leakage]]、[[360-financial-security-solution]] |
| **P1** | **威胁情报融合平台** | APT 画像/IAB 监控/武器化漏洞跟踪/地缘政治关联/自动化下发 | 跨域贯穿（CYFIRMA 视角） | [[2020-cybersecurity-predictions]]、[[360-src-threat-intelligence-bounty-2017]]、[[cobalt-strike-team-server-quake-scanning]] |
| **P2** | **实战化红蓝/紫队** | 常态化实网演练、攻击路径复盘、防御有效性度量、紫队协作改进 | 全趋势验证 | [[360-real-combat-exercise-case-study]]、[[isc2022-360soc-security-operations]] |

---

## 八、相关知识库入口与延伸阅读

### 核心专题聚合
- **双源预测对比**：[[2020-cybersecurity-predictions]]（CYFIRMA 2020 预测深度解析：地缘政治/APT/HaaS/奥运/多态/量子）
- **年度复盘验证**：[[2022-cybersecurity-year-review]]（2022 实况：勒索/数据泄露/间谍软件/俄乌网战/擦除恶意软件/云身份/车联网）
- **供应链/关键基础设施**：[[critical-infrastructure-cyber-attack-trends]]、[[cve-2016-1897-ffmpeg-arbitrary-file-read]]、[[360-appscan-mobile-vulnerability-tools]]、[[yunbiaoju-smart-locker-cloud-vulnerability-case-study]]
- **攻击面管理/空间测绘**：[[360-quake-wechat-archive-202011-202304]]、[[quake-cdn-asset-discovery-capabilities]]、[[quake-extended-threat-intelligence-application]]、[[quake-github-pages-domain-takeover-detection]]、[[quake-search-syntax-usage-tips]]
- **云安全/配置错误**：[[us-birth-certificate-data-leak-2019]]、[[elasticsearch-2-7b-email-leak-2019]]、[[doh-impact-enterprise-dns-security]]、[[360-zhouhe-huoan-platforms]]、[[isc2022-360soc-security-operations]]
- **身份/钓鱼/诈骗**：[[sha-zhu-pan-fraud-analysis]]、[[du-mengmeng-workplace-security-series]]、[[360-liewang-platform-cybercrime-investigation]]、[[bai-cheng-qian-xiao-fang-zha-pian-campaign]]、[[360-2019-network-fraud-trend-report]]
- **实战演练/红蓝对抗**：[[360-real-combat-exercise-case-study]]、[[isc2022-360soc-security-operations]]
- **APT/威胁情报**：[[2020-cybersecurity-predictions]]、[[apt-c-08-mobile-attack-analysis]]、[[north-korea-apt-operations-south-korea]]、[[hwp-vulnerability-exploitation-north-korea]]、[[cobalt-strike-team-server-quake-scanning]]
- **IoT/5G/车联网**：[[360-iot-security-wechat-archive-201908-202107]]、[[360-iot-security-protection-plan]]、[[5g-reasoner-protocol-vulnerability-analysis]]、[[mercedes-benz-mbux-vulnerabilities-2021]]、[[1024-security-team-wechat-archive-202204-202209]]
- **勒索软件演进**：[[360-2019-ransomware-annual-review]]、[[buran-ransomware-technical-analysis]]、[[ransomware-history-30-year-evolution]]、[[hvv-2021-vulnerability-collection]]
- **合规/数据安全/隐私**：[[insider-threat-courier-waybill-data-leakage]]、[[real-name-authentication-privacy-crisis-2015]]、[[360-financial-security-solution]]、[[301-data-security-internet-finance]]
- **白帽生态/人才建设**：[[360-src-white-hat-growth-plan]]、[[360src-2020-white-hat-hero-ranking]]、[[white-hat-geek-festival-2020]]、[[butian-white-hat-conference-2023]]、[[oppo-ogeek-2019-network-security-challenge]]、[[0w1club-tiesan-training-camp]]

### 日度威胁情报流（2019 年底 - 2020 年初快照）
- [[daily-security-digest-20191231]]（拉斯维加斯最易受攻击城市、Cloud Hopper 供应链间谍、路由器 RCE、IoT 隐私、朝鲜 Thallium 起诉）
- [[daily-security-digest-20200101]]（Travelex 勒索瘫痪、星球大战钓鱼、酷我音乐供应链投毒、特斯拉调查、DoH/DoT 盲点、小米摄像头漏洞、星巴克 API 泄露、汇丰异常扣费）
- [[daily-security-digest-20200102]]-[[daily-security-digest-20200318]]（CurveBall、Citrix、ThinkPHP/Weblogic RCE、SMBGhost 等 2020 早期关键漏洞动态）

---

## 九、页面维护说明

- **创建基线**：基于 The Hacker News 2020 年预测文章（2019-12-03 发布）结构化沉淀，补充合规疲劳、供应链攻击、攻击面扩大、云配置错误、凭证与钓鱼五大专题，并与 [[2020-cybersecurity-predictions]]（CYFIRMA）形成多源对比视角。
- **更新策略**：每年度结合 [[2022-cybersecurity-year-review]] 等回顾页面补充「预测-验证」对照表；重大供应链事件（SolarWinds/Log4j2/MoveIT）、云泄露案例、钓鱼技术演进（AiTM/PhaaS/Deepfake）、合规法规新颁布（PIPL/DSL/CSL/各州隐私法）时同步追加。
- **分类定位**：归属 `ai-security` 分类，作为「威胁趋势预测类」知识锚点，与「漏洞分析类」「实战复盘类」「工具工程类」页面形成交叉引用网络。
- **交叉引用原则**：仅引用知识库中**已存在**的页面（`[[wikilink]]`），避免悬空链接；新增页面时同步补齐反向索引。

> **知识图谱坐标**：本页连接「合规监管驱动因」→「供应链/第三方风险传导」→「攻击面失控量化」→「云配置/身份双重失守」→「钓鱼/凭证工业化爆发」→「双源预测对比融合」→「年度验证闭环」→「统一防御能力模型」→「知识库专题入口」，形成完整的 **监管视角-攻击视角-资产视角-身份视角-融合防御** 认知闭环。

---

## 来源

- The Hacker News：《2020年全球网络安全和网络犯罪五大趋势预测》（2019-12-03 发布）
- 原文链接：http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247485478&idx=3&sn=1a0caff85598f4be293b1899e72ca9be
- [360数字安全-201909-202001_024](../sources/360数字安全-201909-202001_024.md)
- [360数字安全-201909-202001_086](../sources/360数字安全-201909-202001_086.md)
