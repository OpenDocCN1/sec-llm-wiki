---
title: Docker API 未授权访问挖矿攻击活动分析与应急响应指引
description: 记录攻击者大规模扫描公开 Docker API 端点、部署加密货币挖矿程序的攻击活动细节，提供资产自查、端口关闭及容器清理的应急响应指引
category: ai-security
tags:
- Docker
- API未授权访问
- 挖矿木马
- 加密货币劫持
- 应急响应
- 容器安全
- 网络空间测绘
- 360 Quake
date: 2019-12-05
updated: '2026-11-21'
---

## 概述

2019 年 11 月底，安全社区监测到一起大规模 **Docker API 未授权访问被利用部署挖矿程序** 的攻击活动。攻击者通过自动化工具扫描互联网上暴露的 Docker Engine API（默认端口 2375/2376），在未设置访问控制的主机上创建恶意容器，运行加密货币挖矿进程（如 XMRig），窃取算力牟利。该活动具有扫描范围广、利用门槛低、持久化手段多样等特点，已成为云原生环境下的典型威胁场景。

> **核心风险点**：Docker Daemon 默认监听 `tcp://0.0.0.0:2375` 且**未启用 TLS 认证**时，任意访问者可获得宿主机 root 权限等效的容器管理能力，直接导致主机沦陷。

## 攻击技术细节

### 攻击流程

```mermaid
graph LR
    A[全网扫描 2375/2376 端口] --> B[发现未授权 Docker API]
    B --> C[发送创建容器请求]
    C --> D[挂载宿主机 /etc /var/run/docker.sock]
    D --> E[写入定时任务/SSH公钥/启动项]
    E --> F[下载并执行挖矿程序 XMRig 等]
    F --> G[连接矿池 持续获利]
```

### 典型恶意容器特征

| 特征 | 说明 |
|------|------|
| **镜像来源** | 多使用 Docker Hub 上的公共镜像（如 `ubuntu:latest`、`alpine:latest`）或攻击者自建镜像仓库 |
| **启动参数** | `-v /:/host`、`--privileged`、`--pid=host`、`--net=host` 实现宿主机逃逸 |
| **持久化手段** | 写入 `/etc/cron.d/`、`/root/.ssh/authorized_keys`、`/etc/rc.local`、systemd 服务 |
| **进程伪装** | 进程名伪装为 `[kworker/0:1]`、`systemd-udevd`、`dbus-daemon` 等系统进程 |
| **网络连接** | 向已知矿池域名/IP（如 `xmr.pool.minergate.com:443`、`pool.supportxmr.com:3333`）建立长连接 |

### 真实案例 IOC（节选）

```text
# 恶意镜像标签（示例）
gakeaws/nginx:latest
ubuntu:18.04 (被篡改入口点)
alpine:latest (植入挖矿脚本)

# 矿池连接地址
pool.minexmr.com:443
xmr-eu1.nanopool.org:14433
pool.hashvault.pro:80

# 钱包地址特征
44Jh... (Monero 钱包前缀 4/8)
```

## 影响范围评估

- **资产类型**：云服务器（AWS/Azure/GCP/阿里云/腾讯云）、内网开发测试环境、CI/CD 构建节点、边缘计算网关、物联网设备管理平台
- **受影响版本**：所有开放 TCP 2375/2376 且未配置 TLS 认证/防火墙策略的 Docker Engine（1.12+ 默认不监听 TCP）
- **典型暴露原因**：
  - 运维为远程管理方便直接 `DOCKER_OPTS="-H tcp://0.0.0.0:2375"`
  - 容器编排工具（Portainer、Rancher UI）配置不当对外暴露
  - 云厂商安全组默认放行、或误配置 0.0.0.0/0 入站规则
  - 开发调试临时开放后未关闭

## 应急响应操作指引

### 资产自查与确认

```bash
# 1.1 本地检查 Docker 监听配置
ss -lntp | grep -E '2375|2376'
cat /etc/docker/daemon.json | grep -i host
systemctl cat docker | grep -i execstart

# 1.2 枚举异常容器
docker ps -a --format "table {{.ID}}\t{{.Image}}\t{{.Command}}\t{{.Status}}\t{{.Names}}"
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.CreatedSince}}\t{{.Size}}"

# 1.3 检查宿主机持久化痕迹
ls -la /etc/cron.d/ /etc/cron.hourly/ /var/spool/cron/
cat /root/.ssh/authorized_keys 2>/dev/null
grep -r "xmr\|mine\|pool" /etc/systemd/system/ 2>/dev/null

# 1.4 网络连接溯源
netstat -antp | grep -E '3333|4444|5555|7777|8080|443' | awk '{print $5}' | sort -u
```

### 使用网络空间测绘快速排查（推荐）

利用 [[360-quake-wechat-archive-202011-202304|360 Quake]]、[[quake-search-syntax-usage-tips|FOFA]]、ZoomEye 等资产测绘平台：

```text
# Quake 搜索语法
app:"Docker" && port:"2375"  # 未加密 API
app:"Docker" && port:"2376"  # TLS API（需证书验证）
icon_hash:"xxxx"  # 结合 HTTP 端口指纹

# FOFA 语法
app="Docker" && port="2375"
```

> **交叉引用**：[[quake-extended-threat-intelligence-application|Quake 攻击面管理实战]]、[[honeypot-fingerprinting-quake-scanning|蜜罐指纹识别与测绘]]，可结合蜜罐部署主动捕获攻击样本。

### 遏制与清理

```bash
# 3.1 立即关闭暴露端口（防火墙/安全组）
iptables -I INPUT -p tcp --dport 2375 -j DROP
iptables -I INPUT -p tcp --dport 2376 -j DROP
# 或云控制台修改安全组入站规则

# 3.2 停止并删除可疑容器
docker stop $(docker ps -q --filter "ancestor=gakeaws/nginx")
docker rm -f $(docker ps -aq --filter "status=exited")

# 3.3 清理恶意镜像
docker rmi $(docker images -q "gakeaws/*" "ubuntu:18.04" "alpine:latest" 2>/dev/null | sort -u)

# 3.4 移除持久化机制
rm -f /etc/cron.d/*malicious* /var/spool/cron/root.malicious
sed -i '/xmr\|mine\|pool/d' /root/.ssh/authorized_keys
systemctl disable malicious-service 2>/dev/null

# 3.5 修复 Docker 守护进程配置
cat > /etc/docker/daemon.json <<'EOF'
{
  "hosts": ["unix:///var/run/docker.sock"],
  "tlsverify": true,
  "tlscacert": "/etc/docker/certs/ca.pem",
  "tlscert": "/etc/docker/certs/server-cert.pem",
  "tlskey": "/etc/docker/certs/server-key.pem"
}
EOF
systemctl daemon-reload && systemctl restart docker
```

### 加固与防护建议

| 层面 | 措施 | 优先级 |
|------|------|--------|
| **网络** | 安全组/防火墙仅允许运维跳板机 IP 访问 2375/2376；强制启用 TLS 双向认证 | P0 |
| **主机** | 开启 Docker Content Trust (`DOCKER_CONTENT_TRUST=1`)、启用 user namespace 映射、Seccomp/AppArmor/SELinux 默认配置文件 | P1 |
| **运行时** | 部署 Falco / Sysdig / Tracee 监控异常 syscall（`execve`、`mount`、`ptrace`）；限制容器 `--cap-drop=ALL --cap-add=仅必需` | P1 |
| **镜像** | 仅使用可信私有仓库镜像；CI/CD 集成 Trivy/Clair/Anchore 漏洞扫描；签名验证 | P1 |
| **审计** | 启用 Docker 审计日志 (`--log-driver=json-file --log-opt labels=container_id`)；接入 SIEM/日志审计平台 | P2 |
| **蜜罐** | 部署 [[honeypot-fingerprinting-quake-scanning|Docker 潜伏蜜罐]]（如 `cowrie-docker`、`docker-honeypot`）诱捕扫描器 | P2 |

## 关联威胁情报与历史演进

| 时间 | 事件/变种 | 关键特征 | 参考 |
|------|-----------|----------|------|
| 2018-Q4 | **Kinsing** 蠕虫 | 利用 Docker API + Redis 未授权 + WebLogic RCE 多向传播，投递 XMRig | [[daily-security-digest-20191126|每日安全看点 2019-11-26]] |
| 2019-11 | **Docker API 大规模扫描挖矿** | 本文所述活动，自动化扫描+容器逃逸+定时任务持久化 | 360CERT 快报 |
| 2020-03 | **Black-T** 僵尸网络 | 结合 CVE-2020-1938 (Tomcat AJP) 与 Docker API 双向传播 | [[daily-security-digest-20200221|每日安全看点 2020-02-21]] |
| 2021-06 | **Siloscape** 容器逃逸 | 利用 Windows 容器符号链接逃逸至宿主机，再扫描内网 Docker API | 微软威胁情报报告 |
| 2022-至今 | **WatchDog / P2Pinfect** | Go 编写、P2P C2、利用 Redis/Docker/SSH 多协议横向移动 | [[hvv-2021-vulnerability-collection|HVV 2021 漏洞合集]] |

> **趋势观察**：攻击面从单一 Docker API 扩展至 **Kubernetes API Server (6443)、Kubelet (10250/10255)、etcd (2379)、containerd CRI** 等云原生核心组件，防护重心需上移至集群级入口控制（NetworkPolicy、Service Mesh mTLS、Admission Controller 准入策略）。

## 交叉引用知识页

- [[apache-flink-unauthenticated-jar-upload-rce|Apache Flink 未授权 JAR 上传 RCE]] — 同类“管理接口未授权导致代码执行”模式
- [[redis-module-load-rce-exploitation|Redis MODULE LOAD RCE 利用]] — 常与 Docker API 组合作为横向移动跳板
- [[cve-2022-26134-confluence-ognl-rce-analysis|Confluence OGNL RCE]] — 360 Quake 资产测绘实战案例
- [[quake-cdn-asset-discovery-capabilities|Quake CDN 资产发现能力]] — 资产测绘技术栈延伸
- [[daily-security-digest-20191216|每日安全看点 2019-12-16]] — 同期 Docker 容器安全系列报道
- [[360-quake-wechat-archive-202011-202304|360 Quake 微信归档索引]] — 威胁情报生产与资产测绘平台演进

## 附录：快速自查清单

```markdown
- [ ] 云厂商安全组/防火墙：入站规则 **不含** 0.0.0.0/0:2375、2376
- [ ] Docker daemon.json：`"hosts": ["unix:///var/run/docker.sock"]` **仅** Unix Socket
- [ ] TLS 双向认证：`"tlsverify": true` + 有效 CA/证书/私钥 三件套
- [ ] 运维访问：仅通过 SSH 隧道/VPN/跳板机 `ssh -L 2375:localhost:2375 user@bastion`
- [ ] 审计日志：`/var/log/docker/` 或集中日志平台已接入容器生命周期事件
- [ ] 运行时保护：Falco/Sysdig/Tracee 规则集包含 `spawned_process`、`write_below_etc`、`mount_namespace_change`
- [ ] 镜像供应链：生产环境仅拉取私有仓库签名镜像，禁用 `latest` 标签
- [ ] 定期巡检：每周执行 `docker ps -a --format "{{.Image}} {{.Command}}"` 核对基线
```

---

> **版本记录**：v1.0 (2019-12-05) 初版归档自 360CERT 快报；v1.1 (2024-01) 补充 Quake 测绘语法、Falco 规则映射、云原生防护矩阵与交叉引用索引。  
> **维护建议**：随 Docker/容器运行时版本迭代、CIS Docker Benchmark 更新、重大在野利用披露（如 CVE-2024-xxxx）同步修订 IOC 与加固基线。

## 来源

- [360数字安全-201909-202001_107](../sources/360数字安全-201909-202001_107.md)
