# GD32H73X 75X RAMECCMU API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_rameccmu.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h)。
- 实现文件：[gd32h73x_75x_rameccmu.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c)。

## 函数 API

提取到 13 个顶层函数声明/内联函数。

### `rameccmu_deinit`

```c
void rameccmu_deinit(uint32_t rameccmu_periph);
```

**说明：** deinit RAMECCMU unit (API_ID(0x0001U))
**参数：**
- `rameccmu_periph` \\[in\\]: RAMECCMUx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:151](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L151)；[gd32h73x_75x_rameccmu.c:45](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L45)。

### `rameccmu_monitor_failing_address_get`

```c
uint32_t rameccmu_monitor_failing_address_get(rameccmu_monitor_enum rameccmu_monitor);
```

**说明：** get RAMECCMU monitor ECC failing address (API_ID(0x0002U))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
**返回值：**
- ECC error failing address

定义位置：[gd32h73x_75x_rameccmu.h:155](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L155)；[gd32h73x_75x_rameccmu.c:124](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L124)。

### `rameccmu_monitor_failing_data_low_bits_get`

```c
uint32_t rameccmu_monitor_failing_data_low_bits_get(rameccmu_monitor_enum rameccmu_monitor);
```

**说明：** get RAMECCMU monitor ECC failing data low 32 bits (API_ID(0x0003U))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
**返回值：**
- ECC failing data low 32 bits

定义位置：[gd32h73x_75x_rameccmu.h:157](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L157)；[gd32h73x_75x_rameccmu.c:144](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L144)。

### `rameccmu_monitor_failing_data_high_bits_get`

```c
uint32_t rameccmu_monitor_failing_data_high_bits_get(rameccmu_monitor_enum rameccmu_monitor);
```

**说明：** get RAMECCMU monitor ECC failing data high 32 bits (API_ID(0x0004U))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
**返回值：**
- ECC failing data high 32 bits

定义位置：[gd32h73x_75x_rameccmu.h:159](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L159)；[gd32h73x_75x_rameccmu.c:164](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L164)。

### `rameccmu_monitor_failing_ecc_error_code_get`

```c
uint32_t rameccmu_monitor_failing_ecc_error_code_get(rameccmu_monitor_enum rameccmu_monitor);
```

**说明：** get RAMECCMU monitor failing ECC error code (API_ID(0x0005U))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
**返回值：**
- ECC failing error code

定义位置：[gd32h73x_75x_rameccmu.h:161](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L161)；[gd32h73x_75x_rameccmu.c:184](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L184)。

### `rameccmu_global_interrupt_enable`

```c
void rameccmu_global_interrupt_enable(uint32_t rameccmu_periph, uint32_t interrupt);
```

**说明：** enable RAMECCMU global ECC interrupt (API_ID(0x0006U))
**参数：**
- `rameccmu_periph` \\[in\\]: RAMECCMU only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0: RAMECCMU for region 0
  - 取值/补充：RAMECCMU1: RAMECCMU for region 1
- `interrupt` \\[in\\]: global ECC interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_INT_ECC_GLOBAL_ERROR: ECC global error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_SINGLE_ERROR: ECC single error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR: ECC double error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:165](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L165)；[gd32h73x_75x_rameccmu.c:204](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L204)。

### `rameccmu_global_interrupt_disable`

```c
void rameccmu_global_interrupt_disable(uint32_t rameccmu_periph, uint32_t interrupt);
```

**说明：** disable RAMECCMU global ECC interrupt (API_ID(0x0007U))
**参数：**
- `rameccmu_periph` \\[in\\]: RAMECCMU only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0: RAMECCMU for region 0
  - 取值/补充：RAMECCMU1: RAMECCMU for region 1
- `interrupt` \\[in\\]: global ECC interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_INT_ECC_GLOBAL_ERROR: ECC global error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_SINGLE_ERROR: ECC single error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR: ECC double error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:167](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L167)；[gd32h73x_75x_rameccmu.c:224](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L224)。

### `rameccmu_monitor_interrupt_enable`

```c
void rameccmu_monitor_interrupt_enable(rameccmu_monitor_enum rameccmu_monitor, uint32_t monitor_interrupt);
```

**说明：** enable RAMECCMU monitor ECC error interrupt (API_ID(0x0008U))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
- `monitor_interrupt` \\[in\\]: RAMECCMU monitor interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_INT_ECC_SINGLE_ERROR: ECC single error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR: ECC double error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write interrupt
  - 取值/补充：RAMECCMU_INT_ECC_ERROR_LATCHING: ECC error latching
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:169](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L169)；[gd32h73x_75x_rameccmu.c:250](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L250)。

### `rameccmu_monitor_interrupt_disable`

```c
void rameccmu_monitor_interrupt_disable(rameccmu_monitor_enum rameccmu_monitor, uint32_t monitor_interrupt);
```

**说明：** disable RAMECCMU monitor ECC error interrupt (API_ID(0x0009U))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
- `monitor_interrupt` \\[in\\]: RAMECCMU monitor interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_INT_ECC_SINGLE_ERROR: ECC single error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR: ECC double error interrupt
  - 取值/补充：RAMECCMU_INT_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write interrupt
  - 取值/补充：RAMECCMU_INT_ECC_ERROR_LATCHING: ECC error latching
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L171)；[gd32h73x_75x_rameccmu.c:276](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L276)。

### `rameccmu_monitor_flag_get`

```c
FlagStatus rameccmu_monitor_flag_get(rameccmu_monitor_enum rameccmu_monitor, uint32_t flag);
```

**说明：** get RAMECCMU monitor ECC error flag (API_ID(0x000AU))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
- `flag` \\[in\\]: RAMECCMU monitor flag one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_FLAG_ECC_SINGLE_ERROR: ECC single error detected and corrected flag
  - 取值/补充：RAMECCMU_FLAG_ECC_DOUBLE_ERROR: ECC double error detected flag
  - 取值/补充：RAMECCMU_FLAG_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write detected flag
**返回值：**
- RESET or SET

定义位置：[gd32h73x_75x_rameccmu.h:173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L173)；[gd32h73x_75x_rameccmu.c:301](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L301)。

### `rameccmu_monitor_flag_clear`

```c
void rameccmu_monitor_flag_clear(rameccmu_monitor_enum rameccmu_monitor, uint32_t flag);
```

**说明：** clear RAMECCMU monitor ECC error flag (API_ID(0x000BU))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
- `flag` \\[in\\]: RAMECCMU monitor flag one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_FLAG_ECC_SINGLE_ERROR: ECC single error detected and corrected flag
  - 取值/补充：RAMECCMU_FLAG_ECC_DOUBLE_ERROR: ECC double error detected flag
  - 取值/补充：RAMECCMU_FLAG_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write detected flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L175)；[gd32h73x_75x_rameccmu.c:332](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L332)。

### `rameccmu_monitor_interrupt_flag_get`

```c
FlagStatus rameccmu_monitor_interrupt_flag_get(rameccmu_monitor_enum rameccmu_monitor, uint32_t int_flag);
```

**说明：** get RAMECCMU monitor ECC interrupt error flag (API_ID(0x000CU))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
- `int_flag` \\[in\\]: RAMECCMU monitor flag one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_INT_FLAG_ECC_SINGLE_ERROR: ECC single error detected and corrected flag
  - 取值/补充：RAMECCMU_INT_FLAG_ECC_DOUBLE_ERROR: ECC double error detected flag
  - 取值/补充：RAMECCMU_INT_FLAG_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write detected flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L177)；[gd32h73x_75x_rameccmu.c:357](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L357)。

### `rameccmu_monitor_interrupt_flag_clear`

```c
void rameccmu_monitor_interrupt_flag_clear(rameccmu_monitor_enum rameccmu_monitor, uint32_t int_flag);
```

**说明：** clear RAMECCMU monitor interrupt ECC error flag (API_ID(0x000DU))
**参数：**
- `rameccmu_monitor` \\[in\\]: RAMECCMU monitor only one parameter can be selected which is shown as below:
  - 取值/补充：RAMECCMU0_MONITOR0: RAMECCMU0 monitor 0
  - 取值/补充：RAMECCMU0_MONITOR1: RAMECCMU0 monitor 1
  - 取值/补充：RAMECCMU0_MONITOR2: RAMECCMU0 monitor 2
  - 取值/补充：RAMECCMU0_MONITOR3: RAMECCMU0 monitor 3
  - 取值/补充：RAMECCMU0_MONITOR4: RAMECCMU0 monitor 4
  - 取值/补充：RAMECCMU1_MONITOR0: RAMECCMU1 monitor 0
  - 取值/补充：RAMECCMU1_MONITOR1: RAMECCMU1 monitor 1
  - 取值/补充：RAMECCMU1_MONITOR2: RAMECCMU1 monitor 2
- `int_flag` \\[in\\]: RAMECCMU monitor flag one or more parameters can be selected which are shown as below:
  - 取值/补充：RAMECCMU_INT_FLAG_ECC_SINGLE_ERROR: ECC single error detected and corrected flag
  - 取值/补充：RAMECCMU_INT_FLAG_ECC_DOUBLE_ERROR: ECC double error detected flag
  - 取值/补充：RAMECCMU_INT_FLAG_ECC_DOUBLE_ERROR_BYTE_WRITE: ECC double error on byte write detected flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rameccmu.h:179](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L179)；[gd32h73x_75x_rameccmu.c:395](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rameccmu.c#L395)。

## 宏、寄存器与常量

共 65 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `RAMECCMU0` | `(RAMECCMU_BASE + 0x09FE6000U)` | RAMECCMU for Region 0 | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L41) |
| `RAMECCMU1` | `RAMECCMU_BASE` | RAMECCMU for Region 1 | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L42) |
| `RAMECCMU_INT(rameccmux)` | `REG32((rameccmux) + 0x00000000U)` | RAMECCMU global interrupt register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L45) |
| `RAMECCMU_M0CTL(rameccmux)` | `REG32((rameccmux) + 0x00000020U)` | RAMECCMU monitor 0 control register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L47) |
| `RAMECCMU_M0STAT(rameccmux)` | `REG32((rameccmux) + 0x00000024U)` | RAMECCMU monitor 0 status register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L48) |
| `RAMECCMU_M0FADDR(rameccmux)` | `REG32((rameccmux) + 0x00000028U)` | RAMECCMU monitor 0 ECC failing address register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L49) |
| `RAMECCMU_M0FDL(rameccmux)` | `REG32((rameccmux) + 0x0000002CU)` | RAMECCMU monitor 0 ECC failing data low register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L50) |
| `RAMECCMU_M0FDH(rameccmux)` | `REG32((rameccmux) + 0x00000030U)` | RAMECCMU monitor 0 ECC failing data high register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L51) |
| `RAMECCMU_M0FECODE(rameccmux)` | `REG32((rameccmux) + 0x00000034U)` | RAMECCMU monitor 0 failing ECC error code register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L52) |
| `RAMECCMU_M1CTL(rameccmux)` | `REG32((rameccmux) + 0x00000040U)` | RAMECCMU monitor 1 control register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L54) |
| `RAMECCMU_M1STAT(rameccmux)` | `REG32((rameccmux) + 0x00000044U)` | RAMECCMU monitor 1 status register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L55) |
| `RAMECCMU_M1FADDR(rameccmux)` | `REG32((rameccmux) + 0x00000048U)` | RAMECCMU monitor 1 ECC failing address register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L56) |
| `RAMECCMU_M1FDL(rameccmux)` | `REG32((rameccmux) + 0x0000004CU)` | RAMECCMU monitor 1 ECC failing data low register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L57) |
| `RAMECCMU_M1FDH(rameccmux)` | `REG32((rameccmux) + 0x00000050U)` | RAMECCMU monitor 1 ECC failing data high register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L58) |
| `RAMECCMU_M1FECODE(rameccmux)` | `REG32((rameccmux) + 0x00000054U)` | RAMECCMU monitor 1 failing ECC error code register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L59) |
| `RAMECCMU_M2CTL(rameccmux)` | `REG32((rameccmux) + 0x00000060U)` | RAMECCMU monitor 2 control register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L61) |
| `RAMECCMU_M2STAT(rameccmux)` | `REG32((rameccmux) + 0x00000064U)` | RAMECCMU monitor 2 status register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L62) |
| `RAMECCMU_M2FADDR(rameccmux)` | `REG32((rameccmux) + 0x00000068U)` | RAMECCMU monitor 2 ECC failing address register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L63) |
| `RAMECCMU_M2FDL(rameccmux)` | `REG32((rameccmux) + 0x0000006CU)` | RAMECCMU monitor 2 ECC failing data low register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L64) |
| `RAMECCMU_M2FDH(rameccmux)` | `REG32((rameccmux) + 0x00000070U)` | RAMECCMU monitor 2 ECC failing data high register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L65) |
| `RAMECCMU_M2FECODE(rameccmux)` | `REG32((rameccmux) + 0x00000074U)` | RAMECCMU monitor 2 failing ECC error code register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L66) |
| `RAMECCMU_M3CTL(rameccmux)` | `REG32((rameccmux) + 0x00000080U)` | RAMECCMU monitor 3 control register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L68) |
| `RAMECCMU_M3STAT(rameccmux)` | `REG32((rameccmux) + 0x00000084U)` | RAMECCMU monitor 3 status register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L69) |
| `RAMECCMU_M3FADDR(rameccmux)` | `REG32((rameccmux) + 0x00000088U)` | RAMECCMU monitor 3 ECC failing address register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L70) |
| `RAMECCMU_M3FDL(rameccmux)` | `REG32((rameccmux) + 0x0000008CU)` | RAMECCMU monitor 3 ECC failing data low register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L71) |
| `RAMECCMU_M3FDH(rameccmux)` | `REG32((rameccmux) + 0x00000090U)` | RAMECCMU monitor 3 ECC failing data high register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L72) |
| `RAMECCMU_M3FECODE(rameccmux)` | `REG32((rameccmux) + 0x00000094U)` | RAMECCMU monitor 3 failing ECC error code register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L73) |
| `RAMECCMU_M4CTL(rameccmux)` | `REG32((rameccmux) + 0x000000A0U)` | RAMECCMU monitor 4 control register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L75) |
| `RAMECCMU_M4STAT(rameccmux)` | `REG32((rameccmux) + 0x000000A4U)` | RAMECCMU monitor 4 status register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L76) |
| `RAMECCMU_M4FADDR(rameccmux)` | `REG32((rameccmux) + 0x000000A8U)` | RAMECCMU monitor 4 ECC failing address register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L77) |
| `RAMECCMU_M4FDL(rameccmux)` | `REG32((rameccmux) + 0x000000ACU)` | RAMECCMU monitor 4 ECC failing data low register | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L78) |
| `RAMECCMU_M4FDH(rameccmux)` | `REG32((rameccmux) + 0x000000B0U)` | RAMECCMU monitor 4 ECC failing data high register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L79) |
| `RAMECCMU_M4FECODE(rameccmux)` | `REG32((rameccmux) + 0x000000B4U)` | RAMECCMU monitor 4 failing ECC error code register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L80) |
| `RAMECCMU_INT_GEIE` | `BIT(0)` | global ECC interrupt enable | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L84) |
| `RAMECCMU_INT_GESERRIE` | `BIT(1)` | global ECC single error interrupt enable | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L85) |
| `RAMECCMU_INT_GEDERRIE` | `BIT(2)` | global ECC double error interrupt enable | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L86) |
| `RAMECCMU_INT_GEDERRBWIE` | `BIT(3)` | global ECC double error on byte write interrupt enable | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L87) |
| `RAMECCMU_MXCTL_ECCSERRIE` | `BIT(2)` | ECC single error interrupt enable | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L90) |
| `RAMECCMU_MXCTL_ECCDERRIE` | `BIT(3)` | ECC double error interrupt enable | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L91) |
| `RAMECCMU_MXCTL_ECCDERRBWIE` | `BIT(4)` | ECC double error on byte write interrupt enable | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L92) |
| `RAMECCMU_MXCTL_ECCERRLATEN` | `BIT(5)` | ECC error latching enable | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L93) |
| `RAMECCMU_MXSTAT_ECCSERRDCF` | `BIT(0)` | ECC single error detected and corrected flag | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L96) |
| `RAMECCMU_MXSTAT_ECCDERRDF` | `BIT(1)` | ECC double error detected flag | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L97) |
| `RAMECCMU_MXSTAT_ECCDERRBWDF` | `BIT(2)` | ECC double error on byte write detected flag | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L98) |
| `RAMECCMU_MXFADDR_ECCFADDR` | `BITS(0,31)` | ECC error failing address | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L101) |
| `RAMECCMU_MXFDL_ECCFDL` | `BITS(0,31)` | ECC failing data low bits | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L104) |
| `RAMECCMU_MXFDH_ECCFDH` | `BITS(0,31)` | ECC failing data high bits | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L107) |
| `RAMECCMU_MXFECODE_ECCFECODE` | `BITS(0,31)` | ECC failing error code | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L110) |
| `RAMECCMU_MXCTL(rameccmu_monitor)` | `REG32(RAMECCMU0 - ((uint32_t)(rameccmu_monitor) >> 4U)*0x09FE6000U + 0x20U + ((rameccmu_monitor) & 0x0FU) * 0x20U)` | RAMECCMU monitor control register | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L127) |
| `RAMECCMU_MXSTAT(rameccmu_monitor)` | `REG32(RAMECCMU0 - ((uint32_t)(rameccmu_monitor) >> 4U)*0x09FE6000U + 0x24U + ((rameccmu_monitor) & 0x0FU) * 0x20U)` | RAMECCMU monitor status register | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L128) |
| `RAMECCMU_MXFADDR(rameccmu_monitor)` | `REG32(RAMECCMU0 - ((uint32_t)(rameccmu_monitor) >> 4U)*0x09FE6000U + 0x28U + ((rameccmu_monitor) & 0x0FU) * 0x20U)` | RAMECCMU monitor ECC failing address register | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L129) |
| `RAMECCMU_MXFDL(rameccmu_monitor)` | `REG32(RAMECCMU0 - ((uint32_t)(rameccmu_monitor) >> 4U)*0x09FE6000U + 0x2CU + ((rameccmu_monitor) & 0x0FU) * 0x20U)` | RAMECCMU monitor ECC failing data low register | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L130) |
| `RAMECCMU_MXFDH(rameccmu_monitor)` | `REG32(RAMECCMU0 - ((uint32_t)(rameccmu_monitor) >> 4U)*0x09FE6000U + 0x30U + ((rameccmu_monitor) & 0x0FU) * 0x20U)` | RAMECCMU monitor ECC failing data high register | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L131) |
| `RAMECCMU_MXFECODE(rameccmu_monitor)` | `REG32(RAMECCMU0 - ((uint32_t)(rameccmu_monitor) >> 4U)*0x09FE6000U + 0x34U + ((rameccmu_monitor) & 0x0FU) * 0x20U)` | RAMECCMU monitor failing ECC error code register | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L132) |
| `RAMECCMU_INT_ECC_GLOBAL_ERROR` | `BIT(0)` | ECC global error interrupt | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L134) |
| `RAMECCMU_INT_ECC_SINGLE_ERROR` | `BIT(1)` | ECC single error interrupt | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L135) |
| `RAMECCMU_INT_ECC_DOUBLE_ERROR` | `BIT(2)` | ECC double error interrupt | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L136) |
| `RAMECCMU_INT_ECC_DOUBLE_ERROR_BYTE_WRITE` | `BIT(3)` | ECC double error on byte write interrupt | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L137) |
| `RAMECCMU_INT_ECC_ERROR_LATCHING` | `BIT(4)` | ECC error latching | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L138) |
| `RAMECCMU_FLAG_ECC_SINGLE_ERROR` | `RAMECCMU_MXSTAT_ECCSERRDCF` | ECC single error detected and corrected flag | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L140) |
| `RAMECCMU_FLAG_ECC_DOUBLE_ERROR` | `RAMECCMU_MXSTAT_ECCDERRDF` | ECC double error detected flag | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L141) |
| `RAMECCMU_FLAG_ECC_DOUBLE_ERROR_BYTE_WRITE` | `RAMECCMU_MXSTAT_ECCDERRBWDF` | ECC double error on byte write detected flag | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L142) |
| `RAMECCMU_INT_FLAG_ECC_SINGLE_ERROR` | `RAMECCMU_MXSTAT_ECCSERRDCF` | ECC single error detected and corrected flag | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L144) |
| `RAMECCMU_INT_FLAG_ECC_DOUBLE_ERROR` | `RAMECCMU_MXSTAT_ECCDERRDF` | ECC double error detected flag | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L145) |
| `RAMECCMU_INT_FLAG_ECC_DOUBLE_ERROR_BYTE_WRITE` | `RAMECCMU_MXSTAT_ECCDERRBWDF` | ECC double error on byte write detected flag | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rameccmu.h#L146) |

## 类型定义

共 1 个 typedef 声明。

### 114 行

```c
typedef enum 
{
    RAMECCMU0_MONITOR0 = 0x00U,                                                                              /*!< RAMECCMU0 monitor 0 */
    RAMECCMU0_MONITOR1 = 0x01U,                                                                              /*!< RAMECCMU0 monitor 1 */
    RAMECCMU0_MONITOR2 = 0x02U,                                                                              /*!< RAMECCMU0 monitor 2 */
    RAMECCMU0_MONITOR3 = 0x03U,                                                                              /*!< RAMECCMU0 monitor 3 */
    RAMECCMU0_MONITOR4 = 0x04U,                                                                              /*!< RAMECCMU0 monitor 4 */
    RAMECCMU1_MONITOR0 = 0x10U,                                                                              /*!< RAMECCMU1 monitor 0 */
    RAMECCMU1_MONITOR1 = 0x11U,                                                                              /*!< RAMECCMU1 monitor 1 */
    RAMECCMU1_MONITOR2 = 0x12U                                                                               /*!< RAMECCMU1 monitor 2 */
} rameccmu_monitor_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
