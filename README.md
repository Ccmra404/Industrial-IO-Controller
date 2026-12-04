<div align="center">

# 基于 STM32F103CBT6 的工业 RS485 IO 控制与模块化硬件套件

**1 块主控板 · 2 块强电扩展板 · 1 块 USB-RS485 调试工具板**

![MCU](https://img.shields.io/badge/MCU-STM32F103CBT6-03234B?style=flat-square)
![Bus](https://img.shields.io/badge/Bus-RS485%20%2F%20Modbus%20RTU-007ACC?style=flat-square)
![Isolation](https://img.shields.io/badge/Isolation-24V%20%2F%20100V%20%2F%204800Vrms-2E8B57?style=flat-square)
![EDA](https://img.shields.io/badge/EDA-EasyEDA%20Pro-1E90FF?style=flat-square)
![DRC](https://img.shields.io/badge/PCB%20DRC-0%20Error%20%2F%200%20Warning-28A745?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

面向工业多通道数据采集与大功率开关控制场景设计的模块化硬件系统。通过将 **100V/30A 霍尔电流采样** 与 **12 路 250VAC/10A 继电器** 拆分为独立扩展板，实现强弱电物理分层、主控零返工按需扩展，并统一全套 `3.81 mm` 插拔端子与 `0805` 阻容料号体系。

---

## 系统架构

```mermaid
flowchart LR
    PC["上位机 / PC"] <-->|"USB ↔ RS485<br/>(已实测 460.8kbps / Modbus)"| U485["USB-485 转换板<br/>(已打样实测)"]
    U485 <-->|"RS485 差分总线<br/>(MAX3485 + SM712)"| MAIN["STM32F103CBT6 主控板<br/>82×82 mm · 6DI / 12DO / 4AD"]
    HALL["4 路霍尔电流采样板<br/>134×71 mm · 100V / 30A"] -->|"4× 0~5V 模拟信号<br/>(AD1~AD4, 10k/10k 分压)"| MAIN
    MAIN -->|"12× 24V 隔离高边驱动<br/>(OUT1~OUT12, 3.81-2P)"| RELAY["12 路继电器扩展板<br/>210×76 mm · G2R-1 10A/250VAC"]
```

## 套件总览（2026-12-04）

| 模块 | 尺寸 / 层数 | 核心规格与关键指标 | 当前状态 | 文档 |
| :--- | :---: | :--- | :---: | :---: |
| **1. 主控板**<br>`STM32F103CBT6-RS485控制板` | `82 × 82 mm`<br>双层 1oz | `STM32F103CBT6`、24V 隔离供电、`6DI + 12DO + 4AD`、RS485（`MAX3485` + `SM712`）、USB（`CH340K`）+ SWD | 0-DRC 定版，已归档 BOM 与验收文档 | [说明](./hardware/eda/rs485-io-board/README.md) · [验收](./docs/specifications/RS485控制板-STM32F103CBT6定版验收-20261130.md) |
| **2. 高压电流采样扩展板**<br>`4路霍尔电流采样板` | `134 × 71 mm`<br>双层 | 4 路 `100 V / 30 A` 隔离采样（`CH704050CT` ±50A / 4800 Vrms）、65A 端子 + 双面 `6 mm` 全绿油宽铜 + `17.8 mm` 隔离带 | 物理+网表全项 DRC `0 / 0` 定版（待打样） | [说明与 BOM](./hardware/eda/hall-4ch-board/README.md) |
| **3. 功率输出扩展板**<br>`12路继电器扩展板` | `210 × 76 mm`<br>双层 1oz | 1×12 工业长条形、`G2R-1` 24VDC（`10 A @ 250 VAC / 30 VDC`）、`14.25 mm` 隔离带、`SS34` 续流 + 状态灯 + `COM/NO/NC` | 物理+网表全项 DRC `0 / 0` 定版（待打样） | [说明与 BOM](./hardware/eda/relay-12ch-board/README.md) |
| **4. 配套调试工具板**<br>`USB-485转换板` | 双层 | PC 端 USB 转 RS485 差分通信转换，带收发 LED 与 5-213 壳体适配 | **已打样焊接并实测通过**（`9600~460800 bps` & Modbus 100/100 零丢包） | [联调记录](./hardware/eda/usb-rs485-converter/README.md) · [复核意见](./docs/USB转RS485通信检测报告-硬件复核意见_2026-12-02.md) |

---

## 硬件 3D 渲染与 2D 版图预览

### 1. 主控板：`STM32F103CBT6-RS485控制板`（`82 × 82 mm`）

| 3D 正面渲染 | 3D 背面渲染 |
| :---: | :---: |
| ![Main 3D Top](./docs/images/main-3d-top.jpg) | ![Main 3D Bottom](./docs/images/main-3d-bottom.jpg) |
| **2D 正面（Top Layer）** | **2D 背面（Bottom Layer，实物正视）** |
| ![PCB Top](./docs/images/pcb-top.png) | ![PCB Bottom](./docs/images/pcb-bottom.png) |

---

### 2. 高压电流采样扩展板：`4路霍尔电流采样板`（`134 × 71 mm`，100V / 30A）

| 3D 正面渲染 | 2D PCB 版图 |
| :---: | :---: |
| ![Hall 3D Top](./docs/images/hall-4ch-3d-top.jpg) | ![Hall 4ch 2D PCB](./docs/images/hall-4ch-pcb.png) |

<details>
<summary>点击展开 3D 背面渲染（丝印与宽铜隔离带）</summary>

![Hall 3D Bottom](./docs/images/hall-4ch-3d-bottom.jpg)

</details>

---

### 3. 功率输出扩展板：`12路继电器扩展板`（`210 × 76 mm`，G2R-1 24VDC）

| 3D 正面渲染 | 2D PCB 版图 |
| :---: | :---: |
| ![Relay 3D Top](./docs/images/relay-12ch-3d-top.png) | ![Relay 2D PCB](./docs/images/relay-12ch-pcb.png) |

<details>
<summary>点击展开 12 路继电器原理图</summary>

![Relay 12ch Schematic](./docs/images/relay-12ch-sch.png)

</details>

---

### 4. 配套通信工具板：`隔离 RS485 转 USB`（已打样焊接并实测通过）

<div align="center">

![USB-RS485 3D](./docs/images/usb-rs485-3d.jpg)

*双板 `9600 / 115200 / 460800 bps` 对测 100% 通过 · 对接单片机从板 Modbus RTU 8B 帧 `100 / 100` 零丢包*

</div>

---

## 核心工程设计亮点

- **多级电源保护与强弱电物理隔离**
  - 主控板 `24 V` 入口经 `12 A` 保险 + `P-MOS` 防反接 + `SMBJ33A` TVS → `WRB2405S-3WR2` 隔离转 `5 V`；`24GND` 与逻辑 `GND` 保持 `≥ 2.4 mm` 隔离沟；`TPS2113A` 双电源无缝切换 `5 V / USB_5V` → `AMS1117-3.3`。
  - 霍尔采样板针对 `100 V / 30 A` 直流一次侧，采用 `65 A` 大电流端子 + 双面 `6.0 mm` 实心宽铜（全绿油不开阻焊窗防调试误触）+ **`17.8 mm`** 无铜隔离带；继电器扩展板线圈与触点间保留 **`14.25 mm`** 无铜隔离带。
- **信号完整性与可制造性（DFM）**
  - RS485（`MAX3485ESA` + `SM712` ESD + 可选 `120 Ω` 终端）差分等长差 `0.01 mil`；USB（`CH340K`）差分等长差 `0.03 mil`；8 MHz 晶振顶底层严格挖空避让。
  - 3 块控制/扩展板统一采用 `LAIL-PTB3.81` 2P/3P 弯插接插件与 `0805` 阻容/二极管料号体系，支持免返工即插扩展并大幅压缩 BOM 物料种类。
  - 全板 45° 钝角倒角走线、全泪滴、过孔盖油、正反面通道与极性丝印、四角 `R = 3 mm` 圆角及 M3 非金属化安装孔。
- **实测排障闭环**
  - 完成两块 `USB-485转换板` 实物焊接及 `9600 / 115200 / 460800 bps` 双向对测；联调 `STC12` 单片机从板定位并修正三线端子线序差异，实现 Modbus RTU 8 字节帧 `100 / 100` 零丢包通信。

---

## 仓库目录与快速入口

```text
.
├── docs/
│   ├── images/                   # 各板 3D 渲染图与 2D PCB/原理图预览
│   ├── specifications/           # 主控板定版验收与 STM32 完整引脚定义表
│   └── USB转RS485通信检测报告-硬件复核意见_2026-12-02.md
├── hardware/
│   ├── eda/
│   │   ├── rs485-io-board/       # 主控板硬件说明与标准 BOM (38 项)
│   │   ├── hall-4ch-board/       # 4路霍尔电流采样板说明、BOM 与 ADC 换算公式
│   │   ├── relay-12ch-board/     # 12路继电器扩展板说明与 BOM
│   │   └── usb-rs485-converter/  # USB-485 转换板实测记录
│   └── manufacturing/            # 生产资料目录说明（Gerber 本地按需导出）
├── firmware/                     # 嵌入式固件
├── tests/                        # 测试计划与报告
└── README.md
```

- 主控板完整引脚/逻辑极性表：[RS485控制板-STM32F103CBT6定版验收-20261130.md](./docs/specifications/RS485控制板-STM32F103CBT6定版验收-20261130.md)
- 主控板标准 BOM：[BOM-20261130.csv](./hardware/eda/rs485-io-board/BOM-20261130.csv)

## 开源协议与说明

- 4 块板子的 嘉立创EDA 专业版原生工程（原理图 + PCB，`.eprj2` / `.eprj3`）均已归档在 `hardware/eda/` 对应目录下，可直接导入 嘉立创EDA 专业版查看或二次修改。
- 本仓库基于 **[MIT License](./LICENSE)** 开源，使用时请自行做好高压/强电电气安全评估与测试验证。
