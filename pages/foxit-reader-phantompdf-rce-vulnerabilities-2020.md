---
title: Foxit Reader/PhantomPDF 20 个高危 RCE 漏洞补丁发布（2020）
description: 汇总 2020 年初福昕软件发布的 Foxit Reader 与 PhantomPDF 关键安全更新，修复 20 个 CVE 漏洞（含多个远程代码执行），影响版本
  9.7.1.29511 及更早，免费用户超 5 亿，企业级授权进一步扩大攻击面。同期归档文章还包含 iOS Mail 零日、Chrome 紧急修复、COVID-19
  主题钓鱼、CTV 广告欺诈及 Paay 信用卡数据泄露等安全快讯。
category: program-analysis
tags:
- Foxit Reader
- Foxit PhantomPDF
- RCE
- CVE
- PDF 安全
- 漏洞修复
- '2020'
- 安全快讯
date: 2020-02-15
updated: '2026-11-23'
---
## 概述

2020 年初，福昕软件发布安全公告，修复了 **Foxit Reader** 与 **Foxit PhantomPDF** Windows 版中 **20 个 CVE 编号的高危漏洞**，部分漏洞可导致远程代码执行（RCE）。受影响版本为 **9.7.1.29511 及更早版本**。Foxit Reader 免费版用户群超过 **5 亿**，亚马逊、谷歌、微软等大型企业亦采用其技术，攻击面极广。官方已发布补丁，用户应尽快更新。

> 资料来源：微信公众号归档文章「快报¹⁰²丨360安全大脑揭破Anubis银行木马制作‘黑窝点’」中「福昕软件旗下 Foxit Reader 和 PhantomPDF 曝高危 RCE 漏洞」板块。

## 影响产品与版本

| 产品 | 受影响版本 | 修复版本 | 说明 |
|------|------------|----------|------|
| Foxit Reader (Windows) | ≤ 9.7.1.29511 | 9.7.1.29511 之后版本 | 免费 PDF 阅读/签名/保护工具 |
| Foxit PhantomPDF (Windows) | ≤ 9.7.1.29511 | 9.7.1.29511 之后版本 | 企业级 PDF 编辑/转换/创建套件 |

## 漏洞关键信息

- **CVE 数量**：20 个（文章未列出具体 CVE 编号）
- **漏洞类型**：含多个 **远程代码执行（RCE）**，攻击者可诱导用户打开恶意 PDF 文件在目标系统上执行任意代码
- **攻击向量**：恶意 PDF 文档（通过邮件、网页下载等分发）
- **CVSS 评分**：文章未披露，但定性为“严重/高危”
- **补丁发布时间**：2020 年 1 月至公告发布前

## 影响规模

- **免费用户**：> 5 亿（Foxit Reader 免费版）
- **企业级授权**：Amazon、Google、Microsoft 等大厂采用福昕技术，供应链攻击面进一步放大
- **部署场景**：桌面端 PDF 阅读、表单签名、文档转换、企业文档工作流

## 缓解与修复建议

1. **立即升级**：前往福昕官网下载最新版 Foxit Reader / PhantomPDF（版本号高于 9.7.1.29511）。
2. **启用自动更新**：在应用内开启自动检查更新，确保后续补丁及时部署。
3. **网络层防护**：邮件网关、Web 代理部署恶意 PDF 检测规则；阻断已知利用样本 IOC。
4. **最小权限原则**：避免以管理员权限运行 PDF 阅读器；结合应用白名单、EDR 监控异常子进程生成。

## 同期安全快讯（归档文章其它板块）

本归档文章为「快报」栏目，除 Foxit 漏洞外还汇总了以下 2020 年早期安全事件：

1. **Anubis 银行木马制作站曝光**  
   360 安全大脑披露 Anubis 移动银行木马家族最新动态：2020 年 1 月起捕获 6000+ 样本，伪装 300+ 全球金融机构；背后 “黑窝点” 网站大幅降低制作门槛。

2. **iOS / iPadOS Mail 零日漏洞在野利用**  
   ZecOps 发现 MobileMail / Maild 进程两枚零日（可追溯至 iOS 6），攻击者发送特制邮件即可零交互 RCE。详见 [[ios-mail-zero-day-vulnerability-2020]]。

3. **法国隐私监管与 COVID-19 接触者追踪博弈**  
   法国政府要求 Apple 放宽后台蓝牙限制以部署自研追踪 App，Apple 未松口；GDPR 罚单背景下科技巨头合作意愿下降。

4. **Chrome 紧急修复 CVE-2020-6457**  
   Google 发布紧急补丁修复 Use-After-Free 型 RCE，影响 Win/macOS/Linux 约 20 亿用户；Sophos 研究员上报，细节暂未公开。

5. **Google 披露 COVID-19 主题大规模钓鱼活动**  
   日均拦截 1800 万恶意邮件 + 2.4 亿疫情相关垃圾邮件；10+ APT 组织利用疫情诱饵实施间谍活动，含针对美政府雇员的 “免费快餐” 定向钓鱼。

6. **CTV 广告欺诈操作 “Icebucket”**  
   White Ops 监测到联网电视广告欺诈峰值占 CTV 流量 28%，模拟 200 万用户、伪造 300+ 发布商、1000+ UA、200 万欺骗 IP（99% 美国）、1700 个 SSAI 服务器 IP。

7. **Paay 支付处理商信用卡数据库裸奔近三周**  
   纽约 Paay 公司数据库无密码暴露，含 2019 年 9 月起日志，明文信用卡号、有效期、金额；年内第三起支付商数据泄露。

## 交叉引用

- [[ios-mail-zero-day-vulnerability-2020]] — iOS Mail 零日漏洞技术细节与在野利用分析
- [[360-browser-rce-vulnerabilities-2016]] — 同类浏览器/客户端 RCE 历史案例（360 安全浏览器 2016）
- [[apple-imageio-zero-click-vulnerability-2020]] — Apple Image I/O 零交互漏洞对比参考

## 参考与致谢

- 原文链接：`http://mp.weixin.qq.com/s?__biz=MzA4MTg0MDQ4Nw==&mid=2247489430&idx=2&sn=466f137d4f4db4e20d48a4a43336d21d...`
- 福昕官方安全公告（建议检索 `Foxit Security Bulletin 2020` 获取完整 CVE 列表）
- 360 安全大脑《深度揭露 Anubis 移动银行木马》报告
- ZecOps 技术博客、Google Threat Analysis Group 报告、White Ops 博客、TechCrunch 报道

## 来源

- [360数字安全-202001-202009_202](../sources/360数字安全-202001-202009_202.md)
