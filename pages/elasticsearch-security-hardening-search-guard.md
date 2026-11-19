---
title: Elasticsearch 安全加固策略与开源权限插件 Search Guard 实战部署指南
description: 基于 360 DBA 团队实战经验，系统梳理 Elasticsearch 网络层、OS层、Server层三层防御体系，深度解析开源权限插件
  Search Guard 的功能特性、免费版与企业版差异、安装配置流程、SSL/TLS 加密传输、用户-角色-权限模型、动态配置热加载及 ELK 栈集成实践，形成可落地的
  Elasticsearch 安全加固知识页。
category: program-analysis
tags:
- Elasticsearch
- 安全加固
- Search Guard
- 权限控制
- SSL/TLS
- ELK
- 开源插件
- 运维安全
- 360 DBA
date: 2024-01-15
updated: '2026-11-20'
---

## 概述

Elasticsearch 设计之初定位于纯私网环境，默认不提供认证授权与加密传输机制。官方商业插件 Shield（现更名为 Elastic Security）需付费订阅，导致大量暴露在公网或内网失管的实例成为攻击目标。360 DBA 团队在生产环境落地过程中，构建了 **网络层 → OS 层 → Server 层** 三层纵深防御体系，并引入开源插件 **Search Guard** 实现完整的认证授权、加密传输与审计能力，且免费版已覆盖索引/类型/主机级别的细粒度权限控制。

> 交叉引用：Web 服务器同类加固思路可参考 [[nginx-security-hardening-guide]]、[[apache-security-hardening-guide]]。

---

## 网络层防御：第一道屏障

- **硬件/软件防火墙**：限制源 IP 访问 9200/9300 等端口，仅允许可信应用服务器、运维跳板机入站。
- **安全组/ACL**：云环境下配置安全组规则，拒绝 0.0.0.0/0 直连。
- **VPC 隔离**：将 Elasticsearch 集群部署在独立 VPC/子网，不分配公网 IP，配合 NAT 网关做出站访问。

> 交叉引用：内网渗透视角下的网络边界防护可参考 [[internal-network-pivoting-techniques]]、[[network-fundamentals-penetration-testing]]。

---

## OS 层加固：收回“梯子”与“金库托管”

### 卸载公网 IP
- 内网互通场景下，彻底移除服务器公网网卡/弹性 IP，消除暴露面。
- 腾出网卡资源用于跨可用区同步、监控采集等内部流量。

### 非 Root 用户启动
- 创建专用 `es` 用户/组，禁止 root 直接启动进程。
- 数据目录、日志目录、配置目录所有权变更为 `es:es`，权限收敛至 `750`/`640`。
- `ulimit -n 65535`、`vm.max_map_count=262144` 等内核参数以非 root 身份通过 systemd drop-in 生效。

> 交叉引用：Linux 提权与权限维持视角可参考 [[xd-security-privilege-escalation-notes-day58-64]]、[[cve-2022-0847-dirty-pipe-linux-kernel-privilege-escalation]]。

---

## Server 层加固：暗门与密码锁

### 替换默认端口
| 默认端口 | 用途 | 建议修改策略 |
|---------|------|-------------|
| 9200    | HTTP REST API | 改为高位随机端口（如 19200），配置 `http.port` |
| 9300    | Transport 节点间通信 | 改为高位随机端口（如 19300），配置 `transport.tcp.port` |

- 端口变更后同步更新防火墙规则、服务发现注册、客户端连接配置。

### 用户认证与权限控制：引入 Search Guard

#### 为何选择 Search Guard
- **开源免费**：社区版（Apache 2.0 协议）已包含 TLS 加密、用户-角色-权限模型、索引/类型/主机级 ACL、动态热加载。
- **企业版增值**：Document Level Security (DLS)、Field Level Security (FLS)、审计日志、LDAP/Kerberos/SAML/OIDC 集成、Kibana 多租户。
- **版本对齐**：ES 5.x 起插件版本号与 ES 内核版本号强绑定（如 `search-guard-7.10.2-48.0.0`)，安装零依赖冲突。

#### 核心功能矩阵

| 能力域 | 免费版 | 企业版 | 备注 |
|--------|--------|--------|------|
| Transport Layer TLS (Node-to-Node) | ✅ | ✅ | 双向认证，防止流量窃听/篡改 |
| REST Layer TLS (HTTP/HTTPS) | ✅ | ✅ | 可独立启用/禁用 |
| 用户-角色-权限模型 | ✅ | ✅ | 支持 `indices`、`cluster`、`tenant` 权限 |
| 索引/类型/主机级 ACL | ✅ | ✅ | 通配符、正则均支持 |
| Document Level Security (DLS) | ❌ | ✅ | 基于查询 DSL 的行级过滤 |
| Field Level Security (FLS) | ❌ | ✅ | 字段级掩码/隐藏 |
| 审计日志 | ❌ | ✅ | 合规审计、异常行为溯源 |
| 第三方认证源 (LDAP/Kerberos/SAML/OIDC) | ❌ | ✅ | 免费版仅支持内置用户库、HTTP Basic、JWT、Proxy Auth |
| Kibana 多租户/只读模式 | ❌ | ✅ | 免费版需自行实现前端隔离 |

#### 架构组件
1. **Search Guard Plugin**（核心插件，含 SSL 模块）
2. **sgadmin CLI 工具**（配置热加载，无需重启节点）
3. **searchguard 系统索引**（存储用户、角色、权限、动态配置文档）
4. **Kibana 插件 / Logstash 输出插件**（前端/采集端集成）

#### 安装部署流程（以 ES 7.x/8.x 为例）

```bash
# 1. 停止集群滚动重启前备份配置
cp -r /etc/elasticsearch /etc/elasticsearch.bak

# 2. 在每个节点安装对应版本插件
bin/elasticsearch-plugin install -b com.floragunn:search-guard-7:7.10.2-48.0.0

# 3. 运行安装脚本生成证书与初始配置
cd plugins/search-guard-7/tools
./install_demo_configuration.sh   # 生成 demo 证书、sgconfig 目录、内置 admin 用户

# 4. 编辑 sgconfig/*.yml 定制生产配置
#   - sg_internal_users.yml: 用户名/哈希密码/后端角色映射
#   - sg_roles.yml: 角色名 -> 权限规则 (indices/cluster/tenant)
#   - sg_roles_mapping.yml: 后端角色 -> 用户/后端角色组
#   - sg_action_groups.yml: 复用权限组 (READ, WRITE, MANAGE 等)

# 5. 热加载配置至集群（任一节点执行）
./sgadmin.sh -cd ../sgconfig/ -ks ../../config/kirk-keystore.jks -kspass changeit \
  -ts ../../config/truststore.jks -tspass changeit -nhnv -icl
```

- **sgadmin 参数要点**：
  - `-icl`：初始化 searchguard 索引（首次部署必加）
  - `-nhnv`：禁用主机名验证（内网自签证书常用）
  - 证书密钥库路径需与 `elasticsearch.yml` 中 `searchguard.ssl.transport.keystore_filepath` 一致

#### 关键配置示例（elasticsearch.yml 片段）

```yaml
# 网络绑定内网 IP
network.host: 10.0.1.10
http.port: 19200
transport.tcp.port: 19300

# Search Guard TLS
searchguard.ssl.transport.enabled: true
searchguard.ssl.transport.keystore_filepath: kirk-keystore.jks
searchguard.ssl.transport.keystore_password: changeit
searchguard.ssl.transport.truststore_filepath: truststore.jks
searchguard.ssl.transport.truststore_password: changeit
searchguard.ssl.transport.enforce_hostname_verification: false

searchguard.ssl.http.enabled: true
searchguard.ssl.http.keystore_filepath: kirk-keystore.jks
searchguard.ssl.http.keystore_password: changeit
searchguard.ssl.http.truststore_filepath: truststore.jks
searchguard.ssl.http.truststore_password: changeit

# 认证域顺序：内置 -> JWT -> Proxy
searchguard.authcz.admin_dn:
  - "CN=kirk,OU=SSL,O=Test,L=Test,C=DE"

# 审计日志（企业版）
# searchguard.audit.type: internal_elasticsearch
# searchguard.audit.config.log_request_body: true
```

#### 角色与权限建模实例

```yaml
# sg_roles.yml
sg_logstash_writer:
  cluster_permissions:
    - "cluster:monitor/main"
    - "cluster:monitor/health"
  index_permissions:
    - index_patterns: ["logstash-*"]
      allowed_actions: ["indices:data/write/*", "indices:admin/template/*", "indices:admin/create"]
    - index_patterns: [".monitoring-*"]
      allowed_actions: ["indices:data/write/*"]

sg_kibana_user:
  index_permissions:
    - index_patterns: [".kibana*"]
      allowed_actions: ["indices:data/read/*", "indices:data/write/*", "indices:admin/*"]
  tenant_permissions:
    - tenant_patterns: ["global"]
      allowed_actions: ["kibana:read", "kibana:write"]

sg_readonly_analyst:
  index_permissions:
    - index_patterns: ["*-prod-*"]
      allowed_actions: ["indices:data/read/*", "indices:admin/mappings/get*"]
```

```yaml
# sg_roles_mapping.yml
sg_logstash_writer:
  users: ["logstash_internal"]
sg_kibana_user:
  users: ["kibana_server"]
sg_readonly_analyst:
  backend_roles: ["analyst_group"]
```

#### 动态配置热加载优势
- 修改 `sgconfig/*.yml` 后仅需再次执行 `sgadmin.sh -cd ../sgconfig/ ...`，**无需滚动重启**节点。
- 适合 CI/CD 流水线集成：权限变更即代码变更，GitOps 管理。

---

## ELK 栈集成实践

### Logstash 输出端配置
```ruby
output {
  elasticsearch {
    hosts => ["https://es01:19200", "https://es02:19200"]
    user => "logstash_internal"
    password => "${LOGSTASH_ES_PASSWORD}"
    ssl => true
    ssl_certificate_verification => false
    manage_template => true
    index => "logstash-%{+YYYY.MM.dd}"
  }
}
```

### Kibana 服务端配置（kibana.yml）
```yaml
elasticsearch.hosts: ["https://es01:19200"]
elasticsearch.username: "kibana_server"
elasticsearch.password: "${KIBANA_ES_PASSWORD}"
elasticsearch.ssl.verificationMode: "none"

# Search Guard Kibana 插件（企业版提供多租户，社区版可用只读模式）
searchguard.auth.type: "basicauth"
searchguard.basicauth.enabled: true
```

### Beats (Filebeat/Metricbeat) 配置
```yaml
output.elasticsearch:
  hosts: ["https://es01:19200"]
  username: "beats_writer"
  password: "${BEATS_ES_PASSWORD}"
  ssl.enabled: true
  ssl.verification_mode: "none"
```

---

## 运维最佳实践清单

| 领域 | 检查项 | 验证命令/工具 |
|------|--------|--------------|
| 网络 | 端口仅内网可达，无公网暴露 | `nmap -p 19200,19300 <es_ip>`、`curl -k https://<es_ip>:19200` |
| OS | 非 root 启动，目录权限收敛 | `ps -ef | grep elasticsearch`、`ls -l /data/elasticsearch` |
| TLS | 双向证书有效期、吊销列表 | `openssl x509 -in kirk.pem -text -noout`、`sgadmin.sh --diagnose` |
| 认证 | 匿名访问被拒，弱口令不存在 | `curl -k -u admin:admin https://<es_ip>:19200/_cluster/health` |
| 权限 | 最小权限原则，角色分离 | `sgadmin.sh -r -ks ...` 导出现状审计 |
| 审计 | 关键操作留痕（企业版） | `_searchguard/auditlog/_search?q=*` |
| 备份 | sgconfig 纳入 Git，证书离线归档 | `git log --oneline sgconfig/` |
| 升级 | 插件版本与 ES 内核版本强绑定升级 | 官方升级矩阵对照表 |

---

## 常见坑点与规避

1. **证书主机名验证失败**  
   内网自签证书 CN 往往不匹配 IP，需在 `elasticsearch.yml` 与 `sgadmin.sh` 同步设置 `enforce_hostname_verification: false` / `-nhnv`。

2. **sgadmin 连接超时**  
   确保 `searchguard.ssl.transport.port` 与 `transport.tcp.port` 一致，且防火墙放行该端口。

3. **Kibana 启动报 `security index not initialized`**  
   首次部署必须执行 `sgadmin.sh -icl` 初始化 `searchguard` 索引，再启动 Kibana。

4. **Logstash 模板写入被拒**  
   赋予 `manage_template => true` 对应角色 `indices:admin/template/*` 权限。

5. **滚动升级时插件版本不匹配**  
   升级 ES 前先在测试环境验证 `bin/elasticsearch-plugin list` 与官方兼容性矩阵。

---

## 交叉引用与延伸阅读

- Web 服务器加固通用模式：[[nginx-security-hardening-guide]]、[[apache-security-hardening-guide]]
- 内网渗透视角下的横向移动与凭证窃取：[[internal-network-pivoting-techniques]]、[[smb-named-pipe-c2-communication]]
- 容器化部署 Elasticsearch 的安全基线：[[docker-container-security-fundamentals]]
- 红队视角的 C2 基础设施隐匿与流量加密：[[c2-redirectors-malleable-c2-profiles]]、[[cobalt-strike-ssl-keystore-evasion]]
- 代码审计中权限校验缺失模式：[[code-audit-global-protection-blindspots]]、[[logic-vulnerability-password-reset-audit]]
- 漏洞挖掘侧的资产测绘与指纹识别：[[arl-continuous-asset-monitoring-fingerprint-detection]]、[[src-asset-collection-vulnerability-hunting-workflow]]

---

## 版本历史

| 版本 | 日期 | 变更摘要 |
|------|------|----------|
| 1.0 | 2024-01-15 | 初始版本，整合 360 DBA 团队微信归档文章，补全 Search Guard 安装配置、ELK 集成、运维清单等实战细节 |

> 本页面基于 360 DBA 团队微信公众号「HULK一线技术杂谈」文章《谨慎前行-浅谈Elasticsearch安全策略》整理沉淀，结合生产环境落地经验扩充。

## 来源

- [360安全应急响应中心-201408-202303_250](../sources/360安全应急响应中心-201408-202303_250.md)
