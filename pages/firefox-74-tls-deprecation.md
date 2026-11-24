---
title: Firefox 74 强制弃用 TLS 1.0/1.1 协议：技术细节与安全影响
description: 深度解析 Firefox 74 版本强制禁用 TLS 1.0 和 TLS 1.1 协议的技术背景、实现机制、兼容性影响及安全加固意义，梳理
  TLS 协议演进时间线与行业弃用时间表。
category: program-analysis
tags:
- Firefox
- TLS
- SSL/TLS弃用
- 浏览器安全
- 加密协议
- Mozilla
- 网络安全标准
- 协议降级攻击
date: 2020-03-10
updated: '2026-11-24'
---

## 概述

2020 年 3 月，Mozilla 发布 Firefox 74 稳定版，成为**首个默认强制阻止 TLS 1.0 和 TLS 1.1 连接的主流浏览器版本**。此举标志着 Web 安全基础设施完成关键里程碑：淘汰两个已服役 20 年以上、存在已知密码学弱点的传输层安全协议版本。本页面系统梳理该变更的技术细节、兼容性影响、行业协同时间线及运维应对指南。

## 背景与动因

### TLS 协议演进时间线

| 协议版本 | 发布年份 | RFC 编号 | 核心改进 | 弃用状态 |
|----------|----------|----------|----------|----------|
| SSL 3.0 | 1996 | RFC 6101 | 对称加密 + MAC，已知 POODLE 等漏洞 | 2015 年全面禁用 |
| **TLS 1.0** | **1999** | **RFC 2246** | **修复 SSL 3.0 缺陷，引入 HMAC、更强密钥派生** | **2020 Q1 主流浏览器禁用** |
| **TLS 1.1** | **2006** | **RFC 4346** | **防御 CBC 字节翻转攻击，显式 IV** | **2020 Q1 主流浏览器禁用** |
| TLS 1.2 | 2008 | RFC 5246 | AEAD 模式、SHA-256、更灵活的密码套件协商 | **当前主流标准** |
| TLS 1.3 | 2018 | RFC 8446 | 0-RTT、强制前向保密、精简握手、移除弱算法 | **推荐部署目标** |

### 已知安全缺陷

- **BEAST (CVE-2011-3389)**：利用 TLS 1.0 CBC 模式 IV 可预测性实施明文恢复攻击  
- **Lucky Thirteen (CVE-2013-0169)**：针对 CBC 模式 MAC-then-Encrypt 的时序侧信道攻击，影响 TLS 1.0/1.1  
- **POODLE 变种**：虽然原版针对 SSL 3.0，但实现缺陷可能波及 TLS 1.0 回退场景  
- **密码套件老化**：强制支持 3DES、RC4、SHA-1 等已被弃用的原语，扩大攻击面  

### 行业协同弃用时间表

```mermaid
timeline
    title 主流浏览器/平台 TLS 1.0/1.1 弃用里程碑
    2018-10 : Apple/Safari 宣布 2020 年 3 月停止支持
    2018-10 : Microsoft/Edge/IE 宣布 2020 年上半年停止支持
    2018-10 : Google/Chrome 宣布 2020 年初停止支持
    2018-10 : Mozilla/Firefox 宣布 2020 年 3 月停止支持
    2020-01 : Chrome 79/80 启用警告 UI
    2020-02 : Edge 84 启用警告 UI
    2020-03 : **Firefox 74 强制阻止 (本页面核心事件)**
    2020-03 : Chrome 81/Edge 84/Safari 13.1 同步强制阻止
    2020-09 : TLS 1.0/1.1 从主流 CDN/云厂商边缘节点移除
```

## Firefox 74 实现细节

### 行为变更

| 场景 | Firefox ≤ 73 | Firefox 74+ |
|------|--------------|-------------|
| 服务端仅支持 TLS 1.0/1.1 | 正常建立连接，地址栏显示「不安全」图标 | **连接中止，显示 `SEC_ERROR_UNSUPPORTED_VERSION` 错误页** |
| 服务端支持 TLS 1.2+ | 正常协商最高版本 | 行为一致，优先协商 TLS 1.3 |
| 用户手动覆盖 | `about:config` 修改 `security.tls.version.min` | **不再提供覆盖开关**，`security.tls.version.min` 最低仅可设为 3 (TLS 1.2) |

### 错误页面与诊断信息

用户访问仅支持旧版协议的站点时将看到：

```
安全连接失败

发生错误时连接到 example.com:443。

无法接收数据，因为对方不支持当前安全协议版本。
错误代码：SSL_ERROR_UNSUPPORTED_VERSION
```

开发者工具「网络」面板中对应请求会标记为「阻止：TLS 版本过低」，`Security` 面板显示「Connection obsolete: TLS 1.0/1.1 disabled by policy」。

### 企业策略与例外机制

为满足企业内网遗留系统过渡期需求，Firefox 74 引入 **Enterprise Policies** 支持：

```json
// policies.json 示例：为特定域名临时启用 TLS 1.0/1.1 (不推荐长期使用)
{
  "policies": {
    "OverrideSecurityTLSVersion": {
      "legacy.example.com": "tls1.1"
    }
  }
}
```

- 仅对通过策略管理的浏览器生效  
- 策略键 `OverrideSecurityTLSVersion` 允许值：`tls1`、`tls1.1`、`tls1.2`、`tls1.3`  
- Mozilla 明确声明：**不提供用户界面手动降级入口**，且该策略将在未来版本移除  

## 兼容性影响评估

### 受影响资产画像

| 资产类型 | 典型场景 | 风险等级 | 修复优先级 |
|----------|----------|----------|------------|
| 老旧 Web 应用 (Java 6/7, .NET Framework ≤ 4.5) | 内部 ERP、OA、VPN 门户 | **Critical** | P0 |
| 嵌入式设备管理界面 (IPMI, 交换机, 打印机) | 固件未更新、厂商停止维护 | **High** | P1 |
| 遗留 API 端点 (支付网关回调、合作伙伴对接) | 对方尚未升级 TLS 栈 | **High** | P1 |
| 旧版负载均衡/SSL 卸载设备 | F5 BIG-IP < 12.1、Citrix NetScaler < 11.1 | **Medium** | P2 |
| 客户端库/SDK (Python < 2.7.9, OpenSSL < 1.0.1) | 爬虫、监控探针、CI/CD Agent | **Medium** | P2 |

### 快速排查清单

```bash
# 1. 测试目标站点支持的协议版本
nmap --script ssl-enum-ciphers -p 443 example.com

# 2. 验证 TLS 1.2/1.3 握手成功
openssl s_client -connect example.com:443 -tls1_2  # 应显示 CONNECTED
openssl s_client -connect example.com:443 -tls1_3  # OpenSSL 1.1.1+

# 3. 检查证书链与密码套件
sslyze --regular example.com:443

# 4. 批量扫描内网资产 (结合 360 Quake / ZoomEye 语法)
# 360 Quake: port:443 && protocol:tls && tls.version:"1.0" || tls.version:"1.1"
```

## 运维应对指南

### 服务端升级路径

| 组件 | 最低支持 TLS 1.2 版本 | 升级建议 |
|------|----------------------|----------|
| **Nginx** | ≥ 1.3.13 (OpenSSL 1.0.1+) | 升级至 1.18+ / 1.20+，配置 `ssl_protocols TLSv1.2 TLSv1.3;` |
| **Apache httpd** | ≥ 2.4.36 (mod_ssl + OpenSSL 1.0.1+) | 升级至 2.4.46+，配置 `SSLProtocol -all +TLSv1.2 +TLSv1.3` |
| **IIS (Windows Server)** | 2012 R2 + KB3140245 / 2016+ | 启用 `TLS 1.2`、`TLS 1.3` 注册表项，禁用 1.0/1.1 |
| **Tomcat** | ≥ 8.5.32 / 9.0.1 (JSSE) | 升级至 8.5.57+ / 9.0.37+，配置 `sslEnabledProtocols="TLSv1.2,TLSv1.3"` |
| **Node.js** | ≥ 8.13.0 / 10.16.0 | 升级至 14 LTS / 16 LTS / 18 LTS，默认已启用 TLS 1.2+ |
| **Go** | ≥ 1.12 (标准库 crypto/tls) | 升级至 1.18+，`Config.MinVersion = tls.VersionTLS12` |
| **Java** | ≥ 8u161 / 11.0.1 (JSSE) | 升级至 8u292+ / 11.0.11+ / 17 LTS，移除 `jdk.tls.disabledAlgorithms` 中 TLSv1/TLSv1.1 |

### 密码套件现代化配置示例 (Mozilla SSL Configuration Generator 推荐)

```nginx
# Nginx 现代兼容配置 (兼容 TLS 1.2+ 客户端)
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
ssl_prefer_server_ciphers off;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off;
# OCSP Stapling
ssl_stapling on;
ssl_stapling_verify on;
resolver 1.1.1.1 8.8.8.8 valid=300s;
resolver_timeout 5s;
```

### 兼容性测试矩阵

| 客户端 | TLS 1.2 | TLS 1.3 | 备注 |
|--------|---------|---------|------|
| Firefox 74+ | ✅ | ✅ | 默认启用 |
| Chrome 81+ | ✅ | ✅ | 默认启用 |
| Safari 13.1+ | ✅ | ✅ | macOS 10.15.4+/iOS 13.4+ |
| Edge 84+ | ✅ | ✅ | Chromium 内核 |
| IE 11 (Win7/10) | ⚠️ 需注册表启用 | ❌ | 建议弃用 |
| Java 8u161+ | ✅ | ❌ (需 11+) | `-Djdk.tls.client.protocols=TLSv1.2` |
| Python 2.7.9+ / 3.4+ | ✅ | ✅ (3.7+ 原生) | `ssl.PROTOCOL_TLS_CLIENT` |
| OpenSSL 1.0.1+ | ✅ | ❌ (需 1.1.1+) | `TLS_client_method()` |
| Android 5.0+ (API 21) | ✅ | ✅ (10+ 原生) | `SSLCertificateSocketFactory` |
| iOS 9+ / macOS 10.11+ | ✅ | ✅ (12.2+/10.14.4+) | `NSURLSession` 默认 |

## 安全影响分析

### 攻击面收缩量化

- **协议降级攻击 (Downgrade/Version Rollback)**：客户端不再发送 `ClientHello.version = 0x0301/0x0302`，中间人无法强制协商弱版本  
- **弱密码套件移除**：3DES-CBC、RC4、AES-CBC-SHA1 等随 TLS 1.0/1.1 一并从协商集合剔除  
- **前向保密强制化**：TLS 1.3 强制使用 (EC)DHE 密钥交换，历史流量即使私钥泄露也无法解密  
- **握手延迟降低**：TLS 1.3 1-RTT / 0-RTT 模式显著提升首包延迟，间接减少超时重传攻击窗口  

### 剩余风险与监测建议

| 风险点 | 说明 | 缓解措施 |
|--------|------|----------|
| **企业策略滥用** | 管理员长期为遗留系统开启 `OverrideSecurityTLSVersion` | 审计策略分发日志，设置过期自动回收机制 |
| **中间设备拦截** | 部分防火墙/代理仍终结 TLS 1.0/1.1 后回源 | 全链路 TLS 1.2+，部署 mTLS 或证书透明度监控 |
| **IoT/OT 设备孤岛** | 无法升级固件的工控网关、医疗设备 | 网络隔离、跳板机代理、协议转换网关 (TLS 1.2→1.0) |
| **证书链兼容性** | 老旧根证书不被现代信任存储识别 | 更换符合 CA/B Forum 基线要求的 CA，启用 CT 日志监控 |

## 行业生态协同进展

### 云厂商与 CDN 边缘节点清理时间线

| 厂商 | TLS 1.0/1.1 边缘节点下线时间 | 备注 |
|------|------------------------------|------|
| Cloudflare | 2020-03-04 | 同步 Firefox 74 发布周 |
| AWS CloudFront | 2020-06-30 | 提供 `SecurityPolicy` TLSv1.2_2019 等托管策略 |
| Azure Front Door / CDN | 2020-07-15 | 同步 Azure 全平台弃用计划 |
| Google Cloud CDN | 2020-08-01 | 配合 Chrome 84 强制执行 |
| 阿里云 CDN / DDoS 高防 | 2020-09-30 | 控制台提供「最低 TLS 版本」下拉选择 |
| 腾讯云 CDN / EdgeOne | 2020-10-31 | 支持自定义 TLS 版本策略 |

### 合规标准引用更新

| 标准/法规 | 条款 | 要求 | 生效/审计时间 |
|-----------|------|------|---------------|
| **PCI DSS v3.2.1** | 4.1 | 禁止使用 SSL/早期 TLS 作为安全控制 | 2018-06-30 强制 |
| **NIST SP 800-52 Rev. 2** | 3.3 | 政府系统必须禁用 TLS 1.0/1.1 | 2020-01-01 |
| **等保 2.0 (GB/T 22239-2019)** | 6.1.3 | 重要信息系统通信加密应采用国密或 TLS 1.2+ | 2020-05-01 实施 |
| **HIPAA Security Rule** | §164.312(e)(1) | 传输安全需符合 NIST 密码学指引 | OCR 审计参考 NIST SP 800-52 |
| **GDPR Art. 32** | (a) | 采用最新技术保护个人数据传输 | 持续监管期望 |

## 交叉引用与延伸阅读

- [[nginx-security-hardening-guide]] — Nginx TLS 1.2/1.3 配置加固细则  
- [[apache-security-hardening-guide]] — Apache httpd SSLProtocol 现代化配置  
- [[tls-anti-debugging-techniques]] — TLS 协议层面的反调试与指纹识别对抗  
- [[heartbleed-recurrence-nginx-static-linking-case-study]] — 静态链接 OpenSSL 导致的协议版本固化风险案例  
- [[quake-asset-discovery-jeecgboot-pentest-case-study]] — 利用 360 Quake 批量发现仍暴露 TLS 1.0/1.1 的边缘资产  
- [[cryptography-api-next-generation-cng]] — Windows CNG 实现 TLS 1.3 的内部机制 (如有相关页面)  
- [[android-security-bulletin-2020-04]] — Android 10+ 默认启用 TLS 1.3 的平台侧变更  

## 附录：快速自检脚本

```bash
#!/usr/bin/env bash
# check_tls_deprecation.sh - 批量检测主机是否仍支持 TLS 1.0/1.1
# 依赖: nmap, openssl 1.1.1+, parallel (可选)

TARGETS_FILE="${1:-targets.txt}"  # 每行一个 host:port
OUT_DIR="tls_scan_$(date +%F)"
mkdir -p "$OUT_DIR"

scan_host() {
  local target="$1"
  local host="${target%:*}"
  local port="${target#*:}"
  [[ "$host" == "$port" ]] && port=443
  
  # nmap 脚本枚举协议版本
  nmap -Pn --script ssl-enum-ciphers -p "$port" "$host" \
    -oN "$OUT_DIR/${host}_${port}.nmap" 2>/dev/null
  
  # openssl 显式测试各版本握手
  for v in tls1 tls1_1 tls1_2 tls1_3; do
    timeout 5 openssl s_client -connect "${host}:${port}" -"$v" </dev/null \
      2>&1 | grep -q "CONNECTED" && echo "[$v] OK" || echo "[$v] FAIL"
  done > "$OUT_DIR/${host}_${port}.openssl"
}

export -f scan_host
export OUT_DIR

cat "$TARGETS_FILE" | parallel -j 20 scan_host {}
echo "报告目录: $OUT_DIR"
```

---

**更新记录**  
- 2020-03-10 初稿：基于 Mozilla Firefox 74 发布公告及行业弃用时间线整理  
- 2020-09 补充：云厂商边缘节点清理完成情况、合规标准引用更新  
- 2021-03 修订：增加企业策略审计建议、IoT/OT 孤岛缓解方案、自检脚本  

> 本页面持续跟踪 TLS 生态演进，欢迎通过 Issue 补充最新厂商公告、CVE 关联或实战排查案例。

## 来源

- [360数字安全-202001-202009_324](../sources/360数字安全-202001-202009_324.md)
