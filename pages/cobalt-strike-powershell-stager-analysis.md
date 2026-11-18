---
title: Cobalt Strike PowerShell Stager 载荷解密与 Shellcode 提取实战
description: 深度解析 Cobalt Strike PowerShell Stager 载荷的解密流程：Base64 解码与 XOR 解密、CyberChef
  可视化解码管道、C2 地址识别、Shellcode 提取与格式化、C/C++ 加载器调试验证，并介绍 beacon 配置提取工具 grab_beacon_config
  的实战应用。
category: program-analysis
tags:
- Cobalt Strike
- PowerShell Stager
- Shellcode
- 载荷解密
- CyberChef
- C2 溯源
- grab_beacon_config
- 红队工具
- 威胁狩猎
date: '2024-01-15'
updated: '2026-11-18'
---

## 概述

本页面系统沉淀 Cobalt Strike PowerShell Stager 载荷的**静态解密分析全流程**，覆盖从原始 PowerShell 代码提取、Base64 + XOR 双层解密、CyberChef 可视化管道构建、C2 基础设施识别、Shellcode 二进制提取与格式化、C/C++ 加载器调试验证，到 beacon 配置自动化提取工具 `grab_beacon_config` 的实战应用。适合威胁狩猎、恶意代码分析、红队 OPSEC 复盘等场景的技术参考。

## CS PowerShell Stager 代码结构分析

### 核心解密逻辑定位

原始 PowerShell Stager 代码中，关键解密片段如下：

```powershell
# 核心解密循环：逐字节 XOR 0x23 (十进制 35)
for ($x = 0; $x -lt $var_code.Count; $x++) {
    $var_code[$x] = $var_code[$x] -bxor 35
}
```

**关键观察点**：
- 载荷存储在 `$var_code` 字节数组中，来源于 `[System.Convert]::FromBase64String('...')`
- 解密密钥为**单字节 XOR 0x23 (35)**，属于典型的 Shikata-Ga-Nai 类单字节编码变体
- 解密后通过 `VirtualAlloc` 分配 RWX 内存、`Marshal.Copy` 写入、`GetDelegateForFunctionPointer` 执行，标准 **反射式加载** 模式

### 关键 API 调用链

| 步骤 | API / 方法 | 用途 |
|------|------------|------|
| 1 | `FromBase64String` | Base64 解码获取原始字节流 |
| 2 | `-bxor 35` | 单字节 XOR 解密 |
| 3 | `GetProcAddress(kernel32.dll, VirtualAlloc)` | 解析内存分配函数地址 |
| 4 | `VirtualAlloc(0, len, 0x3000, 0x40)` | 分配 RWX 内存 (MEM_COMMIT\|MEM_RESERVE, PAGE_EXECUTE_READWRITE) |
| 5 | `Marshal.Copy` | 将解密后的 shellcode 拷贝至新分配内存 |
| 6 | `GetDelegateForFunctionPointer` | 将内存地址转为托管委托并执行 |

> **关联阅读**：该加载流程属于 **反射式 DLL 注入 (RDI)** 变体，详见 [[aceldr-technical-analysis]] 中的 `pe2shc`、`Donut`、`sRDI` 等不落地执行技术对比；Cobalt Strike 4.7+ 对 BOF 加载器的改进见 [[cobalt-strike-4.7-bof-internals]]。

## CyberChef 可视化解码管道构建

### 完整解码 Recipe

CyberChef 官方在线实例：https://gchq.github.io/CyberChef/

**Recipe 链接（含 Base64 解码 + XOR 解密 + 十六进制导出）**：
```
https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true)XOR(%7B'option':'Decimal','string':'35'%7D,'Standard',false)To_Hex('Space',0)
```

**操作步骤拆解**：

| 步骤 | CyberChef Operation | 参数 | 说明 |
|------|---------------------|------|------|
| 1 | **From Base64** | Alphabet: `A-Za-z0-9+/=`, `strict: true` | 还原原始字节流 |
| 2 | **XOR** | Option: `Decimal`, Key: `35`, `Standard: false` | 单字节 XOR 0x23 解密 |
| 3 | **To Hex** | Delimiter: `Space`, Group size: `0` | 生成空格分隔的十六进制字节序列，便于后续 C/C++ 数组粘贴 |

> **提示**：若仅需查看明文 C2 字符串，可将步骤 3 替换为 `To String` 或直接观察步骤 2 输出区域的 ASCII 解码预览。

### C2 地址识别实战

解密后的字节流中可直接识别出 **C2 服务器地址特征**：

- **HTTP/HTTPS URL 明文**：`http://<IP>:<PORT>/<URI>` 或 `https://<domain>/<URI>`
- **Malleable C2 Profile 指纹**：`/submit.php`、`/admin/get.php` 等典型 URI 路径
- **证书指纹 / 公钥片段**：若启用 SSL，可能包含证书 SHA256 指纹或公钥 DER 编码片段

**识别技巧**：
1. 在 CyberChef 输出区开启 `Show non-printable characters`
2. 使用 `Find` 搜索 `http`、`https`、`POST`、`GET`、`User-Agent` 等关键字
3. 结合 [[c2-redirectors-malleable-c2-profiles]] 中的 Malleable C2 Profile 流量混淆特征，判断是否使用了重定向器 / 域名前置

## Shellcode 提取与格式化

### 十六进制文件生成

CyberChef 导出的十六进制文本（空格分隔）保存为 `sc.hex`，示例片段：

```
fc 48 83 e4 f0 e8 c8 00 00 00 41 51 41 50 52 51 ...
```

### Python 格式化脚本

```python
# sc_hex_to_bin.py
sc = [int(b, 16) for b in open("sc.hex").read().split()]
open("sc.bin", "wb").write(bytes(sc))  # Python 3 推荐用 bytes
print(f"[+] Shellcode size: {len(sc)} bytes")
print(f"[+] First 16 bytes: {' '.join(f'{b:02x}' for b in sc[:16])}")
```

**输出**：`sc.bin` —— 原始二进制 shellcode，可直接用于：
- `scdbg` / `speakeasy` 静态仿真分析
- C/C++ 加载器嵌入
- YARA 规则编写特征提取

### C/C++ 加载器调试验证

**最小化加载器 (test-sc.cpp)**：

```cpp
#include <cstdio>
#include <Windows.h>

// 从 sc.hex 复制的字节数组，建议用 Python 生成 C 风格数组字符串
const unsigned char shellcode[] = {
    0xfc, 0x48, 0x83, 0xe4, 0xf0, 0xe8, 0xc8, 0x00, 0x00, 0x00,
    0x41, 0x51, 0x41, 0x50, 0x52, 0x51, 0x56, 0x48, 0x31, 0xd2,
    // ... 省略 ...
};

int main() {
    // 1. 分配 RWX 内存
    void* addr = VirtualAlloc(NULL, sizeof(shellcode),
                              MEM_COMMIT | MEM_RESERVE, PAGE_EXECUTE_READWRITE);
    if (!addr) {
        printf("[-] VirtualAlloc failed: %lu\n", GetLastError());
        return -1;
    }

    // 2. 写入 shellcode
    memcpy(addr, shellcode, sizeof(shellcode));

    // 3. 执行
    printf("[+] Shellcode allocated at %p, executing...\n", addr);
    ((void(*)())addr)();  // 强制转换为函数指针并调用

    return 0;
}
```

**编译命令**：
```cmd
cl /nologo /EHsc test-sc.cpp /Fe:sc.exe
```

**调试验证要点**（对应文章截图现象）：

| 现象 | 含义 | 后续分析方向 |
|------|------|--------------|
| 进程成功上线 Cobalt Strike Team Server | Shellcode 为 **Stageless Beacon** 或 **Stager + Stage** 组合 | 通过 [[cobalt-strike-external-c2-smb-beacon]] 理解 Staging 机制 |
| 网络抓包出现 HTTP/HTTPS 回连 C2 | 确认 C2 地址、Profile 特征 | 结合 [[named-pipe-smb-detection-sysmon]] 从主机侧检测命名管道通信 |
| 内存中出现 `MZ` PE 头或 Reflective Loader 特征 | 可能为 **Reflective DLL Injection** 变体 | 参考 [[aceldr-technical-analysis]] 的 RDI/sRDI/Donut 技术细节 |

> **OPSEC 提示**：调试时建议在隔离网络环境（如 `FLARE VM` + `FakeNet-NG`）执行，避免真实上线触发蓝队告警。若需分析内存特征，可结合 [[memory-scanning-tools-evasion-techniques]] 中的 `pe-sieve`、`moneta`、`Hunt-Sleeping-Beacons` 等工具对比调试前后的内存态势。

## beacon 配置提取工具：grab_beacon_config

### 工具定位与价值

`grab_beacon_config` 是一款**从 Cobalt Strike Team Server / Beacon 二进制 / 内存转储中自动化提取 beacon 配置**的脚本工具，核心用途：

| 场景 | 价值 |
|------|------|
| **威胁狩猎** | 从疑似上线主机的内存转储中提取 C2 配置，快速确认受害范围 |
| **溯源反制** | 关联多个样本的 `Watermark`、`Public Key`、`C2 列表`，判断是否同一攻击者/基础设施 |
| **应急响应** | 无需完整逆向 Beacon PE，分钟级获取 `Sleep`、`Jitter`、`User-Agent`、`Spawnto` 等关键参数 |
| **红队 OPSEC 复盘** | 自查生成的 Beacon 配置是否泄露指纹（如默认 `HttpGet_Metadata`、`HttpPost_Metadata`） |

### 典型提取字段

| 配置字段 | 说明 | OPSEC 意义 |
|----------|------|------------|
| `Watermark` | 团队服务器唯一标识（默认随机生成） | 关联同一 Team Server 生成的所有 Beacon |
| `Public Key` (RSA) | C2 通信加密公钥 | 识别同一基础设施下的不同 Listener |
| `C2 Server(s)` | `protocol://host:port/uri` 列表 | 直接封锁 / 威胁情报入库 |
| `HttpGet_Metadata` / `HttpPost_Metadata` | Malleable Profile 元数据头 | 默认值易被特征检测，建议自定义 |
| `Sleep` / `Jitter` | 休眠时间与抖动 | 行为基线建模依据 |
| `Spawnto_x86` / `Spawnto_x64` | 进程注入目标程序 | 非常规路径（如 `werfault.exe`）可降低疑似度 |
| `Pipe Name` | SMB Beacon 命名管道名 | 结合 [[smb-named-pipe-c2-communication]] 检测命名管道通信 |

### 实战工作流示例

```bash
# 1. 从内存转储提取 (需 Volatility / WinPMEM 先获取 dump)
python grab_beacon_config.py -f suspicious_process.dmp -o beacon_config.json

# 2. 从 Beacon PE 文件静态提取
python grab_beacon_config.py -f beacon.x64.dll --pe

# 3. 批量处理目录下所有疑似文件
for f in samples/*; do python grab_beacon_config.py -f "$f" -o "configs/$(basename $f).json"; done
```

**输出 JSON 示例**：
```json
{
  "watermark": 1234567890,
  "public_key": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...",
  "c2_servers": [
    "https://c2.example.com:443/admin/get.php",
    "http://192.168.1.100:80/submit.php"
  ],
  "sleep": 60000,
  "jitter": 20,
  "spawnto_x64": "C:\\Windows\\System32\\werfault.exe",
  "pipe_name": "msagent_1234"
}
```

> **工具获取**：GitHub 搜索 `grab_beacon_config` 或参考 [[0x727-cobalt-strike-aggressor-script-toolkit]] 中集成的类似配置提取 Aggressor Script；亦可结合 [[internal-network-pivoting-techniques]] 中的横向移动工具链做联合溯源。

## 检测与溯源关联视角

### 网络层检测

| 检测点 | 工具 / 方法 | 关联页面 |
|--------|-------------|----------|
| SSL 证书指纹匹配 | Zeek / Suricata 规则、JA3 指纹库 | [[cobalt-strike-ssl-keystore-evasion]] |
| HTTP Host 头 / URI 模式 | Malleable C2 Profile 特征库 | [[c2-redirectors-malleable-c2-profiles]] |
| SMB 命名管道异常创建/连接 | Sysmon Event ID 17/18 | [[named-pipe-smb-detection-sysmon]] |
| DNS 隧道 / 域名前置 | `mitm6`、`Responder` 关联分析 | [[xd-security-internal-network-penetration-notes-day69-70]] |

### 主机层检测

| 技术点 | 检测手段 | 关联页面 |
|--------|----------|----------|
| RWX 内存分配 + 线程启动 | `Hunt-Sleeping-Beacons`、`pe-sieve` 扫描 | [[memory-scanning-tools-evasion-techniques]] |
| 反射式加载器特征 (RDI/sRDI/Donut) | YARA 规则匹配 PE 头 / 节区特征 | [[aceldr-technical-analysis]] |
| PPL 进程注入 / `CreateProcess` 句柄继承绕过 | 监控 `CreateProcess` 调用参数 `bInheritHandles` | [[ppl-injection-createprocess-bof-fix]] |
| 计划任务持久化 (XML 隐藏、Index/SD 篡改) | 审核 `Task Scheduler` 事件日志 | [[windows-scheduled-task-persistence-techniques]] |

### 威胁情报关联

提取的 `Watermark`、`Public Key`、C2 列表可直接对接：

- **威胁情报平台**：MISP、OpenCTI、ATLAS
- **沙箱自动化**：CAPE、VMRay、Joe Sandbox 二次提取配置
- **ATT&CK 映射**：`T1071.001` (Web Protocols)、`T1573.002` (Asymmetric Cryptography)、`T1055` (Process Injection)

## 实战速查清单

| 阶段 | 关键动作 | 产出物 |
|------|----------|--------|
| **静态提取** | 从 PowerShell / HTA / VBA / 快捷方式中提取 Base64 字符串 | `payload.b64` |
| **CyberChef 解码** | `From Base64` → `XOR(35)` → `To Hex` / `To String` | `sc.hex`、C2 明文 |
| **Shellcode 格式化** | Python `bytes.fromhex()` → `sc.bin` | `sc.bin` (原始二进制) |
| **动态验证** | C/C++ 加载器 + 隔离环境执行 + 网络/内存监控 | 上线确认、行为日志、内存转储 |
| **配置提取** | `grab_beacon_config` 处理内存转储 / PE | `beacon_config.json` (结构化配置) |
| **情报入库** | 关联 Watermark、Public Key、C2 列表 → TI 平台 | 关联分析报告、封锁策略 |

## 交叉引用索引

| 专题 | 页面 | 关联点 |
|------|------|--------|
| Cobalt Strike 核心架构与 Staging | [[cobalt-strike-external-c2-smb-beacon]] | Team Server/Beacon 交互模型、Staging 机制、心跳包 |
| C2 基础设施隐匿 (重定向器/Profile/域名前置) | [[c2-redirectors-malleable-c2-profiles]] | Malleable C2 Profile 配置、CDN/域名前置、External C2 规范 |
| SMB Beacon / 命名管道通信检测 | [[smb-named-pipe-c2-communication]]、[[named-pipe-smb-detection-sysmon]] | SMB Beacon 通信模型、Sysmon Event ID 17/18 检测 |
| SSL 证书指纹规避与重签名 | [[cobalt-strike-ssl-keystore-evasion]] | `keytool` 重签名 `cobaltstrike.store`、JA3 指纹对抗 |
| 反射式加载器 / 不落地执行技术谱系 | [[aceldr-technical-analysis]] | RDI/sRDI/Donut/pe2shc、Section 相关技术、镂空进程 |
| 内存扫描工具对抗 (Sleep Mask / UDRL) | [[memory-scanning-tools-evasion-techniques]] | `Hunt-Sleeping-Beacons`、`pe-sieve`、`FOLIAGE`/`Ekko`/`Inceptor` |
| PPL 进程注入与 BOF 绕过 | [[ppl-injection-createprocess-bof-fix]] | `bInheritHandles` 缺陷、WinTcb-Light 注入、文件落地输出替代管道 |
| 计划任务持久化高阶技巧 | [[windows-scheduled-task-persistence-techniques]] | XML 隐藏、Index/SD 篡改、SchTask 工具实现 |
| 红队工具链集成 (Aggressor Script / FRP / SpawnReflectiveC2) | [[0x727-cobalt-strike-aggressor-script-toolkit]]、[[internal-network-pivoting-techniques]] | 横向移动、代理隧道、域前置派生 |
| 实战渗透案例 (Shiro RCE → CS 上线 → 横向移动) | [[shiro-internal-penetration-case-study]] | 免杀上线、NTLM 导出、FTP 横向、威胁溯源 |
| 实战渗透案例 (文件上传 → MSF → CS 会话传递 → 内网渗透) | [[listed-company-penetration-test-case-study]] | C2 基础设施对接、Socks 代理、IoT/OT 设备攻击面 |

## 小结

本页面将 **Cobalt Strike PowerShell Stager 从“拿到代码”到“拿到配置”** 的完整分析链路沉淀为结构化知识：

1. **静态解密**：Base64 → XOR 0x23，CyberChef 可视化管道可复现、可自动化
2. **C2 识别**：解密明文直接暴露 C2 地址、Profile 特征，支撑快速封锁与情报关联
3. **Shellcode 验证**：最小化 C/C++ 加载器 + 隔离环境，确认上线行为与内存特征
4. **配置提取**：`grab_beacon_config` 实现 beacon 配置结构化导出，赋能溯源、OPSEC 复盘、蓝队检测规则编写
5. **生态关联**：串联 Cobalt Strike 架构、C2 隐匿、内存对抗、持久化、实战案例等知识体系，形成**攻防视角一体化**的参考框架

> **后续扩展建议**：
> - 集成 `speakeasy` / `scdbg` 静态仿真自动化提取 C2，避免动态执行风险
> - 编写 YARA 规则匹配 XOR 0x23 解密循环特征（`for.*-bxor 35`、`FromBase64String`）
> - 对接 `Malleable-C2-Profiles` 官方库，建立 Profile 指纹与 Watermark 的映射数据库
> - 研究 Cobalt Strike 4.9+ 新特性（`sleep_mask`、`userwx`、`module_x64` 等）对上述分析流程的影响

## 来源

- [3072-201906-202301_05](../sources/3072-201906-202301_05.md)
