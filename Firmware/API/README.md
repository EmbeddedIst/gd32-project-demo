# GD32H73x/75x API 参考索引

本 API 文档集覆盖工程 `Firmware` 目录中的全部 59 个 C 头文件，按头文件/模块拆分。

## 覆盖范围

- 标准外设库公开函数、宏/寄存器地址与位定义、常量、typedef 类型。
- GD32 设备头文件、系统接口与错误报告接口。
- 工程随附 CMSIS Cortex-M7、Cache/MPU 和编译器适配接口。
- 此目录按源码定义整理，不代表所有接口都会链接进固件；条件编译、芯片型号和链接器裁剪会影响最终 ELF。
- 未有源码注释的行为不作推测；电气和时序限制请以芯片参考手册为准。

## GD32 标准外设库

| 头文件 | 函数 | 宏 | 类型 | API 详情 |
|---|---:|---:|---:|---|
| `gd32h73x_75x_adc.h` | 55 | 340 | 0 | [gd32h73x_75x_adc_api.md](gd32h73x_75x_adc_api.md) |
| `gd32h73x_75x_axiim.h` | 0 | 94 | 2 | [gd32h73x_75x_axiim_api.md](gd32h73x_75x_axiim_api.md) |
| `gd32h73x_75x_can.h` | 57 | 629 | 16 | [gd32h73x_75x_can_api.md](gd32h73x_75x_can_api.md) |
| `gd32h73x_75x_cau.h` | 36 | 96 | 4 | [gd32h73x_75x_cau_api.md](gd32h73x_75x_cau_api.md) |
| `gd32h73x_75x_cmp.h` | 22 | 83 | 1 | [gd32h73x_75x_cmp_api.md](gd32h73x_75x_cmp_api.md) |
| `gd32h73x_75x_cpdm.h` | 9 | 12 | 1 | [gd32h73x_75x_cpdm_api.md](gd32h73x_75x_cpdm_api.md) |
| `gd32h73x_75x_crc.h` | 13 | 27 | 0 | [gd32h73x_75x_crc_api.md](gd32h73x_75x_crc_api.md) |
| `gd32h73x_75x_ctc.h` | 21 | 65 | 0 | [gd32h73x_75x_ctc_api.md](gd32h73x_75x_ctc_api.md) |
| `gd32h73x_75x_dac.h` | 29 | 157 | 0 | [gd32h73x_75x_dac_api.md](gd32h73x_75x_dac_api.md) |
| `gd32h73x_75x_dbg.h` | 9 | 56 | 2 | [gd32h73x_75x_dbg_api.md](gd32h73x_75x_dbg_api.md) |
| `gd32h73x_75x_dci.h` | 28 | 123 | 1 | [gd32h73x_75x_dci_api.md](gd32h73x_75x_dci_api.md) |
| `gd32h73x_75x_dma.h` | 55 | 589 | 10 | [gd32h73x_75x_dma_api.md](gd32h73x_75x_dma_api.md) |
| `gd32h73x_75x_edout.h` | 11 | 32 | 0 | [gd32h73x_75x_edout_api.md](gd32h73x_75x_edout_api.md) |
| `gd32h73x_75x_efuse.h` | 18 | 108 | 4 | [gd32h73x_75x_efuse_api.md](gd32h73x_75x_efuse_api.md) |
| `gd32h73x_75x_enet.h` | 93 | 736 | 22 | [gd32h73x_75x_enet_api.md](gd32h73x_75x_enet_api.md) |
| `gd32h73x_75x_exmc.h` | 33 | 322 | 7 | [gd32h73x_75x_exmc_api.md](gd32h73x_75x_exmc_api.md) |
| `gd32h73x_75x_exti.h` | 12 | 252 | 3 | [gd32h73x_75x_exti_api.md](gd32h73x_75x_exti_api.md) |
| `gd32h73x_75x_fac.h` | 30 | 84 | 3 | [gd32h73x_75x_fac_api.md](gd32h73x_75x_fac_api.md) |
| `gd32h73x_75x_fmc.h` | 52 | 228 | 4 | [gd32h73x_75x_fmc_api.md](gd32h73x_75x_fmc_api.md) |
| `gd32h73x_75x_fwdgt.h` | 9 | 34 | 0 | [gd32h73x_75x_fwdgt_api.md](gd32h73x_75x_fwdgt_api.md) |
| `gd32h73x_75x_gpio.h` | 16 | 302 | 1 | [gd32h73x_75x_gpio_api.md](gd32h73x_75x_gpio_api.md) |
| `gd32h73x_75x_hau.h` | 29 | 61 | 3 | [gd32h73x_75x_hau_api.md](gd32h73x_75x_hau_api.md) |
| `gd32h73x_75x_hpdf.h` | 84 | 289 | 9 | [gd32h73x_75x_hpdf_api.md](gd32h73x_75x_hpdf_api.md) |
| `gd32h73x_75x_hwsem.h` | 15 | 220 | 1 | [gd32h73x_75x_hwsem_api.md](gd32h73x_75x_hwsem_api.md) |
| `gd32h73x_75x_i2c.h` | 62 | 165 | 1 | [gd32h73x_75x_i2c_api.md](gd32h73x_75x_i2c_api.md) |
| `gd32h73x_75x_ipa.h` | 37 | 195 | 6 | [gd32h73x_75x_ipa_api.md](gd32h73x_75x_ipa_api.md) |
| `gd32h73x_75x_lpdts.h` | 16 | 82 | 1 | [gd32h73x_75x_lpdts_api.md](gd32h73x_75x_lpdts_api.md) |
| `gd32h73x_75x_mdio.h` | 22 | 99 | 0 | [gd32h73x_75x_mdio_api.md](gd32h73x_75x_mdio_api.md) |
| `gd32h73x_75x_mdma.h` | 38 | 237 | 5 | [gd32h73x_75x_mdma_api.md](gd32h73x_75x_mdma_api.md) |
| `gd32h73x_75x_misc.h` | 11 | 86 | 1 | [gd32h73x_75x_misc_api.md](gd32h73x_75x_misc_api.md) |
| `gd32h73x_75x_ospi.h` | 79 | 359 | 4 | [gd32h73x_75x_ospi_api.md](gd32h73x_75x_ospi_api.md) |
| `gd32h73x_75x_ospim.h` | 9 | 35 | 0 | [gd32h73x_75x_ospim_api.md](gd32h73x_75x_ospim_api.md) |
| `gd32h73x_75x_pmu.h` | 34 | 115 | 0 | [gd32h73x_75x_pmu_api.md](gd32h73x_75x_pmu_api.md) |
| `gd32h73x_75x_rameccmu.h` | 13 | 65 | 1 | [gd32h73x_75x_rameccmu_api.md](gd32h73x_75x_rameccmu_api.md) |
| `gd32h73x_75x_rcu.h` | 76 | 1097 | 19 | [gd32h73x_75x_rcu_api.md](gd32h73x_75x_rcu_api.md) |
| `gd32h73x_75x_rspdif.h` | 26 | 129 | 3 | [gd32h73x_75x_rspdif_api.md](gd32h73x_75x_rspdif_api.md) |
| `gd32h73x_75x_rtc.h` | 39 | 374 | 4 | [gd32h73x_75x_rtc_api.md](gd32h73x_75x_rtc_api.md) |
| `gd32h73x_75x_rtdec.h` | 17 | 52 | 1 | [gd32h73x_75x_rtdec_api.md](gd32h73x_75x_rtdec_api.md) |
| `gd32h73x_75x_sai.h` | 38 | 288 | 4 | [gd32h73x_75x_sai_api.md](gd32h73x_75x_sai_api.md) |
| `gd32h73x_75x_sdio.h` | 57 | 283 | 0 | [gd32h73x_75x_sdio_api.md](gd32h73x_75x_sdio_api.md) |
| `gd32h73x_75x_spi.h` | 67 | 372 | 1 | [gd32h73x_75x_spi_api.md](gd32h73x_75x_spi_api.md) |
| `gd32h73x_75x_syscfg.h` | 23 | 300 | 1 | [gd32h73x_75x_syscfg_api.md](gd32h73x_75x_syscfg_api.md) |
| `gd32h73x_75x_timer.h` | 99 | 701 | 7 | [gd32h73x_75x_timer_api.md](gd32h73x_75x_timer_api.md) |
| `gd32h73x_75x_tli.h` | 27 | 129 | 4 | [gd32h73x_75x_tli_api.md](gd32h73x_75x_tli_api.md) |
| `gd32h73x_75x_tmu.h` | 16 | 49 | 1 | [gd32h73x_75x_tmu_api.md](gd32h73x_75x_tmu_api.md) |
| `gd32h73x_75x_trigsel.h` | 5 | 56 | 2 | [gd32h73x_75x_trigsel_api.md](gd32h73x_75x_trigsel_api.md) |
| `gd32h73x_75x_trng.h` | 29 | 56 | 5 | [gd32h73x_75x_trng_api.md](gd32h73x_75x_trng_api.md) |
| `gd32h73x_75x_usart.h` | 79 | 257 | 4 | [gd32h73x_75x_usart_api.md](gd32h73x_75x_usart_api.md) |
| `gd32h73x_75x_vref.h` | 9 | 16 | 0 | [gd32h73x_75x_vref_api.md](gd32h73x_75x_vref_api.md) |
| `gd32h73x_75x_wwdgt.h` | 7 | 17 | 0 | [gd32h73x_75x_wwdgt_api.md](gd32h73x_75x_wwdgt_api.md) |

## GD32 设备与系统接口

| 头文件 | 函数 | 宏 | 类型 | API 详情 |
|---|---:|---:|---:|---|
| `gd32h73x_75x.h` | 0 | 97 | 4 | [gd32h73x_75x_api.md](gd32h73x_75x_api.md) |
| `gd32h73x_75x_err_report.h` | 1 | 59 | 1 | [gd32h73x_75x_err_report_api.md](gd32h73x_75x_err_report_api.md) |
| `system_gd32h73x_75x.h` | 3 | 1 | 0 | [system_gd32h73x_75x_api.md](system_gd32h73x_75x_api.md) |

## CMSIS 核心与工具链接口

| 头文件 | 函数/内联函数 | 宏 | 类型 | API 详情 |
|---|---:|---:|---:|---|
| `cachel1_armv7.h` | 12 | 4 | 0 | [cachel1_armv7_api.md](cachel1_armv7_api.md) |
| `cmsis_compiler.h` | 0 | 51 | 0 | [cmsis_compiler_api.md](cmsis_compiler_api.md) |
| `cmsis_gcc.h` | 254 | 44 | 2 | [cmsis_gcc_api.md](cmsis_gcc_api.md) |
| `cmsis_version.h` | 0 | 3 | 0 | [cmsis_version_api.md](cmsis_version_api.md) |
| `core_cm7.h` | 21 | 733 | 14 | [core_cm7_api.md](core_cm7_api.md) |
| `mpu_armv7.h` | 7 | 45 | 1 | [mpu_armv7_api.md](mpu_armv7_api.md) |

## 统计

- 模块/API 页面：59。
- 外设库函数声明：1671。
- 全部头文件宏定义：11591。
- 全部头文件 typedef 声明：191。

# GD32H73x/75x API 学习路线与索引

本文档集覆盖工程 `Firmware` 目录中的 59 个 C 头文件。下面按由基础到进阶的学习顺序和使用类别整理；每个模块链接到对应 API 详情页。

## 建议学习顺序

1. **先了解芯片与时钟**：设备定义、系统初始化、RCU 时钟、NVIC/基础配置。
2. **掌握 GPIO**：从引脚输入输出开始，理解 GPIO 时钟、模式、输出类型和电平控制。
3. **学习中断和定时**：接入 EXTI、定时器，再了解 DMA 如何减轻 CPU 搬运数据的负担。
4. **学习常见外设通信**：建议从 USART 开始，再学 SPI、I2C，之后按项目需要学习 CAN、SDIO、以太网等。
5. **学习模拟量与数据采集**：ADC、DAC、比较器和参考电压；结合 DMA、定时器形成采集链路。
6. **按产品需求继续深入**：存储、电源管理、媒体处理、安全算法及专用加速器。

### 第一次点灯的最短路径

先看 [RCU 时钟 API](gd32h73x_75x_rcu_api.md) 和 [GPIO API](gd32h73x_75x_gpio_api.md)。本工程评估板还封装了 LED 初始化和开关函数，可参考 [板级 LED 接口](../../inc/gd32h759i_eval.h) 与 [main.c 示例](../../src/main.c)。

## 阶段 0：芯片、系统与时钟基础

理解芯片型号选择、系统时钟树和中断配置。做 GPIO 或其它外设实验前，先确认相关外设时钟已经开启。

| 模块 | 学习内容 | API 详情 |
|---|---|---|
| GD32 设备定义 | 芯片型号、IRQn、中断号和外设寄存器映射 | [gd32h73x_75x.h](gd32h73x_75x_api.md) |
| 系统接口 | `SystemInit`、`SystemCoreClock` 与系统时钟更新 | [system_gd32h73x_75x.h](system_gd32h73x_75x_api.md) |
| RCU | 外设时钟、复位、系统/总线时钟配置 | [RCU](gd32h73x_75x_rcu_api.md) |
| MISC/NVIC | 中断优先级分组、NVIC 配置等 | [MISC](gd32h73x_75x_misc_api.md) |
| SYSCFG | 系统配置和引脚复用相关功能 | [SYSCFG](gd32h73x_75x_syscfg_api.md) |
| DBG | 调试状态及低功耗调试配置 | [DBG](gd32h73x_75x_dbg_api.md) |

## 阶段 1：GPIO、外部中断与基础定时

先练习引脚输出/输入，再学习外部中断和定时器。定时器可用于周期事件、输入捕获和 PWM 等场景。

| 模块 | 常见用途 | API 详情 |
|---|---|---|
| GPIO | LED、按键、普通数字输入输出、复用功能 | [GPIO](gd32h73x_75x_gpio_api.md) |
| EXTI | GPIO 或内部事件触发的外部中断 | [EXTI](gd32h73x_75x_exti_api.md) |
| TIMER | 基本定时、PWM、输入捕获、编码器等 | [TIMER](gd32h73x_75x_timer_api.md) |
| CTC | 时钟修正/校准 | [CTC](gd32h73x_75x_ctc_api.md) |
| TRIGSEL | 外设触发源选择与连接 | [TRIGSEL](gd32h73x_75x_trigsel_api.md) |

## 阶段 2：DMA 与高速数据搬运

当外设持续产生数据或需要批量传输时，再学习 DMA。建议结合 TIMER、ADC 或通信接口阅读。

| 模块 | 常见用途 | API 详情 |
|---|---|---|
| DMA | 常规外设与内存之间的数据搬运 | [DMA](gd32h73x_75x_dma_api.md) |
| MDMA | 内存/外设的增强型数据搬运 | [MDMA](gd32h73x_75x_mdma_api.md) |

## 阶段 3：串行通信与外部接口

按项目需要选学。通常从 USART、SPI、I2C 入门，再扩展到网络、存储卡和高速串行外设。

| 模块 | 常见用途 | API 详情 |
|---|---|---|
| USART | UART/USART 串行收发 | [USART](gd32h73x_75x_usart_api.md) |
| SPI | SPI 总线外设通信 | [SPI](gd32h73x_75x_spi_api.md) |
| I2C | I2C 总线通信 | [I2C](gd32h73x_75x_i2c_api.md) |
| CAN | CAN 总线通信与消息过滤 | [CAN](gd32h73x_75x_can_api.md) |
| MDIO | 以太网 PHY 管理接口 | [MDIO](gd32h73x_75x_mdio_api.md) |
| ENET | 以太网 MAC、描述符和 PTP 等 | [ENET](gd32h73x_75x_enet_api.md) |
| SDIO | SD/SDIO 存储卡接口 | [SDIO](gd32h73x_75x_sdio_api.md) |
| OSPI | Octo-SPI 外设控制器 | [OSPI](gd32h73x_75x_ospi_api.md) |
| OSPIM | OSPI 引脚/接口管理 | [OSPIM](gd32h73x_75x_ospim_api.md) |
| SAI | 串行音频接口 | [SAI](gd32h73x_75x_sai_api.md) |
| RSPDIF | 数字音频接口 | [RSPDIF](gd32h73x_75x_rspdif_api.md) |

## 阶段 4：模拟量、传感与采集

先熟悉 ADC/DAC 和模拟输入条件，再结合 TIMER/DMA 组成周期采样或输出链路。

| 模块 | 常见用途 | API 详情 |
|---|---|---|
| ADC | 模拟量采样、规则/注入通道、看门狗 | [ADC](gd32h73x_75x_adc_api.md) |
| DAC | 数模转换输出 | [DAC](gd32h73x_75x_dac_api.md) |
| CMP | 模拟比较器 | [CMP](gd32h73x_75x_cmp_api.md) |
| VREF | 内部参考电压相关控制 | [VREF](gd32h73x_75x_vref_api.md) |
| LPDTS | 低功耗数字温度传感器 | [LPDTS](gd32h73x_75x_lpdts_api.md) |
| TMU | 数学运算加速单元 | [TMU](gd32h73x_75x_tmu_api.md) |

## 阶段 5：存储、时间、电源与可靠性

这组模块通常在明确硬件需求后学习。涉及 Flash 写入、低功耗和错误监测时，应同时查阅芯片参考手册。

| 模块 | 常见用途 | API 详情 |
|---|---|---|
| FMC | 片上 Flash 控制与编程 | [FMC](gd32h73x_75x_fmc_api.md) |
| EXMC | 外部存储器控制 | [EXMC](gd32h73x_75x_exmc_api.md) |
| EFUSE | eFuse 读取/配置 | [EFUSE](gd32h73x_75x_efuse_api.md) |
| CRC | 循环冗余校验 | [CRC](gd32h73x_75x_crc_api.md) |
| RTC | 实时时钟、闹钟和唤醒 | [RTC](gd32h73x_75x_rtc_api.md) |
| PMU | 电源管理与低功耗控制 | [PMU](gd32h73x_75x_pmu_api.md) |
| FWDGT | 独立看门狗 | [FWDGT](gd32h73x_75x_fwdgt_api.md) |
| WWDGT | 窗口看门狗 | [WWDGT](gd32h73x_75x_wwdgt_api.md) |
| RAMECCMU | RAM ECC 监测 | [RAMECCMU](gd32h73x_75x_rameccmu_api.md) |
| HWSEM | 硬件信号量/多主访问同步 | [HWSEM](gd32h73x_75x_hwsem_api.md) |

## 阶段 6：媒体、加速器与安全功能

这些模块面向特定应用，建议在基础 GPIO、时钟、中断、DMA 和总线知识具备后，按实际功能选学。

| 模块 | 常见用途 | API 详情 |
|---|---|---|
| DCI | 数字摄像头接口 | [DCI](gd32h73x_75x_dci_api.md) |
| TLI | LCD/TFT 显示控制器 | [TLI](gd32h73x_75x_tli_api.md) |
| IPA | 图像处理加速 | [IPA](gd32h73x_75x_ipa_api.md) |
| HPDF | 高性能数字滤波器 | [HPDF](gd32h73x_75x_hpdf_api.md) |
| EDOUT | 专用外设模块，按具体硬件需求选学 | [EDOUT](gd32h73x_75x_edout_api.md) |
| CPDM | 专用外设模块，按具体硬件需求选学 | [CPDM](gd32h73x_75x_cpdm_api.md) |
| FAC | 专用外设模块，按具体硬件需求选学 | [FAC](gd32h73x_75x_fac_api.md) |
| AXIIM | AXI 接口/互连管理 | [AXIIM](gd32h73x_75x_axiim_api.md) |
| CAU | 加密加速（AES/DES/TDES 等） | [CAU](gd32h73x_75x_cau_api.md) |
| HAU | 哈希加速（SHA/MD5 等） | [HAU](gd32h73x_75x_hau_api.md) |
| TRNG | 真随机数发生器 | [TRNG](gd32h73x_75x_trng_api.md) |
| RTDEC | 实时解码相关外设 | [RTDEC](gd32h73x_75x_rtdec_api.md) |

## CMSIS：内核与工具链接口

CMSIS 是 Arm Cortex-M 内核和工具链支持层，不属于 GD32 标准外设 API。日常外设开发通常先用上面的 GD32 API；需要处理中断控制器、MPU、Cache 或编译器内建接口时再查阅。

| 头文件 | 内容 | API 详情 |
|---|---|---|
| `core_cm7.h` | Cortex-M7 核心外设与内核接口 | [Cortex-M7 Core](core_cm7_api.md) |
| `mpu_armv7.h` | MPU 区域配置接口 | [MPU](mpu_armv7_api.md) |
| `cachel1_armv7.h` | Cortex-A/R/M Cache 辅助接口 | [Cache](cachel1_armv7_api.md) |
| `cmsis_compiler.h` | CMSIS 编译器抽象宏 | [CMSIS Compiler](cmsis_compiler_api.md) |
| `cmsis_gcc.h` | GCC 工具链内联/编译器接口 | [CMSIS GCC](cmsis_gcc_api.md) |
| `cmsis_version.h` | CMSIS 版本定义 | [CMSIS Version](cmsis_version_api.md) |

## GD32 系统支持接口

| 头文件 | 内容 | API 详情 |
|---|---|---|
| `gd32h73x_75x_err_report.h` | 固件错误报告接口 | [错误报告](gd32h73x_75x_err_report_api.md) |

## 阅读说明

- API 页面以工程随附头文件和实现注释为依据；条件编译、芯片型号及工具链可能影响实际可用接口。
- 文档列出源码定义，不代表所有接口都会链接进最终固件。链接器裁剪和构建配置会影响 ELF 中保留的内容。
- 宏、寄存器位定义和类型已收录在各模块页面；寄存器副作用、电气约束和时序限制请以芯片参考手册为准。
- 源码注释未说明的参数语义不作推测。
