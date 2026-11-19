---
title: 360 SRC 2016 年奇酷手机 FFmpeg 任意文件读取漏洞应急响应全过程复盘
description: 记录 360 安全应急响应中心（360 SRC）2016 年 5 月 6 日处理白帽子 mango 提交的奇酷手机 FFmpeg 任意文件读取漏洞的完整应急响应链路：从漏洞接收、技术验证（readelf
  检查 .rodata 段）、根因定位（libavdemuxer.so 重命名集成旧版 FFmpeg 2.6.1）、行业影响扫描（12 万 APP 受影响 5%）、修复建议发布到白帽子奖励发放的全流程复盘。
category: ai-security
tags:
- 360 SRC
- 应急响应
- FFmpeg
- 任意文件读取
- 奇酷手机
- 漏洞复盘
- 白帽子
- 安全运营
- 2016年
date: 2016-05-06
updated: '2026-11-20'
---

## 事件概览

2016 年 5 月 6 日，360 安全应急响应中心（360 SRC）平台接收到白帽子 **mango** 提交的《奇酷手机任意文件读取》漏洞报告。经测试确认，奇酷手机受 FFmpeg 文件窃取漏洞影响，攻击者仅需发送一段恶意视频即可远程读取手机中的通讯录、短信等敏感文件，造成用户隐私泄露。360 SRC 启动应急响应流程，历时数小时完成技术验证、根因定位、业务通报、行业扫描、修复建议发布及奖励发放的完整闭环。

## 时间线复盘

### 14:23 —— 漏洞接收

- **提交者**：白帽子 mango
- **漏洞名称**：奇酷手机任意文件读取
- **核心描述**：奇酷手机受 FFmpeg 文件窃取漏洞影响，通过一段视频即可获得手机中的文件内容，包括通讯录、短信及其他敏感文件被远程盗取。

> **背景知识**：FFmpeg 是一种多媒体框架，支持解码、编码、转码、复用、解复用、流媒体、过滤器和播放几乎任何格式的多媒体文件。HLS（HTTP Live Streaming）是苹果开发的基于 HTTP 协议的流媒体通信协议，其基本原理是将视频流分成多个 TS 流文件，通过 HTTP 下载；会话开始时客户端先下载一个 M3U8 播放列表文件。

### 14:30 —— 初步验证与排查

验证同事初步判断可能为「乌龙事件」，理由如下：

1. FFmpeg SSRF 与本地文件读取漏洞早已在国外平台曝光，且去年 CTF 比赛中已被利用，官方于当年 1 月发布修复版本。
2. 手机系统本应已更新至新版本。
3. 漏洞爆发后，奇酷手机安全检测团队曾对所有手机版本逐一排查，**未发现集成 `libffmpeg.so` 文件**。

**本着严谨态度仍进行二次验证**：

- 通过对比修复补丁发现，特征字符串为 `"file,"`，在编译好的 so 文件 `.rodata` 段中可搜索到该字符串，证明为修复后版本。
- 编写扫描脚本（Python + `readelf`）遍历 `/system/lib` 与 `/system/lib64` 下所有 so 文件，检查 `.rodata` 段是否包含 `"detect bitstream"` 与 `"file,"` 特征。

```python
command = '\\.rodata'
cmd = "readelf -S %s | grep '\\s%s'" % (file_path, command)
process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE, shell=True)
ret, err = process.communicate()
rets = ret.lstrip().split(' ')
if len(rets) == 0:
    continue
r = []
for _a in rets:
    if _a != "":
        r.append(_a)
if '.rodata' not in r:
    continue
rodata_type = 0
if r[1] == '.rodata':
    rodata_type = 3
if r[2] == '.rodata':
    rodata_type = 4
if rodata_type != 0:
    with open(file_path, 'rb') as f:
        f.seek(int(r[rodata_type], 16))
        data = f.read(int(r[rodata_type+2], 16)).replace('\0', '\n')
        if 'detect bitstream' in data:
            rr = data.split('\n')
            if 'file,' in rr:
                print 'not vul'
            else:
                print 'vul'
```

**扫描结果**：手机系统**未及时更新至官方修复版本**，且仍**未查到 `libffmpeg.so` 文件**。

### 14:59 —— 与白帽子协作复现

- 请白帽子提供测试用文件包，进行再次复现排查。
- 发现**文件管理器 APK** 中打开文件夹后，文件夹内的恶意视频文件会**自动触发**，读取指定文件并回传至服务器。
- 对文件管理器 APK 分析未发现解析视频模块；调用系统功能解析视频，在系统库中也未找到 `libffmpeg.so`。
- 无奈提取 `/system/lib` 和 `/system/lib64` 所有 so 文件逐个检查。

### 根因定位：`libavdemuxer.so` 伪装集成旧版 FFmpeg

- 最终定位到 **`libavdemuxer.so`** 集成了 `libffmpeg` 视频解析功能，**并改名为 `libavdemuxer.so`**。
- 该库集成的是 **FFmpeg 2.6.1 版本**，正受该漏洞影响。
- 原文感叹：「果然**工业级代码**害死人。」

> **安全建议**：强烈建议开发人员养成良好的安全开发习惯，**规范命名**，同时**及时更新第三方代码库**。

### 漏洞定级与修复推进

- 确认该漏洞属于 **远程利用的信息泄露中危漏洞**。
- 同步反馈业务线，要求升级 `libavdemuxer.so` 所使用的 FFmpeg 版本，并通过 **OTA** 为用户推送升级。

### 修复版本参考表

| FFmpeg 版本系列 | 建议升级至 |
|----------------|------------|
| 2.8.x          | 2.8.5 或以上 |
| 2.7.x          | 2.7.5 或以上 |
| 2.6.x          | 2.6.7 或以上 |
| 2.5.x          | 2.5.10 或以上 |
| —              | 直接使用 3.0.x 版本 |

> 当时 **APPScan（http://appscan.360.cn/）** 已支持对 FFmpeg 漏洞的扫描。

## 行业影响扫描与数据洞察

应急响应未止步于自家产品，同事随即对行业安全情况进行深入分析：

- **扫描样本**：手机助手市场提供的 **124,371 款 APP**
- **受影响产品**：**6,314 款**，占总数 **5%**
- **Top 10 受影响库文件统计**：
  - 使用率最高的 `libeasemod_jni.so` 属于**环信 SDK** 所带库文件
  - `libcyberplay-core.so` 为**百度开放云播放器** Android SDK
- **关键发现**：即使使用了低版本有漏洞的 FFmpeg 库，**若 APP 业务功能未涉及 HLS 功能，不会触发漏洞逻辑**，从而规避危害。环信 SDK 即属此类情况。
- **受影响 APP 分类 Top 10**：（原文附图表，此处略）

## 白帽子奖励与 SRC 运营生态

- 按照 **[360 手机漏洞奖金计划](http://security.360.cn/News/news/id/68.html)** 向白帽子 mango 发放现金奖励。
- 360 SRC 平台聚集大量有识之士，安全能力出众且富有正义感，是捍卫亿万用户安全的重要力量。
- 相关 SRC 运营机制可参考：[[360-src-2017-reward-policy-update]]、[[360-src-white-hat-growth-plan]]、[[360-src-vulnerability-handling-standards-v1-2021]]、[[360-src-mobile-app-vulnerability-reward-upgrade]]。

## 关键技术点总结

| 环节 | 关键技术/工具 | 说明 |
|------|---------------|------|
| 漏洞触发面 | FFmpeg HLS 解析 | M3U8 播放列表引入外部 `file://` 协议导致任意文件读取 |
| 二进制特征提取 | `readelf -S` + `.rodata` 段扫描 | 通过特征字符串 `"detect bitstream"` 与 `"file,"` 判断是否为修复版本 |
| 根因溯源 | 库重命名伪装 | `libavdemuxer.so` 实为 FFmpeg 2.6.1 重命名集成，绕过常规资产清单检测 |
| 资产清单盲区 | 依赖文件名匹配 | 仅搜索 `libffmpeg.so` 会漏报重命名后的库文件 |
| 行业扫描能力 | APPScan 自动化扫描 | 覆盖 12 万+ APP，识别受影响库文件及业务触达路径 |

## 交叉引用与延伸阅读

- 360 SRC 早期漏洞奖励政策演进：[[360-src-2017-reward-policy-update]]、[[360-src-hack-glory-5-2017]]、[[360-src-quarterly-travel-reward-2017]]
- 360 IoT 安全守护计划与设备安全测试：[[360-iot-security-protection-plan]]、[[360-src-iot-security-protection-plan]]、[[360-defcon-2018-iot-challenge]]
- 360 CERT 威胁情报与应急响应体系：[[360-cert-wechat-archive-201408-202303]]、[[360-local-security-brain]]、[[360-real-combat-exercise-case-study]]
- 移动应用隐私漏洞处理标准：[[360-src-privacy-vulnerability-handling-standard-v1]]
- 白帽子社群运营与激励体系：[[360-src-white-hat-growth-plan]]、[[360-src-white-hat-satisfaction-survey-2023]]、[[white-hat-ethics-industry-trust]]

## 启示与最佳实践

1. **资产清单需深度识别**：不能仅依赖文件名/包名匹配，需引入二进制特征指纹（如 `.rodata` 段关键字符串）识别重命名/裁剪后的第三方库。
2. **第三方组件全生命周期管理**：建立 SBOM（软件物料清单），持续跟踪上游 CVE 并评估业务触达面。
3. **应急响应闭环要「快、准、全」**：
   - 快：接收到验证仅 7 分钟，根因定位 30 分钟内完成
   - 准：readelf 字节级特征校验，避免误报/漏报
   - 全：自家产品修复 + 行业扫描预警 + 修复版本对照表发布 + 白帽子奖励闭环
4. **白帽子协作是核心力量**：及时沟通索要 PoC 文件、复现环境，显著缩短定位周期。
5. **安全开发规范落地**：禁止「改名大法」规避安全扫描，第三方库升级需纳入发布门禁。

---

> **原文来源**：360 SRC 微信公众号《揭秘360SRC安全应急事件处理全过程》（2016-05-06）  
> **归档日期**：2016-05-06  
> **知识库分类**：ai-security / 应急响应 / 漏洞复盘 / SRC运营

## 来源

- [360安全应急响应中心-201408-202303_261](../sources/360安全应急响应中心-201408-202303_261.md)
