# GD32H73X 75X TMU API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_tmu.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h)。
- 实现文件：[gd32h73x_75x_tmu.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c)。

## 函数 API

提取到 16 个顶层函数声明/内联函数。

### `tmu_deinit`

```c
void tmu_deinit(void);
```

**说明：** reset the TMU registers (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:135](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L135)；[gd32h73x_75x_tmu.c:46](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L46)。

### `tmu_struct_para_init`

```c
void tmu_struct_para_init(tmu_parameter_struct* init_struct);
```

**说明：** initialize the parameters of TMU struct with the default values (API_ID(0x0002U))
**参数：**
- `init_struct` \\[in\\]: pointer to init parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:137](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L137)；[gd32h73x_75x_tmu.c:58](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L58)。

### `tmu_init`

```c
void tmu_init(tmu_parameter_struct* init_struct);
```

**说明：** initialize TMU (API_ID(0x0003U))
**参数：**
- `init_struct` \\[in\\]: pointer to init parameter struct mode:
  TMU_MODE_COS,TMU_MODE_SIN,TMU_MODE_ATAN2,TMU_MODE_MODULUS,TMU_MODE_ATAN,
  TMU_MODE_COSH,TMU_MODE_SINH,TMU_MODE_ATANH,TMU_MODE_LN,TMU_MODE_SQRT scale:
  TMU_SCALING_FACTOR_x(x=1,2,4,8,16,32,64,128) dma_read: TMU_READ_DMA_DISABLE, TMU_READ_DMA_ENABLE dma_write:
  TMU_WRITE_DMA_DISABLE, TMU_WRITE_DMA_ENABLE read_times: TMU_READ_TIMES_1, TMU_READ_TIMES_2 write_times:
  TMU_WRITE_TIMES_1, TMU_WRITE_TIMES_2 output_width: TMU_OUTPUT_WIDTH_32, TMU_OUTPUT_WIDTH_16 input_width:
  TMU_INPUT_WIDTH_32, TMU_INPUT_WIDTH_16
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:139](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L139)；[gd32h73x_75x_tmu.c:94](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L94)。

### `tmu_read_interrupt_enable`

```c
void tmu_read_interrupt_enable(void);
```

**说明：** enable TMU read interrupt (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:143](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L143)；[gd32h73x_75x_tmu.c:118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L118)。

### `tmu_read_interrupt_disable`

```c
void tmu_read_interrupt_disable(void);
```

**说明：** disable TMU read interrupt (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:145](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L145)；[gd32h73x_75x_tmu.c:129](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L129)。

### `tmu_dma_read_enable`

```c
void tmu_dma_read_enable(void);
```

**说明：** enable TMU DMA read request (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:147](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L147)；[gd32h73x_75x_tmu.c:140](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L140)。

### `tmu_dma_read_disable`

```c
void tmu_dma_read_disable(void);
```

**说明：** disable TMU DMA read request (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:149](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L149)；[gd32h73x_75x_tmu.c:151](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L151)。

### `tmu_dma_write_enable`

```c
void tmu_dma_write_enable(void);
```

**说明：** enable TMU DMA write request (API_ID(0x0008U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:151](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L151)；[gd32h73x_75x_tmu.c:162](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L162)。

### `tmu_dma_write_disable`

```c
void tmu_dma_write_disable(void);
```

**说明：** disable TMU DMA write request (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:153](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L153)；[gd32h73x_75x_tmu.c:173](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L173)。

### `tmu_one_q31_write`

```c
void tmu_one_q31_write(uint32_t data);
```

**说明：** write one data in q1.31 format (API_ID(0x000AU))
**参数：**
- `data` \\[in\\]: the first input data only
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:157](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L157)；[gd32h73x_75x_tmu.c:184](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L184)。

### `tmu_two_q31_write`

```c
void tmu_two_q31_write(uint32_t data1, uint32_t data2);
```

**说明：** write two data in q1.31 format (API_ID(0x000BU))
**参数：**
- `data1` \\[in\\]: the first input data
- `data2` \\[in\\]: the second input data
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:159](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L159)；[gd32h73x_75x_tmu.c:196](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L196)。

### `tmu_two_q15_write`

```c
void tmu_two_q15_write(uint16_t data1, uint16_t data2);
```

**说明：** write two data in q1.15 format (API_ID(0x000CU))
**参数：**
- `data1` \\[in\\]: the first input data
- `data2` \\[in\\]: the second input data (this data is meaningless in mode4 ~ mode9)
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:161](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L161)；[gd32h73x_75x_tmu.c:209](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L209)。

### `tmu_one_q31_read`

```c
void tmu_one_q31_read(uint32_t* p);
```

**说明：** read one data in q1.31 format (API_ID(0x000DU))
**参数：**
- `p` \\[out\\]: pointer to the first output data only
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:163](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L163)；[gd32h73x_75x_tmu.c:220](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L220)。

### `tmu_two_q31_read`

```c
void tmu_two_q31_read(uint32_t* p1, uint32_t* p2);
```

**说明：** read two data in q1.31 format (API_ID(0x000EU))
**参数：**
- `p1` \\[out\\]: pointer to the first output data
- `p2` \\[out\\]: pointer to the second output data
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:165](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L165)；[gd32h73x_75x_tmu.c:240](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L240)。

### `tmu_two_q15_read`

```c
void tmu_two_q15_read(uint16_t* p1, uint16_t* p2);
```

**说明：** read two data in q1.15 format (API_ID(0x000FU))
**参数：**
- `p1` \\[out\\]: pointer to the first output data
- `p2` \\[out\\]: pointer to the second output data (this data is meaningless in mode4, mode7 ~ mode9)
**返回值：**
- none

定义位置：[gd32h73x_75x_tmu.h:167](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L167)；[gd32h73x_75x_tmu.c:264](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L264)。

### `tmu_flag_get`

```c
FlagStatus tmu_flag_get(uint32_t flag);
```

**说明：** get TMU flag (API_ID(0x0010U))
**参数：**
- `flag` \\[in\\]: the TMU flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TMU_FLAG_END: end of TMU operation flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_tmu.h:170](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L170)；[gd32h73x_75x_tmu.c:290](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tmu.c#L290)。

## 宏、寄存器与常量

共 49 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `TMU` | `TMU_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L41) |
| `TMU_CS` | `REG32(TMU + 0x00000000U)` | TMU control and status register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L44) |
| `TMU_IDATA` | `REG32(TMU + 0x00000004U)` | TMU input data register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L45) |
| `TMU_ODATA` | `REG32(TMU + 0x00000008U)` | TMU output data register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L46) |
| `TMU_CS_MODE` | `BITS(0,3)` | TMU operation mode selection | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L50) |
| `TMU_CS_FACTOR` | `BITS(8,10)` | scaling factor | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L51) |
| `TMU_CS_RIE` | `BIT(16)` | read TMU_ODATA interrupt enable | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L52) |
| `TMU_CS_RDEN` | `BIT(17)` | read TMU_ODATA DMA request enable | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L53) |
| `TMU_CS_WDEN` | `BIT(18)` | write TMU_IDATA DMA request enable | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L54) |
| `TMU_CS_ONUM` | `BIT(19)` | times the TMU_ODATA needs to be read | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L55) |
| `TMU_CS_INUM` | `BIT(20)` | times the TMU_IDATA needs to be write | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L56) |
| `TMU_CS_OWIDTH` | `BIT(21)` | width of output data | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L57) |
| `TMU_CS_IWIDTH` | `BIT(22)` | width of input data | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L58) |
| `TMU_CS_ENDF` | `BIT(31)` | end of TMU operation flag | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L59) |
| `TMU_IDATA_IDATA` | `BITS(0,31)` | the input data of TMU operation | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L62) |
| `TMU_ODATA_ODATA` | `BITS(0,31)` | the output data of TMU operation | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L65) |
| `TMU_MODE(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0))` | — | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L82) |
| `TMU_MODE_COS` | `TMU_MODE(0)` | mode0: m*cos(（源头文件注释存在字符编码异常）（源头文件注释存在字符编码异常）) | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L83) |
| `TMU_MODE_SIN` | `TMU_MODE(1)` | mode1: m*sin(（源头文件注释存在字符编码异常）（源头文件注释存在字符编码异常）) | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L84) |
| `TMU_MODE_ATAN2` | `TMU_MODE(2)` | mode2: atan2(y,x) | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L85) |
| `TMU_MODE_MODULUS` | `TMU_MODE(3)` | mode3: sqrt(x^2+y^2) | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L86) |
| `TMU_MODE_ATAN` | `TMU_MODE(4)` | mode4: atan(x) | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L87) |
| `TMU_MODE_COSH` | `TMU_MODE(5)` | mode5: cosh(x) | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L88) |
| `TMU_MODE_SINH` | `TMU_MODE(6)` | mode6: sinh(x) | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L89) |
| `TMU_MODE_ATANH` | `TMU_MODE(7)` | mode7: atanh(x) | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L90) |
| `TMU_MODE_LN` | `TMU_MODE(8)` | mode8: ln(x) | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L91) |
| `TMU_MODE_SQRT` | `TMU_MODE(9)` | mode9: sqrt(x) | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L92) |
| `SCALE(regval)` | `(BITS(8,10) & ((uint32_t)(regval) << 8))` | — | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L95) |
| `TMU_SCALING_FACTOR_1` | `SCALE(0)` | scaling factor = 1 | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L96) |
| `TMU_SCALING_FACTOR_2` | `SCALE(1)` | scaling factor = 2 | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L97) |
| `TMU_SCALING_FACTOR_4` | `SCALE(2)` | scaling factor = 4 | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L98) |
| `TMU_SCALING_FACTOR_8` | `SCALE(3)` | scaling factor = 8 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L99) |
| `TMU_SCALING_FACTOR_16` | `SCALE(4)` | scaling factor = 16 | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L100) |
| `TMU_SCALING_FACTOR_32` | `SCALE(5)` | scaling factor = 32 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L101) |
| `TMU_SCALING_FACTOR_64` | `SCALE(6)` | scaling factor = 64 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L102) |
| `TMU_SCALING_FACTOR_128` | `SCALE(7)` | scaling factor = 128 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L103) |
| `TMU_READ_DMA_DISABLE` | `((uint32_t)0x00000000U)` | disable DMA request to read TMU_ODATA | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L106) |
| `TMU_READ_DMA_ENABLE` | `TMU_CS_RDEN` | enable DMA request to read TMU_ODATA | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L107) |
| `TMU_WRITE_DMA_DISABLE` | `((uint32_t)0x00000000U)` | disable DMA request to write TMU_IDATA | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L110) |
| `TMU_WRITE_DMA_ENABLE` | `TMU_CS_WDEN` | enable DMA request to write TMU_IDATA | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L111) |
| `TMU_READ_TIMES_1` | `((uint32_t)0x00000000U)` | one 32-bit read operation | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L114) |
| `TMU_READ_TIMES_2` | `TMU_CS_ONUM` | two 32-bit read operation | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L115) |
| `TMU_WRITE_TIMES_1` | `((uint32_t)0x00000000U)` | one 32-bit write operation | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L118) |
| `TMU_WRITE_TIMES_2` | `TMU_CS_INUM` | two 32-bit write operation | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L119) |
| `TMU_OUTPUT_WIDTH_32` | `((uint32_t)0x00000000U)` | TMU_ODATA contains the output data in q1.31 format | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L122) |
| `TMU_OUTPUT_WIDTH_16` | `TMU_CS_OWIDTH` | TMU_ODATA contains the output data in q1.15 format | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L123) |
| `TMU_INPUT_WIDTH_32` | `((uint32_t)0x00000000U)` | TMU_IDATA contains the input data in q1.31 format | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L126) |
| `TMU_INPUT_WIDTH_16` | `TMU_CS_IWIDTH` | TMU_IDATA contains the input data in q1.15 format | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L127) |
| `TMU_FLAG_END` | `TMU_CS_ENDF` | end of TMU operation flag | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tmu.h#L130) |

## 类型定义

共 1 个 typedef 声明。

### 69 行

```c
typedef struct
{
    uint32_t mode;                                              /*!< mode of TMU operation */
    uint32_t scale;                                             /*!< scaling factor */
    uint32_t dma_read;                                          /*!< DMA request to read TMU_ODATA */
    uint32_t dma_write;                                         /*!< DMA request to write TMU_IDATA */
    uint32_t read_times;                                        /*!< times the TMU_ODATA needs to be read */
    uint32_t write_times;                                       /*!< times the TMU_IDATA needs to be write */
    uint32_t output_width;                                      /*!< width of output data */
    uint32_t input_width;                                       /*!< width of input data */
}tmu_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
