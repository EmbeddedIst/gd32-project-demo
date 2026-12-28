# GD32H73X 75X LPDTS API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_lpdts.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h)。
- 实现文件：[gd32h73x_75x_lpdts.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c)。

## 函数 API

提取到 16 个顶层函数声明/内联函数。

### `lpdts_deinit`

```c
void lpdts_deinit(void);
```

**说明：** reset the LPDTS registers (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:183](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L183)；[gd32h73x_75x_lpdts.c:57](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L57)。

### `lpdts_struct_para_init`

```c
void lpdts_struct_para_init(lpdts_parameter_struct *init_struct);
```

**说明：** initialize the parameters of LPDTS struct with the default values (API_ID(0x0002U))
**参数：**
- `init_struct` \\[out\\]: the initialization data needed to initialize LPDTS
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:185](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L185)；[gd32h73x_75x_lpdts.c:69](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L69)。

### `lpdts_init`

```c
void lpdts_init(lpdts_parameter_struct *init_struct);
```

**说明：** initialize the LPDTS (API_ID(0x0003U))
**参数：**
- `init_struct` \\[in\\]: the initialization data needed to initialize LPDTS_CFG ref_clock: REF_PCLK, REF_LXTAL
  trigger_input: NO_HARDWARE_TRIGGER, LPDTS_TRG sampling_time: SPT_CLOCK_x(x=1..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:187](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L187)；[gd32h73x_75x_lpdts.c:94](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L94)。

### `lpdts_enable`

```c
void lpdts_enable(void);
```

**说明：** enable LPDTS temperature sensor (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:191](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L191)；[gd32h73x_75x_lpdts.c:117](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L117)。

### `lpdts_disable`

```c
void lpdts_disable(void);
```

**说明：** disable LPDTS temperature sensor (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:193](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L193)；[gd32h73x_75x_lpdts.c:128](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L128)。

### `lpdts_soft_trigger_enable`

```c
void lpdts_soft_trigger_enable(void);
```

**说明：** enable LPDTS software trigger (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:195](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L195)；[gd32h73x_75x_lpdts.c:139](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L139)。

### `lpdts_soft_trigger_disable`

```c
void lpdts_soft_trigger_disable(void);
```

**说明：** disable LPDTS software trigger (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:197](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L197)；[gd32h73x_75x_lpdts.c:150](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L150)。

### `lpdts_high_threshold_set`

```c
void lpdts_high_threshold_set(uint16_t value);
```

**说明：** configure LPDTS high threshold value (API_ID(0x0008U))
**参数：**
- `value` \\[in\\]: high threshold value(0~65535)
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:199](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L199)；[gd32h73x_75x_lpdts.c:161](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L161)。

### `lpdts_low_threshold_set`

```c
void lpdts_low_threshold_set(uint16_t value);
```

**说明：** configure LPDTS low threshold value (API_ID(0x0009U))
**参数：**
- `value` \\[in\\]: low threshold value(0~65535)
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:201](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L201)；[gd32h73x_75x_lpdts.c:177](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L177)。

### `lpdts_ref_clock_source_config`

```c
void lpdts_ref_clock_source_config(uint32_t source);
```

**说明：** configure LPDTS reference clock selection (API_ID(0x000AU))
**参数：**
- `source` \\[in\\]: reference clock source only one parameter can be selected which is shown as below:
  - 取值/补充：REF_PCLK: high speed reference clock (PCLK)
  - 取值/补充：REF_LXTAL: low speed reference clock (LXTAL)
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:203](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L203)；[gd32h73x_75x_lpdts.c:196](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L196)。

### `lpdts_temperature_get`

```c
int32_t lpdts_temperature_get(void);
```

**说明：** get temperature from LPDTS (API_ID(0x000BU))
**返回值：**
- temperature: temperature in deg C

定义位置：[gd32h73x_75x_lpdts.h:205](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L205)；[gd32h73x_75x_lpdts.c:213](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L213)。

### `lpdts_flag_get`

```c
FlagStatus lpdts_flag_get(uint32_t flag);
```

**说明：** get LPDTS flag (API_ID(0x000CU))
**参数：**
- `flag` \\[in\\]: LPDTS ready flag only one parameter can be selected which is shown as below:
  - 取值/补充：LPDTS_FLAG_TSR: temperature sensor ready flag
  - 取值/补充：LPDTS_FLAG_EMIF: end of measurement flag
  - 取值/补充：LPDTS_FLAG_LTIF: low threshold flag
  - 取值/补充：LPDTS_FLAG_HTIF: high threshold flag
  - 取值/补充：LPDTS_FLAG_EMAIF: end of measurement asynchronous flag
  - 取值/补充：LPDTS_FLAG_LTAIF: low threshold asynchronous flag
  - 取值/补充：LPDTS_FLAG_HTAIF: high threshold asynchronous flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_lpdts.h:209](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L209)；[gd32h73x_75x_lpdts.c:271](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L271)。

### `lpdts_interrupt_enable`

```c
void lpdts_interrupt_enable(uint32_t interrupt);
```

**说明：** enable LPDTS interrupt (API_ID(0x000DU))
**参数：**
- `interrupt` \\[in\\]: the LPDTS interrupt one or more parameters can be selected which is shown as below:
  - 取值/补充：LPDTS_INT_EM: end of measurement interrupt enable
  - 取值/补充：LPDTS_INT_LT: low threshold interrupt enable
  - 取值/补充：LPDTS_INT_HT: high threshold interrupt enable
  - 取值/补充：LPDTS_INT_EMA: end of measurement asynchronous interrupt enable
  - 取值/补充：LPDTS_INT_LTA: low threshold asynchronous interrupt enable
  - 取值/补充：LPDTS_INT_HTA: high threshold asynchronous interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:211](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L211)；[gd32h73x_75x_lpdts.c:294](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L294)。

### `lpdts_interrupt_disable`

```c
void lpdts_interrupt_disable(uint32_t interrupt);
```

**说明：** disable LPDTS interrupt (API_ID(0x000EU))
**参数：**
- `interrupt` \\[in\\]: the LPDTS interrupt one or more parameters can be selected which is shown as below:
  - 取值/补充：LPDTS_INT_EM: end of measurement interrupt enable
  - 取值/补充：LPDTS_INT_LT: low threshold interrupt enable
  - 取值/补充：LPDTS_INT_HT: high threshold interrupt enable
  - 取值/补充：LPDTS_INT_EMA: end of measurement asynchronous interrupt enable
  - 取值/补充：LPDTS_INT_LTA: low threshold asynchronous interrupt enable
  - 取值/补充：LPDTS_INT_HTA: high threshold asynchronous interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:213](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L213)；[gd32h73x_75x_lpdts.c:312](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L312)。

### `lpdts_interrupt_flag_get`

```c
FlagStatus lpdts_interrupt_flag_get(uint32_t flag);
```

**说明：** get LPDTS interrupt flag (API_ID(0x000FU))
**参数：**
- `flag` \\[in\\]: LPDTS interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：LPDTS_INT_FLAG_EM: end of measurement interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_LT: low threshold interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_HT: high threshold interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_EMA: end of measurement asynchronous interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_LTA: low threshold asynchronous interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_HTA: high threshold asynchronous interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_lpdts.h:215](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L215)；[gd32h73x_75x_lpdts.c:330](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L330)。

### `lpdts_interrupt_flag_clear`

```c
void lpdts_interrupt_flag_clear(uint32_t flag);
```

**说明：** clear the LPDTS interrupt flag (API_ID(0x0010U))
**参数：**
- `flag` \\[in\\]: LPDTS flag only one parameter can be selected which is shown as below:
  - 取值/补充：LPDTS_INT_FLAG_EM: end of measurement interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_LT: low threshold interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_HT: high threshold interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_EMA: end of measurement asynchronous interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_LTA: low threshold asynchronous interrupt flag
  - 取值/补充：LPDTS_INT_FLAG_HTA: high threshold asynchronous interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_lpdts.h:217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L217)；[gd32h73x_75x_lpdts.c:361](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_lpdts.c#L361)。

## 宏、寄存器与常量

共 82 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `LPDTS` | `LPDTS_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L41) |
| `LPDTS_CFG` | `REG32(LPDTS + 0x00000000U)` | LPDTS configuration register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L44) |
| `LPDTS_SDATA` | `REG32(LPDTS + 0x00000008U)` | LPDTS sensor T0 data register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L45) |
| `LPDTS_RDATA` | `REG32(LPDTS + 0x00000010U)` | LPDTS ramp data register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L46) |
| `LPDTS_IT` | `REG32(LPDTS + 0x00000014U)` | LPDTS interrupt threshold register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L47) |
| `LPDTS_DATA` | `REG32(LPDTS + 0x0000001CU)` | LPDTS temperature data register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L48) |
| `LPDTS_STAT` | `REG32(LPDTS + 0x00000020U)` | LPDTS temperature sensor status register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L49) |
| `LPDTS_INTEN` | `REG32(LPDTS + 0x00000024U)` | LPDTS interrupt enable register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L50) |
| `LPDTS_INTC` | `REG32(LPDTS + 0x00000028U)` | LPDTS interrupt clear flag register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L51) |
| `LPDTS_OP` | `REG32(LPDTS + 0x0000002CU)` | LPDTS option register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L52) |
| `LPDTS_CFG_TSEN` | `BIT(0)` | temperature sensor enable | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L56) |
| `LPDTS_CFG_TRGS` | `BIT(4)` | software trigger | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L57) |
| `LPDTS_CFG_ITSEL` | `BITS(8,11)` | input trigger selection | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L58) |
| `LPDTS_CFG_SPT` | `BITS(16,19)` | sampling time | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L59) |
| `LPDTS_CFG_REFSEL` | `BIT(20)` | reference clock selection | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L60) |
| `LPDTS_SDATA_FREQ` | `BITS(0,15)` | frequency value at temperature T0 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L63) |
| `LPDTS_SDATA_VAL` | `BITS(16,17)` | temperature T0 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L64) |
| `LPDTS_RDATA_RCVAL` | `BITS(0,15)` | ramp coefficient | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L67) |
| `LPDTS_IT_INTLT` | `BITS(0,15)` | interrupt low threshold | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L70) |
| `LPDTS_IT_INTHT` | `BITS(16,31)` | interrupt high threshold | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L71) |
| `LPDTS_DATA_COVAL` | `BITS(0,15)` | value of the counter output | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L74) |
| `LPDTS_STAT_EMIF` | `BIT(0)` | end of measurement interrupt flag | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L77) |
| `LPDTS_STAT_LTIF` | `BIT(1)` | low threshold interrupt flag | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L78) |
| `LPDTS_STAT_HTIF` | `BIT(2)` | high threshold interrupt flag | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L79) |
| `LPDTS_STAT_EMAIF` | `BIT(4)` | end of measurement asynchronous interrupt flag | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L80) |
| `LPDTS_STAT_LTAIF` | `BIT(5)` | low threshold asynchronous interrupt flag | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L81) |
| `LPDTS_STAT_HTAIF` | `BIT(6)` | high threshold asynchronous interrupt flag | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L82) |
| `LPDTS_STAT_TSRF` | `BIT(15)` | temperature sensor ready flag | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L83) |
| `LPDTS_INTEN_EMIE` | `BIT(0)` | end of measurement interrupt enable | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L86) |
| `LPDTS_INTEN_LTIE` | `BIT(1)` | low threshold interrupt enable | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L87) |
| `LPDTS_INTEN_HTIE` | `BIT(2)` | high threshold interrupt enable | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L88) |
| `LPDTS_INTEN_EMAIE` | `BIT(4)` | end of measurement asynchronous interrupt enable | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L89) |
| `LPDTS_INTEN_LTAIE` | `BIT(5)` | low threshold asynchronous interrupt enable | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L90) |
| `LPDTS_INTEN_HTAIE` | `BIT(6)` | high threshold asynchronous interrupt enable | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L91) |
| `LPDTS_INTC_EMIC` | `BIT(0)` | end of measurement interrupt clear | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L94) |
| `LPDTS_INTC_LTIC` | `BIT(1)` | low threshold interrupt clear | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L95) |
| `LPDTS_INTC_HTIC` | `BIT(2)` | high threshold interrupt clear | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L96) |
| `LPDTS_INTC_EMAIC` | `BIT(4)` | end of measure asynchronous interrupt clear | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L97) |
| `LPDTS_INTC_LTAIC` | `BIT(5)` | low threshold asynchronous interrupt clear | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L98) |
| `LPDTS_INTC_HTAIC` | `BIT(6)` | high threshold asynchronous interrupt clear | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L99) |
| `LPDTS_OP_OP` | `BITS(0,31)` | general purpose option | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L102) |
| `REF_PCLK` | `((uint32_t)0x00000000U)` | high speed reference clock (PCLK) | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L113) |
| `REF_LXTAL` | `LPDTS_CFG_REFSEL` | low speed reference clock (LXTAL) | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L114) |
| `TRIGGER_SEL(regval)` | `(BITS(8,11) & ((uint32_t)(regval) << 8))` | — | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L117) |
| `NO_HARDWARE_TRIGGER` | `TRIGGER_SEL(0)` | no hardware trigger signal | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L118) |
| `LPDTS_TRG` | `TRIGGER_SEL(4)` | select LPDTS_TRG as trigger signal | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L119) |
| `SMP_TIME(regval)` | `(BITS(16,19) & ((uint32_t)(regval) << 16))` | — | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L122) |
| `SPT_CLOCK_1` | `SMP_TIME(1)` | 1 LXTAL or FM(T) clocks | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L123) |
| `SPT_CLOCK_2` | `SMP_TIME(2)` | 2 LXTAL or FM(T) clocks | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L124) |
| `SPT_CLOCK_3` | `SMP_TIME(3)` | 3 LXTAL or FM(T) clocks | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L125) |
| `SPT_CLOCK_4` | `SMP_TIME(4)` | 4 LXTAL or FM(T) clocks | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L126) |
| `SPT_CLOCK_5` | `SMP_TIME(5)` | 5 LXTAL or FM(T) clocks | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L127) |
| `SPT_CLOCK_6` | `SMP_TIME(6)` | 6 LXTAL or FM(T) clocks | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L128) |
| `SPT_CLOCK_7` | `SMP_TIME(7)` | 7 LXTAL or FM(T) clocks | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L129) |
| `SPT_CLOCK_8` | `SMP_TIME(8)` | 8 LXTAL or FM(T) clocks | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L130) |
| `SPT_CLOCK_9` | `SMP_TIME(9)` | 9 LXTAL or FM(T) clocks | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L131) |
| `SPT_CLOCK_10` | `SMP_TIME(10)` | 10 LXTAL or FM(T) clocks | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L132) |
| `SPT_CLOCK_11` | `SMP_TIME(11)` | 11 LXTAL or FM(T) clocks | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L133) |
| `SPT_CLOCK_12` | `SMP_TIME(12)` | 12 LXTAL or FM(T) clocks | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L134) |
| `SPT_CLOCK_13` | `SMP_TIME(13)` | 13 LXTAL or FM(T) clocks | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L135) |
| `SPT_CLOCK_14` | `SMP_TIME(14)` | 14 LXTAL or FM(T) clocks | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L136) |
| `SPT_CLOCK_15` | `SMP_TIME(15)` | 15 LXTAL or FM(T) clocks | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L137) |
| `LPDTS_FLAG_TSR` | `LPDTS_STAT_TSRF` | temperature sensor ready flag | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L140) |
| `LPDTS_FLAG_EM` | `LPDTS_STAT_EMIF` | end of measurement flag | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L141) |
| `LPDTS_FLAG_LT` | `LPDTS_STAT_LTIF` | low threshold flag | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L142) |
| `LPDTS_FLAG_HT` | `LPDTS_STAT_HTIF` | high threshold flag | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L143) |
| `LPDTS_FLAG_EMA` | `LPDTS_STAT_EMAIF` | end of measurement asynchronous flag | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L144) |
| `LPDTS_FLAG_LTA` | `LPDTS_STAT_LTAIF` | low threshold asynchronous flag | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L145) |
| `LPDTS_FLAG_HTA` | `LPDTS_STAT_HTAIF` | high threshold asynchronous flag | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L146) |
| `LPDTS_INT_FLAG_EM` | `LPDTS_STAT_EMIF` | end of measurement interrupt flag | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L149) |
| `LPDTS_INT_FLAG_LT` | `LPDTS_STAT_LTIF` | low threshold interrupt flag | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L150) |
| `LPDTS_INT_FLAG_HT` | `LPDTS_STAT_HTIF` | high threshold interrupt flag | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L151) |
| `LPDTS_INT_FLAG_EMA` | `LPDTS_STAT_EMAIF` | end of measurement asynchronous interrupt flag | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L152) |
| `LPDTS_INT_FLAG_LTA` | `LPDTS_STAT_LTAIF` | low threshold asynchronous interrupt flag | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L153) |
| `LPDTS_INT_FLAG_HTA` | `LPDTS_STAT_HTAIF` | high threshold asynchronous interrupt flag | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L154) |
| `LPDTS_INT_EM` | `LPDTS_INTEN_EMIE` | end of measurement interrupt enable | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L157) |
| `LPDTS_INT_LT` | `LPDTS_INTEN_LTIE` | low threshold interrupt enable | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L158) |
| `LPDTS_INT_HT` | `LPDTS_INTEN_HTIE` | high threshold interrupt enable | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L159) |
| `LPDTS_INT_EMA` | `LPDTS_INTEN_EMAIE` | end of measurement asynchronous interrupt enable | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L160) |
| `LPDTS_INT_LTA` | `LPDTS_INTEN_LTAIE` | low threshold asynchronous interrupt enable | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L161) |
| `LPDTS_INT_HTA` | `LPDTS_INTEN_HTAIE` | high threshold asynchronous interrupt enable | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L162) |
| `NOT_LPDTS_INITIALIZATION_DATA(init_struct)` | `(((((init_struct) -> ref_clock) != REF_PCLK) && (((init_struct) -> ref_clock) != REF_LXTAL)) \|\| ((((init_struct) -> trigger_input) != NO_HARDWARE_TRIGGER) && (((init_struct) -...` | — | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_lpdts.h#L168) |

## 类型定义

共 1 个 typedef 声明。

### 106 行

```c
typedef struct {
    uint32_t ref_clock;                                             /*!< reference clock selection */
    uint32_t trigger_input;                                         /*!< input trigger selection */
    uint32_t sampling_time;                                         /*!< sampling time */
} lpdts_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
