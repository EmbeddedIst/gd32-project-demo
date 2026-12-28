# GD32H73X 75X WWDGT API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_wwdgt.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h)。
- 实现文件：[gd32h73x_75x_wwdgt.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c)。

## 函数 API

提取到 7 个顶层函数声明/内联函数。

### `wwdgt_deinit`

```c
void wwdgt_deinit(void);
```

**说明：** reset the window watchdog timer configuration (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_wwdgt.h:74](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L74)；[gd32h73x_75x_wwdgt.c:44](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L44)。

### `wwdgt_enable`

```c
void wwdgt_enable(void);
```

**说明：** start the WWDGT counter (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_wwdgt.h:76](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L76)；[gd32h73x_75x_wwdgt.c:56](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L56)。

### `wwdgt_counter_update`

```c
void wwdgt_counter_update(uint16_t counter_value);
```

**说明：** configure the WWDGT counter value (API_ID(0x0003U))
**参数：**
- `counter_value` \\[in\\]: 0x00 - 0x7F
**返回值：**
- none

定义位置：[gd32h73x_75x_wwdgt.h:79](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L79)；[gd32h73x_75x_wwdgt.c:67](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L67)。

### `wwdgt_config`

```c
void wwdgt_config(uint16_t counter, uint16_t window, uint32_t prescaler);
```

**说明：** configure counter value, window value, and prescaler divider value (API_ID(0x0004U))
**参数：**
- `counter` \\[in\\]: 0x0000 - 0x007F
- `window` \\[in\\]: 0x0000 - 0x007F
- `prescaler` \\[in\\]: WWDGT prescaler value only one parameter can be selected which is shown as below:
  - 取值/补充：WWDGT_CFG_PSC_DIV1: the time base of window watchdog counter = (PCLK3/4096)/1
  - 取值/补充：WWDGT_CFG_PSC_DIV2: the time base of window watchdog counter = (PCLK3/4096)/2
  - 取值/补充：WWDGT_CFG_PSC_DIV4: the time base of window watchdog counter = (PCLK3/4096)/4
  - 取值/补充：WWDGT_CFG_PSC_DIV8: the time base of window watchdog counter = (PCLK3/4096)/8
**返回值：**
- none

定义位置：[gd32h73x_75x_wwdgt.h:81](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L81)；[gd32h73x_75x_wwdgt.c:85](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L85)。

### `wwdgt_interrupt_enable`

```c
void wwdgt_interrupt_enable(void);
```

**说明：** enable early wakeup interrupt of WWDGT (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_wwdgt.h:84](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L84)；[gd32h73x_75x_wwdgt.c:97](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L97)。

### `wwdgt_flag_get`

```c
FlagStatus wwdgt_flag_get(void);
```

**说明：** check early wakeup interrupt state of WWDGT (API_ID(0x0006U))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_wwdgt.h:86](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L86)；[gd32h73x_75x_wwdgt.c:108](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L108)。

### `wwdgt_flag_clear`

```c
void wwdgt_flag_clear(void);
```

**说明：** clear early wakeup interrupt state of WWDGT (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_wwdgt.h:88](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L88)；[gd32h73x_75x_wwdgt.c:125](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_wwdgt.c#L125)。

## 宏、寄存器与常量

共 17 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `WWDGT` | `WWDGT_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L41) |
| `WWDGT_CTL` | `REG32((WWDGT) + 0x00000000U)` | WWDGT control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L44) |
| `WWDGT_CFG` | `REG32((WWDGT) + 0x00000004U)` | WWDGT configuration register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L45) |
| `WWDGT_STAT` | `REG32((WWDGT) + 0x00000008U)` | WWDGT status register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L46) |
| `WWDGT_CTL_CNT` | `BITS(0,6)` | WWDGT counter value | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L50) |
| `WWDGT_CTL_WDGTEN` | `BIT(7)` | WWDGT counter enable | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L51) |
| `WWDGT_CFG_WIN` | `BITS(0,6)` | WWDGT counter window value | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L54) |
| `WWDGT_CFG_PSC` | `BITS(7,8)` | WWDGT prescaler divider value | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L55) |
| `WWDGT_CFG_EWIE` | `BIT(9)` | WWDGT early wakeup interrupt enable | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L56) |
| `WWDGT_STAT_EWIF` | `BIT(0)` | WWDGT early wakeup interrupt flag | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L59) |
| `WWDGT_CFG_PSC_DIV1` | `0` | the time base of WWDGT = (PCLK3/4096)/1 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L62) |
| `WWDGT_CFG_PSC_DIV2` | `1` | the time base of WWDGT = (PCLK3/4096)/2 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L63) |
| `WWDGT_CFG_PSC_DIV4` | `2` | the time base of WWDGT = (PCLK3/4096)/4 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L64) |
| `WWDGT_CFG_PSC_DIV8` | `3` | the time base of WWDGT = (PCLK3/4096)/8 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L65) |
| `CTL_CNT(regval)` | `(BITS(0,6) & ((uint32_t)(regval) << 0U))` | write value to WWDGT_CTL_CNT bit field | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L67) |
| `CFG_WIN(regval)` | `(BITS(0,6) & ((uint32_t)(regval) << 0U))` | write value to WWDGT_CFG_WIN bit field | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L69) |
| `CFG_PSC(regval)` | `(BITS(7,8) & ((uint32_t)(regval) << 7U))` | write value to WWDGT_CFG_PSC bit field | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_wwdgt.h#L70) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
