---
title: Cycript iOS 运行时分析与动态修改实战
description: 系统梳理 Cycript 在 iOS 运行时分析与动态修改中的核心技术，涵盖 UDID 伪造、锁屏密码绕过、应用界面颜色修改等实战技巧，包含安装版本兼容性说明、消息转发机制利用及实战命令演示。
category: program-analysis
tags:
- Cycript
- iOS
- 运行时分析
- 动态修改
- UDID伪造
- 锁屏绕过
- Method Swizzling
- 逆向工程
- 移动安全
- 360 SRC
date: '2014-10-10'
updated: '2026-11-20'
---

## 概述

Cycript 是一个融合了 Objective-C 与 JavaScript 语法的混合解释器，能够附加到正在运行的 iOS 进程中，利用 Objective-C Runtime 的消息转发机制（`objc_msgSend`）实现对应用程序的动态分析与修改。相比传统的动态库注入（`DYLD_INSERT_LIBRARIES`），Cycript 无需重新签名或重启应用，即可在运行时完成类枚举、方法替换、实例变量读写、任意方法调用等操作，是 iOS 逆向分析与动态调试的利器。

> **核心优势**：  
> - Hook 运行中进程，枚举类、方法、实例变量  
> - 运行时修改实例变量值  
> - 执行 Method Swizzling 替换方法实现  
> - 调用应用中未显式暴露的私有方法  
> - 混合编写 Objective-C 与 JavaScript 代码

## 环境准备与版本兼容性

### 安装途径
- 官方下载：`http://www.cycript.org/debs/`
- Cydia 搜索安装 `cycript`（推荐）

### 版本坑点记录
| iOS 版本 | 架构 | 可用版本 | 说明 |
|----------|------|----------|------|
| iOS 6.x  | armv7 | 0.9.501+ | 完整功能正常 |
| iOS 7.x  | arm64 | **0.9.458** | 0.9.501 会 Segmentation Fault，功能受限但可用 |
| iOS 7.x  | armv7 | 0.9.501+ | 正常 |

> **实测建议**：iOS 7 arm64 设备强制降级安装 `cycript_0.9.458_iphoneos-arm.deb`，避免段错误。若遇 MobileSubstrate 异常，重越狱可恢复完整功能。

## 实战一：UDID 伪造（`UIDevice` 类演示）

### 原理
利用 `UIDevice.messages['uniqueIdentifier']` 替换实例方法实现，拦截 `-[UIDevice uniqueIdentifier]` 消息发送，返回自定义字符串。

### 操作步骤
```bash
# 1. 附加目标进程（PID 或进程名均可）
maxde-iPhone:~ root# cycript -p 1301

# 2. 获取原始 UDID
cy# [[UIDevice currentDevice] uniqueIdentifier];
@"95ddb8d74eb3a4f9c5e6ff1cc03437a5f46f2416"

# 3. 替换 uniqueIdentifier 方法实现
cy# UIDevice.messages['uniqueIdentifier'] = function(){ return @"DQ430"; }
function () {returnInstance.box("DQ430");}

# 4. 验证伪造结果
cy# [[UIDevice currentDevice] uniqueIdentifier];
@"DQ430"
```

### 关键点
- `cycript -p <PID|Name>` 附加进程
- `Class.messages['selector'] = function(...) { ... }` 实现 Method Swizzling
- 修改**仅在当前 Cycript 会话生效**，退出后失效
- `uniqueIdentifier` 在 iOS 5+ 已废弃，实战中常改为 hook `identifierForVendor` 或广告标识符 `advertisingIdentifier`

## 实战二：锁屏密码绕过（iOS 6.1.3 SpringBoard）

### 背景
早期公开方案尝试 Hook `SBAwayController` 的 `isPasswordProtected` 方法，但在 iOS 6 中该方法不存在（`class-dump-z` 导出头文件无此 selector），导致 `unrecognized selector` 错误。

### 正确攻击面
通过关键字 `pass` 搜索发现真实解锁入口：
```objc
- (void)unlockWithSound:(BOOL)arg1 bypassPinLock:(BOOL)arg2;
```
- `arg1`：是否播放解锁音效
- `arg2`：是否跳过 PIN 校验（核心参数）

### 实战命令
```bash
Testing-teki-iPhone:~ root# cycript -p 4427
cy# [SBAwayController.sharedAwayController unlockWithSound:1 bypassPinLock:1]
```

### 限制条件
- **前提**：设备上至少有一个 App 处于打开状态（非纯锁屏界面）
- 仅绕过 PIN，不修改 Keychain 或持久化凭据
- 重启/锁屏后失效，属于运行时临时绕过

## 实战三：应用界面颜色动态修改

### 场景
对任意 App 的任意 `UIViewController` 视图层级进行实时 UI 篡改（如修改背景色、隐藏控件、注入自定义 View）。

### 实战演示（某金融 App）
```bash
maxde-iPhone:~ root# cycript -p 1987

# 1. 获取应用单例与关键窗口
cy# var app = [UIApplication sharedApplication]
@" <DFApplication:0x16e62710>"

cy# app.delegate
@" <DFClientDelegate:0x16e67600>"

cy# var keyWindow = app.keyWindow
@" <UIWindow:0x16eb2c30; frame=(0 0; 320 568); ...>"

# 2. 遍历视图控制器栈
cy# var rootController = keyWindow.rootViewController
@" <DFNavigationController:0x16e91ba0>"

cy# var visibleController = rootController.visibleViewController
@" <SCLoginMobileUserViewController:0x16ee0240>"

cy# visibleController.childViewControllers
@"[ <HPHomeWidgetGroup:0x16dbd530>, <ADWRootViewController:0x16ddb8f0>,
    <ALPAssetsRootViewController:0x16ddf160>, <SWSecurityWidgetGroup:0x16eee920> ]"

# 3. 通过地址实例化目标控制器并修改属性
cy# var assetsController = newInstance(0x16ddf160)
@" <ALPAssetsRootViewController:0x16ddf160>"

cy# assetsController.view.backgroundColor = [UIColor greenColor]
@"UIDeviceRGBColorSpace 0 0 1 1"

cy# var assetsController2 = newInstance(0x16ddb8f0)
@" <ADWRootViewController:0x16ddb8f0>"

cy# assetsController2.view.backgroundColor = [UIColor blueColor]
@"UIDeviceRGBColorSpace 0 0 1 1"
```

### 关键 API 速查
| API | 作用 |
|-----|------|
| `[UIApplication sharedApplication]` | 获取应用单例 |
| `app.keyWindow` | 获取主窗口 |
| `window.rootViewController` | 根视图控制器 |
| `vc.visibleViewController` | 当前可见控制器（导航/Tab 场景） |
| `vc.childViewControllers` | 子控制器数组 |
| `newInstance(address)` | 由对象地址构造 Cycript 对象引用 |
| `view.backgroundColor = [UIColor xxxColor]` | 修改背景色 |
| `view.hidden = YES` | 隐藏视图 |
| `view.alpha = 0.5` | 透明度调整 |

## 进阶技巧与扩展

### 任意方法调用与私有 API 探测
```cycript
# 调用私有方法（如触发隐藏功能）
[someInstance performSelector:@selector(_hiddenMethod:) withObject:arg];

# 枚举类所有方法
cy# var methods = []
cy# var cls = [UIView class]
cy# while (cls) { methods = methods.concat(cls.instanceMethods()); cls = cls.superclass }
cy# methods
```

### 实例变量读写
```cycript
# 获取 ivar 值
cy# var obj = newInstance(0x12345678)
cy# obj->_someIvar  # 直接访问

# 修改 ivar
cy# obj->_someIvar = @"new value"
```

### 结合 `class-dump` / `class-dump-z` 离线分析
- 先在 Mac 上对脱壳后的二进制导出头文件：`class-dump -H binary -o headers/`
- 定位关键类、方法、协议、属性名称
- 再在设备上用 Cycript 精准 Hook

### 持久化方案对比
| 方案 | 原理 | 优点 | 缺点 |
|------|------|------|------|
| **Cycript 交互式** | Runtime 消息转发 | 即时、灵活、无需重签 | 会话结束失效、需手工操作 |
| **Tweak (Theos/Logos)** | MobileSubstrate 注入 dylib | 开机自动、持久化 | 需越狱、签名、重启生效 |
| **Frida + JS** | 注入引擎 + RPC | 跨平台、脚本化、远程调试 | 学习曲线稍陡、需 frida-server |
| **IDA Pro / Hopper 静态改写** | 修改二进制指令 | 彻底、无运行时依赖 | 破坏签名、需重签、静态分析难度大 |

## 常见问题排查

| 现象 | 可能原因 | 解决建议 |
|------|----------|----------|
| `Segmentation fault` | 版本不匹配（iOS 7 arm64 用 0.9.501） | 强制安装 0.9.458 |
| `unrecognized selector` | 方法名拼写错误、iOS 版本差异、类名错误 | `class-dump` 确认 selector、尝试父类方法 |
| `cycript -p` 找不到进程 | 进程名大小写、未运行、权限不足 | `ps -e` 确认 PID、用 `root` 运行 |
| 修改 UI 无视觉变化 | 视图层级覆盖、自动布局约束冲突、需 `setNeedsDisplay` | 修改 `window` 层级、调用 `[view setNeedsLayout]` |
| Hook 系统框架类无效 | 系统库已优化、消息转发路径不同 | 改 Hook 应用层子类或分类方法 |

## 交叉引用与延伸阅读

- [[mobile-app-protection-vendor-landscape]] — 移动应用加固厂商格局，了解对抗动态分析的主流方案
- [[android-shelling-unshelling-techniques]] — Android 端对应的加固/脱壳与动态分析技术栈对比
- [[ios-security-fundamentals]] — iOS 安全基础架构（如有该页面）
- [[reverse-engineering-beginner-learning-path]] — 逆向工程入门路线，包含 iOS/Mac 方向
- [[frida-dynamic-instrumentation-guide]] — Frida 动态插桩框架用法（如有该页面）
- [[theos-tweak-development]] — Theos/Logos Tweak 开发持久化注入方案（如有该页面）

## 总结

Cycript 凭借 **Objective-C + JavaScript 混合语法** 与 **Runtime 消息转发** 机制，为 iOS 动态分析提供了极低门槛、高灵活性的交互式环境。本文实战演示的三大场景——**UDID 伪造、锁屏绕过、UI 篡改**——覆盖了从数据窃取、认证绕过到界面劫持的典型攻击面。实战中需注意：

1. **版本兼容性**是首要坑点，iOS 7 arm64 必须降级到 0.9.458  
2. **方法签名随系统版本变化**，务必配合 `class-dump` 离线确认 selector  
3. **修改仅在会话内生效**，持久化需转向 Tweak/Frida 等方案  
4. **实战中多结合静态分析（IDA/Hopper）与动态调试（LLDB/Frida）**，形成完整攻击链

> **合规提示**：本文技术仅供安全研究、授权渗透测试及自我防护学习使用，严禁用于非法侵入、隐私窃取或商业破解。请遵守《网络安全法》及相关法律法规。

## 来源

- [360安全应急响应中心-201408-202303_291](../sources/360安全应急响应中心-201408-202303_291.md)
