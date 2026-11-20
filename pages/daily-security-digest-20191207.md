---
title: 2019年12月初每日安全看点汇总
description: 汇总2019年12月初网络安全热点事件：中国实施手机实名制强制人脸识别、Android StrandHogg漏洞、PyXie RAT攻击医疗教育机构、ABB工控漏洞CVE-2019-18253、Sentara医院数据泄露罚款、卡巴斯基DLL劫持漏洞、Android
  12月补丁、微软OAuth漏洞、FBI预警FaceApp等
category: uncategorized
tags:
- 每日安全看点
- 2019年12月
- 中国手机实名制
- 人脸识别
- Android StrandHogg
- PyXie RAT
- ABB工控漏洞
- CVE-2019-18253
- Sentara医院
- 数据泄露罚款
- 卡巴斯基DLL劫持
- Android安全补丁
- 微软OAuth漏洞
- FBI预警
- FaceApp
date: '2019-12-07'
updated: '2026-11-21'
---

## 中国实施手机实名制强制人脸识别验证

近日，中国实施新法规，要求电信运营商在用户办理新手机号入网时，必须使用面部识别技术等手段验证身份。该政策旨在打击电信诈骗等欺诈行为，意味着数亿用户将纳入人脸识别管辖范围。三大国有运营商（中国电信、中国联通、中国移动）为执行主体，现有存量账户适用细则尚未明确。

> 相关政策背景可参考：[[app-information-service-management-regulation-2016]] 中关于移动互联网应用实名认证、用户信息保护等合规要求的规定。

## Android StrandHogg 漏洞被在野利用

安全公司 Promon 披露 Android 任务亲和性 存在漏洞（StrandHogg），恶意应用可借此劫持合法应用任务栈，伪造界面窃取银行凭证、录音、拍照、读取短信等敏感权限。已发现 36 款恶意应用利用该漏洞，部分曾上架 Google Play。Google 已下架相关应用，但漏洞影响所有 Android 版本且尚未修复。

## PyXie RAT 定向攻击医疗与教育机构

BlackBerry Cylance 研究人员披露一系列针对医疗、教育机构的攻击活动，攻击者使用定制化 Python 远控木马 **PyXie RAT**。该恶意软件具备键盘记录、凭据收集、视频录制、Cookie 窃取、中间人攻击、二阶段载荷投放及反取证清理等功能，隐蔽性极强。

> 此类定向攻击与内网横向移动手法相关，可参考：[[iot-device-compromise-internal-penetration]] 中关于 IoT/OT 设备作为跳板的实战案例。

## ABB 工控设备高危漏洞 CVE-2019-18253

美国 CISA 发布预警，ABB Relion 670 系列变电站保护控制设备存在 CVSS 10.0 级漏洞（CVE-2019-18253）。攻击者可发送特制 IEC 61850 协议报文实现任意文件读写，进而完全控制设备。ABB 已发布补丁，并建议在不使用该协议时将其禁用。

> 工控协议层面的漏洞利用与检测思路，可关联：[[deep-protocol-analysis-automated-vulnerability-discovery]] 中关于深度协议特征分析挖掘未知漏洞的方法论。

## Sentara 医院因迟报数据泄露被罚 217.5 万美元

美国 Sentara 医院因未按 HIPAA 规定及时向卫生部门通报数据泄露，被处以 217.5 万美元罚款。调查显示，该院将 577 名患者账单与 16,342 个担保人邮寄标签错误合并，导致患者姓名、账号、服务日期等信息泄露。

> 大规模个人信息泄露的溯源与黑产链条分析，可参考：[[mps-major-personal-info-theft-case]] 及 [[data-breach-45billion-chinese-platforms-analysis]]。

## 卡巴斯基安全连接软件 DLL 劫持漏洞

SafeBreach 发现 Kaspersky Secure Connection 服务存在 DLL 劫持缺陷：服务以 SYSTEM 权限启动，加载缺失的 DLL 时未校验签名、未使用安全加载路径，攻击者可植入恶意 DLL 实现签名代码执行、持久化驻留及防御规避。

## Android 2019 年 12 月安全补丁发布

Google 发布 2019-12-01 与 2019-12-05 两个补丁级别，修复 Framework、媒体框架、系统、内核、高通闭源组件等多个高危漏洞。最严重漏洞可导致远程永久拒绝服务，另有漏洞允许特权进程执行任意代码或本地提权访问敏感数据。

## 微软 OAuth 2.0 配置缺陷可导致 Azure 账号劫持

CyberArk 研究人员发现 Microsoft O365 Secure Score 与 Service Trust 应用的 OAuth 重定向 URI 配置不当，子域未注册保护，攻击者可注册同名子域完成授权劫持，进而接管管理员账号。微软已修复该问题。

> OAuth 认证绕过的实战复盘可参考：[[auth-bypass-via-response-manipulation]]。

## FBI 预警 FaceApp 可能构成国家安全威胁

FBI 致函参议员 Schumer 称，正在调查俄罗斯开发的 AI 换脸应用 FaceApp 与俄罗斯政府的关联。FBI 指出该应用可访问美国用户数据，存在被俄方滥用于情报收集的风险，视其为潜在国家安全威胁。

---

## 来源

- [360数字安全-201909-202001_088](../sources/360数字安全-201909-202001_088.md)
