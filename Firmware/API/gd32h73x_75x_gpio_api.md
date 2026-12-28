# GD32H73X 75X GPIO API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_gpio.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h)。
- 实现文件：[gd32h73x_75x_gpio.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c)。

## 函数 API

提取到 16 个顶层函数声明/内联函数。

### `gpio_deinit`

```c
void gpio_deinit(uint32_t gpio_periph);
```

**说明：** reset GPIO port (API_ID(0x0001U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:406](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L406)；[gd32h73x_75x_gpio.c:45](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L45)。

### `gpio_mode_set`

```c
void gpio_mode_set(uint32_t gpio_periph, uint32_t mode, uint32_t pull_up_down, uint32_t pin);
```

**说明：** set GPIO mode (API_ID(0x0002U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `mode` \\[in\\]: gpio pin mode only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_MODE_INPUT: input mode
  - 取值/补充：GPIO_MODE_OUTPUT: output mode
  - 取值/补充：GPIO_MODE_AF: alternate function mode
  - 取值/补充：GPIO_MODE_ANALOG: analog mode
- `pull_up_down` \\[in\\]: gpio pin with pull-up or pull-down resistor only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_PUPD_NONE: floating mode, no pull-up and pull-down resistors
  - 取值/补充：GPIO_PUPD_PULLUP: with pull-up resistor
  - 取值/补充：GPIO_PUPD_PULLDOWN:with pull-down resistor
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:408](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L408)；[gd32h73x_75x_gpio.c:125](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L125)。

### `gpio_output_options_set`

```c
void gpio_output_options_set(uint32_t gpio_periph, uint8_t otype, uint32_t speed, uint32_t pin);
```

**说明：** set GPIO output type and speed (API_ID(0x0003U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `otype` \\[in\\]: gpio pin output mode only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_OTYPE_PP: push pull mode
  - 取值/补充：GPIO_OTYPE_OD: open drain mode
- `speed` \\[in\\]: gpio pin output max speed only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_OSPEED_12MHZ: output max speed 12MHz
  - 取值/补充：GPIO_OSPEED_60MHZ: output max speed 60MHz
  - 取值/补充：GPIO_OSPEED_85MHZ: output max speed 85MHz
  - 取值/补充：GPIO_OSPEED_100_220MHZ: output max speed 100/220MHz
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:410](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L410)；[gd32h73x_75x_gpio.c:172](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L172)。

### `gpio_bit_set`

```c
void gpio_bit_set(uint32_t gpio_periph, uint32_t pin);
```

**说明：** set GPIO pin bit (API_ID(0x0004U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:413](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L413)；[gd32h73x_75x_gpio.c:212](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L212)。

### `gpio_bit_reset`

```c
void gpio_bit_reset(uint32_t gpio_periph, uint32_t pin);
```

**说明：** reset GPIO pin bit (API_ID(0x0005U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,F)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:415](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L415)；[gd32h73x_75x_gpio.c:228](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L228)。

### `gpio_bit_write`

```c
void gpio_bit_write(uint32_t gpio_periph, uint32_t pin, bit_status bit_value);
```

**说明：** write data to the specified GPIO pin (API_ID(0x0006U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
- `bit_value` \\[in\\]: SET or RESET only one parameter can be selected which is shown as below:
  - 取值/补充：RESET: clear the port pin
  - 取值/补充：SET: set the port pin
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:417](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L417)；[gd32h73x_75x_gpio.c:248](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L248)。

### `gpio_port_write`

```c
void gpio_port_write(uint32_t gpio_periph, uint16_t data);
```

**说明：** write data to the specified GPIO port (API_ID(0x0007U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `data` \\[in\\]: specify the value to be written to the port output control register
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:419](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L419)；[gd32h73x_75x_gpio.c:268](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L268)。

### `gpio_input_filter_set`

```c
void gpio_input_filter_set(uint32_t gpio_periph, uint8_t speriod, uint32_t iftype, uint32_t pin);
```

**说明：** set GPIO input filter (API_ID(0x0008U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `speriod` \\[in\\]: gpio pin input sample period only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_ISPERIOD(x): x = 0 ~ 255
- `iftype` \\[in\\]: gpio pin input filtering type only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_IFTYPE_SYNC: input filter type synchronization
  - 取值/补充：GPIO_IFTYPE_3_SAMPLE: input filter type filter 3 samples
  - 取值/补充：GPIO_IFTYPE_6_SAMPLE: input filter type filter 6 samples
  - 取值/补充：GPIO_IFTYPE_ASYNC: input filter type asynchronous
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:422](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L422)；[gd32h73x_75x_gpio.c:293](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L293)。

### `gpio_input_bit_get`

```c
FlagStatus gpio_input_bit_get(uint32_t gpio_periph, uint32_t pin);
```

**说明：** get GPIO pin input status (API_ID(0x0009U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- SET or RESET

定义位置：[gd32h73x_75x_gpio.h:424](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L424)；[gd32h73x_75x_gpio.c:334](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L334)。

### `gpio_input_port_get`

```c
uint16_t gpio_input_port_get(uint32_t gpio_periph);
```

**说明：** get GPIO port input status (API_ID(0x000AU))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
**返回值：**
- state of GPIO all pins

定义位置：[gd32h73x_75x_gpio.h:426](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L426)；[gd32h73x_75x_gpio.c:353](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L353)。

### `gpio_output_bit_get`

```c
FlagStatus gpio_output_bit_get(uint32_t gpio_periph, uint32_t pin);
```

**说明：** get GPIO pin output status (API_ID(0x000BU))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- SET or RESET

定义位置：[gd32h73x_75x_gpio.h:428](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L428)；[gd32h73x_75x_gpio.c:373](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L373)。

### `gpio_output_port_get`

```c
uint16_t gpio_output_port_get(uint32_t gpio_periph);
```

**说明：** get GPIO port output status (API_ID(0x000CU))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
**返回值：**
- state of GPIO all pins

定义位置：[gd32h73x_75x_gpio.h:430](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L430)；[gd32h73x_75x_gpio.c:392](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L392)。

### `gpio_af_set`

```c
void gpio_af_set(uint32_t gpio_periph, uint32_t alt_func_num, uint32_t pin);
```

**说明：** set GPIO alternate function (API_ID(0x000DU))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `alt_func_num` \\[in\\]: GPIO pin af function, please refer to specific device datasheet only one parameter can be selected which is shown as below:
  - 取值/补充：GPIO_AF_0: SYSTEM, TIMER40, TIMER41, TIMER42, TIMER43, TIMER44
  - 取值/补充：GPIO_AF_1: TIMER0, TIMER1, TIMER15, TIMER16, EXMC, SAI1, SAI2
  - 取值/补充：GPIO_AF_2: TIMER2, TIMER3, TIMER4, TIMER7, TIMER14, TLI, CAN2, SAI0, EXMC
  - 取值/补充：GPIO_AF_3: TIMER7, TIMER9, EDOUT, EXMC, TLI, HPDF, OSPIM
  - 取值/补充：GPIO_AF_4: TIMER14, TIMER30, TIMER31, I2C0, I2C1, I2C2, I2C3, USART0, HPDF, OSPIM, TLI
  - 取值/补充：GPIO_AF_5: SPI0, SPI1, SPI2, SPI3, SPI4, SPI5, CAN2
  - 取值/补充：GPIO_AF_6: UART3, SPI2, I2C3, HPDF, SAI0, ETH1, EDOUT, OSPIM
  - 取值/补充：GPIO_AF_7: USART0, USART1, USART2, USART5, UART6, TIMER40, TIMER41, TIMER42, TIMER43, SPI1, SPI2, SPI5, SDIO0, USBHS1
  - 取值/补充：GPIO_AF_8: UART3, UART4, UART7, SPI5, SDIO0, RSPDIF, TIMER44, USBHS1, SAI1, SAI2
  - 取值/补充：GPIO_AF_9: SDIO1, TRGSEL, CAN0, CAN1, TLI, OPSIM, EXMC, RSPDIF, SAI2
  - 取值/补充：GPIO_AF_10: SAI1, SAI2, SDIO1, CMP, USBHS0, OPSIM, EXMC
  - 取值/补充：GPIO_AF_11: ETH0, MDIO, CMP, UART6, EXMC, HPDF, I2C3, TLI, SDIO1, OPSIM
  - 取值/补充：GPIO_AF_12: TIMER0, MDIOS, SDIO0, EXMC, OPSIM, CMP, TLI, USBHS1
  - 取值/补充：GPIO_AF_13: TRGSEL, DCI, COMP0, CMP, TIMER22
  - 取值/补充：GPIO_AF_14: TLI, UART4, TIMER23
  - 取值/补充：GPIO_AF_15: EVENTOUT
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:433](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L433)；[gd32h73x_75x_gpio.c:431](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L431)。

### `gpio_pin_lock`

```c
void gpio_pin_lock(uint32_t gpio_periph, uint32_t pin);
```

**说明：** lock GPIO pin bit (API_ID(0x000EU))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:435](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L435)；[gd32h73x_75x_gpio.c:470](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L470)。

### `gpio_bit_toggle`

```c
void gpio_bit_toggle(uint32_t gpio_periph, uint32_t pin);
```

**说明：** toggle GPIO pin status (API_ID(0x000FU))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
- `pin` \\[in\\]: GPIO pin one or more parameters can be selected which are shown as below:
  - 取值/补充：GPIO_PIN_x(x=0..15), GPIO_PIN_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:438](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L438)；[gd32h73x_75x_gpio.c:494](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L494)。

### `gpio_port_toggle`

```c
void gpio_port_toggle(uint32_t gpio_periph);
```

**说明：** toggle GPIO port status (API_ID(0x0010U))
**参数：**
- `gpio_periph` \\[in\\]: GPIOx(x = A,B,C,D,E,F,G,H,J,K) only one parameter can be selected which is shown as below:
  - 取值/补充：GPIOx(x = A,B,C,D,E,F,G,H,J,K)
**返回值：**
- none

定义位置：[gd32h73x_75x_gpio.h:440](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L440)；[gd32h73x_75x_gpio.c:507](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_gpio.c#L507)。

## 宏、寄存器与常量

共 302 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `GPIOA` | `(GPIO_BASE + 0x00000000U)` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L41) |
| `GPIOB` | `(GPIO_BASE + 0x00000400U)` | — | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L42) |
| `GPIOC` | `(GPIO_BASE + 0x00000800U)` | — | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L43) |
| `GPIOD` | `(GPIO_BASE + 0x00000C00U)` | — | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L44) |
| `GPIOE` | `(GPIO_BASE + 0x00001000U)` | — | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L45) |
| `GPIOF` | `(GPIO_BASE + 0x00001400U)` | — | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L46) |
| `GPIOG` | `(GPIO_BASE + 0x00001800U)` | — | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L47) |
| `GPIOH` | `(GPIO_BASE + 0x00001C00U)` | — | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L48) |
| `GPIOJ` | `(GPIO_BASE + 0x00002400U)` | — | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L49) |
| `GPIOK` | `(GPIO_BASE + 0x00002800U)` | — | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L50) |
| `GPIO_CTL(gpiox)` | `REG32((gpiox) + 0x00000000U)` | GPIO port control register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L53) |
| `GPIO_OMODE(gpiox)` | `REG32((gpiox) + 0x00000004U)` | GPIO port output mode register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L54) |
| `GPIO_OSPD(gpiox)` | `REG32((gpiox) + 0x00000008U)` | GPIO port output speed register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L55) |
| `GPIO_PUD(gpiox)` | `REG32((gpiox) + 0x0000000CU)` | GPIO port pull-up/pull-down register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L56) |
| `GPIO_ISTAT(gpiox)` | `REG32((gpiox) + 0x00000010U)` | GPIO port input status register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L57) |
| `GPIO_OCTL(gpiox)` | `REG32((gpiox) + 0x00000014U)` | GPIO port output control register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L58) |
| `GPIO_BOP(gpiox)` | `REG32((gpiox) + 0x00000018U)` | GPIO port bit operation register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L59) |
| `GPIO_LOCK(gpiox)` | `REG32((gpiox) + 0x0000001CU)` | GPIO port configuration lock register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L60) |
| `GPIO_AFSEL0(gpiox)` | `REG32((gpiox) + 0x00000020U)` | GPIO alternate function selected register 0 | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L61) |
| `GPIO_AFSEL1(gpiox)` | `REG32((gpiox) + 0x00000024U)` | GPIO alternate function selected register 1 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L62) |
| `GPIO_BC(gpiox)` | `REG32((gpiox) + 0x00000028U)` | GPIO bit clear register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L63) |
| `GPIO_TG(gpiox)` | `REG32((gpiox) + 0x0000002CU)` | GPIO port bit toggle register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L64) |
| `GPIO_IFL(gpiox)` | `REG32((gpiox) + 0x00000030U)` | GPIO input filtering register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L65) |
| `GPIO_IFTP(gpiox)` | `REG32((gpiox) + 0x00000034U)` | GPIO input filtering type register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L66) |
| `GPIO_CTL_CTL0` | `BITS(0,1)` | pin 0 configuration bits | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L70) |
| `GPIO_CTL_CTL1` | `BITS(2,3)` | pin 1 configuration bits | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L71) |
| `GPIO_CTL_CTL2` | `BITS(4,5)` | pin 2 configuration bits | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L72) |
| `GPIO_CTL_CTL3` | `BITS(6,7)` | pin 3 configuration bits | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L73) |
| `GPIO_CTL_CTL4` | `BITS(8,9)` | pin 4 configuration bits | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L74) |
| `GPIO_CTL_CTL5` | `BITS(10,11)` | pin 5 configuration bits | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L75) |
| `GPIO_CTL_CTL6` | `BITS(12,13)` | pin 6 configuration bits | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L76) |
| `GPIO_CTL_CTL7` | `BITS(14,15)` | pin 7 configuration bits | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L77) |
| `GPIO_CTL_CTL8` | `BITS(16,17)` | pin 8 configuration bits | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L78) |
| `GPIO_CTL_CTL9` | `BITS(18,19)` | pin 9 configuration bits | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L79) |
| `GPIO_CTL_CTL10` | `BITS(20,21)` | pin 10 configuration bits | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L80) |
| `GPIO_CTL_CTL11` | `BITS(22,23)` | pin 11 configuration bits | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L81) |
| `GPIO_CTL_CTL12` | `BITS(24,25)` | pin 12 configuration bits | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L82) |
| `GPIO_CTL_CTL13` | `BITS(26,27)` | pin 13 configuration bits | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L83) |
| `GPIO_CTL_CTL14` | `BITS(28,29)` | pin 14 configuration bits | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L84) |
| `GPIO_CTL_CTL15` | `BITS(30,31)` | pin 15 configuration bits | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L85) |
| `GPIO_OMODE_OM0` | `BIT(0)` | pin 0 output mode bit | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L88) |
| `GPIO_OMODE_OM1` | `BIT(1)` | pin 1 output mode bit | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L89) |
| `GPIO_OMODE_OM2` | `BIT(2)` | pin 2 output mode bit | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L90) |
| `GPIO_OMODE_OM3` | `BIT(3)` | pin 3 output mode bit | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L91) |
| `GPIO_OMODE_OM4` | `BIT(4)` | pin 4 output mode bit | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L92) |
| `GPIO_OMODE_OM5` | `BIT(5)` | pin 5 output mode bit | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L93) |
| `GPIO_OMODE_OM6` | `BIT(6)` | pin 6 output mode bit | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L94) |
| `GPIO_OMODE_OM7` | `BIT(7)` | pin 7 output mode bit | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L95) |
| `GPIO_OMODE_OM8` | `BIT(8)` | pin 8 output mode bit | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L96) |
| `GPIO_OMODE_OM9` | `BIT(9)` | pin 9 output mode bit | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L97) |
| `GPIO_OMODE_OM10` | `BIT(10)` | pin 10 output mode bit | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L98) |
| `GPIO_OMODE_OM11` | `BIT(11)` | pin 11 output mode bit | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L99) |
| `GPIO_OMODE_OM12` | `BIT(12)` | pin 12 output mode bit | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L100) |
| `GPIO_OMODE_OM13` | `BIT(13)` | pin 13 output mode bit | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L101) |
| `GPIO_OMODE_OM14` | `BIT(14)` | pin 14 output mode bit | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L102) |
| `GPIO_OMODE_OM15` | `BIT(15)` | pin 15 output mode bit | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L103) |
| `GPIO_OSPD_OSPD0` | `BITS(0,1)` | pin 0 output max speed bits | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L106) |
| `GPIO_OSPD_OSPD1` | `BITS(2,3)` | pin 1 output max speed bits | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L107) |
| `GPIO_OSPD_OSPD2` | `BITS(4,5)` | pin 2 output max speed bits | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L108) |
| `GPIO_OSPD_OSPD3` | `BITS(6,7)` | pin 3 output max speed bits | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L109) |
| `GPIO_OSPD_OSPD4` | `BITS(8,9)` | pin 4 output max speed bits | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L110) |
| `GPIO_OSPD_OSPD5` | `BITS(10,11)` | pin 5 output max speed bits | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L111) |
| `GPIO_OSPD_OSPD6` | `BITS(12,13)` | pin 6 output max speed bits | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L112) |
| `GPIO_OSPD_OSPD7` | `BITS(14,15)` | pin 7 output max speed bits | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L113) |
| `GPIO_OSPD_OSPD8` | `BITS(16,17)` | pin 8 output max speed bits | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L114) |
| `GPIO_OSPD_OSPD9` | `BITS(18,19)` | pin 9 output max speed bits | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L115) |
| `GPIO_OSPD_OSPD10` | `BITS(20,21)` | pin 10 output max speed bits | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L116) |
| `GPIO_OSPD_OSPD11` | `BITS(22,23)` | pin 11 output max speed bits | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L117) |
| `GPIO_OSPD_OSPD12` | `BITS(24,25)` | pin 12 output max speed bits | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L118) |
| `GPIO_OSPD_OSPD13` | `BITS(26,27)` | pin 13 output max speed bits | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L119) |
| `GPIO_OSPD_OSPD14` | `BITS(28,29)` | pin 14 output max speed bits | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L120) |
| `GPIO_OSPD_OSPD15` | `BITS(30,31)` | pin 15 output max speed bits | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L121) |
| `GPIO_PUD_PUD0` | `BITS(0,1)` | pin 0 pull-up or pull-down bits | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L124) |
| `GPIO_PUD_PUD1` | `BITS(2,3)` | pin 1 pull-up or pull-down bits | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L125) |
| `GPIO_PUD_PUD2` | `BITS(4,5)` | pin 2 pull-up or pull-down bits | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L126) |
| `GPIO_PUD_PUD3` | `BITS(6,7)` | pin 3 pull-up or pull-down bits | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L127) |
| `GPIO_PUD_PUD4` | `BITS(8,9)` | pin 4 pull-up or pull-down bits | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L128) |
| `GPIO_PUD_PUD5` | `BITS(10,11)` | pin 5 pull-up or pull-down bits | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L129) |
| `GPIO_PUD_PUD6` | `BITS(12,13)` | pin 6 pull-up or pull-down bits | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L130) |
| `GPIO_PUD_PUD7` | `BITS(14,15)` | pin 7 pull-up or pull-down bits | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L131) |
| `GPIO_PUD_PUD8` | `BITS(16,17)` | pin 8 pull-up or pull-down bits | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L132) |
| `GPIO_PUD_PUD9` | `BITS(18,19)` | pin 9 pull-up or pull-down bits | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L133) |
| `GPIO_PUD_PUD10` | `BITS(20,21)` | pin 10 pull-up or pull-down bits | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L134) |
| `GPIO_PUD_PUD11` | `BITS(22,23)` | pin 11 pull-up or pull-down bits | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L135) |
| `GPIO_PUD_PUD12` | `BITS(24,25)` | pin 12 pull-up or pull-down bits | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L136) |
| `GPIO_PUD_PUD13` | `BITS(26,27)` | pin 13 pull-up or pull-down bits | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L137) |
| `GPIO_PUD_PUD14` | `BITS(28,29)` | pin 14 pull-up or pull-down bits | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L138) |
| `GPIO_PUD_PUD15` | `BITS(30,31)` | pin 15 pull-up or pull-down bits | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L139) |
| `GPIO_ISTAT_ISTAT0` | `BIT(0)` | pin 0 input status | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L142) |
| `GPIO_ISTAT_ISTAT1` | `BIT(1)` | pin 1 input status | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L143) |
| `GPIO_ISTAT_ISTAT2` | `BIT(2)` | pin 2 input status | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L144) |
| `GPIO_ISTAT_ISTAT3` | `BIT(3)` | pin 3 input status | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L145) |
| `GPIO_ISTAT_ISTAT4` | `BIT(4)` | pin 4 input status | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L146) |
| `GPIO_ISTAT_ISTAT5` | `BIT(5)` | pin 5 input status | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L147) |
| `GPIO_ISTAT_ISTAT6` | `BIT(6)` | pin 6 input status | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L148) |
| `GPIO_ISTAT_ISTAT7` | `BIT(7)` | pin 7 input status | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L149) |
| `GPIO_ISTAT_ISTAT8` | `BIT(8)` | pin 8 input status | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L150) |
| `GPIO_ISTAT_ISTAT9` | `BIT(9)` | pin 9 input status | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L151) |
| `GPIO_ISTAT_ISTAT10` | `BIT(10)` | pin 10 input status | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L152) |
| `GPIO_ISTAT_ISTAT11` | `BIT(11)` | pin 11 input status | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L153) |
| `GPIO_ISTAT_ISTAT12` | `BIT(12)` | pin 12 input status | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L154) |
| `GPIO_ISTAT_ISTAT13` | `BIT(13)` | pin 13 input status | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L155) |
| `GPIO_ISTAT_ISTAT14` | `BIT(14)` | pin 14 input status | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L156) |
| `GPIO_ISTAT_ISTAT15` | `BIT(15)` | pin 15 input status | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L157) |
| `GPIO_OCTL_OCTL0` | `BIT(0)` | pin 0 output bit | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L160) |
| `GPIO_OCTL_OCTL1` | `BIT(1)` | pin 1 output bit | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L161) |
| `GPIO_OCTL_OCTL2` | `BIT(2)` | pin 2 output bit | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L162) |
| `GPIO_OCTL_OCTL3` | `BIT(3)` | pin 3 output bit | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L163) |
| `GPIO_OCTL_OCTL4` | `BIT(4)` | pin 4 output bit | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L164) |
| `GPIO_OCTL_OCTL5` | `BIT(5)` | pin 5 output bit | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L165) |
| `GPIO_OCTL_OCTL6` | `BIT(6)` | pin 6 output bit | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L166) |
| `GPIO_OCTL_OCTL7` | `BIT(7)` | pin 7 output bit | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L167) |
| `GPIO_OCTL_OCTL8` | `BIT(8)` | pin 8 output bit | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L168) |
| `GPIO_OCTL_OCTL9` | `BIT(9)` | pin 9 output bit | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L169) |
| `GPIO_OCTL_OCTL10` | `BIT(10)` | pin 10 output bit | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L170) |
| `GPIO_OCTL_OCTL11` | `BIT(11)` | pin 11 output bit | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L171) |
| `GPIO_OCTL_OCTL12` | `BIT(12)` | pin 12 output bit | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L172) |
| `GPIO_OCTL_OCTL13` | `BIT(13)` | pin 13 output bit | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L173) |
| `GPIO_OCTL_OCTL14` | `BIT(14)` | pin 14 output bit | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L174) |
| `GPIO_OCTL_OCTL15` | `BIT(15)` | pin 15 output bit | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L175) |
| `GPIO_BOP_BOP0` | `BIT(0)` | pin 0 set bit | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L178) |
| `GPIO_BOP_BOP1` | `BIT(1)` | pin 1 set bit | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L179) |
| `GPIO_BOP_BOP2` | `BIT(2)` | pin 2 set bit | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L180) |
| `GPIO_BOP_BOP3` | `BIT(3)` | pin 3 set bit | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L181) |
| `GPIO_BOP_BOP4` | `BIT(4)` | pin 4 set bit | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L182) |
| `GPIO_BOP_BOP5` | `BIT(5)` | pin 5 set bit | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L183) |
| `GPIO_BOP_BOP6` | `BIT(6)` | pin 6 set bit | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L184) |
| `GPIO_BOP_BOP7` | `BIT(7)` | pin 7 set bit | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L185) |
| `GPIO_BOP_BOP8` | `BIT(8)` | pin 8 set bit | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L186) |
| `GPIO_BOP_BOP9` | `BIT(9)` | pin 9 set bit | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L187) |
| `GPIO_BOP_BOP10` | `BIT(10)` | pin 10 set bit | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L188) |
| `GPIO_BOP_BOP11` | `BIT(11)` | pin 11 set bit | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L189) |
| `GPIO_BOP_BOP12` | `BIT(12)` | pin 12 set bit | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L190) |
| `GPIO_BOP_BOP13` | `BIT(13)` | pin 13 set bit | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L191) |
| `GPIO_BOP_BOP14` | `BIT(14)` | pin 14 set bit | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L192) |
| `GPIO_BOP_BOP15` | `BIT(15)` | pin 15 set bit | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L193) |
| `GPIO_BOP_CR0` | `BIT(16)` | pin 0 clear bit | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L194) |
| `GPIO_BOP_CR1` | `BIT(17)` | pin 1 clear bit | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L195) |
| `GPIO_BOP_CR2` | `BIT(18)` | pin 2 clear bit | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L196) |
| `GPIO_BOP_CR3` | `BIT(19)` | pin 3 clear bit | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L197) |
| `GPIO_BOP_CR4` | `BIT(20)` | pin 4 clear bit | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L198) |
| `GPIO_BOP_CR5` | `BIT(21)` | pin 5 clear bit | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L199) |
| `GPIO_BOP_CR6` | `BIT(22)` | pin 6 clear bit | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L200) |
| `GPIO_BOP_CR7` | `BIT(23)` | pin 7 clear bit | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L201) |
| `GPIO_BOP_CR8` | `BIT(24)` | pin 8 clear bit | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L202) |
| `GPIO_BOP_CR9` | `BIT(25)` | pin 9 clear bit | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L203) |
| `GPIO_BOP_CR10` | `BIT(26)` | pin 10 clear bit | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L204) |
| `GPIO_BOP_CR11` | `BIT(27)` | pin 11 clear bit | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L205) |
| `GPIO_BOP_CR12` | `BIT(28)` | pin 12 clear bit | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L206) |
| `GPIO_BOP_CR13` | `BIT(29)` | pin 13 clear bit | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L207) |
| `GPIO_BOP_CR14` | `BIT(30)` | pin 14 clear bit | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L208) |
| `GPIO_BOP_CR15` | `BIT(31)` | pin 15 clear bit | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L209) |
| `GPIO_LOCK_LK0` | `BIT(0)` | pin 0 lock bit | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L212) |
| `GPIO_LOCK_LK1` | `BIT(1)` | pin 1 lock bit | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L213) |
| `GPIO_LOCK_LK2` | `BIT(2)` | pin 2 lock bit | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L214) |
| `GPIO_LOCK_LK3` | `BIT(3)` | pin 3 lock bit | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L215) |
| `GPIO_LOCK_LK4` | `BIT(4)` | pin 4 lock bit | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L216) |
| `GPIO_LOCK_LK5` | `BIT(5)` | pin 5 lock bit | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L217) |
| `GPIO_LOCK_LK6` | `BIT(6)` | pin 6 lock bit | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L218) |
| `GPIO_LOCK_LK7` | `BIT(7)` | pin 7 lock bit | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L219) |
| `GPIO_LOCK_LK8` | `BIT(8)` | pin 8 lock bit | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L220) |
| `GPIO_LOCK_LK9` | `BIT(9)` | pin 9 lock bit | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L221) |
| `GPIO_LOCK_LK10` | `BIT(10)` | pin 10 lock bit | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L222) |
| `GPIO_LOCK_LK11` | `BIT(11)` | pin 11 lock bit | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L223) |
| `GPIO_LOCK_LK12` | `BIT(12)` | pin 12 lock bit | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L224) |
| `GPIO_LOCK_LK13` | `BIT(13)` | pin 13 lock bit | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L225) |
| `GPIO_LOCK_LK14` | `BIT(14)` | pin 14 lock bit | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L226) |
| `GPIO_LOCK_LK15` | `BIT(15)` | pin 15 lock bit | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L227) |
| `GPIO_LOCK_LKK` | `BIT(16)` | pin sequence lock key | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L228) |
| `GPIO_AFSEL0_SEL0` | `BITS(0,3)` | pin 0 alternate function selected | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L231) |
| `GPIO_AFSEL0_SEL1` | `BITS(4,7)` | pin 1 alternate function selected | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L232) |
| `GPIO_AFSEL0_SEL2` | `BITS(8,11)` | pin 2 alternate function selected | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L233) |
| `GPIO_AFSEL0_SEL3` | `BITS(12,15)` | pin 3 alternate function selected | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L234) |
| `GPIO_AFSEL0_SEL4` | `BITS(16,19)` | pin 4 alternate function selected | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L235) |
| `GPIO_AFSEL0_SEL5` | `BITS(20,23)` | pin 5 alternate function selected | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L236) |
| `GPIO_AFSEL0_SEL6` | `BITS(24,27)` | pin 6 alternate function selected | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L237) |
| `GPIO_AFSEL0_SEL7` | `BITS(28,31)` | pin 7 alternate function selected | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L238) |
| `GPIO_AFSEL1_SEL8` | `BITS(0,3)` | pin 8 alternate function selected | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L241) |
| `GPIO_AFSEL1_SEL9` | `BITS(4,7)` | pin 9 alternate function selected | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L242) |
| `GPIO_AFSEL1_SEL10` | `BITS(8,11)` | pin 10 alternate function selected | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L243) |
| `GPIO_AFSEL1_SEL11` | `BITS(12,15)` | pin 11 alternate function selected | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L244) |
| `GPIO_AFSEL1_SEL12` | `BITS(16,19)` | pin 12 alternate function selected | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L245) |
| `GPIO_AFSEL1_SEL13` | `BITS(20,23)` | pin 13 alternate function selected | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L246) |
| `GPIO_AFSEL1_SEL14` | `BITS(24,27)` | pin 14 alternate function selected | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L247) |
| `GPIO_AFSEL1_SEL15` | `BITS(28,31)` | pin 15 alternate function selected | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L248) |
| `GPIO_BC_CR0` | `BIT(0)` | pin 0 clear bit | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L251) |
| `GPIO_BC_CR1` | `BIT(1)` | pin 1 clear bit | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L252) |
| `GPIO_BC_CR2` | `BIT(2)` | pin 2 clear bit | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L253) |
| `GPIO_BC_CR3` | `BIT(3)` | pin 3 clear bit | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L254) |
| `GPIO_BC_CR4` | `BIT(4)` | pin 4 clear bit | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L255) |
| `GPIO_BC_CR5` | `BIT(5)` | pin 5 clear bit | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L256) |
| `GPIO_BC_CR6` | `BIT(6)` | pin 6 clear bit | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L257) |
| `GPIO_BC_CR7` | `BIT(7)` | pin 7 clear bit | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L258) |
| `GPIO_BC_CR8` | `BIT(8)` | pin 8 clear bit | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L259) |
| `GPIO_BC_CR9` | `BIT(9)` | pin 9 clear bit | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L260) |
| `GPIO_BC_CR10` | `BIT(10)` | pin 10 clear bit | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L261) |
| `GPIO_BC_CR11` | `BIT(11)` | pin 11 clear bit | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L262) |
| `GPIO_BC_CR12` | `BIT(12)` | pin 12 clear bit | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L263) |
| `GPIO_BC_CR13` | `BIT(13)` | pin 13 clear bit | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L264) |
| `GPIO_BC_CR14` | `BIT(14)` | pin 14 clear bit | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L265) |
| `GPIO_BC_CR15` | `BIT(15)` | pin 15 clear bit | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L266) |
| `GPIO_TG_TG0` | `BIT(0)` | pin 0 toggle bit | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L269) |
| `GPIO_TG_TG1` | `BIT(1)` | pin 1 toggle bit | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L270) |
| `GPIO_TG_TG2` | `BIT(2)` | pin 2 toggle bit | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L271) |
| `GPIO_TG_TG3` | `BIT(3)` | pin 3 toggle bit | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L272) |
| `GPIO_TG_TG4` | `BIT(4)` | pin 4 toggle bit | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L273) |
| `GPIO_TG_TG5` | `BIT(5)` | pin 5 toggle bit | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L274) |
| `GPIO_TG_TG6` | `BIT(6)` | pin 6 toggle bit | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L275) |
| `GPIO_TG_TG7` | `BIT(7)` | pin 7 toggle bit | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L276) |
| `GPIO_TG_TG8` | `BIT(8)` | pin 8 toggle bit | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L277) |
| `GPIO_TG_TG9` | `BIT(9)` | pin 9 toggle bit | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L278) |
| `GPIO_TG_TG10` | `BIT(10)` | pin 10 toggle bit | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L279) |
| `GPIO_TG_TG11` | `BIT(11)` | pin 11 toggle bit | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L280) |
| `GPIO_TG_TG12` | `BIT(12)` | pin 12 toggle bit | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L281) |
| `GPIO_TG_TG13` | `BIT(13)` | pin 13 toggle bit | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L282) |
| `GPIO_TG_TG14` | `BIT(14)` | pin 14 toggle bit | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L283) |
| `GPIO_TG_TG15` | `BIT(15)` | pin 15 toggle bit | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L284) |
| `GPIO_IFL_FLPRD0` | `BITS(0,7)` | filter sampling period for GPIO1 to GPIO7 | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L287) |
| `GPIO_IFL_FLPRD1` | `BITS(8,15)` | filter sampling period for GPIO8 to GPIO15 | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L288) |
| `GPIO_IFTP_IFTP0` | `BITS(0,1)` | pin 0 input filtering type bits | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L291) |
| `GPIO_IFTP_IFTP1` | `BITS(2,3)` | pin 1 input filtering type bits | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L292) |
| `GPIO_IFTP_IFTP2` | `BITS(4,5)` | pin 2 input filtering type bits | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L293) |
| `GPIO_IFTP_IFTP3` | `BITS(6,7)` | pin 3 input filtering type bits | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L294) |
| `GPIO_IFTP_IFTP4` | `BITS(8,9)` | pin 4 input filtering type bits | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L295) |
| `GPIO_IFTP_IFTP5` | `BITS(10,11)` | pin 5 input filtering type bits | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L296) |
| `GPIO_IFTP_IFTP6` | `BITS(12,13)` | pin 6 input filtering type bits | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L297) |
| `GPIO_IFTP_IFTP7` | `BITS(14,15)` | pin 7 input filtering type bits | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L298) |
| `GPIO_IFTP_IFTP8` | `BITS(16,17)` | pin 8 input filtering type bits | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L299) |
| `GPIO_IFTP_IFTP9` | `BITS(18,19)` | pin 9 input filtering type bits | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L300) |
| `GPIO_IFTP_IFTP10` | `BITS(20,21)` | pin 10 input filtering type bits | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L301) |
| `GPIO_IFTP_IFTP11` | `BITS(22,23)` | pin 11 input filtering type bits | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L302) |
| `GPIO_IFTP_IFTP12` | `BITS(24,25)` | pin 12 input filtering type bits | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L303) |
| `GPIO_IFTP_IFTP13` | `BITS(26,27)` | pin 13 input filtering type bits | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L304) |
| `GPIO_IFTP_IFTP14` | `BITS(28,29)` | pin 14 input filtering type bits | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L305) |
| `GPIO_IFTP_IFTP15` | `BITS(30,31)` | pin 15 input filtering type bits | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L306) |
| `CTL_CLTR(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L312) |
| `GPIO_MODE_INPUT` | `CTL_CLTR(0)` | input mode | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L313) |
| `GPIO_MODE_OUTPUT` | `CTL_CLTR(1)` | output mode | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L314) |
| `GPIO_MODE_AF` | `CTL_CLTR(2)` | alternate function mode | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L315) |
| `GPIO_MODE_ANALOG` | `CTL_CLTR(3)` | analog mode | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L316) |
| `PUD_PUPD(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L319) |
| `GPIO_PUPD_NONE` | `PUD_PUPD(0)` | floating mode, no pull-up and pull-down resistors | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L320) |
| `GPIO_PUPD_PULLUP` | `PUD_PUPD(1)` | with pull-up resistor | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L321) |
| `GPIO_PUPD_PULLDOWN` | `PUD_PUPD(2)` | with pull-down resistor | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L322) |
| `GPIO_PIN_0` | `BIT(0)` | GPIO pin 0 | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L325) |
| `GPIO_PIN_1` | `BIT(1)` | GPIO pin 1 | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L326) |
| `GPIO_PIN_2` | `BIT(2)` | GPIO pin 2 | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L327) |
| `GPIO_PIN_3` | `BIT(3)` | GPIO pin 3 | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L328) |
| `GPIO_PIN_4` | `BIT(4)` | GPIO pin 4 | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L329) |
| `GPIO_PIN_5` | `BIT(5)` | GPIO pin 5 | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L330) |
| `GPIO_PIN_6` | `BIT(6)` | GPIO pin 6 | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L331) |
| `GPIO_PIN_7` | `BIT(7)` | GPIO pin 7 | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L332) |
| `GPIO_PIN_8` | `BIT(8)` | GPIO pin 8 | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L333) |
| `GPIO_PIN_9` | `BIT(9)` | GPIO pin 9 | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L334) |
| `GPIO_PIN_10` | `BIT(10)` | GPIO pin 10 | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L335) |
| `GPIO_PIN_11` | `BIT(11)` | GPIO pin 11 | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L336) |
| `GPIO_PIN_12` | `BIT(12)` | GPIO pin 12 | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L337) |
| `GPIO_PIN_13` | `BIT(13)` | GPIO pin 13 | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L338) |
| `GPIO_PIN_14` | `BIT(14)` | GPIO pin 14 | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L339) |
| `GPIO_PIN_15` | `BIT(15)` | GPIO pin 15 | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L340) |
| `GPIO_PIN_ALL` | `BITS(0,15)` | GPIO pin all | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L341) |
| `GPIO_MODE_SET(n, mode)` | `((uint32_t)((uint32_t)(mode) << (2U * (n))))` | — | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L344) |
| `GPIO_MODE_MASK(n)` | `(0x3U << (2U * (n)))` | — | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L345) |
| `GPIO_PUPD_SET(n, pupd)` | `((uint32_t)((uint32_t)(pupd) << (2U * (n))))` | — | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L348) |
| `GPIO_PUPD_MASK(n)` | `(0x3U << (2U * (n)))` | — | \[349\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L349) |
| `GPIO_OSPEED_SET(n, speed)` | `((uint32_t)((uint32_t)(speed) << (2U * (n))))` | — | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L352) |
| `GPIO_OSPEED_MASK(n)` | `(0x3U << (2U * (n)))` | — | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L353) |
| `GPIO_OTYPE_PP` | `((uint8_t)(0x00U))` | push pull mode | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L356) |
| `GPIO_OTYPE_OD` | `((uint8_t)(0x01U))` | open drain mode | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L357) |
| `OSPD_OSPD0(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L360) |
| `GPIO_OSPEED_12MHZ` | `OSPD_OSPD0(0)` | output max speed 12MHz | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L361) |
| `GPIO_OSPEED_60MHZ` | `OSPD_OSPD0(1)` | output max speed 60MHz | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L362) |
| `GPIO_OSPEED_85MHZ` | `OSPD_OSPD0(2)` | output max speed 85MHz | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L363) |
| `GPIO_OSPEED_100_220MHZ` | `OSPD_OSPD0(3)` | output max speed 100/220MHz | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L364) |
| `GPIO_IFTYPE_SET(n, type)` | `((uint32_t)((uint32_t)(type) << (2U * (n))))` | — | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L367) |
| `GPIO_IFTYPE_MASK(n)` | `(0x3U << (2U * (n)))` | — | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L368) |
| `IFL_FLPRD0(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0))` | — | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L371) |
| `GPIO_ISPERIOD(vle)` | `IFL_FLPRD0(vle)` | input filter sample period | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L372) |
| `IFTYPE_IFTP0(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L375) |
| `GPIO_IFTYPE_SYNC` | `IFTYPE_IFTP0(0)` | input filter type synchronization | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L376) |
| `GPIO_IFTYPE_3_SAMPLE` | `IFTYPE_IFTP0(1)` | input filter type filter 3 samples | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L377) |
| `GPIO_IFTYPE_6_SAMPLE` | `IFTYPE_IFTP0(2)` | input filter type filter 6 samples | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L378) |
| `GPIO_IFTYPE_ASYNC` | `IFTYPE_IFTP0(3)` | input filter type asynchronous | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L379) |
| `GPIO_AFR_SET(n, af)` | `((uint32_t)((uint32_t)(af) << (4U * (n))))` | — | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L382) |
| `GPIO_AFR_MASK(n)` | `(0xFU << (4U * (n)))` | — | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L383) |
| `AF(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0))` | — | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L386) |
| `GPIO_AF_0` | `AF(0)` | alternate function 0 selected | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L387) |
| `GPIO_AF_1` | `AF(1)` | alternate function 1 selected | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L388) |
| `GPIO_AF_2` | `AF(2)` | alternate function 2 selected | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L389) |
| `GPIO_AF_3` | `AF(3)` | alternate function 3 selected | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L390) |
| `GPIO_AF_4` | `AF(4)` | alternate function 4 selected | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L391) |
| `GPIO_AF_5` | `AF(5)` | alternate function 5 selected | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L392) |
| `GPIO_AF_6` | `AF(6)` | alternate function 6 selected | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L393) |
| `GPIO_AF_7` | `AF(7)` | alternate function 7 selected | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L394) |
| `GPIO_AF_8` | `AF(8)` | alternate function 8 selected | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L395) |
| `GPIO_AF_9` | `AF(9)` | alternate function 9 selected | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L396) |
| `GPIO_AF_10` | `AF(10)` | alternate function 10 selected | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L397) |
| `GPIO_AF_11` | `AF(11)` | alternate function 11 selected | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L398) |
| `GPIO_AF_12` | `AF(12)` | alternate function 12 selected | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L399) |
| `GPIO_AF_13` | `AF(13)` | alternate function 13 selected | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L400) |
| `GPIO_AF_14` | `AF(14)` | alternate function 14 selected | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L401) |
| `GPIO_AF_15` | `AF(15)` | alternate function 15 selected | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_gpio.h#L402) |

## 类型定义

共 1 个 typedef 声明。

### 309 行

```c
typedef FlagStatus bit_status;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
