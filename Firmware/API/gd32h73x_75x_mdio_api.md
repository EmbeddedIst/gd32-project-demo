# GD32H73X 75X MDIO API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_mdio.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h)。
- 实现文件：[gd32h73x_75x_mdio.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c)。

## 函数 API

提取到 22 个顶层函数声明/内联函数。

### `mdio_deinit`

```c
void mdio_deinit(void);
```

**说明：** reset MDIO (API_ID(0x0001))
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:186](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L186)；[gd32h73x_75x_mdio.c:45](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L45)。

### `mdio_software_reset`

```c
void mdio_software_reset(void);
```

**说明：** reset MDIO block (API_ID(0x0002))
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:188](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L188)；[gd32h73x_75x_mdio.c:58](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L58)。

### `mdio_init`

```c
uint32_t mdio_init(uint32_t phy_size, uint32_t phy_softaddr, uint32_t phy_sel, uint16_t devadd);
```

**说明：** initialize MDIO for communication (API_ID(0x0003))
**参数：**
- `phy_size` \\[in\\]: PHY bit length only one parameter can be selected which is shown as below:
  - 取值/补充：MDIO_PHY_BITS_3: PHY use 3 bits
  - 取值/补充：MDIO_PHY_BITS_5: PHY use 5 bits
- `phy_softaddr` \\[in\\]: software provided PHYADR (0 - 31)
- `phy_sel` \\[in\\]: PHYADR select only one parameter can be selected which is shown as below:
  - 取值/补充：MDIO_PHYADR_HARDWARE: sets expected PHYADR = PHYPIN\\[4:0\\]
  - 取值/补充：MDIO_PHYADR_HW_SW_MIX(regval): sets Software address valid bits
  - 取值/补充：MDIO_PHYADR_SOFTWARE: sets expected PHYADR = PHYSW\\[4:0\\]
  - 取值/补充：other user defined value: 1 - 30
- `devadd` \\[in\\]: device type only one parameter can be selected which is shown as below:
  - 取值/补充：DEVADD_PMA_PMD: device type PMA/PMD
  - 取值/补充：DEVADD_WIS: device type WIS
  - 取值/补充：DEVADD_PCS: device type PCS
  - 取值/补充：DEVADD_PHY_XS: device type PHY XS
  - 取值/补充：DEVADD_DTE_XS: device type DTE XS
**返回值：**
- uint32_t: the PHYADR that the device will respond to 0 - 31

定义位置：[gd32h73x_75x_mdio.h:192](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L192)；[gd32h73x_75x_mdio.c:86](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L86)。

### `mdio_phy_length_config`

```c
void mdio_phy_length_config(uint32_t phy_bit);
```

**说明：** configure MDIO phy bit length (API_ID(0x0004))
**参数：**
- `phy_bit` \\[in\\]: PHY bit length only one parameter can be selected which is shown as below:
  - 取值/补充：MDIO_PHY_BITS_3: PHY use 3 bits
  - 取值/补充：MDIO_PHY_BITS_5: PHY use 5 bits
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:194](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L194)；[gd32h73x_75x_mdio.c:114](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L114)。

### `mdio_soft_phyadr_set`

```c
void mdio_soft_phyadr_set(uint32_t phy_soft);
```

**说明：** set the software PHYADR value (API_ID(0x0005))
**参数：**
- `phy_soft` \\[in\\]: software provided PHYADR (0 - 31)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:196](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L196)；[gd32h73x_75x_mdio.c:126](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L126)。

### `mdio_framefield_phyadr_config`

```c
void mdio_framefield_phyadr_config(uint32_t phy_sel);
```

**说明：** select the expected frame field PHYADR (API_ID(0x0006))
**参数：**
- `phy_sel` \\[in\\]: PHYADR select only one parameter can be selected which is shown as below:
  - 取值/补充：MDIO_PHYADR_HARDWARE: sets expected PHYADR = PHYPIN\\[4:0\\]
  - 取值/补充：MDIO_PHYADR_SOFTWARE: sets expected PHYADR = PHYSW\\[4:0\\]
  - 取值/补充：other user defined value: 1 - 30
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:198](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L198)；[gd32h73x_75x_mdio.c:142](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L142)。

### `mdio_framefield_devadd_config`

```c
void mdio_framefield_devadd_config(uint16_t type);
```

**说明：** configure the expected frame field DEVADD (API_ID(0x0007))
**参数：**
- `type` \\[in\\]: device type only one parameter can be selected which is shown as below:
  - 取值/补充：DEVADD_PMA_PMD: device type PMA/PMD
  - 取值/补充：DEVADD_WIS: device type WIS
  - 取值/补充：DEVADD_PCS: device type PCS
  - 取值/补充：DEVADD_PHY_XS: device type PHY XS
  - 取值/补充：DEVADD_DTE_XS: device type DTE XS
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:200](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L200)；[gd32h73x_75x_mdio.c:160](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L160)。

### `mdio_phy_pin_read`

```c
uint32_t mdio_phy_pin_read(void);
```

**说明：** read the hardware PHYPIN\\[4:0\\] value (API_ID(0x0008))
**返回值：**
- uint32_t: 0x0-0x1F

定义位置：[gd32h73x_75x_mdio.h:202](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L202)；[gd32h73x_75x_mdio.c:172](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L172)。

### `mdio_timeout_config`

```c
void mdio_timeout_config(uint16_t timeout);
```

**说明：** configure the expected frame bit timeout (API_ID(0x0009))
**参数：**
- `timeout` \\[in\\]: timeout counter among frame bits (0 - 0xFFFF)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:204](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L204)；[gd32h73x_75x_mdio.c:183](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L183)。

### `mdio_timeout_enable`

```c
void mdio_timeout_enable(void);
```

**说明：** enable MDIO frame bit timeout (API_ID(0x000A))
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:206](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L206)；[gd32h73x_75x_mdio.c:195](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L195)。

### `mdio_timeout_disable`

```c
void mdio_timeout_disable(void);
```

**说明：** disable MDIO frame bit timeout (API_ID(0x000B))
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:208](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L208)；[gd32h73x_75x_mdio.c:206](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L206)。

### `mdio_op_receive`

```c
uint16_t mdio_op_receive(void);
```

**说明：** read the received frame field OP (API_ID(0x000C))
**返回值：**
- uint16_t: 0x0-0x11

定义位置：[gd32h73x_75x_mdio.h:212](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L212)；[gd32h73x_75x_mdio.c:217](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L217)。

### `mdio_phyadr_receive`

```c
uint16_t mdio_phyadr_receive(void);
```

**说明：** read the received frame field PHYADR (API_ID(0x000D))
**返回值：**
- uint16_t: 0x0-0x1F

定义位置：[gd32h73x_75x_mdio.h:214](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L214)；[gd32h73x_75x_mdio.c:228](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L228)。

### `mdio_devadd_receive`

```c
uint16_t mdio_devadd_receive(void);
```

**说明：** read the received frame field DEVADD (API_ID(0x000E))
**返回值：**
- uint16_t: 0x0-0x1F

定义位置：[gd32h73x_75x_mdio.h:216](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L216)；[gd32h73x_75x_mdio.c:239](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L239)。

### `mdio_ta_receive`

```c
uint16_t mdio_ta_receive(void);
```

**说明：** read the received frame field TA (API_ID(0x000F))
**返回值：**
- uint16_t: 0x0-0x11

定义位置：[gd32h73x_75x_mdio.h:218](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L218)；[gd32h73x_75x_mdio.c:250](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L250)。

### `mdio_data_receive`

```c
uint16_t mdio_data_receive(void);
```

**说明：** read the received frame field DATA (API_ID(0x0010))
**返回值：**
- uint16_t: 0x0-0xFFFF

定义位置：[gd32h73x_75x_mdio.h:220](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L220)；[gd32h73x_75x_mdio.c:261](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L261)。

### `mdio_address_receive`

```c
uint16_t mdio_address_receive(void);
```

**说明：** read the received frame field ADDRESS (API_ID(0x0011))
**返回值：**
- uint16_t: 0x0-0xFFFF

定义位置：[gd32h73x_75x_mdio.h:222](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L222)；[gd32h73x_75x_mdio.c:272](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L272)。

### `mdio_data_transmit`

```c
void mdio_data_transmit(uint16_t data);
```

**说明：** transmit the frame field DATA (API_ID(0x0012))
**参数：**
- `data` \\[in\\]: data to put in a read or post read increment address frame for transmission (0x0-0xFFFF)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:224](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L224)；[gd32h73x_75x_mdio.c:283](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L283)。

### `mdio_flag_get`

```c
FlagStatus mdio_flag_get(uint32_t flag);
```

**说明：** get the flag status of the frame (API_ID(0x0013))
**参数：**
- `flag` \\[in\\]: MDIO flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDIO_FLAG_WRFRM: a write data frame flag status
  - 取值/补充：MDIO_FLAG_ADDRFRM: an address frame flag status
  - 取值/补充：MDIO_FLAG_RDINCFRM: a post read increment address frame flag status
  - 取值/补充：MDIO_FLAG_RDFRM: a read data frame flag status
  - 取值/补充：MDIO_FLAG_DEVM: a DEVADD match frame flag status
  - 取值/补充：MDIO_FLAG_DEVNM: a DEVADD nonmatch frame flag status
  - 取值/补充：MDIO_FLAG_PHYM: a PHYADR match frame flag status
  - 取值/补充：MDIO_FLAG_PHYNM: a PHYADR nonmatch frame flag status
  - 取值/补充：MDIO_FLAG_TANM: a TA nonmatch frame flag status
  - 取值/补充：MDIO_FLAG_TIMEOUT: timeout flag
  - 取值/补充：MDIO_FLAG_TX_UNDERRUN: transmit underrun flag
  - 取值/补充：MDIO_FLAG_RX_OVERRUN: receive overrun flag
  - 取值/补充：MDIO_FLAG_RBNE: read data buffer not empty flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_mdio.h:228](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L228)；[gd32h73x_75x_mdio.c:308](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L308)。

### `mdio_flag_clear`

```c
void mdio_flag_clear(uint32_t flag);
```

**说明：** clear the flag status (API_ID(0x0014))
**参数：**
- `flag` \\[in\\]: MDIO flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDIO_FLAG_WRFRM: a write data frame flag status
  - 取值/补充：MDIO_FLAG_ADDRFRM: an address frame flag status
  - 取值/补充：MDIO_FLAG_RDINCFRM: a post read increment address frame flag status
  - 取值/补充：MDIO_FLAG_RDFRM: a read data frame flag status
  - 取值/补充：MDIO_FLAG_DEVM: a DEVADD match frame flag status
  - 取值/补充：MDIO_FLAG_DEVNM: a DEVADD nonmatch frame flag status
  - 取值/补充：MDIO_FLAG_PHYM: a PHYADR match frame flag status
  - 取值/补充：MDIO_FLAG_PHYNM: a PHYADR nonmatch frame flag status
  - 取值/补充：MDIO_FLAG_TANM: a TA nonmatch frame flag status
  - 取值/补充：MDIO_FLAG_TIMEOUT: timeout flag
  - 取值/补充：MDIO_FLAG_TX_UNDERRUN: transmit underrun flag
  - 取值/补充：MDIO_FLAG_RX_OVERRUN: receive overrun flag
  - 取值/补充：MDIO_FLAG_RBNE: read data buffer not empty flag
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:230](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L230)；[gd32h73x_75x_mdio.c:342](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L342)。

### `mdio_interrupt_enable`

```c
void mdio_interrupt_enable(uint32_t interrupt);
```

**说明：** enable MDIO interrupt (API_ID(0x0015))
**参数：**
- `interrupt` \\[in\\]: MDIO interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：MDIO_INT_WRFRM: a write data frame interrupt
  - 取值/补充：MDIO_INT_ADDRFRM: an address frame interrupt
  - 取值/补充：MDIO_INT_RDINCFRM: a post read increment address frame interrupt
  - 取值/补充：MDIO_INT_RDFRM: a read data frame interrupt
  - 取值/补充：MDIO_INT_DEVM: a DEVADD match frame interrupt
  - 取值/补充：MDIO_INT_DEVNM: a DEVADD nonmatch frame interrupt
  - 取值/补充：MDIO_INT_PHYM: a PHYADR match frame interrupt
  - 取值/补充：MDIO_INT_PHYNM: a PHYADR nonmatch frame interrupt
  - 取值/补充：MDIO_INT_TANM: a TA nonmatch frame flag interrupt
  - 取值/补充：MDIO_INT_TIMEOUT: a timeout interrupt
  - 取值/补充：MDIO_INT_TX_UNDERRUN: a transmit underrun interrupt
  - 取值/补充：MDIO_INT_RX_OVERRUN: a receive overrun interrupt
  - 取值/补充：MDIO_INT_RBNE: a read data buffer not empty interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:232](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L232)；[gd32h73x_75x_mdio.c:380](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L380)。

### `mdio_interrupt_disable`

```c
void mdio_interrupt_disable(uint32_t interrupt);
```

**说明：** disable MDIO interrupt (API_ID(0x0016))
**参数：**
- `interrupt` \\[in\\]: MDIO interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：MDIO_INT_WRFRM: a write data frame interrupt
  - 取值/补充：MDIO_INT_ADDRFRM: an address frame interrupt
  - 取值/补充：MDIO_INT_RDINCFRM: a post read increment address frame interrupt
  - 取值/补充：MDIO_INT_RDFRM: a read data frame interrupt
  - 取值/补充：MDIO_INT_DEVM: a DEVADD match frame interrupt
  - 取值/补充：MDIO_INT_DEVNM: a DEVADD nonmatch frame interrupt
  - 取值/补充：MDIO_INT_PHYM: a PHYADR match frame interrupt
  - 取值/补充：MDIO_INT_PHYNM: a PHYADR nonmatch frame interrupt
  - 取值/补充：MDIO_INT_TANM: a TA nonmatch frame flag interrupt
  - 取值/补充：MDIO_INT_TIMEOUT: a timeout interrupt
  - 取值/补充：MDIO_INT_TX_UNDERRUN: a transmit underrun interrupt
  - 取值/补充：MDIO_INT_RX_OVERRUN: a receive overrun interrupt
  - 取值/补充：MDIO_INT_RBNE: a read data buffer not empty interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_mdio.h:234](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L234)；[gd32h73x_75x_mdio.c:405](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdio.c#L405)。

## 宏、寄存器与常量

共 99 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `MDIO` | `MDIO_BASE` | MDIO base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L41) |
| `MDIO_CTL` | `REG32((MDIO) + 0x00000000U)` | MDIO control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L44) |
| `MDIO_RFRM` | `REG32((MDIO) + 0x00000004U)` | MDIO received frame information register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L45) |
| `MDIO_RDATA` | `REG32((MDIO) + 0x00000008U)` | MDIO received data register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L46) |
| `MDIO_RADDR` | `REG32((MDIO) + 0x0000000CU)` | MDIO received address register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L47) |
| `MDIO_TDATA` | `REG32((MDIO) + 0x00000010U)` | MDIO transfer data register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L48) |
| `MDIO_CFG` | `REG32((MDIO) + 0x00000014U)` | MDIO configuration register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L49) |
| `MDIO_STAT` | `REG32((MDIO) + 0x00000018U)` | MDIO status register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L50) |
| `MDIO_INTEN` | `REG32((MDIO) + 0x0000001CU)` | MDIO interrupt enable register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L51) |
| `MDIO_PIN` | `REG32((MDIO) + 0x00000020U)` | MDIO pin value register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L52) |
| `MDIO_TO` | `REG32((MDIO) + 0x00000024U)` | MDIO timeout register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L53) |
| `MDIO_CTL_SWRST` | `BIT(0)` | reset MDIO block | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L57) |
| `MDIO_CTL_PHYB` | `BIT(1)` | MDIO PHY bit length | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L58) |
| `MDIO_RFRM_ROP` | `BITS(0,1)` | received frame field OP | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L61) |
| `MDIO_RFRM_RPHY` | `BITS(2,6)` | received frame field PHYADR | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L62) |
| `MDIO_RFRM_RDEV` | `BITS(7,11)` | received frame field DEVADD | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L63) |
| `MDIO_RFRM_RTA` | `BITS(12,13)` | received frame field TA | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L64) |
| `MDIO_RDATA_RDATA` | `BITS(0,15)` | received frame field DATA | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L67) |
| `MDIO_RADDR_RADDR` | `BITS(0,15)` | received frame field ADDRESS | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L70) |
| `MDIO_TDATA_TDATA` | `BITS(0,15)` | data that is transmitted | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L73) |
| `MDIO_CFG_PHYSW` | `BITS(0,4)` | software provided PHYADR | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L76) |
| `MDIO_CFG_EPHYSEL` | `BITS(5,9)` | selects expected PHYADR | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L77) |
| `MDIO_CFG_EDEVADD` | `BITS(10,14)` | expected DEVADD | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L78) |
| `MDIO_STAT_WRFRM` | `BIT(0)` | set at end bit of a write data frame if DEVADD and PHYADR both match | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L81) |
| `MDIO_STAT_ADDRFRM` | `BIT(1)` | set at end bit of an address frame if DEVADD and PHYADR both match | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L82) |
| `MDIO_STAT_RDINCFRM` | `BIT(2)` | set at end bit of a post read increment address frame if DEVADD and PHYADR both match | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L83) |
| `MDIO_STAT_RDFRM` | `BIT(3)` | set at end bit of a read data frame if DEVADD and PHYADR both match | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L84) |
| `MDIO_STAT_DEVM` | `BIT(4)` | set at end bit of DEVADD if DEVADD matches | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L85) |
| `MDIO_STAT_DEVNM` | `BIT(5)` | set at end bit of DEVADD if DEVADD nonmatches | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L86) |
| `MDIO_STAT_PHYM` | `BIT(6)` | set at end bit of PHYADR if PHYADR matches | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L87) |
| `MDIO_STAT_PHYNM` | `BIT(7)` | set at end bit of PHYADR if PHYADR nonmatches | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L88) |
| `MDIO_STAT_TANM` | `BIT(8)` | set at end bit of TA of a write frame if the received TA nonmatches expected （源头文件注释存在字符编码异常）（源头文件注释存在字符编码异常）10（源头文件注释存在字符编码异常）（源头文件注释存在字符编码异常） | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L89) |
| `MDIO_STAT_TO` | `BIT(9)` | timeout flag | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L90) |
| `MDIO_STAT_UDR` | `BIT(10)` | transmit underrun flag | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L91) |
| `MDIO_STAT_OVR` | `BIT(11)` | receive overrun flag | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L92) |
| `MDIO_STAT_RBNE` | `BIT(13)` | read data buffer not empty flag | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L93) |
| `MDIO_INTEN_WRFRMIE` | `BIT(0)` | interrupt requested when WRFRM bit becomes active | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L96) |
| `MDIO_INTEN_ADDRFRMIE` | `BIT(1)` | interrupt requested when ADDRFRM bit becomes active | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L97) |
| `MDIO_INTEN_RDINCFRMIE` | `BIT(2)` | interrupt requested when RDINCFRM bit becomes active | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L98) |
| `MDIO_INTEN_RDFRMIE` | `BIT(3)` | interrupt requested when RDFRM bit becomes active | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L99) |
| `MDIO_INTEN_DEVMIE` | `BIT(4)` | interrupt requested when DEVM bit becomes active | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L100) |
| `MDIO_INTEN_DEVNMIE` | `BIT(5)` | interrupt requested when DEVNM bit becomes active | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L101) |
| `MDIO_INTEN_PHYMIE` | `BIT(6)` | interrupt requested when PHYM bit becomes active | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L102) |
| `MDIO_INTEN_PHYNMIE` | `BIT(7)` | interrupt requested when PHYNM bit becomes active | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L103) |
| `MDIO_INTEN_TANMIE` | `BIT(8)` | interrupt requested when TANM bit becomes active | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L104) |
| `MDIO_INTEN_TOIE` | `BIT(9)` | interrupt requested when TO bit becomes active | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L105) |
| `MDIO_INTEN_UDRIE` | `BIT(10)` | interrupt requested when UDR bit becomes active | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L106) |
| `MDIO_INTEN_OVRIE` | `BIT(11)` | interrupt requested when OVR bit becomes active | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L107) |
| `MDIO_INTEN_RBNEIE` | `BIT(13)` | interrupt requested when RBNE bit becomes active | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L108) |
| `MDIO_PIN_PHYPIN` | `BITS(0,4)` | pin value read from hardware PRTADR\\[4:0\\] pins | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L111) |
| `MDIO_TO_TOEN` | `BIT(0)` | timeout enable | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L114) |
| `MDIO_TO_TOCNT` | `BITS(1,16)` | timeout counter | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L115) |
| `MDIO_PHY_BITS_3` | `MDIO_CTL_PHYB` | MDIO PHY uses 3 bits | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L119) |
| `MDIO_PHY_BITS_5` | `((uint32_t)0x00000000U)` | MDIO PHY uses 5 bits | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L120) |
| `CFG_PHYSW(regval)` | `(BITS(0,4)&((uint32_t)(regval) << 0U))` | — | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L123) |
| `CFG_EPHYSEL(regval)` | `(BITS(5,9)&((uint32_t)(regval) << 5U))` | — | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L126) |
| `MDIO_PHYADR_HARDWARE` | `((uint32_t)0x00000000U)` | sets expected PHYADR = PHYPIN\\[4:0\\] | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L127) |
| `MDIO_PHYADR_SOFTWARE` | `((uint32_t)0x0000001FU)` | sets expected PHYADR = PHYSW\\[4:0\\] | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L128) |
| `MDIO_PHYADR_HW_SW_MIX(regval)` | `(BITS(0,4)&((uint32_t)(regval)))` | software PHYADR bit select | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L129) |
| `CFG_EDEVADD(regval)` | `(BITS(10,14)&((uint32_t)(regval) << 10U))` | — | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L132) |
| `GET_RFRM_ROP(regval)` | `GET_BITS((regval),0,1)` | get value of MDIO_RFRM_ROP bit field | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L135) |
| `GET_RFRM_RPHY(regval)` | `GET_BITS((regval),2,6)` | get value of MDIO_RFRM_RPHY bit field | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L136) |
| `GET_RFRM_RDEV(regval)` | `GET_BITS((regval),7,11)` | get value of MDIO_RFRM_RDEV bit field | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L137) |
| `GET_RFRM_RTA(regval)` | `GET_BITS((regval),12,13)` | get value of MDIO_RFRM_RTA bit field | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L138) |
| `GET_RDATA_RDATA(regval)` | `GET_BITS((regval),0,15)` | get value of MDIO_RDATA_RDATA bit field | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L139) |
| `GET_RADDR_RADDR(regval)` | `GET_BITS((regval),0,15)` | get value of MDIO_RADDR_RADDR bit field | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L140) |
| `GET_PIN_PHYPIN(regval)` | `GET_BITS((regval),0,4)` | get value of MDIO_PIN_PHYPIN bit field | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L141) |
| `TO_TOCNT(regval)` | `(BITS(1,16)&((uint32_t)(regval) << 1U))` | — | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L144) |
| `MDIO_FLAG_WRFRM` | `MDIO_STAT_WRFRM` | a write data frame flag status | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L147) |
| `MDIO_FLAG_ADDRFRM` | `MDIO_STAT_ADDRFRM` | an address frame flag status | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L148) |
| `MDIO_FLAG_RDINCFRM` | `MDIO_STAT_RDINCFRM` | a post read increment address frame flag status | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L149) |
| `MDIO_FLAG_RDFRM` | `MDIO_STAT_RDFRM` | a read data frame flag status | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L150) |
| `MDIO_FLAG_DEVM` | `MDIO_STAT_DEVM` | a DEVADD match frame flag status | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L151) |
| `MDIO_FLAG_DEVNM` | `MDIO_STAT_DEVNM` | a DEVADD nonmatch frame flag status | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L152) |
| `MDIO_FLAG_PHYM` | `MDIO_STAT_PHYM` | a PHYADR match frame flag status | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L153) |
| `MDIO_FLAG_PHYNM` | `MDIO_STAT_PHYNM` | a PHYADR nonmatch frame flag status | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L154) |
| `MDIO_FLAG_TANM` | `MDIO_STAT_TANM` | a TA nonmatch frame flag status | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L155) |
| `MDIO_FLAG_TIMEOUT` | `MDIO_STAT_TO` | timeout flag | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L156) |
| `MDIO_FLAG_TX_UNDERRUN` | `MDIO_STAT_UDR` | transmit underrun flag | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L157) |
| `MDIO_FLAG_RX_OVERRUN` | `MDIO_STAT_OVR` | receive overrun flag | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L158) |
| `MDIO_FLAG_RBNE` | `MDIO_STAT_RBNE` | read data buffer not empty flag | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L159) |
| `MDIO_INT_WRFRM` | `MDIO_INTEN_WRFRMIE` | a write data frame interrupt | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L162) |
| `MDIO_INT_ADDRFRM` | `MDIO_INTEN_ADDRFRMIE` | an address frame interrupt | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L163) |
| `MDIO_INT_RDINCFRM` | `MDIO_INTEN_RDINCFRMIE` | a post read increment address frame interrupt | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L164) |
| `MDIO_INT_RDFRM` | `MDIO_INTEN_RDFRMIE` | a read data frame interrupt | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L165) |
| `MDIO_INT_DEVM` | `MDIO_INTEN_DEVMIE` | a DEVADD match frame interrupt | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L166) |
| `MDIO_INT_DEVNM` | `MDIO_INTEN_DEVNMIE` | a DEVADD nonmatch frame interrupt | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L167) |
| `MDIO_INT_PHYM` | `MDIO_INTEN_PHYMIE` | a PHYADR match frame interrupt | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L168) |
| `MDIO_INT_PHYNM` | `MDIO_INTEN_PHYNMIE` | a PHYADR nonmatch frame interrupt | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L169) |
| `MDIO_INT_TANM` | `MDIO_INTEN_TANMIE` | a TA nonmatch frame interrupt | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L170) |
| `MDIO_INT_TIMEOUT` | `MDIO_INTEN_TOIE` | a timeout interrupt | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L171) |
| `MDIO_INT_TX_UNDERRUN` | `MDIO_INTEN_UDRIE` | a transmit underrun interrupt | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L172) |
| `MDIO_INT_RX_OVERRUN` | `MDIO_INTEN_OVRIE` | a receive overrun interrupt | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L173) |
| `MDIO_INT_RBNE` | `MDIO_INTEN_RBNEIE` | a read data buffer not empty interrupt | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L174) |
| `DEVADD_PMA_PMD` | `((uint16_t)0x0001U)` | device type PMA/PMD | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L177) |
| `DEVADD_WIS` | `((uint16_t)0x0002U)` | device type WIS | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L178) |
| `DEVADD_PCS` | `((uint16_t)0x0003U)` | device type PCS | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L179) |
| `DEVADD_PHY_XS` | `((uint16_t)0x0004U)` | device type PHY XS | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L180) |
| `DEVADD_DTE_XS` | `((uint16_t)0x0005U)` | device type DTE XS | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdio.h#L181) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
