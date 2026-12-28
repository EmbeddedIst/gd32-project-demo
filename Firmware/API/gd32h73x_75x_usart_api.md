# GD32H73X 75X USART API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_usart.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h)。
- 实现文件：[gd32h73x_75x_usart.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c)。

## 函数 API

提取到 79 个顶层函数声明/内联函数。

### `usart_deinit`

```c
void usart_deinit(uint32_t usart_periph);
```

**说明：** reset USART (API_ID(0x0001U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:504](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L504)；[gd32h73x_75x_usart.c:56](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L56)。

### `usart_baudrate_set`

```c
void usart_baudrate_set(uint32_t usart_periph, uint32_t baudval);
```

**说明：** configure USART baud rate value (API_ID(0x0002U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `baudval` \\[in\\]: baud rate value
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:506](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L506)；[gd32h73x_75x_usart.c:111](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L111)。

### `usart_parity_config`

```c
void usart_parity_config(uint32_t usart_periph, uint32_t paritycfg);
```

**说明：** configure USART parity (API_ID(0x0003U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `paritycfg` \\[in\\]: USART parity configure only one parameter can be selected which is shown as below:
  - 取值/补充：USART_PM_NONE: no parity
  - 取值/补充：USART_PM_ODD: odd parity
  - 取值/补充：USART_PM_EVEN: even parity
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:508](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L508)；[gd32h73x_75x_usart.c:185](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L185)。

### `usart_word_length_set`

```c
void usart_word_length_set(uint32_t usart_periph, uint32_t wlen);
```

**说明：** configure USART word length (API_ID(0x0004U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `wlen` \\[in\\]: USART word length configure only one parameter can be selected which is shown as below:
  - 取值/补充：USART_WL_8BIT : 8 bits
  - 取值/补充：USART_WL_9BIT : 9 bits
  - 取值/补充：USART_WL_7BIT : 7 bits
  - 取值/补充：USART_WL_10BIT: 10 bits
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:510](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L510)；[gd32h73x_75x_usart.c:207](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L207)。

### `usart_stop_bit_set`

```c
void usart_stop_bit_set(uint32_t usart_periph, uint32_t stblen);
```

**说明：** configure USART stop bit length (API_ID(0x0005U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `stblen` \\[in\\]: USART stop bit configure only one parameter can be selected which is shown as below:
  - 取值/补充：USART_STB_1BIT: 1 bit
  - 取值/补充：USART_STB_0_5BIT: 0.5bit
  - 取值/补充：USART_STB_2BIT: 2 bits
  - 取值/补充：USART_STB_1_5BIT: 1.5bit
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:512](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L512)；[gd32h73x_75x_usart.c:229](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L229)。

### `usart_enable`

```c
void usart_enable(uint32_t usart_periph);
```

**说明：** enable USART (API_ID(0x0006U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:514](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L514)；[gd32h73x_75x_usart.c:244](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L244)。

### `usart_disable`

```c
void usart_disable(uint32_t usart_periph);
```

**说明：** disable USART (API_ID(0x0007U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:516](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L516)；[gd32h73x_75x_usart.c:255](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L255)。

### `usart_transmit_config`

```c
void usart_transmit_config(uint32_t usart_periph, uint32_t txconfig);
```

**说明：** configure USART transmitter (API_ID(0x0008U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `txconfig` \\[in\\]: enable or disable USART transmitter only one parameter can be selected which is shown as below:
  - 取值/补充：USART_TRANSMIT_ENABLE: enable USART transmission
  - 取值/补充：USART_TRANSMIT_DISABLE: enable USART transmission
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:518](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L518)；[gd32h73x_75x_usart.c:270](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L270)。

### `usart_receive_config`

```c
void usart_receive_config(uint32_t usart_periph, uint32_t rxconfig);
```

**说明：** configure USART receiver (API_ID(0x0009U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `rxconfig` \\[in\\]: enable or disable USART receiver only one parameter can be selected which is shown as below:
  - 取值/补充：USART_RECEIVE_ENABLE: enable USART reception
  - 取值/补充：USART_RECEIVE_DISABLE: disable USART reception
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:520](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L520)；[gd32h73x_75x_usart.c:287](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L287)。

### `usart_data_first_config`

```c
void usart_data_first_config(uint32_t usart_periph, uint32_t msbf);
```

**说明：** data is transmitted/received with the LSB/MSB first (API_ID(0x000AU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `msbf` \\[in\\]: LSB/MSB only one parameter can be selected which is shown as below:
  - 取值/补充：USART_MSBF_LSB: LSB first
  - 取值/补充：USART_MSBF_MSB: MSB first
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:524](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L524)；[gd32h73x_75x_usart.c:304](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L304)。

### `usart_invert_config`

```c
void usart_invert_config(uint32_t usart_periph, usart_invert_enum invertpara);
```

**说明：** USART inverted configure (API_ID(0x000BU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `invertpara` \\[in\\]: refer to usart_invert_enum only one parameter can be selected which is shown as below:
  - 取值/补充：USART_DINV_ENABLE: data bit level inversion
  - 取值/补充：USART_DINV_DISABLE: data bit level not inversion
  - 取值/补充：USART_TXPIN_ENABLE: TX pin level inversion
  - 取值/补充：USART_TXPIN_DISABLE: TX pin level not inversion
  - 取值/补充：USART_RXPIN_ENABLE: RX pin level inversion
  - 取值/补充：USART_RXPIN_DISABLE: RX pin level not inversion
  - 取值/补充：USART_SWAP_ENABLE: swap TX/RX pins
  - 取值/补充：USART_SWAP_DISABLE: not swap TX/RX pins
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:526](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L526)；[gd32h73x_75x_usart.c:328](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L328)。

### `usart_overrun_enable`

```c
void usart_overrun_enable(uint32_t usart_periph);
```

**说明：** enable the USART overrun function (API_ID(0x000CU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:528](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L528)；[gd32h73x_75x_usart.c:368](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L368)。

### `usart_overrun_disable`

```c
void usart_overrun_disable(uint32_t usart_periph);
```

**说明：** disable the USART overrun function (API_ID(0x000DU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:530](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L530)；[gd32h73x_75x_usart.c:381](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L381)。

### `usart_oversample_config`

```c
void usart_oversample_config(uint32_t usart_periph, uint32_t oversamp);
```

**说明：** configure the USART oversample mode (API_ID(0x000EU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `oversamp` \\[in\\]: oversample value only one parameter can be selected which is shown as below:
  - 取值/补充：USART_OVSMOD_8: oversampling by 8
  - 取值/补充：USART_OVSMOD_16: oversampling by 16
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:532](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L532)；[gd32h73x_75x_usart.c:398](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L398)。

### `usart_sample_bit_config`

```c
void usart_sample_bit_config(uint32_t usart_periph, uint32_t osb);
```

**说明：** configure the sample bit method (API_ID(0x000FU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `osb` \\[in\\]: sample bit only one parameter can be selected which is shown as below:
  - 取值/补充：USART_OSB_1BIT: 1 bit
  - 取值/补充：USART_OSB_3BIT: 3 bits
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:534](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L534)；[gd32h73x_75x_usart.c:417](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L417)。

### `usart_receiver_timeout_enable`

```c
void usart_receiver_timeout_enable(uint32_t usart_periph);
```

**说明：** enable receiver timeout (API_ID(0x0010U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:536](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L536)；[gd32h73x_75x_usart.c:432](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L432)。

### `usart_receiver_timeout_disable`

```c
void usart_receiver_timeout_disable(uint32_t usart_periph);
```

**说明：** disable receiver timeout (API_ID(0x0011U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:538](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L538)；[gd32h73x_75x_usart.c:443](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L443)。

### `usart_receiver_timeout_threshold_config`

```c
void usart_receiver_timeout_threshold_config(uint32_t usart_periph, uint32_t rtimeout);
```

**说明：** configure receiver timeout threshold (API_ID(0x0012U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `rtimeout` \\[in\\]: 0x00000000-0x00FFFFFF, receiver timeout value in terms of number of baud clocks
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:540](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L540)；[gd32h73x_75x_usart.c:455](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L455)。

### `usart_data_transmit`

```c
void usart_data_transmit(uint32_t usart_periph, uint16_t data);
```

**说明：** USART transmit data function (API_ID(0x0013U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `data` \\[in\\]: data of transmission
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:542](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L542)；[gd32h73x_75x_usart.c:468](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L468)。

### `usart_data_receive`

```c
uint16_t usart_data_receive(uint32_t usart_periph);
```

**说明：** USART receive data function (API_ID(0x0014U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- data of received

定义位置：[gd32h73x_75x_usart.h:544](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L544)；[gd32h73x_75x_usart.c:479](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L479)。

### `usart_command_enable`

```c
void usart_command_enable(uint32_t usart_periph, uint32_t cmdtype);
```

**说明：** enable USART command (API_ID(0x0015U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `cmdtype` \\[in\\]: command type only one parameter can be selected which is shown as below:
  - 取值/补充：USART_CMD_SBKCMD: send break command
  - 取值/补充：USART_CMD_MMCMD: mute mode command
  - 取值/补充：USART_CMD_RXFCMD: receive data flush command
  - 取值/补充：USART_CMD_TXFCMD: transmit data flush request
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:546](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L546)；[gd32h73x_75x_usart.c:496](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L496)。

### `usart_address_0_match_mode_enable`

```c
void usart_address_0_match_mode_enable(uint32_t usart_periph);
```

**说明：** enable address 0 match mode (API_ID(0x0016U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:550](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L550)；[gd32h73x_75x_usart.c:507](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L507)。

### `usart_address_0_match_mode_disable`

```c
void usart_address_0_match_mode_disable(uint32_t usart_periph);
```

**说明：** disable address 0 match mode (API_ID(0x0017U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:552](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L552)；[gd32h73x_75x_usart.c:521](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L521)。

### `usart_address_1_match_mode_enable`

```c
void usart_address_1_match_mode_enable(uint32_t usart_periph);
```

**说明：** enable address 1 match mode (API_ID(0x0018U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:554](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L554)；[gd32h73x_75x_usart.c:535](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L535)。

### `usart_address_1_match_mode_disable`

```c
void usart_address_1_match_mode_disable(uint32_t usart_periph);
```

**说明：** disable address 1 match mode (API_ID(0x0019U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:556](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L556)；[gd32h73x_75x_usart.c:549](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L549)。

### `usart_address_0_config`

```c
void usart_address_0_config(uint32_t usart_periph, uint8_t addr);
```

**说明：** configure address 0 of the USART (API_ID(0x001AU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `addr` \\[in\\]: 0x00-0xFF, address of USART terminal
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:558](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L558)；[gd32h73x_75x_usart.c:564](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L564)。

### `usart_address_1_config`

```c
void usart_address_1_config(uint32_t usart_periph, uint8_t addr);
```

**说明：** configure address 1 of the USART (API_ID(0x001BU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `addr` \\[in\\]: 0x00-0xFF, address of USART terminal
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:560](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L560)；[gd32h73x_75x_usart.c:580](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L580)。

### `usart_address_0_detection_mode_config`

```c
void usart_address_0_detection_mode_config(uint32_t usart_periph, uint32_t addmod);
```

**说明：** configure address 0 detection mode (API_ID(0x001CU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `addmod` \\[in\\]: address detection mode only one parameter can be selected which is shown as below:
  - 取值/补充：USART_ADDM0_4BIT: 4 bits
  - 取值/补充：USART_ADDM0_FULLBIT: full bits
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:562](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L562)；[gd32h73x_75x_usart.c:599](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L599)。

### `usart_address_1_detection_mode_config`

```c
void usart_address_1_detection_mode_config(uint32_t usart_periph, uint32_t addmod);
```

**说明：** configure address 1 detection mode (API_ID(0x001DU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `addmod` \\[in\\]: address detection mode only one parameter can be selected which is shown as below:
  - 取值/补充：USART_ADDM1_4BIT: 4 bits
  - 取值/补充：USART_ADDM1_FULLBIT: full bits
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:564](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L564)；[gd32h73x_75x_usart.c:618](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L618)。

### `usart_mute_mode_enable`

```c
void usart_mute_mode_enable(uint32_t usart_periph);
```

**说明：** enable mute mode (API_ID(0x001EU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:566](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L566)；[gd32h73x_75x_usart.c:633](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L633)。

### `usart_mute_mode_disable`

```c
void usart_mute_mode_disable(uint32_t usart_periph);
```

**说明：** disable mute mode (API_ID(0x001FU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:568](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L568)；[gd32h73x_75x_usart.c:644](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L644)。

### `usart_mute_mode_wakeup_config`

```c
void usart_mute_mode_wakeup_config(uint32_t usart_periph, uint32_t wmethod);
```

**说明：** configure wakeup method in mute mode (API_ID(0x0020U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `wmethod` \\[in\\]: two methods be used to enter or exit the mute mode only one parameter can be selected which is shown as below:
  - 取值/补充：USART_WM_IDLE: idle line
  - 取值/补充：USART_WM_ADDR: address mark
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:570](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L570)；[gd32h73x_75x_usart.c:659](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L659)。

### `usart_lin_mode_enable`

```c
void usart_lin_mode_enable(uint32_t usart_periph);
```

**说明：** enable LIN mode (API_ID(0x0021U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:574](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L574)；[gd32h73x_75x_usart.c:674](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L674)。

### `usart_lin_mode_disable`

```c
void usart_lin_mode_disable(uint32_t usart_periph);
```

**说明：** disable LIN mode (API_ID(0x0022U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:576](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L576)；[gd32h73x_75x_usart.c:688](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L688)。

### `usart_lin_break_detection_length_config`

```c
void usart_lin_break_detection_length_config(uint32_t usart_periph, uint32_t lblen);
```

**说明：** LIN break detection length (API_ID(0x0023U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `lblen` \\[in\\]: LIN break detection length only one parameter can be selected which is shown as below:
  - 取值/补充：USART_LBLEN_10B: 10 bits break detection
  - 取值/补充：USART_LBLEN_11B: 11 bits break detection
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:578](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L578)；[gd32h73x_75x_usart.c:706](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L706)。

### `usart_halfduplex_enable`

```c
void usart_halfduplex_enable(uint32_t usart_periph);
```

**说明：** enable half-duplex mode (API_ID(0x0024U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:582](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L582)；[gd32h73x_75x_usart.c:721](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L721)。

### `usart_halfduplex_disable`

```c
void usart_halfduplex_disable(uint32_t usart_periph);
```

**说明：** disable half-duplex mode (API_ID(0x0025U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:584](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L584)；[gd32h73x_75x_usart.c:735](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L735)。

### `usart_clock_enable`

```c
void usart_clock_enable(uint32_t usart_periph);
```

**说明：** enable clock (API_ID(0x0026U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:588](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L588)；[gd32h73x_75x_usart.c:749](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L749)。

### `usart_clock_disable`

```c
void usart_clock_disable(uint32_t usart_periph);
```

**说明：** disable clock (API_ID(0x0027U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:590](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L590)；[gd32h73x_75x_usart.c:763](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L763)。

### `usart_synchronous_clock_config`

```c
void usart_synchronous_clock_config(uint32_t usart_periph, uint32_t clen, uint32_t cph, uint32_t cpl);
```

**说明：** configure USART synchronous mode parameters (API_ID(0x0028U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `clen` \\[in\\]: last bit clock pulse only one parameter can be selected which is shown as below:
  - 取值/补充：USART_CLEN_NONE: clock pulse of the last data bit (MSB) is not output to the CK pin
  - 取值/补充：USART_CLEN_EN: clock pulse of the last data bit (MSB) is output to the CK pin
- `cph` \\[in\\]: clock phase only one parameter can be selected which is shown as below:
  - 取值/补充：USART_CPH_1CK: first clock transition is the first data capture edge
  - 取值/补充：USART_CPH_2CK: second clock transition is the first data capture edge
- `cpl` \\[in\\]: clock polarity only one parameter can be selected which is shown as below:
  - 取值/补充：USART_CPL_LOW: steady low value on CK pin
  - 取值/补充：USART_CPL_HIGH: steady high value on CK pin
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:592](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L592)；[gd32h73x_75x_usart.c:789](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L789)。

### `usart_guard_time_config`

```c
void usart_guard_time_config(uint32_t usart_periph, uint32_t guat);
```

**说明：** configure guard time value in smartcard mode (API_ID(0x0029U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `guat` \\[in\\]: 0x00-0xFF
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:596](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L596)；[gd32h73x_75x_usart.c:808](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L808)。

### `usart_smartcard_mode_enable`

```c
void usart_smartcard_mode_enable(uint32_t usart_periph);
```

**说明：** enable smartcard mode (API_ID(0x002AU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:598](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L598)；[gd32h73x_75x_usart.c:823](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L823)。

### `usart_smartcard_mode_disable`

```c
void usart_smartcard_mode_disable(uint32_t usart_periph);
```

**说明：** disable smartcard mode (API_ID(0x002BU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:600](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L600)；[gd32h73x_75x_usart.c:837](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L837)。

### `usart_smartcard_mode_nack_enable`

```c
void usart_smartcard_mode_nack_enable(uint32_t usart_periph);
```

**说明：** enable NACK in smartcard mode (API_ID(0x002CU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:602](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L602)；[gd32h73x_75x_usart.c:851](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L851)。

### `usart_smartcard_mode_nack_disable`

```c
void usart_smartcard_mode_nack_disable(uint32_t usart_periph);
```

**说明：** disable NACK in smartcard mode (API_ID(0x002DU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:604](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L604)；[gd32h73x_75x_usart.c:865](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L865)。

### `usart_smartcard_mode_early_nack_enable`

```c
void usart_smartcard_mode_early_nack_enable(uint32_t usart_periph);
```

**说明：** enable early NACK in smartcard mode (API_ID(0x002EU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:606](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L606)；[gd32h73x_75x_usart.c:879](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L879)。

### `usart_smartcard_mode_early_nack_disable`

```c
void usart_smartcard_mode_early_nack_disable(uint32_t usart_periph);
```

**说明：** disable early NACK in smartcard mode (API_ID(0x002FU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:608](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L608)；[gd32h73x_75x_usart.c:890](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L890)。

### `usart_smartcard_autoretry_config`

```c
void usart_smartcard_autoretry_config(uint32_t usart_periph, uint32_t scrtnum);
```

**说明：** configure smartcard auto-retry number (API_ID(0x0030U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `scrtnum` \\[in\\]: 0x00000000-0x00000007, smartcard auto-retry number
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:610](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L610)；[gd32h73x_75x_usart.c:902](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L902)。

### `usart_block_length_config`

```c
void usart_block_length_config(uint32_t usart_periph, uint32_t bl);
```

**说明：** configure block length (API_ID(0x0031U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `bl` \\[in\\]: 0x00000000-0x000000FF
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:612](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L612)；[gd32h73x_75x_usart.c:918](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L918)。

### `usart_irda_mode_enable`

```c
void usart_irda_mode_enable(uint32_t usart_periph);
```

**说明：** enable IrDA mode (API_ID(0x0032U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:616](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L616)；[gd32h73x_75x_usart.c:930](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L930)。

### `usart_irda_mode_disable`

```c
void usart_irda_mode_disable(uint32_t usart_periph);
```

**说明：** disable IrDA mode (API_ID(0x0033U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:618](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L618)；[gd32h73x_75x_usart.c:944](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L944)。

### `usart_prescaler_config`

```c
void usart_prescaler_config(uint32_t usart_periph, uint32_t psc);
```

**说明：** configure the peripheral clock prescaler in USART IrDA low-power or SmartCard mode (API_ID(0x0034U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `psc` \\[in\\]: 0x00000000-0x000000FF
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:620](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L620)；[gd32h73x_75x_usart.c:959](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L959)。

### `usart_irda_lowpower_config`

```c
void usart_irda_lowpower_config(uint32_t usart_periph, uint32_t irlp);
```

**说明：** configure IrDA low-power (API_ID(0x0035U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `irlp` \\[in\\]: IrDA low-power or normal only one parameter can be selected which is shown as below:
  - 取值/补充：USART_IRLP_LOW:    low-power
  - 取值/补充：USART_IRLP_NORMAL: normal
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:622](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L622)；[gd32h73x_75x_usart.c:978](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L978)。

### `usart_hardware_flow_rts_config`

```c
void usart_hardware_flow_rts_config(uint32_t usart_periph, uint32_t rtsconfig);
```

**说明：** configure hardware flow control RTS (API_ID(0x0036U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `rtsconfig` \\[in\\]: enable or disable RTS only one parameter can be selected which is shown as below:
  - 取值/补充：USART_RTS_ENABLE:  enable RTS
  - 取值/补充：USART_RTS_DISABLE: disable RTS
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:626](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L626)；[gd32h73x_75x_usart.c:997](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L997)。

### `usart_hardware_flow_cts_config`

```c
void usart_hardware_flow_cts_config(uint32_t usart_periph, uint32_t ctsconfig);
```

**说明：** configure hardware flow control CTS (API_ID(0x0037U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `ctsconfig` \\[in\\]: enable or disable CTS only one parameter can be selected which is shown as below:
  - 取值/补充：USART_CTS_ENABLE:  enable CTS
  - 取值/补充：USART_CTS_DISABLE: disable CTS
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:628](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L628)；[gd32h73x_75x_usart.c:1016](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1016)。

### `usart_hardware_flow_coherence_config`

```c
void usart_hardware_flow_coherence_config(uint32_t usart_periph, uint32_t hcm);
```

**说明：** configure hardware flow control coherence mode (API_ID(0x0038U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `hcm` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：USART_HCM_NONE: nRTS signal equals to the rxne status register
  - 取值/补充：USART_HCM_EN:   nRTS signal is set when the last data bit has been sampled
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:632](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L632)；[gd32h73x_75x_usart.c:1035](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1035)。

### `usart_rs485_driver_enable`

```c
void usart_rs485_driver_enable(uint32_t usart_periph);
```

**说明：** enable RS485 driver (API_ID(0x0039U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:635](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L635)；[gd32h73x_75x_usart.c:1047](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1047)。

### `usart_rs485_driver_disable`

```c
void usart_rs485_driver_disable(uint32_t usart_periph);
```

**说明：** disable RS485 driver (API_ID(0x003AU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:637](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L637)；[gd32h73x_75x_usart.c:1061](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1061)。

### `usart_driver_assertime_config`

```c
void usart_driver_assertime_config(uint32_t usart_periph, uint32_t deatime);
```

**说明：** configure driver enable assertion time (API_ID(0x003BU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `deatime` \\[in\\]: 0x00000000-0x0000001F
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:639](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L639)；[gd32h73x_75x_usart.c:1076](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1076)。

### `usart_driver_deassertime_config`

```c
void usart_driver_deassertime_config(uint32_t usart_periph, uint32_t dedtime);
```

**说明：** configure driver enable de-assertion time (API_ID(0x003CU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `dedtime` \\[in\\]: 0x00000000-0x0000001F
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:641](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L641)；[gd32h73x_75x_usart.c:1092](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1092)。

### `usart_depolarity_config`

```c
void usart_depolarity_config(uint32_t usart_periph, uint32_t dep);
```

**说明：** configure driver enable polarity mode (API_ID(0x003DU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `dep` \\[in\\]: DE signal only one parameter can be selected which is shown as below:
  - 取值/补充：USART_DEP_HIGH: DE signal is active high
  - 取值/补充：USART_DEP_LOW: DE signal is active low
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:643](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L643)；[gd32h73x_75x_usart.c:1111](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1111)。

### `usart_dma_receive_config`

```c
void usart_dma_receive_config(uint32_t usart_periph, uint32_t dmacmd);
```

**说明：** configure USART DMA reception (API_ID(0x003EU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `dmacmd` \\[in\\]: enable or disable DMA for reception only one parameter can be selected which is shown as below:
  - 取值/补充：USART_RECEIVE_DMA_ENABLE: USART enable DMA for reception
  - 取值/补充：USART_RECEIVE_DMA_DISABLE: USART disable DMA for reception
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:647](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L647)；[gd32h73x_75x_usart.c:1130](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1130)。

### `usart_dma_transmit_config`

```c
void usart_dma_transmit_config(uint32_t usart_periph, uint32_t dmacmd);
```

**说明：** configure USART DMA transmission (API_ID(0x003FU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `dmacmd` \\[in\\]: enable or disable DMA for transmission only one parameter can be selected which is shown as below:
  - 取值/补充：USART_TRANSMIT_DMA_ENABLE: USART enable DMA for transmission
  - 取值/补充：USART_TRANSMIT_DMA_DISABLE: USART disable DMA for transmission
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:649](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L649)；[gd32h73x_75x_usart.c:1150](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1150)。

### `usart_reception_error_dma_disable`

```c
void usart_reception_error_dma_disable(uint32_t usart_periph);
```

**说明：** disable DMA on reception error (API_ID(0x0040U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:651](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L651)；[gd32h73x_75x_usart.c:1166](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1166)。

### `usart_reception_error_dma_enable`

```c
void usart_reception_error_dma_enable(uint32_t usart_periph);
```

**说明：** enable DMA on reception error (API_ID(0x0041U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:653](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L653)；[gd32h73x_75x_usart.c:1180](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1180)。

### `usart_wakeup_enable`

```c
void usart_wakeup_enable(uint32_t usart_periph);
```

**说明：** enable USART to wakeup the mcu from deep-sleep mode (API_ID(0x0042U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:656](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L656)；[gd32h73x_75x_usart.c:1194](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1194)。

### `usart_wakeup_disable`

```c
void usart_wakeup_disable(uint32_t usart_periph);
```

**说明：** disable USART to wakeup the mcu from deep-sleep mode (API_ID(0x0043U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:658](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L658)；[gd32h73x_75x_usart.c:1205](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1205)。

### `usart_wakeup_mode_config`

```c
void usart_wakeup_mode_config(uint32_t usart_periph, uint32_t wum);
```

**说明：** configure the USART wakeup mode from deep-sleep mode (API_ID(0x0044U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5)
- `wum` \\[in\\]: wakeup mode only one parameter can be selected which is shown as below:
  - 取值/补充：USART_WUM_ADDR: WUF active on address match
  - 取值/补充：USART_WUM_STARTB: WUF active on start bit
  - 取值/补充：USART_WUM_RBNE: WUF active on RBNE
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:660](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L660)；[gd32h73x_75x_usart.c:1221](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1221)。

### `usart_fifo_enable`

```c
void usart_fifo_enable(uint32_t usart_periph);
```

**说明：** enable FIFO (API_ID(0x0045U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:664](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L664)；[gd32h73x_75x_usart.c:1236](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1236)。

### `usart_fifo_disable`

```c
void usart_fifo_disable(uint32_t usart_periph);
```

**说明：** disable FIFO (API_ID(0x0046U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:666](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L666)；[gd32h73x_75x_usart.c:1250](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1250)。

### `usart_transmit_fifo_threshold_config`

```c
void usart_transmit_fifo_threshold_config(uint32_t usart_periph, uint32_t txthreshold);
```

**说明：** configure transmit FIFO threshold (API_ID(0x0047U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `txthreshold` \\[in\\]: transmit FIFO threshold only one parameter can be selected which is shown as below:
  - 取值/补充：USART_TFTCFG_THRESHOLD_1_8: transmit FIFO reaches 1/8 of its depth
  - 取值/补充：USART_TFTCFG_THRESHOLD_1_4: transmit FIFO reaches 1/4 of its depth
  - 取值/补充：USART_TFTCFG_THRESHOLD_1_2: transmit FIFO reaches 1/2 of its depth
  - 取值/补充：USART_TFTCFG_THRESHOLD_3_4: transmit FIFO reaches 3/4 of its depth
  - 取值/补充：USART_TFTCFG_THRESHOLD_7_8: transmit FIFO reaches 7/8 of its depth
  - 取值/补充：USART_TFTCFG_THRESHOLD_EMPTY: transmit FIFO becomes empty
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:668](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L668)；[gd32h73x_75x_usart.c:1272](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1272)。

### `usart_receive_fifo_threshold_config`

```c
void usart_receive_fifo_threshold_config(uint32_t usart_periph, uint32_t rxthreshold);
```

**说明：** configure receive FIFO threshold (API_ID(0x0048U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `rxthreshold` \\[in\\]: receive FIFO threshold only one parameter can be selected which is shown as below:
  - 取值/补充：USART_RFTCFG_THRESHOLD_1_8: receive FIFO reaches 1/8 of its depth
  - 取值/补充：USART_RFTCFG_THRESHOLD_1_4: receive FIFO reaches 1/4 of its depth
  - 取值/补充：USART_RFTCFG_THRESHOLD_1_2: receive FIFO reaches 1/2 of its depth
  - 取值/补充：USART_RFTCFG_THRESHOLD_3_4: receive FIFO reaches 3/4 of its depth
  - 取值/补充：USART_RFTCFG_THRESHOLD_7_8: receive FIFO reaches 7/8 of its depth
  - 取值/补充：USART_RFTCFG_THRESHOLD_FULL: receive FIFO becomes full
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:670](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L670)；[gd32h73x_75x_usart.c:1292](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1292)。

### `usart_receive_fifo_counter_number`

```c
uint8_t usart_receive_fifo_counter_number(uint32_t usart_periph);
```

**说明：** read receive FIFO counter number (API_ID(0x0049U))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
**返回值：**
- uint8_t: receive FIFO counter number

定义位置：[gd32h73x_75x_usart.h:672](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L672)；[gd32h73x_75x_usart.c:1304](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1304)。

### `usart_flag_get`

```c
FlagStatus usart_flag_get(uint32_t usart_periph, usart_flag_enum flag);
```

**说明：** get flag in STAT/CHC/FCS register (API_ID(0x004AU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `flag` \\[in\\]: flag type only one parameter can be selected which is shown as below:
  - 取值/补充：USART_FLAG_PERR: parity error flag
  - 取值/补充：USART_FLAG_FERR: frame error flag
  - 取值/补充：USART_FLAG_NERR: noise error flag
  - 取值/补充：USART_FLAG_ORERR: overrun error
  - 取值/补充：USART_FLAG_IDLE: idle line detected flag
  - 取值/补充：USART_FLAG_RFNE: receive FIFO not empty(when FIFO is enabled)
  - 取值/补充：USART_FLAG_RBNE: read data buffer not empty(when FIFO is disabled)
  - 取值/补充：USART_FLAG_TC: transmission completed
  - 取值/补充：USART_FLAG_TFNF: transmit FIFO not full(when FIFO is enabled)
  - 取值/补充：USART_FLAG_TBE: transmit data register empty(when FIFO is disabled)
  - 取值/补充：USART_FLAG_LBD: LIN break detected flag
  - 取值/补充：USART_FLAG_CTSF: CTS change flag
  - 取值/补充：USART_FLAG_CTS: CTS level
  - 取值/补充：USART_FLAG_RT: receiver timeout flag
  - 取值/补充：USART_FLAG_EB: end of block flag
  - 取值/补充：USART_FLAG_BSY: busy flag
  - 取值/补充：USART_FLAG_AM0: address 0 match flag
  - 取值/补充：USART_FLAG_AM1: address 1 match flag
  - 取值/补充：USART_FLAG_SB: send break flag
  - 取值/补充：USART_FLAG_RWU: receiver wakeup from mute mode.
  - 取值/补充：USART_FLAG_WU: wakeup from deep-sleep mode flag
  - 取值/补充：USART_FLAG_TEA: transmit enable acknowledge flag
  - 取值/补充：USART_FLAG_REA: receive enable acknowledge flag
  - 取值/补充：USART_FLAG_EPERR: early parity error flag
  - 取值/补充：USART_FLAG_RFE: receive FIFO empty flag
  - 取值/补充：USART_FLAG_RFF: receive FIFO full flag
  - 取值/补充：USART_FLAG_TFT: transmit FIFO threshold flag
  - 取值/补充：USART_FLAG_TFE: transmit FIFO empty flag
  - 取值/补充：USART_FLAG_TFF: transmit FIFO full flag
  - 取值/补充：USART_FLAG_RFT: receive FIFO threshold flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_usart.h:676](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L676)；[gd32h73x_75x_usart.c:1352](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1352)。

### `usart_flag_clear`

```c
void usart_flag_clear(uint32_t usart_periph, usart_flag_enum flag);
```

**说明：** clear USART status (API_ID(0x004BU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `flag` \\[in\\]: flag type only one parameter can be selected which is shown as below:
  - 取值/补充：USART_FLAG_PERR: parity error flag
  - 取值/补充：USART_FLAG_FERR: frame error flag
  - 取值/补充：USART_FLAG_NERR: noise detected flag
  - 取值/补充：USART_FLAG_ORERR: overrun error flag
  - 取值/补充：USART_FLAG_IDLE: idle line detected flag
  - 取值/补充：USART_FLAG_TC: transmission complete flag
  - 取值/补充：USART_FLAG_LBD: LIN break detected flag
  - 取值/补充：USART_FLAG_CTSF: CTS change flag
  - 取值/补充：USART_FLAG_RT: receiver timeout flag
  - 取值/补充：USART_FLAG_EB: end of block flag
  - 取值/补充：USART_FLAG_AM0: address 0 match flag
  - 取值/补充：USART_FLAG_AM1: address 1 match flag
  - 取值/补充：USART_FLAG_WU: wakeup from deep-sleep mode flag
  - 取值/补充：USART_FLAG_EPERR: early parity error flag
  - 取值/补充：USART_FLAG_TFE: transmit FIFO empty flag
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:678](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L678)；[gd32h73x_75x_usart.c:1386](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1386)。

### `usart_interrupt_enable`

```c
void usart_interrupt_enable(uint32_t usart_periph, usart_interrupt_enum interrupt);
```

**说明：** enable USART interrupt (API_ID(0x004CU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `interrupt` \\[in\\]: interrupt type only one parameter can be selected which is shown as below:
  - 取值/补充：USART_INT_IDLE: idle interrupt
  - 取值/补充：USART_INT_RFNE: receive FIFO not empty interrupt and overrun error interrupt(when FIFO is enabled)
  - 取值/补充：USART_INT_RBNE: read data buffer not empty interrupt and overrun error interrupt enable interrupt(when FIFO is disabled)
  - 取值/补充：USART_INT_TC: transmission complete interrupt
  - 取值/补充：USART_INT_TFNF: transmit FIFO not full interrupt(when FIFO is enabled)
  - 取值/补充：USART_INT_TBE: transmit data register empty interrupt(when FIFO is disabled)
  - 取值/补充：USART_INT_PERR: parity error interrupt
  - 取值/补充：USART_INT_AM0: address 0 match interrupt
  - 取值/补充：USART_INT_AM1: address 1 match interrupt
  - 取值/补充：USART_INT_RT: receiver timeout interrupt
  - 取值/补充：USART_INT_EB: end of block interrupt
  - 取值/补充：USART_INT_LBD: LIN break detection interrupt
  - 取值/补充：USART_INT_ERR: error interrupt enable in multibuffer communication
  - 取值/补充：USART_INT_CTS: CTS interrupt
  - 取值/补充：USART_INT_WU: wakeup from deep-sleep mode interrupt
  - 取值/补充：USART_INT_TFE: transmit FIFO empty interrupt
  - 取值/补充：USART_INT_TFT: transmit FIFO threshold interrupt
  - 取值/补充：USART_INT_RFT: receive FIFO threshold interrupt
  - 取值/补充：USART_INT_RFF: receive FIFO full interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:680](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L680)；[gd32h73x_75x_usart.c:1426](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1426)。

### `usart_interrupt_disable`

```c
void usart_interrupt_disable(uint32_t usart_periph, usart_interrupt_enum interrupt);
```

**说明：** disable USART interrupt (API_ID(0x004DU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `interrupt` \\[in\\]: interrupt type only one parameter can be selected which is shown as below:
  - 取值/补充：USART_INT_IDLE: idle interrupt
  - 取值/补充：USART_INT_RFNE: receive FIFO not empty interrupt and overrun error interrupt(when FIFO is enabled)
  - 取值/补充：USART_INT_RBNE: read data buffer not empty interrupt and overrun error interrupt enable interrupt(when FIFO is disabled)
  - 取值/补充：USART_INT_TC: transmission complete interrupt
  - 取值/补充：USART_INT_TFNF: transmit FIFO not full interrupt(when FIFO is enabled)
  - 取值/补充：USART_INT_TBE: transmit data register empty interrupt(when FIFO is disabled)
  - 取值/补充：USART_INT_PERR: parity error interrupt
  - 取值/补充：USART_INT_AM0: address 0 match interrupt
  - 取值/补充：USART_INT_AM1: address 1 match interrupt
  - 取值/补充：USART_INT_RT: receiver timeout interrupt
  - 取值/补充：USART_INT_EB: end of block interrupt
  - 取值/补充：USART_INT_LBD: LIN break detection interrupt
  - 取值/补充：USART_INT_ERR: error interrupt enable in multibuffer communication
  - 取值/补充：USART_INT_CTS: CTS interrupt
  - 取值/补充：USART_INT_WU: wakeup from deep-sleep mode interrupt
  - 取值/补充：USART_INT_TFE: transmit FIFO empty interrupt
  - 取值/补充：USART_INT_TFT: transmit FIFO threshold interrupt
  - 取值/补充：USART_INT_RFT: receive FIFO threshold interrupt
  - 取值/补充：USART_INT_RFF: receive FIFO full interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:682](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L682)；[gd32h73x_75x_usart.c:1458](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1458)。

### `usart_interrupt_flag_get`

```c
FlagStatus usart_interrupt_flag_get(uint32_t usart_periph, usart_interrupt_flag_enum int_flag);
```

**说明：** get USART interrupt and flag status (API_ID(0x004EU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `int_flag` \\[in\\]: interrupt and flag type, refer to usart_interrupt_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：USART_INT_FLAG_EB: end of block interrupt and flag
  - 取值/补充：USART_INT_FLAG_RT: receiver timeout interrupt and flag
  - 取值/补充：USART_INT_FLAG_AM0: address 0 match interrupt and flag
  - 取值/补充：USART_INT_FLAG_AM1: address 1 match interrupt and flag
  - 取值/补充：USART_INT_FLAG_PERR: parity error interrupt and flag
  - 取值/补充：USART_INT_FLAG_TBE: transmitter buffer empty interrupt and flag(when FIFO is disabled)
  - 取值/补充：USART_INT_FLAG_TFNF: transmit FIFO not full interrupt and flag(when FIFO is enabled)
  - 取值/补充：USART_INT_FLAG_TC: transmission complete interrupt and flag
  - 取值/补充：USART_INT_FLAG_RBNE: read data buffer not empty interrupt and flag(when FIFO is disabled)
  - 取值/补充：USART_INT_FLAG_RFNE: receive FIFO not empty interrupt and flag(when FIFO is enabled)
  - 取值/补充：USART_INT_FLAG_RBNE_ORERR: read data buffer not empty interrupt and overrun error flag(when FIFO is disabled)
  - 取值/补充：USART_INT_FLAG_RFNE_ORERR: receive FIFO not empty interrupt and overrun error flag(when FIFO is enabled)
  - 取值/补充：USART_INT_FLAG_IDLE: IDLE line detected interrupt and flag
  - 取值/补充：USART_INT_FLAG_LBD: LIN break detected interrupt and flag
  - 取值/补充：USART_INT_FLAG_WU: wakeup from deep-sleep mode interrupt and flag
  - 取值/补充：USART_INT_FLAG_CTS: CTS interrupt and flag
  - 取值/补充：USART_INT_FLAG_ERR_NERR: error interrupt and noise error flag
  - 取值/补充：USART_INT_FLAG_ERR_ORERR: error interrupt and overrun error
  - 取值/补充：USART_INT_FLAG_ERR_FERR: error interrupt and frame error flag
  - 取值/补充：USART_INT_FLAG_TFT: transmit FIFO threshold interrupt and flag
  - 取值/补充：USART_INT_FLAG_TFE: transmit FIFO empty interrupt and flag
  - 取值/补充：USART_INT_FLAG_RFT: receive FIFO threshold interrupt and flag
  - 取值/补充：USART_INT_FLAG_RFF: receive FIFO full interrupt and flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_usart.h:684](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L684)；[gd32h73x_75x_usart.c:1494](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1494)。

### `usart_interrupt_flag_clear`

```c
void usart_interrupt_flag_clear(uint32_t usart_periph, usart_interrupt_flag_enum int_flag);
```

**说明：** clear USART interrupt flag (API_ID(0x004FU))
**参数：**
- `usart_periph` \\[in\\]: USARTx(x=0,1,2,5), UARTx(x=3,4,6,7)
- `int_flag` \\[in\\]: USART interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：USART_INT_FLAG_PERR: parity error flag
  - 取值/补充：USART_INT_FLAG_ERR_FERR: frame error flag
  - 取值/补充：USART_INT_FLAG_ERR_NERR: noise detected flag
  - 取值/补充：USART_INT_FLAG_RBNE_ORERR: read data buffer not empty interrupt and overrun error flag
  - 取值/补充：USART_INT_FLAG_ERR_ORERR: error interrupt and overrun error
  - 取值/补充：USART_INT_FLAG_IDLE: idle line detected flag
  - 取值/补充：USART_INT_FLAG_TC: transmission complete flag
  - 取值/补充：USART_INT_FLAG_LBD: LIN break detected flag
  - 取值/补充：USART_INT_FLAG_CTS: CTS change flag
  - 取值/补充：USART_INT_FLAG_RT: receiver timeout flag
  - 取值/补充：USART_INT_FLAG_EB: end of block flag
  - 取值/补充：USART_INT_FLAG_AM0: address 0 match flag
  - 取值/补充：USART_INT_FLAG_AM1: address 1 match flag
  - 取值/补充：USART_INT_FLAG_WU: wakeup from deep-sleep mode flag
  - 取值/补充：USART_INT_FLAG_RFT: receive FIFO threshold reach interrupt and flag
  - 取值/补充：USART_INT_FLAG_RFF: receive FIFO full interrupt and flag
  - 取值/补充：USART_INT_FLAG_TFE: transmit FIFO empty interrupt and flag
**返回值：**
- none

定义位置：[gd32h73x_75x_usart.h:686](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L686)；[gd32h73x_75x_usart.c:1536](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_usart.c#L1536)。

## 宏、寄存器与常量

共 257 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `USART0` | `(USART_BASE + 0x0000CC00U)` | USART0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L41) |
| `USART1` | `USART_BASE` | USART1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L42) |
| `USART2` | `(USART_BASE + 0x00000400U)` | USART2 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L43) |
| `UART3` | `(USART_BASE + 0x00000800U)` | UART3 base address | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L44) |
| `UART4` | `(USART_BASE + 0x00000C00U)` | UART4 base address | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L45) |
| `USART5` | `(USART_BASE + 0x0000D000U)` | USART5 base address | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L46) |
| `UART6` | `(USART_BASE + 0x00003400U)` | UART6 base address | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L47) |
| `UART7` | `(USART_BASE + 0x00003800U)` | UART7 base address | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L48) |
| `USART_CTL0(usartx)` | `REG32((usartx) + 0x00000000U)` | USART control register 0 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L51) |
| `USART_CTL1(usartx)` | `REG32((usartx) + 0x00000004U)` | USART control register 1 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L52) |
| `USART_CTL2(usartx)` | `REG32((usartx) + 0x00000008U)` | USART control register 2 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L53) |
| `USART_BAUD(usartx)` | `REG32((usartx) + 0x0000000CU)` | USART baud rate generator register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L54) |
| `USART_GP(usartx)` | `REG32((usartx) + 0x00000010U)` | USART prescaler and guard time configuration register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L55) |
| `USART_RT(usartx)` | `REG32((usartx) + 0x00000014U)` | USART receiver timeout register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L56) |
| `USART_CMD(usartx)` | `REG32((usartx) + 0x00000018U)` | USART command register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L57) |
| `USART_STAT(usartx)` | `REG32((usartx) + 0x0000001CU)` | USART status register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L58) |
| `USART_INTC(usartx)` | `REG32((usartx) + 0x00000020U)` | USART interrupt status clear register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L59) |
| `USART_RDATA(usartx)` | `REG32((usartx) + 0x00000024U)` | USART receive data register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L60) |
| `USART_TDATA(usartx)` | `REG32((usartx) + 0x00000028U)` | USART transmit data register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L61) |
| `USART_CHC(usartx)` | `REG32((usartx) + 0x000000C0U)` | USART coherence control register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L62) |
| `USART_FCS(usartx)` | `REG32((usartx) + 0x000000D0U)` | USART FIFO control and status register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L63) |
| `USART_CTL0_UEN` | `BIT(0)` | enable USART | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L67) |
| `USART_CTL0_UESM` | `BIT(1)` | enable USART in deep-sleep mode | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L68) |
| `USART_CTL0_REN` | `BIT(2)` | enable receiver | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L69) |
| `USART_CTL0_TEN` | `BIT(3)` | enable transmitter | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L70) |
| `USART_CTL0_IDLEIE` | `BIT(4)` | enable idle line detected interrupt | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L71) |
| `USART_CTL0_RBNEIE` | `BIT(5)` | enable read data buffer not empty interrupt and overrun error interrupt (when FIFO is disabled) | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L72) |
| `USART_CTL0_RFNEIE` | `BIT(5)` | enable receive FIFO not empty interrupt and overrun error interrupt (when FIFO is enabled) | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L73) |
| `USART_CTL0_TCIE` | `BIT(6)` | enable transmission complete interrupt | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L74) |
| `USART_CTL0_TBEIE` | `BIT(7)` | enable transmitter register empty interrupt (when FIFO is disabled) | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L75) |
| `USART_CTL0_TFNFIE` | `BIT(7)` | enable transmit FIFO not full interrupt (when FIFO is enabled) | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L76) |
| `USART_CTL0_PERRIE` | `BIT(8)` | enable parity error interrupt | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L77) |
| `USART_CTL0_PM` | `BIT(9)` | parity mode | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L78) |
| `USART_CTL0_PCEN` | `BIT(10)` | enable parity control | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L79) |
| `USART_CTL0_WM` | `BIT(11)` | wakeup method in mute mode | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L80) |
| `USART_CTL0_WL0` | `BIT(12)` | word length 0 | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L81) |
| `USART_CTL0_MEN` | `BIT(13)` | enable mute mode | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L82) |
| `USART_CTL0_AMIE0` | `BIT(14)` | enable address 0 character match interrupt | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L83) |
| `USART_CTL0_OVSMOD` | `BIT(15)` | oversample mode | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L84) |
| `USART_CTL0_DED` | `BITS(16,20)` | enable driver deassertion time | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L85) |
| `USART_CTL0_DEA` | `BITS(21,25)` | enable driver assertion time | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L86) |
| `USART_CTL0_RTIE` | `BIT(26)` | enable receiver timeout interrupt | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L87) |
| `USART_CTL0_EBIE` | `BIT(27)` | enable end of block interrupt | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L88) |
| `USART_CTL0_WL1` | `BIT(28)` | word length 1 | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L89) |
| `USART_CTL0_AMIE1` | `BIT(31)` | enable address 1 character match interrupt | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L90) |
| `USART_CTL1_AMEN0` | `BIT(0)` | enable address 0 match mode | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L93) |
| `USART_CTL1_ADDM0` | `BIT(4)` | address 0 detection mode | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L94) |
| `USART_CTL1_LBLEN` | `BIT(5)` | LIN break frame length | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L95) |
| `USART_CTL1_LBDIE` | `BIT(6)` | enable LIN break detection interrupt | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L96) |
| `USART_CTL1_CLEN` | `BIT(8)` | last bit clock pulse | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L97) |
| `USART_CTL1_CPH` | `BIT(9)` | clock phase | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L98) |
| `USART_CTL1_CPL` | `BIT(10)` | clock polarity | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L99) |
| `USART_CTL1_CKEN` | `BIT(11)` | enable ck pin | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L100) |
| `USART_CTL1_STB` | `BITS(12,13)` | stop bits length | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L101) |
| `USART_CTL1_LMEN` | `BIT(14)` | enable LIN mode | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L102) |
| `USART_CTL1_STRP` | `BIT(15)` | swap TX/RX pins | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L103) |
| `USART_CTL1_RINV` | `BIT(16)` | RX pin level inversion | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L104) |
| `USART_CTL1_TINV` | `BIT(17)` | TX pin level inversion | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L105) |
| `USART_CTL1_DINV` | `BIT(18)` | data bit level inversion | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L106) |
| `USART_CTL1_MSBF` | `BIT(19)` | most significant bit first | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L107) |
| `USART_CTL1_RTEN` | `BIT(23)` | enable receiver timeout | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L108) |
| `USART_CTL1_ADDR0` | `BITS(24,31)` | address 0 of the USART terminal | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L109) |
| `USART_CTL2_ERRIE` | `BIT(0)` | enable error interrupt in multibuffer communication | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L112) |
| `USART_CTL2_IREN` | `BIT(1)` | enable IrDA mode | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L113) |
| `USART_CTL2_IRLP` | `BIT(2)` | IrDA low-power | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L114) |
| `USART_CTL2_HDEN` | `BIT(3)` | enable half-duplex | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L115) |
| `USART_CTL2_NKEN` | `BIT(4)` | enable NACK in smartcard mode | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L116) |
| `USART_CTL2_SCEN` | `BIT(5)` | enable smartcard mode | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L117) |
| `USART_CTL2_DENR` | `BIT(6)` | enable DMA for reception | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L118) |
| `USART_CTL2_DENT` | `BIT(7)` | enable DMA for transmission | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L119) |
| `USART_CTL2_RTSEN` | `BIT(8)` | enable RTS | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L120) |
| `USART_CTL2_CTSEN` | `BIT(9)` | enable CTS | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L121) |
| `USART_CTL2_CTSIE` | `BIT(10)` | enable CTS interrupt | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L122) |
| `USART_CTL2_OSB` | `BIT(11)` | one sample bit mode | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L123) |
| `USART_CTL2_OVRD` | `BIT(12)` | disable overrun | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L124) |
| `USART_CTL2_DDRE` | `BIT(13)` | disable DMA on reception error | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L125) |
| `USART_CTL2_DEM` | `BIT(14)` | enable driver mode | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L126) |
| `USART_CTL2_DEP` | `BIT(15)` | enable driver polarity mode | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L127) |
| `USART_CTL2_AMEN1` | `BIT(16)` | enable address 1 match mode | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L128) |
| `USART_CTL2_SCRTNUM` | `BITS(17,19)` | smartcard auto-retry number | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L129) |
| `USART_CTL2_WUM` | `BITS(20,21)` | wakeup mode from deep-sleep mode | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L130) |
| `USART_CTL2_WUIE` | `BIT(22)` | enable wakeup from deep-sleep mode interrupt | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L131) |
| `USART_CTL2_ADDM1` | `BIT(23)` | address 1 detection mode | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L132) |
| `USART_CTL2_ADDR1` | `BITS(24,31)` | address 1 of the USART terminal | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L133) |
| `USART_BAUD_FRADIV` | `BITS(0,3)` | fraction of baud-rate divider | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L136) |
| `USART_BAUD_INTDIV` | `BITS(4,15)` | integer of baud-rate divider | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L137) |
| `USART_GP_PSC` | `BITS(0,7)` | prescaler value for dividing the system clock | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L140) |
| `USART_GP_GUAT` | `BITS(8,15)` | guard time value in smartcard mode | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L141) |
| `USART_RT_RT` | `BITS(0,23)` | receiver timeout threshold | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L144) |
| `USART_RT_BL` | `BITS(24,31)` | block length | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L145) |
| `USART_CMD_SBKCMD` | `BIT(1)` | send break command | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L148) |
| `USART_CMD_MMCMD` | `BIT(2)` | mute mode command | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L149) |
| `USART_CMD_RXFCMD` | `BIT(3)` | receive data flush command | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L150) |
| `USART_CMD_TXFCMD` | `BIT(4)` | transmit data flush request | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L151) |
| `USART_STAT_PERR` | `BIT(0)` | parity error flag | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L154) |
| `USART_STAT_FERR` | `BIT(1)` | frame error flag | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L155) |
| `USART_STAT_NERR` | `BIT(2)` | noise error flag | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L156) |
| `USART_STAT_ORERR` | `BIT(3)` | overrun error | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L157) |
| `USART_STAT_IDLEF` | `BIT(4)` | idle line detected flag | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L158) |
| `USART_STAT_RBNE` | `BIT(5)` | read data buffer not empty(when FIFO is disabled) | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L159) |
| `USART_STAT_RFNE` | `BIT(5)` | receive FIFO not empty(when FIFO is enabled) | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L160) |
| `USART_STAT_TC` | `BIT(6)` | transmission completed | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L161) |
| `USART_STAT_TBE` | `BIT(7)` | transmit data register empty(when FIFO is disabled) | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L162) |
| `USART_STAT_TFNF` | `BIT(7)` | transmit FIFO not full(when FIFO is enabled) | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L163) |
| `USART_STAT_LBDF` | `BIT(8)` | LIN break detected flag | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L164) |
| `USART_STAT_CTSF` | `BIT(9)` | CTS change flag | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L165) |
| `USART_STAT_CTS` | `BIT(10)` | CTS level | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L166) |
| `USART_STAT_RTF` | `BIT(11)` | receiver timeout flag | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L167) |
| `USART_STAT_EBF` | `BIT(12)` | end of block flag | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L168) |
| `USART_STAT_AMF1` | `BIT(13)` | address 1 character match flag | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L169) |
| `USART_STAT_BSY` | `BIT(16)` | busy flag | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L170) |
| `USART_STAT_AMF0` | `BIT(17)` | address 0 character match flag | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L171) |
| `USART_STAT_SBF` | `BIT(18)` | send break flag | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L172) |
| `USART_STAT_RWU` | `BIT(19)` | receiver wakeup from mute mode | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L173) |
| `USART_STAT_WUF` | `BIT(20)` | wakeup from deep-sleep mode flag | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L174) |
| `USART_STAT_TEA` | `BIT(21)` | transmit enable acknowledge flag | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L175) |
| `USART_STAT_REA` | `BIT(22)` | receive enable acknowledge flag | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L176) |
| `USART_INTC_PEC` | `BIT(0)` | clear parity error | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L179) |
| `USART_INTC_FEC` | `BIT(1)` | clear frame error flag | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L180) |
| `USART_INTC_NEC` | `BIT(2)` | clear noise detected | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L181) |
| `USART_INTC_OREC` | `BIT(3)` | clear overrun error | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L182) |
| `USART_INTC_IDLEC` | `BIT(4)` | clear idle line detected | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L183) |
| `USART_INTC_TCC` | `BIT(6)` | clear transmission complete | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L184) |
| `USART_INTC_LBDC` | `BIT(8)` | clear LIN break detected | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L185) |
| `USART_INTC_CTSC` | `BIT(9)` | clear CTS change | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L186) |
| `USART_INTC_RTC` | `BIT(11)` | clear receiver timeout | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L187) |
| `USART_INTC_EBC` | `BIT(12)` | clear end of timeout | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L188) |
| `USART_INTC_AMC1` | `BIT(16)` | clear address 1 character match | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L189) |
| `USART_INTC_AMC0` | `BIT(17)` | clear address 0 character match | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L190) |
| `USART_INTC_WUC` | `BIT(20)` | clear wakeup from deep-sleep mode | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L191) |
| `USART_RDATA_RDATA` | `BITS(0,9)` | receive data value | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L194) |
| `USART_TDATA_TDATA` | `BITS(0,9)` | transmit data value | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L197) |
| `USART_CHC_HCM` | `BIT(0)` | hardware flow control coherence mode | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L200) |
| `USART_CHC_EPERR` | `BIT(8)` | early parity error flag | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L201) |
| `USART_FCS_ELNACK` | `BIT(0)` | early NACK when smartcard mode is selected | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L204) |
| `USART_FCS_RFCNT3_4` | `BITS(1,2)` | receive FIFO counter number RFCNT\\[4:3\\] | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L205) |
| `USART_FCS_RFT` | `BIT(4)` | receive FIFO threshold flag | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L206) |
| `USART_FCS_TFT` | `BIT(5)` | transmit FIFO threshold flag | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L207) |
| `USART_FCS_TFE` | `BIT(6)` | transmit FIFO empty flag | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L208) |
| `USART_FCS_TFF` | `BIT(7)` | transmit FIFO full flag | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L209) |
| `USART_FCS_FEN` | `BIT(8)` | enable FIFO | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L210) |
| `USART_FCS_RFFIE` | `BIT(9)` | enable receive FIFO full interrupt | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L211) |
| `USART_FCS_RFE` | `BIT(10)` | receive FIFO empty flag | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L212) |
| `USART_FCS_RFF` | `BIT(11)` | receive FIFO full flag | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L213) |
| `USART_FCS_RFCNT0_2` | `BITS(12,14)` | receive FIFO counter number RFCNT\\[2:0\\] | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L214) |
| `USART_FCS_RFFIF` | `BIT(15)` | receive FIFO full interrupt flag | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L215) |
| `USART_FCS_RFTCFG` | `BITS(16,18)` | receive FIFO threshold configuration | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L216) |
| `USART_FCS_TFTCFG` | `BITS(19,21)` | transmit FIFO threshold configuration | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L217) |
| `USART_FCS_RFTIF` | `BIT(22)` | receive FIFO threshold interrupt flag | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L218) |
| `USART_FCS_TFEIF` | `BIT(24)` | transmit FIFO empty interrupt flag | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L219) |
| `USART_FCS_TFTIF` | `BIT(25)` | transmit FIFO threshold interrupt flag | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L220) |
| `USART_FCS_TFEC` | `BIT(26)` | clear transmit FIFO empty flag | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L221) |
| `USART_FCS_RFTIE` | `BIT(27)` | enable receive FIFO threshold interrupt | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L222) |
| `USART_FCS_TFTIE` | `BIT(29)` | enable transmit FIFO threshold interrupt | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L223) |
| `USART_FCS_TFEIE` | `BIT(31)` | enable transmit FIFO empty interrupt | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L224) |
| `USART_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L228) |
| `USART_REG_VAL(usartx, offset)` | `(REG32((usartx) + (((uint32_t)(offset) & 0x0000FFFFU) >> 6)))` | — | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L229) |
| `USART_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L230) |
| `USART_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L231) |
| `USART_REG_VAL2(usartx, offset)` | `(REG32((usartx) + ((uint32_t)(offset) >> 22)))` | — | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L233) |
| `USART_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L234) |
| `USART_CTL0_REG_OFFSET` | `((uint32_t)0x00000000U)` | CTL0 register offset | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L237) |
| `USART_CTL1_REG_OFFSET` | `((uint32_t)0x00000004U)` | CTL1 register offset | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L238) |
| `USART_CTL2_REG_OFFSET` | `((uint32_t)0x00000008U)` | CTL2 register offset | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L239) |
| `USART_STAT_REG_OFFSET` | `((uint32_t)0x0000001CU)` | STAT register offset | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L240) |
| `USART_CHC_REG_OFFSET` | `((uint32_t)0x000000C0U)` | CHC register offset | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L241) |
| `USART_FCS_REG_OFFSET` | `((uint32_t)0x000000D0U)` | FCS register offset | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L242) |
| `CTL0_REN(regval)` | `(BIT(2) & ((uint32_t)(regval) << 2))` | — | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L358) |
| `USART_RECEIVE_ENABLE` | `CTL0_REN(1)` | enable receiver | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L359) |
| `USART_RECEIVE_DISABLE` | `CTL0_REN(0)` | disable receiver | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L360) |
| `CTL0_TEN(regval)` | `(BIT(3) & ((uint32_t)(regval) << 3))` | — | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L363) |
| `USART_TRANSMIT_ENABLE` | `CTL0_TEN(1)` | enable transmitter | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L364) |
| `USART_TRANSMIT_DISABLE` | `CTL0_TEN(0)` | disable transmitter | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L365) |
| `CTL0_PM(regval)` | `(BITS(9,10) & ((uint32_t)(regval) << 9))` | — | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L368) |
| `USART_PM_NONE` | `CTL0_PM(0)` | no parity | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L369) |
| `USART_PM_EVEN` | `CTL0_PM(2)` | even parity | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L370) |
| `USART_PM_ODD` | `CTL0_PM(3)` | odd parity | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L371) |
| `CTL0_WM(regval)` | `(BIT(11) & ((uint32_t)(regval) << 11))` | — | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L374) |
| `USART_WM_IDLE` | `CTL0_WM(0)` | idle line | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L375) |
| `USART_WM_ADDR` | `CTL0_WM(1)` | address match | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L376) |
| `CTL0_WL(regval1, regval2)` | `((BIT(28) & ((uint32_t)(regval1) << 28)) \| (BIT(12) & ((uint32_t)(regval2) << 12)))` | — | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L379) |
| `USART_WL_8BIT` | `CTL0_WL(0, 0)` | 8 bits | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L380) |
| `USART_WL_9BIT` | `CTL0_WL(0, 1)` | 9 bits | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L381) |
| `USART_WL_7BIT` | `CTL0_WL(1, 0)` | 7 bits | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L382) |
| `USART_WL_10BIT` | `CTL0_WL(1, 1)` | 10 bits | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L383) |
| `CTL0_OVSMOD(regval)` | `(BIT(15) & ((uint32_t)(regval) << 15))` | — | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L386) |
| `USART_OVSMOD_8` | `CTL0_OVSMOD(1)` | oversampling by 8 | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L387) |
| `USART_OVSMOD_16` | `CTL0_OVSMOD(0)` | oversampling by 16 | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L388) |
| `CTL1_LBLEN(regval)` | `(BIT(5) & ((uint32_t)(regval) << 5))` | — | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L391) |
| `USART_LBLEN_10B` | `CTL1_LBLEN(0)` | 10 bits break detection | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L392) |
| `USART_LBLEN_11B` | `CTL1_LBLEN(1)` | 11 bits break detection | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L393) |
| `CTL1_CLEN(regval)` | `(BIT(8) & ((uint32_t)(regval) << 8))` | — | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L396) |
| `USART_CLEN_NONE` | `CTL1_CLEN(0)` | clock pulse of the last data bit (MSB) is not output to the CK pin | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L397) |
| `USART_CLEN_EN` | `CTL1_CLEN(1)` | clock pulse of the last data bit (MSB) is output to the CK pin | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L398) |
| `CTL1_CPH(regval)` | `(BIT(9) & ((uint32_t)(regval) << 9))` | — | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L401) |
| `USART_CPH_1CK` | `CTL1_CPH(0)` | first clock transition is the first data capture edge | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L402) |
| `USART_CPH_2CK` | `CTL1_CPH(1)` | second clock transition is the first data capture edge | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L403) |
| `CTL1_CPL(regval)` | `(BIT(10) & ((uint32_t)(regval) << 10))` | — | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L406) |
| `USART_CPL_LOW` | `CTL1_CPL(0)` | steady low value on CK pin | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L407) |
| `USART_CPL_HIGH` | `CTL1_CPL(1)` | steady high value on CK pin | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L408) |
| `CTL1_STB(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12))` | — | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L411) |
| `USART_STB_1BIT` | `CTL1_STB(0)` | 1 bit | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L412) |
| `USART_STB_0_5BIT` | `CTL1_STB(1)` | 0.5 bit | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L413) |
| `USART_STB_2BIT` | `CTL1_STB(2)` | 2 bits | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L414) |
| `USART_STB_1_5BIT` | `CTL1_STB(3)` | 1.5 bits | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L415) |
| `CTL1_MSBF(regval)` | `(BIT(19) & ((uint32_t)(regval) << 19))` | — | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L418) |
| `USART_MSBF_LSB` | `CTL1_MSBF(0)` | LSB first | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L419) |
| `USART_MSBF_MSB` | `CTL1_MSBF(1)` | MSB first | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L420) |
| `CTL2_IRLP(regval)` | `(BIT(2) & ((uint32_t)(regval) << 2))` | — | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L423) |
| `USART_IRLP_LOW` | `CTL2_IRLP(1)` | low-power | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L424) |
| `USART_IRLP_NORMAL` | `CTL2_IRLP(0)` | normal | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L425) |
| `CTL2_DENR(regval)` | `(BIT(6) & ((uint32_t)(regval) << 6))` | — | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L428) |
| `USART_RECEIVE_DMA_ENABLE` | `CTL2_DENR(1)` | DMA request enable for reception | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L429) |
| `USART_RECEIVE_DMA_DISABLE` | `CTL2_DENR(0)` | DMA request disable for reception | \[430\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L430) |
| `CTL2_DENT(regval)` | `(BIT(7) & ((uint32_t)(regval) << 7))` | — | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L433) |
| `USART_TRANSMIT_DMA_ENABLE` | `CTL2_DENT(1)` | DMA request enable for transmission | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L434) |
| `USART_TRANSMIT_DMA_DISABLE` | `CTL2_DENT(0)` | DMA request disable for transmission | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L435) |
| `CTL2_RTSEN(regval)` | `(BIT(8) & ((uint32_t)(regval) << 8))` | — | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L438) |
| `USART_RTS_ENABLE` | `CTL2_RTSEN(1)` | RTS hardware flow control enabled | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L439) |
| `USART_RTS_DISABLE` | `CTL2_RTSEN(0)` | RTS hardware flow control disabled | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L440) |
| `CTL2_CTSEN(regval)` | `(BIT(9) & ((uint32_t)(regval) << 9))` | — | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L443) |
| `USART_CTS_ENABLE` | `CTL2_CTSEN(1)` | CTS hardware flow control enabled | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L444) |
| `USART_CTS_DISABLE` | `CTL2_CTSEN(0)` | CTS hardware flow control disabled | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L445) |
| `CTL2_OSB(regval)` | `(BIT(11) & ((uint32_t)(regval) << 11))` | — | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L448) |
| `USART_OSB_1BIT` | `CTL2_OSB(1)` | 1 sample bit | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L449) |
| `USART_OSB_3BIT` | `CTL2_OSB(0)` | 3 sample bits | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L450) |
| `CTL2_DEP(regval)` | `(BIT(15) & ((uint32_t)(regval) << 15))` | — | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L453) |
| `USART_DEP_HIGH` | `CTL2_DEP(0)` | DE signal is active high | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L454) |
| `USART_DEP_LOW` | `CTL2_DEP(1)` | DE signal is active low | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L455) |
| `CTL2_WUM(regval)` | `(BITS(20,21) & ((uint32_t)(regval) << 20))` | — | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L458) |
| `USART_WUM_ADDR` | `CTL2_WUM(0)` | WUF active on address match | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L459) |
| `USART_WUM_STARTB` | `CTL2_WUM(2)` | WUF active on start bit | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L460) |
| `USART_WUM_RBNE` | `CTL2_WUM(3)` | WUF active on RBNE | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L461) |
| `CTL1_ADDM0(regval)` | `(BIT(4) & ((uint32_t)(regval) << 4))` | — | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L464) |
| `USART_ADDM0_4BIT` | `CTL1_ADDM0(0)` | 4-bit address detection | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L465) |
| `USART_ADDM0_FULLBIT` | `CTL1_ADDM0(1)` | full-bit address detection | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L466) |
| `CTL2_ADDM1(regval)` | `(BIT(23) & ((uint32_t)(regval) << 23))` | — | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L469) |
| `USART_ADDM1_4BIT` | `CTL2_ADDM1(0)` | 4-bit address detection | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L470) |
| `USART_ADDM1_FULLBIT` | `CTL2_ADDM1(1)` | full-bit address detection | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L471) |
| `CHC_HCM(regval)` | `(BIT(0) & ((uint32_t)(regval) << 0))` | — | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L474) |
| `USART_HCM_NONE` | `CHC_HCM(0)` | nRTS signal equals to the rxne status register | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L475) |
| `USART_HCM_EN` | `CHC_HCM(1)` | nRTS signal is set when the last data bit has been sampled | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L476) |
| `FCS_TFTCFG(regval)` | `(BITS(19,21) & ((uint32_t)(regval) << 19))` | — | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L479) |
| `USART_TFTCFG_THRESHOLD_1_8` | `FCS_TFTCFG(0)` | transmit FIFO reaches 1/8 of its depth | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L480) |
| `USART_TFTCFG_THRESHOLD_1_4` | `FCS_TFTCFG(1)` | transmit FIFO reaches 1/4 of its depth | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L481) |
| `USART_TFTCFG_THRESHOLD_1_2` | `FCS_TFTCFG(2)` | transmit FIFO reaches 1/2 of its depth | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L482) |
| `USART_TFTCFG_THRESHOLD_3_4` | `FCS_TFTCFG(3)` | transmit FIFO reaches 3/4 of its depth | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L483) |
| `USART_TFTCFG_THRESHOLD_7_8` | `FCS_TFTCFG(4)` | transmit FIFO reaches 7/8 of its depth | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L484) |
| `USART_TFTCFG_THRESHOLD_EMPTY` | `FCS_TFTCFG(5)` | transmit FIFO becomes empty | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L485) |
| `FCS_RFTCFG(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16))` | — | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L488) |
| `USART_RFTCFG_THRESHOLD_1_8` | `FCS_RFTCFG(0)` | receive FIFO reaches 1/8 of its depth | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L489) |
| `USART_RFTCFG_THRESHOLD_1_4` | `FCS_RFTCFG(1)` | receive FIFO reaches 1/4 of its depth | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L490) |
| `USART_RFTCFG_THRESHOLD_1_2` | `FCS_RFTCFG(2)` | receive FIFO reaches 1/2 of its depth | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L491) |
| `USART_RFTCFG_THRESHOLD_3_4` | `FCS_RFTCFG(3)` | receive FIFO reaches 3/4 of its depth | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L492) |
| `USART_RFTCFG_THRESHOLD_7_8` | `FCS_RFTCFG(4)` | receive FIFO reaches 7/8 of its depth | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L493) |
| `USART_RFTCFG_THRESHOLD_FULL` | `FCS_RFTCFG(5)` | receive FIFO becomes full | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L494) |
| `NOT_USART_BAUDRATE(baudval)` | `((baudval) == 0U)` | — | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_usart.h#L499) |

## 类型定义

共 4 个 typedef 声明。

### 245 行

```c
typedef enum{
    /* flags in STAT register */
    USART_FLAG_REA = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 22U),          /*!< receive enable acknowledge flag */
    USART_FLAG_TEA = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 21U),          /*!< transmit enable acknowledge flag */
    USART_FLAG_WU = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 20U),           /*!< wakeup from Deep-sleep mode flag */
    USART_FLAG_RWU = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 19U),          /*!< receiver wakeup from mute mode */
    USART_FLAG_SB = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 18U),           /*!< send break flag */
    USART_FLAG_AM0 = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 17U),          /*!< ADDR0 match flag */
    USART_FLAG_BSY = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 16U),          /*!< busy flag */
    USART_FLAG_AM1 = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 13U),          /*!< ADDR1 match flag */
    USART_FLAG_EB = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 12U),           /*!< end of block flag */
    USART_FLAG_RT = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 11U),           /*!< receiver timeout flag */
    USART_FLAG_CTS = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 10U),          /*!< CTS level */
    USART_FLAG_CTSF = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 9U),          /*!< CTS change flag */
    USART_FLAG_LBD = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 8U),           /*!< LIN break detected flag */
    USART_FLAG_TBE = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 7U),           /*!< transmit data buffer empty(when FIFO is disabled) */
    USART_FLAG_TFNF = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 7U),          /*!< transmit FIFO not full(when FIFO is enabled) */
    USART_FLAG_TC = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 6U),            /*!< transmission complete */
    USART_FLAG_RBNE = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 5U),          /*!< read data buffer not empty(when FIFO is disabled) */
    USART_FLAG_RFNE = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 5U),          /*!< receive FIFO not empty(when FIFO is enabled) */
    USART_FLAG_IDLE = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 4U),          /*!< IDLE line detected flag */
    USART_FLAG_ORERR = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 3U),         /*!< overrun error */
    USART_FLAG_NERR = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 2U),          /*!< noise error flag */
    USART_FLAG_FERR = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 1U),          /*!< frame error flag */
    USART_FLAG_PERR = USART_REGIDX_BIT(USART_STAT_REG_OFFSET, 0U),          /*!< parity error flag */
    /* flags in CHC register */
    USART_FLAG_EPERR = USART_REGIDX_BIT(USART_CHC_REG_OFFSET, 8U),          /*!< early parity error flag */
    /* flags in FCS register */
    USART_FLAG_RFF = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 11U),           /*!< receive FIFO full flag */
    USART_FLAG_RFE = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 10U),           /*!< receive FIFO empty flag */
    USART_FLAG_TFF = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 7U),            /*!< transmit FIFO full flag */
    USART_FLAG_TFE = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 6U),            /*!< transmit FIFO empty flag */
    USART_FLAG_TFT = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 5U),            /*!< transmit FIFO threshold reach flag */
    USART_FLAG_RFT = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 4U)             /*!< receive FIFO threshold reach flag */
}usart_flag_enum;
```

### 282 行

```c
typedef enum
{
    /* interrupt flags in CTL0 register */
    USART_INT_FLAG_AM1 = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 31U, USART_STAT_REG_OFFSET, 13U),      /*!< address 1 match interrupt and flag */
    USART_INT_FLAG_EB = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 27U, USART_STAT_REG_OFFSET, 12U),       /*!< end of block interrupt and flag */
    USART_INT_FLAG_RT = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 26U, USART_STAT_REG_OFFSET, 11U),       /*!< receiver timeout interrupt and flag */
    USART_INT_FLAG_AM0 = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 14U, USART_STAT_REG_OFFSET, 17U),      /*!< address 0 match interrupt and flag */
    USART_INT_FLAG_PERR = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 8U, USART_STAT_REG_OFFSET, 0U),       /*!< parity error interrupt and flag */
    USART_INT_FLAG_TBE = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 7U, USART_STAT_REG_OFFSET, 7U),        /*!< transmitter buffer empty interrupt and flag(when FIFO is disabled) */
    USART_INT_FLAG_TFNF = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 7U, USART_STAT_REG_OFFSET, 7U),       /*!< transmit FIFO not full interrupt and flag(when FIFO is enabled) */
    USART_INT_FLAG_TC = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 6U, USART_STAT_REG_OFFSET, 6U),         /*!< transmission complete interrupt and flag */
    USART_INT_FLAG_RBNE = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 5U, USART_STAT_REG_OFFSET, 5U),       /*!< read data buffer not empty interrupt and flag(when FIFO is disabled) */
    USART_INT_FLAG_RFNE = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 5U, USART_STAT_REG_OFFSET, 5U),       /*!< receive FIFO not empty interrupt and flag(when FIFO is enabled) */
    USART_INT_FLAG_RBNE_ORERR = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 5U, USART_STAT_REG_OFFSET, 3U), /*!< read data buffer not empty interrupt and overrun error flag(when FIFO is disabled) */
    USART_INT_FLAG_RFNE_ORERR = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 5U, USART_STAT_REG_OFFSET, 3U), /*!< receive FIFO not empty interrupt and overrun error flag(when FIFO is enabled) */
    USART_INT_FLAG_IDLE = USART_REGIDX_BIT2(USART_CTL0_REG_OFFSET, 4U, USART_STAT_REG_OFFSET, 4U),       /*!< IDLE line detected interrupt and flag */
    /* interrupt flags in CTL1 register */
    USART_INT_FLAG_LBD = USART_REGIDX_BIT2(USART_CTL1_REG_OFFSET, 6U, USART_STAT_REG_OFFSET, 8U),        /*!< LIN break detected interrupt and flag */
    /* interrupt flags in CTL2 register */
    USART_INT_FLAG_WU = USART_REGIDX_BIT2(USART_CTL2_REG_OFFSET, 22U, USART_STAT_REG_OFFSET, 20U),       /*!< wakeup from deep-sleep mode interrupt and flag */
    USART_INT_FLAG_CTS = USART_REGIDX_BIT2(USART_CTL2_REG_OFFSET, 10U, USART_STAT_REG_OFFSET, 9U),       /*!< CTS interrupt and flag */
    USART_INT_FLAG_ERR_NERR = USART_REGIDX_BIT2(USART_CTL2_REG_OFFSET, 0U, USART_STAT_REG_OFFSET, 2U),   /*!< error interrupt and noise error flag */
    USART_INT_FLAG_ERR_ORERR = USART_REGIDX_BIT2(USART_CTL2_REG_OFFSET, 0U, USART_STAT_REG_OFFSET, 3U),  /*!< error interrupt and overrun error */
    USART_INT_FLAG_ERR_FERR = USART_REGIDX_BIT2(USART_CTL2_REG_OFFSET, 0U, USART_STAT_REG_OFFSET, 1U),   /*!< error interrupt and frame error flag */
    /* interrupt flags in FCS register */
    USART_INT_FLAG_TFT = USART_REGIDX_BIT2(USART_FCS_REG_OFFSET, 29U, USART_FCS_REG_OFFSET, 25U),        /*!< transmit FIFO threshold reach interrupt and flag */
    USART_INT_FLAG_TFE = USART_REGIDX_BIT2(USART_FCS_REG_OFFSET, 31U, USART_FCS_REG_OFFSET, 24U),        /*!< transmit FIFO empty interrupt and flag */
    USART_INT_FLAG_RFT = USART_REGIDX_BIT2(USART_FCS_REG_OFFSET, 27U, USART_FCS_REG_OFFSET, 22U),        /*!< receive FIFO threshold reach interrupt and flag */
    USART_INT_FLAG_RFF = USART_REGIDX_BIT2(USART_FCS_REG_OFFSET, 9U, USART_FCS_REG_OFFSET, 15U)          /*!< receive FIFO full interrupt and flag */
}usart_interrupt_flag_enum;
```

### 314 行

```c
typedef enum
{
    /* interrupt in CTL0 register */
    USART_INT_AM1 = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 31U),          /*!< address 1 match interrupt */
    USART_INT_EB = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 27U),           /*!< end of block interrupt */
    USART_INT_RT = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 26U),           /*!< receiver timeout interrupt */
    USART_INT_AM0 = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 14U),          /*!< address 0 match interrupt */
    USART_INT_PERR = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 8U),          /*!< parity error interrupt */
    USART_INT_TBE = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 7U),           /*!< transmitter buffer empty interrupt(when FIFO is disabled) */
    USART_INT_TFNF = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 7U),          /*!< transmit FIFO not full interrupt(when FIFO is enabled) */
    USART_INT_TC = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 6U),            /*!< transmission complete interrupt */
    USART_INT_RBNE = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 5U),          /*!< read data buffer not empty interrupt and overrun error interrupt(when FIFO is disabled) */
    USART_INT_RFNE = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 5U),          /*!< receive FIFO not empty interrupt and overrun error interrupt(when FIFO is enabled) */
    USART_INT_IDLE = USART_REGIDX_BIT(USART_CTL0_REG_OFFSET, 4U),          /*!< IDLE line detected interrupt */
    /* interrupt in CTL1 register */
    USART_INT_LBD = USART_REGIDX_BIT(USART_CTL1_REG_OFFSET, 6U),           /*!< LIN break detected interrupt */
    /* interrupt in CTL2 register */
    USART_INT_WU = USART_REGIDX_BIT(USART_CTL2_REG_OFFSET, 22U),           /*!< wakeup from deep-sleep mode interrupt */
    USART_INT_CTS = USART_REGIDX_BIT(USART_CTL2_REG_OFFSET, 10U),          /*!< CTS interrupt */
    USART_INT_ERR = USART_REGIDX_BIT(USART_CTL2_REG_OFFSET, 0U),           /*!< error interrupt */
    /* interrupt in FCS register */
    USART_INT_TFE = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 31U),           /*!< transmit FIFO empty interrupt */
    USART_INT_TFT = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 29U),           /*!< transmit FIFO threshold interrupt */
    USART_INT_RFT = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 27U),           /*!< receive FIFO threshold interrupt */
    USART_INT_RFF = USART_REGIDX_BIT(USART_FCS_REG_OFFSET, 9U)             /*!< receive FIFO full interrupt */
}usart_interrupt_enum;
```

### 342 行

```c
typedef enum {
    /* data bit level inversion */
    USART_DINV_ENABLE,                                                     /*!< data bit level inversion */
    USART_DINV_DISABLE,                                                    /*!< data bit level not inversion */
    /* TX pin level inversion */
    USART_TXPIN_ENABLE,                                                    /*!< TX pin level inversion */
    USART_TXPIN_DISABLE,                                                   /*!< TX pin level not inversion */
    /* RX pin level inversion */
    USART_RXPIN_ENABLE,                                                    /*!< RX pin level inversion */
    USART_RXPIN_DISABLE,                                                   /*!< RX pin level not inversion */
    /* swap TX/RX pins */
    USART_SWAP_ENABLE,                                                     /*!< swap TX/RX pins */
    USART_SWAP_DISABLE                                                     /*!< not swap TX/RX pins */
}usart_invert_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
