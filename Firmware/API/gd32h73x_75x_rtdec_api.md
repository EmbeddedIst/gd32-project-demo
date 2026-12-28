# GD32H73X 75X RTDEC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_rtdec.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h)。
- 实现文件：[gd32h73x_75x_rtdec.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c)。

## 函数 API

提取到 17 个顶层函数声明/内联函数。

### `rtdec_deinit`

```c
void rtdec_deinit(uint32_t rtdec_periph);
```

**说明：** reset RTDEC (API ID: 0x0001U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:141](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L141)；[gd32h73x_75x_rtdec.c:50](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L50)。

### `rtdec_struct_para_init`

```c
void rtdec_struct_para_init(rtdec_parameter_struct* rtdec_struct);
```

**说明：** initialize the parameters of RTDEC struct with default values (API ID: 0x0002U)
**参数：**
- `rtdec_struct` \\[out\\]: the initialized struct rtdec_parameter_struct pointer
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:143](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L143)；[gd32h73x_75x_rtdec.c:70](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L70)。

### `rtdec_init`

```c
ErrStatus rtdec_init(uint32_t rtdec_periph, uint32_t rtdec_area, rtdec_parameter_struct *rtdec_struct);
```

**说明：** initialize RTDEC (API ID: 0x0003U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
- `rtdec_struct` \\[in\\]: RTDEC parameter initialization struct members of the structure and the member values are
  shown as below: access_mode: RTDEC_MODE_CODE_ACCESS, RTDEC_MODE_DATA_ACCESS, RTDEC_MODE_BOTH_ACCESS key_crc: CRC value
  of area key fw_version: area firmware version key: area key nonce: area nonce start_addr: area start address end_addr:
  area end address
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_rtdec.h:145](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L145)；[gd32h73x_75x_rtdec.c:105](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L105)。

### `rtdec_config`

```c
void rtdec_config(uint32_t rtdec_periph, uint32_t rtdec_area, uint8_t access_mode, uint16_t firmware_version);
```

**说明：** configure RTDEC area data attribute (API ID: 0x0004U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
- `access_mode` \\[in\\]: allowed access mode of data only one parameter can be selected which is shown as below:
  - 取值/补充：RTDEC_MODE_CODE_ACCESS: code/instruction access only
  - 取值/补充：RTDEC_MODE_DATA_ACCESS: data access only
  - 取值/补充：RTDEC_MODE_BOTH_ACCESS: code and data access
- `firmware_version` \\[in\\]: 16-bit number, version of data
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:147](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L147)；[gd32h73x_75x_rtdec.c:171](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L171)。

### `rtdec_lock`

```c
void rtdec_lock(uint32_t rtdec_periph, uint32_t rtdec_area, uint32_t lock_type);
```

**说明：** configure RTDEC key or register lock (API ID: 0x0005U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
- `lock_type` \\[in\\]: key lock or register lock
  - 取值/补充：:       RTDEC_ARE_CFG_LK: register lock
  - 取值/补充：:       RTDEC_ARE_K_LK: key lock
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:149](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L149)；[gd32h73x_75x_rtdec.c:195](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L195)。

### `rtdec_addr_init`

```c
void rtdec_addr_init(uint32_t rtdec_periph, uint32_t rtdec_area, uint32_t saddr, uint32_t eaddr);
```

**说明：** initialize RTDEC area address (API ID: 0x0006U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
- `saddr` \\[in\\]: area start address, the 4 MSB bits and the 12 LSB bits are ignored
- `eaddr` \\[in\\]: area end address, the 4 MSB bits and the 12 LSB bits are ignored
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:151](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L151)；[gd32h73x_75x_rtdec.c:216](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L216)。

### `rtdec_nonce_init`

```c
void rtdec_nonce_init(uint32_t rtdec_periph, uint32_t rtdec_area, uint32_t *nonce);
```

**说明：** nonce initialization (API ID: 0x0007U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
- `nonce` \\[in\\]: an array containing 64-bit nonce data, little endian format
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:153](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L153)；[gd32h73x_75x_rtdec.c:238](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L238)。

### `rtdec_key_init`

```c
void rtdec_key_init(uint32_t rtdec_periph, uint32_t rtdec_area, uint32_t *key);
```

**说明：** initialize RTDEC key, key follows little endian format (API ID: 0x0008U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
- `key` \\[in\\]: an array containing 128-bit key data, little endian format
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:155](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L155)；[gd32h73x_75x_rtdec.c:265](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L265)。

### `rtdec_key_crc_get`

```c
uint8_t rtdec_key_crc_get(uint32_t rtdec_periph, uint32_t rtdec_area);
```

**说明：** get CRC value of RTDEC key data (API ID: 0x0009U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
**返回值：**
- CRC value

定义位置：[gd32h73x_75x_rtdec.h:157](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L157)；[gd32h73x_75x_rtdec.c:295](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L295)。

### `rtdec_enable`

```c
void rtdec_enable(uint32_t rtdec_periph, uint32_t rtdec_area);
```

**说明：** enable RTDEC area (API ID: 0x000AU)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:159](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L159)；[gd32h73x_75x_rtdec.c:316](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L316)。

### `rtdec_disable`

```c
void rtdec_disable(uint32_t rtdec_periph, uint32_t rtdec_area);
```

**说明：** disable RTDEC area (API ID: 0x000BU)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `rtdec_area` \\[in\\]: RTDEC_AREAx(x = 0, 1, 2, 3)
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:161](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L161)；[gd32h73x_75x_rtdec.c:335](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L335)。

### `rtdec_flag_get`

```c
FlagStatus rtdec_flag_get(uint32_t rtdec_periph, uint32_t flag);
```

**说明：** get RTDEC error flag (API ID: 0x000CU)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `flag` \\[in\\]: error flag only one parameter can be selected which is shown as below:
  - 取值/补充：RTDEC_FLAG_SEC_ERROR:  security error flag
  - 取值/补充：RTDEC_FLAG_MODE_ERROR: access mode error flag
  - 取值/补充：RTDEC_FLAG_KEY_ERROR:  key error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rtdec.h:165](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L165)；[gd32h73x_75x_rtdec.c:358](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L358)。

### `rtdec_flag_clear`

```c
void rtdec_flag_clear(uint32_t rtdec_periph, uint32_t flag);
```

**说明：** clear RTDEC error flag (API ID: 0x000DU)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `flag` \\[in\\]: error flag only one parameter can be selected which is shown as below:
  - 取值/补充：RTDEC_FLAG_SEC_ERROR:  security error flag
  - 取值/补充：RTDEC_FLAG_MODE_ERROR: access mode error flag
  - 取值/补充：RTDEC_FLAG_KEY_ERROR:  key error flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:167](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L167)；[gd32h73x_75x_rtdec.c:380](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L380)。

### `rtdec_interrupt_enable`

```c
void rtdec_interrupt_enable(uint32_t rtdec_periph, uint32_t interrupt);
```

**说明：** enable RTDEC interrupt (API ID: 0x000EU)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `interrupt` \\[in\\]: interrupt type one or more parameters can be selected which is shown as below:
  - 取值/补充：RTDEC_INT_SEC:  security error interrupt
  - 取值/补充：RTDEC_INT_MODE: access mode error interrupt
  - 取值/补充：RTDEC_INT_KEY:  key error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:169](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L169)；[gd32h73x_75x_rtdec.c:396](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L396)。

### `rtdec_interrupt_disable`

```c
void rtdec_interrupt_disable(uint32_t rtdec_periph, uint32_t interrupt);
```

**说明：** disable RTDEC interrupt (API ID: 0x000FU)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `interrupt` \\[in\\]: interrupt type one or more parameters can be selected which is shown as below:
  - 取值/补充：RTDEC_INT_SEC:  security error interrupt
  - 取值/补充：RTDEC_INT_MODE: access mode error interrupt
  - 取值/补充：RTDEC_INT_KEY:  key error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L171)；[gd32h73x_75x_rtdec.c:412](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L412)。

### `rtdec_interrupt_flag_get`

```c
FlagStatus rtdec_interrupt_flag_get(uint32_t rtdec_periph, uint32_t int_flag);
```

**说明：** get RTDEC interrupt flag (API ID: 0x0010U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `int_flag` \\[in\\]: interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：RTDEC_INT_FLAG_SEC_ERROR:  security error interrupt flag
  - 取值/补充：RTDEC_INT_FLAG_MODE_ERROR: access mode error interrupt flag
  - 取值/补充：RTDEC_INT_FLAG_KEY_ERROR:  key error interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rtdec.h:173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L173)；[gd32h73x_75x_rtdec.c:428](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L428)。

### `rtdec_interrupt_flag_clear`

```c
void rtdec_interrupt_flag_clear(uint32_t rtdec_periph, uint32_t int_flag);
```

**说明：** clear RTDEC interrupt flag (API ID: 0x0011U)
**参数：**
- `rtdec_periph` \\[in\\]: RTDECx(x = 0, 1)
- `int_flag` \\[in\\]: interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：RTDEC_INT_FLAG_SEC_ERROR:  security error interrupt flag
  - 取值/补充：RTDEC_INT_FLAG_MODE_ERROR: access mode error interrupt flag
  - 取值/补充：RTDEC_INT_FLAG_KEY_ERROR:  key error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rtdec.h:175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L175)；[gd32h73x_75x_rtdec.c:472](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rtdec.c#L472)。

## 宏、寄存器与常量

共 52 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `RTDEC0` | `RTDEC_BASE` | RTDEC0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L41) |
| `RTDEC1` | `(RTDEC_BASE + 0x00000400U)` | RTDEC1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L42) |
| `RTDEC_AREA0` | `((uint8_t)0x00U)` | RTDEC area0 | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L43) |
| `RTDEC_AREA1` | `((uint8_t)0x01U)` | RTDEC area1 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L44) |
| `RTDEC_AREA2` | `((uint8_t)0x02U)` | RTDEC area2 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L45) |
| `RTDEC_AREA3` | `((uint8_t)0x03U)` | RTDEC area3 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L46) |
| `RTDEC_ARE(rtdecx, rtdec_areax)` | `((rtdecx) + 0x00000030U * (rtdec_areax))` | — | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L47) |
| `RTDEC_ARE_CFG(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000020U)` | area configuration register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L50) |
| `RTDEC_ARE_SADDR(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000024U)` | area start address register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L51) |
| `RTDEC_ARE_EADDR(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000028U)` | area end address register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L52) |
| `RTDEC_ARE_NONCE0(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x0000002CU)` | area random number register 0 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L53) |
| `RTDEC_ARE_NONCE1(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000030U)` | area random number register 1 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L54) |
| `RTDEC_ARE_KEY0(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000034U)` | area key register 0 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L55) |
| `RTDEC_ARE_KEY1(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000038U)` | area key register 1 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L56) |
| `RTDEC_ARE_KEY2(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x0000003CU)` | area key register 2 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L57) |
| `RTDEC_ARE_KEY3(rtdecx, rtdec_areax)` | `REG32(RTDEC_ARE((rtdecx), (rtdec_areax)) + 0x00000040U)` | area key register 3 | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L58) |
| `RTDEC_INTF(rtdecx)` | `REG32((rtdecx) + 0x00000300U)` | interrupt flag register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L59) |
| `RTDEC_INTC(rtdecx)` | `REG32((rtdecx) + 0x00000304U)` | interrupt flag clear register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L60) |
| `RTDEC_INTEN(rtdecx)` | `REG32((rtdecx) + 0x00000308U)` | interrupt enable register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L61) |
| `RTDEC_ARE_EN` | `BIT(0)` | area real-time decryption enable bit | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L65) |
| `RTDEC_ARE_CFG_LK` | `BIT(1)` | area configure lock bit | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L66) |
| `RTDEC_ARE_K_LK` | `BIT(2)` | area key lock bit | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L67) |
| `RTDEC_MODE` | `BITS(4, 5)` | RTDEC mode bits | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L68) |
| `RTDEC_ARE_K_CRC` | `BITS(8, 15)` | 8-bit CRC of area key bits | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L69) |
| `RTDEC_ARE_FMVER` | `BITS(16, 31)` | area firmware version bits | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L70) |
| `RTDEC_ARE_SADDR_SADDR` | `BITS(0, 31)` | area start address bits | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L73) |
| `RTDEC_ARE_EADDR_EADDR` | `BITS(0, 31)` | area end address bits | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L76) |
| `RTDEC_ARE_NONCE_NONCE` | `BITS(0, 31)` | area random number bits | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L79) |
| `RTDEC_ARE_KEY_KEY` | `BITS(0, 31)` | area key bits | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L82) |
| `RTDEC_SECEF` | `BIT(0)` | security error interrupt flag | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L85) |
| `RTDEC_ECONEF` | `BIT(1)` | execute-only or execute-never error interrupt flag | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L86) |
| `RTDEC_KEF` | `BIT(2)` | key error interrupt flag | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L87) |
| `RTDEC_SECEC` | `BIT(0)` | security error interrupt flag clear | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L90) |
| `RTDEC_ECONEC` | `BIT(1)` | execute-only or execute-never error flag clear | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L91) |
| `RTDEC_KEC` | `BIT(2)` | key error flag clear | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L92) |
| `RTDEC_SECEIE` | `BIT(0)` | enable bit for security error interrupt | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L95) |
| `RTDEC_ECONEIE` | `BIT(1)` | enable bit for execute-only or execute-never error interrupt | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L96) |
| `RTDEC_KEIE` | `BIT(2)` | enable bit for key error interrupt | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L97) |
| `RTDEC_MODE_SEL(regval)` | `(RTDEC_MODE & ((uint32_t)(regval) << 4U))` | — | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L101) |
| `RTDEC_MODE_CODE_ACCESS` | `RTDEC_MODE_SEL(0)` | only code accesses are decrypted | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L102) |
| `RTDEC_MODE_DATA_ACCESS` | `RTDEC_MODE_SEL(1)` | only data accesses are decrypted | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L103) |
| `RTDEC_MODE_BOTH_ACCESS` | `RTDEC_MODE_SEL(2)` | all read accesses are decrypted (code or data) | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L104) |
| `RTDEC_INT_FLAG_SEC_ERROR` | `RTDEC_SECEF` | bit constant of security error interrupt flag | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L107) |
| `RTDEC_INT_FLAG_MODE_ERROR` | `RTDEC_ECONEF` | bit constant of execute-only or execute-never error interrupt flag | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L108) |
| `RTDEC_INT_FLAG_KEY_ERROR` | `RTDEC_KEF` | bit constant of key error interrupt flag | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L109) |
| `RTDEC_INT_SEC` | `RTDEC_SECEIE` | enable bit for security error interrupt | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L112) |
| `RTDEC_INT_MODE` | `RTDEC_ECONEIE` | enable bit for execute-only or execute-never error interrupt | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L113) |
| `RTDEC_INT_KEY` | `RTDEC_KEIE` | enable bit for key error interrupt | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L114) |
| `RTDEC_FLAG_SEC_ERROR` | `RTDEC_SECEF` | bit constant of security error flag | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L117) |
| `RTDEC_FLAG_MODE_ERROR` | `RTDEC_ECONEF` | bit constant of execute-only or execute-never error flag | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L118) |
| `RTDEC_FLAG_KEY_ERROR` | `RTDEC_KEF` | bit constant of key error flag | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L119) |
| `NOT_VALID_RTDEC_AREA(rtdec_area)` | `((rtdec_area) > 3U)` | — | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rtdec.h#L135) |

## 类型定义

共 1 个 typedef 声明。

### 122 行

```c
typedef struct {
    uint8_t access_mode;                    /*!< area access mode */
    uint8_t key_crc;                        /*!< key CRC value */
    uint16_t fw_version;                    /*!< area firmware version */
    uint32_t *key;                          /*!< area key bits */
    uint32_t *nonce;                        /*!< area nonce bits */
    uint32_t start_addr;                    /*!< area start address */
    uint32_t end_addr;                      /*!< area end address */
} rtdec_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
