# GD32H73X 75X DBG API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_dbg.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h)。
- 实现文件：[gd32h73x_75x_dbg.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c)。

## 函数 API

提取到 9 个顶层函数声明/内联函数。

### `dbg_deinit`

```c
void dbg_deinit(void);
```

**说明：** deinitialize the DBG (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:170](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L170)；[gd32h73x_75x_dbg.c:46](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L46)。

### `dbg_id_get`

```c
uint32_t dbg_id_get(void);
```

**说明：** read DBG_ID code register (API_ID(0x0002U))
**返回值：**
- DBG_ID code

定义位置：[gd32h73x_75x_dbg.h:172](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L172)；[gd32h73x_75x_dbg.c:61](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L61)。

### `dbg_low_power_enable`

```c
void dbg_low_power_enable(uint32_t dbg_low_power);
```

**说明：** enable low power behavior when the mcu is in debug mode (API_ID(0x0003U))
**参数：**
- `dbg_low_power` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：DBG_LOW_POWER_SLEEP: keep debugger connection during sleep mode
  - 取值/补充：DBG_LOW_POWER_DEEPSLEEP: keep debugger connection during deepsleep mode
  - 取值/补充：DBG_LOW_POWER_STANDBY: keep debugger connection during standby mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L175)；[gd32h73x_75x_dbg.c:76](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L76)。

### `dbg_low_power_disable`

```c
void dbg_low_power_disable(uint32_t dbg_low_power);
```

**说明：** disable low power behavior when the mcu is in debug mode (API_ID(0x0004U))
**参数：**
- `dbg_low_power` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：DBG_LOW_POWER_SLEEP: donot keep debugger connection during sleep mode
  - 取值/补充：DBG_LOW_POWER_DEEPSLEEP: donot keep debugger connection during deepsleep mode
  - 取值/补充：DBG_LOW_POWER_STANDBY: donot keep debugger connection during standby mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L177)；[gd32h73x_75x_dbg.c:91](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L91)。

### `dbg_trace_pin_enable`

```c
void dbg_trace_pin_enable(void);
```

**说明：** enable trace pin assignment (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:180](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L180)；[gd32h73x_75x_dbg.c:102](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L102)。

### `dbg_trace_pin_disable`

```c
void dbg_trace_pin_disable(void);
```

**说明：** disable trace pin assignment (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:182](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L182)；[gd32h73x_75x_dbg.c:113](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L113)。

### `dbg_trace_pin_mode_set`

```c
void dbg_trace_pin_mode_set(uint32_t trace_mode);
```

**说明：** trace pin mode selection (API_ID(0x0007U))
**参数：**
- `trace_mode` \\[in\\]
  - 取值/补充：TRACE_MODE_ASYNC: trace pin used for async mode
  - 取值/补充：TRACE_MODE_SYNC_DATASIZE_1: trace pin used for sync mode and data size is 1
  - 取值/补充：TRACE_MODE_SYNC_DATASIZE_2: trace pin used for sync mode and data size is 2
  - 取值/补充：TRACE_MODE_SYNC_DATASIZE_4: trace pin used for sync mode and data size is 4
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:184](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L184)；[gd32h73x_75x_dbg.c:128](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L128)。

### `dbg_periph_enable`

```c
void dbg_periph_enable(dbg_periph_enum dbg_periph);
```

**说明：** enable peripheral behavior when the mcu is in debug mode (API_ID(0x0008U))
**参数：**
- `dbg_periph` \\[in\\]: refer to dbg_periph_enum only one parameter can be selected which are shown as below:
  - 取值/补充：DBG_FWDGT_HOLD: debug FWDGT kept when core is halted
  - 取值/补充：DBG_WWDGT_HOLD: debug WWDGT kept when core is halted
  - 取值/补充：DBG_TIMERx_HOLD (x=0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): hold TIMERx counter when core
    is halted (TIMER30,TIMER31 not for GD32H75E)
  - 取值/补充：DBG_I2Cx_HOLD (x=0,1,2,3): hold I2Cx smbus when core is halted
  - 取值/补充：DBG_CANx_HOLD (x=0,1,2): hold CANx when core is halted
  - 取值/补充：DBG_RTC_HOLD: hold RTC calendar and wakeup counter when core is halted
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:187](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L187)；[gd32h73x_75x_dbg.c:148](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L148)。

### `dbg_periph_disable`

```c
void dbg_periph_disable(dbg_periph_enum dbg_periph);
```

**说明：** disable peripheral behavior when the mcu is in debug mode (API_ID(0x0009U))
**参数：**
- `dbg_periph` \\[in\\]: refer to dbg_periph_enum only one parameter can be selected which are shown as below:
  - 取值/补充：DBG_FWDGT_HOLD: debug FWDGT kept when core is halted
  - 取值/补充：DBG_WWDGT_HOLD: debug WWDGT kept when core is halted
  - 取值/补充：DBG_TIMERx_HOLD (x=0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): hold TIMERx counter when core
    is halted (TIMER30,TIMER31 not for GD32H75E)
  - 取值/补充：DBG_I2Cx_HOLD (x=0,1,2,3): hold I2Cx smbus when core is halted
  - 取值/补充：DBG_CANx_HOLD (x=0,1,2): hold CANx when core is halted
  - 取值/补充：DBG_RTC_HOLD: hold RTC calendar and wakeup counter when core is halted
**返回值：**
- none

定义位置：[gd32h73x_75x_dbg.h:189](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L189)；[gd32h73x_75x_dbg.c:166](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dbg.c#L166)。

## 宏、寄存器与常量

共 56 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `DBG` | `DBG_BASE` | DBG base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L41) |
| `DBG_ID` | `REG32(DBG + 0x00000000U)` | DBG_ID code register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L44) |
| `DBG_CTL0` | `REG32(DBG + 0x00000004U)` | DBG control register 0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L45) |
| `DBG_CTL1` | `REG32(DBG + 0x00000034U)` | DBG control register 1 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L46) |
| `DBG_CTL2` | `REG32(DBG + 0x0000003CU)` | DBG control register 2 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L47) |
| `DBG_CTL3` | `REG32(DBG + 0x0000004CU)` | DBG control register 3 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L48) |
| `DBG_CTL4` | `REG32(DBG + 0x00000054U)` | DBG control register 4 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L49) |
| `DBG_ID_ID_CODE` | `BITS(0,31)` | DBG ID code values | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L53) |
| `DBG_CTL0_SLP_HOLD` | `BIT(0)` | keep debugger connection during sleep mode | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L56) |
| `DBG_CTL0_DSLP_HOLD` | `BIT(1)` | keep debugger connection during deepsleep mode | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L57) |
| `DBG_CTL0_STB_HOLD` | `BIT(2)` | keep debugger connection during standby mode | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L58) |
| `DBG_CTL0_TRACE_MODE` | `BITS(18,19)` | trace pin mode selection | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L59) |
| `DBG_CTL0_TRACECLKEN` | `BIT(20)` | enable trace pin assignment | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L60) |
| `DBG_CTL1_WWDGT_HOLD` | `BIT(6)` | debug WWDGT kept when core is halted | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L63) |
| `DBG_CTL2_TIMER1_HOLD` | `BIT(0)` | debug TIMER1 kept when core is halted | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L66) |
| `DBG_CTL2_TIMER2_HOLD` | `BIT(1)` | debug TIMER2 kept when core is halted | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L67) |
| `DBG_CTL2_TIMER3_HOLD` | `BIT(2)` | debug TIMER3 kept when core is halted | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L68) |
| `DBG_CTL2_TIMER4_HOLD` | `BIT(3)` | debug TIMER4 kept when core is halted | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L69) |
| `DBG_CTL2_TIMER5_HOLD` | `BIT(4)` | debug TIMER5 kept when core is halted | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L70) |
| `DBG_CTL2_TIMER6_HOLD` | `BIT(5)` | debug TIMER6 kept when core is halted | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L71) |
| `DBG_CTL2_TIMER22_HOLD` | `BIT(6)` | debug TIMER22 kept when core is halted | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L72) |
| `DBG_CTL2_TIMER23_HOLD` | `BIT(7)` | debug TIMER23 kept when core is halted | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L73) |
| `DBG_CTL2_TIMER30_HOLD` | `BIT(8)` | debug TIMER30 kept when core is halted | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L75) |
| `DBG_CTL2_TIMER31_HOLD` | `BIT(9)` | debug TIMER31 kept when core is halted | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L76) |
| `DBG_CTL2_TIMER50_HOLD` | `BIT(10)` | debug TIMER50 kept when core is halted | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L78) |
| `DBG_CTL2_TIMER51_HOLD` | `BIT(11)` | debug TIMER51 kept when core is halted | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L79) |
| `DBG_CTL2_I2C0_HOLD` | `BIT(21)` | debug I2C0 kept when core is halted | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L80) |
| `DBG_CTL2_I2C1_HOLD` | `BIT(22)` | debug I2C1 kept when core is halted | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L81) |
| `DBG_CTL2_I2C2_HOLD` | `BIT(23)` | debug I2C2 kept when core is halted | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L82) |
| `DBG_CTL2_I2C3_HOLD` | `BIT(24)` | debug I2C3 kept when core is halted | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L83) |
| `DBG_CTL3_TIMER0_HOLD` | `BIT(0)` | debug TIMER0 kept when core is halted | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L86) |
| `DBG_CTL3_TIMER7_HOLD` | `BIT(1)` | debug TIMER7 kept when core is halted | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L87) |
| `DBG_CTL3_CAN0_HOLD` | `BIT(2)` | debug CAN0 kept when core is halted | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L88) |
| `DBG_CTL3_CAN1_HOLD` | `BIT(3)` | debug CAN1 kept when core is halted | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L89) |
| `DBG_CTL3_CAN2_HOLD` | `BIT(4)` | debug CAN2 kept when core is halted | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L90) |
| `DBG_CTL3_TIMER14_HOLD` | `BIT(16)` | debug TIMER14 kept when core is halted | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L91) |
| `DBG_CTL3_TIMER15_HOLD` | `BIT(17)` | debug TIMER15 kept when core is halted | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L92) |
| `DBG_CTL3_TIMER16_HOLD` | `BIT(18)` | debug TIMER16 kept when core is halted | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L93) |
| `DBG_CTL3_TIMER40_HOLD` | `BIT(19)` | debug TIMER40 kept when core is halted | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L94) |
| `DBG_CTL3_TIMER41_HOLD` | `BIT(20)` | debug TIMER41 kept when core is halted | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L95) |
| `DBG_CTL3_TIMER42_HOLD` | `BIT(21)` | debug TIMER42 kept when core is halted | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L96) |
| `DBG_CTL3_TIMER43_HOLD` | `BIT(22)` | debug TIMER43 kept when core is halted | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L97) |
| `DBG_CTL3_TIMER44_HOLD` | `BIT(23)` | debug TIMER44 kept when core is halted | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L98) |
| `DBG_CTL4_RTC_HOLD` | `BIT(16)` | debug RTC kept when core is halted | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L101) |
| `DBG_CTL4_FWDGT_HOLD` | `BIT(18)` | debug FWDGT kept when core is halted | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L102) |
| `DBG_LOW_POWER_SLEEP` | `DBG_CTL0_SLP_HOLD` | keep debugger connection during sleep mode | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L105) |
| `DBG_LOW_POWER_DEEPSLEEP` | `DBG_CTL0_DSLP_HOLD` | keep debugger connection during deepsleep mode | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L106) |
| `DBG_LOW_POWER_STANDBY` | `DBG_CTL0_STB_HOLD` | keep debugger connection during standby mode | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L107) |
| `DBG_REGIDX_BIT(regidx, bitpos)` | `(((regidx) << 6) \| (bitpos))` | — | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L110) |
| `DBG_REG_VAL(periph)` | `(REG32(DBG + ((uint32_t)(periph) >> 6)))` | — | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L111) |
| `DBG_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L112) |
| `CTL0_TRACE_MODE(regval)` | `(BITS(18,19) & ((uint32_t)(regval) << 18U))` | — | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L162) |
| `TRACE_MODE_ASYNC` | `CTL0_TRACE_MODE(0)` | trace pin used for async mode | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L163) |
| `TRACE_MODE_SYNC_DATASIZE_1` | `CTL0_TRACE_MODE(1)` | trace pin used for sync mode and data size is 1 | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L164) |
| `TRACE_MODE_SYNC_DATASIZE_2` | `CTL0_TRACE_MODE(2)` | trace pin used for sync mode and data size is 2 | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L165) |
| `TRACE_MODE_SYNC_DATASIZE_4` | `CTL0_TRACE_MODE(3)` | trace pin used for sync mode and data size is 4 | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dbg.h#L166) |

## 类型定义

共 2 个 typedef 声明。

### 115 行

```c
typedef enum 
{
    DBG_IDX_CTL1            = 0x34U,                                         /*!< DBG control register 1 offset */
    DBG_IDX_CTL2            = 0x3CU,                                         /*!< DBG control register 2 offset */
    DBG_IDX_CTL3            = 0x4CU,                                         /*!< DBG control register 3 offset */
    DBG_IDX_CTL4            = 0x54U                                          /*!< DBG control register 4 offset */
}dbg_reg_idx;
```

### 124 行

```c
typedef enum
{
    DBG_WWDGT_HOLD               = DBG_REGIDX_BIT(DBG_IDX_CTL1, 6U),                     /*!< debug WWDGT kept when core is halted */
    DBG_I2C3_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL2, 24U),                    /*!< debug I2C3 kept when core is halted */
    DBG_I2C2_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL2, 23U),                    /*!< debug I2C2 kept when core is halted */
    DBG_I2C1_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL2, 22U),                    /*!< debug I2C1 kept when core is halted */
    DBG_I2C0_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL2, 21U),                    /*!< debug I2C0 kept when core is halted */
    DBG_TIMER51_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL2, 11U),                    /*!< debug TIMER51 kept when core is halted */
    DBG_TIMER50_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL2, 10U),                    /*!< debug TIMER50 kept when core is halted */
#ifndef GD32H75E
    DBG_TIMER31_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL2, 9U),                     /*!< debug TIMER31 kept when core is halted */
    DBG_TIMER30_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL2, 8U),                     /*!< debug TIMER30 kept when core is halted */
#endif /* not GD32H75E */
	  DBG_TIMER23_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL2, 7U),                     /*!< debug TIMER23 kept when core is halted */
    DBG_TIMER22_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL2, 6U),                     /*!< debug TIMER22 kept when core is halted */
    DBG_TIMER6_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL2, 5U),                     /*!< debug TIMER6 kept when core is halted */
    DBG_TIMER5_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL2, 4U),                     /*!< debug TIMER5 kept when core is halted */
    DBG_TIMER4_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL2, 3U),                     /*!< debug TIMER4 kept when core is halted */
    DBG_TIMER3_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL2, 2U),                     /*!< debug TIMER3 kept when core is halted */
    DBG_TIMER2_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL2, 1U),                     /*!< debug TIMER2 kept when core is halted */
    DBG_TIMER1_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL2, 0U),                     /*!< debug TIMER1 kept when core is halted */
    DBG_TIMER44_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 23U),                    /*!< debug TIMER44 kept when core is halted */
    DBG_TIMER43_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 22U),                    /*!< debug TIMER43 kept when core is halted */
    DBG_TIMER42_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 21U),                    /*!< debug TIMER42 kept when core is halted */
    DBG_TIMER41_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 20U),                    /*!< debug TIMER41 kept when core is halted */
    DBG_TIMER40_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 19U),                    /*!< debug TIMER40 kept when core is halted */
    DBG_TIMER16_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 18U),                    /*!< debug TIMER16 kept when core is halted */
    DBG_TIMER15_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 17U),                    /*!< debug TIMER15 kept when core is halted */
    DBG_TIMER14_HOLD             = DBG_REGIDX_BIT(DBG_IDX_CTL3, 16U),                    /*!< debug TIMER14 kept when core is halted */
    DBG_CAN2_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL3, 4U),                     /*!< debug CAN2 kept when core is halted */
    DBG_CAN1_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL3, 3U),                     /*!< debug CAN1 kept when core is halted */    
    DBG_CAN0_HOLD                = DBG_REGIDX_BIT(DBG_IDX_CTL3, 2U),                     /*!< debug CAN0 kept when core is halted */
    DBG_TIMER7_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL3, 1U),                     /*!< debug TIMER7 kept when core is halted */
    DBG_TIMER0_HOLD              = DBG_REGIDX_BIT(DBG_IDX_CTL3, 0U),                     /*!< debug TIMER0 kept when core is halted */
    DBG_FWDGT_HOLD               = DBG_REGIDX_BIT(DBG_IDX_CTL4, 18U),                    /*!< debug FWDGT kept when core is halted */
    DBG_RTC_HOLD                 = DBG_REGIDX_BIT(DBG_IDX_CTL4, 16U)                     /*!< debug RTC kept when core is halted */
}dbg_periph_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
