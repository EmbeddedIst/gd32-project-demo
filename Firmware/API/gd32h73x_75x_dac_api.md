# GD32H73X 75X DAC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_dac.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h)。
- 实现文件：[gd32h73x_75x_dac.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c)。

## 函数 API

提取到 29 个顶层函数声明/内联函数。

### `dac_deinit`

```c
void dac_deinit(uint32_t dac_periph);
```

**说明：** deinitialize DAC (API_ID(0x0001U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:295](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L295)；[gd32h73x_75x_dac.c:52](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L52)。

### `dac_enable`

```c
void dac_enable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** enable DAC (API_ID(0x0002U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:297](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L297)；[gd32h73x_75x_dac.c:72](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L72)。

### `dac_disable`

```c
void dac_disable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** disable DAC (API_ID(0x0003U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:299](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L299)；[gd32h73x_75x_dac.c:90](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L90)。

### `dac_dma_enable`

```c
void dac_dma_enable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** enable DAC DMA function (API_ID(0x0004U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:301](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L301)；[gd32h73x_75x_dac.c:108](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L108)。

### `dac_dma_disable`

```c
void dac_dma_disable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** disable DAC DMA function (API_ID(0x0005U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:303](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L303)；[gd32h73x_75x_dac.c:126](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L126)。

### `dac_mode_config`

```c
void dac_mode_config(uint32_t dac_periph, uint32_t dac_out, uint32_t mode);
```

**说明：** configure DAC mode (API_ID(0x0006U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `mode` \\[in\\]: DAC working mode only one parameter can be selected which is shown as below:
  - 取值/补充：NORMAL_PIN_BUFFON: DAC_OUT_x work in normal mode and connect to external pin with buffer enable
  - 取值/补充：NORMAL_PIN_PERIPHERAL_BUFFON: DAC_OUT_x work in normal mode and connect to external pin and on chip peripherals with buffer enable
  - 取值/补充：NORMAL_PIN_BUFFOFF: DAC_OUT_x work in normal mode and connect to external pin with buffer disable
  - 取值/补充：NORMAL_PIN_PERIPHERAL_BUFFOFF: DAC_OUT_x work in normal mode and connect to on chip peripherals with buffer disable
  - 取值/补充：SAMPLEKEEP_PIN_BUFFON: DAC_OUT_x work in sample and keep mode and connect to external pin with buffer enable
  - 取值/补充：SAMPLEKEEP_PIN_PERIPHERAL_BUFFON: DAC_OUT_x work in sample and keep mode and connect to external pin and on
    chip peripherals with buffer enable
  - 取值/补充：SAMPLEKEEP_PIN_BUFFOFF: DAC_OUT_x work in sample and keep mode and connect to external pin and on chip peripherals with buffer enable
  - 取值/补充：SAMPLEKEEP_PIN_PERIPHERAL_BUFFOFF: DAC_OUT_x work in sample and keep mode and connect to on chip peripherals with buffer disable
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:307](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L307)；[gd32h73x_75x_dac.c:154](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L154)。

### `dac_trimming_value_get`

```c
uint32_t dac_trimming_value_get(uint32_t dac_periph, uint32_t dac_out);
```

**说明：** get the DACx trimming value (API_ID(0x0007U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- DACx trimming value

定义位置：[gd32h73x_75x_dac.h:309](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L309)；[gd32h73x_75x_dac.c:176](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L176)。

### `dac_trimming_value_set`

```c
void dac_trimming_value_set(uint32_t dac_periph, uint32_t dac_out, uint32_t trim_value);
```

**说明：** set the DACx trimming value (API_ID(0x0008U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `trim_value` \\[in\\]: set new DAC trimming value

定义位置：[gd32h73x_75x_dac.h:311](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L311)；[gd32h73x_75x_dac.c:197](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L197)。

### `dac_trimming_enable`

```c
void dac_trimming_enable(uint32_t dac_periph, uint32_t dac_out);
```

**说明：** enable the DACx trimming (API_ID(0x0009U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)

定义位置：[gd32h73x_75x_dac.h:313](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L313)；[gd32h73x_75x_dac.c:224](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L224)。

### `dac_output_value_get`

```c
uint16_t dac_output_value_get(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** get DAC output value (API_ID(0x000AU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- DAC output data: 0~4095

定义位置：[gd32h73x_75x_dac.h:317](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L317)；[gd32h73x_75x_dac.c:244](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L244)。

### `dac_data_set`

```c
void dac_data_set(uint32_t dac_periph, uint8_t dac_out, uint32_t dac_align, uint16_t data);
```

**说明：** set DAC data holding register value (API_ID(0x000BU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `dac_align` \\[in\\]: DAC data alignment mode only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_ALIGN_12B_R: 12-bit right-aligned data
  - 取值/补充：DAC_ALIGN_12B_L: 12-bit left-aligned data
  - 取值/补充：DAC_ALIGN_8B_R: 8-bit right-aligned data
- `data` \\[in\\]: data to be loaded(0~4095)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:319](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L319)；[gd32h73x_75x_dac.c:273](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L273)。

### `dac_trigger_enable`

```c
void dac_trigger_enable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** enable DAC trigger (API_ID(0x000CU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:323](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L323)；[gd32h73x_75x_dac.c:323](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L323)。

### `dac_trigger_disable`

```c
void dac_trigger_disable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** disable DAC trigger (API_ID(0x000DU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:325](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L325)；[gd32h73x_75x_dac.c:341](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L341)。

### `dac_trigger_source_config`

```c
void dac_trigger_source_config(uint32_t dac_periph, uint8_t dac_out, uint32_t triggersource);
```

**说明：** configure DAC trigger source (API_ID(0x000EU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `triggersource` \\[in\\]: external trigger of DAC only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_TRIGGER_EXTERNAL: external trigger selected by TRIGSEL
  - 取值/补充：DAC_TRIGGER_SOFTWARE: software trigger
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:327](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L327)；[gd32h73x_75x_dac.c:363](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L363)。

### `dac_software_trigger_enable`

```c
void dac_software_trigger_enable(uint32_t dac_periph, uint8_t dac_out);
```

**说明：** enable DAC software trigger (API_ID(0x000FU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:329](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L329)；[gd32h73x_75x_dac.c:384](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L384)。

### `dac_wave_mode_config`

```c
void dac_wave_mode_config(uint32_t dac_periph, uint8_t dac_out, uint32_t wave_mode);
```

**说明：** configure DAC wave mode (API_ID(0x0010U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `wave_mode` \\[in\\]: DAC wave mode only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_WAVE_DISABLE: wave mode disable
  - 取值/补充：DAC_WAVE_MODE_LFSR: LFSR noise mode
  - 取值/补充：DAC_WAVE_MODE_TRIANGLE: triangle noise mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:333](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L333)；[gd32h73x_75x_dac.c:407](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L407)。

### `dac_lfsr_noise_config`

```c
void dac_lfsr_noise_config(uint32_t dac_periph, uint8_t dac_out, uint32_t unmask_bits);
```

**说明：** configure DAC LFSR noise mode (API_ID(0x0011U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `unmask_bits` \\[in\\]: LFSR noise unmask bits only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_LFSR_BIT0: unmask the LFSR bit0
  - 取值/补充：DAC_LFSR_BITS1_0: unmask the LFSR bits\\[1:0\\]
  - 取值/补充：DAC_LFSR_BITS2_0: unmask the LFSR bits\\[2:0\\]
  - 取值/补充：DAC_LFSR_BITS3_0: unmask the LFSR bits\\[3:0\\]
  - 取值/补充：DAC_LFSR_BITS4_0: unmask the LFSR bits\\[4:0\\]
  - 取值/补充：DAC_LFSR_BITS5_0: unmask the LFSR bits\\[5:0\\]
  - 取值/补充：DAC_LFSR_BITS6_0: unmask the LFSR bits\\[6:0\\]
  - 取值/补充：DAC_LFSR_BITS7_0: unmask the LFSR bits\\[7:0\\]
  - 取值/补充：DAC_LFSR_BITS8_0: unmask the LFSR bits\\[8:0\\]
  - 取值/补充：DAC_LFSR_BITS9_0: unmask the LFSR bits\\[9:0\\]
  - 取值/补充：DAC_LFSR_BITS10_0: unmask the LFSR bits\\[10:0\\]
  - 取值/补充：DAC_LFSR_BITS11_0: unmask the LFSR bits\\[11:0\\]
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:335](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L335)；[gd32h73x_75x_dac.c:443](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L443)。

### `dac_triangle_noise_config`

```c
void dac_triangle_noise_config(uint32_t dac_periph, uint8_t dac_out, uint32_t amplitude);
```

**说明：** configure DAC triangle noise mode (API_ID(0x0012U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `amplitude` \\[in\\]: the amplitude of the triangle only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_1: triangle amplitude is 1
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_3: triangle amplitude is 3
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_7: triangle amplitude is 7
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_15: triangle amplitude is 15
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_31: triangle amplitude is 31
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_63: triangle amplitude is 63
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_127: triangle amplitude is 127
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_255: triangle amplitude is 255
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_511: triangle amplitude is 511
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_1023: triangle amplitude is 1023
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_2047: triangle amplitude is 2047
  - 取值/补充：DAC_TRIANGLE_AMPLITUDE_4095: triangle amplitude is 4095
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:337](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L337)；[gd32h73x_75x_dac.c:479](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L479)。

### `dac_concurrent_enable`

```c
void dac_concurrent_enable(uint32_t dac_periph);
```

**说明：** enable DAC concurrent mode (API_ID(0x0013U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:341](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L341)；[gd32h73x_75x_dac.c:500](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L500)。

### `dac_concurrent_disable`

```c
void dac_concurrent_disable(uint32_t dac_periph);
```

**说明：** disable DAC concurrent mode (API_ID(0x0014U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:343](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L343)；[gd32h73x_75x_dac.c:514](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L514)。

### `dac_concurrent_software_trigger_enable`

```c
void dac_concurrent_software_trigger_enable(uint32_t dac_periph);
```

**说明：** enable DAC concurrent software trigger (API_ID(0x0015U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:345](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L345)；[gd32h73x_75x_dac.c:528](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L528)。

### `dac_concurrent_data_set`

```c
void dac_concurrent_data_set(uint32_t dac_periph, uint32_t dac_align, uint16_t data0, uint16_t data1);
```

**说明：** set DAC concurrent mode data holding register value (API_ID(0x0016U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_align` \\[in\\]: DAC data alignment mode only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_ALIGN_12B_R: 12-bit right-aligned data
  - 取值/补充：DAC_ALIGN_12B_L: 12-bit left-aligned data
  - 取值/补充：DAC_ALIGN_8B_R: 8-bit right-aligned data
- `data0` \\[in\\]: data to be loaded(0~4095)
- `data1` \\[in\\]: data to be loaded(0~4095)
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:347](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L347)；[gd32h73x_75x_dac.c:549](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L549)。

### `dac_sample_keep_mode_config`

```c
void dac_sample_keep_mode_config(uint32_t dac_periph, uint32_t dac_out, uint32_t sample_time, uint32_t keep_time, uint32_t refresh_time);
```

**说明：** set DAC sample and keep time value (API_ID(0x0017U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `dac_out` \\[in\\]: DAC_OUTx(x=0,1)
- `sample_time` \\[in\\]: DAC sample time
- `keep_time` \\[in\\]: DAC keep time
- `refresh_time` \\[in\\]: DAC refresh time
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:351](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L351)；[gd32h73x_75x_dac.c:584](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L584)。

### `dac_flag_get`

```c
FlagStatus dac_flag_get(uint32_t dac_periph, uint32_t flag);
```

**说明：** get DAC flag (API_ID(0x0018U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `flag` \\[in\\]: the DAC status flags, only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_FLAG_DDUDR0: DACx_OUT0 DMA underrun flag
  - 取值/补充：DAC_FLAG_CALF0: DACx_OUT0 calibration offset flag
  - 取值/补充：DAC_FLAG_BWT0: DACx_OUT0 sample and keep wtire enable flag
  - 取值/补充：DAC_FLAG_DDUDR1: DACx_OUT1 DMA underrun flag
  - 取值/补充：DAC_FLAG_CALF1: DACx_OUT1 calibration offset flag
  - 取值/补充：DAC_FLAG_BWT1: DACx_OUT1 sample and keep wtire enable flag
**返回值：**
- the state of DAC bit(SET or RESET)

定义位置：[gd32h73x_75x_dac.h:355](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L355)；[gd32h73x_75x_dac.c:625](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L625)。

### `dac_flag_clear`

```c
void dac_flag_clear(uint32_t dac_periph, uint32_t flag);
```

**说明：** clear DAC flag (API_ID(0x0019U))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `flag` \\[in\\]: DAC flag only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_FLAG_DDUDR0: DACx_OUT0 DMA underrun flag
  - 取值/补充：DAC_FLAG_CALF0: DACx_OUT0 calibration offset flag
  - 取值/补充：DAC_FLAG_BWT0: DACx_OUT0 sample and keep wtire enable flag
  - 取值/补充：DAC_FLAG_DDUDR1: DACx_OUT1 DMA underrun flag
  - 取值/补充：DAC_FLAG_CALF1: DACx_OUT1 calibration offset flag
  - 取值/补充：DAC_FLAG_BWT1: DACx_OUT1 sample and keep wtire enable flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:357](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L357)；[gd32h73x_75x_dac.c:656](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L656)。

### `dac_interrupt_enable`

```c
void dac_interrupt_enable(uint32_t dac_periph, uint32_t interrupt);
```

**说明：** enable DAC interrupt (API_ID(0x001AU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `interrupt` \\[in\\]: the DAC interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_INT_DDUDR0: DACx_OUT0 DMA underrun interrupt
  - 取值/补充：DAC_INT_DDUDR1: DACx_OUT1 DMA underrun interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:359](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L359)；[gd32h73x_75x_dac.c:676](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L676)。

### `dac_interrupt_disable`

```c
void dac_interrupt_disable(uint32_t dac_periph, uint32_t interrupt);
```

**说明：** disable DAC interrupt (API_ID(0x001BU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `interrupt` \\[in\\]: the DAC interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_INT_DDUDR0: DACx_OUT0 DMA underrun interrupt
  - 取值/补充：DAC_INT_DDUDR1: DACx_OUT1 DMA underrun interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:361](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L361)；[gd32h73x_75x_dac.c:696](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L696)。

### `dac_interrupt_flag_get`

```c
FlagStatus dac_interrupt_flag_get(uint32_t dac_periph, uint32_t int_flag);
```

**说明：** get DAC interrupt flag (API_ID(0x001CU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `int_flag` \\[in\\]: DAC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_INT_FLAG_DDUDR0: DACx_OUT0 DMA underrun interrupt flag
  - 取值/补充：DAC_INT_FLAG_DDUDR1: DACx_OUT1 DMA underrun interrupt flag
**返回值：**
- the state of DAC interrupt flag(SET or RESET)

定义位置：[gd32h73x_75x_dac.h:363](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L363)；[gd32h73x_75x_dac.c:716](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L716)。

### `dac_interrupt_flag_clear`

```c
void dac_interrupt_flag_clear(uint32_t dac_periph, uint32_t int_flag);
```

**说明：** clear DAC interrupt flag (API_ID(0x001DU))
**参数：**
- `dac_periph` \\[in\\]: DACx(x=0)
- `int_flag` \\[in\\]: DAC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：DAC_INT_FLAG_DDUDR0: DACx_OUT0 DMA underrun interrupt flag
  - 取值/补充：DAC_INT_FLAG_DDUDR1: DACx_OUT1 DMA underrun interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dac.h:365](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L365)；[gd32h73x_75x_dac.c:748](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dac.c#L748)。

## 宏、寄存器与常量

共 157 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `DAC0` | `(DAC_BASE)` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L41) |
| `DAC_CTL0(dacx)` | `REG32((dacx) + 0x00000000U)` | DACx control register 0 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L44) |
| `DAC_SWT(dacx)` | `REG32((dacx) + 0x00000004U)` | DACx software trigger register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L45) |
| `DAC_OUT0_R12DH(dacx)` | `REG32((dacx) + 0x00000008U)` | DACx_OUT0 12-bit right-aligned data holding register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L46) |
| `DAC_OUT0_L12DH(dacx)` | `REG32((dacx) + 0x0000000CU)` | DACx_OUT0 12-bit left-aligned data holding register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L47) |
| `DAC_OUT0_R8DH(dacx)` | `REG32((dacx) + 0x00000010U)` | DACx_OUT0 8-bit right-aligned data holding register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L48) |
| `DAC_OUT1_R12DH(dacx)` | `REG32((dacx) + 0x00000014U)` | DACx_OUT1 12-bit right-aligned data holding register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L49) |
| `DAC_OUT1_L12DH(dacx)` | `REG32((dacx) + 0x00000018U)` | DACx_OUT1 12-bit left-aligned data holding register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L50) |
| `DAC_OUT1_R8DH(dacx)` | `REG32((dacx) + 0x0000001CU)` | DACx_OUT1 8-bit right-aligned data holding register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L51) |
| `DACC_R12DH(dacx)` | `REG32((dacx) + 0x00000020U)` | DACx concurrent mode 12-bit right-aligned data holding register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L52) |
| `DACC_L12DH(dacx)` | `REG32((dacx) + 0x00000024U)` | DACx concurrent mode 12-bit left-aligned data holding register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L53) |
| `DACC_R8DH(dacx)` | `REG32((dacx) + 0x00000028U)` | DACx concurrent mode 8-bit right-aligned data holding register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L54) |
| `DAC_OUT0_DO(dacx)` | `REG32((dacx) + 0x0000002CU)` | DACx_OUT0 data output register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L55) |
| `DAC_OUT1_DO(dacx)` | `REG32((dacx) + 0x00000030U)` | DACx_OUT1 data output register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L56) |
| `DAC_STAT0(dacx)` | `REG32((dacx) + 0x00000034U)` | DACx status register 0 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L57) |
| `DAC_CALR(dacx)` | `REG32((dacx) + 0x00000038U)` | DACx calibration register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L58) |
| `DAC_MDCR(dacx)` | `REG32((dacx) + 0x0000003CU)` | DACx mode control register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L59) |
| `DAC_SKSTR0(dacx)` | `REG32((dacx) + 0x00000040U)` | DACx sample and keep sample time register 0 | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L60) |
| `DAC_SKSTR1(dacx)` | `REG32((dacx) + 0x00000044U)` | DACx sample and keep sample time register 1 | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L61) |
| `DAC_SKKTR(dacx)` | `REG32((dacx) + 0x00000048U)` | DACx sample and keep keep time register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L62) |
| `DAC_SKRTR(dacx)` | `REG32((dacx) + 0x0000004CU)` | DACx sample and keep refresh time register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L63) |
| `DAC_CTL0_DEN0` | `BIT(0)` | DACx_OUT0 enable | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L67) |
| `DAC_CTL0_DTEN0` | `BIT(1)` | DACx_OUT0 trigger enable | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L68) |
| `DAC_CTL0_DTSEL0` | `BITS(2,3)` | DACx_OUT0 trigger selection | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L69) |
| `DAC_CTL0_DWM0` | `BITS(6,7)` | DACx_OUT0 noise wave mode | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L70) |
| `DAC_CTL0_DWBW0` | `BITS(8,11)` | DACx_OUT0 noise wave bit width | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L71) |
| `DAC_CTL0_DDMAEN0` | `BIT(12)` | DACx_OUT0 DMA enable | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L72) |
| `DAC_CTL0_DDUDRIE0` | `BIT(13)` | DACx_OUT0 DMA underrun interrupt enable | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L73) |
| `DAC_CTL0_CALEN0` | `BIT(14)` | DACx_OUT0 calibration enable | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L74) |
| `DAC_CTL0_DEN1` | `BIT(16)` | DACx_OUT1 enable bit | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L75) |
| `DAC_CTL0_DTEN1` | `BIT(17)` | DACx_OUT1 trigger enable | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L76) |
| `DAC_CTL0_DTSEL1` | `BITS(18,19)` | DACx_OUT1 trigger selection | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L77) |
| `DAC_CTL0_DWM1` | `BITS(22,23)` | DACx_OUT1 noise wave mode | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L78) |
| `DAC_CTL0_DWBW1` | `BITS(24,27)` | DACx_OUT1 noise wave bit width | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L79) |
| `DAC_CTL0_DDMAEN1` | `BIT(28)` | DACx_OUT1 DMA enable | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L80) |
| `DAC_CTL0_DDUDRIE1` | `BIT(29)` | DACx_OUT1 DMA underrun interrupt enable | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L81) |
| `DAC_CTL0_CALEN1` | `BIT(30)` | DACx_OUT1 calibration enable | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L82) |
| `DAC_SWT_SWTR0` | `BIT(0)` | DACx_OUT0 software trigger | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L85) |
| `DAC_SWT_SWTR1` | `BIT(1)` | DACx_OUT1 software trigger | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L86) |
| `DAC_OUT0_DH_R12` | `BITS(0,11)` | DACx_OUT0 12-bit right-aligned data | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L89) |
| `DAC_OUT0_DH_L12` | `BITS(4,15)` | DACx_OUT0 12-bit left-aligned data | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L92) |
| `DAC_OUT0_DH_R8DH` | `BITS(0,7)` | DACx_OUT0 8-bit right-aligned data | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L95) |
| `DAC_OUT1_DH_R12` | `BITS(0,11)` | DACx_OUT1 12-bit right-aligned data | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L98) |
| `DAC_OUT1_DH_L12` | `BITS(4,15)` | DACx_OUT1 12-bit left-aligned data | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L101) |
| `DAC_OUT1_DH_R8` | `BITS(0,7)` | DACx_OUT1 8-bit right-aligned data | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L104) |
| `DACC_OUT0_DH_R12` | `BITS(0,11)` | DAC concurrent mode DACx_OUT0 12-bit right-aligned data | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L107) |
| `DACC_OUT1_DH_R12` | `BITS(16,27)` | DAC concurrent mode DACx_OUT1 12-bit right-aligned data | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L108) |
| `DACC_OUT0_DH_L12` | `BITS(4,15)` | DAC concurrent mode DACx_OUT0 12-bit left-aligned data | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L111) |
| `DACC_OUT1_DH_L12` | `BITS(20,31)` | DAC concurrent mode DACx_OUT1 12-bit left-aligned data | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L112) |
| `DACC_OUT0_DH_R8` | `BITS(0,7)` | DAC concurrent mode DACx_OUT0 8-bit right-aligned data | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L115) |
| `DACC_OUT1_DH_R8` | `BITS(8,15)` | DAC concurrent mode DACx_OUT1 8-bit right-aligned data | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L116) |
| `DAC_OUT0_DO_BITS` | `BITS(0,11)` | DACx_OUT0 12-bit output data | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L119) |
| `DAC_OUT1_DO_BITS` | `BITS(0,11)` | DACx_OUT1 12-bit output data | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L122) |
| `DAC_STAT0_DDUDR0` | `BIT(13)` | DACx_OUT0 DMA underrun flag | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L125) |
| `DAC_STAT0_CALF0` | `BIT(14)` | DACx_OUT0 calibration offset flag | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L126) |
| `DAC_STAT0_BWT0` | `BIT(15)` | DACx_OUT0 SKSTR0 writing flag | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L127) |
| `DAC_STAT0_DDUDR1` | `BIT(29)` | DACx_OUT1 DMA underrun flag | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L128) |
| `DAC_STAT0_CALF1` | `BIT(30)` | DACx_OUT1 calibration offset flag | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L129) |
| `DAC_STAT0_BWT1` | `BIT(31)` | DACx_OUT1 SKSTR1 writing flag | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L130) |
| `DAC_CALR_OTV0` | `BITS(0,4)` | DACx_OUT0 offset calibration value | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L133) |
| `DAC_CALR_OTV1` | `BITS(16,20)` | DACx_OUT1 offset calibration value | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L134) |
| `DAC_MDCR_MODE0` | `BITS(0,2)` | DACx_OUT0 mode | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L137) |
| `DAC_MDCR_MODE1` | `BITS(16,18)` | DACx_OUT1 mode | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L138) |
| `DAC_SKSTR0_TSAMP0` | `BITS(0,9)` | DACx_OUT0 sample time | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L141) |
| `DAC_SKSTR1_TSAMP1` | `BITS(0,9)` | DACx_OUT1 sample time | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L144) |
| `DAC_SKKTR_TKEEP0` | `BITS(0,9)` | DACx_OUT0 keep time | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L147) |
| `DAC_SKKTR_TKEEP1` | `BITS(16,25)` | DACx_OUT1 keep time | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L148) |
| `DAC_SKRTR_TREF0` | `BITS(0,7)` | DACx_OUT0 refresh time | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L151) |
| `DAC_SKRTR_TREF1` | `BITS(16,23)` | DACx_OUT1 refresh time | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L152) |
| `CTL0_DTSEL(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2U))` | — | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L156) |
| `DAC_TRIGGER_EXTERNAL` | `CTL0_DTSEL(0)` | external trigger selected from TRIGSEL | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L157) |
| `DAC_TRIGGER_SOFTWARE` | `CTL0_DTSEL(1)` | software trigger | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L158) |
| `CTL_DWM(regval)` | `(BITS(6,7) & ((uint32_t)(regval) << 6))` | — | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L161) |
| `DAC_WAVE_DISABLE` | `CTL_DWM(0)` | wave disabled | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L162) |
| `DAC_WAVE_MODE_LFSR` | `CTL_DWM(1)` | LFSR noise mode | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L163) |
| `DAC_WAVE_MODE_TRIANGLE` | `CTL_DWM(2)` | triangle noise mode | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L164) |
| `DWBW(regval)` | `(BITS(8, 11) & ((uint32_t)(regval) << 8))` | — | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L167) |
| `DAC_WAVE_BIT_WIDTH_1` | `DWBW(0)` | bit width of the wave signal is 1 | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L168) |
| `DAC_WAVE_BIT_WIDTH_2` | `DWBW(1)` | bit width of the wave signal is 2 | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L169) |
| `DAC_WAVE_BIT_WIDTH_3` | `DWBW(2)` | bit width of the wave signal is 3 | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L170) |
| `DAC_WAVE_BIT_WIDTH_4` | `DWBW(3)` | bit width of the wave signal is 4 | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L171) |
| `DAC_WAVE_BIT_WIDTH_5` | `DWBW(4)` | bit width of the wave signal is 5 | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L172) |
| `DAC_WAVE_BIT_WIDTH_6` | `DWBW(5)` | bit width of the wave signal is 6 | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L173) |
| `DAC_WAVE_BIT_WIDTH_7` | `DWBW(6)` | bit width of the wave signal is 7 | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L174) |
| `DAC_WAVE_BIT_WIDTH_8` | `DWBW(7)` | bit width of the wave signal is 8 | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L175) |
| `DAC_WAVE_BIT_WIDTH_9` | `DWBW(8)` | bit width of the wave signal is 9 | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L176) |
| `DAC_WAVE_BIT_WIDTH_10` | `DWBW(9)` | bit width of the wave signal is 10 | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L177) |
| `DAC_WAVE_BIT_WIDTH_11` | `DWBW(10)` | bit width of the wave signal is 11 | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L178) |
| `DAC_WAVE_BIT_WIDTH_12` | `DWBW(11)` | bit width of the wave signal is 12 | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L179) |
| `DAC_LFSR_BIT0` | `DAC_WAVE_BIT_WIDTH_1` | unmask the LFSR bit0 | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L182) |
| `DAC_LFSR_BITS1_0` | `DAC_WAVE_BIT_WIDTH_2` | unmask the LFSR bits\\[1:0\\] | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L183) |
| `DAC_LFSR_BITS2_0` | `DAC_WAVE_BIT_WIDTH_3` | unmask the LFSR bits\\[2:0\\] | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L184) |
| `DAC_LFSR_BITS3_0` | `DAC_WAVE_BIT_WIDTH_4` | unmask the LFSR bits\\[3:0\\] | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L185) |
| `DAC_LFSR_BITS4_0` | `DAC_WAVE_BIT_WIDTH_5` | unmask the LFSR bits\\[4:0\\] | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L186) |
| `DAC_LFSR_BITS5_0` | `DAC_WAVE_BIT_WIDTH_6` | unmask the LFSR bits\\[5:0\\] | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L187) |
| `DAC_LFSR_BITS6_0` | `DAC_WAVE_BIT_WIDTH_7` | unmask the LFSR bits\\[6:0\\] | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L188) |
| `DAC_LFSR_BITS7_0` | `DAC_WAVE_BIT_WIDTH_8` | unmask the LFSR bits\\[7:0\\] | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L189) |
| `DAC_LFSR_BITS8_0` | `DAC_WAVE_BIT_WIDTH_9` | unmask the LFSR bits\\[8:0\\] | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L190) |
| `DAC_LFSR_BITS9_0` | `DAC_WAVE_BIT_WIDTH_10` | unmask the LFSR bits\\[9:0\\] | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L191) |
| `DAC_LFSR_BITS10_0` | `DAC_WAVE_BIT_WIDTH_11` | unmask the LFSR bits\\[10:0\\] | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L192) |
| `DAC_LFSR_BITS11_0` | `DAC_WAVE_BIT_WIDTH_12` | unmask the LFSR bits\\[11:0\\] | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L193) |
| `DAC_TRIANGLE_AMPLITUDE_1` | `DAC_WAVE_BIT_WIDTH_1` | triangle amplitude is 1 | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L196) |
| `DAC_TRIANGLE_AMPLITUDE_3` | `DAC_WAVE_BIT_WIDTH_2` | triangle amplitude is 3 | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L197) |
| `DAC_TRIANGLE_AMPLITUDE_7` | `DAC_WAVE_BIT_WIDTH_3` | triangle amplitude is 7 | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L198) |
| `DAC_TRIANGLE_AMPLITUDE_15` | `DAC_WAVE_BIT_WIDTH_4` | triangle amplitude is 15 | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L199) |
| `DAC_TRIANGLE_AMPLITUDE_31` | `DAC_WAVE_BIT_WIDTH_5` | triangle amplitude is 31 | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L200) |
| `DAC_TRIANGLE_AMPLITUDE_63` | `DAC_WAVE_BIT_WIDTH_6` | triangle amplitude is 63 | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L201) |
| `DAC_TRIANGLE_AMPLITUDE_127` | `DAC_WAVE_BIT_WIDTH_7` | triangle amplitude is 127 | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L202) |
| `DAC_TRIANGLE_AMPLITUDE_255` | `DAC_WAVE_BIT_WIDTH_8` | triangle amplitude is 255 | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L203) |
| `DAC_TRIANGLE_AMPLITUDE_511` | `DAC_WAVE_BIT_WIDTH_9` | triangle amplitude is 511 | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L204) |
| `DAC_TRIANGLE_AMPLITUDE_1023` | `DAC_WAVE_BIT_WIDTH_10` | triangle amplitude is 1023 | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L205) |
| `DAC_TRIANGLE_AMPLITUDE_2047` | `DAC_WAVE_BIT_WIDTH_11` | triangle amplitude is 2047 | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L206) |
| `DAC_TRIANGLE_AMPLITUDE_4095` | `DAC_WAVE_BIT_WIDTH_12` | triangle amplitude is 4095 | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L207) |
| `DATA_ALIGN(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L210) |
| `DAC_ALIGN_12B_R` | `DATA_ALIGN(0)` | 12-bit right-aligned data | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L211) |
| `DAC_ALIGN_12B_L` | `DATA_ALIGN(1)` | 12-bit left-aligned data | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L212) |
| `DAC_ALIGN_8B_R` | `DATA_ALIGN(2)` | 8-bit right-aligned data | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L213) |
| `MODE(regval)` | `(BITS(0,2) & ((uint32_t)(regval)))` | — | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L216) |
| `NORMAL_PIN_BUFFON` | `MODE(0)` | DACx_OUTy work in normal mode and connect to external pin with buffer enable | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L217) |
| `NORMAL_PIN_PERIPH_BUFFON` | `MODE(1)` | DACx_OUTy work in normal mode and connect to external pin and on chip peripherals with buffer enable | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L218) |
| `NORMAL_PIN_BUFFOFF` | `MODE(2)` | DACx_OUTy work in normal mode and connect to external pin with buffer disable | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L219) |
| `NORMAL_PERIPH_BUFFOFF` | `MODE(3)` | DACx_OUTy work in normal mode and connect to on chip peripherals with buffer disable | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L220) |
| `SAMPLEKEEP_PIN_BUFFON` | `MODE(4)` | DACx_OUTy work in sample and keep mode and connect to external pin with buffer enable | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L221) |
| `SAMPLEKEEP_PIN_PERIPH_BUFFON` | `MODE(5)` | DACx_OUTy work in sample and keep mode and connect to external pin and on chip peripherals with buffer enable | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L222) |
| `SAMPLEKEEP_PIN_BUFFOFF` | `MODE(6)` | DACx_OUTy work in sample and keep mode and connect to external pin and on chip peripherals with buffer disable | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L223) |
| `SAMPLEKEEP_PERIPH_BUFFOFF` | `MODE(7)` | DACx_OUTy work in sample and keep mode and connect to on chip peripherals with buffer disable | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L224) |
| `DAC_OUT0` | `((uint8_t)0x00U)` | DACx_OUT0 channel | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L227) |
| `DAC_OUT1` | `((uint8_t)0x01U)` | DACx_OUT1 channel | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L228) |
| `DAC_INT_DDUDR0` | `DAC_CTL0_DDUDRIE0` | DACx_OUT0 DMA underrun interrupt enable | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L231) |
| `DAC_INT_DDUDR1` | `DAC_CTL0_DDUDRIE1` | DACx_OUT1 DMA underrun interrupt enable | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L232) |
| `DAC_INT_FLAG_DDUDR0` | `DAC_STAT0_DDUDR0` | DACx_OUT0 DMA underrun interrupt flag | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L235) |
| `DAC_INT_FLAG_DDUDR1` | `DAC_STAT0_DDUDR1` | DACx_OUT1 DMA underrun interrupt flag | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L236) |
| `DAC_FLAG_DDUDR0` | `DAC_STAT0_DDUDR0` | DACx_OUT0 DMA underrun flag | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L239) |
| `DAC_FLAG_CALF0` | `DAC_STAT0_CALF0` | DACx_OUT0 calibration offset flag | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L240) |
| `DAC_FLAG_BWT0` | `DAC_STAT0_BWT0` | DACx_OUT0 sample and keep wtire enable flag | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L241) |
| `DAC_FLAG_DDUDR1` | `DAC_STAT0_DDUDR1` | DACx_OUT1 DMA underrun flag | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L242) |
| `DAC_FLAG_CALF1` | `DAC_STAT0_CALF1` | DACx_OUT1 calibration offset flag | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L243) |
| `DAC_FLAG_BWT1` | `DAC_STAT0_BWT1` | DACx_OUT1 sample and keep wtire enable flag | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L244) |
| `NOT_DAC_PERIPH(dac_periph)` | `(((dac_periph) != DAC0))` | — | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L246) |
| `NOT_DAC_OUT(dac_out)` | `(((dac_out) != DAC_OUT0) && ((dac_out) != DAC_OUT1))` | — | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L247) |
| `NOT_DAC_MODE(mode)` | `(((mode) != NORMAL_PIN_BUFFON) && ((mode) != NORMAL_PIN_PERIPH_BUFFON) && ((mode) != NORMAL_PIN_BUFFOFF) && ((mode) != NORMAL_PERIPH_BUFFOFF) && ((mode) != SAMPLEKEEP_PIN_BUFFON...` | — | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L248) |
| `DAC_TRIM_HIGH_VALUE` | `((uint32_t)0x0000001FU)` | maximum psc value | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L254) |
| `NOT_DAC_TRIM_VALUE(trim_value)` | `(DAC_TRIM_HIGH_VALUE < (trim_value))` | — | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L255) |
| `NOT_DAC_ALIGN(dac_align)` | `(((dac_align) != DAC_ALIGN_12B_R) && ((dac_align) != DAC_ALIGN_12B_L) && ((dac_align) != DAC_ALIGN_8B_R))` | — | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L257) |
| `NOT_DAC_TRIGGER(triggersource)` | `(((triggersource) != DAC_TRIGGER_EXTERNAL) && ((triggersource) != DAC_TRIGGER_SOFTWARE))` | — | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L260) |
| `NOT_DAC_WAVE_MODE(wave_mode)` | `(((wave_mode) != DAC_WAVE_DISABLE) && ((wave_mode) != DAC_WAVE_MODE_LFSR) && ((wave_mode) != DAC_WAVE_MODE_TRIANGLE))` | — | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L261) |
| `NOT_DAC_UNMASK_BITS(unmask_bits)` | `(((unmask_bits) != DAC_LFSR_BIT0) && ((unmask_bits) != DAC_LFSR_BITS1_0) && ((unmask_bits) != DAC_LFSR_BITS2_0) && ((unmask_bits) != DAC_LFSR_BITS3_0) && ((unmask_bits) != DAC_L...` | — | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L263) |
| `NOT_DAC_TRIANGLE_AMPLITUDE(amplitude)` | `(((amplitude) != DAC_TRIANGLE_AMPLITUDE_1) && ((amplitude) != DAC_TRIANGLE_AMPLITUDE_3) && ((amplitude) != DAC_TRIANGLE_AMPLITUDE_7) && ((amplitude) != DAC_TRIANGLE_AMPLITUDE_15...` | — | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L269) |
| `DAC_SAMPLE_TIME_HIGH_VALUE` | `((uint32_t)0x000001FFU)` | maximum psc value | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L276) |
| `NOT_DAC_SAMPLE_TIME_VALUE(sample_time)` | `(DAC_SAMPLE_TIME_HIGH_VALUE < (sample_time))` | — | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L277) |
| `DAC_KEEP_TIME_HIGH_VALUE` | `((uint32_t)0x000001FFU)` | maximum psc value | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L279) |
| `NOT_DAC_KEEP_TIME_VALUE(keep_time)` | `(DAC_KEEP_TIME_HIGH_VALUE < (keep_time))` | — | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L280) |
| `DAC_REFRESH_TIME_HIGH_VALUE` | `((uint32_t)0x000000FFU)` | maximum psc value | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L282) |
| `NOT_DAC_REFRESH_TIME_VALUE(refresh_time)` | `(DAC_REFRESH_TIME_HIGH_VALUE < (refresh_time))` | — | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L283) |
| `NOT_DAC_FLAG(flag)` | `(((flag) != DAC_FLAG_DDUDR0) && ((flag) != DAC_FLAG_CALF0) && ((flag) != DAC_FLAG_BWT0) && ((flag) != DAC_FLAG_DDUDR1) && ((flag) != DAC_FLAG_CALF1) && ((flag) != DAC_FLAG_BWT1))` | — | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L285) |
| `NOT_DAC_INTERRUPT(interrupt)` | `(((interrupt) != DAC_INT_DDUDR0) && ((interrupt) != DAC_INT_DDUDR1))` | — | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L288) |
| `NOT_DAC_INT_FLAG(int_flag)` | `(((int_flag) != DAC_INT_FLAG_DDUDR0) && ((int_flag) != DAC_INT_FLAG_DDUDR1))` | — | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dac.h#L290) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
