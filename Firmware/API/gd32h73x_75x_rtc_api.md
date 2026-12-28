# GD32H73X 75X RTC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_rtc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h)。
- 实现文件：[gd32h73x_75x_rtc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c)。

## 函数 API

提取到 39 个顶层函数声明/内联函数。

### `rtc_deinit`

```c
ErrStatus rtc_deinit(void);
```

**说明：** reset most of the RTC registers (API_ID(0x0001U))
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:639](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L639)；[gd32h73x_75x_rtc.c:53](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L53)。

### `rtc_init`

```c
ErrStatus rtc_init(rtc_parameter_struct *rtc_initpara_struct);
```

**说明：** initialize RTC registers (API_ID(0x0002U))
**参数：**
- `rtc_initpara_struct` \\[in\\]: pointer to a rtc_parameter_struct structure which contains parameters for
  initialization of the RTC peripheral members of the structure and the member values are shown as below: year: 0x0 -
  0x99(BCD format) month: RTC_JAN, RTC_FEB, RTC_MAR, RTC_APR, RTC_MAY, RTC_JUN, RTC_JUL, RTC_AUG, RTC_SEP, RTC_OCT,
  RTC_NOV, RTC_DEC date: 0x1 - 0x31(BCD format) day_of_week: RTC_MONDAY, RTC_TUESDAY, RTC_WEDNESDAY, RTC_THURSDAY
  RTC_FRIDAY, RTC_SATURDAY, RTC_SUNDAY hour: 0x0 - 0x12(BCD format) or 0x0 - 0x23(BCD format) depending on the RTC
  display_format chose minute: 0x0 - 0x59(BCD format) second: 0x0 - 0x59(BCD format) factor_asyn: 0x0 - 0x7F factor_syn:
  0x0 - 0x7FFF am_pm: RTC_AM, RTC_PM display_format: RTC_24HOUR, RTC_12HOUR
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_rtc.h:641](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L641)；[gd32h73x_75x_rtc.c:150](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L150)。

### `rtc_init_mode_enter`

```c
ErrStatus rtc_init_mode_enter(void);
```

**说明：** enter RTC init mode (API_ID(0x0003U))
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:643](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L643)；[gd32h73x_75x_rtc.c:210](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L210)。

### `rtc_init_mode_exit`

```c
void rtc_init_mode_exit(void);
```

**说明：** exit RTC init mode (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:645](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L645)；[gd32h73x_75x_rtc.c:240](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L240)。

### `rtc_register_sync_wait`

```c
ErrStatus rtc_register_sync_wait(void);
```

**说明：** wait until RTC_TIME and RTC_DATE registers are synchronized with APB clock, and the shadow registers are updated (API_ID(0x0005U))
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:647](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L647)；[gd32h73x_75x_rtc.c:254](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L254)。

### `rtc_current_time_get`

```c
void rtc_current_time_get(rtc_parameter_struct *rtc_initpara_struct);
```

**说明：** get current time and date (API_ID(0x0006U))
**参数：**
- `rtc_initpara_struct` \\[out\\]: pointer to a rtc_parameter_struct structure which contains parameters for
  initialization of the RTC peripheral members of the structure and the member values are shown as below: year: 0x0 -
  0x99(BCD format) month: RTC_JAN, RTC_FEB, RTC_MAR, RTC_APR, RTC_MAY, RTC_JUN, RTC_JUL, RTC_AUG, RTC_SEP, RTC_OCT,
  RTC_NOV, RTC_DEC date: 0x1 - 0x31(BCD format) day_of_week: RTC_MONDAY, RTC_TUESDAY, RTC_WEDNESDAY, RTC_THURSDAY
  RTC_FRIDAY, RTC_SATURDAY, RTC_SUNDAY hour: 0x0 - 0x12(BCD format) or 0x0 - 0x23(BCD format) depending on the RTC
  display_format chose minute: 0x0 - 0x59(BCD format) second: 0x0 - 0x59(BCD format) factor_asyn: 0x0 - 0x7F factor_syn:
  0x0 - 0x7FFF am_pm: RTC_AM, RTC_PM display_format: RTC_24HOUR, RTC_12HOUR
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:650](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L650)；[gd32h73x_75x_rtc.c:307](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L307)。

### `rtc_subsecond_get`

```c
uint32_t rtc_subsecond_get(void);
```

**说明：** get current subsecond value (API_ID(0x0007U))
**返回值：**
- current subsecond value

定义位置：[gd32h73x_75x_rtc.h:652](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L652)；[gd32h73x_75x_rtc.c:343](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L343)。

### `rtc_alarm_config`

```c
void rtc_alarm_config(uint8_t rtc_alarm, rtc_alarm_struct *rtc_alarm_time);
```

**说明：** configure RTC alarm (API_ID(0x0008U))
**参数：**
- `rtc_alarm` \\[in\\]: RTC_ALARM0 or RTC_ALARM1
- `rtc_alarm_time` \\[in\\]: pointer to a rtc_alarm_struct structure which contains parameters for RTC alarm
  configuration members of the structure and the member values are shown as below: alarm_mask: RTC_ALARM_NONE_MASK,
  RTC_ALARM_DATE_MASK, RTC_ALARM_HOUR_MASK RTC_ALARM_MINUTE_MASK, RTC_ALARM_SECOND_MASK, RTC_ALARM_ALL_MASK
  weekday_or_date: RTC_ALARM_DATE_SELECTED, RTC_ALARM_WEEKDAY_SELECTED alarm_day: 1) 0x1 - 0x31(BCD format) if
  RTC_ALARM_DATE_SELECTED is set 2) RTC_MONDAY, RTC_TUESDAY, RTC_WEDNESDAY, RTC_THURSDAY, RTC_FRIDAY, RTC_SATURDAY,
  RTC_SUNDAY if RTC_ALARM_WEEKDAY_SELECTED is set alarm_hour: 0x0 - 0x12(BCD format) or 0x0 - 0x23(BCD format) depending
  on the RTC display_format alarm_minute: 0x0 - 0x59(BCD format) alarm_second: 0x0 - 0x59(BCD format) am_pm: RTC_AM,
  RTC_PM
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:656](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L656)；[gd32h73x_75x_rtc.c:373](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L373)。

### `rtc_alarm_subsecond_config`

```c
void rtc_alarm_subsecond_config(uint8_t rtc_alarm, uint32_t mask_subsecond, uint32_t subsecond);
```

**说明：** configure subsecond of RTC alarm (API_ID(0x0009U))
**参数：**
- `rtc_alarm` \\[in\\]: RTC_ALARM0 or RTC_ALARM1
- `mask_subsecond` \\[in\\]: alarm subsecond mask only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_MSKSSC_0_14: mask alarm subsecond configuration
  - 取值/补充：RTC_MSKSSC_1_14: mask RTC_ALRMXSS_SSC\\[14:1\\], and RTC_ALRMXSS_SSC\\[0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_2_14: mask RTC_ALRMXSS_SSC\\[14:2\\], and RTC_ALRMXSS_SSC\\[1:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_3_14: mask RTC_ALRMXSS_SSC\\[14:3\\], and RTC_ALRMXSS_SSC\\[2:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_4_14: mask RTC_ALRMXSS_SSC\\[14:4\\]\\], and RTC_ALRMXSS_SSC\\[3:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_5_14: mask RTC_ALRMXSS_SSC\\[14:5\\], and RTC_ALRMXSS_SSC\\[4:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_6_14: mask RTC_ALRMXSS_SSC\\[14:6\\], and RTC_ALRMXSS_SSC\\[5:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_7_14: mask RTC_ALRMXSS_SSC\\[14:7\\], and RTC_ALRMXSS_SSC\\[6:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_8_14: mask RTC_ALRMXSS_SSC\\[14:8\\], and RTC_ALRMXSS_SSC\\[7:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_9_14: mask RTC_ALRMXSS_SSC\\[14:9\\], and RTC_ALRMXSS_SSC\\[8:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_10_14: mask RTC_ALRMXSS_SSC\\[14:10\\], and RTC_ALRMXSS_SSC\\[9:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_11_14: mask RTC_ALRMXSS_SSC\\[14:11\\], and RTC_ALRMXSS_SSC\\[10:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_12_14: mask RTC_ALRMXSS_SSC\\[14:12\\], and RTC_ALRMXSS_SSC\\[11:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_13_14: mask RTC_ALRMXSS_SSC\\[14:13\\], and RTC_ALRMXSS_SSC\\[12:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_14: mask RTC_ALRMXSS_SSC\\[14\\], and RTC_ALRMXSS_SSC\\[13:0\\] is to be compared
  - 取值/补充：RTC_MSKSSC_NONE: mask none, and RTC_ALRMXSS_SSC\\[14:0\\] is to be compared
- `subsecond` \\[in\\]: alarm subsecond value(0x000 - 0x7FFF)
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:658](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L658)；[gd32h73x_75x_rtc.c:432](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L432)。

### `rtc_alarm_get`

```c
void rtc_alarm_get(uint8_t rtc_alarm, rtc_alarm_struct *rtc_alarm_time);
```

**说明：** get RTC alarm (API_ID(0x000AU))
**参数：**
- `rtc_alarm` \\[in\\]: RTC_ALARM0 or RTC_ALARM1
- `rtc_alarm_time` \\[out\\]: pointer to a rtc_alarm_struct structure which contains parameters for RTC alarm
  configuration members of the structure and the member values are shown as below: alarm_mask: RTC_ALARM_NONE_MASK,
  RTC_ALARM_DATE_MASK, RTC_ALARM_HOUR_MASK RTC_ALARM_MINUTE_MASK, RTC_ALARM_SECOND_MASK, RTC_ALARM_ALL_MASK
  weekday_or_date: RTC_ALARM_DATE_SELECTED, RTC_ALARM_WEEKDAY_SELECTED alarm_day: 1) 0x1 - 0x31(BCD format) if
  RTC_ALARM_DATE_SELECTED is set 2) RTC_MONDAY, RTC_TUESDAY, RTC_WEDNESDAY, RTC_THURSDAY, RTC_FRIDAY, RTC_SATURDAY,
  RTC_SUNDAY if RTC_ALARM_WEEKDAY_SELECTED is set alarm_hour: 0x0 - 0x12(BCD format) or 0x0 - 0x23(BCD format) depending
  on the RTC display_format alarm_minute: 0x0 - 0x59(BCD format) alarm_second: 0x0 - 0x59(BCD format) am_pm: RTC_AM,
  RTC_PM
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:660](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L660)；[gd32h73x_75x_rtc.c:466](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L466)。

### `rtc_alarm_subsecond_get`

```c
uint32_t rtc_alarm_subsecond_get(uint8_t rtc_alarm);
```

**说明：** get RTC alarm subsecond (API_ID(0x000BU))
**参数：**
- `rtc_alarm` \\[in\\]: RTC_ALARM0 or RTC_ALARM1
**返回值：**
- RTC alarm subsecond value

定义位置：[gd32h73x_75x_rtc.h:662](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L662)；[gd32h73x_75x_rtc.c:499](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L499)。

### `rtc_alarm_enable`

```c
void rtc_alarm_enable(uint8_t rtc_alarm);
```

**说明：** enable RTC alarm (API_ID(0x000CU))
**参数：**
- `rtc_alarm` \\[in\\]: RTC_ALARM0 or RTC_ALARM1
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:664](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L664)；[gd32h73x_75x_rtc.c:516](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L516)。

### `rtc_alarm_disable`

```c
ErrStatus rtc_alarm_disable(uint8_t rtc_alarm);
```

**说明：** disable RTC alarm (API_ID(0x000DU))
**参数：**
- `rtc_alarm` \\[in\\]: RTC_ALARM0 or RTC_ALARM1
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:666](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L666)；[gd32h73x_75x_rtc.c:540](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L540)。

### `rtc_timestamp_enable`

```c
void rtc_timestamp_enable(uint32_t edge);
```

**说明：** enable RTC time-stamp (API_ID(0x000EU))
**参数：**
- `edge` \\[in\\]: specify which edge to detect of time-stamp only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_TIMESTAMP_RISING_EDGE: rising edge is valid event edge for timestamp event
  - 取值/补充：RTC_TIMESTAMP_FALLING_EDGE: falling edge is valid event edge for timestamp event
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:670](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L670)；[gd32h73x_75x_rtc.c:584](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L584)。

### `rtc_timestamp_disable`

```c
void rtc_timestamp_disable(void);
```

**说明：** disable RTC time-stamp (API_ID(0x000FU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:672](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L672)；[gd32h73x_75x_rtc.c:610](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L610)。

### `rtc_timestamp_get`

```c
void rtc_timestamp_get(rtc_timestamp_struct *rtc_timestamp);
```

**说明：** get RTC timestamp time and date (API_ID(0x0011U))
**参数：**
- `rtc_timestamp` \\[out\\]: pointer to a rtc_timestamp_struct structure which contains parameters for RTC time-stamp
  configuration members of the structure and the member values are shown as below: timestamp_month: RTC_JAN, RTC_FEB,
  RTC_MAR, RTC_APR, RTC_MAY, RTC_JUN, RTC_JUL, RTC_AUG, RTC_SEP, RTC_OCT, RTC_NOV, RTC_DEC timestamp_date: 0x1 -
  0x31(BCD format) timestamp_day: RTC_MONDAY, RTC_TUESDAY, RTC_WEDNESDAY, RTC_THURSDAY, RTC_FRIDAY, RTC_SATURDAY,
  RTC_SUNDAY timestamp_hour: 0x0 - 0x12(BCD format) or 0x0 - 0x23(BCD format) depending on the RTC display_format
  timestamp_minute: 0x0 - 0x59(BCD format) timestamp_second: 0x0 - 0x59(BCD format) am_pm: RTC_AM, RTC_PM
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:674](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L674)；[gd32h73x_75x_rtc.c:665](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L665)。

### `rtc_timestamp_internalevent_config`

```c
void rtc_timestamp_internalevent_config(uint32_t mode);
```

**说明：** configure RTC time-stamp internal event (API_ID(0x0010U))
**参数：**
- `mode` \\[in\\]: specify which internal or external event to be detected only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_ITSEN_DISABLE: disable RTC time-stamp internal event
  - 取值/补充：RTC_ITSEN_ENABLE: enable RTC time-stamp internal event
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:676](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L676)；[gd32h73x_75x_rtc.c:632](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L632)。

### `rtc_timestamp_subsecond_get`

```c
uint32_t rtc_timestamp_subsecond_get(void);
```

**说明：** get RTC time-stamp subsecond (API_ID(0x0012U))
**返回值：**
- RTC time-stamp subsecond value

定义位置：[gd32h73x_75x_rtc.h:678](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L678)；[gd32h73x_75x_rtc.c:696](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L696)。

### `rtc_tamper_enable`

```c
void rtc_tamper_enable(rtc_tamper_struct *rtc_tamper);
```

**说明：** enable RTC tamper (API_ID(0x0013U))
**参数：**
- `rtc_tamper` \\[in\\]: pointer to a rtc_tamper_struct structure which contains parameters for RTC tamper configuration
  members of the structure and the member values are shown as below: detecting tamper event can using edge mode or level
  mode (1) using edge mode configuration: tamper_source: RTC_TAMPER0, RTC_TAMPER1 tamper_trigger:
  RTC_TAMPER_TRIGGER_EDGE_RISING, RTC_TAMPER_TRIGGER_EDGE_FALLING tamper_filter: RTC_FLT_EDGE tamper_with_timestamp:
  DISABLE, ENABLE (2) using level mode configuration: tamper_source: RTC_TAMPER0, RTC_TAMPER1
  tamper_trigger:RTC_TAMPER_TRIGGER_LEVEL_LOW, RTC_TAMPER_TRIGGER_LEVEL_HIGH tamper_filter: RTC_FLT_2S, RTC_FLT_4S,
  RTC_FLT_8S tamper_sample_frequency: RTC_FREQ_DIV32768, RTC_FREQ_DIV16384, RTC_FREQ_DIV8192, RTC_FREQ_DIV4096,
  RTC_FREQ_DIV2048, RTC_FREQ_DIV1024, RTC_FREQ_DIV512, RTC_FREQ_DIV256 tamper_precharge_enable: DISABLE, ENABLE
  tamper_precharge_time: RTC_PRCH_1C, RTC_PRCH_2C, RTC_PRCH_4C, RTC_PRCH_8C tamper_with_timestamp: DISABLE, ENABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:681](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L681)；[gd32h73x_75x_rtc.c:725](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L725)。

### `rtc_tamper_disable`

```c
void rtc_tamper_disable(uint32_t source);
```

**说明：** disable RTC tamper (API_ID(0x0014U))
**参数：**
- `source` \\[in\\]: specify which tamper source to be disabled only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_TAMPER0
  - 取值/补充：RTC_TAMPER1
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:683](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L683)；[gd32h73x_75x_rtc.c:784](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L784)。

### `rtc_output_pin_select`

```c
void rtc_output_pin_select(uint32_t outputpin);
```

**说明：** select the RTC output pin (API_ID(0x0015U))
**参数：**
- `outputpin` \\[in\\]: specify the RTC output pin is PC13 or PB2
  - 取值/补充：RTC_OUT_PC13: the RTC output pin is PC13
  - 取值/补充：RTC_OUT_PB2: the RTC output pin is PB2
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:686](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L686)；[gd32h73x_75x_rtc.c:799](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L799)。

### `rtc_alarm_output_config`

```c
void rtc_alarm_output_config(uint32_t source, uint32_t mode);
```

**说明：** configure RTC alarm output source (API_ID(0x0016U))
**参数：**
- `source` \\[in\\]: specify signal to output only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_ALARM0_HIGH: when the  alarm0 flag is set, the output pin is high
  - 取值/补充：RTC_ALARM0_LOW: when the  alarm0 flag is set, the output pin is low
  - 取值/补充：RTC_ALARM1_HIGH: when the  alarm1 flag is set, the output pin is high
  - 取值/补充：RTC_ALARM1_LOW: when the  alarm1 flag is set, the output pin is low
  - 取值/补充：RTC_WAKEUP_HIGH: when the  wakeup flag is set, the output pin is high
  - 取值/补充：RTC_WAKEUP_LOW: when the  wakeup flag is set, the output pin is low
- `mode` \\[in\\]: specify the output pin mode when output alarm signal or auto wakeup signal
  - 取值/补充：RTC_ALARM_OUTPUT_OD: open drain mode
  - 取值/补充：RTC_ALARM_OUTPUT_PP: push pull mode
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:688](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L688)；[gd32h73x_75x_rtc.c:837](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L837)。

### `rtc_calibration_output_config`

```c
void rtc_calibration_output_config(uint32_t source);
```

**说明：** configure RTC calibration output source (API_ID(0x0017U))
**参数：**
- `source` \\[in\\]: specify signal to output
  - 取值/补充：RTC_CALIBRATION_512HZ: when the LSE freqency is 32768Hz and the RTC_PSC is the default value, output 512Hz signal
  - 取值/补充：RTC_CALIBRATION_1HZ: when the LSE freqency is 32768Hz and the RTC_PSC is the default value, output 1Hz signal
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:690](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L690)；[gd32h73x_75x_rtc.c:862](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L862)。

### `rtc_hour_adjust`

```c
void rtc_hour_adjust(uint32_t operation);
```

**说明：** adjust the daylight saving time by adding or substracting one hour from the current time (API_ID(0x0018U))
**参数：**
- `operation` \\[in\\]: hour adjustment operation only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_CTL_A1H: add one hour
  - 取值/补充：RTC_CTL_S1H: substract one hour
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:693](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L693)；[gd32h73x_75x_rtc.c:884](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L884)。

### `rtc_second_adjust`

```c
ErrStatus rtc_second_adjust(uint32_t add, uint32_t minus);
```

**说明：** adjust RTC second or subsecond value of current time (API_ID(0x0019U))
**参数：**
- `add` \\[in\\]: add 1s to current time or not only one parameter can be selected which is shown as below:
  - 取值/补充：RTC_SHIFT_ADD1S_RESET: no effect
  - 取值/补充：RTC_SHIFT_ADD1S_SET: add 1s to current time
- `minus` \\[in\\]: number of subsecond to minus from current time(0x0 - 0x7FFF)
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:695](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L695)；[gd32h73x_75x_rtc.c:908](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L908)。

### `rtc_bypass_shadow_enable`

```c
void rtc_bypass_shadow_enable(void);
```

**说明：** enable RTC bypass shadow registers function (API_ID(0x001AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:698](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L698)；[gd32h73x_75x_rtc.c:943](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L943)。

### `rtc_bypass_shadow_disable`

```c
void rtc_bypass_shadow_disable(void);
```

**说明：** disable RTC bypass shadow registers function (API_ID(0x001BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:700](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L700)；[gd32h73x_75x_rtc.c:961](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L961)。

### `rtc_refclock_detection_enable`

```c
ErrStatus rtc_refclock_detection_enable(void);
```

**说明：** enable RTC reference clock detection function (API_ID(0x001CU))
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_rtc.h:703](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L703)；[gd32h73x_75x_rtc.c:979](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L979)。

### `rtc_refclock_detection_disable`

```c
ErrStatus rtc_refclock_detection_disable(void);
```

**说明：** disable RTC reference clock detection function (API_ID(0x001DU))
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_rtc.h:705](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L705)；[gd32h73x_75x_rtc.c:1008](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1008)。

### `rtc_wakeup_enable`

```c
void rtc_wakeup_enable(void);
```

**说明：** enable RTC auto wakeup function (API_ID(0x001EU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:708](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L708)；[gd32h73x_75x_rtc.c:1037](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1037)。

### `rtc_wakeup_disable`

```c
ErrStatus rtc_wakeup_disable(void);
```

**说明：** disable RTC auto wakeup function (API_ID(0x001FU))
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:710](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L710)；[gd32h73x_75x_rtc.c:1057](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1057)。

### `rtc_wakeup_clock_set`

```c
ErrStatus rtc_wakeup_clock_set(uint8_t wakeup_clock);
```

**说明：** set RTC auto wakeup timer clock (API_ID(0x0020U))
**参数：**
- `wakeup_clock` \\[in\\]
  - 取值/补充：WAKEUP_RTCCK_DIV16: RTC auto wakeup timer clock is RTC clock divided by 16
  - 取值/补充：WAKEUP_RTCCK_DIV8: RTC auto wakeup timer clock is RTC clock divided by 8
  - 取值/补充：WAKEUP_RTCCK_DIV4: RTC auto wakeup timer clock is RTC clock divided by 4
  - 取值/补充：WAKEUP_RTCCK_DIV2: RTC auto wakeup timer clock is RTC clock divided by 2
  - 取值/补充：WAKEUP_CKSPRE: RTC auto wakeup timer clock is ckspre
  - 取值/补充：WAKEUP_CKSPRE_2EXP16: RTC auto wakeup timer clock is ckspre and wakeup timer add 2exp16
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:712](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L712)；[gd32h73x_75x_rtc.c:1099](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1099)。

### `rtc_wakeup_timer_set`

```c
ErrStatus rtc_wakeup_timer_set(uint16_t wakeup_timer);
```

**说明：** set wakeup timer value (API_ID(0x0021U))
**参数：**
- `wakeup_timer` \\[in\\]: 0x0000-0xffff
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:714](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L714)；[gd32h73x_75x_rtc.c:1137](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1137)。

### `rtc_wakeup_timer_get`

```c
uint16_t rtc_wakeup_timer_get(void);
```

**说明：** get wakeup timer value (API_ID(0x0022U))
**返回值：**
- wakeup timer value

定义位置：[gd32h73x_75x_rtc.h:716](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L716)；[gd32h73x_75x_rtc.c:1171](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1171)。

### `rtc_smooth_calibration_config`

```c
ErrStatus rtc_smooth_calibration_config(uint32_t window, uint32_t plus, uint32_t minus);
```

**说明：** configure RTC smooth calibration (API_ID(0x0023U))
**参数：**
- `window` \\[in\\]: select calibration window
  - 取值/补充：RTC_CALIBRATION_WINDOW_32S: 2exp20 RTCCLK cycles, 32s if RTCCLK = 32768 Hz
  - 取值/补充：RTC_CALIBRATION_WINDOW_16S: 2exp19 RTCCLK cycles, 16s if RTCCLK = 32768 Hz
  - 取值/补充：RTC_CALIBRATION_WINDOW_8S: 2exp18 RTCCLK cycles, 8s if RTCCLK = 32768 Hz
- `plus` \\[in\\]: add RTC clock or not
  - 取值/补充：RTC_CALIBRATION_PLUS_SET: add one RTC clock every 2048 RTC clock
  - 取值/补充：RTC_CALIBRATION_PLUS_RESET: no effect
- `minus` \\[in\\]: the RTC clock to minus during the calibration window(0x0 - 0x1FF)
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_rtc.h:719](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L719)；[gd32h73x_75x_rtc.c:1191](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1191)。

### `rtc_interrupt_enable`

```c
void rtc_interrupt_enable(uint32_t interrupt);
```

**说明：** enable specified RTC interrupt (API_ID(0x0024U))
**参数：**
- `interrupt` \\[in\\]: specify which interrupt source to be enabled
  - 取值/补充：RTC_INT_TIMESTAMP: timestamp interrupt
  - 取值/补充：RTC_INT_ALARM0: alarm0 interrupt
  - 取值/补充：RTC_INT_ALARM1: alarm1 interrupt
  - 取值/补充：RTC_INT_TAMP_ALL: tamper detection interrupt
  - 取值/补充：RTC_INT_WAKEUP: wakeup timer interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:722](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L722)；[gd32h73x_75x_rtc.c:1228](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1228)。

### `rtc_interrupt_disable`

```c
void rtc_interrupt_disable(uint32_t interrupt);
```

**说明：** disable specified RTC interrupt (API_ID(0x0025U))
**参数：**
- `interrupt` \\[in\\]: specify which interrupt source to be disabled
  - 取值/补充：RTC_INT_TIMESTAMP: timestamp interrupt
  - 取值/补充：RTC_INT_ALARM0: alarm0 interrupt
  - 取值/补充：RTC_INT_ALARM1: alarm1 interrupt
  - 取值/补充：RTC_INT_TAMP_ALL: tamper detection interrupt
  - 取值/补充：RTC_INT_WAKEUP: wakeup timer interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:724](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L724)；[gd32h73x_75x_rtc.c:1254](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1254)。

### `rtc_flag_get`

```c
FlagStatus rtc_flag_get(uint32_t flag);
```

**说明：** check specified flag (API_ID(0x0026U))
**参数：**
- `flag` \\[in\\]: specify which flag to check
  - 取值/补充：RTC_FLAG_ITS: internal timestamp flag
  - 取值/补充：RTC_FLAG_SCP: smooth calibration pending flag
  - 取值/补充：RTC_FLAG_TP1: RTC tamper 1 detected flag
  - 取值/补充：RTC_FLAG_TP0: RTC tamper 0 detected flag
  - 取值/补充：RTC_FLAG_TSOVR: time-stamp overflow flag
  - 取值/补充：RTC_FLAG_TS: time-stamp flag
  - 取值/补充：RTC_FLAG_ALARM0: alarm0 occurs flag
  - 取值/补充：RTC_FLAG_ALARM1: alarm1 occurs flag
  - 取值/补充：RTC_FLAG_WT: wakeup timer occurs flag
  - 取值/补充：RTC_FLAG_INIT: initialization state flag
  - 取值/补充：RTC_FLAG_RSYN: register synchronization flag
  - 取值/补充：RTC_FLAG_YCM: year configuration mark status flag
  - 取值/补充：RTC_FLAG_SOP: shift function operation pending flag
  - 取值/补充：RTC_FLAG_ALARM0W: alarm0 configuration can be written flag
  - 取值/补充：RTC_FLAG_ALARM1W: alarm1 configuration can be written flag
  - 取值/补充：RTC_FLAG_WTW: wakeup timer can be written flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rtc.h:726](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L726)；[gd32h73x_75x_rtc.c:1291](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1291)。

### `rtc_flag_clear`

```c
void rtc_flag_clear(uint32_t flag);
```

**说明：** clear specified flag (API_ID(0x0027U))
**参数：**
- `flag` \\[in\\]: specify which flag to clear
  - 取值/补充：RTC_FLAG_ITS: internal timestamp flag
  - 取值/补充：RTC_FLAG_TP1: RTC tamper 1 detected flag
  - 取值/补充：RTC_FLAG_TP0: RTC tamper 0 detected flag
  - 取值/补充：RTC_FLAG_TSOVR: time-stamp overflow flag
  - 取值/补充：RTC_FLAG_TS: time-stamp flag
  - 取值/补充：RTC_FLAG_WT: wakeup timer occurs flag
  - 取值/补充：RTC_FLAG_ALARM0: alarm0 occurs flag
  - 取值/补充：RTC_FLAG_ALARM1: alarm1 occurs flag
  - 取值/补充：RTC_FLAG_RSYN: register synchronization flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rtc.h:728](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L728)；[gd32h73x_75x_rtc.c:1316](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtc.c#L1316)。

## 宏、寄存器与常量

共 374 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `RTC` | `RTC_BASE` | RTC base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L41) |
| `RTC_TIME` | `REG32((RTC) + 0x00000000U)` | RTC time of day register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L44) |
| `RTC_DATE` | `REG32((RTC) + 0x00000004U)` | RTC date register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L45) |
| `RTC_CTL` | `REG32((RTC) + 0x00000008U)` | RTC control register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L46) |
| `RTC_STAT` | `REG32((RTC) + 0x0000000CU)` | RTC status register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L47) |
| `RTC_PSC` | `REG32((RTC) + 0x00000010U)` | RTC time prescaler register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L48) |
| `RTC_WUT` | `REG32((RTC) + 0x00000014U)` | RTC wakeup timer regiser | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L49) |
| `RTC_ALRM0TD` | `REG32((RTC) + 0x0000001CU)` | RTC alarm 0 time and date register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L50) |
| `RTC_ALRM1TD` | `REG32((RTC) + 0x00000020U)` | RTC alarm 1 time and date register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L51) |
| `RTC_WPK` | `REG32((RTC) + 0x00000024U)` | RTC write protection key register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L52) |
| `RTC_SS` | `REG32((RTC) + 0x00000028U)` | RTC sub second register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L53) |
| `RTC_SHIFTCTL` | `REG32((RTC) + 0x0000002CU)` | RTC shift function control register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L54) |
| `RTC_TTS` | `REG32((RTC) + 0x00000030U)` | RTC time of timestamp register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L55) |
| `RTC_DTS` | `REG32((RTC) + 0x00000034U)` | RTC date of timestamp register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L56) |
| `RTC_SSTS` | `REG32((RTC) + 0x00000038U)` | RTC sub second of timestamp register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L57) |
| `RTC_HRFC` | `REG32((RTC) + 0x0000003CU)` | RTC high resolution frequency compensation register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L58) |
| `RTC_TAMP` | `REG32((RTC) + 0x00000040U)` | RTC tamper register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L59) |
| `RTC_ALRM0SS` | `REG32((RTC) + 0x00000044U)` | RTC alarm 0 sub second register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L60) |
| `RTC_ALRM1SS` | `REG32((RTC) + 0x00000048U)` | RTC alarm 1 sub second register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L61) |
| `RTC_CFG` | `REG32((RTC) + 0x0000004CU)` | RTC configure register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L62) |
| `RTC_BKP0` | `REG32((RTC) + 0x00000050U)` | RTC backup 0 register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L63) |
| `RTC_BKP1` | `REG32((RTC) + 0x00000054U)` | RTC backup 1 register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L64) |
| `RTC_BKP2` | `REG32((RTC) + 0x00000058U)` | RTC backup 2 register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L65) |
| `RTC_BKP3` | `REG32((RTC) + 0x0000005CU)` | RTC backup 3 register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L66) |
| `RTC_BKP4` | `REG32((RTC) + 0x00000060U)` | RTC backup 4 register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L67) |
| `RTC_BKP5` | `REG32((RTC) + 0x00000064U)` | RTC backup 5 register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L68) |
| `RTC_BKP6` | `REG32((RTC) + 0x00000068U)` | RTC backup 6 register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L69) |
| `RTC_BKP7` | `REG32((RTC) + 0x0000006CU)` | RTC backup 7 register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L70) |
| `RTC_BKP8` | `REG32((RTC) + 0x00000070U)` | RTC backup 8 register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L71) |
| `RTC_BKP9` | `REG32((RTC) + 0x00000074U)` | RTC backup 9 register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L72) |
| `RTC_BKP10` | `REG32((RTC) + 0x00000078U)` | RTC backup 10 register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L73) |
| `RTC_BKP11` | `REG32((RTC) + 0x0000007CU)` | RTC backup 11 register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L74) |
| `RTC_BKP12` | `REG32((RTC) + 0x00000080U)` | RTC backup 12 register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L75) |
| `RTC_BKP13` | `REG32((RTC) + 0x00000084U)` | RTC backup 13 register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L76) |
| `RTC_BKP14` | `REG32((RTC) + 0x00000088U)` | RTC backup 14 register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L77) |
| `RTC_BKP15` | `REG32((RTC) + 0x0000008CU)` | RTC backup 15 register | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L78) |
| `RTC_BKP16` | `REG32((RTC) + 0x00000090U)` | RTC backup 16 register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L79) |
| `RTC_BKP17` | `REG32((RTC) + 0x00000094U)` | RTC backup 17 register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L80) |
| `RTC_BKP18` | `REG32((RTC) + 0x00000098U)` | RTC backup 18 register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L81) |
| `RTC_BKP19` | `REG32((RTC) + 0x0000009CU)` | RTC backup 19 register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L82) |
| `RTC_BKP20` | `REG32((RTC) + 0x000000A0U)` | RTC backup 20 register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L83) |
| `RTC_BKP21` | `REG32((RTC) + 0x000000A4U)` | RTC backup 21 register | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L84) |
| `RTC_BKP22` | `REG32((RTC) + 0x000000A8U)` | RTC backup 22 register | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L85) |
| `RTC_BKP23` | `REG32((RTC) + 0x000000ACU)` | RTC backup 23 register | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L86) |
| `RTC_BKP24` | `REG32((RTC) + 0x000000B0U)` | RTC backup 24 register | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L87) |
| `RTC_BKP25` | `REG32((RTC) + 0x000000B4U)` | RTC backup 25 register | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L88) |
| `RTC_BKP26` | `REG32((RTC) + 0x000000B8U)` | RTC backup 26 register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L89) |
| `RTC_BKP27` | `REG32((RTC) + 0x000000BCU)` | RTC backup 27 register | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L90) |
| `RTC_BKP28` | `REG32((RTC) + 0x000000C0U)` | RTC backup 28 register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L91) |
| `RTC_BKP29` | `REG32((RTC) + 0x000000C4U)` | RTC backup 29 register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L92) |
| `RTC_BKP30` | `REG32((RTC) + 0x000000C8U)` | RTC backup 30 register | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L93) |
| `RTC_BKP31` | `REG32((RTC) + 0x000000CCU)` | RTC backup 31 register | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L94) |
| `RTC_TIME_SCU` | `BITS(0,3)` | second units in BCD code | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L98) |
| `RTC_TIME_SCT` | `BITS(4,6)` | second tens in BCD code | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L99) |
| `RTC_TIME_MNU` | `BITS(8,11)` | minute units in BCD code | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L100) |
| `RTC_TIME_MNT` | `BITS(12,14)` | minute tens in BCD code | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L101) |
| `RTC_TIME_HRU` | `BITS(16,19)` | hour units in BCD code | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L102) |
| `RTC_TIME_HRT` | `BITS(20,21)` | hour tens in BCD code | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L103) |
| `RTC_TIME_PM` | `BIT(22)` | AM/PM notation | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L104) |
| `RTC_DATE_DAYU` | `BITS(0,3)` | date units in BCD code | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L107) |
| `RTC_DATE_DAYT` | `BITS(4,5)` | date tens in BCD code | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L108) |
| `RTC_DATE_MONU` | `BITS(8,11)` | month units in BCD code | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L109) |
| `RTC_DATE_MONT` | `BIT(12)` | month tens in BCD code | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L110) |
| `RTC_DATE_DOW` | `BITS(13,15)` | day of week units | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L111) |
| `RTC_DATE_YRU` | `BITS(16,19)` | year units in BCD code | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L112) |
| `RTC_DATE_YRT` | `BITS(20,23)` | year tens in BCD code | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L113) |
| `RTC_CTL_WTCS` | `BITS(0,2)` | auto wakeup timer clock selection | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L116) |
| `RTC_CTL_TSEG` | `BIT(3)` | valid event edge of time-stamp | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L117) |
| `RTC_CTL_REFEN` | `BIT(4)` | reference clock detection function enable | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L118) |
| `RTC_CTL_BPSHAD` | `BIT(5)` | shadow registers bypass control | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L119) |
| `RTC_CTL_CS` | `BIT(6)` | display format of clock system | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L120) |
| `RTC_CTL_ALRM0EN` | `BIT(8)` | alarm0 function enable | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L121) |
| `RTC_CTL_ALRM1EN` | `BIT(9)` | alarm1 function enable | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L122) |
| `RTC_CTL_WTEN` | `BIT(10)` | auto wakeup timer function enable | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L123) |
| `RTC_CTL_TSEN` | `BIT(11)` | time-stamp function enable | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L124) |
| `RTC_CTL_ALRM0IE` | `BIT(12)` | RTC alarm0 interrupt enable | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L125) |
| `RTC_CTL_ALRM1IE` | `BIT(13)` | RTC alarm1 interrupt enable | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L126) |
| `RTC_CTL_WTIE` | `BIT(14)` | auto wakeup timer interrupt enable | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L127) |
| `RTC_CTL_TSIE` | `BIT(15)` | time-stamp interrupt enable | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L128) |
| `RTC_CTL_A1H` | `BIT(16)` | add 1 hour(summer time change) | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L129) |
| `RTC_CTL_S1H` | `BIT(17)` | subtract 1 hour(winter time change) | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L130) |
| `RTC_CTL_DSM` | `BIT(18)` | daylight saving mark | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L131) |
| `RTC_CTL_COS` | `BIT(19)` | calibration output selection | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L132) |
| `RTC_CTL_OPOL` | `BIT(20)` | output polarity | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L133) |
| `RTC_CTL_OS` | `BITS(21,22)` | output selection | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L134) |
| `RTC_CTL_COEN` | `BIT(23)` | calibration output enable | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L135) |
| `RTC_CTL_ITSEN` | `BIT(24)` | internal timestamp event enable | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L136) |
| `RTC_STAT_ALRM0WF` | `BIT(0)` | alarm0 configuration can be write flag | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L139) |
| `RTC_STAT_ALRM1WF` | `BIT(1)` | alarm1 configuration can be write flag | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L140) |
| `RTC_STAT_WTWF` | `BIT(2)` | wakeup timer can be write flag | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L141) |
| `RTC_STAT_SOPF` | `BIT(3)` | shift function operation pending flag | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L142) |
| `RTC_STAT_YCM` | `BIT(4)` | year configuration mark status flag | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L143) |
| `RTC_STAT_RSYNF` | `BIT(5)` | register synchronization flag | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L144) |
| `RTC_STAT_INITF` | `BIT(6)` | initialization state flag | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L145) |
| `RTC_STAT_INITM` | `BIT(7)` | enter initialization mode | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L146) |
| `RTC_STAT_ALRM0F` | `BIT(8)` | alarm0 occurs flag | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L147) |
| `RTC_STAT_ALRM1F` | `BIT(9)` | alarm1 occurs flag | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L148) |
| `RTC_STAT_WTF` | `BIT(10)` | wakeup timer flag | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L149) |
| `RTC_STAT_TSF` | `BIT(11)` | time-stamp flag | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L150) |
| `RTC_STAT_TSOVRF` | `BIT(12)` | time-stamp overflow flag | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L151) |
| `RTC_STAT_TP0F` | `BIT(13)` | RTC tamp 0 detected flag | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L152) |
| `RTC_STAT_TP1F` | `BIT(15)` | RTC tamp 1 detected flag | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L153) |
| `RTC_STAT_SCPF` | `BIT(16)` | Smooth calibration pending flag | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L154) |
| `RTC_STAT_ITSF` | `BIT(17)` | Internal timestamp flag | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L155) |
| `RTC_PSC_FACTOR_S` | `BITS(0,14)` | synchronous prescaler factor | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L158) |
| `RTC_PSC_FACTOR_A` | `BITS(16,22)` | asynchronous prescaler factor | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L159) |
| `RTC_WUT_WTRV` | `BITS(0,15)` | auto wakeup timer reloads value | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L162) |
| `RTC_ALRMXTD_SCU` | `BITS(0,3)` | second units in BCD code | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L165) |
| `RTC_ALRMXTD_SCT` | `BITS(4,6)` | second tens in BCD code | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L166) |
| `RTC_ALRMXTD_MSKS` | `BIT(7)` | alarm second mask bit | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L167) |
| `RTC_ALRMXTD_MNU` | `BITS(8,11)` | minutes units in BCD code | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L168) |
| `RTC_ALRMXTD_MNT` | `BITS(12,14)` | minutes tens in BCD code | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L169) |
| `RTC_ALRMXTD_MSKM` | `BIT(15)` | alarm minutes mask bit | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L170) |
| `RTC_ALRMXTD_HRU` | `BITS(16,19)` | hour units in BCD code | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L171) |
| `RTC_ALRMXTD_HRT` | `BITS(20,21)` | hour tens in BCD code | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L172) |
| `RTC_ALRMXTD_PM` | `BIT(22)` | AM/PM flag | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L173) |
| `RTC_ALRMXTD_MSKH` | `BIT(23)` | alarm hour mask bit | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L174) |
| `RTC_ALRMXTD_DAYU` | `BITS(24,27)` | date units or week day in BCD code | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L175) |
| `RTC_ALRMXTD_DAYT` | `BITS(28,29)` | date tens in BCD code | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L176) |
| `RTC_ALRMXTD_DOWS` | `BIT(30)` | day of week  selection | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L177) |
| `RTC_ALRMXTD_MSKD` | `BIT(31)` | alarm date mask bit | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L178) |
| `RTC_WPK_WPK` | `BITS(0,7)` | key for write protection | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L181) |
| `RTC_SS_SSC` | `BITS(0,15)` | sub second value | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L184) |
| `RTC_SHIFTCTL_SFS` | `BITS(0,14)` | subtract a fraction of a second | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L187) |
| `RTC_SHIFTCTL_A1S` | `BIT(31)` | one second add | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L188) |
| `RTC_TTS_SCU` | `BITS(0,3)` | second units in BCD code | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L191) |
| `RTC_TTS_SCT` | `BITS(4,6)` | second tens in BCD code | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L192) |
| `RTC_TTS_MNU` | `BITS(8,11)` | minute units in BCD code | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L193) |
| `RTC_TTS_MNT` | `BITS(12,14)` | minute tens in BCD code | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L194) |
| `RTC_TTS_HRU` | `BITS(16,19)` | hour units in BCD code | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L195) |
| `RTC_TTS_HRT` | `BITS(20,21)` | hour tens in BCD code | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L196) |
| `RTC_TTS_PM` | `BIT(22)` | AM/PM notation | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L197) |
| `RTC_DTS_DAYU` | `BITS(0,3)` | date units in BCD code | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L200) |
| `RTC_DTS_DAYT` | `BITS(4,5)` | date tens in BCD code | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L201) |
| `RTC_DTS_MONU` | `BITS(8,11)` | month units in BCD code | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L202) |
| `RTC_DTS_MONT` | `BIT(12)` | month tens in BCD code | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L203) |
| `RTC_DTS_DOW` | `BITS(13,15)` | day of week units | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L204) |
| `RTC_SSTS_SSC` | `BITS(0,15)` | timestamp sub second units | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L207) |
| `RTC_HRFC_CMSK` | `BITS(0,8)` | calibration mask number | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L210) |
| `RTC_HRFC_CWND16` | `BIT(13)` | calibration window select 16 seconds | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L211) |
| `RTC_HRFC_CWND8` | `BIT(14)` | calibration window select 8 seconds | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L212) |
| `RTC_HRFC_FREQI` | `BIT(15)` | increase RTC frequency by 488.5ppm | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L213) |
| `RTC_TAMP_TP0EN` | `BIT(0)` | tamper 0 detection enable | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L216) |
| `RTC_TAMP_TP0EG` | `BIT(1)` | tamper 0 event trigger edge for RTC tamp 0 input | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L217) |
| `RTC_TAMP_TPIE` | `BIT(2)` | enable tamper interrupt | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L218) |
| `RTC_TAMP_TP1EN` | `BIT(5)` | tamper 1 detection enable | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L219) |
| `RTC_TAMP_TP1EG` | `BIT(6)` | tamper 1 event trigger edge for RTC tamp 1 input | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L220) |
| `RTC_TAMP_TPTS` | `BIT(7)` | make tamper function used for timestamp function | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L221) |
| `RTC_TAMP_FREQ` | `BITS(8,10)` | sample frequency of tamper event detection | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L222) |
| `RTC_TAMP_FLT` | `BITS(11,12)` | RTC tamp x filter count setting | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L223) |
| `RTC_TAMP_PRCH` | `BITS(13,14)` | precharge duration time of RTC tamp x | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L224) |
| `RTC_TAMP_DISPU` | `BIT(15)` | RTC tamp x pull up disable bit | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L225) |
| `RTC_ALRM0SS_SSC` | `BITS(0,14)` | alarm0 sub second value | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L228) |
| `RTC_ALRM0SS_MASKSSC` | `BITS(24,27)` | mask control bit of SS | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L229) |
| `RTC_ALRM1SS_SSC` | `BITS(0,14)` | alarm1 sub second value | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L232) |
| `RTC_ALRM1SS_MASKSSC` | `BITS(24,27)` | mask control bit of SS | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L233) |
| `RTC_CFG_OUT2EN` | `BIT(1)` | RTC_OUT is output on PB2 or PC13 | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L236) |
| `RTC_CFG_ALRMOUTTYPE` | `BIT(0)` | RTC_ALARM output is Push-pull output type | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L237) |
| `RTC_BKP0_DATA` | `BITS(0,31)` | backup domain registers | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L240) |
| `RTC_BKP1_DATA` | `BITS(0,31)` | backup domain registers | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L243) |
| `RTC_BKP2_DATA` | `BITS(0,31)` | backup domain registers | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L246) |
| `RTC_BKP3_DATA` | `BITS(0,31)` | backup domain registers | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L249) |
| `RTC_BKP4_DATA` | `BITS(0,31)` | backup domain registers | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L252) |
| `RTC_BKP5_DATA` | `BITS(0,31)` | backup domain registers | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L255) |
| `RTC_BKP6_DATA` | `BITS(0,31)` | backup domain registers | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L258) |
| `RTC_BKP7_DATA` | `BITS(0,31)` | backup domain registers | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L261) |
| `RTC_BKP8_DATA` | `BITS(0,31)` | backup domain registers | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L264) |
| `RTC_BKP9_DATA` | `BITS(0,31)` | backup domain registers | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L267) |
| `RTC_BKP10_DATA` | `BITS(0,31)` | backup domain registers | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L270) |
| `RTC_BKP11_DATA` | `BITS(0,31)` | backup domain registers | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L273) |
| `RTC_BKP12_DATA` | `BITS(0,31)` | backup domain registers | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L276) |
| `RTC_BKP13_DATA` | `BITS(0,31)` | backup domain registers | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L279) |
| `RTC_BKP14_DATA` | `BITS(0,31)` | backup domain registers | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L282) |
| `RTC_BKP15_DATA` | `BITS(0,31)` | backup domain registers | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L285) |
| `RTC_BKP16_DATA` | `BITS(0,31)` | backup domain registers | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L288) |
| `RTC_BKP17_DATA` | `BITS(0,31)` | backup domain registers | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L291) |
| `RTC_BKP18_DATA` | `BITS(0,31)` | backup domain registers | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L294) |
| `RTC_BKP19_DATA` | `BITS(0,31)` | backup domain registers | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L297) |
| `RTC_BKP20_DATA` | `BITS(0,31)` | backup domain registers | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L300) |
| `RTC_BKP21_DATA` | `BITS(0,31)` | backup domain registers | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L303) |
| `RTC_BKP22_DATA` | `BITS(0,31)` | backup domain registers | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L306) |
| `RTC_BKP23_DATA` | `BITS(0,31)` | backup domain registers | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L309) |
| `RTC_BKP24_DATA` | `BITS(0,31)` | backup domain registers | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L312) |
| `RTC_BKP25_DATA` | `BITS(0,31)` | backup domain registers | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L315) |
| `RTC_BKP26_DATA` | `BITS(0,31)` | backup domain registers | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L318) |
| `RTC_BKP27_DATA` | `BITS(0,31)` | backup domain registers | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L321) |
| `RTC_BKP28_DATA` | `BITS(0,31)` | backup domain registers | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L324) |
| `RTC_BKP29_DATA` | `BITS(0,31)` | backup domain registers | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L327) |
| `RTC_BKP30_DATA` | `BITS(0,31)` | backup domain registers | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L330) |
| `RTC_BKP31_DATA` | `BITS(0,31)` | backup domain registers | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L333) |
| `TIME_SC(regval)` | `(BITS(0,6) & ((uint32_t)(regval) << 0))` | write value to RTC_TIME_SC bit field | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L385) |
| `GET_TIME_SC(regval)` | `GET_BITS((regval),0,6)` | get value of RTC_TIME_SC bit field | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L386) |
| `TIME_MN(regval)` | `(BITS(8,14) & ((uint32_t)(regval) << 8))` | write value to RTC_TIME_MN bit field | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L388) |
| `GET_TIME_MN(regval)` | `GET_BITS((regval),8,14)` | get value of RTC_TIME_MN bit field | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L389) |
| `TIME_HR(regval)` | `(BITS(16,21) & ((uint32_t)(regval) << 16))` | write value to RTC_TIME_HR bit field | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L391) |
| `GET_TIME_HR(regval)` | `GET_BITS((regval),16,21)` | get value of RTC_TIME_HR bit field | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L392) |
| `RTC_AM` | `((uint32_t)0x00000000U)` | AM format | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L394) |
| `RTC_PM` | `RTC_TIME_PM` | PM format | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L395) |
| `DATE_DAY(regval)` | `(BITS(0,5) & ((uint32_t)(regval) << 0))` | write value to RTC_DATE_DAY bit field | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L398) |
| `GET_DATE_DAY(regval)` | `GET_BITS((regval),0,5)` | get value of RTC_DATE_DAY bit field | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L399) |
| `DATE_MON(regval)` | `(BITS(8,12) & ((uint32_t)(regval) << 8))` | write value to RTC_DATE_MON bit field | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L401) |
| `GET_DATE_MON(regval)` | `GET_BITS((regval),8,12)` | get value of RTC_DATE_MON bit field | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L402) |
| `RTC_JAN` | `((uint8_t)0x01U)` | Janurary | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L403) |
| `RTC_FEB` | `((uint8_t)0x02U)` | February | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L404) |
| `RTC_MAR` | `((uint8_t)0x03U)` | March | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L405) |
| `RTC_APR` | `((uint8_t)0x04U)` | April | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L406) |
| `RTC_MAY` | `((uint8_t)0x05U)` | May | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L407) |
| `RTC_JUN` | `((uint8_t)0x06U)` | June | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L408) |
| `RTC_JUL` | `((uint8_t)0x07U)` | July | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L409) |
| `RTC_AUG` | `((uint8_t)0x08U)` | August | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L410) |
| `RTC_SEP` | `((uint8_t)0x09U)` | September | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L411) |
| `RTC_OCT` | `((uint8_t)0x10U)` | October | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L412) |
| `RTC_NOV` | `((uint8_t)0x11U)` | November | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L413) |
| `RTC_DEC` | `((uint8_t)0x12U)` | December | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L414) |
| `DATE_DOW(regval)` | `(BITS(13,15) & ((uint32_t)(regval) << 13))` | write value to RTC_DATE_DOW bit field | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L416) |
| `GET_DATE_DOW(regval)` | `GET_BITS((uint32_t)(regval),13,15)` | get value of RTC_DATE_DOW bit field | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L417) |
| `RTC_MONDAY` | `((uint8_t)0x01)` | monday | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L418) |
| `RTC_TUESDAY` | `((uint8_t)0x02)` | tuesday | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L419) |
| `RTC_WEDNESDAY` | `((uint8_t)0x03)` | wednesday | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L420) |
| `RTC_THURSDAY` | `((uint8_t)0x04)` | thursday | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L421) |
| `RTC_FRIDAY` | `((uint8_t)0x05)` | friday | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L422) |
| `RTC_SATURDAY` | `((uint8_t)0x06)` | saturday | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L423) |
| `RTC_SUNDAY` | `((uint8_t)0x07)` | sunday | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L424) |
| `DATE_YR(regval)` | `(BITS(16,23) & ((uint32_t)(regval) << 16))` | write value to RTC_DATE_YR bit field | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L426) |
| `GET_DATE_YR(regval)` | `GET_BITS((regval),16,23)` | get value of RTC_DATE_YR bit field | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L427) |
| `RTC_OUT_PC13` | `((uint32_t)0x00000000U)` | RTC_OUT is connected to PC13 | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L429) |
| `RTC_OUT_PB2` | `RTC_CFG_OUT2EN` | RTC_OUT is connected to PB2 | \[430\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L430) |
| `CTL_OS(regval)` | `(BITS(21,22) & ((uint32_t)(regval) << 21))` | write value to RTC_CTL_OS bit field | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L432) |
| `RTC_OS_DISABLE` | `CTL_OS(0)` | disable output RTC_ALARM | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L433) |
| `RTC_OS_ALARM0` | `CTL_OS(1)` | enable alarm0 flag output | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L434) |
| `RTC_OS_ALARM1` | `CTL_OS(2)` | enable alarm1 flag output | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L435) |
| `RTC_OS_WAKEUP` | `CTL_OS(3)` | enable wakeup flag output | \[436\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L436) |
| `RTC_ITSEN_DISABLE` | `((uint32_t)0x00000000U)` | disable output RTC_ALARM | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L438) |
| `RTC_ITSEN_ENABLE` | `RTC_CTL_ITSEN` | enable alarm0 flag output | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L439) |
| `RTC_CALIBRATION_512HZ` | `RTC_CTL_COEN` | calibration output of 512Hz is enable | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L441) |
| `RTC_CALIBRATION_1HZ` | `(RTC_CTL_COEN \| RTC_CTL_COS)` | calibration output of 1Hz is enable | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L442) |
| `RTC_ALARM0_HIGH` | `RTC_OS_ALARM0` | enable alarm0 flag output with high level | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L443) |
| `RTC_ALARM0_LOW` | `(RTC_OS_ALARM0 \| RTC_CTL_OPOL)` | enable alarm0 flag output with low level | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L444) |
| `RTC_ALARM1_HIGH` | `RTC_OS_ALARM1` | enable alarm1 flag output with high level | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L445) |
| `RTC_ALARM1_LOW` | `(RTC_OS_ALARM1 \| RTC_CTL_OPOL)` | enable alarm1 flag output with low level | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L446) |
| `RTC_WAKEUP_HIGH` | `RTC_OS_WAKEUP` | enable wakeup flag output with high level | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L447) |
| `RTC_WAKEUP_LOW` | `(RTC_OS_WAKEUP \| RTC_CTL_OPOL)` | enable wakeup flag output with low level | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L448) |
| `RTC_24HOUR` | `((uint32_t)0x00000000U)` | 24-hour format | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L450) |
| `RTC_12HOUR` | `RTC_CTL_CS` | 12-hour format | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L451) |
| `RTC_TIMESTAMP_RISING_EDGE` | `((uint32_t)0x00000000U)` | rising edge is valid event edge for time-stamp event | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L453) |
| `RTC_TIMESTAMP_FALLING_EDGE` | `RTC_CTL_TSEG` | falling edge is valid event edge for time-stamp event | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L454) |
| `CTL_WTCS(regval)` | `(BITS(0,2) & ((regval)<< 0))` | — | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L456) |
| `WAKEUP_RTCCK_DIV16` | `CTL_WTCS(0)` | wakeup timer clock is RTC clock divided by 16 | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L457) |
| `WAKEUP_RTCCK_DIV8` | `CTL_WTCS(1)` | wakeup timer clock is RTC clock divided by 8 | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L458) |
| `WAKEUP_RTCCK_DIV4` | `CTL_WTCS(2)` | wakeup timer clock is RTC clock divided by 4 | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L459) |
| `WAKEUP_RTCCK_DIV2` | `CTL_WTCS(3)` | wakeup timer clock is RTC clock divided by 2 | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L460) |
| `WAKEUP_CKSPRE` | `CTL_WTCS(4)` | wakeup timer clock is ckapre | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L461) |
| `WAKEUP_CKSPRE_2EXP16` | `CTL_WTCS(6)` | wakeup timer clock is ckapre and wakeup timer add 2exp16 | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L462) |
| `PSC_FACTOR_S(regval)` | `(BITS(0,14) & ((uint32_t)(regval) << 0))` | write value to RTC_PSC_FACTOR_S bit field | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L465) |
| `GET_PSC_FACTOR_S(regval)` | `GET_BITS((regval),0,14)` | get value of RTC_PSC_FACTOR_S bit field | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L466) |
| `PSC_FACTOR_A(regval)` | `(BITS(16,22) & ((uint32_t)(regval) << 16))` | write value to RTC_PSC_FACTOR_A bit field | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L468) |
| `GET_PSC_FACTOR_A(regval)` | `GET_BITS((regval),16,22)` | get value of RTC_PSC_FACTOR_A bit field | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L469) |
| `ALRMTD_SC(regval)` | `(BITS(0,6) & ((uint32_t)(regval)<< 0))` | write value to RTC_ALRMTD_SC bit field | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L472) |
| `GET_ALRMTD_SC(regval)` | `GET_BITS((regval),0,6)` | get value of RTC_ALRMTD_SC bit field | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L473) |
| `ALRMTD_MN(regval)` | `(BITS(8,14) & ((uint32_t)(regval) << 8))` | write value to RTC_ALRMTD_MN bit field | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L475) |
| `GET_ALRMTD_MN(regval)` | `GET_BITS((regval),8,14)` | get value of RTC_ALRMTD_MN bit field | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L476) |
| `ALRMTD_HR(regval)` | `(BITS(16,21) & ((uint32_t)(regval) << 16))` | write value to RTC_ALRMTD_HR bit field | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L478) |
| `GET_ALRMTD_HR(regval)` | `GET_BITS((regval),16,21)` | get value of RTC_ALRMTD_HR bit field | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L479) |
| `ALRMTD_DAY(regval)` | `(BITS(24,29) & ((uint32_t)(regval) << 24))` | write value to RTC_ALRMTD_DAY bit field | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L481) |
| `GET_ALRMTD_DAY(regval)` | `GET_BITS((regval),24,29)` | get value of RTC_ALRMTD_DAY bit field | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L482) |
| `RTC_ALARM_NONE_MASK` | `((uint32_t)0x00000000U)` | alarm none mask | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L484) |
| `RTC_ALARM_DATE_MASK` | `RTC_ALRMXTD_MSKD` | alarm date mask | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L485) |
| `RTC_ALARM_HOUR_MASK` | `RTC_ALRMXTD_MSKH` | alarm hour mask | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L486) |
| `RTC_ALARM_MINUTE_MASK` | `RTC_ALRMXTD_MSKM` | alarm minute mask | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L487) |
| `RTC_ALARM_SECOND_MASK` | `RTC_ALRMXTD_MSKS` | alarm second mask | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L488) |
| `RTC_ALARM_ALL_MASK` | `(RTC_ALRMXTD_MSKD\|RTC_ALRMXTD_MSKH\|RTC_ALRMXTD_MSKM\|RTC_ALRMXTD_MSKS)` | alarm all mask | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L489) |
| `RTC_ALARM_DATE_SELECTED` | `((uint32_t)0x00000000U)` | alarm date format selected | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L491) |
| `RTC_ALARM_WEEKDAY_SELECTED` | `RTC_ALRMXTD_DOWS` | alarm weekday format selected | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L492) |
| `WPK_WPK(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0))` | write value to RTC_WPK_WPK bit field | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L495) |
| `SS_SSC(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0))` | write value to RTC_SS_SSC bit field | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L498) |
| `SHIFTCTL_SFS(regval)` | `(BITS(0,14) & ((uint32_t)(regval) << 0))` | write value to RTC_SHIFTCTL_SFS bit field | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L501) |
| `RTC_SHIFT_ADD1S_RESET` | `((uint32_t)0x00000000U)` | not add 1 second | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L503) |
| `RTC_SHIFT_ADD1S_SET` | `RTC_SHIFTCTL_A1S` | add one second to the clock | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L504) |
| `TTS_SC(regval)` | `(BITS(0,6) & ((uint32_t)(regval) << 0))` | write value to RTC_TTS_SC bit field | \[507\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L507) |
| `GET_TTS_SC(regval)` | `GET_BITS((regval),0,6)` | get value of RTC_TTS_SC bit field | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L508) |
| `TTS_MN(regval)` | `(BITS(8,14) & ((uint32_t)(regval) << 8))` | write value to RTC_TTS_MN bit field | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L510) |
| `GET_TTS_MN(regval)` | `GET_BITS((regval),8,14)` | get value of RTC_TTS_MN bit field | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L511) |
| `TTS_HR(regval)` | `(BITS(16,21) & ((uint32_t)(regval) << 16))` | write value to RTC_TTS_HR bit field | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L513) |
| `GET_TTS_HR(regval)` | `GET_BITS((regval),16,21)` | get value of RTC_TTS_HR bit field | \[514\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L514) |
| `DTS_DAY(regval)` | `(BITS(0,5) & ((uint32_t)(regval) << 0))` | write value to RTC_DTS_DAY bit field | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L517) |
| `GET_DTS_DAY(regval)` | `GET_BITS((regval),0,5)` | get value of RTC_DTS_DAY bit field | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L518) |
| `DTS_MON(regval)` | `(BITS(8,12) & ((uint32_t)(regval) << 8))` | write value to RTC_DTS_MON bit field | \[520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L520) |
| `GET_DTS_MON(regval)` | `GET_BITS((regval),8,12)` | get value of RTC_DTS_MON bit field | \[521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L521) |
| `DTS_DOW(regval)` | `(BITS(13,15) & ((uint32_t)(regval) << 13))` | write value to RTC_DTS_DOW bit field | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L523) |
| `GET_DTS_DOW(regval)` | `GET_BITS((regval),13,15)` | get value of RTC_DTS_DOW bit field | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L524) |
| `SSTS_SSC(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0))` | write value to RTC_SSTS_SSC bit field | \[527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L527) |
| `HRFC_CMSK(regval)` | `(BITS(0,8) & ((uint32_t)(regval) << 0))` | write value to RTC_HRFC_CMSK bit field | \[530\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L530) |
| `RTC_CALIBRATION_WINDOW_32S` | `((uint32_t)0x00000000U)` | 2exp20 RTCCLK cycles, 32s if RTCCLK = 32768 Hz | \[532\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L532) |
| `RTC_CALIBRATION_WINDOW_16S` | `RTC_HRFC_CWND16` | 2exp19 RTCCLK cycles, 16s if RTCCLK = 32768 Hz | \[533\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L533) |
| `RTC_CALIBRATION_WINDOW_8S` | `RTC_HRFC_CWND8` | 2exp18 RTCCLK cycles, 8s if RTCCLK = 32768 Hz | \[534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L534) |
| `RTC_CALIBRATION_PLUS_SET` | `RTC_HRFC_FREQI` | increase RTC frequency by 488.5ppm | \[536\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L536) |
| `RTC_CALIBRATION_PLUS_RESET` | `((uint32_t)0x00000000U)` | no effect | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L537) |
| `TAMP_PRCH(regval)` | `(BITS(13,14) & ((uint32_t)(regval) << 13))` | write value to RTC_TAMP_PRCH bit field | \[539\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L539) |
| `RTC_PRCH_1C` | `TAMP_PRCH(0)` | 1 RTC clock prechagre time before each sampling | \[540\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L540) |
| `RTC_PRCH_2C` | `TAMP_PRCH(1)` | 2 RTC clock prechagre time before each sampling | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L541) |
| `RTC_PRCH_4C` | `TAMP_PRCH(2)` | 4 RTC clock prechagre time before each sampling | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L542) |
| `RTC_PRCH_8C` | `TAMP_PRCH(3)` | 8 RTC clock prechagre time before each sampling | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L543) |
| `TAMP_FLT(regval)` | `(BITS(11,12) & ((uint32_t)(regval) << 11))` | write value to RTC_TAMP_FLT bit field | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L545) |
| `RTC_FLT_EDGE` | `TAMP_FLT(0)` | detecting tamper event using edge mode. precharge duration is disabled automatically | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L546) |
| `RTC_FLT_2S` | `TAMP_FLT(1)` | detecting tamper event using level mode.2 consecutive valid level samples will make a effective tamper event | \[547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L547) |
| `RTC_FLT_4S` | `TAMP_FLT(2)` | detecting tamper event using level mode.4 consecutive valid level samples will make an effective tamper event | \[548\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L548) |
| `RTC_FLT_8S` | `TAMP_FLT(3)` | detecting tamper event using level mode.8 consecutive valid level samples will make a effective tamper event | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L549) |
| `TAMP_FREQ(regval)` | `(BITS(8,10) & ((uint32_t)(regval) << 8))` | write value to RTC_TAMP_FREQ bit field | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L551) |
| `RTC_FREQ_DIV32768` | `TAMP_FREQ(0)` | sample once every 32768 RTCCLK(1Hz if RTCCLK=32.768KHz) | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L552) |
| `RTC_FREQ_DIV16384` | `TAMP_FREQ(1)` | sample once every 16384 RTCCLK(2Hz if RTCCLK=32.768KHz) | \[553\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L553) |
| `RTC_FREQ_DIV8192` | `TAMP_FREQ(2)` | sample once every 8192 RTCCLK(4Hz if RTCCLK=32.768KHz) | \[554\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L554) |
| `RTC_FREQ_DIV4096` | `TAMP_FREQ(3)` | sample once every 4096 RTCCLK(8Hz if RTCCLK=32.768KHz) | \[555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L555) |
| `RTC_FREQ_DIV2048` | `TAMP_FREQ(4)` | sample once every 2048 RTCCLK(16Hz if RTCCLK=32.768KHz) | \[556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L556) |
| `RTC_FREQ_DIV1024` | `TAMP_FREQ(5)` | sample once every 1024 RTCCLK(32Hz if RTCCLK=32.768KHz) | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L557) |
| `RTC_FREQ_DIV512` | `TAMP_FREQ(6)` | sample once every 512 RTCCLK(64Hz if RTCCLK=32.768KHz) | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L558) |
| `RTC_FREQ_DIV256` | `TAMP_FREQ(7)` | sample once every 256 RTCCLK(128Hz if RTCCLK=32.768KHz) | \[559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L559) |
| `RTC_TAMPER0` | `RTC_TAMP_TP0EN` | tamper 0 detection enable | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L561) |
| `RTC_TAMPER1` | `RTC_TAMP_TP1EN` | tamper 1 detection enable | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L562) |
| `RTC_TAMPER_TRIGGER_EDGE_RISING` | `((uint32_t)0x00000000U)` | tamper detection is in rising edge mode | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L564) |
| `RTC_TAMPER_TRIGGER_EDGE_FALLING` | `RTC_TAMP_TP0EG` | tamper detection is in falling edge mode | \[565\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L565) |
| `RTC_TAMPER_TRIGGER_LEVEL_LOW` | `((uint32_t)0x00000000U)` | tamper detection is in low level mode | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L566) |
| `RTC_TAMPER_TRIGGER_LEVEL_HIGH` | `RTC_TAMP_TP0EG` | tamper detection is in high level mode | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L567) |
| `RTC_TAMPER_TRIGGER_POS` | `((uint32_t)0x00000001U)` | shift position of trigger relative to source | \[569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L569) |
| `RTC_ALARM_OUTPUT_OD` | `((uint32_t)0x00000000U)` | RTC alarm output open-drain mode | \[571\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L571) |
| `RTC_ALARM_OUTPUT_PP` | `RTC_CFG_ALRMOUTTYPE` | RTC alarm output push-pull mode | \[572\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L572) |
| `ALRMXSS_SSC(regval)` | `(BITS(0,14) & ((uint32_t)(regval)<< 0))` | write value to RTC_ALRMXSS_SSC bit field | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L575) |
| `ALRMXSS_MSKSSC(regval)` | `(BITS(24,27) & ((uint32_t)(regval) << 24))` | write value to RTC_ALRMXSS_MSKSSC bit field | \[577\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L577) |
| `RTC_MSKSSC_0_14` | `ALRMXSS_MSKSSC(0)` | mask alarm subsecond configuration | \[578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L578) |
| `RTC_MSKSSC_1_14` | `ALRMXSS_MSKSSC(1)` | mask RTC_ALRMXSS_SSC\\[14:1\\], and RTC_ALRMXSS_SSC\\[0\\] is to be compared | \[579\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L579) |
| `RTC_MSKSSC_2_14` | `ALRMXSS_MSKSSC(2)` | mask RTC_ALRMXSS_SSC\\[14:2\\], and RTC_ALRMXSS_SSC\\[1:0\\] is to be compared | \[580\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L580) |
| `RTC_MSKSSC_3_14` | `ALRMXSS_MSKSSC(3)` | mask RTC_ALRMXSS_SSC\\[14:3\\], and RTC_ALRMXSS_SSC\\[2:0\\] is to be compared | \[581\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L581) |
| `RTC_MSKSSC_4_14` | `ALRMXSS_MSKSSC(4)` | mask RTC_ALRMXSS_SSC\\[14:4\\]\\], and RTC_ALRMXSS_SSC\\[3:0\\] is to be compared | \[582\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L582) |
| `RTC_MSKSSC_5_14` | `ALRMXSS_MSKSSC(5)` | mask RTC_ALRMXSS_SSC\\[14:5\\], and RTC_ALRMXSS_SSC\\[4:0\\] is to be compared | \[583\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L583) |
| `RTC_MSKSSC_6_14` | `ALRMXSS_MSKSSC(6)` | mask RTC_ALRMXSS_SSC\\[14:6\\], and RTC_ALRMXSS_SSC\\[5:0\\] is to be compared | \[584\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L584) |
| `RTC_MSKSSC_7_14` | `ALRMXSS_MSKSSC(7)` | mask RTC_ALRMXSS_SSC\\[14:7\\], and RTC_ALRMXSS_SSC\\[6:0\\] is to be compared | \[585\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L585) |
| `RTC_MSKSSC_8_14` | `ALRMXSS_MSKSSC(8)` | mask RTC_ALRMXSS_SSC\\[14:8\\], and RTC_ALRMXSS_SSC\\[7:0\\] is to be compared | \[586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L586) |
| `RTC_MSKSSC_9_14` | `ALRMXSS_MSKSSC(9)` | mask RTC_ALRMXSS_SSC\\[14:9\\], and RTC_ALRMXSS_SSC\\[8:0\\] is to be compared | \[587\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L587) |
| `RTC_MSKSSC_10_14` | `ALRMXSS_MSKSSC(10)` | mask RTC_ALRMXSS_SSC\\[14:10\\], and RTC_ALRMXSS_SSC\\[9:0\\] is to be compared | \[588\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L588) |
| `RTC_MSKSSC_11_14` | `ALRMXSS_MSKSSC(11)` | mask RTC_ALRMXSS_SSC\\[14:11\\], and RTC_ALRMXSS_SSC\\[10:0\\] is to be compared | \[589\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L589) |
| `RTC_MSKSSC_12_14` | `ALRMXSS_MSKSSC(12)` | mask RTC_ALRMXSS_SSC\\[14:12\\], and RTC_ALRMXSS_SSC\\[11:0\\] is to be compared | \[590\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L590) |
| `RTC_MSKSSC_13_14` | `ALRMXSS_MSKSSC(13)` | mask RTC_ALRMXSS_SSC\\[14:13\\], and RTC_ALRMXSS_SSC\\[12:0\\] is to be compared | \[591\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L591) |
| `RTC_MSKSSC_14` | `ALRMXSS_MSKSSC(14)` | mask RTC_ALRMXSS_SSC\\[14\\], and RTC_ALRMXSS_SSC\\[13:0\\] is to be compared | \[592\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L592) |
| `RTC_MSKSSC_NONE` | `ALRMXSS_MSKSSC(15)` | mask none, and RTC_ALRMXSS_SSC\\[14:0\\] is to be compared | \[593\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L593) |
| `RTC_INT_TIMESTAMP` | `RTC_CTL_TSIE` | time-stamp interrupt enable | \[596\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L596) |
| `RTC_INT_ALARM0` | `RTC_CTL_ALRM0IE` | RTC alarm0 interrupt enable | \[597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L597) |
| `RTC_INT_ALARM1` | `RTC_CTL_ALRM1IE` | RTC alarm1 interrupt enable | \[598\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L598) |
| `RTC_INT_TAMP_ALL` | `RTC_TAMP_TPIE` | tamper detection interrupt enable | \[599\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L599) |
| `RTC_INT_WAKEUP` | `RTC_CTL_WTIE` | RTC wakeup timer interrupt enable | \[600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L600) |
| `RTC_UNLOCK_KEY1` | `((uint8_t)0xCAU)` | RTC unlock key1 | \[603\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L603) |
| `RTC_UNLOCK_KEY2` | `((uint8_t)0x53U)` | RTC unlock key2 | \[604\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L604) |
| `RTC_LOCK_KEY` | `((uint8_t)0xFFU)` | RTC lock key | \[605\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L605) |
| `RTC_REGISTER_RESET` | `((uint32_t)0x00000000U)` | RTC common register reset value | \[608\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L608) |
| `RTC_DATE_RESET` | `((uint32_t)0x00002101U)` | RTC_DATE register reset value | \[609\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L609) |
| `RTC_STAT_RESET` | `((uint32_t)0x00000007U)` | RTC_STAT register reset value | \[610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L610) |
| `RTC_PSC_RESET` | `((uint32_t)0x007F00FFU)` | RTC_PSC register reset value | \[611\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L611) |
| `RTC_WUT_RESET` | `((uint32_t)0x0000FFFFU)` | RTC_WUT register reset value | \[612\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L612) |
| `RTC_ALARM0` | `((uint8_t)0x01U)` | RTC alarm 0 | \[615\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L615) |
| `RTC_ALARM1` | `((uint8_t)0x02U)` | RTC alarm 1 | \[616\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L616) |
| `RTC_FLAG_ALARM0W` | `RTC_STAT_ALRM0WF` | alarm0 configuration can be write flag | \[619\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L619) |
| `RTC_FLAG_ALARM1W` | `RTC_STAT_ALRM1WF` | alarm1 configuration can be write flag | \[620\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L620) |
| `RTC_FLAG_WTW` | `RTC_STAT_WTWF` | wakeup timer can be write flag | \[621\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L621) |
| `RTC_FLAG_SOP` | `RTC_STAT_SOPF` | shift function operation pending flag | \[622\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L622) |
| `RTC_FLAG_YCM` | `RTC_STAT_YCM` | year parameter configured event flag | \[623\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L623) |
| `RTC_FLAG_RSYN` | `RTC_STAT_RSYNF` | registers synchronized flag | \[624\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L624) |
| `RTC_FLAG_INIT` | `RTC_STAT_INITF` | init mode event flag | \[625\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L625) |
| `RTC_FLAG_SCP` | `RTC_STAT_SCPF` | smooth calibration pending flag | \[626\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L626) |
| `RTC_FLAG_ALARM0` | `RTC_STAT_ALRM0F` | alarm0 occurs flag | \[627\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L627) |
| `RTC_FLAG_ALARM1` | `RTC_STAT_ALRM1F` | alarm1 occurs flag | \[628\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L628) |
| `RTC_FLAG_WT` | `RTC_STAT_WTF` | wakeup timer occurs flag | \[629\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L629) |
| `RTC_FLAG_TS` | `RTC_STAT_TSF` | time-stamp flag | \[630\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L630) |
| `RTC_FLAG_TSOVR` | `RTC_STAT_TSOVRF` | time-stamp overflow flag | \[631\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L631) |
| `RTC_FLAG_TP0` | `RTC_STAT_TP0F` | RTC tamper 0 detected flag | \[632\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L632) |
| `RTC_FLAG_TP1` | `RTC_STAT_TP1F` | RTC tamper 2 detected flag | \[633\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L633) |
| `RTC_FLAG_ITS` | `RTC_STAT_ITSF` | Internal timestamp flag | \[634\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtc.h#L634) |

## 类型定义

共 4 个 typedef 声明。

### 337 行

```c
typedef struct {
    uint8_t year;                                                                      /*!< RTC year value: 0x0 - 0x99(BCD format) */
    uint8_t month;                                                                     /*!< RTC month value */
    uint8_t date;                                                                      /*!< RTC date value: 0x1 - 0x31(BCD format) */
    uint8_t day_of_week;                                                               /*!< RTC weekday value */
    uint8_t hour;                                                                      /*!< RTC hour value */
    uint8_t minute;                                                                    /*!< RTC minute value: 0x0 - 0x59(BCD format) */
    uint8_t second;                                                                    /*!< RTC second value: 0x0 - 0x59(BCD format) */
    uint16_t factor_asyn;                                                              /*!< RTC asynchronous prescaler value: 0x0 - 0x7F */
    uint16_t factor_syn;                                                               /*!< RTC synchronous prescaler value: 0x0 - 0x7FFF */
    uint32_t am_pm;                                                                    /*!< RTC AM/PM value */
    uint32_t display_format;                                                           /*!< RTC time notation */
} rtc_parameter_struct;
```

### 352 行

```c
typedef struct {
    uint32_t alarm_mask;                                                               /*!< RTC alarm mask */
    uint32_t weekday_or_date;                                                          /*!< specify RTC alarm is on date or weekday */
    uint8_t alarm_day;                                                                 /*!< RTC alarm date or weekday value*/
    uint8_t alarm_hour;                                                                /*!< RTC alarm hour value */
    uint8_t alarm_minute;                                                              /*!< RTC alarm minute value: 0x0 - 0x59(BCD format) */
    uint8_t alarm_second;                                                              /*!< RTC alarm second value: 0x0 - 0x59(BCD format) */
    uint32_t am_pm;                                                                    /*!< RTC alarm AM/PM value */
} rtc_alarm_struct;
```

### 363 行

```c
typedef struct {
    uint8_t timestamp_month;                                                           /*!< RTC time-stamp month value */
    uint8_t timestamp_date;                                                            /*!< RTC time-stamp date value: 0x1 - 0x31(BCD format) */
    uint8_t timestamp_day;                                                             /*!< RTC time-stamp weekday value */
    uint8_t timestamp_hour;                                                            /*!< RTC time-stamp hour value */
    uint8_t timestamp_minute;                                                          /*!< RTC time-stamp minute value: 0x0 - 0x59(BCD format) */
    uint8_t timestamp_second;                                                          /*!< RTC time-stamp second value: 0x0 - 0x59(BCD format) */
    uint32_t am_pm;                                                                    /*!< RTC time-stamp AM/PM value */
} rtc_timestamp_struct;
```

### 374 行

```c
typedef struct {
    uint32_t tamper_source;                                                            /*!< RTC tamper source */
    uint32_t tamper_trigger;                                                           /*!< RTC tamper trigger */
    uint32_t tamper_filter;                                                            /*!< RTC tamper consecutive samples needed during a voltage level detection */
    uint32_t tamper_sample_frequency;                                                  /*!< RTC tamper sampling frequency during a voltage level detection */
    ControlStatus tamper_precharge_enable;                                             /*!< RTC tamper precharge feature during a voltage level detection */
    uint32_t tamper_precharge_time;                                                    /*!< RTC tamper precharge duration if precharge feature is enabled */
    ControlStatus tamper_with_timestamp;                                               /*!< RTC tamper time-stamp feature */
} rtc_tamper_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
