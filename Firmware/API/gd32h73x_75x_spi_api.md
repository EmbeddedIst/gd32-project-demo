# GD32H73X 75X SPI API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_spi.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h)。
- 实现文件：[gd32h73x_75x_spi.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c)。

## 函数 API

提取到 67 个顶层函数声明/内联函数。

### `spi_i2s_deinit`

```c
void spi_i2s_deinit(uint32_t spi_periph);
```

**说明：** reset SPI and I2S (API_ID(0x0001U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:554](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L554)；[gd32h73x_75x_spi.c:49](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L49)。

### `spi_struct_para_init`

```c
void spi_struct_para_init(spi_parameter_struct* spi_struct);
```

**说明：** initialize the parameters of SPI struct with default values (API_ID(0x0002U))
**参数：**
- `spi_struct` \\[in\\]: SPI parameter structure
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:556](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L556)；[gd32h73x_75x_spi.c:93](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L93)。

### `spi_init`

```c
void spi_init(uint32_t spi_periph, spi_parameter_struct* spi_struct);
```

**说明：** initialize SPI parameter (API_ID(0x0003U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `spi_struct` \\[in\\]: SPI parameter initialization stuct members of the structure and the member values are shown as
  below: device_mode: SPI_MASTER, SPI_SLAVE trans_mode: SPI_TRANSMODE_FULLDUPLEX, SPI_TRANSMODE_RECEIVEONLY,
  SPI_TRANSMODE_BDRECEIVE, SPI_TRANSMODE_BDTRANSMIT data_size: SPI_DATASIZE_4BIT, SPI_DATASIZE_5BIT, SPI_DATASIZE_6BIT
  SPI_DATASIZE_7BIT, SPI_DATASIZE_8BIT, SPI_DATASIZE_9BIT SPI_DATASIZE_10BIT, SPI_DATASIZE_11BIT, SPI_DATASIZE_12BIT
  SPI_DATASIZE_13BIT, SPI_DATASIZE_14BIT, SPI_DATASIZE_15BIT SPI_DATASIZE_16BIT, SPI_DATASIZE_17BIT, SPI_DATASIZE_18BIT
  SPI_DATASIZE_19BIT, SPI_DATASIZE_20BIT, SPI_DATASIZE_21BIT SPI_DATASIZE_22BIT, SPI_DATASIZE_23BIT, SPI_DATASIZE_24BIT
  SPI_DATASIZE_25BIT, SPI_DATASIZE_26BIT, SPI_DATASIZE_27BIT SPI_DATASIZE_28BIT, SPI_DATASIZE_29BIT, SPI_DATASIZE_30BIT
  SPI_DATASIZE_31BIT, SPI_DATASIZE_32BIT nss: SPI_NSS_SOFT, SPI_NSS_HARD endian: SPI_ENDIAN_MSB, SPI_ENDIAN_LSB
  clock_polarity_phase: SPI_CK_PL_LOW_PH_1EDGE, SPI_CK_PL_HIGH_PH_1EDGE SPI_CK_PL_LOW_PH_2EDGE, SPI_CK_PL_HIGH_PH_2EDGE
  prescale: SPI_PSC_n (n=2,4,8,16,32,64,128,256)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:558](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L558)；[gd32h73x_75x_spi.c:138](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L138)。

### `spi_enable`

```c
void spi_enable(uint32_t spi_periph);
```

**说明：** enable SPI (API_ID(0x0004U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:560](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L560)；[gd32h73x_75x_spi.c:183](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L183)。

### `spi_disable`

```c
void spi_disable(uint32_t spi_periph);
```

**说明：** disable SPI (API_ID(0x0005U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:562](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L562)；[gd32h73x_75x_spi.c:194](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L194)。

### `i2s_init`

```c
void i2s_init(uint32_t spi_periph, uint32_t i2s_mode, uint32_t i2s_standard, uint32_t i2s_ckpl);
```

**说明：** initialize I2S parameter (API_ID(0x0006U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,5)
- `i2s_mode` \\[in\\]: I2S operation mode only one parameter can be selected which is shown as below:
  - 取值/补充：I2S_MODE_SLAVETX: I2S slave transmit mode
  - 取值/补充：I2S_MODE_SLAVERX: I2S slave receive mode
  - 取值/补充：I2S_MODE_MASTERTX: I2S master transmit mode
  - 取值/补充：I2S_MODE_MASTERRX: I2S master receive mode
- `i2s_standard` \\[in\\]: I2S standard only one parameter can be selected which is shown as below:
  - 取值/补充：I2S_STD_PHILIPS: I2S philips standard
  - 取值/补充：I2S_STD_MSB: I2S MSB standard
  - 取值/补充：I2S_STD_LSB: I2S LSB standard
  - 取值/补充：I2S_STD_PCMSHORT: I2S PCM short standard
  - 取值/补充：I2S_STD_PCMLONG: I2S PCM long standard
- `i2s_ckpl` \\[in\\]: I2S idle state clock polarity only one parameter can be selected which is shown as below:
  - 取值/补充：I2S_CKPL_LOW: I2S clock polarity low level
  - 取值/补充：I2S_CKPL_HIGH: I2S clock polarity high level
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:565](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L565)；[gd32h73x_75x_spi.c:222](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L222)。

### `i2s_psc_config`

```c
void i2s_psc_config(uint32_t spi_periph, uint32_t i2s_audiosample, uint32_t i2s_frameformat, uint32_t i2s_mckout);
```

**说明：** configure I2S prescaler (API_ID(0x0007U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,5)
- `i2s_audiosample` \\[in\\]: I2S audio sample rate only one parameter can be selected which is shown as below:
  - 取值/补充：I2S_AUDIOSAMPLE_8K: audio sample rate is 8KHz
  - 取值/补充：I2S_AUDIOSAMPLE_11K: audio sample rate is 11KHz
  - 取值/补充：I2S_AUDIOSAMPLE_16K: audio sample rate is 16KHz
  - 取值/补充：I2S_AUDIOSAMPLE_22K: audio sample rate is 22KHz
  - 取值/补充：I2S_AUDIOSAMPLE_32K: audio sample rate is 32KHz
  - 取值/补充：I2S_AUDIOSAMPLE_44K: audio sample rate is 44KHz
  - 取值/补充：I2S_AUDIOSAMPLE_48K: audio sample rate is 48KHz
  - 取值/补充：I2S_AUDIOSAMPLE_96K: audio sample rate is 96KHz
  - 取值/补充：I2S_AUDIOSAMPLE_192K: audio sample rate is 192KHz
- `i2s_frameformat` \\[in\\]: I2S data length and channel length only one parameter can be selected which is shown as below:
  - 取值/补充：I2S_FRAMEFORMAT_DT16B_CH16B: I2S data length is 16 bit and channel length is 16 bit
  - 取值/补充：I2S_FRAMEFORMAT_DT16B_CH32B: I2S data length is 16 bit and channel length is 32 bit
  - 取值/补充：I2S_FRAMEFORMAT_DT24B_CH32B: I2S data length is 24 bit and channel length is 32 bit
  - 取值/补充：I2S_FRAMEFORMAT_DT32B_CH32B: I2S data length is 32 bit and channel length is 32 bit
- `i2s_mckout` \\[in\\]: I2S master clock output only one parameter can be selected which is shown as below:
  - 取值/补充：I2S_MCKOUT_ENABLE: I2S master clock output enable
  - 取值/补充：I2S_MCKOUT_DISABLE: I2S master clock output disable
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:567](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L567)；[gd32h73x_75x_spi.c:268](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L268)。

### `i2s_enable`

```c
void i2s_enable(uint32_t spi_periph);
```

**说明：** enable I2S (API_ID(0x0008U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:569](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L569)；[gd32h73x_75x_spi.c:364](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L364)。

### `i2s_disable`

```c
void i2s_disable(uint32_t spi_periph);
```

**说明：** disable I2S (API_ID(0x0009U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:571](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L571)；[gd32h73x_75x_spi.c:375](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L375)。

### `spi_io_config`

```c
void spi_io_config(uint32_t spi_periph, uint32_t io_cfg);
```

**说明：** SPI MOSI and MISO pin swap (API_ID(0x000AU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `io_cfg` \\[in\\]: SPI IO swap config only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_IO_SWAP: SPI MOSI and MISO swap
  - 取值/补充：SPI_IO_NORMAL: SPI MOSI and MISO no swap
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:575](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L575)；[gd32h73x_75x_spi.c:390](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L390)。

### `spi_nss_idleness_delay_set`

```c
void spi_nss_idleness_delay_set(uint32_t spi_periph, uint32_t delay_cycle);
```

**说明：** set delay between active edge of NSS and start transfer or receive data in SPI master mode (API_ID(0x000BU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `delay_cycle` \\[in\\]: SPI_NSS_IDLENESS_00CYCLE, SPI_NSS_IDLENESS_01CYCLE, SPI_NSS_IDLENESS_02CYCLE,
  SPI_NSS_IDLENESS_03CYCLE, SPI_NSS_IDLENESS_04CYCLE, SPI_NSS_IDLENESS_05CYCLE, SPI_NSS_IDLENESS_06CYCLE,
  SPI_NSS_IDLENESS_07CYCLE, SPI_NSS_IDLENESS_08CYCLE, SPI_NSS_IDLENESS_09CYCLE, SPI_NSS_IDLENESS_10CYCLE,
  SPI_NSS_IDLENESS_11CYCLE, SPI_NSS_IDLENESS_12CYCLE, SPI_NSS_IDLENESS_13CYCLE, SPI_NSS_IDLENESS_14CYCLE,
  SPI_NSS_IDLENESS_15CYCLE
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:579](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L579)；[gd32h73x_75x_spi.c:413](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L413)。

### `spi_data_frame_delay_set`

```c
void spi_data_frame_delay_set(uint32_t spi_periph, uint32_t delay_cycle);
```

**说明：** set SPI master data frame delay (API_ID(0x000CU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `delay_cycle` \\[in\\]: SPI_DATA_IDLENESS_00CYCLE, SPI_DATA_IDLENESS_01CYCLE, SPI_DATA_IDLENESS_02CYCLE,
  SPI_DATA_IDLENESS_03CYCLE, SPI_DATA_IDLENESS_04CYCLE, SPI_DATA_IDLENESS_05CYCLE, SPI_DATA_IDLENESS_06CYCLE,
  SPI_DATA_IDLENESS_07CYCLE, SPI_DATA_IDLENESS_08CYCLE, SPI_DATA_IDLENESS_09CYCLE, SPI_DATA_IDLENESS_10CYCLE,
  SPI_DATA_IDLENESS_11CYCLE, SPI_DATA_IDLENESS_12CYCLE, SPI_DATA_IDLENESS_13CYCLE, SPI_DATA_IDLENESS_14CYCLE,
  SPI_DATA_IDLENESS_15CYCLE
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:581](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L581)；[gd32h73x_75x_spi.c:435](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L435)。

### `spi_master_receive_clock_delay_set`

```c
void spi_master_receive_clock_delay_set(uint32_t spi_periph, uint32_t delay_unit);
```

**说明：** set SPI master mode rx clock delay (API_ID(0x000DU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `delay_unit` \\[in\\]: master mode receive clock delay it can be 0-0x1f
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:583](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L583)；[gd32h73x_75x_spi.c:453](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L453)。

### `spi_slave_receive_clock_delay_set`

```c
void spi_slave_receive_clock_delay_set(uint32_t spi_periph, uint32_t delay_unit);
```

**说明：** set SPI slave mode rx clock delay (API_ID(0x000EU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `delay_unit` \\[in\\]: slave mode receive clock delay it can be 0-0x1f
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:585](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L585)；[gd32h73x_75x_spi.c:475](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L475)。

### `spi_master_receive_clock_delay_clear`

```c
void spi_master_receive_clock_delay_clear(uint32_t spi_periph);
```

**说明：** clear SPI master mode rx clock delay (API_ID(0x000FU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:587](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L587)；[gd32h73x_75x_spi.c:495](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L495)。

### `spi_slave_receive_clock_delay_clear`

```c
void spi_slave_receive_clock_delay_clear(uint32_t spi_periph);
```

**说明：** clear SPI slave mode rx clock delay (API_ID(0x0010U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:589](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L589)；[gd32h73x_75x_spi.c:506](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L506)。

### `spi_nss_output_control`

```c
void spi_nss_output_control(uint32_t spi_periph, uint32_t nss_ctl);
```

**说明：** SPI NSS output control (API_ID(0x0011U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `nss_ctl` \\[in\\]: nss control bit only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_NSS_HOLD_UNTIL_TRANS_END: SPI NSS remains active level until data transfer complete
  - 取值/补充：SPI_NSS_INVALID_PULSE: SPI data frames are interleaved with NSS invalid pulses
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:593](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L593)；[gd32h73x_75x_spi.c:521](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L521)。

### `spi_nss_polarity_set`

```c
void spi_nss_polarity_set(uint32_t spi_periph, uint32_t polarity);
```

**说明：** set SPI NSS active polarity (API_ID(0x0012U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `polarity` \\[in\\]: SPI NSS active level only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_NSS_POLARITY_HIGH: SPI NSS high level is active
  - 取值/补充：SPI_NSS_POLARITY_LOW: SPI NSS low level is active
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:595](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L595)；[gd32h73x_75x_spi.c:542](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L542)。

### `spi_nss_output_enable`

```c
void spi_nss_output_enable(uint32_t spi_periph);
```

**说明：** enable SPI NSS output (API_ID(0x0013U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:597](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L597)；[gd32h73x_75x_spi.c:559](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L559)。

### `spi_nss_output_disable`

```c
void spi_nss_output_disable(uint32_t spi_periph);
```

**说明：** disable SPI NSS output (API_ID(0x0014U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:599](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L599)；[gd32h73x_75x_spi.c:570](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L570)。

### `spi_nss_internal_high`

```c
void spi_nss_internal_high(uint32_t spi_periph);
```

**说明：** SPI NSS pin high level in software mode (API_ID(0x0015U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:601](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L601)；[gd32h73x_75x_spi.c:581](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L581)。

### `spi_nss_internal_low`

```c
void spi_nss_internal_low(uint32_t spi_periph);
```

**说明：** SPI NSS pin low level in software mode (API_ID(0x0016U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:603](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L603)；[gd32h73x_75x_spi.c:592](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L592)。

### `spi_dma_enable`

```c
void spi_dma_enable(uint32_t spi_periph, uint8_t spi_dma);
```

**说明：** enable SPI DMA send or receive (API_ID(0x0017U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `spi_dma` \\[in\\]: SPI DMA mode only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_DMA_TRANSMIT: SPI transmit data use DMA
  - 取值/补充：SPI_DMA_RECEIVE: SPI receive data use DMA
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:607](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L607)；[gd32h73x_75x_spi.c:607](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L607)。

### `spi_dma_disable`

```c
void spi_dma_disable(uint32_t spi_periph, uint8_t spi_dma);
```

**说明：** disable SPI DMA send or receive (API_ID(0x0018U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `spi_dma` \\[in\\]: SPI DMA mode only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_DMA_TRANSMIT: SPI transmit data use DMA
  - 取值/补充：SPI_DMA_RECEIVE: SPI receive data use DMA
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:609](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L609)；[gd32h73x_75x_spi.c:628](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L628)。

### `spi_i2s_data_frame_size_config`

```c
void spi_i2s_data_frame_size_config(uint32_t spi_periph, uint32_t frame_size);
```

**说明：** configure SPI/I2S data frame size (API_ID(0x0019U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `frame_size` \\[in\\]: SPI_DATASIZE_4BIT, SPI_DATASIZE_5BIT, SPI_DATASIZE_6BIT, SPI_DATASIZE_7BIT, SPI_DATASIZE_8BIT,
  SPI_DATASIZE_9BIT, SPI_DATASIZE_10BIT, SPI_DATASIZE_11BIT, SPI_DATASIZE_12BIT, SPI_DATASIZE_13BIT, SPI_DATASIZE_14BIT,
  SPI_DATASIZE_15BIT, SPI_DATASIZE_16BIT, SPI_DATASIZE_17BIT, SPI_DATASIZE_18BIT, SPI_DATASIZE_19BIT,
  SPI_DATASIZE_20BIT, SPI_DATASIZE_21BIT, SPI_DATASIZE_22BIT, SPI_DATASIZE_23BIT, SPI_DATASIZE_24BIT,
  SPI_DATASIZE_25BIT, SPI_DATASIZE_26BIT, SPI_DATASIZE_27BIT, SPI_DATASIZE_28BIT, SPI_DATASIZE_29BIT,
  SPI_DATASIZE_30BIT, SPI_DATASIZE_31BIT, SPI_DATASIZE_32BIT
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:613](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L613)；[gd32h73x_75x_spi.c:655](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L655)。

### `spi_i2s_data_transmit`

```c
void spi_i2s_data_transmit(uint32_t spi_periph, uint32_t data);
```

**说明：** SPI/I2S transmit data (API_ID(0x001AU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `data` \\[in\\]: 32-bit data
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:615](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L615)；[gd32h73x_75x_spi.c:671](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L671)。

### `spi_i2s_data_receive`

```c
uint32_t spi_i2s_data_receive(uint32_t spi_periph);
```

**说明：** SPI/I2S receive data (API_ID(0x001BU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- 32-bit data

定义位置：[gd32h73x_75x_spi.h:617](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L617)；[gd32h73x_75x_spi.c:682](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L682)。

### `spi_bidirectional_transfer_config`

```c
void spi_bidirectional_transfer_config(uint32_t spi_periph, uint32_t transfer_direction);
```

**说明：** configure SPI bidirectional transfer direction (API_ID(0x001CU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `transfer_direction` \\[in\\]: SPI transfer direction only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_BIDIRECTIONAL_TRANSMIT: SPI work in transmit-only mode
  - 取值/补充：SPI_BIDIRECTIONAL_RECEIVE: SPI work in receive-only mode
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:619](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L619)；[gd32h73x_75x_spi.c:700](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L700)。

### `spi_master_transfer_start`

```c
void spi_master_transfer_start(uint32_t spi_periph, uint32_t transfer_start);
```

**说明：** SPI/I2S master start transfer (API_ID(0x001DU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `transfer_start` \\[in\\]: transfer start bit only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_TRANS_START: the master transmission is occurring, or has been temporarily suspended by automatic suspend
  - 取值/补充：SPI_TRANS_IDLE: the master transfer is idle status
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:621](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L621)；[gd32h73x_75x_spi.c:724](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L724)。

### `spi_current_data_num_config`

```c
void spi_current_data_num_config(uint32_t spi_periph, uint32_t current_num);
```

**说明：** configure SPI current data number (API_ID(0x001EU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `current_num` \\[in\\]: SPI transfer current data number it can be 0-0xFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:623](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L623)；[gd32h73x_75x_spi.c:743](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L743)。

### `spi_reload_data_num_config`

```c
void spi_reload_data_num_config(uint32_t spi_periph, uint32_t reload_num);
```

**说明：** configure SPI reload data number (API_ID(0x001FU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `reload_num` \\[in\\]: SPI transfer reload data number it can be 0-0xFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:625](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L625)；[gd32h73x_75x_spi.c:767](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L767)。

### `spi_crc_polynomial_set`

```c
void spi_crc_polynomial_set(uint32_t spi_periph, uint32_t crc_poly);
```

**说明：** set SPI CRC polynomial (API_ID(0x0020U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `crc_poly` \\[in\\]: CRC polynomial value
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:629](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L629)；[gd32h73x_75x_spi.c:790](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L790)。

### `spi_crc_polynomial_get`

```c
uint32_t spi_crc_polynomial_get(uint32_t spi_periph);
```

**说明：** get SPI CRC polynomial (API_ID(0x0021U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- 32-bit CRC polynomial

定义位置：[gd32h73x_75x_spi.h:631](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L631)；[gd32h73x_75x_spi.c:804](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L804)。

### `spi_crc_length_config`

```c
void spi_crc_length_config(uint32_t spi_periph, uint32_t crc_size);
```

**说明：** configure SPI CRC length (API_ID(0x0022U))
**参数：**
- `spi_periph` \\[in\\]: (x=0,1,2,3,4,5)
- `crc_size` \\[in\\]: SPI_CRCSIZE_4BIT, SPI_CRCSIZE_5BIT, SPI_CRCSIZE_6BIT, SPI_CRCSIZE_7BIT, SPI_CRCSIZE_8BIT,
  SPI_CRCSIZE_9BIT, SPI_CRCSIZE_10BIT, SPI_CRCSIZE_11BIT, SPI_CRCSIZE_12BIT, SPI_CRCSIZE_13BIT, SPI_CRCSIZE_14BIT,
  SPI_CRCSIZE_15BIT, SPI_CRCSIZE_16BIT, SPI_CRCSIZE_17BIT, SPI_CRCSIZE_18BIT, SPI_CRCSIZE_19BIT, SPI_CRCSIZE_20BIT,
  SPI_CRCSIZE_21BIT, SPI_CRCSIZE_22BIT, SPI_CRCSIZE_23BIT, SPI_CRCSIZE_24BIT, SPI_CRCSIZE_25BIT, SPI_CRCSIZE_26BIT,
  SPI_CRCSIZE_27BIT, SPI_CRCSIZE_28BIT, SPI_CRCSIZE_29BIT, SPI_CRCSIZE_30BIT, SPI_CRCSIZE_31BIT, SPI_CRCSIZE_32BIT
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:633](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L633)；[gd32h73x_75x_spi.c:825](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L825)。

### `spi_crc_on`

```c
void spi_crc_on(uint32_t spi_periph);
```

**说明：** turn on CRC function (API_ID(0x0023U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:635](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L635)；[gd32h73x_75x_spi.c:840](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L840)。

### `spi_crc_off`

```c
void spi_crc_off(uint32_t spi_periph);
```

**说明：** turn off CRC function (API_ID(0x0024U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:637](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L637)；[gd32h73x_75x_spi.c:851](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L851)。

### `spi_crc_get`

```c
uint32_t spi_crc_get(uint32_t spi_periph, uint8_t crc);
```

**说明：** get SPI CRC send value or receive value (API_ID(0x0025U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `crc` \\[in\\]: SPI crc value only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_CRC_TX: get transmit crc value
  - 取值/补充：SPI_CRC_RX: get receive crc value
**返回值：**
- 32-bit CRC value

定义位置：[gd32h73x_75x_spi.h:639](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L639)；[gd32h73x_75x_spi.c:866](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L866)。

### `spi_crc_full_size_enable`

```c
void spi_crc_full_size_enable(uint32_t spi_periph);
```

**说明：** enable SPI CRC full size(33 bit or 17 bit) polynomial (API_ID(0x0026U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:641](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L641)；[gd32h73x_75x_spi.c:885](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L885)。

### `spi_crc_full_size_disable`

```c
void spi_crc_full_size_disable(uint32_t spi_periph);
```

**说明：** disable SPI CRC full size(33 bit or 17 bit) polynomial (API_ID(0x0027U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:643](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L643)；[gd32h73x_75x_spi.c:896](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L896)。

### `spi_tcrc_init_pattern`

```c
void spi_tcrc_init_pattern(uint32_t spi_periph, uint32_t init_pattern);
```

**说明：** configure SPI TCRC init pattern (API_ID(0x0028U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `init_pattern` \\[in\\]: SPI crc value only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_TCRC_INIT_1: use all 1 pattern
  - 取值/补充：SPI_TCRC_INIT_0: use all 0 pattern
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:645](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L645)；[gd32h73x_75x_spi.c:911](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L911)。

### `spi_rcrc_init_pattern`

```c
void spi_rcrc_init_pattern(uint32_t spi_periph, uint32_t init_pattern);
```

**说明：** configure SPI RCRC init pattern (API_ID(0x0029U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `init_pattern` \\[in\\]: SPI crc value only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_RCRC_INIT_1: use all 1 pattern
  - 取值/补充：SPI_RCRC_INIT_0: use all 0 pattern
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:647](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L647)；[gd32h73x_75x_spi.c:932](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L932)。

### `spi_ti_mode_enable`

```c
void spi_ti_mode_enable(uint32_t spi_periph);
```

**说明：** enable SPI TI mode (API_ID(0x002AU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:651](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L651)；[gd32h73x_75x_spi.c:949](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L949)。

### `spi_ti_mode_disable`

```c
void spi_ti_mode_disable(uint32_t spi_periph);
```

**说明：** disable SPI TI mode (API_ID(0x002BU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:653](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L653)；[gd32h73x_75x_spi.c:960](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L960)。

### `spi_quad_enable`

```c
void spi_quad_enable(uint32_t spi_periph);
```

**说明：** enable quad wire SPI (API_ID(0x002CU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=3,4)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:657](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L657)；[gd32h73x_75x_spi.c:971](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L971)。

### `spi_quad_disable`

```c
void spi_quad_disable(uint32_t spi_periph);
```

**说明：** disable quad wire SPI (API_ID(0x002DU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=3,4)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:659](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L659)；[gd32h73x_75x_spi.c:982](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L982)。

### `spi_quad_write_enable`

```c
void spi_quad_write_enable(uint32_t spi_periph);
```

**说明：** enable quad wire SPI write (API_ID(0x002EU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=3,4)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:661](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L661)；[gd32h73x_75x_spi.c:993](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L993)。

### `spi_quad_read_enable`

```c
void spi_quad_read_enable(uint32_t spi_periph);
```

**说明：** enable quad wire SPI read (API_ID(0x002FU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=3,4)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:663](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L663)；[gd32h73x_75x_spi.c:1004](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1004)。

### `spi_underrun_operation`

```c
void spi_underrun_operation(uint32_t spi_periph, uint32_t ur_ope);
```

**说明：** slave transmitter underrun detected operation (API_ID(0x0030U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `ur_ope` \\[in\\]: underrun operation only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_CONFIG_REGISTER_PATTERN: slave send a constant value defined by the SPI_URDATA register
  - 取值/补充：SPI_CONFIG_LAST_RECEIVED: slave send the lastly data frame received from master
  - 取值/补充：SPI_CONFIG_LAST_TRANSMITTED: slave send its lastly transmitted data frame
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:667](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L667)；[gd32h73x_75x_spi.c:1020](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1020)。

### `spi_underrun_config`

```c
void spi_underrun_config(uint32_t spi_periph, uint32_t ur_cfg);
```

**说明：** configure slave transmitter underrun detected (API_ID(0x0031U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `ur_cfg` \\[in\\]: underrun config only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_DETECT_BEGIN_DATA_FRAME: underrun detected at start of data frame (no bit 1 protection)
  - 取值/补充：SPI_DETECT_END_DATA_FRAME: underrun detected at end of last data frame
  - 取值/补充：SPI_DETECT_BEGIN_ACTIVE_NSS: underrun detected at start of NSS signal
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:669](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L669)；[gd32h73x_75x_spi.c:1041](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1041)。

### `spi_underrun_data_config`

```c
void spi_underrun_data_config(uint32_t spi_periph, uint32_t udata);
```

**说明：** configure underrun data at slave mode (API_ID(0x0032U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `udata` \\[in\\]: underrun data it can be 0-0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:671](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L671)；[gd32h73x_75x_spi.c:1059](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1059)。

### `spi_suspend_mode_config`

```c
void spi_suspend_mode_config(uint32_t spi_periph, uint32_t sus_mode);
```

**说明：** configure SPI suspend in receive mode (API_ID(0x0033U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `sus_mode` \\[in\\]: suspend mode only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_AUTO_SUSPEND: until the overrun condition is reached, the SPI stream is suspended in the full RxFIFO state
  - 取值/补充：SPI_CONTINUOUS: SPI stream/clock generation is continuous whether or not an overrun occurs
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:675](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L675)；[gd32h73x_75x_spi.c:1075](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1075)。

### `spi_suspend_request`

```c
void spi_suspend_request(uint32_t spi_periph);
```

**说明：** SPI master mode suspend request (API_ID(0x0034U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:677](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L677)；[gd32h73x_75x_spi.c:1092](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1092)。

### `spi_related_ios_af_enable`

```c
void spi_related_ios_af_enable(uint32_t spi_periph);
```

**说明：** enable SPI related IOs AF (API_ID(0x0035U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:681](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L681)；[gd32h73x_75x_spi.c:1103](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1103)。

### `spi_related_ios_af_disable`

```c
void spi_related_ios_af_disable(uint32_t spi_periph);
```

**说明：** disable SPI related IOs AF (API_ID(0x0036U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:683](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L683)；[gd32h73x_75x_spi.c:1114](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1114)。

### `spi_af_gpio_control`

```c
void spi_af_gpio_control(uint32_t spi_periph, uint32_t ctl);
```

**说明：** SPI af gpio control (API_ID(0x0037U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `ctl` \\[in\\]: gpio control bit only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_GPIO_CONTROL: SPI always control all associated GPIO
  - 取值/补充：SPI_GPIO_FREE: SPI do not control GPIO when disabled
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:685](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L685)；[gd32h73x_75x_spi.c:1129](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1129)。

### `spi_i2s_interrupt_enable`

```c
void spi_i2s_interrupt_enable(uint32_t spi_periph, uint32_t interrupt);
```

**说明：** enable SPI and I2S interrupt (API_ID(0x0038U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `interrupt` \\[in\\]: SPI/I2S interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：SPI_I2S_INT_RP: RP interrupt
  - 取值/补充：SPI_I2S_INT_TP: TP interrupt
  - 取值/补充：SPI_I2S_INT_DP: DP interrupt
  - 取值/补充：SPI_I2S_INT_ESTC: end of transfer or suspend or TxFIFO clear interrupt
  - 取值/补充：SPI_I2S_INT_TXF: transmission filled interrupt
  - 取值/补充：SPI_I2S_INT_TXURE: underrun error interrupt
  - 取值/补充：SPI_I2S_INT_RXORE: overrun error interrupt
  - 取值/补充：SPI_I2S_INT_CRCER: CRC error interrupt
  - 取值/补充：SPI_I2S_INT_FE: TI frame error interrupt
  - 取值/补充：SPI_I2S_INT_CONFE: mode error interrupt
  - 取值/补充：SPI_I2S_INT_TXSERF: TXSER reload interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:689](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L689)；[gd32h73x_75x_spi.c:1159](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1159)。

### `spi_i2s_interrupt_disable`

```c
void spi_i2s_interrupt_disable(uint32_t spi_periph, uint32_t interrupt);
```

**说明：** disable SPI and I2S interrupt (API_ID(0x0039U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `interrupt` \\[in\\]: SPI/I2S interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：SPI_I2S_INT_RP: RP interrupt
  - 取值/补充：SPI_I2S_INT_TP: TP interrupt
  - 取值/补充：SPI_I2S_INT_DP: DP interrupt
  - 取值/补充：SPI_I2S_INT_ESTC: end of transfer or suspend or TXFIFO clear interrupt
  - 取值/补充：SPI_I2S_INT_TXF: transmission filled interrupt
  - 取值/补充：SPI_I2S_INT_TXURE: underrun error interrupt
  - 取值/补充：SPI_I2S_INT_RXORE: overrun error interrupt
  - 取值/补充：SPI_I2S_INT_CRCER: CRC error interrupt
  - 取值/补充：SPI_I2S_INT_FE: TI frame error interrupt
  - 取值/补充：SPI_I2S_INT_CONFE: mode error interrupt
  - 取值/补充：SPI_I2S_INT_TXSERF: TXSER reload interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:691](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L691)；[gd32h73x_75x_spi.c:1183](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1183)。

### `spi_i2s_interrupt_flag_get`

```c
FlagStatus spi_i2s_interrupt_flag_get(uint32_t spi_periph, uint32_t interrupt);
```

**说明：** get SPI and I2S interrupt flag status (API_ID(0x003AU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `interrupt` \\[in\\]: SPI/I2S interrupt flag status one or more parameters can be selected which are shown as below:
  - 取值/补充：SPI_I2S_INT_FLAG_RP: RP interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_TP: TP interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_DP: DP interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_ET: end of transfer or receive interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_TXF: transmission filled interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_TXURERR: underrun error interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_RXORERR: overrun error interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_CRCERR: CRC error interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_FERR: TI frame error interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_CONFERR: mode error interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_TXSERF: TXSER reload interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_SPD: suspend interrupt flag
  - 取值/补充：SPI_I2S_INT_FLAG_TC: TxFIFO clear interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_spi.h:693](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L693)；[gd32h73x_75x_spi.c:1209](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1209)。

### `spi_i2s_flag_get`

```c
FlagStatus spi_i2s_flag_get(uint32_t spi_periph, uint32_t flag);
```

**说明：** get SPI and I2S flag status (API_ID(0x003BU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `flag` \\[in\\]: SPI/I2S flag status one or more parameters can be selected which are shown as below:
  - 取值/补充：SPI_FLAG_RP: RP flag
  - 取值/补充：SPI_FLAG_TP: TP flag
  - 取值/补充：SPI_FLAG_DP: DP flag
  - 取值/补充：SPI_FLAG_ET: end of transfer or receive flag
  - 取值/补充：SPI_FLAG_TXF: transmission filled flag
  - 取值/补充：SPI_FLAG_TXURERR: underrun error flag
  - 取值/补充：SPI_FLAG_RXORERR: overrun error flag
  - 取值/补充：SPI_FLAG_CRCERR: CRC error flag
  - 取值/补充：SPI_FLAG_FERR: TI frame error flag
  - 取值/补充：SPI_FLAG_CONFERR: mode error flag
  - 取值/补充：SPI_FLAG_TXSERF: TXSER reload flag
  - 取值/补充：SPI_FLAG_SPD: suspend flag
  - 取值/补充：SPI_FLAG_TC: TxFIFO clear flag
  - 取值/补充：SPI_FLAG_RWNE: the word of RXFIFO is not empty flag
  - 取值/补充：I2S_FLAG_RP: RP flag
  - 取值/补充：I2S_FLAG_TP: TP flag
  - 取值/补充：I2S_FLAG_DP: DP flag
  - 取值/补充：I2S_FLAG_ET: end of transfer or receive flag
  - 取值/补充：I2S_FLAG_TXF: transmission filled flag
  - 取值/补充：I2S_FLAG_TXURERR: underrun error flag
  - 取值/补充：I2S_FLAG_RXORERR: overrun error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_spi.h:695](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L695)；[gd32h73x_75x_spi.c:1253](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1253)。

### `spi_i2s_flag_clear`

```c
void spi_i2s_flag_clear(uint32_t spi_periph, uint32_t flag);
```

**说明：** clear SPI and I2S flag (API_ID(0x003CU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `flag` \\[in\\]: SPI/I2S flag status one or more parameters can be selected which are shown as below:
  - 取值/补充：SPI_STATC_ETC: clear the end of transfer flag
  - 取值/补充：SPI_STATC_TXFC: clear the send transmission filled flag
  - 取值/补充：SPI_STATC_TXURERRC: clear the transmission underrun error flag
  - 取值/补充：SPI_STATC_RXORERRC: clear the reception overrun error flag
  - 取值/补充：SPI_STATC_CRCERRC: clear the CRC error flag
  - 取值/补充：SPI_STATC_FERRC: clear the SPI TI format error flag
  - 取值/补充：SPI_STATC_CONFERRC: clear the configuration error flag
  - 取值/补充：SPI_STATC_TXSERFC: clear the TXSERF flag
  - 取值/补充：SPI_STATC_SPDC: clear the suspend flag
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:697](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L697)；[gd32h73x_75x_spi.c:1281](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1281)。

### `spi_i2s_rxfifo_plevel_get`

```c
uint32_t spi_i2s_rxfifo_plevel_get(uint32_t spi_periph);
```

**说明：** get SPI and I2S RXFIFO packing level (API_ID(0x003DU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- 2-bit RXFIFO packing data frame number

定义位置：[gd32h73x_75x_spi.h:699](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L699)；[gd32h73x_75x_spi.c:1292](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1292)。

### `spi_i2s_remain_data_num_get`

```c
uint32_t spi_i2s_remain_data_num_get(uint32_t spi_periph);
```

**说明：** get SPI and I2S remaining data frames number in the TXSIZE session (API_ID(0x003EU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- 32-bit value

定义位置：[gd32h73x_75x_spi.h:701](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L701)；[gd32h73x_75x_spi.c:1305](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1305)。

### `spi_fifo_threshold_level_set`

```c
void spi_fifo_threshold_level_set(uint32_t spi_periph, uint32_t fifo_thl);
```

**说明：** set SPI FIFO threshold level (API_ID(0x003FU))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
- `fifo_thl` \\[in\\]: SPI_FIFO_TH_01DATA, SPI_FIFO_TH_02DATA, SPI_FIFO_TH_03DATA, SPI_FIFO_TH_04DATA,
  SPI_FIFO_TH_05DATA, SPI_FIFO_TH_06DATA, SPI_FIFO_TH_07DATA, SPI_FIFO_TH_08DATA, SPI_FIFO_TH_09DATA,
  SPI_FIFO_TH_10DATA, SPI_FIFO_TH_11DATA, SPI_FIFO_TH_12DATA, SPI_FIFO_TH_13DATA, SPI_FIFO_TH_14DATA,
  SPI_FIFO_TH_15DATA, SPI_FIFO_TH_16DATA
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:705](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L705)；[gd32h73x_75x_spi.c:1324](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1324)。

### `spi_word_access_enable`

```c
void spi_word_access_enable(uint32_t spi_periph);
```

**说明：** enable SPI word access (API_ID(0x0040U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:707](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L707)；[gd32h73x_75x_spi.c:1336](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1336)。

### `spi_word_access_disable`

```c
void spi_word_access_disable(uint32_t spi_periph);
```

**说明：** disable SPI word access (API_ID(0x0041U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:709](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L709)；[gd32h73x_75x_spi.c:1347](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1347)。

### `spi_byte_access_enable`

```c
void spi_byte_access_enable(uint32_t spi_periph);
```

**说明：** enable SPI byte access (API_ID(0x0042U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:711](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L711)；[gd32h73x_75x_spi.c:1358](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1358)。

### `spi_byte_access_disable`

```c
void spi_byte_access_disable(uint32_t spi_periph);
```

**说明：** disable SPI byte access (API_ID(0x0043U))
**参数：**
- `spi_periph` \\[in\\]: SPIx(x=0,1,2,3,4,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_spi.h:713](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L713)；[gd32h73x_75x_spi.c:1369](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_spi.c#L1369)。

## 宏、寄存器与常量

共 372 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `SPI0` | `(SPI_BASE + 0x0000F800U)` | — | \[40\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L40) |
| `SPI1` | `SPI_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L41) |
| `SPI2` | `(SPI_BASE + 0x00000400U)` | — | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L42) |
| `SPI3` | `(SPI_BASE + 0x0000FC00U)` | — | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L43) |
| `SPI4` | `(SPI_BASE + 0x00011800U)` | — | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L44) |
| `SPI5` | `(SPI_BASE + 0x00010000U)` | — | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L45) |
| `SPI_CTL0(spix)` | `REG32((spix) + 0x00U)` | SPI control register 0 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L48) |
| `SPI_CTL1(spix)` | `REG32((spix) + 0x04U)` | SPI control register 1 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L49) |
| `SPI_CFG0(spix)` | `REG32((spix) + 0x08U)` | SPI configuration register 0 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L50) |
| `SPI_CFG1(spix)` | `REG32((spix) + 0x0CU)` | SPI configuration register 1 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L51) |
| `SPI_INT(spix)` | `REG32((spix) + 0x10U)` | SPI interrupt register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L52) |
| `SPI_STAT(spix)` | `REG32((spix) + 0x14U)` | SPI status register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L53) |
| `SPI_STATC(spix)` | `REG32((spix) + 0x18U)` | SPI interrupt/status flags clear register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L54) |
| `SPI_TDATA(spix)` | `REG32((spix) + 0x20U)` | SPI data transfer register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L55) |
| `SPI_RDATA(spix)` | `REG32((spix) + 0x30U)` | SPI data receive register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L56) |
| `SPI_CRCPOLY(spix)` | `REG32((spix) + 0x40U)` | SPI CRC polynomial register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L57) |
| `SPI_TCRC(spix)` | `REG32((spix) + 0x44U)` | SPI TX CRC register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L58) |
| `SPI_RCRC(spix)` | `REG32((spix) + 0x48U)` | SPI RX CRC register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L59) |
| `SPI_URDATA(spix)` | `REG32((spix) + 0x4CU)` | SPI underrun data register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L60) |
| `SPI_I2SCTL(spix)` | `REG32((spix) + 0x50U)` | I2S control register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L61) |
| `SPI_QCTL(spix)` | `REG32((spix) + 0x80U)` | quad_SPI mode control register(for SPI3/4) | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L62) |
| `SPI_RXDLYCK(spix)` | `REG32((spix) + 0xFCU)` | SPI receive clock delay register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L63) |
| `SPI_CTL0_SPIEN` | `BIT(0)` | SPI enable | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L67) |
| `SPI_CTL0_MASP` | `BIT(8)` | the master is suspended automatically in receive mode | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L68) |
| `SPI_CTL0_MSTART` | `BIT(9)` | master start transfer | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L69) |
| `SPI_CTL0_MSPDR` | `BIT(10)` | suspend request in SPI master mode | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L70) |
| `SPI_CTL0_NSSI` | `BIT(12)` | the input level to internal NSS signal | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L71) |
| `SPI_CTL0_CRCFS` | `BIT(13)` | full scale CRC polynomial configuration | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L72) |
| `SPI_CTL0_RXCRCI` | `BIT(14)` | the receiver CRC initialization configuration | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L73) |
| `SPI_CTL0_TXCRCI` | `BIT(15)` | the transmitter CRC initialization configuration | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L74) |
| `SPI_CTL0_IOAFEN` | `BIT(16)` | related IOs AF configuration enable | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L75) |
| `SPI_CFG0_DZ` | `BITS(0,4)` | data size | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L78) |
| `SPI_CFG0_FIFOLVL` | `BITS(5,8)` | FIFO threshold level | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L79) |
| `SPI_CFG0_TXUROP` | `BITS(9,10)` | operation of slave transmitter when underrun detected | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L80) |
| `SPI_CFG0_TXURDT` | `BITS(11,12)` | detection of underrun error at slave transmitter | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L81) |
| `SPI_CFG0_DMAREN` | `BIT(14)` | receive buffer DMA enable | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L82) |
| `SPI_CFG0_DMATEN` | `BIT(15)` | transmit buffer DMA enable | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L83) |
| `SPI_CFG0_CRCSZ` | `BITS(16,20)` | CRC size | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L84) |
| `SPI_CFG0_CRCEN` | `BIT(22)` | CRC calculation enable | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L85) |
| `SPI_CFG0_BYTEN` | `BIT(23)` | byte access enable | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L86) |
| `SPI_CFG0_WORDEN` | `BIT(24)` | word access enable | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L87) |
| `SPI_CFG0_PSC` | `BITS(28,30)` | master clock prescaler selection | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L88) |
| `SPI_CFG1_MSSD` | `BITS(0,3)` | delay between active edge of NSS and start transfer or receive data in SPI master mode | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L91) |
| `SPI_CFG1_MDFD` | `BITS(4,7)` | delay between the data frames in SPI master mode | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L92) |
| `SPI_CFG1_SWPMIO` | `BIT(15)` | MOSI and MISO pin swap | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L93) |
| `SPI_CFG1_RO` | `BIT(16)` | receive only | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L94) |
| `SPI_CFG1_BDOEN` | `BIT(17)` | bidirectional transmit output enable | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L95) |
| `SPI_CFG1_BDEN` | `BIT(18)` | bidirectional enable | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L96) |
| `SPI_CFG1_TMOD` | `BIT(21)` | SPI TI mode enable | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L97) |
| `SPI_CFG1_MSTMOD` | `BIT(22)` | Master mode enable | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L98) |
| `SPI_CFG1_LF` | `BIT(23)` | LSB first mode | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L99) |
| `SPI_CFG1_CKPH` | `BIT(24)` | clock phase selection | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L100) |
| `SPI_CFG1_CKPL` | `BIT(25)` | clock polarity selection | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L101) |
| `SPI_CFG1_NSSIM` | `BIT(26)` | NSS input signal manage mode | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L102) |
| `SPI_CFG1_NSSIOPL` | `BIT(28)` | NSS pin input/output polarity selection | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L103) |
| `SPI_CFG1_NSSDRV` | `BIT(29)` | NSS pin output enable in master mode | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L104) |
| `SPI_CFG1_NSSCTL` | `BIT(30)` | NSS pin output control in master mode | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L105) |
| `SPI_CFG1_AFCTL` | `BIT(31)` | AF GPIOs control | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L106) |
| `SPI_INT_RPIE` | `BIT(0)` | RP interrupt enable | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L109) |
| `SPI_INT_TPIE` | `BIT(1)` | TP interrupt enable | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L110) |
| `SPI_INT_DPIE` | `BIT(2)` | DP interrupt enable | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L111) |
| `SPI_INT_ESTCIE` | `BIT(3)` | end of transfer or suspend or TXFIFO clear interrupt enable | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L112) |
| `SPI_INT_TXFIE` | `BIT(4)` | transmission filled interrupt enable | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L113) |
| `SPI_INT_TXUREIE` | `BIT(5)` | underrun error interrupt enable | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L114) |
| `SPI_INT_RXOREIE` | `BIT(6)` | overrun error interrupt enable | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L115) |
| `SPI_INT_CRCERIE` | `BIT(7)` | CRC error interrupt enable | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L116) |
| `SPI_INT_FEIE` | `BIT(8)` | TI frame error interrupt enable | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L117) |
| `SPI_INT_CONFEIE` | `BIT(9)` | SPI configuration error interrupt enable | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L118) |
| `SPI_INT_TXSERFIE` | `BIT(10)` | TXSER reload interrupt enable | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L119) |
| `SPI_STAT_RP` | `BIT(0)` | RxFIFO packet space available flag | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L122) |
| `SPI_STAT_TP` | `BIT(1)` | TxFIFO packet space available flag | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L123) |
| `SPI_STAT_DP` | `BIT(2)` | duplex packet | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L124) |
| `SPI_STAT_ET` | `BIT(3)` | End of transmission/reception flag | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L125) |
| `SPI_STAT_TXF` | `BIT(4)` | TxFIFO transmission has been filled | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L126) |
| `SPI_STAT_TXURERR` | `BIT(5)` | transmission underrun error | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L127) |
| `SPI_STAT_RXORERR` | `BIT(6)` | reception overrun error | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L128) |
| `SPI_STAT_CRCERR` | `BIT(7)` | SPI CRC error | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L129) |
| `SPI_STAT_FERR` | `BIT(8)` | SPI TI format error | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L130) |
| `SPI_STAT_CONFERR` | `BIT(9)` | SPI configuration error | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L131) |
| `SPI_STAT_TXSERF` | `BIT(10)` | The additional SPI data has been reloaded | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L132) |
| `SPI_STAT_SPD` | `BIT(11)` | suspend flsg | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L133) |
| `SPI_STAT_TC` | `BIT(12)` | TxFIFO transmission complete flag | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L134) |
| `SPI_STAT_RPLVL` | `BITS(13,14)` | RxFIFO packing level | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L135) |
| `SPI_STAT_RWNE` | `BIT(15)` | the word of RXFIFO is not empty | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L136) |
| `SPI_STAT_CTXSIZE` | `BITS(16,31)` | the number of data frames remaining in the TXSIZE session | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L137) |
| `SPI_STATC_ETC` | `BIT(3)` | Clear the end of transmission/reception flag | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L140) |
| `SPI_STATC_TXFC` | `BIT(4)` | Clear the TxFIFO transmission filled flag | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L141) |
| `SPI_STATC_TXURERRC` | `BIT(5)` | clear the transmission underrun error flag | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L142) |
| `SPI_STATC_RXORERRC` | `BIT(6)` | clear the reception overrun error flag | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L143) |
| `SPI_STATC_CRCERRC` | `BIT(7)` | clear the CRC error flag | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L144) |
| `SPI_STATC_FERRC` | `BIT(8)` | clear the SPI TI format error flag | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L145) |
| `SPI_STATC_CONFERRC` | `BIT(9)` | clear the configuration error flag | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L146) |
| `SPI_STATC_TXSERFC` | `BIT(10)` | clear the TXSERF flag | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L147) |
| `SPI_STATC_SPDC` | `BIT(11)` | clear the suspend flag | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L148) |
| `SPI_TDATA_TDATA` | `BITS(0,31)` | data transfer register | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L151) |
| `SPI_RDATA_RDATA` | `BITS(0,31)` | data receive register | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L154) |
| `SPI_CRCPOLY_CRCPOLY` | `BITS(0,31)` | CRC polynomial register | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L157) |
| `SPI_TCRC_TCRC` | `BITS(0,31)` | Tx CRC register | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L160) |
| `SPI_RCRC_RCRC` | `BITS(0,31)` | Rx CRC register | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L163) |
| `SPI_URDATA_URDATA` | `BITS(0,31)` | transmission underrun data at slave mode | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L166) |
| `SPI_I2SCTL_CHLEN` | `BIT(0)` | channel length | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L169) |
| `SPI_I2SCTL_DTLEN` | `BITS(1,2)` | data length | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L170) |
| `SPI_I2SCTL_CKPL` | `BIT(3)` | idle state clock polarity | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L171) |
| `SPI_I2SCTL_I2SSTD` | `BITS(4,5)` | I2S standard selection | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L172) |
| `SPI_I2SCTL_PCMSMOD` | `BIT(7)` | PCM frame synchronization mode | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L173) |
| `SPI_I2SCTL_I2SOPMOD` | `BITS(8,9)` | I2S operation mode | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L174) |
| `SPI_I2SCTL_I2SEN` | `BIT(10)` | I2S enable | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L175) |
| `SPI_I2SCTL_I2SSEL` | `BIT(11)` | I2S mode selection | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L176) |
| `SPI_I2SCTL_DIV` | `BITS(16,23)` | dividing factor for the prescaler | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L177) |
| `SPI_I2SCTL_OF` | `BIT(24)` | odd factor for the prescaler | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L178) |
| `SPI_I2SCTL_MCKOEN` | `BIT(25)` | I2S_MCK output enable | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L179) |
| `SPI_I2SCTL_I2SCH` | `BIT(31)` | I2S Channel side | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L180) |
| `SPI_QCTL_QMOD` | `BIT(0)` | quad-SPI mode enable | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L183) |
| `SPI_QCTL_QRD` | `BIT(1)` | quad-SPI mode read select | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L184) |
| `SPI_RXDLYCK_SRXD` | `BITS(0,4)` | slave mode receive clock delay units | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L187) |
| `SPI_RXDLYCK_SRXDEN` | `BIT(5)` | slave mode receive clock delay enable | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L188) |
| `SPI_RXDLYCK_MRXD` | `BITS(6,10)` | master mode receive clock delay units | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L189) |
| `SPI_RXDLYCK_MRXDEN` | `BIT(11)` | master mode receive clock delay enable | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L190) |
| `SPI_AUTO_SUSPEND` | `SPI_CTL0_MASP` | until the overrun condition is reached, the SPI stream is suspended in the full RxFIFO state | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L206) |
| `SPI_CONTINUOUS` | `((uint32_t)0x00000000U)` | SPI stream/clock generation is continuous whether or not an overrun occurs | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L207) |
| `SPI_TRANS_START` | `SPI_CTL0_MSTART` | the master transmission is occurring, or has been temporarily suspended by automatic suspend | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L210) |
| `SPI_TRANS_IDLE` | `((uint32_t)0x00000000U)` | the master transfer is idle status | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L211) |
| `SPI_NSS_LEVEL_HIGH` | `SPI_CTL0_NSSI` | NSS pin is pulled high | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L214) |
| `SPI_NSS_LEVEL_LOW` | `((uint32_t)0x00000000U)` | NSS pin is pulled low | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L215) |
| `SPI_TCRC_INIT_1` | `SPI_CTL0_TXCRCI` | use all 1 pattern | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L218) |
| `SPI_TCRC_INIT_0` | `((uint32_t)0x00000000U)` | use all 0 pattern | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L219) |
| `SPI_RCRC_INIT_1` | `SPI_CTL0_RXCRCI` | use all 1 pattern | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L222) |
| `SPI_RCRC_INIT_0` | `((uint32_t)0x00000000U)` | use all 0 pattern | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L223) |
| `CFG0_DZ(regval)` | `(BITS(0,4) & ((uint32_t)(regval) << 0))` | — | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L226) |
| `SPI_DATASIZE_4BIT` | `CFG0_DZ(3)` | SPI data frame size is 4-bit | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L227) |
| `SPI_DATASIZE_5BIT` | `CFG0_DZ(4)` | SPI data frame size is 5-bit | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L228) |
| `SPI_DATASIZE_6BIT` | `CFG0_DZ(5)` | SPI data frame size is 6-bit | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L229) |
| `SPI_DATASIZE_7BIT` | `CFG0_DZ(6)` | SPI data frame size is 7-bit | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L230) |
| `SPI_DATASIZE_8BIT` | `CFG0_DZ(7)` | SPI data frame size is 8-bit | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L231) |
| `SPI_DATASIZE_9BIT` | `CFG0_DZ(8)` | SPI data frame size is 9-bit | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L232) |
| `SPI_DATASIZE_10BIT` | `CFG0_DZ(9)` | SPI data frame size is 10-bit | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L233) |
| `SPI_DATASIZE_11BIT` | `CFG0_DZ(10)` | SPI data frame size is 11-bit | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L234) |
| `SPI_DATASIZE_12BIT` | `CFG0_DZ(11)` | SPI data frame size is 12-bit | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L235) |
| `SPI_DATASIZE_13BIT` | `CFG0_DZ(12)` | SPI data frame size is 13-bit | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L236) |
| `SPI_DATASIZE_14BIT` | `CFG0_DZ(13)` | SPI data frame size is 14-bit | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L237) |
| `SPI_DATASIZE_15BIT` | `CFG0_DZ(14)` | SPI data frame size is 15-bit | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L238) |
| `SPI_DATASIZE_16BIT` | `CFG0_DZ(15)` | SPI data frame size is 16-bit | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L239) |
| `SPI_DATASIZE_17BIT` | `CFG0_DZ(16)` | SPI data frame size is 17-bit | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L240) |
| `SPI_DATASIZE_18BIT` | `CFG0_DZ(17)` | SPI data frame size is 18-bit | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L241) |
| `SPI_DATASIZE_19BIT` | `CFG0_DZ(18)` | SPI data frame size is 19-bit | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L242) |
| `SPI_DATASIZE_20BIT` | `CFG0_DZ(19)` | SPI data frame size is 20-bit | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L243) |
| `SPI_DATASIZE_21BIT` | `CFG0_DZ(20)` | SPI data frame size is 21-bit | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L244) |
| `SPI_DATASIZE_22BIT` | `CFG0_DZ(21)` | SPI data frame size is 22-bit | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L245) |
| `SPI_DATASIZE_23BIT` | `CFG0_DZ(22)` | SPI data frame size is 23-bit | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L246) |
| `SPI_DATASIZE_24BIT` | `CFG0_DZ(23)` | SPI data frame size is 24-bit | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L247) |
| `SPI_DATASIZE_25BIT` | `CFG0_DZ(24)` | SPI data frame size is 25-bit | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L248) |
| `SPI_DATASIZE_26BIT` | `CFG0_DZ(25)` | SPI data frame size is 26-bit | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L249) |
| `SPI_DATASIZE_27BIT` | `CFG0_DZ(26)` | SPI data frame size is 27-bit | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L250) |
| `SPI_DATASIZE_28BIT` | `CFG0_DZ(27)` | SPI data frame size is 28-bit | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L251) |
| `SPI_DATASIZE_29BIT` | `CFG0_DZ(28)` | SPI data frame size is 29-bit | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L252) |
| `SPI_DATASIZE_30BIT` | `CFG0_DZ(29)` | SPI data frame size is 30-bit | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L253) |
| `SPI_DATASIZE_31BIT` | `CFG0_DZ(30)` | SPI data frame size is 31-bit | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L254) |
| `SPI_DATASIZE_32BIT` | `CFG0_DZ(31)` | SPI data frame size is 32-bit | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L255) |
| `CFG0_FIFOLVL(regval)` | `(BITS(5,8) & ((uint32_t)(regval) << 5))` | — | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L258) |
| `SPI_FIFO_TH_01DATA` | `CFG0_FIFOLVL(0)` | set FIFO threshold level = 1-data frame | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L259) |
| `SPI_FIFO_TH_02DATA` | `CFG0_FIFOLVL(1)` | set FIFO threshold level = 2-data frame | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L260) |
| `SPI_FIFO_TH_03DATA` | `CFG0_FIFOLVL(2)` | set FIFO threshold level = 3-data frame | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L261) |
| `SPI_FIFO_TH_04DATA` | `CFG0_FIFOLVL(3)` | set FIFO threshold level = 4-data frame | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L262) |
| `SPI_FIFO_TH_05DATA` | `CFG0_FIFOLVL(4)` | set FIFO threshold level = 5-data frame | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L263) |
| `SPI_FIFO_TH_06DATA` | `CFG0_FIFOLVL(5)` | set FIFO threshold level = 6-data frame | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L264) |
| `SPI_FIFO_TH_07DATA` | `CFG0_FIFOLVL(6)` | set FIFO threshold level = 7-data frame | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L265) |
| `SPI_FIFO_TH_08DATA` | `CFG0_FIFOLVL(7)` | set FIFO threshold level = 8-data frame | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L266) |
| `SPI_FIFO_TH_09DATA` | `CFG0_FIFOLVL(8)` | set FIFO threshold level = 9-data frame | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L267) |
| `SPI_FIFO_TH_10DATA` | `CFG0_FIFOLVL(9)` | set FIFO threshold level = 10-data frame | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L268) |
| `SPI_FIFO_TH_11DATA` | `CFG0_FIFOLVL(10)` | set FIFO threshold level = 11-data frame | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L269) |
| `SPI_FIFO_TH_12DATA` | `CFG0_FIFOLVL(11)` | set FIFO threshold level = 12-data frame | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L270) |
| `SPI_FIFO_TH_13DATA` | `CFG0_FIFOLVL(12)` | set FIFO threshold level = 13-data frame | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L271) |
| `SPI_FIFO_TH_14DATA` | `CFG0_FIFOLVL(13)` | set FIFO threshold level = 14-data frame | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L272) |
| `SPI_FIFO_TH_15DATA` | `CFG0_FIFOLVL(14)` | set FIFO threshold level = 15-data frame | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L273) |
| `SPI_FIFO_TH_16DATA` | `CFG0_FIFOLVL(15)` | set FIFO threshold level = 16-data frame | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L274) |
| `CFG0_TXUROP(regval)` | `(BITS(9,10) & ((uint32_t)(regval) << 9))` | — | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L277) |
| `SPI_CONFIG_REGISTER_PATTERN` | `CFG0_TXUROP(0)` | slave send a constant value defined by the SPI_URDATA register | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L278) |
| `SPI_CONFIG_LAST_RECEIVED` | `CFG0_TXUROP(1)` | slave send the data frame received from master lastly | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L279) |
| `SPI_CONFIG_LAST_TRANSMITTED` | `CFG0_TXUROP(2)` | Slave send the data frame which is lastly transmitted by itself | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L280) |
| `CFG0_TXURDT(regval)` | `(BITS(11,12) & ((uint32_t)(regval) << 11))` | — | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L283) |
| `SPI_DETECT_BEGIN_DATA_FRAME` | `CFG0_TXURDT(0)` | underrun detected at start of data frame (no bit 1 protection) | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L284) |
| `SPI_DETECT_END_DATA_FRAME` | `CFG0_TXURDT(1)` | underrun detected at end of last data frame | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L285) |
| `SPI_DETECT_BEGIN_ACTIVE_NSS` | `CFG0_TXURDT(2)` | underrun detected at start of NSS signal | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L286) |
| `CFG0_CRCSZ(regval)` | `(BITS(16,20) & ((uint32_t)(regval) << 16))` | — | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L289) |
| `SPI_CRCSIZE_4BIT` | `CFG0_CRCSZ(3)` | SPI crc size is 4-bit | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L290) |
| `SPI_CRCSIZE_5BIT` | `CFG0_CRCSZ(4)` | SPI crc size is 5-bit | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L291) |
| `SPI_CRCSIZE_6BIT` | `CFG0_CRCSZ(5)` | SPI crc size is 6-bit | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L292) |
| `SPI_CRCSIZE_7BIT` | `CFG0_CRCSZ(6)` | SPI crc size is 7-bit | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L293) |
| `SPI_CRCSIZE_8BIT` | `CFG0_CRCSZ(7)` | SPI crc size is 8-bit | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L294) |
| `SPI_CRCSIZE_9BIT` | `CFG0_CRCSZ(8)` | SPI crc size is 9-bit | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L295) |
| `SPI_CRCSIZE_10BIT` | `CFG0_CRCSZ(9)` | SPI crc size is 10-bit | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L296) |
| `SPI_CRCSIZE_11BIT` | `CFG0_CRCSZ(10)` | SPI crc size is 11-bit | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L297) |
| `SPI_CRCSIZE_12BIT` | `CFG0_CRCSZ(11)` | SPI crc size is 12-bit | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L298) |
| `SPI_CRCSIZE_13BIT` | `CFG0_CRCSZ(12)` | SPI crc size is 13-bit | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L299) |
| `SPI_CRCSIZE_14BIT` | `CFG0_CRCSZ(13)` | SPI crc size is 14-bit | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L300) |
| `SPI_CRCSIZE_15BIT` | `CFG0_CRCSZ(14)` | SPI crc size is 15-bit | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L301) |
| `SPI_CRCSIZE_16BIT` | `CFG0_CRCSZ(15)` | SPI crc size is 16-bit | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L302) |
| `SPI_CRCSIZE_17BIT` | `CFG0_CRCSZ(16)` | SPI crc size is 17-bit | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L303) |
| `SPI_CRCSIZE_18BIT` | `CFG0_CRCSZ(17)` | SPI crc size is 18-bit | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L304) |
| `SPI_CRCSIZE_19BIT` | `CFG0_CRCSZ(18)` | SPI crc size is 19-bit | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L305) |
| `SPI_CRCSIZE_20BIT` | `CFG0_CRCSZ(19)` | SPI crc size is 20-bit | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L306) |
| `SPI_CRCSIZE_21BIT` | `CFG0_CRCSZ(20)` | SPI crc size is 21-bit | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L307) |
| `SPI_CRCSIZE_22BIT` | `CFG0_CRCSZ(21)` | SPI crc size is 22-bit | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L308) |
| `SPI_CRCSIZE_23BIT` | `CFG0_CRCSZ(22)` | SPI crc size is 23-bit | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L309) |
| `SPI_CRCSIZE_24BIT` | `CFG0_CRCSZ(23)` | SPI crc size is 24-bit | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L310) |
| `SPI_CRCSIZE_25BIT` | `CFG0_CRCSZ(24)` | SPI crc size is 25-bit | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L311) |
| `SPI_CRCSIZE_26BIT` | `CFG0_CRCSZ(25)` | SPI crc size is 26-bit | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L312) |
| `SPI_CRCSIZE_27BIT` | `CFG0_CRCSZ(26)` | SPI crc size is 27-bit | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L313) |
| `SPI_CRCSIZE_28BIT` | `CFG0_CRCSZ(27)` | SPI crc size is 28-bit | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L314) |
| `SPI_CRCSIZE_29BIT` | `CFG0_CRCSZ(28)` | SPI crc size is 29-bit | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L315) |
| `SPI_CRCSIZE_30BIT` | `CFG0_CRCSZ(29)` | SPI crc size is 30-bit | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L316) |
| `SPI_CRCSIZE_31BIT` | `CFG0_CRCSZ(30)` | SPI crc size is 31-bit | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L317) |
| `SPI_CRCSIZE_32BIT` | `CFG0_CRCSZ(31)` | SPI crc size is 32-bit | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L318) |
| `CFG0_PSC(regval)` | `(BITS(28,30) & ((uint32_t)(regval) << 28))` | — | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L321) |
| `SPI_PSC_2` | `CFG0_PSC(0)` | SPI clock prescale factor is 2 | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L322) |
| `SPI_PSC_4` | `CFG0_PSC(1)` | SPI clock prescale factor is 4 | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L323) |
| `SPI_PSC_8` | `CFG0_PSC(2)` | SPI clock prescale factor is 8 | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L324) |
| `SPI_PSC_16` | `CFG0_PSC(3)` | SPI clock prescale factor is 16 | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L325) |
| `SPI_PSC_32` | `CFG0_PSC(4)` | SPI clock prescale factor is 32 | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L326) |
| `SPI_PSC_64` | `CFG0_PSC(5)` | SPI clock prescale factor is 64 | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L327) |
| `SPI_PSC_128` | `CFG0_PSC(6)` | SPI clock prescale factor is 128 | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L328) |
| `SPI_PSC_256` | `CFG0_PSC(7)` | SPI clock prescale factor is 256 | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L329) |
| `CFG1_MSSD(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0))` | — | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L332) |
| `SPI_NSS_IDLENESS_00CYCLE` | `CFG1_MSSD(0)` | no delay between active edge of NSS and transmittion | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L333) |
| `SPI_NSS_IDLENESS_01CYCLE` | `CFG1_MSSD(1)` | 1 clock cycle delay between active edge of NSS and transmittion | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L334) |
| `SPI_NSS_IDLENESS_02CYCLE` | `CFG1_MSSD(2)` | 2 clock cycle delay between active edge of NSS and transmittion | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L335) |
| `SPI_NSS_IDLENESS_03CYCLE` | `CFG1_MSSD(3)` | 3 clock cycle delay between active edge of NSS and transmittion | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L336) |
| `SPI_NSS_IDLENESS_04CYCLE` | `CFG1_MSSD(4)` | 4 clock cycle delay between active edge of NSS and transmittion | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L337) |
| `SPI_NSS_IDLENESS_05CYCLE` | `CFG1_MSSD(5)` | 5 clock cycle delay between active edge of NSS and transmittion | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L338) |
| `SPI_NSS_IDLENESS_06CYCLE` | `CFG1_MSSD(6)` | 6 clock cycle delay between active edge of NSS and transmittion | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L339) |
| `SPI_NSS_IDLENESS_07CYCLE` | `CFG1_MSSD(7)` | 7 clock cycle delay between active edge of NSS and transmittion | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L340) |
| `SPI_NSS_IDLENESS_08CYCLE` | `CFG1_MSSD(8)` | 8 clock cycle delay between active edge of NSS and transmittion | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L341) |
| `SPI_NSS_IDLENESS_09CYCLE` | `CFG1_MSSD(9)` | 9 clock cycle delay between active edge of NSS and transmittion | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L342) |
| `SPI_NSS_IDLENESS_10CYCLE` | `CFG1_MSSD(10)` | 10 clock cycle delay between active edge of NSS and transmittion | \[343\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L343) |
| `SPI_NSS_IDLENESS_11CYCLE` | `CFG1_MSSD(11)` | 11 clock cycle delay between active edge of NSS and transmittion | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L344) |
| `SPI_NSS_IDLENESS_12CYCLE` | `CFG1_MSSD(12)` | 12 clock cycle delay between active edge of NSS and transmittion | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L345) |
| `SPI_NSS_IDLENESS_13CYCLE` | `CFG1_MSSD(13)` | 13 clock cycle delay between active edge of NSS and transmittion | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L346) |
| `SPI_NSS_IDLENESS_14CYCLE` | `CFG1_MSSD(14)` | 14 clock cycle delay between active edge of NSS and transmittion | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L347) |
| `SPI_NSS_IDLENESS_15CYCLE` | `CFG1_MSSD(15)` | 15 clock cycle delay between active edge of NSS and transmittion | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L348) |
| `CFG1_MDFD(regval)` | `(BITS(4,7) & ((uint32_t)(regval) << 4))` | — | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L351) |
| `SPI_DATA_IDLENESS_00CYCLE` | `CFG1_MDFD(0)` | no delay between data frames in SPI master mode | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L352) |
| `SPI_DATA_IDLENESS_01CYCLE` | `CFG1_MDFD(1)` | 1 clock cycle delay between data frames in SPI master mode | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L353) |
| `SPI_DATA_IDLENESS_02CYCLE` | `CFG1_MDFD(2)` | 2 clock cycle delay between data frames in SPI master mode | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L354) |
| `SPI_DATA_IDLENESS_03CYCLE` | `CFG1_MDFD(3)` | 3 clock cycle delay between data frames in SPI master mode | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L355) |
| `SPI_DATA_IDLENESS_04CYCLE` | `CFG1_MDFD(4)` | 4 clock cycle delay between data frames in SPI master mode | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L356) |
| `SPI_DATA_IDLENESS_05CYCLE` | `CFG1_MDFD(5)` | 5 clock cycle delay between data frames in SPI master mode | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L357) |
| `SPI_DATA_IDLENESS_06CYCLE` | `CFG1_MDFD(6)` | 6 clock cycle delay between data frames in SPI master mode | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L358) |
| `SPI_DATA_IDLENESS_07CYCLE` | `CFG1_MDFD(7)` | 7 clock cycle delay between data frames in SPI master mode | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L359) |
| `SPI_DATA_IDLENESS_08CYCLE` | `CFG1_MDFD(8)` | 8 clock cycle delay between data frames in SPI master mode | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L360) |
| `SPI_DATA_IDLENESS_09CYCLE` | `CFG1_MDFD(9)` | 9 clock cycle delay between data frames in SPI master mode | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L361) |
| `SPI_DATA_IDLENESS_10CYCLE` | `CFG1_MDFD(10)` | 10 clock cycle delay between data frames in SPI master mode | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L362) |
| `SPI_DATA_IDLENESS_11CYCLE` | `CFG1_MDFD(11)` | 11 clock cycle delay between data frames in SPI master mode | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L363) |
| `SPI_DATA_IDLENESS_12CYCLE` | `CFG1_MDFD(12)` | 12 clock cycle delay between data frames in SPI master mode | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L364) |
| `SPI_DATA_IDLENESS_13CYCLE` | `CFG1_MDFD(13)` | 13 clock cycle delay between data frames in SPI master mode | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L365) |
| `SPI_DATA_IDLENESS_14CYCLE` | `CFG1_MDFD(14)` | 14 clock cycle delay between data frames in SPI master mode | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L366) |
| `SPI_DATA_IDLENESS_15CYCLE` | `CFG1_MDFD(15)` | 15 clock cycle delay between data frames in SPI master mode | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L367) |
| `SPI_IO_SWAP` | `SPI_CFG1_SWPMIO` | SPI MOSI and MISO swap | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L370) |
| `SPI_IO_NORMAL` | `(~SPI_CFG1_SWPMIO)` | SPI MOSI and MISO no swap | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L371) |
| `SPI_BIDIRECTIONAL_TRANSMIT` | `SPI_CFG1_BDOEN` | SPI work in transmit-only mode | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L374) |
| `SPI_BIDIRECTIONAL_RECEIVE` | `(~SPI_CFG1_BDOEN)` | SPI work in receive-only mode | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L375) |
| `SPI_TRANSMODE_FULLDUPLEX` | `((uint32_t)0x00000000U)` | SPI receive and send data at fullduplex communication | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L378) |
| `SPI_TRANSMODE_RECEIVEONLY` | `SPI_CFG1_RO` | SPI only receive data | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L379) |
| `SPI_TRANSMODE_BDRECEIVE` | `SPI_CFG1_BDEN` | bidirectional receive data | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L380) |
| `SPI_TRANSMODE_BDTRANSMIT` | `(SPI_CFG1_BDEN \| SPI_CFG1_BDOEN)` | bidirectional transmit data | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L381) |
| `SPI_MASTER` | `SPI_CFG1_MSTMOD` | SPI as master | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L384) |
| `SPI_SLAVE` | `((uint32_t)0x00000000U)` | SPI as slave | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L385) |
| `SPI_ENDIAN_MSB` | `((uint32_t)0x00000000U)` | SPI transmit way is big endian: transmit MSB first | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L388) |
| `SPI_ENDIAN_LSB` | `SPI_CFG1_LF` | SPI transmit way is little endian: transmit LSB first | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L389) |
| `SPI_CK_PL_LOW_PH_1EDGE` | `((uint32_t)0x00000000U)` | SPI clock polarity is low level and phase is first edge | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L392) |
| `SPI_CK_PL_HIGH_PH_1EDGE` | `SPI_CFG1_CKPL` | SPI clock polarity is high level and phase is first edge | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L393) |
| `SPI_CK_PL_LOW_PH_2EDGE` | `SPI_CFG1_CKPH` | SPI clock polarity is low level and phase is second edge | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L394) |
| `SPI_CK_PL_HIGH_PH_2EDGE` | `(SPI_CFG1_CKPL \| SPI_CFG1_CKPH)` | SPI clock polarity is high level and phase is second edge | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L395) |
| `SPI_NSS_SOFT` | `SPI_CFG1_NSSIM` | SPI NSS control by sofrware | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L398) |
| `SPI_NSS_HARD` | `((uint32_t)0x00000000U)` | SPI NSS control by hardware | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L399) |
| `SPI_NSS_POLARITY_HIGH` | `SPI_CFG1_NSSIOPL` | SPI NSS high level is active | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L402) |
| `SPI_NSS_POLARITY_LOW` | `((uint32_t)0x00000000U)` | SPI NSS low level is active | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L403) |
| `SPI_NSS_INVALID_PULSE` | `SPI_CFG1_NSSCTL` | SPI data frames are interleaved with NSS invalid pulses | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L406) |
| `SPI_NSS_HOLD_UNTIL_TRANS_END` | `((uint32_t)0x00000000U)` | SPI NSS remains active level until data transfer complete | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L407) |
| `SPI_GPIO_CONTROL` | `SPI_CFG1_AFCTL` | SPI always control all associated GPIO | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L410) |
| `SPI_GPIO_FREE` | `((uint32_t)0x00000000U)` | SPI do not control GPIO when disabled | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L411) |
| `STAT_RPLVL(regval)` | `(BITS(13,14) & ((uint32_t)(regval) << 13))` | — | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L414) |
| `SPI_RX_FIFO_0PACKET` | `STAT_RPLVL(0)` | no frame or 4 frames stored in RxFIFO | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L415) |
| `SPI_RX_FIFO_1PACKET` | `STAT_RPLVL(1)` | 1 frame stored in RxFIFO | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L416) |
| `SPI_RX_FIFO_2PACKET` | `STAT_RPLVL(2)` | 2 frames stored in RxFIFO | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L417) |
| `SPI_RX_FIFO_3PACKET` | `STAT_RPLVL(3)` | 3 frames stored in RxFIFO | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L418) |
| `I2S_AUDIOSAMPLE_8K` | `((uint32_t)8000U)` | I2S audio sample rate is 8KHz | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L421) |
| `I2S_AUDIOSAMPLE_11K` | `((uint32_t)11025U)` | I2S audio sample rate is 11KHz | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L422) |
| `I2S_AUDIOSAMPLE_16K` | `((uint32_t)16000U)` | I2S audio sample rate is 16KHz | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L423) |
| `I2S_AUDIOSAMPLE_22K` | `((uint32_t)22050U)` | I2S audio sample rate is 22KHz | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L424) |
| `I2S_AUDIOSAMPLE_32K` | `((uint32_t)32000U)` | I2S audio sample rate is 32KHz | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L425) |
| `I2S_AUDIOSAMPLE_44K` | `((uint32_t)44100U)` | I2S audio sample rate is 44KHz | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L426) |
| `I2S_AUDIOSAMPLE_48K` | `((uint32_t)48000U)` | I2S audio sample rate is 48KHz | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L427) |
| `I2S_AUDIOSAMPLE_96K` | `((uint32_t)96000U)` | I2S audio sample rate is 96KHz | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L428) |
| `I2S_AUDIOSAMPLE_192K` | `((uint32_t)192000U)` | I2S audio sample rate is 192KHz | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L429) |
| `I2SCTL_DTLEN(regval)` | `(BITS(1,2) & ((uint32_t)(regval) << 1))` | — | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L432) |
| `I2S_FRAMEFORMAT_DT16B_CH16B` | `I2SCTL_DTLEN(0)` | I2S data length is 16 bit and channel length is 16 bit | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L433) |
| `I2S_FRAMEFORMAT_DT16B_CH32B` | `(I2SCTL_DTLEN(0) \| SPI_I2SCTL_CHLEN)` | I2S data length is 16 bit and channel length is 32 bit | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L434) |
| `I2S_FRAMEFORMAT_DT24B_CH32B` | `(I2SCTL_DTLEN(1) \| SPI_I2SCTL_CHLEN)` | I2S data length is 24 bit and channel length is 32 bit | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L435) |
| `I2S_FRAMEFORMAT_DT32B_CH32B` | `(I2SCTL_DTLEN(2) \| SPI_I2SCTL_CHLEN)` | I2S data length is 32 bit and channel length is 32 bit | \[436\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L436) |
| `I2S_MCKOUT_DISABLE` | `((uint32_t)0x00000000U)` | I2S master clock output disable | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L439) |
| `I2S_MCKOUT_ENABLE` | `SPI_I2SCTL_MCKOEN` | I2S master clock output enable | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L440) |
| `I2SCTL_I2SOPMOD(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8))` | — | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L443) |
| `I2S_MODE_SLAVETX` | `I2SCTL_I2SOPMOD(0)` | I2S slave transmit mode | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L444) |
| `I2S_MODE_SLAVERX` | `I2SCTL_I2SOPMOD(1)` | I2S slave receive mode | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L445) |
| `I2S_MODE_MASTERTX` | `I2SCTL_I2SOPMOD(2)` | I2S master transmit mode | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L446) |
| `I2S_MODE_MASTERRX` | `I2SCTL_I2SOPMOD(3)` | I2S master receive mode | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L447) |
| `I2SCTL_I2SSTD(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4))` | — | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L450) |
| `I2S_STD_PHILIPS` | `I2SCTL_I2SSTD(0)` | I2S philips standard | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L451) |
| `I2S_STD_MSB` | `I2SCTL_I2SSTD(1)` | I2S MSB standard | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L452) |
| `I2S_STD_LSB` | `I2SCTL_I2SSTD(2)` | I2S LSB standard | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L453) |
| `I2S_STD_PCMSHORT` | `I2SCTL_I2SSTD(3)` | I2S PCM short standard | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L454) |
| `I2S_STD_PCMLONG` | `(I2SCTL_I2SSTD(3) \| SPI_I2SCTL_PCMSMOD)` | I2S PCM long standard | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L455) |
| `I2S_CKPL_LOW` | `((uint32_t)0x00000000U)` | I2S clock polarity low level | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L458) |
| `I2S_CKPL_HIGH` | `SPI_I2SCTL_CKPL` | I2S clock polarity high level | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L459) |
| `SPI_DMA_TRANSMIT` | `((uint8_t)0x00U)` | SPI transmit data use DMA | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L462) |
| `SPI_DMA_RECEIVE` | `((uint8_t)0x01U)` | SPI receive data use DMA | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L463) |
| `SPI_CRC_TX` | `((uint8_t)0x00U)` | SPI transmit CRC value | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L466) |
| `SPI_CRC_RX` | `((uint8_t)0x01U)` | SPI receive CRC value | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L467) |
| `SPI_I2S_INT_RP` | `SPI_INT_RPIE` | RP interrupt | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L470) |
| `SPI_I2S_INT_TP` | `SPI_INT_TPIE` | TP interrupt | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L471) |
| `SPI_I2S_INT_DP` | `SPI_INT_DPIE` | DP interrupt | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L472) |
| `SPI_I2S_INT_ESTC` | `SPI_INT_ESTCIE` | end of transfer or suspend or TXFIFO clear interrupt | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L473) |
| `SPI_I2S_INT_TXF` | `SPI_INT_TXFIE` | transmission filled interrupt | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L474) |
| `SPI_I2S_INT_TXURE` | `SPI_INT_TXUREIE` | underrun error interrupt | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L475) |
| `SPI_I2S_INT_RXORE` | `SPI_INT_RXOREIE` | overrun error interrupt | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L476) |
| `SPI_I2S_INT_CRCER` | `SPI_INT_CRCERIE` | CRC error interrupt | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L477) |
| `SPI_I2S_INT_FE` | `SPI_INT_FEIE` | TI frame error interrupt | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L478) |
| `SPI_I2S_INT_CONFE` | `SPI_INT_CONFEIE` | mode error interrupt | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L479) |
| `SPI_I2S_INT_TXSERF` | `SPI_INT_TXSERFIE` | TXSER reload interrupt | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L480) |
| `SPI_I2S_INT_MASK` | `(SPI_INT_RPIE \| SPI_INT_TPIE \| SPI_INT_DPIE \| SPI_INT_ESTCIE \| SPI_INT_TXFIE \| SPI_INT_TXUREIE \| SPI_INT_RXOREIE \| SPI_INT_CRCERIE \| SPI_INT_FEIE \| SPI_INT_CONFEIE \| S...` | SPI/I2S interrupt mask | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L482) |
| `SPI_I2S_INT_FLAG_RP` | `SPI_STAT_RP` | RP interrupt flag | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L487) |
| `SPI_I2S_INT_FLAG_TP` | `SPI_STAT_TP` | TP interrupt flag | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L488) |
| `SPI_I2S_INT_FLAG_DP` | `SPI_STAT_DP` | DP interrupt flag | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L489) |
| `SPI_I2S_INT_FLAG_ET` | `SPI_STAT_ET` | end of transfer or receive interrupt flag | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L490) |
| `SPI_I2S_INT_FLAG_TXF` | `SPI_STAT_TXF` | transmission filled interrupt flag | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L491) |
| `SPI_I2S_INT_FLAG_TXURERR` | `SPI_STAT_TXURERR` | underrun error interrupt flag | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L492) |
| `SPI_I2S_INT_FLAG_RXORERR` | `SPI_STAT_RXORERR` | overrun error interrupt flag | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L493) |
| `SPI_I2S_INT_FLAG_CRCERR` | `SPI_STAT_CRCERR` | CRC error interrupt flag | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L494) |
| `SPI_I2S_INT_FLAG_FERR` | `SPI_STAT_FERR` | TI frame error interrupt flag | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L495) |
| `SPI_I2S_INT_FLAG_CONFERR` | `SPI_STAT_CONFERR` | mode error interrupt flag | \[496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L496) |
| `SPI_I2S_INT_FLAG_TXSERF` | `SPI_STAT_TXSERF` | TXSER reload interrupt flag | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L497) |
| `SPI_I2S_INT_FLAG_SPD` | `SPI_STAT_SPD` | suspend interrupt flag | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L498) |
| `SPI_I2S_INT_FLAG_TC` | `SPI_STAT_TC` | TXFIFO clear interrupt flag | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L499) |
| `SPI_I2S_INT_FLAG_MASK` | `(SPI_STAT_RP \| SPI_STAT_TP \| SPI_STAT_DP \| SPI_STAT_ET \| SPI_STAT_TXF \| SPI_STAT_TXURERR \| SPI_STAT_RXORERR \| SPI_STAT_CRCERR \| SPI_STAT_FERR \| SPI_STAT_CONFERR \| SPI_...` | SPI/I2S interrupt flag mask | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L501) |
| `SPI_FLAG_RP` | `SPI_STAT_RP` | RP flag | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L506) |
| `SPI_FLAG_TP` | `SPI_STAT_TP` | TP flag | \[507\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L507) |
| `SPI_FLAG_DP` | `SPI_STAT_DP` | DP flag | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L508) |
| `SPI_FLAG_ET` | `SPI_STAT_ET` | end of transfer or receive flag | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L509) |
| `SPI_FLAG_TXF` | `SPI_STAT_TXF` | transmission filled flag | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L510) |
| `SPI_FLAG_TXURERR` | `SPI_STAT_TXURERR` | underrun error flag | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L511) |
| `SPI_FLAG_RXORERR` | `SPI_STAT_RXORERR` | overrun error flag | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L512) |
| `SPI_FLAG_CRCERR` | `SPI_STAT_CRCERR` | CRC error flag | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L513) |
| `SPI_FLAG_FERR` | `SPI_STAT_FERR` | TI frame error flag | \[514\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L514) |
| `SPI_FLAG_CONFERR` | `SPI_STAT_CONFERR` | mode error flag | \[515\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L515) |
| `SPI_FLAG_TXSERF` | `SPI_STAT_TXSERF` | TXSER reload flag | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L516) |
| `SPI_FLAG_SPD` | `SPI_STAT_SPD` | suspend flag | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L517) |
| `SPI_FLAG_TC` | `SPI_STAT_TC` | TXFIFO clear flag | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L518) |
| `SPI_FLAG_RPLVL` | `SPI_STAT_RPLVL` | RxFIFO packing level flag | \[519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L519) |
| `SPI_FLAG_RWNE` | `SPI_STAT_RWNE` | the word of RXFIFO is not empty flag | \[520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L520) |
| `SPI_FLAG_CTXSIZE` | `SPI_STAT_CTXSIZE` | the number of data frames remaining in the TXSIZE session flag | \[521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L521) |
| `I2S_FLAG_RP` | `SPI_STAT_RP` | RP flag | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L523) |
| `I2S_FLAG_TP` | `SPI_STAT_TP` | TP flag | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L524) |
| `I2S_FLAG_DP` | `SPI_STAT_DP` | DP flag | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L525) |
| `I2S_FLAG_ET` | `SPI_STAT_ET` | end of transfer or suspend or TXFIFO clear flag | \[526\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L526) |
| `I2S_FLAG_TXF` | `SPI_STAT_TXF` | transmission filled flag | \[527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L527) |
| `I2S_FLAG_TXURERR` | `SPI_STAT_TXURERR` | underrun error flag | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L528) |
| `I2S_FLAG_RXORERR` | `SPI_STAT_RXORERR` | overrun error flag | \[529\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L529) |
| `SPI_I2S_FLAG_MASK` | `(SPI_STAT_RP \| SPI_STAT_TP \| SPI_STAT_DP \| SPI_STAT_ET \| SPI_STAT_TXF \| SPI_STAT_TXURERR \| SPI_STAT_RXORERR \| SPI_STAT_CRCERR \| SPI_STAT_FERR \| SPI_STAT_CONFERR \| SPI_...` | SPI/I2S flag mask | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L531) |
| `SPI_I2S_CLEAR_FLAG_MASK` | `(SPI_STATC_ETC \| SPI_STATC_TXFC \| SPI_STATC_TXURERRC \| SPI_STATC_RXORERRC \| SPI_STATC_CRCERRC \| SPI_STATC_FERRC \| SPI_STATC_CONFERRC \| SPI_STATC_TXSERFC \| SPI_STATC_SPDC)` | SPI/I2S clear flag mask | \[535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L535) |
| `NOT_SPI_RX_CLK_NUM(clk_num)` | `(((clk_num) > 0x1FU))` | — | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L542) |
| `NOT_SPI_TRANS_NUM(num)` | `(((num) > 0xFFFFU))` | — | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L544) |
| `NOT_SPI_RELOAD_NUM(num)` | `(((num) > 0xFFFFU))` | — | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_spi.h#L546) |

## 类型定义

共 1 个 typedef 声明。

### 194 行

```c
typedef struct
{   
    uint32_t device_mode;                                                       /*!< SPI master or slave */
    uint32_t trans_mode;                                                        /*!< SPI transtype */
    uint32_t data_size;                                                         /*!< SPI data frame size */
    uint32_t nss;                                                               /*!< SPI NSS control by handware or software */
    uint32_t endian;                                                            /*!< SPI big endian or little endian */
    uint32_t clock_polarity_phase;                                              /*!< SPI clock phase and polarity */
    uint32_t prescale;                                                          /*!< SPI prescale factor */
}spi_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
