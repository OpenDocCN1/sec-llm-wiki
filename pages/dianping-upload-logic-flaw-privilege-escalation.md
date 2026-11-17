---
title: 大众点评上传功能逻辑缺陷导致越权替换图片漏洞复盘
description: 复盘 2013 年大众点评上传功能逻辑缺陷导致越权替换图片的历史漏洞案例，白帽子小川发现并负责任披露
category: program-analysis
tags:
- 大众点评
- 逻辑漏洞
- 越权访问
- 文件上传漏洞
- 负责任披露
- 白帽子
- 2013年
- 301在路上
- 乌云漏洞平台
- 安全暴漫
date: '2024-01-15'
updated: '2026-11-17'
---

## 漏洞概述

2013 年，白帽子 **小川** 在大众点评网站发现一个上传功能逻辑设计缺陷，导致攻击者可越权替换他人图片。该漏洞属于典型的 **水平越权（IDOR）** 与 **业务逻辑缺陷** 组合场景。白帽子遵循负责任披露流程，第一时间通知大众点评安全团队，厂商迅速响应修复，未造成实际用户损失。

> **历史背景**：本案例最初通过微信公众号「301在路上」以「安全暴漫」形式发布，后被收录于《[301在路上微信归档 2015-2022]([[301-zai-lushang-wechat-archive-201508-202208]])》索引页面，标注为「2013年大众点评上传逻辑越权漏洞安全暴漫案例复盘」。

## 漏洞技术细节

### 核心成因
- **功能点**：某重要业务功能的图片上传接口
- **缺陷类型**：服务端缺失 **资源归属校验**，仅校验用户登录态，未验证当前用户是否拥有目标资源的操作权限
- **攻击面**：上传/替换图片时，接口接受可控的资源标识符（如 `image_id`、`entity_id` 等），攻击者可遍历或猜测他人资源 ID，实现越权覆盖

### 攻击链构造
1. 正常用户登录，抓取合法上传/替换图片请求
2. 识别请求中可控的资源标识参数
3. 修改参数为目标受害者的资源 ID
4. 发送请求，服务端因缺失归属校验，执行替换操作
5. 受害者原有图片被恶意内容覆盖，影响运营内容展示与用户信任

### 影响范围
- 可批量遍历替换平台核心业务图片（商家相册、用户点评图、活动海报等）
- 运营内容被篡改，品牌形象受损
- 若结合存储型 XSS 或钓鱼图片，可进一步危害浏览用户

## 负责任披露时间线

| 时间节点 | 事件 |
|----------|------|
| 2013 年 | 白帽子小川发现漏洞 |
| 发现即刻 | 通过官方渠道/乌云平台提交漏洞详情 |
| 响应期内 | 大众点评安全团队确认、定级、修复上线 |
| 公开期 | 「301在路上」发布安全暴漫复盘，强调已修复无实害 |

> **关键点**：白帽子未公开利用代码、未遍历实战、未造成数据泄露，符合《网络安全法》及行业负责任披露规范。

## 同类漏洞模式与防御对策

### 通用缺陷模式
| 缺陷分类 | 典型表现 | 关联知识页 |
|----------|----------|------------|
| **水平越权（IDOR）** | 可控资源 ID 缺失归属校验 | [[xd-security-logic-vulnerability-notes-day33-36]] |
| **垂直越权** | 普通用户访问管理员接口 | [[xd-security-logic-vulnerability-notes-day33-36]] |
| **多阶段流程绕过** | 步骤跳过、参数篡改绕过中间校验 | [[logic-vulnerability-password-reset-audit]] |
| **客户端验证依赖** | 前端 JS 校验、Token 仅前端生成 | [[pikachu-target-writeup-part1-setup-brute-force]] |

### 代码审计检测清单
- [ ] 所有写入/修改/删除接口是否校验 `当前用户 ID == 资源所有者 ID`
- [ ] 资源标识符是否使用不可预测的 UUID / 加密 ID，而非自增整数
- [ ] 是否实施 **最小权限原则**：上传接口仅接受必要字段，拒绝额外参数
- [ ] 关键操作是否记录审计日志（操作者、资源 ID、前后值、时间、IP）
- [ ] 是否对上传文件进行 **内容安全扫描**（图片马、恶意脚本、违规内容）

### 修复方案参考
```java
// 伪代码示例：资源归属校验
@PostMapping("/api/image/replace")
public Result replaceImage(@RequestParam Long imageId, @RequestParam MultipartFile file) {
    Long currentUserId = getCurrentUserId();
    ImageEntity image = imageService.getById(imageId);
    
    // 核心修复：归属校验
    if (image == null || !image.getOwnerId().equals(currentUserId)) {
        return Result.error("无权限操作该资源");
    }
    
    // 后续：文件类型校验、大小限制、内容扫描、随机重命名存储
    return imageService.replaceAndScan(imageId, file);
}
```

## 交叉引用与延伸阅读

### 同系列归档索引
- [[301-zai-lushang-wechat-archive-201508-202208]] —— 301在路上微信归档总索引，含本案例收录记录
- [[white-hat-enterprise-collaboration-guide]] —— 白帽子与企业协作指南，涵盖负责任披露流程规范
- [[security-vendor-incident-response-behavior]] —— 厂商漏洞应急响应行为分析，含乌云 5 分钟极速响应正面案例

### 技术专题页
- [[xd-security-logic-vulnerability-notes-day33-36]] —— 逻辑漏洞核心类型（水平/垂直越权、IDOR、多阶段绕过、支付篡改）与检测工具链
- [[logic-vulnerability-password-reset-audit]] —— 密码重置逻辑漏洞六大缺陷模式深度解析
- [[code-audit-file-operation-vulnerabilities]] —— 代码审计视角的文件越权访问、上传、下载、删除漏洞挖掘方法论
- [[ecommerce-idor-pii-leakage-case-study]] —— 电商平台 IDOR 导致 PII 批量泄露进而精准诈骗的实战复盘
- [[api-business-logic-phone-enumeration]] —— 注册校验接口脱敏回显导致手机号枚举的业务逻辑缺陷

### 历史漏洞平台背景
- [[wooyun-2015-annual-security-report]] —— 乌云 2015 年度安全报告，记录平台统计与经典案例
- [[wooyun-zone-sql-injection-incident-response-2016]] —— 乌云社区自身 SQL 注入应急响应 5 分钟复盘
- [[bug-bounty-program-history-evolution]] —— 漏洞赏金计划从网景到国内 SRC 的演进史

## 经验总结

1. **逻辑漏洞隐蔽性强**，自动化扫描器难以覆盖，需依赖人工代码审计与业务威胁建模
2. **资源归属校验** 是防范越权的基石，应在框架层统一拦截（如 Spring AOP、Filter、MyBatis 插件），而非依赖业务开发者手动添加
3. **负责任披露** 依赖双方信任：白帽子克制利用、厂商快速响应、平台提供规范渠道
4. **历史案例复盘** 价值在于：抽象通用缺陷模式、沉淀检测清单、推动安全左移纳入 SDLC 评审清单

> **免责声明**：本页面仅供安全研究、教学复盘与防御体系建设参考，漏洞详情已脱敏处理，严禁用于未授权测试或非法用途。

## 来源

- [301在路上-201508-202208_240](../sources/301在路上-201508-202208_240.md)
