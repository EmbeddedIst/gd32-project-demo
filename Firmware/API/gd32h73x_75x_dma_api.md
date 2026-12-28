# GD32H73X 75X DMA API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_dma.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h)。
- 实现文件：[gd32h73x_75x_dma.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c)。

## 函数 API

提取到 55 个顶层函数声明/内联函数。

### `dma_deinit`

```c
void dma_deinit(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** deinitialize DMA registers of a channel (API_ID(0x0001U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel is deinitialized only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:977](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L977)；[gd32h73x_75x_dma.c:63](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L63)。

### `dma_single_data_para_struct_init`

```c
void dma_single_data_para_struct_init(dma_single_data_parameter_struct *init_struct);
```

**说明：** initialize the DMA single data mode parameters structure with the default values (API_ID(0x0002U))
**参数：**
- `init_struct` \\[out\\]: the initialization data needed to initialize DMA channel
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:979](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L979)；[gd32h73x_75x_dma.c:96](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L96)。

### `dma_multi_data_para_struct_init`

```c
void dma_multi_data_para_struct_init(dma_multi_data_parameter_struct *init_struct);
```

**说明：** initialize the DMA multi data mode parameters structure with the default values (API_ID(0x0003U))
**参数：**
- `init_struct` \\[out\\]: the initialization data needed to initialize DMA channel
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:981](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L981)；[gd32h73x_75x_dma.c:125](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L125)。

### `dma_single_data_mode_init`

```c
void dma_single_data_mode_init(uint32_t dma_periph, dma_channel_enum channelx, dma_single_data_parameter_struct *init_struct);
```

**说明：** initialize DMA single data mode (API_ID(0x0004U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `init_struct` \\[in\\]: the data needed to initialize DMA single data mode request: DMA_REQUEST_x x is the type of
  request periph_addr: peripheral base address periph_inc:
  DMA_PERIPH_INCREASE_ENABLE,DMA_PERIPH_INCREASE_DISABLE,DMA_PERIPH_INCREASE_FIX memory0_addr: memory base address
  memory_inc: DMA_MEMORY_INCREASE_ENABLE,DMA_MEMORY_INCREASE_DISABLE periph_memory_width:
  DMA_PERIPH_WIDTH_8BIT,DMA_PERIPH_WIDTH_16BIT,DMA_PERIPH_WIDTH_32BIT circular_mode:
  DMA_CIRCULAR_MODE_ENABLE,DMA_CIRCULAR_MODE_DISABLE direction:
  DMA_PERIPH_TO_MEMORY,DMA_MEMORY_TO_PERIPH,DMA_MEMORY_TO_MEMORY number: the number of remaining data to be transferred
  by the DMA priority: DMA_PRIORITY_LOW,DMA_PRIORITY_MEDIUM,DMA_PRIORITY_HIGH,DMA_PRIORITY_ULTRA_HIGH
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:983](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L983)；[gd32h73x_75x_dma.c:172](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L172)。

### `dma_multi_data_mode_init`

```c
void dma_multi_data_mode_init(uint32_t dma_periph, dma_channel_enum channelx, dma_multi_data_parameter_struct *init_struct);
```

**说明：** initialize DMA multi data mode (API_ID(0x0005U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `dma_multi_data_parameter_struct` \\[in\\]: the data needed to initialize DMA multi data mode request: DMA_REQUEST_x x
  is the type of request periph_addr: peripheral base address periph_width:
  DMA_PERIPH_WIDTH_8BIT,DMA_PERIPH_WIDTH_16BIT,DMA_PERIPH_WIDTH_32BIT periph_inc:
  DMA_PERIPH_INCREASE_ENABLE,DMA_PERIPH_INCREASE_DISABLE,DMA_PERIPH_INCREASE_FIX memory0_addr: memory0 base address
  memory_width: DMA_MEMORY_WIDTH_8BIT,DMA_MEMORY_WIDTH_16BIT,DMA_MEMORY_WIDTH_32BIT memory_inc:
  DMA_MEMORY_INCREASE_ENABLE,DMA_MEMORY_INCREASE_DISABLE memory_burst_width:
  DMA_MEMORY_BURST_SINGLE,DMA_MEMORY_BURST_4_BEAT,DMA_MEMORY_BURST_8_BEAT,DMA_MEMORY_BURST_16_BEAT periph_burst_width:
  DMA_PERIPH_BURST_SINGLE,DMA_PERIPH_BURST_4_BEAT,DMA_PERIPH_BURST_8_BEAT,DMA_PERIPH_BURST_16_BEAT critical_value:
  DMA_FIFO_1_WORD,DMA_FIFO_2_WORD,DMA_FIFO_3_WORD,DMA_FIFO_4_WORD circular_mode:
  DMA_CIRCULAR_MODE_ENABLE,DMA_CIRCULAR_MODE_DISABLE direction:
  DMA_PERIPH_TO_MEMORY,DMA_MEMORY_TO_PERIPH,DMA_MEMORY_TO_MEMORY number: the number of remaining data to be transferred
  by the DMA priority: DMA_PRIORITY_LOW,DMA_PRIORITY_MEDIUM,DMA_PRIORITY_HIGH,DMA_PRIORITY_ULTRA_HIGH
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:985](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L985)；[gd32h73x_75x_dma.c:274](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L274)。

### `dma_periph_address_config`

```c
void dma_periph_address_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t address);
```

**说明：** configure DMA peripheral base address (API_ID(0x0006U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to set peripheral base address only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `address` \\[in\\]: peripheral base address, ranges from 0x00000000 to 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:989](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L989)；[gd32h73x_75x_dma.c:366](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L366)。

### `dma_memory_address_config`

```c
void dma_memory_address_config(uint32_t dma_periph, dma_channel_enum channelx, uint8_t memory_flag, uint32_t address);
```

**说明：** configure DMA memory base address (API_ID(0x0007U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to set memory base address only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `memory_flag` \\[in\\]: the selected memory
  - 取值/补充：DMA_MEMORY_0: DMA memory 0
  - 取值/补充：DMA_MEMORY_1: DMA memory 1
- `address` \\[in\\]: memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:991](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L991)；[gd32h73x_75x_dma.c:392](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L392)。

### `dma_transfer_number_config`

```c
void dma_transfer_number_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t number);
```

**说明：** configure the number of remaining data to be transferred by the DMA (API_ID(0x0008U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to set number only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `number` \\[in\\]: the number of remaining data to be transferred by the DMA, ranges from 0x00000000 to 0x0000FFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:993](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L993)；[gd32h73x_75x_dma.c:419](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L419)。

### `dma_transfer_number_get`

```c
uint32_t dma_transfer_number_get(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** get the number of remaining data to be transferred by the DMA (API_ID(0x0009U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to get number only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- uint32_t: the number of remaining data to be transferred by the DMA, ranges from 0x00000000 to 0x0000FFFF

定义位置：[gd32h73x_75x_dma.h:995](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L995)；[gd32h73x_75x_dma.c:443](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L443)。

### `dma_priority_config`

```c
void dma_priority_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t priority);
```

**说明：** configure priority level of DMA channel (API_ID(0x000AU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `priority` \\[in\\]: priority level of this channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_PRIORITY_LOW: low priority
  - 取值/补充：DMA_PRIORITY_MEDIUM: medium priority
  - 取值/补充：DMA_PRIORITY_HIGH: high priority
  - 取值/补充：DMA_PRIORITY_ULTRA_HIGH: ultra high priority
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:997](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L997)；[gd32h73x_75x_dma.c:474](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L474)。

### `dma_memory_burst_beats_config`

```c
void dma_memory_burst_beats_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t mbeat);
```

**说明：** configure transfer burst beats of memory (API_ID(0x000BU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `mbeat` \\[in\\]: memory transfer burst beats
  - 取值/补充：DMA_MEMORY_BURST_SINGLE: memory transfer single burst
  - 取值/补充：DMA_MEMORY_BURST_4_BEAT: memory transfer 4-beat burst
  - 取值/补充：DMA_MEMORY_BURST_8_BEAT: memory transfer 8-beat burst
  - 取值/补充：DMA_MEMORY_BURST_16_BEAT: memory transfer 16-beat burst
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:999](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L999)；[gd32h73x_75x_dma.c:508](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L508)。

### `dma_periph_burst_beats_config`

```c
void dma_periph_burst_beats_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t pbeat);
```

**说明：** configure transfer burst beats of peripheral (API_ID(0x000CU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `pbeat` \\[in\\]: peripheral transfer burst beats only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_PERIPH_BURST_SINGLE: peripheral transfer single burst
  - 取值/补充：DMA_PERIPH_BURST_4_BEAT: peripheral transfer 4-beat burst
  - 取值/补充：DMA_PERIPH_BURST_8_BEAT: peripheral transfer 8-beat burst
  - 取值/补充：DMA_PERIPH_BURST_16_BEAT: peripheral transfer 16-beat burst
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1001](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1001)；[gd32h73x_75x_dma.c:543](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L543)。

### `dma_memory_width_config`

```c
void dma_memory_width_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t msize);
```

**说明：** configure transfer data size of memory (API_ID(0x000DU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `msize` \\[in\\]: transfer data size of memory only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_MEMORY_WIDTH_8BIT: transfer data size of memory is 8-bit
  - 取值/补充：DMA_MEMORY_WIDTH_16BIT: transfer data size of memory is 16-bit
  - 取值/补充：DMA_MEMORY_WIDTH_32BIT: transfer data size of memory is 32-bit
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1003](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1003)；[gd32h73x_75x_dma.c:577](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L577)。

### `dma_periph_width_config`

```c
void dma_periph_width_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t psize);
```

**说明：** configure transfer data size of peripheral (API_ID(0x000EU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `psize` \\[in\\]: transfer data size of peripheral only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_PERIPH_WIDTH_8BIT: transfer data size of peripheral is 8-bit
  - 取值/补充：DMA_PERIPH_WIDTH_16BIT: transfer data size of peripheral is 16-bit
  - 取值/补充：DMA_PERIPH_WIDTH_32BIT: transfer data size of peripheral is 32-bit
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1005](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1005)；[gd32h73x_75x_dma.c:613](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L613)。

### `dma_memory_address_generation_config`

```c
void dma_memory_address_generation_config(uint32_t dma_periph, dma_channel_enum channelx, uint8_t generation_algorithm);
```

**说明：** configure memory address generation algorithm (API_ID(0x000FU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `generation_algorithm` \\[in\\]: the address generation algorithm only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_MEMORY_INCREASE_ENABLE: next address of memory is increasing address mode
  - 取值/补充：DMA_MEMORY_INCREASE_DISABLE: next address of memory is fixed address mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1007](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1007)；[gd32h73x_75x_dma.c:648](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L648)。

### `dma_peripheral_address_generation_config`

```c
void dma_peripheral_address_generation_config(uint32_t dma_periph, dma_channel_enum channelx, uint8_t generation_algorithm);
```

**说明：** configure peripheral address generation algorithm (API_ID(0x0010U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `generation_algorithm` \\[in\\]: the address generation algorithm only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_PERIPH_INCREASE_ENABLE: next address of peripheral is increasing address mode
  - 取值/补充：DMA_PERIPH_INCREASE_DISABLE: next address of peripheral is fixed address mode
  - 取值/补充：DMA_PERIPH_INCREASE_FIX: increasing steps of peripheral address is fixed
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1009](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1009)；[gd32h73x_75x_dma.c:681](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L681)。

### `dma_circulation_enable`

```c
void dma_circulation_enable(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** enable DMA circulation mode (API_ID(0x0011U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1011](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1011)；[gd32h73x_75x_dma.c:712](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L712)。

### `dma_circulation_disable`

```c
void dma_circulation_disable(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** disable DMA circulation mode (API_ID(0x0012U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1013](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1013)；[gd32h73x_75x_dma.c:734](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L734)。

### `dma_channel_enable`

```c
void dma_channel_enable(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** enable DMA channel (API_ID(0x0013U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1015](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1015)；[gd32h73x_75x_dma.c:756](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L756)。

### `dma_channel_disable`

```c
void dma_channel_disable(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** disable DMA channel (API_ID(0x0014U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1017](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1017)；[gd32h73x_75x_dma.c:778](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L778)。

### `dma_transfer_direction_config`

```c
void dma_transfer_direction_config(uint32_t dma_periph, dma_channel_enum channelx, uint8_t direction);
```

**说明：** configure the direction of data transfer on the channel (API_ID(0x0015U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `direction` \\[in\\]: specify the direction of data transfer only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_PERIPH_TO_MEMORY: read from peripheral and write to memory
  - 取值/补充：DMA_MEMORY_TO_PERIPH: read from memory and write to peripheral
  - 取值/补充：DMA_MEMORY_TO_MEMORY: read from memory and write to memory
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1019](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1019)；[gd32h73x_75x_dma.c:805](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L805)。

### `dma_switch_buffer_mode_config`

```c
void dma_switch_buffer_mode_config(uint32_t dma_periph, dma_channel_enum channelx, uint32_t memory1_addr, uint32_t memory_select);
```

**说明：** configure DMA switch buffer mode (API_ID(0x0016U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `memory1_addr` \\[in\\]: memory1 base address, ranges from 0x00000000 to 0xFFFFFFFF
- `memory_select` \\[in\\]: the selected memory
  - 取值/补充：DMA_MEMORY_0: DMA memory 0
  - 取值/补充：DMA_MEMORY_1: DMA memory 1
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1021](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1021)；[gd32h73x_75x_dma.c:840](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L840)。

### `dma_using_memory_get`

```c
uint32_t dma_using_memory_get(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** get DMA using memory (API_ID(0x0017U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- the using memory, DMA_MEMORY_0 or DMA_MEMORY_1

定义位置：[gd32h73x_75x_dma.h:1023](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1023)；[gd32h73x_75x_dma.c:871](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L871)。

### `dma_switch_buffer_mode_enable`

```c
void dma_switch_buffer_mode_enable(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** enable DMA switch buffer mode (API_ID(0x0018U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1025](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1025)；[gd32h73x_75x_dma.c:900](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L900)。

### `dma_switch_buffer_mode_disable`

```c
void dma_switch_buffer_mode_disable(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** disable DMA switch buffer mode (API_ID(0x0019U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1027](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1027)；[gd32h73x_75x_dma.c:923](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L923)。

### `dma_fifo_status_get`

```c
uint32_t dma_fifo_status_get(uint32_t dma_periph, dma_channel_enum channelx);
```

**说明：** get DMA FIFO status (API_ID(0x001AU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
**返回值：**
- the number of words stored in FIFO
**注记：**
- DMA_FIFO_CNT_NO_DATA: no data
- DMA_FIFO_CNT_1_WORD: 1 word
- DMA_FIFO_CNT_2_WORD: 2 words
- DMA_FIFO_CNT_3_WORD: 3 words
- DMA_FIFO_CNT_EMPTY: empty
- DMA_FIFO_CNT_FULL: full

定义位置：[gd32h73x_75x_dma.h:1029](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1029)；[gd32h73x_75x_dma.c:952](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L952)。

### `dma_flag_get`

```c
FlagStatus dma_flag_get(uint32_t dma_periph, dma_channel_enum channelx, uint32_t flag);
```

**说明：** get DMA flag (API_ID(0x001BU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to get flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `flag` \\[in\\]: specify get which flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_FLAG_FEE: FIFO error and exception flag
  - 取值/补充：DMA_FLAG_SDE: single data mode exception flag
  - 取值/补充：DMA_FLAG_TAE: transfer access error flag
  - 取值/补充：DMA_FLAG_HTF: half transfer finish flag
  - 取值/补充：DMA_FLAG_FTF: full transfer finish flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_dma.h:1033](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1033)；[gd32h73x_75x_dma.c:984](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L984)。

### `dma_flag_clear`

```c
void dma_flag_clear(uint32_t dma_periph, dma_channel_enum channelx, uint32_t flag);
```

**说明：** clear DMA flag (API_ID(0x001CU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to clear flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `flag` \\[in\\]: specify get which flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_FLAG_FEE: FIFO error and exception flag
  - 取值/补充：DMA_FLAG_SDE: single data mode exception flag
  - 取值/补充：DMA_FLAG_TAE: transfer access error flag
  - 取值/补充：DMA_FLAG_HTF: half transfer finish flag
  - 取值/补充：DMA_FLAG_FTF: full transfer finish flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1035](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1035)；[gd32h73x_75x_dma.c:1029](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1029)。

### `dma_interrupt_enable`

```c
void dma_interrupt_enable(uint32_t dma_periph, dma_channel_enum channelx, uint32_t interrupt);
```

**说明：** enable DMA interrupt (API_ID(0x001DU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `interrupt` \\[in\\]: specify which interrupt to enable one or more parameters can be selected which are shown as below:
  - 取值/补充：DMA_INT_SDE: single data mode exception interrupt
  - 取值/补充：DMA_INT_TAE: transfer access error interrupt
  - 取值/补充：DMA_INT_HTF: half transfer finish interrupt
  - 取值/补充：DMA_INT_FTF: full transfer finish interrupt
  - 取值/补充：DMA_INT_FEE: FIFO exception interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1037](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1037)；[gd32h73x_75x_dma.c:1063](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1063)。

### `dma_interrupt_disable`

```c
void dma_interrupt_disable(uint32_t dma_periph, dma_channel_enum channelx, uint32_t interrupt);
```

**说明：** disable DMA interrupt (API_ID(0x001EU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `interrupt` \\[in\\]: specify which interrupt to disable one or more parameters can be selected which are shown as below:
  - 取值/补充：DMA_INT_SDE: single data mode exception interrupt
  - 取值/补充：DMA_INT_TAE: transfer access error interrupt
  - 取值/补充：DMA_INT_HTF: half transfer finish interrupt
  - 取值/补充：DMA_INT_FTF: full transfer finish interrupt
  - 取值/补充：DMA_INT_FEE: FIFO exception interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1039](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1039)；[gd32h73x_75x_dma.c:1097](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1097)。

### `dma_interrupt_flag_get`

```c
FlagStatus dma_interrupt_flag_get(uint32_t dma_periph, dma_channel_enum channelx, uint32_t int_flag);
```

**说明：** get DMA interrupt flag (API_ID(0x001FU))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to get interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `int_flag` \\[in\\]: specify get which flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_INT_FLAG_FEE: FIFO error and exception flag
  - 取值/补充：DMA_INT_FLAG_SDE: single data mode exception flag
  - 取值/补充：DMA_INT_FLAG_TAE: transfer access error flag
  - 取值/补充：DMA_INT_FLAG_HTF: half transfer finish flag
  - 取值/补充：DMA_INT_FLAG_FTF: full transfer finish flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_dma.h:1041](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1041)；[gd32h73x_75x_dma.c:1131](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1131)。

### `dma_interrupt_flag_clear`

```c
void dma_interrupt_flag_clear(uint32_t dma_periph, dma_channel_enum channelx, uint32_t int_flag);
```

**说明：** clear DMA interrupt flag (API_ID(0x0020U))
**参数：**
- `dma_periph` \\[in\\]: DMAx(x=0,1)
- `channelx` \\[in\\]: specify which DMA channel to clear interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_CHx(x=0..7)
- `int_flag` \\[in\\]: specify get which flag only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_INT_FLAG_FEE: FIFO error and exception flag
  - 取值/补充：DMA_INT_FLAG_SDE: single data mode exception flag
  - 取值/补充：DMA_INT_FLAG_TAE: transfer accesss error flag
  - 取值/补充：DMA_INT_FLAG_HTF: half transfer finish flag
  - 取值/补充：DMA_INT_FLAG_FTF: full transfer finish flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1043](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1043)；[gd32h73x_75x_dma.c:1224](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1224)。

### `dmamux_sync_struct_para_init`

```c
void dmamux_sync_struct_para_init(dmamux_sync_parameter_struct *init_struct);
```

**说明：** initialize the parameters of DMAMUX synchronization mode structure with the default values (API_ID(0x0021U))
**参数：**
- `init_struct` \\[out\\]: the initialization data needed to initialize DMAMUX request multiplexer channel synchronization mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1048](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1048)；[gd32h73x_75x_dma.c:1248](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1248)。

### `dmamux_synchronization_init`

```c
void dmamux_synchronization_init(dmamux_multiplexer_channel_enum channelx, dmamux_sync_parameter_struct *init_struct);
```

**说明：** initialize DMAMUX request multiplexer channel synchronization mode (API_ID(0x0022U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
- `init_struct` \\[in\\]: the data needed to initialize DMAMUX request multiplexer channel sync_id: DMAMUX_SYNC_EXTI0,
  DMAMUX_SYNC_EXTI1, DMAMUX_SYNC_EXTI2, DMAMUX_SYNC_EXTI3, DMAMUX_SYNC_EXTI4, DMAMUX_SYNC_EXTI5, DMAMUX_SYNC_EXTI6,
  DMAMUX_SYNC_EXTI7, DMAMUX_SYNC_EXTI8, DMAMUX_SYNC_EXTI9, DMAMUX_SYNC_EXTI10, DMAMUX_SYNC_EXTI11, DMAMUX_SYNC_EXTI12,
  DMAMUX_SYNC_EXTI13, DMAMUX_SYNC_EXTI14, DMAMUX_SYNC_EXTI15, DMAMUX_SYNC_EVT0_OUT, DMAMUX_SYNC_EVT1_OUT,
  DMAMUX_SYNC_EVT2_OUT, DMAMUX_SYNC_EVT3_OUT, DMAMUX_SYNC_EVT4_OUT, DMAMUX_SYNC_EVT5_OUT, DMAMUX_SYNC_EVT6_OUT,
  DMAMUX_SYNC_RTC_WAKEUP, DMAMUX_SYNC_CMP0_OUTPUT, DMAMUX_SYNC_I2C0_WAKEUP, DMAMUX_SYNC_I2C1_WAKEUP,
  DMAMUX_SYNC_I2C2_WAKEUP, DMAMUX_SYNC_I2C3_WAKEUP sync_polarity: DMAMUX_SYNC_NO_EVENT, DMAMUX_SYNC_RISING,
  DMAMUX_SYNC_FALLING, DMAMUX_SYNC_RISING_FALLING request_number: the number of DMA request that will be authorized
  after a sync event, from 1 to 32
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1050](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1050)；[gd32h73x_75x_dma.c:1283](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1283)。

### `dmamux_synchronization_enable`

```c
void dmamux_synchronization_enable(dmamux_multiplexer_channel_enum channelx);
```

**说明：** enable synchronization mode (API_ID(0x0023U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1052](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1052)；[gd32h73x_75x_dma.c:1317](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1317)。

### `dmamux_synchronization_disable`

```c
void dmamux_synchronization_disable(dmamux_multiplexer_channel_enum channelx);
```

**说明：** disable synchronization mode (API_ID(0x0024U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1054](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1054)；[gd32h73x_75x_dma.c:1330](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1330)。

### `dmamux_event_generation_enable`

```c
void dmamux_event_generation_enable(dmamux_multiplexer_channel_enum channelx);
```

**说明：** enable event generation (API_ID(0x0025U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1056](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1056)；[gd32h73x_75x_dma.c:1342](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1342)。

### `dmamux_event_generation_disable`

```c
void dmamux_event_generation_disable(dmamux_multiplexer_channel_enum channelx);
```

**说明：** disable event generation (API_ID(0x0026U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1058](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1058)；[gd32h73x_75x_dma.c:1355](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1355)。

### `dmamux_gen_struct_para_init`

```c
void dmamux_gen_struct_para_init(dmamux_gen_parameter_struct *init_struct);
```

**说明：** initialize the parameters of DMAMUX request generator structure with the default values (API_ID(0x0027U))
**参数：**
- `init_struct` \\[out\\]: the initialization data needed to initialize DMAMUX request generator channel
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1062](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1062)；[gd32h73x_75x_dma.c:1366](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1366)。

### `dmamux_request_generator_init`

```c
void dmamux_request_generator_init(dmamux_generator_channel_enum channelx, dmamux_gen_parameter_struct *init_struct);
```

**说明：** initialize DMAMUX request generator channel (API_ID(0x0028U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request generator channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GENCHx(x=0..7)
- `init_struct` \\[in\\]: the data needed to initialize DMAMUX request generator channel trigger_id:
  DMAMUX_TRIGGER_EXTI0, DMAMUX_TRIGGER_EXTI1, DMAMUX_TRIGGER_EXTI2, DMAMUX_TRIGGER_EXTI3, DMAMUX_TRIGGER_EXTI4,
  DMAMUX_TRIGGER_EXTI5, DMAMUX_TRIGGER_EXTI6, DMAMUX_TRIGGER_EXTI7, DMAMUX_TRIGGER_EXTI8, DMAMUX_TRIGGER_EXTI9,
  DMAMUX_TRIGGER_EXTI10, DMAMUX_TRIGGER_EXTI11, DMAMUX_TRIGGER_EXTI12, DMAMUX_TRIGGER_EXTI13, DMAMUX_TRIGGER_EXTI14,
  DMAMUX_TRIGGER_EXTI15, DMAMUX_TRIGGER_EVT0_OUT, DMAMUX_TRIGGER_EVT1_OUT, DMAMUX_TRIGGER_EVT2_OUT,
  DMAMUX_TRIGGER_EVT3_OUT, DMAMUX_TRIGGER_EVT4_OUT, DMAMUX_TRIGGER_EVT5_OUT, DMAMUX_TRIGGER_EVT6_OUT,
  DMAMUX_TRIGGER_RTC_WAKEUP, DMAMUX_TRIGGER_CMP0_OUTPUT, DMAMUX_TRIGGER_CMP1_OUTPUT, DMAMUX_TRIGGER_I2C0_WAKEUP,
  DMAMUX_TRIGGER_I2C1_WAKEUP, DMAMUX_TRIGGER_I2C2_WAKEUP, DMAMUX_TRIGGER_I2C3_WAKEUP, DMAMUX_TRIGGER_I2C0_INT_EVENT,
  DMAMUX_TRIGGER_I2C1_INT_EVENT, DMAMUX_TRIGGER_I2C2_INT_EVENT, DMAMUX_TRIGGER_I2C3_INT_EVENT, DMAMUX_TRIGGER_ADC2_INT
  trigger_polarity: DMAMUX_GEN_NO_EVENT, DMAMUX_GEN_RISING, DMAMUX_GEN_FALLING, DMAMUX_GEN_RISING_FALLING
  request_number: the number of DMA request that will be generated after a signal event, from 1 to 32
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1064](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1064)；[gd32h73x_75x_dma.c:1403](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1403)。

### `dmamux_request_generator_channel_enable`

```c
void dmamux_request_generator_channel_enable(dmamux_generator_channel_enum channelx);
```

**说明：** enable DMAMUX request generator channel (API_ID(0x0029U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request generator channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GENCHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1066](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1066)；[gd32h73x_75x_dma.c:1437](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1437)。

### `dmamux_request_generator_channel_disable`

```c
void dmamux_request_generator_channel_disable(dmamux_generator_channel_enum channelx);
```

**说明：** disable DMAMUX request generator channel (API_ID(0x002AU))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request generator channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GENCHx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1068](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1068)；[gd32h73x_75x_dma.c:1450](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1450)。

### `dmamux_synchronization_polarity_config`

```c
void dmamux_synchronization_polarity_config(dmamux_multiplexer_channel_enum channelx, uint32_t polarity);
```

**说明：** configure synchronization input polarity (API_ID(0x002BU))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
- `polarity` \\[in\\]: synchronization input polarity only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_SYNC_NO_EVENT: no event detection
  - 取值/补充：DMAMUX_SYNC_RISING: rising edge
  - 取值/补充：DMAMUX_SYNC_FALLING: falling edge
  - 取值/补充：DMAMUX_SYNC_RISING_FALLING: rising and falling edges
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1072](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1072)；[gd32h73x_75x_dma.c:1469](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1469)。

### `dmamux_request_forward_number_config`

```c
void dmamux_request_forward_number_config(dmamux_multiplexer_channel_enum channelx, uint32_t number);
```

**说明：** configure number of DMA requests to forward (API_ID(0x002CU))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
- `number` \\[in\\]: DMA requests number to forward only one parameter can be selected which is shown as below:
  - 取值/补充：1 - 32
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1074](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1074)；[gd32h73x_75x_dma.c:1486](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1486)。

### `dmamux_sync_id_config`

```c
void dmamux_sync_id_config(dmamux_multiplexer_channel_enum channelx, uint32_t id);
```

**说明：** configure synchronization input identification (API_ID(0x002DU))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
- `id` \\[in\\]: synchronization input identification only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_SYNC_EXTI0: synchronization input is EXTI0
  - 取值/补充：DMAMUX_SYNC_EXTI1: synchronization input is EXTI1
  - 取值/补充：DMAMUX_SYNC_EXTI2: synchronization input is EXTI2
  - 取值/补充：DMAMUX_SYNC_EXTI3: synchronization input is EXTI3
  - 取值/补充：DMAMUX_SYNC_EXTI4: synchronization input is EXTI4
  - 取值/补充：DMAMUX_SYNC_EXTI5: synchronization input is EXTI5
  - 取值/补充：DMAMUX_SYNC_EXTI6: synchronization input is EXTI6
  - 取值/补充：DMAMUX_SYNC_EXTI7: synchronization input is EXTI7
  - 取值/补充：DMAMUX_SYNC_EXTI8: synchronization input is EXTI8
  - 取值/补充：DMAMUX_SYNC_EXTI9: synchronization input is EXTI9
  - 取值/补充：DMAMUX_SYNC_EXTI10: synchronization input is EXTI10
  - 取值/补充：DMAMUX_SYNC_EXTI11: synchronization input is EXTI11
  - 取值/补充：DMAMUX_SYNC_EXTI12: synchronization input is EXTI12
  - 取值/补充：DMAMUX_SYNC_EXTI13: synchronization input is EXTI13
  - 取值/补充：DMAMUX_SYNC_EXTI14: synchronization input is EXTI14
  - 取值/补充：DMAMUX_SYNC_EXTI15: synchronization input is EXTI15
  - 取值/补充：DMAMUX_SYNC_EVT0_OUT: synchronization input is Evt0_out
  - 取值/补充：DMAMUX_SYNC_EVT1_OUT: synchronization input is Evt1_out
  - 取值/补充：DMAMUX_SYNC_EVT2_OUT: synchronization input is Evt2_out
  - 取值/补充：DMAMUX_SYNC_EVT3_OUT: synchronization input is Evt3_out
  - 取值/补充：DMAMUX_SYNC_EVT4_OUT: synchronization input is Evt4_out
  - 取值/补充：DMAMUX_SYNC_EVT5_OUT: synchronization input is Evt5_out
  - 取值/补充：DMAMUX_SYNC_EVT6_OUT: synchronization input is Evt6_out
  - 取值/补充：DMAMUX_SYNC_RTC_WAKEUP: synchronization input is RTC wakeup
  - 取值/补充：DMAMUX_SYNC_CMP0_OUTPUT: synchronization input is CMP0 output
  - 取值/补充：DMAMUX_SYNC_I2C0_WAKEUP: synchronization input is I2C0 wakeup
  - 取值/补充：DMAMUX_SYNC_I2C1_WAKEUP: synchronization input is I2C1 wakeup
  - 取值/补充：DMAMUX_SYNC_I2C2_WAKEUP: synchronization input is I2C2 wakeup
  - 取值/补充：DMAMUX_SYNC_I2C3_WAKEUP: synchronization input is I2C3 wakeup
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1076](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1076)；[gd32h73x_75x_dma.c:1539](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1539)。

### `dmamux_request_id_config`

```c
void dmamux_request_id_config(dmamux_multiplexer_channel_enum channelx, uint32_t id);
```

**说明：** configure multiplexer input identification (API_ID(0x002EU))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request multiplexer channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_MUXCHx(x=0..15)
- `id` \\[in\\]: input DMA request identification only one parameter can be selected which is shown as below:
  - 取值/补充：DMA_REQUEST_M2M: memory to memory transfer
  - 取值/补充：DMA_REQUEST_GENERATOR0: DMAMUX request generator 0
  - 取值/补充：DMA_REQUEST_GENERATOR1: DMAMUX request generator 1
  - 取值/补充：DMA_REQUEST_GENERATOR2: DMAMUX request generator 2
  - 取值/补充：DMA_REQUEST_GENERATOR3: DMAMUX request generator 3
  - 取值/补充：DMA_REQUEST_GENERATOR4: DMAMUX request generator 4
  - 取值/补充：DMA_REQUEST_GENERATOR5: DMAMUX request generator 5
  - 取值/补充：DMA_REQUEST_GENERATOR6: DMAMUX request generator 6
  - 取值/补充：DMA_REQUEST_GENERATOR7: DMAMUX request generator 7
  - 取值/补充：DMA_REQUEST_ADC0: DMAMUX ADC0 request
  - 取值/补充：DMA_REQUEST_ADC1: DMAMUX ADC1 request
  - 取值/补充：DMA_REQUEST_TIMER0_CH0: DMAMUX TIMER0 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER0_CH1: DMAMUX TIMER0 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER0_CH2: DMAMUX TIMER0 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER0_CH3: DMAMUX TIMER0 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER0_MCH0: DMAMUX TIMER0 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER0_MCH1: DMAMUX TIMER0 MCH1 request
  - 取值/补充：DMA_REQUEST_TIMER0_MCH2: DMAMUX TIMER0 MCH2 request
  - 取值/补充：DMA_REQUEST_TIMER0_MCH3: DMAMUX TIMER0 MCH3 request
  - 取值/补充：DMA_REQUEST_TIMER0_UP: DMAMUX TIMER0 UP request
  - 取值/补充：DMA_REQUEST_TIMER0_TRG: DMAMUX TIMER0 TRG request
  - 取值/补充：DMA_REQUEST_TIMER0_CMT: DMAMUX TIMER0 CMT request
  - 取值/补充：DMA_REQUEST_TIMER1_CH0: DMAMUX TIMER1 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER1_CH1: DMAMUX TIMER1 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER1_CH2: DMAMUX TIMER1 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER1_CH3: DMAMUX TIMER1 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER1_UP: DMAMUX TIMER1 UP request
  - 取值/补充：DMA_REQUEST_TIMER1_TRG: DMAMUX TIMER1 TRG request
  - 取值/补充：DMA_REQUEST_TIMER2_CH0: DMAMUX TIMER2 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER2_CH1: DMAMUX TIMER2 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER2_CH2: DMAMUX TIMER2 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER2_CH3: DMAMUX TIMER2 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER2_UP: DMAMUX TIMER2 UP request
  - 取值/补充：DMA_REQUEST_TIMER2_TRG: DMAMUX TIMER2 TRG request
  - 取值/补充：DMA_REQUEST_TIMER3_CH0: DMAMUX TIMER3 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER3_CH1: DMAMUX TIMER3 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER3_CH2: DMAMUX TIMER3 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER3_CH3: DMAMUX TIMER3 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER3_TRG: DMAMUX TIMER3 TRG request
  - 取值/补充：DMA_REQUEST_TIMER3_UP: DMAMUX TIMER3 UP request
  - 取值/补充：DMA_REQUEST_I2C0_RX: DMAMUX I2C0 RX request
  - 取值/补充：DMA_REQUEST_I2C0_TX: DMAMUX I2C0 TX request
  - 取值/补充：DMA_REQUEST_I2C1_RX: DMAMUX I2C1 RX request
  - 取值/补充：DMA_REQUEST_I2C1_TX: DMAMUX I2C1 TX request
  - 取值/补充：DMA_REQUEST_SPI0_RX: DMAMUX SPI0 RX request
  - 取值/补充：DMA_REQUEST_SPI0_TX: DMAMUX SPI0 TX request
  - 取值/补充：DMA_REQUEST_SPI1_RX: DMAMUX SPI1 RX request
  - 取值/补充：DMA_REQUEST_SPI1_TX: DMAMUX SPI1 TX request
  - 取值/补充：DMA_REQUEST_USART0_RX: DMAMUX USART0 RX request
  - 取值/补充：DMA_REQUEST_USART0_TX: DMAMUX USART0 TX request
  - 取值/补充：DMA_REQUEST_USART1_RX: DMAMUX USART1 RX request
  - 取值/补充：DMA_REQUEST_USART1_TX: DMAMUX USART1 TX request
  - 取值/补充：DMA_REQUEST_USART2_RX: DMAMUX USART2 RX request
  - 取值/补充：DMA_REQUEST_USART2_TX: DMAMUX USART2 TX request
  - 取值/补充：DMA_REQUEST_TIMER7_CH0: DMAMUX TIMER7 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER7_CH1: DMAMUX TIMER7 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER7_CH2: DMAMUX TIMER7 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER7_CH3: DMAMUX TIMER7 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER7_MCH0: DMAMUX TIMER7 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER7_MCH1: DMAMUX TIMER7 MCH1 request
  - 取值/补充：DMA_REQUEST_TIMER7_MCH2: DMAMUX TIMER7 MCH2 request
  - 取值/补充：DMA_REQUEST_TIMER7_MCH3: DMAMUX TIMER7 MCH3 request
  - 取值/补充：DMA_REQUEST_TIMER7_UP: DMAMUX TIMER7 UP request
  - 取值/补充：DMA_REQUEST_TIMER7_TRG: DMAMUX TIMER7 TRG request
  - 取值/补充：DMA_REQUEST_TIMER7_CMT: DMAMUX TIMER7 CMT request
  - 取值/补充：DMA_REQUEST_TIMER4_CH0: DMAMUX TIMER4 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER4_CH1: DMAMUX TIMER4 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER4_CH2: DMAMUX TIMER4 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER4_CH3: DMAMUX TIMER4 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER4_UP: DMAMUX TIMER4 UP request
  - 取值/补充：DMA_REQUEST_TIMER4_TRG: DMAMUX TIMER4 TRG request
  - 取值/补充：DMA_REQUEST_SPI2_RX: DMAMUX SPI2 RX request
  - 取值/补充：DMA_REQUEST_SPI2_TX: DMAMUX SPI2 TX request
  - 取值/补充：DMA_REQUEST_UART3_RX: DMAMUX UART3 RX request
  - 取值/补充：DMA_REQUEST_UART3_TX: DMAMUX UART3 TX request
  - 取值/补充：DMA_REQUEST_UART4_RX: DMAMUX UART4 RX request
  - 取值/补充：DMA_REQUEST_UART4_TX: DMAMUX UART4 TX request
  - 取值/补充：DMA_REQUEST_DAC_CH0: DMAMUX DAC CH0 request
  - 取值/补充：DMA_REQUEST_DAC_CH1: DMAMUX DAC CH1 request
  - 取值/补充：DMA_REQUEST_TIMER5_UP: DMAMUX TIMER5 UP request
  - 取值/补充：DMA_REQUEST_TIMER6_UP: DMAMUX TIMER6 UP request
  - 取值/补充：DMA_REQUEST_USART5_RX: DMAMUX USART5 RX request
  - 取值/补充：DMA_REQUEST_USART5_TX: DMAMUX USART5 TX request
  - 取值/补充：DMA_REQUEST_I2C2_RX: DMAMUX I2C2 RX request
  - 取值/补充：DMA_REQUEST_I2C2_TX: DMAMUX I2C2 TX request
  - 取值/补充：DMA_REQUEST_DCI: DMAMUX DCI request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_CAU_IN: DMAMUX CAU IN request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_CAU_OUT: DMAMUX CAU OUT request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_HAU_IN: DMAMUX HAU IN request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_UART6_RX: DMAMUX UART6 RX request
  - 取值/补充：DMA_REQUEST_UART6_TX: DMAMUX UART6 TX request
  - 取值/补充：DMA_REQUEST_UART7_RX: DMAMUX UART7 RX request
  - 取值/补充：DMA_REQUEST_UART7_TX: DMAMUX UART7 TX request
  - 取值/补充：DMA_REQUEST_SPI3_RX: DMAMUX SPI3 RX request
  - 取值/补充：DMA_REQUEST_SPI3_TX: DMAMUX SPI3 TX request
  - 取值/补充：DMA_REQUEST_SPI4_RX: DMAMUX SPI4 RX request
  - 取值/补充：DMA_REQUEST_SPI4_TX: DMAMUX SPI4 TX request
  - 取值/补充：DMA_REQUEST_SAI0_B0: DMAMUX SAI0 B0 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_SAI0_B1: DMAMUX SAI0 B1 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_RSPDIF_DATA: DMAMUX RSPDIF DATA request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_RSPDIF_CS: DMAMUX RSPDIF CS request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_HPDF_FLT0: DMAMUX HPDF FLT0 request
  - 取值/补充：DMA_REQUEST_HPDF_FLT1: DMAMUX HPDF FLT1 request
  - 取值/补充：DMA_REQUEST_HPDF_FLT2: DMAMUX HPDF FLT2 request
  - 取值/补充：DMA_REQUEST_HPDF_FLT3: DMAMUX HPDF FLT3 request
  - 取值/补充：DMA_REQUEST_TIMER14_CH0: DMAMUX TIMER14 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER14_CH1: DMAMUX TIMER14 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER14_MCH0: DMAMUX TIMER14 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER14_UP: DMAMUX TIMER14 UP request
  - 取值/补充：DMA_REQUEST_TIMER14_TRG: DMAMUX TIMER14 TRG request
  - 取值/补充：DMA_REQUEST_TIMER14_CMT: DMAMUX TIMER14 CMT request
  - 取值/补充：DMA_REQUEST_TIMER15_CH0: DMAMUX TIMER15 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER15_MCH0: DMAMUX TIMER15 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER15_UP: DMAMUX TIMER15 UP request
  - 取值/补充：DMA_REQUEST_TIMER16_CH0: DMAMUX TIMER16 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER16_MCH0: DMAMUX TIMER16 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER16_UP: DMAMUX TIMER16 TRG request
  - 取值/补充：DMA_REQUEST_ADC2: DMAMUX ADC2 request
  - 取值/补充：DMA_REQUEST_FAC_READ: DMAMUX FAC READ request
  - 取值/补充：DMA_REQUEST_FAC_WRITE: DMAMUX FAC WRITE request
  - 取值/补充：DMA_REQUEST_TMU_INPUT: DMAMUX TMU INPUT request
  - 取值/补充：DMA_REQUEST_TMU_OUTPUT: DMAMUX TMU OUTPUT request
  - 取值/补充：DMA_REQUEST_TIMER22_CH0: DMAMUX TIMER22 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER22_CH1: DMAMUX TIMER22 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER22_CH2: DMAMUX TIMER22 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER22_CH3: DMAMUX TIMER22 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER22_UP: DMAMUX TIMER22 UP request
  - 取值/补充：DMA_REQUEST_TIMER22_TRG: DMAMUX TIMER22 TRG request
  - 取值/补充：DMA_REQUEST_TIMER23_CH0: DMAMUX TIMER23 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER23_CH1: DMAMUX TIMER23 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER23_CH2: DMAMUX TIMER23 CH2 request
  - 取值/补充：DMA_REQUEST_TIMER23_CH3: DMAMUX TIMER23 CH3 request
  - 取值/补充：DMA_REQUEST_TIMER23_UP: DMAMUX TIMER23 UP request
  - 取值/补充：DMA_REQUEST_TIMER23_TRG: DMAMUX TIMER23 TRG request
  - 取值/补充：DMA_REQUEST_TIMER30_CH0: DMAMUX TIMER30 CH0 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER30_CH1: DMAMUX TIMER30 CH1 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER30_CH2: DMAMUX TIMER30 CH2 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER30_CH3: DMAMUX TIMER30 CH3 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER30_UP: DMAMUX TIMER30 UP request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER30_TRG: DMAMUX TIMER30 TRG request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER31_CH0: DMAMUX TIMER31 CH0 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER31_CH1: DMAMUX TIMER31 CH1 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER31_CH2: DMAMUX TIMER31 CH2 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER31_CH3: DMAMUX TIMER31 CH3 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER31_UP: DMAMUX TIMER31 UP request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER31_TRG: DMAMUX TIMER31 TRG request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_TIMER40_CH0: DMAMUX TIMER40 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER40_MCH0: DMAMUX TIMER40 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER40_CMT: DMAMUX TIMER40 CMT request
  - 取值/补充：DMA_REQUEST_TIMER40_UP: DMAMUX TIMER40 UP request
  - 取值/补充：DMA_REQUEST_TIMER41_CH0: DMAMUX TIMER41 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER41_MCH0: DMAMUX TIMER41 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER41_CMT: DMAMUX TIMER41 CMT request
  - 取值/补充：DMA_REQUEST_TIMER41_UP: DMAMUX TIMER41 UP request
  - 取值/补充：DMA_REQUEST_TIMER42_CH0: DMAMUX TIMER42 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER42_MCH0: DMAMUX TIMER42 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER42_CMT: DMAMUX TIMER42 CMT request
  - 取值/补充：DMA_REQUEST_TIMER42_UP: DMAMUX TIMER42 UP request
  - 取值/补充：DMA_REQUEST_TIMER43_CH0: DMAMUX TIMER43 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER43_MCH0: DMAMUX TIMER43 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER43_CMT: DMAMUX TIMER43 CMT request
  - 取值/补充：DMA_REQUEST_TIMER43_UP: DMAMUX TIMER43 UP request
  - 取值/补充：DMA_REQUEST_TIMER44_CH0: DMAMUX TIMER44 CH0 request
  - 取值/补充：DMA_REQUEST_TIMER44_MCH0: DMAMUX TIMER44 MCH0 request
  - 取值/补充：DMA_REQUEST_TIMER44_CMT: DMAMUX TIMER44 CMT request
  - 取值/补充：DMA_REQUEST_TIMER44_UP: DMAMUX TIMER44 UP request
  - 取值/补充：DMA_REQUEST_TIMER50_UP: DMAMUX TIMER50 UP request
  - 取值/补充：DMA_REQUEST_TIMER51_UP: DMAMUX TIMER51 UP request
  - 取值/补充：DMA_REQUEST_SAI1_B0: DMAMUX SAI1 B0 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_SAI1_B1: DMAMUX SAI1 B1 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_SAI2_B0: DMAMUX SAI2 B0 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_SAI2_B1: DMAMUX SAI2 B1 request(not applicable for GD32H75E)
  - 取值/补充：DMA_REQUEST_SPI5_RX: DMAMUX SPI5 RX request
  - 取值/补充：DMA_REQUEST_SPI5_TX: DMAMUX SPI5 TX request
  - 取值/补充：DMA_REQUEST_I2C3_RX: DMAMUX I2C3 RX request
  - 取值/补充：DMA_REQUEST_I2C3_TX: DMAMUX I2C3 TX request
  - 取值/补充：DMA_REQUEST_CAN0: DMAMUX CAN0 request
  - 取值/补充：DMA_REQUEST_CAN1: DMAMUX CAN1 request
  - 取值/补充：DMA_REQUEST_CAN2: DMAMUX CAN2 request
  - 取值/补充：DMA_REQUEST_TIMER40_CH1: DMAMUX TIMER40 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER40_TRG: DMAMUX TIMER40 TRG request
  - 取值/补充：DMA_REQUEST_TIMER41_CH1: DMAMUX TIMER41 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER41_TRG: DMAMUX TIMER41 TRG request
  - 取值/补充：DMA_REQUEST_TIMER42_CH1: DMAMUX TIMER42 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER42_TRG: DMAMUX TIMER42 TRG request
  - 取值/补充：DMA_REQUEST_TIMER43_CH1: DMAMUX TIMER43 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER43_TRG: DMAMUX TIMER43 TRG request
  - 取值/补充：DMA_REQUEST_TIMER44_CH1: DMAMUX TIMER44 CH1 request
  - 取值/补充：DMA_REQUEST_TIMER44_TRG: DMAMUX TIMER44 TRG request
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1078](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1078)；[gd32h73x_75x_dma.c:1752](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1752)。

### `dmamux_trigger_polarity_config`

```c
void dmamux_trigger_polarity_config(dmamux_generator_channel_enum channelx, uint32_t polarity);
```

**说明：** configure trigger input polarity (API_ID(0x002FU))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request generator channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GENCHx(x=0..7)
- `polarity` \\[in\\]: trigger input polarity only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GEN_NO_EVENT: no event detection
  - 取值/补充：DMAMUX_GEN_RISING: rising edge
  - 取值/补充：DMAMUX_GEN_FALLING: falling edge
  - 取值/补充：DMAMUX_GEN_RISING_FALLING: rising and falling edges
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1080](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1080)；[gd32h73x_75x_dma.c:1780](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1780)。

### `dmamux_request_generate_number_config`

```c
void dmamux_request_generate_number_config(dmamux_generator_channel_enum channelx, uint32_t number);
```

**说明：** configure number of DMA requests to be generated (API_ID(0x0030U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request generator channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GENCHx(x=0..7)
- `number` \\[in\\]: DMA requests number to be generated only one parameter can be selected which is shown as below:
  - 取值/补充：1 - 32
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1082](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1082)；[gd32h73x_75x_dma.c:1797](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1797)。

### `dmamux_trigger_id_config`

```c
void dmamux_trigger_id_config(dmamux_generator_channel_enum channelx, uint32_t id);
```

**说明：** configure trigger input identification (API_ID(0x0031U))
**参数：**
- `channelx` \\[in\\]: specify which DMAMUX request generator channel is configured only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_GENCHx(x=0..7)
- `id` \\[in\\]: trigger input identification only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_TRIGGER_EXTI0: trigger input is EXTI0
  - 取值/补充：DMAMUX_TRIGGER_EXTI1: trigger input is EXTI1
  - 取值/补充：DMAMUX_TRIGGER_EXTI2: trigger input is EXTI2
  - 取值/补充：DMAMUX_TRIGGER_EXTI3: trigger input is EXTI3
  - 取值/补充：DMAMUX_TRIGGER_EXTI4: trigger input is EXTI4
  - 取值/补充：DMAMUX_TRIGGER_EXTI5: trigger input is EXTI5
  - 取值/补充：DMAMUX_TRIGGER_EXTI6: trigger input is EXTI6
  - 取值/补充：DMAMUX_TRIGGER_EXTI7: trigger input is EXTI7
  - 取值/补充：DMAMUX_TRIGGER_EXTI8: trigger input is EXTI8
  - 取值/补充：DMAMUX_TRIGGER_EXTI9: trigger input is EXTI9
  - 取值/补充：DMAMUX_TRIGGER_EXTI10: trigger input is EXTI10
  - 取值/补充：DMAMUX_TRIGGER_EXTI11: trigger input is EXTI11
  - 取值/补充：DMAMUX_TRIGGER_EXTI12: trigger input is EXTI12
  - 取值/补充：DMAMUX_TRIGGER_EXTI13: trigger input is EXTI13
  - 取值/补充：DMAMUX_TRIGGER_EXTI14: trigger input is EXTI14
  - 取值/补充：DMAMUX_TRIGGER_EXTI15: trigger input is EXTI15
  - 取值/补充：DMAMUX_TRIGGER_EVT0_OUT: trigger input is Evt0_out
  - 取值/补充：DMAMUX_TRIGGER_EVT1_OUT: trigger input is Evt1_out
  - 取值/补充：DMAMUX_TRIGGER_EVT2_OUT: trigger input is Evt2_out
  - 取值/补充：DMAMUX_TRIGGER_EVT3_OUT: trigger input is Evt3_out
  - 取值/补充：DMAMUX_TRIGGER_EVT4_OUT: trigger input is Evt4_out
  - 取值/补充：DMAMUX_TRIGGER_EVT5_OUT: trigger input is Evt5_out
  - 取值/补充：DMAMUX_TRIGGER_EVT6_OUT: trigger input is Evt6_out
  - 取值/补充：DMAMUX_TRIGGER_RTC_WAKEUP: trigger input is wakeup
  - 取值/补充：DMAMUX_TRIGGER_CMP0_OUTPUT: trigger input is CMP0 output
  - 取值/补充：DMAMUX_TRIGGER_CMP1_OUTPUT: trigger input is CMP1 output
  - 取值/补充：DMAMUX_TRIGGER_I2C0_WAKEUP: trigger input is I2C0 wakeup
  - 取值/补充：DMAMUX_TRIGGER_I2C1_WAKEUP: trigger input is I2C1 wakeup
  - 取值/补充：DMAMUX_TRIGGER_I2C2_WAKEUP: trigger input is I2C2 wakeup
  - 取值/补充：DMAMUX_TRIGGER_I2C3_WAKEUP: trigger input is I2C3 wakeup
  - 取值/补充：DMAMUX_TRIGGER_I2C0_INT_EVENT: trigger input is I2C0 interrupt event
  - 取值/补充：DMAMUX_TRIGGER_I2C1_INT_EVENT: trigger input is I2C1 interrupt event
  - 取值/补充：DMAMUX_TRIGGER_I2C2_INT_EVENT: trigger input is I2C2 interrupt event
  - 取值/补充：DMAMUX_TRIGGER_I2C3_INT_EVENT: trigger input is I2C3 interrupt event
  - 取值/补充：DMAMUX_TRIGGER_ADC2_INT: ADC2 interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1084](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1084)；[gd32h73x_75x_dma.c:1856](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1856)。

### `dmamux_flag_get`

```c
FlagStatus dmamux_flag_get(dmamux_flag_enum flag);
```

**说明：** get DMAMUX flag (API_ID(0x0032U))
**参数：**
- `flag` \\[in\\]: flag type only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_FLAG_MUXCH0_SO: DMAMUX request multiplexer channel 0 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH1_SO: DMAMUX request multiplexer channel 1 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH2_SO: DMAMUX request multiplexer channel 2 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH3_SO: DMAMUX request multiplexer channel 3 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH4_SO: DMAMUX request multiplexer channel 4 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH5_SO: DMAMUX request multiplexer channel 5 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH6_SO: DMAMUX request multiplexer channel 6 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH7_SO: DMAMUX request multiplexer channel 7 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH8_SO: DMAMUX request multiplexer channel 8 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH9_SO: DMAMUX request multiplexer channel 9 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH10_SO: DMAMUX request multiplexer channel 10 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH11_SO: DMAMUX request multiplexer channel 11 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH12_SO: DMAMUX request multiplexer channel 12 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH13_SO: DMAMUX request multiplexer channel 13 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH14_SO: DMAMUX request multiplexer channel 14 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH15_SO: DMAMUX request multiplexer channel 15 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH0_TO: DMAMUX request generator channel 0 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH1_TO: DMAMUX request generator channel 1 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH2_TO: DMAMUX request generator channel 2 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH3_TO: DMAMUX request generator channel 3 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH4_TO: DMAMUX request generator channel 4 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH5_TO: DMAMUX request generator channel 5 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH6_TO: DMAMUX request generator channel 6 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH7_TO: DMAMUX request generator channel 7 trigger overrun flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_dma.h:1088](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1088)；[gd32h73x_75x_dma.c:1901](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1901)。

### `dmamux_flag_clear`

```c
void dmamux_flag_clear(dmamux_flag_enum flag);
```

**说明：** clear DMAMUX flag (API_ID(0x0033U))
**参数：**
- `flag` \\[in\\]: flag type only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_FLAG_MUXCH0_SO: DMAMUX request multiplexer channel 0 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH1_SO: DMAMUX request multiplexer channel 1 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH2_SO: DMAMUX request multiplexer channel 2 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH3_SO: DMAMUX request multiplexer channel 3 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH4_SO: DMAMUX request multiplexer channel 4 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH5_SO: DMAMUX request multiplexer channel 5 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH6_SO: DMAMUX request multiplexer channel 6 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH7_SO: DMAMUX request multiplexer channel 7 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH8_SO: DMAMUX request multiplexer channel 8 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH9_SO: DMAMUX request multiplexer channel 9 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH10_SO: DMAMUX request multiplexer channel 10 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH11_SO: DMAMUX request multiplexer channel 11 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH12_SO: DMAMUX request multiplexer channel 12 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH13_SO: DMAMUX request multiplexer channel 13 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH14_SO: DMAMUX request multiplexer channel 14 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_MUXCH15_SO: DMAMUX request multiplexer channel 15 synchronization overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH0_TO: DMAMUX request generator channel 0 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH1_TO: DMAMUX request generator channel 1 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH2_TO: DMAMUX request generator channel 2 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH3_TO: DMAMUX request generator channel 3 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH4_TO: DMAMUX request generator channel 4 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH5_TO: DMAMUX request generator channel 5 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH6_TO: DMAMUX request generator channel 6 trigger overrun flag
  - 取值/补充：DMAMUX_FLAG_GENCH7_TO: DMAMUX request generator channel 7 trigger overrun flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1090](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1090)；[gd32h73x_75x_dma.c:1945](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1945)。

### `dmamux_interrupt_enable`

```c
void dmamux_interrupt_enable(dmamux_interrupt_enum interrupt);
```

**说明：** enable DMAMUX interrupt (API_ID(0x0034U))
**参数：**
- `interrupt` \\[in\\]: specify which interrupt to enable only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_INT_MUXCH0_SO: DMAMUX request multiplexer channel 0 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH1_SO: DMAMUX request multiplexer channel 1 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH2_SO: DMAMUX request multiplexer channel 2 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH3_SO: DMAMUX request multiplexer channel 3 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH4_SO: DMAMUX request multiplexer channel 4 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH5_SO: DMAMUX request multiplexer channel 5 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH6_SO: DMAMUX request multiplexer channel 6 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH7_SO: DMAMUX request multiplexer channel 7 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH8_SO: DMAMUX request multiplexer channel 8 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH9_SO: DMAMUX request multiplexer channel 9 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH10_SO: DMAMUX request multiplexer channel 10 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH11_SO: DMAMUX request multiplexer channel 11 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH12_SO: DMAMUX request multiplexer channel 12 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH13_SO: DMAMUX request multiplexer channel 13 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH14_SO: DMAMUX request multiplexer channel 14 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH15_SO: DMAMUX request multiplexer channel 15 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH0_TO: DMAMUX request generator channel 0 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH1_TO: DMAMUX request generator channel 1 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH2_TO: DMAMUX request generator channel 2 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH3_TO: DMAMUX request generator channel 3 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH4_TO: DMAMUX request generator channel 4 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH5_TO: DMAMUX request generator channel 5 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH6_TO: DMAMUX request generator channel 6 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH7_TO: DMAMUX request generator channel 7 trigger overrun interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1092](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1092)；[gd32h73x_75x_dma.c:1981](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L1981)。

### `dmamux_interrupt_disable`

```c
void dmamux_interrupt_disable(dmamux_interrupt_enum interrupt);
```

**说明：** disable DMAMUX interrupt (API_ID(0x0035U))
**参数：**
- `interrupt` \\[in\\]: specify which interrupt to disable only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_INT_MUXCH0_SO: DMAMUX request multiplexer channel 0 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH1_SO: DMAMUX request multiplexer channel 1 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH2_SO: DMAMUX request multiplexer channel 2 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH3_SO: DMAMUX request multiplexer channel 3 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH4_SO: DMAMUX request multiplexer channel 4 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH5_SO: DMAMUX request multiplexer channel 5 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH6_SO: DMAMUX request multiplexer channel 6 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH7_SO: DMAMUX request multiplexer channel 7 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH8_SO: DMAMUX request multiplexer channel 8 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH9_SO: DMAMUX request multiplexer channel 9 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH10_SO: DMAMUX request multiplexer channel 10 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH11_SO: DMAMUX request multiplexer channel 11 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH12_SO: DMAMUX request multiplexer channel 12 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH13_SO: DMAMUX request multiplexer channel 13 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH14_SO: DMAMUX request multiplexer channel 14 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_MUXCH15_SO: DMAMUX request multiplexer channel 15 synchronization overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH0_TO: DMAMUX request generator channel 0 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH1_TO: DMAMUX request generator channel 1 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH2_TO: DMAMUX request generator channel 2 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH3_TO: DMAMUX request generator channel 3 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH4_TO: DMAMUX request generator channel 4 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH5_TO: DMAMUX request generator channel 5 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH6_TO: DMAMUX request generator channel 6 trigger overrun interrupt
  - 取值/补充：DMAMUX_INT_GENCH7_TO: DMAMUX request generator channel 7 trigger overrun interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1094](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1094)；[gd32h73x_75x_dma.c:2017](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L2017)。

### `dmamux_interrupt_flag_get`

```c
FlagStatus dmamux_interrupt_flag_get(dmamux_interrupt_flag_enum int_flag);
```

**说明：** get DMAMUX interrupt flag (API_ID(0x0036U))
**参数：**
- `int_flag` \\[in\\]: flag type only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH0_SO: DMAMUX request multiplexer channel 0 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH1_SO: DMAMUX request multiplexer channel 1 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH2_SO: DMAMUX request multiplexer channel 2 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH3_SO: DMAMUX request multiplexer channel 3 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH4_SO: DMAMUX request multiplexer channel 4 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH5_SO: DMAMUX request multiplexer channel 5 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH6_SO: DMAMUX request multiplexer channel 6 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH7_SO: DMAMUX request multiplexer channel 7 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH8_SO: DMAMUX request multiplexer channel 8 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH9_SO: DMAMUX request multiplexer channel 9 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH10_SO: DMAMUX request multiplexer channel 10 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH11_SO: DMAMUX request multiplexer channel 11 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH12_SO: DMAMUX request multiplexer channel 12 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH13_SO: DMAMUX request multiplexer channel 13 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH14_SO: DMAMUX request multiplexer channel 14 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH15_SO: DMAMUX request multiplexer channel 15 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH0_TO: DMAMUX request generator channel 0 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH1_TO: DMAMUX request generator channel 1 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH2_TO: DMAMUX request generator channel 2 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH3_TO: DMAMUX request generator channel 3 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH4_TO: DMAMUX request generator channel 4 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH5_TO: DMAMUX request generator channel 5 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH6_TO: DMAMUX request generator channel 6 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH7_TO: DMAMUX request generator channel 7 trigger overrun interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_dma.h:1096](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1096)；[gd32h73x_75x_dma.c:2053](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L2053)。

### `dmamux_interrupt_flag_clear`

```c
void dmamux_interrupt_flag_clear(dmamux_interrupt_flag_enum int_flag);
```

**说明：** clear DMAMUX interrupt flag (API_ID(0x0037U))
**参数：**
- `int_flag` \\[in\\]: flag type only one parameter can be selected which is shown as below:
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH0_SO: DMAMUX request multiplexer channel 0 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH1_SO: DMAMUX request multiplexer channel 1 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH2_SO: DMAMUX request multiplexer channel 2 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH3_SO: DMAMUX request multiplexer channel 3 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH4_SO: DMAMUX request multiplexer channel 4 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH5_SO: DMAMUX request multiplexer channel 5 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH6_SO: DMAMUX request multiplexer channel 6 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH7_SO: DMAMUX request multiplexer channel 7 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH8_SO: DMAMUX request multiplexer channel 8 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH9_SO: DMAMUX request multiplexer channel 9 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH10_SO: DMAMUX request multiplexer channel 10 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH11_SO: DMAMUX request multiplexer channel 11 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH12_SO: DMAMUX request multiplexer channel 12 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH13_SO: DMAMUX request multiplexer channel 13 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH14_SO: DMAMUX request multiplexer channel 14 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_MUXCH15_SO: DMAMUX request multiplexer channel 15 synchronization overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH0_TO: DMAMUX request generator channel 0 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH1_TO: DMAMUX request generator channel 1 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH2_TO: DMAMUX request generator channel 2 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH3_TO: DMAMUX request generator channel 3 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH4_TO: DMAMUX request generator channel 4 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH5_TO: DMAMUX request generator channel 5 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH6_TO: DMAMUX request generator channel 6 trigger overrun interrupt flag
  - 取值/补充：DMAMUX_INT_FLAG_GENCH7_TO: DMAMUX request generator channel 7 trigger overrun interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dma.h:1098](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L1098)；[gd32h73x_75x_dma.c:2103](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dma.c#L2103)。

## 宏、寄存器与常量

共 589 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `DMA0` | `(DMA_BASE)` | DMA0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L41) |
| `DMA1` | `(DMA_BASE + 0x00000400U)` | DMA1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L42) |
| `DMAMUX` | `DMAMUX_BASE` | DMA base address | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L45) |
| `DMA_INTF0(dmax)` | `REG32((dmax) + 0x00000000U)` | DMA interrupt flag register 0 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L48) |
| `DMA_INTF1(dmax)` | `REG32((dmax) + 0x00000004U)` | DMA interrupt flag register 1 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L49) |
| `DMA_INTC0(dmax)` | `REG32((dmax) + 0x00000008U)` | DMA interrupt flag clear register 0 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L50) |
| `DMA_INTC1(dmax)` | `REG32((dmax) + 0x0000000CU)` | DMA interrupt flag clear register 1 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L51) |
| `DMA_CH0CTL(dmax)` | `REG32((dmax) + 0x00000010U)` | DMA channel 0 control register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L52) |
| `DMA_CH0CNT(dmax)` | `REG32((dmax) + 0x00000014U)` | DMA channel 0 counter register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L53) |
| `DMA_CH0PADDR(dmax)` | `REG32((dmax) + 0x00000018U)` | DMA channel 0 peripheral base address register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L54) |
| `DMA_CH0M0ADDR(dmax)` | `REG32((dmax) + 0x0000001CU)` | DMA channel 0 memory 0 base address register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L55) |
| `DMA_CH0M1ADDR(dmax)` | `REG32((dmax) + 0x00000020U)` | DMA channel 0 memory 1 base address register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L56) |
| `DMA_CH0FCTL(dmax)` | `REG32((dmax) + 0x00000024U)` | DMA channel 0 FIFO control register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L57) |
| `DMA_CH1CTL(dmax)` | `REG32((dmax) + 0x00000028U)` | DMA channel 1 control register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L58) |
| `DMA_CH1CNT(dmax)` | `REG32((dmax) + 0x0000002CU)` | DMA channel 1 counter register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L59) |
| `DMA_CH1PADDR(dmax)` | `REG32((dmax) + 0x00000030U)` | DMA channel 1 peripheral base address register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L60) |
| `DMA_CH1M0ADDR(dmax)` | `REG32((dmax) + 0x00000034U)` | DMA channel 1 memory 0 base address register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L61) |
| `DMA_CH1M1ADDR(dmax)` | `REG32((dmax) + 0x00000038U)` | DMA channel 1 memory 1 base address register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L62) |
| `DMA_CH1FCTL(dmax)` | `REG32((dmax) + 0x0000003CU)` | DMA channel 1 FIFO control register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L63) |
| `DMA_CH2CTL(dmax)` | `REG32((dmax) + 0x00000040U)` | DMA channel 2 control register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L64) |
| `DMA_CH2CNT(dmax)` | `REG32((dmax) + 0x00000044U)` | DMA channel 2 counter register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L65) |
| `DMA_CH2PADDR(dmax)` | `REG32((dmax) + 0x00000048U)` | DMA channel 2 peripheral base address register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L66) |
| `DMA_CH2M0ADDR(dmax)` | `REG32((dmax) + 0x0000004CU)` | DMA channel 2 memory 0 base address register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L67) |
| `DMA_CH2M1ADDR(dmax)` | `REG32((dmax) + 0x00000050U)` | DMA channel 2 memory 1 base address register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L68) |
| `DMA_CH2FCTL(dmax)` | `REG32((dmax) + 0x00000054U)` | DMA channel 2 FIFO control register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L69) |
| `DMA_CH3CTL(dmax)` | `REG32((dmax) + 0x00000058U)` | DMA channel 3 control register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L70) |
| `DMA_CH3CNT(dmax)` | `REG32((dmax) + 0x0000005CU)` | DMA channel 3 counter register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L71) |
| `DMA_CH3PADDR(dmax)` | `REG32((dmax) + 0x00000060U)` | DMA channel 3 peripheral base address register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L72) |
| `DMA_CH3M0ADDR(dmax)` | `REG32((dmax) + 0x00000064U)` | DMA channel 3 memory 0 base address register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L73) |
| `DMA_CH3M1ADDR(dmax)` | `REG32((dmax) + 0x00000068U)` | DMA channel 3 memory 1 base address register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L74) |
| `DMA_CH3FCTL(dmax)` | `REG32((dmax) + 0x0000006CU)` | DMA channel 3 FIFO control register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L75) |
| `DMA_CH4CTL(dmax)` | `REG32((dmax) + 0x00000070U)` | DMA channel 4 control register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L76) |
| `DMA_CH4CNT(dmax)` | `REG32((dmax) + 0x00000074U)` | DMA channel 4 counter register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L77) |
| `DMA_CH4PADDR(dmax)` | `REG32((dmax) + 0x00000078U)` | DMA channel 4 peripheral base address register | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L78) |
| `DMA_CH4M0ADDR(dmax)` | `REG32((dmax) + 0x0000007CU)` | DMA channel 4 memory 0 base address register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L79) |
| `DMA_CH4M1ADDR(dmax)` | `REG32((dmax) + 0x00000080U)` | DMA channel 4 memory 1 base address register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L80) |
| `DMA_CH4FCTL(dmax)` | `REG32((dmax) + 0x00000084U)` | DMA channel 4 FIFO control register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L81) |
| `DMA_CH5CTL(dmax)` | `REG32((dmax) + 0x00000088U)` | DMA channel 5 control register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L82) |
| `DMA_CH5CNT(dmax)` | `REG32((dmax) + 0x0000008CU)` | DMA channel 5 counter register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L83) |
| `DMA_CH5PADDR(dmax)` | `REG32((dmax) + 0x00000090U)` | DMA channel 5 peripheral base address register | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L84) |
| `DMA_CH5M0ADDR(dmax)` | `REG32((dmax) + 0x00000094U)` | DMA channel 5 memory 0 base address register | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L85) |
| `DMA_CH5M1ADDR(dmax)` | `REG32((dmax) + 0x00000098U)` | DMA channel 5 memory 1 base address register | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L86) |
| `DMA_CH5FCTL(dmax)` | `REG32((dmax) + 0x0000009CU)` | DMA channel 5 FIFO control register | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L87) |
| `DMA_CH6CTL(dmax)` | `REG32((dmax) + 0x000000A0U)` | DMA channel 6 control register | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L88) |
| `DMA_CH6CNT(dmax)` | `REG32((dmax) + 0x000000A4U)` | DMA channel 6 counter register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L89) |
| `DMA_CH6PADDR(dmax)` | `REG32((dmax) + 0x000000A8U)` | DMA channel 6 peripheral base address register | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L90) |
| `DMA_CH6M0ADDR(dmax)` | `REG32((dmax) + 0x000000ACU)` | DMA channel 6 memory 0 base address register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L91) |
| `DMA_CH6M1ADDR(dmax)` | `REG32((dmax) + 0x000000B0U)` | DMA channel 6 memory 1 base address register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L92) |
| `DMA_CH6FCTL(dmax)` | `REG32((dmax) + 0x000000B4U)` | DMA channel 6 FIFO control register | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L93) |
| `DMA_CH7CTL(dmax)` | `REG32((dmax) + 0x000000B8U)` | DMA channel 7 control register | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L94) |
| `DMA_CH7CNT(dmax)` | `REG32((dmax) + 0x000000BCU)` | DMA channel 7 counter register | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L95) |
| `DMA_CH7PADDR(dmax)` | `REG32((dmax) + 0x000000C0U)` | DMA channel 7 peripheral base address register | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L96) |
| `DMA_CH7M0ADDR(dmax)` | `REG32((dmax) + 0x000000C4U)` | DMA channel 7 memory 0 base address register | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L97) |
| `DMA_CH7M1ADDR(dmax)` | `REG32((dmax) + 0x000000C8U)` | DMA channel 7 memory 1 base address register | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L98) |
| `DMA_CH7FCTL(dmax)` | `REG32((dmax) + 0x000000CCU)` | DMA channel 7 FIFO control register | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L99) |
| `DMAMUX_RM_CH0CFG` | `REG32(DMAMUX + 0x00000000U)` | DMAMUX request multiplexer channel 0 configuration register | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L102) |
| `DMAMUX_RM_CH1CFG` | `REG32(DMAMUX + 0x00000004U)` | DMAMUX request multiplexer channel 1 configuration register | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L103) |
| `DMAMUX_RM_CH2CFG` | `REG32(DMAMUX + 0x00000008U)` | DMAMUX request multiplexer channel 2 configuration register | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L104) |
| `DMAMUX_RM_CH3CFG` | `REG32(DMAMUX + 0x0000000CU)` | DMAMUX request multiplexer channel 3 configuration register | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L105) |
| `DMAMUX_RM_CH4CFG` | `REG32(DMAMUX + 0x00000010U)` | DMAMUX request multiplexer channel 4 configuration register | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L106) |
| `DMAMUX_RM_CH5CFG` | `REG32(DMAMUX + 0x00000014U)` | DMAMUX request multiplexer channel 5 configuration register | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L107) |
| `DMAMUX_RM_CH6CFG` | `REG32(DMAMUX + 0x00000018U)` | DMAMUX request multiplexer channel 6 configuration register | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L108) |
| `DMAMUX_RM_CH7CFG` | `REG32(DMAMUX + 0x0000001CU)` | DMAMUX request multiplexer channel 7 configuration register | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L109) |
| `DMAMUX_RM_CH8CFG` | `REG32(DMAMUX + 0x00000020U)` | DMAMUX request multiplexer channel 8 configuration register | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L110) |
| `DMAMUX_RM_CH9CFG` | `REG32(DMAMUX + 0x00000024U)` | DMAMUX request multiplexer channel 9 configuration register | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L111) |
| `DMAMUX_RM_CH10CFG` | `REG32(DMAMUX + 0x00000028U)` | DMAMUX request multiplexer channel 10 configuration register | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L112) |
| `DMAMUX_RM_CH11CFG` | `REG32(DMAMUX + 0x0000002CU)` | DMAMUX request multiplexer channel 11 configuration register | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L113) |
| `DMAMUX_RM_CH12CFG` | `REG32(DMAMUX + 0x00000030U)` | DMAMUX request multiplexer channel 12 configuration register | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L114) |
| `DMAMUX_RM_CH13CFG` | `REG32(DMAMUX + 0x00000034U)` | DMAMUX request multiplexer channel 13 configuration register | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L115) |
| `DMAMUX_RM_CH14CFG` | `REG32(DMAMUX + 0x00000038U)` | DMAMUX request multiplexer channel 14 configuration register | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L116) |
| `DMAMUX_RM_CH15CFG` | `REG32(DMAMUX + 0x0000003CU)` | DMAMUX request multiplexer channel 15 configuration register | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L117) |
| `DMAMUX_RM_INTF` | `REG32(DMAMUX + 0x00000080U)` | DMAMUX request multiplexer channel interrupt flag register | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L118) |
| `DMAMUX_RM_INTC` | `REG32(DMAMUX + 0x00000084U)` | DMAMUX request multiplexer channel interrupt flag clear register | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L119) |
| `DMAMUX_RG_CH0CFG` | `REG32(DMAMUX + 0x00000100U)` | DMAMUX generator channel 0 configuration register | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L120) |
| `DMAMUX_RG_CH1CFG` | `REG32(DMAMUX + 0x00000104U)` | DMAMUX generator channel 1 configuration register | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L121) |
| `DMAMUX_RG_CH2CFG` | `REG32(DMAMUX + 0x00000108U)` | DMAMUX generator channel 2 configuration register | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L122) |
| `DMAMUX_RG_CH3CFG` | `REG32(DMAMUX + 0x0000010CU)` | DMAMUX generator channel 3 configuration register | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L123) |
| `DMAMUX_RG_CH4CFG` | `REG32(DMAMUX + 0x00000110U)` | DMAMUX generator channel 4 configuration register | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L124) |
| `DMAMUX_RG_CH5CFG` | `REG32(DMAMUX + 0x00000114U)` | DMAMUX generator channel 5 configuration register | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L125) |
| `DMAMUX_RG_CH6CFG` | `REG32(DMAMUX + 0x00000118U)` | DMAMUX generator channel 6 configuration register | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L126) |
| `DMAMUX_RG_CH7CFG` | `REG32(DMAMUX + 0x0000011CU)` | DMAMUX generator channel 7 configuration register | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L127) |
| `DMAMUX_RG_INTF` | `REG32(DMAMUX + 0x00000140U)` | DMAMUX generator channel interrupt flag register | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L128) |
| `DMAMUX_RG_INTC` | `REG32(DMAMUX + 0x00000144U)` | DMAMUX rgenerator channel interrupt flag clear register | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L129) |
| `DMA_INTF_FEEIF` | `BIT(0)` | FIFO error and exception flag | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L133) |
| `DMA_INTF_SDEIF` | `BIT(2)` | single data mode exception flag | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L134) |
| `DMA_INTF_TAEIF` | `BIT(3)` | transfer access error flag | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L135) |
| `DMA_INTF_HTFIF` | `BIT(4)` | half transfer finish flag | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L136) |
| `DMA_INTF_FTFIF` | `BIT(5)` | full transger finish flag | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L137) |
| `DMA_INTC_FEEIFC` | `BIT(0)` | clear FIFO error and exception flag | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L140) |
| `DMA_INTC_SDEIFC` | `BIT(2)` | clear single data mode exception flag | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L141) |
| `DMA_INTC_TAEIFC` | `BIT(3)` | clear single data mode exception flag | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L142) |
| `DMA_INTC_HTFIFC` | `BIT(4)` | clear half transfer finish flag | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L143) |
| `DMA_INTC_FTFIFC` | `BIT(5)` | clear full transger finish flag | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L144) |
| `DMA_CHXCTL_CHEN` | `BIT(0)` | channel x enable | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L147) |
| `DMA_CHXCTL_SDEIE` | `BIT(1)` | enable bit for channel x single data mode exception interrupt | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L148) |
| `DMA_CHXCTL_TAEIE` | `BIT(2)` | enable bit for channel x tranfer access error interrupt | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L149) |
| `DMA_CHXCTL_HTFIE` | `BIT(3)` | enable bit for channel x half transfer finish interrupt | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L150) |
| `DMA_CHXCTL_FTFIE` | `BIT(4)` | enable bit for channel x full transfer finish interrupt | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L151) |
| `DMA_CHXCTL_TM` | `BITS(6,7)` | transfer mode | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L152) |
| `DMA_CHXCTL_CMEN` | `BIT(8)` | circulation mode | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L153) |
| `DMA_CHXCTL_PNAGA` | `BIT(9)` | next address generation algorithm of peripheral | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L154) |
| `DMA_CHXCTL_MNAGA` | `BIT(10)` | next address generation algorithm of memory | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L155) |
| `DMA_CHXCTL_PWIDTH` | `BITS(11,12)` | transfer width of peipheral | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L156) |
| `DMA_CHXCTL_MWIDTH` | `BITS(13,14)` | transfer width of memory | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L157) |
| `DMA_CHXCTL_PAIF` | `BIT(15)` | peripheral address increment fixed | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L158) |
| `DMA_CHXCTL_PRIO` | `BITS(16,17)` | priority level | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L159) |
| `DMA_CHXCTL_SBMEN` | `BIT(18)` | switch-buffer mode enable | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L160) |
| `DMA_CHXCTL_MBS` | `BIT(19)` | memory buffer select | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L161) |
| `DMA_CHXCTL_PBURST` | `BITS(21,22)` | transfer burst type of peripheral | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L162) |
| `DMA_CHXCTL_MBURST` | `BITS(23,24)` | transfer burst type of memory | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L163) |
| `DMA_CHXCNT_CNT` | `BITS(0,15)` | transfer counter | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L166) |
| `DMA_CHXPADDR_PADDR` | `BITS(0,31)` | peripheral base address | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L169) |
| `DMA_CHXM0ADDR_M0ADDR` | `BITS(0,31)` | memory 0 base address | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L172) |
| `DMA_CHXM1ADDR_M1ADDR` | `BITS(0,31)` | memory 1 base address | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L175) |
| `DMA_CHXFCTL_FCCV` | `BITS(0,1)` | FIFO counter critical value | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L178) |
| `DMA_CHXFCTL_MDMEN` | `BIT(2)` | multi-data mode enable | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L179) |
| `DMA_CHXFCTL_FCNT` | `BITS(3,5)` | FIFO counter | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L180) |
| `DMA_CHXFCTL_FEEIE` | `BIT(7)` | FIFO exception interrupt enable | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L181) |
| `DMAMUX_RM_CHXCFG_MUXID` | `BITS(0,7)` | multiplexer input identification | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L184) |
| `DMAMUX_RM_CHXCFG_SOIE` | `BIT(8)` | synchronization overrun interrupt enable | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L185) |
| `DMAMUX_RM_CHXCFG_EVGEN` | `BIT(9)` | event generation enable | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L186) |
| `DMAMUX_RM_CHXCFG_SYNCEN` | `BIT(16)` | synchronization enable | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L187) |
| `DMAMUX_RM_CHXCFG_SYNCP` | `BITS(17,18)` | synchronization input polarity | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L188) |
| `DMAMUX_RM_CHXCFG_NBR` | `BITS(19,23)` | number of DMA requests to forward | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L189) |
| `DMAMUX_RM_CHXCFG_SYNCID` | `BITS(24,28)` | synchronization input identification | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L190) |
| `DMAMUX_RM_INTF_SOIF0` | `BIT(0)` | synchronization overrun event flag of request multiplexer channel 0 | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L193) |
| `DMAMUX_RM_INTF_SOIF1` | `BIT(1)` | synchronization overrun event flag of request multiplexer channel 1 | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L194) |
| `DMAMUX_RM_INTF_SOIF2` | `BIT(2)` | synchronization overrun event flag of request multiplexer channel 2 | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L195) |
| `DMAMUX_RM_INTF_SOIF3` | `BIT(3)` | synchronization overrun event flag of request multiplexer channel 3 | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L196) |
| `DMAMUX_RM_INTF_SOIF4` | `BIT(4)` | synchronization overrun event flag of request multiplexer channel 4 | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L197) |
| `DMAMUX_RM_INTF_SOIF5` | `BIT(5)` | synchronization overrun event flag of request multiplexer channel 5 | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L198) |
| `DMAMUX_RM_INTF_SOIF6` | `BIT(6)` | synchronization overrun event flag of request multiplexer channel 6 | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L199) |
| `DMAMUX_RM_INTF_SOIF7` | `BIT(7)` | synchronization overrun event flag of request multiplexer channel 7 | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L200) |
| `DMAMUX_RM_INTF_SOIF8` | `BIT(8)` | synchronization overrun event flag of request multiplexer channel 8 | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L201) |
| `DMAMUX_RM_INTF_SOIF9` | `BIT(9)` | synchronization overrun event flag of request multiplexer channel 9 | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L202) |
| `DMAMUX_RM_INTF_SOIF10` | `BIT(10)` | synchronization overrun event flag of request multiplexer channel 10 | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L203) |
| `DMAMUX_RM_INTF_SOIF11` | `BIT(11)` | synchronization overrun event flag of request multiplexer channel 11 | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L204) |
| `DMAMUX_RM_INTF_SOIF12` | `BIT(12)` | synchronization overrun event flag of request multiplexer channel 12 | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L205) |
| `DMAMUX_RM_INTF_SOIF13` | `BIT(13)` | synchronization overrun event flag of request multiplexer channel 13 | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L206) |
| `DMAMUX_RM_INTF_SOIF14` | `BIT(14)` | synchronization overrun event flag of request multiplexer channel 14 | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L207) |
| `DMAMUX_RM_INTF_SOIF15` | `BIT(15)` | synchronization overrun event flag of request multiplexer channel 15 | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L208) |
| `DMAMUX_RM_INTC_SOIFC0` | `BIT(0)` | clear bit for synchronization overrun event flag of request multiplexer channel 0 | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L211) |
| `DMAMUX_RM_INTC_SOIFC1` | `BIT(1)` | clear bit for synchronization overrun event flag of request multiplexer channel 1 | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L212) |
| `DMAMUX_RM_INTC_SOIFC2` | `BIT(2)` | clear bit for synchronization overrun event flag of request multiplexer channel 2 | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L213) |
| `DMAMUX_RM_INTC_SOIFC3` | `BIT(3)` | clear bit for synchronization overrun event flag of request multiplexer channel 3 | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L214) |
| `DMAMUX_RM_INTC_SOIFC4` | `BIT(4)` | clear bit for synchronization overrun event flag of request multiplexer channel 4 | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L215) |
| `DMAMUX_RM_INTC_SOIFC5` | `BIT(5)` | clear bit for synchronization overrun event flag of request multiplexer channel 5 | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L216) |
| `DMAMUX_RM_INTC_SOIFC6` | `BIT(6)` | clear bit for synchronization overrun event flag of request multiplexer channel 6 | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L217) |
| `DMAMUX_RM_INTC_SOIFC7` | `BIT(7)` | clear bit for synchronization overrun event flag of request multiplexer channel 7 | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L218) |
| `DMAMUX_RM_INTC_SOIFC8` | `BIT(8)` | clear bit for synchronization overrun event flag of request multiplexer channel 8 | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L219) |
| `DMAMUX_RM_INTC_SOIFC9` | `BIT(9)` | clear bit for synchronization overrun event flag of request multiplexer channel 9 | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L220) |
| `DMAMUX_RM_INTC_SOIFC10` | `BIT(10)` | clear bit for synchronization overrun event flag of request multiplexer channel 10 | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L221) |
| `DMAMUX_RM_INTC_SOIFC11` | `BIT(11)` | clear bit for synchronization overrun event flag of request multiplexer channel 11 | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L222) |
| `DMAMUX_RM_INTC_SOIFC12` | `BIT(12)` | clear bit for synchronization overrun event flag of request multiplexer channel 12 | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L223) |
| `DMAMUX_RM_INTC_SOIFC13` | `BIT(13)` | clear bit for synchronization overrun event flag of request multiplexer channel 13 | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L224) |
| `DMAMUX_RM_INTC_SOIFC14` | `BIT(14)` | clear bit for synchronization overrun event flag of request multiplexer channel 14 | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L225) |
| `DMAMUX_RM_INTC_SOIFC15` | `BIT(15)` | clear bit for synchronization overrun event flag of request multiplexer channel 15 | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L226) |
| `DMAMUX_RG_CHXCFG_TID` | `BITS(0,5)` | trigger input identification | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L229) |
| `DMAMUX_RG_CHXCFG_TOIE` | `BIT(8)` | trigger overrun interrupt enable | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L230) |
| `DMAMUX_RG_CHXCFG_RGEN` | `BIT(16)` | DMA request generator channel x enable | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L231) |
| `DMAMUX_RG_CHXCFG_RGTP` | `BITS(17,18)` | DMA request generator trigger polarity | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L232) |
| `DMAMUX_RG_CHXCFG_NBRG` | `BITS(19,23)` | number of DMA requests to be generated | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L233) |
| `DMAMUX_RG_INTF_TOIF0` | `BIT(0)` | trigger overrun event flag of request generator channel 0 | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L236) |
| `DMAMUX_RG_INTF_TOIF1` | `BIT(1)` | trigger overrun event flag of request generator channel 1 | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L237) |
| `DMAMUX_RG_INTF_TOIF2` | `BIT(2)` | trigger overrun event flag of request generator channel 2 | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L238) |
| `DMAMUX_RG_INTF_TOIF3` | `BIT(3)` | trigger overrun event flag of request generator channel 3 | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L239) |
| `DMAMUX_RG_INTF_TOIF4` | `BIT(4)` | trigger overrun event flag of request generator channel 4 | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L240) |
| `DMAMUX_RG_INTF_TOIF5` | `BIT(5)` | trigger overrun event flag of request generator channel 5 | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L241) |
| `DMAMUX_RG_INTF_TOIF6` | `BIT(6)` | trigger overrun event flag of request generator channel 6 | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L242) |
| `DMAMUX_RG_INTF_TOIF7` | `BIT(7)` | trigger overrun event flag of request generator channel 7 | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L243) |
| `DMAMUX_RG_INTC_TOIFC0` | `BIT(0)` | clear bit for trigger overrun event flag of request generator channel 0 | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L246) |
| `DMAMUX_RG_INTC_TOIFC1` | `BIT(1)` | clear bit for trigger overrun event flag of request generator channel 1 | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L247) |
| `DMAMUX_RG_INTC_TOIFC2` | `BIT(2)` | clear bit for trigger overrun event flag of request generator channel 2 | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L248) |
| `DMAMUX_RG_INTC_TOIFC3` | `BIT(3)` | clear bit for trigger overrun event flag of request generator channel 3 | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L249) |
| `DMAMUX_RG_INTC_TOIFC4` | `BIT(4)` | clear bit for trigger overrun event flag of request generator channel 4 | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L250) |
| `DMAMUX_RG_INTC_TOIFC5` | `BIT(5)` | clear bit for trigger overrun event flag of request generator channel 5 | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L251) |
| `DMAMUX_RG_INTC_TOIFC6` | `BIT(6)` | clear bit for trigger overrun event flag of request generator channel 6 | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L252) |
| `DMAMUX_RG_INTC_TOIFC7` | `BIT(7)` | clear bit for trigger overrun event flag of request generator channel 7 | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L253) |
| `DMAMUX_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6U) \| (uint32_t)(bitpos))` | — | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L257) |
| `DMAMUX_REG_VAL(offset)` | `(REG32(DMAMUX + (((uint32_t)(offset) & 0x0000FFFFU) >> 6U)))` | — | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L258) |
| `DMAMUX_BIT_POS(val)` | `((uint32_t)(val) & 0x1FU)` | — | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L259) |
| `DMAMUX_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22U) \| (uint32_t)((bitpos2) << 16U) \| (((uint32_t)(regidx) << 6U) \| (uint32_t)(bitpos)))` | — | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L260) |
| `DMAMUX_REG_VAL2(offset)` | `(REG32(DMAMUX + ((uint32_t)(offset) >> 22U)))` | — | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L262) |
| `DMAMUX_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16U)` | — | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L263) |
| `DMAMUX_REG_VAL3(offset)` | `(REG32(DMAMUX + (((uint32_t)(offset) & 0x0000FFFFU) >> 6U) + 0x4U))` | — | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L264) |
| `DMAMUX_RM_CH0CFG_REG_OFFSET` | `((uint32_t)0x00000000U)` | DMAMUX_RM_CH0CFG register offset | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L267) |
| `DMAMUX_RM_CH1CFG_REG_OFFSET` | `((uint32_t)0x00000004U)` | DMAMUX_RM_CH1CFG register offset | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L268) |
| `DMAMUX_RM_CH2CFG_REG_OFFSET` | `((uint32_t)0x00000008U)` | DMAMUX_RM_CH2CFG register offset | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L269) |
| `DMAMUX_RM_CH3CFG_REG_OFFSET` | `((uint32_t)0x0000000CU)` | DMAMUX_RM_CH3CFG register offset | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L270) |
| `DMAMUX_RM_CH4CFG_REG_OFFSET` | `((uint32_t)0x00000010U)` | DMAMUX_RM_CH4CFG register offset | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L271) |
| `DMAMUX_RM_CH5CFG_REG_OFFSET` | `((uint32_t)0x00000014U)` | DMAMUX_RM_CH5CFG register offset | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L272) |
| `DMAMUX_RM_CH6CFG_REG_OFFSET` | `((uint32_t)0x00000018U)` | DMAMUX_RM_CH6CFG register offset | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L273) |
| `DMAMUX_RM_CH7CFG_REG_OFFSET` | `((uint32_t)0x0000001CU)` | DMAMUX_RM_CH7CFG register offset | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L274) |
| `DMAMUX_RM_CH8CFG_REG_OFFSET` | `((uint32_t)0x00000020U)` | DMAMUX_RM_CH8CFG register offset | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L275) |
| `DMAMUX_RM_CH9CFG_REG_OFFSET` | `((uint32_t)0x00000024U)` | DMAMUX_RM_CH9CFG register offset | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L276) |
| `DMAMUX_RM_CH10CFG_REG_OFFSET` | `((uint32_t)0x00000028U)` | DMAMUX_RM_CH10CFG register offset | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L277) |
| `DMAMUX_RM_CH11CFG_REG_OFFSET` | `((uint32_t)0x0000002CU)` | DMAMUX_RM_CH11CFG register offset | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L278) |
| `DMAMUX_RM_CH12CFG_REG_OFFSET` | `((uint32_t)0x00000030U)` | DMAMUX_RM_CH12CFG register offset | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L279) |
| `DMAMUX_RM_CH13CFG_REG_OFFSET` | `((uint32_t)0x00000034U)` | DMAMUX_RM_CH13CFG register offset | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L280) |
| `DMAMUX_RM_CH14CFG_REG_OFFSET` | `((uint32_t)0x00000038U)` | DMAMUX_RM_CH14CFG register offset | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L281) |
| `DMAMUX_RM_CH15CFG_REG_OFFSET` | `((uint32_t)0x0000003CU)` | DMAMUX_RM_CH15CFG register offset | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L282) |
| `DMAMUX_RG_CH0CFG_REG_OFFSET` | `((uint32_t)0x00000100U)` | DMAMUX_RG_CH0CFG register offset | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L283) |
| `DMAMUX_RG_CH1CFG_REG_OFFSET` | `((uint32_t)0x00000104U)` | DMAMUX_RG_CH1CFG register offset | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L284) |
| `DMAMUX_RG_CH2CFG_REG_OFFSET` | `((uint32_t)0x00000108U)` | DMAMUX_RG_CH2CFG register offset | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L285) |
| `DMAMUX_RG_CH3CFG_REG_OFFSET` | `((uint32_t)0x0000010CU)` | DMAMUX_RG_CH3CFG register offset | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L286) |
| `DMAMUX_RG_CH4CFG_REG_OFFSET` | `((uint32_t)0x00000110U)` | DMAMUX_RG_CH0CFG register offset | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L287) |
| `DMAMUX_RG_CH5CFG_REG_OFFSET` | `((uint32_t)0x00000114U)` | DMAMUX_RG_CH1CFG register offset | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L288) |
| `DMAMUX_RG_CH6CFG_REG_OFFSET` | `((uint32_t)0x00000118U)` | DMAMUX_RG_CH2CFG register offset | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L289) |
| `DMAMUX_RG_CH7CFG_REG_OFFSET` | `((uint32_t)0x0000011CU)` | DMAMUX_RG_CH3CFG register offset | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L290) |
| `DMAMUX_RM_INTF_REG_OFFSET` | `((uint32_t)0x00000080U)` | DMAMUX_RM_INTF register offset | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L291) |
| `DMAMUX_RG_INTF_REG_OFFSET` | `((uint32_t)0x00000140U)` | DMAMUX_RG_INTF register offset | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L292) |
| `DMA_FLAG_ADD(flag,channel)` | `((uint32_t)((flag)<<((((uint32_t)(channel)*6U))+((uint32_t)(((uint32_t)(channel))>>1U)&0x01U)*4U)))` | — | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L472) |
| `DMA_CHCTL(dma,channel)` | `REG32(((dma) + 0x00000010U) + 0x00000018U * (channel))` | the address of DMA channel CHXCTL register | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L475) |
| `DMA_CHCNT(dma,channel)` | `REG32(((dma) + 0x00000014U) + 0x00000018U * (channel))` | the address of DMA channel CHXCNT register | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L476) |
| `DMA_CHPADDR(dma,channel)` | `REG32(((dma) + 0x00000018U) + 0x00000018U * (channel))` | the address of DMA channel CHXPADDR register | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L477) |
| `DMA_CHM0ADDR(dma,channel)` | `REG32(((dma) + 0x0000001CU) + 0x00000018U * (channel))` | the address of DMA channel CHXM0ADDR register | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L478) |
| `DMA_CHM1ADDR(dma,channel)` | `REG32(((dma) + 0x00000020U) + 0x00000018U * (channel))` | the address of DMA channel CHXM1ADDR register | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L479) |
| `DMA_CHFCTL(dma,channel)` | `REG32(((dma) + 0x00000024U) + 0x00000018U * (channel))` | the address of DMA channel CHXMADDR register | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L480) |
| `DMAMUX_RM_CHXCFG_BASE` | `(DMAMUX)` | the base address of DMAMUX request multiplexer channel CHxCFG register | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L483) |
| `DMAMUX_RM_CHXCFG(channel)` | `REG32(DMAMUX_RM_CHXCFG_BASE + 0x04U * (uint32_t)(channel))` | the address of DMAMUX request multiplexer channel CHxCFG register | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L486) |
| `DMAMUX_RG_CHXCFG_BASE` | `(DMAMUX + 0x00000100U)` | the base address of DMAMUX channel request generator CHxCFG register | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L489) |
| `DMAMUX_RG_CHXCFG(channel)` | `REG32(DMAMUX_RG_CHXCFG_BASE + 0x04U * (uint32_t)(channel))` | the address of DMAMUX channel request generator CHxCFG register | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L492) |
| `CHCTL_MBURST(regval)` | `(BITS(23,24) & ((uint32_t)(regval) << 23U))` | — | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L495) |
| `DMA_MEMORY_BURST_SINGLE` | `CHCTL_MBURST(0)` | single burst | \[496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L496) |
| `DMA_MEMORY_BURST_4_BEAT` | `CHCTL_MBURST(1)` | 4-beat burst | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L497) |
| `DMA_MEMORY_BURST_8_BEAT` | `CHCTL_MBURST(2)` | 8-beat burst | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L498) |
| `DMA_MEMORY_BURST_16_BEAT` | `CHCTL_MBURST(3)` | 16-beat burst | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L499) |
| `CHCTL_PBURST(regval)` | `(BITS(21,22) & ((uint32_t)(regval) << 21U))` | — | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L502) |
| `DMA_PERIPH_BURST_SINGLE` | `CHCTL_PBURST(0)` | single burst | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L503) |
| `DMA_PERIPH_BURST_4_BEAT` | `CHCTL_PBURST(1)` | 4-beat burst | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L504) |
| `DMA_PERIPH_BURST_8_BEAT` | `CHCTL_PBURST(2)` | 8-beat burst | \[505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L505) |
| `DMA_PERIPH_BURST_16_BEAT` | `CHCTL_PBURST(3)` | 16-beat burst | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L506) |
| `CHCTL_PRIO(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L509) |
| `DMA_PRIORITY_LOW` | `CHCTL_PRIO(0)` | low priority | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L510) |
| `DMA_PRIORITY_MEDIUM` | `CHCTL_PRIO(1)` | medium priority | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L511) |
| `DMA_PRIORITY_HIGH` | `CHCTL_PRIO(2)` | high priority | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L512) |
| `DMA_PRIORITY_ULTRA_HIGH` | `CHCTL_PRIO(3)` | ultra high priority | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L513) |
| `CHCTL_MWIDTH(regval)` | `(BITS(13,14) & ((uint32_t)(regval) << 13U))` | — | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L516) |
| `DMA_MEMORY_WIDTH_8BIT` | `CHCTL_MWIDTH(0)` | transfer data width of memory is 8-bit | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L517) |
| `DMA_MEMORY_WIDTH_16BIT` | `CHCTL_MWIDTH(1)` | transfer data width of memory is 16-bit | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L518) |
| `DMA_MEMORY_WIDTH_32BIT` | `CHCTL_MWIDTH(2)` | transfer data width of memory is 32-bit | \[519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L519) |
| `CHCTL_PWIDTH(regval)` | `(BITS(11,12) & ((uint32_t)(regval) << 11U))` | — | \[522\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L522) |
| `DMA_PERIPH_WIDTH_8BIT` | `CHCTL_PWIDTH(0)` | transfer data width of peripheral is 8-bit | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L523) |
| `DMA_PERIPH_WIDTH_16BIT` | `CHCTL_PWIDTH(1)` | transfer data width of peripheral is 16-bit | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L524) |
| `DMA_PERIPH_WIDTH_32BIT` | `CHCTL_PWIDTH(2)` | transfer data width of peripheral is 32-bit | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L525) |
| `CHCTL_TM(regval)` | `(BITS(6,7) & ((uint32_t)(regval) << 6U))` | — | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L528) |
| `DMA_PERIPH_TO_MEMORY` | `CHCTL_TM(0)` | read from peripheral and write to memory | \[529\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L529) |
| `DMA_MEMORY_TO_PERIPH` | `CHCTL_TM(1)` | read from memory and write to peripheral | \[530\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L530) |
| `DMA_MEMORY_TO_MEMORY` | `CHCTL_TM(2)` | read from memory and write to memory | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L531) |
| `CHFCTL_FCCV(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | — | \[534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L534) |
| `DMA_FIFO_1_WORD` | `CHFCTL_FCCV(0)` | critical value 1 word | \[535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L535) |
| `DMA_FIFO_2_WORD` | `CHFCTL_FCCV(1)` | critical value 2 word | \[536\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L536) |
| `DMA_FIFO_3_WORD` | `CHFCTL_FCCV(2)` | critical value 3 word | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L537) |
| `DMA_FIFO_4_WORD` | `CHFCTL_FCCV(3)` | critical value 4 word | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L538) |
| `DMA_FIFO_CNT_NO_DATA` | `((uint32_t)0x00000000U)` | no data | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L541) |
| `DMA_FIFO_CNT_1_WORD` | `((uint32_t)0x00000001U)` | 1 word | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L542) |
| `DMA_FIFO_CNT_2_WORD` | `((uint32_t)0x00000002U)` | 2 words | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L543) |
| `DMA_FIFO_CNT_3_WORD` | `((uint32_t)0x00000003U)` | 3 words | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L544) |
| `DMA_FIFO_CNT_EMPTY` | `((uint32_t)0x00000004U)` | empty | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L545) |
| `DMA_FIFO_CNT_FULL` | `((uint32_t)0x00000005U)` | full | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L546) |
| `DMA_MEMORY_0` | `((uint32_t)0x00000000U)` | select memory 0 | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L549) |
| `DMA_MEMORY_1` | `((uint32_t)0x00000001U)` | select memory 1 | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L550) |
| `DMA_CIRCULAR_MODE_ENABLE` | `((uint32_t)0x00000000U)` | circular mode enable | \[553\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L553) |
| `DMA_CIRCULAR_MODE_DISABLE` | `((uint32_t)0x00000001U)` | circular mode disable | \[554\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L554) |
| `DMA_FLOW_CONTROLLER_DMA` | `((uint32_t)0x00000000U)` | DMA is the flow controler | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L557) |
| `DMA_FLOW_CONTROLLER_PERI` | `((uint32_t)0x00000001U)` | peripheral is the flow controler | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L558) |
| `DMA_PERIPH_INCREASE_ENABLE` | `((uint32_t)0x00000000U)` | next address of peripheral is increasing address mode | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L561) |
| `DMA_PERIPH_INCREASE_DISABLE` | `((uint32_t)0x00000001U)` | next address of peripheral is fixed address mode | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L562) |
| `DMA_PERIPH_INCREASE_FIX` | `((uint32_t)0x00000002U)` | next address of peripheral is increasing fixed | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L563) |
| `DMA_MEMORY_INCREASE_ENABLE` | `((uint32_t)0x00000000U)` | next address of memory is increasing address mode | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L566) |
| `DMA_MEMORY_INCREASE_DISABLE` | `((uint32_t)0x00000001U)` | next address of memory is fixed address mode | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L567) |
| `DMA_FIFO_STATUS_NODATA` | `((uint32_t)0x00000000U)` | the data in the FIFO less than 1 word | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L570) |
| `DMA_FIFO_STATUS_1_WORD` | `((uint32_t)0x00000001U)` | the data in the FIFO more than 1 word, less than 2 words | \[571\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L571) |
| `DMA_FIFO_STATUS_2_WORD` | `((uint32_t)0x00000002U)` | the data in the FIFO more than 2 word, less than 3 words | \[572\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L572) |
| `DMA_FIFO_STATUS_3_WORD` | `((uint32_t)0x00000003U)` | the data in the FIFO more than 3 word, less than 4 words | \[573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L573) |
| `DMA_FIFO_STATUS_EMPTY` | `((uint32_t)0x00000004U)` | the data in the FIFO is empty | \[574\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L574) |
| `DMA_FIFO_STATUS_FULL` | `((uint32_t)0x00000005U)` | the data in the FIFO is full | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L575) |
| `DMA_CHCTL_RESET_VALUE` | `((uint32_t)0x00000000U)` | the reset value of DMA channel CHXCTL register | \[578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L578) |
| `DMA_CHCNT_RESET_VALUE` | `((uint32_t)0x00000000U)` | the reset value of DMA channel CHXCNT register | \[579\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L579) |
| `DMA_CHPADDR_RESET_VALUE` | `((uint32_t)0x00000000U)` | the reset value of DMA channel CHXPADDR register | \[580\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L580) |
| `DMA_CHMADDR_RESET_VALUE` | `((uint32_t)0x00000000U)` | the reset value of DMA channel CHXMADDR register | \[581\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L581) |
| `DMA_CHINTF_RESET_VALUE` | `((uint32_t)0x0000003DU)` | clear DMA channel CHXINTFS register | \[582\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L582) |
| `DMA_CHFCTL_RESET_VALUE` | `((uint32_t)0x00000021U)` | the reset value of DMA channel CHXFCTL register | \[583\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L583) |
| `DMA_FLAG_FEE` | `DMA_INTF_FEEIF` | FIFO error and exception flag | \[586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L586) |
| `DMA_FLAG_SDE` | `DMA_INTF_SDEIF` | single data mode exception flag | \[587\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L587) |
| `DMA_FLAG_TAE` | `DMA_INTF_TAEIF` | transfer access error flag | \[588\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L588) |
| `DMA_FLAG_HTF` | `DMA_INTF_HTFIF` | half transfer finish flag | \[589\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L589) |
| `DMA_FLAG_FTF` | `DMA_INTF_FTFIF` | full transfer finish flag | \[590\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L590) |
| `DMA_INT_FLAG_FEE` | `DMA_INTF_FEEIF` | FIFO error and exception flag | \[593\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L593) |
| `DMA_INT_FLAG_SDE` | `DMA_INTF_SDEIF` | single data mode exception flag | \[594\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L594) |
| `DMA_INT_FLAG_TAE` | `DMA_INTF_TAEIF` | transfer access error flag | \[595\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L595) |
| `DMA_INT_FLAG_HTF` | `DMA_INTF_HTFIF` | half transfer finish flag | \[596\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L596) |
| `DMA_INT_FLAG_FTF` | `DMA_INTF_FTFIF` | full transfer finish flag | \[597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L597) |
| `DMA_INT_SDE` | `DMA_CHXCTL_SDEIE` | single data mode exception interrupt | \[600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L600) |
| `DMA_INT_TAE` | `DMA_CHXCTL_TAEIE` | tranfer access error interrupt | \[601\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L601) |
| `DMA_INT_HTF` | `DMA_CHXCTL_HTFIE` | half transfer finish interrupt | \[602\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L602) |
| `DMA_INT_FTF` | `DMA_CHXCTL_FTFIE` | full transfer finish interrupt | \[603\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L603) |
| `DMA_INT_FEE` | `DMA_CHXFCTL_FEEIE` | FIFO exception interrupt | \[604\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L604) |
| `RM_CHXCFG_MUXID(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0U))` | multiplexer input identification | \[607\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L607) |
| `DMA_REQUEST_M2M` | `RM_CHXCFG_MUXID(0U)` | memory to memory transfer | \[608\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L608) |
| `DMA_REQUEST_GENERATOR0` | `RM_CHXCFG_MUXID(1U)` | DMAMUX request generator 0 | \[609\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L609) |
| `DMA_REQUEST_GENERATOR1` | `RM_CHXCFG_MUXID(2U)` | DMAMUX request generator 1 | \[610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L610) |
| `DMA_REQUEST_GENERATOR2` | `RM_CHXCFG_MUXID(3U)` | DMAMUX request generator 2 | \[611\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L611) |
| `DMA_REQUEST_GENERATOR3` | `RM_CHXCFG_MUXID(4U)` | DMAMUX request generator 3 | \[612\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L612) |
| `DMA_REQUEST_GENERATOR4` | `RM_CHXCFG_MUXID(5U)` | DMAMUX request generator 4 | \[613\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L613) |
| `DMA_REQUEST_GENERATOR5` | `RM_CHXCFG_MUXID(6U)` | DMAMUX request generator 5 | \[614\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L614) |
| `DMA_REQUEST_GENERATOR6` | `RM_CHXCFG_MUXID(7U)` | DMAMUX request generator 6 | \[615\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L615) |
| `DMA_REQUEST_GENERATOR7` | `RM_CHXCFG_MUXID(8U)` | DMAMUX request generator 7 | \[616\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L616) |
| `DMA_REQUEST_ADC0` | `RM_CHXCFG_MUXID(9U)` | DMAMUX ADC0 request | \[617\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L617) |
| `DMA_REQUEST_ADC1` | `RM_CHXCFG_MUXID(10U)` | DMAMUX ADC1 request | \[618\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L618) |
| `DMA_REQUEST_TIMER0_CH0` | `RM_CHXCFG_MUXID(11U)` | DMAMUX TIMER0 CH0 request | \[619\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L619) |
| `DMA_REQUEST_TIMER0_CH1` | `RM_CHXCFG_MUXID(12U)` | DMAMUX TIMER0 CH1 request | \[620\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L620) |
| `DMA_REQUEST_TIMER0_CH2` | `RM_CHXCFG_MUXID(13U)` | DMAMUX TIMER0 CH2 request | \[621\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L621) |
| `DMA_REQUEST_TIMER0_CH3` | `RM_CHXCFG_MUXID(14U)` | DMAMUX TIMER0 CH3 request | \[622\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L622) |
| `DMA_REQUEST_TIMER0_MCH0` | `RM_CHXCFG_MUXID(15U)` | DMAMUX TIMER0 MCH0 request | \[623\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L623) |
| `DMA_REQUEST_TIMER0_MCH1` | `RM_CHXCFG_MUXID(16U)` | DMAMUX TIMER0 MCH1 request | \[624\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L624) |
| `DMA_REQUEST_TIMER0_MCH2` | `RM_CHXCFG_MUXID(17U)` | DMAMUX TIMER0 MCH2 request | \[625\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L625) |
| `DMA_REQUEST_TIMER0_MCH3` | `RM_CHXCFG_MUXID(18U)` | DMAMUX TIMER0 MCH3 request | \[626\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L626) |
| `DMA_REQUEST_TIMER0_UP` | `RM_CHXCFG_MUXID(19U)` | DMAMUX TIMER0 UP request | \[627\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L627) |
| `DMA_REQUEST_TIMER0_TRG` | `RM_CHXCFG_MUXID(20U)` | DMAMUX TIMER0 TRG request | \[628\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L628) |
| `DMA_REQUEST_TIMER0_CMT` | `RM_CHXCFG_MUXID(21U)` | DMAMUX TIMER0 CMT request | \[629\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L629) |
| `DMA_REQUEST_TIMER1_CH0` | `RM_CHXCFG_MUXID(22U)` | DMAMUX TIMER1 CH0 request | \[630\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L630) |
| `DMA_REQUEST_TIMER1_CH1` | `RM_CHXCFG_MUXID(23U)` | DMAMUX TIMER1 CH1 request | \[631\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L631) |
| `DMA_REQUEST_TIMER1_CH2` | `RM_CHXCFG_MUXID(24U)` | DMAMUX TIMER1 CH2 request | \[632\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L632) |
| `DMA_REQUEST_TIMER1_CH3` | `RM_CHXCFG_MUXID(25U)` | DMAMUX TIMER1 CH3 request | \[633\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L633) |
| `DMA_REQUEST_TIMER1_UP` | `RM_CHXCFG_MUXID(26U)` | DMAMUX TIMER1 UP request | \[634\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L634) |
| `DMA_REQUEST_TIMER1_TRG` | `RM_CHXCFG_MUXID(27U)` | DMAMUX TIMER1 TRG request | \[635\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L635) |
| `DMA_REQUEST_TIMER2_CH0` | `RM_CHXCFG_MUXID(29U)` | DMAMUX TIMER2 CH0 request | \[636\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L636) |
| `DMA_REQUEST_TIMER2_CH1` | `RM_CHXCFG_MUXID(30U)` | DMAMUX TIMER2 CH1 request | \[637\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L637) |
| `DMA_REQUEST_TIMER2_CH2` | `RM_CHXCFG_MUXID(31U)` | DMAMUX TIMER2 CH2 request | \[638\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L638) |
| `DMA_REQUEST_TIMER2_CH3` | `RM_CHXCFG_MUXID(32U)` | DMAMUX TIMER2 CH3 request | \[639\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L639) |
| `DMA_REQUEST_TIMER2_UP` | `RM_CHXCFG_MUXID(33U)` | DMAMUX TIMER2 UP request | \[640\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L640) |
| `DMA_REQUEST_TIMER2_TRG` | `RM_CHXCFG_MUXID(35U)` | DMAMUX TIMER2 TRG request | \[641\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L641) |
| `DMA_REQUEST_TIMER3_CH0` | `RM_CHXCFG_MUXID(36U)` | DMAMUX TIMER3 CH0 request | \[642\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L642) |
| `DMA_REQUEST_TIMER3_CH1` | `RM_CHXCFG_MUXID(37U)` | DMAMUX TIMER3 CH1 request | \[643\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L643) |
| `DMA_REQUEST_TIMER3_CH2` | `RM_CHXCFG_MUXID(38U)` | DMAMUX TIMER3 CH2 request | \[644\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L644) |
| `DMA_REQUEST_TIMER3_CH3` | `RM_CHXCFG_MUXID(39U)` | DMAMUX TIMER3 CH3 request | \[645\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L645) |
| `DMA_REQUEST_TIMER3_TRG` | `RM_CHXCFG_MUXID(41U)` | DMAMUX TIMER3 TRG request | \[646\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L646) |
| `DMA_REQUEST_TIMER3_UP` | `RM_CHXCFG_MUXID(42U)` | DMAMUX TIMER3 UP request | \[647\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L647) |
| `DMA_REQUEST_I2C0_RX` | `RM_CHXCFG_MUXID(43U)` | DMAMUX I2C0 RX request | \[648\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L648) |
| `DMA_REQUEST_I2C0_TX` | `RM_CHXCFG_MUXID(44U)` | DMAMUX I2C0 TX request | \[649\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L649) |
| `DMA_REQUEST_I2C1_RX` | `RM_CHXCFG_MUXID(45U)` | DMAMUX I2C1 RX request | \[650\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L650) |
| `DMA_REQUEST_I2C1_TX` | `RM_CHXCFG_MUXID(46U)` | DMAMUX I2C1 TX request | \[651\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L651) |
| `DMA_REQUEST_SPI0_RX` | `RM_CHXCFG_MUXID(47U)` | DMAMUX SPI0 RX request | \[652\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L652) |
| `DMA_REQUEST_SPI0_TX` | `RM_CHXCFG_MUXID(48U)` | DMAMUX SPI0 TX request | \[653\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L653) |
| `DMA_REQUEST_SPI1_RX` | `RM_CHXCFG_MUXID(49U)` | DMAMUX SPI1 RX request | \[654\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L654) |
| `DMA_REQUEST_SPI1_TX` | `RM_CHXCFG_MUXID(50U)` | DMAMUX SPI1 TX request | \[655\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L655) |
| `DMA_REQUEST_USART0_RX` | `RM_CHXCFG_MUXID(51U)` | DMAMUX USART0 RX request | \[656\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L656) |
| `DMA_REQUEST_USART0_TX` | `RM_CHXCFG_MUXID(52U)` | DMAMUX USART0 TX request | \[657\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L657) |
| `DMA_REQUEST_USART1_RX` | `RM_CHXCFG_MUXID(53U)` | DMAMUX USART1 RX request | \[658\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L658) |
| `DMA_REQUEST_USART1_TX` | `RM_CHXCFG_MUXID(54U)` | DMAMUX USART1 TX request | \[659\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L659) |
| `DMA_REQUEST_USART2_RX` | `RM_CHXCFG_MUXID(55U)` | DMAMUX USART2 RX request | \[660\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L660) |
| `DMA_REQUEST_USART2_TX` | `RM_CHXCFG_MUXID(56U)` | DMAMUX USART2 TX request | \[661\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L661) |
| `DMA_REQUEST_TIMER7_CH0` | `RM_CHXCFG_MUXID(57U)` | DMAMUX TIMER7 CH0 request | \[662\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L662) |
| `DMA_REQUEST_TIMER7_CH1` | `RM_CHXCFG_MUXID(58U)` | DMAMUX TIMER7 CH1 request | \[663\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L663) |
| `DMA_REQUEST_TIMER7_CH2` | `RM_CHXCFG_MUXID(59U)` | DMAMUX TIMER7 CH2 request | \[664\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L664) |
| `DMA_REQUEST_TIMER7_CH3` | `RM_CHXCFG_MUXID(60U)` | DMAMUX TIMER7 CH3 request | \[665\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L665) |
| `DMA_REQUEST_TIMER7_MCH0` | `RM_CHXCFG_MUXID(61U)` | DMAMUX TIMER7 MCH0 request | \[666\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L666) |
| `DMA_REQUEST_TIMER7_MCH1` | `RM_CHXCFG_MUXID(62U)` | DMAMUX TIMER7 MCH1 request | \[667\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L667) |
| `DMA_REQUEST_TIMER7_MCH2` | `RM_CHXCFG_MUXID(63U)` | DMAMUX TIMER7 MCH2 request | \[668\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L668) |
| `DMA_REQUEST_TIMER7_MCH3` | `RM_CHXCFG_MUXID(64U)` | DMAMUX TIMER7 MCH3 request | \[669\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L669) |
| `DMA_REQUEST_TIMER7_UP` | `RM_CHXCFG_MUXID(65U)` | DMAMUX TIMER7 UP request | \[670\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L670) |
| `DMA_REQUEST_TIMER7_TRG` | `RM_CHXCFG_MUXID(66U)` | DMAMUX TIMER7 TRG request | \[671\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L671) |
| `DMA_REQUEST_TIMER7_CMT` | `RM_CHXCFG_MUXID(67U)` | DMAMUX TIMER7 CMT request | \[672\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L672) |
| `DMA_REQUEST_TIMER4_CH0` | `RM_CHXCFG_MUXID(68U)` | DMAMUX TIMER4 CH0 request | \[673\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L673) |
| `DMA_REQUEST_TIMER4_CH1` | `RM_CHXCFG_MUXID(69U)` | DMAMUX TIMER4 CH1 request | \[674\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L674) |
| `DMA_REQUEST_TIMER4_CH2` | `RM_CHXCFG_MUXID(70U)` | DMAMUX TIMER4 CH2 request | \[675\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L675) |
| `DMA_REQUEST_TIMER4_CH3` | `RM_CHXCFG_MUXID(71U)` | DMAMUX TIMER4 CH3 request | \[676\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L676) |
| `DMA_REQUEST_TIMER4_UP` | `RM_CHXCFG_MUXID(72U)` | DMAMUX TIMER4 UP request | \[677\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L677) |
| `DMA_REQUEST_TIMER4_TRG` | `RM_CHXCFG_MUXID(74U)` | DMAMUX TIMER4 TRG request | \[678\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L678) |
| `DMA_REQUEST_SPI2_RX` | `RM_CHXCFG_MUXID(75U)` | DMAMUX SPI2 RX request | \[679\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L679) |
| `DMA_REQUEST_SPI2_TX` | `RM_CHXCFG_MUXID(76U)` | DMAMUX SPI2 TX request | \[680\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L680) |
| `DMA_REQUEST_UART3_RX` | `RM_CHXCFG_MUXID(77U)` | DMAMUX UART3 RX request | \[681\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L681) |
| `DMA_REQUEST_UART3_TX` | `RM_CHXCFG_MUXID(78U)` | DMAMUX UART3 TX request | \[682\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L682) |
| `DMA_REQUEST_UART4_RX` | `RM_CHXCFG_MUXID(79U)` | DMAMUX UART4 RX request | \[683\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L683) |
| `DMA_REQUEST_UART4_TX` | `RM_CHXCFG_MUXID(80U)` | DMAMUX UART4 TX request | \[684\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L684) |
| `DMA_REQUEST_DAC_CH0` | `RM_CHXCFG_MUXID(81U)` | DMAMUX DAC CH0 request | \[685\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L685) |
| `DMA_REQUEST_DAC_CH1` | `RM_CHXCFG_MUXID(82U)` | DMAMUX DAC CH1 request | \[686\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L686) |
| `DMA_REQUEST_TIMER5_UP` | `RM_CHXCFG_MUXID(83U)` | DMAMUX TIMER5 UP request | \[687\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L687) |
| `DMA_REQUEST_TIMER6_UP` | `RM_CHXCFG_MUXID(84U)` | DMAMUX TIMER6 UP request | \[688\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L688) |
| `DMA_REQUEST_USART5_RX` | `RM_CHXCFG_MUXID(85U)` | DMAMUX USART5 RX request | \[689\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L689) |
| `DMA_REQUEST_USART5_TX` | `RM_CHXCFG_MUXID(86U)` | DMAMUX USART5 TX request | \[690\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L690) |
| `DMA_REQUEST_I2C2_RX` | `RM_CHXCFG_MUXID(87U)` | DMAMUX I2C2 RX request | \[691\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L691) |
| `DMA_REQUEST_I2C2_TX` | `RM_CHXCFG_MUXID(88U)` | — | \[692\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L692) |
| `DMA_REQUEST_DCI` | `RM_CHXCFG_MUXID(89U)` | DMAMUX DCI request | \[694\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L694) |
| `DMA_REQUEST_CAU_IN` | `RM_CHXCFG_MUXID(90U)` | DMAMUX CAU IN request | \[695\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L695) |
| `DMA_REQUEST_CAU_OUT` | `RM_CHXCFG_MUXID(91U)` | DMAMUX CAU OUT request | \[696\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L696) |
| `DMA_REQUEST_HAU_IN` | `RM_CHXCFG_MUXID(92U)` | DMAMUX HAU IN request | \[697\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L697) |
| `DMA_REQUEST_UART6_RX` | `RM_CHXCFG_MUXID(93U)` | DMAMUX UART6 RX request | \[699\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L699) |
| `DMA_REQUEST_UART6_TX` | `RM_CHXCFG_MUXID(94U)` | DMAMUX UART6 TX request | \[700\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L700) |
| `DMA_REQUEST_UART7_RX` | `RM_CHXCFG_MUXID(95U)` | DMAMUX UART7 RX request | \[701\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L701) |
| `DMA_REQUEST_UART7_TX` | `RM_CHXCFG_MUXID(96U)` | DMAMUX UART7 TX request | \[702\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L702) |
| `DMA_REQUEST_SPI3_RX` | `RM_CHXCFG_MUXID(97U)` | DMAMUX SPI3 RX request | \[703\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L703) |
| `DMA_REQUEST_SPI3_TX` | `RM_CHXCFG_MUXID(98U)` | DMAMUX SPI3 TX request | \[704\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L704) |
| `DMA_REQUEST_SPI4_RX` | `RM_CHXCFG_MUXID(99U)` | DMAMUX SPI4 RX request | \[705\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L705) |
| `DMA_REQUEST_SPI4_TX` | `RM_CHXCFG_MUXID(100U)` | DMAMUX SPI4 TX request | \[706\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L706) |
| `DMA_REQUEST_SAI0_B0` | `RM_CHXCFG_MUXID(101U)` | DMAMUX SAI0 B0 request | \[708\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L708) |
| `DMA_REQUEST_SAI0_B1` | `RM_CHXCFG_MUXID(102U)` | DMAMUX SAI0 B1 request | \[709\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L709) |
| `DMA_REQUEST_RSPDIF_DATA` | `RM_CHXCFG_MUXID(103U)` | DMAMUX RSPDIF DATA request | \[710\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L710) |
| `DMA_REQUEST_RSPDIF_CS` | `RM_CHXCFG_MUXID(104U)` | DMAMUX RSPDIF CS request | \[711\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L711) |
| `DMA_REQUEST_HPDF_FLT0` | `RM_CHXCFG_MUXID(105U)` | DMAMUX HPDF FLT0 request | \[713\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L713) |
| `DMA_REQUEST_HPDF_FLT1` | `RM_CHXCFG_MUXID(106U)` | DMAMUX HPDF FLT1 request | \[714\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L714) |
| `DMA_REQUEST_HPDF_FLT2` | `RM_CHXCFG_MUXID(107U)` | DMAMUX HPDF FLT2 request | \[715\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L715) |
| `DMA_REQUEST_HPDF_FLT3` | `RM_CHXCFG_MUXID(108U)` | DMAMUX HPDF FLT3 request | \[716\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L716) |
| `DMA_REQUEST_TIMER14_CH0` | `RM_CHXCFG_MUXID(109U)` | DMAMUX TIMER14 CH0 request | \[717\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L717) |
| `DMA_REQUEST_TIMER14_CH1` | `RM_CHXCFG_MUXID(110U)` | DMAMUX TIMER14 CH1 request | \[718\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L718) |
| `DMA_REQUEST_TIMER14_MCH0` | `RM_CHXCFG_MUXID(111U)` | DMAMUX TIMER14 MCH0 request | \[719\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L719) |
| `DMA_REQUEST_TIMER14_UP` | `RM_CHXCFG_MUXID(112U)` | DMAMUX TIMER14 UP request | \[720\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L720) |
| `DMA_REQUEST_TIMER14_TRG` | `RM_CHXCFG_MUXID(113U)` | DMAMUX TIMER14 TRG request | \[721\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L721) |
| `DMA_REQUEST_TIMER14_CMT` | `RM_CHXCFG_MUXID(114U)` | DMAMUX TIMER14 CMT request | \[722\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L722) |
| `DMA_REQUEST_TIMER15_CH0` | `RM_CHXCFG_MUXID(115U)` | DMAMUX TIMER15 CH0 request | \[723\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L723) |
| `DMA_REQUEST_TIMER15_MCH0` | `RM_CHXCFG_MUXID(116U)` | DMAMUX TIMER15 MCH0 request | \[724\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L724) |
| `DMA_REQUEST_TIMER15_UP` | `RM_CHXCFG_MUXID(118U)` | DMAMUX TIMER15 UP request | \[725\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L725) |
| `DMA_REQUEST_TIMER16_CH0` | `RM_CHXCFG_MUXID(119U)` | DMAMUX TIMER16 CH0 request | \[726\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L726) |
| `DMA_REQUEST_TIMER16_MCH0` | `RM_CHXCFG_MUXID(120U)` | DMAMUX TIMER16 MCH0 request | \[727\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L727) |
| `DMA_REQUEST_TIMER16_UP` | `RM_CHXCFG_MUXID(122U)` | DMAMUX TIMER16 TRG request | \[728\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L728) |
| `DMA_REQUEST_ADC2` | `RM_CHXCFG_MUXID(123U)` | DMAMUX ADC2 request | \[729\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L729) |
| `DMA_REQUEST_FAC_READ` | `RM_CHXCFG_MUXID(124U)` | DMAMUX FAC READ request | \[730\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L730) |
| `DMA_REQUEST_FAC_WRITE` | `RM_CHXCFG_MUXID(125U)` | DMAMUX FAC WRITE request | \[731\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L731) |
| `DMA_REQUEST_TMU_INPUT` | `RM_CHXCFG_MUXID(126U)` | DMAMUX TMU INPUT request | \[732\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L732) |
| `DMA_REQUEST_TMU_OUTPUT` | `RM_CHXCFG_MUXID(127U)` | DMAMUX TMU OUTPUT request | \[733\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L733) |
| `DMA_REQUEST_TIMER22_CH0` | `RM_CHXCFG_MUXID(128U)` | DMAMUX TIMER22 CH0 request | \[734\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L734) |
| `DMA_REQUEST_TIMER22_CH1` | `RM_CHXCFG_MUXID(129U)` | DMAMUX TIMER22 CH1 request | \[735\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L735) |
| `DMA_REQUEST_TIMER22_CH2` | `RM_CHXCFG_MUXID(130U)` | DMAMUX TIMER22 CH2 request | \[736\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L736) |
| `DMA_REQUEST_TIMER22_CH3` | `RM_CHXCFG_MUXID(131U)` | DMAMUX TIMER22 CH3 request | \[737\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L737) |
| `DMA_REQUEST_TIMER22_UP` | `RM_CHXCFG_MUXID(132U)` | DMAMUX TIMER22 UP request | \[738\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L738) |
| `DMA_REQUEST_TIMER22_TRG` | `RM_CHXCFG_MUXID(134U)` | DMAMUX TIMER22 TRG request | \[739\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L739) |
| `DMA_REQUEST_TIMER23_CH0` | `RM_CHXCFG_MUXID(135U)` | DMAMUX TIMER23 CH0 request | \[740\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L740) |
| `DMA_REQUEST_TIMER23_CH1` | `RM_CHXCFG_MUXID(136U)` | DMAMUX TIMER23 CH1 request | \[741\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L741) |
| `DMA_REQUEST_TIMER23_CH2` | `RM_CHXCFG_MUXID(137U)` | DMAMUX TIMER23 CH2 request | \[742\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L742) |
| `DMA_REQUEST_TIMER23_CH3` | `RM_CHXCFG_MUXID(138U)` | DMAMUX TIMER23 CH3 request | \[743\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L743) |
| `DMA_REQUEST_TIMER23_UP` | `RM_CHXCFG_MUXID(139U)` | DMAMUX TIMER23 UP request | \[744\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L744) |
| `DMA_REQUEST_TIMER23_TRG` | `RM_CHXCFG_MUXID(141U)` | DMAMUX TIMER23 TRG request | \[745\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L745) |
| `DMA_REQUEST_TIMER30_CH0` | `RM_CHXCFG_MUXID(142U)` | DMAMUX TIMER30 CH0 request | \[747\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L747) |
| `DMA_REQUEST_TIMER30_CH1` | `RM_CHXCFG_MUXID(143U)` | DMAMUX TIMER30 CH1 request | \[748\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L748) |
| `DMA_REQUEST_TIMER30_CH2` | `RM_CHXCFG_MUXID(144U)` | DMAMUX TIMER30 CH2 request | \[749\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L749) |
| `DMA_REQUEST_TIMER30_CH3` | `RM_CHXCFG_MUXID(145U)` | DMAMUX TIMER30 CH3 request | \[750\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L750) |
| `DMA_REQUEST_TIMER30_UP` | `RM_CHXCFG_MUXID(146U)` | DMAMUX TIMER30 UP request | \[751\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L751) |
| `DMA_REQUEST_TIMER30_TRG` | `RM_CHXCFG_MUXID(148U)` | DMAMUX TIMER30 TRG request | \[752\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L752) |
| `DMA_REQUEST_TIMER31_CH0` | `RM_CHXCFG_MUXID(149U)` | DMAMUX TIMER31 CH0 request | \[753\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L753) |
| `DMA_REQUEST_TIMER31_CH1` | `RM_CHXCFG_MUXID(150U)` | DMAMUX TIMER31 CH1 request | \[754\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L754) |
| `DMA_REQUEST_TIMER31_CH2` | `RM_CHXCFG_MUXID(151U)` | DMAMUX TIMER31 CH2 request | \[755\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L755) |
| `DMA_REQUEST_TIMER31_CH3` | `RM_CHXCFG_MUXID(152U)` | DMAMUX TIMER31 CH3 request | \[756\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L756) |
| `DMA_REQUEST_TIMER31_UP` | `RM_CHXCFG_MUXID(154U)` | DMAMUX TIMER31 UP request | \[757\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L757) |
| `DMA_REQUEST_TIMER31_TRG` | `RM_CHXCFG_MUXID(155U)` | DMAMUX TIMER31 TRG request | \[758\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L758) |
| `DMA_REQUEST_TIMER40_CH0` | `RM_CHXCFG_MUXID(156U)` | DMAMUX TIMER40 CH0 request | \[760\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L760) |
| `DMA_REQUEST_TIMER40_MCH0` | `RM_CHXCFG_MUXID(157U)` | DMAMUX TIMER40 MCH0 request | \[761\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L761) |
| `DMA_REQUEST_TIMER40_CMT` | `RM_CHXCFG_MUXID(158U)` | DMAMUX TIMER40 CMT request | \[762\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L762) |
| `DMA_REQUEST_TIMER40_UP` | `RM_CHXCFG_MUXID(159U)` | DMAMUX TIMER40 UP request | \[763\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L763) |
| `DMA_REQUEST_TIMER41_CH0` | `RM_CHXCFG_MUXID(160U)` | DMAMUX TIMER41 CH0 request | \[764\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L764) |
| `DMA_REQUEST_TIMER41_MCH0` | `RM_CHXCFG_MUXID(161U)` | DMAMUX TIMER41 MCH0 request | \[765\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L765) |
| `DMA_REQUEST_TIMER41_CMT` | `RM_CHXCFG_MUXID(162U)` | DMAMUX TIMER41 CMT request | \[766\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L766) |
| `DMA_REQUEST_TIMER41_UP` | `RM_CHXCFG_MUXID(163U)` | DMAMUX TIMER41 UP request | \[767\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L767) |
| `DMA_REQUEST_TIMER42_CH0` | `RM_CHXCFG_MUXID(164U)` | DMAMUX TIMER42 CH0 request | \[768\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L768) |
| `DMA_REQUEST_TIMER42_MCH0` | `RM_CHXCFG_MUXID(165U)` | DMAMUX TIMER42 MCH0 request | \[769\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L769) |
| `DMA_REQUEST_TIMER42_CMT` | `RM_CHXCFG_MUXID(166U)` | DMAMUX TIMER42 CMT request | \[770\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L770) |
| `DMA_REQUEST_TIMER42_UP` | `RM_CHXCFG_MUXID(167U)` | DMAMUX TIMER42 UP request | \[771\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L771) |
| `DMA_REQUEST_TIMER43_CH0` | `RM_CHXCFG_MUXID(168U)` | DMAMUX TIMER43 CH0 request | \[772\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L772) |
| `DMA_REQUEST_TIMER43_MCH0` | `RM_CHXCFG_MUXID(169U)` | DMAMUX TIMER43 MCH0 request | \[773\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L773) |
| `DMA_REQUEST_TIMER43_CMT` | `RM_CHXCFG_MUXID(170U)` | DMAMUX TIMER43 CMT request | \[774\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L774) |
| `DMA_REQUEST_TIMER43_UP` | `RM_CHXCFG_MUXID(171U)` | DMAMUX TIMER43 UP request | \[775\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L775) |
| `DMA_REQUEST_TIMER44_CH0` | `RM_CHXCFG_MUXID(172U)` | DMAMUX TIMER44 CH0 request | \[776\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L776) |
| `DMA_REQUEST_TIMER44_MCH0` | `RM_CHXCFG_MUXID(173U)` | DMAMUX TIMER44 MCH0 request | \[777\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L777) |
| `DMA_REQUEST_TIMER44_CMT` | `RM_CHXCFG_MUXID(174U)` | DMAMUX TIMER44 CMT request | \[778\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L778) |
| `DMA_REQUEST_TIMER44_UP` | `RM_CHXCFG_MUXID(175U)` | DMAMUX TIMER44 UP request | \[779\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L779) |
| `DMA_REQUEST_TIMER50_UP` | `RM_CHXCFG_MUXID(176U)` | DMAMUX TIMER50 UP request | \[780\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L780) |
| `DMA_REQUEST_TIMER51_UP` | `RM_CHXCFG_MUXID(177U)` | DMAMUX TIMER51 UP request | \[781\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L781) |
| `DMA_REQUEST_SAI1_B0` | `RM_CHXCFG_MUXID(178U)` | DMAMUX SAI1 B0 request | \[783\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L783) |
| `DMA_REQUEST_SAI1_B1` | `RM_CHXCFG_MUXID(179U)` | DMAMUX SAI1 B1 request | \[784\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L784) |
| `DMA_REQUEST_SAI2_B0` | `RM_CHXCFG_MUXID(180U)` | DMAMUX SAI2 B0 request | \[785\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L785) |
| `DMA_REQUEST_SAI2_B1` | `RM_CHXCFG_MUXID(181U)` | DMAMUX SAI2 B1 request | \[786\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L786) |
| `DMA_REQUEST_SPI5_RX` | `RM_CHXCFG_MUXID(182U)` | DMAMUX SPI5 RX request | \[788\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L788) |
| `DMA_REQUEST_SPI5_TX` | `RM_CHXCFG_MUXID(183U)` | DMAMUX SPI5 TX request | \[789\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L789) |
| `DMA_REQUEST_I2C3_RX` | `RM_CHXCFG_MUXID(184U)` | DMAMUX I2C3 RX request | \[790\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L790) |
| `DMA_REQUEST_I2C3_TX` | `RM_CHXCFG_MUXID(185U)` | DMAMUX I2C3 TX request | \[791\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L791) |
| `DMA_REQUEST_CAN0` | `RM_CHXCFG_MUXID(186U)` | DMAMUX CAN0 request | \[792\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L792) |
| `DMA_REQUEST_CAN1` | `RM_CHXCFG_MUXID(187U)` | DMAMUX CAN1 request | \[793\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L793) |
| `DMA_REQUEST_CAN2` | `RM_CHXCFG_MUXID(188U)` | DMAMUX CAN2 request | \[794\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L794) |
| `DMA_REQUEST_TIMER40_CH1` | `RM_CHXCFG_MUXID(189U)` | DMAMUX TIMER40 CH1 request | \[795\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L795) |
| `DMA_REQUEST_TIMER40_TRG` | `RM_CHXCFG_MUXID(190U)` | DMAMUX TIMER40 TRG request | \[796\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L796) |
| `DMA_REQUEST_TIMER41_CH1` | `RM_CHXCFG_MUXID(191U)` | DMAMUX TIMER41 CH1 request | \[797\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L797) |
| `DMA_REQUEST_TIMER41_TRG` | `RM_CHXCFG_MUXID(192U)` | DMAMUX TIMER41 TRG request | \[798\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L798) |
| `DMA_REQUEST_TIMER42_CH1` | `RM_CHXCFG_MUXID(193U)` | DMAMUX TIMER42 CH1 request | \[799\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L799) |
| `DMA_REQUEST_TIMER42_TRG` | `RM_CHXCFG_MUXID(194U)` | DMAMUX TIMER42 TRG request | \[800\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L800) |
| `DMA_REQUEST_TIMER43_CH1` | `RM_CHXCFG_MUXID(195U)` | DMAMUX TIMER43 CH1 request | \[801\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L801) |
| `DMA_REQUEST_TIMER43_TRG` | `RM_CHXCFG_MUXID(196U)` | DMAMUX TIMER43 TRG request | \[802\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L802) |
| `DMA_REQUEST_TIMER44_CH1` | `RM_CHXCFG_MUXID(197U)` | DMAMUX TIMER44 CH1 request | \[803\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L803) |
| `DMA_REQUEST_TIMER44_TRG` | `RM_CHXCFG_MUXID(198U)` | DMAMUX TIMER44 TRG request | \[804\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L804) |
| `RG_CHXCFG_TID(regval)` | `(BITS(0,5) & ((uint32_t)(regval) << 0U))` | trigger input identification | \[807\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L807) |
| `DMAMUX_TRIGGER_EVT0_OUT` | `RG_CHXCFG_TID(0U)` | trigger input is Evt0_out | \[808\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L808) |
| `DMAMUX_TRIGGER_EVT1_OUT` | `RG_CHXCFG_TID(1U)` | trigger input is Evt1_out | \[809\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L809) |
| `DMAMUX_TRIGGER_EVT2_OUT` | `RG_CHXCFG_TID(2U)` | trigger input is Evt2_out | \[810\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L810) |
| `DMAMUX_TRIGGER_EVT3_OUT` | `RG_CHXCFG_TID(3U)` | trigger input is Evt3_out | \[811\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L811) |
| `DMAMUX_TRIGGER_EVT4_OUT` | `RG_CHXCFG_TID(4U)` | trigger input is Evt4_out | \[812\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L812) |
| `DMAMUX_TRIGGER_EVT5_OUT` | `RG_CHXCFG_TID(5U)` | trigger input is Evt5_out | \[813\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L813) |
| `DMAMUX_TRIGGER_EVT6_OUT` | `RG_CHXCFG_TID(6U)` | trigger input is Evt6_out | \[814\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L814) |
| `DMAMUX_TRIGGER_EXTI0` | `RG_CHXCFG_TID(7U)` | trigger input is EXTI0 | \[815\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L815) |
| `DMAMUX_TRIGGER_EXTI1` | `RG_CHXCFG_TID(8U)` | trigger input is EXTI1 | \[816\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L816) |
| `DMAMUX_TRIGGER_EXTI2` | `RG_CHXCFG_TID(9U)` | trigger input is EXTI2 | \[817\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L817) |
| `DMAMUX_TRIGGER_EXTI3` | `RG_CHXCFG_TID(10U)` | trigger input is EXTI3 | \[818\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L818) |
| `DMAMUX_TRIGGER_EXTI4` | `RG_CHXCFG_TID(11U)` | trigger input is EXTI4 | \[819\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L819) |
| `DMAMUX_TRIGGER_EXTI5` | `RG_CHXCFG_TID(12U)` | trigger input is EXTI5 | \[820\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L820) |
| `DMAMUX_TRIGGER_EXTI6` | `RG_CHXCFG_TID(13U)` | trigger input is EXTI6 | \[821\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L821) |
| `DMAMUX_TRIGGER_EXTI7` | `RG_CHXCFG_TID(14U)` | trigger input is EXTI7 | \[822\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L822) |
| `DMAMUX_TRIGGER_EXTI8` | `RG_CHXCFG_TID(15U)` | trigger input is EXTI8 | \[823\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L823) |
| `DMAMUX_TRIGGER_EXTI9` | `RG_CHXCFG_TID(16U)` | trigger input is EXTI9 | \[824\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L824) |
| `DMAMUX_TRIGGER_EXTI10` | `RG_CHXCFG_TID(17U)` | trigger input is EXTI10 | \[825\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L825) |
| `DMAMUX_TRIGGER_EXTI11` | `RG_CHXCFG_TID(18U)` | trigger input is EXTI11 | \[826\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L826) |
| `DMAMUX_TRIGGER_EXTI12` | `RG_CHXCFG_TID(19U)` | trigger input is EXTI12 | \[827\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L827) |
| `DMAMUX_TRIGGER_EXTI13` | `RG_CHXCFG_TID(20U)` | trigger input is EXTI13 | \[828\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L828) |
| `DMAMUX_TRIGGER_EXTI14` | `RG_CHXCFG_TID(21U)` | trigger input is EXTI14 | \[829\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L829) |
| `DMAMUX_TRIGGER_EXTI15` | `RG_CHXCFG_TID(22U)` | trigger input is EXTI15 | \[830\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L830) |
| `DMAMUX_TRIGGER_RTC_WAKEUP` | `RG_CHXCFG_TID(23U)` | trigger input is wakeup | \[831\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L831) |
| `DMAMUX_TRIGGER_CMP0_OUTPUT` | `RG_CHXCFG_TID(24U)` | trigger input is CMP0 output | \[832\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L832) |
| `DMAMUX_TRIGGER_CMP1_OUTPUT` | `RG_CHXCFG_TID(25U)` | trigger input is CMP1 output | \[833\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L833) |
| `DMAMUX_TRIGGER_I2C0_WAKEUP` | `RG_CHXCFG_TID(26U)` | trigger input is I2C0 wakeup | \[834\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L834) |
| `DMAMUX_TRIGGER_I2C1_WAKEUP` | `RG_CHXCFG_TID(27U)` | trigger input is I2C1 wakeup | \[835\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L835) |
| `DMAMUX_TRIGGER_I2C2_WAKEUP` | `RG_CHXCFG_TID(28U)` | trigger input is I2C2 wakeup | \[836\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L836) |
| `DMAMUX_TRIGGER_I2C3_WAKEUP` | `RG_CHXCFG_TID(29U)` | trigger input is I2C3 wakeup | \[837\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L837) |
| `DMAMUX_TRIGGER_I2C0_INT_EVENT` | `RG_CHXCFG_TID(30U)` | trigger input is I2C0 interrupt event | \[838\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L838) |
| `DMAMUX_TRIGGER_I2C1_INT_EVENT` | `RG_CHXCFG_TID(31U)` | trigger input is I2C1 interrupt event | \[839\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L839) |
| `DMAMUX_TRIGGER_I2C2_INT_EVENT` | `RG_CHXCFG_TID(32U)` | trigger input is I2C2 interrupt event | \[840\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L840) |
| `DMAMUX_TRIGGER_I2C3_INT_EVENT` | `RG_CHXCFG_TID(33U)` | trigger input is I2C3 interrupt event | \[841\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L841) |
| `DMAMUX_TRIGGER_ADC2_INT` | `RG_CHXCFG_TID(34U)` | trigger input is ADC2 interrupt | \[842\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L842) |
| `RG_CHXCFG_RGTP(regval)` | `(BITS(17,18) & ((uint32_t)(regval) << 17U))` | DMA request generator trigger polarity | \[845\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L845) |
| `DMAMUX_GEN_NO_EVENT` | `RG_CHXCFG_RGTP(0U)` | no event detection | \[846\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L846) |
| `DMAMUX_GEN_RISING` | `RG_CHXCFG_RGTP(1U)` | rising edge | \[847\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L847) |
| `DMAMUX_GEN_FALLING` | `RG_CHXCFG_RGTP(2U)` | falling edge | \[848\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L848) |
| `DMAMUX_GEN_RISING_FALLING` | `RG_CHXCFG_RGTP(3U)` | rising and falling edges | \[849\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L849) |
| `RG_CHXCFG_NBRG(regval)` | `(BITS(19,23) & ((uint32_t)(regval) << 19U))` | number of DMA requests to be generated | \[852\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L852) |
| `RM_CHXCFG_SYNCID(regval)` | `(BITS(24,28) & ((uint32_t)(regval) << 24U))` | synchronization input identification | \[855\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L855) |
| `DMAMUX_SYNC_EVT0_OUT` | `RM_CHXCFG_SYNCID(0U)` | synchronization input is Evt0_out | \[856\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L856) |
| `DMAMUX_SYNC_EVT1_OUT` | `RM_CHXCFG_SYNCID(1U)` | synchronization input is Evt1_out | \[857\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L857) |
| `DMAMUX_SYNC_EVT2_OUT` | `RM_CHXCFG_SYNCID(2U)` | synchronization input is Evt2_out | \[858\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L858) |
| `DMAMUX_SYNC_EVT3_OUT` | `RM_CHXCFG_SYNCID(3U)` | synchronization input is Evt3_out | \[859\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L859) |
| `DMAMUX_SYNC_EVT4_OUT` | `RM_CHXCFG_SYNCID(4U)` | synchronization input is Evt4_out | \[860\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L860) |
| `DMAMUX_SYNC_EVT5_OUT` | `RM_CHXCFG_SYNCID(5U)` | synchronization input is Evt5_out | \[861\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L861) |
| `DMAMUX_SYNC_EVT6_OUT` | `RM_CHXCFG_SYNCID(6U)` | synchronization input is Evt6_out | \[862\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L862) |
| `DMAMUX_SYNC_EXTI0` | `RM_CHXCFG_SYNCID(7U)` | synchronization input is EXTI0 | \[863\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L863) |
| `DMAMUX_SYNC_EXTI1` | `RM_CHXCFG_SYNCID(8U)` | synchronization input is EXTI1 | \[864\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L864) |
| `DMAMUX_SYNC_EXTI2` | `RM_CHXCFG_SYNCID(9U)` | synchronization input is EXTI2 | \[865\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L865) |
| `DMAMUX_SYNC_EXTI3` | `RM_CHXCFG_SYNCID(10U)` | synchronization input is EXTI3 | \[866\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L866) |
| `DMAMUX_SYNC_EXTI4` | `RM_CHXCFG_SYNCID(11U)` | synchronization input is EXTI4 | \[867\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L867) |
| `DMAMUX_SYNC_EXTI5` | `RM_CHXCFG_SYNCID(12U)` | synchronization input is EXTI5 | \[868\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L868) |
| `DMAMUX_SYNC_EXTI6` | `RM_CHXCFG_SYNCID(13U)` | synchronization input is EXTI6 | \[869\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L869) |
| `DMAMUX_SYNC_EXTI7` | `RM_CHXCFG_SYNCID(14U)` | synchronization input is EXTI7 | \[870\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L870) |
| `DMAMUX_SYNC_EXTI8` | `RM_CHXCFG_SYNCID(15U)` | synchronization input is EXTI8 | \[871\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L871) |
| `DMAMUX_SYNC_EXTI9` | `RM_CHXCFG_SYNCID(16U)` | synchronization input is EXTI9 | \[872\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L872) |
| `DMAMUX_SYNC_EXTI10` | `RM_CHXCFG_SYNCID(17U)` | synchronization input is EXTI10 | \[873\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L873) |
| `DMAMUX_SYNC_EXTI11` | `RM_CHXCFG_SYNCID(18U)` | synchronization input is EXTI11 | \[874\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L874) |
| `DMAMUX_SYNC_EXTI12` | `RM_CHXCFG_SYNCID(19U)` | synchronization input is EXTI12 | \[875\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L875) |
| `DMAMUX_SYNC_EXTI13` | `RM_CHXCFG_SYNCID(20U)` | synchronization input is EXTI13 | \[876\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L876) |
| `DMAMUX_SYNC_EXTI14` | `RM_CHXCFG_SYNCID(21U)` | synchronization input is EXTI14 | \[877\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L877) |
| `DMAMUX_SYNC_EXTI15` | `RM_CHXCFG_SYNCID(22U)` | synchronization input is EXTI15 | \[878\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L878) |
| `DMAMUX_SYNC_RTC_WAKEUP` | `RM_CHXCFG_SYNCID(23U)` | synchronization input is RTC wakeup | \[879\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L879) |
| `DMAMUX_SYNC_CMP0_OUTPUT` | `RM_CHXCFG_SYNCID(24U)` | synchronization input is CMP0 output | \[880\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L880) |
| `DMAMUX_SYNC_I2C0_WAKEUP` | `RM_CHXCFG_SYNCID(25U)` | synchronization input is I2C0 wakeup | \[881\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L881) |
| `DMAMUX_SYNC_I2C1_WAKEUP` | `RM_CHXCFG_SYNCID(26U)` | synchronization input is I2C1 wakeup | \[882\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L882) |
| `DMAMUX_SYNC_I2C2_WAKEUP` | `RM_CHXCFG_SYNCID(27U)` | synchronization input is I2C2 wakeup | \[883\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L883) |
| `DMAMUX_SYNC_I2C3_WAKEUP` | `RM_CHXCFG_SYNCID(28U)` | synchronization input is I2C3 wakeup | \[884\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L884) |
| `RM_CHXCFG_SYNCP(regval)` | `(BITS(17,18) & ((uint32_t)(regval) << 17U))` | synchronization input polarity | \[887\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L887) |
| `DMAMUX_SYNC_NO_EVENT` | `RM_CHXCFG_SYNCP(0U)` | no event detection | \[888\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L888) |
| `DMAMUX_SYNC_RISING` | `RM_CHXCFG_SYNCP(1U)` | rising edge | \[889\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L889) |
| `DMAMUX_SYNC_FALLING` | `RM_CHXCFG_SYNCP(2U)` | falling edge | \[890\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L890) |
| `DMAMUX_SYNC_RISING_FALLING` | `RM_CHXCFG_SYNCP(3U)` | rising and falling edges | \[891\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L891) |
| `RM_CHXCFG_NBR(regval)` | `(BITS(19,23) & ((uint32_t)(regval) << 19U))` | number of DMA requests to forward | \[894\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L894) |
| `NOT_DMA_PERIPH(periph)` | `((DMA0 != (periph)) && (DMA1 != (periph)))` | — | \[899\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L899) |
| `DMA_REQUEST_HIGH` | `DMA_REQUEST_TIMER44_TRG` | — | \[902\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L902) |
| `NOT_DMA_REQUEST(request)` | `((DMA_REQUEST_HIGH < (request)) \|\| (RM_CHXCFG_MUXID(28U) == (request)) \|\| (RM_CHXCFG_MUXID(34U) == (request)) \|\| (RM_CHXCFG_MUXID(40U) == (request)) \|\| (RM_CHXCFG_MUXID(...` | — | \[904\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L904) |
| `NOT_DMA_REQUEST(request)` | `((DMA_REQUEST_HIGH < (request)) \|\| (RM_CHXCFG_MUXID(28U) == (request)) \|\| (RM_CHXCFG_MUXID(34U) == (request)) \|\| (RM_CHXCFG_MUXID(40U) == (request)) \|\| (RM_CHXCFG_MUXID(...` | — | \[917\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L917) |
| `NOT_DMA_PERIPH_INCREASE(periph_inc)` | `((DMA_PERIPH_INCREASE_ENABLE != (periph_inc)) && (DMA_PERIPH_INCREASE_DISABLE != (periph_inc)) && (DMA_PERIPH_INCREASE_FIX != (periph_inc)))` | — | \[924\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L924) |
| `NOT_DMA_MEMORY_INCREASE(memory_inc)` | `((DMA_MEMORY_INCREASE_ENABLE != (memory_inc)) && (DMA_MEMORY_INCREASE_DISABLE != (memory_inc)))` | — | \[928\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L928) |
| `NOT_DMA_PERIPH_MEMORY_WIDTH(periph_memory_width)` | `((DMA_PERIPH_WIDTH_8BIT != (periph_memory_width)) && (DMA_PERIPH_WIDTH_16BIT != (periph_memory_width)) && (DMA_PERIPH_WIDTH_32BIT != (periph_memory_width)))` | — | \[931\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L931) |
| `NOT_DMA_CIRCULAR_MODE(circular_mode)` | `((DMA_CIRCULAR_MODE_ENABLE != (circular_mode)) && (DMA_CIRCULAR_MODE_DISABLE != (circular_mode)))` | — | \[935\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L935) |
| `NOT_DMA_TRANSFER_DIRECTION(direction)` | `((DMA_PERIPH_TO_MEMORY != (direction)) && (DMA_MEMORY_TO_PERIPH != (direction)) && (DMA_MEMORY_TO_MEMORY != (direction)))` | — | \[938\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L938) |
| `DMA_NUMBER_HIGH` | `(65535U)` | — | \[942\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L942) |
| `NOT_DMA_NUMBER(number)` | `(DMA_NUMBER_HIGH < (number))` | — | \[943\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L943) |
| `NOT_DMA_PERIPH_WIDTH(periph_width)` | `((DMA_PERIPH_WIDTH_8BIT != (periph_width)) && (DMA_PERIPH_WIDTH_16BIT != (periph_width)) && (DMA_PERIPH_WIDTH_32BIT != (periph_width)))` | — | \[946\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L946) |
| `NOT_DMA_MEMORY_WIDTH(memory_width)` | `((DMA_MEMORY_WIDTH_8BIT != (memory_width)) && (DMA_MEMORY_WIDTH_16BIT != (memory_width)) && (DMA_MEMORY_WIDTH_32BIT != (memory_width)))` | — | \[950\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L950) |
| `NOT_DMA_MEMORY_FLAG(memory_flag)` | `((DMA_MEMORY_0 != (memory_flag)) && (DMA_MEMORY_1 != (memory_flag)))` | — | \[954\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L954) |
| `DMAMUX_SYNC_ID_HIGH` | `DMAMUX_SYNC_I2C3_WAKEUP` | — | \[957\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L957) |
| `DMAMUX_SYNC_ID_LOW_ONE` | `DMAMUX_SYNC_EVT1_OUT` | — | \[958\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L958) |
| `DMAMUX_SYNC_ID_LOW_ZERO` | `DMAMUX_SYNC_EVT0_OUT` | — | \[959\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L959) |
| `NOT_DMAMUX_SYNC_ID(sync_id)` | `(((DMAMUX_SYNC_ID_LOW_ONE > (sync_id)) && (DMAMUX_SYNC_EVT0_OUT != (sync_id))) \|\| (DMAMUX_SYNC_ID_HIGH < (sync_id)))` | — | \[960\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L960) |
| `DMAMUX_REQUEST_NUMBER_LOW` | `(1U)` | — | \[964\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L964) |
| `DMAMUX_REQUEST_NUMBER_HIGH` | `(32U)` | — | \[965\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L965) |
| `NOT_DMAMUX_REQUEST_NUMBER(request_number)` | `((DMAMUX_REQUEST_NUMBER_LOW > (request_number)) \|\| (DMAMUX_REQUEST_NUMBER_HIGH < (request_number)))` | — | \[966\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L966) |
| `DMAMUX_TRIGGER_ID_HIGH` | `DMAMUX_TRIGGER_ADC2_INT` | — | \[969\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L969) |
| `NOT_DMAMUX_TRIGGER_ID(trigger_id)` | `(DMAMUX_TRIGGER_ID_HIGH < (trigger_id))` | — | \[970\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dma.h#L970) |

## 类型定义

共 10 个 typedef 声明。

### 295 行

```c
typedef struct {
    uint32_t request;                                                                                                  /*!< channel input identification */
    uint32_t periph_addr;                                                                                              /*!< peripheral base address */
    uint32_t periph_width;                                                                                             /*!< transfer data size of peripheral */
    uint32_t periph_inc;                                                                                               /*!< peripheral increasing mode */
    uint32_t memory0_addr;                                                                                             /*!< memory 0 base address */
    uint32_t memory_width;                                                                                             /*!< transfer data size of memory */
    uint32_t memory_inc;                                                                                               /*!< memory increasing mode */
    uint32_t memory_burst_width;                                                                                       /*!< memory burst width */
    uint32_t periph_burst_width;                                                                                       /*!< periph burst width */
    uint32_t critical_value;                                                                                           /*!< FIFO critical */
    uint32_t circular_mode;                                                                                            /*!< DMA circular mode */
    uint32_t direction;                                                                                                /*!< channel data transfer direction */
    uint32_t number;                                                                                                   /*!< channel transfer number */
    uint32_t priority;                                                                                                 /*!< channel priority level */
} dma_multi_data_parameter_struct;
```

### 313 行

```c
typedef struct {
    uint32_t request;                                                                                                  /*!< channel input identification */
    uint32_t periph_addr;                                                                                              /*!< peripheral base address */
    uint32_t periph_inc;                                                                                               /*!< peripheral increasing mode */
    uint32_t memory0_addr;                                                                                             /*!< memory 0 base address */
    uint32_t memory_inc;                                                                                               /*!< memory increasing mode */
    uint32_t periph_memory_width;                                                                                      /*!< transfer data size of peripheral */
    uint32_t circular_mode;                                                                                            /*!< DMA circular mode */
    uint32_t direction;                                                                                                /*!< channel data transfer direction */
    uint32_t number;                                                                                                   /*!< channel transfer number */
    uint32_t priority;                                                                                                 /*!< channel priority level */
} dma_single_data_parameter_struct;
```

### 327 行

```c
typedef struct {
    uint32_t sync_id;                                                                                                  /*!< synchronization input identification */
    uint32_t sync_polarity;                                                                                            /*!< synchronization input polarity */
    uint32_t request_number;                                                                                           /*!< number of DMA requests to forward */
} dmamux_sync_parameter_struct;
```

### 334 行

```c
typedef struct {
    uint32_t trigger_id;                                                                                               /*!< trigger input identification */
    uint32_t trigger_polarity;                                                                                         /*!< DMAMUX request generator trigger polarity */
    uint32_t request_number;                                                                                           /*!< number of DMA requests to be generated */
} dmamux_gen_parameter_struct;
```

### 341 行

```c
typedef enum {
    DMA_CH0 = 0U,                                                                                                      /*!< DMA Channel 0 */
    DMA_CH1,                                                                                                           /*!< DMA Channel 1 */
    DMA_CH2,                                                                                                           /*!< DMA Channel 2 */
    DMA_CH3,                                                                                                           /*!< DMA Channel 3 */
    DMA_CH4,                                                                                                           /*!< DMA Channel 4 */
    DMA_CH5,                                                                                                           /*!< DMA Channel 5 */
    DMA_CH6,                                                                                                           /*!< DMA Channel 6 */
    DMA_CH7                                                                                                            /*!< DMA Channel 7 */
} dma_channel_enum;
```

### 353 行

```c
typedef enum {
    DMAMUX_MUXCH0 = 0U,                                                                                                /*!< DMAMUX request multiplexer Channel0 */
    DMAMUX_MUXCH1,                                                                                                     /*!< DMAMUX request multiplexer Channel1 */
    DMAMUX_MUXCH2,                                                                                                     /*!< DMAMUX request multiplexer Channel2 */
    DMAMUX_MUXCH3,                                                                                                     /*!< DMAMUX request multiplexer Channel3 */
    DMAMUX_MUXCH4,                                                                                                     /*!< DMAMUX request multiplexer Channel4 */
    DMAMUX_MUXCH5,                                                                                                     /*!< DMAMUX request multiplexer Channel5 */
    DMAMUX_MUXCH6,                                                                                                     /*!< DMAMUX request multiplexer Channel6 */
    DMAMUX_MUXCH7,                                                                                                     /*!< DMAMUX request multiplexer Channel7 */
    DMAMUX_MUXCH8,                                                                                                     /*!< DMAMUX request multiplexer Channel8 */
    DMAMUX_MUXCH9,                                                                                                     /*!< DMAMUX request multiplexer Channel9 */
    DMAMUX_MUXCH10,                                                                                                    /*!< DMAMUX request multiplexer Channel10 */
    DMAMUX_MUXCH11,                                                                                                    /*!< DMAMUX request multiplexer Channel11 */
    DMAMUX_MUXCH12,                                                                                                    /*!< DMAMUX request multiplexer Channel12 */
    DMAMUX_MUXCH13,                                                                                                    /*!< DMAMUX request multiplexer Channel13 */
    DMAMUX_MUXCH14,                                                                                                    /*!< DMAMUX request multiplexer Channel14 */
    DMAMUX_MUXCH15                                                                                                     /*!< DMAMUX request multiplexer Channel15 */
} dmamux_multiplexer_channel_enum;
```

### 373 行

```c
typedef enum {
    DMAMUX_GENCH0 = 0U,                                                                                                /*!< DMAMUX request generator Channel0 */
    DMAMUX_GENCH1,                                                                                                     /*!< DMAMUX request generator Channel1 */
    DMAMUX_GENCH2,                                                                                                     /*!< DMAMUX request generator Channel2 */
    DMAMUX_GENCH3,                                                                                                     /*!< DMAMUX request generator Channel3 */
    DMAMUX_GENCH4,                                                                                                     /*!< DMAMUX request generator Channel4 */
    DMAMUX_GENCH5,                                                                                                     /*!< DMAMUX request generator Channel5 */
    DMAMUX_GENCH6,                                                                                                     /*!< DMAMUX request generator Channel6 */
    DMAMUX_GENCH7                                                                                                      /*!< DMAMUX request generator Channel7 */
} dmamux_generator_channel_enum;
```

### 385 行

```c
typedef enum {
    /* interrupts in CHxCFG register */
    DMAMUX_INT_MUXCH0_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH0CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 0 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH1_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH1CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 1 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH2_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH2CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 2 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH3_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH3CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 3 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH4_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH4CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 4 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH5_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH5CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 5 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH6_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH6CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 6 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH7_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH7CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 0 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH8_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH8CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 1 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH9_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH9CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request multiplexer channel 2 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH10_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH10CFG_REG_OFFSET, 8U),                                       /*!< DMAMUX request multiplexer channel 3 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH11_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH11CFG_REG_OFFSET, 8U),                                       /*!< DMAMUX request multiplexer channel 4 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH12_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH12CFG_REG_OFFSET, 8U),                                       /*!< DMAMUX request multiplexer channel 5 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH13_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH13CFG_REG_OFFSET, 8U),                                       /*!< DMAMUX request multiplexer channel 6 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH14_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH14CFG_REG_OFFSET, 8U),                                       /*!< DMAMUX request multiplexer channel 5 synchronization overrun interrupt */
    DMAMUX_INT_MUXCH15_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_CH15CFG_REG_OFFSET, 8U),                                       /*!< DMAMUX request multiplexer channel 6 synchronization overrun interrupt */
    DMAMUX_INT_GENCH0_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH0CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 0 trigger overrun interrupt */
    DMAMUX_INT_GENCH1_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH1CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 1 trigger overrun interrupt */
    DMAMUX_INT_GENCH2_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH2CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 2 trigger overrun interrupt */
    DMAMUX_INT_GENCH3_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH3CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 3 trigger overrun interrupt */
    DMAMUX_INT_GENCH4_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH4CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 4 trigger overrun interrupt */
    DMAMUX_INT_GENCH5_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH5CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 5 trigger overrun interrupt */
    DMAMUX_INT_GENCH6_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH6CFG_REG_OFFSET, 8U),                                        /*!< DMAMUX request generator channel 6 trigger overrun interrupt */
    DMAMUX_INT_GENCH7_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_CH7CFG_REG_OFFSET, 8U)                                         /*!< DMAMUX request generator channel 7 trigger overrun interrupt */
} dmamux_interrupt_enum;
```

### 414 行

```c
typedef enum {
    /* flags in INTF register */
    DMAMUX_FLAG_MUXCH0_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 0U),                                         /*!< DMAMUX request multiplexer channel 0 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH1_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 1U),                                         /*!< DMAMUX request multiplexer channel 1 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH2_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 2U),                                         /*!< DMAMUX request multiplexer channel 2 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH3_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 3U),                                         /*!< DMAMUX request multiplexer channel 3 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH4_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 4U),                                         /*!< DMAMUX request multiplexer channel 4 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH5_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 5U),                                         /*!< DMAMUX request multiplexer channel 5 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH6_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 6U),                                         /*!< DMAMUX request multiplexer channel 6 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH7_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 7U),                                         /*!< DMAMUX request multiplexer channel 7 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH8_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 8U),                                         /*!< DMAMUX request multiplexer channel 8 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH9_SO  = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 9U),                                         /*!< DMAMUX request multiplexer channel 9 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH10_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 10U),                                        /*!< DMAMUX request multiplexer channel 10 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH11_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 11U),                                        /*!< DMAMUX request multiplexer channel 11 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH12_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 12U),                                        /*!< DMAMUX request multiplexer channel 12 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH13_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 13U),                                        /*!< DMAMUX request multiplexer channel 13 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH14_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 14U),                                        /*!< DMAMUX request multiplexer channel 14 synchronization overrun flag */
    DMAMUX_FLAG_MUXCH15_SO = DMAMUX_REGIDX_BIT(DMAMUX_RM_INTF_REG_OFFSET, 15U),                                        /*!< DMAMUX request multiplexer channel 15 synchronization overrun flag */
    DMAMUX_FLAG_GENCH0_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 0U),                                         /*!< DMAMUX request generator channel 0 trigger overrun flag */
    DMAMUX_FLAG_GENCH1_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 1U),                                         /*!< DMAMUX request generator channel 1 trigger overrun flag */
    DMAMUX_FLAG_GENCH2_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 2U),                                         /*!< DMAMUX request generator channel 2 trigger overrun flag */
    DMAMUX_FLAG_GENCH3_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 3U),                                         /*!< DMAMUX request generator channel 3 trigger overrun flag */
    DMAMUX_FLAG_GENCH4_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 4U),                                         /*!< DMAMUX request generator channel 4 trigger overrun flag */
    DMAMUX_FLAG_GENCH5_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 5U),                                         /*!< DMAMUX request generator channel 5 trigger overrun flag */
    DMAMUX_FLAG_GENCH6_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 6U),                                         /*!< DMAMUX request generator channel 6 trigger overrun flag */
    DMAMUX_FLAG_GENCH7_TO  = DMAMUX_REGIDX_BIT(DMAMUX_RG_INTF_REG_OFFSET, 7U)                                          /*!< DMAMUX request generator channel 7 trigger overrun flag */
} dmamux_flag_enum;
```

### 443 行

```c
typedef enum {
    /* interrupt flags in INTF register */
    DMAMUX_INT_FLAG_MUXCH0_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 0U, DMAMUX_RM_CH0CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 0 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH1_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 1U, DMAMUX_RM_CH1CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 1 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH2_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 2U, DMAMUX_RM_CH2CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 2 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH3_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 3U, DMAMUX_RM_CH3CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 3 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH4_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 4U, DMAMUX_RM_CH4CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 4 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH5_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 5U, DMAMUX_RM_CH5CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 5 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH6_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 6U, DMAMUX_RM_CH6CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 6 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH7_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 7U, DMAMUX_RM_CH7CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 7 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH8_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 8U, DMAMUX_RM_CH8CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 8 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH9_SO  = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 9U, DMAMUX_RM_CH9CFG_REG_OFFSET, 8U),   /*!< DMAMUX request multiplexer channel 9 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH10_SO = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 10U, DMAMUX_RM_CH10CFG_REG_OFFSET, 8U), /*!< DMAMUX request multiplexer channel 10 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH11_SO = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 11U, DMAMUX_RM_CH11CFG_REG_OFFSET, 8U), /*!< DMAMUX request multiplexer channel 11 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH12_SO = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 12U, DMAMUX_RM_CH12CFG_REG_OFFSET, 8U), /*!< DMAMUX request multiplexer channel 12 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH13_SO = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 13U, DMAMUX_RM_CH13CFG_REG_OFFSET, 8U), /*!< DMAMUX request multiplexer channel 13 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH14_SO = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 14U, DMAMUX_RM_CH14CFG_REG_OFFSET, 8U), /*!< DMAMUX request multiplexer channel 14 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_MUXCH15_SO = DMAMUX_REGIDX_BIT2(DMAMUX_RM_INTF_REG_OFFSET, 15U, DMAMUX_RM_CH15CFG_REG_OFFSET, 8U), /*!< DMAMUX request multiplexer channel 15 synchronization overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH0_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 0U, DMAMUX_RG_CH0CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 0 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH1_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 1U, DMAMUX_RG_CH1CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 1 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH2_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 2U, DMAMUX_RG_CH2CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 2 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH3_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 3U, DMAMUX_RG_CH3CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 3 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH4_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 4U, DMAMUX_RG_CH4CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 4 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH5_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 5U, DMAMUX_RG_CH5CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 5 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH6_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 6U, DMAMUX_RG_CH6CFG_REG_OFFSET, 8U),   /*!< DMAMUX request generator channel 6 trigger overrun interrupt flag */
    DMAMUX_INT_FLAG_GENCH7_TO  = DMAMUX_REGIDX_BIT2(DMAMUX_RG_INTF_REG_OFFSET, 7U, DMAMUX_RG_CH7CFG_REG_OFFSET, 8U)    /*!< DMAMUX request generator channel 7 trigger overrun interrupt flag */
} dmamux_interrupt_flag_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
