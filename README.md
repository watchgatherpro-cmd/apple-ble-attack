# ESP32-S3 BLE 弹窗攻击器（apple-ble-attack）

<div align="center">

**基于 ESP32-S3 + NimBLE 的蓝牙低功耗（BLE）广告弹窗渗透测试工具**

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue)
![Framework](https://img.shields.io/badge/Framework-ESP--IDF%20v5.x-green)
![BLE](https://img.shields.io/badge/BLE-NimBLE-purple)
![Version](https://img.shields.io/badge/Version-v2.1-orange)

</div>

> 通过伪造各大厂商消费级蓝牙设备的 BLE 广播包，让附近的手机、电脑、平板弹出"设备配对 / 连接"系统弹窗。适用于蓝牙协议安全研究、渗透测试教学、设备弹窗机制演示。

---

## 目录

- [项目简介](#项目简介)
- [功能特性](#功能特性)
- [硬件需求](#硬件需求)
- [快速上手](#快速上手)
- [Web 控制界面](#web-控制界面)
- [攻击目标与协议原理](#攻击目标与协议原理)
- [攻击模式与延时策略](#攻击模式与延时策略)
- [架构设计](#架构设计)
- [代码结构](#代码结构)
- [HTTP API 接口](#http-api-接口)
- [配置说明](#配置说明)
- [版本历史](#版本历史)
- [免责声明](#免责声明)

---

## 项目简介

本项目是一个运行在 **ESP32-S3** 上的 BLE 广告弹窗攻击器（也常被称作 "Apple BLE Attack"、"蓝压" / "蓝牙弹窗压力测试"）。

其核心原理是：BLE 广播（Advertising）本身是**无连接、无需授权**的——任何设备都可以对外发送广播包。本项目伪造各类知名品牌设备的广播载荷，例如 AirPods、AirTag、Apple Watch、Galaxy Buds、Pixel Buds、Xbox 手柄、Surface 配件等，并配合**每次广播更换随机 MAC 地址**，从而让系统无法去重，反复触发系统的配对/连接弹窗。

本项目从早期单一的苹果弹窗版本迭代而来，目前已扩展为覆盖 **Apple / Android / Samsung / Huawei / Xiaomi / Microsoft** 六大平台的多目标攻击器，并带有一个完善的手机 Web 控制界面。

> **用途声明**：本项目用于蓝牙协议研究与安全教学。公共场合对他人使用会造成骚扰，请勿滥用。

---

## 功能特性

- 🎯 **6 大平台攻击目标**：Apple（iOS/macOS）、Android（Google Fast Pair）、Samsung Galaxy、Huawei HarmonyOS、Xiaomi MIUI、Microsoft Windows（Swift Pair）
- 🔀 **随机 MAC 地址**：每次广播前生成随机静态 MAC，绕过系统去重机制，让弹窗连续弹出
- ⚡ **双攻击模式**：固定延时模式（用户自定义）+ 随机延时模式（按平台智能优化）
- 📱 **手机 Web 控制界面**：中英文双语、目标切换、延时滑杆、一键启停、LED 控制、实时数据包/错误计数统计
- 🖥️ **WiFi SoftAP 远程控制**：设备开机即广播开放热点 `Evil-Control`，手机连上即可控制
- 💡 **RGB LED 状态指示**：紫色=待机、绿色=固定模式攻击、蓝色=随机模式攻击
- 🔧 **NimBLE 高性能广播**：攻击任务钉在 Core 1，与 WiFi 射频隔离，最大发射功率（+9dBm）
- 📊 **实时统计**：数据包发送数、错误数、运行时长

---

## 硬件需求

| 项目 | 说明 |
|------|------|
| 主控 | **ESP32-S3**（本项目基于 ESP32-S3-N16R8，16MB Flash / 8MB PSRAM） |
| 状态灯 | WS2812 RGB LED（接 **GPIO 48**，即 ESP32-S3 DevKitM 板载灯，可在代码中修改） |
| 供电 | USB 供电即可（建议 5V/500mA+） |
| 其他 | 无外接硬件，全部使用板载资源 |

> 注：板载 LED 的引脚与型号因开发板而异，若你的板子不同，修改 `main/main.c` 中的 `LED_GPIO` 宏即可。

**依赖组件**（由 ESP-IDF 组件管理器自动拉取）：

- `espressif/led_strip ^2.0.0` —— WS2812 驱动（通过 RMT 外设）

---

## 快速上手

### 1. 环境准备

需要 **ESP-IDF v5.x** 开发环境（v4.1 及以上也可）。推荐使用官方安装脚本或 VS Code 的 ESP-IDF 插件。

### 2. 编译

```bash
# 使用 IDF 环境（Windows 下打开 ESP-IDF PowerShell / Linux 下 source export.sh）
idf.py set-target esp32s3
idf.py build
```

### 3. 烧录

```bash
idf.py -p COM3 flash monitor    # 请将 COM3 替换为实际串口
```

### 4. 使用

1. 设备上电后，手机会搜索到名为 **`Evil-Control`** 的开放 WiFi 热点，连接它
2. 手机浏览器访问 **`http://192.168.4.1`**，进入控制界面
3. 选择目标平台 → 点击「Start Fixed Mode」或「Start Random Mode」即可开始攻击
4. 点击「Stop」停止

---

## Web 控制界面

设备开机即作为 SoftAP 启动 Web 服务器，控制界面具备以下功能：

| 控件 | 功能 |
|------|------|
| **Target Platform**（目标平台） | 下拉框切换 6 大攻击目标，切换时自动带入该平台推荐延时 |
| **Delay**（延时滑杆） | 调整固定模式下的广播间隔（20~1000ms） |
| **Start Fixed Mode** | 固定延时模式攻击 |
| **Start Random Mode** | 随机延时模式攻击 |
| **Stop** | 停止攻击 |
| **Toggle LED** | 开关状态指示灯 |
| **EN / 中文** | 界面语言切换 |
| **统计面板** | 实时显示 PACKETS（发送包数）/ ERRORS（错误数）/ UPTIME（运行时长） |

界面会在每次操作后自动轮询 `/status` 接口刷新状态（2 秒间隔），并同步显示当前目标、延时和攻击状态。

---

## 攻击目标与协议原理

所有广播载荷定义在 `main/devices.h` 中，各平台协议如下：

### 1. Apple（iOS / iPadOS / macOS）

- **厂商 ID**：`0x004C`（Apple Inc.）
- **协议**：Proximity Pairing / Nearby Info 等 Apple 私有协议
- **载荷分两类**：
  - **31 字节设备载荷**（`DEVICES`）：AirPods 全系列、AirPods Pro/Max、Beats 全系列 —— 触发"AirPods 连接"类弹窗
  - **23 字节系统载荷**（`SHORT_DEVICES`）：**"Set up New iPhone"、"Connect to iCloud"、"Transfer Number"**、Apple TV 配对、HomeKit 设置、MagSafe、Vision Pro、AirTag 等 —— 优先级更高、干扰性更强
- **建议延时**：40~120ms（随机模式，见下）

### 2. Android / Google Fast Pair

- **Service UUID**：`0xFE2C`（Google LLC）
- **协议**：Google Fast Pair，设备通过 3 字节 **Model ID** 识别
- **载荷**：Pixel Buds 系列、JBL、Sony WF/WH 系列、Bose QC、Nothing Ear、Realme、OnePlus 等
- **建议延时**：100~200ms（固定）

### 3. Samsung Galaxy

- **厂商 ID**：`0x0075`（Samsung Electronics）
- **载荷**：Galaxy Buds 全系列（Pro / 2 Pro / Live / 2）、Galaxy Watch 4/5/6、Galaxy SmartTag / Plus
- **建议延时**：120~180ms（固定）

### 4. Huawei（HarmonyOS）

- **厂商 ID**：`0x027D`（Huawei Technologies）
- **协议**：HarmonyOS 分布式设备发现协议
- **载荷**：FreeBuds 3/4/Pro/Pro 2/5、Watch GT 3、鼠标、通用 HarmonyOS 发现包
- **建议延时**：~150ms（固定）

### 5. Xiaomi（MIUI）

- **厂商 ID**：`0x038F`（Xiaomi Inc.）
- **协议**：MIUI+ 跨设备连接协议
- **载荷**：小米 Buds 3/4 Pro、Air 2 Pro、FlipBuds、Redmi Buds 4 Pro、Watch S1/S2、Smart Band 7、MIUI+ 连接
- **建议延时**：80~150ms（随机）

### 6. Microsoft Windows（Swift Pair）

- **厂商 ID**：`0x0006`（Microsoft）
- **协议**：Swift Pair（Beacon Type `0x03`），Windows 10/11 触发右下角 Toast 通知
- **载荷**：Surface Headphones / Earbuds / Pen / Precision Mouse / Keyboard、Xbox Controller、Arc Mouse，通过轮询不同 **Device Subtype** 并配合随机 MAC，让系统以为不断出现新设备
- **建议延时**：180~250ms（固定）

---

## 攻击模式与延时策略

系统内置两种攻击模式，由 `juice_task` 主循环实现：

### 固定模式（Fixed Mode）

- 完全按照用户在 Web 界面设定的延时执行（20~1000ms，默认 150ms）
- 适合希望稳定控制发包节奏的场景

### 随机模式（Random Mode）

- **Apple 目标**：`40~120ms` 极速脉冲
  - iOS 弹窗去重机制需要快速切换 MAC 才能持续触发，且 iOS 处理速度快，适合高速广播
- **Android / Samsung / Huawei / Xiaomi / Microsoft 目标**：`200~400ms` 慢速稳定
  - 这些系统需要广播信号**保持一段时间**才能完成协议解析、图标下载和弹窗展示
  - 若发射太快（如 40ms），手机还没来得及下载图标，设备就因更换 MAC 而"消失"了，弹窗反而无效

> 这一"分平台差异化延时"策略是该工具有效攻击数量的关键优化。

---

## 架构设计

```
┌─────────────────────────────────────────────────────────┐
│                     ESP32-S3 双核                       │
│                                                         │
│   Core 0                              Core 1            │
│  ┌───────────────┐    ┌───────────────┐    ┌─────────┐  │
│  │   WiFi SoftAP │    │   HTTP Server │    │ BLE 广播 │  │
│  │  (Evil-Control)│   │   (端口 80)    │    │ juice_task│ │
│  │  Channel 1    │    │  JSON API     │    │ (NimBLE) │  │
│  └───────────────┘    └───────────────┘    └─────────┘  │
│                                                         │
│   共享状态：EventGroup（攻击/随机/LED位）+ 互斥锁        │
└─────────────────────────────────────────────────────────┘
```

### 关键设计点

- **任务钉核**：攻击任务 `xTaskCreatePinnedToCore(..., 1)` 绑定 Core 1，WiFi 在 Core 0，避免两者竞争射频（WiFi 与 BLE 共用 2.4GHz 频段）
- **WiFi 让路**：SoftAP 固定在信道 1（避开 BLE 广播信道 37/38/39），并开启 `WIFI_PS_MIN_MODEM` 低功耗模式、限制 WiFi 发射功率为 11dBm，为 BLE 广播预留射频资源
- **高优先级 + 大功率**：BLE 任务使用最高优先级，并将广播功率设为最大（`ESP_PWR_LVL_P9` / +9dBm），最大化广播距离
- **同步原语**：用 `EventGroup` 代替多个 volatile 全局变量（攻击中/随机模式/LED 开关），配置用互斥锁保护，减少内存与上下文切换开销
- **随机静态地址**：每次广播前调用 `ble_hs_id_set_rnd()` 生成新的随机静态 MAC（`addr[0] |= 0xC0`），是绕过去重、保证连续弹窗的核心
- **NimBLE 而非 Bluedroid**：NimBLE 为 BLE-only 轻量主机栈，内存占用小、广播性能好，适合高频率广告广播

---

## 代码结构

```
aht30-s3-n16r8/
├── main/
│   ├── main.c              # 主程序：初始化、Web服务器、攻击任务、UI 页面
│   ├── devices.h           # 各平台 BLE 广播载荷数据库
│   ├── CMakeLists.txt      # 主组件构建配置
│   └── idf_component.yml   # 组件依赖（espressif/led_strip）
├── managed_components/     # 组件管理器自动拉取的依赖（led_strip）
├── CMakeLists.txt          # 项目构建配置
├── sdkconfig               # 编译生成的配置（.gitignore 已忽略）
└── README.md
```

### 主程序流程（`main.c`）

```
app_main()
├── 1. 初始化 NVS 闪存（必要时擦除重建）
├── 2. 创建事件组 + 配置互斥锁（默认启用 LED）
├── 3. 初始化 WS2812 LED（GPIO 48，失败则降级继续）
├── 4. 启动 WiFi SoftAP（Evil-Control，开放热点，信道1）
├── 5. 启动 HTTP Web 服务器（注册 /status /start_fixed 等接口）
├── 6. 初始化 NimBLE 主机栈
└── 7. 创建 juice_task 攻击任务（钉在 Core 1，最高优先级）

juice_task（攻击主循环）
└── 当攻击标志置位时，循环：
    ├── 停止上一次广播（若仍在广播）
    ├── 按目标平台随机挑选广播载荷
    ├── 生成新的随机静态 MAC
    ├── 设置广播数据 + 启动非可连接可发现广播
    ├── 根据模式计算延时（固定：用户设定 / 随机：按平台 40~400ms）
    └── vTaskDelayUntil 精确等待
```

---

## HTTP API 接口

设备作为 SoftAP 的网关 IP 为 `192.168.4.1`，Web 服务器监听 80 端口。

| 方法 | 路径 | 参数 | 说明 |
|------|------|------|------|
| GET | `/` | - | 返回控制界面 HTML |
| GET | `/status` | - | 返回 JSON 状态：`{active, led, delay, rnd, target, packets, errors}` |
| GET | `/set_target` | `val=0~5` | 切换攻击目标（0=Apple,1=Android,2=Samsung,3=Huawei,4=Xiaomi,5=Microsoft） |
| GET | `/set_delay` | `val=20~1000` | 设置固定模式延时（毫秒，自动钳位在 20~1000） |
| GET | `/start_fixed` | - | 开始固定模式攻击 |
| GET | `/start_rnd` | - | 开始随机模式攻击 |
| GET | `/off` | - | 停止攻击 |
| GET | `/toggle_led` | - | 开关 LED，返回 `1` / `0` |

**`/status` 返回示例**：

```json
{
  "active": 1,
  "led": 1,
  "delay": 150,
  "rnd": 0,
  "target": 0,
  "packets": 12845,
  "errors": 0
}
```

---

## 配置说明

常用宏定义集中在 `main/main.c` 顶部「配置区域」：

| 宏 | 默认值 | 说明 |
|----|--------|------|
| `WIFI_SSID` | `"Evil-Control"` | 控制热点名称 |
| `WIFI_PASS` | `""`（空） | 热点密码，留空为开放网络，非空则自动切换为 WPA2-PSK |
| `MAX_STA_CONN` | `4` | 最大连接设备数 |
| `LED_GPIO` | `48` | 状态 LED 引脚（WS2812） |
| `DEFAULT_DELAY` | `150` | 默认固定延时（ms） |
| `MIN_DELAY` / `MAX_DELAY` | `20` / `1000` | 延时范围（ms） |
| `BLE_TASK_PRIORITY` | `configMAX_PRIORITIES-2` | BLE 任务优先级 |
| `BLE_TASK_STACK_SIZE` | `4096` | BLE 任务栈大小 |
| `JUICE_TASK_PRIORITY` | `configMAX_PRIORITIES-1` | 攻击任务优先级（最高） |
| `JUICE_TASK_STACK_SIZE` | `6144` | 攻击任务栈大小 |

> 注意：`/set_delay` 会在服务端自动将值钳位到 `MIN_DELAY`~`MAX_DELAY` 之间。

---

## 版本历史

| 版本 | 提交 | 说明 |
|------|------|------|
| v2.1（当前） | `d9e0f57` | 新增 Windows（Swift Pair）弹窗，优化随机延时攻击策略 |
| v2.1 | `c4abb8d` | 新增 Android/Samsung/Huawei/Xiaomi 多平台弹窗，优化有效攻击数量 |
| v2.0 | `ced7a8e` | 苹果弹窗攻击重构 |
| v2.0-Pro | `c6f4a73` | 增加网页 WiFi 控制 |
| - | `b18496d` | 增加灯光控制 |
| v1.x | `47b9065` | 最初的"苹果手机蓝牙弹窗压力测试" |

其他历史分支：`wifi嗅探`（渗透测试多功能终端）、`自定义wifi名字"霸屏"` 等实验功能。

---

## 免责声明

**本项目仅供安全研究、协议学习与渗透测试教学使用。**

- BLE 广播是公开、无连接的数据传输，本工具仅伪造广播载荷触发系统通知，不涉及入侵、窃密或系统破坏
- 请在**自有设备**或**已获授权**的环境中测试
- **禁止**在公共场合、未获授权的情况下对他人设备开启攻击，由此产生的后果由使用者自行承担
- 蓝牙弹窗机制随系统版本更新可能变化，不同系统版本的实际弹窗效果可能存在差异

---

**开发环境**：ESP-IDF v5.x / Windows 11 / ESP32-S3-N16R8
**作者**：amoption
