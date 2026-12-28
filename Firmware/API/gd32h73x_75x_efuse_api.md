# GD32H73X 75X EFUSE API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_efuse.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h)。
- 实现文件：[gd32h73x_75x_efuse.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c)。

## 函数 API

提取到 18 个顶层函数声明/内联函数。

### `efuse_read`

```c
ErrStatus efuse_read(uint32_t ef_addr, uint32_t size, uint32_t buf[]);
```

**说明：** read system parameters from EFUSE macro to registers (API_ID(0x0001U))
**参数：**
- `ef_addr` \\[in\\]: start address of the system parameters to be read only one parameter can be selected which is shown as below:
  - 取值/补充：USER_CTL_EFADDR: user control parameter start address
  - 取值/补充：MCU_RESERVED_EFADDR: MCU reserved parameter start address
  - 取值/补充：DP_EFADDR: debug password parameter start address
  - 取值/补充：USER_DATA_EFADDR: user data parameter start address
- `size` \\[in\\]: size of the system parameters to be read only one parameter can be selected which is shown as below:
  - 取值/补充：USER_CTL_MCU_RESERVED_SIZE: user control parameter size, MCU reserved parameter size
  - 取值/补充：DP_SIZE: debug password parameter size
  - 取值/补充：USER_DATA_SIZE: user data parameter size
- `buf` \\[out\\]: the buffer for data read from EFUSE macro
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:245](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L245)；[gd32h73x_75x_efuse.c:77](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L77)。

### `efuse_write`

```c
ErrStatus efuse_write(uint32_t ef_addr, uint32_t size, uint8_t *buf);
```

**说明：** program register values to EFUSE macro system parameters (API_ID(0x0002U))
**参数：**
- `ef_addr` \\[in\\]: the EFUSE address to be programmed, pgm_addr cannot exceed 384, and must be an integral multiple of 8
- `size` \\[in\\]: byte count to program, (1~16)
- `buf` \\[in\\]: the buffer for data written to EFUSE macro
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:247](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L247)；[gd32h73x_75x_efuse.c:163](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L163)。

### `efuse_user_control_write`

```c
ErrStatus efuse_user_control_write(uint8_t *buf);
```

**说明：** program all user control parameters (API_ID(0x0003U))
**参数：**
- `buf` \\[in\\]: the buffer of data written to efuse
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:249](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L249)；[gd32h73x_75x_efuse.c:289](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L289)。

### `efuse_mcu_reserved_write`

```c
ErrStatus efuse_mcu_reserved_write(uint8_t *buf);
```

**说明：** program all MCU reserved parameters (API_ID(0x0004U))
**参数：**
- `buf` \\[in\\]: the buffer of data written to efuse
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:251](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L251)；[gd32h73x_75x_efuse.c:312](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L312)。

### `efuse_dp_write`

```c
ErrStatus efuse_dp_write(uint8_t *buf);
```

**说明：** program all debug password parameters (API_ID(0x0005U))
**参数：**
- `buf` \\[in\\]: the buffer of data written to efuse
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:253](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L253)；[gd32h73x_75x_efuse.c:335](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L335)。

### `efuse_aes_key_write`

```c
ErrStatus efuse_aes_key_write(uint8_t *buf);
```

**说明：** program all AES key parameters (API_ID(0x0006U))
**参数：**
- `buf` \\[in\\]: the buffer of data written to efuse
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:255](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L255)；[gd32h73x_75x_efuse.c:358](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L358)。

### `efuse_user_data_write`

```c
ErrStatus efuse_user_data_write(uint8_t *buf);
```

**说明：** program all user data parameters (API_ID(0x0007U))
**参数：**
- `buf` \\[in\\]: the buffer of data written to efuse
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_efuse.h:257](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L257)；[gd32h73x_75x_efuse.c:381](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L381)。

### `efuse_aes_key_crc_get`

```c
uint8_t efuse_aes_key_crc_get(void);
```

**说明：** get 8-bits CRC calculation result value of AES key (API_ID(0x0008U))
**返回值：**
- 8-bits CRC calculation result value of AES key

定义位置：[gd32h73x_75x_efuse.h:261](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L261)；[gd32h73x_75x_efuse.c:404](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L404)。

### `efuse_monitor_program_voltage_enable`

```c
void efuse_monitor_program_voltage_enable(void);
```

**说明：** enable monitor program voltage function (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_efuse.h:263](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L263)；[gd32h73x_75x_efuse.c:415](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L415)。

### `efuse_monitor_program_voltage_disable`

```c
void efuse_monitor_program_voltage_disable(void);
```

**说明：** disable monitor program voltage function (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_efuse.h:265](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L265)；[gd32h73x_75x_efuse.c:430](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L430)。

### `efuse_monitor_program_voltage_get`

```c
FlagStatus efuse_monitor_program_voltage_get(void);
```

**说明：** get monitor program voltage function (API_ID(0x000BU))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_efuse.h:267](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L267)；[gd32h73x_75x_efuse.c:445](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L445)。

### `efuse_ldo_ready_get`

```c
FlagStatus efuse_ldo_ready_get(void);
```

**说明：** get ldo ready signal (API_ID(0x000CU))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_efuse.h:269](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L269)；[gd32h73x_75x_efuse.c:463](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L463)。

### `efuse_flag_get`

```c
FlagStatus efuse_flag_get(uint32_t flag);
```

**说明：** check EFUSE flag is set or not (API_ID(0x000DU))
**参数：**
- `flag` \\[in\\]: specifies to get a flag only one parameter can be selected which is shown as below:
  - 取值/补充：EFUSE_FLAG_ILLEGAL_ACCESS_ERR: illegal access error flag
  - 取值/补充：EFUSE_FLAG_PROGRAM_COMPLETE: programming operation completion flag
  - 取值/补充：EFUSE_FLAG_READ_COMPLETE: read operation completion flag
  - 取值/补充：EFUSE_FLAG_PROGRAM_VOLTAGE_ERR: program voltage setting error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_efuse.h:273](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L273)；[gd32h73x_75x_efuse.c:486](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L486)。

### `efuse_flag_clear`

```c
void efuse_flag_clear(uint32_t flag);
```

**说明：** clear EFUSE pending flag (API_ID(0x000EU))
**参数：**
- `flag` \\[in\\]: specifies to clear a flag only one parameter can be selected which is shown as below:
  - 取值/补充：EFUSE_FLAG_ILLEGAL_ACCESS_ERR_CLR: clear illegal access error flag
  - 取值/补充：EFUSE_FLAG_PROGRAM_COMPLETE_CLR: clear programming operation completion flag
  - 取值/补充：EFUSE_FLAG_READ_COMPLETE_CLR: clear read operation completion flag
  - 取值/补充：EFUSE_FLAG_PROGRAM_VOLTAGE_ERR_CLR: clear program voltage setting error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_efuse.h:275](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L275)；[gd32h73x_75x_efuse.c:510](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L510)。

### `efuse_interrupt_enable`

```c
void efuse_interrupt_enable(uint32_t interrupt);
```

**说明：** enable EFUSE interrupt (API_ID(0x000FU))
**参数：**
- `interrupt` \\[in\\]: specifies an interrupt to enbale only one parameter can be selected which is shown as below:
  - 取值/补充：EFUSE_INT_ILLEGAL_ACCESS_ERR: illegal access error interrupt
  - 取值/补充：EFUSE_INT_PROGRAM_COMPLETE: programming operation completion interrupt
  - 取值/补充：EFUSE_INT_READ_COMPLETE: read operation completion interrupt
  - 取值/补充：EFUSE_INT_PROGRAM_VOLTAGE_ERR: program voltage setting error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_efuse.h:277](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L277)；[gd32h73x_75x_efuse.c:526](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L526)。

### `efuse_interrupt_disable`

```c
void efuse_interrupt_disable(uint32_t interrupt);
```

**说明：** disable EFUSE interrupt (API_ID(0x0010U))
**参数：**
- `interrupt` \\[in\\]: specifies an interrupt to disbale only one parameter can be selected which is shown as below:
  - 取值/补充：EFUSE_INT_ILLEGAL_ACCESS_ERR: illegal access error interrupt
  - 取值/补充：EFUSE_INT_PROGRAM_COMPLETE: programming operation completion interrupt
  - 取值/补充：EFUSE_INT_READ_COMPLETE: read operation completion interrupt
  - 取值/补充：EFUSE_INT_PROGRAM_VOLTAGE_ERR: program voltage setting error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_efuse.h:279](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L279)；[gd32h73x_75x_efuse.c:542](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L542)。

### `efuse_interrupt_flag_get`

```c
FlagStatus efuse_interrupt_flag_get(efuse_interrupt_flag_enum int_flag);
```

**说明：** check EFUSE interrupt flag is set or not (API_ID(0x0011U))
**参数：**
- `int_flag` \\[in\\]: specifies to get a flag only one parameter can be selected which is shown as below:
  - 取值/补充：EFUSE_INT_FLAG_ILLEGAL_ACCESS_ERR: illegal access error interrupt
  - 取值/补充：EFUSE_INT_FLAG_PROGRAM_COMPLETE: programming operation completion interrupt
  - 取值/补充：EFUSE_INT_FLAG_READ_COMPLETE: read operation completion interrupt
  - 取值/补充：EFUSE_INT_FLAG_PROGRAM_VOLTAGE_ERR: program voltage setting error interrupt
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_efuse.h:281](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L281)；[gd32h73x_75x_efuse.c:558](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L558)。

### `efuse_interrupt_flag_clear`

```c
void efuse_interrupt_flag_clear(uint32_t int_flag);
```

**说明：** clear EFUSE pending interrupt flag (API_ID(0x0012U))
**参数：**
- `int_flag` \\[in\\]: specifies to clear a flag only one parameter can be selected which is shown as below:
  - 取值/补充：EFUSE_INT_FLAG_ILLEGAL_ACCESS_ERR_CLR: clear illegal access error interrupt flag
  - 取值/补充：EFUSE_INT_FLAG_PROGRAM_COMPLETE_CLR: clear programming operation completion interrupt flag
  - 取值/补充：EFUSE_INT_FLAG_READ_COMPLETE_CLR: clear operation completion interrupt flag
  - 取值/补充：EFUSE_INT_FLAG_PROGRAM_VOLTAGE_ERR_CLR: clear program voltage setting error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_efuse.h:283](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L283)；[gd32h73x_75x_efuse.c:587](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_efuse.c#L587)。

## 宏、寄存器与常量

共 108 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `EFUSE` | `EFUSE_BASE` | EFUSE base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L41) |
| `EFUSE_CTL` | `REG32(EFUSE + 0x00000000U)` | EFUSE control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L44) |
| `EFUSE_ADDR` | `REG32(EFUSE + 0x00000004U)` | EFUSE address register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L45) |
| `EFUSE_STAT` | `REG32(EFUSE + 0x0000000CU)` | EFUSE status register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L46) |
| `EFUSE_STATC` | `REG32(EFUSE + 0x00000010U)` | EFUSE status clear register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L47) |
| `EFUSE_USER_CTL` | `REG32(EFUSE + 0x00000014U)` | EFUSE user control register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L48) |
| `EFUSE_MCU_RSV` | `REG32(EFUSE + 0x00000018U)` | EFUSE MCU reserved register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L49) |
| `EFUSE_DP0` | `REG32(EFUSE + 0x0000001CU)` | EFUSE debug password register 0 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L50) |
| `EFUSE_DP1` | `REG32(EFUSE + 0x00000020U)` | EFUSE debug password register 1 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L51) |
| `EFUSE_AES_KEY0` | `REG32(EFUSE + 0x00000024U)` | EFUSE firmware AES key register 0 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L52) |
| `EFUSE_AES_KEY1` | `REG32(EFUSE + 0x00000028U)` | EFUSE firmware AES key register 1 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L53) |
| `EFUSE_AES_KEY2` | `REG32(EFUSE + 0x0000002CU)` | EFUSE firmware AES key register  2 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L54) |
| `EFUSE_AES_KEY3` | `REG32(EFUSE + 0x00000030U)` | EFUSE firmware AES key register3 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L55) |
| `EFUSE_USER_DATA0` | `REG32(EFUSE + 0x00000034U)` | EFUSE user data register 0 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L56) |
| `EFUSE_USER_DATA1` | `REG32(EFUSE + 0x00000038U)` | EFUSE user data register 1 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L57) |
| `EFUSE_USER_DATA2` | `REG32(EFUSE + 0x0000003CU)` | EFUSE user data register 2 | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L58) |
| `EFUSE_USER_DATA3` | `REG32(EFUSE + 0x00000040U)` | EFUSE user data register 3 | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L59) |
| `EFUSE_CTL_EFSTR` | `BIT(0)` | start EFUSE operation | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L63) |
| `EFUSE_CTL_EFRW` | `BIT(1)` | selection of EFUSE operation | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L64) |
| `EFUSE_CTL_MPVEN` | `BIT(15)` | enable bit for program-voltage monitoring function | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L65) |
| `EFUSE_CTL_IAERRIE` | `BIT(16)` | enable bit for illegal access error interrupt | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L66) |
| `EFUSE_CTL_PGIE` | `BIT(17)` | enable bit for program complete interrupt | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L67) |
| `EFUSE_CTL_RDIE` | `BIT(18)` | enable bit for read complete interrupt | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L68) |
| `EFUSE_CTL_PVIE` | `BIT(19)` | enable bit for program voltage setting error interrupt | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L69) |
| `EFUSE_CTL_AES_KEY_CRC` | `BITS(24,31)` | 8-bits CRC calculation result value of AES key bits | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L70) |
| `EFUSE_ADDR_EFADDR` | `BITS(0,9)` | read or write EFUSE data start address | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L73) |
| `EFUSE_ADDR_EFSIZE` | `BITS(10,14)` | read or write EFUSE data size | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L74) |
| `EFUSE_STAT_IAERRIF` | `BIT(0)` | illegal access error flag | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L77) |
| `EFUSE_STAT_PGIF` | `BIT(1)` | program complete flag | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L78) |
| `EFUSE_STAT_RDIF` | `BIT(2)` | read complete flag | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L79) |
| `EFUSE_STAT_PVIF` | `BIT(3)` | program voltage setting error flag | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L80) |
| `EFUSE_STAT_LDO_RDY` | `BIT(4)` | EFUSE LDO ready signal | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L81) |
| `EFUSE_STATC_IAERRIC` | `BIT(0)` | clear bit for illegal access error interrupt | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L84) |
| `EFUSE_STATC_PGIC` | `BIT(1)` | clear bit for program complete interrupt flag | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L85) |
| `EFUSE_STATC_RDIC` | `BIT(2)` | clear bit for read complete interrupt flag | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L86) |
| `EFUSE_STATC_PVIC` | `BIT(3)` | clear bit for program voltage setting error interrupt flag | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L87) |
| `EFUSE_USER_CTL_DPLK` | `BIT(0)` | EFUSE_DP register lock bit | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L90) |
| `EFUSE_USER_CTL_SCRLK` | `BIT(1)` | secure-access area start/end address lock bit | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L91) |
| `EFUSE_USER_CTL_UCLK` | `BIT(2)` | low 16 bits of EFUSE_USER_CTL register lock bit | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L92) |
| `EFUSE_USER_CTL_AESEN` | `BIT(3)` | lock EFUSE_AES_KEY register and enable AES decrypt function | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L93) |
| `EFUSE_USER_CTL_UDLK` | `BIT(4)` | EFUSE_USER_DATA register lock bit | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L94) |
| `EFUSE_USER_CTL_NDBG` | `BITS(8,9)` | debug mode setting bit | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L95) |
| `EFUSE_USER_CTL_JTAGNSW` | `BIT(10)` | debugger select bit | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L96) |
| `EFUSE_USER_CTL_SPC_L` | `BIT(11)` | low security protection | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L97) |
| `EFUSE_USER_CTL_SPC_H` | `BIT(12)` | high security protection | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L98) |
| `EFUSE_USER_CTL_SCR` | `BIT(13)` | secure access mode enable bit | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L99) |
| `EFUSE_USER_CTL_ESPI_START_MODE` | `BITS(14,15)` | external SPI start mode | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L100) |
| `EFUSE_USER_CTL_SCR_AREA_START` | `BITS(16,23)` | secure-access area start address | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L101) |
| `EFUSE_USER_CTL_SCR_AREA_END` | `BITS(24,31)` | secure-access area end address | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L102) |
| `EFUSE_MCU_RSV_AESNCAU` | `BIT(0)` | AES key available for CAU | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L106) |
| `EFUSE_MCU_RSV_DISLFI` | `BIT(6)` | disable bit for licensed firmware install (LFI) | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L108) |
| `EFUSE_MCU_RSV_VFIMG` | `BIT(7)` | enable bit for verify firmware image | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L109) |
| `EFUSE_MCU_RSV_MCURSVLK` | `BIT(8)` | lock bit for low 16 bits of EFUSE_MCU_RSV register | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L110) |
| `EFUSE_MCU_RSV_DCRPLK` | `BIT(9)` | lock bit for DCRP area start/end address | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L111) |
| `EFUSE_MCU_RSV_MCU_RSV` | `BITS(10,15)` | MCU reserved value | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L112) |
| `EFUSE_MCU_RSV_DCRP_AREA_START` | `BITS(16,23)` | DCRP area start address | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L113) |
| `EFUSE_MCU_RSV_DCRP_AREA_END` | `BITS(24,31)` | DCRP area end address | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L114) |
| `EFUSE_DP_DP` | `BITS(0,31)` | EFUSE Debug password value | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L117) |
| `EFUSE_AES_KEY_AESKEY` | `BITS(0,31)` | EFUSE AES key value | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L120) |
| `EFUSE_USER_DATA_USERDATA` | `BITS(0,31)` | EFUSE USER_DATA value | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L123) |
| `EFUSE_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L128) |
| `EFUSE_REG_VAL(offset)` | `(REG32(EFUSE + (((uint32_t)(offset) & 0x0000FFFFU) >> 6)))` | — | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L129) |
| `EFUSE_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L130) |
| `EFUSE_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L131) |
| `EFUSE_REG_VAL2(offset)` | `(REG32(EFUSE + ((uint32_t)(offset) >> 22)))` | — | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L133) |
| `EFUSE_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L134) |
| `EFUSE_CTL_REG_OFFSET` | `((uint32_t)0x00000000U)` | CTL0 register offset | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L137) |
| `EFUSE_STAT_REG_OFFSET` | `((uint32_t)0x0000000CU)` | STAT register offset | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L138) |
| `EFUSE_STATC_REG_OFFSET` | `((uint32_t)0x00000010U)` | STATC register offset | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L139) |
| `EFUSE_FLAG_LDO_READY` | `EFUSE_STAT_LDO_RDY` | EFUSE LDO ready signal flag | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L150) |
| `EFUSE_FLAG_ILLEGAL_ACCESS_ERR` | `EFUSE_STAT_IAERRIF` | illegal access error flag | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L151) |
| `EFUSE_FLAG_PROGRAM_COMPLETE` | `EFUSE_STAT_PGIF` | programming operation completion flag | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L152) |
| `EFUSE_FLAG_READ_COMPLETE` | `EFUSE_STAT_RDIF` | read operation completion flag | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L153) |
| `EFUSE_FLAG_PROGRAM_VOLTAGE_ERR` | `EFUSE_STAT_PVIF` | program voltage setting error flag | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L154) |
| `EFUSE_FLAG_ILLEGAL_ACCESS_ERR_CLR` | `EFUSE_STATC_IAERRIC` | clear illegal access error flag | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L157) |
| `EFUSE_FLAG_PROGRAM_COMPLETE_CLR` | `EFUSE_STATC_PGIC` | clear programming operation completion flag | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L158) |
| `EFUSE_FLAG_READ_COMPLETE_CLR` | `EFUSE_STATC_RDIC` | clear read operation completion flag | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L159) |
| `EFUSE_FLAG_PROGRAM_VOLTAGE_ERR_CLR` | `EFUSE_STATC_PVIC` | clear program voltage setting error interrupt flag | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L160) |
| `EFUSE_INT_ILLEGAL_ACCESS_ERR` | `EFUSE_CTL_IAERRIE` | illegal access error interrupt enable | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L163) |
| `EFUSE_INT_PROGRAM_COMPLETE` | `EFUSE_CTL_PGIE` | programming operation completion interrupt enable | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L164) |
| `EFUSE_INT_READ_COMPLETE` | `EFUSE_CTL_RDIE` | read operation completion interrupt enable | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L165) |
| `EFUSE_INT_PROGRAM_VOLTAGE_ERR` | `EFUSE_CTL_PVIE` | program voltage setting error interrupt enable | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L166) |
| `EFUSE_INT_FLAG_ILLEGAL_ACCESS_ERR_CLR` | `EFUSE_STATC_IAERRIC` | clear illegal access error interrupt flag | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L169) |
| `EFUSE_INT_FLAG_PROGRAM_COMPLETE_CLR` | `EFUSE_STATC_PGIC` | clear programming operation completion interrupt flag | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L170) |
| `EFUSE_INT_FLAG_READ_COMPLETE_CLR` | `EFUSE_STATC_RDIC` | clear read operation completion interrupt flag | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L171) |
| `EFUSE_INT_FLAG_PROGRAM_VOLTAGE_ERR_CLR` | `EFUSE_STATC_PVIC` | clear program voltage setting error interrupt flag | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L172) |
| `USER_CTL_EFADDR` | `((uint32_t)0x00000000U)` | user control parameter start address | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L201) |
| `MCU_RESERVED_EFADDR` | `((uint32_t)0x00000020U)` | MCU reserved parameter start address | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L202) |
| `DP_EFADDR` | `((uint32_t)0x00000040U)` | debug password parameter start address | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L203) |
| `AES_KEY_EFADDR` | `((uint32_t)0x00000080U)` | AES key parameter start address | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L204) |
| `USER_DATA_EFADDR` | `((uint32_t)0x00000100U)` | user data parameter start address | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L205) |
| `MAX_EFADDR` | `((uint32_t)0x0000017FU)` | max efuse address | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L206) |
| `EFUSE_PARA_CNT` | `((uint32_t)0x00000005U)` | the count of system parameters in EFUSE | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L207) |
| `EFUSE_USER_CTL_REG_ADDR` | `(EFUSE + 0x00000014U)` | user control register address | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L210) |
| `EFUSE_MCU_RSV_REG_ADDR` | `(EFUSE + 0x00000018U)` | MCU reserved register address | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L211) |
| `EFUSE_DP_REG_ADDR` | `(EFUSE + 0x0000001CU)` | debug password register address | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L212) |
| `EFUSE_AES_KEY_REG_ADDR` | `(EFUSE + 0x00000024U)` | AES key register address | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L213) |
| `EFUSE_USER_DATA_REG_ADDR` | `(EFUSE + 0x00000034U)` | user data register address | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L214) |
| `NOT_EFUSE_ADDR(addr)` | `(((addr) != USER_CTL_EFADDR) && ((addr) != MCU_RESERVED_EFADDR) && ((addr) != DP_EFADDR) && ((addr) != USER_DATA_EFADDR))` | — | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L219) |
| `NOT_EFUSE_SIZE(size)` | `(((size) != USER_CTL_MCU_RESERVED_SIZE) && ((size) != DP_SIZE) && ((size) != USER_DATA_SIZE))` | — | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L222) |
| `NOT_EFUSE_VALID_SIZE(size)` | `(((size) == 0U) \|\| ((size) > 16U))` | — | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L224) |
| `NOT_EFUSE_VALID_ADDR(addr)` | `((((addr) % 8U) != 0U) \|\| ((addr) > MAX_EFADDR))` | — | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L226) |
| `NOT_EFUSE_VALID_ADDR_CONFIG5(ef_addr, size)` | `(((ef_addr) >= USER_DATA_EFADDR) && (((ef_addr) + (size) * 8U - 1U) > MAX_EFADDR))` | — | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L228) |
| `NOT_EFUSE_VALID_ADDR_CONFIG4(ef_addr, size)` | `(((ef_addr) >= AES_KEY_EFADDR) && ((ef_addr) < USER_DATA_EFADDR) && (((ef_addr) + (size) * 8U - 1U) > USER_DATA_EFADDR))` | — | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L230) |
| `NOT_EFUSE_VALID_ADDR_CONFIG3(ef_addr, size)` | `(((ef_addr) >= DP_EFADDR) && ((ef_addr) < AES_KEY_EFADDR) && (((ef_addr) + ((size) * 8U - 1U)) > AES_KEY_EFADDR))` | — | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L232) |
| `NOT_EFUSE_VALID_ADDR_CONFIG2(ef_addr, size)` | `(((ef_addr) >= MCU_RESERVED_EFADDR) && ((ef_addr) < DP_EFADDR) && (((ef_addr) + (size) * 8U - 1U) > DP_EFADDR))` | — | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L234) |
| `NOT_EFUSE_VALID_ADDR_CONFIG1(ef_addr, size)` | `(((ef_addr) < MCU_RESERVED_EFADDR) && (((ef_addr) + (size) * 8U - 1U) > MCU_RESERVED_EFADDR))` | — | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L236) |
| `NOT_EFUSE_VALID_ADDR_CONFIG0(ef_addr, size)` | `(((ef_addr) >= AES_KEY_EFADDR) && ((ef_addr) < USER_DATA_EFADDR) && ((size) != AES_KEY_SIZE))` | — | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_efuse.h#L238) |

## 类型定义

共 4 个 typedef 声明。

### 142 行

```c
typedef enum {
    EFUSE_INT_FLAG_ILLEGAL_ACCESS_ERR = EFUSE_REGIDX_BIT2(EFUSE_CTL_REG_OFFSET, 16U, EFUSE_STAT_REG_OFFSET, 0U),          /*!< illegal access error interrupt flag */
    EFUSE_INT_FLAG_PROGRAM_COMPLETE = EFUSE_REGIDX_BIT2(EFUSE_CTL_REG_OFFSET, 17U, EFUSE_STAT_REG_OFFSET, 1U),            /*!< programming operation completion interrupt flag */
    EFUSE_INT_FLAG_READ_COMPLETE = EFUSE_REGIDX_BIT2(EFUSE_CTL_REG_OFFSET, 18U, EFUSE_STAT_REG_OFFSET, 2U),               /*!< read operation completion interrupt flag */
    EFUSE_INT_FLAG_PROGRAM_VOLTAGE_ERR = EFUSE_REGIDX_BIT2(EFUSE_CTL_REG_OFFSET, 19U, EFUSE_STAT_REG_OFFSET, 3U),         /*!< program voltage setting error flag */
} efuse_interrupt_flag_enum;
```

### 175 行

```c
typedef enum {
    USER_CTL_MCU_RESERVED_SIZE = 4U,                                         /*!< user control parameter size, MCU reserved parameter size */
    DP_SIZE           = 8U,                                                  /*!< debug password parameter size */
    AES_KEY_SIZE      = 16U,                                                 /*!< AES key parameter size */
    USER_DATA_SIZE    = 16U,                                                 /*!< user data parameter size */
} efuse_system_para_size_enum;
```

### 183 行

```c
typedef enum {
    USER_CTL_IDX      = 0U,                                                  /*!< index of user control parameter */
    MCU_RESERVED_IDX  = 1U,                                                  /*!< index of MCU reserved parameter */
    DP_IDX            = 2U,                                                  /*!< index of debug password parameter */
    AES_KEY_IDX       = 3U,                                                  /*!< index of AES key parameter */
    USER_DATA_IDX     = 4U,                                                  /*!< index of user data parameter */
} efuse_system_para_index_enum;
```

### 192 行

```c
typedef enum {
    EFUSE_READY = 0U,                                                        /*!< operation has been completed */
    EFUSE_BUSY,                                                              /*!< operation is in progress */
    EFUSE_IAERR,                                                             /*!< illegal access error */
    EFUSE_PVERR,                                                             /*!< program voltage setting error */
    EFUSE_TOERR,                                                             /*!< timeout error */
} efuse_state_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
