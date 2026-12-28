# GD32H73X 75X CPDM API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_cpdm.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h)。
- 实现文件：[gd32h73x_75x_cpdm.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c)。

## 函数 API

提取到 9 个顶层函数声明/内联函数。

### `cpdm_enable`

```c
void cpdm_enable(uint32_t cpdm_periph);
```

**说明：** enable CPDM (API_ID(0x0001U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
**返回值：**
- none

定义位置：[gd32h73x_75x_cpdm.h:84](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L84)；[gd32h73x_75x_cpdm.c:60](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L60)。

### `cpdm_disable`

```c
void cpdm_disable(uint32_t cpdm_periph);
```

**说明：** disable CPDM (API_ID(0x0002U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
**返回值：**
- none

定义位置：[gd32h73x_75x_cpdm.h:86](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L86)；[gd32h73x_75x_cpdm.c:75](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L75)。

### `cpdm_delayline_sample_enable`

```c
void cpdm_delayline_sample_enable(uint32_t cpdm_periph);
```

**说明：** enable CPDM delay line sample module (API_ID(0x0003U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
**返回值：**
- none

定义位置：[gd32h73x_75x_cpdm.h:88](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L88)；[gd32h73x_75x_cpdm.c:90](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L90)。

### `cpdm_delayline_sample_disable`

```c
void cpdm_delayline_sample_disable(uint32_t cpdm_periph);
```

**说明：** disable CPDM delay line sample module (API_ID(0x0004U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
**返回值：**
- none

定义位置：[gd32h73x_75x_cpdm.h:90](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L90)；[gd32h73x_75x_cpdm.c:105](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L105)。

### `cpdm_output_clock_phase_select`

```c
void cpdm_output_clock_phase_select(uint32_t cpdm_periph, cpdm_output_phase_enum output_clock_phase);
```

**说明：** select CPDM output clock phase (API_ID(0x0005U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
- `output_clock_phase` \\[in\\]: the output clock phase, refer to cpdm_output_phase_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_0: output clock phase = input clock
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_1: output clock phase = input clock + 1 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_2: output clock phase = input clock + 2 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_3: output clock phase = input clock + 3 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_4: output clock phase = input clock + 4 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_5: output clock phase = input clock + 5 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_6: output clock phase = input clock + 6 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_7: output clock phase = input clock + 7 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_8: output clock phase = input clock + 8 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_9: output clock phase = input clock + 9 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_10: output clock phase = input clock + 10 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_11: output clock phase = input clock + 11 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_12: output clock phase = input clock + 12 * UNIT delay
**返回值：**
- none

定义位置：[gd32h73x_75x_cpdm.h:94](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L94)；[gd32h73x_75x_cpdm.c:135](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L135)。

### `cpdm_delay_step_config`

```c
void cpdm_delay_step_config(uint32_t cpdm_periph, uint8_t delay_step);
```

**说明：** configure CPDM delay step (API_ID(0x0006U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
- `delay_step` \\[in\\]: 0 ~ 127
**返回值：**
- none

定义位置：[gd32h73x_75x_cpdm.h:96](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L96)；[gd32h73x_75x_cpdm.c:156](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L156)。

### `cpdm_delayline_length_valid_flag_get`

```c
FlagStatus cpdm_delayline_length_valid_flag_get(uint32_t cpdm_periph);
```

**说明：** get delay line length valid flag (API_ID(0x0007U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_cpdm.h:98](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L98)；[gd32h73x_75x_cpdm.c:176](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L176)。

### `cpdm_delayline_length_get`

```c
uint16_t cpdm_delayline_length_get(uint32_t cpdm_periph);
```

**说明：** get delay line length (API_ID(0x0008U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
**返回值：**
- the value of delay line length, 0x00~0xFFF

定义位置：[gd32h73x_75x_cpdm.h:100](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L100)；[gd32h73x_75x_cpdm.c:200](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L200)。

### `cpdm_clock_output`

```c
ErrStatus cpdm_clock_output(uint32_t cpdm_periph, cpdm_output_phase_enum output_clock_phase);
```

**说明：** configure CPDM clock output (API_ID(0x0009U))
**参数：**
- `cpdm_periph` \\[in\\]: the clock phase delay module of SDIO only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_SDIO0: clock phase delay module of SDIO0
  - 取值/补充：CPDM_SDIO1: clock phase delay module of SDIO1
- `output_clock_phase` \\[in\\]: the output clock phase, refer to cpdm_output_phase_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_0: output clock phase = input clock
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_1: output clock phase = input clock + 1 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_2: output clock phase = input clock + 2 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_3: output clock phase = input clock + 3 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_4: output clock phase = input clock + 4 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_5: output clock phase = input clock + 5 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_6: output clock phase = input clock + 6 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_7: output clock phase = input clock + 7 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_8: output clock phase = input clock + 8 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_9: output clock phase = input clock + 9 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_10: output clock phase = input clock + 10 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_11: output clock phase = input clock + 11 * UNIT delay
  - 取值/补充：CPDM_OUTPUT_PHASE_SELECTION_12: output clock phase = input clock + 12 * UNIT delay
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cpdm.h:104](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L104)；[gd32h73x_75x_cpdm.c:231](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cpdm.c#L231)。

## 宏、寄存器与常量

共 12 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CPDM_SDIO0` | `(SDIO0 + 0x00001000U)` | SDIO0 CPDM base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L41) |
| `CPDM_SDIO1` | `(SDIO1 + 0x00000400U)` | SDIO1 CPDM base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L42) |
| `CPDM_CTL(cpdmx)` | `REG32((cpdmx) + 0x00000000U)` | CPDM control register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L45) |
| `CPDM_CFG(cpdmx)` | `REG32((cpdmx) + 0x00000004U)` | CPDM configuration register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L46) |
| `CPDM_CTL_CPDMEN` | `BIT(0)` | CPDM enable | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L50) |
| `CPDM_CTL_DLSEN` | `BIT(1)` | CPDM delay line sample module enable | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L51) |
| `CPDM_CFG_CPSEL` | `BITS(0,3)` | select the phase of the output clock | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L54) |
| `CPDM_CFG_DLSTCNT` | `BITS(8,14)` | define a delay step count for a unit delay UNIT | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L55) |
| `CPDM_CFG_DLLEN` | `BITS(16,27)` | delay line length | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L56) |
| `CPDM_CFG_DLLENF` | `BIT(31)` | valid mark of delay line length | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L57) |
| `CPDM_MAX_DELAY_STEP_COUNT` | `((uint32_t)0x0000007FU)` | max UNIT value | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L78) |
| `CPDM_MAX_PHASE` | `((uint32_t)0x0000000CU)` | max select value of the phase | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cpdm.h#L79) |

## 类型定义

共 1 个 typedef 声明。

### 61 行

```c
typedef enum
{
    CPDM_OUTPUT_PHASE_SELECTION_0 = 0,                             /*!< output clock phase = input clock */
    CPDM_OUTPUT_PHASE_SELECTION_1,                                 /*!< output clock phase = input clock + 1 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_2,                                 /*!< output clock phase = input clock + 2 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_3,                                 /*!< output clock phase = input clock + 3 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_4,                                 /*!< output clock phase = input clock + 4 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_5,                                 /*!< output clock phase = input clock + 5 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_6,                                 /*!< output clock phase = input clock + 6 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_7,                                 /*!< output clock phase = input clock + 7 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_8,                                 /*!< output clock phase = input clock + 8 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_9,                                 /*!< output clock phase = input clock + 9 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_10,                                /*!< output clock phase = input clock + 10 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_11,                                /*!< output clock phase = input clock + 11 * UNIT delay */
    CPDM_OUTPUT_PHASE_SELECTION_12,                                /*!< output clock phase = input clock + 12 * UNIT delay */
}cpdm_output_phase_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
