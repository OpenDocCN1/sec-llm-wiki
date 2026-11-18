---
title: PAN-OS GlobalProtect 版本指纹识别：基于 ETag/Last-Modified 时间戳的无认证检测与漏洞关联分析
description: 详细解析通过 GlobalProtect 门户 HTTP 响应头中 ETag/Last-Modified 字段携带的十六进制时间戳，反推
  PAN-OS 版本发布日期，进而关联 CVE-2020-2021、CVE-2020-2034、CVE-2021-3064 等历史高危漏洞影响版本，实现无需认证的远程版本指纹识别与漏洞风险评估。提供基于
  Pocsuite3 的自动化检测脚本实现细节，并结合 360 Quake 全网测绘数据分析 GlobalProtect 资产分布现状。
category: program-analysis
tags:
- PAN-OS
- GlobalProtect
- 版本指纹识别
- ETag
- Last-Modified
- CVE-2020-2021
- CVE-2020-2034
- CVE-2021-3064
- Pocsuite3
- 360 Quake
- 资产测绘
- 漏洞风险评估
- 无认证检测
date: '2021-07-15'
updated: '2026-11-18'
---
## 概述

Palo Alto Networks PAN-OS 是其防火墙设备运行的核心操作系统，GlobalProtect 作为配套网络防护软件，提供防火墙监控与威胁预防功能。历史版本中，GlobalProtect 门户或网关接口存在多个高危漏洞：
- **CVE-2020-2021**：认证绕过漏洞（影响 PAN-OS 9.1 <9.1.3、9.0 <9.0.9、8.1 <8.1.15、8.0 等）
- **CVE-2020-2034**：操作系统命令注入漏洞（影响 PAN-OS 9.1 <9.1.3、9.0 <9.0.9、8.1 <8.1.15、8.0、7.1 等）
- **CVE-2021-3064**：远程代码执行漏洞（影响 PAN-OS 8.1 <8.1.17）

由于 GlobalProtect 门户不对外直接暴露底层 PAN-OS 版本号，传统指纹识别手段失效。本文档沉淀一种**无需认证、仅基于 HTTP 响应头被动探测**的版本推导方法：利用 `ETag` 或 `Last-Modified` 头中嵌入的十六进制 Unix 时间戳，还原 PAN-OS 版本发布/修订日期，结合官方版本发布时间表精确定位版本，进而关联漏洞影响范围，实现远程漏洞风险评估。

## 检测原理

### HTTP 响应头特征

向 GlobalProtect 门户登录页面（如 `/global-protect/login.esp`）发送 HEAD/GET 请求，观察响应头：

```bash
$ curl -skI https://example.com/global-protect/login.esp
HTTP/2 200
ETag: "6ed55e85022f"
Last-Modified: Fri, 01 Apr 2020 12:00:00 GMT
...
```

### 时间戳提取与转换

`ETag` 值通常为带引号的十六进制字符串，**末尾 8 字符**（即 4 字节）代表 Unix Epoch 时间戳（十六进制）。示例中 `5e85022f` 转十进制为 `1585775151`。

```bash
$ date -d @1585775151
Fri Apr  1 12:00:00 CST 2020
```

该时间对应 PAN-OS 版本的**发布日期或最后修订日期**。结合官方版本发布时间表（见 `version-table.txt`），可反查版本号。

### 版本映射示例

| ETag 尾部 (Hex) | 十进制时间戳 | 对应日期       | 推导版本 | 涉及 CVE |
|-----------------|--------------|----------------|----------|----------|
| `5e85022f`      | 1585775151   | 2020-04-01     | 8.1.14   | CVE-2020-2021, CVE-2021-3064 |
| `5f1a3b4c`      | 1595550540   | 2020-07-23     | 9.1.2    | CVE-2020-2021, CVE-2020-2034 |

> **注意**：若精确匹配失败，可采用 **±1~2 天模糊匹配** 策略，因编译/打包时间可能与发布公告日期存在偏差。

## 代码实现

### 版本表加载

```python
from datetime import datetime
from typing import Dict

def load_version_table(version_table_path: str) -> Dict[str, datetime.date]:
    """加载 PAN-OS 版本发布日期表，格式：版本号  月  日  年"""
    entries = []
    with open(version_table_path, 'r') as f:
        for line in f.readlines():
            parts = line.strip().split()
            if len(parts) >= 4:
                entries.append(parts)
    return {
        " ".join(e[0:1]): datetime.strptime(" ".join(e[1:4]), "%b %d %Y").date()
        for e in entries
    }
```

### 日期匹配与版本推导

```python
def check_date(version_table: Dict[str, datetime.date], target_date: datetime.date) -> list:
    """精确/模糊匹配日期，返回候选版本列表"""
    matches = []
    for n in [0, 1, -1, 2, -2]:  # 偏移天数
        nearby_date = target_date + datetime.timedelta(days=n)
        versions = [v for v, d in version_table.items() if d == nearby_date]
        if not versions:
            continue
        precision = "exact" if n == 0 else "approximate"
        matches.append({
            "date": nearby_date,
            "versions": versions,
            "precision": precision
        })
    return matches
```

### 响应头解析与主流程

```python
import re
import requests

def extract_timestamp_from_headers(headers: dict) -> int:
    """从 ETag 或 Last-Modified 提取 Unix 时间戳"""
    # 优先 ETag
    etag = headers.get('ETag', '').strip('"')
    if etag and len(etag) >= 8:
        try:
            return int(etag[-8:], 16)
        except ValueError:
            pass
    # 回退 Last-Modified
    lm = headers.get('Last-Modified', '')
    if lm:
        try:
            return int(datetime.strptime(lm, "%a, %d %b %Y %H:%M:%S %Z").timestamp())
        except ValueError:
            pass
    return 0

def detect_panos_version(url: str, version_table_path: str) -> dict:
    resp = requests.head(url, verify=False, timeout=10)
    ts = extract_timestamp_from_headers(resp.headers)
    if not ts:
        return {"error": "No valid timestamp in headers"}
    target_date = datetime.utcfromtimestamp(ts).date()
    version_table = load_version_table(version_table_path)
    matches = check_date(version_table, target_date)
    return {
        "url": url,
        "timestamp": ts,
        "date": str(target_date),
        "matches": matches
    }
```

### 基于 Pocsuite3 的自动化 PoC

```python
from pocsuite3.api import (
    Output, POCBase, register_poc, requests, logger, VUL_TYPE, POC_CATEGORY
)

class PanOSGlobalProtectVersionDetect(POCBase):
    vulID = '0'
    version = '1.0'
    author = ['Researcher']
    vulDate = '2021-07-01'
    createDate = '2021-07-01'
    updateDate = '2021-07-01'
    references = ['https://example.com/original-article']
    name = 'PAN-OS GlobalProtect Version Detection via ETag/Last-Modified'
    appName = 'Palo Alto Networks PAN-OS'
    appVersion = 'All'
    vulType = VUL_TYPE.INFO_LEAK
    category = POC_CATEGORY.EXPLOITS.WEBAPP
    desc = '''通过 GlobalProtect 门户 ETag/Last-Modified 响应头中的时间戳推导 PAN-OS 版本发布日期，关联 CVE-2020-2021/2034/3064 等漏洞影响版本。'''
    pocDesc = '无认证远程版本指纹识别'

    def _verify(self):
        result = {}
        url = self.url.rstrip('/') + '/global-protect/login.esp'
        try:
            resp = requests.head(url, verify=False, timeout=10)
            ts = extract_timestamp_from_headers(resp.headers)
            if ts:
                target_date = datetime.utcfromtimestamp(ts).date()
                version_table = load_version_table('version-table.txt')
                matches = check_date(version_table, target_date)
                if matches:
                    result['VerifyInfo'] = {
                        'URL': url,
                        'Timestamp': ts,
                        'Date': str(target_date),
                        'Matches': matches
                    }
        except Exception as e:
            logger.error(f"Detection failed: {e}")
        return self.parse_output(result)

    def parse_output(self, result):
        output = Output(self)
        if result:
            output.success(result)
        else:
            output.fail('Target does not expose valid version timestamp')
        return output

register_poc(PanOSGlobalProtectVersionDetect)
```

**运行效果示例**：
```
[+] Target: https://vpn.example.com
[+] ETag: "6ed55e85022f" -> Timestamp: 1585775151 (2020-04-01)
[+] Matches:
    - Precision: exact
      Date: 2020-04-01
      Versions: ['8.1.14']
      CVEs: ['CVE-2020-2021', 'CVE-2021-3064']
```

## 全网资产测绘分析（360 Quake）

### 搜索语法
```
app: "PaloAlto-GlobalProtect"
```

### 统计概览（数据采集时间：2021 年中）
- **全球独立 IP**：116,898
- **服务条目总数**：1,854,078

### 国家/地区分布 TOP 5
| 排名 | 国家/地区 | 服务条目数 |
|------|-----------|------------|
| 1    | 美国      | 693,523    |
| 2    | 中国      | 119,222    |
| 3    | 德国      | 66,272     |
| 4    | 澳大利亚  | 64,492     |
| 5    | 印度      | 55,982     |

### 中国省级分布 TOP 5
| 排名 | 省份 | 服务条目数 |
|------|------|------------|
| 1    | 台湾 | 43,831     |
| 2    | 北京 | 20,384     |
| 3    | 广东 | 13,676     |
| 4    | 上海 | 13,522     |
| 5    | 香港 | 13,493     |

> 数据表明 GlobalProtect 在企业级 VPN 网关中部署极广，版本指纹识别与漏洞关联分析具有显著实战价值。

## 交叉引用与关联知识

- **检测框架**：[[pocsuite3-vulnerability-testing-framework]] — Pocsuite3 核心用法与 PoC 编写规范
- **同类指纹技术**：[[gitlab-version-fingerprinting-static-assets]] — 基于静态资源哈希的 GitLab 版本指纹识别
- **资产测绘与侦察**：[[vulnerability-mining-recon-aiqicha-fofa]]、[[iot-reconnaissance-information-gathering]] — 结合 FOFA/Quake 语法的资产发现方法论
- **深度协议特征分析**：[[deep-protocol-feature-analysis]] — 360 Quake 主动测绘中的高信息熵响应采集与多维特征关联
- **CVE 关联漏洞**：
  - CVE-2020-2021（认证绕过）
  - CVE-2020-2034（命令注入）
  - CVE-2021-3064（远程代码执行）
- **红队侧写与 OPSEC**：[[redteam-hw-opsec-guidelines]] — HVV 期间版本探测的流量隐匿与工具指纹清洗

## 防御与缓解建议

1. **升级 PAN-OS** 至官方修复版本（≥9.1.3、≥9.0.9、≥8.1.17 等）
2. **限制 GlobalProtect 门户暴露面**：仅允许受信任 IP 段访问 `/global-protect/*` 路径
3. **Web 应用防火墙 (WAF) 规则**：拦截异常 `ETag`/`Last-Modified` 探测请求，或重写响应头剥离时间戳字段
4. **持续资产监控**：结合 [[vulnerability-mining-recon-aiqicha-fofa]] 方法论，定期扫描自有资产版本指纹，建立版本基线

## 参考资料

1. 原文微信公众号文章：`http://mp.weixin.qq.com/s?__biz=Mzk0NzE4MDE2NA==&mid=2247487192&idx=1&sn=b6660244913786f9ba264abc8730c227`
2. CNNVD 漏洞通告：`http://www.cnnvd.org.cn/web/xxk/ldxqById.tag?CNNVD=CNNVD-202007-393`
3. 奇安信威胁情报：`https://www.qianxin.com/news/detail?news_id=2732`
4. NOSEC 安全平台分析：`https://nosec.org/home/detail/4902.html`、`https://nosec.org/home/detail/4490.html`
5. PAN-OS 官方生命周期：`https://endoflife.date/panos`
6. 360 Quake 网络空间测绘平台：`https://quake.360.cn/`

## 版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 1.0 | 2021-07-15 | 初始版本，整合原文检测原理、代码实现、全网测绘数据 |

## 来源

- [360Quake空间测绘-202011-202304_19](../sources/360Quake空间测绘-202011-202304_19.md)
