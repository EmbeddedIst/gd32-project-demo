# GD32H73X 75X HPDF API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_hpdf.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h)。
- 实现文件：[gd32h73x_75x_hpdf.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c)。

## 函数 API

提取到 84 个顶层函数声明/内联函数。

### `hpdf_deinit`

```c
void hpdf_deinit(void);
```

**说明：** reset HPDF(API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:694](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L694)；[gd32h73x_75x_hpdf.c:59](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L59)。

### `hpdf_channel_struct_para_init`

```c
void hpdf_channel_struct_para_init(hpdf_channel_parameter_struct *init_struct);
```

**说明：** initialize the parameters of HPDF channel struct with the default values(API_ID(0x0002U))
**参数：**
- `init_struct` \\[in\\]: the initialization data needed to initialize HPDF serial_interface: EXTERNAL_CKIN,
  INTERNAL_CKOUT, HALF_CKOUT_FALLING_EDGE, HALF_CKOUT_RISING_EDGE spi_ck_source: SPI_RISING_EDGE, SPI_FALLING_EDGE,
  MANCHESTER_CODE0, MANCHESTER_CODE1 malfunction_monitor: MM_DISABLE, MM_ENABLE calibration_offset: calibration
  offset(-8388608 ~ 8388607) right_bit_shift: data right bit-shift(0 ~ 31) channel_multiplexer: SERIAL_INPUT,
  INTERNAL_INPUT channel_pin_select: CHPINSEL_CURRENT, CHPINSEL_NEXT ck_loss_detector: CLK_LOSS_DISABLE, CLK_LOSS_ENABLE
  data_packing_mode: DPM_STANDARD_MODE, DPM_INTERLEAVED_MODE, DPM_DUAL_MODE tm_filter: TM_FASTSINC, TM_SINC1, TM_SINC2,
  TM_SINC3 tm_filter_oversample: threshold monitor filter oversampling rate(0 ~ 31), AW_FLT_BYPASS=0 mm_break_signal:
  NO_MM_BREAK, MM_BREAK0, MM_BREAK1, MM_BREAK2, MM_BREAK3 mm_counter_threshold: malfunction monitor counter threshold(0
  ~ 255) plsk_value: the number of serial input samples that will be skipped(0 ~ 63)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:696](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L696)；[gd32h73x_75x_hpdf.c:86](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L86)。

### `hpdf_filter_struct_para_init`

```c
void hpdf_filter_struct_para_init(hpdf_filter_parameter_struct *init_struct);
```

**说明：** initialize the parameters of HPDF filter struct with the default values(API_ID(0x0003U))
**参数：**
- `init_struct` \\[in\\]: the initialization data needed to initialize HPDF sinc_filter: FLT_FASTSINC, FLT_SINC1,
  FLT_SINC2, FLT_SINC3, FLT_SINC4, FLT_SINC5 sinc_oversample: sinc filter oversampling rate(0 ~ 1023), FLT_SINC_BYPASS=0
  integrator_oversample: integrator oversampling rate(0 ~ 255), INTEGRATOR_BYPASS=0 tm_fast_mode: TMFM_DISABLE,
  TMFM_ENABLE tm_channel: TMCHEN_DISABLE, TMCHEN_CHANNEL0, TMCHEN_CHANNEL1, TMCHEN_CHANNEL0_1 tm_high_threshold:
  threshold monitor high threshold(-8388608 ~ 8388607) tm_low_threshold: threshold monitor low threshold value(-8388608
  ~ 8388607) extreme_monitor_channel: EM_CHANNEL_DISABLE, EM_CHANNEL0, EM_CHANNEL1, EM_CHANNEL0_1 ht_break_signal:
  NO_TM_HT_BREAK, TM_HT_BREAK0, TM_HT_BREAK1, TM_HT_BREAK0_1 lt_break_signal: NO_TM_LT_BREAK, TM_LT_BREAK0,
  TM_LT_BREAK1, TM_LT_BREAK0_1
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:698](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L698)；[gd32h73x_75x_hpdf.c:128](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L128)。

### `hpdf_rc_struct_para_init`

```c
void hpdf_rc_struct_para_init(hpdf_rc_parameter_struct *init_struct);
```

**说明：** initialize the parameters of regular conversion struct with the default values(API_ID(0x0004U))
**参数：**
- `init_struct` \\[in\\]: the initialization data needed to initialize HPDF
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:700](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L700)；[gd32h73x_75x_hpdf.c:156](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L156)。

### `hpdf_ic_struct_para_init`

```c
void hpdf_ic_struct_para_init(hpdf_ic_parameter_struct *init_struct);
```

**说明：** initialize the parameters of inserted conversion struct with the default values(API_ID(0x0005U))
**参数：**
- `init_struct` \\[in\\]: the initialization data needed to initialize HPDF
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:702](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L702)；[gd32h73x_75x_hpdf.c:179](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L179)。

### `hpdf_enable`

```c
void hpdf_enable(void);
```

**说明：** enable the HPDF module globally(API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:704](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L704)；[gd32h73x_75x_hpdf.c:203](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L203)。

### `hpdf_disable`

```c
void hpdf_disable(void);
```

**说明：** disable the HPDF module globally(API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:706](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L706)；[gd32h73x_75x_hpdf.c:215](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L215)。

### `hpdf_channel_init`

```c
void hpdf_channel_init(hpdf_channel_enum channelx, hpdf_channel_parameter_struct *init_struct);
```

**说明：** initialize the HPDF channel(API_ID(0x0008U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `init_struct` \\[in\\]: the initialization data needed to initialize HPDF channel serial_interface: EXTERNAL_CKIN,
  INTERNAL_CKOUT, HALF_CKOUT_FALLING_EDGE, HALF_CKOUT_RISING_EDGE spi_ck_source: SPI_RISING_EDGE, SPI_FALLING_EDGE,
  MANCHESTER_CODE0, MANCHESTER_CODE1 malfunction_monitor: MM_DISABLE, MM_ENABLE calibration_offset: calibration
  offset(-8388608 ~ 8388607) right_bit_shift: data right bit-shift(0 ~ 31) channel_multiplexer: SERIAL_INPUT,
  INTERNAL_INPUT channel_pin_select: CHPINSEL_CURRENT, CHPINSEL_NEXT ck_loss_detector: CLK_LOSS_DISABLE, CLK_LOSS_ENABLE
  data_packing_mode: DPM_STANDARD_MODE, DPM_INTERLEAVED_MODE, DPM_DUAL_MODE tm_filter: TM_FASTSINC, TM_SINC1, TM_SINC2,
  TM_SINC3 tm_filter_oversample: threshold monitor filter oversampling rate(1 ~ 32), TM_FLT_BYPASS=0 mm_break_signal:
  NO_MM_BREAK, MM_BREAK0, MM_BREAK1, MM_BREAK2, MM_BREAK3 mm_counter_threshold: malfunction monitor counter threshold(0
  ~ 255) plsk_value: the number of serial input samples that will be skipped(0 ~ 63)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:708](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L708)；[gd32h73x_75x_hpdf.c:242](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L242)。

### `hpdf_filter_init`

```c
void hpdf_filter_init(hpdf_filter_enum filtery, hpdf_filter_parameter_struct *init_struct);
```

**说明：** initialize the HPDF filter(API_ID(0x0009U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `init_struct` \\[in\\]: the initialization data needed to initialize HPDF filter sinc_filter: FLT_FASTSINC, FLT_SINC1,
  FLT_SINC2, FLT_SINC3, FLT_SINC4, FLT_SINC5 sinc_oversample: sinc filter oversampling rate(1 ~ 1024), FLT_SINC_BYPASS=0
  integrator_oversample: integrator oversampling rate(1 ~ 256), INTEGRATOR_BYPASS=0 tm_fast_mode: TMFM_DISABLE,
  TMFM_ENABLE tm_channel: TMCHEN_DISABLE, TMCHEN_CHANNELx(x=0..7) tm_high_threshold: threshold monitor high
  threshold(-8388608 ~ 8388607) tm_low_threshold: threshold monitor low threshold value(-8388608 ~ 8388607)
  extreme_monitor_channel: EM_CHANNEL_DISABLE, EM_CHANNELx(x=0..7) ht_break_signal: NO_TM_HT_BREAK, TM_HT_BREAKx(x=0..3)
  lt_break_signal: NO_TM_LT_BREAK, TM_LT_BREAKx(x=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:710](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L710)；[gd32h73x_75x_hpdf.c:295](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L295)。

### `hpdf_rc_init`

```c
void hpdf_rc_init(hpdf_filter_enum filtery, hpdf_rc_parameter_struct *init_struct);
```

**说明：** initialize the regular conversion(API_ID(0x000AU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `init_struct` \\[in\\]: the initialization data needed to initialize regular conversion continuous_mode: RCCM_DISABLE,
  RCCM_ENABLE fast_mode: FAST_DISABLE, FAST_ENABLE rcdmaen: RCDMAEN_DISABLE, RCDMAEN_ENABLE rcsyn: RCSYN_DISABLE,
  RCSYN_ENABLE rcs_channel: RCS_CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:712](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L712)；[gd32h73x_75x_hpdf.c:341](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L341)。

### `hpdf_ic_init`

```c
void hpdf_ic_init(hpdf_filter_enum filtery, hpdf_ic_parameter_struct *init_struct);
```

**说明：** initialize the inserted conversion(API_ID(0x000BU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `init_struct` \\[in\\]: the initialization data needed to initialize inserted conversion scmod: SCMOD_DISABLE,
  SCMOD_ENABLE icdmaen: ICDMAEN_DISABLE, ICDMAEN_ENABLE ic_channel_group: ICGSEL_CHANNELx(x=0..7) icsyn: ICSYN_DISABLE,
  ICSYN_ENABLE trigger_dege: TRG_DISABLE, RISING_EDGE_TRG, FALLING_EDGE_TRG, EDGE_TRG trigger_signal:
  HPDF_ITRGx(x=0..8), HPDF_ITRG11, HPDF_ITRG12, HPDF_ITRG24, HPDF_ITRG25, HPDF_ITRG31
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:714](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L714)；[gd32h73x_75x_hpdf.c:372](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L372)。

### `hpdf_clock_output_config`

```c
void hpdf_clock_output_config(uint32_t source, uint8_t divider, uint32_t mode);
```

**说明：** configure serial output clock(API_ID(0x000CU))
**参数：**
- `source` \\[in\\]: the HPDF serial clock output source only one parameter can be selected which is shown as below:
  - 取值/补充：SERIAL_SYSTEM_CLK: serial clock output source is from system clock
  - 取值/补充：SERIAL_AUDIO_CLK: serial clock output source is from audio clock
- `divider` \\[in\\]: serial clock output divider 0-255
- `mode` \\[in\\]: serial clock output duty mode only one parameter can be selected which is shown as below:
  - 取值/补充：CKOUTDM_DISABLE: disable serial clock output duty mode
  - 取值/补充：CKOUTDM_ENABLE: enable serial clock output duty mode
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:718](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L718)；[gd32h73x_75x_hpdf.c:410](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L410)。

### `hpdf_clock_output_source_config`

```c
void hpdf_clock_output_source_config(uint32_t source);
```

**说明：** configure serial clock output source(API_ID(0x000DU))
**参数：**
- `source` \\[in\\]: the HPDF serial clock output source
  - 取值/补充：SERIAL_SYSTEM_CLK: serial clock output source is from system clock
  - 取值/补充：SERIAL_AUDIO_CLK: serial clock output source is from audio clock
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:720](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L720)；[gd32h73x_75x_hpdf.c:437](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L437)。

### `hpdf_clock_output_duty_mode_disable`

```c
void hpdf_clock_output_duty_mode_disable(void);
```

**说明：** disable serial clock output duty mode(API_ID(0x000EU))
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:722](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L722)；[gd32h73x_75x_hpdf.c:459](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L459)。

### `hpdf_clock_output_duty_mode_enable`

```c
void hpdf_clock_output_duty_mode_enable(void);
```

**说明：** enable serial clock output duty mode(API_ID(0x000FU))
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:724](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L724)；[gd32h73x_75x_hpdf.c:473](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L473)。

### `hpdf_clock_output_divider_config`

```c
void hpdf_clock_output_divider_config(uint8_t divider);
```

**说明：** configure serial clock output divider(API_ID(0x0010U))
**参数：**
- `divider` \\[in\\]: serial clock output divider 0-255
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:726](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L726)；[gd32h73x_75x_hpdf.c:487](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L487)。

### `hpdf_channel_enable`

```c
void hpdf_channel_enable(hpdf_channel_enum channelx);
```

**说明：** enable the HPDF channel(API_ID(0x0011U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:730](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L730)；[gd32h73x_75x_hpdf.c:505](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L505)。

### `hpdf_channel_disable`

```c
void hpdf_channel_disable(hpdf_channel_enum channelx);
```

**说明：** disable the HPDF channel(API_ID(0x0012U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:732](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L732)；[gd32h73x_75x_hpdf.c:516](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L516)。

### `hpdf_spi_clock_source_config`

```c
void hpdf_spi_clock_source_config(hpdf_channel_enum channelx, uint32_t clock_source);
```

**说明：** configure SPI clock source(API_ID(0x0013U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `clock_source` \\[in\\]: SPI clock source only one parameter can be selected which is shown as below:
  - 取值/补充：EXTERNAL_CKIN: external input clock
  - 取值/补充：INTERNAL_CKOUT: internal CKOUT clock
  - 取值/补充：HALF_CKOUT_FALLING_EDGE: internal CKOUT clock, sampling point on each second CKOUT falling edge
  - 取值/补充：HALF_CKOUT_RISING_EDGE: internal CKOUT clock, sampling point on each second CKOUT rising edge
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:734](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L734)；[gd32h73x_75x_hpdf.c:533](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L533)。

### `hpdf_serial_interface_type_config`

```c
void hpdf_serial_interface_type_config(hpdf_channel_enum channelx, uint32_t type);
```

**说明：** configure serial interface type(API_ID(0x0014U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `type` \\[in\\]: serial interface type only one parameter can be selected which is shown as below:
  - 取值/补充：SPI_RISING_EDGE: SPI interface, sample data on rising edge
  - 取值/补充：SPI_FALLING_EDGE: SPI interface, sample data on rising edge
  - 取值/补充：MANCHESTER_CODE0: Manchester coded input: rising edge = logic 0, falling edge = logic 1
  - 取值/补充：MANCHESTER_CODE1: Manchester coded input: rising edge = logic 1, falling edge = logic 0
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:736](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L736)；[gd32h73x_75x_hpdf.c:564](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L564)。

### `hpdf_malfunction_monitor_disable`

```c
void hpdf_malfunction_monitor_disable(hpdf_channel_enum channelx);
```

**说明：** disable malfunction monitor(API_ID(0x0015U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:738](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L738)；[gd32h73x_75x_hpdf.c:589](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L589)。

### `hpdf_malfunction_monitor_enable`

```c
void hpdf_malfunction_monitor_enable(hpdf_channel_enum channelx);
```

**说明：** enable malfunction monitor(API_ID(0x0016U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:740](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L740)；[gd32h73x_75x_hpdf.c:600](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L600)。

### `hpdf_clock_loss_disable`

```c
void hpdf_clock_loss_disable(hpdf_channel_enum channelx);
```

**说明：** disable clock loss detector(API_ID(0x0017U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:742](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L742)；[gd32h73x_75x_hpdf.c:611](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L611)。

### `hpdf_clock_loss_enable`

```c
void hpdf_clock_loss_enable(hpdf_channel_enum channelx);
```

**说明：** enable clock loss detector(API_ID(0x0018U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:744](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L744)；[gd32h73x_75x_hpdf.c:622](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L622)。

### `hpdf_channel_pin_redirection_disable`

```c
void hpdf_channel_pin_redirection_disable(hpdf_channel_enum channelx);
```

**说明：** disable channel inputs pins redirection(API_ID(0x0019U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:746](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L746)；[gd32h73x_75x_hpdf.c:633](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L633)。

### `hpdf_channel_pin_redirection_enable`

```c
void hpdf_channel_pin_redirection_enable(hpdf_channel_enum channelx);
```

**说明：** enable channel inputs pins redirection(API_ID(0x001AU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:748](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L748)；[gd32h73x_75x_hpdf.c:647](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L647)。

### `hpdf_channel_multiplexer_config`

```c
void hpdf_channel_multiplexer_config(hpdf_channel_enum channelx, uint32_t data_source);
```

**说明：** configure channel multiplexer select input data source(API_ID(0x001BU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `data_source` \\[in\\]: input data source only one parameter can be selected which is shown as below:
  - 取值/补充：SERIAL_INPUT: input data source is taken from serial inputs
  - 取值/补充：ADC_INPUT: input data source is taken from ADC output register
  - 取值/补充：INTERNAL_INPUT: input data source is taken from internal HPDF_CHXPDI register
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:750](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L750)；[gd32h73x_75x_hpdf.c:666](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L666)。

### `hpdf_data_pack_mode_config`

```c
void hpdf_data_pack_mode_config(hpdf_channel_enum channelx, uint32_t mode);
```

**说明：** configure data packing mode(API_ID(0x001CU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `mode` \\[in\\]: parallel data packing mode only one parameter can be selected which is shown as below:
  - 取值/补充：DPM_STANDARD_MODE : standard mode
  - 取值/补充：DPM_INTERLEAVED_MODE: interleaved mode
  - 取值/补充：DPM_DUAL_MODE: dual mode
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:752](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L752)；[gd32h73x_75x_hpdf.c:697](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L697)。

### `hpdf_data_right_bit_shift_config`

```c
void hpdf_data_right_bit_shift_config(hpdf_channel_enum channelx, uint8_t right_shift);
```

**说明：** configure data right bit-shift(API_ID(0x001DU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `right_shift` \\[in\\]: the number of bits that determine the right shift(0-31)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:754](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L754)；[gd32h73x_75x_hpdf.c:724](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L724)。

### `hpdf_calibration_offset_config`

```c
void hpdf_calibration_offset_config(hpdf_channel_enum channelx, int32_t offset);
```

**说明：** configure calibration offset(API_ID(0x001EU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `offset` \\[in\\]: 24-bit calibration offset, must be in (-8388608~8388607)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:756](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L756)；[gd32h73x_75x_hpdf.c:751](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L751)。

### `hpdf_malfunction_break_signal_config`

```c
void hpdf_malfunction_break_signal_config(hpdf_channel_enum channelx, uint32_t break_signal);
```

**说明：** configure malfunction monitor break signal(API_ID(0x001FU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `break_signal` \\[in\\]: malfunction monitor break signal distribution one or more parameters can be selected which is shown as below:
  - 取值/补充：NO_MM_BREAK: break signal is not distributed to malfunction monitor on channel
  - 取值/补充：MM_BREAK0: break signal 0 is distributed to malfunction monitor on channel
  - 取值/补充：MM_BREAK1: break signal 1 is distributed to malfunction monitor on channel
  - 取值/补充：MM_BREAK2: break signal 2 is distributed to malfunction monitor on channel
  - 取值/补充：MM_BREAK3: break signal 3 is distributed to malfunction monitor on channel
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:758](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L758)；[gd32h73x_75x_hpdf.c:781](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L781)。

### `hpdf_malfunction_counter_config`

```c
void hpdf_malfunction_counter_config(hpdf_channel_enum channelx, uint8_t threshold);
```

**说明：** configure malfunction monitor counter threshold(API_ID(0x0020U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `threshold` \\[in\\]: malfunction monitor counter threshold(0-255)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:760](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L760)；[gd32h73x_75x_hpdf.c:805](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L805)。

### `hpdf_write_parallel_data_standard_mode`

```c
void hpdf_write_parallel_data_standard_mode(hpdf_channel_enum channelx, int16_t data);
```

**说明：** write the parallel data on standard mode of data packing(API_ID(0x0021U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `data` \\[in\\]: the parallel data
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:762](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L762)；[gd32h73x_75x_hpdf.c:830](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L830)。

### `hpdf_write_parallel_data_interleaved_mode`

```c
void hpdf_write_parallel_data_interleaved_mode(hpdf_channel_enum channelx, int32_t data);
```

**说明：** write the parallel data on interleaved mode of data packing(API_ID(0x0022U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `data` \\[in\\]: the parallel data
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:764](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L764)；[gd32h73x_75x_hpdf.c:848](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L848)。

### `hpdf_write_parallel_data_dual_mode`

```c
void hpdf_write_parallel_data_dual_mode(hpdf_channel_enum channelx, int32_t data);
```

**说明：** write the parallel data on dual mode of data packing(API_ID(0x0023U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `data` \\[in\\]: the parallel data
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:766](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L766)；[gd32h73x_75x_hpdf.c:866](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L866)。

### `hpdf_pulse_skip_update`

```c
void hpdf_pulse_skip_update(hpdf_channel_enum channelx, uint8_t number);
```

**说明：** update the number of pulses to skip(API_ID(0x0024U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `number` \\[in\\]: the number of serial input samples that will be skipped
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:768](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L768)；[gd32h73x_75x_hpdf.c:884](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L884)。

### `hpdf_pulse_skip_read`

```c
uint8_t hpdf_pulse_skip_read(hpdf_channel_enum channelx);
```

**说明：** read the number of pulses to skip(API_ID(0x0025U))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- the number of pulses to skip

定义位置：[gd32h73x_75x_hpdf.h:770](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L770)；[gd32h73x_75x_hpdf.c:896](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L896)。

### `hpdf_filter_enable`

```c
void hpdf_filter_enable(hpdf_filter_enum filtery);
```

**说明：** enable filter(API_ID(0x0026U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:774](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L774)；[gd32h73x_75x_hpdf.c:910](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L910)。

### `hpdf_filter_disable`

```c
void hpdf_filter_disable(hpdf_filter_enum filtery);
```

**说明：** disable filter(API_ID(0x0027U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:776](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L776)；[gd32h73x_75x_hpdf.c:921](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L921)。

### `hpdf_filter_config`

```c
void hpdf_filter_config(hpdf_filter_enum filtery, uint32_t order, uint16_t oversample);
```

**说明：** configure sinc filter order and oversample(API_ID(0x0028U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `order` \\[in\\]: sinc filter order only one parameter can be selected which is shown as below:
  - 取值/补充：FLT_FASTSINC: FastSinc filter type
  - 取值/补充：FLT_SINC1: Sinc1 filter type
  - 取值/补充：FLT_SINC2: Sinc2 filter type
  - 取值/补充：FLT_SINC3: Sinc3 filter type
  - 取值/补充：FLT_SINC4: Sinc4 filter type
  - 取值/补充：FLT_SINC5: Sinc5 filter type
- `oversample` \\[in\\]: Sinc filter oversampling rate(1-1024)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:778](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L778)；[gd32h73x_75x_hpdf.c:941](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L941)。

### `hpdf_integrator_oversample`

```c
void hpdf_integrator_oversample(hpdf_filter_enum filtery, uint16_t oversample);
```

**说明：** configure integrator oversampling rate(API_ID(0x0029U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `oversample` \\[in\\]: integrator oversampling rate(1-256)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:780](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L780)；[gd32h73x_75x_hpdf.c:970](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L970)。

### `hpdf_threshold_monitor_filter_config`

```c
void hpdf_threshold_monitor_filter_config(hpdf_channel_enum channelx, uint32_t order, uint8_t oversample);
```

**说明：** configure threshold monitor filter order and oversample(API_ID(0x002AU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
- `order` \\[in\\]: threshold monitor Sinc filter order only one parameter can be selected which is shown as below:
  - 取值/补充：TM_FASTSINC: FastSinc filter type
  - 取值/补充：TM_SINC1: Sinc1 filter type
  - 取值/补充：TM_SINC2: Sinc2 filter type
  - 取值/补充：TM_SINC3: Sinc3 filter type
- `oversample` \\[in\\]: Sinc filter oversampling rate(1-32)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:784](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L784)；[gd32h73x_75x_hpdf.c:1003](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1003)。

### `hpdf_threshold_monitor_filter_read_data`

```c
int16_t hpdf_threshold_monitor_filter_read_data(hpdf_channel_enum channelx);
```

**说明：** read the threshold monitor filter data(API_ID(0x002BU))
**参数：**
- `channelx` \\[in\\]: CHANNELx(x=0..7)
**返回值：**
- the threshold monitor filter data

定义位置：[gd32h73x_75x_hpdf.h:786](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L786)；[gd32h73x_75x_hpdf.c:1031](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1031)。

### `hpdf_threshold_monitor_fast_mode_disable`

```c
void hpdf_threshold_monitor_fast_mode_disable(hpdf_filter_enum filtery);
```

**说明：** disable threshold monitor fast mode(API_ID(0x002CU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:788](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L788)；[gd32h73x_75x_hpdf.c:1044](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1044)。

### `hpdf_threshold_monitor_fast_mode_enable`

```c
void hpdf_threshold_monitor_fast_mode_enable(hpdf_filter_enum filtery);
```

**说明：** enable threshold monitor fast mode(API_ID(0x002DU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:790](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L790)；[gd32h73x_75x_hpdf.c:1055](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1055)。

### `hpdf_threshold_monitor_channel`

```c
void hpdf_threshold_monitor_channel(hpdf_filter_enum filtery, uint32_t channel);
```

**说明：** configure threshold monitor channel(API_ID(0x002EU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `channel` \\[in\\]: which channel use threshold monitor y(x=0,3) one or more parameters can be selected which is shown as below:
  - 取值/补充：TMCHEN_DISABLE: threshold monitor y is disabled on all channel
  - 取值/补充：TMCHEN_CHANNELx(x=0..7) threshold monitor is enabled on channel x
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:792](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L792)；[gd32h73x_75x_hpdf.c:1070](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1070)。

### `hpdf_threshold_monitor_high_threshold`

```c
void hpdf_threshold_monitor_high_threshold(hpdf_filter_enum filtery, int32_t value);
```

**说明：** configure threshold monitor high threshold value(API_ID(0x002FU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `value` \\[in\\]: high threshold value(-8388608~8388607)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:794](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L794)；[gd32h73x_75x_hpdf.c:1094](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1094)。

### `hpdf_threshold_monitor_low_threshold`

```c
void hpdf_threshold_monitor_low_threshold(hpdf_filter_enum filtery, int32_t value);
```

**说明：** configure threshold monitor low threshold value(API_ID(0x0030U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `value` \\[in\\]: low threshold value(-8388608~8388607)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:796](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L796)；[gd32h73x_75x_hpdf.c:1118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1118)。

### `hpdf_high_threshold_break_signal`

```c
void hpdf_high_threshold_break_signal(hpdf_filter_enum filtery, uint32_t break_signal);
```

**说明：** configure threshold monitor high threshold event break signal(API_ID(0x0031U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `break_signal` \\[in\\]: HPDF break signal one or more parameters can be selected which is shown as below:
  - 取值/补充：NO_TM_HT_BREAK: break signal is not distributed to an threshold monitor high threshold event
  - 取值/补充：TM_HT_BREAKx(x=0..3): break signal x is distributed to an threshold monitor high threshold event
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:798](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L798)；[gd32h73x_75x_hpdf.c:1145](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1145)。

### `hpdf_low_threshold_break_signal`

```c
void hpdf_low_threshold_break_signal(hpdf_filter_enum filtery, uint32_t break_signal);
```

**说明：** configure threshold monitor low threshold event break signal(API_ID(0x0032U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `break_signal` \\[in\\]: the HPDF break signal one or more parameters can be selected which is shown as below:
  - 取值/补充：NO_TM_LT_BREAK: break signal is not distributed to an threshold monitor low threshold event
  - 取值/补充：TM_LT_BREAKx(x=0..3): break signal x is distributed to an threshold monitor low threshold event
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:800](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L800)；[gd32h73x_75x_hpdf.c:1172](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1172)。

### `hpdf_extremes_monitor_channel`

```c
void hpdf_extremes_monitor_channel(hpdf_filter_enum filtery, uint32_t channel);
```

**说明：** configure extremes monitor channel(API_ID(0x0033U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `channel` \\[in\\]: which channel use extremes monitor one or more parameters can be selected which is shown as below:
  - 取值/补充：EM_CHANNEL_DISABLE: extremes monitor y does not accept data from any channel
  - 取值/补充：EM_CHANNELx(x=0..7): extremes monitor accepts data from channel x
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:804](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L804)；[gd32h73x_75x_hpdf.c:1199](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1199)。

### `hpdf_extremes_monitor_maximum_get`

```c
int32_t hpdf_extremes_monitor_maximum_get(hpdf_filter_enum filtery);
```

**说明：** get the extremes monitor maximum value(API_ID(0x0034U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- the maximum value

定义位置：[gd32h73x_75x_hpdf.h:806](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L806)；[gd32h73x_75x_hpdf.c:1222](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1222)。

### `hpdf_extremes_monitor_minimum_get`

```c
int32_t hpdf_extremes_monitor_minimum_get(hpdf_filter_enum filtery);
```

**说明：** get the extremes monitor minimum value(API_ID(0x0035U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- the minimum value

定义位置：[gd32h73x_75x_hpdf.h:808](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L808)；[gd32h73x_75x_hpdf.c:1240](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1240)。

### `hpdf_conversion_time_get`

```c
uint32_t hpdf_conversion_time_get(hpdf_filter_enum filtery);
```

**说明：** get the conversion timer value(API_ID(0x0036U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- count value of conversion time

定义位置：[gd32h73x_75x_hpdf.h:811](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L811)；[gd32h73x_75x_hpdf.c:1258](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1258)。

### `hpdf_rc_continuous_disable`

```c
void hpdf_rc_continuous_disable(hpdf_filter_enum filtery);
```

**说明：** disable regular conversions continuous mode(API_ID(0x0037U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:815](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L815)；[gd32h73x_75x_hpdf.c:1272](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1272)。

### `hpdf_rc_continuous_enable`

```c
void hpdf_rc_continuous_enable(hpdf_filter_enum filtery);
```

**说明：** enable regular conversions continuous mode(API_ID(0x0038U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:817](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L817)；[gd32h73x_75x_hpdf.c:1283](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1283)。

### `hpdf_rc_start_by_software`

```c
void hpdf_rc_start_by_software(hpdf_filter_enum filtery);
```

**说明：** start regular channel conversion by software(API_ID(0x0039U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:819](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L819)；[gd32h73x_75x_hpdf.c:1294](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1294)。

### `hpdf_rc_syn_disable`

```c
void hpdf_rc_syn_disable(hpdf_filter_enum filtery);
```

**说明：** disable regular conversion synchronously(API_ID(0x003AU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:821](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L821)；[gd32h73x_75x_hpdf.c:1305](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1305)。

### `hpdf_rc_syn_enable`

```c
void hpdf_rc_syn_enable(hpdf_filter_enum filtery);
```

**说明：** enable regular conversion synchronously(API_ID(0x003BU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:823](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L823)；[gd32h73x_75x_hpdf.c:1318](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1318)。

### `hpdf_rc_dma_disable`

```c
void hpdf_rc_dma_disable(hpdf_filter_enum filtery);
```

**说明：** disable regular conversion DMA channel(API_ID(0x003CU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:825](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L825)；[gd32h73x_75x_hpdf.c:1331](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1331)。

### `hpdf_rc_dma_enable`

```c
void hpdf_rc_dma_enable(hpdf_filter_enum filtery);
```

**说明：** enable regular conversion DMA channel(API_ID(0x003DU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:827](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L827)；[gd32h73x_75x_hpdf.c:1344](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1344)。

### `hpdf_rc_channel_config`

```c
void hpdf_rc_channel_config(hpdf_filter_enum filtery, uint32_t channel);
```

**说明：** configure regular conversion channel(API_ID(0x003EU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `channel` \\[in\\]: the regular conversion channel selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCS_CHANNELx(x=0..7): regular conversion channel
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:829](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L829)；[gd32h73x_75x_hpdf.c:1360](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1360)。

### `hpdf_rc_fast_mode_disable`

```c
void hpdf_rc_fast_mode_disable(hpdf_filter_enum filtery);
```

**说明：** disable regular conversion fast conversion mode(API_ID(0x003FU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:831](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L831)；[gd32h73x_75x_hpdf.c:1382](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1382)。

### `hpdf_rc_fast_mode_enable`

```c
void hpdf_rc_fast_mode_enable(hpdf_filter_enum filtery);
```

**说明：** enable regular conversion fast conversion mode(API_ID(0x0040U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:833](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L833)；[gd32h73x_75x_hpdf.c:1395](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1395)。

### `hpdf_rc_data_get`

```c
int32_t hpdf_rc_data_get(hpdf_filter_enum filtery);
```

**说明：** get the regular conversions data(API_ID(0x0041U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- regular conversions data

定义位置：[gd32h73x_75x_hpdf.h:835](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L835)；[gd32h73x_75x_hpdf.c:1408](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1408)。

### `hpdf_rc_channel_get`

```c
uint8_t hpdf_rc_channel_get(hpdf_filter_enum filtery);
```

**说明：** get the channel of regular group channel most recently converted(API_ID(0x0042U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- the channel

定义位置：[gd32h73x_75x_hpdf.h:837](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L837)；[gd32h73x_75x_hpdf.c:1426](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1426)。

### `hpdf_ic_start_by_software`

```c
void hpdf_ic_start_by_software(hpdf_filter_enum filtery);
```

**说明：** start inserted channel conversion by software(API_ID(0x0043U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:841](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L841)；[gd32h73x_75x_hpdf.c:1440](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1440)。

### `hpdf_ic_syn_disable`

```c
void hpdf_ic_syn_disable(hpdf_filter_enum filtery);
```

**说明：** disable inserted conversion synchronously(API_ID(0x0044U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:843](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L843)；[gd32h73x_75x_hpdf.c:1451](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1451)。

### `hpdf_ic_syn_enable`

```c
void hpdf_ic_syn_enable(hpdf_filter_enum filtery);
```

**说明：** enable inserted conversion synchronously(API_ID(0x0045U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:845](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L845)；[gd32h73x_75x_hpdf.c:1464](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1464)。

### `hpdf_ic_dma_disable`

```c
void hpdf_ic_dma_disable(hpdf_filter_enum filtery);
```

**说明：** disable inserted conversion DMA channel(API_ID(0x0046U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:847](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L847)；[gd32h73x_75x_hpdf.c:1477](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1477)。

### `hpdf_ic_dma_enable`

```c
void hpdf_ic_dma_enable(hpdf_filter_enum filtery);
```

**说明：** enable inserted conversion DMA channel(API_ID(0x0047U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:849](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L849)；[gd32h73x_75x_hpdf.c:1490](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1490)。

### `hpdf_ic_scan_mode_disable`

```c
void hpdf_ic_scan_mode_disable(hpdf_filter_enum filtery);
```

**说明：** disable scan conversion mode(API_ID(0x0048U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:851](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L851)；[gd32h73x_75x_hpdf.c:1503](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1503)。

### `hpdf_ic_scan_mode_enable`

```c
void hpdf_ic_scan_mode_enable(hpdf_filter_enum filtery);
```

**说明：** enable scan conversion mode(API_ID(0x0049U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:853](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L853)；[gd32h73x_75x_hpdf.c:1516](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1516)。

### `hpdf_ic_trigger_signal_disable`

```c
void hpdf_ic_trigger_signal_disable(hpdf_filter_enum filtery);
```

**说明：** disable inserted conversions trigger siganl(API_ID(0x004AU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:855](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L855)；[gd32h73x_75x_hpdf.c:1529](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1529)。

### `hpdf_ic_trigger_signal_config`

```c
void hpdf_ic_trigger_signal_config(hpdf_filter_enum filtery, uint32_t trigger, uint32_t trigger_edge);
```

**说明：** configure inserted conversions trigger siganl and trigger edge(API_ID(0x004BU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `trigger` \\[in\\]: inserted conversions trigger signal only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_ITRG0: TIMER0_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG1: TIMER0_TRGO1 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG2: TIMER7_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG3: TIMER7_TRGO1 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG4: TIMER2_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG5: TIMER3_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG6: TIMER15_CH1 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG7: TIMER5_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG8: TIMER6_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG11: TIMER22_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG12: TIMER23_TRGO0 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG24: EXTI11 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG25: EXTI15 is selected to start inserted conversion
  - 取值/补充：HPDF_ITRG31: HPDF_ITRG is selected to start inserted conversion
- `trigger_edge` \\[in\\]: inserted conversions trigger edge only one parameter can be selected which is shown as below:
  - 取值/补充：TRG_DISABLE: disable trigger siganl
  - 取值/补充：RISING_EDGE_TRG: rising edge on the trigger signal
  - 取值/补充：FALLING_EDGE_TRG: falling edge on the trigger signal
  - 取值/补充：EDGE_TRG: edge (rising edges and falling edges) on the trigger signal
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:857](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L857)；[gd32h73x_75x_hpdf.c:1564](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1564)。

### `hpdf_ic_channel_config`

```c
void hpdf_ic_channel_config(hpdf_filter_enum filtery, uint32_t channel);
```

**说明：** configure inserted group conversions channel(API_ID(0x004CU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `channel` \\[in\\]: the HPDF channel belongs to inserted group one or more parameters can be selected which is shown as below:
  - 取值/补充：ICGSEL_CHANNELx(x=0..7): channelx belongs to the inserted group
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:859](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L859)；[gd32h73x_75x_hpdf.c:1595](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1595)。

### `hpdf_ic_data_get`

```c
int32_t hpdf_ic_data_get(hpdf_filter_enum filtery);
```

**说明：** get the inserted conversions data(API_ID(0x004DU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- inserted conversions data

定义位置：[gd32h73x_75x_hpdf.h:861](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L861)；[gd32h73x_75x_hpdf.c:1617](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1617)。

### `hpdf_ic_channel_get`

```c
uint8_t hpdf_ic_channel_get(hpdf_filter_enum filtery);
```

**说明：** get the channel of inserted group channel most recently converted(API_ID(0x004EU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
**返回值：**
- the channel

定义位置：[gd32h73x_75x_hpdf.h:863](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L863)；[gd32h73x_75x_hpdf.c:1636](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1636)。

### `hpdf_flag_get`

```c
FlagStatus hpdf_flag_get(hpdf_filter_enum filtery, hpdf_flag_enum flag);
```

**说明：** get the HPDF flags(API_ID(0x004FU))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `flag` \\[in\\]: HPDF flags, refer to hpdf_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_FLAG_FLTY_ICEF: FLTY inserted conversion end flag
  - 取值/补充：HPDF_FLAG_FLTY_RCEF: FLTY regular conversion end flag
  - 取值/补充：HPDF_FLAG_FLTY_ICDOF: FLTY inserted conversion data overflow flag
  - 取值/补充：HPDF_FLAG_FLTY_RCDOF: FLTY regular conversion data overflow flag
  - 取值/补充：HPDF_FLAG_FLTY_TMEOF: FLTY threshold monitor event occurred flag
  - 取值/补充：HPDF_FLAG_FLTY_ICPF: FLTY inserted conversion in progress flag
  - 取值/补充：HPDF_FLAG_FLTY_RCPF: FLTY regular conversion in progress flag
  - 取值/补充：HPDF_FLAG_FLT0_CKLFx(x=0..7): clock signal is lost on channel x flag
  - 取值/补充：HPDF_FLAG_FLT0_MMFx(x=0..7): malfunction event occurred on channel x flag
  - 取值/补充：HPDF_FLAG_FLTY_RCHPDT: FLTY inserted channel most recently converted
  - 取值/补充：HPDF_FLAG_FLTY_LTFx(x=0..7): threshold monitor low threshold flag on channel x flag
  - 取值/补充：HPDF_FLAG_FLTY_HTFx(x=0..7): threshold monitor high threshold flag on channel x flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hpdf.h:867](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L867)；[gd32h73x_75x_hpdf.c:1664](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1664)。

### `hpdf_flag_clear`

```c
void hpdf_flag_clear(hpdf_filter_enum filtery, hpdf_flag_enum flag);
```

**说明：** clear the HPDF flags(API_ID(0x0050U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `flag` \\[in\\]: HPDF flags, refer to hpdf_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_FLAG_FLTY_ICEF: FLTY inserted conversion end flag
  - 取值/补充：HPDF_FLAG_FLTY_RCEF: FLTY regular conversion end flag
  - 取值/补充：HPDF_FLAG_FLTY_ICDOF: FLTY inserted conversion data overflow flag
  - 取值/补充：HPDF_FLAG_FLTY_RCDOF: FLTY regular conversion data overflow flag
  - 取值/补充：HPDF_FLAG_FLTY_TMEOF: FLTY threshold monitor event occurred flag
  - 取值/补充：HPDF_FLAG_FLT0_CKLFx(x=0..7): clock signal is lost on channel x flag
  - 取值/补充：HPDF_FLAG_FLT0_MMFx(x=0..7): malfunction event occurred on channel x flag
  - 取值/补充：HPDF_FLAG_FLTY_LTFx(x=0..7): threshold monitor low threshold flag on channel x flag
  - 取值/补充：HPDF_FLAG_FLTY_HTFx(x=0..7): threshold monitor high threshold flag on channel x flag
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:869](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L869)；[gd32h73x_75x_hpdf.c:1723](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1723)。

### `hpdf_interrupt_enable`

```c
void hpdf_interrupt_enable(hpdf_filter_enum filtery, hpdf_interrput_enum interrupt);
```

**说明：** enable HPDF interrupt(API_ID(0x0051U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `interrupt` \\[in\\]: HPDF interrupts, refer to hpdf_interrput_enum only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_INT_FLTY_ICEIE: FLTY inserted conversion end interrupt enable
  - 取值/补充：HPDF_INT_FLTY_RCEIE: FLTY regular conversion end interrupt enable
  - 取值/补充：HPDF_INT_FLTY_ICDOIE: FLTY inserted conversion data overflow interrupt enable
  - 取值/补充：HPDF_INT_FLTY_RCDOIE: FLTY regular conversion data overflow interrupt enable
  - 取值/补充：HPDF_INT_FLTY_TMIE: FLTY threshold monitor interrupt enable
  - 取值/补充：HPDF_INT_FLT0_MMIE: malfunction monitor interrupt enable
  - 取值/补充：HPDF_INT_FLT0_CKLIE: clock loss interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:871](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L871)；[gd32h73x_75x_hpdf.c:1764](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1764)。

### `hpdf_interrupt_disable`

```c
void hpdf_interrupt_disable(hpdf_filter_enum filtery, hpdf_interrput_enum interrupt);
```

**说明：** disable HPDF interrupt(API_ID(0x0052U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `interrupt` \\[in\\]: HPDF interrupts, refer to hpdf_interrput_enum only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_INT_FLTY_ICEIE: FLTY inserted conversion interrupt enable
  - 取值/补充：HPDF_INT_FLTY_RCEIE: FLTY regular conversion interrupt enable
  - 取值/补充：HPDF_INT_FLTY_ICDOIE: FLTY inserted conversion data overflow interrupt enable
  - 取值/补充：HPDF_INT_FLTY_RCDOIE: FLTY regular conversion data overflow interrupt enable
  - 取值/补充：HPDF_INT_FLTY_TMIE: FLTY threshold monitor interrupt enable
  - 取值/补充：HPDF_INT_FLT0_MMIE: malfunction monitor interrupt enable
  - 取值/补充：HPDF_INT_FLT0_CKLIE: clock loss interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:873](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L873)；[gd32h73x_75x_hpdf.c:1799](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1799)。

### `hpdf_interrupt_flag_get`

```c
FlagStatus hpdf_interrupt_flag_get(hpdf_filter_enum filtery, hpdf_interrput_flag_enum int_flag);
```

**说明：** get the HPDF interrupt flags(API_ID(0x0053U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `int_flag` \\[in\\]: HPDF flags, refer to hpdf_interrput_enum only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_INT_FLAG_FLTY_ICEF: FLTY inserted conversion end interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_RCEF: FLTY regular conversion end interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_ICDOF: FLTY inserted conversion data overflow interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_RCDOF: FLTY regular conversion data overflow interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_TMEOF: FLTY threshold monitor event occurred interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLT0_CKLFx(x=0..7): clock signal is lost on channel x interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLT0_MMFx(x=0..7): malfunction event occurred on channel x interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hpdf.h:875](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L875)；[gd32h73x_75x_hpdf.c:1834](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1834)。

### `hpdf_interrupt_flag_clear`

```c
void hpdf_interrupt_flag_clear(hpdf_filter_enum filtery, hpdf_interrput_flag_enum int_flag);
```

**说明：** clear the HPDF interrupt flags(API_ID(0x0054U))
**参数：**
- `filtery` \\[in\\]: FLTY(y=0..3)
- `int_flag` \\[in\\]: HPDF flags, refer to hpdf_interrput_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：HPDF_INT_FLAG_FLTY_ICEF: FLTY inserted conversion end interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_RCEF: FLTY regular conversion end interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_ICDOF: FLTY inserted conversion data overflow interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_RCDOF: FLTY regular conversion data overflow interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLTY_TMEOF: FLTY threshold monitor event occurred interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLT0_CKLFx(x=0..7): clock signal is lost on channelx interrupt flag
  - 取值/补充：HPDF_INT_FLAG_FLT0_MMFx(x=0..7): malfunction event occurred on channelx interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_hpdf.h:877](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L877)；[gd32h73x_75x_hpdf.c:1904](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hpdf.c#L1904)。

## 宏、寄存器与常量

共 289 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `HPDF` | `HPDF_BASE` | HPDF base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L41) |
| `HPDF_CHXCTL(chx)` | `REG32((HPDF) + 0x00000000U + ((chx) * 0x00000020U))` | HPDF Channel x control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L44) |
| `HPDF_CHXCFG0(chx)` | `REG32((HPDF) + 0x00000004U + ((chx) * 0x00000020U))` | HPDF Channel x configuration register 0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L45) |
| `HPDF_CHXCFG1(chx)` | `REG32((HPDF) + 0x00000008U + ((chx) * 0x00000020U))` | HPDF Channel x configuration register 1 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L46) |
| `HPDF_CHXTMFDT(chx)` | `REG32((HPDF) + 0x0000000CU + ((chx) * 0x00000020U))` | HPDF Channel x threshold monitor filter data register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L47) |
| `HPDF_CHXPDI(chx)` | `REG32((HPDF) + 0x00000010U + ((chx) * 0x00000020U))` | HPDF Channel x parallel data input register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L48) |
| `HPDF_CHXPS(chx)` | `REG32((HPDF) + 0x00000014U + ((chx) * 0x00000020U))` | HPDF Channel x pulse skip register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L49) |
| `HPDF_FLTYCTL0(flty)` | `REG32((HPDF) + 0x00000100U + ((flty) * 0x00000080U))` | HPDF Filter y control register 0 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L50) |
| `HPDF_FLTYCTL1(flty)` | `REG32((HPDF) + 0x00000104U + ((flty) * 0x00000080U))` | HPDF Filter y control register 1 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L51) |
| `HPDF_FLTYSTAT(flty)` | `REG32((HPDF) + 0x00000108U + ((flty) * 0x00000080U))` | HPDF Filter y status register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L52) |
| `HPDF_FLTYINTC(flty)` | `REG32((HPDF) + 0x0000010CU + ((flty) * 0x00000080U))` | HPDF Filter y interrupt flag clear register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L53) |
| `HPDF_FLTYICGS(flty)` | `REG32((HPDF) + 0x00000110U + ((flty) * 0x00000080U))` | HPDF Filter y inserted channel group selection register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L54) |
| `HPDF_FLTYSFCFG(flty)` | `REG32((HPDF) + 0x00000114U + ((flty) * 0x00000080U))` | HPDF Filter y sinc filter configuration register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L55) |
| `HPDF_FLTYIDATA(flty)` | `REG32((HPDF) + 0x00000118U + ((flty) * 0x00000080U))` | HPDF Filter y inserted group conversion data register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L56) |
| `HPDF_FLTYRDATA(flty)` | `REG32((HPDF) + 0x0000011CU + ((flty) * 0x00000080U))` | HPDF Filter y regular channel conversion data register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L57) |
| `HPDF_FLTYTMHT(flty)` | `REG32((HPDF) + 0x00000120U + ((flty) * 0x00000080U))` | HPDF Filter y threshold monitor high threshold register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L58) |
| `HPDF_FLTYTMLT(flty)` | `REG32((HPDF) + 0x00000124U + ((flty) * 0x00000080U))` | HPDF Filter y threshold monitor low threshold register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L59) |
| `HPDF_FLTYTMSTAT(flty)` | `REG32((HPDF) + 0x00000128U + ((flty) * 0x00000080U))` | HPDF Filter y threshold monitor status register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L60) |
| `HPDF_FLTYTMFC(flty)` | `REG32((HPDF) + 0x0000012CU + ((flty) * 0x00000080U))` | HPDF Filter y threshold monitor flag clear register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L61) |
| `HPDF_FLTYEMMAX(flty)` | `REG32((HPDF) + 0x00000130U + ((flty) * 0x00000080U))` | HPDF Filter y extremes monitor maximum register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L62) |
| `HPDF_FLTYEMMIN(flty)` | `REG32((HPDF) + 0x00000134U + ((flty) * 0x00000080U))` | HPDF Filter y extremes monitor minimum register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L63) |
| `HPDF_FLTYCT(flty)` | `REG32((HPDF) + 0x00000138U + ((flty) * 0x00000080U))` | HPDF Filter y conversion timer register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L64) |
| `HPDF_CHXCTL_SITYP` | `BITS(0,1)` | serial interface type | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L68) |
| `HPDF_CHXCTL_SPICKSS` | `BITS(2,3)` | SPI clock source select | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L69) |
| `HPDF_CHXCTL_MMEN` | `BIT(5)` | malfunction monitor detector enable | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L70) |
| `HPDF_CHXCTL_CKLEN` | `BIT(6)` | clock loss detector enable | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L71) |
| `HPDF_CHXCTL_CHEN` | `BIT(7)` | channel enable | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L72) |
| `HPDF_CHXCTL_CHPINSEL` | `BIT(8)` | channel inputs pins selection | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L73) |
| `HPDF_CHXCTL_CMSD` | `BITS(12,13)` | channel multiplexer select input data source | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L74) |
| `HPDF_CHXCTL_DPM` | `BITS(14,15)` | data packing mode for HPDF_CHXPDI register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L75) |
| `HPDF_CH0CTL_CKOUTDIV` | `BITS(16,23)` | serial clock output divider | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L77) |
| `HPDF_CH0CTL_CKOUTDM` | `BIT(29)` | serial clock output duty mode | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L78) |
| `HPDF_CH0CTL_CKOUTSEL` | `BIT(30)` | serial clock output source selection | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L79) |
| `HPDF_CH0CTL_HPDFEN` | `BIT(31)` | HPDF peripheral enable | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L80) |
| `HPDF_CHXCFG0_DTRS` | `BITS(3,7)` | data right bit-shift | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L83) |
| `HPDF_CHXCFG0_CALOFF` | `BITS(8,31)` | 24-bit calibration offset | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L84) |
| `HPDF_CHXCFG1_MMCT` | `BITS(0,7)` | malfunction monitor counter threshold | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L87) |
| `HPDF_CHXCFG1_MMBSD` | `BITS(12,15)` | malfunction monitor break signal distribution | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L88) |
| `HPDF_CHXCFG1_TMFOR` | `BITS(16,20)` | threshold monitor filter oversampling rate | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L89) |
| `HPDF_CHXCFG1_TMSFO` | `BITS(22,23)` | threshold monitor Sinc filter order selection | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L90) |
| `HPDF_CHXTMFDT_TMDATA` | `BITS(0,15)` | threshold monitor data | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L93) |
| `HPDF_CHXPDI_DATAIN0` | `BITS(0,15)` | data input for channel x or channel x+1 | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L96) |
| `HPDF_CHXPDI_DATAIN1` | `BITS(16,31)` | data input for channel x | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L97) |
| `HPDF_CHXPS_PLSK` | `BITS(0,5)` | pulses to skip for input data skipping function | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L100) |
| `HPDF_FLTYCTL0_FLTEN` | `BIT(0)` | HPDF_FLTy enable | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L103) |
| `HPDF_FLTYCTL0_SICC` | `BIT(1)` | start inserted group channel conversion | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L104) |
| `HPDF_FLTYCTL0_ICSYN` | `BIT(3)` | inserted conversion synchronously with the HPDF_FLT0 SICC trigger | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L105) |
| `HPDF_FLTYCTL0_SCMOD` | `BIT(4)` | scan conversion mode of inserted conversions | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L106) |
| `HPDF_FLTYCTL0_ICDMAEN` | `BIT(5)` | DMA channel enabled to read data for the inserted channel group | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L107) |
| `HPDF_FLTYCTL0_ICTSSEL` | `BITS(8,12)` | inserted conversions trigger signal selection | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L108) |
| `HPDF_FLTYCTL0_ICTEEN` | `BITS(13,14)` | inserted conversions trigger edge enable | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L109) |
| `HPDF_FLTYCTL0_SRCS` | `BIT(17)` | start regular channel conversion by software | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L110) |
| `HPDF_FLTYCTL0_RCCM` | `BIT(18)` | regular conversions continuous mode | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L111) |
| `HPDF_FLTYCTL0_RCSYN` | `BIT(19)` | regular conversion synchronously with HPDF_FLT0 | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L112) |
| `HPDF_FLTYCTL0_RCDMAEN` | `BIT(21)` | DMA channel enabled to read data for the regular conversion | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L113) |
| `HPDF_FLTYCTL0_RCS` | `BITS(24,26)` | regular conversion channel selection | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L114) |
| `HPDF_FLTYCTL0_FAST` | `BIT(29)` | fast conversion mode enable for regular conversions | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L115) |
| `HPDF_FLTYCTL0_TMFM` | `BIT(30)` | threshold monitor fast mode | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L116) |
| `HPDF_FLTYCTL1_ICEIE` | `BIT(0)` | inserted conversion end interrupt enable | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L119) |
| `HPDF_FLTYCTL1_RCEIE` | `BIT(1)` | regular conversion end interrupt enable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L120) |
| `HPDF_FLTYCTL1_ICDOIE` | `BIT(2)` | inserted conversion data overflow interrupt enable | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L121) |
| `HPDF_FLTYCTL1_RCDOIE` | `BIT(3)` | regular conversion data overflow interrupt enable | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L122) |
| `HPDF_FLTYCTL1_TMIE` | `BIT(4)` | threshold monitor interrupt enable | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L123) |
| `HPDF_FLTYCTL1_EMCS` | `BITS(8,15)` | extremes monitor channel selection | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L124) |
| `HPDF_FLTYCTL1_TMCHEN` | `BITS(16,23)` | threshold monitor channel enable | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L125) |
| `HPDF_FLT0CTL1_MMIE` | `BIT(5)` | malfunction monitor detector interrupt enable | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L127) |
| `HPDF_FLT0CTL1_CKLIE` | `BIT(6)` | clock loss interrupt enable | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L128) |
| `HPDF_FLTYSTAT_ICEF` | `BIT(0)` | inserted conversion end flag | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L131) |
| `HPDF_FLTYSTAT_RCEF` | `BIT(1)` | regular conversion end flag | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L132) |
| `HPDF_FLTYSTAT_ICDOF` | `BIT(2)` | inserted conversion data overflow flag | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L133) |
| `HPDF_FLTYSTAT_RCDOF` | `BIT(3)` | regular conversion data overflow flag | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L134) |
| `HPDF_FLTYSTAT_TMEOF` | `BIT(4)` | threshold monitor event occurred flag | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L135) |
| `HPDF_FLTYSTAT_ICPF` | `BIT(13)` | inserted conversion in progress flag | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L136) |
| `HPDF_FLTYSTAT_RCPF` | `BIT(14)` | regular conversion in progress flag | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L137) |
| `HPDF_FLT0STAT_CKLF` | `BITS(16,23)` | clock loss flag | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L139) |
| `HPDF_FLT0STAT_MMF` | `BITS(24,31)` | malfunction monitor detection flag | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L140) |
| `HPDF_FLTYINTC_ICDOFC` | `BIT(2)` | clear the inserted conversion data overflow flag | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L143) |
| `HPDF_FLTYINTC_RCDOFC` | `BIT(3)` | clear the regular conversion data overflow flag | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L144) |
| `HPDF_FLT0INTC_CKLFC` | `BITS(16,23)` | clear the clock loss flag | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L146) |
| `HPDF_FLT0INTC_MMFC` | `BITS(24,31)` | clear the malfunction monitor detection flag | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L147) |
| `HPDF_FLTYICGS_ICGSEL` | `BITS(0,7)` | inserted channel group selection | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L150) |
| `HPDF_FLTYSFCFG_IOR` | `BITS(0,7)` | integrator oversampling ratio | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L153) |
| `HPDF_FLTYSFCFG_SFOR` | `BITS(16,25)` | Sinc filter oversampling rate (decimation rate) | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L154) |
| `HPDF_FLTYSFCFG_SFO` | `BITS(29,31)` | Sinc filter order | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L155) |
| `HPDF_FLTYIDATA_ICCH` | `BITS(0,2)` | inserted channel most recently converted | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L158) |
| `HPDF_FLTYIDATA_IDTAT` | `BITS(8,31)` | inserted group conversion data | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L159) |
| `HPDF_FLTYRDATA_RCCH` | `BITS(0,2)` | regular channel most recently converted | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L162) |
| `HPDF_FLTYRDATA_RCHPDT` | `BIT(4)` | regular channel pending data | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L163) |
| `HPDF_FLTYRDATA_RDATA` | `BITS(8,31)` | regular channel conversion data | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L164) |
| `HPDF_FLTYTMHT_HTBSD` | `BITS(0,3)` | high threshold event break signal distribution | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L167) |
| `HPDF_FLTYTMHT_HTVAL` | `BITS(8,31)` | threshold monitor high threshold value | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L168) |
| `HPDF_FLTYTMLT_LTBSD` | `BITS(0,3)` | low threshold event break signal distribution | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L171) |
| `HPDF_FLTYTMLT_LTVAL` | `BITS(8,31)` | threshold monitor low threshold value | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L172) |
| `HPDF_FLTYTMSTAT_LTF` | `BITS(0,7)` | threshold monitor low threshold flag | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L175) |
| `HPDF_FLTYTMSTAT_HTF` | `BITS(8,15)` | threshold monitor high threshold flag | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L176) |
| `HPDF_FLTYTMFC_LTFC` | `BITS(0,7)` | clear the threshold monitor low threshold flag | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L179) |
| `HPDF_FLTYTMFC_HTFC` | `BITS(8,15)` | clear the threshold monitor high threshold flag | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L180) |
| `HPDF_FLTYEMMAX_MAXDC` | `BITS(0,2)` | extremes monitor maximum data channel | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L183) |
| `HPDF_FLTYEMMAX_MAXVAL` | `BITS(8,31)` | extremes monitor maximum value | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L184) |
| `HPDF_FLTYEMMIN_MINDC` | `BITS(0,2)` | extremes monitor minimum data channel | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L187) |
| `HPDF_FLTYEMMIN_MINVAL` | `BITS(8,31)` | extremes monitor minimum value | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L188) |
| `HPDF_FLTYCT_CTCNT` | `BITS(4,31)` | conversion time measured by HPDFCLK | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L191) |
| `FLTYCTL1_REG_OFFSET` | `((uint16_t)0x0004U)` | the offset of FLTYCTL1 register | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L194) |
| `FLTYSTAT_REG_OFFSET` | `((uint16_t)0x0008U)` | the offset of FLTYSTAT register | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L195) |
| `FLTYRDATA_REG_OFFSET` | `((uint16_t)0x001CU)` | the offset of FLTYRDATA register | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L196) |
| `FLTYTMSTAT_REG_OFFSET` | `((uint16_t)0x0028U)` | the offset of FLTYTMSTAT register | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L197) |
| `HPDF_FLT0` | `(HPDF + 0x00000100U)` | — | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L201) |
| `HPDF_FLT1` | `(HPDF + 0x00000180U)` | — | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L202) |
| `HPDF_FLT2` | `(HPDF + 0x00000200U)` | — | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L203) |
| `HPDF_FLT3` | `(HPDF + 0x00000280U)` | — | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L204) |
| `HPDF_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L205) |
| `HPDF_REG_VAL(regidx, offset)` | `(REG32((regidx) + (((uint32_t)(offset) & 0x0000FFC0U) >> 6)))` | — | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L206) |
| `HPDF_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L207) |
| `HPDF_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L208) |
| `HPDF_REG_VAL2(regidx, offset)` | `(REG32((regidx) + ((uint32_t)(offset) >> 22)))` | — | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L210) |
| `HPDF_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L211) |
| `SERIAL_SYSTEM_CLK` | `((uint32_t)0x00000000U)` | serial clock output source is from system clock | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L374) |
| `SERIAL_AUDIO_CLK` | `HPDF_CH0CTL_CKOUTSEL` | serial clock output source is from audio clock | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L375) |
| `CKOUTDM_DISABLE` | `((uint32_t)0x00000000U)` | serial clock output duty mode disable | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L378) |
| `CKOUTDM_ENABLE` | `HPDF_CH0CTL_CKOUTDM` | serial clock output duty mode enable | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L379) |
| `DPM(regval)` | `(BITS(14,15) & ((uint32_t)(regval) << 14))` | select data packing mode | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L382) |
| `DPM_STANDARD_MODE` | `DPM(0)` | standard mode | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L383) |
| `DPM_INTERLEAVED_MODE` | `DPM(1)` | interleaved mode | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L384) |
| `DPM_DUAL_MODE` | `DPM(2)` | dual mode | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L385) |
| `IDATASEL(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12))` | select channel y multiplexer input data source | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L388) |
| `SERIAL_INPUT` | `IDATASEL(0)` | input data source for channel is taken from serial inputs | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L389) |
| `ADC_INPUT` | `IDATASEL(1)` | input data source for channel is taken from  ADC output register | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L390) |
| `INTERNAL_INPUT` | `IDATASEL(2)` | input data source for channel is taken from internal HPDF_CHXPDI register | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L391) |
| `CHPINSEL_CURRENT` | `((uint32_t)0x00000000U)` | channel inputs select pins of the current channel | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L394) |
| `CHPINSEL_NEXT` | `HPDF_CHXCTL_CHPINSEL` | channel inputs select pins of the next channel | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L395) |
| `CLK_LOSS_DISABLE` | `((uint32_t)0x00000000U)` | clock loss detector disable | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L398) |
| `CLK_LOSS_ENABLE` | `HPDF_CHXCTL_CKLEN` | clock loss detector enable | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L399) |
| `SPICKSS(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2))` | select SPI clock source | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L402) |
| `EXTERNAL_CKIN` | `SPICKSS(0)` | external CKINy input | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L403) |
| `INTERNAL_CKOUT` | `SPICKSS(1)` | internal CKOUT output | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L404) |
| `HALF_CKOUT_FALLING_EDGE` | `SPICKSS(2)` | internal CKOUT output, sampling point on each second CKOUT falling edge. | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L405) |
| `HALF_CKOUT_RISING_EDGE` | `SPICKSS(3)` | internal CKOUT output, sampling point on each second CKOUT rising edge | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L406) |
| `SITYP(regval)` | `(BITS(0,1) & ((uint32_t)(regval)))` | select serial interface type | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L409) |
| `SPI_RISING_EDGE` | `SITYP(0)` | SPI interface, sample data on rising edge | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L410) |
| `SPI_FALLING_EDGE` | `SITYP(1)` | SPI interface, sample data on rising edge | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L411) |
| `MANCHESTER_CODE0` | `SITYP(2)` | manchester coded input: rising edge = logic 0, falling edge = logic 1 | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L412) |
| `MANCHESTER_CODE1` | `SITYP(3)` | manchester coded input: rising edge = logic 1, falling edge = logic 0 | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L413) |
| `MM_DISABLE` | `((uint32_t)0x00000000U)` | malfunction monitor disable | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L416) |
| `MM_ENABLE` | `HPDF_CHXCTL_MMEN` | malfunction monitor enable | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L417) |
| `MMBSD(regval)` | `(BITS(12,15) & ((uint32_t)(regval)<< 12))` | select break signal on channel | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L420) |
| `NO_MM_BREAK` | `MMBSD(0)` | break signal is not distributed to malfunction monitor on channel | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L421) |
| `MM_BREAK0` | `MMBSD(1)` | break signal 0 is distributed to malfunction monitor on channel | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L422) |
| `MM_BREAK1` | `MMBSD(2)` | break signal 1 is distributed to malfunction monitor on channel | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L423) |
| `MM_BREAK2` | `MMBSD(4)` | break signal 2 is distributed to malfunction monitor on channel | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L424) |
| `MM_BREAK3` | `MMBSD(8)` | break signal 3 is distributed to malfunction monitor on channel | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L425) |
| `TMFM_DISABLE` | `((uint32_t)0x00000000U)` | threshold monitor fast mode disable | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L428) |
| `TMFM_ENABLE` | `HPDF_FLTYCTL0_TMFM` | threshold monitor fast mode enable | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L429) |
| `FAST_DISABLE` | `((uint32_t)0x00000000U)` | fast conversion mode disable | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L433) |
| `FAST_ENABLE` | `HPDF_FLTYCTL0_FAST` | fast conversion mode enable | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L434) |
| `RCS(regval)` | `(BITS(24,26) & ((uint32_t)(regval)<< 24 ))` | select regular conversion channel | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L437) |
| `RCS_CHANNEL0` | `RCS(0)` | channel 0 is selected as the regular conversion channel | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L438) |
| `RCS_CHANNEL1` | `RCS(1)` | channel 1 is selected as the regular conversion channel | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L439) |
| `RCS_CHANNEL2` | `RCS(2)` | channel 2 is selected as the regular conversion channel | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L440) |
| `RCS_CHANNEL3` | `RCS(3)` | channel 3 is selected as the regular conversion channel | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L441) |
| `RCS_CHANNEL4` | `RCS(4)` | channel 4 is selected as the regular conversion channel | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L442) |
| `RCS_CHANNEL5` | `RCS(5)` | channel 5 is selected as the regular conversion channel | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L443) |
| `RCS_CHANNEL6` | `RCS(6)` | channel 6 is selected as the regular conversion channel | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L444) |
| `RCS_CHANNEL7` | `RCS(7)` | channel 7 is selected as the regular conversion channel | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L445) |
| `RCDMAEN_DISABLE` | `((uint32_t)0x00000000U)` | disable the DMA channel to read regular data | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L448) |
| `RCDMAEN_ENABLE` | `HPDF_FLTYCTL0_RCDMAEN` | enable the DMA channel to read regular data | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L449) |
| `RCSYN_DISABLE` | `((uint32_t)0x00000000U)` | do not launch a regular conversion synchronously | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L452) |
| `RCSYN_ENABLE` | `HPDF_FLTYCTL0_RCSYN` | launch a regular conversion synchronously | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L453) |
| `RCCM_DISABLE` | `((uint32_t)0x00000000U)` | regular conversions continuous mode | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L456) |
| `RCCM_ENABLE` | `HPDF_FLTYCTL0_RCCM` | regular conversions continuous mode | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L457) |
| `ICTEEN(regval)` | `(BITS(13,14) & ((uint32_t)(regval)<< 13))` | select inserted conversions trigger edge | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L460) |
| `TRG_DISABLE` | `ICTEEN(0)` | disable trigger detection | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L461) |
| `RISING_EDGE_TRG` | `ICTEEN(1)` | each rising edge on the trigger signal | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L462) |
| `FALLING_EDGE_TRG` | `ICTEEN(2)` | each falling edge on the trigger signal | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L463) |
| `EDGE_TRG` | `ICTEEN(3)` | the edge (rising edges and falling edges) on the trigger signal | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L464) |
| `ICTSSEL(regval)` | `(BITS(8,12) & ((uint32_t)(regval)<< 8))` | select inserted conversions trigger signal | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L467) |
| `HPDF_ITRG0` | `ICTSSEL(0)` | HPDF_ITRG0  (TIMER0_TRGO0) | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L468) |
| `HPDF_ITRG1` | `ICTSSEL(1)` | HPDF_ITRG1  (TIMER0_TRGO1) | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L469) |
| `HPDF_ITRG2` | `ICTSSEL(2)` | HPDF_ITRG2  (TIMER7_TRGO0) | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L470) |
| `HPDF_ITRG3` | `ICTSSEL(3)` | HPDF_ITRG3  (TIMER7_TRGO1) | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L471) |
| `HPDF_ITRG4` | `ICTSSEL(4)` | HPDF_ITRG4  (TIMER2_TRGO0) | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L472) |
| `HPDF_ITRG5` | `ICTSSEL(5)` | HPDF_ITRG5  (TIMER3_TRGO0) | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L473) |
| `HPDF_ITRG6` | `ICTSSEL(6)` | HPDF_ITRG6  (TIMER15_CH1) | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L474) |
| `HPDF_ITRG7` | `ICTSSEL(7)` | HPDF_ITRG7  (TIMER5_TRGO0) | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L475) |
| `HPDF_ITRG8` | `ICTSSEL(8)` | HPDF_ITRG8  (TIMER6_TRGO0) | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L476) |
| `HPDF_ITRG11` | `ICTSSEL(11)` | HPDF_ITRG11 (TIMER22_TRGO0) | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L477) |
| `HPDF_ITRG12` | `ICTSSEL(12)` | HPDF_ITRG12 (TIMER23_TRGO0) | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L478) |
| `HPDF_ITRG24` | `ICTSSEL(24)` | HPDF_ITRG24 (EXTI11) | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L479) |
| `HPDF_ITRG25` | `ICTSSEL(25)` | HPDF_ITRG25 (EXTI15) | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L480) |
| `HPDF_ITRG31` | `ICTSSEL(31)` | HPDF_ITRG31 (HPDF_ITRG) | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L481) |
| `ICDMAEN_DISABLE` | `((uint32_t)0x00000000U)` | disable DMA channel to read inserted conversions data | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L484) |
| `ICDMAEN_ENABLE` | `HPDF_FLTYCTL0_ICDMAEN` | enable DMA channel to read inserted conversions data | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L485) |
| `SCMOD_DISABLE` | `((uint32_t)0x00000000U)` | scan conversion mode disable | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L488) |
| `SCMOD_ENABLE` | `HPDF_FLTYCTL0_SCMOD` | scan conversion mode enable | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L489) |
| `ICSYN_DISABLE` | `((uint32_t)0x00000000U)` | do not launch an inserted conversion synchronously | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L492) |
| `ICSYN_ENABLE` | `HPDF_FLTYCTL0_ICSYN` | launch an inserted conversion synchronously | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L493) |
| `ICGSEL(regval)` | `(BITS(0,7) & ((uint32_t)(regval)<< 0))` | inserted channel group selection | \[496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L496) |
| `ICGSEL_CHANNEL0` | `ICGSEL(0x01)` | channel 0 belongs to the inserted group | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L497) |
| `ICGSEL_CHANNEL1` | `ICGSEL(0x02)` | channel 1 belongs to the inserted group | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L498) |
| `ICGSEL_CHANNEL2` | `ICGSEL(0x04)` | channel 2 belongs to the inserted group | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L499) |
| `ICGSEL_CHANNEL3` | `ICGSEL(0x08)` | channel 3 belongs to the inserted group | \[500\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L500) |
| `ICGSEL_CHANNEL4` | `ICGSEL(0x10)` | channel 4 belongs to the inserted group | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L501) |
| `ICGSEL_CHANNEL5` | `ICGSEL(0x20)` | channel 5 belongs to the inserted group | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L502) |
| `ICGSEL_CHANNEL6` | `ICGSEL(0x40)` | channel 6 belongs to the inserted group | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L503) |
| `ICGSEL_CHANNEL7` | `ICGSEL(0x80)` | channel 7 belongs to the inserted group | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L504) |
| `SFO(regval)` | `(BITS(29,31) & ((uint32_t)(regval)<< 29))` | select Sinc filter order | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L508) |
| `FLT_FASTSINC` | `SFO(0)` | FastSinc filter type | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L509) |
| `FLT_SINC1` | `SFO(1)` | Sinc1 filter type | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L510) |
| `FLT_SINC2` | `SFO(2)` | Sinc2 filter type | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L511) |
| `FLT_SINC3` | `SFO(3)` | Sinc3 filter type | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L512) |
| `FLT_SINC4` | `SFO(4)` | Sinc4 filter type | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L513) |
| `FLT_SINC5` | `SFO(5)` | Sinc4 filter type | \[514\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L514) |
| `FLT_SINC_BYPASS` | `((uint32_t)0x00000001U)` | the filter will be bypass. | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L517) |
| `INTEGRATOR_BYPASS` | `((uint32_t)0x00000001U)` | the integrator will be bypass. | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L518) |
| `TMSFO(regval)` | `(BITS(22,23) & ((uint32_t)(regval)<< 22))` | select threshold monitor Sinc filter order | \[522\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L522) |
| `TM_FASTSINC` | `TMSFO(0)` | FastSinc filter | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L523) |
| `TM_SINC1` | `TMSFO(1)` | Sinc1 filter | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L524) |
| `TM_SINC2` | `TMSFO(2)` | Sinc2 filter | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L525) |
| `TM_SINC3` | `TMSFO(3)` | Sinc3 filter | \[526\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L526) |
| `TMCHEN(regval)` | `(BITS(16,23) & ((uint32_t)(regval)<< 16))` | select threshold monitor channel | \[529\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L529) |
| `TMCHEN_DISABLE` | `TMCHEN(0)` | threshold monitor is disabled on channel 0 and channel 1 | \[530\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L530) |
| `TMCHEN_CHANNEL0` | `TMCHEN(0x01)` | threshold monitor is enabled on channel 0 | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L531) |
| `TMCHEN_CHANNEL1` | `TMCHEN(0x02)` | threshold monitor is enabled on channel 1 | \[532\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L532) |
| `TMCHEN_CHANNEL2` | `TMCHEN(0x04)` | threshold monitor is enabled on channel 2 | \[533\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L533) |
| `TMCHEN_CHANNEL3` | `TMCHEN(0x08)` | threshold monitor is enabled on channel 3 | \[534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L534) |
| `TMCHEN_CHANNEL4` | `TMCHEN(0x10)` | threshold monitor is enabled on channel 4 | \[535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L535) |
| `TMCHEN_CHANNEL5` | `TMCHEN(0x20)` | threshold monitor is enabled on channel 5 | \[536\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L536) |
| `TMCHEN_CHANNEL6` | `TMCHEN(0x40)` | threshold monitor is enabled on channel 6 | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L537) |
| `TMCHEN_CHANNEL7` | `TMCHEN(0x80)` | threshold monitor is enabled on channel 7 | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L538) |
| `HTBSD(regval)` | `(BITS(0,3) & ((uint32_t)(regval)<< 0))` | select high threshold event break signal | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L541) |
| `NO_TM_HT_BREAK` | `HTBSD(0)` | break signal is not distributed to an threshold monitor high threshold event | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L542) |
| `TM_HT_BREAK0` | `HTBSD(1)` | break signal 0 is distributed to an threshold monitor high threshold event | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L543) |
| `TM_HT_BREAK1` | `HTBSD(2)` | break signal 1 is distributed to an threshold monitor high threshold event | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L544) |
| `TM_HT_BREAK2` | `HTBSD(4)` | break signal 2 is distributed to an threshold monitor high threshold event | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L545) |
| `TM_HT_BREAK3` | `HTBSD(8)` | break signal 3 is distributed to an threshold monitor high threshold event | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L546) |
| `LTBSD(regval)` | `(BITS(0,3) & ((uint32_t)(regval)<< 0))` | select low threshold event break signal | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L549) |
| `NO_TM_LT_BREAK` | `LTBSD(0)` | break signal is not distributed to an threshold monitor low threshold event | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L550) |
| `TM_LT_BREAK0` | `LTBSD(1)` | break signal 0 is distributed to an threshold monitor low threshold event | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L551) |
| `TM_LT_BREAK1` | `LTBSD(2)` | break signal 1 is distributed to an threshold monitor low threshold event | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L552) |
| `TM_LT_BREAK2` | `LTBSD(4)` | break signal 2 is distributed to an threshold monitor low threshold event | \[553\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L553) |
| `TM_LT_BREAK3` | `LTBSD(8)` | break signal 3 is distributed to an threshold monitor low threshold event | \[554\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L554) |
| `TM_FLT_BYPASS` | `((uint32_t)0x00000001U)` | the threshold monitor filter is bypassed. | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L557) |
| `EMCS(regval)` | `(BITS(8,15) & ((uint32_t)(regval)<< 8))` | select extremes monitor channel | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L561) |
| `EM_CHANNEL_DISABLE` | `EMCS(0)` | extremes monitor y does not accept data from channel 0 and channel 1 | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L562) |
| `EM_CHANNEL0` | `EMCS(0x01)` | extremes monitor y accepts data from channel 0 | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L563) |
| `EM_CHANNEL1` | `EMCS(0x02)` | extremes monitor y accepts data from channel 1 | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L564) |
| `EM_CHANNEL2` | `EMCS(0x04)` | extremes monitor y accepts data from channel 2 | \[565\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L565) |
| `EM_CHANNEL3` | `EMCS(0x08)` | extremes monitor y accepts data from channel 3 | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L566) |
| `EM_CHANNEL4` | `EMCS(0x10)` | extremes monitor y accepts data from channel 4 | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L567) |
| `EM_CHANNEL5` | `EMCS(0x20)` | extremes monitor y accepts data from channel 5 | \[568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L568) |
| `EM_CHANNEL6` | `EMCS(0x40)` | extremes monitor y accepts data from channel 6 | \[569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L569) |
| `EM_CHANNEL7` | `EMCS(0x80)` | extremes monitor y accepts data from channel 7 | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L570) |
| `NOT_HPDFCLK_SOURCE(source)` | `(((source) != SERIAL_SYSTEM_CLK) && ((source) != SERIAL_AUDIO_CLK))` | — | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L575) |
| `NOT_CKOUT_MOD(mode)` | `(((mode) != CKOUTDM_DISABLE) && ((mode) != CKOUTDM_ENABLE))` | — | \[578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L578) |
| `NOT_SPICLOCK_SOURCE(clock_source)` | `(((clock_source) != EXTERNAL_CKIN) && ((clock_source) != INTERNAL_CKOUT) && ((clock_source) != HALF_CKOUT_FALLING_EDGE) && ((clock_source) != HALF_CKOUT_RISING_EDGE))` | — | \[581\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L581) |
| `NOT_SERIALIF_TYPE(type)` | `(((type) != SPI_RISING_EDGE) && ((type) != SPI_FALLING_EDGE) && ((type) != MANCHESTER_CODE0) && ((type) != MANCHESTER_CODE1))` | — | \[585\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L585) |
| `NOT_INPUT_DATA_SOURCE(data_source)` | `(((data_source) != SERIAL_INPUT) && ((data_source) != ADC_INPUT) && ((data_source) != INTERNAL_INPUT))` | — | \[589\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L589) |
| `NOT_PARA_DATA_SOURCE(data_source)` | `(((data_source) != SERIAL_INPUT) && ((data_source) != ADC_INPUT) && ((data_source) != INTERNAL_INPUT))` | — | \[592\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L592) |
| `RIGHT_SHIFT_LOW` | `((uint32_t)0x00000000U)` | — | \[595\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L595) |
| `RIGHT_SHIFT_HIGH` | `((uint32_t)0x0000001FU)` | — | \[596\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L596) |
| `NOT_RIGHT_SHIFT(right_shift)` | `(RIGHT_SHIFT_HIGH < (right_shift))` | — | \[597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L597) |
| `CALI_OFFSET_LOW` | `((int32_t)-8388608)` | — | \[600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L600) |
| `CALI_OFFSET_HIGH` | `((int32_t)8388607)` | — | \[601\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L601) |
| `NOT_CALI_OFFSET(offset)` | `(((offset) > CALI_OFFSET_HIGH) \|\| ((offset) < CALI_OFFSET_LOW))` | — | \[602\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L602) |
| `NOT_MM_BREAK_SIGNAL(break_signal)` | `(((break_signal) != NO_MM_BREAK) && ((break_signal) != MM_BREAK0) && ((break_signal) != MM_BREAK1) && ((break_signal) != MM_BREAK2) && ((break_signal) != MM_BREAK3))` | — | \[605\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L605) |
| `NOT_PARADATA_PACK_MOD(mode)` | `(((mode) != DPM_STANDARD_MODE) && ((mode) != DPM_INTERLEAVED_MODE) && ((mode) != DPM_DUAL_MODE))` | — | \[610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L610) |
| `COUNT_THRESHOLD_LOW` | `((uint32_t)0x00000000U)` | — | \[613\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L613) |
| `COUNT_THRESHOLD_HIGH` | `((uint32_t)0x0000001FU)` | — | \[614\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L614) |
| `NOT_COUNT_THRESHOLD(threshold)` | `(COUNT_THRESHOLD_HIGH < (threshold))` | — | \[615\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L615) |
| `NOT_FILTER_ORDER(order)` | `(((order) != FLT_FASTSINC) && ((order) != FLT_SINC1) && ((order) != FLT_SINC2) && ((order) != FLT_SINC3) && ((order) != FLT_SINC4) && ((order) != FLT_SINC5))` | — | \[618\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L618) |
| `OVERSAMPLE_LOW` | `((uint32_t)0x00000001U)` | — | \[623\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L623) |
| `OVERSAMPLE_HIGH` | `((uint32_t)0x00000400U)` | — | \[624\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L624) |
| `NOT_OVERSAMPLE(oversample)` | `(((oversample) > OVERSAMPLE_HIGH) \|\| ((oversample) < OVERSAMPLE_LOW))` | — | \[625\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L625) |
| `INTER_OVERSAMPLE_LOW` | `((uint32_t)0x00000001U)` | — | \[628\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L628) |
| `INTER_OVERSAMPLE_HIGH` | `((uint32_t)0x00000100U)` | — | \[629\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L629) |
| `NOT_INTER_OVERSAMPLE(oversample)` | `(((oversample) > INTER_OVERSAMPLE_HIGH) \|\| ((oversample) < INTER_OVERSAMPLE_LOW))` | — | \[630\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L630) |
| `NOT_TM_ORDER(order)` | `(((order) != TM_FASTSINC) && ((order) != TM_SINC1) && ((order) != TM_SINC2) && ((order) != TM_SINC3))` | — | \[633\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L633) |
| `TM_OVERSAMPLE_LOW` | `((uint32_t)0x00000001U)` | — | \[637\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L637) |
| `TM_OVERSAMPLE_HIGH` | `((uint32_t)0x00000020U)` | — | \[638\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L638) |
| `NOT_TM_OVERSAMPLE(oversample)` | `(((oversample) > TM_OVERSAMPLE_HIGH) \|\| ((oversample) < TM_OVERSAMPLE_LOW))` | — | \[639\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L639) |
| `NOT_TM_CHANNEL(channel)` | `(((channel) != TMCHEN_DISABLE) && ((channel) != TMCHEN_CHANNEL0) && ((channel) != TMCHEN_CHANNEL1) && ((channel) != TMCHEN_CHANNEL2) && ((channel) != TMCHEN_CHANNEL3) && ((chann...` | — | \[642\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L642) |
| `TM_VALUE_LOW` | `((int32_t)0x00800000U)` | — | \[649\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L649) |
| `TM_VALUE_HIGH` | `((int32_t)0x007FFFFFU)` | — | \[650\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L650) |
| `NOT_TM_VALUE(value)` | `(((value) > TM_VALUE_HIGH) \|\| ((value) < TM_VALUE_LOW))` | — | \[651\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L651) |
| `NOT_TM_BREAK_SIGNAL(break_signal)` | `(((break_signal) != NO_TM_HT_BREAK) && ((break_signal) != TM_HT_BREAK0) && ((break_signal) != TM_HT_BREAK1) && ((break_signal) != TM_HT_BREAK2) && ((break_signal) != TM_HT_BREAK3))` | — | \[654\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L654) |
| `NOT_EM_CHANNEL(channel)` | `(((channel) != EM_CHANNEL_DISABLE) && ((channel) != EM_CHANNEL0) && ((channel) != EM_CHANNEL1) && ((channel) != EM_CHANNEL2) && ((channel) != EM_CHANNEL3) && ((channel) != EM_CH...` | — | \[659\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L659) |
| `NOT_RCS_CHANNEL(channel)` | `(((channel) != RCS_CHANNEL0) && ((channel) != RCS_CHANNEL1) && ((channel) != RCS_CHANNEL2) && ((channel) != RCS_CHANNEL3) && ((channel) != RCS_CHANNEL4) && ((channel) != RCS_CHA...` | — | \[666\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L666) |
| `NOT_IC_TRIG(trigger)` | `(((trigger) != HPDF_ITRG0) && ((trigger) != HPDF_ITRG1) && ((trigger) != HPDF_ITRG2) && ((trigger) != HPDF_ITRG3) && ((trigger) != HPDF_ITRG4) && ((trigger) != HPDF_ITRG5) && ((...` | — | \[672\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L672) |
| `NOT_IC_TRIG_EDGE(trigger_edge)` | `(((trigger_edge) != TRG_DISABLE) && ((trigger_edge) != RISING_EDGE_TRG) && ((trigger_edge) != FALLING_EDGE_TRG) && ((trigger_edge) != EDGE_TRG))` | — | \[681\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L681) |
| `NOT_ICS_CHANNEL(channel)` | `(((channel) != ICGSEL_CHANNEL0) && ((channel) != ICGSEL_CHANNEL1) && ((channel) != ICGSEL_CHANNEL2) && ((channel) != ICGSEL_CHANNEL3) && ((channel) != ICGSEL_CHANNEL4) && ((chan...` | — | \[685\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hpdf.h#L685) |

## 类型定义

共 9 个 typedef 声明。

### 216 行

```c
typedef struct {
    uint32_t data_packing_mode;                 /*!< data packing mode for HPDF_CHXPDI register */
    uint32_t channel_multiplexer;               /*!< channel multiplexer select input data source */
    uint32_t channel_pin_select;                /*!< channel inputs pins selection */
    uint32_t ck_loss_detector;                  /*!< clock loss detector */
    uint32_t malfunction_monitor;               /*!< malfunction monitor */
    uint32_t spi_ck_source;                     /*!< SPI clock source select */
    uint32_t serial_interface;                  /*!< serial interface type */
    int32_t  calibration_offset;                /*!< 24-bit calibration offset */
    uint32_t right_bit_shift;                   /*!< data right bit-shift */
    uint32_t tm_filter;                         /*!< threshold monitor Sinc filter order selection */
    uint32_t tm_filter_oversample;              /*!< threshold monitor filter oversampling rate */
    uint32_t mm_break_signal;                   /*!< malfunction monitor break signal distribution */
    uint32_t mm_counter_threshold;              /*!< malfunction monitor counter threshold */
    uint32_t plsk_value;                        /*!< the number of serial input samples that will be skipped */
} hpdf_channel_parameter_struct;
```

### 234 行

```c
typedef struct {
    uint32_t tm_fast_mode;                      /*!< threshold monitor fast mode */
    uint32_t tm_channel;                        /*!< threshold monitor channel */
    int32_t  tm_high_threshold;                 /*!< threshold monitor high threshold */
    int32_t  tm_low_threshold;                  /*!< threshold monitor low threshold value */
    uint32_t extreme_monitor_channel;           /*!< extremes monitor channel */
    uint32_t sinc_filter;                       /*!< sinc filter order */
    uint32_t sinc_oversample;                   /*!< sinc filter oversampling rate */
    uint32_t integrator_oversample;             /*!< integrator oversampling rate */
    uint32_t ht_break_signal;                   /*!< high threshold event break signal distribution */
    uint32_t lt_break_signal;                   /*!< low threshold event break signal distribution */
} hpdf_filter_parameter_struct;
```

### 248 行

```c
typedef struct {
    uint32_t fast_mode;                         /*!< fast conversion mode enable for regular conversions */
    uint32_t rcs_channel;                       /*!< regular conversion channel */
    uint32_t rcdmaen;                           /*!< DMA channel enabled to read data for the regular conversion */
    uint32_t rcsyn;                             /*!< regular conversion synchronously */
    uint32_t continuous_mode;                   /*!< regular conversions continuous mode */
} hpdf_rc_parameter_struct;
```

### 257 行

```c
typedef struct {
    uint32_t trigger_edge;                      /*!< inserted conversions trigger edge */
    uint32_t trigger_signal;                    /*!< inserted conversions trigger signal */
    uint32_t icdmaen;                           /*!< DMA channel enabled to read data for the inserted channel group */
    uint32_t scmod;                             /*!< scan conversion mode of inserted conversions */
    uint32_t icsyn;                             /*!< inserted conversion synchronously */
    uint32_t ic_channel_group;                  /*!< inserted channel group selection */
} hpdf_ic_parameter_struct;
```

### 268 行

```c
typedef enum {
    CHANNEL0 = 0,                               /*!< HPDF channel0 */
    CHANNEL1,                                   /*!< HPDF channel1 */
    CHANNEL2,                                   /*!< HPDF channel2 */
    CHANNEL3,                                   /*!< HPDF channel3 */
    CHANNEL4,                                   /*!< HPDF channel4 */
    CHANNEL5,                                   /*!< HPDF channel5 */
    CHANNEL6,                                   /*!< HPDF channel6 */
    CHANNEL7                                    /*!< HPDF channel7 */
} hpdf_channel_enum;
```

### 280 行

```c
typedef enum {
    FLT0 = 0,                                   /*!< HPDF filter0 */
    FLT1,                                       /*!< HPDF filter1 */
    FLT2,                                       /*!< HPDF filter2 */
    FLT3                                        /*!< HPDF filter3 */
} hpdf_filter_enum;
```

### 288 行

```c
typedef enum {
    /* flags in FLTYSTAT register */
    HPDF_FLAG_FLTY_ICEF      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 0U),                 /*!< inserted conversion end flag */
    HPDF_FLAG_FLTY_RCEF      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 1U),                 /*!< regular conversion end flag */
    HPDF_FLAG_FLTY_ICDOF     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 2U),                 /*!< inserted conversion overflow flag */
    HPDF_FLAG_FLTY_RCDOF     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 3U),                 /*!< regular conversion overflow flag */
    HPDF_FLAG_FLTY_TMEOF     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 4U),                 /*!< threshold monitor event occurred flag */
    HPDF_FLAG_FLTY_ICPF      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 13U),                /*!< inserted conversion in progress flag */
    HPDF_FLAG_FLTY_RCPF      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 14U),                /*!< regular conversion in progress flag */
    HPDF_FLAG_FLT0_CKLF0     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 16U),                /*!< clock loss on channel 0 flag */
    HPDF_FLAG_FLT0_CKLF1     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 17U),                /*!< clock loss on channel 1 flag */
    HPDF_FLAG_FLT0_CKLF2     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 18U),                /*!< clock loss on channel 2 flag */
    HPDF_FLAG_FLT0_CKLF3     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 19U),                /*!< clock loss on channel 3 flag */
    HPDF_FLAG_FLT0_CKLF4     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 20U),                /*!< clock loss on channel 4 flag */
    HPDF_FLAG_FLT0_CKLF5     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 21U),                /*!< clock loss on channel 5 flag */
    HPDF_FLAG_FLT0_CKLF6     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 22U),                /*!< clock loss on channel 6 flag */
    HPDF_FLAG_FLT0_CKLF7     = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 23U),                /*!< clock loss on channel 7 flag */
    HPDF_FLAG_FLT0_MMF0      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 24U),                /*!< malfunction event occurred on channel 0 flag */
    HPDF_FLAG_FLT0_MMF1      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 25U),                /*!< malfunction event occurred on channel 1 flag */
    HPDF_FLAG_FLT0_MMF2      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 26U),                /*!< malfunction event occurred on channel 2 flag */
    HPDF_FLAG_FLT0_MMF3      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 27U),                /*!< malfunction event occurred on channel 3 flag */
    HPDF_FLAG_FLT0_MMF4      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 28U),                /*!< malfunction event occurred on channel 4 flag */
    HPDF_FLAG_FLT0_MMF5      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 29U),                /*!< malfunction event occurred on channel 5 flag */
    HPDF_FLAG_FLT0_MMF6      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 30U),                /*!< malfunction event occurred on channel 6 flag */
    HPDF_FLAG_FLT0_MMF7      = HPDF_REGIDX_BIT(FLTYSTAT_REG_OFFSET, 31U),                /*!< malfunction event occurred on channel 7 flag */
    /* flags in FLT0RDATA register */
    HPDF_FLAG_FLTY_RCHPDT    = HPDF_REGIDX_BIT(FLTYRDATA_REG_OFFSET, 4U),                /*!< regular channel pending data */
    /* flags in FLTYTMSTAT register */
    HPDF_FLAG_FLTY_LTF0      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 0U),               /*!< threshold monitor low threshold on channel 0 flag */
    HPDF_FLAG_FLTY_LTF1      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 1U),               /*!< threshold monitor low threshold on channel 1 flag */
    HPDF_FLAG_FLTY_LTF2      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 2U),               /*!< threshold monitor low threshold on channel 2 flag */
    HPDF_FLAG_FLTY_LTF3      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 3U),               /*!< threshold monitor low threshold on channel 3 flag */
    HPDF_FLAG_FLTY_LTF4      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 4U),               /*!< threshold monitor low threshold on channel 4 flag */
    HPDF_FLAG_FLTY_LTF5      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 5U),               /*!< threshold monitor low threshold on channel 5 flag */
    HPDF_FLAG_FLTY_LTF6      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 6U),               /*!< threshold monitor low threshold on channel 6 flag */
    HPDF_FLAG_FLTY_LTF7      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 7U),               /*!< threshold monitor low threshold on channel 7 flag */
    HPDF_FLAG_FLTY_HTF0      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 8U),               /*!< threshold monitor high threshold on channel 0 flag */
    HPDF_FLAG_FLTY_HTF1      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 9U),               /*!< threshold monitor high threshold on channel 1 flag */
    HPDF_FLAG_FLTY_HTF2      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 10U),              /*!< threshold monitor high threshold on channel 2 flag */
    HPDF_FLAG_FLTY_HTF3      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 11U),              /*!< threshold monitor high threshold on channel 3 flag */
    HPDF_FLAG_FLTY_HTF4      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 12U),              /*!< threshold monitor high threshold on channel 4 flag */
    HPDF_FLAG_FLTY_HTF5      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 13U),              /*!< threshold monitor high threshold on channel 5 flag */
    HPDF_FLAG_FLTY_HTF6      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 14U),              /*!< threshold monitor high threshold on channel 6 flag */
    HPDF_FLAG_FLTY_HTF7      = HPDF_REGIDX_BIT(FLTYTMSTAT_REG_OFFSET, 15U)               /*!< threshold monitor high threshold on channel 7 flag */
} hpdf_flag_enum;
```

### 335 行

```c
typedef enum {
    /* interrput flags in FLTYSTAT register */
    HPDF_INT_FLAG_FLTY_ICEF      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 0U, FLTYSTAT_REG_OFFSET, 0U),      /*!< inserted conversion end interrupt flag */
    HPDF_INT_FLAG_FLTY_RCEF      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 1U, FLTYSTAT_REG_OFFSET, 1U),      /*!< regular conversion end interruptflag */
    HPDF_INT_FLAG_FLTY_ICDOF     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 2U, FLTYSTAT_REG_OFFSET, 2U),      /*!< inserted conversion overflow interrupt flag */
    HPDF_INT_FLAG_FLTY_RCDOF     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 3U, FLTYSTAT_REG_OFFSET, 3U),      /*!< regular conversion overflow interrupt flag */
    HPDF_INT_FLAG_FLTY_TMEOF     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 4U, FLTYSTAT_REG_OFFSET, 4U),      /*!< threshold monitor event occurred interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF0     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 16U),     /*!< clock loss on channel 0 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF1     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 17U),     /*!< clock loss on channel 1 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF2     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 18U),     /*!< clock loss on channel 2 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF3     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 19U),     /*!< clock loss on channel 3 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF4     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 20U),     /*!< clock loss on channel 4 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF5     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 21U),     /*!< clock loss on channel 5 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF6     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 22U),     /*!< clock loss on channel 6 interrupt flag */
    HPDF_INT_FLAG_FLT0_CKLF7     = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 6U, FLTYSTAT_REG_OFFSET, 23U),     /*!< clock loss on channel 7 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF0      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 24U),     /*!< malfunction monitor detection on channel 0 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF1      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 25U),     /*!< malfunction monitor detection on channel 1 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF2      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 26U),     /*!< malfunction monitor detection on channel 2 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF3      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 27U),     /*!< malfunction monitor detection on channel 3 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF4      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 28U),     /*!< malfunction monitor detection on channel 4 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF5      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 29U),     /*!< malfunction monitor detection on channel 5 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF6      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 30U),     /*!< malfunction monitor detection on channel 6 interrupt flag */
    HPDF_INT_FLAG_FLT0_MMF7      = HPDF_REGIDX_BIT2(FLTYCTL1_REG_OFFSET, 5U, FLTYSTAT_REG_OFFSET, 31U)      /*!< malfunction monitor detection on channel 7 interrupt flag */
} hpdf_interrput_flag_enum;
```

### 361 行

```c
typedef enum {
    /* interrput in FLTYCTL1 register */
    HPDF_INT_FLTY_ICEIE      = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 0U),            /*!< inserted conversion end interrupt enable */
    HPDF_INT_FLTY_RCEIE      = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 1U),            /*!< regular conversion end interrupt enable */
    HPDF_INT_FLTY_ICDOIE     = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 2U),            /*!< inserted conversion data overflow interrupt enable */
    HPDF_INT_FLTY_RCDOIE     = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 3U),            /*!< regular conversion data overflow interrupt enable */
    HPDF_INT_FLTY_TMIE       = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 4U),            /*!< threshold monitor interrupt enable */
    HPDF_INT_FLT0_MMIE       = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 5U),            /*!< malfunction monitor interrupt enable */
    HPDF_INT_FLT0_CKLIE      = HPDF_REGIDX_BIT(FLTYCTL1_REG_OFFSET, 6U)             /*!< clock loss interrupt enable */
} hpdf_interrput_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
