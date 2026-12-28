# GD32H73X 75X HWSEM API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_hwsem.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h)。
- 实现文件：[gd32h73x_75x_hwsem.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c)。

## 函数 API

提取到 15 个顶层函数声明/内联函数。

### `hwsem_lock_set`

```c
ErrStatus hwsem_lock_set(hwsem_semaphore_enum semaphore, uint8_t process);
```

**说明：** try to lock the specific semaphore by writing process ID (API_ID(0x0001U))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
- `process` \\[in\\]: the process to lock the semaphore only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 0xFF
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hwsem.h:331](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L331)；[gd32h73x_75x_hwsem.c:48](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L48)。

### `hwsem_lock_release`

```c
ErrStatus hwsem_lock_release(hwsem_semaphore_enum semaphore, uint8_t process);
```

**说明：** try to release the lock of the semaphore by writing process ID (API_ID(0x0002U))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
- `process` \\[in\\]: the process to unlock the semaphore only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 0xFF
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hwsem.h:333](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L333)；[gd32h73x_75x_hwsem.c:77](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L77)。

### `hwsem_lock_by_reading`

```c
ErrStatus hwsem_lock_by_reading(hwsem_semaphore_enum semaphore);
```

**说明：** try to lock the semaphore by reading (API_ID(0x0003U))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hwsem.h:335](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L335)；[gd32h73x_75x_hwsem.c:100](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L100)。

### `hwsem_unlock_all`

```c
ErrStatus hwsem_unlock_all(uint16_t key);
```

**说明：** unlock all semaphores of the master ID (API_ID(0x0004U))
**参数：**
- `key` \\[in\\]: key value
  - 取值/补充：0 - 0xFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_hwsem.h:337](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L337)；[gd32h73x_75x_hwsem.c:118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L118)。

### `hwsem_process_id_get`

```c
uint32_t hwsem_process_id_get(hwsem_semaphore_enum semaphore);
```

**说明：** get process ID of the specific semaphore (API_ID(0x0005U))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- uint32_t: process ID of semaphore

定义位置：[gd32h73x_75x_hwsem.h:341](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L341)；[gd32h73x_75x_hwsem.c:138](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L138)。

### `hwsem_master_id_get`

```c
uint32_t hwsem_master_id_get(hwsem_semaphore_enum semaphore);
```

**说明：** get master ID of the specific semaphore (API_ID(0x0006U))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- uint32_t: master ID of semaphore

定义位置：[gd32h73x_75x_hwsem.h:343](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L343)；[gd32h73x_75x_hwsem.c:151](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L151)。

### `hwsem_lock_status_get`

```c
FlagStatus hwsem_lock_status_get(hwsem_semaphore_enum semaphore);
```

**说明：** get the lock status of the semaphore (API_ID(0x0007U))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hwsem.h:345](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L345)；[gd32h73x_75x_hwsem.c:164](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L164)。

### `hwsem_key_set`

```c
void hwsem_key_set(uint16_t key);
```

**说明：** set the key (API_ID(0x0008U))
**参数：**
- `key` \\[in\\]: key value
  - 取值/补充：0 - 0xFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_hwsem.h:347](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L347)；[gd32h73x_75x_hwsem.c:182](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L182)。

### `hwsem_key_get`

```c
uint16_t hwsem_key_get(void);
```

**说明：** get the key (API_ID(0x0009U))
**返回值：**
- uint16_t: key to unlock all semaphores

定义位置：[gd32h73x_75x_hwsem.h:349](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L349)；[gd32h73x_75x_hwsem.c:193](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L193)。

### `hwsem_flag_get`

```c
FlagStatus hwsem_flag_get(hwsem_semaphore_enum semaphore);
```

**说明：** get the HWSEM flag status (API_ID(0x000AU))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hwsem.h:353](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L353)；[gd32h73x_75x_hwsem.c:206](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L206)。

### `hwsem_flag_clear`

```c
void hwsem_flag_clear(hwsem_semaphore_enum semaphore);
```

**说明：** clear HWSEM flag status (API_ID(0x000BU))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- none

定义位置：[gd32h73x_75x_hwsem.h:355](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L355)；[gd32h73x_75x_hwsem.c:225](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L225)。

### `hwsem_interrupt_flag_get`

```c
FlagStatus hwsem_interrupt_flag_get(hwsem_semaphore_enum semaphore);
```

**说明：** get HWSEM interrupt flag status (API_ID(0x000CU))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hwsem.h:357](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L357)；[gd32h73x_75x_hwsem.c:238](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L238)。

### `hwsem_interrupt_flag_clear`

```c
void hwsem_interrupt_flag_clear(hwsem_semaphore_enum semaphore);
```

**说明：** clear HWSEM interrupt flag (API_ID(0x000DU))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- none

定义位置：[gd32h73x_75x_hwsem.h:359](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L359)；[gd32h73x_75x_hwsem.c:257](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L257)。

### `hwsem_interrupt_enable`

```c
void hwsem_interrupt_enable(hwsem_semaphore_enum semaphore);
```

**说明：** enable HWSEM interrupt (API_ID(0x000EU))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- none

定义位置：[gd32h73x_75x_hwsem.h:361](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L361)；[gd32h73x_75x_hwsem.c:270](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L270)。

### `hwsem_interrupt_disable`

```c
void hwsem_interrupt_disable(hwsem_semaphore_enum semaphore);
```

**说明：** disable HWSEM interrupt (API_ID(0x000FU))
**参数：**
- `semaphore` \\[in\\]: semaphore index, refer to hwsem_semaphore_enum only one parameter can be selected which is shown as below:
  - 取值/补充：SEMx (x=0..31): semaphore x
**返回值：**
- none

定义位置：[gd32h73x_75x_hwsem.h:363](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L363)；[gd32h73x_75x_hwsem.c:283](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hwsem.c#L283)。

## 宏、寄存器与常量

共 220 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `HWSEM` | `HWSEM_BASE` | HWSEM base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L41) |
| `HWSEM_CTL0` | `REG32(HWSEM + 0x00000000U)` | HWSEM control register 0 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L44) |
| `HWSEM_CTL1` | `REG32(HWSEM + 0x00000004U)` | HWSEM control register 1 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L45) |
| `HWSEM_CTL2` | `REG32(HWSEM + 0x00000008U)` | HWSEM control register 2 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L46) |
| `HWSEM_CTL3` | `REG32(HWSEM + 0x0000000CU)` | HWSEM control register 3 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L47) |
| `HWSEM_CTL4` | `REG32(HWSEM + 0x00000010U)` | HWSEM control register 4 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L48) |
| `HWSEM_CTL5` | `REG32(HWSEM + 0x00000014U)` | HWSEM control register 5 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L49) |
| `HWSEM_CTL6` | `REG32(HWSEM + 0x00000018U)` | HWSEM control register 6 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L50) |
| `HWSEM_CTL7` | `REG32(HWSEM + 0x0000001CU)` | HWSEM control register 7 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L51) |
| `HWSEM_CTL8` | `REG32(HWSEM + 0x00000020U)` | HWSEM control register 8 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L52) |
| `HWSEM_CTL9` | `REG32(HWSEM + 0x00000024U)` | HWSEM control register 9 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L53) |
| `HWSEM_CTL10` | `REG32(HWSEM + 0x00000028U)` | HWSEM control register 10 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L54) |
| `HWSEM_CTL11` | `REG32(HWSEM + 0x0000002CU)` | HWSEM control register 11 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L55) |
| `HWSEM_CTL12` | `REG32(HWSEM + 0x00000030U)` | HWSEM control register 12 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L56) |
| `HWSEM_CTL13` | `REG32(HWSEM + 0x00000034U)` | HWSEM control register 13 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L57) |
| `HWSEM_CTL14` | `REG32(HWSEM + 0x00000038U)` | HWSEM control register 14 | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L58) |
| `HWSEM_CTL15` | `REG32(HWSEM + 0x0000003CU)` | HWSEM control register 15 | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L59) |
| `HWSEM_CTL16` | `REG32(HWSEM + 0x00000040U)` | HWSEM control register 16 | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L60) |
| `HWSEM_CTL17` | `REG32(HWSEM + 0x00000044U)` | HWSEM control register 17 | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L61) |
| `HWSEM_CTL18` | `REG32(HWSEM + 0x00000048U)` | HWSEM control register 18 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L62) |
| `HWSEM_CTL19` | `REG32(HWSEM + 0x0000004CU)` | HWSEM control register 19 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L63) |
| `HWSEM_CTL20` | `REG32(HWSEM + 0x00000050U)` | HWSEM control register 20 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L64) |
| `HWSEM_CTL21` | `REG32(HWSEM + 0x00000054U)` | HWSEM control register 21 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L65) |
| `HWSEM_CTL22` | `REG32(HWSEM + 0x00000058U)` | HWSEM control register 22 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L66) |
| `HWSEM_CTL23` | `REG32(HWSEM + 0x0000005CU)` | HWSEM control register 23 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L67) |
| `HWSEM_CTL24` | `REG32(HWSEM + 0x00000060U)` | HWSEM control register 24 | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L68) |
| `HWSEM_CTL25` | `REG32(HWSEM + 0x00000064U)` | HWSEM control register 25 | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L69) |
| `HWSEM_CTL26` | `REG32(HWSEM + 0x00000068U)` | HWSEM control register 26 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L70) |
| `HWSEM_CTL27` | `REG32(HWSEM + 0x0000006CU)` | HWSEM control register 27 | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L71) |
| `HWSEM_CTL28` | `REG32(HWSEM + 0x00000070U)` | HWSEM control register 28 | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L72) |
| `HWSEM_CTL29` | `REG32(HWSEM + 0x00000074U)` | HWSEM control register 29 | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L73) |
| `HWSEM_CTL30` | `REG32(HWSEM + 0x00000078U)` | HWSEM control register 30 | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L74) |
| `HWSEM_CTL31` | `REG32(HWSEM + 0x0000007CU)` | HWSEM control register 31 | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L75) |
| `HWSEM_RLK0` | `REG32(HWSEM + 0x00000080U)` | HWSEM read lock register 0 | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L76) |
| `HWSEM_RLK1` | `REG32(HWSEM + 0x00000084U)` | HWSEM read lock register 1 | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L77) |
| `HWSEM_RLK2` | `REG32(HWSEM + 0x00000088U)` | HWSEM read lock register 2 | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L78) |
| `HWSEM_RLK3` | `REG32(HWSEM + 0x0000008CU)` | HWSEM read lock register 3 | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L79) |
| `HWSEM_RLK4` | `REG32(HWSEM + 0x00000090U)` | HWSEM read lock register 4 | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L80) |
| `HWSEM_RLK5` | `REG32(HWSEM + 0x00000094U)` | HWSEM read lock register 5 | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L81) |
| `HWSEM_RLK6` | `REG32(HWSEM + 0x00000098U)` | HWSEM read lock register 6 | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L82) |
| `HWSEM_RLK7` | `REG32(HWSEM + 0x0000009CU)` | HWSEM read lock register 7 | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L83) |
| `HWSEM_RLK8` | `REG32(HWSEM + 0x000000A0U)` | HWSEM read lock register 8 | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L84) |
| `HWSEM_RLK9` | `REG32(HWSEM + 0x000000A4U)` | HWSEM read lock register 9 | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L85) |
| `HWSEM_RLK10` | `REG32(HWSEM + 0x000000A8U)` | HWSEM read lock register 10 | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L86) |
| `HWSEM_RLK11` | `REG32(HWSEM + 0x000000ACU)` | HWSEM read lock register 11 | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L87) |
| `HWSEM_RLK12` | `REG32(HWSEM + 0x000000B0U)` | HWSEM read lock register 12 | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L88) |
| `HWSEM_RLK13` | `REG32(HWSEM + 0x000000B4U)` | HWSEM read lock register 13 | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L89) |
| `HWSEM_RLK14` | `REG32(HWSEM + 0x000000B8U)` | HWSEM read lock register 14 | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L90) |
| `HWSEM_RLK15` | `REG32(HWSEM + 0x000000BCU)` | HWSEM read lock register 15 | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L91) |
| `HWSEM_RLK16` | `REG32(HWSEM + 0x000000C0U)` | HWSEM read lock register 16 | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L92) |
| `HWSEM_RLK17` | `REG32(HWSEM + 0x000000C4U)` | HWSEM read lock register 17 | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L93) |
| `HWSEM_RLK18` | `REG32(HWSEM + 0x000000C8U)` | HWSEM read lock register 18 | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L94) |
| `HWSEM_RLK19` | `REG32(HWSEM + 0x000000CCU)` | HWSEM read lock register 19 | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L95) |
| `HWSEM_RLK20` | `REG32(HWSEM + 0x000000D0U)` | HWSEM read lock register 20 | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L96) |
| `HWSEM_RLK21` | `REG32(HWSEM + 0x000000D4U)` | HWSEM read lock register 21 | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L97) |
| `HWSEM_RLK22` | `REG32(HWSEM + 0x000000D8U)` | HWSEM read lock register 22 | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L98) |
| `HWSEM_RLK23` | `REG32(HWSEM + 0x000000DCU)` | HWSEM read lock register 23 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L99) |
| `HWSEM_RLK24` | `REG32(HWSEM + 0x000000E0U)` | HWSEM read lock register 24 | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L100) |
| `HWSEM_RLK25` | `REG32(HWSEM + 0x000000E4U)` | HWSEM read lock register 25 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L101) |
| `HWSEM_RLK26` | `REG32(HWSEM + 0x000000E8U)` | HWSEM read lock register 26 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L102) |
| `HWSEM_RLK27` | `REG32(HWSEM + 0x000000ECU)` | HWSEM read lock register 27 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L103) |
| `HWSEM_RLK28` | `REG32(HWSEM + 0x000000F0U)` | HWSEM read lock register 28 | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L104) |
| `HWSEM_RLK29` | `REG32(HWSEM + 0x000000F4U)` | HWSEM read lock register 29 | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L105) |
| `HWSEM_RLK30` | `REG32(HWSEM + 0x000000F8U)` | HWSEM read lock register 30 | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L106) |
| `HWSEM_RLK31` | `REG32(HWSEM + 0x000000FCU)` | HWSEM read lock register 31 | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L107) |
| `HWSEM_INTEN` | `REG32(HWSEM + 0x00000100U)` | HWSEM interrupt enable register | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L108) |
| `HWSEM_INTC` | `REG32(HWSEM + 0x00000104U)` | HWSEM interrupt flag clear register | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L109) |
| `HWSEM_STAT` | `REG32(HWSEM + 0x00000108U)` | HWSEM status register | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L110) |
| `HWSEM_INTF` | `REG32(HWSEM + 0x0000010CU)` | HWSEM interrupt flag register | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L111) |
| `HWSEM_UNLK` | `REG32(HWSEM + 0x00000140U)` | HWSEM unlock register | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L112) |
| `HWSEM_KEY` | `REG32(HWSEM + 0x00000144U)` | HWSEM key register | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L113) |
| `HWSEM_CTL_PID` | `BITS(0,7)` | HWSEM process ID | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L117) |
| `HWSEM_CTL_MID` | `BITS(8,11)` | HWSEM master ID | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L118) |
| `HWSEM_CTL_LK` | `BIT(31)` | HWSEM lock | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L119) |
| `HWSEM_RLK_PID` | `BITS(0,7)` | HWSEM read lock register process ID | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L122) |
| `HWSEM_RLK_MID` | `BITS(8,11)` | HWSEM read lock register master ID | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L123) |
| `HWSEM_RLK_LK` | `BIT(31)` | HWSEM read lock register lock | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L124) |
| `HWSEM_INTEN_SIE0` | `BIT(0)` | enable HWSEM interrupt for semaphore 0 | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L127) |
| `HWSEM_INTEN_SIE1` | `BIT(1)` | enable HWSEM interrupt for semaphore 1 | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L128) |
| `HWSEM_INTEN_SIE2` | `BIT(2)` | enable HWSEM interrupt for semaphore 2 | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L129) |
| `HWSEM_INTEN_SIE3` | `BIT(3)` | enable HWSEM interrupt for semaphore 3 | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L130) |
| `HWSEM_INTEN_SIE4` | `BIT(4)` | enable HWSEM interrupt for semaphore 4 | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L131) |
| `HWSEM_INTEN_SIE5` | `BIT(5)` | enable HWSEM interrupt for semaphore 5 | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L132) |
| `HWSEM_INTEN_SIE6` | `BIT(6)` | enable HWSEM interrupt for semaphore 6 | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L133) |
| `HWSEM_INTEN_SIE7` | `BIT(7)` | enable HWSEM interrupt for semaphore 7 | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L134) |
| `HWSEM_INTEN_SIE8` | `BIT(8)` | enable HWSEM interrupt for semaphore 8 | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L135) |
| `HWSEM_INTEN_SIE9` | `BIT(9)` | enable HWSEM interrupt for semaphore 9 | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L136) |
| `HWSEM_INTEN_SIE10` | `BIT(10)` | enable HWSEM interrupt for semaphore 10 | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L137) |
| `HWSEM_INTEN_SIE11` | `BIT(11)` | enable HWSEM interrupt for semaphore 11 | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L138) |
| `HWSEM_INTEN_SIE12` | `BIT(12)` | enable HWSEM interrupt for semaphore 12 | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L139) |
| `HWSEM_INTEN_SIE13` | `BIT(13)` | enable HWSEM interrupt for semaphore 13 | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L140) |
| `HWSEM_INTEN_SIE14` | `BIT(14)` | enable HWSEM interrupt for semaphore 14 | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L141) |
| `HWSEM_INTEN_SIE15` | `BIT(15)` | enable HWSEM interrupt for semaphore 15 | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L142) |
| `HWSEM_INTEN_SIE16` | `BIT(16)` | enable HWSEM interrupt for semaphore 16 | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L143) |
| `HWSEM_INTEN_SIE17` | `BIT(17)` | enable HWSEM interrupt for semaphore 17 | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L144) |
| `HWSEM_INTEN_SIE18` | `BIT(18)` | enable HWSEM interrupt for semaphore 18 | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L145) |
| `HWSEM_INTEN_SIE19` | `BIT(19)` | enable HWSEM interrupt for semaphore 19 | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L146) |
| `HWSEM_INTEN_SIE20` | `BIT(20)` | enable HWSEM interrupt for semaphore 20 | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L147) |
| `HWSEM_INTEN_SIE21` | `BIT(21)` | enable HWSEM interrupt for semaphore 21 | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L148) |
| `HWSEM_INTEN_SIE22` | `BIT(22)` | enable HWSEM interrupt for semaphore 22 | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L149) |
| `HWSEM_INTEN_SIE23` | `BIT(23)` | enable HWSEM interrupt for semaphore 23 | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L150) |
| `HWSEM_INTEN_SIE24` | `BIT(24)` | enable HWSEM interrupt for semaphore 24 | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L151) |
| `HWSEM_INTEN_SIE25` | `BIT(25)` | enable HWSEM interrupt for semaphore 25 | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L152) |
| `HWSEM_INTEN_SIE26` | `BIT(26)` | enable HWSEM interrupt for semaphore 26 | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L153) |
| `HWSEM_INTEN_SIE27` | `BIT(27)` | enable HWSEM interrupt for semaphore 27 | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L154) |
| `HWSEM_INTEN_SIE28` | `BIT(28)` | enable HWSEM interrupt for semaphore 28 | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L155) |
| `HWSEM_INTEN_SIE29` | `BIT(29)` | enable HWSEM interrupt for semaphore 29 | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L156) |
| `HWSEM_INTEN_SIE30` | `BIT(30)` | enable HWSEM interrupt for semaphore 30 | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L157) |
| `HWSEM_INTEN_SIE31` | `BIT(31)` | enable HWSEM interrupt for semaphore 31 | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L158) |
| `HWSEM_INTC_SIFC0` | `BIT(0)` | clear semaphore 0 flag and interrupt flag | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L161) |
| `HWSEM_INTC_SIFC1` | `BIT(1)` | clear semaphore 1 flag and interrupt flag | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L162) |
| `HWSEM_INTC_SIFC2` | `BIT(2)` | clear semaphore 2 flag and interrupt flag | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L163) |
| `HWSEM_INTC_SIFC3` | `BIT(3)` | clear semaphore 3 flag and interrupt flag | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L164) |
| `HWSEM_INTC_SIFC4` | `BIT(4)` | clear semaphore 4 flag and interrupt flag | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L165) |
| `HWSEM_INTC_SIFC5` | `BIT(5)` | clear semaphore 5 flag and interrupt flag | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L166) |
| `HWSEM_INTC_SIFC6` | `BIT(6)` | clear semaphore 6 flag and interrupt flag | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L167) |
| `HWSEM_INTC_SIFC7` | `BIT(7)` | clear semaphore 7 flag and interrupt flag | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L168) |
| `HWSEM_INTC_SIFC8` | `BIT(8)` | clear semaphore 8 flag and interrupt flag | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L169) |
| `HWSEM_INTC_SIFC9` | `BIT(9)` | clear semaphore 9 flag and interrupt flag | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L170) |
| `HWSEM_INTC_SIFC10` | `BIT(10)` | clear semaphore 10 flag and interrupt flag | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L171) |
| `HWSEM_INTC_SIFC11` | `BIT(11)` | clear semaphore 11 flag and interrupt flag | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L172) |
| `HWSEM_INTC_SIFC12` | `BIT(12)` | clear semaphore 12 flag and interrupt flag | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L173) |
| `HWSEM_INTC_SIFC13` | `BIT(13)` | clear semaphore 13 flag and interrupt flag | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L174) |
| `HWSEM_INTC_SIFC14` | `BIT(14)` | clear semaphore 14 flag and interrupt flag | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L175) |
| `HWSEM_INTC_SIFC15` | `BIT(15)` | clear semaphore 15 flag and interrupt flag | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L176) |
| `HWSEM_INTC_SIFC16` | `BIT(16)` | clear semaphore 16 flag and interrupt flag | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L177) |
| `HWSEM_INTC_SIFC17` | `BIT(17)` | clear semaphore 17 flag and interrupt flag | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L178) |
| `HWSEM_INTC_SIFC18` | `BIT(18)` | clear semaphore 18 flag and interrupt flag | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L179) |
| `HWSEM_INTC_SIFC19` | `BIT(19)` | clear semaphore 19 flag and interrupt flag | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L180) |
| `HWSEM_INTC_SIFC20` | `BIT(20)` | clear semaphore 20 flag and interrupt flag | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L181) |
| `HWSEM_INTC_SIFC21` | `BIT(21)` | clear semaphore 21 flag and interrupt flag | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L182) |
| `HWSEM_INTC_SIFC22` | `BIT(22)` | clear semaphore 22 flag and interrupt flag | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L183) |
| `HWSEM_INTC_SIFC23` | `BIT(23)` | clear semaphore 23 flag and interrupt flag | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L184) |
| `HWSEM_INTC_SIFC24` | `BIT(24)` | clear semaphore 24 flag and interrupt flag | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L185) |
| `HWSEM_INTC_SIFC25` | `BIT(25)` | clear semaphore 25 flag and interrupt flag | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L186) |
| `HWSEM_INTC_SIFC26` | `BIT(26)` | clear semaphore 26 flag and interrupt flag | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L187) |
| `HWSEM_INTC_SIFC27` | `BIT(27)` | clear semaphore 27 flag and interrupt flag | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L188) |
| `HWSEM_INTC_SIFC28` | `BIT(28)` | clear semaphore 28 flag and interrupt flag | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L189) |
| `HWSEM_INTC_SIFC29` | `BIT(29)` | clear semaphore 29 flag and interrupt flag | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L190) |
| `HWSEM_INTC_SIFC30` | `BIT(30)` | clear semaphore 30 flag and interrupt flag | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L191) |
| `HWSEM_INTC_SIFC31` | `BIT(31)` | clear semaphore 31 flag and interrupt flag | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L192) |
| `HWSEM_STAT_SF0` | `BIT(0)` | semaphore 0 unlock event occurs | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L195) |
| `HWSEM_STAT_SF1` | `BIT(1)` | semaphore 1 unlock event occurs | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L196) |
| `HWSEM_STAT_SF2` | `BIT(2)` | semaphore 2 unlock event occurs | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L197) |
| `HWSEM_STAT_SF3` | `BIT(3)` | semaphore 3 unlock event occurs | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L198) |
| `HWSEM_STAT_SF4` | `BIT(4)` | semaphore 4 unlock event occurs | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L199) |
| `HWSEM_STAT_SF5` | `BIT(5)` | semaphore 5 unlock event occurs | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L200) |
| `HWSEM_STAT_SF6` | `BIT(6)` | semaphore 6 unlock event occurs | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L201) |
| `HWSEM_STAT_SF7` | `BIT(7)` | semaphore 7 unlock event occurs | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L202) |
| `HWSEM_STAT_SF8` | `BIT(8)` | semaphore 8 unlock event occurs | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L203) |
| `HWSEM_STAT_SF9` | `BIT(9)` | semaphore 9 unlock event occurs | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L204) |
| `HWSEM_STAT_SF10` | `BIT(10)` | semaphore 10 unlock event occurs | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L205) |
| `HWSEM_STAT_SF11` | `BIT(11)` | semaphore 11 unlock event occurs | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L206) |
| `HWSEM_STAT_SF12` | `BIT(12)` | semaphore 12 unlock event occurs | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L207) |
| `HWSEM_STAT_SF13` | `BIT(13)` | semaphore 13 unlock event occurs | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L208) |
| `HWSEM_STAT_SF14` | `BIT(14)` | semaphore 14 unlock event occurs | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L209) |
| `HWSEM_STAT_SF15` | `BIT(15)` | semaphore 15 unlock event occurs | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L210) |
| `HWSEM_STAT_SF16` | `BIT(16)` | semaphore 16 unlock event occurs | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L211) |
| `HWSEM_STAT_SF17` | `BIT(17)` | semaphore 17 unlock event occurs | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L212) |
| `HWSEM_STAT_SF18` | `BIT(18)` | semaphore 18 unlock event occurs | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L213) |
| `HWSEM_STAT_SF19` | `BIT(19)` | semaphore 19 unlock event occurs | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L214) |
| `HWSEM_STAT_SF20` | `BIT(20)` | semaphore 20 unlock event occurs | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L215) |
| `HWSEM_STAT_SF21` | `BIT(21)` | semaphore 21 unlock event occurs | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L216) |
| `HWSEM_STAT_SF22` | `BIT(22)` | semaphore 22 unlock event occurs | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L217) |
| `HWSEM_STAT_SF23` | `BIT(23)` | semaphore 23 unlock event occurs | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L218) |
| `HWSEM_STAT_SF24` | `BIT(24)` | semaphore 24 unlock event occurs | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L219) |
| `HWSEM_STAT_SF25` | `BIT(25)` | semaphore 25 unlock event occurs | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L220) |
| `HWSEM_STAT_SF26` | `BIT(26)` | semaphore 26 unlock event occurs | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L221) |
| `HWSEM_STAT_SF27` | `BIT(27)` | semaphore 27 unlock event occurs | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L222) |
| `HWSEM_STAT_SF28` | `BIT(28)` | semaphore 28 unlock event occurs | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L223) |
| `HWSEM_STAT_SF29` | `BIT(29)` | semaphore 29 unlock event occurs | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L224) |
| `HWSEM_STAT_SF30` | `BIT(30)` | semaphore 30 unlock event occurs | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L225) |
| `HWSEM_STAT_SF31` | `BIT(31)` | semaphore 31 unlock event occurs | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L226) |
| `HWSEM_INTF_SIF0` | `BIT(0)` | semaphore 00 interrupt is pending | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L229) |
| `HWSEM_INTF_SIF1` | `BIT(1)` | semaphore 01 interrupt is pending | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L230) |
| `HWSEM_INTF_SIF2` | `BIT(2)` | semaphore 02 interrupt is pending | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L231) |
| `HWSEM_INTF_SIF3` | `BIT(3)` | semaphore 03 interrupt is pending | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L232) |
| `HWSEM_INTF_SIF4` | `BIT(4)` | semaphore 04 interrupt is pending | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L233) |
| `HWSEM_INTF_SIF5` | `BIT(5)` | semaphore 05 interrupt is pending | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L234) |
| `HWSEM_INTF_SIF6` | `BIT(6)` | semaphore 06 interrupt is pending | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L235) |
| `HWSEM_INTF_SIF7` | `BIT(7)` | semaphore 07 interrupt is pending | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L236) |
| `HWSEM_INTF_SIF8` | `BIT(8)` | semaphore 08 interrupt is pending | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L237) |
| `HWSEM_INTF_SIF9` | `BIT(9)` | semaphore 09 interrupt is pending | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L238) |
| `HWSEM_INTF_SIF10` | `BIT(10)` | semaphore 10 interrupt is pending | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L239) |
| `HWSEM_INTF_SIF11` | `BIT(11)` | semaphore 11 interrupt is pending | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L240) |
| `HWSEM_INTF_SIF12` | `BIT(12)` | semaphore 12 interrupt is pending | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L241) |
| `HWSEM_INTF_SIF13` | `BIT(13)` | semaphore 13 interrupt is pending | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L242) |
| `HWSEM_INTF_SIF14` | `BIT(14)` | semaphore 14 interrupt is pending | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L243) |
| `HWSEM_INTF_SIF15` | `BIT(15)` | semaphore 15 interrupt is pending | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L244) |
| `HWSEM_INTF_SIF16` | `BIT(16)` | semaphore 16 interrupt is pending | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L245) |
| `HWSEM_INTF_SIF17` | `BIT(17)` | semaphore 17 interrupt is pending | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L246) |
| `HWSEM_INTF_SIF18` | `BIT(18)` | semaphore 18 interrupt is pending | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L247) |
| `HWSEM_INTF_SIF19` | `BIT(19)` | semaphore 19 interrupt is pending | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L248) |
| `HWSEM_INTF_SIF20` | `BIT(20)` | semaphore 20 interrupt is pending | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L249) |
| `HWSEM_INTF_SIF21` | `BIT(21)` | semaphore 21 interrupt is pending | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L250) |
| `HWSEM_INTF_SIF22` | `BIT(22)` | semaphore 22 interrupt is pending | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L251) |
| `HWSEM_INTF_SIF23` | `BIT(23)` | semaphore 23 interrupt is pending | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L252) |
| `HWSEM_INTF_SIF24` | `BIT(24)` | semaphore 24 interrupt is pending | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L253) |
| `HWSEM_INTF_SIF25` | `BIT(25)` | semaphore 25 interrupt is pending | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L254) |
| `HWSEM_INTF_SIF26` | `BIT(26)` | semaphore 26 interrupt is pending | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L255) |
| `HWSEM_INTF_SIF27` | `BIT(27)` | semaphore 27 interrupt is pending | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L256) |
| `HWSEM_INTF_SIF28` | `BIT(28)` | semaphore 28 interrupt is pending | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L257) |
| `HWSEM_INTF_SIF29` | `BIT(29)` | semaphore 29 interrupt is pending | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L258) |
| `HWSEM_INTF_SIF30` | `BIT(30)` | semaphore 30 interrupt is pending | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L259) |
| `HWSEM_INTF_SIF31` | `BIT(31)` | semaphore 31 interrupt is pending | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L260) |
| `HWSEM_UNLK_MID` | `BITS(8,11)` | bus master ID to clear | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L263) |
| `HWSEM_UNLK_KEY` | `BITS(16,31)` | HWSEM semaphore unlock key | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L264) |
| `HWSEM_KEY_KEY` | `BITS(16,31)` | key for unlocking all semaphores of a bus master | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L267) |
| `HWSEM_CTL(sem)` | `REG32(((HWSEM) + 0x0U) + 0x4U * (sem))` | the address of HWSEM semaphore control register | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L271) |
| `HWSEM_RLK(sem)` | `REG32(((HWSEM) + 0x80U) + 0x4U * (sem))` | the address of HWSEM semaphore read lock register | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L272) |
| `CTL_PID(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0))` | write value to HWSEM_CTL_PID bit field | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L311) |
| `GET_CTL_PID(regval)` | `GET_BITS((regval),0,7)` | get value of HWSEM_CTL_PID bit field | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L312) |
| `CTL_MID(regval)` | `(BITS(8,11) & ((uint32_t)(regval) << 8))` | write value to HWSEM_CTL_MID bit field | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L313) |
| `GET_CTL_MID(regval)` | `GET_BITS((regval),8,11)` | get value of HWSEM_CTL_MID bit field | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L314) |
| `HWSEM_LOCK` | `HWSEM_CTL_LK` | HWSEM semaphore locked | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L315) |
| `UNLK_MID(regval)` | `(BITS(8,11) & ((uint32_t)(regval) << 8))` | write value to HWSEM_CTL_PID bit field | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L318) |
| `UNLK_KEY(regval)` | `(BITS(16,31) & ((uint32_t)(regval) << 16))` | write value to HWSEM_CTL_PID bit field | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L319) |
| `KEY_KEY(regval)` | `(BITS(16,31) & ((uint32_t)(regval) << 16))` | write value to HWSEM_CTL_PID bit field | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L322) |
| `GET_KEY_KEY(regval)` | `GET_BITS((regval),16,31)` | get value of HWSEM_CTL_PID bit field | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L323) |
| `HWSEM_MASTER_ID` | `0x0BU` | core CM7 master ID | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hwsem.h#L326) |

## 类型定义

共 1 个 typedef 声明。

### 275 行

```c
typedef enum {
    SEM0 = 0U,                                                             /*!< semaphore 0 */
    SEM1,                                                                  /*!< semaphore 1 */
    SEM2,                                                                  /*!< semaphore 2 */
    SEM3,                                                                  /*!< semaphore 3 */
    SEM4,                                                                  /*!< semaphore 4 */
    SEM5,                                                                  /*!< semaphore 5 */
    SEM6,                                                                  /*!< semaphore 6 */
    SEM7,                                                                  /*!< semaphore 7 */
    SEM8,                                                                  /*!< semaphore 8 */
    SEM9,                                                                  /*!< semaphore 9 */
    SEM10,                                                                 /*!< semaphore 10 */
    SEM11,                                                                 /*!< semaphore 11 */
    SEM12,                                                                 /*!< semaphore 12 */
    SEM13,                                                                 /*!< semaphore 13 */
    SEM14,                                                                 /*!< semaphore 14 */
    SEM15,                                                                 /*!< semaphore 15 */
    SEM16,                                                                 /*!< semaphore 16 */
    SEM17,                                                                 /*!< semaphore 17 */
    SEM18,                                                                 /*!< semaphore 18 */
    SEM19,                                                                 /*!< semaphore 19 */
    SEM20,                                                                 /*!< semaphore 20 */
    SEM21,                                                                 /*!< semaphore 21 */
    SEM22,                                                                 /*!< semaphore 22 */
    SEM23,                                                                 /*!< semaphore 23 */
    SEM24,                                                                 /*!< semaphore 24 */
    SEM25,                                                                 /*!< semaphore 25 */
    SEM26,                                                                 /*!< semaphore 26 */
    SEM27,                                                                 /*!< semaphore 27 */
    SEM28,                                                                 /*!< semaphore 28 */
    SEM29,                                                                 /*!< semaphore 29 */
    SEM30,                                                                 /*!< semaphore 30 */
    SEM31                                                                  /*!< semaphore 31 */
} hwsem_semaphore_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
