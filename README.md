# GD32H73x/75x 工程与学习文档索引

本仓库包含 GD32H73x/75x 固件工程，以及围绕工程结构、启动与链接、C 语言、外设操作和芯片 API 的学习资料。本文档作为根目录入口，按主题归纳仓库中的 Markdown 文档；详细内容保留在各专题文档中。

## 建议阅读顺序

1. **先了解工程**：阅读工程结构和 Firmware 目录说明。
2. **理解如何构建和启动**：阅读 CMake、链接脚本和 startup 汇编说明。
3. **跟踪应用流程**：从 `main.c` 说明了解初始化、SysTick、按键和 LED 的关系。
4. **补充语言基础和实践方法**：按需阅读嵌入式 C 学习指南和开发实践指南。
5. **掌握调试方法**：阅读嵌入式调试详解，结合工程的 VS Code/OpenOCD 配置练习定位问题。
6. **开始外设开发**：先阅读常用外设操作 API，再从完整 API 学习路线进入对应模块页面。

## 工程结构、构建与启动

| 文档 | 内容 |
|---|---|
| [工程结构说明](./工程结构说明.md) | 目录职责、编译关系、复位到 `main()` 的启动顺序，以及主循环和中断的执行关系。 |
| [CMakeLists 逐行说明](./CMakeLists说明.md) | CMake 工程配置、编译/链接参数、头文件目录、源文件收集和构建产物。 |
| [Firmware 目录说明](./Firmware说明.md) | CMSIS、GD32 标准外设库的组成，以及这些源码如何进入工程。 |
| [Startup 汇编说明](./gcc_startup/startup_gd32h73x_75x说明.md) | 向量表、复位处理、RAM 初始化、异常处理和弱默认中断处理函数。 |
| [Flash 链接脚本说明](./ldscripts/gd32h73x_75x_flash说明.md) | Flash/RAM 内存区域、ELF 段布局、`.data`/`.bss`、堆栈及启动代码使用的链接符号。 |

## 程序入口与学习指南

| 文档 | 内容 |
|---|---|
| [main.c 逐行说明](./src/main说明.md) | `main()` 初始化、按键消抖、SysTick LED 闪烁、Cache/MPU 设置，以及哪些逻辑可按功能裁剪。 |
| [嵌入式 C 语言学习指南](./嵌入式C语言学习指南.md) | C 类型、变量、函数、指针、结构体、位操作、ISR、DMA/Cache 和工程示例。 |
| [嵌入式开发实践与进阶指南](./嵌入式开发实践与进阶指南.md) | Bring-up、驱动分层、时钟、中断、通信、DMA、可靠性、调试、构建和发布实践。 |
| [嵌入式调试方法详解](./嵌入式调试方法详解.md) | 复现问题、检查硬件/ELF、使用 VS Code/OpenOCD/GDB、分析 Fault、外设、ISR、DMA/Cache 和常见故障。 |

## 外设操作与 API 文档

### 实际操作指南

- [GPIO、UART/USART、SPI、I2C、ADC、DMA 操作 API 参考](./常用外设GPIO_UART_SPI_I2C_ADC_DMA_API.md)：按操作流程整理常用函数、配置要点、状态标志、错误处理和 DMA/Cache 配合。
- [GD32H73x/75x API 学习路线与总索引](./Firmware/API/README.md)：包含全部 59 个 API 详情页面，提供学习阶段、使用类别和完整 API 覆盖范围。

### 全部 API 详情页

#### 芯片、系统与时钟

- [GD32 设备定义](./Firmware/API/gd32h73x_75x_api.md)
- [系统初始化与时钟变量](./Firmware/API/system_gd32h73x_75x_api.md)
- [RCU 时钟、复位与系统配置](./Firmware/API/gd32h73x_75x_rcu_api.md)
- [MISC / NVIC 中断配置](./Firmware/API/gd32h73x_75x_misc_api.md)
- [SYSCFG 系统配置](./Firmware/API/gd32h73x_75x_syscfg_api.md)
- [DBG 调试配置](./Firmware/API/gd32h73x_75x_dbg_api.md)
- [错误报告接口](./Firmware/API/gd32h73x_75x_err_report_api.md)

#### GPIO、中断与定时

- [GPIO 通用输入输出](./Firmware/API/gd32h73x_75x_gpio_api.md)
- [EXTI 外部中断](./Firmware/API/gd32h73x_75x_exti_api.md)
- [TIMER 定时器、PWM 与捕获](./Firmware/API/gd32h73x_75x_timer_api.md)
- [CTC 时钟校准](./Firmware/API/gd32h73x_75x_ctc_api.md)
- [TRIGSEL 外设触发源选择](./Firmware/API/gd32h73x_75x_trigsel_api.md)

#### DMA 与数据搬运

- [DMA 常规数据搬运](./Firmware/API/gd32h73x_75x_dma_api.md)
- [MDMA 增强型数据搬运](./Firmware/API/gd32h73x_75x_mdma_api.md)

#### 串行通信与外部接口

- [USART / UART 串行通信](./Firmware/API/gd32h73x_75x_usart_api.md)
- [SPI 总线通信](./Firmware/API/gd32h73x_75x_spi_api.md)
- [I2C 总线通信](./Firmware/API/gd32h73x_75x_i2c_api.md)
- [CAN 总线通信](./Firmware/API/gd32h73x_75x_can_api.md)
- [MDIO 以太网 PHY 管理接口](./Firmware/API/gd32h73x_75x_mdio_api.md)
- [ENET 以太网控制器](./Firmware/API/gd32h73x_75x_enet_api.md)
- [SDIO 存储卡接口](./Firmware/API/gd32h73x_75x_sdio_api.md)
- [OSPI 外设控制器](./Firmware/API/gd32h73x_75x_ospi_api.md)
- [OSPIM OSPI 接口管理](./Firmware/API/gd32h73x_75x_ospim_api.md)
- [SAI 串行音频接口](./Firmware/API/gd32h73x_75x_sai_api.md)
- [RSPDIF 数字音频接口](./Firmware/API/gd32h73x_75x_rspdif_api.md)

#### 模拟量、传感与采集

- [ADC 模数转换](./Firmware/API/gd32h73x_75x_adc_api.md)
- [DAC 数模转换](./Firmware/API/gd32h73x_75x_dac_api.md)
- [CMP 模拟比较器](./Firmware/API/gd32h73x_75x_cmp_api.md)
- [VREF 内部参考电压](./Firmware/API/gd32h73x_75x_vref_api.md)
- [LPDTS 低功耗数字温度传感器](./Firmware/API/gd32h73x_75x_lpdts_api.md)

#### 存储、时间、电源与可靠性

- [FMC 片上 Flash 控制](./Firmware/API/gd32h73x_75x_fmc_api.md)
- [EXMC 外部存储器控制](./Firmware/API/gd32h73x_75x_exmc_api.md)
- [EFUSE 熔丝存储与配置](./Firmware/API/gd32h73x_75x_efuse_api.md)
- [CRC 循环冗余校验](./Firmware/API/gd32h73x_75x_crc_api.md)
- [RTC 实时时钟](./Firmware/API/gd32h73x_75x_rtc_api.md)
- [PMU 电源管理](./Firmware/API/gd32h73x_75x_pmu_api.md)
- [FWDGT 独立看门狗](./Firmware/API/gd32h73x_75x_fwdgt_api.md)
- [WWDGT 窗口看门狗](./Firmware/API/gd32h73x_75x_wwdgt_api.md)
- [RAMECCMU RAM ECC 监测](./Firmware/API/gd32h73x_75x_rameccmu_api.md)
- [HWSEM 硬件信号量](./Firmware/API/gd32h73x_75x_hwsem_api.md)

#### 媒体、数学加速与安全功能

- [DCI 数字摄像头接口](./Firmware/API/gd32h73x_75x_dci_api.md)
- [TLI 显示控制器](./Firmware/API/gd32h73x_75x_tli_api.md)
- [IPA 图像处理加速](./Firmware/API/gd32h73x_75x_ipa_api.md)
- [HPDF 高性能数字滤波器](./Firmware/API/gd32h73x_75x_hpdf_api.md)
- [EDOUT 专用外设接口](./Firmware/API/gd32h73x_75x_edout_api.md)
- [CPDM 专用外设接口](./Firmware/API/gd32h73x_75x_cpdm_api.md)
- [FAC 专用外设接口](./Firmware/API/gd32h73x_75x_fac_api.md)
- [AXIIM AXI 接口管理](./Firmware/API/gd32h73x_75x_axiim_api.md)
- [CAU 加密加速](./Firmware/API/gd32h73x_75x_cau_api.md)
- [HAU 哈希加速](./Firmware/API/gd32h73x_75x_hau_api.md)
- [TRNG 真随机数发生器](./Firmware/API/gd32h73x_75x_trng_api.md)
- [RTDEC 实时解码相关外设](./Firmware/API/gd32h73x_75x_rtdec_api.md)
- [TMU 数学运算加速](./Firmware/API/gd32h73x_75x_tmu_api.md)

#### CMSIS、Cortex-M7 与工具链

- [Cortex-M7 核心接口](./Firmware/API/core_cm7_api.md)
- [MPU 配置接口](./Firmware/API/mpu_armv7_api.md)
- [Cache 辅助接口](./Firmware/API/cachel1_armv7_api.md)
- [CMSIS 编译器抽象](./Firmware/API/cmsis_compiler_api.md)
- [CMSIS GCC 编译器接口](./Firmware/API/cmsis_gcc_api.md)
- [CMSIS 版本信息](./Firmware/API/cmsis_version_api.md)

## 文档使用提示

- API 页面描述头文件中的接口，不代表所有接口都会被当前固件使用或链接。
- 外设引脚、时钟、复用功能、DMA 请求和电气限制应结合开发板原理图与芯片参考手册确认。
- 修改启动汇编、链接脚本、Cache 或 MPU 配置前，先确认启动流程、内存布局及 DMA/Cache 一致性要求。
