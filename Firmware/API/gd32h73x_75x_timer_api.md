# GD32H73X 75X TIMER API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_timer.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h)。
- 实现文件：[gd32h73x_75x_timer.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c)。

## 函数 API

提取到 99 个顶层函数声明/内联函数。

### `timer_deinit`

```c
void timer_deinit(uint32_t timer_periph);
```

**说明：** deinit a TIMER (API_ID(0x0001U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1039](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1039)；[gd32h73x_75x_timer.c:56](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L56)。

### `timer_struct_para_init`

```c
void timer_struct_para_init(timer_parameter_struct *initpara);
```

**说明：** initialize TIMER init parameter struct with a default value (API_ID(0x0002U))
**参数：**
- `initpara` \\[in\\]: init parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1041](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1041)；[gd32h73x_75x_timer.c:182](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L182)。

### `timer_init`

```c
void timer_init(uint32_t timer_periph, timer_parameter_struct *initpara);
```

**说明：** initialize TIMER counter (API_ID(0x0003U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `initpara` \\[in\\]: init parameter struct prescaler: prescaler value of the counter clock, 0~65535 alignedmode:
  TIMER_COUNTER_EDGE, TIMER_COUNTER_CENTER_DOWN, TIMER_COUNTER_CENTER_UP, TIMER_COUNTER_CENTER_BOTH counterdirection:
  TIMER_COUNTER_UP, TIMER_COUNTER_DOWN period: counter auto reload value, 0~0xFFFF(TIMERx(x=0,7,14~16,40~44))
  0~0xFFFFFFFF(TIMERx(x=1~6,22,23,30,31)) 0~0xFFFFFFFFFFFFFFFF(TIMERx(x=50,51)) clockdivision: TIMER_CKDIV_DIV1,
  TIMER_CKDIV_DIV2, TIMER_CKDIV_DIV4(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)) repetitioncounter: counter repetition
  value, 0~0xFF, use TIMER_CREP0 register(TIMERx(x=0,7,14~16,40~44) 0xFF~0xFFFFFFFF, use TIMER_CREP1
  register(TIMERx(x=0,7,14~16,40~44)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1043](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1043)；[gd32h73x_75x_timer.c:216](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L216)。

### `timer_enable`

```c
void timer_enable(uint32_t timer_periph);
```

**说明：** enable a TIMER (API_ID(0x0004U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1045](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1045)；[gd32h73x_75x_timer.c:275](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L275)。

### `timer_disable`

```c
void timer_disable(uint32_t timer_periph);
```

**说明：** disable a TIMER (API_ID(0x0005U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1047](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1047)；[gd32h73x_75x_timer.c:286](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L286)。

### `timer_auto_reload_shadow_enable`

```c
void timer_auto_reload_shadow_enable(uint32_t timer_periph);
```

**说明：** enable the auto reload shadow function (API_ID(0x0006U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1049](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1049)；[gd32h73x_75x_timer.c:297](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L297)。

### `timer_auto_reload_shadow_disable`

```c
void timer_auto_reload_shadow_disable(uint32_t timer_periph);
```

**说明：** disable the auto reload shadow function (API_ID(0x0007U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1051](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1051)；[gd32h73x_75x_timer.c:308](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L308)。

### `timer_update_event_enable`

```c
void timer_update_event_enable(uint32_t timer_periph);
```

**说明：** enable the update event (API_ID(0x0008U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1053](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1053)；[gd32h73x_75x_timer.c:319](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L319)。

### `timer_update_event_disable`

```c
void timer_update_event_disable(uint32_t timer_periph);
```

**说明：** disable the update event (API_ID(0x0009U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1055](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1055)；[gd32h73x_75x_timer.c:330](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L330)。

### `timer_counter_alignment`

```c
void timer_counter_alignment(uint32_t timer_periph, uint16_t aligned);
```

**说明：** set TIMER counter alignment mode (API_ID(0x000AU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `aligned` \\[in\\]: center-aligned mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_COUNTER_EDGE: edge-aligned mode
  - 取值/补充：TIMER_COUNTER_CENTER_DOWN: center-aligned and counting down assert mode
  - 取值/补充：TIMER_COUNTER_CENTER_UP: center-aligned and counting up assert mode
  - 取值/补充：TIMER_COUNTER_CENTER_BOTH: center-aligned and counting up/down assert mode
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1057](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1057)；[gd32h73x_75x_timer.c:347](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L347)。

### `timer_counter_up_direction`

```c
void timer_counter_up_direction(uint32_t timer_periph);
```

**说明：** set TIMER counter up direction (API_ID(0x000BU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1059](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1059)；[gd32h73x_75x_timer.c:359](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L359)。

### `timer_counter_down_direction`

```c
void timer_counter_down_direction(uint32_t timer_periph);
```

**说明：** set TIMER counter down direction (API_ID(0x000CU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1061](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1061)；[gd32h73x_75x_timer.c:370](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L370)。

### `timer_prescaler_config`

```c
void timer_prescaler_config(uint32_t timer_periph, uint16_t prescaler, uint32_t pscreload);
```

**说明：** configure TIMER prescaler (API_ID(0x000DU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `prescaler` \\[in\\]: prescaler value, 0~0xFFFF
- `pscreload` \\[in\\]: prescaler reload mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_PSC_RELOAD_NOW: the prescaler is loaded right now
  - 取值/补充：TIMER_PSC_RELOAD_UPDATE: the prescaler is loaded at the next update event
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1064](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1064)；[gd32h73x_75x_timer.c:386](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L386)。

### `timer_repetition_value_config`

```c
void timer_repetition_value_config(uint32_t timer_periph, uint16_t ccsel, uint32_t repetition);
```

**说明：** configure TIMER repetition register value (API_ID(0x000EU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `ccsel` \\[in\\]: repetition register selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CREP0_ENABLE: The update event rate is depended to TIMERx_CREP0 register
  - 取值/补充：TIMER_CREP1_ENABLE: The update event rate is depended to TIMERx_CREP1 register
- `repetition` \\[in\\]: the counter repetition value, 0~0xFF, use TIMER_CREP0 register, 0~0xFFFFFFFF, use TIMER_CREP1 register
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1066](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1066)；[gd32h73x_75x_timer.c:407](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L407)。

### `timer_runtime_repetition_value_read`

```c
uint32_t timer_runtime_repetition_value_read(uint32_t timer_periph);
```

**说明：** read TIMER runtime repetition register value (API_ID(0x000FU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
**返回值：**
- counter repetition value in TIMER_CREP1 register, 0~0xFFFFFFFF

定义位置：[gd32h73x_75x_timer.h:1068](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1068)；[gd32h73x_75x_timer.c:426](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L426)。

### `timer_autoreload_value_config`

```c
void timer_autoreload_value_config(uint32_t timer_periph, uint64_t autoreload);
```

**说明：** configure TIMER autoreload register value (API_ID(0x0010U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `autoreload` \\[in\\]: the counter auto-reload value, 0~0xFFFF, TIMERx(x=0,2,3,7,14~16,30,31,40~44) 0~0xFFFFFFFF,
  TIMERx(x=1,4,5,6,22,23) 0~0xFFFFFFFFFFFFFFFF, TIMERx(x=50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1070](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1070)；[gd32h73x_75x_timer.c:440](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L440)。

### `timer_autoreload_value_read`

```c
uint64_t timer_autoreload_value_read(uint32_t timer_periph);
```

**说明：** get TIMER autoreload register value (API_ID(0x0011U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- counter auto reload register value, 0~0xFFFF, TIMERx(x=0,2,3,7,14~16,30,31,40~44) 0~0xFFFFFFFF,
  TIMERx(x=1,4,5,6,22,23) 0~0xFFFFFFFFFFFFFFFF, TIMERx(x=50,51)

定义位置：[gd32h73x_75x_timer.h:1072](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1072)；[gd32h73x_75x_timer.c:460](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L460)。

### `timer_counter_value_config`

```c
void timer_counter_value_config(uint32_t timer_periph, uint64_t counter);
```

**说明：** configure TIMER counter register value (API_ID(0x0012U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `counter` \\[in\\]: the counter value, 0~0xFFFF, TIMERx(x=0,2,3,7,14~16,30,31,40~44) 0~0xFFFFFFFF,
  TIMERx(x=1,4,5,6,22,23) 0~0xFFFFFFFFFFFFFFFF, TIMERx(x=50,51)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1074](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1074)；[gd32h73x_75x_timer.c:483](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L483)。

### `timer_counter_read`

```c
uint64_t timer_counter_read(uint32_t timer_periph);
```

**说明：** read TIMER counter value (API_ID(0x0013U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- counter value: 0~0xFFFF, TIMERx(x=0,2,3,7,14~16,30,31,40~44) 0~0xFFFFFFFF, TIMERx(x=1,4,5,6,22,23) 0~0xFFFFFFFFFFFFFFFF, TIMERx(x=50,51)

定义位置：[gd32h73x_75x_timer.h:1076](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1076)；[gd32h73x_75x_timer.c:509](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L509)。

### `timer_prescaler_read`

```c
uint16_t timer_prescaler_read(uint32_t timer_periph);
```

**说明：** read TIMER prescaler value (API_ID(0x0014U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- prescaler register value, 0~0xFFFF

定义位置：[gd32h73x_75x_timer.h:1078](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1078)；[gd32h73x_75x_timer.c:537](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L537)。

### `timer_single_pulse_mode_config`

```c
void timer_single_pulse_mode_config(uint32_t timer_periph, uint32_t spmode);
```

**说明：** configure TIMER single pulse mode (API_ID(0x0015U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `spmode` \\[in\\]: single pulse mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_SP_MODE_SINGLE: single pulse mode
  - 取值/补充：TIMER_SP_MODE_REPETITIVE: repetitive pulse mode
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1080](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1080)；[gd32h73x_75x_timer.c:554](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L554)。

### `timer_delayable_single_pulse_mode_config`

```c
void timer_delayable_single_pulse_mode_config(uint32_t timer_periph, uint16_t channel, uint32_t dspmode, uint16_t cnt_dir);
```

**说明：** configure timer delayable single pulse mode (API_ID(0x0016U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `dspmode` \\[in\\]: delayable SPM mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OC_MODE_DSPM0: delayable SPM mode 0
  - 取值/补充：TIMER_OC_MODE_DSPM1: delayable SPM mode 1
- `cnt_dir` \\[in\\]: counter direction selection only one parameter can be selected which is shown as below:
  TIMER_COUNTER_UP: count up TIMER_COUNTER_DOWN: count down
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1082](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1082)；[gd32h73x_75x_timer.c:589](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L589)。

### `timer_update_source_config`

```c
void timer_update_source_config(uint32_t timer_periph, uint32_t update);
```

**说明：** configure TIMER update source (API_ID(0x0017U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `update` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_UPDATE_SRC_GLOBAL: update generate by setting of UPG bit or the counter overflow/underflow, or the slave mode controller trigger
  - 取值/补充：TIMER_UPDATE_SRC_REGULAR: update generate only by counter overflow/underflow
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1084](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1084)；[gd32h73x_75x_timer.c:693](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L693)。

### `timer_dma_enable`

```c
void timer_dma_enable(uint32_t timer_periph, uint32_t dma);
```

**说明：** enable the TIMER DMA (API_ID(0x0018U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `dma` \\[in\\]: specify which DMA to enable one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_DMA_UPD:  update DMA request, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_DMA_CH0D: channel 0 DMA request, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMA_CH1D: channel 1 DMA request, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMA_CH2D: channel 2 DMA request, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMA_CH3D: channel 3 DMA request, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMA_CMTD: channel commutation DMA request, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMA_TRGD: trigger DMA request, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMA_MCH0D: multi mode channel 0 DMA request, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMA_MCH1D: multi mode channel 1 DMA request, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMA_MCH2D: multi mode channel 2 DMA request, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMA_MCH3D: multi mode channel 3 DMA request, TIMERx(x=0,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1088](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1088)；[gd32h73x_75x_timer.c:723](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L723)。

### `timer_dma_disable`

```c
void timer_dma_disable(uint32_t timer_periph, uint32_t dma);
```

**说明：** disable the TIMER DMA (API_ID(0x0019U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `dma` \\[in\\]: specify which DMA to enable one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_DMA_UPD:  update DMA request, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_DMA_CH0D: channel 0 DMA request, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMA_CH1D: channel 1 DMA request, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMA_CH2D: channel 2 DMA request, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMA_CH3D: channel 3 DMA request, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMA_CMTD: channel commutation DMA request, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMA_TRGD: trigger DMA request, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMA_MCH0D: multi mode channel 0 DMA request, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMA_MCH1D: multi mode channel 1 DMA request, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMA_MCH2D: multi mode channel 2 DMA request, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMA_MCH3D: multi mode channel 3 DMA request, TIMERx(x=0,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1090](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1090)；[gd32h73x_75x_timer.c:747](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L747)。

### `timer_channel_dma_request_source_select`

```c
void timer_channel_dma_request_source_select(uint32_t timer_periph, uint32_t dma_request);
```

**说明：** channel DMA request source selection (API_ID(0x001AU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `dma_request` \\[in\\]: channel DMA request source selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_DMAREQUEST_CHANNELEVENT: DMA request of channel n is sent when channel n event occurs
  - 取值/补充：TIMER_DMAREQUEST_UPDATEEVENT: DMA request of channel n is sent when update event occurs
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1092](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1092)；[gd32h73x_75x_timer.c:762](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L762)。

### `timer_dma_transfer_config`

```c
void timer_dma_transfer_config(uint32_t timer_periph, uint32_t dma_baseaddr, uint32_t dma_lenth);
```

**说明：** configure the TIMER DMA transfer (API_ID(0x001BU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `dma_baseaddr` \\[in\\]: DMA access base address only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_DMACFG_DMATA_CTL0: DMA transfer address is TIMER_CTL0, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CTL1: DMA transfer address is TIMER_CTL1, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_SMCFG: DMA transfer address is TIMER_SMCFG, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_DMAINTEN: DMA transfer address is TIMER_DMAINTEN, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_INTF: DMA transfer address is TIMER_INTF, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_SWEVG: DMA transfer address is TIMER_SWEVG, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CHCTL0: DMA transfer address is TIMER_CHCTL0, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CHCTL1: DMA transfer address is TIMER_CHCTL1, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CHCTL2: DMA transfer address is TIMER_CHCTL2, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CNT: DMA transfer address is TIMER_CNT, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_PSC: DMA transfer address is TIMER_PSC, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CAR: DMA transfer address is TIMER_CAR, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CREP0: DMA transfer address is TIMER_CREP0, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CH0CV: DMA transfer address is TIMER_CH0CV, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_CH1CV: DMA transfer address is TIMER_CH1CV, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CH2CV: DMA transfer address is TIMER_CH2CV, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CH3CV: DMA transfer address is TIMER_CH3CV, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CCHP: DMA transfer address is TIMER_CCHP, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_MCHCTL0: DMA transfer address is TIMER_MCHCTL0, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_MCHCTL1: DMA transfer address is TIMER_MCHCTL1, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_MCHCTL2: DMA transfer address is TIMER_MCHCTL2, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_MCH0CV: DMA transfer address is TIMER_MCH0CV, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_MCH1CV: DMA transfer address is TIMER_MCH1CV, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_MCH2CV: DMA transfer address is TIMER_MCH2CV, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_MCH3CV: DMA transfer address is TIMER_MCH3CV, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_CH0COMV_ADD: DMA transfer address is TIMER_CH0COMV_ADD, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CH1COMV_ADD: DMA transfer address is TIMER_CH1COMV_ADD, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CH2COMV_ADD: DMA transfer address is TIMER_CH2COMV_ADD, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CH3COMV_ADD: DMA transfer address is TIMER_CH3COMV_ADD, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CTL2: DMA transfer address is TIMER_CTL2, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_FCCHP0: DMA transfer address is TIMER_FCCHP0, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_FCCHP1: DMA transfer address is TIMER_FCCHP1, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_FCCHP2: DMA transfer address is TIMER_FCCHP2, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_FCCHP3: DMA transfer address is TIMER_FCCHP3, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_AFCTL0: DMA transfer address is TIMER_AFCTL0, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_DMACFG_DMATA_AFCTL1: DMA transfer address is TIMER_AFCTL1, TIMERx(x=0,7)
  - 取值/补充：TIMER_DMACFG_DMATA_WDGPER: DMA transfer address is TIMER_WDGPER, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_DMACFG_DMATA_CREP1: DMA transfer address is TIMER_CREP1, TIMERx(x=0,7,14~16,40~44)
- `dma_lenth` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_DMACFG_DMATC_xTRANSFER(x=1~38): DMA transfer x time
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1094](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1094)；[gd32h73x_75x_timer.c:822](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L822)。

### `timer_event_software_generate`

```c
void timer_event_software_generate(uint32_t timer_periph, uint32_t event);
```

**说明：** software generate events (API_ID(0x001CU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `event` \\[in\\]: the timer software event generation sources one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_EVENT_SRC_UPG: update event generation, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_EVENT_SRC_CH0G: channel 0 capture or compare event generation, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_EVENT_SRC_CH1G: channel 1 capture or compare event generation, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_EVENT_SRC_CH2G: channel 2 capture or compare event generation, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_EVENT_SRC_CH3G: channel 3 capture or compare event generation, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_EVENT_SRC_CMTG: channel commutation event generation, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_EVENT_SRC_TRGG: trigger event generation, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_EVENT_SRC_BRK0G: BREAK0 event generation, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_EVENT_SRC_BRK1G: BREAK1 event generation, TIMERx(x=0,7)
  - 取值/补充：TIMER_EVENT_SRC_MCH0G: multi mode channel 0 capture or compare event generation, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_EVENT_SRC_MCH1G: multi mode channel 1 capture or compare event generation, TIMERx(x=0,7)
  - 取值/补充：TIMER_EVENT_SRC_MCH2G: multi mode channel 2 capture or compare event generation, TIMERx(x=0,7)
  - 取值/补充：TIMER_EVENT_SRC_MCH3G: multi mode channel 3 capture or compare event generation, TIMERx(x=0,7)
  - 取值/补充：TIMER_EVENT_SRC_CH0COMADDG: channel 0 additional compare event generation, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_EVENT_SRC_CH1COMADDG: channel 1 additional compare event generation, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_EVENT_SRC_CH2COMADDG: channel 2 additional compare event generation, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_EVENT_SRC_CH3COMADDG: channel 3 additional compare event generation, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1096](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1096)；[gd32h73x_75x_timer.c:853](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L853)。

### `timer_break_struct_para_init`

```c
void timer_break_struct_para_init(timer_break_parameter_struct *breakpara);
```

**说明：** initialize TIMER break parameter struct with a default value (API_ID(0x001DU))
**参数：**
- `breakpara` \\[in\\]: TIMER break parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1100](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1100)；[gd32h73x_75x_timer.c:864](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L864)。

### `timer_break_config`

```c
void timer_break_config(uint32_t timer_periph, timer_break_parameter_struct *breakpara);
```

**说明：** configure TIMER break function (API_ID(0x001EU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `breakpara` \\[in\\]: TIMER break parameter struct runoffstate: TIMER_ROS_STATE_ENABLE, TIMER_ROS_STATE_DISABLE
  ideloffstate: TIMER_IOS_STATE_ENABLE, TIMER_IOS_STATE_DISABLE deadtime: 0~255 outputautostate: TIMER_OUTAUTO_ENABLE,
  TIMER_OUTAUTO_DISABLE protectmode: TIMER_CCHP_PROT_OFF, TIMER_CCHP_PROT_0, TIMER_CCHP_PROT_1, TIMER_CCHP_PROT_2
  break0state: TIMER_BREAK0_ENABLE, TIMER_BREAK0_DISABLE break0filter: 0~15 break0polarity: TIMER_BREAK0_POLARITY_LOW,
  TIMER_BREAK0_POLARITY_HIGH break0lock: TIMER_BREAK0_LK_ENABLE, TIMER_BREAK0_LK_DISABLE break0release:
  TIMER_BREAK0_RELEASE, TIMER_BREAK0_UNRELEASE break1state: TIMER_BREAK1_ENABLE, TIMER_BREAK1_DISABLE break1filter: 0~15
  break1polarity: TIMER_BREAK1_POLARITY_LOW, TIMER_BREAK1_POLARITY_HIGH break1lock: TIMER_BREAK1_LK_ENABLE,
  TIMER_BREAK1_LK_DISABLE break1release: TIMER_BREAK1_RELEASE, TIMER_BREAK1_UNRELEASE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1102](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1102)；[gd32h73x_75x_timer.c:913](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L913)。

### `timer_break_enable`

```c
void timer_break_enable(uint32_t timer_periph, uint16_t break_num);
```

**说明：** enable TIMER break function (API_ID(0x001FU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `break_num` \\[in\\]: TIMER BREAKx only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BREAK0: BREAK0 input signals, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BREAK1: BREAK1 input signals, TIMERx(x=0,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1104](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1104)；[gd32h73x_75x_timer.c:965](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L965)。

### `timer_break_disable`

```c
void timer_break_disable(uint32_t timer_periph, uint16_t break_num);
```

**说明：** disable TIMER break function (API_ID(0x0020U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `break_num` \\[in\\]: TIMER BREAKx only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BREAK0: BREAK0 input signals, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BREAK1: BREAK1 input signals, TIMERx(x=0,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1106](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1106)；[gd32h73x_75x_timer.c:985](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L985)。

### `timer_automatic_output_enable`

```c
void timer_automatic_output_enable(uint32_t timer_periph);
```

**说明：** enable TIMER output automatic function (API_ID(0x0021U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1108](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1108)；[gd32h73x_75x_timer.c:1001](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1001)。

### `timer_automatic_output_disable`

```c
void timer_automatic_output_disable(uint32_t timer_periph);
```

**说明：** disable TIMER output automatic function (API_ID(0x0022U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1110](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1110)；[gd32h73x_75x_timer.c:1012](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1012)。

### `timer_primary_output_config`

```c
void timer_primary_output_config(uint32_t timer_periph, ControlStatus newvalue);
```

**说明：** configure TIMER primary output function (API_ID(0x0023U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1112](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1112)；[gd32h73x_75x_timer.c:1024](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1024)。

### `timer_channel_control_shadow_config`

```c
void timer_channel_control_shadow_config(uint32_t timer_periph, ControlStatus newvalue);
```

**说明：** configure channel commutation control shadow register (API_ID(0x0024U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1114](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1114)；[gd32h73x_75x_timer.c:1040](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1040)。

### `timer_channel_control_shadow_update_config`

```c
void timer_channel_control_shadow_update_config(uint32_t timer_periph, uint32_t ccuctl);
```

**说明：** configure TIMER channel control shadow register update control (API_ID(0x0025U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `ccuctl` \\[in\\]: channel control shadow register update control only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_UPDATECTL_CCU: the shadow registers update by when CMTG bit is set
  - 取值/补充：TIMER_UPDATECTL_CCUTRI: the shadow registers update by when CMTG bit is set or an rising edge of TRGI occurs
  - 取值/补充：TIMER_UPDATECTL_CCUOVER: the shadow registers update by when the overflow event occurs
  - 取值/补充：TIMER_UPDATECTL_CCUUNDER: the shadow registers update by when the underflow event occurs
  - 取值/补充：TIMER_UPDATECTL_CCUOVERUNDER: the shadow registers update by when the overflow or underflow event occurs
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1116](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1116)；[gd32h73x_75x_timer.c:1062](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1062)。

### `timer_channel_output_struct_para_init`

```c
void timer_channel_output_struct_para_init(timer_oc_parameter_struct *ocpara);
```

**说明：** initialize TIMER channel output parameter struct with a default value (API_ID(0x0026U))
**参数：**
- `ocpara` \\[in\\]: TIMER channel n output parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1120](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1120)；[gd32h73x_75x_timer.c:1074](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1074)。

### `timer_channel_output_config`

```c
void timer_channel_output_config(uint32_t timer_periph, uint16_t channel, timer_oc_parameter_struct *ocpara);
```

**说明：** configure TIMER channel output function (API_ID(0x0027U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `ocpara` \\[in\\]: TIMER channel output parameter struct outputstate: TIMER_CCX_ENABLE, TIMER_CCX_DISABLE
  outputnstate: TIMER_CCXN_ENABLE, TIMER_CCXN_DISABLE ocpolarity: TIMER_OC_POLARITY_HIGH, TIMER_OC_POLARITY_LOW
  ocnpolarity: TIMER_OCN_POLARITY_HIGH, TIMER_OCN_POLARITY_LOW ocidlestate: TIMER_OC_IDLE_STATE_LOW,
  TIMER_OC_IDLE_STATE_HIGH ocnidlestate: TIMER_OCN_IDLE_STATE_LOW, TIMER_OCN_IDLE_STATE_HIGH
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1122](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1122)；[gd32h73x_75x_timer.c:1111](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1111)。

### `timer_channel_output_mode_config`

```c
void timer_channel_output_mode_config(uint32_t timer_periph, uint16_t channel, uint32_t ocmode);
```

**说明：** configure TIMER channel output compare mode (API_ID(0x0028U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `ocmode` \\[in\\]: channel output compare mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OC_MODE_TIMING: timing mode
  - 取值/补充：TIMER_OC_MODE_ACTIVE: active mode
  - 取值/补充：TIMER_OC_MODE_INACTIVE: inactive mode
  - 取值/补充：TIMER_OC_MODE_TOGGLE: toggle mode
  - 取值/补充：TIMER_OC_MODE_LOW: force low mode
  - 取值/补充：TIMER_OC_MODE_HIGH: force high mode
  - 取值/补充：TIMER_OC_MODE_PWM0: PWM mode 0
  - 取值/补充：TIMER_OC_MODE_PWM1: PWM mode 1
  - 取值/补充：TIMER_OC_MODE_DSPM0: delayable SPM mode 0
  - 取值/补充：TIMER_OC_MODE_DSPM1: delayable SPM mode 1
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1124](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1124)；[gd32h73x_75x_timer.c:1293](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1293)。

### `timer_channel_output_pulse_value_config`

```c
void timer_channel_output_pulse_value_config(uint32_t timer_periph, uint16_t channel, uint32_t pulse);
```

**说明：** configure TIMER channel output pulse value (API_ID(0x0029U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `pulse` \\[in\\]: channel output pulse value
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1126](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1126)；[gd32h73x_75x_timer.c:1358](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1358)。

### `timer_channel_output_shadow_config`

```c
void timer_channel_output_shadow_config(uint32_t timer_periph, uint16_t channel, uint16_t ocshadow);
```

**说明：** configure TIMER channel output shadow function (API_ID(0x002AU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `ocshadow` \\[in\\]: channel output compare shadow only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OC_SHADOW_ENABLE: channel output compare shadow enable
  - 取值/补充：TIMER_OC_SHADOW_DISABLE: channel output compare shadow disable
  - 取值/补充：TIMER_OMC_SHADOW_ENABLE: multi mode channel output compare shadow enable
  - 取值/补充：TIMER_OMC_SHADOW_DISABLE: multi mode channel output compare shadow disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1128](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1128)；[gd32h73x_75x_timer.c:1420](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1420)。

### `timer_channel_output_clear_config`

```c
void timer_channel_output_clear_config(uint32_t timer_periph, uint16_t channel, uint16_t occlear);
```

**说明：** configure TIMER channel output clear function (API_ID(0x002BU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `occlear` \\[in\\]: channel output clear function only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OC_CLEAR_ENABLE: channel output clear function enable
  - 取值/补充：TIMER_OC_CLEAR_DISABLE: channel output clear function disable
  - 取值/补充：TIMER_OMC_CLEAR_ENABLE: multi mode channel output clear function enable
  - 取值/补充：TIMER_OMC_CLEAR_DISABLE: multi mode channel output clear function disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1130](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1130)；[gd32h73x_75x_timer.c:1490](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1490)。

### `timer_channel_output_polarity_config`

```c
void timer_channel_output_polarity_config(uint32_t timer_periph, uint16_t channel, uint16_t ocpolarity);
```

**说明：** configure TIMER channel output polarity (API_ID(0x002CU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `ocpolarity` \\[in\\]: channel output polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OC_POLARITY_HIGH: channel output polarity is high
  - 取值/补充：TIMER_OC_POLARITY_LOW: channel output polarity is low
  - 取值/补充：TIMER_OMC_POLARITY_HIGH: multi mode channel output polarity is high
  - 取值/补充：TIMER_OMC_POLARITY_LOW: multi mode channel output polarity is low
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1132](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1132)；[gd32h73x_75x_timer.c:1560](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1560)。

### `timer_channel_complementary_output_polarity_config`

```c
void timer_channel_complementary_output_polarity_config(uint32_t timer_periph, uint16_t channel, uint16_t ocnpolarity);
```

**说明：** configure TIMER channel complementary output polarity (API_ID(0x002DU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `ocnpolarity` \\[in\\]: channel complementary output polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OCN_POLARITY_HIGH: channel complementary output polarity is high
  - 取值/补充：TIMER_OCN_POLARITY_LOW: channel complementary output polarity is low
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1134](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1134)；[gd32h73x_75x_timer.c:1624](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1624)。

### `timer_channel_output_state_config`

```c
void timer_channel_output_state_config(uint32_t timer_periph, uint16_t channel, uint32_t state);
```

**说明：** configure TIMER channel enable state (API_ID(0x002EU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `state` \\[in\\]: TIMER channel enable state only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CCX_ENABLE: channel enable
  - 取值/补充：TIMER_CCX_DISABLE: channel disable
  - 取值/补充：TIMER_MCCX_ENABLE: multi mode channel enable
  - 取值/补充：TIMER_MCCX_DISABLE: multi mode channel disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1136](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1136)；[gd32h73x_75x_timer.c:1674](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1674)。

### `timer_channel_complementary_output_state_config`

```c
void timer_channel_complementary_output_state_config(uint32_t timer_periph, uint16_t channel, uint16_t ocnstate);
```

**说明：** configure TIMER channel complementary output enable state (API_ID(0x002FU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0,7,14,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0,7))
- `ocnstate` \\[in\\]: TIMER channel complementary output enable state only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CCXN_ENABLE: channel complementary enable
  - 取值/补充：TIMER_CCXN_DISABLE: channel complementary disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1138](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1138)；[gd32h73x_75x_timer.c:1738](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1738)。

### `timer_channel_input_struct_para_init`

```c
void timer_channel_input_struct_para_init(timer_ic_parameter_struct *icpara);
```

**说明：** initialize TIMER channel input parameter struct with a default value (API_ID(0x0030U))
**参数：**
- `icpara` \\[in\\]: TIMER channel input parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1142](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1142)；[gd32h73x_75x_timer.c:1772](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1772)。

### `timer_input_capture_config`

```c
void timer_input_capture_config(uint32_t timer_periph, uint16_t channel, timer_ic_parameter_struct *icpara);
```

**说明：** configure TIMER input capture parameter (API_ID(0x0031U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `icpara` \\[in\\]: TIMER channel input parameter struct icpolarity: TIMER_IC_POLARITY_RISING,
  TIMER_IC_POLARITY_FALLING, TIMER_IC_POLARITY_BOTH_EDGE icselection: TIMER_IC_SELECTION_DIRECTTI,
  TIMER_IC_SELECTION_INDIRECTTI, TIMER_IC_SELECTION_ITS, TIMER_IC_SELECTION_PAIR icprescaler: TIMER_IC_PSC_DIV1,
  TIMER_IC_PSC_DIV2, TIMER_IC_PSC_DIV4, TIMER_IC_PSC_DIV8 icfilter: 0~15
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1144](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1144)；[gd32h73x_75x_timer.c:1809](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L1809)。

### `timer_channel_input_capture_prescaler_config`

```c
void timer_channel_input_capture_prescaler_config(uint32_t timer_periph, uint16_t channel, uint16_t prescaler);
```

**说明：** configure TIMER channel input capture prescaler value (API_ID(0x0032U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `prescaler` \\[in\\]: channel input capture prescaler value only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_IC_PSC_DIV1: no prescaler
  - 取值/补充：TIMER_IC_PSC_DIV2: divided by 2
  - 取值/补充：TIMER_IC_PSC_DIV4: divided by 4
  - 取值/补充：TIMER_IC_PSC_DIV8: divided by 8
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1146](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1146)；[gd32h73x_75x_timer.c:2096](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2096)。

### `timer_channel_capture_value_register_read`

```c
uint32_t timer_channel_capture_value_register_read(uint32_t timer_periph, uint16_t channel);
```

**说明：** read TIMER channel capture compare register value (API_ID(0x0033U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
**返回值：**
- channel capture compare register value, 0~0xFFFFFFFF

定义位置：[gd32h73x_75x_timer.h:1148](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1148)；[gd32h73x_75x_timer.c:2160](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2160)。

### `timer_input_pwm_capture_config`

```c
void timer_input_pwm_capture_config(uint32_t timer_periph, uint16_t channel, timer_ic_parameter_struct *icpwm);
```

**说明：** configure TIMER input pwm capture function (API_ID(0x0034U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0
  - 取值/补充：TIMER_CH_1: TIMER channel 1
- `icpwm` \\[in\\]: TIMER channel input pwm parameter struct icpolarity: TIMER_IC_POLARITY_RISING,
  TIMER_IC_POLARITY_FALLING icselection: TIMER_IC_SELECTION_DIRECTTI, TIMER_IC_SELECTION_INDIRECTTI icprescaler:
  TIMER_IC_PSC_DIV1, TIMER_IC_PSC_DIV2, TIMER_IC_PSC_DIV4, TIMER_IC_PSC_DIV8 icfilter: 0~15
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1150](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1150)；[gd32h73x_75x_timer.c:2218](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2218)。

### `timer_hall_mode_config`

```c
void timer_hall_mode_config(uint32_t timer_periph, uint32_t hallmode);
```

**说明：** configure TIMER hall sensor mode (API_ID(0x0035U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `hallmode` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_HALLINTERFACE_ENABLE: TIMER hall sensor mode enable
  - 取值/补充：TIMER_HALLINTERFACE_DISABLE: TIMER hall sensor mode disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1152](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1152)；[gd32h73x_75x_timer.c:2332](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2332)。

### `timer_multi_mode_channel_output_parameter_struct_init`

```c
void timer_multi_mode_channel_output_parameter_struct_init(timer_omc_parameter_struct *omcpara);
```

**说明：** initialize TIMER multi mode channel output parameter struct (API_ID(0x0036U))
**参数：**
- `omcpara` \\[in\\]: TIMER multi mode channel output parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1156](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1156)；[gd32h73x_75x_timer.c:2349](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2349)。

### `timer_multi_mode_channel_output_config`

```c
void timer_multi_mode_channel_output_config(uint32_t timer_periph, uint16_t channel, timer_omc_parameter_struct *omcpara);
```

**说明：** configure TIMER multi mode channel output function (API_ID(0x0037U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `omcpara` \\[in\\]: TIMER multi mode channel output parameter struct outputmode: TIMER_MCH_MODE_INDEPENDENTLY,
  TIMER_MCH_MODE_COMPLEMENTARY outputstate: TIMER_MCCX_ENABLE, TIMER_MCCX_DISABLE ocpolarity: TIMER_OMC_POLARITY_HIGH,
  TIMER_OMC_POLARITY_LOW
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1158](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1158)；[gd32h73x_75x_timer.c:2380](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2380)。

### `timer_multi_mode_channel_mode_config`

```c
void timer_multi_mode_channel_mode_config(uint32_t timer_periph, uint32_t channel, uint32_t multi_mode_sel);
```

**说明：** multi mode channel mode select (API_ID(0x0038U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_MCH_0: TIMER multi mode channel 0(TIMERx(x=0,7,14~16,40~44))
  - 取值/补充：TIMER_MCH_1: TIMER multi mode channel 1(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_2: TIMER multi mode channel 2(TIMERx(x=0,7))
  - 取值/补充：TIMER_MCH_3: TIMER multi mode channel 3(TIMERx(x=0,7))
- `multi_mode_sel` \\[in\\]: multi mode channel mode selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_MCH_MODE_INDEPENDENTLY: multi mode channel work in independently mode
  - 取值/补充：TIMER_MCH_MODE_COMPLEMENTARY: multi mode channel work in complementary output mode
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1160](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1160)；[gd32h73x_75x_timer.c:2471](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2471)。

### `timer_input_trigger_source_select`

```c
void timer_input_trigger_source_select(uint32_t timer_periph, uint32_t intrigger);
```

**说明：** select TIMER input trigger source (API_ID(0x0039U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `intrigger` \\[in\\]: input trigger source only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI0: internal trigger 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI1: internal trigger 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI2: internal trigger 2(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI3: internal trigger 3(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI0F_ED: TI0 edge detector(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI0FE0: filtered channel 0 input(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI1FE1: filtered channel 1 input(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ETIFP: filtered external trigger input(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI2FE2: filtered channel 2 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI3FE3: filtered channel 3 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI0FEM0: filtered multi mode channel 0 input(TIMERx(x=0,7,14,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI1FEM1: filtered multi mode channel 1 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI2FEM2: filtered multi mode channel 2 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI3FEM3: filtered multi mode channel 3 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI4: internal trigger 4 for General-L0 timer(TIMERx(x=1,2,22,23,30,31))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI5: internal trigger 5 for General-L0 timer(TIMERx(x=1,22,23,30))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI7: internal trigger 7 for General-L0 timer(TIMERx(x=4))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI9: internal trigger 9 for General-L0 timer(TIMERx(x=22,23))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI10: internal trigger 10 for General-L0 timer(TIMERx(x=22,23))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI11: internal trigger 11 for General-L0 timer(TIMERx(x=22,23))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI12: internal trigger 12(TIMERx(x=0~4,7,23,30,31))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI13: internal trigger 13(TIMERx(x=0~4,7,22,30,31))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI14: internal trigger 14(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1164](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1164)；[gd32h73x_75x_timer.c:2513](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2513)。

### `timer_master_output0_trigger_source_select`

```c
void timer_master_output0_trigger_source_select(uint32_t timer_periph, uint32_t outrigger);
```

**说明：** select TIMER master mode output 0 trigger source (API_ID(0x003AU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14,22,23,30,31,50,51)
- `outrigger` \\[in\\]: trigger output 0 source only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_TRI_OUT0_SRC_RESET: the UPG bit as trigger output 0(TIMERx(x=0~7,14,22,23,30,31,50,51))
  - 取值/补充：TIMER_TRI_OUT0_SRC_ENABLE: the counter enable signal as trigger output 0(TIMERx(x=0~7,14,22,23,30,31,50,51))
  - 取值/补充：TIMER_TRI_OUT0_SRC_UPDATE: update event as trigger output 0(TIMERx(x=0~7,14,22,23,30,31,50,51))
  - 取值/补充：TIMER_TRI_OUT0_SRC_CH0: a capture or a compare match occurred in channel 0 as trigger output 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_TRI_OUT0_SRC_O0CPRE: O0CPRE as trigger output 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_TRI_OUT0_SRC_O1CPRE: O1CPRE as trigger output 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_TRI_OUT0_SRC_O2CPRE: O2CPRE as trigger output 0(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_TRI_OUT0_SRC_O3CPRE: O3CPRE as trigger output 0(TIMERx(x=0~4,7,22,23,30,31))
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1166](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1166)；[gd32h73x_75x_timer.c:2637](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2637)。

### `timer_master_output1_trigger_source_select`

```c
void timer_master_output1_trigger_source_select(uint32_t timer_periph, uint32_t outrigger);
```

**说明：** select TIMER master mode output 1 trigger source (API_ID(0x003BU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7)
- `outrigger` \\[in\\]: trigger output 1 source only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_TRI_OUT1_SRC_RESET: the UPG bit as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_ENABLE: the counter enable signal TIMER_CTL0_CEN as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_UPDATE: update event as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_CH0: a capture or a compare match occurred in channel 0 as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_O0CPRE: O0CPRE as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_O1CPRE: O1CPRE as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_O2CPRE: O2CPRE as trigger output 1
  - 取值/补充：TIMER_TRI_OUT1_SRC_O3CPRE: O3CPRE as trigger output 1
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1168](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1168)；[gd32h73x_75x_timer.c:2663](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2663)。

### `timer_slave_mode_select`

```c
void timer_slave_mode_select(uint32_t timer_periph, uint32_t slavemode);
```

**说明：** select TIMER slave mode (API_ID(0x003CU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `slavemode` \\[in\\]: slave mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_SLAVE_MODE_DISABLE: slave mode disable(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_QUAD_DECODER_MODE0: quadrature decoder mode 0(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_QUAD_DECODER_MODE1: quadrature decoder mode 1(x=0~4,7,22,23,30,31)(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_QUAD_DECODER_MODE2: quadrature decoder 2(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_SLAVE_MODE_RESTART: restart mode(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_SLAVE_MODE_PAUSE: pause mode(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_SLAVE_MODE_EVENT: event mode(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_SLAVE_MODE_EXTERNAL0: external clock mode 0(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_SLAVE_MODE_RESTART_EVENT: restart + event mode(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_NONQUAD_DECODER_MODE0: non-quadrature decoder mode 0(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_NONQUAD_DECODER_MODE1: non-quadrature decoder mode 1(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1170](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1170)；[gd32h73x_75x_timer.c:2692](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2692)。

### `timer_master_slave_mode_config`

```c
void timer_master_slave_mode_config(uint32_t timer_periph, uint32_t masterslave);
```

**说明：** configure TIMER master slave mode (API_ID(0x003DU)))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `masterslave` \\[in\\]: master slave mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_MASTER_SLAVE_MODE_ENABLE: master slave mode enable
  - 取值/补充：TIMER_MASTER_SLAVE_MODE_DISABLE: master slave mode disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1172](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1172)；[gd32h73x_75x_timer.c:2842](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2842)。

### `timer_external_trigger_config`

```c
void timer_external_trigger_config(uint32_t timer_periph, uint32_t extprescaler, uint32_t extpolarity, uint32_t extfilter);
```

**说明：** configure TIMER external trigger input (API_ID(0x003EU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `extprescaler` \\[in\\]: external trigger prescaler only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_EXT_TRI_PSC_OFF: no divided
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV2: divided by 2
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV4: divided by 4
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV8: divided by 8
- `extpolarity` \\[in\\]: external trigger polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_ETP_FALLING: active low or falling edge active
  - 取值/补充：TIMER_ETP_RISING: active high or rising edge active
- `extfilter` \\[in\\]: a value between 0 and 15
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1175)；[gd32h73x_75x_timer.c:2870](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2870)。

### `timer_quadrature_decoder_mode_config`

```c
void timer_quadrature_decoder_mode_config(uint32_t timer_periph, uint32_t decomode, uint16_t ic0polarity, uint16_t ic1polarity);
```

**说明：** configure TIMER quadrature decoder mode (API_ID(0x003FU))(0x003FU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `decomode` \\[in\\]: quadrature decoder mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_QUAD_DECODER_MODE0: counter counts on CI0FE0 edge depending on CI1FE1 level
  - 取值/补充：TIMER_QUAD_DECODER_MODE1: counter counts on CI1FE1 edge depending on CI0FE0 level
  - 取值/补充：TIMER_QUAD_DECODER_MODE2: counter counts on both CI0FE0 and CI1FE1 edges depending on the level of the other input
- `ic0polarity` \\[in\\]: input capture polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_IC_POLARITY_RISING: capture rising edge
  - 取值/补充：TIMER_IC_POLARITY_FALLING: capture falling edge
  - 取值/补充：TIMER_IC_POLARITY_BOTH_EDGE: active both edge
- `ic1polarity` \\[in\\]: input capture polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_IC_POLARITY_RISING: capture rising edge
  - 取值/补充：TIMER_IC_POLARITY_FALLING: capture falling edge
  - 取值/补充：TIMER_IC_POLARITY_BOTH_EDGE: active both edge
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1177)；[gd32h73x_75x_timer.c:2898](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2898)。

### `timer_non_quadrature_decoder_mode_config`

```c
void timer_non_quadrature_decoder_mode_config(uint32_t timer_periph, uint32_t decomode, uint16_t ic1polarity);
```

**说明：** configure TIMER non-quadrature decoder mode (API_ID(0x0040U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `decomode` \\[in\\]: non-quadrature decoder mode only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_NONQUAD_DECODER_MODE0: non-quadrature decoder mode 0
  - 取值/补充：TIMER_NONQUAD_DECODER_MODE1: non-quadrature decoder mode 1
- `ic1polarity` \\[in\\]: input capture polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_IC_POLARITY_RISING: capture rising edge
  - 取值/补充：TIMER_IC_POLARITY_FALLING: capture falling edge
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1179](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1179)；[gd32h73x_75x_timer.c:2926](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2926)。

### `timer_internal_clock_config`

```c
void timer_internal_clock_config(uint32_t timer_periph);
```

**说明：** configure TIMER internal clock mode (API_ID(0x0041U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1181](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1181)；[gd32h73x_75x_timer.c:2945](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2945)。

### `timer_internal_trigger_as_external_clock_config`

```c
void timer_internal_trigger_as_external_clock_config(uint32_t timer_periph, uint32_t intrigger);
```

**说明：** configure TIMER the internal trigger as external clock input (API_ID(0x0042U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `intrigger` \\[in\\]: internal trigger selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI0: internal trigger 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI1: internal trigger 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI2: internal trigger 2(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI3: internal trigger 3(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI4: internal trigger 4 for General-L0 timer(TIMERx(x=1,2,22,23,30,31))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI5: internal trigger 5 for General-L0 timer(TIMERx(x=1,22,23,30))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI7: internal trigger 7 for General-L0 timer(TIMERx(x=4))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI9: internal trigger 9 for General-L0 timer(TIMERx(x=22,23))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI10: internal trigger 10 for General-L0 timer(TIMERx(x=22,23))
  - 取值/补充：TIMER_L0_SMCFG_TRGSEL_ITI11: internal trigger 11 for General-L0 timer(TIMERx(x=22,23))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI12: internal trigger 12(TIMERx(x=0~4,7,23,30,31))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI13: internal trigger 13(TIMERx(x=0~4,7,22,30,31))
  - 取值/补充：TIMER_SMCFG_TRGSEL_ITI14: internal trigger 14(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1183](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1183)；[gd32h73x_75x_timer.c:2971](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L2971)。

### `timer_external_trigger_as_external_clock_config`

```c
void timer_external_trigger_as_external_clock_config(uint32_t timer_periph, uint32_t extrigger, uint16_t extpolarity, uint32_t extfilter);
```

**说明：** configure TIMER the external trigger as external clock input (API_ID(0x0043U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `extrigger` \\[in\\]: external trigger selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI0F_ED: TI0 edge detector(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI0FE0: filtered channel 0 input(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI1FE1: filtered channel 1 input(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI2FE2: filtered channel 2 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_CI3FE3: filtered channel 3 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI0FEM0: filtered multi mode channel 0 input(TIMERx(x=0,7,14,40~44))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI1FEM1: filtered multi mode channel 1 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI2FEM2: filtered multi mode channel 2 input(TIMERx(x=0,7))
  - 取值/补充：TIMER_SMCFG_TRGSEL_MCI3FEM3: filtered multi mode channel 3 input(TIMERx(x=0,7))
- `extpolarity` \\[in\\]: external input capture polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_IC_POLARITY_RISING: active high or rising edge active
  - 取值/补充：TIMER_IC_POLARITY_FALLING: active low or falling edge active
  - 取值/补充：TIMER_IC_POLARITY_BOTH_EDGE: active both edge
- `extfilter` \\[in\\]: a value between 0 and 15
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1185](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1185)；[gd32h73x_75x_timer.c:3002](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3002)。

### `timer_external_clock_mode0_config`

```c
void timer_external_clock_mode0_config(uint32_t timer_periph, uint32_t extprescaler, uint32_t extpolarity, uint32_t extfilter);
```

**说明：** configure TIMER the external clock mode0 (API_ID(0x0044U)
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44)
- `extprescaler` \\[in\\]: external trigger prescaler only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_EXT_TRI_PSC_OFF: no divided
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV2: divided by 2
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV4: divided by 4
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV8: divided by 8
- `extpolarity` \\[in\\]: external input capture polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_ETP_FALLING: active low or falling edge active
  - 取值/补充：TIMER_ETP_RISING: active high or rising edge active
- `extfilter` \\[in\\]: a value between 0 and 15
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1187](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1187)；[gd32h73x_75x_timer.c:3189](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3189)。

### `timer_external_clock_mode1_config`

```c
void timer_external_clock_mode1_config(uint32_t timer_periph, uint32_t extprescaler, uint32_t extpolarity, uint32_t extfilter);
```

**说明：** configure TIMER the external clock mode1 (API_ID(0x0045U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `extprescaler` \\[in\\]: external trigger prescaler only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_EXT_TRI_PSC_OFF: no divided
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV2: divided by 2
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV4: divided by 4
  - 取值/补充：TIMER_EXT_TRI_PSC_DIV8: divided by 8
- `extpolarity` \\[in\\]: external input capture polarity only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_ETP_FALLING: active low or falling edge active
  - 取值/补充：TIMER_ETP_RISING: active high or rising edge active
- `extfilter` \\[in\\]: a value between 0 and 15
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1189](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1189)；[gd32h73x_75x_timer.c:3216](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3216)。

### `timer_external_clock_mode1_disable`

```c
void timer_external_clock_mode1_disable(uint32_t timer_periph);
```

**说明：** disable TIMER the external clock mode1 (API_ID(0x0046U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1191](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1191)；[gd32h73x_75x_timer.c:3229](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3229)。

### `timer_write_chxval_register_config`

```c
void timer_write_chxval_register_config(uint32_t timer_periph, uint16_t ccsel);
```

**说明：** configure TIMER write CHxVAL register selection (API_ID(0x0047U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,14~16,22,23,30,31,40~44)
- `ccsel` \\[in\\]: write CHxVAL register selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CHVSEL_DISABLE: no effect
  - 取值/补充：TIMER_CHVSEL_ENABLE: when write the CHxVAL register, if the write value is same as the CHxVAL value, the write access is ignored
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1195](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1195)；[gd32h73x_75x_timer.c:3244](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3244)。

### `timer_output_value_selection_config`

```c
void timer_output_value_selection_config(uint32_t timer_periph, uint16_t outsel);
```

**说明：** configure TIMER output value selection (API_ID(0x0048U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `outsel` \\[in\\]: output value selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_OUTSEL_DISABLE: no effect
  - 取值/补充：TIMER_OUTSEL_ENABLE: if POEN and IOS is 0, the output disabled
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1197](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1197)；[gd32h73x_75x_timer.c:3265](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3265)。

### `timer_commutation_control_shadow_register_config`

```c
void timer_commutation_control_shadow_register_config(uint32_t timer_periph, uint16_t ccssel);
```

**说明：** configure commutation control shadow register update selection (API_ID(0x0049U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `ccssel` \\[in\\]: commutation control shadow register selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CCUSEL_DISABLE: the shadow registers update when the counter generates an overflow/ underflow event
  - 取值/补充：TIMER_CCUSEL_ENABLE: the shadow registers update when the counter generates an overflow/ underflow event and
    the repetition counter value is zero
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1199](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1199)；[gd32h73x_75x_timer.c:3286](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3286)。

### `timer_output_match_pulse_select`

```c
void timer_output_match_pulse_select(uint32_t timer_periph, uint32_t channel, uint16_t pulsesel);
```

**说明：** configure TIMER output match pulse selection (API_ID(0x004AU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44))
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `pulsesel` \\[in\\]: output match pulse selection only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_PULSE_OUTPUT_NORMAL: channel output normal
  - 取值/补充：TIMER_PULSE_OUTPUT_CNT_UP: pulse output only when counting up
  - 取值/补充：TIMER_PULSE_OUTPUT_CNT_DOWN: pulse output only when counting down
  - 取值/补充：TIMER_PULSE_OUTPUT_CNT_BOTH: pulse output when counting up or down
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1201](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1201)；[gd32h73x_75x_timer.c:3315](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3315)。

### `timer_channel_composite_pwm_mode_config`

```c
void timer_channel_composite_pwm_mode_config(uint32_t timer_periph, uint32_t channel, ControlStatus newvalue);
```

**说明：** configure the TIMER composite PWM mode (API_ID(0x004BU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44))
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none
**注记：**
- !

定义位置：[gd32h73x_75x_timer.h:1205](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1205)；[gd32h73x_75x_timer.c:3360](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3360)。

### `timer_channel_composite_pwm_mode_output_pulse_value_config`

```c
void timer_channel_composite_pwm_mode_output_pulse_value_config(uint32_t timer_periph, uint32_t channel, uint32_t pulse, uint32_t add_pulse);
```

**说明：** configure the TIMER composite PWM mode output pulse value (API_ID(0x004CU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44))
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `pulse` \\[in\\]: channel compare value, 0~0xFFFFFFFF
- `add_pulse` \\[in\\]: channel additional compare value, 0~0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1207](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1207)；[gd32h73x_75x_timer.c:3383](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3383)。

### `timer_channel_additional_compare_value_config`

```c
void timer_channel_additional_compare_value_config(uint32_t timer_periph, uint16_t channel, uint32_t value);
```

**说明：** configure TIMER channel additional compare value (API_ID(0x004DU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44))
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `value` \\[in\\]: channel additional compare value, 0~0xFFFFFFFF
**返回值：**
- none
**注记：**
- !

定义位置：[gd32h73x_75x_timer.h:1209](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1209)；[gd32h73x_75x_timer.c:3424](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3424)。

### `timer_channel_additional_output_shadow_config`

```c
void timer_channel_additional_output_shadow_config(uint32_t timer_periph, uint16_t channel, uint16_t aocshadow);
```

**说明：** configure TIMER channel additional output shadow function (API_ID(0x004EU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14~16,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
- `aocshadow` \\[in\\]: channel additional output compare shadow only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_ADD_SHADOW_ENABLE: channel additional compare output shadow enable
  - 取值/补充：TIMER_ADD_SHADOW_DISABLE: channel additional compare output shadow disable
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1211](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1211)；[gd32h73x_75x_timer.c:3464](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3464)。

### `timer_channel_additional_compare_value_read`

```c
uint32_t timer_channel_additional_compare_value_read(uint32_t timer_periph, uint16_t channel);
```

**说明：** read TIMER channel additional compare value (API_ID(0x004FU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,14,22,23,30,31,40~44))
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_1: TIMER channel 1(TIMERx(x=0~4,7,14,22,23,30,31,40~44))
  - 取值/补充：TIMER_CH_2: TIMER channel 2(TIMERx(x=0~4,7,22,23,30,31))
  - 取值/补充：TIMER_CH_3: TIMER channel 3(TIMERx(x=0~4,7,22,23,30,31))
**返回值：**
- value: channel additional compare value, 0~0xFFFFFFFF

定义位置：[gd32h73x_75x_timer.h:1213](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1213)；[gd32h73x_75x_timer.c:3504](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3504)。

### `timer_break_external_source_config`

```c
void timer_break_external_source_config(uint32_t timer_periph, uint16_t break_num, uint32_t break_src, ControlStatus newvalue);
```

**说明：** configure the TIMER break source (API_ID(0x0050U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `break_num` \\[in\\]: TIMER BREAKx only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BREAK0: BREAK0 input signals, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BREAK1: BREAK1 input signals, TIMERx(x=0,7)
- `break_src` \\[in\\]: break source only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BRKIN0: BRKIN0 alternate function input enable, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BRKIN1: BRKIN1 alternate function input enable, TIMERx(x=0,7)
  - 取值/补充：TIMER_BRKIN2: BRKIN2 alternate function input enable, TIMERx(x=0,7)
  - 取值/补充：TIMER_BRKCMP0: CMP0 input enable, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BRKCMP1: CMP1 input enable, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BRKHPDF: HPDF input enable, TIMERx(x=0,7,14~16,40~44)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1217)；[gd32h73x_75x_timer.c:3549](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3549)。

### `timer_break_external_polarity_config`

```c
void timer_break_external_polarity_config(uint32_t timer_periph, uint16_t break_num, uint32_t break_src, uint16_t bkinpolarity);
```

**说明：** configure TIMER break polarity (API_ID(0x0051U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `break_num` \\[in\\]: TIMER BREAKx only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BREAK0: BREAK0 input signal, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BREAK1: BREAK1 input signal, TIMERx(x=0,7)
- `break_src` \\[in\\]: break source only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BRKIN0: BRKIN0 alternate function input enable, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BRKIN1: BRKIN1 alternate function input enable, TIMERx(x=0,7)
  - 取值/补充：TIMER_BRKIN2: BRKIN2 alternate function input enable, TIMERx(x=0,7)
  - 取值/补充：TIMER_BRKCMP0: CMP0 input enable, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BRKCMP1: CMP1 input enable, TIMERx(x=0,7,14~16,40~44)
- `bkinpolarity` \\[in\\]: break polarity only one parameter can be selected which is shown as below:
  TIMER_BRKIN_POLARITY_LOW: input signal will not be inverted TIMER_BRKIN_POLARITY_HIGH: input signal will be inverted
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1219](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1219)；[gd32h73x_75x_timer.c:3591](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3591)。

### `timer_break_lock_config`

```c
void timer_break_lock_config(uint32_t timer_periph, uint16_t break_num, ControlStatus newvalue);
```

**说明：** configure TIMER break lock function (API_ID(0x0052U)))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `break_num` \\[in\\]: TIMER BREAKx only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BREAK0: enable BREAK0 lock function, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BREAK1: enable BREAK1 lock function, TIMERx(x=0,7)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1221](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1221)；[gd32h73x_75x_timer.c:3659](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3659)。

### `timer_break_lock_release_config`

```c
void timer_break_lock_release_config(uint32_t timer_periph, uint16_t break_num, ControlStatus newvalue);
```

**说明：** release the TIMER break lock function (API_ID(0x0053U))))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7,14~16,40~44)
- `break_num` \\[in\\]: TIMER BREAKx only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_BREAK0: release the BREAK0 lock function, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_BREAK1: release the BREAK1 lock function, TIMERx(x=0,7)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1223](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1223)；[gd32h73x_75x_timer.c:3691](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3691)。

### `timer_channel_break_control_config`

```c
void timer_channel_break_control_config(uint32_t timer_periph, uint32_t channel, ControlStatus newvalue);
```

**说明：** configure the TIMER channel break function (API_ID(0x0054U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0
  - 取值/补充：TIMER_CH_1: TIMER channel 1
  - 取值/补充：TIMER_CH_2: TIMER channel 2
  - 取值/补充：TIMER_CH_3: TIMER channel 3
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1227](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1227)；[gd32h73x_75x_timer.c:3725](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3725)。

### `timer_channel_dead_time_config`

```c
void timer_channel_dead_time_config(uint32_t timer_periph, uint32_t channel, ControlStatus newvalue);
```

**说明：** configure the TIMER channel free dead time function (API_ID(0x0055U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0
  - 取值/补充：TIMER_CH_1: TIMER channel 1
  - 取值/补充：TIMER_CH_2: TIMER channel 2
  - 取值/补充：TIMER_CH_3: TIMER channel 3
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1229](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1229)；[gd32h73x_75x_timer.c:3747](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3747)。

### `timer_free_complementary_struct_para_init`

```c
void timer_free_complementary_struct_para_init(timer_free_complementary_parameter_struct *freecompara);
```

**说明：** initialize TIMER channel free complementary parameter struct with a default value (API_ID(0x0056U))
**参数：**
- `freecompara` \\[in\\]: TIMER channel free complementary parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1231](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1231)；[gd32h73x_75x_timer.c:3762](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3762)。

### `timer_channel_free_complementary_config`

```c
void timer_channel_free_complementary_config(uint32_t timer_periph, uint16_t channel, timer_free_complementary_parameter_struct *fcpara);
```

**说明：** configure channel free complementary protection (API_ID(0x0057U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0,7)
- `channel` \\[in\\]: TIMER channel only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_CH_0: TIMER channel 0
  - 取值/补充：TIMER_CH_1: TIMER channel 1
  - 取值/补充：TIMER_CH_2: TIMER channel 2
  - 取值/补充：TIMER_CH_3: TIMER channel 3
- `fcpara` \\[in\\]: TIMER channel free complementary parameter struct freecomstate: TIMER_FCCHP_STATE_ENABLE,
  TIMER_FCCHP_STATE_DISABLE runoffstate: TIMER_ROS_STATE_ENABLE, TIMER_ROS_STATE_DISABLE ideloffstate:
  TIMER_IOS_STATE_ENABLE, TIMER_IOS_STATE_DISABLE deadtime: 0~255
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1233](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1233)；[gd32h73x_75x_timer.c:3795](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3795)。

### `timer_watchdog_value_config`

```c
void timer_watchdog_value_config(uint32_t timer_periph, uint32_t value);
```

**说明：** configure quadrature decoder signal disconnection detection watchdog value (API_ID(0x0058U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `value` \\[in\\]: watchdog counter period value, 0~0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1237](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1237)；[gd32h73x_75x_timer.c:3845](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3845)。

### `timer_watchdog_value_read`

```c
uint32_t timer_watchdog_value_read(uint32_t timer_periph);
```

**说明：** read quadrature decoder signal disconnection detection watchdog value (API_ID(0x0059U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- watchdog counter period register value, 0~0xFFFFFFFF

定义位置：[gd32h73x_75x_timer.h:1239](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1239)；[gd32h73x_75x_timer.c:3856](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3856)。

### `timer_decoder_disconnection_detection_config`

```c
void timer_decoder_disconnection_detection_config(uint32_t timer_periph, ControlStatus newvalue);
```

**说明：** configure quadrature decoder signal disconnection detection function (API_ID(0x005AU))brief
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1241](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1241)；[gd32h73x_75x_timer.c:3868](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3868)。

### `timer_decoder_jump_detection_config`

```c
void timer_decoder_jump_detection_config(uint32_t timer_periph, ControlStatus newvalue);
```

**说明：** configure quadrature decoder signal jump detection function (API_ID(0x005BU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~4,7,22,23,30,31)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1243](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1243)；[gd32h73x_75x_timer.c:3884](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3884)。

### `timer_upif_backup_config`

```c
void timer_upif_backup_config(uint32_t timer_periph, ControlStatus newvalue);
```

**说明：** configure the UPIF bit backup function (API_ID(0x005CU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1247](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1247)；[gd32h73x_75x_timer.c:3900](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3900)。

### `timer_upifbu_bit_get`

```c
UPIFBUStatus timer_upifbu_bit_get(uint32_t timer_periph);
```

**说明：** get the UPIFBU bit in the TIMERx_CNT register (API_ID(0x005DU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
**返回值：**
- UPIFBUStatus: VALID_SET or VALID_RESET or INVALID \ret        VALID_SET: the UPIFBU is valid and value is 1 \ret
  VALID_RESET: the UPIFBU is valid and value is 0 \ret        INVALID: the UPIFBU is invalid

定义位置：[gd32h73x_75x_timer.h:1249](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1249)；[gd32h73x_75x_timer.c:3918](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3918)。

### `timer_flag_get`

```c
FlagStatus timer_flag_get(uint32_t timer_periph, uint32_t flag);
```

**说明：** get TIMER flags (API_ID(0x005EU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `flag` \\[in\\]: the TIMER flags only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_FLAG_UP: update flag, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_FLAG_CH0: channel 0 capture or compare flag, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH1: channel 1 capture or compare flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH2: channel 2 capture or compare flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH3: channel 3 capture or compare flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CMT: channel commutation flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_TRG: trigger flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_BRK0: BREAK0 flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_BRK1: BREAK1 flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_CH0O: channel 0 overcapture flag, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH1O: channel 1 overcapture flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH2O: channel 2 overcapture flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH3O: channel 3 overcapture flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_SYSB: system source break flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_DECJ: quadrature decoder signal jump flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_DECDIS: quadrature decoder signal disconnection flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_MCH0: multi mode channel 0 capture or compare flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_MCH1: multi mode channel 1 capture or compare flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH2: multi mode channel 2 capture or compare flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH3: multi mode channel 3 capture or compare flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH0O: multi mode channel 0 overcapture flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_MCH1O: multi mode channel 1 overcapture flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH2O: multi mode channel 2 overcapture flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH3O: multi mode channel 3 overcapture flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_CH0COMADD: channel 0 additional compare flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH1COMADD: channel 1 additional compare flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH2COMADD: channel 2 additional compare flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH3COMADD: channel 3 additional compare flag, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_timer.h:1253](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1253)；[gd32h73x_75x_timer.c:3977](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L3977)。

### `timer_flag_clear`

```c
void timer_flag_clear(uint32_t timer_periph, uint32_t flag);
```

**说明：** clear TIMER flags (API_ID(0x005FU))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `flag` \\[in\\]: the TIMER flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_FLAG_UP: update flag, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_FLAG_CH0: channel 0 capture or compare flag, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH1: channel 1 capture or compare flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH2: channel 2 capture or compare flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH3: channel 3 capture or compare flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CMT: channel commutation flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_TRG: trigger flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_BRK0: BREAK0 flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_BRK1: BREAK1 flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_CH0O: channel 0 overcapture flag, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH1O: channel 1 overcapture flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_FLAG_CH2O: channel 2 overcapture flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH3O: channel 3 overcapture flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_SYSB: system source break flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_DECJ: quadrature decoder signal jump flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_DECDIS: quadrature decoder signal disconnection flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_MCH0: multi mode channel 0 capture or compare flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_MCH1: multi mode channel 1 capture or compare flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH2: multi mode channel 2 capture or compare flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH3: multi mode channel 3 capture or compare flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH0O: multi mode channel 0 overcapture flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_FLAG_MCH1O: multi mode channel 1 overcapture flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH2O: multi mode channel 2 overcapture flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_MCH3O: multi mode channel 3 overcapture flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_FLAG_CH0COMADD: channel 0 additional compare flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH1COMADD: channel 1 additional compare flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH2COMADD: channel 2 additional compare flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_FLAG_CH3COMADD: channel 3 additional compare flag, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1255](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1255)；[gd32h73x_75x_timer.c:4024](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L4024)。

### `timer_interrupt_enable`

```c
void timer_interrupt_enable(uint32_t timer_periph, uint32_t interrupt);
```

**说明：** enable the TIMER interrupt (API_ID(0x0060U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `interrupt` \\[in\\]: timer interrupt source one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_INT_UP: update interrupt, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_INT_CH0: channel 0 capture or compare interrupt, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH1: channel 1 capture or compareinterrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH2: channel 2 capture or compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_CH3: channel 3 capture or compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_CMT: channel commutation interrupt, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_TRG: trigger interrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_BRK: break interrupt, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_DECJ: quadrature decoder signal jump interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_DECDIS: quadrature decoder signal disconnection interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_MCH0: multi mode channel 0 capture or compare interrupt, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_MCH1: multi mode channel 1 capture or compare interrupt, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_MCH2: multi mode channel 2 capture or compare interrupt, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_MCH3: multi mode channel 3 capture or compare interrupt, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_CH0COMADD: channel 0 additional compare interrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH1COMADD: channel 1 additional compare interrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH2COMADD: channel 2 additional compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_CH3COMADD: channel 3 additional compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1257](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1257)；[gd32h73x_75x_timer.c:4055](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L4055)。

### `timer_interrupt_disable`

```c
void timer_interrupt_disable(uint32_t timer_periph, uint32_t interrupt);
```

**说明：** disable the TIMER interrupt (API_ID(0x0061U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `interrupt` \\[in\\]: timer interrupt source one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_INT_UP: update interrupt, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_INT_CH0: channel 0 capture or compare interrupt, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH1: channel 1 capture or compareinterrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH2: channel 2 capture or compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_CH3: channel 3 capture or compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_CMT: channel commutation interrupt, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_TRG: trigger interrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_BRK: break interrupt, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_DECJ: quadrature decoder signal jump interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_DECDIS: quadrature decoder signal disconnection interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_MCH0: multi mode channel 0 capture or compare interrupt, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_MCH1: multi mode channel 1 capture or compare interrupt, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_MCH2: multi mode channel 2 capture or compare interrupt, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_MCH3: multi mode channel 3 capture or compare interrupt, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_CH0COMADD: channel 0 additional compare interrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH1COMADD: channel 1 additional compare interrupt, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_CH2COMADD: channel 2 additional compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_CH3COMADD: channel 3 additional compare interrupt, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1259](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1259)；[gd32h73x_75x_timer.c:4086](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L4086)。

### `timer_interrupt_flag_get`

```c
FlagStatus timer_interrupt_flag_get(uint32_t timer_periph, uint32_t int_flag);
```

**说明：** get timer interrupt flags (API_ID(0x0062U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `int_flag` \\[in\\]: the timer interrupt flags only one parameter can be selected which is shown as below:
  - 取值/补充：TIMER_INT_FLAG_UP: update interrupt flag, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_INT_FLAG_CH0: channel 0 capture or compare interrupt flag, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_FLAG_CH1: channel 1 capture or compare interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_FLAG_CH2: channel 2 capture or compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH3: channel 3 capture or compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CMT: channel commutation interrupt flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_FLAG_TRG: trigger interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_FLAG_BRK0: BREAK0 interrupt flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_FLAG_BRK1: BREAK1 interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_SYSB: system source break interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_DECJ: quadrature decoder signal jump interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_DECDIS: quadrature decoder signal disconnection interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_MCH0: multi mode channel 0 capture or compare interrupt flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_FLAG_MCH1: multi mode channel 1 capture or compare interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_MCH2: multi mode channel 2 capture or compare interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_MCH3: multi mode channel 3 capture or compare interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_CH0COMADD: channel 0 additional compare interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH1COMADD: channel 1 additional compare interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH2COMADD: channel 2 additional compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH3COMADD: channel 3 additional compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_timer.h:1261](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1261)；[gd32h73x_75x_timer.c:4119](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L4119)。

### `timer_interrupt_flag_clear`

```c
void timer_interrupt_flag_clear(uint32_t timer_periph, uint32_t int_flag);
```

**说明：** clear TIMER interrupt flags (API_ID(0x0063U))
**参数：**
- `timer_periph` \\[in\\]: TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
- `int_flag` \\[in\\]: the timer interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TIMER_INT_FLAG_UP: update interrupt flag, TIMERx(x=0~7,14~16,22,23,30,31,40~44,50,51)
  - 取值/补充：TIMER_INT_FLAG_CH0: channel 0 capture or compare interrupt flag, TIMERx(x=0~4,7,14~16,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_FLAG_CH1: channel 1 capture or compare interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_FLAG_CH2: channel 2 capture or compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH3: channel 3 capture or compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CMT: channel commutation interrupt flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_FLAG_TRG: trigger interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31,40~44)
  - 取值/补充：TIMER_INT_FLAG_BRK0: BREAK0 interrupt flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_FLAG_BRK1: BREAK1 interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_SYSB: system source break interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_DECJ: quadrature decoder signal jump interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_DECDIS: quadrature decoder signal disconnection interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_MCH0: multi mode channel 0 capture or compare interrupt flag, TIMERx(x=0,7,14~16,40~44)
  - 取值/补充：TIMER_INT_FLAG_MCH1: multi mode channel 1 capture or compare interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_MCH2: multi mode channel 2 capture or compare interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_MCH3: multi mode channel 3 capture or compare interrupt flag, TIMERx(x=0,7)
  - 取值/补充：TIMER_INT_FLAG_CH0COMADD: channel 0 additional compare interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH1COMADD: channel 1 additional compare interrupt flag, TIMERx(x=0~4,7,14,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH2COMADD: channel 2 additional compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
  - 取值/补充：TIMER_INT_FLAG_CH3COMADD: channel 3 additional compare interrupt flag, TIMERx(x=0~4,7,22,23,30,31)
**返回值：**
- none

定义位置：[gd32h73x_75x_timer.h:1263](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1263)；[gd32h73x_75x_timer.c:4167](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_timer.c#L4167)。

## 宏、寄存器与常量

共 701 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `TIMER0` | `(TIMER_BASE + 0x00010000U)` | TIMER0 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L42) |
| `TIMER1` | `(TIMER_BASE + 0x00000000U)` | TIMER1 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L43) |
| `TIMER2` | `(TIMER_BASE + 0x00000400U)` | TIMER2 base address | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L44) |
| `TIMER3` | `(TIMER_BASE + 0x00000800U)` | TIMER3 base address | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L45) |
| `TIMER4` | `(TIMER_BASE + 0x00000C00U)` | TIMER4 base address | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L46) |
| `TIMER5` | `(TIMER_BASE + 0x00001000U)` | TIMER5 base address | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L47) |
| `TIMER6` | `(TIMER_BASE + 0x00001400U)` | TIMER6 base address | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L48) |
| `TIMER7` | `(TIMER_BASE + 0x00010400U)` | TIMER7 base address | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L49) |
| `TIMER14` | `(TIMER_BASE + 0x00014000U)` | TIMER14 base address | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L50) |
| `TIMER15` | `(TIMER_BASE + 0x00014400U)` | TIMER15 base address | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L51) |
| `TIMER16` | `(TIMER_BASE + 0x00014800U)` | TIMER16 base address | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L52) |
| `TIMER22` | `(TIMER_BASE + 0x0000E000U)` | TIMER22 base address | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L53) |
| `TIMER23` | `(TIMER_BASE + 0x0000E400U)` | TIMER23 base address | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L54) |
| `TIMER30` | `(TIMER_BASE + 0x0000E800U)` | TIMER30 base address | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L55) |
| `TIMER31` | `(TIMER_BASE + 0x0000EC00U)` | TIMER31 base address | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L56) |
| `TIMER40` | `(TIMER_BASE + 0x0001D000U)` | TIMER40 base address | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L57) |
| `TIMER41` | `(TIMER_BASE + 0x0001D400U)` | TIMER41 base address | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L58) |
| `TIMER42` | `(TIMER_BASE + 0x0001D800U)` | TIMER42 base address | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L59) |
| `TIMER43` | `(TIMER_BASE + 0x0001DC00U)` | TIMER43 base address | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L60) |
| `TIMER44` | `(TIMER_BASE + 0x0001F000U)` | TIMER44 base address | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L61) |
| `TIMER50` | `(TIMER_BASE + 0x0000F000U)` | TIMER50 base address | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L62) |
| `TIMER51` | `(TIMER_BASE + 0x0000F400U)` | TIMER51 base address | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L63) |
| `TIMER_CTL0(timerx)` | `REG32((timerx) + 0x00000000U)` | TIMER control register 0 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L66) |
| `TIMER_CTL1(timerx)` | `REG32((timerx) + 0x00000004U)` | TIMER control register 1 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L67) |
| `TIMER_SMCFG(timerx)` | `REG32((timerx) + 0x00000008U)` | TIMER slave mode configuration register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L68) |
| `TIMER_DMAINTEN(timerx)` | `REG32((timerx) + 0x0000000CU)` | TIMER DMA and interrupt enable register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L69) |
| `TIMER_INTF(timerx)` | `REG32((timerx) + 0x00000010U)` | TIMER interrupt flag register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L70) |
| `TIMER_SWEVG(timerx)` | `REG32((timerx) + 0x00000014U)` | TIMER software event generation register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L71) |
| `TIMER_CHCTL0(timerx)` | `REG32((timerx) + 0x00000018U)` | TIMER channel control register 0 | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L72) |
| `TIMER_CHCTL1(timerx)` | `REG32((timerx) + 0x0000001CU)` | TIMER channel control register 1 | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L73) |
| `TIMER_CHCTL2(timerx)` | `REG32((timerx) + 0x00000020U)` | TIMER channel control register 2 | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L74) |
| `TIMER_CNT(timerx)` | `REG32((timerx) + 0x00000024U)` | TIMER counter register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L75) |
| `TIMER_CNTL(timerx)` | `REG32((timerx) + 0x00000024U)` | TIMER counter low register (only for TIMERx, x=50,51) | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L76) |
| `TIMER_PSC(timerx)` | `REG32((timerx) + 0x00000028U)` | TIMER prescaler register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L77) |
| `TIMER_CAR(timerx)` | `REG32((timerx) + 0x0000002CU)` | TIMER counter auto reload register | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L78) |
| `TIMER_CARL(timerx)` | `REG32((timerx) + 0x0000002CU)` | TIMER counter auto reload low register (only for TIMERx, x=50,51) | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L79) |
| `TIMER_CREP0(timerx)` | `REG32((timerx) + 0x00000030U)` | TIMER counter repetition register 0 | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L80) |
| `TIMER_CH0CV(timerx)` | `REG32((timerx) + 0x00000034U)` | TIMER channel 0 capture or compare value register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L81) |
| `TIMER_CH1CV(timerx)` | `REG32((timerx) + 0x00000038U)` | TIMER channel 1 capture or compare value register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L82) |
| `TIMER_CH2CV(timerx)` | `REG32((timerx) + 0x0000003CU)` | TIMER channel 2 capture or compare value register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L83) |
| `TIMER_CH3CV(timerx)` | `REG32((timerx) + 0x00000040U)` | TIMER channel 3 capture or compare value register | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L84) |
| `TIMER_CCHP(timerx)` | `REG32((timerx) + 0x00000044U)` | TIMER channel complementary protection register | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L85) |
| `TIMER_MCHCTL0(timerx)` | `REG32((timerx) + 0x00000048U)` | TIMER multi mode channel control register 0 | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L86) |
| `TIMER_MCHCTL1(timerx)` | `REG32((timerx) + 0x0000004CU)` | TIMER multi mode channel control register 1 | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L87) |
| `TIMER_MCHCTL2(timerx)` | `REG32((timerx) + 0x00000050U)` | TIMER multi mode channel control register 2 | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L88) |
| `TIMER_MCH0CV(timerx)` | `REG32((timerx) + 0x00000054U)` | TIMER multi mode channel 0 capture or compare value register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L89) |
| `TIMER_MCH1CV(timerx)` | `REG32((timerx) + 0x00000058U)` | TIMER multi mode channel 1 capture or compare value register | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L90) |
| `TIMER_MCH2CV(timerx)` | `REG32((timerx) + 0x0000005CU)` | TIMER multi mode channel 2 capture or compare value register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L91) |
| `TIMER_MCH3CV(timerx)` | `REG32((timerx) + 0x00000060U)` | TIMER multi mode channel 3 capture or compare value register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L92) |
| `TIMER_CH0COMV_ADD(timerx)` | `REG32((timerx) + 0x00000064U)` | TIMER channel 0 additional compare value register | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L93) |
| `TIMER_CH1COMV_ADD(timerx)` | `REG32((timerx) + 0x00000068U)` | TIMER channel 1 additional compare value register | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L94) |
| `TIMER_CH2COMV_ADD(timerx)` | `REG32((timerx) + 0x0000006CU)` | TIMER channel 2 additional compare value register | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L95) |
| `TIMER_CH3COMV_ADD(timerx)` | `REG32((timerx) + 0x00000070U)` | TIMER channel 3 additional compare value register | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L96) |
| `TIMER_CTL2(timerx)` | `REG32((timerx) + 0x00000074U)` | TIMER control register 2 | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L97) |
| `TIMER_FCCHP0(timerx)` | `REG32((timerx) + 0x0000007CU)` | TIMER free complementary channel protection register 0 | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L98) |
| `TIMER_FCCHP1(timerx)` | `REG32((timerx) + 0x00000080U)` | TIMER free complementary channel protection register 1 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L99) |
| `TIMER_FCCHP2(timerx)` | `REG32((timerx) + 0x00000084U)` | TIMER free complementary channel protection register 2 | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L100) |
| `TIMER_FCCHP3(timerx)` | `REG32((timerx) + 0x00000088U)` | TIMER free complementary channel protection register 3 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L101) |
| `TIMER_AFCTL0(timerx)` | `REG32((timerx) + 0x0000008CU)` | TIMER alternate function control register 0 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L102) |
| `TIMER_AFCTL1(timerx)` | `REG32((timerx) + 0x00000090U)` | TIMER alternate function control register 1 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L103) |
| `TIMER_WDGPER(timerx)` | `REG32((timerx) + 0x00000094U)` | TIMER watchdog counter period register | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L104) |
| `TIMER_CREP1(timerx)` | `REG32((timerx) + 0x00000098U)` | TIMER counter repetition register 1 | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L105) |
| `TIMER_CNTH(timerx)` | `REG32((timerx) + 0x000000D0U)` | TIMER counter high register (only for TIMERx, x=50,51) | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L106) |
| `TIMER_CARH(timerx)` | `REG32((timerx) + 0x000000D4U)` | TIMER counter auto reload high register (only for TIMERx, x=50,51) | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L107) |
| `TIMER_DMACFG(timerx)` | `REG32((timerx) + 0x000000E0U)` | TIMER DMA configuration register | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L108) |
| `TIMER_DMATB(timerx)` | `REG32((timerx) + 0x000000E4U)` | TIMER DMA transfer buffer register | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L109) |
| `TIMER_CFG(timerx)` | `REG32((timerx) + 0x000000FCU)` | TIMER configuration register | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L110) |
| `TIMER_CTL0_CEN` | `BIT(0)` | TIMER counter enable | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L114) |
| `TIMER_CTL0_UPDIS` | `BIT(1)` | update disable | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L115) |
| `TIMER_CTL0_UPS` | `BIT(2)` | update source | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L116) |
| `TIMER_CTL0_SPM` | `BIT(3)` | single pulse mode | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L117) |
| `TIMER_CTL0_DIR` | `BIT(4)` | timer counter direction | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L118) |
| `TIMER_CTL0_CAM` | `BITS(5,6)` | counter aligned mode selection | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L119) |
| `TIMER_CTL0_ARSE` | `BIT(7)` | auto-reload shadow enable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L120) |
| `TIMER_CTL0_CKDIV` | `BITS(8,9)` | clock division | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L121) |
| `TIMER_CTL0_UPIFBUEN` | `BIT(11)` | UPIF bit backup enable | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L122) |
| `TIMER_CTL1_CCSE` | `BIT(0)` | commutation control shadow enable | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L125) |
| `TIMER_CTL1_CCUC` | `(BIT(2) \| BITS(30,31))` | commutation control shadow register update control | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L126) |
| `TIMER_CTL1_DMAS` | `BIT(3)` | DMA request source selection | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L127) |
| `TIMER_CTL1_MMC0` | `BITS(4,6)` | master mode control 0 | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L128) |
| `TIMER_CTL1_TI0S` | `BIT(7)` | channel 0 trigger input selection(hall mode selection) | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L129) |
| `TIMER_CTL1_ISO0` | `BIT(8)` | idle state of channel 0 output | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L130) |
| `TIMER_CTL1_ISO0N` | `BIT(9)` | idle state of channel 0 complementary output | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L131) |
| `TIMER_CTL1_ISO1` | `BIT(10)` | idle state of channel 1 output | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L132) |
| `TIMER_CTL1_ISO1N` | `BIT(11)` | idle state of channel 1 complementary output | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L133) |
| `TIMER_CTL1_ISO2` | `BIT(12)` | idle state of channel 2 output | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L134) |
| `TIMER_CTL1_ISO2N` | `BIT(13)` | idle state of channel 2 complementary output | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L135) |
| `TIMER_CTL1_ISO3` | `BIT(14)` | idle state of channel 3 output | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L136) |
| `TIMER_CTL1_ISO3N` | `BIT(15)` | idle state of channel 3 complementary output | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L137) |
| `TIMER_CTL1_MMC1` | `BITS(20,22)` | master mode control 1 | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L138) |
| `TIMER_SMCFG_MSM` | `BIT(7)` | master-slave mode | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L141) |
| `TIMER_SMCFG_ETFC` | `BITS(8,11)` | external trigger filter control | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L142) |
| `TIMER_SMCFG_ETPSC` | `BITS(12,13)` | external trigger prescaler | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L143) |
| `TIMER_SMCFG_SMC1` | `BIT(14)` | part of SMC for enable external clock mode 1 | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L144) |
| `TIMER_SMCFG_ETP` | `BIT(15)` | external trigger polarity | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L145) |
| `TIMER_DMAINTEN_UPIE` | `BIT(0)` | update interrupt enable | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L148) |
| `TIMER_DMAINTEN_CH0IE` | `BIT(1)` | channel 0 capture or compare interrupt enable | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L149) |
| `TIMER_DMAINTEN_CH1IE` | `BIT(2)` | channel 1 capture or compare interrupt enable | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L150) |
| `TIMER_DMAINTEN_CH2IE` | `BIT(3)` | channel 2 capture or compare interrupt enable | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L151) |
| `TIMER_DMAINTEN_CH3IE` | `BIT(4)` | channel 3 capture or compare interrupt enable | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L152) |
| `TIMER_DMAINTEN_CMTIE` | `BIT(5)` | commutation interrupt request enable | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L153) |
| `TIMER_DMAINTEN_TRGIE` | `BIT(6)` | trigger interrupt enable | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L154) |
| `TIMER_DMAINTEN_BRKIE` | `BIT(7)` | break interrupt enable | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L155) |
| `TIMER_DMAINTEN_UPDEN` | `BIT(8)` | update DMA request enable | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L156) |
| `TIMER_DMAINTEN_CH0DEN` | `BIT(9)` | channel 0 capture or compare DMA request enable | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L157) |
| `TIMER_DMAINTEN_CH1DEN` | `BIT(10)` | channel 1 capture or compare DMA request enable | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L158) |
| `TIMER_DMAINTEN_CH2DEN` | `BIT(11)` | channel 2 capture or compare DMA request enable | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L159) |
| `TIMER_DMAINTEN_CH3DEN` | `BIT(12)` | channel 3 capture or compare DMA request enable | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L160) |
| `TIMER_DMAINTEN_CMTDEN` | `BIT(13)` | commutation DMA request enable | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L161) |
| `TIMER_DMAINTEN_TRGDEN` | `BIT(14)` | trigger DMA request enable | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L162) |
| `TIMER_DMAINTEN_DECJIE` | `BIT(16)` | quadrature decoder signal jump (the two signals jump at the same time) interrupt enable | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L163) |
| `TIMER_DMAINTEN_DECDISIE` | `BIT(17)` | quadrature decoder signal disconnection interrupt enable | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L164) |
| `TIMER_DMAINTEN_MCH0IE` | `BIT(20)` | multi mode channel 0 capture or compare interrupt enable | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L165) |
| `TIMER_DMAINTEN_MCH1IE` | `BIT(21)` | multi mode channel 1 capture or compare interrupt enable | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L166) |
| `TIMER_DMAINTEN_MCH2IE` | `BIT(22)` | multi mode channel 2 capture or compare interrupt enable | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L167) |
| `TIMER_DMAINTEN_MCH3IE` | `BIT(23)` | multi mode channel 3 capture or compare interrupt enable | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L168) |
| `TIMER_DMAINTEN_MCH0DEN` | `BIT(24)` | multi mode channel 0 capture or compare DMA request enable | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L169) |
| `TIMER_DMAINTEN_MCH1DEN` | `BIT(25)` | multi mode channel 1 capture or compare DMA request enable | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L170) |
| `TIMER_DMAINTEN_MCH2DEN` | `BIT(26)` | multi mode channel 2 capture or compare DMA request enable | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L171) |
| `TIMER_DMAINTEN_MCH3DEN` | `BIT(27)` | multi mode channel 3 capture or compare DMA request enable | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L172) |
| `TIMER_DMAINTEN_CH0COMADDIE` | `BIT(28)` | channel 0 additional compare interrupt enable | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L173) |
| `TIMER_DMAINTEN_CH1COMADDIE` | `BIT(29)` | channel 1 additional compare interrupt enable | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L174) |
| `TIMER_DMAINTEN_CH2COMADDIE` | `BIT(30)` | channel 2 additional compare interrupt enable | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L175) |
| `TIMER_DMAINTEN_CH3COMADDIE` | `BIT(31)` | channel 3 additional compare interrupt enable | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L176) |
| `TIMER_INTF_UPIF` | `BIT(0)` | update interrupt flag | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L179) |
| `TIMER_INTF_CH0IF` | `BIT(1)` | channel 0 capture or compare interrupt flag | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L180) |
| `TIMER_INTF_CH1IF` | `BIT(2)` | channel 1 capture or compare interrupt flag | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L181) |
| `TIMER_INTF_CH2IF` | `BIT(3)` | channel 2 capture or compare interrupt flag | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L182) |
| `TIMER_INTF_CH3IF` | `BIT(4)` | channel 3 capture or compare interrupt flag | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L183) |
| `TIMER_INTF_CMTIF` | `BIT(5)` | channel commutation interrupt flag | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L184) |
| `TIMER_INTF_TRGIF` | `BIT(6)` | trigger interrupt flag | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L185) |
| `TIMER_INTF_BRK0IF` | `BIT(7)` | BREAK0 interrupt flag | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L186) |
| `TIMER_INTF_BRK1IF` | `BIT(8)` | BREAK1 interrupt flag | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L187) |
| `TIMER_INTF_CH0OF` | `BIT(9)` | channel 0 over capture flag | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L188) |
| `TIMER_INTF_CH1OF` | `BIT(10)` | channel 1 over capture flag | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L189) |
| `TIMER_INTF_CH2OF` | `BIT(11)` | channel 2 over capture flag | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L190) |
| `TIMER_INTF_CH3OF` | `BIT(12)` | channel 3 over capture flag | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L191) |
| `TIMER_INTF_SYSBIF` | `BIT(13)` | system source break interrupt flag | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L192) |
| `TIMER_INTF_DECJIF` | `BIT(16)` | quadrature decoder signal jump (the two signals jump at the same time) interrupt flag | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L193) |
| `TIMER_INTF_DECDISIF` | `BIT(17)` | quadrature decoder signal disconnection interrupt flag | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L194) |
| `TIMER_INTF_MCH0IF` | `BIT(20)` | multi mode channel 0 capture or compare interrupt flag | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L195) |
| `TIMER_INTF_MCH1IF` | `BIT(21)` | multi mode channel 1 capture or compare interrupt flag | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L196) |
| `TIMER_INTF_MCH2IF` | `BIT(22)` | multi mode channel 2 capture or compare interrupt flag | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L197) |
| `TIMER_INTF_MCH3IF` | `BIT(23)` | multi mode channel 3 capture or compare interrupt flag | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L198) |
| `TIMER_INTF_MCH0OF` | `BIT(24)` | multi mode channel 0 over capture flag | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L199) |
| `TIMER_INTF_MCH1OF` | `BIT(25)` | multi mode channel 1 over capture flag | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L200) |
| `TIMER_INTF_MCH2OF` | `BIT(26)` | multi mode channel 2 over capture flag | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L201) |
| `TIMER_INTF_MCH3OF` | `BIT(27)` | multi mode channel 3 over capture flag | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L202) |
| `TIMER_INTF_CH0COMADDIF` | `BIT(28)` | channel 0 additional compare interrupt flag | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L203) |
| `TIMER_INTF_CH1COMADDIF` | `BIT(29)` | channel 1 additional compare interrupt flag | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L204) |
| `TIMER_INTF_CH2COMADDIF` | `BIT(30)` | channel 2 additional compare interrupt flag | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L205) |
| `TIMER_INTF_CH3COMADDIF` | `BIT(31)` | channel 3 additional compare interrupt flag | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L206) |
| `TIMER_SWEVG_UPG` | `BIT(0)` | update event generate | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L209) |
| `TIMER_SWEVG_CH0G` | `BIT(1)` | channel 0 capture or compare event generation | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L210) |
| `TIMER_SWEVG_CH1G` | `BIT(2)` | channel 1 capture or compare event generation | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L211) |
| `TIMER_SWEVG_CH2G` | `BIT(3)` | channel 2 capture or compare event generation | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L212) |
| `TIMER_SWEVG_CH3G` | `BIT(4)` | channel 3 capture or compare event generation | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L213) |
| `TIMER_SWEVG_CMTG` | `BIT(5)` | channel commutation event generation | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L214) |
| `TIMER_SWEVG_TRGG` | `BIT(6)` | trigger event generation | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L215) |
| `TIMER_SWEVG_BRK0G` | `BIT(7)` | BREAK0 event generation | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L216) |
| `TIMER_SWEVG_BRK1G` | `BIT(8)` | BREAK1 event generation | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L217) |
| `TIMER_SWEVG_MCH0G` | `BIT(20)` | multi mode channel 0 capture or compare event generation | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L218) |
| `TIMER_SWEVG_MCH1G` | `BIT(21)` | multi mode channel 1 capture or compare event generation | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L219) |
| `TIMER_SWEVG_MCH2G` | `BIT(22)` | multi mode channel 2 capture or compare event generation | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L220) |
| `TIMER_SWEVG_MCH3G` | `BIT(23)` | multi mode channel 3 capture or compare event generation | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L221) |
| `TIMER_SWEVG_CH0COMADDG` | `BIT(28)` | channel 0 additional compare event generation | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L222) |
| `TIMER_SWEVG_CH1COMADDG` | `BIT(29)` | channel 1 additional compare event generation | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L223) |
| `TIMER_SWEVG_CH2COMADDG` | `BIT(30)` | channel 2 additional compare event generation | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L224) |
| `TIMER_SWEVG_CH3COMADDG` | `BIT(31)` | channel 3 additional compare event generation | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L225) |
| `TIMER_CHCTL0_CH0MS` | `(BITS(0,1) \| BIT(30))` | channel 0 mode selection | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L229) |
| `TIMER_CHCTL0_CH0COMSEN` | `BIT(3)` | channel 0 output compare shadow enable | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L230) |
| `TIMER_CHCTL0_CH0COMCTL` | `(BITS(4,6) \| BIT(16))` | channel 0 output compare control | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L231) |
| `TIMER_CHCTL0_CH0COMCEN` | `BIT(7)` | channel 0 output compare clear enable | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L232) |
| `TIMER_CHCTL0_CH1MS` | `(BITS(8,9) \| BIT(31))` | channel 1 mode selection | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L233) |
| `TIMER_CHCTL0_CH1COMSEN` | `BIT(11)` | channel 1 output compare shadow enable | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L234) |
| `TIMER_CHCTL0_CH1COMCTL` | `(BITS(12,14) \| BIT(24))` | channel 1 output compare control | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L235) |
| `TIMER_CHCTL0_CH1COMCEN` | `BIT(15)` | channel 1 output compare clear enable | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L236) |
| `TIMER_CHCTL0_CH0COMADDSEN` | `BIT(28)` | channel 0 additional compare output shadow enable | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L237) |
| `TIMER_CHCTL0_CH1COMADDSEN` | `BIT(29)` | channel 1 additional compare output shadow enable | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L238) |
| `TIMER_CHCTL0_CH0CAPPSC` | `BITS(2,3)` | channel 0 input capture prescaler | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L240) |
| `TIMER_CHCTL0_CH0CAPFLT` | `BITS(4,7)` | channel 0 input capture filter control | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L241) |
| `TIMER_CHCTL0_CH1CAPPSC` | `BITS(10,11)` | channel 1 input capture prescaler | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L242) |
| `TIMER_CHCTL0_CH1CAPFLT` | `BITS(12,15)` | channel 1 input capture filter control | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L243) |
| `TIMER_CHCTL1_CH2MS` | `(BITS(0,1) \| BIT(30))` | channel 2 mode selection | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L247) |
| `TIMER_CHCTL1_CH2COMSEN` | `BIT(3)` | channel 2 output compare shadow enable | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L248) |
| `TIMER_CHCTL1_CH2COMCTL` | `(BITS(4,6) \| BIT(16))` | channel 2 output compare control | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L249) |
| `TIMER_CHCTL1_CH2COMCEN` | `BIT(7)` | channel 2 output compare clear enable | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L250) |
| `TIMER_CHCTL1_CH3MS` | `(BITS(8,9) \| BIT(31))` | channel 3 mode selection | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L251) |
| `TIMER_CHCTL1_CH3COMSEN` | `BIT(11)` | channel 3 output compare shadow enable | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L252) |
| `TIMER_CHCTL1_CH3COMCTL` | `(BITS(12,14) \| BIT(24))` | channel 3 output compare control | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L253) |
| `TIMER_CHCTL1_CH3COMCEN` | `BIT(15)` | channel 3 output compare clear enable | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L254) |
| `TIMER_CHCTL1_CH2COMADDSEN` | `BIT(28)` | channel 2 additional compare output shadow enable | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L255) |
| `TIMER_CHCTL1_CH3COMADDSEN` | `BIT(29)` | channel 3 additional compare output shadow enable | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L256) |
| `TIMER_CHCTL1_CH2CAPPSC` | `BITS(2,3)` | channel 2 input capture prescaler | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L258) |
| `TIMER_CHCTL1_CH2CAPFLT` | `BITS(4,7)` | channel 2 input capture filter control | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L259) |
| `TIMER_CHCTL1_CH3CAPPSC` | `BITS(10,11)` | channel 3 input capture prescaler | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L260) |
| `TIMER_CHCTL1_CH3CAPFLT` | `BITS(12,15)` | channel 3 input capture filter control | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L261) |
| `TIMER_CHCTL2_CH0EN` | `BIT(0)` | channel 0 capture or compare function enable | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L264) |
| `TIMER_CHCTL2_CH0P` | `BIT(1)` | channel 0 capture or compare function polarity | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L265) |
| `TIMER_CHCTL2_CH0NEN` | `BIT(2)` | channel 0 complementary output enable | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L266) |
| `TIMER_CHCTL2_CH0NP` | `BIT(3)` | channel 0 complementary output polarity | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L267) |
| `TIMER_CHCTL2_CH1EN` | `BIT(4)` | channel 1 capture or compare function enable | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L268) |
| `TIMER_CHCTL2_CH1P` | `BIT(5)` | channel 1 capture or compare function polarity | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L269) |
| `TIMER_CHCTL2_CH1NEN` | `BIT(6)` | channel 1 complementary output enable | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L270) |
| `TIMER_CHCTL2_CH1NP` | `BIT(7)` | channel 1 complementary output polarity | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L271) |
| `TIMER_CHCTL2_CH2EN` | `BIT(8)` | channel 2 capture or compare function enable | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L272) |
| `TIMER_CHCTL2_CH2P` | `BIT(9)` | channel 2 capture or compare function polarity | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L273) |
| `TIMER_CHCTL2_CH2NEN` | `BIT(10)` | channel 2 complementary output enable | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L274) |
| `TIMER_CHCTL2_CH2NP` | `BIT(11)` | channel 2 complementary output polarity | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L275) |
| `TIMER_CHCTL2_CH3EN` | `BIT(12)` | channel 3 capture or compare function enable | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L276) |
| `TIMER_CHCTL2_CH3P` | `BIT(13)` | channel 3 capture or compare function polarity | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L277) |
| `TIMER_CHCTL2_CH3NEN` | `BIT(14)` | channel 3 complementary output enable | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L278) |
| `TIMER_CHCTL2_CH3NP` | `BIT(15)` | channel 3 complementary output polarity | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L279) |
| `TIMER_CHCTL2_MCH0EN` | `BIT(2)` | multi mode channel 0 capture or compare function enable | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L281) |
| `TIMER_CHCTL2_MCH0P` | `BIT(3)` | multi mode channel 0 complementary output polarity | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L282) |
| `TIMER_CHCTL2_MCH1EN` | `BIT(6)` | multi mode channel 1 capture or compare function enable | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L283) |
| `TIMER_CHCTL2_MCH1P` | `BIT(7)` | multi mode channel 1 complementary output polarity | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L284) |
| `TIMER_CHCTL2_MCH2EN` | `BIT(10)` | multi mode channel 2 capture or compare function enable | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L285) |
| `TIMER_CHCTL2_MCH2P` | `BIT(11)` | multi mode channel 2 complementary output polarity | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L286) |
| `TIMER_CHCTL2_MCH3EN` | `BIT(14)` | multi mode channel 3 capture or compare function enable | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L287) |
| `TIMER_CHCTL2_MCH3P` | `BIT(15)` | multi mode channel 3 complementary output polarity | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L288) |
| `TIMER_CNT_UPIFBU` | `BIT(31)` | UPIF bit backup | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L291) |
| `TIMER_CNT_CNT` | `BITS(0,15)` | 16 bit timer counter | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L292) |
| `TIMER_PSC_PSC` | `BITS(0,15)` | prescaler value of the counter clock | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L295) |
| `TIMER_CAR_CARL` | `BITS(0,15)` | 16 bit counter auto reload value | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L298) |
| `TIMER_CREP0_CREP0` | `BITS(0,7)` | counter repetition value 0 | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L301) |
| `TIMER_CH0CV_CH0VAL` | `BITS(0,15)` | 16 bit capture or compare value of channel 0 | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L304) |
| `TIMER_CH1CV_CH1VAL` | `BITS(0,15)` | 16 bit capture or compare value of channel 1 | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L307) |
| `TIMER_CH2CV_CH2VAL` | `BITS(0,15)` | 16 bit capture or compare value of channel 2 | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L310) |
| `TIMER_CH3CV_CH3VAL` | `BITS(0,15)` | 16 bit capture or compare value of channel 3 | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L313) |
| `TIMER_CCHP_DTCFG` | `BITS(0,7)` | dead time configure | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L316) |
| `TIMER_CCHP_PROT` | `BITS(8,9)` | complementary register protect control | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L317) |
| `TIMER_CCHP_IOS` | `BIT(10)` | idle mode off-state configure | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L318) |
| `TIMER_CCHP_ROS` | `BIT(11)` | run mode off-state configure | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L319) |
| `TIMER_CCHP_BRK0EN` | `BIT(12)` | BREAK0 input signal enable | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L320) |
| `TIMER_CCHP_BRK0P` | `BIT(13)` | BREAK0 input signal polarity | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L321) |
| `TIMER_CCHP_OAEN` | `BIT(14)` | output automatic enable | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L322) |
| `TIMER_CCHP_POEN` | `BIT(15)` | primary output enable | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L323) |
| `TIMER_CCHP_BRK0F` | `BITS(16,19)` | BREAK0 input signal filter | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L324) |
| `TIMER_CCHP_BRK1F` | `BITS(20,23)` | BREAK1 input signal filter | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L325) |
| `TIMER_CCHP_BRK1EN` | `BIT(24)` | BREAK1 input signal enable | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L326) |
| `TIMER_CCHP_BRK1P` | `BIT(25)` | BREAK1 input signal polarity | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L327) |
| `TIMER_CCHP_BRK0REL` | `BIT(26)` | BREAK0 input released | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L328) |
| `TIMER_CCHP_BRK1REL` | `BIT(27)` | BREAK1 input released | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L329) |
| `TIMER_CCHP_BRK0LK` | `BIT(28)` | BREAK0 input locked | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L330) |
| `TIMER_CCHP_BRK1LK` | `BIT(29)` | BREAK1 input locked | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L331) |
| `TIMER_MCHCTL0_MCH0MS` | `(BITS(0,1) \| BIT(30))` | multi mode channel 0 I/O mode selection | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L335) |
| `TIMER_MCHCTL0_MCH0COMSEN` | `BIT(3)` | multi mode channel 0 output compare shadow enable | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L336) |
| `TIMER_MCHCTL0_MCH0COMCTL` | `(BITS(4,6) \| BIT(16))` | multi mode channel 0 compare output control | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L337) |
| `TIMER_MCHCTL0_MCH0COMCEN` | `BIT(7)` | multi mode channel 0 output compare clear enable | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L338) |
| `TIMER_MCHCTL0_MCH1MS` | `(BITS(8,9) \| BIT(31))` | multi mode channel 1 I/O mode selection | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L339) |
| `TIMER_MCHCTL0_MCH1COMSEN` | `BIT(11)` | multi mode channel 1 output compare shadow enable | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L340) |
| `TIMER_MCHCTL0_MCH1COMCTL` | `(BITS(12,14) \| BIT(24))` | multi mode channel 1 compare output control | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L341) |
| `TIMER_MCHCTL0_MCH1COMCEN` | `BIT(15)` | multi mode channel 1 output compare clear enable | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L342) |
| `TIMER_MCHCTL0_MCH0CAPPSC` | `BITS(2,3)` | multi mode channel 0 input capture prescaler | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L344) |
| `TIMER_MCHCTL0_MCH0CAPFLT` | `BITS(4,7)` | multi mode channel 0 input capture filter control | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L345) |
| `TIMER_MCHCTL0_MCH1CAPPSC` | `BITS(10,11)` | multi mode channel 1 input capture prescaler | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L346) |
| `TIMER_MCHCTL0_MCH1CAPFLT` | `BITS(12,15)` | multi mode channel 1 input capture filter control | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L347) |
| `TIMER_MCHCTL1_MCH2MS` | `(BITS(0,1) \| BIT(30))` | multi mode channel 2 I/O mode selection | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L351) |
| `TIMER_MCHCTL1_MCH2COMSEN` | `BIT(3)` | multi mode channel 2 output compare shadow enable | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L352) |
| `TIMER_MCHCTL1_MCH2COMCTL` | `(BITS(4,6) \| BIT(16))` | multi mode channel 2 compare output control | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L353) |
| `TIMER_MCHCTL1_MCH2COMCEN` | `BIT(7)` | multi mode channel 2 output compare clear enable | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L354) |
| `TIMER_MCHCTL1_MCH3MS` | `(BITS(8,9) \| BIT(31))` | multi mode channel 3 I/O mode selection | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L355) |
| `TIMER_MCHCTL1_MCH3COMSEN` | `BIT(11)` | multi mode channel 3 output compare shadow enable | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L356) |
| `TIMER_MCHCTL1_MCH3COMCTL` | `(BITS(12,14) \| BIT(24))` | multi mode channel 3 compare output control | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L357) |
| `TIMER_MCHCTL1_MCH3COMCEN` | `BIT(15)` | multi mode channel 3 output compare clear enable | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L358) |
| `TIMER_MCHCTL1_MCH2CAPPSC` | `BITS(2,3)` | multi mode channel 2 input capture prescaler | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L360) |
| `TIMER_MCHCTL1_MCH2CAPFLT` | `BITS(4,7)` | multi mode channel 2 input capture filter control | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L361) |
| `TIMER_MCHCTL1_MCH3CAPPSC` | `BITS(10,11)` | multi mode channel 3 input capture prescaler | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L362) |
| `TIMER_MCHCTL1_MCH3CAPFLT` | `BITS(12,15)` | multi mode channel 3 input capture filter control | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L363) |
| `TIMER_MCHCTL2_MCH0FP` | `BITS(0,1)` | multi mode channel 0 capture or compare function polarity | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L366) |
| `TIMER_MCHCTL2_MCH1FP` | `BITS(2,3)` | multi mode channel 1 capture or compare function polarity | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L367) |
| `TIMER_MCHCTL2_MCH2FP` | `BITS(4,5)` | multi mode channel 2 capture or compare function polarity | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L368) |
| `TIMER_MCHCTL2_MCH3FP` | `BITS(6,7)` | multi mode channel 3 capture or compare function polarity | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L369) |
| `TIMER_MCH0CV_MCH0VAL` | `BITS(0,15)` | 16 bit capture or compare value of multi mode channel 0 | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L372) |
| `TIMER_MCH1CV_MCH1VAL` | `BITS(0,15)` | 16 bit capture or compare value of multi mode channel 1 | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L375) |
| `TIMER_MCH2CV_MCH2VAL` | `BITS(0,15)` | 16 bit capture or compare value of multi mode channel 2 | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L378) |
| `TIMER_MCH3CV_MCH3VAL` | `BITS(0,15)` | 16 bit capture or compare value of multi mode channel 3 | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L381) |
| `TIMER_CH0COMV_ADD_CH0COMVAL` | `BITS(0,15)` | additional compare value of channel 0 | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L384) |
| `TIMER_CH1COMV_ADD_CH1COMVAL` | `BITS(0,15)` | additional compare value of channel 1 | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L387) |
| `TIMER_CH2COMV_ADD_CH2COMVAL` | `BITS(0,15)` | additional compare value of channel 2 | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L390) |
| `TIMER_CH3COMV_ADD_CH3COMVAL` | `BITS(0,15)` | additional compare value of channel 3 | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L393) |
| `TIMER_CTL2_DTIENCH0` | `BIT(0)` | dead time inserted enable for channel 0 and channel 0N | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L396) |
| `TIMER_CTL2_DTIENCH1` | `BIT(1)` | dead time inserted enable for channel 1 and channel 1N | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L397) |
| `TIMER_CTL2_DTIENCH2` | `BIT(2)` | dead time inserted enable for channel 2 and channel 2N | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L398) |
| `TIMER_CTL2_DTIENCH3` | `BIT(3)` | dead time inserted enable for channel 3 and channel 3N | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L399) |
| `TIMER_CTL2_BRKENCH0` | `BIT(4)` | break control enable for channel 0 and multi mode channel 0 | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L400) |
| `TIMER_CTL2_BRKENCH1` | `BIT(5)` | break control enable for channel 1 and multi mode channel 1 | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L401) |
| `TIMER_CTL2_BRKENCH2` | `BIT(6)` | break control enable for channel 2 and multi mode channel 2 | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L402) |
| `TIMER_CTL2_BRKENCH3` | `BIT(7)` | break control enable for channel 3 and multi mode channel 3 | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L403) |
| `TIMER_CTL2_CH0OMPSEL` | `BITS(8,9)` | channel 0 output march pulse select | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L404) |
| `TIMER_CTL2_CH1OMPSEL` | `BITS(10,11)` | channel 1 output march pulse select | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L405) |
| `TIMER_CTL2_CH2OMPSEL` | `BITS(12,13)` | channel 2 output march pulse select | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L406) |
| `TIMER_CTL2_CH3OMPSEL` | `BITS(14,15)` | channel 3 output march pulse select | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L407) |
| `TIMER_CTL2_DECJDEN` | `BIT(18)` | quadrature decoder signal jump (the two signals jump at the same time) detection enable | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L408) |
| `TIMER_CTL2_DECDISDEN` | `BIT(19)` | quadrature decoder signal disconnection detection enable | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L409) |
| `TIMER_CTL2_MCH0MSEL` | `BITS(20,21)` | multi mode channel 0 mode select | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L410) |
| `TIMER_CTL2_MCH1MSEL` | `BITS(22,23)` | multi mode channel 1 mode select | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L411) |
| `TIMER_CTL2_MCH2MSEL` | `BITS(24,25)` | multi mode channel 2 mode select | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L412) |
| `TIMER_CTL2_MCH3MSEL` | `BITS(26,27)` | multi mode channel 3 mode select | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L413) |
| `TIMER_CTL2_CH0CPWMEN` | `BIT(28)` | channel 0 composite PWM mode enable | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L414) |
| `TIMER_CTL2_CH1CPWMEN` | `BIT(29)` | channel 1 composite PWM mode enable | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L415) |
| `TIMER_CTL2_CH2CPWMEN` | `BIT(30)` | channel 2 composite PWM mode enable | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L416) |
| `TIMER_CTL2_CH3CPWMEN` | `BIT(31)` | channel 3 composite PWM mode enable | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L417) |
| `TIMER_FCCHP0_DTCFG` | `BITS(0,7)` | dead time configure | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L420) |
| `TIMER_FCCHP0_IOS` | `BIT(10)` | idle mode off-state configure | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L421) |
| `TIMER_FCCHP0_ROS` | `BIT(11)` | run mode off-state configure | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L422) |
| `TIMER_FCCHP0_FCCHP0EN` | `BIT(31)` | free complementary channel protection register 0 enable | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L423) |
| `TIMER_FCCHP1_DTCFG` | `BITS(0,7)` | dead time configure | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L426) |
| `TIMER_FCCHP1_IOS` | `BIT(10)` | idle mode off-state configure | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L427) |
| `TIMER_FCCHP1_ROS` | `BIT(11)` | run mode off-state configure | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L428) |
| `TIMER_FCCHP1_FCCHP1EN` | `BIT(31)` | free complementary channel protection register 1 enable | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L429) |
| `TIMER_FCCHP2_DTCFG` | `BITS(0,7)` | dead time configure | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L432) |
| `TIMER_FCCHP2_IOS` | `BIT(10)` | idle mode off-state configure | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L433) |
| `TIMER_FCCHP2_ROS` | `BIT(11)` | run mode off-state configure | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L434) |
| `TIMER_FCCHP2_FCCHP2EN` | `BIT(31)` | free complementary channel protection register 2 enable | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L435) |
| `TIMER_FCCHP3_DTCFG` | `BITS(0,7)` | dead time configure | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L438) |
| `TIMER_FCCHP3_IOS` | `BIT(10)` | idle mode off-state configure | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L439) |
| `TIMER_FCCHP3_ROS` | `BIT(11)` | run mode off-state configure | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L440) |
| `TIMER_FCCHP3_FCCHP3EN` | `BIT(31)` | free complementary channel protection register 3 enable | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L441) |
| `TIMER_AFCTL0_BRK0IN0EN` | `BIT(0)` | BREAK0 BRKIN0 alternate function input enable | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L444) |
| `TIMER_AFCTL0_BRK0IN1EN` | `BIT(1)` | BREAK0 BRKIN1 alternate function input enable | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L445) |
| `TIMER_AFCTL0_BRK0IN2EN` | `BIT(2)` | BREAK0 BRKIN2 alternate function input enable | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L446) |
| `TIMER_AFCTL0_BRK0HPDFEN` | `BIT(8)` | BREAK0 HPDF input enable | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L447) |
| `TIMER_AFCTL0_BRK0CMP0EN` | `BIT(9)` | BREAK0 CMP0 enable | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L448) |
| `TIMER_AFCTL0_BRK0CMP1EN` | `BIT(10)` | BREAK0 CMP1 enable | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L449) |
| `TIMER_AFCTL0_BRK0IN0P` | `BIT(16)` | BREAK0 BRKIN0 alternate function input polarity | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L450) |
| `TIMER_AFCTL0_BRK0IN1P` | `BIT(17)` | BREAK0 BRKIN1 alternate function input polarity | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L451) |
| `TIMER_AFCTL0_BRK0IN2P` | `BIT(18)` | BREAK0 BRKIN2 alternate function input polarity | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L452) |
| `TIMER_AFCTL0_BRK0CMP0P` | `BIT(25)` | BREAK0 CMP0 input polarity | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L453) |
| `TIMER_AFCTL0_BRK0CMP1P` | `BIT(26)` | BREAK0 CMP1 input polarity | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L454) |
| `TIMER_AFCTL1_BRK1IN0EN` | `BIT(0)` | BREAK1 BRKIN0 alternate function input enable | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L457) |
| `TIMER_AFCTL1_BRK1IN1EN` | `BIT(1)` | BREAK1 BRKIN1 alternate function input enable | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L458) |
| `TIMER_AFCTL1_BRK1IN2EN` | `BIT(2)` | BREAK1 BRKIN2 alternate function input enable | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L459) |
| `TIMER_AFCTL1_BRK1HPDFEN` | `BIT(8)` | BREAK1 HPDF input enable | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L460) |
| `TIMER_AFCTL1_BRK1CMP0EN` | `BIT(9)` | BREAK1 CMP0 enable | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L461) |
| `TIMER_AFCTL1_BRK1CMP1EN` | `BIT(10)` | BREAK1 CMP1 enable | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L462) |
| `TIMER_AFCTL1_BRK1IN0P` | `BIT(16)` | BREAK1 BRKIN0 alternate function input polarity | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L463) |
| `TIMER_AFCTL1_BRK1IN1P` | `BIT(17)` | BREAK1 BRKIN1 alternate function input polarity | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L464) |
| `TIMER_AFCTL1_BRK1IN2P` | `BIT(18)` | BREAK1 BRKIN2 alternate function input polarity | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L465) |
| `TIMER_AFCTL1_BRK1CMP0P` | `BIT(25)` | BREAK1 CMP0 input polarity | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L466) |
| `TIMER_AFCTL1_BRK1CMP1P` | `BIT(26)` | BREAK1 CMP1 input polarity | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L467) |
| `TIMER_WDGPER_WDGPER` | `BITS(0,31)` | watchdog counter period value | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L470) |
| `TIMER_CREP1_CREP1` | `BITS(0,31)` | counter repetition value 1 | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L473) |
| `TIMER_DMACFG_DMATA` | `BITS(0,5)` | DMA transfer access start address | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L476) |
| `TIMER_DMACFG_DMATC` | `BITS(8,13)` | DMA transfer count | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L477) |
| `TIMER_DMATB_DMATB` | `BITS(0,31)` | DMA transfer buffer | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L480) |
| `TIMER_CFG_OUTSEL` | `BIT(0)` | the output value selection | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L483) |
| `TIMER_CFG_CHVSEL` | `BIT(1)` | write CHxVAL register selection | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L484) |
| `TIMER_CFG_CREPSEL` | `BIT(2)` | the counter repetition register selection | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L485) |
| `TIMER_CFG_CCUSEL` | `BIT(3)` | commutation control shadow register update select | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L486) |
| `TIMER_INT_UP` | `TIMER_DMAINTEN_UPIE` | update interrupt | \[555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L555) |
| `TIMER_INT_CH0` | `TIMER_DMAINTEN_CH0IE` | channel 0 capture or compare interrupt | \[556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L556) |
| `TIMER_INT_CH1` | `TIMER_DMAINTEN_CH1IE` | channel 1 capture or compare interrupt | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L557) |
| `TIMER_INT_CH2` | `TIMER_DMAINTEN_CH2IE` | channel 2 capture or compare interrupt | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L558) |
| `TIMER_INT_CH3` | `TIMER_DMAINTEN_CH3IE` | channel 3 capture or compare interrupt | \[559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L559) |
| `TIMER_INT_CMT` | `TIMER_DMAINTEN_CMTIE` | channel commutation interrupt flag | \[560\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L560) |
| `TIMER_INT_TRG` | `TIMER_DMAINTEN_TRGIE` | trigger interrupt | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L561) |
| `TIMER_INT_BRK` | `TIMER_DMAINTEN_BRKIE` | break interrupt | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L562) |
| `TIMER_INT_DECJ` | `TIMER_DMAINTEN_DECJIE` | quadrature decoder signal jump (the two signals jump at the same time) interrupt | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L563) |
| `TIMER_INT_DECDIS` | `TIMER_DMAINTEN_DECDISIE` | quadrature decoder signal disconnection interrupt | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L564) |
| `TIMER_INT_MCH0` | `TIMER_DMAINTEN_MCH0IE` | multi mode channel 0 capture or compare interrupt | \[565\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L565) |
| `TIMER_INT_MCH1` | `TIMER_DMAINTEN_MCH1IE` | multi mode channel 1 capture or compare interrupt | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L566) |
| `TIMER_INT_MCH2` | `TIMER_DMAINTEN_MCH2IE` | multi mode channel 2 capture or compare interrupt | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L567) |
| `TIMER_INT_MCH3` | `TIMER_DMAINTEN_MCH3IE` | multi mode channel 3 capture or compare interrupt | \[568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L568) |
| `TIMER_INT_CH0COMADD` | `TIMER_DMAINTEN_CH0COMADDIE` | channel 0 additional compare interrupt | \[569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L569) |
| `TIMER_INT_CH1COMADD` | `TIMER_DMAINTEN_CH1COMADDIE` | channel 1 additional compare interrupt | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L570) |
| `TIMER_INT_CH2COMADD` | `TIMER_DMAINTEN_CH2COMADDIE` | channel 2 additional compare interrupt | \[571\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L571) |
| `TIMER_INT_CH3COMADD` | `TIMER_DMAINTEN_CH3COMADDIE` | channel 3 additional compare interrupt | \[572\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L572) |
| `TIMER_INT_FLAG_UP` | `TIMER_INTF_UPIF` | update interrupt flag | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L575) |
| `TIMER_INT_FLAG_CH0` | `TIMER_INTF_CH0IF` | channel 0 capture or compare interrupt flag | \[576\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L576) |
| `TIMER_INT_FLAG_CH1` | `TIMER_INTF_CH1IF` | channel 1 capture or compare interrupt flag | \[577\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L577) |
| `TIMER_INT_FLAG_CH2` | `TIMER_INTF_CH2IF` | channel 2 capture or compare interrupt flag | \[578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L578) |
| `TIMER_INT_FLAG_CH3` | `TIMER_INTF_CH3IF` | channel 3 capture or compare interrupt flag | \[579\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L579) |
| `TIMER_INT_FLAG_CMT` | `TIMER_INTF_CMTIF` | channel commutation interrupt flag | \[580\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L580) |
| `TIMER_INT_FLAG_TRG` | `TIMER_INTF_TRGIF` | trigger interrupt flag | \[581\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L581) |
| `TIMER_INT_FLAG_BRK0` | `TIMER_INTF_BRK0IF` | BREAK0 interrupt flag | \[582\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L582) |
| `TIMER_INT_FLAG_BRK1` | `TIMER_INTF_BRK1IF` | BREAK1 interrupt flag | \[583\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L583) |
| `TIMER_INT_FLAG_SYSB` | `TIMER_INTF_SYSBIF` | system source break interrupt flag | \[584\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L584) |
| `TIMER_INT_FLAG_DECJ` | `TIMER_INTF_DECJIF` | quadrature decoder signal jump (the two signals jump at the same time) interrupt flag | \[585\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L585) |
| `TIMER_INT_FLAG_DECDIS` | `TIMER_INTF_DECDISIF` | quadrature decoder signal disconnection interrupt flag | \[586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L586) |
| `TIMER_INT_FLAG_MCH0` | `TIMER_INTF_MCH0IF` | multi mode channel 0 capture or compare interrupt flag | \[587\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L587) |
| `TIMER_INT_FLAG_MCH1` | `TIMER_INTF_MCH1IF` | multi mode channel 1 capture or compare interrupt flag | \[588\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L588) |
| `TIMER_INT_FLAG_MCH2` | `TIMER_INTF_MCH2IF` | multi mode channel 2 capture or compare interrupt flag | \[589\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L589) |
| `TIMER_INT_FLAG_MCH3` | `TIMER_INTF_MCH3IF` | multi mode channel 3 capture or compare interrupt flag | \[590\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L590) |
| `TIMER_INT_FLAG_CH0COMADD` | `TIMER_INTF_CH0COMADDIF` | channel 0 additional compare interrupt flag | \[591\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L591) |
| `TIMER_INT_FLAG_CH1COMADD` | `TIMER_INTF_CH1COMADDIF` | channel 1 additional compare interrupt flag | \[592\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L592) |
| `TIMER_INT_FLAG_CH2COMADD` | `TIMER_INTF_CH2COMADDIF` | channel 2 additional compare interrupt flag | \[593\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L593) |
| `TIMER_INT_FLAG_CH3COMADD` | `TIMER_INTF_CH3COMADDIF` | channel 3 additional compare interrupt flag | \[594\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L594) |
| `TIMER_FLAG_UP` | `TIMER_INTF_UPIF` | update flag | \[597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L597) |
| `TIMER_FLAG_CH0` | `TIMER_INTF_CH0IF` | channel 0 capture or compare flag | \[598\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L598) |
| `TIMER_FLAG_CH1` | `TIMER_INTF_CH1IF` | channel 1 capture or compare flag | \[599\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L599) |
| `TIMER_FLAG_CH2` | `TIMER_INTF_CH2IF` | channel 2 capture or compare flag | \[600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L600) |
| `TIMER_FLAG_CH3` | `TIMER_INTF_CH3IF` | channel 3 capture or compare flag | \[601\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L601) |
| `TIMER_FLAG_CMT` | `TIMER_INTF_CMTIF` | channel commutation flag | \[602\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L602) |
| `TIMER_FLAG_TRG` | `TIMER_INTF_TRGIF` | trigger flag | \[603\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L603) |
| `TIMER_FLAG_BRK0` | `TIMER_INTF_BRK0IF` | BREAK0 flag | \[604\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L604) |
| `TIMER_FLAG_BRK1` | `TIMER_INTF_BRK1IF` | BREAK1 flag | \[605\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L605) |
| `TIMER_FLAG_CH0O` | `TIMER_INTF_CH0OF` | channel 0 overcapture flag | \[606\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L606) |
| `TIMER_FLAG_CH1O` | `TIMER_INTF_CH1OF` | channel 1 overcapture flag | \[607\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L607) |
| `TIMER_FLAG_CH2O` | `TIMER_INTF_CH2OF` | channel 2 overcapture flag | \[608\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L608) |
| `TIMER_FLAG_CH3O` | `TIMER_INTF_CH3OF` | channel 3 overcapture flag | \[609\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L609) |
| `TIMER_FLAG_SYSB` | `TIMER_INTF_SYSBIF` | system source break flag | \[610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L610) |
| `TIMER_FLAG_DECJ` | `TIMER_INTF_DECJIF` | quadrature decoder signal jump (the two signals jump at the same time) flag | \[611\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L611) |
| `TIMER_FLAG_DECDIS` | `TIMER_INTF_DECDISIF` | quadrature decoder signal disconnection flag | \[612\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L612) |
| `TIMER_FLAG_MCH0` | `TIMER_INTF_MCH0IF` | multi mode channel 0 capture or compare flag | \[613\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L613) |
| `TIMER_FLAG_MCH1` | `TIMER_INTF_MCH1IF` | multi mode channel 1 capture or compare flag | \[614\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L614) |
| `TIMER_FLAG_MCH2` | `TIMER_INTF_MCH2IF` | multi mode channel 2 capture or compare flag | \[615\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L615) |
| `TIMER_FLAG_MCH3` | `TIMER_INTF_MCH3IF` | multi mode channel 3 capture or compare flag | \[616\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L616) |
| `TIMER_FLAG_MCH0O` | `TIMER_INTF_MCH0OF` | multi mode channel 0 overcapture flag | \[617\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L617) |
| `TIMER_FLAG_MCH1O` | `TIMER_INTF_MCH1OF` | multi mode channel 1 overcapture flag | \[618\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L618) |
| `TIMER_FLAG_MCH2O` | `TIMER_INTF_MCH2OF` | multi mode channel 2 overcapture flag | \[619\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L619) |
| `TIMER_FLAG_MCH3O` | `TIMER_INTF_MCH3OF` | multi mode channel 3 overcapture flag | \[620\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L620) |
| `TIMER_FLAG_CH0COMADD` | `TIMER_INTF_CH0COMADDIF` | channel 0 additional compare flag | \[621\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L621) |
| `TIMER_FLAG_CH1COMADD` | `TIMER_INTF_CH1COMADDIF` | channel 1 additional compare flag | \[622\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L622) |
| `TIMER_FLAG_CH2COMADD` | `TIMER_INTF_CH2COMADDIF` | channel 2 additional compare flag | \[623\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L623) |
| `TIMER_FLAG_CH3COMADD` | `TIMER_INTF_CH3COMADDIF` | channel 3 additional compare flag | \[624\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L624) |
| `TIMER_DMA_UPD` | `TIMER_DMAINTEN_UPDEN` | update DMA request | \[627\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L627) |
| `TIMER_DMA_CH0D` | `TIMER_DMAINTEN_CH0DEN` | channel 0 capture or compare DMA request | \[628\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L628) |
| `TIMER_DMA_CH1D` | `TIMER_DMAINTEN_CH1DEN` | channel 1 capture or compare DMA request | \[629\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L629) |
| `TIMER_DMA_CH2D` | `TIMER_DMAINTEN_CH2DEN` | channel 2 capture or compare DMA request | \[630\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L630) |
| `TIMER_DMA_CH3D` | `TIMER_DMAINTEN_CH3DEN` | channel 3 capture or compare DMA request | \[631\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L631) |
| `TIMER_DMA_CMTD` | `TIMER_DMAINTEN_CMTDEN` | commutation DMA request | \[632\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L632) |
| `TIMER_DMA_TRGD` | `TIMER_DMAINTEN_TRGDEN` | trigger DMA request | \[633\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L633) |
| `TIMER_DMA_MCH0D` | `TIMER_DMAINTEN_MCH0DEN` | multi mode channel 0 capture or compare DMA request | \[634\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L634) |
| `TIMER_DMA_MCH1D` | `TIMER_DMAINTEN_MCH1DEN` | multi mode channel 1 capture or compare DMA request | \[635\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L635) |
| `TIMER_DMA_MCH2D` | `TIMER_DMAINTEN_MCH2DEN` | multi mode channel 2 capture or compare DMA request | \[636\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L636) |
| `TIMER_DMA_MCH3D` | `TIMER_DMAINTEN_MCH3DEN` | multi mode channel 3 capture or compare DMA request | \[637\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L637) |
| `TIMER_DMAREQUEST_UPDATEEVENT` | `TIMER_CTL1_DMAS` | DMA request of channel n is sent when update event occurs | \[640\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L640) |
| `TIMER_DMAREQUEST_CHANNELEVENT` | `((uint32_t)0x00000000U)` | DMA request of channel n is sent when channel n event occurs | \[641\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L641) |
| `DMACFG_DMATA(regval)` | `(BITS(0,5) & ((uint32_t)(regval) << 0U))` | — | \[644\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L644) |
| `TIMER_DMACFG_DMATA_CTL0` | `DMACFG_DMATA(0)` | DMA transfer address is TIMER_CTL0 | \[645\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L645) |
| `TIMER_DMACFG_DMATA_CTL1` | `DMACFG_DMATA(1)` | DMA transfer address is TIMER_CTL1 | \[646\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L646) |
| `TIMER_DMACFG_DMATA_SMCFG` | `DMACFG_DMATA(2)` | DMA transfer address is TIMER_SMCFG | \[647\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L647) |
| `TIMER_DMACFG_DMATA_DMAINTEN` | `DMACFG_DMATA(3)` | DMA transfer address is TIMER_DMAINTEN | \[648\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L648) |
| `TIMER_DMACFG_DMATA_INTF` | `DMACFG_DMATA(4)` | DMA transfer address is TIMER_INTF | \[649\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L649) |
| `TIMER_DMACFG_DMATA_SWEVG` | `DMACFG_DMATA(5)` | DMA transfer address is TIMER_SWEVG | \[650\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L650) |
| `TIMER_DMACFG_DMATA_CHCTL0` | `DMACFG_DMATA(6)` | DMA transfer address is TIMER_CHCTL0 | \[651\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L651) |
| `TIMER_DMACFG_DMATA_CHCTL1` | `DMACFG_DMATA(7)` | DMA transfer address is TIMER_CHCTL1 | \[652\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L652) |
| `TIMER_DMACFG_DMATA_CHCTL2` | `DMACFG_DMATA(8)` | DMA transfer address is TIMER_CHCTL2 | \[653\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L653) |
| `TIMER_DMACFG_DMATA_CNT` | `DMACFG_DMATA(9)` | DMA transfer address is TIMER_CNT | \[654\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L654) |
| `TIMER_DMACFG_DMATA_PSC` | `DMACFG_DMATA(10)` | DMA transfer address is TIMER_PSC | \[655\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L655) |
| `TIMER_DMACFG_DMATA_CAR` | `DMACFG_DMATA(11)` | DMA transfer address is TIMER_CAR | \[656\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L656) |
| `TIMER_DMACFG_DMATA_CREP0` | `DMACFG_DMATA(12)` | DMA transfer address is TIMER_CREP0 | \[657\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L657) |
| `TIMER_DMACFG_DMATA_CH0CV` | `DMACFG_DMATA(13)` | DMA transfer address is TIMER_CH0CV | \[658\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L658) |
| `TIMER_DMACFG_DMATA_CH1CV` | `DMACFG_DMATA(14)` | DMA transfer address is TIMER_CH1CV | \[659\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L659) |
| `TIMER_DMACFG_DMATA_CH2CV` | `DMACFG_DMATA(15)` | DMA transfer address is TIMER_CH2CV | \[660\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L660) |
| `TIMER_DMACFG_DMATA_CH3CV` | `DMACFG_DMATA(16)` | DMA transfer address is TIMER_CH3CV | \[661\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L661) |
| `TIMER_DMACFG_DMATA_CCHP` | `DMACFG_DMATA(17)` | DMA transfer address is TIMER_CCHP | \[662\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L662) |
| `TIMER_DMACFG_DMATA_MCHCTL0` | `DMACFG_DMATA(18)` | DMA transfer address is TIMER_MCHCTL0 | \[663\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L663) |
| `TIMER_DMACFG_DMATA_MCHCTL1` | `DMACFG_DMATA(19)` | DMA transfer address is TIMER_MCHCTL1 | \[664\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L664) |
| `TIMER_DMACFG_DMATA_MCHCTL2` | `DMACFG_DMATA(20)` | DMA transfer address is TIMER_MCHCTL2 | \[665\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L665) |
| `TIMER_DMACFG_DMATA_MCH0CV` | `DMACFG_DMATA(21)` | DMA transfer address is TIMER_MCH0CV | \[666\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L666) |
| `TIMER_DMACFG_DMATA_MCH1CV` | `DMACFG_DMATA(22)` | DMA transfer address is TIMER_MCH1CV | \[667\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L667) |
| `TIMER_DMACFG_DMATA_MCH2CV` | `DMACFG_DMATA(23)` | DMA transfer address is TIMER_MCH2CV | \[668\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L668) |
| `TIMER_DMACFG_DMATA_MCH3CV` | `DMACFG_DMATA(24)` | DMA transfer address is TIMER_MCH3CV | \[669\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L669) |
| `TIMER_DMACFG_DMATA_CH0COMV_ADD` | `DMACFG_DMATA(25)` | DMA transfer address is TIMER_CH0COMV_ADD | \[670\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L670) |
| `TIMER_DMACFG_DMATA_CH1COMV_ADD` | `DMACFG_DMATA(26)` | DMA transfer address is TIMER_CH1COMV_ADD | \[671\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L671) |
| `TIMER_DMACFG_DMATA_CH2COMV_ADD` | `DMACFG_DMATA(27)` | DMA transfer address is TIMER_CH2COMV_ADD | \[672\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L672) |
| `TIMER_DMACFG_DMATA_CH3COMV_ADD` | `DMACFG_DMATA(28)` | DMA transfer address is TIMER_CH3COMV_ADD | \[673\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L673) |
| `TIMER_DMACFG_DMATA_CTL2` | `DMACFG_DMATA(29)` | DMA transfer address is TIMER_CTL2 | \[674\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L674) |
| `TIMER_DMACFG_DMATA_FCCHP0` | `DMACFG_DMATA(30)` | DMA transfer address is TIMER_FCCHP0 | \[675\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L675) |
| `TIMER_DMACFG_DMATA_FCCHP1` | `DMACFG_DMATA(31)` | DMA transfer address is TIMER_FCCHP1 | \[676\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L676) |
| `TIMER_DMACFG_DMATA_FCCHP2` | `DMACFG_DMATA(32)` | DMA transfer address is TIMER_FCCHP2 | \[677\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L677) |
| `TIMER_DMACFG_DMATA_FCCHP3` | `DMACFG_DMATA(33)` | DMA transfer address is TIMER_FCCHP3 | \[678\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L678) |
| `TIMER_DMACFG_DMATA_AFCTL0` | `DMACFG_DMATA(34)` | DMA transfer address is TIMER_AFCTL0 | \[679\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L679) |
| `TIMER_DMACFG_DMATA_AFCTL1` | `DMACFG_DMATA(35)` | DMA transfer address is TIMER_AFCTL1 | \[680\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L680) |
| `TIMER_DMACFG_DMATA_WDGPER` | `DMACFG_DMATA(36)` | DMA transfer address is TIMER_WDGPER | \[681\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L681) |
| `TIMER_DMACFG_DMATA_CREP1` | `DMACFG_DMATA(37)` | DMA transfer address is TIMER_CREP1 | \[682\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L682) |
| `DMACFG_DMATC(regval)` | `(BITS(8,13) & ((uint32_t)(regval) << 8U))` | — | \[685\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L685) |
| `TIMER_DMACFG_DMATC_1TRANSFER` | `DMACFG_DMATC(0)` | DMA transfer 1 time | \[686\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L686) |
| `TIMER_DMACFG_DMATC_2TRANSFER` | `DMACFG_DMATC(1)` | DMA transfer 2 times | \[687\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L687) |
| `TIMER_DMACFG_DMATC_3TRANSFER` | `DMACFG_DMATC(2)` | DMA transfer 3 times | \[688\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L688) |
| `TIMER_DMACFG_DMATC_4TRANSFER` | `DMACFG_DMATC(3)` | DMA transfer 4 times | \[689\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L689) |
| `TIMER_DMACFG_DMATC_5TRANSFER` | `DMACFG_DMATC(4)` | DMA transfer 5 times | \[690\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L690) |
| `TIMER_DMACFG_DMATC_6TRANSFER` | `DMACFG_DMATC(5)` | DMA transfer 6 times | \[691\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L691) |
| `TIMER_DMACFG_DMATC_7TRANSFER` | `DMACFG_DMATC(6)` | DMA transfer 7 times | \[692\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L692) |
| `TIMER_DMACFG_DMATC_8TRANSFER` | `DMACFG_DMATC(7)` | DMA transfer 8 times | \[693\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L693) |
| `TIMER_DMACFG_DMATC_9TRANSFER` | `DMACFG_DMATC(8)` | DMA transfer 9 times | \[694\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L694) |
| `TIMER_DMACFG_DMATC_10TRANSFER` | `DMACFG_DMATC(9)` | DMA transfer 10 times | \[695\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L695) |
| `TIMER_DMACFG_DMATC_11TRANSFER` | `DMACFG_DMATC(10)` | DMA transfer 11 times | \[696\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L696) |
| `TIMER_DMACFG_DMATC_12TRANSFER` | `DMACFG_DMATC(11)` | DMA transfer 12 times | \[697\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L697) |
| `TIMER_DMACFG_DMATC_13TRANSFER` | `DMACFG_DMATC(12)` | DMA transfer 13 times | \[698\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L698) |
| `TIMER_DMACFG_DMATC_14TRANSFER` | `DMACFG_DMATC(13)` | DMA transfer 14 times | \[699\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L699) |
| `TIMER_DMACFG_DMATC_15TRANSFER` | `DMACFG_DMATC(14)` | DMA transfer 15 times | \[700\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L700) |
| `TIMER_DMACFG_DMATC_16TRANSFER` | `DMACFG_DMATC(15)` | DMA transfer 16 times | \[701\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L701) |
| `TIMER_DMACFG_DMATC_17TRANSFER` | `DMACFG_DMATC(16)` | DMA transfer 17 times | \[702\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L702) |
| `TIMER_DMACFG_DMATC_18TRANSFER` | `DMACFG_DMATC(17)` | DMA transfer 18 times | \[703\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L703) |
| `TIMER_DMACFG_DMATC_19TRANSFER` | `DMACFG_DMATC(18)` | DMA transfer 19 times | \[704\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L704) |
| `TIMER_DMACFG_DMATC_20TRANSFER` | `DMACFG_DMATC(19)` | DMA transfer 20 times | \[705\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L705) |
| `TIMER_DMACFG_DMATC_21TRANSFER` | `DMACFG_DMATC(20)` | DMA transfer 21 times | \[706\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L706) |
| `TIMER_DMACFG_DMATC_22TRANSFER` | `DMACFG_DMATC(21)` | DMA transfer 22 times | \[707\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L707) |
| `TIMER_DMACFG_DMATC_23TRANSFER` | `DMACFG_DMATC(22)` | DMA transfer 23 times | \[708\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L708) |
| `TIMER_DMACFG_DMATC_24TRANSFER` | `DMACFG_DMATC(23)` | DMA transfer 24 times | \[709\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L709) |
| `TIMER_DMACFG_DMATC_25TRANSFER` | `DMACFG_DMATC(24)` | DMA transfer 25 times | \[710\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L710) |
| `TIMER_DMACFG_DMATC_26TRANSFER` | `DMACFG_DMATC(25)` | DMA transfer 26 times | \[711\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L711) |
| `TIMER_DMACFG_DMATC_27TRANSFER` | `DMACFG_DMATC(26)` | DMA transfer 27 times | \[712\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L712) |
| `TIMER_DMACFG_DMATC_28TRANSFER` | `DMACFG_DMATC(27)` | DMA transfer 28 times | \[713\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L713) |
| `TIMER_DMACFG_DMATC_29TRANSFER` | `DMACFG_DMATC(28)` | DMA transfer 29 times | \[714\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L714) |
| `TIMER_DMACFG_DMATC_30TRANSFER` | `DMACFG_DMATC(29)` | DMA transfer 30 times | \[715\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L715) |
| `TIMER_DMACFG_DMATC_31TRANSFER` | `DMACFG_DMATC(30)` | DMA transfer 31 times | \[716\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L716) |
| `TIMER_DMACFG_DMATC_32TRANSFER` | `DMACFG_DMATC(31)` | DMA transfer 32 times | \[717\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L717) |
| `TIMER_DMACFG_DMATC_33TRANSFER` | `DMACFG_DMATC(32)` | DMA transfer 33 times | \[718\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L718) |
| `TIMER_DMACFG_DMATC_34TRANSFER` | `DMACFG_DMATC(33)` | DMA transfer 34 times | \[719\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L719) |
| `TIMER_DMACFG_DMATC_35TRANSFER` | `DMACFG_DMATC(34)` | DMA transfer 35 times | \[720\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L720) |
| `TIMER_DMACFG_DMATC_36TRANSFER` | `DMACFG_DMATC(35)` | DMA transfer 36 times | \[721\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L721) |
| `TIMER_DMACFG_DMATC_37TRANSFER` | `DMACFG_DMATC(36)` | DMA transfer 37 times | \[722\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L722) |
| `TIMER_DMACFG_DMATC_38TRANSFER` | `DMACFG_DMATC(37)` | DMA transfer 38 times | \[723\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L723) |
| `TIMER_EVENT_SRC_UPG` | `TIMER_SWEVG_UPG` | update event generation | \[726\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L726) |
| `TIMER_EVENT_SRC_CH0G` | `TIMER_SWEVG_CH0G` | channel 0 capture or compare event generation | \[727\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L727) |
| `TIMER_EVENT_SRC_CH1G` | `TIMER_SWEVG_CH1G` | channel 1 capture or compare event generation | \[728\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L728) |
| `TIMER_EVENT_SRC_CH2G` | `TIMER_SWEVG_CH2G` | channel 2 capture or compare event generation | \[729\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L729) |
| `TIMER_EVENT_SRC_CH3G` | `TIMER_SWEVG_CH3G` | channel 3 capture or compare event generation | \[730\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L730) |
| `TIMER_EVENT_SRC_CMTG` | `TIMER_SWEVG_CMTG` | channel commutation event generation | \[731\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L731) |
| `TIMER_EVENT_SRC_TRGG` | `TIMER_SWEVG_TRGG` | trigger event generation | \[732\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L732) |
| `TIMER_EVENT_SRC_BRK0G` | `TIMER_SWEVG_BRK0G` | BREAK0 event generation | \[733\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L733) |
| `TIMER_EVENT_SRC_BRK1G` | `TIMER_SWEVG_BRK1G` | BREAK1 event generation | \[734\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L734) |
| `TIMER_EVENT_SRC_MCH0G` | `TIMER_SWEVG_MCH0G` | multi mode channel 0 capture or compare event generation | \[735\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L735) |
| `TIMER_EVENT_SRC_MCH1G` | `TIMER_SWEVG_MCH1G` | multi mode channel 1 capture or compare event generation | \[736\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L736) |
| `TIMER_EVENT_SRC_MCH2G` | `TIMER_SWEVG_MCH2G` | multi mode channel 2 capture or compare event generation | \[737\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L737) |
| `TIMER_EVENT_SRC_MCH3G` | `TIMER_SWEVG_MCH3G` | multi mode channel 3 capture or compare event generation | \[738\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L738) |
| `TIMER_EVENT_SRC_CH0COMADDG` | `TIMER_SWEVG_CH0COMADDG` | channel 0 additional compare event generation | \[739\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L739) |
| `TIMER_EVENT_SRC_CH1COMADDG` | `TIMER_SWEVG_CH1COMADDG` | channel 1 additional compare event generation | \[740\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L740) |
| `TIMER_EVENT_SRC_CH2COMADDG` | `TIMER_SWEVG_CH2COMADDG` | channel 2 additional compare event generation | \[741\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L741) |
| `TIMER_EVENT_SRC_CH3COMADDG` | `TIMER_SWEVG_CH3COMADDG` | channel 3 additional compare event generation | \[742\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L742) |
| `CTL0_CAM(regval)` | `((uint16_t)(BITS(5,6) & ((uint32_t)(regval) << 5U)))` | — | \[745\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L745) |
| `TIMER_COUNTER_EDGE` | `CTL0_CAM(0)` | edge-aligned mode | \[746\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L746) |
| `TIMER_COUNTER_CENTER_DOWN` | `CTL0_CAM(1)` | center-aligned and counting down assert mode | \[747\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L747) |
| `TIMER_COUNTER_CENTER_UP` | `CTL0_CAM(2)` | center-aligned and counting up assert mode | \[748\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L748) |
| `TIMER_COUNTER_CENTER_BOTH` | `CTL0_CAM(3)` | center-aligned and counting up/down assert mode | \[749\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L749) |
| `TIMER_PSC_RELOAD_NOW` | `TIMER_SWEVG_UPG` | the prescaler is loaded right now | \[752\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L752) |
| `TIMER_PSC_RELOAD_UPDATE` | `((uint32_t)0x00000000U)` | the prescaler is loaded at the next update event | \[753\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L753) |
| `TIMER_COUNTER_UP` | `((uint16_t)0x0000U)` | counter up direction | \[756\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L756) |
| `TIMER_COUNTER_DOWN` | `((uint16_t)TIMER_CTL0_DIR)` | counter down direction | \[757\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L757) |
| `CTL0_CKDIV(regval)` | `((uint16_t)(BITS(8,9) & ((uint32_t)(regval) << 8U)))` | — | \[760\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L760) |
| `TIMER_CKDIV_DIV1` | `CTL0_CKDIV(0)` | clock division value is 1, fDTS = fTIMER_CK | \[761\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L761) |
| `TIMER_CKDIV_DIV2` | `CTL0_CKDIV(1)` | clock division value is 2, fDTS = fTIMER_CK/2 | \[762\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L762) |
| `TIMER_CKDIV_DIV4` | `CTL0_CKDIV(2)` | clock division value is 4, fDTS = fTIMER_CK/4 | \[763\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L763) |
| `TIMER_SP_MODE_SINGLE` | `TIMER_CTL0_SPM` | single pulse mode | \[766\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L766) |
| `TIMER_SP_MODE_REPETITIVE` | `((uint32_t)0x00000000U)` | repetitive pulse mode | \[767\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L767) |
| `TIMER_UPDATE_SRC_REGULAR` | `TIMER_CTL0_UPS` | update generate only by counter overflow/underflow | \[770\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L770) |
| `TIMER_UPDATE_SRC_GLOBAL` | `((uint32_t)0x00000000U)` | update generate by setting of UPG bit or the counter overflow/underflow,or the slave mode controller trigger | \[771\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L771) |
| `TIMER_ROS_STATE_ENABLE` | `((uint32_t)TIMER_CCHP_ROS)` | when POEN bit is set, the channel output signals(CHx_O/MCHx_O) are enabled, with relationship to CHxEN/CHxNEN bits | \[774\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L774) |
| `TIMER_ROS_STATE_DISABLE` | `((uint32_t)0x00000000U)` | when POEN bit is set, the channel output signals(CHx_O/MCHx_O) are disabled | \[775\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L775) |
| `TIMER_IOS_STATE_ENABLE` | `((uint32_t)TIMER_CCHP_IOS)` | when POEN bit is reset, the channel output signals(CHx_O/MCHx_O) are enabled, with relationship to CHxEN/CHxNEN bits | \[778\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L778) |
| `TIMER_IOS_STATE_DISABLE` | `((uint32_t)0x00000000U)` | when POEN bit is reset, the channel output signals(CHx_O/MCHx_O) are disabled | \[779\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L779) |
| `TIMER_OUTAUTO_ENABLE` | `((uint32_t)TIMER_CCHP_OAEN)` | output automatic enable | \[782\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L782) |
| `TIMER_OUTAUTO_DISABLE` | `((uint32_t)0x00000000U)` | output automatic disable | \[783\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L783) |
| `CCHP_PROT(regval)` | `((uint16_t)(BITS(8, 9) & ((uint32_t)(regval) << 8U)))` | — | \[786\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L786) |
| `TIMER_CCHP_PROT_OFF` | `CCHP_PROT(0)` | protect disable | \[787\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L787) |
| `TIMER_CCHP_PROT_0` | `CCHP_PROT(1)` | PROT mode 0 | \[788\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L788) |
| `TIMER_CCHP_PROT_1` | `CCHP_PROT(2)` | PROT mode 1 | \[789\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L789) |
| `TIMER_CCHP_PROT_2` | `CCHP_PROT(3)` | PROT mode 2 | \[790\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L790) |
| `TIMER_BREAK0_ENABLE` | `((uint32_t)TIMER_CCHP_BRK0EN)` | BREAK0 input signal enable | \[793\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L793) |
| `TIMER_BREAK0_DISABLE` | `((uint32_t)0x00000000U)` | BREAK0 input signal disable | \[794\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L794) |
| `TIMER_BREAK0_POLARITY_LOW` | `((uint32_t)0x00000000U)` | BREAK0 input signal polarity is low | \[797\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L797) |
| `TIMER_BREAK0_POLARITY_HIGH` | `((uint32_t)TIMER_CCHP_BRK0P)` | BREAK0 input signal polarity is high | \[798\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L798) |
| `TIMER_BREAK1_ENABLE` | `((uint32_t)TIMER_CCHP_BRK1EN)` | BREAK1 input signal enable | \[801\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L801) |
| `TIMER_BREAK1_DISABLE` | `((uint32_t)0x00000000U)` | BREAK1 input signal disable | \[802\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L802) |
| `TIMER_BREAK1_POLARITY_LOW` | `((uint32_t)0x00000000U)` | BREAK1 input signal polarity is low | \[805\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L805) |
| `TIMER_BREAK1_POLARITY_HIGH` | `((uint32_t)TIMER_CCHP_BRK1P)` | BREAK1 input signal polarity is high | \[806\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L806) |
| `TIMER_BREAK0_RELEASE` | `((uint32_t)TIMER_CCHP_BRK0REL)` | BREAK0 input is released | \[809\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L809) |
| `TIMER_BREAK0_UNRELEASE` | `((uint32_t)0x00000000U)` | BREAK0 input is unreleased | \[810\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L810) |
| `TIMER_BREAK1_RELEASE` | `((uint32_t)TIMER_CCHP_BRK1REL)` | BREAK1 input is released | \[813\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L813) |
| `TIMER_BREAK1_UNRELEASE` | `((uint32_t)0x00000000U)` | BREAK1 input is unreleased | \[814\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L814) |
| `TIMER_BREAK0_LK_ENABLE` | `((uint32_t)TIMER_CCHP_BRK0LK)` | BREAK0 input locked enable | \[817\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L817) |
| `TIMER_BREAK0_LK_DISABLE` | `((uint32_t)0x00000000U)` | BREAK0 input locked disable | \[818\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L818) |
| `TIMER_BREAK1_LK_ENABLE` | `((uint32_t)TIMER_CCHP_BRK1LK)` | BREAK1 input locked enable | \[821\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L821) |
| `TIMER_BREAK1_LK_DISABLE` | `((uint32_t)0x00000000U)` | BREAK1 input locked disable | \[822\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L822) |
| `TIMER_FCCHP_STATE_ENABLE` | `((uint32_t)TIMER_FCCHP0_FCCHP0EN)` | free complementary channel protection enable | \[825\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L825) |
| `TIMER_FCCHP_STATE_DISABLE` | `((uint32_t)0x00000000U)` | free complementary channel protection disable | \[826\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L826) |
| `TIMER_BREAK0` | `((uint16_t)0x0000U)` | TIMER BREAK0 | \[829\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L829) |
| `TIMER_BREAK1` | `((uint16_t)0x0001U)` | TIMER BREAK1 | \[830\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L830) |
| `TIMER_BRKIN0` | `TIMER_AFCTL0_BRK0IN0EN` | BREAKx BRKIN0 alternate function input enable | \[833\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L833) |
| `TIMER_BRKIN1` | `TIMER_AFCTL0_BRK0IN1EN` | BREAKx BRKIN1 alternate function input enable | \[834\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L834) |
| `TIMER_BRKIN2` | `TIMER_AFCTL0_BRK0IN2EN` | BREAKx BRKIN2 alternate function input enable | \[835\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L835) |
| `TIMER_BRKCMP0` | `TIMER_AFCTL0_BRK0CMP0EN` | BREAKx CMP0 input enable | \[836\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L836) |
| `TIMER_BRKCMP1` | `TIMER_AFCTL0_BRK0CMP1EN` | BREAKx CMP1 input enable | \[837\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L837) |
| `TIMER_BRKHPDF` | `TIMER_AFCTL0_BRK0HPDFEN` | BREAKx HPDF input enable | \[838\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L838) |
| `TIMER_BRKIN0P` | `TIMER_AFCTL0_BRK0IN0P` | BREAKx BRKIN0 polarity | \[841\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L841) |
| `TIMER_BRKIN1P` | `TIMER_AFCTL0_BRK0IN1P` | BREAKx BRKIN1 polarity | \[842\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L842) |
| `TIMER_BRKIN2P` | `TIMER_AFCTL0_BRK0IN2P` | BREAKx BRKIN2 polarity | \[843\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L843) |
| `TIMER_BRKCMP0P` | `TIMER_AFCTL0_BRK0CMP0P` | BREAKx CMP0 polarity | \[844\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L844) |
| `TIMER_BRKCMP1P` | `TIMER_AFCTL0_BRK0CMP1P` | BREAKx CMP1 polarity | \[845\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L845) |
| `TIMER_BRKIN_POLARITY_LOW` | `((uint16_t)0x0000U)` | TIMER break external input signal will not be inverted | \[848\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L848) |
| `TIMER_BRKIN_POLARITY_HIGH` | `((uint16_t)0x0001U)` | TIMER break external input signal will be inverted | \[849\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L849) |
| `TIMER_CH_0` | `((uint16_t)0x0000U)` | TIMER channel 0 | \[852\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L852) |
| `TIMER_CH_1` | `((uint16_t)0x0001U)` | TIMER channel 1 | \[853\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L853) |
| `TIMER_CH_2` | `((uint16_t)0x0002U)` | TIMER channel 2 | \[854\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L854) |
| `TIMER_CH_3` | `((uint16_t)0x0003U)` | TIMER channel 3 | \[855\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L855) |
| `TIMER_MCH_0` | `((uint16_t)0x0010U)` | TIMER multi mode channel 0 | \[856\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L856) |
| `TIMER_MCH_1` | `((uint16_t)0x0011U)` | TIMER multi mode channel 1 | \[857\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L857) |
| `TIMER_MCH_2` | `((uint16_t)0x0012U)` | TIMER multi mode channel 2 | \[858\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L858) |
| `TIMER_MCH_3` | `((uint16_t)0x0013U)` | TIMER multi mode channel 3 | \[859\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L859) |
| `TIMER_CCX_ENABLE` | `((uint16_t)0x0001U)` | channel enable | \[862\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L862) |
| `TIMER_CCX_DISABLE` | `((uint16_t)0x0000U)` | channel disable | \[863\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L863) |
| `TIMER_CCXN_ENABLE` | `((uint16_t)0x0004U)` | channel complementary enable | \[866\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L866) |
| `TIMER_CCXN_DISABLE` | `((uint16_t)0x0000U)` | channel complementary disable | \[867\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L867) |
| `TIMER_MCCX_ENABLE` | `((uint16_t)0x0004U)` | multi mode channel enable | \[870\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L870) |
| `TIMER_MCCX_DISABLE` | `((uint16_t)0x0000U)` | multi mode channel disable | \[871\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L871) |
| `TIMER_OC_POLARITY_HIGH` | `((uint16_t)0x0000U)` | channel output polarity is high | \[874\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L874) |
| `TIMER_OC_POLARITY_LOW` | `((uint16_t)0x0002U)` | channel output polarity is low | \[875\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L875) |
| `TIMER_OCN_POLARITY_HIGH` | `((uint16_t)0x0000U)` | channel complementary output polarity is high | \[878\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L878) |
| `TIMER_OCN_POLARITY_LOW` | `((uint16_t)0x0008U)` | channel complementary output polarity is low | \[879\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L879) |
| `TIMER_OMC_POLARITY_HIGH` | `((uint16_t)0x0000U)` | multi mode channel output polarity is high | \[882\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L882) |
| `TIMER_OMC_POLARITY_LOW` | `((uint16_t)0x0001U)` | multi mode channel output polarity is low | \[883\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L883) |
| `TIMER_OC_IDLE_STATE_HIGH` | `((uint16_t)0x0100U)` | idle state of channel output is high | \[886\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L886) |
| `TIMER_OC_IDLE_STATE_LOW` | `((uint16_t)0x0000U)` | idle state of channel output is low | \[887\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L887) |
| `TIMER_OCN_IDLE_STATE_HIGH` | `((uint16_t)0x0200U)` | idle state of channel complementary output is high | \[890\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L890) |
| `TIMER_OCN_IDLE_STATE_LOW` | `((uint16_t)0x0000U)` | idle state of channel complementary output is low | \[891\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L891) |
| `TIMER_OMC_IDLE_STATE_HIGH` | `((uint16_t)0x0100U)` | idle state of multi mode channel output is high | \[894\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L894) |
| `TIMER_OMC_IDLE_STATE_LOW` | `((uint16_t)0x0000U)` | idle state of multi mode channel output is low | \[895\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L895) |
| `TIMER_OC_MODE_TIMING` | `((uint32_t)0x00000000U)` | timing mode | \[898\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L898) |
| `TIMER_OC_MODE_ACTIVE` | `((uint32_t)0x00000010U)` | active mode | \[899\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L899) |
| `TIMER_OC_MODE_INACTIVE` | `((uint32_t)0x00000020U)` | inactive mode | \[900\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L900) |
| `TIMER_OC_MODE_TOGGLE` | `((uint32_t)0x00000030U)` | toggle mode | \[901\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L901) |
| `TIMER_OC_MODE_LOW` | `((uint32_t)0x00000040U)` | force low mode | \[902\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L902) |
| `TIMER_OC_MODE_HIGH` | `((uint32_t)0x00000050U)` | force high mode | \[903\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L903) |
| `TIMER_OC_MODE_PWM0` | `((uint32_t)0x00000060U)` | PWM mode 0 | \[904\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L904) |
| `TIMER_OC_MODE_PWM1` | `((uint32_t)0x00000070U)` | PWM mode 1 | \[905\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L905) |
| `TIMER_OC_MODE_DSPM0` | `((uint32_t)0x00010000U)` | delayable SPM mode 0 | \[906\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L906) |
| `TIMER_OC_MODE_DSPM1` | `((uint32_t)0x00010010U)` | delayable SPM mode 1 | \[907\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L907) |
| `TIMER_OC_SHADOW_ENABLE` | `((uint16_t)0x0008U)` | channel output compare shadow enable | \[910\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L910) |
| `TIMER_OC_SHADOW_DISABLE` | `((uint16_t)0x0000U)` | channel output compare shadow disable | \[911\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L911) |
| `TIMER_OC_CLEAR_ENABLE` | `((uint16_t)0x0080U)` | channel output clear function enable | \[914\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L914) |
| `TIMER_OC_CLEAR_DISABLE` | `((uint16_t)0x0000U)` | channel output clear function disable | \[915\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L915) |
| `CTL1_CCUC(regval)` | `((BIT(2) & ((uint32_t)(regval) << 2U)) \| (BITS(30,31) & ((uint32_t)(regval) << 29U)))` | — | \[918\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L918) |
| `TIMER_UPDATECTL_CCU` | `CTL1_CCUC(0)` | the shadow registers update by when CMTG bit is set | \[919\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L919) |
| `TIMER_UPDATECTL_CCUTRI` | `CTL1_CCUC(1)` | the shadow registers update by when CMTG bit is set or an rising edge of TRGI occurs | \[920\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L920) |
| `TIMER_UPDATECTL_CCUOVER` | `CTL1_CCUC(4)` | the shadow registers update by when the overflow event occurs | \[921\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L921) |
| `TIMER_UPDATECTL_CCUUNDER` | `CTL1_CCUC(5)` | the shadow registers update by when the underflow event occurs | \[922\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L922) |
| `TIMER_UPDATECTL_CCUOVERUNDER` | `CTL1_CCUC(6)` | the shadow registers update by when the overflow or underflow event occurs | \[923\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L923) |
| `TIMER_IC_POLARITY_RISING` | `((uint16_t)0x0000U)` | input capture rising edge | \[926\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L926) |
| `TIMER_IC_POLARITY_FALLING` | `((uint16_t)0x0002U)` | input capture falling edge | \[927\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L927) |
| `TIMER_IC_POLARITY_BOTH_EDGE` | `((uint16_t)0x000AU)` | input capture both edge | \[928\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L928) |
| `TIMER_IC_SELECTION_DIRECTTI` | `((uint16_t)0x0001U)` | channel n is configured as input and icy is mapped on CIy / CINy | \[931\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L931) |
| `TIMER_IC_SELECTION_INDIRECTTI` | `((uint16_t)0x0002U)` | channel n is configured as input and icy is mapped on opposite input | \[932\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L932) |
| `TIMER_IC_SELECTION_ITS` | `((uint16_t)0x0003U)` | channel n is configured as input and icy is mapped on ITS | \[933\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L933) |
| `TIMER_IC_SELECTION_PAIR` | `((uint16_t)0x0004U)` | channel n is configured as input and icy is mapped on the other channel of same pair | \[934\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L934) |
| `TIMER_IC_PSC_DIV1` | `((uint16_t)0x0000U)` | no prescaler | \[937\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L937) |
| `TIMER_IC_PSC_DIV2` | `((uint16_t)0x0004U)` | divided by 2 | \[938\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L938) |
| `TIMER_IC_PSC_DIV4` | `((uint16_t)0x0008U)` | divided by 4 | \[939\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L939) |
| `TIMER_IC_PSC_DIV8` | `((uint16_t)0x000CU)` | divided by 8 | \[940\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L940) |
| `CTL1_MMC0(regval)` | `(BITS(4,6) & ((uint32_t)(regval) << 4U))` | — | \[943\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L943) |
| `TIMER_TRI_OUT0_SRC_RESET` | `CTL1_MMC0(0)` | the UPG bit as trigger output 0 | \[944\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L944) |
| `TIMER_TRI_OUT0_SRC_ENABLE` | `CTL1_MMC0(1)` | the counter enable signal as trigger output 0 | \[945\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L945) |
| `TIMER_TRI_OUT0_SRC_UPDATE` | `CTL1_MMC0(2)` | update event as trigger output 0 | \[946\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L946) |
| `TIMER_TRI_OUT0_SRC_CH0` | `CTL1_MMC0(3)` | a capture or a compare match occurred in channel 0 as trigger output 0 | \[947\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L947) |
| `TIMER_TRI_OUT0_SRC_O0CPRE` | `CTL1_MMC0(4)` | O0CPRE as trigger output 0 | \[948\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L948) |
| `TIMER_TRI_OUT0_SRC_O1CPRE` | `CTL1_MMC0(5)` | O1CPRE as trigger output 0 | \[949\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L949) |
| `TIMER_TRI_OUT0_SRC_O2CPRE` | `CTL1_MMC0(6)` | O2CPRE as trigger output 0 | \[950\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L950) |
| `TIMER_TRI_OUT0_SRC_O3CPRE` | `CTL1_MMC0(7)` | O3CPRE as trigger output 0 | \[951\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L951) |
| `CTL1_MMC1(regval)` | `(BITS(20,22) & ((uint32_t)(regval) << 20U))` | — | \[954\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L954) |
| `TIMER_TRI_OUT1_SRC_RESET` | `CTL1_MMC1(0)` | the UPG bit as trigger output 1 | \[955\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L955) |
| `TIMER_TRI_OUT1_SRC_ENABLE` | `CTL1_MMC1(1)` | the counter enable signal TIMER_CTL0_CEN as trigger output 1 | \[956\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L956) |
| `TIMER_TRI_OUT1_SRC_UPDATE` | `CTL1_MMC1(2)` | update event as trigger output 1 | \[957\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L957) |
| `TIMER_TRI_OUT1_SRC_CH0` | `CTL1_MMC1(3)` | a capture or a compare match occurred in channel 0 as trigger output 1 | \[958\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L958) |
| `TIMER_TRI_OUT1_SRC_O0CPRE` | `CTL1_MMC1(4)` | O0CPRE as trigger output 1 | \[959\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L959) |
| `TIMER_TRI_OUT1_SRC_O1CPRE` | `CTL1_MMC1(5)` | O1CPRE as trigger output 1 | \[960\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L960) |
| `TIMER_TRI_OUT1_SRC_O2CPRE` | `CTL1_MMC1(6)` | O2CPRE as trigger output 1 | \[961\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L961) |
| `TIMER_TRI_OUT1_SRC_O3CPRE` | `CTL1_MMC1(7)` | O3CPRE as trigger output 1 | \[962\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L962) |
| `TIMER_DECJUMPDEN` | `TIMER_CTL2_DECJDEN` | quadrature decoder signal jump (the two signals jump at the same time) detection enable | \[965\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L965) |
| `TIMER_DECDISCONNECTDEN` | `TIMER_CTL2_DECDISDEN` | quadrature decoder signal disconnection detection enable | \[966\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L966) |
| `TIMER_MASTER_SLAVE_MODE_ENABLE` | `TIMER_SMCFG_MSM` | master slave mode enable | \[969\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L969) |
| `TIMER_MASTER_SLAVE_MODE_DISABLE` | `((uint32_t)0x00000000U)` | master slave mode disable | \[970\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L970) |
| `SMCFG_ETPSC(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12U))` | — | \[973\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L973) |
| `TIMER_EXT_TRI_PSC_OFF` | `SMCFG_ETPSC(0)` | no divided | \[974\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L974) |
| `TIMER_EXT_TRI_PSC_DIV2` | `SMCFG_ETPSC(1)` | divided by 2 | \[975\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L975) |
| `TIMER_EXT_TRI_PSC_DIV4` | `SMCFG_ETPSC(2)` | divided by 4 | \[976\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L976) |
| `TIMER_EXT_TRI_PSC_DIV8` | `SMCFG_ETPSC(3)` | divided by 8 | \[977\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L977) |
| `TIMER_ETP_FALLING` | `TIMER_SMCFG_ETP` | active low or falling edge active | \[980\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L980) |
| `TIMER_ETP_RISING` | `((uint32_t)0x00000000U)` | active high or rising edge active | \[981\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L981) |
| `TIMER_HALLINTERFACE_ENABLE` | `TIMER_CTL1_TI0S` | TIMER hall sensor mode enable | \[984\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L984) |
| `TIMER_HALLINTERFACE_DISABLE` | `((uint32_t)0x00000000U)` | TIMER hall sensor mode disable | \[985\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L985) |
| `TIMER_CHVSEL_ENABLE` | `((uint16_t)TIMER_CFG_CHVSEL)` | write CHxVAL register selection enable | \[988\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L988) |
| `TIMER_CHVSEL_DISABLE` | `((uint16_t)0x0000U)` | write CHxVAL register selection disable | \[989\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L989) |
| `TIMER_OUTSEL_ENABLE` | `((uint16_t)TIMER_CFG_OUTSEL)` | output value selection enable | \[992\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L992) |
| `TIMER_OUTSEL_DISABLE` | `((uint16_t)0x0000U)` | output value selection disable | \[993\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L993) |
| `TIMER_CCUSEL_ENABLE` | `((uint16_t)TIMER_CFG_CCUSEL)` | commutation control shadow register update selection enable | \[996\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L996) |
| `TIMER_CCUSEL_DISABLE` | `((uint16_t)0x0000U)` | commutation control shadow register update selection disable | \[997\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L997) |
| `TIMER_ADD_SHADOW_ENABLE` | `((uint16_t)0x0001U)` | channel additional output shadow state enable | \[1000\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1000) |
| `TIMER_ADD_SHADOW_DISABLE` | `((uint16_t)0x0000U)` | channel additional output shadow state disable | \[1001\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1001) |
| `TIMER_OMC_SHADOW_ENABLE` | `((uint16_t)0x0008U)` | multi mode channel output shadow state enable | \[1004\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1004) |
| `TIMER_OMC_SHADOW_DISABLE` | `((uint16_t)0x0000U)` | multi mode channel output shadow state disable | \[1005\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1005) |
| `TIMER_OMC_CLEAR_ENABLE` | `((uint16_t)0x0080U)` | multi mode channel output clear function enable | \[1008\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1008) |
| `TIMER_OMC_CLEAR_DISABLE` | `((uint16_t)0x0000U)` | multi mode channel output clear function disable | \[1009\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1009) |
| `TIMER_CREP1_ENABLE` | `((uint16_t)TIMER_CFG_CREPSEL)` | the update event rate is depended to TIMERx_CREP1 register | \[1012\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1012) |
| `TIMER_CREP0_ENABLE` | `((uint16_t)0x0000U)` | the update event rate is depended to TIMERx_CREP0 register | \[1013\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1013) |
| `TIMER_PULSE_OUTPUT_NORMAL` | `((uint16_t)0x0000U)` | channel output normal | \[1016\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1016) |
| `TIMER_PULSE_OUTPUT_CNT_UP` | `((uint16_t)0x0001U)` | pulse output only when counting up | \[1017\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1017) |
| `TIMER_PULSE_OUTPUT_CNT_DOWN` | `((uint16_t)0x0002U)` | pulse output only when counting down | \[1018\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1018) |
| `TIMER_PULSE_OUTPUT_CNT_BOTH` | `((uint16_t)0x0003U)` | pulse output when counting up or down | \[1019\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1019) |
| `TIMER_PULSE_OUTPUT_MASK` | `((uint16_t)0x0003U)` | pulse output mode mask | \[1020\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1020) |
| `TIMER_IMC_POLARITY_RISING` | `((uint16_t)0x0000U)` | multi mode channel input capture rising edge | \[1023\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1023) |
| `TIMER_IMC_POLARITY_FALLING` | `((uint16_t)0x0001U)` | multi mode channel input capture falling edge | \[1024\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1024) |
| `TIMER_IMC_POLARITY_BOTH_EDGE` | `((uint16_t)0x0003U)` | multi mode channel input capture both edge | \[1025\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1025) |
| `TIMER_OC_MCH_POLARITY_HIGH` | `((uint16_t)0x0000U)` | channel output polarity is high | \[1028\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1028) |
| `TIMER_OC_MCH_POLARITY_LOW` | `((uint16_t)0x0001U)` | channel output polarity is low | \[1029\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1029) |
| `TIMER_MCH_MODE_INDEPENDENTLY` | `((uint16_t)0x0000U)` | multi mode channel work in independently mode | \[1032\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1032) |
| `TIMER_MCH_MODE_COMPLEMENTARY` | `((uint16_t)0x0003U)` | multi mode channel work in complementary output mode | \[1033\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1033) |
| `TIMER_MCH_MODE_MASK` | `((uint16_t)0x0003U)` | multi mode channel mode mask | \[1034\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_timer.h#L1034) |

## 类型定义

共 7 个 typedef 声明。

### 490 行

```c
typedef enum {VALID_RESET = 0, VALID_SET = 1, INVALID = 2} UPIFBUStatus;
```

### 493 行

```c
typedef struct {
    uint16_t prescaler;                                                             /*!< prescaler value */
    uint16_t alignedmode;                                                           /*!< aligned mode */
    uint16_t counterdirection;                                                      /*!< counter direction */
    uint64_t period;                                                                /*!< period value */
    uint16_t clockdivision;                                                         /*!< clock division value */
    uint32_t repetitioncounter;                                                     /*!< the counter repetition value */
} timer_parameter_struct;
```

### 503 行

```c
typedef struct {
    uint32_t runoffstate;                                                           /*!< run mode off-state */
    uint32_t ideloffstate;                                                          /*!< idle mode off-state */
    uint32_t deadtime;                                                              /*!< dead time */
    uint32_t outputautostate;                                                       /*!< output automatic enable */
    uint32_t protectmode;                                                           /*!< complementary register protect control */
    uint32_t break0state;                                                           /*!< BREAK0 input enable */
    uint32_t break0filter;                                                          /*!< BREAK0 input filter */
    uint32_t break0polarity;                                                        /*!< BREAK0 input polarity */
    uint32_t break0lock;                                                            /*!< BREAK0 input lock */
    uint32_t break0release;                                                         /*!< BREAK0 input release */
    uint32_t break1state;                                                           /*!< BREAK1 input enable */
    uint32_t break1filter;                                                          /*!< BREAK1 input filter */
    uint32_t break1polarity;                                                        /*!< BREAK1 input polarity */
    uint32_t break1lock;                                                            /*!< BREAK1 input lock */
    uint32_t break1release;                                                         /*!< BREAK1 input release */
} timer_break_parameter_struct;
```

### 522 行

```c
typedef struct {
    uint16_t outputstate;                                                           /*!< channel output state */
    uint16_t outputnstate;                                                          /*!< channel complementary output state */
    uint16_t ocpolarity;                                                            /*!< channel output polarity */
    uint16_t ocnpolarity;                                                           /*!< channel complementary output polarity */
    uint16_t ocidlestate;                                                           /*!< idle state of channel output */
    uint16_t ocnidlestate;                                                          /*!< idle state of channel complementary output */
} timer_oc_parameter_struct;
```

### 532 行

```c
typedef struct {
    uint16_t outputmode;                                                            /*!< multi mode channel output mode selection */
    uint16_t outputstate;                                                           /*!< multi mode channel output state */
    uint16_t ocpolarity;                                                            /*!< multi mode channel output polarity */
} timer_omc_parameter_struct;
```

### 539 行

```c
typedef struct {
    uint16_t icpolarity;                                                            /*!< channel input polarity */
    uint16_t icselection;                                                           /*!< channel input mode selection */
    uint16_t icprescaler;                                                           /*!< channel input capture prescaler */
    uint16_t icfilter;                                                              /*!< channel input capture filter control */
} timer_ic_parameter_struct;
```

### 547 行

```c
typedef struct {
    uint32_t freecomstate;                                                          /*!< free complementary channel protection enable */
    uint32_t runoffstate;                                                           /*!< run mode off-state */
    uint32_t ideloffstate;                                                          /*!< idle mode off-state */
    uint32_t deadtime;                                                              /*!< dead time */
} timer_free_complementary_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
