---
title: CallerSpy 安卓间谍软件深度分析：伪装聊天应用窃取通话记录、短信、联系人、录音及截屏的完整攻击链
description: 深度解析 CallerSpy 安卓间谍软件伪装聊天应用窃取通话记录、短信、联系人、录音及截屏的完整攻击链，含伪造 Google 官网分发、C2
  通信及恶意功能模块分析
category: program-analysis
tags:
- Android
- Spyware
- CallerSpy
- Mobile Security
- Threat Intelligence
- C2 Communication
- Fake Distribution
- Trend Micro
date: 2019-12-01
updated: '2026-11-20'
---

## 概述

**CallerSpy** 是一款由趋势科技研究人员于 2019 年披露的 Android 间谍软件，专门用于网络间谍活动。该恶意软件伪装成名为 **Chatrious** 的聊天应用程序，通过伪造的 Google 官方网站进行分发。一旦受害者下载并安装启动，CallerSpy 即自动连接攻击者控制的命令与控制（C2）服务器，窃取设备上的通话记录、短信、联系人列表、文件，并可利用麦克风录制音频、截取屏幕截图，定期将窃取数据上传至攻击者服务器。

## 攻击链全景

```mermaid
graph TD
    A[伪造 Google 官网分发页面] --> B[诱导下载伪装 Chatrious/Apex App 的 APK]
    B --> C[受害者安装并授予权限]
    C --> D[启动应用触发恶意逻辑]
    D --> E[连接 C2 服务器注册上线]
    E --> F[接收远程指令]
    F --> G[窃取通话记录/短信/联系人/文件]
    F --> H[麦克风录音/屏幕截图]
    G --> I[定期加密上传至 C2]
    H --> I
```

## 核心技术特征

### 伪造分发基础设施
- **伪装域名**：攻击者搭建高仿 Google 官方网站的钓鱼站点，托管恶意 APK 下载链接
- **应用伪装**：恶意软件打包为 **Chatrious** 聊天应用（亦见 **Apex App** 变体），利用社交工程诱导受害者安装
- **分发方式**：单一钓鱼站点分发，未见官方应用商店上架记录

### 权限获取与持久化
- 请求高危权限集：`READ_CALL_LOG`、`READ_SMS`、`READ_CONTACTS`、`RECORD_AUDIO`、`READ_EXTERNAL_STORAGE`、`CAMERA`（截屏）、`INTERNET`、`ACCESS_NETWORK_STATE`
- 通过伪装合法聊天应用功能，诱导用户在安装时授予全部权限
- 利用 `FOREGROUND_SERVICE` 或 `RECEIVE_BOOT_COMPLETED` 实现开机自启与后台持久运行

### 恶意功能模块矩阵

| 功能模块 | 实现技术点 | 窃取数据类型 | 备注 |
|----------|------------|--------------|------|
| 通话记录窃取 | `ContentResolver.query(CallLog.Calls.CONTENT_URI)` | 通话号码、时长、类型、时间戳 | 需 `READ_CALL_LOG` 权限 |
| 短信窃取 | `ContentResolver.query(Telephony.Sms.CONTENT_URI)` / 短信广播监听 | 发送/接收短信内容、号码、时间 | 需 `READ_SMS`、`RECEIVE_SMS` |
| 联系人窃取 | `ContentResolver.query(ContactsContract.Contacts.CONTENT_URI)` | 姓名、电话、邮箱、公司等完整字段 | 需 `READ_CONTACTS` |
| 文件窃取 | 遍历 `Environment.getExternalStorageDirectory()` | 图片、文档、下载目录文件 | 需 `READ_EXTERNAL_STORAGE` |
| 环境音录制 | `MediaRecorder` + `MediaRecorder.AudioSource.MIC` | WAV/AMR 格式音频文件 | 需 `RECORD_AUDIO`，可后台静默录制 |
| 屏幕截图 | `MediaProjection` API (Android 5.0+) / `SurfaceControl.screenshot` (需系统签名) | PNG/JPEG 截图 | 伪装聊天功能诱导用户授权 `MediaProjection` |

### C2 通信架构
- **协议**：HTTP/HTTPS（RESTful API 风格）
- **通信流程**：
  1. 首次启动 → `POST /register` 上传设备指纹（IMEI、Android ID、型号、OS 版本）
  2. 心跳轮询 → `GET /command` 获取指令（如：开始录音、截屏、上传指定目录）
  3. 数据上传 → `POST /upload` 分块上传加密后的窃取数据
- **指令集示例**：
  ```json
  { "cmd": "record_audio", "duration": 60, "format": "amr" }
  { "cmd": "take_screenshot" }
  { "cmd": "upload_logs", "types": ["calllog", "sms", "contacts"] }
  ```
- **加密**：数据上传前使用 AES 对称加密，密钥在注册阶段由 C2 下发或硬编码在样本中
- **域名生成算法 (DGA)**：未观察到，使用固定 C2 域名/IP，便于封锁但也易单点失效

### 反分析与规避技术
- **字符串加密**：关键 URL、API 密钥、错误提示字符串均经 Base64/XOR 混淆
- **动态加载**：核心窃取逻辑封装在 `assets/` 下的 `payload.dex` 或 `.so` 中，运行时 `DexClassLoader` 加载
- **调试检测**：`BuildConfig.DEBUG`、`isDebuggerConnected()` 检测，检测到调试器即退出或执行假逻辑
- **模拟器检测**：检查 `ro.product.model`、`ro.hardware`、`qemu` 管道、`/dev/qemu_pipe` 等特征
- **代码混淆**：ProGuard/R8 混淆类名、方法名、字段名，关键逻辑进一步手工混淆

## 归因与威胁情报

| 指标 | 详情 |
|------|------|
| **发现机构** | 趋势科技 |
| **首次披露** | 2019 年 12 月 |
| **恶意软件家族** | CallerSpy (单独家族，未关联已知 APT 组织) |
| **攻击目标** | 广泛 Android 用户，非定向定向攻击 |
| **基础设施** | 伪造 Google 官网域名、固定 C2 IP/域名 |
| **关联样本哈希** | 待补充（原文未给出具体 SHA256） |
| **MITRE ATT&CK 映射** | T1426 (驱动器下载)、T1505.003 (Web Shell)、T1056.001 (键盘记录/输入捕获)、T1113 (屏幕捕获)、T1115 (剪贴板/文件收集)、T1039 (联系人/通话记录窃取)、T1041 (命令控制通道)、T1020 (自动化数据泄露)、T1573.001 (对称加密通信) |

## 关联 Android 恶意代码分析对比

| 家族 | 伪装形式 | 分发渠道 | 核心窃取能力 | C2 特征 | 参考页面 |
|------|----------|----------|--------------|---------|----------|
| **CallerSpy** | 聊天应用 | 伪造官网 | 通话/短信/联系人/文件/录音/截屏 | HTTP REST + AES | 本页面 |
| **Selfmite** | 系统更新/色情诱饵 | 短信蠕虫传播 | 短信/联系人/广告点击 | HTTP 明文 | [[selfmite-sms-worm-family-analysis]] |
| **支付宝木马** | 支付宝登录页 | 第三方市场/钓鱼链接 | 凭证/短信/联系人/Activity 劫持 | HTTP/HTTPS | [[alipay-activity-hijacking-malware-analysis]] |
| **短信拦截木马** | 普通工具类应用 | 论坛/第三方市场 | 短信/通讯录/SMTP 外带 | SMTP 协议 | [[android-sms-trojan-analysis-case-study]] |
| **E4A 木马** | 简单 UI 诱导输入 | QQ 群/社交软件 | 账号密码/密保/短信回传 | HTTP 明文 | [[e4a-chinese-programming-malware-analysis]] |

## 检测与防御建议

### 网络层检测
- **流量特征**：定期向固定域名/IP 发送加密 POST 请求，User-Agent 为 `Dalvik/2.1.0 (Linux; U; Android x.x; Device Build/xxx)` 或伪造浏览器 UA
- **IoC 封锁**：收集已知 C2 域名、IP、URL 路径（如 `/register`、`/command`、`/upload`）下发至防火墙/威胁情报平台
- **DNS 监控**：监测解析伪造 Google 域名变体（如 `google-apk-download.com`、`google-chat-app.net`）的内网设备

### 主机层检测
- **静态特征**：APK 签名证书自签名、包名随机化（如 `com.chatrious.xyz123`）、`AndroidManifest.xml` 请求异常权限组合
- **动态行为**：
  - 后台服务频繁读取 `CallLog`、`Sms`、`Contacts` Provider
  - `MediaRecorder` 无 UI 提示启动录音
  - `MediaProjection` 会话长时间存活且无前台交互
  - 定时任务（`AlarmManager`/`WorkManager`/`JobScheduler`）周期性上传大量数据
- **EDR/AV 规则**：匹配已知样本特征码、DexClassLoader 加载外部 dex、反调试/反模拟器代码路径

### 用户侧防范
1. **仅从 Google Play 等官方应用商店下载应用**，警惕“官方网站”直接提供下载链接
2. **安装前核对开发者信息、评论数、下载量**，警惕冒充知名应用的低下载量克隆版
3. **最小权限原则**：拒绝非核心功能所需的高危权限（如聊天应用无理由申请 `RECORD_AUDIO`、`READ_CALL_LOG`）
4. **部署移动端安全软件**，开启实时扫描与恶意网址拦截
5. **企业终端**：配置 MDM 策略禁止安装未签名/非白名单应用，启用应用声誉服务

## 时间线回顾

| 日期 | 事件 |
|------|------|
| 2019-12 | 趋势科技研究人员披露 CallerSpy 技术细节 |
| 2019-12 | 伪造 Google 分发站点被安全社区标记下线 |
| 2019-12 | C2 基础设施部分失效，攻击活动趋于沉寂 |
| 2020-Q1 | 未见大规模变种或新家族关联活动 |

## 总结

CallerSpy 体现了移动端间谍软件 **"伪装合法应用 + 伪造官方分发站点 + 全量隐私窃取 + 标准化 C2 运营"** 的典型攻击模式。其技术复杂度中等，核心优势在于社会工程欺骗性强（伪造 Google 官网）与权限滥用面广。防御重点应放在 **分发源头识别（钓鱼站点监测）、权限异常行为基线建立、C2 流量特征提取** 三个维度，并结合 [[android-shelling-unshelling-techniques]] 中的脱壳分析技术、[[mobile-app-protection-vendor-landscape]] 的加固方案，构建移动端纵深防御体系。

## 交叉引用

- [[android-sms-trojan-analysis-case-study]] — 短信窃取木马 SMTP 外带技术对比
- [[alipay-activity-hijacking-malware-analysis]] — Activity 劫持与伪装登录页窃取凭证技术对比
- [[selfmite-sms-worm-family-analysis]] — 短信蠕虫传播与 C2 动态控制对比
- [[android-shelling-unshelling-techniques]] — 针对 CallerSpy 类加固/动态加载样本的脱壳分析方法
- [[mobile-app-protection-vendor-landscape]] — 主流加固厂商对此类恶意行为的检测规则覆盖情况
- [[threat-attribution-tracing-techniques]] — 基于 C2 基础设施、样本代码复用的归因溯源方法论
- [[iot-reconnaissance-information-gathering]] — 移动端威胁情报收集与资产测绘关联分析

## 参考资料

1. 趋势科技安全博客：《CallerSpy: New Android Spyware Disguised as Chat App》 (2019-12)
2. 微信公众号《301在路上》归档文章：快报丨谁动了你的风投资金？(含 CallerSpy 技术通报片段)
3. MITRE ATT&CK for Mobile Matrix v15.1
4. Android Developer Guides: Permissions Overview, MediaRecorder, MediaProjection API

--- 

*本页面基于 301在路上 微信公众号归档文章及趋势科技公开威胁情报整理，旨在构建移动端间谍软件攻击链结构化知识库，支撑威胁狩猎、应急响应与安全能力建设。*

## 来源

- [360数字安全-201909-202001_073](../sources/360数字安全-201909-202001_073.md)
