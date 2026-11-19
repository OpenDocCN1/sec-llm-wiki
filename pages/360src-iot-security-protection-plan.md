---
title: 360SRC IoT安全守护计划
description: 360SRC启动IoT安全守护计划，免费提供测试设备招募白帽挖掘IoT漏洞，共建IoT安全生态
category: program-analysis
tags:
- 360SRC
- IoT安全
- 漏洞赏金
- 白帽子
- 安全生态
- 设备测试
- 360安全
date: '2023-04-13'
updated: '2026-11-19'
---

## 概述

360SRC（360安全应急响应中心）于2023年正式启动 **IoT安全守护计划**，旨在通过免费提供物联网测试设备，招募广大网络安全专家、白帽团队及安全爱好者参与IoT漏洞挖掘，共同发现未知安全风险，构建健康的IoT安全生态。

> **计划核心口号**：免费提供设备 | 360SRC IoT安全守护计划再次起航

## 计划详情

### 参与方式
- **申请入口**：https://security.360.cn/Index/iot
- **交流社群**：360SRC安全信息交流2群（QQ群号：317728321）

### 核心价值
1. **零门槛获取设备** —— 解决白帽子购买IoT设备成本高、品类少的痛点
2. **聚焦未知风险** —— 鼓励挖掘0day/Nday漏洞，覆盖智能家居、工控设备、车联网等多元场景
3. **生态共建模式** —— 通过SRC平台标准化漏洞接收、评级、奖励流程，形成「发现-修复-复盘」闭环

## 关联知识体系

### 360安全生态相关平台
- [[360bugcloud-vulnerability-response-platform]] —— 360开源漏洞响应平台，SRC建设的基础设施参考
- [[firmwaretotal-iot-firmware-analysis-platform]] —— 360安全研究院固件自动化分析平台，可辅助IoT固件漏洞挖掘
- [[dr-iot-iot-security-assessment-methodology]] —— 360 Dr.IoT「治未病」安全测评方法论，提供威胁建模与体检报告参考

### IoT安全技术专题
- [[iot-firmware-backdoor-detection-analysis]] —— 基于FirmwareTotal的大规模固件后门检测分析，含Telnet隐匿、隐藏Web界面等典型后门模式
- [[iot-firmware-security-issue-taxonomy]] —— IoT固件六大通用安全问题分类学：Web代码漏洞、供应链漏洞、证书泄露、开放服务攻击面、不安全配置、Nday漏洞
- [[iot-reconnaissance-information-gathering]] —— IoT设备信息收集实战全流程：ZoomEye/Quake侦察、Nmap验证、SNMP枚举、地理定位与rDNS反查
- [[iot-security-certification-landscape-china]] —— 中国IoT安全认证四大主流机构资质对比、GA374-2019智能门锁标准实测、等保2.0客体分级方法论

### 典型IoT漏洞实战案例
- [[360-netlab-fiber-router-zero-day-botnet-exploitation]] —— 360 Netlab披露GPON/EPON光纤路由器在野0day命令注入，被Moobot/Gafgyt/Fbot僵尸网络利用
- [[draytek-vigor-zero-day-command-injection-analysis]] —— DrayTek Vigor企业级路由器两个在野0day命令注入漏洞深度分析
- [[cve-2019-16920-dlink-command-injection-analysis]] —— D-Link多款路由器未授权命令注入漏洞，厂商以EOL拒修，FirmwareTotal重扫描确认13型号58版本受影响

### 硬件安全与设备测试入门
- [[0w1club-hardware-atlas]] —— 0w1Club硬件租借计划「0w1硬件图鉴」，含树莓派、Bad USB、Proxymark3、Ubertooth One等六类设备清单与租借规则
- [[raspberry-pi-zero-w-badusb]] —— 树莓派Zero W实现BadUSB的两大技术路线：P4wnP1框架快速部署与Linux USB Gadget原生HID模拟
- [[badusb-hid-attack-arduino-leonardo]] —— Arduino Leonardo与树莓派Zero W双平台BadUSB原理对比、开发流程、实战优劣势分析

## 计划意义与展望

360SRC IoT安全守护计划的启动，标志着国内头部SRC平台开始系统性投入IoT垂直领域的漏洞生态建设。通过**设备免费化、流程标准化、社群活跃化**三大举措，有望缓解长期以来IoT安全研究「买设备贵、找漏洞难、提交无门」的三大痛点，为《关键信息基础设施安全保护条例》下的物联网安全合规提供漏洞情报支撑。

建议关注后续计划迭代：设备品类扩展（如车联网TCU、工控PLC、医疗IoT）、漏洞评级细则公开、优秀白帽激励机制（积分/现金/荣誉）、线下交流沙龙等运营动作。

## 参考链接
- 计划详情原文：[免费提供设备 | 360SRC IoT安全守护计划再次起航](http://mp.weixin.qq.com/s?__biz=MjM5NjM2NDU0Ng==&mid=2450190605&idx=1&sn=956508efd19f5523a69cd037be18441e&chksm=b11439608663b076dc78d127e22a0705a771d35c04b65424942d3e3391a4452a900c59f9eb60&scene=21#wechat_redirect)
- 申请页面：https://security.360.cn/Index/iot
- 360SRC官网：https://security.360.cn/

## 来源

- [360安全应急响应中心-201408-202303_070](../sources/360安全应急响应中心-201408-202303_070.md)
