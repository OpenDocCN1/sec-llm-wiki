---
title: 0w1Club 硬件图鉴：社团硬件租借计划设备清单与规则
description: 记录 0w1Club 社团硬件租借计划「0w1硬件图鉴」的六类设备清单（树莓派 3、Bad USB、TP-Link WN822N、Proxymark3、Ubertooth
  One、DFROBOT 开发板）、租借积分规则、免责声明与安全合规要求。补充树莓派 Zero W BadUSB 实战部署细节（P4wnP1 框架与原生 USB
  Gadget HID 模拟两条技术路线）及 P4wnP1 项目引用。
category: program-analysis
tags:
- 0w1Club
- 硬件安全
- IoT 安全
- RFID
- 蓝牙安全
- 树莓派
- Bad USB
- Proxymark3
- Ubertooth One
- 租借计划
- 网络安全法
- P4wnP1
- Raspberry Pi Zero W
- USB Gadget
- HID Attack
date: 2018-01-01
updated: '2026-11-18'
---

## 概述

**0w1硬件图鉴** 是 0w1Club 社团面向成员开展的硬件租借计划，旨在让成员以低成本（积分制）体验实体安全硬件，涵盖嵌入式开发、无线射频、Bad USB 攻击、蓝牙嗅探、RFID/NFC 分析等方向。所有租借需签署免责声明，并遵守《网络安全法》等法律法规。

> 社团早期归档文章《初探BadUSB》（微信公众号 0w1Club，约 2019 年中）详细记录了基于树莓派 Zero W 部署 P4wnP1 与原生 USB Gadget HID 键盘模拟的完整实战流程，本页据此补充树莓派 Zero W BadUSB 实战部署细节，完善硬件租借计划的实战案例库。

## 设备清单与租借规则

### 树莓派 3（Raspberry Pi 3 Model B）+ 入门工具套装
- **租借积分**：2 积分/周
- **包含内容**：树莓派 3 本体 + 完整入门工具套装（电源、SD 卡、散热片、外壳、GPIO 扩展板等）
- **典型用途**：
  - 搭建轻量级服务器 / 私有云盘（Nextcloud 等）
  - 学习 Linux 系统管理与嵌入式开发
  - 结合传感器/执行器做物联网原型（如自动喷水、迟到提醒等趣味项目）
- **上手建议**：官方 Raspberry Pi OS（原 Raspbian）预装 Python、GPIO 库，适合零基础快速上手。

### Bad USB（基于 ATtiny85 / Digispark / 树莓派 Zero W 等实现）
- **租借积分**：1 积分/周
- **原理**：伪装成 HID 键盘设备，插入目标机器自动执行预置按键载荷（Ducky Script）。
- **典型用途**：
  - 理解 HID 攻击面与键盘注入原理
  - 合法授权环境下的渗透测试演示（如自动打开终端下载载荷）
- **安全警示**：
  - 严禁插入他人设备或未授权环境
  - 仅用于教学、授权测试与防御研究
  - 违规使用将承担法律责任，详见《网络安全法》第 27、28 条

> 相关实战案例可参考社团早期分享：[[phishing-website-creation-tutorial]]（社会工程学与钓鱼网站制作，含物理接触攻击面拓展）、[[badusb-hid-attack-arduino-leonardo]]（Arduino Leonardo 与树莓派 Zero W 双平台 BadUSB 对比实战）。

#### 树莓派 Zero W BadUSB 实战部署细节（补充自社团归档）

社团归档文章《初探BadUSB》记录了两条树莓派 Zero W 实现 BadUSB 的技术路线：**P4wnP1 框架快速部署**与**Linux USB Gadget 子系统原生 HID 键盘模拟**。以下为关键步骤沉淀，供租借成员参考复现。

##### 路线一：P4wnP1 框架部署（适合快速上手、Web UI 控制）

**硬件准备**
- Raspberry Pi Zero W
- microSD 卡（≥ 4 GB）
- Pi Zero W USB-A Addon Board（关键：提供 USB OTG 转 A 公头，使 Zero W 能作为 USB Device 插入靶机）
- 读卡器

**软件工具**
- SD Card Formatter
- Win32DiskImager（或 Etcher / dd）

**系统烧录与预配置**
1. 使用 SD Card Formatter 格式化 SD 卡。
2. 烧录 **Raspbian Jessie Lite**（归档实测建议避免使用最新版，Jessie 兼容性更稳），写入 SD 卡。
3. 在 `boot` 分区根目录创建空文件 `ssh`（无后缀），启用 SSH 服务。
4. 在 `boot` 分区创建 `wpa_supplicant.conf`，预配置 WiFi 使首次启动自动联网：
   ```ini
   network={
       ssid="YOUR_SSID"
       psk="YOUR_PASSWORD"
       key_mgmt=WPA-PSK
       priority=1
   }
   ```
5. 将 SD 卡插入 Zero W（已接好 USB-A Addon Board），接通电源。观察绿灯（ACT）：闪烁后常亮表示系统启动成功。
6. 通过路由器后台或 `arp -a` 找到 Zero W IP，SSH 连接（默认用户 `pi`，密码 `raspberry`）。

**换源加速（清华镜像 Jessie 版）**
```bash
# /etc/apt/sources.list
deb http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/ jessie main non-free contrib
deb-src http://mirrors.tuna.tsinghua.edu.cn/raspbian/raspbian/ jessie main non-free contrib

# /etc/apt/sources.list.d/raspi.list
deb http://mirrors.tuna.tsinghua.edu.cn/raspberrypi/ jessie main
```

**P4wnP1 安装**
```bash
sudo apt-get update
sudo apt-get install -y git john
git clone --recursive https://github.com/mame82/P4wnP1   # 必须加 --recursive 拉取子模块
cd P4wnP1
./install.sh   # 耗时较久，建议挂后台或 screen/tmux
```
安装完成后自动重启。重启后 Zero W 会启动 AP 模式，广播 SSID **P4wnP1**，密码 **MaMe82-P4wnP1**。

**Payload 配置与攻击**
1. 手机/电脑连接 P4wnP1 WiFi。
2. SSH 连接 `172.24.0.1`（用户 `pi`，密码 `raspberry`）。
3. 编辑 `setup.cfg`，取消注释所需 payload（如 `HID_KEYBOARD_LAYOUT=us`、`HID_PAYLOAD=...`），保存。
4. 拔下 Zero W，插入靶机 USB 口。靶机识别为 HID 键盘，自动执行载荷。
5. 攻击者通过连接 P4wnP1 AP 的设备（Web 界面或 TCP 交互）实时控制/触发后续阶段。

**归档实测局限性提示**
- **输入法干扰**：靶机若开启中文输入法，按键注入极大概率乱码/失效，需目标环境为英文输入法。
- **稳定性**：实测中 Zero W 偶尔自动断开 USB 连接，导致攻击中断。
- **结论**：P4wnP1 适合教学演示与授权环境概念验证，实战可靠性受限于目标环境与硬件特性。

##### 路线二：Linux USB Gadget 原生 HID 键盘模拟（底层原理透明、可定制性强）

该路线不依赖 P4wnP1 框架，直接通过 `configfs` 配置 USB Gadget 子系统，将 Zero W 枚举为标准 HID Keyboard。适合深入理解 USB 描述符、报告描述符与 HID 协议。

**前置条件**：内核已编译 `libcomposite` 模块（Raspbian 默认包含）。

**配置脚本化示例**（可写入 `/root/setup_hid_keyboard.sh` 并设为开机自启）
```bash
#!/bin/bash
modprobe libcomposite

cd /sys/kernel/config/usb_gadget/
mkdir -p g1
cd g1

# 1. 设备描述符
echo 0x1d6b > idVendor      # Linux Foundation
echo 0x0104 > idProduct     # Multifunction Composite Gadget
echo 0x0100 > bcdDevice     # v1.0.0
echo 0x0200 > bcdUSB        # USB 2.0

mkdir -p strings/0x409
echo "fedcba9876543210" > strings/0x409/serialnumber
echo "Valentin Brosseau" > strings/0x409/manufacturer
echo "Keyboard-dev" > strings/0x409/product

# 2. HID 功能配置（键盘）
mkdir -p functions/hid.usb0
echo 1 > functions/hid.usb0/protocol      # 1 = Keyboard
echo 1 > functions/hid.usb0/subclass      # 1 = Boot Interface Subclass
echo 8 > functions/hid.usb0/report_length # 8 字节报告长度

# 键盘 Report Descriptor（标准 8 字节：修饰键+保留+6键码）
echo -ne \\x05\\x01\\x09\\x06\\xa1\\x01\\x05\\x07\\x19\\xe0\\x29\\xe7\\x15\\x00\\x25\\x01\\x75\\x01\\x95\\x08\\x81\\x02\\x95\\x01\\x75\\x08\\x81\\x03\\x95\\x05\\x75\\x01\\x05\\x08\\x19\\x01\\x29\\x05\\x91\\x02\\x95\\x01\\x75\\x03\\x91\\x03\\x95\\x06\\x75\\x08\\x15\\x00\\x25\\x65\\x05\\x07\\x19\\x00\\x29\\x65\\x81\\x00\\xc0 > functions/hid.usb0/report_desc

# 3. 关联配置
mkdir -p configs/c.1
ln -s functions/hid.usb0 configs/c.1/

mkdir -p configs/c.1/strings/0x409
echo "Config 1: Keyboard" > configs/c.1/strings/0x409/configuration
echo 250 > configs/c.1/MaxPower   # 250 mA

# 4. 启用 UDC（绑定到控制器）
# 查找可用 UDC 名称（通常为 20980000.usb 或类似）
UDC_NAME=$(ls /sys/class/udc | head -n1)
echo "$UDC_NAME" > UDC
```

**发送按键载荷**
启用后，通过向 `/dev/hidg0` 写入 8 字节报告即可模拟按键：
```bash
# 结构：[Modifier][Reserved][Key1][Key2][Key3][Key4][Key5][Key6]
# 示例：Win+R (Left GUI=0x08, Key 'R'=0x15)
echo -ne \\x08\\x00\\x15\\x00\\x00\\x00\\x00\\x00 > /dev/hidg0
sleep 0.1
# 释放按键
echo -ne \\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x00 > /dev/hidg0
```
结合 Bash/Python 脚本可实现复杂载荷投递（如打开 PowerShell 下载执行）。该方案无 Web UI，但完全可控、无框架开销、适合二次开发集成。

> 两条路线对比：P4wnP1 封装度高、上手快、支持 WiFi 远控、脚本生态丰富；原生 Gadget 透明度高、体积小、适合嵌入式场景与深度定制。租借成员可根据学习目标选择复现。

### TP-Link WN822N 无线网卡（RTL8192CU/RTL8188EUS 芯片组）
- **租借积分**：1 积分/周
- **特性**：支持监听模式、帧注入，兼容 Aircrack-ng、Kismet、Wifite 等工具链。
- **典型用途**：
  - 802.11 抓包分析（Wireshark + radiotap）
  - WPA/WPA2 握手包捕获与离线破解演示
  - 无线网络侦察、信道干扰测试（仅限授权环境）
- **驱动提示**：Linux 下可能需安装 `rtl8812au` / `rtl8188eu` 第三方驱动（DKMS），Kali 默认已集成。

> 无线安全入门可结合 [[crypto-basics-xor-stream-cipher-tutorial]] 中的流密码基础，理解 WEP/RC4 弱点。

### Proxymark3（RDV4 / Blue Shark 等主流版本）
- **租借积分**：2 积分/周
- **定位**：开源 RFID/NFC 研究瑞士军刀，支持 125 kHz (LF) 与 13.56 MHz (HF) 双频。
- **核心功能**：
  - 读取/克隆/模拟：EM4100、HID Prox、T5577（LF）；Mifare Classic/Ultralight/DESFire、IC 卡、CPU 卡（HF）
  - 嗅探读卡器-标签通信、破解 Mifare Classic 扇区密钥（Nested/Hardnested 攻击）
  - 固件可刷写，支持 Lua 脚本扩展
- **典型场景**：
  - 门禁系统安全评估（授权）
  - 校园一卡通/会员卡余额读取（仅限自有卡片）
  - NFC 支付协议逆向学习
- **安全警示**：
  - 严禁复制他人门禁/支付卡
  - 仅针对自有或已授权目标进行测试
  - 克隆卡片可能触发《刑法》第 285 条（非法侵入计算机信息系统罪）或第 287 条相关条款

### Ubertooth One
- **租借积分**：2 积分/周
- **定位**：开源蓝牙协议分析硬件，覆盖 2.4 GHz ISM 频段，支持 BR/EDR 与 BLE（Bluetooth Low Energy）。
- **核心功能**：
  - 被动嗅探蓝牙流量（需配合 `ubertooth-follow`、`ubertooth-btle`）
  - L2CAP/HCI 层面抓包，导出 PCAP 供 Wireshark 分析
  - BLE 连接劫持、广播包伪造、配对过程监听
- **典型场景**：
  - 蓝牙键鼠/耳机/手环通信分析
  - BLE 设备固件更新（OTA）拦截与逆向
  - 蓝牙定位/资产发现（配合 Kismet）
- **局限性**：BR/EDR 嗅探需同步跳频，成功率受距离/干扰影响；BLE 嗅探相对稳定。

### DFROBOT 开发板（Gravity 系列 / FireBeetle ESP32/ESP8266 等）
- **租借积分**：1 积分/周
- **定位**：面向创客与物联网原型开发的模块化开发板生态，主控常为 ESP32、ESP8266、STM32。
- **典型用途**：
  - 快速搭建 IoT 设备原型（传感器采集、MQTT 上云、OTA 升级）
  - 学习 Arduino / MicroPython / ESP-IDF 开发流程
  - 结合传感器模块（温湿度、光照、人体红外、继电器）做智能家居 Demo
  - 理解设备端固件结构，为后续固件提取/逆向（binwalk、Ghidra）打基础
- **扩展建议**：搭配树莓派做边缘网关，或作为 Proxymark3/Ubertooth 的便携供电/数据转发节点。

## P4wnP1 项目引用与资源链接

| 资源类型 | 链接/说明 |
|----------|-----------|
| **GitHub 官方仓库** | <https://github.com/mame82/P4wnP1>（含完整安装脚本、Payload 库、Web UI 源码） |
| **核心文档** | 仓库内 `docs/` 目录：硬件兼容性列表、Payload 编写指南、API 参考 |
| **社区 Payload 示例** | `P4wnP1/payloads/` 目录预置：HID 键盘注入、DNS 外带、SMB 中继、WiFi 凭证窃取等 |
| **适配硬件** | 官方推荐：Raspberry Pi Zero W / Zero 2 W + USB-A Addon Board；树莓派 4/3 需额外配置 USB OTG |
| **维护状态** | 项目近年更新频率降低，建议关注 Fork 版本（如 `RoganDawes/P4wnP1_A.L.O.A` 增加了更多红队功能） |

> **学习建议**：租借成员可先在 P4wnP1 Web UI 中体验现成 Payload，再阅读 `payloads/` 目录下的 `.js`/`.txt` 源码理解 Ducky Script 与 JS 混合编程模式，最后尝试编写自定义 Payload 或移植到原生 USB Gadget 方案。

## 积分获取途径

| 方式 | 说明 |
|------|------|
| 撰写心得体会 | 租借归还后提交使用报告/技术笔记（Markdown 格式） |
| 参加线下培训 | 出席社团周培训（如 RE、Crypto、PWN、Web 等专题） |
| 协助排版/运营 | 协助公众号排版、活动组织、设备维护 |
| 做技术分享 | 线下分享会/Lightning Talk 展示项目成果 |

> 社团历史培训专题可回溯：[[0w1club-week11-crypto-re-pwn-training]]、[[0w1club-ctf-re-writeup-beginner-challenges]]、[[reverse-engineering-beginner-learning-path]]、[[0w1club-week8-raspberry-pi-training]]（第八期萌新培养「极客之旅——PI的有趣玩法」，含树莓派 3 租借计划宣讲）。

## 租借流程与合规要求

1. **登记预约**：在社团群/文档登记设备、预计周数。
2. **签署免责声明**：纸质/电子签名确认：
   - 设备损坏/丢失按原价赔偿
   - 仅用于合法授权测试、教学研究
   - 不得用于攻击第三方系统、窃取数据、破坏设施
3. **领取与归还**：约定时间地点面交，现场核对配件完整性。
4. **逾期/违规**：超期扣积分，违规使用永久取消借用资格并上报学校网络安全管理部门。

## 法律合规底线

- **《中华人民共和国网络安全法》**（重点条款）：
  - 第 27 条：禁止为非法侵入、干扰计算机系统提供工具/程序
  - 第 28 条：禁止窃取、泄露个人信息
  - 第 44 条：网络运营者需建立安全管理制度
  - 第 63 条：违规处罚（警告、罚款、吊销许可、刑事责任）
- **《刑法》相关罪名**：
  - 第 285 条：非法侵入计算机信息系统罪
  - 第 286 条：破坏计算机信息系统罪
  - 第 287 条：利用计算机实施其他犯罪

> **核心原则**：知其功道，亦知其守道。所有硬件仅为**防御视角研究、授权渗透测试、教学演示**服务。

## 交叉引用导航

| 方向 | 相关页面 |
|------|----------|
| 无线/射频安全 | [[crypto-basics-xor-stream-cipher-tutorial]]（流密码与 WEP 弱点）、[[phishing-website-creation-tutorial]]（物理社工拓展） |
| 逆向/固件分析 | [[reverse-engineering-beginner-learning-path]]、[[ida-pro-tips-plugins-python]]、[[binary-ninja-ollvm-deobfuscation]] |
| 二进制利用/PWN | [[rop-linux-x86-beginner-tutorial]]、[[mtctf-2021-pwn-writeup]]、[[xihulunjian-2020-iot-pwn3-ezarmpwn-writeup]] |
| 浏览器/V8 漏洞 | [[v8-issue-944062-gc-arbitrary-write]]、[[v8-turbofan-changeint32toint64-1day-analysis]]、[[google-ctf-2021-full-chain-v8-exploitation]] |
| 内核/硬件底层 | [[linux-kernel-hardening-mechanisms]]、[[oo7-spectre-defense-binary-analysis]]、[[d3ctf-2021-d3dev-qemu-escape-writeup]] |
| 代码分析/克隆 | [[sourcerercc-code-clone-detection]] |
| BadUSB 双平台对比 | [[badusb-hid-attack-arduino-leonardo]]（Arduino Leonardo 与树莓派 Zero W 实战对比、MITRE ATT&CK 映射、纵深防御） |
| 树莓派培训回顾 | [[0w1club-week8-raspberry-pi-training]]（第八期萌新培养预告，含租借计划宣讲） |

## 结语

0w1硬件图鉴以“低门槛、高上限、重合规”为宗旨，把原本昂贵、难获取的专业安全硬件变为社团成员可触达的学习资源。欢迎大家积累积分、借用设备、产出技术笔记，在**合法合规**前提下把手伸向三次元，探索软硬结合的安全边界。

---

> 页面维护：0w1Club 知识库策展组  
> 更新周期：随设备采购/规则调整同步更新  
> 来源归档：微信公众号「0w1Club」历史推文《0w1硬件图鉴》《初探BadUSB》

## 来源

- [3072-201906-202301_23](../sources/3072-201906-202301_23.md)
