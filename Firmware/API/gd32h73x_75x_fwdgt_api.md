# GD32H73X 75X FWDGT API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_fwdgt.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h)。
- 实现文件：[gd32h73x_75x_fwdgt.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c)。

## 函数 API

提取到 9 个顶层函数声明/内联函数。

### `fwdgt_write_enable`

```c
void fwdgt_write_enable(void);
```

**说明：** enable write access to FWDGT_PSC, FWDGT_RLD and FWDGT_WND (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fwdgt.h:101](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L101)；[gd32h73x_75x_fwdgt.c:43](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L43)。

### `fwdgt_write_disable`

```c
void fwdgt_write_disable(void);
```

**说明：** disable write access to FWDGT_PSC, FWDGT_RLD and FWDGT_WND (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fwdgt.h:103](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L103)；[gd32h73x_75x_fwdgt.c:54](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L54)。

### `fwdgt_enable`

```c
void fwdgt_enable(void);
```

**说明：** start the FWDGT counter (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fwdgt.h:105](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L105)；[gd32h73x_75x_fwdgt.c:65](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L65)。

### `fwdgt_prescaler_value_config`

```c
ErrStatus fwdgt_prescaler_value_config(uint8_t prescaler_value);
```

**说明：** configure the FWDGT counter prescaler value (API_ID(0x0004U))
**参数：**
- `prescaler_value` \\[in\\]: specify prescaler value only one parameter can be selected which is shown as below:
  - 取值/补充：FWDGT_PSC_DIV4: FWDGT prescaler set to 4
  - 取值/补充：FWDGT_PSC_DIV8: FWDGT prescaler set to 8
  - 取值/补充：FWDGT_PSC_DIV16: FWDGT prescaler set to 16
  - 取值/补充：FWDGT_PSC_DIV32: FWDGT prescaler set to 32
  - 取值/补充：FWDGT_PSC_DIV64: FWDGT prescaler set to 64
  - 取值/补充：FWDGT_PSC_DIV128: FWDGT prescaler set to 128
  - 取值/补充：FWDGT_PSC_DIV256: FWDGT prescaler set to 256
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_fwdgt.h:108](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L108)；[gd32h73x_75x_fwdgt.c:86](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L86)。

### `fwdgt_reload_value_config`

```c
ErrStatus fwdgt_reload_value_config(uint16_t reload_value);
```

**说明：** configure the FWDGT counter reload value (API_ID(0x0005U))
**参数：**
- `reload_value` \\[in\\]: specify reload value(0x0000 - 0x0FFF)
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_fwdgt.h:110](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L110)；[gd32h73x_75x_fwdgt.c:120](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L120)。

### `fwdgt_window_value_config`

```c
ErrStatus fwdgt_window_value_config(uint16_t window_value);
```

**说明：** configure the FWDGT counter window value (API_ID(0x0006U))
**参数：**
- `window_value` \\[in\\]: specify window value(0x0000 - 0x0FFF)
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_fwdgt.h:112](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L112)；[gd32h73x_75x_fwdgt.c:153](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L153)。

### `fwdgt_counter_reload`

```c
void fwdgt_counter_reload(void);
```

**说明：** reload the counter of FWDGT (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fwdgt.h:114](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L114)；[gd32h73x_75x_fwdgt.c:185](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L185)。

### `fwdgt_config`

```c
ErrStatus fwdgt_config(uint16_t reload_value, uint8_t prescaler_div);
```

**说明：** configure counter reload value, and prescaler divider value (API_ID(0x0008U))
**参数：**
- `reload_value` \\[in\\]: specify reload value(0x0000 - 0x0FFF)
- `prescaler_div` \\[in\\]: FWDGT prescaler value only one parameter can be selected which is shown as below:
  - 取值/补充：FWDGT_PSC_DIV4: FWDGT prescaler set to 4
  - 取值/补充：FWDGT_PSC_DIV8: FWDGT prescaler set to 8
  - 取值/补充：FWDGT_PSC_DIV16: FWDGT prescaler set to 16
  - 取值/补充：FWDGT_PSC_DIV32: FWDGT prescaler set to 32
  - 取值/补充：FWDGT_PSC_DIV64: FWDGT prescaler set to 64
  - 取值/补充：FWDGT_PSC_DIV128: FWDGT prescaler set to 128
  - 取值/补充：FWDGT_PSC_DIV256: FWDGT prescaler set to 256
**返回值：**
- ErrStatus: ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_fwdgt.h:116](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L116)；[gd32h73x_75x_fwdgt.c:207](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L207)。

### `fwdgt_flag_get`

```c
FlagStatus fwdgt_flag_get(uint16_t flag);
```

**说明：** get flag state of FWDGT (API_ID(0x0009U))
**参数：**
- `flag` \\[in\\]: flag to get only one parameter can be selected which is shown as below:
  - 取值/补充：FWDGT_FLAG_PUD: a write operation to FWDGT_PSC register is on going
  - 取值/补充：FWDGT_FLAG_RUD: a write operation to FWDGT_RLD register is on going
  - 取值/补充：FWDGT_FLAG_WUD: a write operation to FWDGT_WND register is on going
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fwdgt.h:119](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L119)；[gd32h73x_75x_fwdgt.c:260](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fwdgt.c#L260)。

## 宏、寄存器与常量

共 34 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `FWDGT` | `FWDGT_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L41) |
| `FWDGT_CTL` | `REG32((FWDGT) + 0x00000000U)` | FWDGT control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L44) |
| `FWDGT_PSC` | `REG32((FWDGT) + 0x00000004U)` | FWDGT prescaler register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L45) |
| `FWDGT_RLD` | `REG32((FWDGT) + 0x00000008U)` | FWDGT reload register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L46) |
| `FWDGT_STAT` | `REG32((FWDGT) + 0x0000000CU)` | FWDGT status register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L47) |
| `FWDGT_WND` | `REG32((FWDGT) + 0x00000010U)` | FWDGT window register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L48) |
| `FWDGT_CTL_CMD` | `BITS(0,15)` | FWDGT command value | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L52) |
| `FWDGT_PSC_PSC` | `BITS(0,2)` | FWDGT prescaler divider value | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L55) |
| `FWDGT_RLD_RLD` | `BITS(0,11)` | FWDGT counter reload value | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L58) |
| `FWDGT_STAT_PUD` | `BIT(0)` | FWDGT prescaler divider value update | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L61) |
| `FWDGT_STAT_RUD` | `BIT(1)` | FWDGT counter reload value update | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L62) |
| `FWDGT_STAT_WUD` | `BIT(2)` | FWDGT counter window value update | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L63) |
| `FWDGT_WND_WND` | `BITS(0,11)` | FWDGT counter window value | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L66) |
| `FWDGT_PSC_DIV4` | `0` | FWDGT prescaler set to 4 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L70) |
| `FWDGT_PSC_DIV8` | `1` | FWDGT prescaler set to 8 | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L71) |
| `FWDGT_PSC_DIV16` | `2` | FWDGT prescaler set to 16 | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L72) |
| `FWDGT_PSC_DIV32` | `3` | FWDGT prescaler set to 32 | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L73) |
| `FWDGT_PSC_DIV64` | `4` | FWDGT prescaler set to 64 | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L74) |
| `FWDGT_PSC_DIV128` | `5` | FWDGT prescaler set to 128 | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L75) |
| `FWDGT_PSC_DIV256` | `6` | FWDGT prescaler set to 256 | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L76) |
| `FWDGT_WRITEACCESS_ENABLE` | `((uint16_t)0x5555U)` | FWDGT_CTL bits write access enable value | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L79) |
| `FWDGT_WRITEACCESS_DISABLE` | `((uint16_t)0x0000U)` | FWDGT_CTL bits write access disable value | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L80) |
| `FWDGT_KEY_RELOAD` | `((uint16_t)0xAAAAU)` | FWDGT_CTL bits fwdgt counter reload value | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L81) |
| `FWDGT_KEY_ENABLE` | `((uint16_t)0xCCCCU)` | FWDGT_CTL bits fwdgt counter enable value | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L82) |
| `FWDGT_WND_TIMEOUT` | `((uint32_t)0x000FFFFFU)` | FWDGT_WND register write operation state flag timeout | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L85) |
| `FWDGT_PSC_TIMEOUT` | `((uint32_t)0x000FFFFFU)` | FWDGT_PSC register write operation state flag timeout | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L86) |
| `FWDGT_RLD_TIMEOUT` | `((uint32_t)0x000FFFFFU)` | FWDGT_RLD register write operation state flag timeout | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L87) |
| `FWDGT_FLAG_PUD` | `FWDGT_STAT_PUD` | a write operation to FWDGT_PSC register is on going | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L90) |
| `FWDGT_FLAG_RUD` | `FWDGT_STAT_RUD` | a write operation to FWDGT_RLD register is on going | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L91) |
| `FWDGT_FLAG_WUD` | `FWDGT_STAT_WUD` | a write operation to FWDGT_WND register is on going | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L92) |
| `CTL_CMD(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0U))` | write value to FWDGT_CTL_CMD bit field | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L94) |
| `RLD_RLD(regval)` | `(BITS(0,11) & ((uint32_t)(regval) << 0U))` | write value to FWDGT_RLD_RLD bit field | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L95) |
| `WND_WND(regval)` | `(BITS(0,11) & ((uint32_t)(regval) << 0U))` | write value to FWDGT_WND_WND bit field | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L96) |
| `PSC_PSC(regval)` | `(BITS(0,2) & ((uint32_t)(regval) << 0U))` | write value to FWDGT_PSC_PSC bit field | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fwdgt.h#L97) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
