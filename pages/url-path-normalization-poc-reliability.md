---
title: URL 路径规范化导致 PoC 误报与绕过实战
description: 深度解析 RFC 3986 路径规范化在 urllib3/requests 及 Nginx 反代中的行为差异，导致漏洞扫描/PoC 误报的原理，并提供
  Python 脚本绕过、Nginx 交互差异利用及 Grafana CVE-2021-43798 实战案例。
category: program-analysis
tags:
- RFC 3986
- URL Normalization
- Path Traversal
- urllib3
- requests
- Nginx
- PoC Reliability
- CVE-2021-43798
- Grafana
- Vulnerability Scanning
date: 2024-06-01
updated: '2026-11-19'
---

## 概述

在漏洞验证与 PoC 编写过程中，常遇到这样一种现象：使用 Burp Suite 重放数据包可成功复现任意文件读取或目录遍历漏洞，但迁移至 Python `requests` 库编写的自动化脚本却持续返回失败。本文系统剖析该现象的根因——**URL 路径规范化**，涵盖 RFC 3986 标准定义、Python `urllib3`/`requests` 库的版本行为变更、Nginx 反向代理的路径处理差异，并结合 Grafana CVE-2021-43798 实战案例，给出完整的绕过方案与 PoC 开发最佳实践。

## 核心原理：RFC 3986 与 "Remove Dot Segments"

RFC 3986 第 5.2.4 节定义了 **Remove Dot Segments** 算法，规定 URI 路径中的 `.`（当前目录）和 `..`（父目录）为 **点段**，解析器应在解析阶段将其移除并规范化路径。

**算法逻辑简述**：
1.  输入缓冲区为原始路径，输出缓冲区为空。
2.  循环读取输入段：
    - 若为 `..` 或 `.`，跳过；若为 `..` 且输出缓冲区非空，弹出最后一段。
    - 否则将段追加至输出缓冲区。
3.  重组为规范化路径。

**标准合规性要求**：HTTP 客户端、服务端、代理在转发或处理 URI 时，**应**执行此规范化。这导致 `../../etc/passwd` 在发送前被客户端规范化为 `/etc/passwd`，或被服务端/代理规范化，从而偏离攻击者预期的原始路径语义。

## Python 生态影响：urllib3/requests 行为变更

### 版本变更节点

`requests` 底层依赖 `urllib3` 处理 HTTP 协议。在 `urllib3` **PR #1487** (合并于 1.25.x 版本) 中，引入了严格遵循 RFC 3986 的 `remove_dot_segments` 实现，并默认开启。

- **受影响版本**：`urllib3 >= 1.25` (对应 `requests >= 2.22` 约略)。
- **未受影响版本**：`urllib3 == 1.24.3` 及更早。

### 代码层面溯源

核心逻辑位于 `urllib3/util/url.py` 的 `normalize_path` 函数中，其内部调用 `_remove_dot_segments` (即 RFC 3986 5.2.4 算法实现)。

```python
# urllib3/util/url.py 片段
def normalize_path(path):
    # ...
    return _remove_dot_segments(path)

def _remove_dot_segments(path):
    # RFC 3986 5.2.4 标准实现
    # ...
```

当构造 `requests.get("http://target/123/../../etc/passwd")` 时，`requests` 会调用 `urllib3.util.parse_url` -> `normalize_path`，最终发送的 HTTP 请求行变为 `GET /etc/passwd HTTP/1.1`，导致原本依赖多级目录穿越上下文的漏洞触发失败。

## Python PoC 绕过方案

针对上述客户端规范化行为，提供三种兼容性方案：

### 方案一：降级 urllib3（不推荐用于生产环境）
```bash
pip install urllib3==1.24.3
```
**缺点**：引入已知安全风险（如 CVE-2021-33503），破坏依赖一致性。

### 方案二：使用 curl --path-as-is（推荐用于单次验证）
`curl` 7.42.0+ 引入 `--path-as-is` 选项，禁止客户端规范化路径。
```bash
curl -v --path-as-is "http://target/123/../../etc/passwd"
```
**优点**：零依赖修改，行为与浏览器/原始 TCP 一致。

### 方案三：PreparedRequest 手工构造（推荐用于 PoC 框架集成）
利用 `requests.models.PreparedRequest` 绕过 `Session` 的自动 URL 规范化流程，直接控制 `path_url`。

```python
import requests
from requests.models import PreparedRequest

url = "http://target/123/../../etc/passwd"
# 关键：手动准备请求，禁用自动规范化
req = PreparedRequest()
req.prepare_url(url, None)  # 此时 req.path_url 仍保留原始路径
# 修正：prepare_url 內部仍會調用 normalize_path
# 真正繞過需直接設置 path_url 或使用 urllib3 底層
# 更穩健的做法：使用 urllib3 直接發送，設置 url_encode=False (舊版) 或操作 Request 對象

# 實戰中常用技巧：雙重編碼關鍵字符 或 利用片段標識符 #
# 见下文 Nginx 交互章节
```

> **工程化建议**：在 PoC 框架（如 [[pocsuite3-vulnerability-testing-framework]]）中，封装 `send_raw_request` 方法，内部使用 `http.client` 或 `urllib3.PoolManager` 并禁用路径规范化（`urllib3.util.url.parse_url` 后手动拼接 `request_uri`），保证原始语义传递。

## 中间件交互差异：Nginx 反代路径处理机制

实际生产环境中，目标应用常部署在 Nginx 反向代理后。Nginx `proxy_pass` 指令的 URI 处理逻辑与客户端规范化叠加，形成复杂的交互矩阵。

### Nginx `proxy_pass` 两种模式

| 模式 | 配置示例 | 行为 |
| :--- | :--- | :--- |
| **带 URI** | `proxy_pass http://backend/;` | **规范化**：Nginx 解析 `location` 匹配后的 URI，执行 `merge_slashes`、`resolve_dot_segments`，再拼接至上游地址。 |
| **不带 URI** | `proxy_pass http://backend;` | **透传**：将客户端原始请求 URI (未解码、未规范化) 直接透传给上游。 |

### 片段标识符 `#` 的特殊交互

实验环境：Nginx 监听 80，配置两个 location `/123/` `/456/` 分别反代不同后端。

| 请求路径 | Nginx 访问日志 | 命中 Location | 原因分析 |
| :--- | :--- | :--- | :--- |
| `/123/../456/` | `/456/` | `/456/` | Nginx 规范化 `..`，路径变为 `/456/`，匹配 `/456/` location。 |
| `/123/#/../../456/` | `/123/#/../../456/` | `/123/` | **关键发现**：Nginx 将 `#` 视为片段起始，**停止路径规范化**，原样保留 `#` 及其后内容。路径匹配停留在 `/123/`。 |
| `/123/%23/../../456/` | `/456/` | `/456/` | `#` 被 URL 编码为 `%23`，Nginx 不识别为片段，继续执行规范化，`..` 生效，路径变为 `/456/`。 |

**核心结论**：
- **原始 `#`**：阻断 Nginx 路径规范化，锁定在 `#` 前的 location 上下文。
- **编码 `%23`**：绕过 Nginx 片段识别，允许 `..` 规范化生效，穿越至目标 location。

### 后端接收视角 (`$request_uri`)

修改配置 `proxy_pass http://127.0.0.1:123/$request_uri;` 观察后端接收：
- `/123/#/../../456/` -> 后端收到 `/123/#/../../456/` (含 `#`)。
- `/123/%23/../../456/` -> 后端收到 `/123/%23/../../456/` (含 `%23`)。

**实战启示**：若后端应用（如 Grafana）自身解析路径时会解码 `%23` 并处理 `..`，则需发送 `%23`；若后端直接使用原始 `$request_uri` 且不解码，则需根据具体框架路由逻辑调整。

## 实战案例：Grafana CVE-2021-43798 扫描误报分析

### 漏洞背景
[[cve-2021-43798-grafana-path-traversal]] 为 Grafana 8.x 任意文件读取漏洞，利用路径 `/public/plugins/{plugin}/../../../../etc/passwd`。

### 两类 PoC 对比

| PoC 类型 | Payload 示例 | 适用场景 | 扫描结果 |
| :--- | :--- | :--- | :--- |
| **类型 A** | `/public/plugins/alertlist/../../../../etc/passwd` | 直连 Grafana、Nginx `proxy_pass` 不带 URI、或 Nginx 版本不规范化 | 直连成功，反代失败 |
| **类型 B** | `/public/plugins/alertlist/%23/../../../../etc/passwd` | **Nginx 反代带 URI 且规范化路径** | **反代成功率显著更高** |

### 资产测绘数据佐证 ([[360-quake-attacker-oriented-features]])

使用 [[360-quake-attacker-oriented-features]] 搜索 `app:"Grafana监控系统"`：
- 结果显示 **Nginx 为首位服务器中间件**（占比超 60%）。
- 大部分配置采用 `location / { proxy_pass http://grafana:3000/; }` (**带 URI 模式**)。

### 误报根因链
1.  扫描器发送类型 A Payload (`..`)。
2.  Python `requests` (urllib3>=1.25) 客户端规范化 -> 发送 `/etc/passwd`。
3.  Nginx 接收 `/etc/passwd`，匹配 `location /`，规范化后转发 `/etc/passwd` 给 Grafana。
4.  Grafana 路由无 `/etc/passwd`，返回 404。**漏报**。
5.  扫描器发送类型 B Payload (`%23/..`)。
6.  Python `requests` 保留 `%23` (非点段)，发送原始路径。
7.  Nginx 识别 `%23` 为普通字符，执行规范化 `..` -> 路径变为 `/public/plugins/alertlist/../../../../etc/passwd` -> 穿越至 `/etc/passwd`。
8.  Grafana 接收穿越后路径，触发漏洞。**命中**。

## 总结与 PoC 开发最佳实践

### 根因链条
`RFC 3986 标准` -> `urllib3 严格合规 (>=1.25)` -> `客户端规范化 ..` -> `Nginx 反代再次规范化` -> `语义偏离` -> `漏报`。

### 开发检查清单

1.  **原始语义保持**：
    - PoC 框架层封装 `RawHTTPRequest`，禁用所有库级规范化。
    - 推荐使用 `http.client` 或 `urllib3` 底层 `request_encode_url` / `urlopen` 配合手工 `request_uri` 构造。
2.  **中间件感知测试**：
    - 针对疑似反代目标，准备 **双 Payload 套件**：
        - `Payload_Normal`: 标准 `..` 路径 (适配直连/透传模式)。
        - `Payload_Nginx_Bypass`: `%23/..` 或 `#/..` (适配 Nginx 带 URI 规范化模式)。
    - 并发发送，以任一成功为准。
3.  **编码策略标准化**：
    - 路径遍历载荷中，关键分隔符 `/`、**点段 `..`** 保持原样。
    - **片段标识符 `#` 必须 URL 编码为 `%23`** 以穿透 Nginx 规范化层。
    - 避免对整个 URL 进行 `quote`，破坏路径结构。
4.  **自动化验证环境**：
    - 在 [[pocsuite3-vulnerability-testing-framework]] 等框架集成 `NginxMatrix` 测试用例，覆盖直连、透传、带 URI 规范化三种拓扑。

## 交叉引用与延伸阅读

- **漏洞实例**：[[cve-2021-43798-grafana-path-traversal]]
- **中间件加固**：[[nginx-security-hardening-guide]] (涉及 `merge_slashes off`、禁止危险 location 正则)
- **Python 防御视角**：[[python-ssrf-prevention-requests-hooks]] (Hook 机制拦截规范化)
- **通用绕过技术**：[[ssrf-bypass-techniques]] (协议、编码、解析差异)
- **资产测绘实战**：[[360-quake-attacker-oriented-features]]、[[vulnerability-mining-recon-aiqicha-fofa]]
- **PoC 框架工程化**：[[pocsuite3-vulnerability-testing-framework]]

## 参考资料

1.  RFC 3986 - Uniform Resource Identifier (URI): Generic Syntax, Section 5.2.4: <https://datatracker.ietf.org/doc/html/rfc3986#section-5.2.4>
2.  urllib3 PR #1487 - Follow RFC 3986 for path normalization: <https://github.com/urllib3/urllib3/pull/1487>
3.  curl --path-as-is documentation: <https://curl.se/docs/manpage.html#--path-as-is>
4.  Nginx Module ngx_http_proxy_module - proxy_pass: <http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass>
5.  Grafana CVE-2021-43798 官方通告: <https://grafana.com/blog/2021/12/07/cve-2021-43798-grafana-8.x-path-traversal-vulnerability/>

## 来源

- [360Quake空间测绘-202011-202304_49](../sources/360Quake空间测绘-202011-202304_49.md)
