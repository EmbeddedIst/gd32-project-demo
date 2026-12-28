# GD32H73X 75X EDOUT API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_edout.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h)。
- 实现文件：[gd32h73x_75x_edout.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c)。

## 函数 API

提取到 11 个顶层函数声明/内联函数。

### `edout_deinit`

```c
void edout_deinit(void);
```

**说明：** deinitialize EDOUT (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:115](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L115)；[gd32h73x_75x_edout.c:49](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L49)。

### `edout_init`

```c
void edout_init(uint32_t pol, uint32_t max_loc, uint32_t cur_loc);
```

**说明：** initialize EDOUT (API_ID(0x0002U))
**参数：**
- `pol` \\[in\\]: the active polarity of the B-phase output signal selection only one parameter can be selected which is shown as below:
  - 取值/补充：EDOUT_POL_POSITIVE: active polarity is positive
  - 取值/补充：EDOUT_POL_NEGATIVE: active polarity is negative
- `max_loc` \\[in\\]: (max_loc+1) must be a multiple of four between 16~65536 (e.g. 0x000F: The maximum location value is 16 (16=4*4))
- `cur_loc` \\[in\\]: current location value, 0~locmax (locmax is the LOCMAX bit fields value of EDOUT_LOC register)
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:117](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L117)；[gd32h73x_75x_edout.c:67](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L67)。

### `edout_enable`

```c
void edout_enable(void);
```

**说明：** enable EDOUT (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:119](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L119)；[gd32h73x_75x_edout.c:107](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L107)。

### `edout_disable`

```c
void edout_disable(void);
```

**说明：** disable EDOUT (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:121](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L121)；[gd32h73x_75x_edout.c:118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L118)。

### `edout_polarity_config`

```c
void edout_polarity_config(uint32_t pol);
```

**说明：** set B-phase active polarity (API_ID(0x0005U))
**参数：**
- `pol` \\[in\\]: the active polarity of the B-phase output signal selection only one parameter can be selected which is shown as below:
  - 取值/补充：EDOUT_POL_POSITIVE: active polarity is positive
  - 取值/补充：EDOUT_POL_NEGATIVE: active polarity is negative
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:123](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L123)；[gd32h73x_75x_edout.c:132](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L132)。

### `edout_max_location_value_config`

```c
void edout_max_location_value_config(uint32_t max_loc);
```

**说明：** set the maximum location value for one rotation (API_ID(0x0006U))
**参数：**
- `max_loc` \\[in\\]: (max_loc+1) must be a multiple of four between 16~65536, e.g. 0x000F: The maximum location value is 16
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:125](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L125)；[gd32h73x_75x_edout.c:144](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L144)。

### `edout_output_counter_update`

```c
void edout_output_counter_update(int16_t num_edges, uint16_t phase_diff);
```

**说明：** update the output counter, used to set the phase difference and the number of edges for the next update period (API_ID(0x0007U))
**参数：**
- `num_edges` \\[in\\]: edge count, value range is -32767(0x8001)~32767(0x7FFF), positive means clockwise rotation,
  negative means counter-clockwise rotation
- `phase_diff` \\[in\\]: phase difference, value range is 2~65535, in units of PCLK
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:127](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L127)；[gd32h73x_75x_edout.c:163](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L163)。

### `edout_current_location_config`

```c
void edout_current_location_config(uint32_t cur_loc);
```

**说明：** set the current location value (API_ID(0x0008U))
**参数：**
- `cur_loc` \\[in\\]: current location value, 0~locmax (locmax is the LOCMAX bit fields value of EDOUT_LOC register)
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:129](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L129)；[gd32h73x_75x_edout.c:181](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L181)。

### `edout_current_location_get`

```c
uint16_t edout_current_location_get(void);
```

**说明：** get the current location value (API_ID(0x0009U))
**返回值：**
- current location value, 0~locmax (locmax is the LOCMAX bit fields value of EDOUT_LOC register)

定义位置：[gd32h73x_75x_edout.h:131](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L131)；[gd32h73x_75x_edout.c:199](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L199)。

### `edout_z_output_mode_config`

```c
void edout_z_output_mode_config(uint32_t mode);
```

**说明：** configure Z-phase output mode (API_ID(0x000AU))
**参数：**
- `mode` \\[in\\]: Z-phase output mode only one parameter can be selected which is shown as below:
  - 取值/补充：EDOUT_Z_OUTPUT_MODE0: output according to the current location
  - 取值/补充：EDOUT_Z_OUTPUT_MODE1: output according to the number of edges
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:133](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L133)；[gd32h73x_75x_edout.c:213](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L213)。

### `edout_z_output_start_loc_and_width_config`

```c
void edout_z_output_start_loc_and_width_config(uint32_t start_loc, uint32_t width);
```

**说明：** configure Z-phase output start location and width (API_ID(0x000BU))
**参数：**
- `start_loc` \\[in\\]: Z-phase output start location, when Z-phase output mode select EDOUT_Z_OUTPUT_MODE0: 0~locmax
  (locmax is the LOCMAX bit fields value of EDOUT_LOC register) when Z-phase output mode select EDOUT_Z_OUTPUT_MODE1:
  0~edges (edges is the EDGC bit fields value of EDOUT_OCNT register)
- `width` \\[in\\]: Z-phase output width when Z-phase output mode select EDOUT_Z_OUTPUT_MODE0: 0~(locmax - start_loc)
  (locmax is the LOCMAX bit fields value of EDOUT_LOC register) when Z-phase output mode select EDOUT_Z_OUTPUT_MODE1:
  0~(edges - start_loc) (edges is the EDGC bit fields value of EDOUT_OCNT register)
**返回值：**
- none

定义位置：[gd32h73x_75x_edout.h:135](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L135)；[gd32h73x_75x_edout.c:232](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_edout.c#L232)。

## 宏、寄存器与常量

共 32 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `EDOUT` | `EDOUT_BASE` | EDOUT base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L41) |
| `EDOUT_CTL` | `REG32((EDOUT) + 0x00000000U)` | EDOUT control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L44) |
| `EDOUT_ENABLE` | `REG32((EDOUT) + 0x00000004U)` | EDOUT enable register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L45) |
| `EDOUT_LOC` | `REG32((EDOUT) + 0x00000008U)` | EDOUT location register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L46) |
| `EDOUT_OCNT` | `REG32((EDOUT) + 0x0000000CU)` | EDOUT output counter register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L47) |
| `EDOUT_LCNT` | `REG32((EDOUT) + 0x00000010U)` | EDOUT location counter register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L48) |
| `EDOUT_ZCR` | `REG32((EDOUT) + 0x00000014U)` | EDOUT Z-phase configure register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L49) |
| `EDOUT_CTL_POL` | `BIT(0)` | active polarity of the B-phase output signal selection | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L53) |
| `EDOUT_ENABLE_EDOUTEN` | `BIT(0)` | EDOUT enable bit | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L56) |
| `EDOUT_LOC_LOCMAX` | `BITS(0,15)` | maximum location value for one rotation | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L59) |
| `EDOUT_OCNT_EDGC` | `BITS(0,15)` | number of edges of the A-phase and the B-phase signal for the next update period | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L62) |
| `EDOUT_OCNT_PDC` | `BITS(16,31)` | phase difference between the A-phase and the B-phase signal for the next update period | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L63) |
| `EDOUT_LCNT_LOCCNT` | `BITS(0,15)` | current location value | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L66) |
| `EDOUT_ZCR_ZOSP` | `BITS(0,15)` | Z-phase output start location | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L69) |
| `EDOUT_ZCR_ZOWH` | `BITS(16,23)` | Z-phase output width | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L70) |
| `EDOUT_ZCR_ZOMD` | `BIT(24)` | Z-phase output mode | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L71) |
| `EDOUT_POL_POSITIVE` | `((uint32_t)0x00000000U)` | active polarity is positive | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L75) |
| `EDOUT_POL_NEGATIVE` | `EDOUT_CTL_POL` | active polarity is negative | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L76) |
| `EDOUT_STATE_DISABLE` | `((uint32_t)0x00000000U)` | disable EDOUT | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L79) |
| `EDOUT_STATE_ENABLE` | `EDOUT_ENABLE_EDOUTEN` | enable EDOUT | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L80) |
| `EDOUT_Z_OUTPUT_MODE0` | `((uint32_t)0x00000000U)` | Z-phase output according to the current location | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L83) |
| `EDOUT_Z_OUTPUT_MODE1` | `EDOUT_ZCR_ZOMD` | Z-phase output according to the number of edges | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L84) |
| `LOCATION_LOW_VALUE` | `((uint32_t)0x0000000FU)` | minimum location value | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L90) |
| `LOCATION_HIGH_VALUE` | `((uint32_t)0x0000FFFFU)` | maximum location value | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L91) |
| `NOT_EDOUT_MAX_LOCATION_VAL(loc)` | `((LOCATION_HIGH_VALUE < (loc)) \|\| (LOCATION_LOW_VALUE > (loc)) \|\| (0U != (((loc) + 1U) % 4U)))` | — | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L92) |
| `NOT_EDOUT_CUR_LOCATION_VAL(loc)` | `(LOCATION_HIGH_VALUE < (loc))` | — | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L97) |
| `PHASE_DIFF_LOW_VALUE` | `((uint16_t)0x0002U)` | minimum phase difference value | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L100) |
| `NOT_EDOUT_PHASE_DIFF_VAL(phase_diff)` | `(PHASE_DIFF_LOW_VALUE > (phase_diff))` | — | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L101) |
| `START_LOCATION_HIGH_VALUE` | `((uint32_t)0x0000FFFFU)` | maximum start location value | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L104) |
| `NOT_EDOUT_Z_PHASE_START_LOCATION_VAL(loc)` | `(START_LOCATION_HIGH_VALUE < (loc))` | — | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L105) |
| `WIDTH_HIGH_VALUE` | `((uint32_t)0x0000FFFFU)` | maximum width value | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L108) |
| `NOT_EDOUT_Z_PHASE_WIDTH_VAL(width)` | `(WIDTH_HIGH_VALUE < (width))` | — | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_edout.h#L109) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
