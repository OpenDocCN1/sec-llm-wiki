---
title: 树莓派 Zero W 实现 BadUSB 完整指南：P4wnP1 框架部署与原生 USB Gadget HID 键盘模拟
description: 基于归档文章整理，系统记录树莓派 Zero W 实现 BadUSB 的两大技术路线：基于 P4wnP1 框架的快速部署流程（含硬件准备、系统烧录、WiFi
  配置、Payload 选择）与基于 Linux USB Gadget 子系统的原生 HID 键盘模拟底层实现（设备描述符配置、HID 报告描述符构造、UDC 绑定启用）。对比两种方案的实用性、稳定性与适用场景，附法律合规提示。
category: program-analysis
tags:
- Raspberry Pi
- BadUSB
- P4wnP1
- USB Gadget
- HID Attack
- Hardware Security
- Physical Access
- 0w1Club
date: '2019-07-15'
updated: '2026-11-18'
---

## 概述

本页面沉淀树莓派 Zero W 实现 BadUSB 攻击的两种核心技术路线：

1. **P4wnP1 框架快速部署**：基于成熟开源项目的高层抽象，适合快速验证与演示
2. **原生 USB Gadget 子系统 HID 实现**：直接操作 Linux 内核 USB Gadget 配置文件系统，构建键盘设备描述符与报告描述符，深入理解 USB 设备枚举与 HID 协议细节

两种方案均利用树莓派 Zero W 的 OTG USB 接口以 **Device 模式** 运行，向目标主机呈现为标准 HID 键盘设备，通过模拟按键序列注入 Payload 实现代码执行。

> **核心概念区分**：USB Host 发起总线上所有通信，USB Device 仅响应 Host 请求。树莓派 Zero W 通过 OTG 接口切换为 Device 角色，伪装成键盘向目标主机（Host）发送按键报文。

## 交叉引用上下文

- [[0w1club-hardware-atlas]] — 0w1Club 硬件图鉴收录 Bad USB 设备（含树莓派 Zero W 方案）租借计划与合规要求
- [[0w1club-week8-raspberry-pi-training]] — 0w1Club 第八期萌新培养「极客之旅——PI的有趣玩法」含树莓派硬件租借资源
- [[badusb-hid-attack-arduino-leonardo]] — Arduino Leonardo 实现 BadUSB HID 攻击的原理、脚本编写与实战复现，提供对比参考
- [[usb-hid-traffic-forensics]] — 1024安全团队 USB HID 流量取证分析，涵盖键盘/鼠标报告描述符解析与键码映射表

---

## 方案一：P4wnP1 框架快速部署

### 硬件清单

| 组件 | 说明 |
|------|------|
| Raspberry Pi Zero W | 核心控制板，内置 WiFi/蓝牙，OTG USB 接口支持 Device 模式 |
| SD 卡 | ≥ 4GB，建议 Class 10 |
| Pi Zero W USB-A Addon Board | 将 Zero W 的 Micro USB OTG 转为标准 USB-A 公头，直插目标主机 |
| 读卡器 | 烧录系统镜像 |

### 软件工具

- **SD Card Formatter** — SD 卡格式化
- **Win32DiskImager** — 镜像烧录
- **PuTTY / Xshell** — SSH 远程管理

### 系统准备与烧录

1. **镜像选择**：推荐 `raspbian-jessie-lite`（轻量版），避免使用最新版导致兼容性问题
2. **烧录步骤**：
   - SD Card Formatter 格式化 SD 卡
   - Win32DiskImager 将镜像写入 SD 卡
3. **免显示器配置（Headless）**：
   - 在 `boot` 分区创建空文件 `ssh`（无后缀），启用 SSH 服务
   - 创建 `wpa_supplicant.conf` 配置 WiFi 自动连接：

```conf
network={
    ssid="YOUR_SSID"
    psk="YOUR_PASSWORD"
    key_mgmt=WPA-PSK
    priority=1
}
```

4. **首次启动**：插入 SD 卡，Zero W 接入供电，观察黄灯（ACT LED）状态：
   - 黄灯闪烁后熄灭 → 启动失败，重新烧录
   - 黄灯常亮 → 系统启动成功，路由器管理界面查看分配 IP

### 软件源替换（国内加速）

编辑 `/etc/apt/sources.list` 与 `/etc/apt/sources.list.d/raspi.list` 替换为清华镜像：

```bash
# /etc/apt/sources.list
deb http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/ jessie main non-free contrib
deb-src http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/ jessie main non-free contrib

# /etc/apt/sources.list.d/raspi.list
deb http://mirrors.tuna.tsinghua.edu.cn/raspberrypi/ jessie main
```

### P4wnP1 部署

```bash
sudo apt-get update
sudo apt-get install git john
git clone --recursive https://github.com/mame82/P4wnP1
cd P4wnP1/
./install.sh
```

> **关键提示**：必须使用 `--recursive` 参数克隆子模块，否则后续安装会因依赖缺失报错。

安装脚本执行耗时较久（约 20-40 分钟），完成后自动重启。重启成功标志：听到电脑「插入 U 盘」提示音。

### 访问与配置

- **WiFi 热点**：设备启动后广播 `P4wnP1` 热点，密码 `MaMe82-P4wnP1`
- **管理接口**：连接热点后 SSH 至 `172.24.0.1`（用户 `pi` / 密码 `raspberry`）
- **Payload 选择**：编辑 `setup.cfg`，取消注释目标 Payload 行，保存后拔插设备生效

### 实战演示与局限性

演示 GIF 展示了典型 Payload 执行流程：模拟键盘打开运行框 → 输入 PowerShell 命令 → 反弹 Shell。

**观测到的主要问题**：

| 问题 | 表现 | 影响 |
|------|------|------|
| 输入法干扰 | 中文输入法开启时按键注入乱码 | 实用性大幅降低，需目标机处于英文输入法 |
| 连接稳定性 | 执行中途自动断开，重新枚举 | 导致 Payload 中断，成功率不可控 |
| 环境依赖强 | 依赖目标 OS 版本、语言、输入法、防护软件 | 真实渗透场景难以稳定复现 |

**结论**：适合教学演示、CTF 靶场、内部授权测试；实战红队行动中受限于环境不确定性，建议作为备选方案。

---

## 方案二：原生 USB Gadget 子系统 HID 键盘模拟

### 设计原理

Linux 内核 `libcomposite` 模块提供 **USB Gadget ConfigFS** 接口，用户态通过操作 `/sys/kernel/config/usb_gadget/` 下的虚拟文件系统，动态构建 USB 设备描述符、配置描述符、接口描述符、端点描述符及 HID 报告描述符，向 USB Host 呈现标准 HID 键盘设备。

> **优势**：无第三方框架依赖，完全可控的描述符构造，适合深入理解 USB 枚举流程、HID 协议细节，且可移植至任何支持 USB OTG Device 模式的 Linux 开发板。

### 完整配置脚本

#### 加载模块与创建 Gadget 目录

```bash
modprobe libcomposite
cd /sys/kernel/config/usb_gadget/
mkdir -p g1
cd g1
```

#### 设备描述符

```bash
# VID/PID：Linux Foundation / Multifunction Composite Gadget
echo 0x1d6b > idVendor
echo 0x0104 > idProduct
echo 0x0100 > bcdDevice   # v1.0.0
echo 0x0200 > bcdUSB      # USB 2.0

# 字符串描述符（语言 ID 0x409 = English US）
mkdir -p strings/0x409
echo "fedcba9876543210" > strings/0x409/serialnumber
echo "Valentin Brosseau" > strings/0x409/manufacturer
echo "Keyboard-dev" > strings/0x409/product
```

#### HID 功能描述符与报告描述符

```bash
mkdir -p functions/hid.usb0

# HID 接口协议：1=Keyboard, 1=Boot Interface Subclass
echo 1 > functions/hid.usb0/protocol
echo 1 > functions/hid.usb0/subclass
echo 8 > functions/hid.usb0/report_length  # 8 字节标准键盘报告

# 报告描述符（十六进制转义写入）
# 标准 Boot Keyboard Report Descriptor
echo -ne \\x05\\x01\\x09\\x06\\xa1\\x01\\x05\\x07\\x19\\xe0\\x29\\xe7\\x15\\x00\\x25\\x01\\x75\\x01\\x95\\x08\\x81\\x02\\x95\\x01\\x75\\x08\\x81\\x03\\x95\\x05\\x75\\x01\\x05\\x08\\x19\\x01\\x29\\x05\\x91\\x02\\x95\\x01\\x75\\x03\\x91\\x03\\x95\\x06\\x75\\x08\\x15\\x00\\x25\\x65\\x05\\x07\\x19\\x00\\x29\\x65\\x81\\x00\\xc0 > functions/hid.usb0/report_desc
```

**报告描述符解析**：

| 字段 | 含义 |
|------|------|
| `05 01` | Usage Page (Generic Desktop) |
| `09 06` | Usage (Keyboard) |
| `A1 01` | Collection (Application) |
| `05 07` | Usage Page (Key Codes) |
| `19 E0` / `29 E7` | Usage Minimum/Maximum (Keyboard LeftControl - Right GUI) |
| `15 00` / `25 01` | Logical Minimum/Maximum (0/1) |
| `75 01` / `95 08` | Report Size/Count (1 bit × 8 = 8 modifier bits) |
| `81 02` | Input (Data, Variable, Absolute) → Modifier 字节 |
| `95 01` / `75 08` / `81 03` | Reserved 字节 (Constant) |
| `95 05` / `75 01` / `05 08` / `19 01` / `29 05` / `91 02` | 5 个 LED 输出 |
| `95 01` / `75 03` / `91 03` | LED Padding |
| `95 06` / `75 08` / `15 00` / `25 65` / `05 07` / `19 00` / `29 65` / `81 00` | 6 字节键码数组 |
| `C0` | End Collection |

#### 配置描述符与绑定

```bash
mkdir -p configs/c.1
ln -s functions/hid.usb0 configs/c.1/

mkdir -p configs/c.1/strings/0x409
echo "Config 1: Keyboard" > configs/c.1/strings/0x409/configuration
echo 250 > configs/c.1/MaxPower  # 250 * 2mA = 500mA
```

#### 绑定 UDC 启用设备

```bash
ls /sys/class/udc > UDC
```

> 执行后，目标主机应检测到新增「Keyboard-dev」HID 键盘设备。

### 发送按键报文

设备启用后，通过写入 `/dev/hidg0` 发送 8 字节标准键盘报告：

```
Byte 0: Modifier Keys (Ctrl/Shift/Alt/GUI 左右)
Byte 1: Reserved (固定 0x00)
Byte 2-7: Key Codes (最多 6 个并发按键)
```

**示例：发送 "A" 键（按下 + 释放）**

```bash
# 按下 Left Shift + A (KeyCode 0x04)
echo -ne \\x02\\x00\\x04\\x00\\x00\\x00\\x00\\x00 > /dev/hidg0
# 释放
echo -ne \\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00 > /dev/hidg0
```

> 完整键码映射表参考 USB HID Usage Tables (Keyboard/Keypad Page 0x07)。工程化脚本可封装 `press(key)`、`release(key)`、`type_string(str)` 等原语。

### 自动化部署建议

将上述命令封装为 Systemd 服务或 `/etc/rc.local` 开机自启脚本，实现插即用：

```ini
# /etc/systemd/system/pizero-hid-keyboard.service
[Unit]
Description=Pi Zero W HID Keyboard Gadget
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/setup_hid_keyboard.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

---

## 方案对比与选型指南

| 维度 | P4wnP1 框架 | 原生 USB Gadget |
|------|-------------|-----------------|
| **部署速度** | 快（自动化安装脚本） | 中（需手动配置描述符） |
| **功能丰富度** | 高（内置多种 Payload、后门、Hash 抓取、网络钓鱼页） | 低（仅 HID 键盘，需自行扩展） |
| **底层可控性** | 低（抽象层封装，调试困难） | 高（直接操作描述符，适合研究学习） |
| **稳定性** | 一般（观测到断连、重新枚举） | 高（内核原生实现，枚举标准） |
| **输入法兼容** | 差（同原生方案，均受目标输入法影响） | 差（需配合输入法切换 Payload） |
| **扩展性** | 脚本扩展（Lua/Shell） | 代码扩展（C/Python/Go 操作 hidg0） |
| **适用场景** | 快速 PoC、CTF、教学演示 | 安全研究、协议分析、定制化武器化 |

---

## 进阶扩展方向

1. **复合设备**：同时注册 HID Keyboard + HID Mouse + CDC ACM (Serial) + Mass Storage，实现「键盘+鼠标+虚拟串口+U盘」一体化
2. **键码映射表本地化**：针对不同键盘布局（US/UK/DE/CN）动态生成报告描述符
3. **输入法自适应**：结合目标 OS 探测（通过 USB 枚举信息、响应时序），动态切换 Payload 编码策略
4. **隐蔽通道**：利用 HID 报告描述符的 Vendor Defined 用法构建双向隐蔽通道（参考 `usb-hid-traffic-forensics` 取证视角反推）
5. **固件级持久化**：将 Gadget 配置固化至 `config.txt` / `cmdline.txt` / `dtoverlay=dwc2`，实现掉电不失效

---

## 法律合规与道德提示

> 本页面所有技术细节仅供授权渗透测试、安全研究、CTF 竞赛、教学演示等合法场景使用。
>
> **《中华人民共和国刑法》第二百八十五条** 规定：非法侵入计算机信息系统罪、非法获取计算机信息系统数据罪、非法控制计算机信息系统罪均面临三年以下有期徒刑或拘役，并处或单处罚金；情节严重者处三年以上七年以下有期徒刑。
>
> 实施任何物理接触类攻击（BadUSB、恶意充电器、线缆植入）前，必须获得目标系统所有者**书面授权**。未经授权在公共场所、他人设备植入 BadUSB 设备构成违法犯罪。

---

## 相关资源索引

- **P4wnP1 官方仓库**：<https://github.com/mame82/P4wnP1>
- **Linux USB Gadget ConfigFS 文档**：<https://www.kernel.org/doc/Documentation/usb/gadget_configfs.txt>
- **USB HID Usage Tables (Keyboard Page)**：<https://www.usb.org/document-library/hid-usage-tables-12>
- **树莓派 Zero W OTG 设备树配置**：`dtoverlay=dwc2,dr_mode=peripheral`
- [[usb-hid-traffic-forensics]] — USB HID 流量取证与键码映射表参考
- [[badusb-hid-attack-arduino-leonardo]] — Arduino Leonardo 同类实现对比
- [[0w1club-hardware-atlas]] — 社团硬件租借获取实体设备

## 来源

- [3072-201906-202301_23](../sources/3072-201906-202301_23.md)
