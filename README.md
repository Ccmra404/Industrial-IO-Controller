# 基于 STM32F103CBT6 的 RS485 工业 IO 控制板

工业多通道 IO 控制器项目仓库，用于集中管理产品需求、硬件设计、嵌入式固件、测试记录和生产资料。

> **项目状态（2026-11-30）：** 主控板（`STM32F103CBT6`，`82 × 82 mm` 双层 1oz）硬件已完成定版并通过实时 DRC **`0 / 0`**，工程文件、标准 BOM 与完整引脚定义已归档，可进入打样与固件开发阶段。

## PCB 硬件预览（正反面）

| 正面（Top Layer） | 背面（Bottom Layer，实物正视） |
| :---: | :---: |
| ![PCB Top](./docs/images/pcb-top.png) | ![PCB Bottom](./docs/images/pcb-bottom.png) |

### 核心硬件规格速览

- **主控与时钟**：`STM32F103CBT6`（LQFP-48，外部 `8 MHz` 无源晶振 `X1`，顶底层严格无铺铜避让）
- **电源与隔离**：`24 V` 单路输入（`12 A` 保险 + `P-MOS` 防反接 + `SMBJ33A`）→ `WRB2405S-3WR2` 隔离转 `5 V`；`24GND` 与逻辑 `GND` 保持 `>= 2.4 mm` 严格隔离；`TPS2113A` 双选 `5 V / USB_5V` → `AMS1117-3.3`
- **工业 IO 与接口**：
  - **6 路 24 V 光耦隔离输入**（`IN1 ~ IN6`，`LTV-247-G` SOP-16）
  - **12 路 24 V 光耦 + P-MOS 隔离高边输出**（`OUT1 ~ OUT12`）
  - **4 路 AD 采样**（`AD1 ~ AD4`，`1/11` 分压，覆盖 `0 ~ 24 V` / 满量程 `36.3 V`）
  - **RS485 通信**（`MAX3485ESA` + `SM712` ESD + `120 Ω` 可选终端跳线，`A1/B1` 差分等长差 `0.01 mil`）
  - **USB 调试口**（`CH340K` 3.3V，`UD+/UD-` 差分等长差 `0.03 mil`）+ **SWD 调试口**（`J6`）
- **快速入口**：
  - 定版验收与 **STM32 完整引脚/逻辑极性表**：[RS485控制板-STM32F103CBT6定版验收-20261130.md](./docs/specifications/RS485控制板-STM32F103CBT6定版验收-20261130.md)
  - 硬件方案说明：[hardware/eda/rs485-io-board/README.md](./hardware/eda/rs485-io-board/README.md)（原生 `.eprj2` 工程仅本地保存，不随公开仓库提交）
  - 全板标准 BOM（38 项）：[BOM-20261130.csv](./hardware/eda/rs485-io-board/BOM-20261130.csv)

## 仓库结构

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/       # 缺陷与设计任务模板
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── images/               # PCB 正反面预览图
│   ├── specifications/       # 产品需求、引脚定义与定版验收文档
│   └── README.md
├── hardware/
│   ├── eda/rs485-io-board/   # 嘉立创定版工程（基于STM32F103CBT6的RS485工业IO控制板.eprj2）、标准 BOM 与硬件说明
│   └── manufacturing/        # 生产资料目录说明（Gerber 等按需本地导出）
├── firmware/                 # 嵌入式固件
├── tests/                    # 测试计划、记录与报告
├── tools/                    # 辅助脚本与开发工具
├── CONTRIBUTING.md
├── ROADMAP.md
└── README.md
```

## 协作流程

1. 在 GitHub Issues 中提出需求、缺陷或设计任务。
2. 设计变更在独立分支中完成，分支命名和提交规范见 [CONTRIBUTING.md](CONTRIBUTING.md)。
3. 提交 Pull Request，说明变更原因、影响范围、验证方法和未完成事项。
4. 硬件变更应检查原理图/ERC、PCB/DRC、器件封装、接口、电源及保护设计。
5. 固件变更应提供构建方式、测试结果和兼容性说明。
6. 未完成必要验证的设计不得标记为已验证或可量产。

## 重要说明

- 不要提交密码、访问令牌、私钥、个人采购订单或地址等敏感信息。
- **公开仓库不等于自动授予开源许可。** 当前仓库未添加 LICENSE；授权方式需由项目维护者确认后再添加。
