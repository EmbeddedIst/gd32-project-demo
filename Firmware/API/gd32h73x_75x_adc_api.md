# GD32H73X 75X ADC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_adc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h)。
- 实现文件：[gd32h73x_75x_adc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c)。

## 函数 API

提取到 55 个顶层函数声明/内联函数。

### `adc_deinit`

```c
void adc_deinit(uint32_t adc_periph);
```

**说明：** reset ADC (API_ID(0x0001U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:499](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L499)；[gd32h73x_75x_adc.c:75](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L75)。

### `adc_clock_config`

```c
void adc_clock_config(uint32_t adc_periph, uint32_t prescaler);
```

**说明：** configure the ADC clock (API_ID(0x0002U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,2
- `prescaler` \\[in\\]: configure ADCs prescaler ratio only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV2: ADC sync clock mode HCLK div2
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV4: ADC sync clock mode HCLK div4
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV6: ADC sync clock mode HCLK div6
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV8: ADC sync clock mode HCLK div8
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV10: ADC sync clock mode HCLK div10
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV12: ADC sync clock mode HCLK div12
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV14: ADC sync clock mode HCLK div14
  - 取值/补充：ADC_CLK_SYNC_HCLK_DIV16: ADC sync clock mode HCLK div16
  - 取值/补充：ADC_CLK_ASYNC_DIV1: ADC async clock mode div1
  - 取值/补充：ADC_CLK_ASYNC_DIV2: ADC async clock mode div2
  - 取值/补充：ADC_CLK_ASYNC_DIV4: ADC async clock mode div4
  - 取值/补充：ADC_CLK_ASYNC_DIV6: ADC async clock mode div6
  - 取值/补充：ADC_CLK_ASYNC_DIV8: ADC async clock mode div8
  - 取值/补充：ADC_CLK_ASYNC_DIV10: ADC async clock mode div10
  - 取值/补充：ADC_CLK_ASYNC_DIV12: ADC async clock mode div12
  - 取值/补充：ADC_CLK_ASYNC_DIV16: ADC async clock mode div16
  - 取值/补充：ADC_CLK_ASYNC_DIV32: ADC async clock mode div32
  - 取值/补充：ADC_CLK_ASYNC_DIV64: ADC async clock mode div64
  - 取值/补充：ADC_CLK_ASYNC_DIV128: ADC async clock mode div128
  - 取值/补充：ADC_CLK_ASYNC_DIV256: ADC async clock mode div256
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:501](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L501)；[gd32h73x_75x_adc.c:123](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L123)。

### `adc_special_function_config`

```c
void adc_special_function_config(uint32_t adc_periph, uint32_t function, ControlStatus newvalue);
```

**说明：** enable or disable ADC special function (API_ID(0x0003U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `function` \\[in\\]: the function to config only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_SCAN_MODE: scan mode select
  - 取值/补充：ADC_INSERTED_CHANNEL_AUTO: inserted sequence convert automatically
  - 取值/补充：ADC_CONTINUOUS_MODE: continuous mode select
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:503](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L503)；[gd32h73x_75x_adc.c:151](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L151)。

### `adc_data_alignment_config`

```c
void adc_data_alignment_config(uint32_t adc_periph, uint32_t data_alignment);
```

**说明：** configure ADC data alignment (API_ID(0x0004U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `data_alignment` \\[in\\]: data alignment select only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_DATAALIGN_RIGHT: LSB alignment
  - 取值/补充：ADC_DATAALIGN_LEFT: MSB alignment
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:505](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L505)；[gd32h73x_75x_adc.c:192](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L192)。

### `adc_enable`

```c
void adc_enable(uint32_t adc_periph);
```

**说明：** enable ADC interface (API_ID(0x0005U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:507](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L507)；[gd32h73x_75x_adc.c:211](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L211)。

### `adc_disable`

```c
void adc_disable(uint32_t adc_periph);
```

**说明：** disable ADC interface (API_ID(0x0006U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:509](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L509)；[gd32h73x_75x_adc.c:225](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L225)。

### `adc_calibration_mode_config`

```c
void adc_calibration_mode_config(uint32_t adc_periph, uint32_t clb_mode);
```

**说明：** configure ADC calibration mode (API_ID(0x0007U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1
- `clb_mode` \\[in\\]: calibration mode only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CALIBRATION_OFFSET_MISMATCH: ADC calibration offset and mismatch mode
  - 取值/补充：ADC_CALIBRATION_OFFSET: ADC calibration offset mode
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:511](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L511)；[gd32h73x_75x_adc.c:241](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L241)。

### `adc_calibration_number`

```c
void adc_calibration_number(uint32_t adc_periph, uint32_t clb_num);
```

**说明：** configure ADC calibration number (API_ID(0x0008U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1
- `clb_num` \\[in\\]: calibration number only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CALIBRATION_NUM1: calibrate once
  - 取值/补充：ADC_CALIBRATION_NUM2: calibrate twice
  - 取值/补充：ADC_CALIBRATION_NUM4: calibrate 4 times
  - 取值/补充：ADC_CALIBRATION_NUM8: calibrate 8 times
  - 取值/补充：ADC_CALIBRATION_NUM16: calibrate 16 times
  - 取值/补充：ADC_CALIBRATION_NUM32: calibrate 32 times
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:513](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L513)；[gd32h73x_75x_adc.c:268](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L268)。

### `adc_calibration_enable`

```c
void adc_calibration_enable(uint32_t adc_periph);
```

**说明：** ADC calibration and reset calibration (API_ID(0x0009U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:515](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L515)；[gd32h73x_75x_adc.c:280](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L280)。

### `adc_resolution_config`

```c
void adc_resolution_config(uint32_t adc_periph, uint32_t resolution);
```

**说明：** configure ADC resolution (API_ID(0x000AU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `resolution` \\[in\\]: ADC resolution only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_RESOLUTION_14B: 14-bit ADC resolution, for ADC0/ADC1
  - 取值/补充：ADC_RESOLUTION_12B: 12-bit ADC resolution, for all ADCs
  - 取值/补充：ADC_RESOLUTION_10B: 10-bit ADC resolution, for all ADCs
  - 取值/补充：ADC_RESOLUTION_8B: 8-bit ADC resolution, for all ADCs
  - 取值/补充：ADC_RESOLUTION_6B: 6-bit ADC resolution, only for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:517](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L517)；[gd32h73x_75x_adc.c:307](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L307)。

### `adc_internal_channel_config`

```c
void adc_internal_channel_config(uint32_t internal_channel, ControlStatus newvalue);
```

**说明：** enable or disable ADC internal channels (API_ID(0x000BU))
**参数：**
- `internal_channel` \\[in\\]: the internal channels only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CHANNEL_INTERNAL_TEMPSENSOR: temperature sensor channel
  - 取值/补充：ADC_CHANNEL_INTERNAL_VREFINT: vrefint channel
  - 取值/补充：ADC_CHANNEL_INTERNAL_VBAT: vbat channel
  - 取值/补充：ADC_CHANNEL_INTERNAL_HP_TEMPSENSOR: high-precision temperature sensor channel
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:519](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L519)；[gd32h73x_75x_adc.c:338](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L338)。

### `adc_dma_mode_enable`

```c
void adc_dma_mode_enable(uint32_t adc_periph);
```

**说明：** enable DMA request (API_ID(0x000CU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:523](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L523)；[gd32h73x_75x_adc.c:353](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L353)。

### `adc_dma_mode_disable`

```c
void adc_dma_mode_disable(uint32_t adc_periph);
```

**说明：** disable DMA request (API_ID(0x000DU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:525](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L525)；[gd32h73x_75x_adc.c:365](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L365)。

### `adc_dma_request_after_last_enable`

```c
void adc_dma_request_after_last_enable(uint32_t adc_periph);
```

**说明：** when DMA=1, the DMA engine issues a request at end of each routine conversion (API_ID(0x000EU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:527](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L527)；[gd32h73x_75x_adc.c:377](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L377)。

### `adc_dma_request_after_last_disable`

```c
void adc_dma_request_after_last_disable(uint32_t adc_periph);
```

**说明：** the DMA engine is disabled after the end of transfer signal from DMA controller is detected (API_ID(0x000FU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:529](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L529)；[gd32h73x_75x_adc.c:388](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L388)。

### `adc_hpdf_mode_enable`

```c
void adc_hpdf_mode_enable(uint32_t adc_periph);
```

**说明：** enable hpdf mode (API_ID(0x0010U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:531](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L531)；[gd32h73x_75x_adc.c:399](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L399)。

### `adc_hpdf_mode_disable`

```c
void adc_hpdf_mode_disable(uint32_t adc_periph);
```

**说明：** disable hpdf mode (API_ID(0x0011U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:533](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L533)；[gd32h73x_75x_adc.c:411](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L411)。

### `adc_discontinuous_mode_config`

```c
void adc_discontinuous_mode_config(uint32_t adc_periph, uint8_t adc_sequence, uint32_t length);
```

**说明：** configure ADC discontinuous mode (API_ID(0x0012U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_sequence` \\[in\\]: select the sequence only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_ROUTINE_CHANNEL: routine sequence
  - 取值/补充：ADC_INSERTED_CHANNEL: inserted sequence
  - 取值/补充：ADC_CHANNEL_DISCON_DISABLE: disable discontinuous mode of routine & inserted channel
- `length` \\[in\\]: number of conversions in discontinuous mode, the number can be 1..8 for routine channel, the number
  has no effect for inserted channel
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:537](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L537)；[gd32h73x_75x_adc.c:430](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L430)。

### `adc_channel_length_config`

```c
void adc_channel_length_config(uint32_t adc_periph, uint8_t adc_sequence, uint32_t length);
```

**说明：** configure the length of routine sequence or inserted sequence (API_ID(0x0013U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_sequence` \\[in\\]: select the sequence only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_ROUTINE_CHANNEL: routine sequence
  - 取值/补充：ADC_INSERTED_CHANNEL: inserted sequence
- `length` \\[in\\]: the length of the channel routine channel 1-16 inserted channel 1-4
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:539](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L539)；[gd32h73x_75x_adc.c:468](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L468)。

### `adc_routine_channel_config`

```c
void adc_routine_channel_config(uint32_t adc_periph, uint8_t rank, uint8_t adc_channel, uint32_t sample_time);
```

**说明：** configure ADC routine channel (API_ID(0x0014U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `rank` \\[in\\]: the routine sequence rank,this parameter must be between 0 to 15
- `adc_channel` \\[in\\]: the selected ADC channel only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CHANNEL_x(x=0..20): ADC Channelx
- `sample_time` \\[in\\]: the sample time value, 0..807 for ADC0/ADC1, 0..638 for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:541](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L541)；[gd32h73x_75x_adc.c:499](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L499)。

### `adc_inserted_channel_config`

```c
void adc_inserted_channel_config(uint32_t adc_periph, uint8_t rank, uint8_t adc_channel, uint32_t sample_time);
```

**说明：** configure ADC inserted channel (API_ID(0x0015U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `rank` \\[in\\]: the inserted sequencer rank,this parameter must be between 0 to 3
- `adc_channel` \\[in\\]: the selected ADC channel only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CHANNEL_x(x=0..20): ADC Channelx
- `sample_time` \\[in\\]: The sample time value, 0..807 for ADC0/ADC1, 0..638 for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:543](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L543)；[gd32h73x_75x_adc.c:591](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L591)。

### `adc_inserted_channel_offset_config`

```c
void adc_inserted_channel_offset_config(uint32_t adc_periph, uint8_t inserted_channel, uint32_t offset);
```

**说明：** configure ADC inserted channel offset (API_ID(0x0016U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `inserted_channel` \\[in\\]: insert channel select only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_INSERTED_CHANNEL_0: inserted channel0
  - 取值/补充：ADC_INSERTED_CHANNEL_1: inserted channel1
  - 取值/补充：ADC_INSERTED_CHANNEL_2: inserted channel2
  - 取值/补充：ADC_INSERTED_CHANNEL_3: inserted channel3
- `offset` \\[in\\]: the offset data
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:545](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L545)；[gd32h73x_75x_adc.c:641](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L641)。

### `adc_channel_differential_mode_config`

```c
void adc_channel_differential_mode_config(uint32_t adc_periph, uint32_t adc_channel, ControlStatus newvalue);
```

**说明：** configure differential mode for ADC channel (API_ID(0x0017U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_channel` \\[in\\]: the channel use differential mode one or more parameters can be selected which is shown as below:
  - 取值/补充：ADC_DIFFERENTIAL_MODE_CHANNEL_x(x=0..21), ADC_DIFFERENTIAL_MODE_CHANNEL_ALL: ADC channel for differential mode
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:547](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L547)；[gd32h73x_75x_adc.c:667](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L667)。

### `adc_external_trigger_config`

```c
void adc_external_trigger_config(uint32_t adc_periph, uint8_t adc_sequence, uint32_t trigger_mode);
```

**说明：** enable ADC external trigger (API_ID(0x0018U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_sequence` \\[in\\]: select the sequence only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_ROUTINE_CHANNEL: routine sequence
  - 取值/补充：ADC_INSERTED_CHANNEL: inserted sequence
- `trigger_mode` \\[in\\]: external trigger mode only one parameter can be selected which is shown as below:
  - 取值/补充：EXTERNAL_TRIGGER_DISABLE: external trigger disable
  - 取值/补充：EXTERNAL_TRIGGER_RISING: rising edge of external trigger
  - 取值/补充：EXTERNAL_TRIGGER_FALLING: falling edge of external trigger
  - 取值/补充：EXTERNAL_TRIGGER_RISING_FALLING: rising and falling edge of external trigger
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:549](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L549)；[gd32h73x_75x_adc.c:692](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L692)。

### `adc_software_trigger_enable`

```c
void adc_software_trigger_enable(uint32_t adc_periph, uint8_t adc_sequence);
```

**说明：** enable ADC software trigger (API_ID(0x0019U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_sequence` \\[in\\]: select the sequence only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_ROUTINE_CHANNEL: routine sequence
  - 取值/补充：ADC_INSERTED_CHANNEL: inserted sequence
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:551](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L551)；[gd32h73x_75x_adc.c:720](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L720)。

### `adc_end_of_conversion_config`

```c
void adc_end_of_conversion_config(uint32_t adc_periph, uint32_t end_selection);
```

**说明：** configure end of conversion mode (API_ID(0x001AU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `end_selection` \\[in\\]: end of conversion mode only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_EOC_SET_SEQUENCE: only at the end of a sequence of routine conversions, the EOC bit is set. Overflow detection is disabled unless DMA=1.
  - 取值/补充：ADC_EOC_SET_CONVERSION: at the end of each routine conversion, the EOC bit is set. Overflow is detected automatically.
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:553](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L553)；[gd32h73x_75x_adc.c:742](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L742)。

### `adc_routine_data_read`

```c
uint32_t adc_routine_data_read(uint32_t adc_periph);
```

**说明：** read ADC routine data register (API_ID(0x001BU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- the conversion value

定义位置：[gd32h73x_75x_adc.h:557](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L557)；[gd32h73x_75x_adc.c:761](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L761)。

### `adc_inserted_data_read`

```c
uint32_t adc_inserted_data_read(uint32_t adc_periph, uint8_t inserted_channel);
```

**说明：** read ADC inserted sequence data register (API_ID(0x001CU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `inserted_channel` \\[in\\]: insert channel select only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_INSERTED_CHANNEL_0: inserted Channel0
  - 取值/补充：ADC_INSERTED_CHANNEL_1: inserted channel1
  - 取值/补充：ADC_INSERTED_CHANNEL_2: inserted Channel2
  - 取值/补充：ADC_INSERTED_CHANNEL_3: inserted Channel3
**返回值：**
- the conversion value

定义位置：[gd32h73x_75x_adc.h:559](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L559)；[gd32h73x_75x_adc.c:778](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L778)。

### `adc_watchdog0_single_channel_enable`

```c
void adc_watchdog0_single_channel_enable(uint32_t adc_periph, uint8_t adc_channel);
```

**说明：** configure ADC analog watchdog 0 single channel (API_ID(0x001DU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_channel` \\[in\\]: the selected ADC channel only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_CHANNEL_x: ADC Channelx(x=0..20)
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:563](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L563)；[gd32h73x_75x_adc.c:815](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L815)。

### `adc_watchdog0_group_channel_enable`

```c
void adc_watchdog0_group_channel_enable(uint32_t adc_periph, uint8_t adc_sequence);
```

**说明：** configure ADC analog watchdog 0 group channel (API_ID(0x001EU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `adc_sequence` \\[in\\]: the sequence use analog watchdog 0 only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_ROUTINE_CHANNEL: routine sequence
  - 取值/补充：ADC_INSERTED_CHANNEL: inserted sequence
  - 取值/补充：ADC_ROUTINE_INSERTED_CHANNEL: both routine and inserted sequence
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:565](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L565)；[gd32h73x_75x_adc.c:835](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L835)。

### `adc_watchdog0_disable`

```c
void adc_watchdog0_disable(uint32_t adc_periph);
```

**说明：** disable ADC analog watchdog 0 (API_ID(0x001FU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:567](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L567)；[gd32h73x_75x_adc.c:860](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L860)。

### `adc_watchdog1_channel_config`

```c
void adc_watchdog1_channel_config(uint32_t adc_periph, uint32_t selection_channel, ControlStatus newvalue);
```

**说明：** configure ADC analog watchdog 1 channel (API_ID(0x0020U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `selection_channel` \\[in\\]: the channel use analog watchdog 1 one or more parameters can be selected which is shown as below:
  - 取值/补充：ADC_AWD1_2_SELECTION_CHANNEL_x, ADC_AWD1_2_SELECTION_CHANNEL_ALL: ADC channel analog watchdog 1/2 selection
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:569](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L569)；[gd32h73x_75x_adc.c:876](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L876)。

### `adc_watchdog2_channel_config`

```c
void adc_watchdog2_channel_config(uint32_t adc_periph, uint32_t selection_channel, ControlStatus newvalue);
```

**说明：** configure ADC analog watchdog 2 channel (API_ID(0x0021U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `selection_channel` \\[in\\]: the channel use analog watchdog 2 one or more parameters can be selected which is shown as below:
  - 取值/补充：ADC_AWD1_2_SELECTION_CHANNEL_x, ADC_AWD1_2_SELECTION_CHANNEL_ALL: ADC channel analog watchdog 1/2 selection
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:571](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L571)；[gd32h73x_75x_adc.c:895](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L895)。

### `adc_watchdog1_disable`

```c
void adc_watchdog1_disable(uint32_t adc_periph);
```

**说明：** disable ADC analog watchdog 1 (API_ID(0x0022U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:573](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L573)；[gd32h73x_75x_adc.c:910](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L910)。

### `adc_watchdog2_disable`

```c
void adc_watchdog2_disable(uint32_t adc_periph);
```

**说明：** disable ADC analog watchdog 2 (API_ID(0x0023U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:575](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L575)；[gd32h73x_75x_adc.c:921](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L921)。

### `adc_watchdog0_threshold_config`

```c
void adc_watchdog0_threshold_config(uint32_t adc_periph, uint32_t low_threshold, uint32_t high_threshold);
```

**说明：** configure ADC analog watchdog 0 threshold (API_ID(0x0024U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `low_threshold` \\[in\\]: analog watchdog 0 low threshold, 0..0xFFFFFF for ADC0/ADC1, 0..0xFFF for ADC2
- `high_threshold` \\[in\\]: analog watchdog 0 high threshold, 0..0xFFFFFF for ADC0/ADC1, 0..0xFFF for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:577](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L577)；[gd32h73x_75x_adc.c:934](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L934)。

### `adc_watchdog1_threshold_config`

```c
void adc_watchdog1_threshold_config(uint32_t adc_periph, uint32_t low_threshold, uint32_t high_threshold);
```

**说明：** configure ADC analog watchdog 1 threshold (API_ID(0x0025U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `low_threshold` \\[in\\]: analog watchdog 1 low threshold, 0..0xFFFFFF for ADC0/ADC1, 0..0xFF for ADC2
- `high_threshold` \\[in\\]: analog watchdog 1 high threshold, 0..0xFFFFFF for ADC0/ADC1, 0..0xFF for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:579](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L579)；[gd32h73x_75x_adc.c:948](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L948)。

### `adc_watchdog2_threshold_config`

```c
void adc_watchdog2_threshold_config(uint32_t adc_periph, uint32_t low_threshold, uint32_t high_threshold);
```

**说明：** configure ADC analog watchdog 2 threshold (API_ID(0x0026U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `low_threshold` \\[in\\]: analog watchdog 2 low threshold, 0..0xFFFFFF for ADC0/ADC1, 0..0xFF for ADC2
- `high_threshold` \\[in\\]: analog watchdog 2 high threshold, 0..0xFFFFFF for ADC0/ADC1, 0..0xFF for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:581](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L581)；[gd32h73x_75x_adc.c:962](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L962)。

### `adc_oversample_mode_config`

```c
void adc_oversample_mode_config(uint32_t adc_periph, uint32_t mode, uint16_t shift, uint16_t ratio);
```

**说明：** configure ADC oversample mode (API_ID(0x0027U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `mode` \\[in\\]: ADC oversampling mode only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_OVERSAMPLING_ALL_CONVERT: all oversampled conversions for a channel are done consecutively after a trigger
  - 取值/补充：ADC_OVERSAMPLING_ONE_CONVERT: each oversampled conversion for a channel needs a trigger
- `shift` \\[in\\]: ADC oversampling shift only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_NONE: no oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_1B: 1-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_2B: 2-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_3B: 3-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_4B: 4-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_5B: 5-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_6B: 6-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_7B: 7-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_8B: 8-bit oversampling shift
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_9B: 9-bit oversampling shift, available for ADC0/ADC1
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_10B: 10-bit oversampling shift, available for ADC0/ADC1
  - 取值/补充：ADC_OVERSAMPLING_SHIFT_11B: 11-bit oversampling shift, available for ADC0/ADC1
- `ratio` \\[in\\]: ADC oversampling ratio, 0..1023 for ADC0/ADC1, 0..255 for ADC2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:585](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L585)；[gd32h73x_75x_adc.c:993](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L993)。

### `adc_oversample_mode_enable`

```c
void adc_oversample_mode_enable(uint32_t adc_periph);
```

**说明：** enable ADC oversample mode (API_ID(0x0028U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:587](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L587)；[gd32h73x_75x_adc.c:1015](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1015)。

### `adc_oversample_mode_disable`

```c
void adc_oversample_mode_disable(uint32_t adc_periph);
```

**说明：** disable ADC oversample mode (API_ID(0x0029U))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:589](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L589)；[gd32h73x_75x_adc.c:1026](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1026)。

### `adc_flag_get`

```c
FlagStatus adc_flag_get(uint32_t adc_periph, uint32_t flag);
```

**说明：** get the ADC flag bits (API_ID(0x002AU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `flag` \\[in\\]: the adc flag only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_FLAG_WDE0: analog watchdog 0 event flag
  - 取值/补充：ADC_FLAG_EOC: end of sequence conversion flag
  - 取值/补充：ADC_FLAG_EOIC: end of inserted sequence conversion flag
  - 取值/补充：ADC_FLAG_STIC: start flag of inserted sequence
  - 取值/补充：ADC_FLAG_STRC: start flag of routine sequence
  - 取值/补充：ADC_FLAG_ROVF: routine data register overflow flag
  - 取值/补充：ADC_FLAG_WDE1: analog watchdog 1 event flag
  - 取值/补充：ADC_FLAG_WDE2: analog watchdog 2 event flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_adc.h:593](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L593)；[gd32h73x_75x_adc.c:1047](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1047)。

### `adc_flag_clear`

```c
void adc_flag_clear(uint32_t adc_periph, uint32_t flag);
```

**说明：** clear the ADC flag bits (API_ID(0x002BU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `flag` \\[in\\]: the adc flag only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_FLAG_WDE0: analog watchdog 0 event flag
  - 取值/补充：ADC_FLAG_EOC: end of sequence conversion flag
  - 取值/补充：ADC_FLAG_EOIC: end of inserted sequence conversion flag
  - 取值/补充：ADC_FLAG_STIC: start flag of inserted sequence
  - 取值/补充：ADC_FLAG_STRC: start flag of routine sequence
  - 取值/补充：ADC_FLAG_ROVF: routine data register overflow flag
  - 取值/补充：ADC_FLAG_WDE1: analog watchdog 1 event flag
  - 取值/补充：ADC_FLAG_WDE2: analog watchdog 2 event flag
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:595](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L595)；[gd32h73x_75x_adc.c:1072](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1072)。

### `adc_interrupt_enable`

```c
void adc_interrupt_enable(uint32_t adc_periph, uint32_t interrupt);
```

**说明：** enable ADC interrupt (API_ID(0x002CU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `interrupt` \\[in\\]: the adc interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_INT_WDE0: analog watchdog 0 interrupt
  - 取值/补充：ADC_INT_EOC: end of sequence conversion interrupt
  - 取值/补充：ADC_INT_EOIC: end of inserted sequence conversion interrupt
  - 取值/补充：ADC_INT_ROVF: routine data register overflow interrupt
  - 取值/补充：ADC_INT_WDE1: analog watchdog 1 interrupt
  - 取值/补充：ADC_INT_WDE2: analog watchdog 2 interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:597](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L597)；[gd32h73x_75x_adc.c:1091](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1091)。

### `adc_interrupt_disable`

```c
void adc_interrupt_disable(uint32_t adc_periph, uint32_t interrupt);
```

**说明：** disable ADC interrupt (API_ID(0x002DU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `interrupt` \\[in\\]: the adc interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_INT_WDE0: analog watchdog 0 interrupt
  - 取值/补充：ADC_INT_EOC: end of sequence conversion interrupt
  - 取值/补充：ADC_INT_EOIC: end of inserted sequence conversion interrupt
  - 取值/补充：ADC_INT_ROVF: routine data register overflow interrupt
  - 取值/补充：ADC_INT_WDE1: analog watchdog 1 interrupt
  - 取值/补充：ADC_INT_WDE2: analog watchdog 2 interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:599](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L599)；[gd32h73x_75x_adc.c:1110](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1110)。

### `adc_interrupt_flag_get`

```c
FlagStatus adc_interrupt_flag_get(uint32_t adc_periph, uint32_t int_flag);
```

**说明：** get the ADC interrupt bits (API_ID(0x002EU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `int_flag` \\[in\\]: the adc interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_INT_FLAG_WDE0: analog watchdog 0 interrupt
  - 取值/补充：ADC_INT_FLAG_EOC: end of sequence conversion interrupt
  - 取值/补充：ADC_INT_FLAG_EOIC: end of inserted sequence conversion interrupt
  - 取值/补充：ADC_INT_FLAG_ROVF: routine data register overflow interrupt
  - 取值/补充：ADC_INT_FLAG_WDE1: analog watchdog 1 interrupt
  - 取值/补充：ADC_INT_FLAG_WDE2: analog watchdog 2 interrupt
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_adc.h:601](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L601)；[gd32h73x_75x_adc.c:1129](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1129)。

### `adc_interrupt_flag_clear`

```c
void adc_interrupt_flag_clear(uint32_t adc_periph, uint32_t int_flag);
```

**说明：** clear the ADC flag (API_ID(0x002FU))
**参数：**
- `adc_periph` \\[in\\]: ADCx, x=0,1,2
- `int_flag` \\[in\\]: the adc interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_INT_FLAG_WDE0: analog watchdog 0 interrupt flag
  - 取值/补充：ADC_INT_FLAG_EOC: end of sequence conversion interrupt flag
  - 取值/补充：ADC_INT_FLAG_EOIC: end of inserted sequence conversion interrupt flag
  - 取值/补充：ADC_INT_FLAG_ROVF: routine data register overflow interrupt flag
  - 取值/补充：ADC_INT_FLAG_WDE1: analog watchdog 1 interrupt flag
  - 取值/补充：ADC_INT_FLAG_WDE2: analog watchdog 2 interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:603](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L603)；[gd32h73x_75x_adc.c:1197](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1197)。

### `adc_sync_mode_config`

```c
void adc_sync_mode_config(uint32_t sync_mode);
```

**说明：** configure the ADC sync mode (API_ID(0x0030U))
**参数：**
- `sync_mode` \\[in\\]: ADC sync mode only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_SYNC_MODE_INDEPENDENT: all the ADCs work independently
  - 取值/补充：ADC_DAUL_ROUTINE_PARALLEL_INSERTED_PARALLEL: combined routine parallel & inserted parallel mode
  - 取值/补充：ADC_DAUL_ROUTINE_PARALLEL_INSERTED_ROTATION: combined routine parallel & trigger rotation mode
  - 取值/补充：ADC_DAUL_INSERTED_PARALLEL: inserted parallel mode
  - 取值/补充：ADC_DAUL_ROUTINE_PARALLEL: routine parallel mode
  - 取值/补充：ADC_DAUL_ROUTINE_FOLLOW_UP: follow-up mode
  - 取值/补充：ADC_DAUL_INSERTED_TRIGGER_ROTATION: trigger rotation mode
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:607](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L607)；[gd32h73x_75x_adc.c:1216](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1216)。

### `adc_sync_delay_config`

```c
void adc_sync_delay_config(uint32_t sample_delay);
```

**说明：** configure the delay between 2 sampling phases in ADC sync modes (API_ID(0x0031U))
**参数：**
- `sample_delay` \\[in\\]: the delay between 2 sampling phases in ADC sync modes only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_SYNC_DELAY_xCYCLE: x=5..20,the delay between 2 sampling phases in ADC sync modes is x ADC clock cycles
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:609](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L609)；[gd32h73x_75x_adc.c:1230](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1230)。

### `adc_sync_dma_config`

```c
void adc_sync_dma_config(uint32_t dma_mode);
```

**说明：** configure ADC sync DMA mode selection (API_ID(0x0032U))
**参数：**
- `dma_mode` \\[in\\]: ADC sync DMA mode only one parameter can be selected which is shown as below:
  - 取值/补充：ADC_SYNC_DMA_DISABLE: ADC sync DMA disabled
  - 取值/补充：ADC_SYNC_DMA_MODE0: ADC sync DMA mode 0
  - 取值/补充：ADC_SYNC_DMA_MODE1: ADC sync DMA mode 1
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:611](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L611)；[gd32h73x_75x_adc.c:1246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1246)。

### `adc_sync_dma_request_after_last_enable`

```c
void adc_sync_dma_request_after_last_enable(void);
```

**说明：** configure ADC sync DMA engine issues requests according to the SYNCDMA bits (API_ID(0x0033U))
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:613](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L613)；[gd32h73x_75x_adc.c:1258](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1258)。

### `adc_sync_dma_request_after_last_disable`

```c
void adc_sync_dma_request_after_last_disable(void);
```

**说明：** configure ADC sync DMA engine is disabled after the end of transfer signal from DMA controller is detected (API_ID(0x0034U))
**返回值：**
- none

定义位置：[gd32h73x_75x_adc.h:615](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L615)；[gd32h73x_75x_adc.c:1269](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1269)。

### `adc_sync_master_adc_routine_data0_read`

```c
uint32_t adc_sync_master_adc_routine_data0_read(void);
```

**说明：** read ADC sync master adc routine data register 0 (API_ID(0x0035U))
**返回值：**
- sync routine data 0

定义位置：[gd32h73x_75x_adc.h:617](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L617)；[gd32h73x_75x_adc.c:1280](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1280)。

### `adc_sync_slave_adc_routine_data0_read`

```c
uint32_t adc_sync_slave_adc_routine_data0_read(void);
```

**说明：** read ADC sync slave adc routine data register 0 (API_ID(0x0036U))
**返回值：**
- sync routine data 0

定义位置：[gd32h73x_75x_adc.h:619](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L619)；[gd32h73x_75x_adc.c:1291](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1291)。

### `adc_sync_routine_data1_read`

```c
uint32_t adc_sync_routine_data1_read(void);
```

**说明：** read ADC sync routine data register 1 (API_ID(0x0037U))
**返回值：**
- sync routine data 1

定义位置：[gd32h73x_75x_adc.h:621](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L621)；[gd32h73x_75x_adc.c:1302](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_adc.c#L1302)。

## 宏、寄存器与常量

共 340 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `ADC0` | `ADC_BASE` | ADC0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L41) |
| `ADC1` | `(ADC_BASE + 0x00000400U)` | ADC1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L42) |
| `ADC2` | `(ADC_BASE + 0x00000800U)` | ADC2 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L43) |
| `ADC_STAT(adcx)` | `REG32((adcx) + 0x00000000U)` | ADC status register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L46) |
| `ADC_CTL0(adcx)` | `REG32((adcx) + 0x00000004U)` | ADC control register 0 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L47) |
| `ADC_CTL1(adcx)` | `REG32((adcx) + 0x00000008U)` | ADC control register 1 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L48) |
| `ADC_IOFF0(adcx)` | `REG32((adcx) + 0x0000000CU)` | ADC inserted channel data offset register 0 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L49) |
| `ADC_IOFF1(adcx)` | `REG32((adcx) + 0x00000010U)` | ADC inserted channel data offset register 1 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L50) |
| `ADC_IOFF2(adcx)` | `REG32((adcx) + 0x00000014U)` | ADC inserted channel data offset register 2 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L51) |
| `ADC_IOFF3(adcx)` | `REG32((adcx) + 0x00000018U)` | ADC inserted channel data offset register 3 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L52) |
| `ADC_WDHT0(adcx)` | `REG32((adcx) + 0x0000001CU)` | ADC watchdog high threshold register 0 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L53) |
| `ADC_WDLT0(adcx)` | `REG32((adcx) + 0x00000020U)` | ADC watchdog low threshold register 0 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L54) |
| `ADC_RSQ0(adcx)` | `REG32((adcx) + 0x00000024U)` | ADC routine sequence register 0 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L55) |
| `ADC_RSQ1(adcx)` | `REG32((adcx) + 0x00000028U)` | ADC routine sequence register 1 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L56) |
| `ADC_RSQ2(adcx)` | `REG32((adcx) + 0x0000002CU)` | ADC routine sequence register 2 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L57) |
| `ADC_RSQ3(adcx)` | `REG32((adcx) + 0x00000030U)` | ADC routine sequence register 3 | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L58) |
| `ADC_RSQ4(adcx)` | `REG32((adcx) + 0x00000034U)` | ADC routine sequence register 4 | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L59) |
| `ADC_RSQ5(adcx)` | `REG32((adcx) + 0x00000038U)` | ADC routine sequence register 5 | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L60) |
| `ADC_RSQ6(adcx)` | `REG32((adcx) + 0x0000003CU)` | ADC routine sequence register 6 | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L61) |
| `ADC_RSQ7(adcx)` | `REG32((adcx) + 0x00000040U)` | ADC routine sequence register 7 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L62) |
| `ADC_RSQ8(adcx)` | `REG32((adcx) + 0x00000044U)` | ADC routine sequence register 8 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L63) |
| `ADC_ISQ0(adcx)` | `REG32((adcx) + 0x00000048U)` | ADC inserted sequence register 0 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L64) |
| `ADC_ISQ1(adcx)` | `REG32((adcx) + 0x0000004CU)` | ADC inserted sequence register 1 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L65) |
| `ADC_ISQ2(adcx)` | `REG32((adcx) + 0x00000050U)` | ADC inserted sequence register 2 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L66) |
| `ADC_IDATA0(adcx)` | `REG32((adcx) + 0x00000054U)` | ADC inserted data register 0 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L67) |
| `ADC_IDATA1(adcx)` | `REG32((adcx) + 0x00000058U)` | ADC inserted data register 1 | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L68) |
| `ADC_IDATA2(adcx)` | `REG32((adcx) + 0x0000005CU)` | ADC inserted data register 2 | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L69) |
| `ADC_IDATA3(adcx)` | `REG32((adcx) + 0x00000060U)` | ADC inserted data register 3 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L70) |
| `ADC_RDATA(adcx)` | `REG32((adcx) + 0x00000064U)` | ADC routine data register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L71) |
| `ADC_OVSAMPCTL(adcx)` | `REG32((adcx) + 0x00000080U)` | ADC oversampling control register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L72) |
| `ADC_WD1SR(adcx)` | `REG32((adcx) + 0x000000A0U)` | ADC watchdog 1 channel selection register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L73) |
| `ADC_WD2SR(adcx)` | `REG32((adcx) + 0x000000A4U)` | ADC watchdog 2 channel selection register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L74) |
| `ADC_WDHT1(adcx)` | `REG32((adcx) + 0x000000A8U)` | ADC watchdog high threshold register 1 | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L75) |
| `ADC_WDLT1(adcx)` | `REG32((adcx) + 0x000000ACU)` | ADC watchdog low threshold register 1 | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L76) |
| `ADC_WDHT2(adcx)` | `REG32((adcx) + 0x000000B0U)` | ADC watchdog high threshold register 2 | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L77) |
| `ADC_WDLT2(adcx)` | `REG32((adcx) + 0x000000B4U)` | ADC watchdog low threshold register 2 | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L78) |
| `ADC_DIFCTL(adcx)` | `REG32((adcx) + 0x000000B8U)` | ADC differential mode control register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L79) |
| `ADC_SSTAT` | `REG32((ADC0) + 0x00000300U)` | ADC summary status register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L80) |
| `ADC_SYNCCTL(adcx)` | `REG32((adcx) + 0x00000304U)` | ADC sync control register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L81) |
| `ADC_SYNCDATA0` | `REG32((ADC0) + 0x00000308U)` | ADC sync routine data register 0 | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L82) |
| `ADC_SYNCDATA1` | `REG32((ADC0) + 0x0000030CU)` | ADC sync routine data register 1 | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L83) |
| `ADC_STAT_WDE0` | `BIT(0)` | analog watchdog 0 event flag | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L87) |
| `ADC_STAT_EOC` | `BIT(1)` | end of sequence conversion flag | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L88) |
| `ADC_STAT_EOIC` | `BIT(2)` | end of inserted sequence conversion flag | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L89) |
| `ADC_STAT_STIC` | `BIT(3)` | start flag of inserted sequence | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L90) |
| `ADC_STAT_STRC` | `BIT(4)` | start flag of routine sequence | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L91) |
| `ADC_STAT_ROVF` | `BIT(5)` | routine data register overflow | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L92) |
| `ADC_STAT_WDE1` | `BIT(30)` | analog watchdog 1 event flag | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L93) |
| `ADC_STAT_WDE2` | `BIT(31)` | analog watchdog 2 event flag | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L94) |
| `ADC_CTL0_WD0CHSEL` | `BITS(0,4)` | analog watchdog channel select | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L97) |
| `ADC_CTL0_EOCIE` | `BIT(5)` | interrupt enable for EOC | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L98) |
| `ADC_CTL0_WDE0IE` | `BIT(6)` | interrupt enable for WDE0 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L99) |
| `ADC_CTL0_EOICIE` | `BIT(7)` | interrupt enable for EOIC | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L100) |
| `ADC_CTL0_SM` | `BIT(8)` | scan mode | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L101) |
| `ADC_CTL0_WD0SC` | `BIT(9)` | when in scan mode, analog watchdog 0 is effective on a single channel | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L102) |
| `ADC_CTL0_ICA` | `BIT(10)` | inserted sequence convert automatically | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L103) |
| `ADC_CTL0_DISRC` | `BIT(11)` | discontinuous mode on routine channels | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L104) |
| `ADC_CTL0_DISIC` | `BIT(12)` | discontinuous mode on inserted channels | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L105) |
| `ADC_CTL0_DISNUM` | `BITS(13,15)` | number of conversions in discontinuous mode | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L106) |
| `ADC_CTL0_IWD0EN` | `BIT(22)` | inserted channel analog watchdog 0 enable | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L107) |
| `ADC_CTL0_RWD0EN` | `BIT(23)` | routine channel analog watchdog 0 enable | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L108) |
| `ADC_CTL0_DRES` | `BITS(24,25)` | ADC data resolution | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L109) |
| `ADC_CTL0_ROVFIE` | `BIT(26)` | interrupt enable for ROVF | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L110) |
| `ADC_CTL0_WDE1IE` | `BIT(30)` | interrupt enable for WDE1 | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L111) |
| `ADC_CTL0_WDE2IE` | `BIT(31)` | interrupt enable for WDE2 | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L112) |
| `ADC_CTL1_ADCON` | `BIT(0)` | ADC on | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L115) |
| `ADC_CTL1_CTN` | `BIT(1)` | continuous mode | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L116) |
| `ADC_CTL1_CLB` | `BIT(2)` | ADC calibration | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L117) |
| `ADC_CTL1_RSTCLB` | `BIT(3)` | reset calibration | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L118) |
| `ADC_CTL1_CALNUM` | `BITS(4,6)` | ADC calibration times | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L119) |
| `ADC_CTL1_DMA` | `BIT(8)` | DMA request enable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L120) |
| `ADC_CTL1_DDM` | `BIT(9)` | DMA disable mode | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L121) |
| `ADC_CTL1_EOCM` | `BIT(10)` | end of conversion mode | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L122) |
| `ADC_CTL1_DAL` | `BIT(11)` | data alignment | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L123) |
| `ADC_CTL1_HPDFCFG` | `BIT(12)` | HPDF mode configuration | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L124) |
| `ADC_CTL1_ETMIC` | `BITS(20,21)` | external trigger mode for inserted channels | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L125) |
| `ADC_CTL1_SWICST` | `BIT(22)` | software start on inserted channel | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L126) |
| `ADC_CTL1_TSVEN1` | `BIT(23)` | temperature sensor channel enable | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L127) |
| `ADC_CTL1_INREFEN` | `BIT(24)` | vrefint channel enable | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L128) |
| `ADC_CTL1_VBATEN` | `BIT(25)` | vbat channel enable | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L129) |
| `ADC_CTL1_CALMOD` | `BIT(27)` | ADC calibration mode | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L130) |
| `ADC_CTL1_ETMRC` | `BITS(28,29)` | external trigger mode for routine channels | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L131) |
| `ADC_CTL1_SWRCST` | `BIT(30)` | software start on routine channel. | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L132) |
| `ADC_CTL1_TSVEN2` | `BIT(31)` | high-precision temperature sensor channel enable | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L133) |
| `ADC_IOFFX_IOFF` | `BITS(0,23)` | data offset for inserted channel x | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L136) |
| `ADC_WDHT0_WDHT0` | `BITS(0,23)` | high threshold for analog watchdog 0 | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L139) |
| `ADC_WDLT0_WDLT0` | `BITS(0,23)` | low threshold for analog watchdog 0 | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L142) |
| `ADC_RSQX_RSQN` | `BITS(0,4)` | nth conversion channel number in the routine sequence | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L145) |
| `ADC_RSQX_RSMPN` | `BITS(5,14)` | nth conversion sample time in the routine sequence | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L146) |
| `ADC_RSQ0_RL` | `BITS(20,23)` | routine sequence length | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L147) |
| `ADC_ISQX_ISQN` | `BITS(0,4)` | nth conversion channel number in the inserted sequence | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L150) |
| `ADC_ISQX_ISMPN` | `BITS(5,14)` | nth conversion sample time in the inserted sequence | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L151) |
| `ADC_ISQ0_IL` | `BITS(20,21)` | inserted sequence length | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L152) |
| `ADC_IDATAX_IDATAN` | `BITS(0,31)` | Inserted number n conversion data | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L155) |
| `ADC_RDATA_RDATA` | `BITS(0,31)` | routine channel data | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L158) |
| `ADC_OVSAMPCTL_OVSEN` | `BIT(0)` | oversampling enable | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L161) |
| `ADC_OVSAMPCTL_OVSS` | `BITS(5,8)` | oversampling shift | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L162) |
| `ADC_OVSAMPCTL_TOVS` | `BIT(9)` | triggered oversampling | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L163) |
| `ADC_OVSAMPCTL_OVSR` | `BITS(16,25)` | oversampling ratio | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L164) |
| `ADC_WD1SR_AWD1CS` | `BITS(0,21)` | analog watchdog 1 channel selection | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L167) |
| `ADC_WD2SR_AWD2CS` | `BITS(0,21)` | analog watchdog 2 channel selection | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L170) |
| `ADC_WDHT1_WDHT1` | `BITS(0,23)` | high threshold for analog watchdog 1 | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L173) |
| `ADC_WDLT1_WDLT1` | `BITS(0,23)` | low threshold for analog watchdog 1 | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L176) |
| `ADC_WDHT2_WDHT2` | `BITS(0,23)` | high threshold for analog watchdog 2 | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L179) |
| `ADC_WDLT2_WDLT2` | `BITS(0,23)` | low threshold for analog watchdog 2 | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L182) |
| `ADC_DIFCTL_DIFCTL` | `BITS(0,21)` | Differential mode for channel 0..21 | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L185) |
| `ADC_SSTAT_ADC0_WDE0` | `BIT(0)` | the bit is mirror image of the WDE0 bit of ADC0 | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L188) |
| `ADC_SSTAT_ADC0_WDE1` | `BIT(1)` | the bit is mirror image of the WDE1 bit of ADC0 | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L189) |
| `ADC_SSTAT_ADC0_WDE2` | `BIT(2)` | the bit is mirror image of the WDE2 bit of ADC0 | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L190) |
| `ADC_SSTAT_ADC0_EOC` | `BIT(3)` | the bit is mirror image of the EOC bit of ADC0 | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L191) |
| `ADC_SSTAT_ADC0_EOIC` | `BIT(4)` | the bit is mirror image of the EOIC bit of ADC0 | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L192) |
| `ADC_SSTAT_ADC0_STIC` | `BIT(5)` | the bit is mirror image of the STIC bit of ADC0 | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L193) |
| `ADC_SSTAT_ADC0_STRC` | `BIT(6)` | the bit is mirror image of the STRC bit of ADC0 | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L194) |
| `ADC_SSTAT_ADC0_ROVF` | `BIT(7)` | the bit is mirror image of the ROVF bit of ADC0 | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L195) |
| `ADC_SSTAT_ADC1_WDE0` | `BIT(8)` | the bit is mirror image of the WDE0 bit of ADC1 | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L196) |
| `ADC_SSTAT_ADC1_WDE1` | `BIT(9)` | the bit is mirror image of the WDE1 bit of ADC1 | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L197) |
| `ADC_SSTAT_ADC1_WDE2` | `BIT(10)` | the bit is mirror image of the WDE2 bit of ADC1 | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L198) |
| `ADC_SSTAT_ADC1_EOC` | `BIT(11)` | the bit is mirror image of the EOC bit of ADC1 | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L199) |
| `ADC_SSTAT_ADC1_EOIC` | `BIT(12)` | the bit is mirror image of the EOIC bit of ADC1 | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L200) |
| `ADC_SSTAT_ADC1_STIC` | `BIT(13)` | the bit is mirror image of the STIC bit of ADC1 | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L201) |
| `ADC_SSTAT_ADC1_STRC` | `BIT(14)` | the bit is mirror image of the STRC bit of ADC1 | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L202) |
| `ADC_SSTAT_ADC1_ROVF` | `BIT(15)` | the bit is mirror image of the ROVF bit of ADC1 | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L203) |
| `ADC_SSTAT_ADC2_WDE0` | `BIT(16)` | the bit is mirror image of the WDE0 bit of ADC2 | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L204) |
| `ADC_SSTAT_ADC2_WDE1` | `BIT(17)` | the bit is mirror image of the WDE1 bit of ADC2 | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L205) |
| `ADC_SSTAT_ADC2_WDE2` | `BIT(18)` | the bit is mirror image of the WDE2 bit of ADC2 | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L206) |
| `ADC_SSTAT_ADC2_EOC` | `BIT(19)` | the bit is mirror image of the EOC bit of ADC2 | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L207) |
| `ADC_SSTAT_ADC2_EOIC` | `BIT(20)` | the bit is mirror image of the EOIC bit of ADC2 | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L208) |
| `ADC_SSTAT_ADC2_STIC` | `BIT(21)` | the bit is mirror image of the STIC bit of ADC2 | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L209) |
| `ADC_SSTAT_ADC2_STRC` | `BIT(22)` | the bit is mirror image of the STRC bit of ADC2 | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L210) |
| `ADC_SSTAT_ADC2_ROVF` | `BIT(23)` | the bit is mirror image of the ROVF bit of ADC2 | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L211) |
| `ADC_SYNCCTL_SYNCM` | `BITS(0,3)` | ADC sync mode | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L214) |
| `ADC_SYNCCTL_SYNCDLY` | `BITS(8,11)` | ADC sync delay | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L215) |
| `ADC_SYNCCTL_SYNCDDM` | `BIT(13)` | ADC sync DMA disable mode | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L216) |
| `ADC_SYNCCTL_SYNCDMA` | `BITS(14,15)` | ADC sync DMA mode selection | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L217) |
| `ADC_SYNCCTL_ADCSCK` | `BITS(16,19)` | ADC sync clock mode | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L218) |
| `ADC_SYNCCTL_ADCCK` | `BITS(20,23)` | ADC clock prescaler | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L219) |
| `ADC_SYNCDATA0_SYNCDATA0` | `BITS(0,15)` | ADC0 routine data in ADC synchronization mode | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L222) |
| `ADC_SYNCDATA0_SYNCDATA1` | `BITS(16,31)` | ADC1 routine data in ADC synchronization mode | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L223) |
| `ADC_FLAG_WDE0` | `ADC_STAT_WDE0` | analog watchdog 0 event flag | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L227) |
| `ADC_FLAG_EOC` | `ADC_STAT_EOC` | end of sequence conversion flag | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L228) |
| `ADC_FLAG_EOIC` | `ADC_STAT_EOIC` | end of inserted sequence conversion flag | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L229) |
| `ADC_FLAG_STIC` | `ADC_STAT_STIC` | start flag of inserted sequence | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L230) |
| `ADC_FLAG_STRC` | `ADC_STAT_STRC` | start flag of routine sequence | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L231) |
| `ADC_FLAG_ROVF` | `ADC_STAT_ROVF` | routine data register overflow | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L232) |
| `ADC_FLAG_WDE1` | `ADC_STAT_WDE1` | analog watchdog 1 event flag | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L233) |
| `ADC_FLAG_WDE2` | `ADC_STAT_WDE2` | analog watchdog 2 event flag | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L234) |
| `ADC_INT_WDE0` | `ADC_CTL0_WDE0IE` | interrupt enable for WDE0 | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L237) |
| `ADC_INT_EOC` | `ADC_CTL0_EOCIE` | interrupt enable for EOC | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L238) |
| `ADC_INT_EOIC` | `ADC_CTL0_EOICIE` | interrupt enable for EOIC | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L239) |
| `ADC_INT_ROVF` | `ADC_CTL0_ROVFIE` | interrupt enable for ROVF | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L240) |
| `ADC_INT_WDE1` | `ADC_CTL0_WDE1IE` | interrupt enable for WDE1 | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L241) |
| `ADC_INT_WDE2` | `ADC_CTL0_WDE2IE` | interrupt enable for WDE2 | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L242) |
| `ADC_INT_FLAG_WDE0` | `ADC_STAT_WDE0` | analog watchdog 0 event interrupt flag | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L245) |
| `ADC_INT_FLAG_EOC` | `ADC_STAT_EOC` | end of sequence conversion interrupt flag | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L246) |
| `ADC_INT_FLAG_EOIC` | `ADC_STAT_EOIC` | end of inserted sequence conversion interrupt flag | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L247) |
| `ADC_INT_FLAG_ROVF` | `ADC_STAT_ROVF` | routine data register overflow interrupt flag | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L248) |
| `ADC_INT_FLAG_WDE1` | `ADC_STAT_WDE1` | analog watchdog 1 event interrupt flag | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L249) |
| `ADC_INT_FLAG_WDE2` | `ADC_STAT_WDE2` | analog watchdog 2 event interrupt flag | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L250) |
| `CTL0_DISNUM(regval)` | `(BITS(13,15) & ((uint32_t)(regval) << 13U))` | write value to ADC_CTL0_DISNUM bit field | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L253) |
| `ADC_SCAN_MODE` | `ADC_CTL0_SM` | scan mode | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L256) |
| `ADC_INSERTED_CHANNEL_AUTO` | `ADC_CTL0_ICA` | inserted sequence convert automatically | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L257) |
| `ADC_CONTINUOUS_MODE` | `ADC_CTL1_CTN` | continuous mode | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L258) |
| `ADC_CALIBRATION_OFFSET_MISMATCH` | `((uint32_t)0x00000000U)` | ADC calibration offset and mismatch mode | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L261) |
| `ADC_CALIBRATION_OFFSET` | `ADC_CTL1_CALMOD` | ADC calibration mode | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L262) |
| `CTL1_CALNUM(regval)` | `(BITS(4,6) & ((uint32_t)(regval) << 4U))` | write value to ADC_CTL1_CLBNUM bit field | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L265) |
| `ADC_CALIBRATION_NUM1` | `CTL1_CALNUM(0)` | ADC calibration 1 time | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L266) |
| `ADC_CALIBRATION_NUM2` | `CTL1_CALNUM(1)` | ADC calibration 2 times | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L267) |
| `ADC_CALIBRATION_NUM4` | `CTL1_CALNUM(2)` | ADC calibration 4 times | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L268) |
| `ADC_CALIBRATION_NUM8` | `CTL1_CALNUM(3)` | ADC calibration 8 times | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L269) |
| `ADC_CALIBRATION_NUM16` | `CTL1_CALNUM(4)` | ADC calibration 16 times | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L270) |
| `ADC_CALIBRATION_NUM32` | `CTL1_CALNUM(5)` | ADC calibration 32 times | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L271) |
| `ADC_DATAALIGN_RIGHT` | `((uint32_t)0x00000000U)` | LSB alignment | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L274) |
| `ADC_DATAALIGN_LEFT` | `ADC_CTL1_DAL` | MSB alignment | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L275) |
| `ADC_EOC_SET_SEQUENCE` | `((uint32_t)0x00000000U)` | only at the end of a sequence of routine conversions, the EOC bit is set | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L278) |
| `ADC_EOC_SET_CONVERSION` | `ADC_CTL1_EOCM` | at the end of each routine conversion, the EOC bit is set | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L279) |
| `ADC_CHANNEL_INTERNAL_TEMPSENSOR` | `ADC_CTL1_TSVEN1` | temperature sensor channel | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L282) |
| `ADC_CHANNEL_INTERNAL_VREFINT` | `ADC_CTL1_INREFEN` | vrefint channel | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L283) |
| `ADC_CHANNEL_INTERNAL_VBAT` | `ADC_CTL1_VBATEN` | vbat channel | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L284) |
| `ADC_CHANNEL_INTERNAL_HP_TEMPSENSOR` | `ADC_CTL1_TSVEN2` | high-precision temperature sensor channel | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L285) |
| `IOFFX_IOFF(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_IOFFX_IOFF bit field | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L288) |
| `WDHT0_WDHT0(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_WDHT0_WDHT0 bit field | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L291) |
| `WDLT0_WDLT0(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_WDLT0_WDLT0 bit field | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L294) |
| `WDHT1_WDHT1(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_WDHT1_WDHT1 bit field | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L297) |
| `WDLT1_WDLT1(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_WDLT1_WDLT1 bit field | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L300) |
| `WDHT2_WDHT2(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_WDHT2_WDHT2 bit field | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L303) |
| `WDLT2_WDLT2(regval)` | `(BITS(0,23) & ((uint32_t)(regval) << 0U))` | write value to ADC_WDLT2_WDLT2 bit field | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L306) |
| `SQX_SMP(regval)` | `(BITS(5,14) & ((uint32_t)(regval) << 5U))` | write value to RSQX_SMPn or ISQX_SMPn bit field | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L309) |
| `RSQ0_RL(regval)` | `(BITS(20,23) & ((uint32_t)(regval) << 20U))` | write value to ADC_RSQ0_RL bit field | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L312) |
| `ISQ0_IL(regval)` | `(BITS(20,21) & ((uint32_t)(regval) << 20U))` | write value to ADC_ISQ0_IL bit field | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L315) |
| `CTL0_DRES(regval)` | `(BITS(24,25) & ((uint32_t)(regval) << 24U))` | write value to ADC_CTL0_DRES bit field | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L318) |
| `ADC_RESOLUTION_14B` | `((uint8_t)0x00U)` | 14-bit ADC resolution | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L319) |
| `ADC_RESOLUTION_12B` | `((uint8_t)0x01U)` | 12-bit ADC resolution | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L320) |
| `ADC_RESOLUTION_10B` | `((uint8_t)0x02U)` | 10-bit ADC resolution | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L321) |
| `ADC_RESOLUTION_8B` | `((uint8_t)0x03U)` | 8-bit ADC resolution | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L322) |
| `ADC_RESOLUTION_6B` | `((uint8_t)0x04U)` | 6-bit ADC resolution | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L323) |
| `OVSCR_OVSS(regval)` | `(BITS(5,8) & ((uint32_t)(regval) << 5U))` | write value to ADC_OVSAMPCTL_OVSS bit field | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L326) |
| `ADC_OVERSAMPLING_SHIFT_NONE` | `OVSCR_OVSS(0)` | no oversampling shift | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L327) |
| `ADC_OVERSAMPLING_SHIFT_1B` | `OVSCR_OVSS(1)` | 1-bit oversampling shift | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L328) |
| `ADC_OVERSAMPLING_SHIFT_2B` | `OVSCR_OVSS(2)` | 2-bit oversampling shift | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L329) |
| `ADC_OVERSAMPLING_SHIFT_3B` | `OVSCR_OVSS(3)` | 3-bit oversampling shift | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L330) |
| `ADC_OVERSAMPLING_SHIFT_4B` | `OVSCR_OVSS(4)` | 4-bit oversampling shift | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L331) |
| `ADC_OVERSAMPLING_SHIFT_5B` | `OVSCR_OVSS(5)` | 5-bit oversampling shift | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L332) |
| `ADC_OVERSAMPLING_SHIFT_6B` | `OVSCR_OVSS(6)` | 6-bit oversampling shift | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L333) |
| `ADC_OVERSAMPLING_SHIFT_7B` | `OVSCR_OVSS(7)` | 7-bit oversampling shift | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L334) |
| `ADC_OVERSAMPLING_SHIFT_8B` | `OVSCR_OVSS(8)` | 8-bit oversampling shift | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L335) |
| `ADC_OVERSAMPLING_SHIFT_9B` | `OVSCR_OVSS(9)` | 9-bit oversampling shift | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L336) |
| `ADC_OVERSAMPLING_SHIFT_10B` | `OVSCR_OVSS(10)` | 10-bit oversampling shift | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L337) |
| `ADC_OVERSAMPLING_SHIFT_11B` | `OVSCR_OVSS(11)` | 11-bit oversampling shift | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L338) |
| `OVSCR_OVSR(regval)` | `(BITS(16,25) & ((uint32_t)(regval) << 16U))` | write value to ADC_OVSAMPCTL_OVSR bit field | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L341) |
| `ADC_OVERSAMPLING_ALL_CONVERT` | `((uint32_t)0x00000000U)` | all oversampled conversions for a channel are done consecutively after a trigger | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L344) |
| `ADC_OVERSAMPLING_ONE_CONVERT` | `ADC_OVSAMPCTL_TOVS` | each oversampled conversion for a channel needs a trigger | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L345) |
| `SYNCCTL_ADCSCK(regval)` | `(BITS(16,19) & ((uint32_t)(regval) << 16U))` | write value to ADC_SYNCCTL_ADCSCK bit field | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L348) |
| `SYNCCTL_ADCCK(regval)` | `(BITS(20,23) & ((uint32_t)(regval) << 20U))` | write value to ADC_SYNCCTL_ADCCK bit field | \[349\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L349) |
| `ADC_CLK_SYNC_HCLK_DIV2` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(8))` | ADC sync clock mode HCLK div2 | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L350) |
| `ADC_CLK_SYNC_HCLK_DIV4` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(9))` | ADC sync clock mode HCLK div4 | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L351) |
| `ADC_CLK_SYNC_HCLK_DIV6` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(10))` | ADC sync clock mode HCLK div6 | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L352) |
| `ADC_CLK_SYNC_HCLK_DIV8` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(11))` | ADC sync clock mode HCLK div8 | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L353) |
| `ADC_CLK_SYNC_HCLK_DIV10` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(12))` | ADC sync clock mode HCLK div10 | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L354) |
| `ADC_CLK_SYNC_HCLK_DIV12` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(13))` | ADC sync clock mode HCLK div12 | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L355) |
| `ADC_CLK_SYNC_HCLK_DIV14` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(14))` | ADC sync clock mode HCLK div14 | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L356) |
| `ADC_CLK_SYNC_HCLK_DIV16` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(15))` | ADC sync clock mode HCLK div16 | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L357) |
| `ADC_CLK_ASYNC_DIV1` | `(SYNCCTL_ADCCK(0) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div1 | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L358) |
| `ADC_CLK_ASYNC_DIV2` | `(SYNCCTL_ADCCK(1) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div2 | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L359) |
| `ADC_CLK_ASYNC_DIV4` | `(SYNCCTL_ADCCK(2) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div4 | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L360) |
| `ADC_CLK_ASYNC_DIV6` | `(SYNCCTL_ADCCK(3) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div6 | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L361) |
| `ADC_CLK_ASYNC_DIV8` | `(SYNCCTL_ADCCK(4) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div8 | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L362) |
| `ADC_CLK_ASYNC_DIV10` | `(SYNCCTL_ADCCK(5) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div10 | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L363) |
| `ADC_CLK_ASYNC_DIV12` | `(SYNCCTL_ADCCK(6) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div12 | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L364) |
| `ADC_CLK_ASYNC_DIV16` | `(SYNCCTL_ADCCK(7) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div16 | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L365) |
| `ADC_CLK_ASYNC_DIV32` | `(SYNCCTL_ADCCK(8) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div32 | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L366) |
| `ADC_CLK_ASYNC_DIV64` | `(SYNCCTL_ADCCK(9) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div64 | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L367) |
| `ADC_CLK_ASYNC_DIV128` | `(SYNCCTL_ADCCK(10) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div128 | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L368) |
| `ADC_CLK_ASYNC_DIV256` | `(SYNCCTL_ADCCK(11) \| SYNCCTL_ADCSCK(0))` | ADC async clock mode div256 | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L369) |
| `SYNCCTL_SYNCDMA(regval)` | `(BITS(14,15) & ((uint32_t)(regval) << 14U))` | write value to ADC_SYNCCTL_SYNCDMA bit field | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L372) |
| `ADC_SYNC_DMA_DISABLE` | `SYNCCTL_SYNCDMA(0)` | ADC sync DMA disabled | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L373) |
| `ADC_SYNC_DMA_MODE0` | `SYNCCTL_SYNCDMA(1)` | ADC sync DMA mode 0 | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L374) |
| `ADC_SYNC_DMA_MODE1` | `SYNCCTL_SYNCDMA(2)` | ADC sync DMA mode 1 | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L375) |
| `SYNCCTL_SYNCDLY(regval)` | `(BITS(8,11) & ((uint32_t)(regval) << 8U))` | write value to ADC_SYNCCTL_SYNCDLY bit field | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L378) |
| `ADC_SYNC_DELAY_5CYCLE` | `SYNCCTL_SYNCDLY(0)` | the delay between 2 sampling phases in ADC synchronization modes to 5 ADC clock cycles. | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L379) |
| `ADC_SYNC_DELAY_6CYCLE` | `SYNCCTL_SYNCDLY(1)` | the delay between 2 sampling phases in ADC synchronization modes to 6 ADC clock cycles. | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L380) |
| `ADC_SYNC_DELAY_7CYCLE` | `SYNCCTL_SYNCDLY(2)` | the delay between 2 sampling phases in ADC synchronization modes to 7 ADC clock cycles. | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L381) |
| `ADC_SYNC_DELAY_8CYCLE` | `SYNCCTL_SYNCDLY(3)` | the delay between 2 sampling phases in ADC synchronization modes to 8 ADC clock cycles. | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L382) |
| `ADC_SYNC_DELAY_9CYCLE` | `SYNCCTL_SYNCDLY(4)` | the delay between 2 sampling phases in ADC synchronization modes to 9 ADC clock cycles. | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L383) |
| `ADC_SYNC_DELAY_10CYCLE` | `SYNCCTL_SYNCDLY(5)` | the delay between 2 sampling phases in ADC synchronization modes to 10 ADC clock cycles. | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L384) |
| `ADC_SYNC_DELAY_11CYCLE` | `SYNCCTL_SYNCDLY(6)` | the delay between 2 sampling phases in ADC synchronization modes to 11 ADC clock cycles. | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L385) |
| `ADC_SYNC_DELAY_12CYCLE` | `SYNCCTL_SYNCDLY(7)` | the delay between 2 sampling phases in ADC synchronization modes to 12 ADC clock cycles. | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L386) |
| `ADC_SYNC_DELAY_13CYCLE` | `SYNCCTL_SYNCDLY(8)` | the delay between 2 sampling phases in ADC synchronization modes to 13 ADC clock cycles. | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L387) |
| `ADC_SYNC_DELAY_14CYCLE` | `SYNCCTL_SYNCDLY(9)` | the delay between 2 sampling phases in ADC synchronization modes to 14 ADC clock cycles. | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L388) |
| `ADC_SYNC_DELAY_15CYCLE` | `SYNCCTL_SYNCDLY(10)` | the delay between 2 sampling phases in ADC synchronization modes to 15 ADC clock cycles. | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L389) |
| `ADC_SYNC_DELAY_16CYCLE` | `SYNCCTL_SYNCDLY(11)` | the delay between 2 sampling phases in ADC synchronization modes to 16 ADC clock cycles. | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L390) |
| `ADC_SYNC_DELAY_17CYCLE` | `SYNCCTL_SYNCDLY(12)` | the delay between 2 sampling phases in ADC synchronization modes to 17 ADC clock cycles. | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L391) |
| `ADC_SYNC_DELAY_18CYCLE` | `SYNCCTL_SYNCDLY(13)` | the delay between 2 sampling phases in ADC synchronization modes to 18 ADC clock cycles. | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L392) |
| `ADC_SYNC_DELAY_19CYCLE` | `SYNCCTL_SYNCDLY(14)` | the delay between 2 sampling phases in ADC synchronization modes to 19 ADC clock cycles. | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L393) |
| `ADC_SYNC_DELAY_20CYCLE` | `SYNCCTL_SYNCDLY(15)` | the delay between 2 sampling phases in ADC synchronization modes to 20 ADC clock cycles. | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L394) |
| `SYNCCTL_SYNCM(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0U))` | write value to ADC_SYNCCTL_SYNCM bit field | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L397) |
| `ADC_SYNC_MODE_INDEPENDENT` | `SYNCCTL_SYNCM(0)` | ADC synchronization mode disabled.All the ADCs work independently | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L398) |
| `ADC_DAUL_ROUTINE_PARALLEL_INSERTED_PARALLEL` | `SYNCCTL_SYNCM(1)` | combined routine parallel & inserted parallel mode | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L399) |
| `ADC_DAUL_ROUTINE_PARALLEL_INSERTED_ROTATION` | `SYNCCTL_SYNCM(2)` | combined routine parallel & trigger rotation mode | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L400) |
| `ADC_DAUL_INSERTED_PARALLEL` | `SYNCCTL_SYNCM(5)` | inserted parallel mode | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L401) |
| `ADC_DAUL_ROUTINE_PARALLEL` | `SYNCCTL_SYNCM(6)` | routine parallel mode | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L402) |
| `ADC_DAUL_ROUTINE_FOLLOW_UP` | `SYNCCTL_SYNCM(7)` | follow-up mode | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L403) |
| `ADC_DAUL_INSERTED_TRIGGER_ROTATION` | `SYNCCTL_SYNCM(9)` | trigger rotation mode | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L404) |
| `EXTERNAL_TRIGGER_DISABLE` | `((uint32_t)0x00000000U)` | external trigger disable | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L407) |
| `EXTERNAL_TRIGGER_RISING` | `((uint32_t)0x00000001U)` | rising edge of external trigger | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L408) |
| `EXTERNAL_TRIGGER_FALLING` | `((uint32_t)0x00000002U)` | falling edge of external trigger | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L409) |
| `EXTERNAL_TRIGGER_RISING_FALLING` | `((uint32_t)0x00000003U)` | rising and falling edge of external trigger | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L410) |
| `ADC_ROUTINE_CHANNEL` | `((uint8_t)0x01U)` | ADC routine sequence | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L413) |
| `ADC_INSERTED_CHANNEL` | `((uint8_t)0x02U)` | ADC inserted sequence | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L414) |
| `ADC_ROUTINE_INSERTED_CHANNEL` | `((uint8_t)0x03U)` | both routine and inserted sequence | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L415) |
| `ADC_CHANNEL_DISCON_DISABLE` | `((uint8_t)0x04U)` | disable discontinuous mode of routine & inserted channel | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L416) |
| `ADC_INSERTED_CHANNEL_0` | `((uint8_t)0x00U)` | ADC inserted channel 0 | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L419) |
| `ADC_INSERTED_CHANNEL_1` | `((uint8_t)0x01U)` | ADC inserted channel 1 | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L420) |
| `ADC_INSERTED_CHANNEL_2` | `((uint8_t)0x02U)` | ADC inserted channel 2 | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L421) |
| `ADC_INSERTED_CHANNEL_3` | `((uint8_t)0x03U)` | ADC inserted channel 3 | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L422) |
| `ADC_CHANNEL_0` | `((uint8_t)0x00U)` | ADC channel 0 | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L425) |
| `ADC_CHANNEL_1` | `((uint8_t)0x01U)` | ADC channel 1 | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L426) |
| `ADC_CHANNEL_2` | `((uint8_t)0x02U)` | ADC channel 2 | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L427) |
| `ADC_CHANNEL_3` | `((uint8_t)0x03U)` | ADC channel 3 | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L428) |
| `ADC_CHANNEL_4` | `((uint8_t)0x04U)` | ADC channel 4 | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L429) |
| `ADC_CHANNEL_5` | `((uint8_t)0x05U)` | ADC channel 5 | \[430\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L430) |
| `ADC_CHANNEL_6` | `((uint8_t)0x06U)` | ADC channel 6 | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L431) |
| `ADC_CHANNEL_7` | `((uint8_t)0x07U)` | ADC channel 7 | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L432) |
| `ADC_CHANNEL_8` | `((uint8_t)0x08U)` | ADC channel 8 | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L433) |
| `ADC_CHANNEL_9` | `((uint8_t)0x09U)` | ADC channel 9 | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L434) |
| `ADC_CHANNEL_10` | `((uint8_t)0x0AU)` | ADC channel 10 | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L435) |
| `ADC_CHANNEL_11` | `((uint8_t)0x0BU)` | ADC channel 11 | \[436\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L436) |
| `ADC_CHANNEL_12` | `((uint8_t)0x0CU)` | ADC channel 12 | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L437) |
| `ADC_CHANNEL_13` | `((uint8_t)0x0DU)` | ADC channel 13 | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L438) |
| `ADC_CHANNEL_14` | `((uint8_t)0x0EU)` | ADC channel 14 | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L439) |
| `ADC_CHANNEL_15` | `((uint8_t)0x0FU)` | ADC channel 15 | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L440) |
| `ADC_CHANNEL_16` | `((uint8_t)0x10U)` | ADC channel 16 | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L441) |
| `ADC_CHANNEL_17` | `((uint8_t)0x11U)` | ADC channel 17 | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L442) |
| `ADC_CHANNEL_18` | `((uint8_t)0x12U)` | ADC channel 18 | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L443) |
| `ADC_CHANNEL_19` | `((uint8_t)0x13U)` | ADC channel 19 | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L444) |
| `ADC_CHANNEL_20` | `((uint8_t)0x14U)` | ADC channel 20 | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L445) |
| `ADC_AWD1_2_SELECTION_CHANNEL_0` | `((uint32_t)0x00000001U)` | ADC channel 0 analog watchdog 1/2 selection | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L448) |
| `ADC_AWD1_2_SELECTION_CHANNEL_1` | `((uint32_t)0x00000002U)` | ADC channel 1 analog watchdog 1/2 selection | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L449) |
| `ADC_AWD1_2_SELECTION_CHANNEL_2` | `((uint32_t)0x00000004U)` | ADC channel 2 analog watchdog 1/2 selection | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L450) |
| `ADC_AWD1_2_SELECTION_CHANNEL_3` | `((uint32_t)0x00000008U)` | ADC channel 3 analog watchdog 1/2 selection | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L451) |
| `ADC_AWD1_2_SELECTION_CHANNEL_4` | `((uint32_t)0x00000010U)` | ADC channel 4 analog watchdog 1/2 selection | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L452) |
| `ADC_AWD1_2_SELECTION_CHANNEL_5` | `((uint32_t)0x00000020U)` | ADC channel 5 analog watchdog 1/2 selection | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L453) |
| `ADC_AWD1_2_SELECTION_CHANNEL_6` | `((uint32_t)0x00000040U)` | ADC channel 6 analog watchdog 1/2 selection | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L454) |
| `ADC_AWD1_2_SELECTION_CHANNEL_7` | `((uint32_t)0x00000080U)` | ADC channel 7 analog watchdog 1/2 selection | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L455) |
| `ADC_AWD1_2_SELECTION_CHANNEL_8` | `((uint32_t)0x00000100U)` | ADC channel 8 analog watchdog 1/2 selection | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L456) |
| `ADC_AWD1_2_SELECTION_CHANNEL_9` | `((uint32_t)0x00000200U)` | ADC channel 9 analog watchdog 1/2 selection | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L457) |
| `ADC_AWD1_2_SELECTION_CHANNEL_10` | `((uint32_t)0x00000400U)` | ADC channel 10 analog watchdog 1/2 selection | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L458) |
| `ADC_AWD1_2_SELECTION_CHANNEL_11` | `((uint32_t)0x00000800U)` | ADC channel 11 analog watchdog 1/2 selection | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L459) |
| `ADC_AWD1_2_SELECTION_CHANNEL_12` | `((uint32_t)0x00001000U)` | ADC channel 12 analog watchdog 1/2 selection | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L460) |
| `ADC_AWD1_2_SELECTION_CHANNEL_13` | `((uint32_t)0x00002000U)` | ADC channel 13 analog watchdog 1/2 selection | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L461) |
| `ADC_AWD1_2_SELECTION_CHANNEL_14` | `((uint32_t)0x00004000U)` | ADC channel 14 analog watchdog 1/2 selection | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L462) |
| `ADC_AWD1_2_SELECTION_CHANNEL_15` | `((uint32_t)0x00008000U)` | ADC channel 15 analog watchdog 1/2 selection | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L463) |
| `ADC_AWD1_2_SELECTION_CHANNEL_16` | `((uint32_t)0x00010000U)` | ADC channel 16 analog watchdog 1/2 selection | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L464) |
| `ADC_AWD1_2_SELECTION_CHANNEL_17` | `((uint32_t)0x00020000U)` | ADC channel 17 analog watchdog 1/2 selection | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L465) |
| `ADC_AWD1_2_SELECTION_CHANNEL_18` | `((uint32_t)0x00040000U)` | ADC channel 18 analog watchdog 1/2 selection | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L466) |
| `ADC_AWD1_2_SELECTION_CHANNEL_19` | `((uint32_t)0x00080000U)` | ADC channel 19 analog watchdog 1/2 selection | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L467) |
| `ADC_AWD1_2_SELECTION_CHANNEL_20` | `((uint32_t)0x00100000U)` | ADC channel 20 analog watchdog 1/2 selection | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L468) |
| `ADC_AWD1_2_SELECTION_CHANNEL_ALL` | `((uint32_t)0x003FFFFFU)` | all ADC channels analog watchdog 1/2 selection | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L469) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_0` | `((uint32_t)0x00000001U)` | ADC channel 0 differential mode | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L472) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_1` | `((uint32_t)0x00000002U)` | ADC channel 1 differential mode | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L473) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_2` | `((uint32_t)0x00000004U)` | ADC channel 2 differential mode | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L474) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_3` | `((uint32_t)0x00000008U)` | ADC channel 3 differential mode | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L475) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_4` | `((uint32_t)0x00000010U)` | ADC channel 4 differential mode | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L476) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_5` | `((uint32_t)0x00000020U)` | ADC channel 5 differential mode | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L477) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_6` | `((uint32_t)0x00000040U)` | ADC channel 6 differential mode | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L478) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_7` | `((uint32_t)0x00000080U)` | ADC channel 7 differential mode | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L479) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_8` | `((uint32_t)0x00000100U)` | ADC channel 8 differential mode | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L480) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_9` | `((uint32_t)0x00000200U)` | ADC channel 9 differential mode | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L481) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_10` | `((uint32_t)0x00000400U)` | ADC channel 10 differential mode | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L482) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_11` | `((uint32_t)0x00000800U)` | ADC channel 11 differential mode | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L483) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_12` | `((uint32_t)0x00001000U)` | ADC channel 12 differential mode | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L484) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_13` | `((uint32_t)0x00002000U)` | ADC channel 13 differential mode | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L485) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_14` | `((uint32_t)0x00004000U)` | ADC channel 14 differential mode | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L486) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_15` | `((uint32_t)0x00008000U)` | ADC channel 15 differential mode | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L487) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_16` | `((uint32_t)0x00010000U)` | ADC channel 16 differential mode | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L488) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_17` | `((uint32_t)0x00020000U)` | ADC channel 17 differential mode | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L489) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_18` | `((uint32_t)0x00040000U)` | ADC channel 18 differential mode | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L490) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_19` | `((uint32_t)0x00080000U)` | ADC channel 19 differential mode | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L491) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_20` | `((uint32_t)0x00100000U)` | ADC channel 20 differential mode | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L492) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_21` | `((uint32_t)0x00200000U)` | ADC channel 21 differential mode | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L493) |
| `ADC_DIFFERENTIAL_MODE_CHANNEL_ALL` | `((uint32_t)0x003FFFFFU)` | all ADC channels differential mode | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_adc.h#L494) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
