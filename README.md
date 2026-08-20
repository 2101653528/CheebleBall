# CheebleBall 球形机器人硬件平台

<p align="center">
  <img src="https://img.shields.io/badge/MCU-STM32F030C8T6-blue?style=flat-square&logo=stmicroelectronics" />
  <img src="https://img.shields.io/badge/EDA-嘉立创EDA-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Static_Current-<90μA-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" />
</p>

> 基于 STM32F030 的低功耗轻量化球形机器人旋转臂硬件系统，单臂重量仅 100g，静态电流低于 90μA。

<img width="1704" height="1279" alt="微信图片_20260615175526" src="https://github.com/user-attachments/assets/e1159e0f-3506-4851-9a59-66f181609256" />


  <i>球形机器人旋转臂 PCB 实物图（嘉立创EDA设计，双面板）</i>
</p>

---

## 项目背景

本项目在导师指导下，与研究生团队合作完成球形机器人研发。我负责其中**单旋转臂的全流程硬件开发**，使用嘉立创EDA完成双面板设计，实现了低功耗、轻量化的硬件集成目标。

> **开源声明**：本项目为导师承接的外部委托开发项目。由于本人未获得任何报酬，且未签署保密协议或知识产权转让协议，故将硬件设计开源，以供学习交流。

---

## 系统架构

```mermaid
flowchart TB
    subgraph TOP["球形机器人旋转臂"]
        MCU["STM32F030C8T6<br/>主控MCU"]
        IMU["QMI8658A<br/>六轴传感器"]
        ALS["ALS-PT19<br/>环境光检测"]
        RGB["RGB LED<br/>状态指示"]
        MOTOR["有刷电机"]
        BAT["3.7V Li-Po<br/>300mAh"]
        KEY["用户按键"]
    end

    VIN["Type-C 5V"] --> CHG["SC4054H<br/>充电管理"]
    CHG --> BAT
    BAT --> LDO["XC6206P332<br/>3.3V LDO"]
    LDO --> VCC["VCC_3P3"]
    VCC --> MCU
    VCC --> IMU
    VCC --> ALS
    VCC --> RGB

    VIN --> LDO

    BAT --> SW["拨动开关"]
    SW --> DRV["TC118AH<br/>电机驱动"]
    DRV --> MOTOR

    MCU <-->|I2C PB6/PB7| IMU
    MCU <-->|ADC PA2| ALS
    MCU -->|PWM PB3/PB4| DRV
    MCU -->|PA6/7/PB0| RGB
    MCU <-->|PB10| KEY

    style TOP fill:#f0f8ff,stroke:#333
    style MCU fill:#dbeafe,stroke:#2563eb
    style IMU fill:#dcfce7,stroke:#16a34a
    style DRV fill:#fef3c7,stroke:#d97706
    style CHG fill:#fce7f3,stroke:#db2777
    style LDO fill:#e0e7ff,stroke:#4f46e5
```

---

## 硬件规格

| 模块 | 器件型号 | 功能说明 | 封装 |
|:---|:---|:---|:---|
| 主控 MCU | **STM32F030C8T6** | ARM Cortex-M0, 48MHz, 64KB Flash | LQFP-48 |
| 六轴传感器 | **QMI8658A** | 3轴加速度计 + 3轴陀螺仪 | LGA-14 |
| 电机驱动 | **TC118AH** | 有刷直流电机驱动 | SOIC-8 |
| 充电管理 | **SC4054H** | 单节锂电池线性充电管理 | SOT-23-5 |
| 线性稳压 | **XC6206P332MR** | 3.3V LDO 稳压 | SOT-23-3 |
| RGB LED | **TJ-S5050UG2W5TLCBRG-A5** | 5050 RGB 全彩状态指示 | 6P-SMD |
| 环境光传感 | **DYWH-ALS-PT19-315C** | 环境光强度检测 | SMD 1.7×0.8mm |
| 电源接口 | **TYPE-C 6P** | 供电 + 锂电池充电 | SMD |
| 电池 | **3.7V Li-Po 300mAh** | 系统供电 | 2.54mm 排针 |
| 用户按键 | **TS-1088R-02026** | 轻触开关 | SMD |
| 拨动开关 | **KH-4.5×4.5×7H-STM** | 电源/功能切换 | SMD 4.5×4.5mm |

---

## 核心设计亮点

### 1. 超低功耗设计 — 静态电流 < 90μA

- **MCU 休眠策略**：STM32F030 进入 Stop 模式，仅 I/O 唤醒与 RTC 保持
- **传感器低功耗模式**：QMI8658A 支持 On-Demand 采样，非测量时自动进入低功耗态
- **LDO 选型**：XC6206 静态电流仅 1μA 级，远优于常规 AMS1117
- **电源路径管理**：拨动开关物理切断电机驱动供电，避免待机漏电流
- **无 DCDC 架构**：全系统采用线性电源，消除 Buck/Boost 转换器的静态损耗与 EMI

### 2. 极致轻量化 — 单旋转臂 ~100g

- **双面板设计**：嘉立创EDA双面板，无盲埋孔，降低制造成本与重量
- **器件小型化**：0402/0603 阻容为主，传感器采用 LGA-14 微型封装
- **集成度优化**：Type-C 口兼具供电与充电，减少连接器数量
- **单臂独立**：旋转臂为独立硬件单元，含完整主控、传感、驱动、电源子系统

### 3. 电源保护与可靠性

- **锂电池充电保护**：SC4054H 内置过压、过流、温度保护
- **输入过压保护**：Type-C 入口预留 TVS 与限流设计
- **电机反电动势**：TC118AH 内置钳位二极管，抑制换向火花
- **电源隔离**：数字电源 (VCC_3P3) 与电机电源 (VCC) 分区布局，减少电机噪声耦合

---

## 接口与引脚分配

### 调试接口 (1×5 Pin Header)

| Pin | 信号 | 说明 |
|:---:|:---|:---|
| 1 | VCC_3P3 | 3.3V 供电 |
| 2 | SWCLK | SWD 时钟 (PA14) |
| 3 | SWDIO | SWD 数据 (PA13) |
| 4 | NRST | 复位 |
| 5 | GND | 地 |

### 外设引脚映射

| 功能 | STM32 引脚 | 外设连接 | 备注 |
|:---|:---:|:---|:---|
| I2C_SCL | PB6 | QMI8658A (SCL) | 10kΩ 上拉 |
| I2C_SDA | PB7 | QMI8658A (SDA) | 10kΩ 上拉 |
| 环境光 ADC | PA2 | ALS-PT19 | ADC 采样 |
| 充电状态 | PA1 | SC4054H (CHRG#) | 开漏输出，低电平充电中 |
| 插入检测 | PA3 | 分压检测 VIN | 判断 Type-C 是否接入 |
| 电机正转 | PB4 | TC118AH (INA) | PWM 调速 |
| 电机反转 | PB3 | TC118AH (INB) | PWM 调速 |
| RGB_R | PA6 | LED (R 通道) | 1kΩ 限流 |
| RGB_G | PA7 | LED (G 通道) | 1kΩ 限流 |
| RGB_B | PB0 | LED (B 通道) | 1kΩ 限流 |
| 用户按键 | PB10 | TS-1088R | 轻触开关，内部上拉 |

---

## 电源架构

```mermaid
flowchart LR
    VIN["Type-C 5V"] -->|充电路径| CHG["SC4054H<br/>充电管理"]
    CHG -->|4.2V| BAT["3.7V Li-Po<br/>300mAh"]
    CHG -.->|CHRG#| MCU["MCU<br/>充电指示"]

    VIN -->|直供路径| LDO["XC6206P332<br/>3.3V LDO"]
    BAT -->|电池供电| LDO
    LDO -->|VCC_3P3| DIG["数字电源域<br/>MCU / 传感器 / LED"]

    BAT -->|经开关| DRV["TC118AH<br/>电机驱动"]
    DRV -->|PWM| MOTOR["有刷电机<br/>独立供电域"]

    style VIN fill:#dbeafe,stroke:#2563eb
    style CHG fill:#fce7f3,stroke:#db2777
    style BAT fill:#dcfce7,stroke:#16a34a
    style LDO fill:#e0e7ff,stroke:#4f46e5
    style DIG fill:#f3e8ff,stroke:#9333ea
    style DRV fill:#fef3c7,stroke:#d97706
    style MOTOR fill:#fee2e2,stroke:#dc2626
```

**设计考量**：
- 电机驱动直接由电池供电，避免大电流切换对数字电源的纹波干扰
- LDO 为数字系统提供纯净 3.3V，保障传感器 ADC 精度
- 拨动开关位于电池→电机路径，关机时彻底切断电机待机电流

---

## 文件结构

```
CheebleBall-Hardware/
├── 📁 docs/                          # 文档与数据手册
│   ├── QMI8658A_规格书.pdf
│   ├── TC118AH_规格书.pdf
│   ├── SC4054H_规格书.pdf
│   ├── XC6206_规格书.pdf
│   ├── CMS32L051_数据手册.pdf        # 早期评估版本
│   └── stm32f030c8t6_datasheet.pdf
├── 📁 sch_pcb/                       # 原理图与 PCB
│   ├── SCH_Schematic1_2025-12-20.pdf # 原理图 PDF
│   ├── SCH_CheebleBall_2025-12-18.pdf
│   └── Netlist_Schematic1_2026-05-22.tel  # PCB 网表
├── 📁 firmware/                      # 固件参考 (如有)
│   └── ...
├── 📁 assets/                        # 图片与渲染
│   └── ...
└── README.md                         # 本文件
```

---

## 设计工具链

| 环节 | 工具 | 版本/说明 |
|:---|:---|:---|
| 原理图/PCB | 嘉立创EDA | 专业版，双面板设计 |
| PCB 制板 | 嘉立创 | 嘉立创紫，FR-4，无铅喷锡 |
| 焊接 | 手工焊接 + 回流焊台 | 0402 阻容、LGA 传感器 |
| 调试 | ST-Link V2 + Keil MDK | SWD 下载，单步调试 |
| 功耗测试 | 万用表 + 精密电阻法 | uA 级静态电流测量 |

---

## 性能参数

| 参数 | 指标 | 测试条件 |
|:---|:---|:---|
| 静态电流 | **< 90 μA** | MCU Stop 模式，传感器休眠，电机断电 |
| 工作电压 | 3.0V ~ 4.2V | 锂电池放电曲线 |
| 数字电源 | 3.3V ± 5% | XC6206 LDO 输出 |
| 电机驱动电流 | 最大 1A (持续) | TC118AH 峰值 1.5A |
| 单臂重量 | **~ 100g** | 含电池、PCB、电机、结构件 |
| 充电电流 | 约 500mA | SC4054H 典型值 |
| I2C 速率 | 400 kHz (Fast Mode) | QMI8658A 通信 |

---

## 待优化项

- [ ] 增加电池电量 ADC 分压检测
- [ ] 电机电流采样电阻 + 过流保护
- [ ] 陀螺仪数据融合算法（Madgwick/Mahony）验证
- [ ] 无线通信模块预留接口（SPI/UART）
- [ ] 四层板重构以进一步压缩尺寸

---

## License

本项目采用 **MIT License** 开源。

由于本项目为未获报酬的外部委托项目，且无任何保密协议约束，作者保留硬件设计开源的权利。代码与原理图可自由用于学习、研究和非商业用途。如需使用，请联系作者。

---

<p align="center">
   designed by <b>陈冠轩</b> | 汕头大学 通信工程
</p>
