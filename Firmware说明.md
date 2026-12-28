# Firmware 目录说明

本文按当前工程 `Firmware` 目录中的实际文件整理。当前共 116 个文件：59 个头文件、56 个 C 源文件和 1 个许可证文本。

## 1. 总体结构

```text
Firmware/
├── CMSIS/
│   ├── Cortex-M7 核心 CMSIS 头文件
│   └── GD/GD32H73x_75x/
│       ├── Include/   GD32H73x/75x 芯片设备定义和系统接口
│       └── Source/    系统初始化、系统调用和错误报告实现
└── GD32H73x_75x_standard_peripheral/
    ├── Include/      各外设寄存器定义、常量、类型和 API 声明
    └── Source/       各外设 API 的 C 实现
```

可以把它理解为供应商提供的底层支持库，而不是应用程序本身：应用代码位于工程的 `src/`。CMSIS 提供 Cortex-M7/芯片级基础，标准外设库再提供 GD32 各外设的寄存器和操作接口。

## 2. `CMSIS`：内核和芯片支持

### Cortex-M7 通用支持文件

| 文件 | 用途 |
| --- | --- |
| [`LICENSE.TXT`](./Firmware/CMSIS/LICENSE.TXT) | CMSIS 文件的许可证文本。 |
| [`core_cm7.h`](./Firmware/CMSIS/core_cm7.h) | Arm CMSIS Cortex-M7 核心访问层：定义内核及核心外设寄存器、NVIC、SysTick、SCB、FPU 等接口和内联函数。 |
| [`cachel1_armv7.h`](./Firmware/CMSIS/cachel1_armv7.h) | Armv7-M 及后续架构的一级指令/数据 Cache 操作接口，例如 Cache 维护和使能相关 API。 |
| [`mpu_armv7.h`](./Firmware/CMSIS/mpu_armv7.h) | Armv7-M MPU 的区域、权限、属性定义及 MPU 配置接口。 |
| [`cmsis_compiler.h`](./Firmware/CMSIS/cmsis_compiler.h) | CMSIS 编译器适配入口：根据当前编译器选择相应的编译器专用头文件。 |
| [`cmsis_gcc.h`](./Firmware/CMSIS/cmsis_gcc.h) | CMSIS 的 GCC 适配层，定义 GCC 属性、内联、弱符号、屏障和编译器 intrinsic 等封装。 |
| [`cmsis_version.h`](./Firmware/CMSIS/cmsis_version.h) | CMSIS 版本号宏定义，供其他 CMSIS 头文件识别版本。 |

### GD32H73x/75x 芯片专用支持

| 文件 | 用途 |
| --- | --- |
| [`gd32h73x_75x.h`](./Firmware/CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x.h) | 芯片设备头文件：定义芯片系列、时钟源参数、Cortex-M7 能力配置、IRQn 编号、外设地址和设备级寄存器定义，并连接 CMSIS 内核接口。应用和外设库通常通过它进入芯片定义。 |
| [`system_gd32h73x_75x.h`](./Firmware/CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h) | 系统层接口声明，包括 `SystemInit()`、`SystemCoreClock`、`SystemCoreClockUpdate()` 和固件版本查询接口。 |
| [`system_gd32h73x_75x.c`](./Firmware/CMSIS/GD/GD32H73x_75x/Source/system_gd32h73x_75x.c) | 系统层实现：复位后配置 FPU、RCU/系统时钟和相关系统设置，并维护 `SystemCoreClock`。当前文件启用的是 HXTAL 输入、PLL0 输出 600 MHz 的系统时钟配置宏。 |
| [`gd32h73x_75x_err_report.h`](./Firmware/CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h) | 外设库参数错误报告的类型、模块/API/错误编号、缓冲区及函数声明。 |
| [`gd32h73x_75x_err_report.c`](./Firmware/CMSIS/GD/GD32H73x_75x/Source/gd32h73x_75x_err_report.c) | 错误报告实现：将模块号、API 号和错误号写入报告缓冲区，再调用弱通知函数；默认通知实现会停在循环中，可由应用提供同名强函数覆盖。 |
| [`syscalls.c`](./Firmware/CMSIS/GD/GD32H73x_75x/Source/syscalls.c) | Newlib 等 C 库需要的系统调用适配/桩实现。包含 `_sbrk` 堆分配边界处理、`_write`/`_read` 输入输出转接和文件/进程相关占位函数；`_write` 通过 `__io_putchar` 输出，板级代码可将其接到 UART。 |

## 3. `GD32H73x_75x_standard_peripheral`：标准外设库

`Include/` 下每个外设头文件通常提供该外设的寄存器地址和位定义、枚举/结构体，以及 API 声明；`Source/` 下同名 `.c` 文件实现这些 API。表中把头文件与实现文件放在同一行，便于对应查找。

### 时钟、复位、系统配置和基础控制

| 外设 | 头文件 | C 实现 | 主要用途 |
| --- | --- | --- | --- |
| RCU | [`gd32h73x_75x_rcu.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h) | [`gd32h73x_75x_rcu.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c) | Reset and Clock Unit：外设时钟使能/复位、系统总线和外设时钟源/分频配置、时钟频率查询。 |
| CTC | [`gd32h73x_75x_ctc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h) | [`gd32h73x_75x_ctc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c) | Clock Trim Controller：时钟修调、参考时钟选择和相关状态/中断配置。 |
| SYSCFG | [`gd32h73x_75x_syscfg.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h) | [`gd32h73x_75x_syscfg.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c) | 系统配置控制器接口，例如系统级复用和相关配置。 |
| DBG | [`gd32h73x_75x_dbg.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h) | [`gd32h73x_75x_dbg.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c) | 调试支持设置，例如调试期间外设/计数器行为控制。 |
| MISC | [`gd32h73x_75x_misc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h) | [`gd32h73x_75x_misc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c) | 通用杂项支持接口，包含 NVIC 中断优先级/使能等核心中断控制辅助功能。 |
| TRIGSEL | [`gd32h73x_75x_trigsel.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h) | [`gd32h73x_75x_trigsel.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c) | 片上触发源选择及触发信号路由配置。 |
| PMU | [`gd32h73x_75x_pmu.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h) | [`gd32h73x_75x_pmu.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c) | Power Management Unit：低功耗模式、电源/稳压器和唤醒相关配置。 |
| VREF | [`gd32h73x_75x_vref.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h) | [`gd32h73x_75x_vref.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c) | 内部电压参考源控制与状态读取。 |

### GPIO、外部中断、计时和监控

| 外设 | 头文件 | C 实现 | 主要用途 |
| --- | --- | --- | --- |
| GPIO | [`gd32h73x_75x_gpio.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h) | [`gd32h73x_75x_gpio.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c) | 通用输入/输出、引脚模式、上下拉、输出类型和复用功能配置。 |
| EXTI | [`gd32h73x_75x_exti.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h) | [`gd32h73x_75x_exti.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c) | 外部中断/事件线的边沿触发、屏蔽、挂起标志和中断路由配置。 |
| TIMER | [`gd32h73x_75x_timer.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h) | [`gd32h73x_75x_timer.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c) | 定时器计数、时基、输入捕获、输出比较、PWM、编码器等计时功能。 |
| FWDGT | [`gd32h73x_75x_fwdgt.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h) | [`gd32h73x_75x_fwdgt.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c) | 独立自由运行看门狗的分频、重装和喂狗控制。 |
| WWDGT | [`gd32h73x_75x_wwdgt.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h) | [`gd32h73x_75x_wwdgt.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c) | 窗口看门狗配置和计数器刷新。 |
| RTC | [`gd32h73x_75x_rtc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h) | [`gd32h73x_75x_rtc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c) | 实时时钟、日历/闹钟、时间戳和唤醒计数器配置。 |
| LPDTS | [`gd32h73x_75x_lpdts.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h) | [`gd32h73x_75x_lpdts.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c) | 低功耗温度传感器的采样、温度数据、阈值及中断配置。 |
| CPDM | [`gd32h73x_75x_cpdm.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h) | [`gd32h73x_75x_cpdm.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c) | SDIO 时钟相位和延迟线采样控制，可配置输出时钟相位、延迟步长并读取延迟线状态。 |

### 模拟、采集、信号处理和数学加速

| 外设 | 头文件 | C 实现 | 主要用途 |
| --- | --- | --- | --- |
| ADC | [`gd32h73x_75x_adc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h) | [`gd32h73x_75x_adc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c) | 模数转换器配置，包括采样通道、分辨率、触发、校准、DMA 和中断。 |
| DAC | [`gd32h73x_75x_dac.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h) | [`gd32h73x_75x_dac.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c) | 数模转换器通道、触发、波形生成和数据输出配置。 |
| CMP | [`gd32h73x_75x_cmp.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h) | [`gd32h73x_75x_cmp.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c) | 模拟比较器输入、极性、输出和中断配置。 |
| CRC | [`gd32h73x_75x_crc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h) | [`gd32h73x_75x_crc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c) | 硬件 CRC 校验单个数据或数据数组，并配置多项式、初值和位反转。 |
| DCI | [`gd32h73x_75x_dci.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h) | [`gd32h73x_75x_dci.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c) | 数字摄像头接口采集配置，包括同步模式、JPEG、裁剪和 DMA 数据捕获。 |
| HPDF | [`gd32h73x_75x_hpdf.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h) | [`gd32h73x_75x_hpdf.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c) | 高性能数字滤波器接口配置及数据/中断处理。 |
| EDOUT | [`gd32h73x_75x_edout.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h) | [`gd32h73x_75x_edout.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c) | 编码器类 A/B/Z 相输出的位置、相位差、边沿数和 Z 相脉冲配置。 |
| FAC | [`gd32h73x_75x_fac.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h) | [`gd32h73x_75x_fac.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c) | 硬件滤波加速器；配置输入/系数/输出缓冲区、滤波参数、数据传输和状态。 |
| IPA | [`gd32h73x_75x_ipa.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h) | [`gd32h73x_75x_ipa.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c) | 图像处理加速器，涉及图像传输、像素格式、缩放、颜色空间转换和中断。 |
| TLI | [`gd32h73x_75x_tli.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h) | [`gd32h73x_75x_tli.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c) | TFT-LCD 显示控制器的时序、图层、像素格式和帧缓冲配置。 |
| TMU | [`gd32h73x_75x_tmu.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h) | [`gd32h73x_75x_tmu.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c) | 三角/数学运算单元，支持正余弦、反正切、平方根、双曲函数和对数等运算。 |
| TRNG | [`gd32h73x_75x_trng.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h) | [`gd32h73x_75x_trng.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c) | 真随机数发生器控制、随机数据读取和就绪/错误状态处理。 |
| RSPDIF | [`gd32h73x_75x_rspdif.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h) | [`gd32h73x_75x_rspdif.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c) | S/PDIF 数字音频接收接口配置和状态处理。 |

### 通信接口

| 外设 | 头文件 | C 实现 | 主要用途 |
| --- | --- | --- | --- |
| I2C | [`gd32h73x_75x_i2c.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h) | [`gd32h73x_75x_i2c.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c) | I2C 主从通信、地址、时序、数据收发、总线事件和错误中断配置。 |
| SPI | [`gd32h73x_75x_spi.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h) | [`gd32h73x_75x_spi.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c) | SPI 主从模式、时钟、数据格式、收发、DMA 和中断配置。 |
| USART/UART | [`gd32h73x_75x_usart.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h) | [`gd32h73x_75x_usart.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c) | USART/UART 串行通信，包括波特率、数据格式、收发、流控、DMA 和中断。 |
| CAN | [`gd32h73x_75x_can.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h) | [`gd32h73x_75x_can.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c) | CAN/CAN FD 控制器、过滤器、收发邮箱、位时序、工作模式和中断配置。 |
| ENET | [`gd32h73x_75x_enet.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h) | [`gd32h73x_75x_enet.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c) | 以太网 MAC 控制器、描述符、收发 DMA、流控和状态配置。 |
| MDIO | [`gd32h73x_75x_mdio.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h) | [`gd32h73x_75x_mdio.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c) | 以太网 PHY 管理接口（MDIO/MDC）读写和管理时序配置。 |
| SDIO | [`gd32h73x_75x_sdio.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h) | [`gd32h73x_75x_sdio.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c) | SD/SDIO 卡接口、命令、数据通道、DMA 和中断控制。 |
| OSPI | [`gd32h73x_75x_ospi.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h) | [`gd32h73x_75x_ospi.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c) | Octo-SPI 控制器，配置外部串行存储器命令、地址、数据和传输模式。 |
| OSPIM | [`gd32h73x_75x_ospim.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h) | [`gd32h73x_75x_ospim.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c) | OSPI 管脚/接口管理器的端口和信号路由配置。 |
| SAI | [`gd32h73x_75x_sai.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h) | [`gd32h73x_75x_sai.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c) | 串行音频接口的音频协议、时钟、数据格式、DMA 和中断配置。 |

### 存储器、安全、加密和协同控制

| 外设 | 头文件 | C 实现 | 主要用途 |
| --- | --- | --- | --- |
| EXMC | [`gd32h73x_75x_exmc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h) | [`gd32h73x_75x_exmc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c) | 外部存储器控制器，配置外部 SRAM/NOR/NAND/SDRAM 等总线时序和访问参数。 |
| FMC | [`gd32h73x_75x_fmc.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h) | [`gd32h73x_75x_fmc.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c) | 片上 Flash 控制：解锁、擦除、编程、选项字节和状态/错误标志处理。 |
| EFUSE | [`gd32h73x_75x_efuse.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h) | [`gd32h73x_75x_efuse.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c) | 电子熔丝区域的读写/编程控制及状态处理。 |
| RAMECCMU | [`gd32h73x_75x_rameccmu.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h) | [`gd32h73x_75x_rameccmu.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c) | RAM ECC 监测与错误状态、中断处理。 |
| HWSEM | [`gd32h73x_75x_hwsem.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h) | [`gd32h73x_75x_hwsem.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c) | 硬件信号量的获取、释放、锁状态和中断管理，可用于核间/主设备同步。 |
| DMA | [`gd32h73x_75x_dma.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h) | [`gd32h73x_75x_dma.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c) | DMA 通道、单/多数据模式、地址、传输数、优先级及 DMAMUX 请求/触发路由配置。 |
| MDMA | [`gd32h73x_75x_mdma.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h) | [`gd32h73x_75x_mdma.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c) | 大容量/高带宽搬运用的 MDMA 通道、块传输、链表和请求配置。 |
| CAU | [`gd32h73x_75x_cau.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h) | [`gd32h73x_75x_cau.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c) | 加密加速单元通用控制、密钥/上下文、FIFO、DMA 和状态接口。 |
| CAU 算法扩展 | 同上 | [`gd32h73x_75x_cau_aes.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c)、[`gd32h73x_75x_cau_des.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_des.c)、[`gd32h73x_75x_cau_tdes.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_tdes.c) | 在 CAU 通用接口之上实现 AES、DES、TDES 算法及相应工作模式。 |
| HAU | [`gd32h73x_75x_hau.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h) | [`gd32h73x_75x_hau.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c) | 哈希加速单元的通用配置、输入数据、状态和中断接口。 |
| HAU 哈希算法扩展 | 同上 | [`gd32h73x_75x_hau_sha_md5.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c) | HAU 上的 SHA/MD5 哈希计算实现。 |
| RTDEC | [`gd32h73x_75x_rtdec.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h) | [`gd32h73x_75x_rtdec.c`](./Firmware/GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c) | 实时解密控制器：配置受保护存储区域、密钥、解密模式及安全错误中断。 |
| AXIIM | [`gd32h73x_75x_axiim.h`](./Firmware/GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h) | 此目录中没有对应 `.c` 文件 | AXI 互连矩阵寄存器和端口控制定义；该头文件主要提供寄存器访问宏，本目录没有独立 C 驱动实现。 |

## 4. 这些文件如何进入工程

- 工程 [CMakeLists.txt](./CMakeLists.txt) 将 `Firmware/CMSIS`、设备 `Include` 和标准外设库 `Include` 加入头文件搜索路径。
- CMake 递归收集 `GD32H73x_75x_standard_peripheral/Source/*.c` 和 `CMSIS/GD/GD32H73x_75x/Source/*.c`，作为应用 ELF 的构建输入。
- 头文件不会单独编译；应用或其他 `.c` 文件 `#include` 后，编译器才会使用其声明和定义。
- 源文件虽会被编译进目标，最终 ELF 是否保留其函数段仍受链接引用和 `--gc-sections` 影响；未使用的函数/数据段通常会被链接器裁剪。
- `Firmware` 是底层库；评估板 LED、按键、串口封装和示例应用在工程自己的 `src/`、`inc/` 中，不属于此目录。

## 5. 阅读和使用建议

1. 先从应用代码的 `#include` 找到需要的外设头文件。
2. 在 `Include/gd32h73x_75x_<模块>.h` 查看常量、结构体、寄存器位和 API 声明。
3. 在同名 `Source/gd32h73x_75x_<模块>.c` 查看 API 实现；CAU/HAU 的算法实现还要查看对应扩展文件。
4. 外设时钟通常还需要通过 RCU 开启；中断处理函数需在应用的中断源文件中实现。底层驱动提供 API，不会自动替应用完成板级初始化或业务逻辑。
