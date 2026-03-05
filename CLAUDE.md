# ARMqizhong V1.0 - STM32F1 多功能健康监测与环境感知系统

> 最后更新: 2026-03-05T14:30:37

---

## 项目愿景

基于 STM32F103C8T6 微控制器的嵌入式多功能监测系统，集成心率血氧检测（MAX30100）、温度测量（DS18B20）、光照强度采集（光敏电阻 + ADC）等功能，通过 OLED 显示屏实时展示数据，按键切换显示模式，蜂鸣器实现告警提示。

---

## 架构总览

| 属性 | 值 |
|---|---|
| MCU | STM32F103C8T6 (Cortex-M3, 72MHz) |
| Flash | 64KB (0x08000000 - 0x0800FFFF) |
| SRAM | 20KB (0x20000000 - 0x20004FFF) |
| IDE | Keil MDK-ARM (ARMCLANG V6.16) |
| HAL 版本 | STM32F1xx HAL Driver |
| CubeMX 配置 | ARMqizhong_V1.0.ioc |
| 编译输出 | HEX + AXF |

### 系统时钟

- HSE 8MHz 外部晶振, PLL x9 = 72MHz SYSCLK
- AHB: 72MHz, APB1: 36MHz, APB2: 72MHz
- ADC 时钟: PCLK2/6 = 12MHz

### 外设使用

| 外设 | 用途 | GPIO |
|---|---|---|
| USART1 | 调试串口 (115200 8N1) | PA9(TX), PA10(RX) |
| I2C2 | MAX30100 心率血氧传感器 | PB10(SCL), PB11(SDA) |
| ADC1_CH4 | 光敏传感器 (DMA 循环采集) | PA4 |
| TIM3_CH1 | PWM 输出 (DMA) | PA6 |
| GPIO(SW-I2C) | OLED SSD1306 显示屏 | PB6(SCL), PB7(SDA) |
| GPIO(1-Wire) | DS18B20 温度传感器 | PA2 (开漏) |
| GPIO(Input) | KEY1 按键 | PB8 (上拉) |
| GPIO(Input) | KEY2 按键 | PA15 (上拉) |
| GPIO(EXTI) | KEY3 按键 (下降沿中断) | PA0 (上拉) |
| GPIO(Output) | 蜂鸣器 | PC15 |
| GPIO(Output) | LED | PC13 |

---

## 模块结构图

```mermaid
graph TD
    A["ARMqizhong_V1.0<br/>项目根目录"] --> B["Core<br/>CubeMX 生成代码"]
    A --> C["bsp<br/>板级支持包（用户驱动）"]
    A --> D["Drivers<br/>ST HAL 库 + CMSIS"]
    A --> E["MDK-ARM<br/>Keil 工程文件"]

    B --> B1["Core/Src<br/>外设初始化 + main"]
    B --> B2["Core/Inc<br/>头文件"]

    C --> C1["app.c/h<br/>应用主逻辑"]
    C --> C2["oled.c/h<br/>OLED 显示驱动"]
    C --> C3["max30100.c/h<br/>心率血氧传感器"]
    C --> C4["ds18b20.c/h<br/>温度传感器"]
    C --> C5["guangzhao.c/h<br/>光照传感器"]
    C --> C6["key.c/h<br/>按键驱动"]
    C --> C7["beep.c/h<br/>蜂鸣器驱动"]

    D --> D1["STM32F1xx_HAL_Driver"]
    D --> D2["CMSIS"]

    click B1 "./Core/CLAUDE.md" "查看 Core 模块文档"
    click C1 "./bsp/CLAUDE.md" "查看 BSP 模块文档"
```

---

## 模块索引

| 模块路径 | 语言 | 职责 | 文件数 | 状态 |
|---|---|---|---|---|
| `Core/Src` + `Core/Inc` | C | CubeMX 生成的外设初始化代码（GPIO/ADC/DMA/I2C/USART/TIM）和系统入口 main.c | 约 16 个 (.c+.h) | 已扫描 |
| `bsp/` | C | 板级支持包：传感器驱动、显示驱动、按键、蜂鸣器、应用主逻辑 | 15 个 (.c+.h) | 已扫描 |
| `Drivers/STM32F1xx_HAL_Driver/` | C | ST 官方 HAL 库（由 CubeMX 引入，不建议修改） | 大量 | 跳过（库文件） |
| `Drivers/CMSIS/` | C/ASM | ARM CMSIS 核心支持（由 CubeMX 引入） | 大量 | 跳过（库文件） |
| `MDK-ARM/` | -- | Keil 工程文件、编译输出、启动文件 | -- | 仅索引 |

---

## 程序流程

```
main()
  |-- HAL_Init()
  |-- SystemClock_Config()        // HSE 8MHz -> PLL x9 -> 72MHz
  |-- MX_GPIO_Init()              // GPIO 初始化
  |-- MX_DMA_Init()               // DMA 初始化
  |-- MX_USART1_UART_Init()       // 串口 115200
  |-- MX_I2C2_Init()              // I2C2 100KHz (MAX30100)
  |-- MX_ADC1_Init()              // ADC1 CH4 连续 DMA
  |-- MX_TIM3_Init()              // TIM3 PWM
  |-- App_Init()                  // 用户应用初始化
  |     |-- Key_Init()
  |     |-- Beep_Off()
  |     |-- OLED_Init()
  |     |-- MAX30100_Init()
  |     |-- DS18B20_Init()
  |     |-- GUANGZHAO_Init()
  |
  |-- while(1)
        |-- App_Run()             // 按键检测 + 模式切换 + 数据采集显示
        |-- HAL_Delay(35ms)       // 主循环周期约 35ms
```

### 显示模式

| 模式 | 按键 | 传感器 | 告警条件 |
|---|---|---|---|
| 心率血氧 (HR/SpO2) | KEY1 | MAX30100 (I2C2) | 无 |
| 温度 (Temp) | KEY2 | DS18B20 (1-Wire, PA2) | 温度 > 30.0 C 时蜂鸣器间歇报警 |
| 光照 (Light) | KEY3 | 光敏电阻 (ADC1 CH4, PA4) | 光照 > 70% 时蜂鸣器间歇报警 |

---

## 运行与开发

### 构建

1. 使用 Keil MDK-ARM 5 打开 `MDK-ARM/ARMqizhong_V1.0.uvprojx`
2. 编译器: ARMCLANG V6.16
3. 编译宏: `USE_HAL_DRIVER`, `STM32F103xB`
4. Include 路径:
   - `../Core/Inc`
   - `../Drivers/STM32F1xx_HAL_Driver/Inc`
   - `../Drivers/STM32F1xx_HAL_Driver/Inc/Legacy`
   - `../Drivers/CMSIS/Device/ST/STM32F1xx/Include`
   - `../Drivers/CMSIS/Include`
   - `../bsp`
5. 输出: `MDK-ARM/ARMqizhong_V1.0/ARMqizhong_V1.0.hex`

### 烧录

- 使用 ST-Link/V2 或 J-Link 通过 SWD 接口烧录
- Keil 内置下载功能（Flash -> Download）
- 调试器驱动: UL2V8M.DLL

### CubeMX 重新生成

- 打开 `ARMqizhong_V1.0.ioc` 进行引脚和外设配置修改
- 重新生成代码时，用户代码位于 `USER CODE BEGIN/END` 标记之间的区域会被保留
- **注意**: `bsp/` 目录下的文件是纯用户代码，不受 CubeMX 管理

### 串口调试

- USART1: 115200 波特率, 8 数据位, 无校验, 1 停止位
- 已重定向 `printf`/`scanf` 到 USART1（见 `usart.c` 中的 `fputc`/`fgetc`）
- 传感器数据会通过 printf 输出到串口

---

## 测试策略

本项目为嵌入式裸机项目，无自动化测试框架。测试主要通过以下方式进行:

1. **串口日志**: 各模块通过 `printf` 输出调试信息到 USART1
2. **OLED 显示**: 实时显示传感器数据，可视化验证
3. **蜂鸣器反馈**: 告警功能的听觉验证
4. **Keil 调试器**: 通过 SWD 进行在线调试、断点、变量观察

---

## 编码规范

1. **命名约定**:
   - HAL 外设初始化函数: `MX_XXX_Init()` (CubeMX 生成)
   - BSP 驱动函数: `模块名_动作()` 如 `OLED_ShowString()`, `MAX30100_Init()`
   - 应用层函数: `App_Init()`, `App_Run()`
   - 宏定义: 全大写下划线分隔，如 `BEEP_GPIO_PORT`, `SKIP_ROM`

2. **文件组织**:
   - CubeMX 生成的代码放在 `Core/` 目录
   - 用户编写的驱动放在 `bsp/` 目录
   - 每个驱动模块一对 `.c/.h` 文件

3. **注释规范**:
   - CubeMX 区域使用 `USER CODE BEGIN/END` 标记
   - 函数使用 `@brief/@param/@retval` 风格注释
   - 中文注释用于业务逻辑说明

4. **告警逻辑模式**: 使用阈值判定 + 间歇蜂鸣 (500ms 间隔) + OLED 显示警告文字

---

## AI 使用指引

- 修改外设配置时，优先通过 `.ioc` 文件用 CubeMX 重新生成，不要直接修改 `Core/Src` 下的初始化代码
- 新增传感器驱动应放入 `bsp/` 目录，并在 `app.c` 中集成调用
- `bsp/app.c` 是主要的业务逻辑文件，新功能的集成点
- 注意 STM32F103C8 的资源限制: 64KB Flash, 20KB SRAM
- 1-Wire (DS18B20) 使用软件延时模拟时序，对时序敏感
- OLED 使用软件 I2C (GPIO 模拟)，与硬件 I2C2 (MAX30100) 不冲突
- 按键使用轮询 + 边沿检测方式（非中断驱动），在 `App_Run()` 中处理

---

## 变更记录 (Changelog)

| 日期 | 内容 |
|---|---|
| 2026-03-05 | 初始架构分析，生成 CLAUDE.md 索引文件 |
