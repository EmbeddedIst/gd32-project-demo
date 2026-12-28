# GD32H73X 75X CRC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_crc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h)。
- 实现文件：[gd32h73x_75x_crc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c)。

## 函数 API

提取到 13 个顶层函数声明/内联函数。

### `crc_deinit`

```c
void crc_deinit(void);
```

**说明：** deinit CRC calculation unit (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:91](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L91)；[gd32h73x_75x_crc.c:48](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L48)。

### `crc_reverse_output_data_enable`

```c
void crc_reverse_output_data_enable(void);
```

**说明：** enable the reverse operation of output data (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:93](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L93)；[gd32h73x_75x_crc.c:63](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L63)。

### `crc_reverse_output_data_disable`

```c
void crc_reverse_output_data_disable(void);
```

**说明：** disable the reverse operation of output data (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:95](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L95)；[gd32h73x_75x_crc.c:75](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L75)。

### `crc_data_register_reset`

```c
void crc_data_register_reset(void);
```

**说明：** reset data register to the value of initialization data register (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:98](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L98)；[gd32h73x_75x_crc.c:86](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L86)。

### `crc_data_register_read`

```c
uint32_t crc_data_register_read(void);
```

**说明：** read the data register (API_ID(0x0005U))
**返回值：**
- 32-bit value of the data register

定义位置：[gd32h73x_75x_crc.h:100](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L100)；[gd32h73x_75x_crc.c:97](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L97)。

### `crc_free_data_register_read`

```c
uint8_t crc_free_data_register_read(void);
```

**说明：** read the free data register (API_ID(0x0006U))
**返回值：**
- 8-bit value of the free data register

定义位置：[gd32h73x_75x_crc.h:103](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L103)；[gd32h73x_75x_crc.c:110](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L110)。

### `crc_free_data_register_write`

```c
void crc_free_data_register_write(uint8_t free_data);
```

**说明：** write the free data register (API_ID(0x0007U))
**参数：**
- `free_data` \\[in\\]: specify 8-bit data
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:105](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L105)；[gd32h73x_75x_crc.c:123](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L123)。

### `crc_init_data_register_write`

```c
void crc_init_data_register_write(uint32_t init_data);
```

**说明：** write the initialization data register (API_ID(0x0008U))
**参数：**
- `init_data` \\[in\\]: specify 32-bit data
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:108](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L108)；[gd32h73x_75x_crc.c:134](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L134)。

### `crc_input_data_reverse_config`

```c
void crc_input_data_reverse_config(uint32_t data_reverse);
```

**说明：** configure the CRC input data function (API_ID(0x0009U))
**参数：**
- `data_reverse` \\[in\\]: specify input data reverse function only one parameter can be selected which is shown as below:
  - 取值/补充：CRC_INPUT_DATA_NOT: input data is not reversed
  - 取值/补充：CRC_INPUT_DATA_BYTE: input data is reversed on 8 bits
  - 取值/补充：CRC_INPUT_DATA_HALFWORD: input data is reversed on 16 bits
  - 取值/补充：CRC_INPUT_DATA_WORD: input data is reversed on 32 bits
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:110](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L110)；[gd32h73x_75x_crc.c:150](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L150)。

### `crc_polynomial_size_set`

```c
void crc_polynomial_size_set(uint32_t poly_size);
```

**说明：** configure the CRC size of polynomial function (API_ID(0x000AU))
**参数：**
- `poly_size` \\[in\\]: size of polynomial only one parameter can be selected which is shown as below:
  - 取值/补充：CRC_CTL_PS_32: 32-bit polynomial for CRC calculation
  - 取值/补充：CRC_CTL_PS_16: 16-bit polynomial for CRC calculation
  - 取值/补充：CRC_CTL_PS_8: 8-bit polynomial for CRC calculation
  - 取值/补充：CRC_CTL_PS_7: 7-bit polynomial for CRC calculation
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:113](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L113)；[gd32h73x_75x_crc.c:167](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L167)。

### `crc_polynomial_set`

```c
void crc_polynomial_set(uint32_t poly);
```

**说明：** configure the CRC polynomial value function (API_ID(0x000BU))
**参数：**
- `poly` \\[in\\]: configurable polynomial value
**返回值：**
- none

定义位置：[gd32h73x_75x_crc.h:115](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L115)；[gd32h73x_75x_crc.c:179](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L179)。

### `crc_single_data_calculate`

```c
uint32_t crc_single_data_calculate(uint32_t sdata, uint8_t data_format);
```

**说明：** CRC calculate single data (API_ID(0x000CU))
**参数：**
- `sdata` \\[in\\]: specify input data
- `data_format` \\[in\\]: input data format only one parameter can be selected which is shown as below:
  - 取值/补充：INPUT_FORMAT_WORD: input data in word format
  - 取值/补充：INPUT_FORMAT_HALFWORD: input data in half-word format
  - 取值/补充：INPUT_FORMAT_BYTE: input data in byte format
**返回值：**
- CRC calculate value

定义位置：[gd32h73x_75x_crc.h:118](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L118)；[gd32h73x_75x_crc.c:196](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L196)。

### `crc_block_data_calculate`

```c
uint32_t crc_block_data_calculate(void *array, uint32_t size, uint8_t data_format);
```

**说明：** CRC calculate a data array (API_ID(0x000DU))
**参数：**
- `array` \\[in\\]: pointer to the input data array
- `size` \\[in\\]: size of the array
- `data_format` \\[in\\]: input data format only one parameter can be selected which is shown as below:
  - 取值/补充：INPUT_FORMAT_WORD: input data in word format
  - 取值/补充：INPUT_FORMAT_HALFWORD: input data in half-word format
  - 取值/补充：INPUT_FORMAT_BYTE: input data in byte format
**返回值：**
- CRC calculate value

定义位置：[gd32h73x_75x_crc.h:120](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L120)；[gd32h73x_75x_crc.c:225](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_crc.c#L225)。

## 宏、寄存器与常量

共 27 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CRC` | `CRC_BASE` | CRC bsae address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L41) |
| `CRC_DATA` | `REG32((CRC) + 0x00000000U)` | CRC data register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L44) |
| `CRC_FDATA` | `REG32((CRC) + 0x00000004U)` | CRC free data register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L45) |
| `CRC_CTL` | `REG32((CRC) + 0x00000008U)` | CRC control register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L46) |
| `CRC_IDATA` | `REG32((CRC) + 0x00000010U)` | CRC initialization data register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L47) |
| `CRC_POLY` | `REG32((CRC) + 0x00000014U)` | CRC polynomial register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L48) |
| `CRC_DATA_DATA` | `BITS(0,31)` | CRC data bits | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L52) |
| `CRC_FDATA_FDATA` | `BITS(0,7)` | CRC free data bits | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L55) |
| `CRC_CTL_RST` | `BIT(0)` | CRC reset bit | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L58) |
| `CRC_CTL_PS` | `BITS(3,4)` | size of polynomial function bits | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L59) |
| `CRC_CTL_REV_I` | `BITS(5,6)` | input data reverse function bits | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L60) |
| `CRC_CTL_REV_O` | `BIT(7)` | output data reverse function bit | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L61) |
| `CRC_IDATA_IDATA` | `BITS(0,31)` | CRC initialization data bits | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L64) |
| `CRC_POLY_POLY` | `BITS(0,31)` | CRC polynomial value bits | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L67) |
| `CTL_PS(regval)` | `(BITS(3, 4) & ((uint32_t)(regval) << 3))` | — | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L71) |
| `CRC_CTL_PS_32` | `((uint8_t)CTL_PS(0))` | 32-bit polynomial for CRC calculation | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L72) |
| `CRC_CTL_PS_16` | `((uint8_t)CTL_PS(1))` | 16-bit polynomial for CRC calculation | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L73) |
| `CRC_CTL_PS_8` | `((uint8_t)CTL_PS(2))` | 8-bit polynomial for CRC calculation | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L74) |
| `CRC_CTL_PS_7` | `((uint8_t)CTL_PS(3))` | 7-bit polynomial for CRC calculation | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L75) |
| `CTL_REV_I(regval)` | `(BITS(5, 6) & ((uint32_t)(regval) << 5))` | — | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L78) |
| `CRC_INPUT_DATA_NOT` | `((uint8_t)CTL_REV_I(0))` | input data not reverse | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L79) |
| `CRC_INPUT_DATA_BYTE` | `((uint8_t)CTL_REV_I(1))` | input data reversed by byte type | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L80) |
| `CRC_INPUT_DATA_HALFWORD` | `((uint8_t)CTL_REV_I(2))` | input data reversed by half-word type | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L81) |
| `CRC_INPUT_DATA_WORD` | `((uint8_t)CTL_REV_I(3))` | input data reversed by word type | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L82) |
| `INPUT_FORMAT_WORD` | `0U` | input data in word format | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L85) |
| `INPUT_FORMAT_HALFWORD` | `1U` | input data in half-word format | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L86) |
| `INPUT_FORMAT_BYTE` | `2U` | input data in byte format | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_crc.h#L87) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
