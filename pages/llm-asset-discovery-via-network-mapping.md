---
title: LLM 资产发现：基于网络空间测绘的 ChatGPT/LLM 公网暴露资产枚举方法论
description: 系统梳理利用 360 Quake 等网络空间测绘引擎发现公网暴露的 ChatGPT/LLM 应用、API 与模型资产的完整方法论，涵盖指纹识别语法、服务枚举技术、未授权访问风险评估模型及攻击面管理实战落地。
category: ai-security
tags:
- 网络空间测绘
- 360 Quake
- LLM 资产发现
- ChatGPT 安全
- AI 资产枚举
- 攻击面管理
- 未授权访问
- 指纹识别
date: '2023-03-15'
updated: '2026-11-18'
---

## 概述

随着大语言模型（LLM）技术的爆发式普及，大量基于 ChatGPT、GPT-3/4、LLaMA 等模型的衍生应用、API 代理、镜像站点及开源部署实例涌现于公网。这些资产往往因配置不当、默认弱口令、调试接口未关闭等原因暴露于互联网，形成新型攻击面。本页面基于 360 Quake 空间测绘引擎的实战案例，系统沉淀 **LLM 资产发现的标准化方法论**，覆盖指纹识别、服务枚举、风险分级及持续监测体系。

> **核心洞察**：网络空间测绘不仅是资产发现工具，更是 **AI 供应链安全** 与 **模型治理** 的基础设施视角入口。通过协议层特征与应用层语义的双维度指纹，可将零散的 LLM 暴露资产纳入统一攻击面管理台账。

## 指纹识别体系：从协议特征到语义指纹

### Quake 官方内置指纹：`app:"ChatGPT WEB应用"`

360 Quake 已内置针对主流 LLM Web 界面的识别规则，覆盖：

| 指纹名称 | 典型匹配目标 | 识别依据 |
|----------|--------------|----------|
| `ChatGPT WEB应用` | 官方 ChatGPT Web、开源镜像（如 ChatGPT-Next-Web、Chatbox 部署页） | HTTP Title、Body 关键词、JS 资源哈希、favicon.ico 指纹 |
| `OpenAI API` | 官方 `api.openai.com` 及兼容协议的代理网关 | HTTP Header `openai-version`、`x-ratelimit-*`、响应 JSON 结构 |
| `Hugging Face Inference API` | `api-inference.huggingface.co` 及自托管 TGI 实例 | `/models/` 路径特征、Model Card 元数据 |
| `LocalAI / Ollama / Text-Generation-WebUI` | 开源本地部署框架默认 Web UI | 端口特征（8080/11434/7860）、前端框架指纹 |

**实战语法示例**：

```bash
# 精准匹配 ChatGPT Web 类应用
app:"ChatGPT WEB应用"

# 组合查询：特定国家/地区 + 指纹 + 端口
country:"CN" && app:"ChatGPT WEB应用" && port:"80,443,8080,3000"

# 发现暴露的 OpenAI 兼容 API 网关
app:"OpenAI API" || (header:"openai-version" && port:"443")

# 定位 Hugging Face TGI 推理服务
app:"Hugging Face Inference API" || (body:"text-generation-inference" && port:"80,443")
```

### 自定义深度指纹：HTTP 多维度特征提取

参考 [[360quake-space-mapping-wechat-archive-202011-202304]] 中「深度协议特征分析」方法论，构建 LLM 专属指纹库：

| 维度 | 提取字段 | LLM 典型特征值 |
|------|----------|----------------|
| **HTTP Header** | `Server`、`X-Powered-By`、`Via` | `nginx` + `next.js`、`vercel`、`fastapi`、`uvicorn` |
| **HTML Body** | `<title>`、Meta 标签、JS 变量 | `ChatGPT`、`GPT-3`、`GPT-4`、`LLaMA`、`Vicuna`、`Alpaca`、`Chatbot` |
| **JS 资源** | 关键脚本路径、哈希 | `/static/js/main.*.js` (Next.js)、`/assets/index.*.js` (Vite)、`chunk-vendors.*` (Vue CLI) |
| **API 响应** | `/v1/models`、`/health`、`/metrics` | `{"object":"list","data":[{"id":"gpt-3.5-turbo"}]`、`{"status":"ok"}` |
| **SSL 证书** | CN、SAN、Issuer | `*.openai.com`、自签名、Let's Encrypt 通配符证书 |
| **Favicon** | MurmurHash3 / MD5 | 官方绿色图标变体、Hugging Face 黄色、自定义 Logo |

**自定义指纹编写规范（Quake DSL）**：

```yaml
# 示例：识别 ChatGPT-Next-Web 部署实例
fingerprint:
  name: "ChatGPT-Next-Web"
  product: "LLM Web UI"
  protocol: http
  match:
    - type: body
      keyword: "ChatGPT-Next-Web"
    - type: title
      regex: "ChatGPT.*Next.*Web"
    - type: js_hash
      value: "a1b2c3d4e5f6..."  # 关键 chunk 文件哈希
    - type: favicon_hash
      value: "-1234567890"
```

## 服务枚举与资产分类体系

### 资产分类矩阵

| 资产类型 | 典型代表 | 暴露风险等级 | 典型 Quake 查询 |
|----------|----------|--------------|-----------------|
| **官方/半官方服务** | `chat.openai.com`、`api.openai.com`、`platform.openai.com` | 低（厂商运维） | `domain:"openai.com"` |
| **开源镜像/演示站** | `chatgpt-next-web.vercel.app`、各类 Hugging Face Space | 中（依赖部署者配置） | `app:"ChatGPT WEB应用" && org:"Vercel"` |
| **企业内部代理/网关** | 公司内网部署的 OpenAI API 代理、Key 池管理平台 | **高**（常含密钥泄露、未授权访问） | `app:"OpenAI API" && !domain:"openai.com"` |
| **个人/团队自建实例** | LocalAI、Ollama、Text-Generation-WebUI、FastChat 暴露公网 | **高**（默认无认证、调试端口开放） | `port:"11434,7860,8080,8000" && (body:"Ollama" || body:"LocalAI" || body:"FastChat")` |
| **模型托管/推理服务** | Hugging Face TGI、vLLM、TGI-GPU、BentoML 部署 | 中高（模型权重下载、推理滥用） | `app:"Hugging Face Inference API" || body:"text-generation-inference"` |
| **开发/测试环境** | Staging/Dev 环境的 LLM 应用、带调试面板的部署 | **极高**（信息泄露、Prompt Injection 试验场） | `subdomain:"staging,dev,test,demo" && app:"ChatGPT WEB应用"` |

### 关键资产属性采集清单

发现资产后，需自动化采集以下字段构建 **LLM 资产台账**：

```json
{
  "asset_id": "quake:asset:uuid",
  "asset_type": "LLM_Web_App | API_Gateway | Model_Serving | Proxy_Pool",
  "base_info": {
    "ip": "203.0.113.45",
    "port": 443,
    "protocol": "https",
    "domain": "chat.example.com",
    "title": "Company Internal ChatGPT",
    "server": "nginx/1.22.0",
    "tech_stack": ["Next.js", "Vercel", "OpenAI Proxy"]
  },
  "llm_specific": {
    "model_exposed": ["gpt-3.5-turbo", "gpt-4", "llama-2-7b-chat"],
    "api_endpoints": ["/v1/chat/completions", "/v1/models", "/v1/embeddings"],
    "auth_mechanism": "none | api_key | jwt | oauth2 | custom_header",
    "rate_limit": "present | absent",
    "streaming_support": true,
    "admin_panel": "/admin | /dashboard | /playground",
    "debug_endpoints": ["/actuator", "/metrics", "/health", "/debug"]
  },
  "risk_indicators": {
    "unauthorized_access": true,
    "api_key_leakage": false,
    "prompt_injection_surface": "high",
    "data_exfiltration_risk": "medium",
    "model_extraction_feasibility": "low"
  },
  "discovery_source": "quake",
  "first_seen": "2023-03-10T14:22:00Z",
  "last_seen": "2023-03-15T08:00:00Z"
}
```

## 未授权访问风险评估模型

### 风险分级矩阵（CVSS-LLM 适配版）

| 维度 | 低 (1-3) | 中 (4-6) | 高 (7-9) | 致命 (10) |
|------|----------|----------|----------|-----------|
| **认证缺失** | 需强认证 (OAuth2/MFA) | 仅 API Key 无轮换 | 无认证/默认弱口令 | 无认证 + 管理后台暴露 |
| **模型敏感度** | 通用开源模型 (LLaMA-7B) | 微调领域模型/专有小模型 | GPT-3.5/4 代理、商业闭源模型 | 含私有训练数据/RLHF 模型 |
| **数据流向** | 纯推理无持久化 | 有对话历史存储 | 关联向量数据库/RAG 知识库 | 直连生产业务数据/内网穿透 |
| **攻击面扩展** | 仅聊天接口 |含文件上传/代码执行沙箱 | 插件系统/Function Calling/Tools | 连接内网服务/SSRF 跳板 |
| **运维成熟度** | 完整 WAF/审计/限流 | 基础 Nginx 限流 | 无防护/默认配置 | 暴露调试端口/Actuator/Swagger |

### 典型高风险场景复盘

#### 场景 A：企业内部 Key 池代理未授权访问
- **Quake 发现语法**：`app:"OpenAI API" && body:"key_pool" && !domain:"openai.com"`
- **风险链条**：攻击者枚举 `/v1/models` 确认模型列表 → 无需 Key 直接调用 `/v1/chat/completions` → 窃取企业额度 → 结合 Prompt Injection 反推 System Prompt → 若挂载 RAG 则可检索内部知识库
- **影响评级**：**致命** — 直接导致模型调用成本劫持、知识产权泄露、合规违规

#### 场景 B：开源框架默认配置暴露管理接口
- **典型框架**：Text-Generation-WebUI (7860)、LocalAI (8080)、Ollama (11434)、FastChat (7860/21002)
- **暴露接口**：
  - `/api/v1/model` (模型切换/下载)
  - `/api/v1/training` (LoRA 训练接口)
  - `/actuator/env` / `/actuator/heapdump` (Spring Boot Actuator)
  - `/metrics` (Prometheus 指标含内网拓扑)
- **利用路径**：未授权模型下载 → 磁盘填满 DoS → 恶意模型上传供应链投毒 → Actuator 信息泄露辅助横向移动

#### 场景 C：RAG 知识库检索接口越权
- **特征识别**：`body:"retrieval" || body:"vector_store" || body:"chroma" || body:"pinecone" || body:"weaviate"`
- **风险**：未授权调用 `/query` 或 `/search` 直接检索企业内部文档、代码库、客单数据
- **实战验证**：Quake 批量探测 `/api/v1/query?q=password` 验证敏感信息泄露

## 攻击面管理实战落地

### 持续监测管道设计

```mermaid
graph LR
    A[Quake API 定时拉取] --> B[指纹匹配去重]
    B --> C{新资产?}
    C -- 是 --> D[属性采集增强]
    D --> E[风险评分引擎]
    E --> F[告警分发: 高危即时/中危日报]
    C -- 否 --> G[存量资产心跳检测]
    G --> H[指纹漂移检测]
    H --> I[版本变更/端口新增告警]
    F --> J[工单系统/IM/邮件]
    I --> J
    J --> K[资产台账 CMDB 同步]
    K --> L[红队演练靶场同步]
    L --> M[合规审计报表]
```

**核心组件**：

1. **指纹库版本化管理**：Git 管理 `fingerprints/llm/*.yaml`，CI/CD 自动回归测试
2. **增量发现策略**：Quake `update_time` 字段 + 资产指纹 Hash 对比，仅处理变更
3. **主动验证模块**：对高危资产发起安全的主动探测（`/v1/models`、认证尝试、Prompt Injection 基线测试）
4. **资产画像标签化**：`标签 = {业务线, 环境, 框架, 模型类型, 数据敏感度, 认证状态, 暴露面}`

### 红蓝对抗实战场景复用

| 阶段 | 蓝队防御动作 | 红队利用技术 | 关联知识库页面 |
|------|--------------|--------------|----------------|
| **侦察** | 蜜罐部署伪造 LLM API、指纹混淆 | Quake/FOFA/ZoomEye 批量枚举、`app:"ChatGPT WEB应用"` 指纹碰撞 | 本页面方法论 |
| **初始访问** | WAF 规则拦截 Prompt Injection、API Key 轮换 | 未授权访问、弱口令爆破、API Key 泄露利用 (GitHub/GitLab 搜索) | [[0x6270-security-team-wechat-archive-202203-202304]] 红队实战案例 |
| **权限提升** | 最小权限原则、插件沙箱隔离 | Function Calling 滥用、Plugin 注入、RAG 检索越权 | [[0x4d5a-wechat-archive-202103-202209]] 提示词注入专题 |
| **横向移动** | 网络微隔离、零信任网关 | SSRF 经 LLM 插件跳板、内网端口扫描、凭证窃取 | [[shuiying-domain-enumeration-tool]] 域渗透工具链 |
| **持久化** | 模型版本签名校验、供应链完整性 | 恶意 LoRA/Adapter 注入、模型投毒、供应链劫持 | [[0x6270-security-team-wechat-archive-202203-202304]] 供应链安全 |
| **影响** | 数据防泄漏 (DLP)、输出内容审计 | 敏感数据窃取、模型窃取、服务拒绝 (DoS/资源耗尽) | [[0x4d5a-wechat-archive-202103-202209]] 模型窃取/数据投毒 |

### 合规与治理检查清单

| 检查项 | 自动化验证方法 | 合规基线 |
|--------|----------------|----------|
| **公网暴露面最小化** | Quake 定期全网扫描 + 资产对账 | 仅允许认证网关/零信任入口公网可达 |
| **认证授权完备性** | 主动探测 `/v1/models` 需 401/403 | 所有推理/管理接口强制强认证 |
| **敏感数据隔离** | RAG 知识库标签化 + DLP 规则匹配 | 生产数据/代码/密钥严禁接入公共 LLM |
| **模型供应链完整性** | 模型文件哈希校验、签名验证 | 仅允许签名模型部署、禁止任意 Hugging Face 下载 |
| **审计日志完整性** | 日志采集覆盖率、关键操作留痕 | 推理请求/管理操作/模型变更全审计 |
| **应急响应预案** | 红队演练覆盖 LLM 资产场景 | 含密钥泄露轮换、模型下线、流量切换 SOP |

## 工具链与自动化脚本参考

### Quake API 批量资产拉取 (Python)

```python
import requests
import json
from datetime import datetime, timedelta

QUAKE_API = "https://quake.360.net/api/v3/search/quake_service"
API_KEY = "your_quake_api_key"

HEADERS = {
    "X-QuakeToken": API_KEY,
    "Content-Type": "application/json"
}

LLM_QUERIES = [
    'app:"ChatGPT WEB应用"',
    'app:"OpenAI API"',
    'app:"Hugging Face Inference API"',
    'port:"11434" && body:"Ollama"',
    'port:"7860" && (body:"gradio" || body:"FastChat" || body:"Text-Generation-WebUI")',
    'port:"8080" && body:"LocalAI"',
    'body:"text-generation-inference"',
    'header:"openai-version" && !domain:"openai.com"'
]

def fetch_assets(query, size=100, latest=True):
    """分页拉取资产"""
    data = {
        "query": query,
        "start": 0,
        "size": size,
        "latest": latest,
        "shortcuts": [
            "ip", "port", "host", "domain", "title",
            "components", "location", "ssl", "favicon"
        ]
    }
    all_results = []
    while True:
        resp = requests.post(QUAKE_API, headers=HEADERS, json=data, timeout=30)
        resp.raise_for_status()
        result = resp.json()
        all_results.extend(result.get("data", []))
        if len(result.get("data", [])) < size:
            break
        data["start"] += size
    return all_results

def enrich_llm_asset(asset):
    """LLM 专属属性增强"""
    # TODO: 主动探测 /v1/models、认证状态、模型列表
    pass

if __name__ == "__main__":
    for q in LLM_QUERIES:
        print(f"[+] Query: {q}")
        assets = fetch_assets(q, size=500)
        print(f"    Found: {len(assets)} assets")
        # 入库、去重、风险评分...
```

### Nuclei 模板：LLM 未授权访问批量验证

```yaml
# templates/llm-unauth.yaml
id: llm-unauthorized-access
info:
  name: LLM Service Unauthorized Access Detection
  author: quake-research
  severity: high
  tags: llm, ai, unauthorized, chatgpt, openai, ollama, localai
  description: Detect unauthorized access to LLM APIs and management interfaces
  reference:
    - https://quake.360.net
  metadata:
    max-request: 10

http:
  - raw:
      - |
        GET /v1/models HTTP/1.1
        Host: {{Hostname}}
        User-Agent: Mozilla/5.0 (Quake-LLM-Scanner)
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        part: body
        words:
          - '"object":"list"'
          - '"data"'
      - type: word
        part: header
        words:
          - "application/json"
    extractors:
      - type: json
        part: body
        name: models
        internal: true
        json:
          - ".data[].id"

  - raw:
      - |
        GET /actuator/env HTTP/1.1
        Host: {{Hostname}}
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        part: body
        words:
          - "propertySources"
```

运行命令：
```bash
nuclei -l quake_llm_assets.txt -t templates/llm-unauth.yaml -o llm_unauth_results.json -silent
```

## 交叉引用与延伸阅读

### 核心数据源索引
- [[360quake-space-mapping-wechat-archive-202011-202304]] — 360 Quake 空间测绘微信归档总索引，含深度协议特征技术详解、ETI 威胁情报应用案例、**「用 Quake 找 ChatGPT 公开资源」原文**
- [[0x4d5a-wechat-archive-202103-202209]] — 0x4d5a 团队 AI 安全/大模型安全/提示词注入/模型窃取/数据投毒/红队测试时间线
- [[0x6270-security-team-wechat-archive-202203-202304]] — 0x6270 团队 AI 安全/红队实战/供应链安全/Shiro RCE/内网横向/Log4j2 等实战案例
- [[3072-security-team-wechat-archive-201906-202301]] — 3072 团队 AI 安全/大模型安全/对抗样本/红队测试/CTF 漏洞分析索引

### 攻击技术关联页面
- [[0x4d5a-wechat-archive-202103-202209]] — 提示词注入、模型窃取、数据投毒核心技术
- [[0x6270-security-team-wechat-archive-202203-202304]] — 红队实战链路：初始访问 → 免杀上线 → 凭证导出 → 横向移动 → 威胁溯源
- [[spring-boot-actuator配置不当rce利用]] — Spring Boot Actuator 信息泄露/反序列化 RCE，常见于 LLM 后端服务
- [[spring-boot-devtools-deserialization-rce]] — DevTools 弱默认密钥导致反序列化 RCE
- [[h2-console-jndi注入rce利用]] — H2 Console JNDI 注入 RCE，LLM 后端常用 H2 嵌入式数据库

### 基础设施与工具页面
- [[shuiying-domain-enumeration-tool]] — 域渗透信息收集工具，横向移动阶段复用
- [[kerberos-golden-ticket-attack-mimikatz-implementation]] — 域权限维持技术，内网渗透深化
- [[redis-module-load-rce-exploitation]] — Redis 模块加载 RCE，LLM 缓存/队列组件潜在风险

## 总结与演进建议

| 演进方向 | 当前状态 | 目标状态 | 关键行动 |
|----------|----------|----------|----------|
| **指纹库覆盖** | 核心框架覆盖 | 全量开源/商业 LLM 服务指纹化 | 社区共建指纹仓库、CI 自动回归 |
| **语义理解** | 关键词/正则匹配 | 基于 Embedding 的服务语义聚类 | 引入句向量模型对响应体聚类识别变种 |
| **主动验证** | 被动指纹为主 | 安全的主动交互探测（含 Prompt Injection 基线） | 建立标准化探测插件框架、速率控制 |
| **资产关联** | 单点资产视图 | 供应链/依赖/数据流拓扑图谱 | 关联 SBOM、API 调用链、RAG 知识库血缘 |
| **风险量化** | 定性分级 | 结合业务资产价值的定量风险评分 | 引入 FAIR 模型、模型调用成本建模 |
| **自动化响应** | 人工工单流转 | 纳入 SOAR 剧本：自动下线/隔离/密钥轮换 | 编排引擎对接防火墙/网关/密钥管理系统 |

> **结语**：LLM 资产发现不是一次性扫描动作，而是 **持续暴露面管理** 的基石。将网络空间测绘能力内化为安全运营的「雷达」，结合 AI 原生威胁建模（Prompt Injection、模型窃取、数据投毒、供应链投毒），才能在大模型落地浪潮中构建可度量、可收敛的安全防线。

---

**页面维护提示**：
- 指纹库、Nuclei 模板、Quake 查询语法需随 LLM 生态演进季度更新
- 高危资产案例脱敏后可沉淀至 `` 知识库
- 红蓝对抗复盘建议关联 `` 专题页面

## 来源

- [360Quake空间测绘-202011-202304_06](../sources/360Quake空间测绘-202011-202304_06.md)
