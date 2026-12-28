# GD32H73X 75X CMP API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_cmp.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h)。
- 实现文件：[gd32h73x_75x_cmp.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c)。

## 函数 API

提取到 22 个顶层函数声明/内联函数。

### `cmp_deinit`

```c
void cmp_deinit(cmp_enum cmp_periph);
```

**说明：** CMP deinit (API_ID(0x0001U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:169](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L169)；[gd32h73x_75x_cmp.c:45](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L45)。

### `cmp_mode_init`

```c
void cmp_mode_init(cmp_enum cmp_periph, uint32_t operating_mode, uint32_t inverting_input, uint32_t output_hysteresis);
```

**说明：** CMP mode init (API_ID(0x0002U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `operating_mode` \\[in\\]
  - 取值/补充：CMP_MODE_HIGHSPEED: high speed mode
  - 取值/补充：CMP_MODE_MIDDLESPEED: medium speed mode
  - 取值/补充：CMP_MODE_VERYLOWSPEED: very-low speed mode
- `inverting_input` \\[in\\]
  - 取值/补充：CMP_INVERTING_INPUT_1_4VREFINT: VREFINT *1/4 input
  - 取值/补充：CMP_INVERTING_INPUT_1_2VREFINT: VREFINT *1/2 input
  - 取值/补充：CMP_INVERTING_INPUT_3_4VREFINT: VREFINT *3/4 input
  - 取值/补充：CMP_INVERTING_INPUT_VREFINT: VREFINT input
  - 取值/补充：CMP_INVERTING_INPUT_DAC0_OUT0: CMP inverting input DAC0_OUT0
  - 取值/补充：CMP_INVERTING_INPUT_DAC0_OUT1: CMP inverting input DAC0_OUT1
  - 取值/补充：CMP_INVERTING_INPUT_PB1_PE10: PB1 for CMP0 or PE10 for CMP1 as inverting input
  - 取值/补充：CMP_INVERTING_INPUT_PC4_PE7: PC4 for CMP0 or PE7 for CMP1 as inverting input
- `output_hysteresis` \\[in\\]
  - 取值/补充：CMP_HYSTERESIS_NO: output no hysteresis
  - 取值/补充：CMP_HYSTERESIS_LOW: output low hysteresis
  - 取值/补充：CMP_HYSTERESIS_MIDDLE: output middle hysteresis
  - 取值/补充：CMP_HYSTERESIS_HIGH: output high hysteresis
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L171)；[gd32h73x_75x_cmp.c:88](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L88)。

### `cmp_noninverting_input_select`

```c
void cmp_noninverting_input_select(cmp_enum cmp_periph, uint32_t noninverting_input);
```

**说明：** CMP noninverting input select (API_ID(0x0003U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `noninverting_input` \\[in\\]
  - 取值/补充：CMP_NONINVERTING_INPUT_PB0_PE9: CMP noninverting input PB0 for CMP0 or PE9 for CMP1
  - 取值/补充：CMP_NONINVERTING_INPUT_PB2_PE11: CMP noninverting input PB2 for CMP0 or PE11 for CMP1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L173)；[gd32h73x_75x_cmp.c:119](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L119)。

### `cmp_output_init`

```c
void cmp_output_init(cmp_enum cmp_periph, uint32_t output_polarity);
```

**说明：** CMP output init (API_ID(0x0004U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `output_polarity` \\[in\\]
  - 取值/补充：CMP_OUTPUT_POLARITY_INVERTED: output is inverted
  - 取值/补充：CMP_OUTPUT_POLARITY_NONINVERTED: output is not inverted
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L175)；[gd32h73x_75x_cmp.c:148](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L148)。

### `cmp_output_mux_config`

```c
void cmp_output_mux_config(cmp_enum cmp_periph, uint32_t cmp_output_sel);
```

**说明：** configure comparator output port (API_ID(0x0005U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `cmp_output_sel` \\[in\\]
  - 取值/补充：CMP_AFSE_GPIO_PA6: CMP alternate GPIO PA6
  - 取值/补充：CMP_AFSE_GPIO_PA8: CMP alternate GPIO PA8
  - 取值/补充：CMP_AFSE_GPIO_PB12: CMP alternate GPIO PB12
  - 取值/补充：CMP_AFSE_GPIO_PE6: CMP alternate GPIO PE6
  - 取值/补充：CMP_AFSE_GPIO_PE15: CMP alternate GPIO PE15
  - 取值/补充：CMP_AFSE_GPIO_PG2: CMP alternate GPIO PG2
  - 取值/补充：CMP_AFSE_GPIO_PG3: CMP alternate GPIO PG3
  - 取值/补充：CMP_AFSE_GPIO_PG4: CMP alternate GPIO PG4
  - 取值/补充：CMP_AFSE_GPIO_PK0: CMP alternate GPIO PK0
  - 取值/补充：CMP_AFSE_GPIO_PK1: CMP alternate GPIO PK1
  - 取值/补充：CMP_AFSE_GPIO_PK2: CMP alternate GPIO PK2
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L177)；[gd32h73x_75x_cmp.c:196](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L196)。

### `cmp_blanking_init`

```c
void cmp_blanking_init(cmp_enum cmp_periph,uint32_t blanking_source_selection);
```

**说明：** CMP output blanking function init (API_ID(0x0006U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `blanking_source_selection` \\[in\\]
  - 取值/补充：CMP_BLANKING_NONE: CMP no blanking source
  - 取值/补充：CMP_BLANKING_TIMER0_OC0: CMP TIMER0_CH0 output compare signal selected as blanking source
  - 取值/补充：CMP_BLANKING_TIMER1_OC2: CMP TIMER1_CH2 output compare signal selected as blanking source
  - 取值/补充：CMP_BLANKING_TIMER2_OC2: CMP TIMER2_CH2 output compare signal selected as blanking source
  - 取值/补充：CMP_BLANKING_TIMER2_OC3: CMP TIMER2_CH3 output compare signal selected as blanking source
  - 取值/补充：CMP_BLANKING_TIMER7_OC0: CMP TIMER7_CH0 output compare signal selected as blanking source
  - 取值/补充：CMP_BLANKING_TIMER14_OC0: CMP TIMER14_CH0 output compare signal selected as blanking source
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:179](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L179)；[gd32h73x_75x_cmp.c:223](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L223)。

### `cmp_enable`

```c
void cmp_enable(cmp_enum cmp_periph);
```

**说明：** enable CMP (API_ID(0x0007U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:183](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L183)；[gd32h73x_75x_cmp.c:250](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L250)。

### `cmp_disable`

```c
void cmp_disable(cmp_enum cmp_periph);
```

**说明：** disable CMP (API_ID(0x0008U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:185](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L185)；[gd32h73x_75x_cmp.c:268](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L268)。

### `cmp_window_enable`

```c
void cmp_window_enable(void);
```

**说明：** enable the window mode (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:187](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L187)；[gd32h73x_75x_cmp.c:284](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L284)。

### `cmp_window_disable`

```c
void cmp_window_disable(void);
```

**说明：** disable the window mode (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:189](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L189)；[gd32h73x_75x_cmp.c:295](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L295)。

### `cmp_lock_enable`

```c
void cmp_lock_enable(cmp_enum cmp_periph);
```

**说明：** lock the comparator (API_ID(0x000BU))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:191](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L191)；[gd32h73x_75x_cmp.c:308](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L308)。

### `cmp_voltage_scaler_enable`

```c
void cmp_voltage_scaler_enable(cmp_enum cmp_periph);
```

**说明：** enable the voltage scaler (API_ID(0x000CU))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:193](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L193)；[gd32h73x_75x_cmp.c:328](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L328)。

### `cmp_voltage_scaler_disable`

```c
void cmp_voltage_scaler_disable(cmp_enum cmp_periph);
```

**说明：** disable the voltage scaler (API_ID(0x000DU))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:195](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L195)；[gd32h73x_75x_cmp.c:346](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L346)。

### `cmp_scaler_bridge_enable`

```c
void cmp_scaler_bridge_enable(cmp_enum cmp_periph);
```

**说明：** enable the scaler bridge (API_ID(0x000EU))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:197](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L197)；[gd32h73x_75x_cmp.c:364](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L364)。

### `cmp_scaler_bridge_disable`

```c
void cmp_scaler_bridge_disable(cmp_enum cmp_periph);
```

**说明：** disable the scaler bridge (API_ID(0x000FU))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:199](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L199)；[gd32h73x_75x_cmp.c:382](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L382)。

### `cmp_output_level_get`

```c
uint32_t cmp_output_level_get(cmp_enum cmp_periph);
```

**说明：** get output level (API_ID(0x0010U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
**返回值：**
- the output level

定义位置：[gd32h73x_75x_cmp.h:203](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L203)；[gd32h73x_75x_cmp.c:400](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L400)。

### `cmp_flag_get`

```c
FlagStatus cmp_flag_get(cmp_enum cmp_periph, uint32_t flag);
```

**说明：** get CMP flag (API_ID(0x0011U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `flag` \\[in\\]: CMP flags
  - 取值/补充：CMP_FLAG_COMPARE: CMP compare flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_cmp.h:207](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L207)；[gd32h73x_75x_cmp.c:432](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L432)。

### `cmp_flag_clear`

```c
void cmp_flag_clear(cmp_enum cmp_periph, uint32_t flag);
```

**说明：** clear CMP flag (API_ID(0x0012U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `flag` \\[in\\]: CMP flags
  - 取值/补充：CMP_FLAG_COMPARE: CMP compare flag
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:209](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L209)；[gd32h73x_75x_cmp.c:463](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L463)。

### `cmp_interrupt_enable`

```c
void cmp_interrupt_enable(cmp_enum cmp_periph, uint32_t interrupt);
```

**说明：** enable CMP interrupt (API_ID(0x0013U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `interrupt` \\[in\\]: CMP interrupt enable source only one parameter can be selected which is shown as below:
  - 取值/补充：CMP_INT_COMPARE: CMP compare interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:211](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L211)；[gd32h73x_75x_cmp.c:489](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L489)。

### `cmp_interrupt_disable`

```c
void cmp_interrupt_disable(cmp_enum cmp_periph, uint32_t interrupt);
```

**说明：** disable CMP interrupt (API_ID(0x0014U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `interrupt` \\[in\\]: CMP interrupt enable source only one parameter can be selected which is shown as below:
  - 取值/补充：CMP_INT_COMPARE: CMP compare interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:213](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L213)；[gd32h73x_75x_cmp.c:513](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L513)。

### `cmp_interrupt_flag_get`

```c
FlagStatus cmp_interrupt_flag_get(cmp_enum cmp_periph, uint32_t flag);
```

**说明：** get CMP interrupt flag (API_ID(0x0015U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `flag` \\[in\\]: CMP interrupt flags
  - 取值/补充：CMP_INT_FLAG_COMPARE: CMP compare interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:215](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L215)；[gd32h73x_75x_cmp.c:536](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L536)。

### `cmp_interrupt_flag_clear`

```c
void cmp_interrupt_flag_clear(cmp_enum cmp_periph, uint32_t flag);
```

**说明：** clear CMP interrupt flag (API_ID(0x0016U))
**参数：**
- `cmp_periph` \\[in\\]
  - 取值/补充：CMP0: comparator 0
  - 取值/补充：CMP1: comparator 1
- `flag` \\[in\\]: CMP interrupt flags
  - 取值/补充：CMP_INT_FLAG_COMPARE: CMP compare interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_cmp.h:217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L217)；[gd32h73x_75x_cmp.c:577](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cmp.c#L577)。

## 宏、寄存器与常量

共 83 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CMP` | `CMP_BASE` | CMP base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L41) |
| `CMP_STAT` | `REG32((CMP) + 0x00000000U)` | CMP status register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L44) |
| `CMP_IFC` | `REG32((CMP) + 0x00000004U)` | CMP interrupt flag clear register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L45) |
| `CMP_SR` | `REG32((CMP) + 0x00000008U)` | CMP alternate select register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L46) |
| `CMP0_CS` | `REG32((CMP) + 0x0000000CU)` | CMP0 control and status register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L47) |
| `CMP1_CS` | `REG32((CMP) + 0x00000010U)` | CMP1 control and status register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L48) |
| `CMP_STAT_CMP0O` | `BIT(0)` | CMP0 output | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L52) |
| `CMP_STAT_CMP1O` | `BIT(1)` | CMP1 output | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L53) |
| `CMP_STAT_CMP0IF` | `BIT(16)` | CMP0 interrupt flag | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L54) |
| `CMP_STAT_CMP1IF` | `BIT(17)` | CMP1 interrupt flag | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L55) |
| `CMP_IFC_CMP0IC` | `BIT(16)` | CMP0 interrupt flag clear | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L58) |
| `CMP_IFC_CMP1IC` | `BIT(17)` | CMP1 interrupt flag clear | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L59) |
| `CMP_SR_AFSE_PA6` | `BIT(0)` | PA6 alternate function select for CMPx_OUT | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L62) |
| `CMP_SR_AFSE_PA8` | `BIT(1)` | PA8 alternate function select for CMPx_OUT | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L63) |
| `CMP_SR_AFSE_PB12` | `BIT(2)` | PB12 alternate function select for CMPx_OUT | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L64) |
| `CMP_SR_AFSE_PE6` | `BIT(3)` | PE6 alternate function select for CMPx_OUT | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L65) |
| `CMP_SR_AFSE_PE15` | `BIT(4)` | PE15 alternate function select for CMPx_OUT | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L66) |
| `CMP_SR_AFSE_PG2` | `BIT(5)` | PG2 alternate function select for CMPx_OUT | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L67) |
| `CMP_SR_AFSE_PG3` | `BIT(6)` | PG3 alternate function select for CMPx_OUT | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L68) |
| `CMP_SR_AFSE_PG4` | `BIT(7)` | PG4 alternate function select for CMPx_OUT | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L69) |
| `CMP_SR_AFSE_PK0` | `BIT(8)` | PK0 alternate function select for CMPx_OUT | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L70) |
| `CMP_SR_AFSE_PK1` | `BIT(9)` | PK1 alternate function select for CMPx_OUT | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L71) |
| `CMP_SR_AFSE_PK2` | `BIT(10)` | PK2 alternate function select for CMPx_OUT | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L72) |
| `CMP_CS_CMPXEN` | `BIT(0)` | CMPx enable | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L75) |
| `CMP_CS_CMPXBEN` | `BIT(1)` | CMPx scaler bridge enable bit | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L76) |
| `CMP_CS_CMPXSEN` | `BIT(2)` | CMPx voltage scaler enable bit | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L77) |
| `CMP_CS_CMPXPL` | `BIT(3)` | CMPx output polarity | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L78) |
| `CMP_CS_WNDEN` | `BIT(4)` | CMP Window mode enable | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L79) |
| `CMP_CS_CMPXINTEN` | `BIT(6)` | CMPx interrupt enable | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L80) |
| `CMP_CS_CMPXHST` | `BITS(8,9)` | CMPx hysteresis | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L81) |
| `CMP_CS_CMPXM` | `BITS(12,13)` | CMPx mode | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L82) |
| `CMP_CS_CMPXMSEL` | `BITS(16,18)` | CMP_IM input selection | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L83) |
| `CMP_CS_CMPXPSEL` | `BIT(20)` | CMP_IP input selection | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L84) |
| `CMP_CS_CMPXBLK` | `BITS(24,27)` | CMPx output blanking source | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L85) |
| `CMP_CS_CMPXLK` | `BIT(31)` | CMPx lock | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L86) |
| `CS_CMPXM(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12U))` | — | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L97) |
| `CMP_MODE_HIGHSPEED` | `CS_CMPXM(0)` | CMP mode high speed | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L98) |
| `CMP_MODE_MIDDLESPEED` | `CS_CMPXM(1)` | CMP mode middle speed | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L99) |
| `CMP_MODE_VERYLOWSPEED` | `CS_CMPXM(3)` | CMP mode very low speed | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L100) |
| `CS_CMPXHST(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | — | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L103) |
| `CMP_HYSTERESIS_NO` | `CS_CMPXHST(0)` | CMP output no hysteresis | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L104) |
| `CMP_HYSTERESIS_LOW` | `CS_CMPXHST(1)` | CMP output low hysteresis | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L105) |
| `CMP_HYSTERESIS_MIDDLE` | `CS_CMPXHST(2)` | CMP output middle hysteresis | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L106) |
| `CMP_HYSTERESIS_HIGH` | `CS_CMPXHST(3)` | CMP output high hysteresis | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L107) |
| `CS_CMPXMSEL(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | — | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L110) |
| `CMP_INVERTING_INPUT_1_4VREFINT` | `CS_CMPXMSEL(0)` | CMP inverting input 1/4 Vrefint | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L111) |
| `CMP_INVERTING_INPUT_1_2VREFINT` | `CS_CMPXMSEL(1)` | CMP inverting input 1/2 Vrefint | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L112) |
| `CMP_INVERTING_INPUT_3_4VREFINT` | `CS_CMPXMSEL(2)` | CMP inverting input 3/4 Vrefint | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L113) |
| `CMP_INVERTING_INPUT_VREFINT` | `CS_CMPXMSEL(3)` | CMP inverting input Vrefint | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L114) |
| `CMP_INVERTING_INPUT_DAC0_OUT0` | `CS_CMPXMSEL(4)` | CMP inverting input DAC0_OUT0 | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L115) |
| `CMP_INVERTING_INPUT_DAC0_OUT1` | `CS_CMPXMSEL(5)` | CMP inverting input DAC0_OUT1 | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L116) |
| `CMP_INVERTING_INPUT_PB1_PE10` | `CS_CMPXMSEL(6)` | CMP inverting input PB1 for CMP0 or PE10 for CMP1 | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L117) |
| `CMP_INVERTING_INPUT_PC4_PE7` | `CS_CMPXMSEL(7)` | CMP inverting input PC4 for CMP0 or PE7 for CMP1 | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L118) |
| `CS_CMPXPSEL(regval)` | `(BIT(20) & ((uint32_t)(regval) << 20U))` | — | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L121) |
| `CMP_NONINVERTING_INPUT_PB0_PE9` | `CS_CMPXPSEL(0)` | CMP noninverting input PB0 for CMP0 or PE9 for CMP1 | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L122) |
| `CMP_NONINVERTING_INPUT_PB2_PE11` | `CS_CMPXPSEL(1)` | CMP noninverting input PB2 for CMP0 or PE11 for CMP1 | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L123) |
| `CS_CMPXPL(regval)` | `(BIT(3) & ((uint32_t)(regval) << 3U))` | — | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L126) |
| `CMP_OUTPUT_POLARITY_NONINVERTED` | `CS_CMPXPL(0)` | CMP output not inverted | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L127) |
| `CMP_OUTPUT_POLARITY_INVERTED` | `CS_CMPXPL(1)` | CMP output inverted | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L128) |
| `CS_CMPXBLK(regval)` | `(BITS(24,27) & ((uint32_t)(regval) << 24U))` | — | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L131) |
| `CMP_BLANKING_NONE` | `CS_CMPXBLK(0)` | CMP no blanking source | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L132) |
| `CMP_BLANKING_TIMER0_OC0` | `CS_CMPXBLK(1)` | CMP TIMER0_CH0 output compare signal selected as blanking source | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L133) |
| `CMP_BLANKING_TIMER1_OC2` | `CS_CMPXBLK(2)` | CMP TIMER1_CH2 output compare signal selected as blanking source | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L134) |
| `CMP_BLANKING_TIMER2_OC2` | `CS_CMPXBLK(3)` | CMP TIMER2_CH2 output compare signal selected as blanking source | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L135) |
| `CMP_BLANKING_TIMER2_OC3` | `CS_CMPXBLK(4)` | CMP TIMER2_CH3 output compare signal selected as blanking source | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L136) |
| `CMP_BLANKING_TIMER7_OC0` | `CS_CMPXBLK(5)` | CMP TIMER7_CH0 output compare signal selected as blanking source | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L137) |
| `CMP_BLANKING_TIMER14_OC0` | `CS_CMPXBLK(6)` | CMP TIMER14_CH0 output compare signal selected as blanking source | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L138) |
| `CMP_OUTPUTLEVEL_HIGH` | `((uint32_t)0x00000001U)` | comparator output high | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L141) |
| `CMP_OUTPUTLEVEL_LOW` | `((uint32_t)0x00000000U)` | comparator output low | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L142) |
| `CMP_AFSE_GPIO_PA6` | `CMP_SR_AFSE_PA6` | CMP alternate GPIO PA6 | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L145) |
| `CMP_AFSE_GPIO_PA8` | `CMP_SR_AFSE_PA8` | CMP alternate GPIO PA8 | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L146) |
| `CMP_AFSE_GPIO_PB12` | `CMP_SR_AFSE_PB12` | CMP alternate GPIO PB12 | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L147) |
| `CMP_AFSE_GPIO_PE6` | `CMP_SR_AFSE_PE6` | CMP alternate GPIO PE6 | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L148) |
| `CMP_AFSE_GPIO_PE15` | `CMP_SR_AFSE_PE15` | CMP alternate GPIO PE15 | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L149) |
| `CMP_AFSE_GPIO_PG2` | `CMP_SR_AFSE_PG2` | CMP alternate GPIO PG2 | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L150) |
| `CMP_AFSE_GPIO_PG3` | `CMP_SR_AFSE_PG3` | CMP alternate GPIO PG3 | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L151) |
| `CMP_AFSE_GPIO_PG4` | `CMP_SR_AFSE_PG4` | CMP alternate GPIO PG4 | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L152) |
| `CMP_AFSE_GPIO_PK0` | `CMP_SR_AFSE_PK0` | CMP alternate GPIO PK0 | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L153) |
| `CMP_AFSE_GPIO_PK1` | `CMP_SR_AFSE_PK1` | CMP alternate GPIO PK1 | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L154) |
| `CMP_AFSE_GPIO_PK2` | `CMP_SR_AFSE_PK2` | CMP alternate GPIO PK2 | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L155) |
| `CMP_FLAG_COMPARE` | `CMP_STAT_CMP0IF` | CMP compare flag | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L158) |
| `CMP_INT_COMPARE` | `CMP_CS_CMPXINTEN` | CMP compare interrupt | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L161) |
| `CMP_INT_FLAG_COMPARE` | `CMP_STAT_CMP0IF` | CMP interrupt flag | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cmp.h#L164) |

## 类型定义

共 1 个 typedef 声明。

### 91 行

```c
typedef enum{
    CMP0,                                                                       /*!< comparator 0 */
    CMP1                                                                        /*!< comparator 1 */
}cmp_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
