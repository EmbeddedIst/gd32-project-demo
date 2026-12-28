# GD32H73X 75X CTC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_ctc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h)。
- 实现文件：[gd32h73x_75x_ctc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c)。

## 函数 API

提取到 21 个顶层函数声明/内联函数。

### `ctc_deinit`

```c
void ctc_deinit(void);
```

**说明：** reset CTC clock trim controller (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:135](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L135)；[gd32h73x_75x_ctc.c:54](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L54)。

### `ctc_counter_enable`

```c
void ctc_counter_enable(void);
```

**说明：** enable CTC trim counter (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:138](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L138)；[gd32h73x_75x_ctc.c:67](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L67)。

### `ctc_counter_disable`

```c
void ctc_counter_disable(void);
```

**说明：** disable CTC trim counter (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:140](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L140)；[gd32h73x_75x_ctc.c:78](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L78)。

### `ctc_irc48m_trim_value_config`

```c
void ctc_irc48m_trim_value_config(uint8_t trim_value);
```

**说明：** configure the IRC48M trim value (API_ID(0x0004U))
**参数：**
- `trim_value` \\[in\\]: 8-bit IRC48M trim value
  - 取值/补充：0x00 - 0x3F
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:143](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L143)；[gd32h73x_75x_ctc.c:90](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L90)。

### `ctc_software_refsource_pulse_generate`

```c
void ctc_software_refsource_pulse_generate(void);
```

**说明：** generate software reference source sync pulse (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:145](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L145)；[gd32h73x_75x_ctc.c:104](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L104)。

### `ctc_hardware_trim_mode_config`

```c
void ctc_hardware_trim_mode_config(uint32_t hardmode);
```

**说明：** configure hardware automatically trim mode (API_ID(0x0006U))
**参数：**
- `hardmode` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_HARDWARE_TRIM_MODE_ENABLE: hardware automatically trim mode enable
  - 取值/补充：CTC_HARDWARE_TRIM_MODE_DISABLE: hardware automatically trim mode disable
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:147](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L147)；[gd32h73x_75x_ctc.c:118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L118)。

### `ctc_refsource_polarity_config`

```c
void ctc_refsource_polarity_config(uint32_t polarity);
```

**说明：** configure reference signal source polarity  (API_ID(0x0007U))
**参数：**
- `polarity` \\[in\\]: reference signal source edge only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_REFSOURCE_POLARITY_FALLING: reference signal source polarity is falling edge
  - 取值/补充：CTC_REFSOURCE_POLARITY_RISING: reference signal source polarity is rising edge
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:150](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L150)；[gd32h73x_75x_ctc.c:133](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L133)。

### `ctc_refsource_signal_select`

```c
void ctc_refsource_signal_select(uint32_t refs);
```

**说明：** select reference signal source (API_ID(0x0008U))
**参数：**
- `refs` \\[in\\]: reference signal source only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_REFSOURCE_GPIO: GPIO is selected
  - 取值/补充：CTC_REFSOURCE_LXTAL: LXTAL is selected
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:152](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L152)；[gd32h73x_75x_ctc.c:148](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L148)。

### `ctc_refsource_prescaler_config`

```c
void ctc_refsource_prescaler_config(uint32_t prescaler);
```

**说明：** configure reference signal source prescaler (API_ID(0x0009U))
**参数：**
- `prescaler` \\[in\\]: reference signal source prescaler only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_REFSOURCE_PSC_OFF: reference signal not divided
  - 取值/补充：CTC_REFSOURCE_PSC_DIV2: reference signal divided by 2
  - 取值/补充：CTC_REFSOURCE_PSC_DIV4: reference signal divided by 4
  - 取值/补充：CTC_REFSOURCE_PSC_DIV8: reference signal divided by 8
  - 取值/补充：CTC_REFSOURCE_PSC_DIV16: reference signal divided by 16
  - 取值/补充：CTC_REFSOURCE_PSC_DIV32: reference signal divided by 32
  - 取值/补充：CTC_REFSOURCE_PSC_DIV64: reference signal divided by 64
  - 取值/补充：CTC_REFSOURCE_PSC_DIV128: reference signal divided by 128
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:154](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L154)；[gd32h73x_75x_ctc.c:169](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L169)。

### `ctc_clock_limit_value_config`

```c
void ctc_clock_limit_value_config(uint8_t limit_value);
```

**说明：** configure clock trim base limit value (API_ID(0x000aU))
**参数：**
- `limit_value` \\[in\\]: 8-bit clock trim base limit value
  - 取值/补充：0x00 - 0xFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:156](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L156)；[gd32h73x_75x_ctc.c:182](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L182)。

### `ctc_counter_reload_value_config`

```c
void ctc_counter_reload_value_config(uint16_t reload_value);
```

**说明：** configure CTC counter reload value (API_ID(0x000bU))
**参数：**
- `reload_value` \\[in\\]: 16-bit CTC counter reload value
  - 取值/补充：0x0000 - 0xFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:158](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L158)；[gd32h73x_75x_ctc.c:195](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L195)。

### `ctc_counter_capture_value_read`

```c
uint16_t ctc_counter_capture_value_read(void);
```

**说明：** read CTC counter capture value when reference sync pulse occurred (API_ID(0x000cU))
**返回值：**
- the 16-bit CTC counter capture value

定义位置：[gd32h73x_75x_ctc.h:161](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L161)；[gd32h73x_75x_ctc.c:207](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L207)。

### `ctc_counter_direction_read`

```c
FlagStatus ctc_counter_direction_read(void);
```

**说明：** read CTC trim counter direction when reference sync pulse occurred (API_ID(0x000dU))
**返回值：**
- FlagStatus: SET or RESET
**注记：**
- SET: CTC trim counter direction is down-counting
- RESET: CTC trim counter direction is up-counting

定义位置：[gd32h73x_75x_ctc.h:163](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L163)；[gd32h73x_75x_ctc.c:222](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L222)。

### `ctc_counter_reload_value_read`

```c
uint16_t ctc_counter_reload_value_read(void);
```

**说明：** read CTC counter reload value (API_ID(0x000eU))
**返回值：**
- the 16-bit CTC counter reload value

定义位置：[gd32h73x_75x_ctc.h:165](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L165)；[gd32h73x_75x_ctc.c:240](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L240)。

### `ctc_irc48m_trim_value_read`

```c
uint8_t ctc_irc48m_trim_value_read(void);
```

**说明：** read the IRC48M trim value (API_ID(0x000fU))
**返回值：**
- the 8-bit IRC48M trim value

定义位置：[gd32h73x_75x_ctc.h:167](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L167)；[gd32h73x_75x_ctc.c:253](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L253)。

### `ctc_flag_get`

```c
FlagStatus ctc_flag_get(uint32_t flag);
```

**说明：** get CTC flag (API_ID(0x0010U))
**参数：**
- `flag` \\[in\\]: the CTC flag only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_FLAG_CKOK: clock trim OK flag
  - 取值/补充：CTC_FLAG_CKWARN: clock trim warning flag
  - 取值/补充：CTC_FLAG_ERR: error flag
  - 取值/补充：CTC_FLAG_EREF: expect reference flag
  - 取值/补充：CTC_FLAG_CKERR: clock trim error flag
  - 取值/补充：CTC_FLAG_REFMISS: reference sync pulse miss flag
  - 取值/补充：CTC_FLAG_TRIMERR: trim value error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_ctc.h:171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L171)；[gd32h73x_75x_ctc.c:274](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L274)。

### `ctc_flag_clear`

```c
void ctc_flag_clear(uint32_t flag);
```

**说明：** clear CTC flag (API_ID(0x0011U))
**参数：**
- `flag` \\[in\\]: the CTC flag only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_FLAG_CKOK: clock trim OK flag
  - 取值/补充：CTC_FLAG_CKWARN: clock trim warning flag
  - 取值/补充：CTC_FLAG_ERR: error flag
  - 取值/补充：CTC_FLAG_EREF: expect reference flag
  - 取值/补充：CTC_FLAG_CKERR: clock trim error flag
  - 取值/补充：CTC_FLAG_REFMISS: reference sync pulse miss flag
  - 取值/补充：CTC_FLAG_TRIMERR: trim value error flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L173)；[gd32h73x_75x_ctc.c:300](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L300)。

### `ctc_interrupt_enable`

```c
void ctc_interrupt_enable(uint32_t interrupt);
```

**说明：** enable the CTC interrupt (API_ID(0x0012U))
**参数：**
- `interrupt` \\[in\\]: CTC interrupt enable source one or more parameters can be selected which are shown as below:
  - 取值/补充：CTC_INT_CKOK: clock trim OK interrupt enable
  - 取值/补充：CTC_INT_CKWARN: clock trim warning interrupt enable
  - 取值/补充：CTC_INT_ERR: error interrupt enable
  - 取值/补充：CTC_INT_EREF: expect reference interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L175)；[gd32h73x_75x_ctc.c:320](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L320)。

### `ctc_interrupt_disable`

```c
void ctc_interrupt_disable(uint32_t interrupt);
```

**说明：** disable the CTC interrupt (API_ID(0x0013U))
**参数：**
- `interrupt` \\[in\\]: CTC interrupt disable source one or more parameters can be selected which are shown as below:
  - 取值/补充：CTC_INT_CKOK: clock trim OK interrupt disable
  - 取值/补充：CTC_INT_CKWARN: clock trim warning interrupt disable
  - 取值/补充：CTC_INT_ERR: error interrupt disable
  - 取值/补充：CTC_INT_EREF: expect reference interrupt disable
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L177)；[gd32h73x_75x_ctc.c:336](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L336)。

### `ctc_interrupt_flag_get`

```c
FlagStatus ctc_interrupt_flag_get(uint32_t int_flag);
```

**说明：** get CTC interrupt flag (API_ID(0x0014U))
**参数：**
- `int_flag` \\[in\\]: the CTC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_INT_FLAG_CKOK: clock trim OK interrupt flag
  - 取值/补充：CTC_INT_FLAG_CKWARN: clock trim warning interrupt flag
  - 取值/补充：CTC_INT_FLAG_ERR: error interrupt flag
  - 取值/补充：CTC_INT_FLAG_EREF: expect reference interrupt flag
  - 取值/补充：CTC_INT_FLAG_CKERR: clock trim error bit interrupt flag
  - 取值/补充：CTC_INT_FLAG_REFMISS: reference sync pulse miss interrupt flag
  - 取值/补充：CTC_INT_FLAG_TRIMERR: trim value error interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_ctc.h:179](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L179)；[gd32h73x_75x_ctc.c:355](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L355)。

### `ctc_interrupt_flag_clear`

```c
void ctc_interrupt_flag_clear(uint32_t int_flag);
```

**说明：** clear CTC interrupt flag (API_ID(0x0015U))
**参数：**
- `int_flag` \\[in\\]: the CTC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：CTC_INT_FLAG_CKOK: clock trim OK interrupt flag
  - 取值/补充：CTC_INT_FLAG_CKWARN: clock trim warning interrupt flag
  - 取值/补充：CTC_INT_FLAG_ERR: error interrupt flag
  - 取值/补充：CTC_INT_FLAG_EREF: expect reference interrupt flag
  - 取值/补充：CTC_INT_FLAG_CKERR: clock trim error bit interrupt flag
  - 取值/补充：CTC_INT_FLAG_REFMISS: reference sync pulse miss interrupt flag
  - 取值/补充：CTC_INT_FLAG_TRIMERR: trim value error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ctc.h:181](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L181)；[gd32h73x_75x_ctc.c:393](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ctc.c#L393)。

## 宏、寄存器与常量

共 65 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CTC` | `CTC_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L41) |
| `CTC_CTL0` | `REG32((CTC) + 0x00U)` | CTC control register 0 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L44) |
| `CTC_CTL1` | `REG32((CTC) + 0x04U)` | CTC control register 1 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L45) |
| `CTC_STAT` | `REG32((CTC) + 0x08U)` | CTC status register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L46) |
| `CTC_INTC` | `REG32((CTC) + 0x0CU)` | CTC interrupt clear register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L47) |
| `CTC_CTL0_CKOKIE` | `BIT(0)` | clock trim OK(CKOKIF) interrupt enable | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L51) |
| `CTC_CTL0_CKWARNIE` | `BIT(1)` | clock trim warning(CKWARNIF) interrupt enable | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L52) |
| `CTC_CTL0_ERRIE` | `BIT(2)` | error(ERRIF) interrupt enable | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L53) |
| `CTC_CTL0_EREFIE` | `BIT(3)` | EREFIF interrupt enable | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L54) |
| `CTC_CTL0_CNTEN` | `BIT(5)` | CTC counter enable | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L55) |
| `CTC_CTL0_AUTOTRIM` | `BIT(6)` | hardware automatically trim mode | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L56) |
| `CTC_CTL0_SWREFPUL` | `BIT(7)` | software reference source sync pulse | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L57) |
| `CTC_CTL0_TRIMVALUE` | `BITS(8,13)` | IRC48M trim value | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L58) |
| `CTC_CTL1_RLVALUE` | `BITS(0,15)` | CTC counter reload value | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L61) |
| `CTC_CTL1_CKLIM` | `BITS(16,23)` | clock trim base limit value | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L62) |
| `CTC_CTL1_REFPSC` | `BITS(24,26)` | reference signal source prescaler | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L63) |
| `CTC_CTL1_REFSEL` | `BITS(28,29)` | reference signal source selection | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L64) |
| `CTC_CTL1_REFPOL` | `BIT(31)` | reference signal source polarity | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L65) |
| `CTC_STAT_CKOKIF` | `BIT(0)` | clock trim OK interrupt flag | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L68) |
| `CTC_STAT_CKWARNIF` | `BIT(1)` | clock trim warning interrupt flag | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L69) |
| `CTC_STAT_ERRIF` | `BIT(2)` | error interrupt flag | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L70) |
| `CTC_STAT_EREFIF` | `BIT(3)` | expect reference interrupt flag | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L71) |
| `CTC_STAT_CKERR` | `BIT(8)` | clock trim error bit | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L72) |
| `CTC_STAT_REFMISS` | `BIT(9)` | reference sync pulse miss | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L73) |
| `CTC_STAT_TRIMERR` | `BIT(10)` | trim value error bit | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L74) |
| `CTC_STAT_REFDIR` | `BIT(15)` | CTC trim counter direction when reference sync pulse occurred | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L75) |
| `CTC_STAT_REFCAP` | `BITS(16,31)` | CTC counter capture when reference sync pulse occurred | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L76) |
| `CTC_INTC_CKOKIC` | `BIT(0)` | CKOKIF interrupt clear bit | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L79) |
| `CTC_INTC_CKWARNIC` | `BIT(1)` | CKWARNIF interrupt clear bit | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L80) |
| `CTC_INTC_ERRIC` | `BIT(2)` | ERRIF interrupt clear bit | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L81) |
| `CTC_INTC_EREFIC` | `BIT(3)` | EREFIF interrupt clear bit | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L82) |
| `CTC_HARDWARE_TRIM_MODE_ENABLE` | `CTC_CTL0_AUTOTRIM` | hardware automatically trim mode enable | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L86) |
| `CTC_HARDWARE_TRIM_MODE_DISABLE` | `((uint32_t)0x00000000U)` | hardware automatically trim mode disable | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L87) |
| `CTC_REFSOURCE_POLARITY_FALLING` | `CTC_CTL1_REFPOL` | reference signal source polarity is falling edge | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L90) |
| `CTC_REFSOURCE_POLARITY_RISING` | `((uint32_t)0x00000000U)` | reference signal source polarity is rising edge | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L91) |
| `CTL1_REFSEL(regval)` | `(BIT(28) & ((uint32_t)(regval) << 28))` | — | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L94) |
| `CTC_REFSOURCE_GPIO` | `0` | GPIO is selected | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L95) |
| `CTC_REFSOURCE_LXTAL` | `1` | LXTAL is selected | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L96) |
| `CTL1_REFPSC(regval)` | `(BITS(24,26) & ((uint32_t)(regval) << 24))` | — | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L99) |
| `CTC_REFSOURCE_PSC_OFF` | `0` | reference signal not divided | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L100) |
| `CTC_REFSOURCE_PSC_DIV2` | `1` | reference signal divided by 2 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L101) |
| `CTC_REFSOURCE_PSC_DIV4` | `2` | reference signal divided by 4 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L102) |
| `CTC_REFSOURCE_PSC_DIV8` | `3` | reference signal divided by 8 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L103) |
| `CTC_REFSOURCE_PSC_DIV16` | `4` | reference signal divided by 16 | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L104) |
| `CTC_REFSOURCE_PSC_DIV32` | `5` | reference signal divided by 32 | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L105) |
| `CTC_REFSOURCE_PSC_DIV64` | `6` | reference signal divided by 64 | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L106) |
| `CTC_REFSOURCE_PSC_DIV128` | `7` | reference signal divided by 128 | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L107) |
| `CTC_INT_CKOK` | `CTC_CTL0_CKOKIE` | clock trim OK interrupt enable | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L110) |
| `CTC_INT_CKWARN` | `CTC_CTL0_CKWARNIE` | clock trim warning interrupt enable | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L111) |
| `CTC_INT_ERR` | `CTC_CTL0_ERRIE` | error interrupt enable | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L112) |
| `CTC_INT_EREF` | `CTC_CTL0_EREFIE` | expect reference interrupt enable | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L113) |
| `CTC_INT_FLAG_CKOK` | `CTC_STAT_CKOKIF` | clock trim OK interrupt flag | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L116) |
| `CTC_INT_FLAG_CKWARN` | `CTC_STAT_CKWARNIF` | clock trim warning interrupt flag | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L117) |
| `CTC_INT_FLAG_ERR` | `CTC_STAT_ERRIF` | error interrupt flag | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L118) |
| `CTC_INT_FLAG_EREF` | `CTC_STAT_EREFIF` | expect reference interrupt flag | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L119) |
| `CTC_INT_FLAG_CKERR` | `CTC_STAT_CKERR` | clock trim error bit | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L120) |
| `CTC_INT_FLAG_REFMISS` | `CTC_STAT_REFMISS` | reference sync pulse miss | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L121) |
| `CTC_INT_FLAG_TRIMERR` | `CTC_STAT_TRIMERR` | trim value error | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L122) |
| `CTC_FLAG_CKOK` | `CTC_STAT_CKOKIF` | clock trim OK flag | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L125) |
| `CTC_FLAG_CKWARN` | `CTC_STAT_CKWARNIF` | clock trim warning flag | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L126) |
| `CTC_FLAG_ERR` | `CTC_STAT_ERRIF` | error flag | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L127) |
| `CTC_FLAG_EREF` | `CTC_STAT_EREFIF` | expect reference flag | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L128) |
| `CTC_FLAG_CKERR` | `CTC_STAT_CKERR` | clock trim error bit | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L129) |
| `CTC_FLAG_REFMISS` | `CTC_STAT_REFMISS` | reference sync pulse miss | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L130) |
| `CTC_FLAG_TRIMERR` | `CTC_STAT_TRIMERR` | trim value error bit | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ctc.h#L131) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
