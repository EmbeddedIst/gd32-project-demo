# GD32H73X 75X SDIO API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_sdio.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h)。
- 实现文件：[gd32h73x_75x_sdio.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c)。

## 函数 API

提取到 57 个顶层函数声明/内联函数。

### `sdio_deinit`

```c
void sdio_deinit(uint32_t sdio_periph);
```

**说明：** deinitialize the SDIO (API_ID(0x0001U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:409](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L409)；[gd32h73x_75x_sdio.c:63](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L63)。

### `sdio_clock_config`

```c
void sdio_clock_config(uint32_t sdio_periph, uint32_t clock_edge, uint32_t clock_powersave, uint32_t clock_division);
```

**说明：** configure the SDIO clock (API_ID(0x0002U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `clock_edge` \\[in\\]: SDIO_CLK clock edge only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_SDIOCLKEDGE_RISING: select the rising edge of the SDIOCLK to generate SDIO_CLK
  - 取值/补充：SDIO_SDIOCLKEDGE_FALLING: select the falling edge of the SDIOCLK to generate SDIO_CLK
- `clock_powersave` \\[in\\]: SDIO_CLK clock dynamic switch on/off for power saving only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_CLOCKPWRSAVE_ENABLE: SDIO_CLK closed when bus is idle
  - 取值/补充：SDIO_CLOCKPWRSAVE_DISABLE: SDIO_CLK clock is always on
- `clock_division` \\[in\\]: clock division, less than 1024
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:411](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L411)；[gd32h73x_75x_sdio.c:96](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L96)。

### `sdio_clock_receive_set`

```c
void sdio_clock_receive_set(uint32_t sdio_periph, uint32_t clock_receive);
```

**说明：** set receive clock (API_ID(0x0003U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `clock_receive` \\[in\\]: SDIO_CLK receive clock selection only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_RECEIVECLOCK_INCLK: select SDIO_IN_CLK clock
  - 取值/补充：SDIO_RECEIVECLOCK_CLKIN: select SDIO_CLKIN clock
  - 取值/补充：SDIO_RECEIVECLOCK_FBCLK: select SDIO_FB_CLK clock
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:413](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L413)；[gd32h73x_75x_sdio.c:118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L118)。

### `sdio_hardware_clock_enable`

```c
void sdio_hardware_clock_enable(uint32_t sdio_periph);
```

**说明：** enable hardware clock control (API_ID(0x0004U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:415](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L415)；[gd32h73x_75x_sdio.c:135](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L135)。

### `sdio_hardware_clock_disable`

```c
void sdio_hardware_clock_disable(uint32_t sdio_periph);
```

**说明：** disable hardware clock control (API_ID(0x0005U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:417](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L417)；[gd32h73x_75x_sdio.c:146](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L146)。

### `sdio_bus_mode_set`

```c
void sdio_bus_mode_set(uint32_t sdio_periph, uint32_t bus_mode);
```

**说明：** set different SDIO card bus mode (API_ID(0x0006U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `bus_mode` \\[in\\]: SDIO card bus mode only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_BUSMODE_1BIT: 1-bit SDIO card bus mode
  - 取值/补充：SDIO_BUSMODE_4BIT: 4-bit SDIO card bus mode
  - 取值/补充：SDIO_BUSMODE_8BIT: 8-bit SDIO card bus mode
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:419](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L419)；[gd32h73x_75x_sdio.c:162](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L162)。

### `sdio_bus_speed_set`

```c
void sdio_bus_speed_set(uint32_t sdio_periph, uint32_t bus_speed);
```

**说明：** set SDIO bus speed (API_ID(0x0007U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `bus_speed` \\[in\\]: SDIO card bus speed only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_BUSSPEED_LOW: DS, HS, SDR12, SDR25 bus speed
  - 取值/补充：SDIO_BUSSPEED_HIGH: SDR50, SDR104, DDR50 bus speed
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:421](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L421)；[gd32h73x_75x_sdio.c:180](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L180)。

### `sdio_data_rate_set`

```c
void sdio_data_rate_set(uint32_t sdio_periph, uint32_t data_rate);
```

**说明：** set SDIO data rate (API_ID(0x0008U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `data_rate` \\[in\\]: SDIO card data rate only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_DATA_RATE_SDR: SDR bus mode selected
  - 取值/补充：SDIO_DATA_RATE_DDR: DDR bus mode selected
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:423](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L423)；[gd32h73x_75x_sdio.c:198](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L198)。

### `sdio_direction_polarity_set`

```c
void sdio_direction_polarity_set(uint32_t sdio_periph, uint32_t dirpl);
```

**说明：** set direction polarity of data and command (API_ID(0x0009U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `dirpl` \\[in\\]: SDIO direction polarity only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_DIRECTION_SIGNAL_LOW: direction signal is low, the voltage transceiver IOs driven as output
  - 取值/补充：SDIO_DIRECTION_SIGNAL_HIGH: direction signal is high, the voltage transceiver IOs driven as output
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:425](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L425)；[gd32h73x_75x_sdio.c:216](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L216)。

### `sdio_power_state_set`

```c
void sdio_power_state_set(uint32_t sdio_periph, uint32_t power_state);
```

**说明：** set the SDIO power state (API_ID(0x000AU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `power_state` \\[in\\]: SDIO power state only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_POWER_ON: SDIO power on
  - 取值/补充：SDIO_POWER_CYCLE:SDIO power cycle
  - 取值/补充：SDIO_POWER_OFF: SDIO power off
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:427](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L427)；[gd32h73x_75x_sdio.c:235](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L235)。

### `sdio_power_state_get`

```c
uint32_t sdio_power_state_get(uint32_t sdio_periph);
```

**说明：** get the SDIO power state (API_ID(0x000BU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- SDIO power state

定义位置：[gd32h73x_75x_sdio.h:429](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L429)；[gd32h73x_75x_sdio.c:248](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L248)。

### `sdio_command_response_config`

```c
void sdio_command_response_config(uint32_t sdio_periph, uint32_t cmd_index, uint32_t cmd_argument, uint32_t response_type);
```

**说明：** configure the command and response (API_ID(0x000CU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `cmd_index` \\[in\\]: command index, refer to the related specifications
- `cmd_argument` \\[in\\]: command argument, refer to the related specifications
- `response_type` \\[in\\]: response type only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_RESPONSETYPE_NO: no response
  - 取值/补充：SDIO_RESPONSETYPE_SHORT: short response
  - 取值/补充：SDIO_RESPONSETYPE_SHORT_NOCRC: short response without CRC
  - 取值/补充：SDIO_RESPONSETYPE_LONG: long response
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:433](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L433)；[gd32h73x_75x_sdio.c:267](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L267)。

### `sdio_wait_type_set`

```c
void sdio_wait_type_set(uint32_t sdio_periph, uint32_t wait_type);
```

**说明：** set the command state machine wait type (API_ID(0x000DU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `wait_type` \\[in\\]: wait type only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_WAITTYPE_NO: not wait interrupt
  - 取值/补充：SDIO_WAITTYPE_INTERRUPT: wait interrupt
  - 取值/补充：SDIO_WAITTYPE_DATAEND: wait the end of data transfer
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:435](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L435)；[gd32h73x_75x_sdio.c:293](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L293)。

### `sdio_trans_start_enable`

```c
void sdio_trans_start_enable(uint32_t sdio_periph);
```

**说明：** enable the CSM transfer command mode(treats the command as a data transfer command) (API_ID(0x000EU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:437](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L437)；[gd32h73x_75x_sdio.c:307](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L307)。

### `sdio_trans_start_disable`

```c
void sdio_trans_start_disable(uint32_t sdio_periph);
```

**说明：** disable the CSM transfer command mode(treats the command as a data transfer command) (API_ID(0x000FU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:439](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L439)；[gd32h73x_75x_sdio.c:318](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L318)。

### `sdio_trans_stop_enable`

```c
void sdio_trans_stop_enable(uint32_t sdio_periph);
```

**说明：** enable the CSM stop command mode(treats the command as a data stop transfer command) (API_ID(0x0010U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:441](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L441)；[gd32h73x_75x_sdio.c:329](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L329)。

### `sdio_trans_stop_disable`

```c
void sdio_trans_stop_disable(uint32_t sdio_periph);
```

**说明：** disable the CSM stop command mode(treats the command as a data stop transfer command) (API_ID(0x0011U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:443](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L443)；[gd32h73x_75x_sdio.c:340](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L340)。

### `sdio_csm_enable`

```c
void sdio_csm_enable(uint32_t sdio_periph);
```

**说明：** enable the CSM(command state machine) (API_ID(0x0012U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:445](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L445)；[gd32h73x_75x_sdio.c:351](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L351)。

### `sdio_csm_disable`

```c
void sdio_csm_disable(uint32_t sdio_periph);
```

**说明：** disable the CSM(command state machine) (API_ID(0x0013U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:447](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L447)；[gd32h73x_75x_sdio.c:362](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L362)。

### `sdio_command_index_get`

```c
uint8_t sdio_command_index_get(uint32_t sdio_periph);
```

**说明：** get the last response command index (API_ID(0x0014U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- last response command index

定义位置：[gd32h73x_75x_sdio.h:449](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L449)；[gd32h73x_75x_sdio.c:373](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L373)。

### `sdio_response_get`

```c
uint32_t sdio_response_get(uint32_t sdio_periph, uint32_t sdio_responsex);
```

**说明：** get the response for the last received command (API_ID(0x0015U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `sdio_responsex` \\[in\\]: SDIO response only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_RESPONSE0: card response\\[31:0\\]/card response\\[127:96\\]
  - 取值/补充：SDIO_RESPONSE1: card response\\[95:64\\]
  - 取值/补充：SDIO_RESPONSE2: card response\\[63:32\\]
  - 取值/补充：SDIO_RESPONSE3: card response\\[31:1\\], plus bit 0
**返回值：**
- response for the last received command

定义位置：[gd32h73x_75x_sdio.h:451](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L451)；[gd32h73x_75x_sdio.c:390](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L390)。

### `sdio_hold_enable`

```c
void sdio_hold_enable(uint32_t sdio_periph);
```

**说明：** disable the DSM status hold (API_ID(0x0016U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:453](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L453)；[gd32h73x_75x_sdio.c:420](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L420)。

### `sdio_hold_disable`

```c
void sdio_hold_disable(uint32_t sdio_periph);
```

**说明：** enable the DSM status hold (API_ID(0x0017U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:455](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L455)；[gd32h73x_75x_sdio.c:431](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L431)。

### `sdio_suspend_enable`

```c
void sdio_suspend_enable(uint32_t sdio_periph);
```

**说明：** enable the SDIO suspend mode (the CSM treats the command as a Suspend command or Resume command) (API_ID(0x0018U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:457](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L457)；[gd32h73x_75x_sdio.c:442](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L442)。

### `sdio_suspend_disable`

```c
void sdio_suspend_disable(uint32_t sdio_periph);
```

**说明：** disable the SDIO suspend mode (the CSM treats the command as a Suspend command or Resume command) (API_ID(0x0019U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:459](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L459)；[gd32h73x_75x_sdio.c:453](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L453)。

### `sdio_data_config`

```c
void sdio_data_config(uint32_t sdio_periph, uint32_t data_timeout, uint32_t data_length, uint32_t data_blocksize);
```

**说明：** configure the data timeout, data length and data block size (API_ID(0x001AU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `data_timeout` \\[in\\]: data timeout period in card bus clock periods
- `data_length` \\[in\\]: number of data bytes to be transferred
- `data_blocksize` \\[in\\]: size of data block for block transfer only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_DATABLOCKSIZE_1BYTE: block size = 1 byte
  - 取值/补充：SDIO_DATABLOCKSIZE_2BYTES: block size = 2 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_4BYTES: block size = 4 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_8BYTES: block size = 8 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_16BYTES: block size = 16 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_32BYTES: block size = 32 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_64BYTES: block size = 64 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_128BYTES: block size = 128 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_256BYTES: block size = 256 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_512BYTES: block size = 512 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_1024BYTES: block size = 1024 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_2048BYTES: block size = 2048 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_4096BYTES: block size = 4096 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_8192BYTES: block size = 8192 bytes
  - 取值/补充：SDIO_DATABLOCKSIZE_16384BYTES: block size = 16384 bytes
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:463](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L463)；[gd32h73x_75x_sdio.c:483](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L483)。

### `sdio_data_transfer_config`

```c
void sdio_data_transfer_config(uint32_t sdio_periph, uint32_t transfer_mode, uint32_t transfer_direction);
```

**说明：** configure the data transfer mode and direction (API_ID(0x001BU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `transfer_mode` \\[in\\]: mode of data transfer only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_TRANSMODE_BLOCKCOUNT: Block count data transfer
  - 取值/补充：SDIO_TRANSMODE_MULTIBYTE: multibyte data transfer (only SD/SD I/O)
  - 取值/补充：SDIO_TRANSMODE_STREAM: stream transfer (only eMMC)
  - 取值/补充：SDIO_TRANSMODE_BLOCKCMD12: Block data transfer ends with CMD12
- `transfer_direction` \\[in\\]: data transfer direction, read or write only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_TRANSDIRECTION_TOCARD: write data to card
  - 取值/补充：SDIO_TRANSDIRECTION_TOSDIO: read data from card
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:465](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L465)；[gd32h73x_75x_sdio.c:511](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L511)。

### `sdio_dsm_enable`

```c
void sdio_dsm_enable(uint32_t sdio_periph);
```

**说明：** enable the DSM(data state machine) for data transfer (API_ID(0x001CU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:467](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L467)；[gd32h73x_75x_sdio.c:527](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L527)。

### `sdio_dsm_disable`

```c
void sdio_dsm_disable(uint32_t sdio_periph);
```

**说明：** disable the DSM(data state machine) for data transfer (API_ID(0x001DU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:469](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L469)；[gd32h73x_75x_sdio.c:538](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L538)。

### `sdio_data_write`

```c
void sdio_data_write(uint32_t sdio_periph, uint32_t data);
```

**说明：** write data(one word) to the transmit FIFO (API_ID(0x001EU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `data` \\[in\\]: 32-bit data write to card
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:471](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L471)；[gd32h73x_75x_sdio.c:550](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L550)。

### `sdio_data_read`

```c
uint32_t sdio_data_read(uint32_t sdio_periph);
```

**说明：** read data(one word) from the receive FIFO (API_ID(0x001FU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- received data

定义位置：[gd32h73x_75x_sdio.h:473](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L473)；[gd32h73x_75x_sdio.c:561](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L561)。

### `sdio_data_counter_get`

```c
uint32_t sdio_data_counter_get(uint32_t sdio_periph);
```

**说明：** get the number of remaining data bytes to be transferred to card (API_ID(0x0020U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- number of remaining data bytes to be transferred

定义位置：[gd32h73x_75x_sdio.h:475](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L475)；[gd32h73x_75x_sdio.c:572](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L572)。

### `sdio_fifo_reset_enable`

```c
void sdio_fifo_reset_enable(uint32_t sdio_periph);
```

**说明：** enable the reset of fifo (API_ID(0x0021U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:477](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L477)；[gd32h73x_75x_sdio.c:583](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L583)。

### `sdio_fifo_reset_disable`

```c
void sdio_fifo_reset_disable(uint32_t sdio_periph);
```

**说明：** disable the reset of fifo (API_ID(0x0022U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:479](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L479)；[gd32h73x_75x_sdio.c:594](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L594)。

### `sdio_idma_set`

```c
void sdio_idma_set(uint32_t sdio_periph, uint32_t buffer_mode, uint32_t buffer_size);
```

**说明：** set IDMA buffer mode and size (API_ID(0x0023U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `buffer_mode` \\[in\\]: set IDMA buffer mode only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_IDMA_SINGLE_BUFFER: single buffer mode
  - 取值/补充：SDIO_IDMA_DOUBLE_BUFFER: double buffer mode
- `buffer_size` \\[in\\]: 0-0xFF,  set IDMA buffer size
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:483](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L483)；[gd32h73x_75x_sdio.c:610](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L610)。

### `sdio_idma_buffer0_address_set`

```c
void sdio_idma_buffer0_address_set(uint32_t sdio_periph, uint32_t buffer_address);
```

**说明：** set IDMA buffer0 address (API_ID(0x0024U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `buffer_address` \\[in\\]: the address of idma buffer0, buffer_address\\[0:1\\] should be 0b'00;
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:485](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L485)；[gd32h73x_75x_sdio.c:629](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L629)。

### `sdio_idma_buffer1_address_set`

```c
void sdio_idma_buffer1_address_set(uint32_t sdio_periph, uint32_t buffer_address);
```

**说明：** set IDMA buffer1 address (API_ID(0x0025U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `buffer_address` \\[in\\]: the address of idma buffer1, buffer_address\\[0:1\\] should be 0b'00;
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:487](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L487)；[gd32h73x_75x_sdio.c:644](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L644)。

### `sdio_buffer_selection_get`

```c
uint32_t sdio_buffer_selection_get(uint32_t sdio_periph);
```

**说明：** get the IDMA double buffer address selection bit (API_ID(0x0026U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- IDMA buffer selection: SDIO_IDMA_BUFFER0 or SDIO_IDMA_BUFFER1

定义位置：[gd32h73x_75x_sdio.h:489](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L489)；[gd32h73x_75x_sdio.c:658](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L658)。

### `sdio_idma_buffer_select`

```c
void sdio_idma_buffer_select(uint32_t sdio_periph, uint32_t buffer_select);
```

**说明：** select IDMA buffer (API_ID(0x0027U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `buffer_select` \\[in\\]: the buffer to be used only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_IDMA_BUFFER0: select buffer0
  - 取值/补充：SDIO_IDMA_BUFFER1: select buffer1
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:491](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L491)；[gd32h73x_75x_sdio.c:673](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L673)。

### `sdio_idma_enable`

```c
void sdio_idma_enable(uint32_t sdio_periph);
```

**说明：** enable the IDMA request for SDIO (API_ID(0x0028U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:493](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L493)；[gd32h73x_75x_sdio.c:687](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L687)。

### `sdio_idma_disable`

```c
void sdio_idma_disable(uint32_t sdio_periph);
```

**说明：** disable the IDMA request for SDIO (API_ID(0x0029U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:495](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L495)；[gd32h73x_75x_sdio.c:698](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L698)。

### `sdio_flag_get`

```c
FlagStatus sdio_flag_get(uint32_t sdio_periph, uint32_t flag);
```

**说明：** get the flags state of SDIO (API_ID(0x002AU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `flag` \\[in\\]: flags state of SDIO one or more parameters can be selected which are shown as below:
  - 取值/补充：SDIO_FLAG_CCRCERR: command response received (CRC check failed) flag
  - 取值/补充：SDIO_FLAG_DTCRCERR: data block sent/received (CRC check failed) flag
  - 取值/补充：SDIO_FLAG_CMDTMOUT: command response timeout flag
  - 取值/补充：SDIO_FLAG_DTTMOUT: data timeout flag
  - 取值/补充：SDIO_FLAG_TXURE: transmit FIFO underrun error occurs flag
  - 取值/补充：SDIO_FLAG_RXORE: received FIFO overrun error occurs flag
  - 取值/补充：SDIO_FLAG_CMDRECV: command response received (CRC check passed) flag
  - 取值/补充：SDIO_FLAG_CMDSEND: command sent (no response required) flag
  - 取值/补充：SDIO_FLAG_DTEND: data end (data counter, SDIO_DATACNT, is zero) flag
  - 取值/补充：SDIO_FLAG_DTHOLD: data transfer hold flag
  - 取值/补充：SDIO_FLAG_DTBLKEND: data block sent/received (CRC check passed) flag
  - 取值/补充：SDIO_FLAG_DTABORT: data transfer aborted by CMD12 flag
  - 取值/补充：SDIO_FLAG_CMDSTA: command path active state flag
  - 取值/补充：SDIO_FLAG_DATSTA: data path active state flag
  - 取值/补充：SDIO_FLAG_TFH: transmit FIFO is half empty flag: at least 8 words can be written into the FIFO
  - 取值/补充：SDIO_FLAG_RFH: receive FIFO is half full flag: at least 8 words can be read in the FIFO
  - 取值/补充：SDIO_FLAG_TFF: transmit FIFO is full flag
  - 取值/补充：SDIO_FLAG_RFF: receive FIFO is full flag
  - 取值/补充：SDIO_FLAG_TFE: transmit FIFO is empty flag
  - 取值/补充：SDIO_FLAG_RFE: receive FIFO is empty flag
  - 取值/补充：SDIO_FLAG_DAT0BSY: DAT0 line signal keep busy flag
  - 取值/补充：SDIO_FLAG_DAT0BSYEND: DAT0 line signal changed form busy to ready flag
  - 取值/补充：SDIO_FLAG_SDIOINT: SD I/O interrupt received flag
  - 取值/补充：SDIO_FLAG_ACKFAIL: boot acknowledgment received and check fail flag
  - 取值/补充：SDIO_FLAG_ACKTO: boot acknowledgment timeout flag
  - 取值/补充：SDIO_FLAG_VOLSWEND: voltage switch critical timing section end
  - 取值/补充：SDIO_FLAG_CLKSTOP: SDIO_CLK stopped in voltage switch procedure flag
  - 取值/补充：SDIO_FLAG_IDMAERR: IDMA transfer error flag
  - 取值/补充：SDIO_FLAG_IDMAEND: IDMA transfer end flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_sdio.h:499](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L499)；[gd32h73x_75x_sdio.c:740](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L740)。

### `sdio_flag_clear`

```c
void sdio_flag_clear(uint32_t sdio_periph, uint32_t flag);
```

**说明：** clear the pending flags of SDIO (API_ID(0x002BU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `flag` \\[in\\]: flags state of SDIO one or more parameters can be selected which are shown as below:
  - 取值/补充：SDIO_FLAG_CCRCERR: command response received (CRC check failed) flag
  - 取值/补充：SDIO_FLAG_DTCRCERR: data block sent/received (CRC check failed) flag
  - 取值/补充：SDIO_FLAG_CMDTMOUT: command response timeout flag
  - 取值/补充：SDIO_FLAG_DTTMOUT: data timeout flag
  - 取值/补充：SDIO_FLAG_TXURE: transmit FIFO underrun error occurs flag
  - 取值/补充：SDIO_FLAG_RXORE: received FIFO overrun error occurs flag
  - 取值/补充：SDIO_FLAG_CMDRECV: command response received (CRC check passed) flag
  - 取值/补充：SDIO_FLAG_CMDSEND: command sent (no response required) flag
  - 取值/补充：SDIO_FLAG_DTEND: data end (data counter, SDIO_DATACNT, is zero) flag
  - 取值/补充：SDIO_FLAG_DTHOLD: data transfer hold flag
  - 取值/补充：SDIO_FLAG_DTBLKEND: data block sent/received (CRC check passed) flag
  - 取值/补充：SDIO_FLAG_DTABORT: data transfer aborted (by CMD12) flag
  - 取值/补充：SDIO_FLAG_DAT0BSYEND: DAT0 line signal changed form busy to ready flag
  - 取值/补充：SDIO_FLAG_SDIOINT: SD I/O interrupt received flag
  - 取值/补充：SDIO_FLAG_ACKFAIL: boot acknowledgment received and check fail
  - 取值/补充：SDIO_FLAG_ACKTO: boot acknowledgment timeout flag
  - 取值/补充：SDIO_FLAG_VOLSWEND: voltage switch critical timing section end flag
  - 取值/补充：SDIO_FLAG_CLKSTOP: SDIO_CLK stopped in voltage switch procedure flag
  - 取值/补充：SDIO_FLAG_IDMAERR: IDMA transfer error occurs flag
  - 取值/补充：SDIO_FLAG_IDMAEND: IDMA transfer end flag
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:501](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L501)；[gd32h73x_75x_sdio.c:777](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L777)。

### `sdio_interrupt_enable`

```c
void sdio_interrupt_enable(uint32_t sdio_periph, uint32_t int_flag);
```

**说明：** enable the SDIO interrupt (API_ID(0x002CU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `int_flag` \\[in\\]: interrupt flags state of SDIO one or more parameters can be selected which are shown as below:
  - 取值/补充：SDIO_INT_CCRCERR: SDIO CCRCERR interrupt
  - 取值/补充：SDIO_INT_DTCRCERR: SDIO DTCRCERR interrupt
  - 取值/补充：SDIO_INT_CMDTMOUT: SDIO CMDTMOUT interrupt
  - 取值/补充：SDIO_INT_DTTMOUT: SDIO DTTMOUT interrupt
  - 取值/补充：SDIO_INT_TXURE: SDIO TXURE interrupt
  - 取值/补充：SDIO_INT_RXORE: SDIO RXORE interrupt
  - 取值/补充：SDIO_INT_CMDRECV: SDIO CMDRECV interrupt
  - 取值/补充：SDIO_INT_CMDSEND: SDIO CMDSEND interrupt
  - 取值/补充：SDIO_INT_DTEND: SDIO DTEND interrupt
  - 取值/补充：SDIO_INT_DTHOLD: SDIO DTHOLD interrupt
  - 取值/补充：SDIO_INT_DTBLKEND: SDIO DTBLKEND interrupt
  - 取值/补充：SDIO_INT_DTABORT: SDIO DTABORT interrupt
  - 取值/补充：SDIO_INT_TFH: SDIO TFH interrupt
  - 取值/补充：SDIO_INT_RFH: SDIO RFH interrupt
  - 取值/补充：SDIO_INT_RFF: SDIO RFF interrupt
  - 取值/补充：SDIO_INT_TFE: SDIO TFE interrupt
  - 取值/补充：SDIO_INT_DAT0BSYEND: SDIO DAT0BSYEND interrupt
  - 取值/补充：SDIO_INT_SDIOINT: SDIO SDIOINT interrupt
  - 取值/补充：SDIO_INT_ACKFAIL: SDIO ACKFAIL interrupt
  - 取值/补充：SDIO_INT_ACKTO: SDIO ACKTO interrupt
  - 取值/补充：SDIO_INT_VOLSWEND: SDIO VOLSWEND interrupt
  - 取值/补充：SDIO_INT_CLKSTOP: SDIO CLKSTOP interrupt
  - 取值/补充：SDIO_INT_IDMAERR: SDIO IDMAERR interrupt
  - 取值/补充：SDIO_INT_IDMAEND: SDIO IDMAEND interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:503](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L503)；[gd32h73x_75x_sdio.c:814](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L814)。

### `sdio_interrupt_disable`

```c
void sdio_interrupt_disable(uint32_t sdio_periph, uint32_t int_flag);
```

**说明：** disable the SDIO interrupt (API_ID(0x002DU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `int_flag` \\[in\\]: interrupt flags state of SDIO one or more parameters can be selected which are shown as below:
  - 取值/补充：SDIO_INT_CCRCERR: SDIO CCRCERR interrupt
  - 取值/补充：SDIO_INT_DTCRCERR: SDIO DTCRCERR interrupt
  - 取值/补充：SDIO_INT_CMDTMOUT: SDIO CMDTMOUT interrupt
  - 取值/补充：SDIO_INT_DTTMOUT: SDIO DTTMOUT interrupt
  - 取值/补充：SDIO_INT_TXURE: SDIO TXURE interrupt
  - 取值/补充：SDIO_INT_RXORE: SDIO RXORE interrupt
  - 取值/补充：SDIO_INT_CMDRECV: SDIO CMDRECV interrupt
  - 取值/补充：SDIO_INT_CMDSEND: SDIO CMDSEND interrupt
  - 取值/补充：SDIO_INT_DTEND: SDIO DTEND interrupt
  - 取值/补充：SDIO_INT_DTHOLD: SDIO DTHOLD interrupt
  - 取值/补充：SDIO_INT_DTBLKEND: SDIO DTBLKEND interrupt
  - 取值/补充：SDIO_INT_DTABORT: SDIO DTABORT interrupt
  - 取值/补充：SDIO_INT_TFH: SDIO TFH interrupt
  - 取值/补充：SDIO_INT_RFH: SDIO RFH interrupt
  - 取值/补充：SDIO_INT_RFF: SDIO RFF interrupt
  - 取值/补充：SDIO_INT_TFE: SDIO TFE interrupt
  - 取值/补充：SDIO_INT_DAT0BSYEND: SDIO DAT0BSYEND interrupt
  - 取值/补充：SDIO_INT_SDIOINT: SDIO SDIOINT interrupt
  - 取值/补充：SDIO_INT_ACKFAIL: SDIO ACKFAIL interrupt
  - 取值/补充：SDIO_INT_ACKTO: SDIO ACKTO interrupt
  - 取值/补充：SDIO_INT_VOLSWEND: SDIO VOLSWEND interrupt
  - 取值/补充：SDIO_INT_CLKSTOP: SDIO CLKSTOP interrupt
  - 取值/补充：SDIO_INT_IDMAERR: SDIO IDMAERR interrupt
  - 取值/补充：SDIO_INT_IDMAEND: SDIO IDMAEND interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:505](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L505)；[gd32h73x_75x_sdio.c:851](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L851)。

### `sdio_interrupt_flag_get`

```c
FlagStatus sdio_interrupt_flag_get(uint32_t sdio_periph, uint32_t int_flag);
```

**说明：** get the interrupt flags state of SDIO (API_ID(0x002EU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `int_flag` \\[in\\]: interrupt flags state of SDIO one or more parameters can be selected which are shown as below:
  - 取值/补充：SDIO_INT_FLAG_CCRCERR: SDIO CCRCERR interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTCRCERR: SDIO DTCRCERR interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CMDTMOUT: SDIO CMDTMOUT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTTMOUT: SDIO DTTMOUT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_TXURE: SDIO TXURE interrupt flag
  - 取值/补充：SDIO_INT_FLAG_RXORE: SDIO RXORE interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CMDRECV: SDIO CMDRECV interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CMDSEND: SDIO CMDSEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTEND: SDIO DTEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTHOLD: SDIO DTHOLD interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTBLKEND: SDIO DTBLKEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTABORT: SDIO DTABORT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_TFH: SDIO TFH interrupt flag
  - 取值/补充：SDIO_INT_FLAG_RFH: SDIO RFH interrupt flag
  - 取值/补充：SDIO_INT_FLAG_RFF: SDIO RFF interrupt flag
  - 取值/补充：SDIO_INT_FLAG_TFE: SDIO TFE interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DAT0BSYEND: SDIO DAT0BSYEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_SDIOINT: SDIO SDIOINT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_ACKFAIL: SDIO ACKFAIL interrupt flag
  - 取值/补充：SDIO_INT_FLAG_ACKTO: SDIO ACKTO interrupt flag
  - 取值/补充：SDIO_INT_FLAG_VOLSWEND: SDIO VOLSWEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CLKSTOP: SDIO CLKSTOP interrupt flag
  - 取值/补充：SDIO_INT_FLAG_IDMAERR: SDIO IDMAERR interrupt flag
  - 取值/补充：SDIO_INT_FLAG_IDMAEND: SDIO IDMAEND interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_sdio.h:507](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L507)；[gd32h73x_75x_sdio.c:888](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L888)。

### `sdio_interrupt_flag_clear`

```c
void sdio_interrupt_flag_clear(uint32_t sdio_periph, uint32_t int_flag);
```

**说明：** clear the interrupt pending flags of SDIO (API_ID(0x002FU))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `int_flag` \\[in\\]: interrupt flags state of SDIO one or more parameters can be selected which are shown as below:
  - 取值/补充：SDIO_INT_FLAG_CCRCERR: SDIO CCRCERR interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTCRCERR: SDIO DTCRCERR interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CMDTMOUT: SDIO CMDTMOUT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTTMOUT: SDIO DTTMOUT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_TXURE: SDIO TXURE interrupt flag
  - 取值/补充：SDIO_INT_FLAG_RXORE: SDIO RXORE interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CMDRECV: SDIO CMDRECV interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CMDSEND: SDIO CMDSEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTEND: SDIO DTEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTHOLD: SDIO DTHOLD interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTBLKEND: SDIO DTBLKEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DTABORT: SDIO DTABORT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_DAT0BSYEND: SDIO DAT0BSYEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_SDIOINT: SDIO SDIOINT interrupt flag
  - 取值/补充：SDIO_INT_FLAG_ACKFAIL: SDIO ACKFAIL interrupt flag
  - 取值/补充：SDIO_INT_FLAG_ACKTO: SDIO ACKTO interrupt flag
  - 取值/补充：SDIO_INT_FLAG_VOLSWEND: SDIO VOLSWEND interrupt flag
  - 取值/补充：SDIO_INT_FLAG_CLKSTOP: SDIO CLKSTOP interrupt flag
  - 取值/补充：SDIO_INT_FLAG_IDMAERR: SDIO IDMAERR interrupt flag
  - 取值/补充：SDIO_INT_FLAG_IDMAEND: SDIO IDMAEND interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:509](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L509)；[gd32h73x_75x_sdio.c:925](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L925)。

### `sdio_voltage_switch_enable`

```c
void sdio_voltage_switch_enable(uint32_t sdio_periph);
```

**说明：** enable voltage switch (API_ID(0x0030U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:513](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L513)；[gd32h73x_75x_sdio.c:936](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L936)。

### `sdio_voltage_switch_disable`

```c
void sdio_voltage_switch_disable(uint32_t sdio_periph);
```

**说明：** disable voltage switch (API_ID(0x0031U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:515](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L515)；[gd32h73x_75x_sdio.c:947](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L947)。

### `sdio_voltage_switch_sequence_enable`

```c
void sdio_voltage_switch_sequence_enable(uint32_t sdio_periph);
```

**说明：** enable voltage switch sequence (API_ID(0x0032U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:517](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L517)；[gd32h73x_75x_sdio.c:958](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L958)。

### `sdio_voltage_switch_sequence_disable`

```c
void sdio_voltage_switch_sequence_disable(uint32_t sdio_periph);
```

**说明：** disable voltage switch sequence (API_ID(0x0033U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:519](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L519)；[gd32h73x_75x_sdio.c:969](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L969)。

### `sdio_boot_mode_set`

```c
void sdio_boot_mode_set(uint32_t sdio_periph, uint32_t boot_mode);
```

**说明：** set boot mode (API_ID(0x0034U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `boot_mode` \\[in\\]: mode of SDIO boot only one parameter can be selected which is shown as below:
  - 取值/补充：SDIO_BOOTMODE_NORMAL: normal boot mode
  - 取值/补充：SDIO_BOOTMODE_ALTERNATIVE: alternative boot mode
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:523](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L523)；[gd32h73x_75x_sdio.c:984](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L984)。

### `sdio_boot_ack_enable`

```c
void sdio_boot_ack_enable(uint32_t sdio_periph);
```

**说明：** enbale DSM(data state machine) boot acknowledgment (API_ID(0x0035U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:525](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L525)；[gd32h73x_75x_sdio.c:998](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L998)。

### `sdio_boot_ack_disable`

```c
void sdio_boot_ack_disable(uint32_t sdio_periph);
```

**说明：** disbale DSM(data state machine) boot acknowledgment (API_ID(0x0036U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:527](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L527)；[gd32h73x_75x_sdio.c:1009](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L1009)。

### `sdio_boot_acktimeout_set`

```c
void sdio_boot_acktimeout_set(uint32_t sdio_periph, uint32_t timeout);
```

**说明：** set boot ACK timeout period (API_ID(0x0037U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
- `timeout` \\[in\\]: boot ACK timeout period
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:529](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L529)；[gd32h73x_75x_sdio.c:1021](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L1021)。

### `sdio_boot_enable`

```c
void sdio_boot_enable(uint32_t sdio_periph);
```

**说明：** enable boot operation (API_ID(0x0038U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:531](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L531)；[gd32h73x_75x_sdio.c:1033](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L1033)。

### `sdio_boot_disable`

```c
void sdio_boot_disable(uint32_t sdio_periph);
```

**说明：** disable boot operation (API_ID(0x0039U))
**参数：**
- `sdio_periph` \\[in\\]: SDIOx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sdio.h:533](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L533)；[gd32h73x_75x_sdio.c:1044](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sdio.c#L1044)。

## 宏、寄存器与常量

共 283 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `SDIO0` | `(SDIO_BASE + 0x09FE4C00U)` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L41) |
| `SDIO1` | `(SDIO_BASE)` | — | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L42) |
| `SDIO_PWRCTL(sdiox)` | `REG32((sdiox) + 0x00000000U)` | SDIO power control register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L45) |
| `SDIO_CLKCTL(sdiox)` | `REG32((sdiox) + 0x00000004U)` | SDIO clock control register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L46) |
| `SDIO_CMDAGMT(sdiox)` | `REG32((sdiox) + 0x00000008U)` | SDIO command argument register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L47) |
| `SDIO_CMDCTL(sdiox)` | `REG32((sdiox) + 0x0000000CU)` | SDIO command control register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L48) |
| `SDIO_RSPCMDIDX(sdiox)` | `REG32((sdiox) + 0x00000010U)` | SDIO command index response register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L49) |
| `SDIO_RESP0(sdiox)` | `REG32((sdiox) + 0x00000014U)` | SDIO response register 0 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L50) |
| `SDIO_RESP1(sdiox)` | `REG32((sdiox) + 0x00000018U)` | SDIO response register 1 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L51) |
| `SDIO_RESP2(sdiox)` | `REG32((sdiox) + 0x0000001CU)` | SDIO response register 2 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L52) |
| `SDIO_RESP3(sdiox)` | `REG32((sdiox) + 0x00000020U)` | SDIO response register 3 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L53) |
| `SDIO_DATATO(sdiox)` | `REG32((sdiox) + 0x00000024U)` | SDIO data timeout register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L54) |
| `SDIO_DATALEN(sdiox)` | `REG32((sdiox) + 0x00000028U)` | SDIO data length register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L55) |
| `SDIO_DATACTL(sdiox)` | `REG32((sdiox) + 0x0000002CU)` | SDIO data control register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L56) |
| `SDIO_DATACNT(sdiox)` | `REG32((sdiox) + 0x00000030U)` | SDIO data counter register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L57) |
| `SDIO_STAT(sdiox)` | `REG32((sdiox) + 0x00000034U)` | SDIO status register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L58) |
| `SDIO_INTC(sdiox)` | `REG32((sdiox) + 0x00000038U)` | SDIO interrupt clear register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L59) |
| `SDIO_INTEN(sdiox)` | `REG32((sdiox) + 0x0000003CU)` | SDIO interrupt enable register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L60) |
| `SDIO_ACKTO(sdiox)` | `REG32((sdiox) + 0x00000040U)` | SDIO FIFO ACK timeout register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L61) |
| `SDIO_FIFO(sdiox)` | `REG32((sdiox) + 0x00000080U)` | SDIO FIFO data register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L62) |
| `SDIO_IDMACTL(sdiox)` | `REG32((sdiox) + 0x00000050U)` | SDIO FIFO internal DMA control register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L63) |
| `SDIO_IDMASIZE(sdiox)` | `REG32((sdiox) + 0x00000054U)` | SDIO FIFO internal DMA buffer size register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L64) |
| `SDIO_IDMAADDR0(sdiox)` | `REG32((sdiox) + 0x00000058U)` | SDIO FIFO internal DMA buffer 0 base address register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L65) |
| `SDIO_IDMAADDR1(sdiox)` | `REG32((sdiox) + 0x0000005CU)` | SDIO FIFO internal DMA buffer 1 base address register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L66) |
| `SDIO_PWRCTL_PWRCTL` | `BITS(0,1)` | SDIO power control bits | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L70) |
| `SDIO_PWRCTL_VSSTART` | `BIT(2)` | voltage switch start bit | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L71) |
| `SDIO_PWRCTL_VSEN` | `BIT(3)` | voltage switch enable bit | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L72) |
| `SDIO_PWRCTL_DIRPS` | `BIT(4)` | data and command direction polarity selection bit | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L73) |
| `SDIO_CLKCTL_DIV` | `BITS(0,9)` | clock division | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L76) |
| `SDIO_CLKCTL_CLKPWRSAV` | `BIT(12)` | SDIO_CLK clock dynamic switch on/off for power saving | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L77) |
| `SDIO_CLKCTL_BUSMODE` | `BITS(14,15)` | SDIO card bus mode control bit | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L78) |
| `SDIO_CLKCTL_CLKEDGE` | `BIT(16)` | command and data SDIO_CLK dephasing selection bit | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L79) |
| `SDIO_CLKCTL_HWEN` | `BIT(17)` | hardware flow control enable bit | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L80) |
| `SDIO_CLKCTL_DRSEL` | `BIT(18)` | data rate selection bit | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L81) |
| `SDIO_CLKCTL_BUSSP` | `BIT(19)` | bus speed mode selection bit | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L82) |
| `SDIO_CLKCTL_RCLK` | `BITS(20,21)` | receive clock selection bits | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L83) |
| `SDIO_CMDAGMT_CMDAGMT` | `BITS(0,31)` | SDIO card command argument | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L86) |
| `SDIO_CMDCTL_CMDIDX` | `BITS(0,5)` | command index | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L89) |
| `SDIO_CMDCTL_TREN` | `BIT(6)` | data transfer mode enable bit | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L90) |
| `SDIO_CMDCTL_TRSTOP` | `BIT(7)` | data transfer stop bit | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L91) |
| `SDIO_CMDCTL_CMDRESP` | `BITS(8,9)` | waits command response type bits | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L92) |
| `SDIO_CMDCTL_INTWAIT` | `BIT(10)` | interrupt wait instead of timeout | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L93) |
| `SDIO_CMDCTL_WAITDEND` | `BIT(11)` | waits for ends of data transfer | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L94) |
| `SDIO_CMDCTL_CSMEN` | `BIT(12)` | command state machine (CSM) enable bit | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L95) |
| `SDIO_CMDCTL_HOLD` | `BIT(13)` | hold DSM transmission and reception of new data block | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L96) |
| `SDIO_CMDCTL_BOOTMOD` | `BIT(14)` | boot mode selection bit | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L97) |
| `SDIO_CMDCTL_BOOTMODEN` | `BIT(15)` | boot mode procedure enable bit | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L98) |
| `SDIO_CMDCTL_CMDSR` | `BIT(16)` | suspend or resume command and signals interrupt period start/end bit | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L99) |
| `SDIO_DATATO_DATATO` | `BITS(0,31)` | data timeout period | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L102) |
| `SDIO_DATALEN_DATALEN` | `BITS(0,24)` | data transfer length | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L105) |
| `SDIO_DATACTL_DATAEN` | `BIT(0)` | data transfer enabled bit | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L108) |
| `SDIO_DATACTL_DATADIR` | `BIT(1)` | data transfer direction | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L109) |
| `SDIO_DATACTL_TRANSMOD` | `BITS(2,3)` | data transfer mode | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L110) |
| `SDIO_DATACTL_BLKSZ` | `BITS(4,7)` | data block size | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L111) |
| `SDIO_DATACTL_ACKEN` | `BIT(12)` | boot acknowledgment enable bit | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L112) |
| `SDIO_DATACTL_FIFOREST` | `BIT(13)` | FIFO buffer reset, flush all data | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L113) |
| `SDIO_STAT_CCRCERR` | `BIT(0)` | command response received (CRC check failed) | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L116) |
| `SDIO_STAT_DTCRCERR` | `BIT(1)` | data block sent/received (CRC check failed) | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L117) |
| `SDIO_STAT_CMDTMOUT` | `BIT(2)` | command response timeout | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L118) |
| `SDIO_STAT_DTTMOUT` | `BIT(3)` | data timeout | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L119) |
| `SDIO_STAT_TXURE` | `BIT(4)` | transmit FIFO underrun error occurs | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L120) |
| `SDIO_STAT_RXORE` | `BIT(5)` | received FIFO overrun error occurs | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L121) |
| `SDIO_STAT_CMDRECV` | `BIT(6)` | command response received (CRC check passed) | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L122) |
| `SDIO_STAT_CMDSEND` | `BIT(7)` | command sent (no response required) | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L123) |
| `SDIO_STAT_DTEND` | `BIT(8)` | data end (data counter, SDIO_DATACNT is zero) | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L124) |
| `SDIO_STAT_DATHOLD` | `BIT(9)` | data transfer hold | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L125) |
| `SDIO_STAT_DTBLKEND` | `BIT(10)` | data block sent/received (CRC check passed) | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L126) |
| `SDIO_STAT_DATABOR` | `BIT(11)` | data transfer aborted by CMD12 | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L127) |
| `SDIO_STAT_CMDSTA` | `BIT(12)` | command path active state | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L128) |
| `SDIO_STAT_DATSTA` | `BIT(13)` | data path active state | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L129) |
| `SDIO_STAT_TFH` | `BIT(14)` | transmit FIFO is half empty | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L130) |
| `SDIO_STAT_RFH` | `BIT(15)` | receive FIFO is half full | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L131) |
| `SDIO_STAT_TFF` | `BIT(16)` | transmit FIFO is full | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L132) |
| `SDIO_STAT_RFF` | `BIT(17)` | receive FIFO is full | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L133) |
| `SDIO_STAT_TFE` | `BIT(18)` | transmit FIFO is empty | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L134) |
| `SDIO_STAT_RFE` | `BIT(19)` | receive FIFO is empty | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L135) |
| `SDIO_STAT_DAT0BSY` | `BIT(20)` | DAT0 line signal keep busy | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L136) |
| `SDIO_STAT_DAT0BSYEND` | `BIT(21)` | DAT0 line signal changed from busy to ready | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L137) |
| `SDIO_STAT_SDIOINT` | `BIT(22)` | SD I/O interrupt received | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L138) |
| `SDIO_STAT_ACKFAIL` | `BIT(23)` | boot acknowledgment received and check fail | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L139) |
| `SDIO_STAT_ACKTO` | `BIT(24)` | boot acknowledgment timeout | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L140) |
| `SDIO_STAT_VSEND` | `BIT(25)` | voltage switch critical timing section end | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L141) |
| `SDIO_STAT_CLKSTOP` | `BIT(26)` | SDIO_CLK stopped in voltage switch procedure | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L142) |
| `SDIO_STAT_IDMERR` | `BIT(27)` | IDMA transfer error | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L143) |
| `SDIO_STAT_IDMAEND` | `BIT(28)` | IDMA transfer end | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L144) |
| `SDIO_INTC_CCRCERRC` | `BIT(0)` | CCRCERR flag clear bit | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L147) |
| `SDIO_INTC_DTCRCERRC` | `BIT(1)` | DTCRCERR flag clear bit | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L148) |
| `SDIO_INTC_CMDTMOUTC` | `BIT(2)` | CMDTMOUT flag clear bit | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L149) |
| `SDIO_INTC_DTTMOUTC` | `BIT(3)` | DTTMOUT flag clear bit | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L150) |
| `SDIO_INTC_TXUREC` | `BIT(4)` | TXURE flag clear bit | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L151) |
| `SDIO_INTC_RXOREC` | `BIT(5)` | RXORE flag clear bit | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L152) |
| `SDIO_INTC_CMDRECVC` | `BIT(6)` | CMDRECV flag clear bit | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L153) |
| `SDIO_INTC_CMDSENDC` | `BIT(7)` | CMDSEND flag clear bit | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L154) |
| `SDIO_INTC_DTENDC` | `BIT(8)` | DTEND flag clear bit | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L155) |
| `SDIO_INTC_DATHOLDC` | `BIT(9)` | DATHOLD flag clear bit | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L156) |
| `SDIO_INTC_DTBLKENDC` | `BIT(10)` | DTBLKEND flag clear bit | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L157) |
| `SDIO_INTC_DATABORC` | `BIT(11)` | DATABOR flag clear bit | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L158) |
| `SDIO_INTC_DAT0BSYENDC` | `BIT(21)` | DAT0BSYEND flag clear bit | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L159) |
| `SDIO_INTC_SDIOINTC` | `BIT(22)` | SDIOINT flag clear bit | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L160) |
| `SDIO_INTC_ACKFAILC` | `BIT(23)` | ACKFAIL flag clear bit | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L161) |
| `SDIO_INTC_ACKTOC` | `BIT(24)` | ACKTO flag clear bit | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L162) |
| `SDIO_INTC_VSENDC` | `BIT(25)` | VSEND flag clear bit | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L163) |
| `SDIO_INTC_CLKSTOPC` | `BIT(26)` | CLKSTOP flag clear bit | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L164) |
| `SDIO_INTC_IDMERRC` | `BIT(27)` | IDMERR flag clear bit | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L165) |
| `SDIO_INTC_IDMAENDC` | `BIT(28)` | IDMAEND flag clear bit | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L166) |
| `SDIO_INTEN_CCRCERRIE` | `BIT(0)` | command response CRC fail interrupt enable | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L169) |
| `SDIO_INTEN_DTCRCERRIE` | `BIT(1)` | data CRC fail interrupt enable | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L170) |
| `SDIO_INTEN_CMDTMOUTIE` | `BIT(2)` | command response timeout interrupt enable | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L171) |
| `SDIO_INTEN_DTTMOUTIE` | `BIT(3)` | data timeout interrupt enable | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L172) |
| `SDIO_INTEN_TXUREIE` | `BIT(4)` | transmit FIFO underrun error interrupt enable | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L173) |
| `SDIO_INTEN_RXOREIE` | `BIT(5)` | received FIFO overrun error interrupt enable | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L174) |
| `SDIO_INTEN_CMDRECVIE` | `BIT(6)` | command response received interrupt enable | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L175) |
| `SDIO_INTEN_CMDSENDIE` | `BIT(7)` | command sent interrupt enable | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L176) |
| `SDIO_INTEN_DTENDIE` | `BIT(8)` | data end interrupt enable | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L177) |
| `SDIO_INTEN_DATHOLDIE` | `BIT(9)` | data transfer hold interrupt enable | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L178) |
| `SDIO_INTEN_DTBLKENDIE` | `BIT(10)` | data block end interrupt enable | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L179) |
| `SDIO_INTEN_DATABORIE` | `BIT(11)` | data transfer abort interrupt enable | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L180) |
| `SDIO_INTEN_TFHIE` | `BIT(14)` | transmit FIFO half empty interrupt enable | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L181) |
| `SDIO_INTEN_RFHIE` | `BIT(15)` | receive FIFO half full interrupt enable | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L182) |
| `SDIO_INTEN_RFFIE` | `BIT(17)` | receive FIFO full interrupt enable | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L183) |
| `SDIO_INTEN_TFEIE` | `BIT(18)` | transmit FIFO empty interrupt enable | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L184) |
| `SDIO_INTEN_DAT0BSYENDIE` | `BIT(21)` | DAT0 line signal changed from busy to ready interrupt enable | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L185) |
| `SDIO_INTEN_SDIOINTIE` | `BIT(22)` | SD I/O interrupt received interrupt enable | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L186) |
| `SDIO_INTEN_ACKFAILIE` | `BIT(23)` | boot acknowledgment received and check fail interrupt enable | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L187) |
| `SDIO_INTEN_ACKTOIE` | `BIT(24)` | boot acknowledgment timeout enable | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L188) |
| `SDIO_INTEN_VSENDIE` | `BIT(25)` | voltage switch critical timing section end interrupt enable | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L189) |
| `SDIO_INTEN_CLKSTOPIE` | `BIT(26)` | voltage Switch clock stopped interrupt enable | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L190) |
| `SDIO_INTEN_IDMAERRIE` | `BIT(27)` | IDMA transfer error interrupt enable | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L191) |
| `SDIO_INTEN_IDMAENDIE` | `BIT(28)` | IDMA transfer end interrupt enable | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L192) |
| `SDIO_ACKTO_ACKTO` | `BITS(0, 24)` | boot ACK timeout period | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L195) |
| `SDIO_FIFO_FIFODT` | `BITS(0, 31)` | receive FIFO data or transmit FIFO data | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L198) |
| `SDIO_IDMACTL_IDMAEN` | `BIT(0)` | FIFO IDMA enable bit | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L201) |
| `SDIO_IDMACTL_BUFMOD` | `BIT(1)` | double buffer mode enable bit | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L202) |
| `SDIO_IDMACTL_BUFSEL` | `BIT(2)` | IDMA double buffer selection bit | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L203) |
| `SDIO_IDMASIZE_IDMASIZE` | `BITS(5, 12)` | number of bytes per buffer, buffer size = number*32 | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L206) |
| `SDIO_IDMAADDR0_IDMAADDR0` | `BITS(0, 31)` | IDMA buffer 0 base address, is a multiple of 8 | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L209) |
| `SDIO_IDMAADDR1_IDMAADDR1` | `BITS(0, 31)` | IDMA buffer 1 base address, is a multiple of 8 | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L212) |
| `PWRCTL_PWRCTL(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L216) |
| `SDIO_POWER_OFF` | `PWRCTL_PWRCTL(0)` | SDIO power off | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L217) |
| `SDIO_POWER_CYCLE` | `PWRCTL_PWRCTL(2)` | SDIO power cycle | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L218) |
| `SDIO_POWER_ON` | `PWRCTL_PWRCTL(3)` | SDIO power on | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L219) |
| `CLKCTL_RECEICECLOCK(regval)` | `(BITS(20, 21) & ((uint32_t)(regval) << 20))` | — | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L222) |
| `SDIO_RECEIVECLOCK_INCLK` | `CLKCTL_RECEICECLOCK(0)` | select SDIO_IN_CLK clock | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L223) |
| `SDIO_RECEIVECLOCK_CLKIN` | `CLKCTL_RECEICECLOCK(1)` | select SDIO_CLKIN clock | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L224) |
| `SDIO_RECEIVECLOCK_FBCLK` | `CLKCTL_RECEICECLOCK(2)` | select SDIO_FB_CLK clock | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L225) |
| `SDIO_BUSSPEED_LOW` | `(uint32_t)0x00000000U` | DS, HS, SDR12, SDR25 bus speed | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L228) |
| `SDIO_BUSSPEED_HIGH` | `SDIO_CLKCTL_BUSSP` | SDR50, SDR104, DDR50 bus speed | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L229) |
| `SDIO_DATA_RATE_SDR` | `(uint32_t)0x00000000U` | SDR selected | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L232) |
| `SDIO_DATA_RATE_DDR` | `SDIO_CLKCTL_DRSEL` | DDR selected | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L233) |
| `SDIO_SDIOCLKEDGE_RISING` | `(uint32_t)0x00000000U` | select the rising edge of the SDIOCLK to generate SDIO_CLK | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L236) |
| `SDIO_SDIOCLKEDGE_FALLING` | `SDIO_CLKCTL_CLKEDGE` | select the falling edge of the SDIOCLK to generate SDIO_CLK | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L237) |
| `SDIO_CLOCKPWRSAVE_DISABLE` | `(uint32_t)0x00000000U` | SDIO_CLK clock is always on | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L240) |
| `SDIO_CLOCKPWRSAVE_ENABLE` | `SDIO_CLKCTL_CLKPWRSAV` | SDIO_CLK closed when bus is idle | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L241) |
| `CLKCTL_BUSMODE(regval)` | `(BITS(14, 15) & ((uint32_t)(regval) << 14))` | — | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L244) |
| `SDIO_BUSMODE_1BIT` | `CLKCTL_BUSMODE(0)` | 1-bit SDIO card bus mode | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L245) |
| `SDIO_BUSMODE_4BIT` | `CLKCTL_BUSMODE(1)` | 4-bit SDIO card bus mode | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L246) |
| `SDIO_BUSMODE_8BIT` | `CLKCTL_BUSMODE(2)` | 8-bit SDIO card bus mode | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L247) |
| `SDIO_DIRECTION_SIGNAL_LOW` | `(uint32_t)0x00000000U` | direction signal is low, the voltage transceiver IOs driven as output | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L250) |
| `SDIO_DIRECTION_SIGNAL_HIGH` | `SDIO_PWRCTL_DIRPS` | direction signal is high, the voltage transceiver IOs driven as output | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L251) |
| `SDIO_BOOTMODE_NORMAL` | `(uint32_t)0x00000000U` | normal boot mode | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L254) |
| `SDIO_BOOTMODE_ALTERNATIVE` | `SDIO_CMDCTL_BOOTMOD` | alternative boot mode | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L255) |
| `CMDCTL_CMDRESP(regval)` | `(BITS(8, 9) & ((uint32_t)(regval) << 8))` | — | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L258) |
| `SDIO_RESPONSETYPE_NO` | `CMDCTL_CMDRESP(0)` | no response | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L259) |
| `SDIO_RESPONSETYPE_SHORT` | `CMDCTL_CMDRESP(1)` | short response | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L260) |
| `SDIO_RESPONSETYPE_SHORT_NOCRC` | `CMDCTL_CMDRESP(2)` | short response without CRC | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L261) |
| `SDIO_RESPONSETYPE_LONG` | `CMDCTL_CMDRESP(3)` | long response | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L262) |
| `SDIO_WAITTYPE_NO` | `(uint32_t)0x00000000U` | not wait interrupt | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L265) |
| `SDIO_WAITTYPE_INTERRUPT` | `SDIO_CMDCTL_INTWAIT` | wait interrupt | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L266) |
| `SDIO_WAITTYPE_DATAEND` | `SDIO_CMDCTL_WAITDEND` | wait the end of data transfer | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L267) |
| `SDIO_CMDTYPE_NO` | `(uint32_t)0x00000000U` | just a command | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L270) |
| `SDIO_CMDTYPE_TRANSFER` | `SDIO_CMDCTL_TREN` | command for transfer | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L271) |
| `SDIO_CMDTYPE_TRANSFERSTOP` | `SDIO_CMDCTL_TRSTOP` | commang for stopping transfer | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L272) |
| `SDIO_CMDTYPE_SUSPEND` | `SDIO_CMDCTL_CMDSR` | suspend command, or resume command | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L273) |
| `SDIO_RESPONSE0` | `(uint32_t)0x00000000U` | card response\\[31:0\\]/card response\\[127:96\\] | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L276) |
| `SDIO_RESPONSE1` | `(uint32_t)0x00000001U` | card response\\[95:64\\] | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L277) |
| `SDIO_RESPONSE2` | `(uint32_t)0x00000002U` | card response\\[63:32\\] | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L278) |
| `SDIO_RESPONSE3` | `(uint32_t)0x00000003U` | card response\\[31:1\\], plus bit 0 | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L279) |
| `DATACTL_BLKSZ(regval)` | `(BITS(4,7) & ((uint32_t)(regval) << 4))` | — | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L282) |
| `SDIO_DATABLOCKSIZE_1BYTE` | `DATACTL_BLKSZ(0)` | block size = 1 byte | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L283) |
| `SDIO_DATABLOCKSIZE_2BYTES` | `DATACTL_BLKSZ(1)` | block size = 2 bytes | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L284) |
| `SDIO_DATABLOCKSIZE_4BYTES` | `DATACTL_BLKSZ(2)` | block size = 4 bytes | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L285) |
| `SDIO_DATABLOCKSIZE_8BYTES` | `DATACTL_BLKSZ(3)` | block size = 8 bytes | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L286) |
| `SDIO_DATABLOCKSIZE_16BYTES` | `DATACTL_BLKSZ(4)` | block size = 16 bytes | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L287) |
| `SDIO_DATABLOCKSIZE_32BYTES` | `DATACTL_BLKSZ(5)` | block size = 32 bytes | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L288) |
| `SDIO_DATABLOCKSIZE_64BYTES` | `DATACTL_BLKSZ(6)` | block size = 64 bytes | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L289) |
| `SDIO_DATABLOCKSIZE_128BYTES` | `DATACTL_BLKSZ(7)` | block size = 128 bytes | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L290) |
| `SDIO_DATABLOCKSIZE_256BYTES` | `DATACTL_BLKSZ(8)` | block size = 256 bytes | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L291) |
| `SDIO_DATABLOCKSIZE_512BYTES` | `DATACTL_BLKSZ(9)` | block size = 512 bytes | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L292) |
| `SDIO_DATABLOCKSIZE_1024BYTES` | `DATACTL_BLKSZ(10)` | block size = 1024 bytes | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L293) |
| `SDIO_DATABLOCKSIZE_2048BYTES` | `DATACTL_BLKSZ(11)` | block size = 2048 bytes | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L294) |
| `SDIO_DATABLOCKSIZE_4096BYTES` | `DATACTL_BLKSZ(12)` | block size = 4096 bytes | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L295) |
| `SDIO_DATABLOCKSIZE_8192BYTES` | `DATACTL_BLKSZ(13)` | block size = 8192 bytes | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L296) |
| `SDIO_DATABLOCKSIZE_16384BYTES` | `DATACTL_BLKSZ(14)` | block size = 16384 bytes | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L297) |
| `DATACTL_TRANSMODE(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2))` | — | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L300) |
| `SDIO_TRANSMODE_BLOCKCOUNT` | `DATACTL_TRANSMODE(0)` | block count data transfer | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L301) |
| `SDIO_TRANSMODE_MULTIBYTE` | `DATACTL_TRANSMODE(1)` | multibyte data transfer (only SD/SD I/O) | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L302) |
| `SDIO_TRANSMODE_STREAM` | `DATACTL_TRANSMODE(2)` | stream transfer (only eMMC) | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L303) |
| `SDIO_TRANSMODE_BLOCKCMD12` | `DATACTL_TRANSMODE(3)` | block data transfer ends with CMD12 | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L304) |
| `SDIO_TRANSDIRECTION_TOCARD` | `(uint32_t)0x00000000U` | write data to card | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L307) |
| `SDIO_TRANSDIRECTION_TOSDIO` | `SDIO_DATACTL_DATADIR` | read data from card | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L308) |
| `SDIO_IDMA_SINGLE_BUFFER` | `(uint32_t)0x00000000U` | single buffer mode | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L311) |
| `SDIO_IDMA_DOUBLE_BUFFER` | `SDIO_IDMACTL_BUFMOD` | double buffer mode | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L312) |
| `SDIO_IDMA_BUFFER0` | `(uint32_t)0x00000000U` | select buffer0 | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L315) |
| `SDIO_IDMA_BUFFER1` | `SDIO_IDMACTL_BUFSEL` | select buffer1 | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L316) |
| `SDIO_FLAG_CCRCERR` | `BIT(0)` | command response received (CRC check failed) flag | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L320) |
| `SDIO_FLAG_DTCRCERR` | `BIT(1)` | data block sent/received (CRC check failed) flag | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L321) |
| `SDIO_FLAG_CMDTMOUT` | `BIT(2)` | command response timeout flag | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L322) |
| `SDIO_FLAG_DTTMOUT` | `BIT(3)` | data timeout flag | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L323) |
| `SDIO_FLAG_TXURE` | `BIT(4)` | transmit FIFO underrun error occurs flag | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L324) |
| `SDIO_FLAG_RXORE` | `BIT(5)` | received FIFO overrun error occurs flag | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L325) |
| `SDIO_FLAG_CMDRECV` | `BIT(6)` | command response received (CRC check passed) flag | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L326) |
| `SDIO_FLAG_CMDSEND` | `BIT(7)` | command sent (no response required) flag | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L327) |
| `SDIO_FLAG_DTEND` | `BIT(8)` | data end (data counter, SDIO_DATACNT is zero) flag | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L328) |
| `SDIO_FLAG_DTHOLD` | `BIT(9)` | data transfer hold flag | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L329) |
| `SDIO_FLAG_DTBLKEND` | `BIT(10)` | data block sent/received (CRC check passed) flag | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L330) |
| `SDIO_FLAG_DTABORT` | `BIT(11)` | data transfer aborted by CMD12 flag | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L331) |
| `SDIO_FLAG_CMDSTA` | `BIT(12)` | command path active state flag | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L332) |
| `SDIO_FLAG_DATSTA` | `BIT(13)` | data path active state flag | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L333) |
| `SDIO_FLAG_TFH` | `BIT(14)` | transmit FIFO is half empty flag: at least 8 words can be written into the FIFO | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L334) |
| `SDIO_FLAG_RFH` | `BIT(15)` | receive FIFO is half full flag: at least 8 words can be read in the FIFO | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L335) |
| `SDIO_FLAG_TFF` | `BIT(16)` | transmit FIFO is full flag | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L336) |
| `SDIO_FLAG_RFF` | `BIT(17)` | receive FIFO is full flag | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L337) |
| `SDIO_FLAG_TFE` | `BIT(18)` | transmit FIFO is empty flag | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L338) |
| `SDIO_FLAG_RFE` | `BIT(19)` | receive FIFO is empty flag | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L339) |
| `SDIO_FLAG_DAT0BSY` | `BIT(20)` | DAT0 line signal keep busy flag | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L340) |
| `SDIO_FLAG_DAT0BSYEND` | `BIT(21)` | DAT0 line signal changed from busy to ready flag | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L341) |
| `SDIO_FLAG_SDIOINT` | `BIT(22)` | SD I/O interrupt received flag | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L342) |
| `SDIO_FLAG_ACKFAIL` | `BIT(23)` | boot acknowledgment received and check fail flag | \[343\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L343) |
| `SDIO_FLAG_ACKTO` | `BIT(24)` | boot acknowledgment timeout flag | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L344) |
| `SDIO_FLAG_VOLSWEND` | `BIT(25)` | voltage switch critical timing section end flag | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L345) |
| `SDIO_FLAG_CLKSTOP` | `BIT(26)` | SDIO_CLK stopped in voltage switch procedure flag | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L346) |
| `SDIO_FLAG_IDMAERR` | `BIT(27)` | IDMA transfer error flag | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L347) |
| `SDIO_FLAG_IDMAEND` | `BIT(28)` | IDMA transfer end flag | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L348) |
| `SDIO_INT_CCRCERR` | `BIT(0)` | SDIO CCRCERR interrupt | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L351) |
| `SDIO_INT_DTCRCERR` | `BIT(1)` | SDIO DTCRCERR interrupt | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L352) |
| `SDIO_INT_CMDTMOUT` | `BIT(2)` | SDIO CMDTMOUT interrupt | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L353) |
| `SDIO_INT_DTTMOUT` | `BIT(3)` | SDIO DTTMOUT interrupt | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L354) |
| `SDIO_INT_TXURE` | `BIT(4)` | SDIO TXURE interrupt | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L355) |
| `SDIO_INT_RXORE` | `BIT(5)` | SDIO RXORE interrupt | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L356) |
| `SDIO_INT_CMDRECV` | `BIT(6)` | SDIO CMDRECV interrupt | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L357) |
| `SDIO_INT_CMDSEND` | `BIT(7)` | SDIO CMDSEND interrupt | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L358) |
| `SDIO_INT_DTEND` | `BIT(8)` | SDIO DTEND interrupt | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L359) |
| `SDIO_INT_DTHOLD` | `BIT(9)` | SDIO DTHOLD interrupt | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L360) |
| `SDIO_INT_DTBLKEND` | `BIT(10)` | SDIO DTBLKEND interrupt | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L361) |
| `SDIO_INT_DTABORT` | `BIT(11)` | SDIO DTABORT interrupt | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L362) |
| `SDIO_INT_TFH` | `BIT(14)` | SDIO TFH interrupt | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L363) |
| `SDIO_INT_RFH` | `BIT(15)` | SDIO RFH interrupt | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L364) |
| `SDIO_INT_RFF` | `BIT(17)` | SDIO RFF interrupt | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L365) |
| `SDIO_INT_TFE` | `BIT(18)` | SDIO TFE interrupt | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L366) |
| `SDIO_INT_DAT0BSYEND` | `BIT(21)` | SDIO DAT0BSYEND interrupt | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L367) |
| `SDIO_INT_SDIOINT` | `BIT(22)` | SDIO SDIOINT interrupt | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L368) |
| `SDIO_INT_ACKFAIL` | `BIT(23)` | SDIO ACKFAIL interrupt | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L369) |
| `SDIO_INT_ACKTO` | `BIT(24)` | SDIO ACKTO interrupt | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L370) |
| `SDIO_INT_VOLSWEND` | `BIT(25)` | SDIO VOLSWEND interrupt | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L371) |
| `SDIO_INT_CLKSTOP` | `BIT(26)` | SDIO CLKSTOP interrupt | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L372) |
| `SDIO_INT_IDMAERR` | `BIT(27)` | SDIO IDMAERR interrupt | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L373) |
| `SDIO_INT_IDMAEND` | `BIT(28)` | SDIO IDMAEND interrupt | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L374) |
| `SDIO_INT_FLAG_CCRCERR` | `BIT(0)` | SDIO CCRCERR interrupt flag | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L377) |
| `SDIO_INT_FLAG_DTCRCERR` | `BIT(1)` | SDIO DTCRCERR interrupt flag | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L378) |
| `SDIO_INT_FLAG_CMDTMOUT` | `BIT(2)` | SDIO CMDTMOUT interrupt flag | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L379) |
| `SDIO_INT_FLAG_DTTMOUT` | `BIT(3)` | SDIO DTTMOUT interrupt flag | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L380) |
| `SDIO_INT_FLAG_TXURE` | `BIT(4)` | SDIO TXURE interrupt flag | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L381) |
| `SDIO_INT_FLAG_RXORE` | `BIT(5)` | SDIO RXORE interrupt flag | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L382) |
| `SDIO_INT_FLAG_CMDRECV` | `BIT(6)` | SDIO CMDRECV interrupt flag | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L383) |
| `SDIO_INT_FLAG_CMDSEND` | `BIT(7)` | SDIO CMDSEND interrupt flag | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L384) |
| `SDIO_INT_FLAG_DTEND` | `BIT(8)` | SDIO DTEND interrupt flag | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L385) |
| `SDIO_INT_FLAG_DTHOLD` | `BIT(9)` | SDIO DTHOLD interrupt flag | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L386) |
| `SDIO_INT_FLAG_DTBLKEND` | `BIT(10)` | SDIO DTBLKEND interrupt flag | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L387) |
| `SDIO_INT_FLAG_DTABORT` | `BIT(11)` | SDIO DTABORT interrupt flag | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L388) |
| `SDIO_INT_FLAG_TFH` | `BIT(14)` | SDIO TFH interrupt flag | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L389) |
| `SDIO_INT_FLAG_RFH` | `BIT(15)` | SDIO RFH interrupt flag | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L390) |
| `SDIO_INT_FLAG_RFF` | `BIT(17)` | SDIO RFF interrupt flag | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L391) |
| `SDIO_INT_FLAG_TFE` | `BIT(18)` | SDIO TFE interrupt flag | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L392) |
| `SDIO_INT_FLAG_DAT0BSYEND` | `BIT(21)` | SDIO DAT0BSYEND interrupt flag | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L393) |
| `SDIO_INT_FLAG_SDIOINT` | `BIT(22)` | SDIO SDIOINT interrupt flag | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L394) |
| `SDIO_INT_FLAG_ACKFAIL` | `BIT(23)` | SDIO ACKFAIL interrupt flag | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L395) |
| `SDIO_INT_FLAG_ACKTO` | `BIT(24)` | SDIO ACKTO interrupt flag | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L396) |
| `SDIO_INT_FLAG_VOLSWEND` | `BIT(25)` | SDIO VOLSWEND interrupt flag | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L397) |
| `SDIO_INT_FLAG_CLKSTOP` | `BIT(26)` | SDIO CLKSTOP interrupt flag | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L398) |
| `SDIO_INT_FLAG_IDMAERR` | `BIT(27)` | SDIO IDMAERR interrupt flag | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L399) |
| `SDIO_INT_FLAG_IDMAEND` | `BIT(28)` | SDIO IDMAEND interrupt flag | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L400) |
| `SDIO_READWAITTYPE_DAT2` | `(uint32_t)0x00000000U` | read wait control using SDIO_DAT\\[2\\] | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L403) |
| `SDIO_READWAITTYPE_CLK` | `SDIO_DATACTL_RWTYPE` | read wait control by stopping SDIO_CLK | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sdio.h#L404) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
