---
title: Apache Flink Dashboard 未授权 JAR 包上传导致远程代码执行漏洞
description: 记录 Apache Flink Dashboard 默认无需授权即可访问，攻击者可上传恶意 JAR 包实现远程代码执行的漏洞技术细节、影响范围及缓解措施。
category: ai-security
tags:
- Apache Flink
- 远程代码执行
- 未授权访问
- JAR 包上传
- 漏洞分析
- 安全运维
date: 2019-11-20
updated: '2026-11-21'
---

## 漏洞概述

Apache Flink 是一个流处理框架，其 Dashboard（Web 管理界面）默认配置下**无需身份认证即可直接访问**。安全研究员 **Henry Chen** 披露该界面存在未授权 JAR 包上传功能，攻击者可上传恶意构造的 JAR 文件并触发执行，从而在目标服务器上获得 Shell 权限，实现远程代码执行（RCE）。

> **风险等级**：高危  
> **影响版本**：Apache Flink 所有默认开放 Dashboard 且未配置访问控制的版本  
> **官方补丁状态**：漏洞披露时（2019 年 11 月）官方暂未发布补丁，需关注 [Apache Flink 安全公告](https://flink.apache.org/security.html) 及时升级

## 技术原理

### 攻击面分析

1. **Dashboard 默认暴露**：Flink JobManager 的 Web UI 默认监听 `0.0.0.0:8081`，无内置认证授权机制。
2. **JAR 上传接口**：Dashboard 提供 `/jars/upload` 端点，接受 `multipart/form-data` 格式的 JAR 文件上传。
3. **任务提交执行**：上传成功后，通过 `/jars/<jarid>/run` 即可提交作业，Flink 会在 TaskManager 上加载并执行 JAR 中的 `main` 类代码。

### 利用链条

```mermaid
graph LR
    A[攻击者] -->|HTTP POST /jars/upload| B(Flink JobManager)
    B -->|返回 jarid| A
    A -->|HTTP POST /jars/{jarid}/run| B
    B -->|分发 JAR 到 TaskManager| C[TaskManager]
    C -->|执行恶意代码| D[反弹 Shell / 植入后门]
```

**核心利用点**：JAR 包本质是 ZIP 归档，包含编译后的 Java 字节码。攻击者可在 JAR 中植入执行系统命令的代码（如 `Runtime.getRuntime().exec()`），经 Flink 集群分发执行，实现任意命令执行。

## 影响范围

| 组件 | 默认端口 | 访问控制 | 说明 |
|------|----------|----------|------|
| JobManager Web UI | 8081 | 无 | 主管理界面，含 JAR 上传功能 |
| TaskManager Web UI | 8082 | 无 | 任务执行节点界面 |
| REST API | 8081 | 无 | 所有管理操作均可通过 API 调用 |

**受影响场景**：
- 直接暴露在公网的 Flink 集群
- 内网未做网络隔离、可被横向移动访问的集群
- 容器化部署（Kubernetes / Docker）未配置 NetworkPolicy 或 Ingress 认证的场景

## 临时缓解措施

在官方发布修复版本前，建议采取**纵深防御**策略：

### 网络层访问控制（首选）

```bash
# 示例：iptables 仅允许运维跳板机 IP 访问
iptables -A INPUT -p tcp --dport 8081 -s 10.0.1.50 -j ACCEPT
iptables -A INPUT -p tcp --dport 8081 -j DROP
```

- **生产环境**：配置安全组 / 防火墙白名单，仅允许可信 IP（运维跳板机、监控系统）访问 8081/8082 端口
- **云环境**：AWS Security Group / 阿里云安全组 / GCP Firewall Rules 同理
- **Kubernetes**：使用 `NetworkPolicy` 限制 Pod 入站流量来源

### 应用层认证代理（补强）

在 Flink Dashboard 前部署反向代理，强制启用认证：

```nginx
# Nginx 配置示例：Digest 认证
location / {
    auth_digest "Flink Dashboard";
    auth_digest_user_file /etc/nginx/.htdigest;
    proxy_pass http://flink-jobmanager:8081;
}
```

```bash
# 生成 Digest 密码文件
htdigest -c /etc/nginx/.htdigest "Flink Dashboard" admin
```

- 支持 **Basic Auth**、**Digest Auth**、**OAuth2 Proxy** 等多种方式
- 可结合 **mTLS** 实现双向证书校验

### Flink 自身配置加固（参考）

- `security.ssl.enabled: true` 启用 SSL/TLS 加密传输
- `security.ssl.keystore` / `truststore` 配置证书
- `rest.bind-address: 127.0.0.1` 仅绑定回环地址，配合 SSH 隧道访问
- **注意**：社区版 Flink 目前**不支持原生 RBAC**，上述配置仅能加密传输、限制绑定地址，无法在应用层实现细粒度权限控制

## 检测与应急响应

### 资产排查

```bash
# 1. 网络空间测绘（如 360 Quake、FOFA、ZoomEye）
# FOFA 语法示例
app="Apache Flink" && port="8081"

# 2. 内网扫描
nmap -p 8081,8082 --script=http-title 10.0.0.0/8
```

### 入侵痕迹排查

| 日志来源 | 关键特征 | 说明 |
|----------|----------|------|
| JobManager `log/flink-*-jobmanager-*.log` | `Received jar upload` / `Submitting job` | 记录 JAR 上传与作业提交 |
| TaskManager `log/flink-*-taskmanager-*.log` | `Executing user code` / `ClassNotFoundException` | 恶意类加载执行痕迹 |
| 系统审计日志 | `execve` 调用异常进程 | 关联 Java 进程派生的 Shell 进程 |
| 网络流量 | 反向连接可疑 IP | 配合 [[cobalt-strike-team-server-quake-scanning]] 等威胁情报溯源 |

### 应急处置流程

1. **隔离**：立即在网络层封禁受影响 Flink 集群对外访问
2. **取证**：保留 JobManager/TaskManager 日志、上传的 JAR 文件（通常在 `blobStorage` 目录）
3. **清理**：删除恶意 JAR，终止异常作业（`/jobs/<jobid>/yarn-cancel` 或 `stop`）
4. **溯源**：结合 [[hvv-2021-vulnerability-collection]] 等实战案例，分析攻击者 IP、工具链、后续横向移动路径
5. **加固**：实施上述缓解措施，升级至官方修复版本

## 相关知识关联

- [[cve-2022-26134-confluence-ognl-rce-analysis]] —— 另一典型未授权 RCE 漏洞分析范式
- [[360-quake-jarm-tls-fingerprinting]] —— 利用网络空间测绘发现暴露的 Flink Dashboard
- [[360-local-security-brain]] —— 本地安全大脑在实网攻防中检测 0day 攻击的实战案例
- [[redis-module-load-rce-exploitation]] —— 同类“功能滥用型”RCE 漏洞利用原理对比
- [[spring-boot-actuator配置不当rce利用]] —— Spring Boot Actuator 未授权访问导致 RCE 的类似攻击面

## 时间线

| 日期 | 事件 |
|------|------|
| 2019-11-19 | 安全研究员 Henry Chen 公开披露漏洞细节 |
| 2019-11-20 | 301在路上微信公众号发布快报，传播漏洞预警 |
| 2019-11 后续 | Apache Flink 社区跟进修复，建议关注官方 Security Advisories |

## 参考资料

1. 301在路上：《快报丨与猝死一样令人毛骨悚然的是……》（2019-11-20）  
2. Apache Flink 官方文档：[Security](https://nightlies.apache.org/flink/flink-docs-master/docs/deployment/security/)  
3. Henry Chen 原始披露（社区 Issue / 安全邮件列表）  

---

> **持续更新提示**：本页面将随 Apache Flink 官方补丁发布、利用工具出现、实战攻击案例复盘等进展持续补充。建议订阅 [[360-cert-wechat-archive-201408-202303]]、[[0x6270-security-team-wechat-archive-202203-202304]] 等威胁情报源获取最新动态。

## 来源

- [360数字安全-201909-202001_104](../sources/360数字安全-201909-202001_104.md)
