# GD32H73X 75X EXTI API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_exti.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h)。
- 实现文件：[gd32h73x_75x_exti.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c)。

## 函数 API

提取到 12 个顶层函数声明/内联函数。

### `exti_deinit`

```c
void exti_deinit(void);
```

**说明：** deinitialize the EXTI (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:387](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L387)；[gd32h73x_75x_exti.c:45](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L45)。

### `exti_init`

```c
void exti_init(exti_line_enum linex, exti_mode_enum mode, exti_trig_type_enum trig_type);
```

**说明：** initialize the EXTI line x (API_ID(0x0002U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
- `mode` \\[in\\]: interrupt or event mode, refer to exti_mode_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_INTERRUPT: interrupt mode
  - 取值/补充：EXTI_EVENT: event mode
- `trig_type` \\[in\\]: interrupt and event trigger type, refer to exti_trig_type_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_TRIG_RISING: rising edge trigger
  - 取值/补充：EXTI_TRIG_FALLING: falling trigger
  - 取值/补充：EXTI_TRIG_BOTH: rising and falling trigger
  - 取值/补充：EXTI_TRIG_NONE: without rising edge or falling edge trigger
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:389](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L389)；[gd32h73x_75x_exti.c:78](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L78)。

### `exti_interrupt_enable`

```c
void exti_interrupt_enable(exti_line_enum linex);
```

**说明：** enable the interrupts from EXTI line x (API_ID(0x0003U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:391](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L391)；[gd32h73x_75x_exti.c:126](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L126)。

### `exti_interrupt_disable`

```c
void exti_interrupt_disable(exti_line_enum linex);
```

**说明：** disable the interrupts from EXTI line x (API_ID(0x0004U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:393](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L393)；[gd32h73x_75x_exti.c:139](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L139)。

### `exti_event_enable`

```c
void exti_event_enable(exti_line_enum linex);
```

**说明：** enable the events from EXTI line x (API_ID(0x0005U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:395](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L395)；[gd32h73x_75x_exti.c:152](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L152)。

### `exti_event_disable`

```c
void exti_event_disable(exti_line_enum linex);
```

**说明：** disable the events from EXTI line x (API_ID(0x0006U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:397](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L397)；[gd32h73x_75x_exti.c:165](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L165)。

### `exti_software_interrupt_enable`

```c
void exti_software_interrupt_enable(exti_line_enum linex);
```

**说明：** enable the software interrupt event from EXTI line x (API_ID(0x0007U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:399](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L399)；[gd32h73x_75x_exti.c:178](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L178)。

### `exti_software_interrupt_disable`

```c
void exti_software_interrupt_disable(exti_line_enum linex);
```

**说明：** disable the software interrupt event from EXTI line x (API_ID(0x0008U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:401](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L401)；[gd32h73x_75x_exti.c:191](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L191)。

### `exti_flag_get`

```c
FlagStatus exti_flag_get(exti_line_enum linex);
```

**说明：** get EXTI line x interrupt pending flag (API_ID(0x0009U))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- FlagStatus: status of flag (RESET or SET)

定义位置：[gd32h73x_75x_exti.h:405](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L405)；[gd32h73x_75x_exti.c:204](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L204)。

### `exti_flag_clear`

```c
void exti_flag_clear(exti_line_enum linex);
```

**说明：** clear EXTI line x interrupt pending flag (API_ID(0x000AU))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:407](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L407)；[gd32h73x_75x_exti.c:225](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L225)。

### `exti_interrupt_flag_get`

```c
FlagStatus exti_interrupt_flag_get(exti_line_enum linex);
```

**说明：** get EXTI line x interrupt pending flag (API_ID(0x000BU))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- FlagStatus: status of flag (RESET or SET)

定义位置：[gd32h73x_75x_exti.h:409](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L409)；[gd32h73x_75x_exti.c:238](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L238)。

### `exti_interrupt_flag_clear`

```c
void exti_interrupt_flag_clear(exti_line_enum linex);
```

**说明：** clear EXTI line x interrupt pending flag (API_ID(0x000CU))
**参数：**
- `linex` \\[in\\]: EXTI line number, refer to exti_line_enum only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_x (x=0..37): EXTI line x
**返回值：**
- none

定义位置：[gd32h73x_75x_exti.h:411](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L411)；[gd32h73x_75x_exti.c:259](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exti.c#L259)。

## 宏、寄存器与常量

共 252 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `EXTI` | `EXTI_BASE` | EXTI base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L41) |
| `EXTI_INTEN0` | `REG32(EXTI + 0x00000000U)` | interrupt enable register 0 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L44) |
| `EXTI_EVEN0` | `REG32(EXTI + 0x00000004U)` | event enable register 0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L45) |
| `EXTI_RTEN0` | `REG32(EXTI + 0x00000008U)` | rising edge trigger enable register 0 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L46) |
| `EXTI_FTEN0` | `REG32(EXTI + 0x0000000CU)` | falling edge trigger enable register 0 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L47) |
| `EXTI_SWIEV0` | `REG32(EXTI + 0x00000010U)` | software interrupt event register 0 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L48) |
| `EXTI_PD0` | `REG32(EXTI + 0x00000014U)` | pending register 0 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L49) |
| `EXTI_INTEN1` | `REG32(EXTI + 0x00000018U)` | interrupt enable register 1 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L50) |
| `EXTI_EVEN1` | `REG32(EXTI + 0x0000001CU)` | event enable register 1 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L51) |
| `EXTI_RTEN1` | `REG32(EXTI + 0x00000020U)` | rising edge trigger enable register 1 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L52) |
| `EXTI_FTEN1` | `REG32(EXTI + 0x00000024U)` | falling edge trigger enable register 1 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L53) |
| `EXTI_SWIEV1` | `REG32(EXTI + 0x00000028U)` | software interrupt event register 1 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L54) |
| `EXTI_PD1` | `REG32(EXTI + 0x0000002CU)` | pending register 1 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L55) |
| `EXTI_INTEN0_INTEN0` | `BIT(0)` | interrupt from line 0 | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L59) |
| `EXTI_INTEN0_INTEN1` | `BIT(1)` | interrupt from line 1 | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L60) |
| `EXTI_INTEN0_INTEN2` | `BIT(2)` | interrupt from line 2 | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L61) |
| `EXTI_INTEN0_INTEN3` | `BIT(3)` | interrupt from line 3 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L62) |
| `EXTI_INTEN0_INTEN4` | `BIT(4)` | interrupt from line 4 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L63) |
| `EXTI_INTEN0_INTEN5` | `BIT(5)` | interrupt from line 5 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L64) |
| `EXTI_INTEN0_INTEN6` | `BIT(6)` | interrupt from line 6 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L65) |
| `EXTI_INTEN0_INTEN7` | `BIT(7)` | interrupt from line 7 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L66) |
| `EXTI_INTEN0_INTEN8` | `BIT(8)` | interrupt from line 8 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L67) |
| `EXTI_INTEN0_INTEN9` | `BIT(9)` | interrupt from line 9 | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L68) |
| `EXTI_INTEN0_INTEN10` | `BIT(10)` | interrupt from line 10 | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L69) |
| `EXTI_INTEN0_INTEN11` | `BIT(11)` | interrupt from line 11 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L70) |
| `EXTI_INTEN0_INTEN12` | `BIT(12)` | interrupt from line 12 | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L71) |
| `EXTI_INTEN0_INTEN13` | `BIT(13)` | interrupt from line 13 | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L72) |
| `EXTI_INTEN0_INTEN14` | `BIT(14)` | interrupt from line 14 | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L73) |
| `EXTI_INTEN0_INTEN15` | `BIT(15)` | interrupt from line 15 | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L74) |
| `EXTI_INTEN0_INTEN16` | `BIT(16)` | interrupt from line 16 | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L75) |
| `EXTI_INTEN0_INTEN17` | `BIT(17)` | interrupt from line 17 | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L76) |
| `EXTI_INTEN0_INTEN18` | `BIT(18)` | interrupt from line 18 | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L77) |
| `EXTI_INTEN0_INTEN19` | `BIT(19)` | interrupt from line 19 | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L78) |
| `EXTI_INTEN0_INTEN20` | `BIT(20)` | interrupt from line 20 | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L79) |
| `EXTI_INTEN0_INTEN21` | `BIT(21)` | interrupt from line 21 | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L80) |
| `EXTI_INTEN0_INTEN22` | `BIT(22)` | interrupt from line 22 | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L81) |
| `EXTI_INTEN0_INTEN23` | `BIT(23)` | interrupt from line 23 | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L82) |
| `EXTI_INTEN0_INTEN24` | `BIT(24)` | interrupt from line 24 | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L83) |
| `EXTI_INTEN0_INTEN25` | `BIT(25)` | interrupt from line 25 | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L84) |
| `EXTI_INTEN0_INTEN26` | `BIT(26)` | interrupt from line 26 | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L85) |
| `EXTI_INTEN0_INTEN27` | `BIT(27)` | interrupt from line 27 | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L86) |
| `EXTI_INTEN0_INTEN28` | `BIT(28)` | interrupt from line 28 | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L87) |
| `EXTI_INTEN0_INTEN29` | `BIT(29)` | interrupt from line 29 | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L88) |
| `EXTI_INTEN0_INTEN30` | `BIT(30)` | interrupt from line 30 | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L89) |
| `EXTI_INTEN0_INTEN31` | `BIT(31)` | interrupt from line 31 | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L90) |
| `EXTI_EVEN0_EVEN0` | `BIT(0)` | event from line 0 | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L93) |
| `EXTI_EVEN0_EVEN1` | `BIT(1)` | event from line 1 | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L94) |
| `EXTI_EVEN0_EVEN2` | `BIT(2)` | event from line 2 | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L95) |
| `EXTI_EVEN0_EVEN3` | `BIT(3)` | event from line 3 | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L96) |
| `EXTI_EVEN0_EVEN4` | `BIT(4)` | event from line 4 | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L97) |
| `EXTI_EVEN0_EVEN5` | `BIT(5)` | event from line 5 | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L98) |
| `EXTI_EVEN0_EVEN6` | `BIT(6)` | event from line 6 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L99) |
| `EXTI_EVEN0_EVEN7` | `BIT(7)` | event from line 7 | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L100) |
| `EXTI_EVEN0_EVEN8` | `BIT(8)` | event from line 8 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L101) |
| `EXTI_EVEN0_EVEN9` | `BIT(9)` | event from line 9 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L102) |
| `EXTI_EVEN0_EVEN10` | `BIT(10)` | event from line 10 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L103) |
| `EXTI_EVEN0_EVEN11` | `BIT(11)` | event from line 11 | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L104) |
| `EXTI_EVEN0_EVEN12` | `BIT(12)` | event from line 12 | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L105) |
| `EXTI_EVEN0_EVEN13` | `BIT(13)` | event from line 13 | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L106) |
| `EXTI_EVEN0_EVEN14` | `BIT(14)` | event from line 14 | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L107) |
| `EXTI_EVEN0_EVEN15` | `BIT(15)` | event from line 15 | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L108) |
| `EXTI_EVEN0_EVEN16` | `BIT(16)` | event from line 16 | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L109) |
| `EXTI_EVEN0_EVEN17` | `BIT(17)` | event from line 17 | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L110) |
| `EXTI_EVEN0_EVEN18` | `BIT(18)` | event from line 18 | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L111) |
| `EXTI_EVEN0_EVEN19` | `BIT(19)` | event from line 19 | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L112) |
| `EXTI_EVEN0_EVEN20` | `BIT(20)` | event from line 20 | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L113) |
| `EXTI_EVEN0_EVEN21` | `BIT(21)` | event from line 21 | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L114) |
| `EXTI_EVEN0_EVEN22` | `BIT(22)` | event from line 22 | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L115) |
| `EXTI_EVEN0_EVEN23` | `BIT(23)` | event from line 23 | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L116) |
| `EXTI_EVEN0_EVEN24` | `BIT(24)` | event from line 24 | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L117) |
| `EXTI_EVEN0_EVEN25` | `BIT(25)` | event from line 25 | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L118) |
| `EXTI_EVEN0_EVEN26` | `BIT(26)` | event from line 26 | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L119) |
| `EXTI_EVEN0_EVEN27` | `BIT(27)` | event from line 27 | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L120) |
| `EXTI_EVEN0_EVEN28` | `BIT(28)` | event from line 28 | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L121) |
| `EXTI_EVEN0_EVEN29` | `BIT(29)` | event from line 29 | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L122) |
| `EXTI_EVEN0_EVEN30` | `BIT(30)` | event from line 30 | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L123) |
| `EXTI_EVEN0_EVEN31` | `BIT(31)` | event from line 31 | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L124) |
| `EXTI_RTEN0_RTEN0` | `BIT(0)` | rising edge from line 0 | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L127) |
| `EXTI_RTEN0_RTEN1` | `BIT(1)` | rising edge from line 1 | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L128) |
| `EXTI_RTEN0_RTEN2` | `BIT(2)` | rising edge from line 2 | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L129) |
| `EXTI_RTEN0_RTEN3` | `BIT(3)` | rising edge from line 3 | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L130) |
| `EXTI_RTEN0_RTEN4` | `BIT(4)` | rising edge from line 4 | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L131) |
| `EXTI_RTEN0_RTEN5` | `BIT(5)` | rising edge from line 5 | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L132) |
| `EXTI_RTEN0_RTEN6` | `BIT(6)` | rising edge from line 6 | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L133) |
| `EXTI_RTEN0_RTEN7` | `BIT(7)` | rising edge from line 7 | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L134) |
| `EXTI_RTEN0_RTEN8` | `BIT(8)` | rising edge from line 8 | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L135) |
| `EXTI_RTEN0_RTEN9` | `BIT(9)` | rising edge from line 9 | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L136) |
| `EXTI_RTEN0_RTEN10` | `BIT(10)` | rising edge from line 10 | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L137) |
| `EXTI_RTEN0_RTEN11` | `BIT(11)` | rising edge from line 11 | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L138) |
| `EXTI_RTEN0_RTEN12` | `BIT(12)` | rising edge from line 12 | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L139) |
| `EXTI_RTEN0_RTEN13` | `BIT(13)` | rising edge from line 13 | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L140) |
| `EXTI_RTEN0_RTEN14` | `BIT(14)` | rising edge from line 14 | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L141) |
| `EXTI_RTEN0_RTEN15` | `BIT(15)` | rising edge from line 15 | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L142) |
| `EXTI_RTEN0_RTEN16` | `BIT(16)` | rising edge from line 16 | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L143) |
| `EXTI_RTEN0_RTEN17` | `BIT(17)` | rising edge from line 17 | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L144) |
| `EXTI_RTEN0_RTEN18` | `BIT(18)` | rising edge from line 18 | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L145) |
| `EXTI_RTEN0_RTEN19` | `BIT(19)` | rising edge from line 19 | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L146) |
| `EXTI_RTEN0_RTEN20` | `BIT(20)` | rising edge from line 20 | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L147) |
| `EXTI_RTEN0_RTEN21` | `BIT(21)` | rising edge from line 21 | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L148) |
| `EXTI_RTEN0_RTEN22` | `BIT(22)` | rising edge from line 22 | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L149) |
| `EXTI_RTEN0_RTEN23` | `BIT(23)` | rising edge from line 23 | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L150) |
| `EXTI_RTEN0_RTEN24` | `BIT(24)` | rising edge from line 24 | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L151) |
| `EXTI_RTEN0_RTEN25` | `BIT(25)` | rising edge from line 25 | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L152) |
| `EXTI_RTEN0_RTEN26` | `BIT(26)` | rising edge from line 26 | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L153) |
| `EXTI_RTEN0_RTEN27` | `BIT(27)` | rising edge from line 27 | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L154) |
| `EXTI_RTEN0_RTEN28` | `BIT(28)` | rising edge from line 28 | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L155) |
| `EXTI_RTEN0_RTEN29` | `BIT(29)` | rising edge from line 29 | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L156) |
| `EXTI_RTEN0_RTEN30` | `BIT(30)` | rising edge from line 30 | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L157) |
| `EXTI_RTEN0_RTEN31` | `BIT(31)` | rising edge from line 31 | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L158) |
| `EXTI_FTEN0_FTEN0` | `BIT(0)` | falling edge from line 0 | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L161) |
| `EXTI_FTEN0_FTEN1` | `BIT(1)` | falling edge from line 1 | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L162) |
| `EXTI_FTEN0_FTEN2` | `BIT(2)` | falling edge from line 2 | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L163) |
| `EXTI_FTEN0_FTEN3` | `BIT(3)` | falling edge from line 3 | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L164) |
| `EXTI_FTEN0_FTEN4` | `BIT(4)` | falling edge from line 4 | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L165) |
| `EXTI_FTEN0_FTEN5` | `BIT(5)` | falling edge from line 5 | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L166) |
| `EXTI_FTEN0_FTEN6` | `BIT(6)` | falling edge from line 6 | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L167) |
| `EXTI_FTEN0_FTEN7` | `BIT(7)` | falling edge from line 7 | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L168) |
| `EXTI_FTEN0_FTEN8` | `BIT(8)` | falling edge from line 8 | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L169) |
| `EXTI_FTEN0_FTEN9` | `BIT(9)` | falling edge from line 9 | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L170) |
| `EXTI_FTEN0_FTEN10` | `BIT(10)` | falling edge from line 10 | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L171) |
| `EXTI_FTEN0_FTEN11` | `BIT(11)` | falling edge from line 11 | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L172) |
| `EXTI_FTEN0_FTEN12` | `BIT(12)` | falling edge from line 12 | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L173) |
| `EXTI_FTEN0_FTEN13` | `BIT(13)` | falling edge from line 13 | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L174) |
| `EXTI_FTEN0_FTEN14` | `BIT(14)` | falling edge from line 14 | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L175) |
| `EXTI_FTEN0_FTEN15` | `BIT(15)` | falling edge from line 15 | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L176) |
| `EXTI_FTEN0_FTEN16` | `BIT(16)` | falling edge from line 16 | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L177) |
| `EXTI_FTEN0_FTEN17` | `BIT(17)` | falling edge from line 17 | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L178) |
| `EXTI_FTEN0_FTEN18` | `BIT(18)` | falling edge from line 18 | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L179) |
| `EXTI_FTEN0_FTEN19` | `BIT(19)` | falling edge from line 19 | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L180) |
| `EXTI_FTEN0_FTEN20` | `BIT(20)` | falling edge from line 20 | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L181) |
| `EXTI_FTEN0_FTEN21` | `BIT(21)` | falling edge from line 21 | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L182) |
| `EXTI_FTEN0_FTEN22` | `BIT(22)` | falling edge from line 22 | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L183) |
| `EXTI_FTEN0_FTEN23` | `BIT(23)` | falling edge from line 23 | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L184) |
| `EXTI_FTEN0_FTEN24` | `BIT(24)` | falling edge from line 24 | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L185) |
| `EXTI_FTEN0_FTEN25` | `BIT(25)` | falling edge from line 25 | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L186) |
| `EXTI_FTEN0_FTEN26` | `BIT(26)` | falling edge from line 26 | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L187) |
| `EXTI_FTEN0_FTEN27` | `BIT(27)` | falling edge from line 27 | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L188) |
| `EXTI_FTEN0_FTEN28` | `BIT(28)` | falling edge from line 28 | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L189) |
| `EXTI_FTEN0_FTEN29` | `BIT(29)` | falling edge from line 29 | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L190) |
| `EXTI_FTEN0_FTEN30` | `BIT(30)` | falling edge from line 30 | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L191) |
| `EXTI_FTEN0_FTEN31` | `BIT(31)` | falling edge from line 31 | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L192) |
| `EXTI_SWIEV0_SWIEV0` | `BIT(0)` | software interrupt/event request from line 0 | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L195) |
| `EXTI_SWIEV0_SWIEV1` | `BIT(1)` | software interrupt/event request from line 1 | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L196) |
| `EXTI_SWIEV0_SWIEV2` | `BIT(2)` | software interrupt/event request from line 2 | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L197) |
| `EXTI_SWIEV0_SWIEV3` | `BIT(3)` | software interrupt/event request from line 3 | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L198) |
| `EXTI_SWIEV0_SWIEV4` | `BIT(4)` | software interrupt/event request from line 4 | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L199) |
| `EXTI_SWIEV0_SWIEV5` | `BIT(5)` | software interrupt/event request from line 5 | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L200) |
| `EXTI_SWIEV0_SWIEV6` | `BIT(6)` | software interrupt/event request from line 6 | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L201) |
| `EXTI_SWIEV0_SWIEV7` | `BIT(7)` | software interrupt/event request from line 7 | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L202) |
| `EXTI_SWIEV0_SWIEV8` | `BIT(8)` | software interrupt/event request from line 8 | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L203) |
| `EXTI_SWIEV0_SWIEV9` | `BIT(9)` | software interrupt/event request from line 9 | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L204) |
| `EXTI_SWIEV0_SWIEV10` | `BIT(10)` | software interrupt/event request from line 10 | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L205) |
| `EXTI_SWIEV0_SWIEV11` | `BIT(11)` | software interrupt/event request from line 11 | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L206) |
| `EXTI_SWIEV0_SWIEV12` | `BIT(12)` | software interrupt/event request from line 12 | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L207) |
| `EXTI_SWIEV0_SWIEV13` | `BIT(13)` | software interrupt/event request from line 13 | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L208) |
| `EXTI_SWIEV0_SWIEV14` | `BIT(14)` | software interrupt/event request from line 14 | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L209) |
| `EXTI_SWIEV0_SWIEV15` | `BIT(15)` | software interrupt/event request from line 15 | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L210) |
| `EXTI_SWIEV0_SWIEV16` | `BIT(16)` | software interrupt/event request from line 16 | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L211) |
| `EXTI_SWIEV0_SWIEV17` | `BIT(17)` | software interrupt/event request from line 17 | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L212) |
| `EXTI_SWIEV0_SWIEV18` | `BIT(18)` | software interrupt/event request from line 18 | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L213) |
| `EXTI_SWIEV0_SWIEV19` | `BIT(19)` | software interrupt/event request from line 19 | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L214) |
| `EXTI_SWIEV0_SWIEV20` | `BIT(20)` | software interrupt/event request from line 20 | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L215) |
| `EXTI_SWIEV0_SWIEV21` | `BIT(21)` | software interrupt/event request from line 21 | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L216) |
| `EXTI_SWIEV0_SWIEV22` | `BIT(22)` | software interrupt/event request from line 22 | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L217) |
| `EXTI_SWIEV0_SWIEV23` | `BIT(23)` | software interrupt/event request from line 23 | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L218) |
| `EXTI_SWIEV0_SWIEV24` | `BIT(24)` | software interrupt/event request from line 24 | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L219) |
| `EXTI_SWIEV0_SWIEV25` | `BIT(25)` | software interrupt/event request from line 25 | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L220) |
| `EXTI_SWIEV0_SWIEV26` | `BIT(26)` | software interrupt/event request from line 26 | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L221) |
| `EXTI_SWIEV0_SWIEV27` | `BIT(27)` | software interrupt/event request from line 27 | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L222) |
| `EXTI_SWIEV0_SWIEV28` | `BIT(28)` | software interrupt/event request from line 28 | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L223) |
| `EXTI_SWIEV0_SWIEV29` | `BIT(29)` | software interrupt/event request from line 29 | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L224) |
| `EXTI_SWIEV0_SWIEV30` | `BIT(30)` | software interrupt/event request from line 30 | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L225) |
| `EXTI_SWIEV0_SWIEV31` | `BIT(31)` | software interrupt/event request from line 31 | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L226) |
| `EXTI_PD0_PD0` | `BIT(0)` | interrupt pending status from line 0 | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L229) |
| `EXTI_PD0_PD1` | `BIT(1)` | interrupt pending status from line 1 | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L230) |
| `EXTI_PD0_PD2` | `BIT(2)` | interrupt pending status from line 2 | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L231) |
| `EXTI_PD0_PD3` | `BIT(3)` | interrupt pending status from line 3 | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L232) |
| `EXTI_PD0_PD4` | `BIT(4)` | interrupt pending status from line 4 | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L233) |
| `EXTI_PD0_PD5` | `BIT(5)` | interrupt pending status from line 5 | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L234) |
| `EXTI_PD0_PD6` | `BIT(6)` | interrupt pending status from line 6 | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L235) |
| `EXTI_PD0_PD7` | `BIT(7)` | interrupt pending status from line 7 | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L236) |
| `EXTI_PD0_PD8` | `BIT(8)` | interrupt pending status from line 8 | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L237) |
| `EXTI_PD0_PD9` | `BIT(9)` | interrupt pending status from line 9 | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L238) |
| `EXTI_PD0_PD10` | `BIT(10)` | interrupt pending status from line 10 | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L239) |
| `EXTI_PD0_PD11` | `BIT(11)` | interrupt pending status from line 11 | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L240) |
| `EXTI_PD0_PD12` | `BIT(12)` | interrupt pending status from line 12 | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L241) |
| `EXTI_PD0_PD13` | `BIT(13)` | interrupt pending status from line 13 | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L242) |
| `EXTI_PD0_PD14` | `BIT(14)` | interrupt pending status from line 14 | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L243) |
| `EXTI_PD0_PD15` | `BIT(15)` | interrupt pending status from line 15 | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L244) |
| `EXTI_PD0_PD16` | `BIT(16)` | interrupt pending status from line 16 | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L245) |
| `EXTI_PD0_PD17` | `BIT(17)` | interrupt pending status from line 17 | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L246) |
| `EXTI_PD0_PD18` | `BIT(18)` | interrupt pending status from line 18 | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L247) |
| `EXTI_PD0_PD19` | `BIT(19)` | interrupt pending status from line 19 | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L248) |
| `EXTI_PD0_PD20` | `BIT(20)` | interrupt pending status from line 20 | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L249) |
| `EXTI_PD0_PD21` | `BIT(21)` | interrupt pending status from line 21 | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L250) |
| `EXTI_PD0_PD22` | `BIT(22)` | interrupt pending status from line 22 | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L251) |
| `EXTI_PD0_PD23` | `BIT(23)` | interrupt pending status from line 23 | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L252) |
| `EXTI_PD0_PD24` | `BIT(24)` | interrupt pending status from line 24 | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L253) |
| `EXTI_PD0_PD25` | `BIT(25)` | interrupt pending status from line 25 | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L254) |
| `EXTI_PD0_PD26` | `BIT(26)` | interrupt pending status from line 26 | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L255) |
| `EXTI_PD0_PD27` | `BIT(27)` | interrupt pending status from line 27 | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L256) |
| `EXTI_PD0_PD28` | `BIT(28)` | interrupt pending status from line 28 | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L257) |
| `EXTI_PD0_PD29` | `BIT(29)` | interrupt pending status from line 29 | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L258) |
| `EXTI_PD0_PD30` | `BIT(30)` | interrupt pending status from line 30 | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L259) |
| `EXTI_PD0_PD31` | `BIT(31)` | interrupt pending status from line 31 | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L260) |
| `EXTI_INTEN1_INTEN32` | `BIT(0)` | interrupt from line 32 | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L263) |
| `EXTI_INTEN1_INTEN33` | `BIT(1)` | interrupt from line 33 | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L264) |
| `EXTI_INTEN1_INTEN34` | `BIT(2)` | interrupt from line 34 | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L265) |
| `EXTI_INTEN1_INTEN35` | `BIT(3)` | interrupt from line 35 | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L266) |
| `EXTI_INTEN1_INTEN36` | `BIT(4)` | interrupt from line 36 | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L267) |
| `EXTI_INTEN1_INTEN37` | `BIT(5)` | interrupt from line 37 | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L268) |
| `EXTI_EVEN1_EVEN32` | `BIT(0)` | event from line 32 | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L271) |
| `EXTI_EVEN1_EVEN33` | `BIT(1)` | event from line 33 | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L272) |
| `EXTI_EVEN1_EVEN34` | `BIT(2)` | event from line 34 | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L273) |
| `EXTI_EVEN1_EVEN35` | `BIT(3)` | event from line 35 | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L274) |
| `EXTI_EVEN1_EVEN36` | `BIT(4)` | event from line 36 | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L275) |
| `EXTI_EVEN1_EVEN37` | `BIT(5)` | event from line 37 | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L276) |
| `EXTI_RTEN1_RTEN32` | `BIT(0)` | rising edge from line 32 | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L279) |
| `EXTI_RTEN1_RTEN33` | `BIT(1)` | rising edge from line 33 | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L280) |
| `EXTI_RTEN1_RTEN34` | `BIT(2)` | rising edge from line 34 | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L281) |
| `EXTI_RTEN1_RTEN35` | `BIT(3)` | rising edge from line 35 | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L282) |
| `EXTI_RTEN1_RTEN36` | `BIT(4)` | rising edge from line 36 | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L283) |
| `EXTI_RTEN1_RTEN37` | `BIT(5)` | rising edge from line 37 | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L284) |
| `EXTI_FTEN1_FTEN32` | `BIT(0)` | falling edge from line 32 | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L287) |
| `EXTI_FTEN1_FTEN33` | `BIT(1)` | falling edge from line 33 | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L288) |
| `EXTI_FTEN1_FTEN34` | `BIT(2)` | falling edge from line 34 | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L289) |
| `EXTI_FTEN1_FTEN35` | `BIT(3)` | falling edge from line 35 | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L290) |
| `EXTI_FTEN1_FTEN36` | `BIT(4)` | falling edge from line 36 | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L291) |
| `EXTI_FTEN1_FTEN37` | `BIT(5)` | falling edge from line 37 | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L292) |
| `EXTI_SWIEV1_SWIEV32` | `BIT(0)` | software interrupt/event request from line 32 | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L295) |
| `EXTI_SWIEV1_SWIEV33` | `BIT(1)` | software interrupt/event request from line 33 | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L296) |
| `EXTI_SWIEV1_SWIEV34` | `BIT(2)` | software interrupt/event request from line 34 | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L297) |
| `EXTI_SWIEV1_SWIEV35` | `BIT(3)` | software interrupt/event request from line 35 | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L298) |
| `EXTI_SWIEV1_SWIEV36` | `BIT(4)` | software interrupt/event request from line 36 | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L299) |
| `EXTI_SWIEV1_SWIEV37` | `BIT(5)` | software interrupt/event request from line 37 | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L300) |
| `EXTI_PD1_PD32` | `BIT(0)` | interrupt pending status from line 32 | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L303) |
| `EXTI_PD1_PD33` | `BIT(1)` | interrupt pending status from line 33 | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L304) |
| `EXTI_PD1_PD34` | `BIT(2)` | interrupt pending status from line 34 | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L305) |
| `EXTI_PD1_PD35` | `BIT(3)` | interrupt pending status from line 35 | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L306) |
| `EXTI_PD1_PD36` | `BIT(4)` | interrupt pending status from line 36 | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L307) |
| `EXTI_PD1_PD37` | `BIT(5)` | interrupt pending status from line 37 | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L308) |
| `EXTI_GROUPIDX_BIT(groupidx, bitpos)` | `(((uint32_t)(groupidx) << 8U) \| (uint32_t)(bitpos))` | — | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L312) |
| `EXTI_REG_VAL(linex)` | `(EXTI + ((uint32_t)(linex) >> 8U))` | — | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L313) |
| `EXTI_BIT_POS(linex)` | `BIT((uint32_t)(linex) & 0x1FU)` | — | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L314) |
| `EXTI_GROUP0_OFFSET` | `0x00000000U` | the index offset of EXTI group0 | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L317) |
| `EXTI_GROUP1_OFFSET` | `0x00000018U` | the index offset of EXTI group1 | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L318) |
| `EXTI_INTEN(exti_group)` | `REG32((uint32_t)(exti_group) + 0x00000000U)` | the index offset of register INTEN in the registe group | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L321) |
| `EXTI_EVEN(exti_group)` | `REG32((uint32_t)(exti_group) + 0x00000004U)` | the index offset of register EVEN in the registe group | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L322) |
| `EXTI_RTEN(exti_group)` | `REG32((uint32_t)(exti_group) + 0x00000008U)` | the index offset of register RTEN in the registe group | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L323) |
| `EXTI_FTEN(exti_group)` | `REG32((uint32_t)(exti_group) + 0x0000000CU)` | the index offset of register FTEN in the registe group | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L324) |
| `EXTI_SWIEV(exti_group)` | `REG32((uint32_t)(exti_group) + 0x00000010U)` | the index offset of register SWIEV in the registe group | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L325) |
| `EXTI_PD(exti_group)` | `REG32((uint32_t)(exti_group) + 0x00000014U)` | the index offset of register PD in the registe group | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exti.h#L326) |

## 类型定义

共 3 个 typedef 声明。

### 329 行

```c
typedef enum {
    EXTI_0      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 0U),    /*!< EXTI line 0 */
    EXTI_1      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 1U),    /*!< EXTI line 1 */
    EXTI_2      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 2U),    /*!< EXTI line 2 */
    EXTI_3      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 3U),    /*!< EXTI line 3 */
    EXTI_4      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 4U),    /*!< EXTI line 4 */
    EXTI_5      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 5U),    /*!< EXTI line 5 */
    EXTI_6      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 6U),    /*!< EXTI line 6 */
    EXTI_7      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 7U),    /*!< EXTI line 7 */
    EXTI_8      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 8U),    /*!< EXTI line 8 */
    EXTI_9      = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 9U),    /*!< EXTI line 9 */
    EXTI_10     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 10U),   /*!< EXTI line 10 */
    EXTI_11     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 11U),   /*!< EXTI line 11 */
    EXTI_12     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 12U),   /*!< EXTI line 12 */
    EXTI_13     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 13U),   /*!< EXTI line 13 */
    EXTI_14     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 14U),   /*!< EXTI line 14 */
    EXTI_15     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 15U),   /*!< EXTI line 15 */
    EXTI_16     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 16U),   /*!< EXTI line 16 */
    EXTI_17     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 17U),   /*!< EXTI line 17 */
    EXTI_18     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 18U),   /*!< EXTI line 18 */
    EXTI_19     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 19U),   /*!< EXTI line 19 */
    EXTI_20     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 20U),   /*!< EXTI line 20 */
    EXTI_21     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 21U),   /*!< EXTI line 21 */
    EXTI_22     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 22U),   /*!< EXTI line 22 */
    EXTI_23     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 23U),   /*!< EXTI line 23 */
    EXTI_24     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 24U),   /*!< EXTI line 24 */
    EXTI_25     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 25U),   /*!< EXTI line 25 */
    EXTI_26     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 26U),   /*!< EXTI line 26 */
    EXTI_27     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 27U),   /*!< EXTI line 27 */
    EXTI_28     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 28U),   /*!< EXTI line 28 */
    EXTI_29     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 29U),   /*!< EXTI line 29 */
    EXTI_30     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 30U),   /*!< EXTI line 30 */
    EXTI_31     = EXTI_GROUPIDX_BIT(EXTI_GROUP0_OFFSET, 31U),   /*!< EXTI line 31 */
    EXTI_32     = EXTI_GROUPIDX_BIT(EXTI_GROUP1_OFFSET, 32U),   /*!< EXTI line 32 */
    EXTI_33     = EXTI_GROUPIDX_BIT(EXTI_GROUP1_OFFSET, 33U),   /*!< EXTI line 33 */
    EXTI_34     = EXTI_GROUPIDX_BIT(EXTI_GROUP1_OFFSET, 34U),   /*!< EXTI line 34 */
    EXTI_35     = EXTI_GROUPIDX_BIT(EXTI_GROUP1_OFFSET, 35U),   /*!< EXTI line 35 */
    EXTI_36     = EXTI_GROUPIDX_BIT(EXTI_GROUP1_OFFSET, 36U),   /*!< EXTI line 36 */
    EXTI_37     = EXTI_GROUPIDX_BIT(EXTI_GROUP1_OFFSET, 37U)    /*!< EXTI line 37 */
} exti_line_enum;
```

### 371 行

```c
typedef enum {
    EXTI_INTERRUPT = 0,                                         /*!< EXTI interrupt mode */
    EXTI_EVENT                                                  /*!< EXTI event mode */
} exti_mode_enum;
```

### 377 行

```c
typedef enum {
    EXTI_TRIG_RISING = 0,                                       /*!< EXTI rising edge trigger */
    EXTI_TRIG_FALLING,                                          /*!< EXTI falling edge trigger */
    EXTI_TRIG_BOTH,                                             /*!< EXTI rising and falling edge trigger */
    EXTI_TRIG_NONE                                              /*!< without rising edge or falling edge trigger */
} exti_trig_type_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
