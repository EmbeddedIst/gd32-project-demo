# GD32H73x/75x 常用外设操作 API 参考

本文按实际操作顺序整理 GPIO、USART/UART、SPI、I2C、ADC 和 DMA 的常用接口。目标是帮助阅读和编写外设驱动；完整宏、寄存器位、所有函数及参数定义仍以各模块 API 页和芯片参考手册为准。

> 工程中函数前缀使用 `usart_*`，即使实际应用称 UART，也应按 USART API 查找。外设时钟、引脚复用、触发源和 DMA request 都与具体芯片实例及开发板连线有关；示例中的 `GPIOx`、`USARTx`、`DMAx` 等需替换为实际实例。

## 目录

- [通用操作顺序](#通用操作顺序)
- [GPIO](#1-gpio)
- [UART/USART](#2-uartusart)
- [SPI](#3-spi)
- [I2C](#4-i2c)
- [ADC](#5-adc)
- [DMA](#6-dma)
- [外设组合用法](#7-外设组合用法)
- [调试检查清单](#8-调试检查清单)
- [模块完整 API 页面](#模块完整-api-页面)

## 通用操作顺序

大多数外设初始化和数据传输都可以按以下步骤检查：

1. 确认芯片型号、外设实例和板上引脚。
2. 打开相关外设和 GPIO 端口时钟。
3. 配置 GPIO 模式、复用、上下拉和输出类型。
4. 按外设时钟源、数据手册和总线时序配置外设。
5. 清理旧状态标志，配置超时/错误处理。
6. 最后使能中断、DMA 请求或外设本身。
7. 验证外部波形、状态标志、接收数据和错误路径。

所有等待状态标志的循环都应有超时退出。驱动函数的参数值、单位和硬件限制以源码注释及芯片参考手册为准。

## 1. GPIO

### 1.1 常用 API

| API | 作用 |
|---|---|
| `rcu_periph_clock_enable(RCU_GPIOx)` | 打开 GPIO 端口时钟 |
| `gpio_mode_set(port, mode, pull, pin)` | 设置输入、输出、复用或模拟模式 |
| `gpio_output_options_set(port, otype, speed, pin)` | 配置推挽/开漏和输出速度 |
| `gpio_af_set(port, af, pin)` | 为引脚选择外设复用功能 |
| `gpio_bit_set(port, pin)` / `gpio_bit_reset(port, pin)` | 将一个或多个输出引脚置高/置低 |
| `gpio_bit_write(port, pin, value)` | 使用 `SET`/`RESET` 写引脚电平 |
| `gpio_bit_toggle(port, pin)` | 翻转输出引脚 |
| `gpio_input_bit_get(port, pin)` | 读取一个输入引脚，返回 `SET`/`RESET` |
| `gpio_input_port_get(port)` | 读取端口输入状态 |
| `gpio_deinit(port)` | 复位 GPIO 端口配置 |

### 1.2 配置要点

- `mode` 常用 `GPIO_MODE_INPUT`、`GPIO_MODE_OUTPUT`、`GPIO_MODE_AF`、`GPIO_MODE_ANALOG`。
- `pull` 常用 `GPIO_PUPD_NONE`、`GPIO_PUPD_PULLUP`、`GPIO_PUPD_PULLDOWN`。
- 输出类型常用 `GPIO_OTYPE_PP`（推挽）或 `GPIO_OTYPE_OD`（开漏）。
- 输出速度应满足负载和边沿要求；不需要时不必选最高速度，以减少边沿噪声和功耗。
- 复用功能编号必须按芯片引脚复用表选择；同一外设实例在不同引脚上可能对应不同 AF 编号。
- 按键等输入是否需要内部/外部上拉，取决于开发板电路。LED 高电平是否点亮也要查看原理图。

### 1.3 输出引脚典型顺序

```c
rcu_periph_clock_enable(RCU_GPIOF);
gpio_mode_set(GPIOF, GPIO_MODE_OUTPUT, GPIO_PUPD_NONE, GPIO_PIN_10);
gpio_output_options_set(GPIOF, GPIO_OTYPE_PP,
                        GPIO_OSPEED_60MHZ, GPIO_PIN_10);
gpio_bit_set(GPIOF, GPIO_PIN_10);   /* 输出高电平 */
```

上例仅演示 API 顺序；引脚和电平必须替换为目标板的实际配置。若使用本工程评估板 LED，优先使用板级接口 `gd_eval_led_init()`、`gd_eval_led_on()`、`gd_eval_led_off()` 和 `gd_eval_led_toggle()`，避免在应用中重复写板级引脚映射。

## 2. UART/USART

### 2.1 常用 API

| API | 作用 |
|---|---|
| `usart_deinit(usart)` | 复位 USART |
| `usart_baudrate_set(usart, baud)` | 设置波特率 |
| `usart_word_length_set(usart, length)` | 设置数据位长度 |
| `usart_parity_config(usart, parity)` | 设置无校验、偶校验或奇校验 |
| `usart_stop_bit_set(usart, stop_bits)` | 设置停止位 |
| `usart_transmit_config(usart, config)` | 使能/禁用发送器 |
| `usart_receive_config(usart, config)` | 使能/禁用接收器 |
| `usart_enable(usart)` / `usart_disable(usart)` | 使能/禁用 USART |
| `usart_data_transmit(usart, data)` | 写入待发送数据 |
| `usart_data_receive(usart)` | 读取接收数据，返回 `uint16_t` |
| `usart_flag_get(usart, flag)` | 查询状态标志 |
| `usart_flag_clear(usart, flag)` | 清除可清除的状态标志 |
| `usart_interrupt_enable(usart, interrupt)` | 使能 USART 中断 |
| `usart_interrupt_flag_get(usart, flag)` | 查询中断与标志状态 |
| `usart_interrupt_flag_clear(usart, flag)` | 清除对应中断标志 |
| `usart_dma_transmit_config(usart, config)` / `usart_dma_receive_config(usart, config)` | 使能/禁用 USART 的 DMA 请求 |

### 2.2 常见配置值

- 8 数据位：`USART_WL_8BIT`
- 无校验：`USART_PM_NONE`
- 1 个停止位：`USART_STB_1BIT`
- 发送器使能：`USART_TRANSMIT_ENABLE`
- 接收器使能：`USART_RECEIVE_ENABLE`
- FIFO 关闭时常见标志：`USART_FLAG_TBE`（发送数据缓冲区空）、`USART_FLAG_TC`（发送完成）、`USART_FLAG_RBNE`（接收数据可读）。
- FIFO 开启时对应关注 `USART_FLAG_TFNF`（发送 FIFO 未满）、`USART_FLAG_RFNE`（接收 FIFO 非空）。

`TBE` 表示可以继续写数据，不表示最后一个停止位已经从引脚发完；需要确认线路发送结束时检查 `TC`。接收时读出数据，并处理 `USART_FLAG_ORERR`、`USART_FLAG_FERR`、`USART_FLAG_PERR` 等错误标志。

### 2.3 初始化与轮询收发流程

1. 开启 USART 和 GPIO 时钟。
2. 将 TX/RX 引脚设为复用模式，配置 AF 编号、上下拉和输出属性。
3. 根据 USART 输入时钟设置波特率；配置数据位、校验位和停止位。
4. 分别使能发送器和接收器，再使能 USART。
5. 发送前等 `TBE`/`TFNF`；接收前等 `RBNE`/`RFNE`；等待必须带超时。

中断收发时，使用 `usart_interrupt_enable()` 配置中断源，并在 ISR 中尽量只取数/放数或记录事件；协议解析和长时间处理放在主循环或任务中。

## 3. SPI

### 3.1 常用 API

| API | 作用 |
|---|---|
| `spi_i2s_deinit(spi)` | 复位 SPI/I2S 外设 |
| `spi_struct_para_init(&config)` | 初始化 SPI 参数结构体默认值 |
| `spi_init(spi, &config)` | 按参数结构体配置 SPI |
| `spi_enable(spi)` / `spi_disable(spi)` | 使能/禁用 SPI |
| `spi_i2s_data_frame_size_config(spi, size)` | 设置数据帧位宽 |
| `spi_i2s_data_transmit(spi, data)` | 写入发送数据/帧 |
| `spi_i2s_data_receive(spi)` | 读取接收数据/帧 |
| `spi_i2s_flag_get(spi, flag)` | 查询状态标志 |
| `spi_i2s_flag_clear(spi, flag)` | 清除可清除的状态标志 |
| `spi_dma_enable(spi, request)` / `spi_dma_disable(spi, request)` | 使能/禁用 SPI 的 DMA 请求 |
| `spi_nss_internal_low(spi)` / `spi_nss_internal_high(spi)` | 软件 NSS 模式下控制内部 NSS 电平 |

### 3.2 参数结构体

`spi_parameter_struct` 的主要字段如下：

| 字段 | 常见配置 |
|---|---|
| `device_mode` | `SPI_MASTER` 或 `SPI_SLAVE` |
| `trans_mode` | `SPI_TRANSMODE_FULLDUPLEX`、只收或双向模式 |
| `data_size` | `SPI_DATASIZE_8BIT` 等，支持范围见模块 API |
| `nss` | `SPI_NSS_SOFT` 或 `SPI_NSS_HARD` |
| `endian` | `SPI_ENDIAN_MSB` 或 `SPI_ENDIAN_LSB` |
| `clock_polarity_phase` | `SPI_CK_PL_*`，应匹配从设备 CPOL/CPHA |
| `prescale` | `SPI_PSC_2` 到 `SPI_PSC_256`，按外设允许频率选择 |

先调用 `spi_struct_para_init()`，再覆盖需要的字段，最后调用 `spi_init()`。API 默认参数不一定适合目标器件；特别要核对主从模式、数据帧宽度、NSS、时钟极性/相位和分频。

### 3.3 传输注意事项

- SPI 通常是全双工：发送时同步接收，接收时也需要产生时钟。即使应用不使用返回数据，也要按传输模式处理 RX FIFO，避免溢出。
- 读取数据前可查询 `SPI_FLAG_RWNE`（接收 FIFO 中有数据）；错误检查关注 `SPI_FLAG_RXORERR`、`SPI_FLAG_CRCERR`、`SPI_FLAG_CONFERR` 等。
- NSS 可由硬件控制，也可用软件控制或普通 GPIO 控制；片选的有效电平和保持时间由器件时序决定。
- 多字节命令、地址、dummy byte 和数据阶段的片选通常要保持符合从设备协议，不能假设每个字节自动产生独立片选。
- SPI 模式 0/1/2/3 的对应宏和采样边沿请以从设备手册为准，不要只看“上升沿/下降沿”的经验描述。

## 4. I2C

### 4.1 常用 API

| API | 作用 |
|---|---|
| `i2c_deinit(i2c)` | 复位 I2C |
| `i2c_timing_config(i2c, psc, scl_delay, sda_delay)` | 设置 I2C 时序预分频和数据延迟 |
| `i2c_master_clock_config(i2c, sclh, scll)` | 配置主机 SCL 高、低电平周期 |
| `i2c_enable(i2c)` / `i2c_disable(i2c)` | 使能/禁用 I2C |
| `i2c_start_on_bus(i2c)` / `i2c_stop_on_bus(i2c)` | 产生 START/STOP |
| `i2c_master_addressing(i2c, address, direction)` | 设置主机目标地址和读写方向 |
| `i2c_transfer_byte_number_config(i2c, count)` | 设置本次要传输的字节数 |
| `i2c_address10_enable(i2c)` / `i2c_address10_disable(i2c)` | 使能/禁用主机 10 位寻址 |
| `i2c_address_config(i2c, address, format)` | 配置从机本地地址及 7/10 位地址格式 |
| `i2c_automatic_end_enable(i2c)` / `i2c_automatic_end_disable(i2c)` | 使能/禁用主机自动结束模式 |
| `i2c_reload_enable(i2c)` / `i2c_reload_disable(i2c)` | 使能/禁用传输重载模式 |
| `i2c_data_transmit(i2c, data)` | 写入待发送字节 |
| `i2c_data_receive(i2c)` | 读取接收字节 |
| `i2c_flag_get(i2c, flag)` / `i2c_flag_clear(i2c, flag)` | 查询/清除状态标志 |
| `i2c_dma_enable(i2c, request)` / `i2c_dma_disable(i2c, request)` | 使能/禁用 I2C 的 DMA 请求 |

主机方向常用 `I2C_MASTER_TRANSMIT` 和 `I2C_MASTER_RECEIVE`。从机本地地址格式由 `i2c_address_config()` 配合 `I2C_ADDFORMAT_7BITS` 或 `I2C_ADDFORMAT_10BITS` 设置；主机 10 位寻址则使用 `i2c_address10_enable()`。

### 4.2 主机事务思路

1. 开启 I2C/GPIO 时钟，配置 SCL/SDA 复用功能和开漏输出。
2. 确认总线有合适的上拉电阻，并根据 I2C 输入时钟计算 `psc`、延迟、`sclh` 和 `scll`。
3. 使能 I2C；发 START，设置目标地址和读写方向。
4. 按手册规定的状态机检查 ACK/NACK、TBE、RBNE、TC/TCR 等标志，逐字节收发。
5. 按事务长度和自动结束/重载模式正确结束事务并发 STOP。
6. 出错时记录 NACK、BERR、LOSTARB、TIMEOUT 等状态，释放/恢复总线。

`i2c_master_addressing()` 的 `address` 在驱动注释中范围为 `0..0x3FF`。7/10 位地址的具体编码以及是否需要移位，必须按本系列驱动实现和参考手册确认；不要直接套用其他厂商 HAL 的地址传参习惯。

I2C 是开漏总线，SCL/SDA 不能按普通推挽输出处理。总线速率也受上拉、电容、走线和器件时序约束，软件配置正确不代表电气条件一定满足。

## 5. ADC

### 5.1 常用 API

| API | 作用 |
|---|---|
| `adc_deinit(adc)` | 复位 ADC |
| `adc_clock_config(adc, prescaler)` | 配置 ADC 时钟分频 |
| `adc_resolution_config(adc, resolution)` | 设置分辨率 |
| `adc_data_alignment_config(adc, alignment)` | 设置结果左/右对齐 |
| `adc_special_function_config(adc, function, ENABLE/DISABLE)` | 配置扫描、连续等特殊工作模式 |
| `adc_channel_length_config(adc, sequence, length)` | 设置规则/注入序列长度 |
| `adc_routine_channel_config(adc, rank, channel, sample_time)` | 配置规则组通道、顺序和采样时间 |
| `adc_inserted_channel_config(adc, rank, channel, sample_time)` | 配置注入组通道 |
| `adc_internal_channel_config(channel, ENABLE/DISABLE)` | 开启温度、VREFINT、VBAT 等内部通道 |
| `adc_enable(adc)` / `adc_disable(adc)` | 使能/禁用 ADC |
| `adc_calibration_enable(adc)` | 启动 ADC 校准 |
| `adc_software_trigger_enable(adc, sequence)` | 软件触发转换 |
| `adc_external_trigger_config(adc, sequence, trigger)` | 配置外部触发 |
| `adc_flag_get(adc, flag)` / `adc_flag_clear(adc, flag)` | 查询/清除 EOC、溢出等标志 |
| `adc_routine_data_read(adc)` | 读取规则组结果 |
| `adc_inserted_data_read(adc, channel)` | 读取注入组结果 |
| `adc_dma_mode_enable(adc)` / `adc_dma_mode_disable(adc)` | 使能/禁用 ADC DMA 请求 |

### 5.2 单次规则组采样的配置步骤

1. 将模拟输入脚配置为 `GPIO_MODE_ANALOG`，确认该脚对应的 ADC 通道及输入电压范围。
2. 配置 ADC 时钟、分辨率、对齐方式和所需工作模式。
3. 配置规则序列长度及每个 rank 的通道和采样时间。
4. 若采样内部温度/VREFINT/VBAT，先使能对应内部通道，并满足数据手册规定的启动/稳定时间。
5. 使能 ADC，按本系列要求执行校准。
6. 软件触发或设置定时器等外部触发，等待 `ADC_FLAG_EOC` 后读取 `adc_routine_data_read()`。
7. 根据分辨率、对齐方式、参考电压和前端电路将原始码转换为物理量。

本驱动对 `adc_routine_channel_config()` 的 `rank` 说明为 `0..15`；`sample_time` 是该芯片编码值，源码注释给出的有效范围会因 ADC 实例而不同（ADC0/1 与 ADC2 不同）。不能把它直接当微秒，也不要未经确认就把别的系列 `ADC_SAMPLETIME_x` 常量拿来使用。

## 6. DMA

### 6.1 常用 API

| API | 作用 |
|---|---|
| `dma_deinit(dma, channel)` | 复位 DMA 通道 |
| `dma_single_data_para_struct_init(&config)` | 初始化单数据模式参数结构体 |
| `dma_single_data_mode_init(dma, channel, &config)` | 配置单数据模式 |
| `dma_multi_data_para_struct_init(&config)` / `dma_multi_data_mode_init(...)` | 初始化/配置多数据模式 |
| `dma_channel_enable(dma, channel)` / `dma_channel_disable(dma, channel)` | 使能/禁用 DMA 通道 |
| `dma_transfer_number_config(dma, channel, number)` | 设置传输项数 |
| `dma_transfer_number_get(dma, channel)` | 查询剩余传输项数 |
| `dma_flag_get(dma, channel, flag)` / `dma_flag_clear(...)` | 查询/清除 DMA 通道标志 |
| `dma_interrupt_enable(dma, channel, interrupt)` | 使能 DMA 中断 |
| `dma_interrupt_flag_get(dma, channel, flag)` / `dma_interrupt_flag_clear(...)` | 查询/清除 DMA 中断标志 |

单数据模式配置结构 `dma_single_data_parameter_struct` 的字段包括：

| 字段 | 含义 |
|---|---|
| `request` | 外设/触发请求选择（`DMA_REQUEST_x`） |
| `periph_addr` | 外设端地址 |
| `periph_inc` | 外设地址是否递增 |
| `memory0_addr` | 内存缓冲区地址 |
| `memory_inc` | 内存地址是否递增 |
| `periph_memory_width` | 两端数据宽度，8/16/32 位 |
| `circular_mode` | 普通或循环模式 |
| `direction` | 外设到内存、内存到外设或内存到内存 |
| `number` | 传输项数，不是字节数 |
| `priority` | 通道优先级 |

### 6.2 配置 DMA 前确认

- 先选对 DMA 控制器、通道和 `DMA_REQUEST_x`，并确认请求映射允许该外设连接该通道。
- 传输方向必须与外设和内存角色一致。
- 外设寄存器地址通常固定，故 `periph_inc` 关闭；内存数组通常递增，故 `memory_inc` 打开。
- 数据宽度、源/目的缓冲区类型和对齐必须匹配；传输数量按数据项计数。
- 每次重新配置前先禁用通道、清理旧标志，再设置地址和数量，最后使能外设 DMA 请求与 DMA 通道。
- 普通模式完成后检查传输完成/错误标志并关闭通道；循环模式要区分半传输和全传输，避免 CPU 读取 DMA 正在写的区域。
- `dma_single_data_para_struct_init()` 的默认 request/其他字段不一定适用于目标外设；显式设置所有必需字段，尤其是 request、方向、地址、宽度和传输项数。

### 6.3 与外设 API 配合

DMA 通常需要两边都打开请求：

- ADC：`adc_dma_mode_enable(adc)`，并配置 DMA 请求、源/目标和通道。
- USART：`usart_dma_receive_config()` 或 `usart_dma_transmit_config()`，再配置 DMA。
- SPI：`spi_dma_enable(spi, request)`，再配置对应 RX/TX DMA。
- I2C：`i2c_dma_enable(i2c, request)`，再配置传输方向。

不同外设的完成条件和停止顺序不同，必须同时阅读外设和 DMA 两边的 API 说明。

## 7. 外设组合用法

### ADC + 定时器 + DMA

适用于周期采样：

1. 定时器产生稳定触发频率。
2. ADC 配置通道序列并选择该触发源。
3. ADC 转换结果通过 DMA 搬到内存数组。
4. CPU 在半传输/全传输完成后处理一块数据。

这种方式比在主循环里“延时—启动转换—读结果”更容易获得稳定采样间隔。

### USART + DMA

接收方向通常使用循环 DMA 或分段缓冲区，再结合空闲线/接收 FIFO 状态判断新数据长度。不要在 ISR 中解析整帧；先确定已接收数据范围，再在主循环解析。

### Cortex-M7 Cache 注意

本工程应用启用了 D-Cache。DMA 与 CPU 共享缓冲区时，要根据内存区域和芯片要求在 DMA 读内存前 clean，在 DMA 写内存后 invalidate；还要满足 Cache 行对齐和 DMA 可访问区域限制。`volatile` 不能替代 Cache 一致性维护。

## 8. 调试检查清单

- 外设时钟是否开启，复位是否释放？
- 引脚是否选到正确端口、AF、上下拉和输出类型？
- 外设时钟源/分频是否与波特率、SPI 频率、I2C 时序或 ADC 时钟相符？
- 等待标志是否有超时？状态位清除方式是否正确？
- UART 是否区分 TBE/TFNF 与 TC？FIFO 开关和标志使用是否匹配？
- SPI 是否处理了同时接收的数据和片选保持时间？
- I2C 是否有外部上拉，ACK/NACK、STOP、总线忙和错误恢复是否处理？
- ADC 通道、采样时间、分辨率、触发源和模拟输入范围是否确认？
- DMA 的请求、通道、方向、宽度、地址递增、项数和 Cache 操作是否一致？
- 用逻辑分析仪/示波器确认真实波形，而不只依据“函数调用成功”。

## 模块完整 API 页面

- [GPIO 完整 API](./Firmware/API/gd32h73x_75x_gpio_api.md)
- [USART 完整 API](./Firmware/API/gd32h73x_75x_usart_api.md)
- [SPI 完整 API](./Firmware/API/gd32h73x_75x_spi_api.md)
- [I2C 完整 API](./Firmware/API/gd32h73x_75x_i2c_api.md)
- [ADC 完整 API](./Firmware/API/gd32h73x_75x_adc_api.md)
- [DMA 完整 API](./Firmware/API/gd32h73x_75x_dma_api.md)
- [API 学习路线总索引](./Firmware/API/README.md)
