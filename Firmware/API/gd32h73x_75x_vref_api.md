# GD32H73X 75X VREF API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_vref.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h)。
- 实现文件：[gd32h73x_75x_vref.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c)。

## 函数 API

提取到 9 个顶层函数声明/内联函数。

### `vref_deinit`

```c
void vref_deinit(void);
```

**说明：** deinitialize the VREF (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:72](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L72)；[gd32h73x_75x_vref.c:43](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L43)。

### `vref_enable`

```c
void vref_enable(void);
```

**说明：** enable VREF (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:74](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L74)；[gd32h73x_75x_vref.c:55](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L55)。

### `vref_disable`

```c
void vref_disable(void);
```

**说明：** disable VREF (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:76](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L76)；[gd32h73x_75x_vref.c:66](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L66)。

### `vref_high_impedance_mode_enable`

```c
void vref_high_impedance_mode_enable(void);
```

**说明：** enable VREF high impendance mode (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:78](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L78)；[gd32h73x_75x_vref.c:77](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L77)。

### `vref_high_impedance_mode_disable`

```c
void vref_high_impedance_mode_disable(void);
```

**说明：** disable VREF high impendance mode (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:80](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L80)；[gd32h73x_75x_vref.c:88](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L88)。

### `vref_status_get`

```c
FlagStatus vref_status_get(void);
```

**说明：** get the status of VREF (API_ID(0x0006U))
**返回值：**
- the status of VREF output
**注记：**
- SET: the VREF output is ready
- RESET: the VREF output is not ready

定义位置：[gd32h73x_75x_vref.h:82](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L82)；[gd32h73x_75x_vref.c:101](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L101)。

### `vref_voltage_select`

```c
void vref_voltage_select(uint32_t vref_voltage);
```

**说明：** select the VREF voltage reference (API_ID(0x0007U))
**参数：**
- `vref_voltage` \\[in\\]: voltage reference select, only one parameter can be selected which is shown as below:
  - 取值/补充：VREF_VOLTAGE_SEL_2_5V: VREF voltage reference select 2.5 V
  - 取值/补充：VREF_VOLTAGE_SEL_2_048V: VREF voltage reference select 2.048 V
  - 取值/补充：VREF_VOLTAGE_SEL_1_8V: VREF voltage reference select 1.8 V
  - 取值/补充：VREF_VOLTAGE_SEL_1_5V: VREF voltage reference select 1.5 V
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:84](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L84)；[gd32h73x_75x_vref.c:123](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L123)。

### `vref_calib_value_set`

```c
void vref_calib_value_set(uint8_t value);
```

**说明：** set the calibration value of VREF (API_ID(0x0008U))
**参数：**
- `value` \\[in\\]: calibration value (0x00 - 0x3F)
**返回值：**
- none

定义位置：[gd32h73x_75x_vref.h:86](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L86)；[gd32h73x_75x_vref.c:140](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L140)。

### `vref_calib_value_get`

```c
uint8_t vref_calib_value_get(void);
```

**说明：** get the calibration value of VREF (API_ID(0x0009U))
**返回值：**
- calibration value (0x00 - 0x3F)

定义位置：[gd32h73x_75x_vref.h:88](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L88)；[gd32h73x_75x_vref.c:151](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_vref.c#L151)。

## 宏、寄存器与常量

共 16 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `VREF` | `VREF_BASE` | VREF base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L41) |
| `VREF_CS` | `REG32(VREF + 0x00000000U)` | VREF Control and status register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L44) |
| `VREF_CALIB` | `REG32(VREF + 0x00000004U)` | VREF Calibration register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L45) |
| `VREF_CS_VREFEN` | `BIT(0)` | VREF enable | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L49) |
| `VREF_CS_HIPM` | `BIT(1)` | High impedance mode | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L50) |
| `VREF_CS_VREFRDY` | `BIT(3)` | VREF ready | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L51) |
| `VREF_CS_VREFS` | `BITS(4,5)` | VREF voltage reference select | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L52) |
| `VREF_CALIB_VREFCAL` | `BITS(0,5)` | VREF calibration | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L55) |
| `VREF_EN` | `VREF_CS_VREFEN` | VREF enable | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L59) |
| `VREF_HIGH_IMPEDANCE_MODE` | `VREF_CS_HIPM` | High impedance mode | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L60) |
| `VREF_RDY` | `VREF_CS_VREFRDY` | VREF ready | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L61) |
| `CS_VREFS(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | — | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L64) |
| `VREF_VOLTAGE_SEL_2_5V` | `CS_VREFS(0)` | VREF voltage reference select 2.5 V | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L65) |
| `VREF_VOLTAGE_SEL_2_048V` | `CS_VREFS(1)` | VREF voltage reference select 2.048 V | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L66) |
| `VREF_VOLTAGE_SEL_1_8V` | `CS_VREFS(2)` | VREF voltage reference select 1.8 V | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L67) |
| `VREF_VOLTAGE_SEL_1_5V` | `CS_VREFS(3)` | VREF voltage reference select 1.5 V | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_vref.h#L68) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
