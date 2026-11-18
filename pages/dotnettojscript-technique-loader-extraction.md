---
title: DotNetToJScript 技术原理、混淆对抗与实战 .NET 加载器提取还原流程
description: 深度解析某 APT 组织利用 CVE-2017-11882 RTF 漏洞投递 DotNetToJScript 生成的混淆脚本，通过反序列化与反射在内存中加载
  .NET Loader 的完整攻击链。详细记录 Equation Native 对象提取、Shellcode 静态还原、自定义 Base64 变种解码、.NET
  加载器内存提取、C# 反序列化类型系统限制及 DynamicInvoke/反射执行机制的实战复现与对抗分析。
category: program-analysis
tags:
- DotNetToJScript
- CVE-2017-11882
- RTF漏洞
- Equation Native
- Shellcode提取
- 反序列化
- 反射执行
- .NET加载器
- 免杀对抗
- APT攻击链
- DynamicInvoke
- Base64变种
- rtfobj
- 内存加载
date: 2024-01-15
updated: '2026-11-18'
---

## 攻击链全景概述

某 APT 组织的典型攻击手法遵循如下链路：钓鱼邮件携带远程模板注入的 Word 文档 → 下载并触发 CVE-2017-11882 RTF 漏洞 → 释放 WHS 脚本（JScript/VBScript） → 脚本通过 **DotNetToJScript** 技术将 .NET 程序集转换为脚本形式 → 利用 **反序列化 + 反射** 在内存中加载并执行 .NET Loader → 后续释放后门并通过 DLL 劫持持久化。

![攻击链概览](../Images/32750d7fba9b71e562769044cf695761.png)

> 该攻击链体现了「漏洞利用 → 脚本投递 → .NET 内存加载 → 后门部署」的完整红队武器化流程，其中 DotNetToJScript 技术与混淆对抗是核心分析难点。

---

## CVE-2017-11882 RTF 漏洞动态调试与 Shellcode 静态提取

### 漏洞触发与栈回溯定位

利用 PoC 执行 `WinExec`，在该函数下断点并通过栈回溯定位关键函数地址 `0x4115A7`。单步执行至 `0x41160F` 处程序流向异常，重新断下运行至返回，观察到控制流劫持路径：`0x00402114` → `0x0018F05C`（栈上 Shellcode 地址）。

![栈回溯定位关键函数](../Images/acf8ab5cfee07c374cf98134d8e80704.png)
![控制流劫持路径](../Images/31d97996fd13434c8ea872d0d45e5362.png)

栈上 Shellcode 实际完成：解析 `cmd` 命令字符串地址 → 调用 `WinExec` → 调用 `ExitProcess`。

![Shellcode 核心逻辑](../Images/8f94dba8e623ad01cd03ead5d016d897.png)

### 漏洞指令定位与 Equation Native 对象提取

在返回地址下内存写入断点，最终定位到 `rep movsd` 指令块。断下时 `ESI` 指向的内存即为 Shellcode 数据。

![漏洞指令块](../Images/2de5354f7d08ce0e32684a971d0fe019.png)
![ESI 对应内存数据](../Images/035a10615a8051fe5cd236ef56e69ddc.png)

使用 `rtfobj` 工具提取文档中的 **Equation Native** 对象：

```bash
rtfobj.py sample.rtf
```

![rtfobj 提取 Equation Native](../Images/e223310cfec62fa6c11ea61706522766.png)

将提取的 `.bin` 文件用 WinHex 打开，定位 Equation Native 部分，该数据段与栈上 Shellcode 完全一致。**此法可避免动态调试直接静态提取 Shellcode**。

![Equation Native 数据段](../Images/c4376a19941bbea25cca5db60ca38522.png)

### PoC 构造原理复盘

结合生成 PoC 的 Python 脚本可清晰理解漏洞利用结构：通过构造恶意 RTF，利用 `Equation Native` 对象在内存中布置 Shellcode，并通过栈溢出劫持控制流执行。

![PoC 生成脚本片段1](../Images/9758e7aae8ea45379dfb7c2921eda9eb.png)
![PoC 生成脚本片段2](../Images/fff618b13835db3af5012b8ecaf91639.png)

> 相关技术详情可参考 [[cve-2017-11882-rtf-exploitation-shellcode-extraction]] 页面的完整复现流程。

---

## DotNetToJScript 技术原理与混淆对抗

### 技术本质

**DotNetToJScript** 是将 .NET 程序集（Assembly）序列化并嵌入 JScript/VBScript（WSH）中的技术，利用 `System.Runtime.Serialization.Formatters.Binary.BinaryFormatter` 反序列化还原对象图，再通过反射调用入口方法实现 .NET 代码在脚本宿主（`wscript.exe`/`cscript.exe`）中的执行。

> 项目地址：https://github.com/tyranid/DotNetToJScript

### 实战混淆特征

该组织生成的脚本为规避杀软检测，实施了如下混淆：

1. **字符串拆分与拼接**：关键类名、方法名、命名空间被拆分为多段字符串变量，运行时拼接。
2. **自定义 Base64 变种编码**：.NET 程序集字节流不使用标准 Base64，而是采用自定义字符表的编码算法（类似 Base64 但字符映射表被打乱）。
3. **无效代码插入**：插入大量无关赋值、循环、条件判断干扰静态分析。

![混淆脚本片段1](../Images/205bc0d9dfdb79c085d49563a0ae6184.png)
![混淆脚本片段2](../Images/0d6203436e17651300f0164c3a68fa5e.png)

> DotNetToJScript 特征明显（`BinaryFormatter`、`Deserialize`、`DynamicInvoke`、`CreateInstance` 等关键字），免杀效果有限，易被特征匹配与行为监控捕获。

---

## 实战：从混淆脚本还原 .NET 加载器

### 步骤 1：浏览器控制台解密第一层混淆

将脚本核心解密函数复制至浏览器开发者工具控制台执行，获得中间解码结果。

![浏览器解密第一层](../Images/42254ce0cd01eef7bca5c41f26e127ff.png)

### 步骤 2：WinHex 标准 Base64 解码

将上一步输出的字符串在 WinHex 中以 Base64 解码，得到二进制数据块。

![WinHex Base64 解码](../Images/dceee93d0437068e08f42092d5926dc7.png)

### 步骤 3：定位 MZ 头并提取 PE 文件

在解码数据中搜索 `MZ` 头（`4D 5A`），从该偏移至文件尾另存为 `.exe`/`.dll`，即可得到原始 .NET 加载器。

![定位 MZ 头并提取](../Images/02799235bf6bc716e146fd138291263e.png)
![提取的 .NET 加载器](../Images/e35ec17fc7bb319be3591344c9316990.png)

### 步骤 4：加载器功能确认

使用 dnSpy/ILSpy 反编译提取的加载器，确认其核心功能：内存加载后续 Payload、反射执行、进程注入等。

![加载器功能概览](../Images/a0d868ff53b3ff6ac11a60e2a36525b0.png)

> 该提取流程适用于所有基于 DotNetToJScript 生成的混淆脚本，核心在于 **识别自定义编码算法 → 还原为标准 Base64 → 提取 PE**。

---

## 核心执行机制：反序列化 + 反射 + DynamicInvoke

### Payload 结构分析

脚本中核心 Payload 为一长字符串，经自定义解码算法还原后，通过 `base64ToStream` 获得 `MemoryStream` 对象，再经 `BinaryFormatter.Deserialize` 反序列化得到对象图。

![Payload 结构](../Images/a2e014ff00279ee9dd8bd0e5bfde324b.png)

### 自定义 Base64 变种解码算法

该组织未使用标准 Base64，而是实现一套自定义字符映射表的编解码逻辑，目的对抗特征匹配。算法本质为 **6-bit 分组查表**，仅字符表顺序被打乱。

![自定义解码算法](../Images/16a3309bfaf39285e9377df83101556b.png)

### 反序列化 → MemoryStream → 反射执行链

```text
自定义解码 → base64ToStream(MemoryStream) 
  → BinaryFormatter.Deserialize(Obj) 
  → DynamicInvoke / CreateInstance 创建关键对象 
  → 调用对象方法执行 Shellcode
```

![执行链关键代码](../Images/32589396247cc928a361a895d130fca9.png)
![base64ToStream 实现](../Images/5975448ce1868c271c4b3df13eef1f3b.png)
![MemoryStream 获取](../Images/b8d286549f3115f47a88d7ef98f76e5f.png)

> 此处 `DynamicInvoke` 与 `CreateInstance` 是绕过 C# 静态类型系统限制的关键（见下节）。

---

## 深度剖析：为何 C# 不能像 Python/PHP 那样在反序列化时直接执行代码？

### Python `__reduce__` / PHP `__wakeup` 机制

动态语言的反序列化机制允许在对象还原过程中执行任意代码：

```python
import pickle, base64, os

shellcode = """...执行 Shellcode 的 Python 代码..."""

class A:
    def __reduce__(self):
        return (exec, (shellcode,))

ret = pickle.dumps(A())
print(base64.b64encode(ret))
```

反序列化时 `pickle` 直接调用 `exec` 执行代码，**无需类型定义存在于当前上下文**。

### C# 静态类型系统的限制

C# `BinaryFormatter` 反序列化**仅还原对象字段**，**不调用构造函数**，也不自动执行方法。若要在反序列化时执行代码，必须依赖 `[OnDeserialized]` 等回调特性，**但前提是当前程序集中已定义该类型**。

```csharp
[Serializable]
public class EvilObj {
    [OnDeserialized]
    internal void OnDeserializedMethod(StreamingContext ctx) {
        // 此处执行 Shellcode
        // VirtualAlloc + RtlMoveMemory + CreateThread ...
    }
}
```

**问题**：若攻击者不希望在投递脚本中包含 `EvilObj` 类定义（免杀），反序列化时会因 **找不到类型** 而抛出 `SerializationException`。C# 要求 **类型身份由「程序集全名 + 类型全名」唯一确定**，无法像动态语言那样仅凭类名字符串实例化。

### 组织的解决方案：类库 + DynamicInvoke/反射

1. 将执行 Shellcode 的逻辑编译为独立 **类库（DLL）**，通过 DotNetToJScript 序列化嵌入脚本。
2. 脚本反序列化得到 `Assembly`/`Type` 对象。
3. 使用 `DynamicInvoke` 调用 `Assembly.Load`、`Type.GetMethod`、`MethodInfo.Invoke` 等反射 API，**在运行时动态解析并执行**，完全绕过编译期类型检查。

> 这是 .NET 内存加载器通用的「反序列化拿到类库对象 → 反射执行」模式，亦是 [[inceptor-av-edr-evasion-framework]]、[[aceldr-technical-analysis]] 等框架采用的核心思路（sRDI/Donut/pe2shc 均属此类）。

---

## 关键技术点总结与对抗建议

| 技术环节 | 核心要点 | 检测/对抗建议 |
|----------|----------|---------------|
| **CVE-2017-11882** | Equation Native 对象承载 Shellcode，`rep movsd` 拷贝至栈并劫持控制流 | 禁用 `eqnedt32.exe`、部署补丁、EDR 监控 `WinExec`/`CreateProcess` 异常调用链 |
| **rtfobj 静态提取** | 无需动态调试即可从 RTF 提取 Shellcode | 沙箱/网关集成 `rtfobj` 自动化提取与 YARA 匹配 |
| **DotNetToJScript** | `BinaryFormatter` + 反射在 WSH 宿主执行 .NET | 监控 `wscript.exe`/`cscript.exe` 加载 `mscorlib.dll`、调用 `Deserialize`、`DynamicInvoke` |
| **自定义 Base64 变种** | 字符表打乱对抗标准 Base64 特征 | 通用解码器：识别 6-bit 分组查表模式，自动还原字符表 |
| **.NET Loader 提取** | MZ 头定位 + PE 截取 → dnSpy 静态分析 | 网关/EDR 对脚本中长 Base64 字符串做 PE 头特征扫描 |
| **反序列化 + 反射执行** | `Deserialize` → `DynamicInvoke`/`CreateInstance` → `MethodInfo.Invoke` | AMSI/ETW 监控 `Assembly.Load`、`MethodInfo.Invoke`、敏感 API (`VirtualAlloc`/`CreateThread`) 调用栈 |
| **C# 类型系统限制** | 无类型定义无法直接反序列化执行代码 | 理解此限制有助于设计「无类库依赖」的免杀 Loader（如 Donut/sRDI 直接加载 Shellcode） |

---

## 交叉引用与延伸阅读

- [[cve-2017-11882-rtf-exploitation-shellcode-extraction]] — CVE-2017-11882 RTF 漏洞完整复现、Shellcode 提取、加载器分析
- [[dotnet-objectdataprovider-deserialization-gadget]] — WPF `ObjectDataProvider` 反序列化 Gadget 链
- [[dotnet-xmlserializer-expandedwrapper-deserialization-gadget]] — `XmlSerializer` `ExpandedWrapper` Gadget 链
- [[shellcode-analysis-techniques]] — Shellcode 逆向分析方法论：PEB 遍历、导出表解析、API 哈希、动态调试
- [[inceptor-av-edr-evasion-framework]] — Inceptor 框架：Shellcode/EXE/DLL 统一转换、sRDI/Donut/pe2shc、AMSI/ETW 绕过
- [[aceldr-technical-analysis]] — PE 不落地执行技术全景：RDI/sRDI/Donut、进程镂空/替身/幽灵、Sysmon Event ID 25 检测对抗
- [[cobalt-strike-powershell-stager-analysis]] — Cobalt Strike PowerShell Stager 解密流程：Base64+XOR、CyberChef 管道、Shellcode 提取
- [[memory-scanning-tools-evasion-techniques]] — 内存扫描工具原理与 UDRL（FOLIAGE/Ekko/AceLdr/Inceptor）规避实测
- [[process-injection-tampering-techniques]] — 进程注入/篡改五大技术原理对比与 Sysmon 检测规避

---

## 参考资料

1. 原文归档：微信公众号文章《某组织攻击手法学习》
2. CVE-2017-11882 PoC 生成脚本：https://github.com/Ridter/CVE-2017-11882
3. DotNetToJScript 项目：https://github.com/tyranid/DotNetToJScript
4. 相关技术分享：https://mp.weixin.qq.com/s/sd73eL3-TnMm0zWLCC8cOQ

## 来源

- [3072-201906-202301_18](../sources/3072-201906-202301_18.md)
