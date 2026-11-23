---
title: Hoaxcalls 僵尸网络多漏洞利用 DDoS 攻击活动分析
description: 记录 Hoaxcalls 僵尸网络同时针对 Grandstream UCM6200 (CVE-2020-5722) 与 Draytek Vigor
  (CVE-2020-8515) 发起的多漏洞利用 DDoS 僵尸网络攻击活动，包含漏洞详情、攻击链、IoC 及关联威胁情报。
category: program-analysis
tags:
- Hoaxcalls
- Botnet
- DDoS
- CVE-2020-5722
- CVE-2020-8515
- Grandstream
- Draytek
- IoT Security
- Threat Intelligence
- 360 Netlab
date: '2020-04-15'
updated: '2026-11-23'
---

## 概述

2020 年 4 月，安全研究人员披露 **Hoaxcalls** 僵尸网络正在大规模利用两个关键漏洞感染 IoT 设备，构建 DDoS 攻击网络：

| 目标设备 | 漏洞编号 | CVSS 评分 | 漏洞类型 | 影响版本 |
|---------|---------|----------|---------|---------|
| Grandstream UCM6200 系列 IP PBX | CVE-2020-5722 | 9.8 (Critical) | 未授权远程 SQL 注入 → RCE | 1.0.19.20 之前版本 |
| DrayTek Vigor 企业级路由器/交换机 | CVE-2020-8515 | 9.8 (Critical) | 命令注入 (keyPath/rtick 参数) | 多款 Vigor 设备固件 |

Hoaxcalls 通过扫描互联网暴露的设备接口，利用上述漏洞植入恶意代码，将受害设备纳入僵尸网络，进而发起分布式拒绝服务攻击。

## 漏洞详情

### CVE-2020-5722：Grandstream UCM6200 SQL 注入

- **组件**：HTTP 管理接口
- **根因**：用户输入未经过滤直接拼接进 SQL 查询
- **利用方式**：
  1. 攻击者发送构造的 HTTP 请求，注入恶意 SQL 语句
  2. 版本 < 1.0.19.20：可实现 **root 权限 Shell 命令执行**
  3. 版本 < 1.0.20.17：可在密码恢复邮件中注入 HTML 代码（存储型 XSS）
- **修复版本**：1.0.19.20 及 1.0.20.17 分别修复两个攻击向量

### CVE-2020-8515：DrayTek Vigor 命令注入

详细技术分析见 [[draytek-vigor-zero-day-command-injection-analysis]]，核心要点：

- **受影响参数**：`keyPath` 与 `rtick` 两个 CGI 参数均存在命令注入
- **攻击面**：无需认证，直接通过 Web 管理接口触发
- **实战利用链**：
  1. 流量窃听与会话劫持
  2. 植入 SSH 后门账号
  3. Web Session 后门持久化
  4. 招募为 DDoS 僵尸节点（Hoaxcalls、Moobot、Gafgyt 等多家族竞争）
- **威胁情报佐证**：Check Point 2020 年 4 月全球威胁指数显示该漏洞位居 **第三大被利用漏洞**，影响全球 40% 组织

## 攻击活动时间线

| 时间 | 事件 |
|------|------|
| 2020-03 | Grandstream 发布安全公告修复 CVE-2020-5722 |
| 2020-03 | DrayTek 发布固件更新修复 CVE-2020-8515 |
| 2020-04 初 | Hoaxcalls 僵尸网络开始大规模扫描利用 Grandstream 漏洞 |
| 2020-04 中 | 同步利用 DrayTek 漏洞扩大感染面，Check Point 发布威胁指数报告 |
| 2020-04 晚 | 多家安全厂商（360 Netlab、Sophos 等）发布检测规则与缓解建议 |

## Hoaxcalls 僵尸网络特征

- **家族分类**：Mirai 变种 / Gafgyt 衍生族
- **主要功能**：
  - 多架构支持（ARM, MIPS, x86 等）
  - DDoS 攻击模块（SYN Flood, UDP Flood, HTTP Flood 等）
  - 自我更新与模块下载
  - 反分析（检测沙箱、调试器）
- **C2 通信**：HTTP 明文 / 加密通道，硬编码域名与 IP
- **传播方式**：漏洞利用扫描 + 弱口令暴力破解（Telnet/SSH）

## 关联威胁情报与同类活动

| 僵尸网络家族 | 利用漏洞 | 关联页面 |
|-------------|---------|---------|
| Moobot | GPON/EPON 路由器 0-day (CVE-2020-xxxx) | [[360-netlab-fiber-router-zero-day-botnet-exploitation]] |
| Gafgyt | 多款 IoT 设备 N-day 漏洞 | 同上 |
| Fbot | 同 GPON 漏洞 | 同上 |
| 祸乱 | 多特下载站供应链 + 云控架构 | [[huoluan-botnet-campaign-analysis]] |
| Mirai 变种 | 通用弱口令 + 多 N-day | — |

## 检测与缓解建议

### 资产发现与暴露面收敛

1. **网络空间测绘**：使用 [[360-quake-search-syntax-usage-tips]]、FOFA、ZoomEye 等平台搜索特征指纹：
   - Grandstream UCM6200: `title="Grandstream UCM" || header="Grandstream" || body="UCM6200"`
   - DrayTek Vigor: `title="Vigor" || header="DrayTek" || body="Vigor Router"`
2. **内网资产梳理**：结合 [[arl-continuous-asset-monitoring-fingerprint-detection]] 持续监控内网语音网关与边界路由器

### 漏洞修复优先级

| 设备类型 | 行动 | 截止时间建议 |
|---------|------|-------------|
| Grandstream UCM6200 | 升级至 ≥ 1.0.19.20 / 1.0.20.17 | 立即 / 24 小时内 |
| DrayTek Vigor 系列 | 升级至厂商发布的最新固件 | 立即 / 24 小时内 |
| 无法立即修补 | 禁用公网访问管理接口、配置 ACL 仅信任 IP 访问、开启 WAF/IPS 规则 | 临时缓解 |

### 流量检测与阻断

- **网络层**：部署 [[360-quake-attacker-oriented-features]] 等威胁情报订阅，封锁已知 C2 IP/域名
- **主机层**：在语音网关、路由器上开启审计日志，监控异常登录、命令执行、进程创建事件
- **应用层**：WAF 规则匹配 SQL 注入特征（`UNION SELECT`, `INTO OUTFILE` 等）与命令注入特征（`;`, `|`, `&&`, `wget`, `curl` 等）

### 应急响应清单

1. 隔离疑似失陷设备（断网或 VLAN 隔离）
2. 提取固件、日志、内存镜像进行取证
3. 检查是否植入 SSH 公钥、计划任务、Web Shell、异常进程
4. 重置所有管理凭据、API Key、VPN 账号
5. 完成修补后重新上线，持续监控 72 小时

## 交叉引用索引

- [[draytek-vigor-zero-day-command-injection-analysis]] — DrayTek CVE-2020-8515 深度技术分析与在野利用全景
- [[360-netlab-fiber-router-zero-day-botnet-exploitation]] — 360 Netlab 披露的光纤路由器 0-day 僵尸网络利用活动
- [[huoluan-botnet-campaign-analysis]] — 祸乱僵尸网络供应链攻击与云控架构溯源
- [[arl-continuous-asset-monitoring-fingerprint-detection]] — ARL 资产侦察灯塔系统持续化监控与指纹识别实战
- [[360-quake-search-syntax-usage-tips]] — 360 Quake 网络空间测绘语法与资产发现实战
- [[360-quake-attacker-oriented-features]] — 360 Quake HVV/红蓝对抗实战能力增强功能
- [[iot-firmware-backdoor-detection-analysis]] — IoT 固件后门检测模式与 FirmwareTotal 平台分析
- [[firmwaretotal-iot-firmware-analysis-platform]] — 360 FirmwareTotal 固件自动化安全分析平台能力
- [[iot-reconnaissance-information-gathering]] — IoT 设备信息收集与攻击面管理全流程

## 参考资料

1. 360 安全公众号「快报⁹⁴」微信归档文章（原文链接已失效，内容源自 2020-04 微信推送）
2. Grandstream Security Advisory: CVE-2020-5722
3. DrayTek Security Advisory: CVE-2020-8515
4. Check Point Research "Global Threat Index April 2020"
5. Sophos Sandboxie 开源公告（同期归档内容）
6. Dell SafeBIOS 事件与攻击指示器工具发布（同期归档内容）
7. 西西软件园 Notepad++ 供应链投毒事件（同期归档内容）
8. 荷兰警方查封 15 家 DDoS 租用服务（同期归档内容）
9. VMware vCenter Server 漏洞修复公告（同期归档内容）
10. 旧金山国际机场 (SFO) 数据泄露通报（同期归档内容）

---

> 页面维护说明：本页面基于 2020 年 4 月微信公众号归档文章整理，漏洞详情、IoC 及缓解建议以厂商最新公告为准。如发现新关联活动或变种，请更新时间线与交叉引用。

## 来源

- [360数字安全-202001-202009_224](../sources/360数字安全-202001-202009_224.md)
