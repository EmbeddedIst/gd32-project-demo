# GD32H73X 75X I2C API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_i2c.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h)。
- 实现文件：[gd32h73x_75x_i2c.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c)。

## 函数 API

提取到 62 个顶层函数声明/内联函数。

### `i2c_deinit`

```c
void i2c_deinit(uint32_t i2c_periph);
```

**说明：** reset I2C (API_ID(0x0001U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:278](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L278)；[gd32h73x_75x_i2c.c:61](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L61)。

### `i2c_timing_config`

```c
void i2c_timing_config(uint32_t i2c_periph, uint32_t psc, uint32_t scl_dely, uint32_t sda_dely);
```

**说明：** configure the timing parameters (API_ID(0x0002U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `psc` \\[in\\]: 0-0x0000000F, timing prescaler
- `scl_dely` \\[in\\]: 0-0x0000000F, data setup time
- `sda_dely` \\[in\\]: 0-0x0000000F, data hold time
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:280](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L280)；[gd32h73x_75x_i2c.c:98](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L98)。

### `i2c_digital_noise_filter_config`

```c
void i2c_digital_noise_filter_config(uint32_t i2c_periph, uint32_t filter_length);
```

**说明：** configure digital noise filter (API_ID(0x0003U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `filter_length` \\[in\\]: the length of filter spikes only one parameter can be selected which is shown as below:
  - 取值/补充：FILTER_DISABLE: digital filter is disabled
  - 取值/补充：FILTER_LENGTH_1: digital filter is enabled and filter spikes with a length of up to 1 tI2CCLK
  - 取值/补充：FILTER_LENGTH_2: digital filter is enabled and filter spikes with a length of up to 2 tI2CCLK
  - 取值/补充：FILTER_LENGTH_3: digital filter is enabled and filter spikes with a length of up to 3 tI2CCLK
  - 取值/补充：FILTER_LENGTH_4: digital filter is enabled and filter spikes with a length of up to 4 tI2CCLK
  - 取值/补充：FILTER_LENGTH_5: digital filter is enabled and filter spikes with a length of up to 5 tI2CCLK
  - 取值/补充：FILTER_LENGTH_6: digital filter is enabled and filter spikes with a length of up to 6 tI2CCLK
  - 取值/补充：FILTER_LENGTH_7: digital filter is enabled and filter spikes with a length of up to 7 tI2CCLK
  - 取值/补充：FILTER_LENGTH_8: digital filter is enabled and filter spikes with a length of up to 8 tI2CCLK
  - 取值/补充：FILTER_LENGTH_9: digital filter is enabled and filter spikes with a length of up to 9 tI2CCLK
  - 取值/补充：FILTER_LENGTH_10: digital filter is enabled and filter spikes with a length of up to 10 tI2CCLK
  - 取值/补充：FILTER_LENGTH_11: digital filter is enabled and filter spikes with a length of up to 11 tI2CCLK
  - 取值/补充：FILTER_LENGTH_12: digital filter is enabled and filter spikes with a length of up to 12 tI2CCLK
  - 取值/补充：FILTER_LENGTH_13: digital filter is enabled and filter spikes with a length of up to 13 tI2CCLK
  - 取值/补充：FILTER_LENGTH_14: digital filter is enabled and filter spikes with a length of up to 14 tI2CCLK
  - 取值/补充：FILTER_LENGTH_15: digital filter is enabled and filter spikes with a length of up to 15 tI2CCLK
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:282](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L282)；[gd32h73x_75x_i2c.c:136](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L136)。

### `i2c_analog_noise_filter_enable`

```c
void i2c_analog_noise_filter_enable(uint32_t i2c_periph);
```

**说明：** enable analog noise filter (API_ID(0x0004U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:284](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L284)；[gd32h73x_75x_i2c.c:148](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L148)。

### `i2c_analog_noise_filter_disable`

```c
void i2c_analog_noise_filter_disable(uint32_t i2c_periph);
```

**说明：** disable analog noise filter (API_ID(0x0005U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:286](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L286)；[gd32h73x_75x_i2c.c:159](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L159)。

### `i2c_master_clock_config`

```c
void i2c_master_clock_config(uint32_t i2c_periph, uint32_t sclh, uint32_t scll);
```

**说明：** configure the SCL high and low period of clock in master mode (API_ID(0x0006U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `sclh` \\[in\\]: 0-0x000000FF, SCL high period
- `scll` \\[in\\]: 0-0x000000FF, SCL low period
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:288](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L288)；[gd32h73x_75x_i2c.c:172](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L172)。

### `i2c_master_addressing`

```c
void i2c_master_addressing(uint32_t i2c_periph, uint32_t address, uint32_t trans_direction);
```

**说明：** configure I2C slave address and transfer direction in master mode (API_ID(0x0007U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `address` \\[in\\]: 0-0x3FF except reserved address, I2C slave address to be sent
- `trans_direction` \\[in\\]: I2C transfer direction in master mode only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_MASTER_TRANSMIT: master transmit
  - 取值/补充：I2C_MASTER_RECEIVE: master receive
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:290](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L290)；[gd32h73x_75x_i2c.c:195](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L195)。

### `i2c_address10_header_enable`

```c
void i2c_address10_header_enable(uint32_t i2c_periph);
```

**说明：** 10-bit address header executes read direction only in master receive mode (API_ID(0x0008U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:294](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L294)；[gd32h73x_75x_i2c.c:211](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L211)。

### `i2c_address10_header_disable`

```c
void i2c_address10_header_disable(uint32_t i2c_periph);
```

**说明：** 10-bit address header executes complete sequence in master receive mode (API_ID(0x0009U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:296](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L296)；[gd32h73x_75x_i2c.c:222](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L222)。

### `i2c_address10_enable`

```c
void i2c_address10_enable(uint32_t i2c_periph);
```

**说明：** enable 10-bit addressing mode in master mode (API_ID(0x000AU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:298](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L298)；[gd32h73x_75x_i2c.c:233](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L233)。

### `i2c_address10_disable`

```c
void i2c_address10_disable(uint32_t i2c_periph);
```

**说明：** disable 10-bit addressing mode in master mode (API_ID(0x000BU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:300](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L300)；[gd32h73x_75x_i2c.c:244](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L244)。

### `i2c_automatic_end_enable`

```c
void i2c_automatic_end_enable(uint32_t i2c_periph);
```

**说明：** enable I2C automatic end mode in master mode (API_ID(0x000CU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:302](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L302)；[gd32h73x_75x_i2c.c:255](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L255)。

### `i2c_automatic_end_disable`

```c
void i2c_automatic_end_disable(uint32_t i2c_periph);
```

**说明：** disable I2C automatic end mode in master mode (API_ID(0x000DU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:304](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L304)；[gd32h73x_75x_i2c.c:266](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L266)。

### `i2c_slave_response_to_gcall_enable`

```c
void i2c_slave_response_to_gcall_enable(uint32_t i2c_periph);
```

**说明：** enable the response to a general call (API_ID(0x000EU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:306](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L306)；[gd32h73x_75x_i2c.c:277](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L277)。

### `i2c_slave_response_to_gcall_disable`

```c
void i2c_slave_response_to_gcall_disable(uint32_t i2c_periph);
```

**说明：** disable the response to a general call (API_ID(0x000FU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:308](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L308)；[gd32h73x_75x_i2c.c:288](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L288)。

### `i2c_stretch_scl_low_enable`

```c
void i2c_stretch_scl_low_enable(uint32_t i2c_periph);
```

**说明：** enable to stretch SCL low when data is not ready in slave mode (API_ID(0x0010U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:310](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L310)；[gd32h73x_75x_i2c.c:299](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L299)。

### `i2c_stretch_scl_low_disable`

```c
void i2c_stretch_scl_low_disable(uint32_t i2c_periph);
```

**说明：** disable to stretch SCL low when data is not ready in slave mode (API_ID(0x0011U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:312](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L312)；[gd32h73x_75x_i2c.c:310](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L310)。

### `i2c_address_config`

```c
void i2c_address_config(uint32_t i2c_periph, uint32_t address, uint32_t addr_format);
```

**说明：** configure I2C slave address (API_ID(0x0012U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `address` \\[in\\]: I2C address
- `addr_format` \\[in\\]: 7 bits or 10 bits only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_ADDFORMAT_7BITS: address format is 7 bits
  - 取值/补充：I2C_ADDFORMAT_10BITS: address format is 10 bits
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:314](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L314)；[gd32h73x_75x_i2c.c:326](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L326)。

### `i2c_address_bit_compare_config`

```c
void i2c_address_bit_compare_config(uint32_t i2c_periph, uint32_t compare_bits);
```

**说明：** define which bits of ADDRESS\\[7:1\\] need to compare with the incoming address byte (API_ID(0x0013U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `compare_bits` \\[in\\]: the bits need to compare one or more parameters can be selected which are shown as below:
  - 取值/补充：ADDRESS_BIT1_COMPARE: address bit1 needs compare
  - 取值/补充：ADDRESS_BIT2_COMPARE: address bit2 needs compare
  - 取值/补充：ADDRESS_BIT3_COMPARE: address bit3 needs compare
  - 取值/补充：ADDRESS_BIT4_COMPARE: address bit4 needs compare
  - 取值/补充：ADDRESS_BIT5_COMPARE: address bit5 needs compare
  - 取值/补充：ADDRESS_BIT6_COMPARE: address bit6 needs compare
  - 取值/补充：ADDRESS_BIT7_COMPARE: address bit7 needs compare
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:316](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L316)；[gd32h73x_75x_i2c.c:350](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L350)。

### `i2c_address_disable`

```c
void i2c_address_disable(uint32_t i2c_periph);
```

**说明：** disable I2C address in slave mode (API_ID(0x0014U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:318](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L318)；[gd32h73x_75x_i2c.c:362](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L362)。

### `i2c_second_address_config`

```c
void i2c_second_address_config(uint32_t i2c_periph, uint32_t address, uint32_t addr_mask);
```

**说明：** configure I2C second slave address (API_ID(0x0015U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `address` \\[in\\]: I2C address
- `addr_mask` \\[in\\]: the bits not need to compare only one parameter can be selected which is shown as below:
  - 取值/补充：ADDRESS2_NO_MASK: no mask, all the bits must be compared
  - 取值/补充：ADDRESS2_MASK_BIT1: ADDRESS2\\[1\\] is masked, only ADDRESS2\\[7:2\\] are compared
  - 取值/补充：ADDRESS2_MASK_BIT1_2: ADDRESS2\\[2:1\\] is masked, only ADDRESS2\\[7:3\\] are compared
  - 取值/补充：ADDRESS2_MASK_BIT1_3: ADDRESS2\\[3:1\\] is masked, only ADDRESS2\\[7:4\\] are compared
  - 取值/补充：ADDRESS2_MASK_BIT1_4: ADDRESS2\\[4:1\\] is masked, only ADDRESS2\\[7:5\\] are compared
  - 取值/补充：ADDRESS2_MASK_BIT1_5: ADDRESS2\\[5:1\\] is masked, only ADDRESS2\\[7:6\\] are compared
  - 取值/补充：ADDRESS2_MASK_BIT1_6: ADDRESS2\\[6:1\\] is masked, only ADDRESS2\\[7\\] are compared
  - 取值/补充：ADDRESS2_MASK_ALL: all the ADDRESS2\\[7:1\\] bits are masked
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:320](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L320)；[gd32h73x_75x_i2c.c:384](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L384)。

### `i2c_second_address_disable`

```c
void i2c_second_address_disable(uint32_t i2c_periph);
```

**说明：** disable I2C second address in slave mode (API_ID(0x0016U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:322](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L322)；[gd32h73x_75x_i2c.c:403](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L403)。

### `i2c_received_address_get`

```c
uint32_t i2c_received_address_get(uint32_t i2c_periph);
```

**说明：** get received match address in slave mode (API_ID(0x0017U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- uint32_t: received match address

定义位置：[gd32h73x_75x_i2c.h:324](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L324)；[gd32h73x_75x_i2c.c:414](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L414)。

### `i2c_slave_byte_control_enable`

```c
void i2c_slave_byte_control_enable(uint32_t i2c_periph);
```

**说明：** enable slave byte control (API_ID(0x0018U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:326](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L326)；[gd32h73x_75x_i2c.c:427](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L427)。

### `i2c_slave_byte_control_disable`

```c
void i2c_slave_byte_control_disable(uint32_t i2c_periph);
```

**说明：** disable slave byte control (API_ID(0x0019U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:328](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L328)；[gd32h73x_75x_i2c.c:438](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L438)。

### `i2c_nack_enable`

```c
void i2c_nack_enable(uint32_t i2c_periph);
```

**说明：** generate a NACK in slave mode (API_ID(0x001AU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:330](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L330)；[gd32h73x_75x_i2c.c:449](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L449)。

### `i2c_wakeup_from_deepsleep_enable`

```c
void i2c_wakeup_from_deepsleep_enable(uint32_t i2c_periph);
```

**说明：** enable wakeup from sleep/deep-sleep mode (API_ID(0x001BU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:332](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L332)；[gd32h73x_75x_i2c.c:460](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L460)。

### `i2c_wakeup_from_deepsleep_disable`

```c
void i2c_wakeup_from_deepsleep_disable(uint32_t i2c_periph);
```

**说明：** disable wakeup from sleep/deep-sleep mode (API_ID(0x001CU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:334](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L334)；[gd32h73x_75x_i2c.c:471](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L471)。

### `i2c_enable`

```c
void i2c_enable(uint32_t i2c_periph);
```

**说明：** enable I2C (API_ID(0x001DU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:336](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L336)；[gd32h73x_75x_i2c.c:482](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L482)。

### `i2c_disable`

```c
void i2c_disable(uint32_t i2c_periph);
```

**说明：** disable I2C (API_ID(0x001EU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:338](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L338)；[gd32h73x_75x_i2c.c:493](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L493)。

### `i2c_start_on_bus`

```c
void i2c_start_on_bus(uint32_t i2c_periph);
```

**说明：** generate a START condition on I2C bus (API_ID(0x001FU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:340](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L340)；[gd32h73x_75x_i2c.c:504](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L504)。

### `i2c_stop_on_bus`

```c
void i2c_stop_on_bus(uint32_t i2c_periph);
```

**说明：** generate a STOP condition on I2C bus (API_ID(0x0020U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:342](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L342)；[gd32h73x_75x_i2c.c:515](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L515)。

### `i2c_data_transmit`

```c
void i2c_data_transmit(uint32_t i2c_periph, uint32_t data);
```

**说明：** I2C transmit data (API_ID(0x0021U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `data` \\[in\\]: data to be transmitted
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:344](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L344)；[gd32h73x_75x_i2c.c:527](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L527)。

### `i2c_data_receive`

```c
uint32_t i2c_data_receive(uint32_t i2c_periph);
```

**说明：** I2C receive data (API_ID(0x0022U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- uint32_t: 0x0-0xFF

定义位置：[gd32h73x_75x_i2c.h:346](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L346)；[gd32h73x_75x_i2c.c:538](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L538)。

### `i2c_reload_enable`

```c
void i2c_reload_enable(uint32_t i2c_periph);
```

**说明：** enable I2C reload mode (API_ID(0x0023U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:348](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L348)；[gd32h73x_75x_i2c.c:551](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L551)。

### `i2c_reload_disable`

```c
void i2c_reload_disable(uint32_t i2c_periph);
```

**说明：** disable I2C reload mode (API_ID(0x0024U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:350](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L350)；[gd32h73x_75x_i2c.c:562](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L562)。

### `i2c_transfer_byte_number_config`

```c
void i2c_transfer_byte_number_config(uint32_t i2c_periph, uint8_t byte_number);
```

**说明：** configure number of bytes to be transferred (API_ID(0x0025U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `byte_number` \\[in\\]: 0x0-0xFF, number of bytes to be transferred
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:352](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L352)；[gd32h73x_75x_i2c.c:574](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L574)。

### `i2c_dma_enable`

```c
void i2c_dma_enable(uint32_t i2c_periph, uint8_t dma);
```

**说明：** enable I2C DMA for transmission or reception (API_ID(0x0026U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `dma` \\[in\\]: I2C DMA only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_DMA_TRANSMIT: transmit data using DMA
  - 取值/补充：I2C_DMA_RECEIVE: receive data using DMA
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:354](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L354)；[gd32h73x_75x_i2c.c:590](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L590)。

### `i2c_dma_disable`

```c
void i2c_dma_disable(uint32_t i2c_periph, uint8_t dma);
```

**说明：** disable I2C DMA for transmission or reception (API_ID(0x0027U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `dma` \\[in\\]: I2C DMA only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_DMA_TRANSMIT: transmit data using DMA
  - 取值/补充：I2C_DMA_RECEIVE: receive data using DMA
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:356](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L356)；[gd32h73x_75x_i2c.c:611](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L611)。

### `i2c_pec_transfer`

```c
void i2c_pec_transfer(uint32_t i2c_periph);
```

**说明：** I2C transfers PEC value (API_ID(0x0028U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:358](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L358)；[gd32h73x_75x_i2c.c:628](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L628)。

### `i2c_pec_enable`

```c
void i2c_pec_enable(uint32_t i2c_periph);
```

**说明：** enable I2C PEC calculation (API_ID(0x0029U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:360](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L360)；[gd32h73x_75x_i2c.c:639](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L639)。

### `i2c_pec_disable`

```c
void i2c_pec_disable(uint32_t i2c_periph);
```

**说明：** disable I2C PEC calculation (API_ID(0x002AU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:362](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L362)；[gd32h73x_75x_i2c.c:650](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L650)。

### `i2c_pec_value_get`

```c
uint32_t i2c_pec_value_get(uint32_t i2c_periph);
```

**说明：** get packet error checking value (API_ID(0x002BU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- uint32_t: 0x0-0xFF

定义位置：[gd32h73x_75x_i2c.h:364](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L364)；[gd32h73x_75x_i2c.c:661](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L661)。

### `i2c_smbus_alert_enable`

```c
void i2c_smbus_alert_enable(uint32_t i2c_periph);
```

**说明：** enable SMBus alert (API_ID(0x002CU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:366](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L366)；[gd32h73x_75x_i2c.c:674](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L674)。

### `i2c_smbus_alert_disable`

```c
void i2c_smbus_alert_disable(uint32_t i2c_periph);
```

**说明：** disable SMBus alert (API_ID(0x002DU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:368](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L368)；[gd32h73x_75x_i2c.c:685](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L685)。

### `i2c_smbus_default_addr_enable`

```c
void i2c_smbus_default_addr_enable(uint32_t i2c_periph);
```

**说明：** enable SMBus device default address (API_ID(0x002EU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:370](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L370)；[gd32h73x_75x_i2c.c:696](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L696)。

### `i2c_smbus_default_addr_disable`

```c
void i2c_smbus_default_addr_disable(uint32_t i2c_periph);
```

**说明：** disable SMBus device default address (API_ID(0x002FU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:372](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L372)；[gd32h73x_75x_i2c.c:707](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L707)。

### `i2c_smbus_host_addr_enable`

```c
void i2c_smbus_host_addr_enable(uint32_t i2c_periph);
```

**说明：** enable SMBus host address (API_ID(0x0030U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:374](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L374)；[gd32h73x_75x_i2c.c:718](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L718)。

### `i2c_smbus_host_addr_disable`

```c
void i2c_smbus_host_addr_disable(uint32_t i2c_periph);
```

**说明：** disable SMBus host address (API_ID(0x0031U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:376](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L376)；[gd32h73x_75x_i2c.c:729](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L729)。

### `i2c_extended_clock_timeout_enable`

```c
void i2c_extended_clock_timeout_enable(uint32_t i2c_periph);
```

**说明：** enable extended clock timeout detection (API_ID(0x0032U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:378](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L378)；[gd32h73x_75x_i2c.c:740](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L740)。

### `i2c_extended_clock_timeout_disable`

```c
void i2c_extended_clock_timeout_disable(uint32_t i2c_periph);
```

**说明：** disable extended clock timeout detection (API_ID(0x0033U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:380](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L380)；[gd32h73x_75x_i2c.c:751](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L751)。

### `i2c_clock_timeout_enable`

```c
void i2c_clock_timeout_enable(uint32_t i2c_periph);
```

**说明：** enable clock timeout detection (API_ID(0x0034U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:382](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L382)；[gd32h73x_75x_i2c.c:762](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L762)。

### `i2c_clock_timeout_disable`

```c
void i2c_clock_timeout_disable(uint32_t i2c_periph);
```

**说明：** disable clock timeout detection (API_ID(0x0035U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:384](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L384)；[gd32h73x_75x_i2c.c:773](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L773)。

### `i2c_bus_timeout_b_config`

```c
void i2c_bus_timeout_b_config(uint32_t i2c_periph, uint32_t timeout);
```

**说明：** configure bus timeout B (API_ID(0x0036U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `timeout` \\[in\\]: bus timeout B
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:386](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L386)；[gd32h73x_75x_i2c.c:785](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L785)。

### `i2c_bus_timeout_a_config`

```c
void i2c_bus_timeout_a_config(uint32_t i2c_periph, uint32_t timeout);
```

**说明：** configure bus timeout A (API_ID(0x0037U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `timeout` \\[in\\]: bus timeout A
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:388](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L388)；[gd32h73x_75x_i2c.c:798](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L798)。

### `i2c_idle_clock_timeout_config`

```c
void i2c_idle_clock_timeout_config(uint32_t i2c_periph, uint32_t timeout);
```

**说明：** configure idle clock timeout detection (API_ID(0x0038U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `timeout` \\[in\\]: idle clock timeout detection mode
  - 取值/补充：BUSTOA_DETECT_SCL_LOW: BUSTOA is used to detect SCL low timeout
  - 取值/补充：BUSTOA_DETECT_IDLE: BUSTOA is used to detect both SCL and SDA high timeout when the bus is idle
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:390](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L390)；[gd32h73x_75x_i2c.c:813](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L813)。

### `i2c_flag_get`

```c
FlagStatus i2c_flag_get(uint32_t i2c_periph, uint32_t flag);
```

**说明：** get i2c flag status (API_ID(0x0039U))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `flag` \\[in\\]: I2C flags only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_FLAG_TBE: I2C_TDATA is empty during transmitting
  - 取值/补充：I2C_FLAG_TI: transmit interrupt
  - 取值/补充：I2C_FLAG_RBNE: I2C_RDATA is not empty during receiving
  - 取值/补充：I2C_FLAG_ADDSEND: address received matches in slave mode
  - 取值/补充：I2C_FLAG_NACK: not acknowledge flag
  - 取值/补充：I2C_FLAG_STPDET: STOP condition detected in slave mode
  - 取值/补充：I2C_FLAG_TC: transfer complete in master mode
  - 取值/补充：I2C_FLAG_TCR: transfer complete reload
  - 取值/补充：I2C_FLAG_BERR: bus error
  - 取值/补充：I2C_FLAG_LOSTARB: arbitration Lost
  - 取值/补充：I2C_FLAG_OUERR: overrun/underrun error in slave mode
  - 取值/补充：I2C_FLAG_PECERR: PEC error
  - 取值/补充：I2C_FLAG_TIMEOUT: timeout flag
  - 取值/补充：I2C_FLAG_SMBALT: SMBus alert
  - 取值/补充：I2C_FLAG_I2CBSY: busy flag
  - 取值/补充：I2C_FLAG_TR: whether the I2C is a transmitter or a receiver in slave mode
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_i2c.h:394](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L394)；[gd32h73x_75x_i2c.c:843](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L843)。

### `i2c_flag_clear`

```c
void i2c_flag_clear(uint32_t i2c_periph, uint32_t flag);
```

**说明：** clear i2c flag status (API_ID(0x003AU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `flag` \\[in\\]: I2C flags one or more parameters can be selected which are shown as below:
  - 取值/补充：I2C_FLAG_ADDSEND: address received matches in slave mode
  - 取值/补充：I2C_FLAG_NACK: not acknowledge flag
  - 取值/补充：I2C_FLAG_STPDET: STOP condition detected in slave mode
  - 取值/补充：I2C_FLAG_BERR: bus error
  - 取值/补充：I2C_FLAG_LOSTARB: arbitration Lost
  - 取值/补充：I2C_FLAG_OUERR: overrun/underrun error in slave mode
  - 取值/补充：I2C_FLAG_PECERR: PEC error
  - 取值/补充：I2C_FLAG_TIMEOUT: timeout flag
  - 取值/补充：I2C_FLAG_SMBALT: SMBus Alert
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:396](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L396)；[gd32h73x_75x_i2c.c:873](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L873)。

### `i2c_interrupt_enable`

```c
void i2c_interrupt_enable(uint32_t i2c_periph, uint32_t interrupt);
```

**说明：** enable i2c interrupt (API_ID(0x003BU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `interrupt` \\[in\\]: I2C interrupts one or more parameters can be selected which are shown as below:
  - 取值/补充：I2C_INT_ERR: error interrupt
  - 取值/补充：I2C_INT_TC: transfer complete interrupt
  - 取值/补充：I2C_INT_STPDET: stop detection interrupt
  - 取值/补充：I2C_INT_NACK: not acknowledge received interrupt
  - 取值/补充：I2C_INT_ADDM: address match interrupt
  - 取值/补充：I2C_INT_RBNE: receive interrupt
  - 取值/补充：I2C_INT_TI: transmit interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:398](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L398)；[gd32h73x_75x_i2c.c:893](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L893)。

### `i2c_interrupt_disable`

```c
void i2c_interrupt_disable(uint32_t i2c_periph, uint32_t interrupt);
```

**说明：** disable i2c interrupt (API_ID(0x003CU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `interrupt` \\[in\\]: I2C interrupts one or more parameters can be selected which are shown as below:
  - 取值/补充：I2C_INT_ERR: error interrupt
  - 取值/补充：I2C_INT_TC: transfer complete interrupt
  - 取值/补充：I2C_INT_STPDET: stop detection interrupt
  - 取值/补充：I2C_INT_NACK: not acknowledge received interrupt
  - 取值/补充：I2C_INT_ADDM: address match interrupt
  - 取值/补充：I2C_INT_RBNE: receive interrupt
  - 取值/补充：I2C_INT_TI: transmit interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:400](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L400)；[gd32h73x_75x_i2c.c:913](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L913)。

### `i2c_interrupt_flag_get`

```c
FlagStatus i2c_interrupt_flag_get(uint32_t i2c_periph, i2c_interrupt_flag_enum int_flag);
```

**说明：** get i2c interrupt flag status (API_ID(0x003DU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `int_flag` \\[in\\]: I2C interrupt flags only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_INT_FLAG_TI: transmit interrupt flag
  - 取值/补充：I2C_INT_FLAG_RBNE: I2C_RDATA is not empty during receiving interrupt flag
  - 取值/补充：I2C_INT_FLAG_ADDSEND: address received matches in slave mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_NACK: not acknowledge interrupt flag
  - 取值/补充：I2C_INT_FLAG_STPDET: stop condition detected in slave mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_TC: transfer complete in master mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_TCR: transfer complete reload interrupt flag
  - 取值/补充：I2C_INT_FLAG_BERR: bus error interrupt flag
  - 取值/补充：I2C_INT_FLAG_LOSTARB: arbitration lost interrupt flag
  - 取值/补充：I2C_INT_FLAG_OUERR: overrun/underrun error in slave mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_PECERR: PEC error interrupt flag
  - 取值/补充：I2C_INT_FLAG_TIMEOUT: timeout interrupt flag
  - 取值/补充：I2C_INT_FLAG_SMBALT: SMBus Alert interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_i2c.h:402](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L402)；[gd32h73x_75x_i2c.c:939](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L939)。

### `i2c_interrupt_flag_clear`

```c
void i2c_interrupt_flag_clear(uint32_t i2c_periph, i2c_interrupt_flag_enum int_flag);
```

**说明：** clear i2c interrupt flag status (API_ID(0x003EU))
**参数：**
- `i2c_periph` \\[in\\]: I2Cx(x=0,1,2,3)
- `int_flag` \\[in\\]: I2C interrupt flags only one parameter can be selected which is shown as below:
  - 取值/补充：I2C_INT_FLAG_ADDSEND: address received matches in slave mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_NACK: not acknowledge interrupt flag
  - 取值/补充：I2C_INT_FLAG_STPDET: stop condition detected in slave mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_BERR: bus error interrupt flag
  - 取值/补充：I2C_INT_FLAG_LOSTARB: arbitration lost interrupt flag
  - 取值/补充：I2C_INT_FLAG_OUERR: overrun/underrun error in slave mode interrupt flag
  - 取值/补充：I2C_INT_FLAG_PECERR: PEC error interrupt flag
  - 取值/补充：I2C_INT_FLAG_TIMEOUT: timeout interrupt flag
  - 取值/补充：I2C_INT_FLAG_SMBALT: SMBus Alert interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_i2c.h:404](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L404)；[gd32h73x_75x_i2c.c:974](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_i2c.c#L974)。

## 宏、寄存器与常量

共 165 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `I2C0` | `I2C_BASE` | I2C0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L41) |
| `I2C1` | `(I2C_BASE + 0x00000400U)` | I2C1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L42) |
| `I2C2` | `(I2C_BASE + 0x00006C00U)` | I2C2 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L43) |
| `I2C3` | `(I2C_BASE + 0x00000800U)` | I2C3 base address | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L44) |
| `I2C_CTL0(i2cx)` | `REG32((i2cx) + 0x00000000U)` | I2C control register 0 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L47) |
| `I2C_CTL1(i2cx)` | `REG32((i2cx) + 0x00000004U)` | I2C control register 1 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L48) |
| `I2C_SADDR0(i2cx)` | `REG32((i2cx) + 0x00000008U)` | I2C slave address register 0 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L49) |
| `I2C_SADDR1(i2cx)` | `REG32((i2cx) + 0x0000000CU)` | I2C slave address register 1 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L50) |
| `I2C_TIMING(i2cx)` | `REG32((i2cx) + 0x00000010U)` | I2C timing register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L51) |
| `I2C_TIMEOUT(i2cx)` | `REG32((i2cx) + 0x00000014U)` | I2C timeout register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L52) |
| `I2C_STAT(i2cx)` | `REG32((i2cx) + 0x00000018U)` | I2C status register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L53) |
| `I2C_STATC(i2cx)` | `REG32((i2cx) + 0x0000001CU)` | I2C status clear register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L54) |
| `I2C_PEC(i2cx)` | `REG32((i2cx) + 0x00000020U)` | I2C PEC register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L55) |
| `I2C_RDATA(i2cx)` | `REG32((i2cx) + 0x00000024U)` | I2C receive data register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L56) |
| `I2C_TDATA(i2cx)` | `REG32((i2cx) + 0x00000028U)` | I2C transmit data register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L57) |
| `I2C_CTL2(i2cx)` | `REG32((i2cx) + 0x00000090U)` | I2C control register 2 | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L58) |
| `I2C_CTL0_I2CEN` | `BIT(0)` | I2C peripheral enable | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L62) |
| `I2C_CTL0_TIE` | `BIT(1)` | transmit interrupt enable | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L63) |
| `I2C_CTL0_RBNEIE` | `BIT(2)` | receive interrupt enable | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L64) |
| `I2C_CTL0_ADDMIE` | `BIT(3)` | address match interrupt enable in slave mode | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L65) |
| `I2C_CTL0_NACKIE` | `BIT(4)` | not acknowledge received interrupt enable | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L66) |
| `I2C_CTL0_STPDETIE` | `BIT(5)` | stop detection interrupt enable | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L67) |
| `I2C_CTL0_TCIE` | `BIT(6)` | transfer complete interrupt enable | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L68) |
| `I2C_CTL0_ERRIE` | `BIT(7)` | error interrupt enable | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L69) |
| `I2C_CTL0_DNF` | `BITS(8,11)` | digital noise filter | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L70) |
| `I2C_CTL0_ANOFF` | `BIT(12)` | analog noise filter | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L71) |
| `I2C_CTL0_DENT` | `BIT(14)` | DMA enable for transmission | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L72) |
| `I2C_CTL0_DENR` | `BIT(15)` | DMA enable for reception | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L73) |
| `I2C_CTL0_SBCTL` | `BIT(16)` | slave byte control | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L74) |
| `I2C_CTL0_SS` | `BIT(17)` | whether to stretch SCL low when data is not ready in slave mode | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L75) |
| `I2C_CTL0_WUEN` | `BIT(18)` | wakeup from sleep/deep-sleep mode enable | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L76) |
| `I2C_CTL0_GCEN` | `BIT(19)` | whether or not to response to a general call (0x00) | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L77) |
| `I2C_CTL0_SMBHAEN` | `BIT(20)` | SMBus host address enable | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L78) |
| `I2C_CTL0_SMBDAEN` | `BIT(21)` | SMBus device default address enable | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L79) |
| `I2C_CTL0_SMBALTEN` | `BIT(22)` | SMBus alert enable | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L80) |
| `I2C_CTL0_PECEN` | `BIT(23)` | PEC calculation switch | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L81) |
| `I2C_CTL1_SADDRESS` | `BITS(0,9)` | slave address to be sent | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L84) |
| `I2C_CTL1_TRDIR` | `BIT(10)` | transfer direction in master mode | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L85) |
| `I2C_CTL1_ADD10EN` | `BIT(11)` | 10-bit addressing mode enable in master mode | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L86) |
| `I2C_CTL1_HEAD10R` | `BIT(12)` | 10-bit address header executes read direction only in master receive mode | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L87) |
| `I2C_CTL1_START` | `BIT(13)` | generate a START condition on I2C bus | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L88) |
| `I2C_CTL1_STOP` | `BIT(14)` | generate a STOP condition on I2C bus | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L89) |
| `I2C_CTL1_NACKEN` | `BIT(15)` | generate NACK in slave mode | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L90) |
| `I2C_CTL1_BYTENUM` | `BITS(16,23)` | number of bytes to be transferred | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L91) |
| `I2C_CTL1_RELOAD` | `BIT(24)` | reload mode enable | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L92) |
| `I2C_CTL1_AUTOEND` | `BIT(25)` | automatic end mode in master mode | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L93) |
| `I2C_CTL1_PECTRANS` | `BIT(26)` | PEC transfer | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L94) |
| `I2C_SADDR0_ADDRESS0` | `BIT(0)` | bit 0 of a 10-bit address | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L97) |
| `I2C_SADDR0_ADDRESS` | `BITS(1,7)` | 7-bit address or bits 7:1 of a 10-bit address | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L98) |
| `I2C_SADDR0_ADDRESS_H` | `BITS(8,9)` | highest two bits of a 10-bit address | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L99) |
| `I2C_SADDR0_ADDFORMAT` | `BIT(10)` | address mode for the I2C slave | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L100) |
| `I2C_SADDR0_ADDRESSEN` | `BIT(15)` | I2C address enable | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L101) |
| `I2C_SADDR1_ADDRESS2` | `BITS(1,7)` | second I2C address for the slave | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L104) |
| `I2C_SADDR1_ADDMSK2` | `BITS(8,10)` | ADDRESS2\\[7:1\\] mask | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L105) |
| `I2C_SADDR1_ADDRESS2EN` | `BIT(15)` | second I2C address enable | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L106) |
| `I2C_TIMING_SCLL` | `BITS(0,7)` | SCL low period | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L109) |
| `I2C_TIMING_SCLH` | `BITS(8,15)` | SCL high period | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L110) |
| `I2C_TIMING_SDADELY` | `BITS(16,19)` | data hold time | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L111) |
| `I2C_TIMING_SCLDELY` | `BITS(20,23)` | data setup time | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L112) |
| `I2C_TIMING_PSC` | `BITS(28,31)` | timing prescaler | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L113) |
| `I2C_TIMEOUT_BUSTOA` | `BITS(0,11)` | bus timeout A | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L116) |
| `I2C_TIMEOUT_TOIDLE` | `BIT(12)` | idle clock timeout detection | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L117) |
| `I2C_TIMEOUT_TOEN` | `BIT(15)` | clock timeout detection enable | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L118) |
| `I2C_TIMEOUT_BUSTOB` | `BITS(16,27)` | bus timeout B | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L119) |
| `I2C_TIMEOUT_EXTOEN` | `BIT(31)` | extended clock timeout detection enable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L120) |
| `I2C_STAT_TBE` | `BIT(0)` | I2C_TDATA is empty during transmitting | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L123) |
| `I2C_STAT_TI` | `BIT(1)` | transmit interrupt | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L124) |
| `I2C_STAT_RBNE` | `BIT(2)` | I2C_RDATA is not empty during receiving | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L125) |
| `I2C_STAT_ADDSEND` | `BIT(3)` | address received matches in slave mode | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L126) |
| `I2C_STAT_NACK` | `BIT(4)` | not acknowledge flag | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L127) |
| `I2C_STAT_STPDET` | `BIT(5)` | STOP condition detected in slave mode | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L128) |
| `I2C_STAT_TC` | `BIT(6)` | transfer complete in master mode | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L129) |
| `I2C_STAT_TCR` | `BIT(7)` | transfer complete reload | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L130) |
| `I2C_STAT_BERR` | `BIT(8)` | bus error | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L131) |
| `I2C_STAT_LOSTARB` | `BIT(9)` | arbitration lost | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L132) |
| `I2C_STAT_OUERR` | `BIT(10)` | overrun/underrun error in slave mode | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L133) |
| `I2C_STAT_PECERR` | `BIT(11)` | PEC error | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L134) |
| `I2C_STAT_TIMEOUT` | `BIT(12)` | timeout flag | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L135) |
| `I2C_STAT_SMBALT` | `BIT(13)` | SMBus alert | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L136) |
| `I2C_STAT_I2CBSY` | `BIT(15)` | busy flag | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L137) |
| `I2C_STAT_TR` | `BIT(16)` | whether the I2C is a transmitter or a receiver in slave mode | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L138) |
| `I2C_STAT_READDR` | `BITS(17,23)` | received match address in slave mode | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L139) |
| `I2C_STATC_ADDSENDC` | `BIT(3)` | ADDSEND flag clear | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L142) |
| `I2C_STATC_NACKC` | `BIT(4)` | not acknowledge flag clear | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L143) |
| `I2C_STATC_STPDETC` | `BIT(5)` | STPDET flag clear | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L144) |
| `I2C_STATC_BERRC` | `BIT(8)` | bus error flag clear | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L145) |
| `I2C_STATC_LOSTARBC` | `BIT(9)` | arbitration Lost flag clear | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L146) |
| `I2C_STATC_OUERRC` | `BIT(10)` | overrun/underrun flag clear | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L147) |
| `I2C_STATC_PECERRC` | `BIT(11)` | PEC error flag clear | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L148) |
| `I2C_STATC_TIMEOUTC` | `BIT(12)` | TIMEOUT flag clear | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L149) |
| `I2C_STATC_SMBALTC` | `BIT(13)` | SMBus alert flag clear | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L150) |
| `I2C_PEC_PECV` | `BITS(0,7)` | Packet Error Checking Value that calculated by hardware when PEC is enabled | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L153) |
| `I2C_RDATA_RDATA` | `BITS(0,7)` | receive data value | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L156) |
| `I2C_TDATA_TDATA` | `BITS(0,7)` | transmit data value | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L159) |
| `I2C_CTL2_ADDM` | `BITS(9,15)` | address bits compare select | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L162) |
| `I2C_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L166) |
| `I2C_REG_VAL(i2cx, offset)` | `(REG32((i2cx) + (((uint32_t)(offset) & 0x0000FFFFU) >> 6)))` | — | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L167) |
| `I2C_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L168) |
| `I2C_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L169) |
| `I2C_REG_VAL2(i2cx, offset)` | `(REG32((i2cx) + ((uint32_t)(offset) >> 22)))` | — | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L171) |
| `I2C_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L172) |
| `I2C_CTL0_REG_OFFSET` | `((uint32_t)0x00000000U)` | CTL0 register offset | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L175) |
| `I2C_STAT_REG_OFFSET` | `((uint32_t)0x00000018U)` | STAT register offset | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L176) |
| `I2C_DMA_TRANSMIT` | `((uint32_t)0x00000000U)` | I2C transmit data use DMA | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L196) |
| `I2C_DMA_RECEIVE` | `((uint32_t)0x00000001U)` | I2C receive data use DMA | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L197) |
| `I2C_INT_ERR` | `I2C_CTL0_ERRIE` | error interrupt enable | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L200) |
| `I2C_INT_TC` | `I2C_CTL0_TCIE` | transfer complete interrupt enable | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L201) |
| `I2C_INT_STPDET` | `I2C_CTL0_STPDETIE` | stop detection interrupt enable | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L202) |
| `I2C_INT_NACK` | `I2C_CTL0_NACKIE` | not acknowledge received interrupt enable | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L203) |
| `I2C_INT_ADDM` | `I2C_CTL0_ADDMIE` | address match interrupt enable | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L204) |
| `I2C_INT_RBNE` | `I2C_CTL0_RBNEIE` | receive interrupt enable | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L205) |
| `I2C_INT_TI` | `I2C_CTL0_TIE` | transmit interrupt enable | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L206) |
| `I2C_MASTER_TRANSMIT` | `((uint32_t)0x00000000U)` | I2C master transmit | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L209) |
| `I2C_MASTER_RECEIVE` | `I2C_CTL1_TRDIR` | I2C master receive | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L210) |
| `I2C_ADDFORMAT_7BITS` | `((uint32_t)0x00000000U)` | address format is 7 bits | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L213) |
| `I2C_ADDFORMAT_10BITS` | `I2C_SADDR0_ADDFORMAT` | address format is 10 bits | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L214) |
| `FILTER_DISABLE` | `((uint32_t)0x00000000U)` | digital filter is disabled | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L217) |
| `FILTER_LENGTH_1` | `((uint32_t)0x00000001U)` | digital filter is enabled and filter spikes with a length of up to 1 tI2CCLK | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L218) |
| `FILTER_LENGTH_2` | `((uint32_t)0x00000002U)` | digital filter is enabled and filter spikes with a length of up to 2 tI2CCLK | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L219) |
| `FILTER_LENGTH_3` | `((uint32_t)0x00000003U)` | digital filter is enabled and filter spikes with a length of up to 3 tI2CCLK | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L220) |
| `FILTER_LENGTH_4` | `((uint32_t)0x00000004U)` | digital filter is enabled and filter spikes with a length of up to 4 tI2CCLK | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L221) |
| `FILTER_LENGTH_5` | `((uint32_t)0x00000005U)` | digital filter is enabled and filter spikes with a length of up to 5 tI2CCLK | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L222) |
| `FILTER_LENGTH_6` | `((uint32_t)0x00000006U)` | digital filter is enabled and filter spikes with a length of up to 6 tI2CCLK | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L223) |
| `FILTER_LENGTH_7` | `((uint32_t)0x00000007U)` | digital filter is enabled and filter spikes with a length of up to 7 tI2CCLK | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L224) |
| `FILTER_LENGTH_8` | `((uint32_t)0x00000008U)` | digital filter is enabled and filter spikes with a length of up to 8 tI2CCLK | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L225) |
| `FILTER_LENGTH_9` | `((uint32_t)0x00000009U)` | digital filter is enabled and filter spikes with a length of up to 9 tI2CCLK | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L226) |
| `FILTER_LENGTH_10` | `((uint32_t)0x0000000AU)` | digital filter is enabled and filter spikes with a length of up to 10 tI2CCLK | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L227) |
| `FILTER_LENGTH_11` | `((uint32_t)0x0000000BU)` | digital filter is enabled and filter spikes with a length of up to 11 tI2CCLK | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L228) |
| `FILTER_LENGTH_12` | `((uint32_t)0x0000000CU)` | digital filter is enabled and filter spikes with a length of up to 12 tI2CCLK | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L229) |
| `FILTER_LENGTH_13` | `((uint32_t)0x0000000DU)` | digital filter is enabled and filter spikes with a length of up to 13 tI2CCLK | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L230) |
| `FILTER_LENGTH_14` | `((uint32_t)0x0000000EU)` | digital filter is enabled and filter spikes with a length of up to 14 tI2CCLK | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L231) |
| `FILTER_LENGTH_15` | `((uint32_t)0x0000000FU)` | digital filter is enabled and filter spikes with a length of up to 15 tI2CCLK | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L232) |
| `ADDRESS_BIT1_COMPARE` | `((uint32_t)0x00000200U)` | address bit1 needs compare | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L235) |
| `ADDRESS_BIT2_COMPARE` | `((uint32_t)0x00000400U)` | address bit2 needs compare | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L236) |
| `ADDRESS_BIT3_COMPARE` | `((uint32_t)0x00000800U)` | address bit3 needs compare | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L237) |
| `ADDRESS_BIT4_COMPARE` | `((uint32_t)0x00001000U)` | address bit4 needs compare | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L238) |
| `ADDRESS_BIT5_COMPARE` | `((uint32_t)0x00002000U)` | address bit5 needs compare | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L239) |
| `ADDRESS_BIT6_COMPARE` | `((uint32_t)0x00004000U)` | address bit6 needs compare | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L240) |
| `ADDRESS_BIT7_COMPARE` | `((uint32_t)0x00008000U)` | address bit7 needs compare | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L241) |
| `ADDRESS2_NO_MASK` | `((uint32_t)0x00000000U)` | no mask, all the bits must be compared | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L244) |
| `ADDRESS2_MASK_BIT1` | `((uint32_t)0x00000001U)` | ADDRESS2\\[1\\] is masked, only ADDRESS2\\[7:2\\] are compared | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L245) |
| `ADDRESS2_MASK_BIT1_2` | `((uint32_t)0x00000002U)` | ADDRESS2\\[2:1\\] is masked, only ADDRESS2\\[7:3\\] are compared | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L246) |
| `ADDRESS2_MASK_BIT1_3` | `((uint32_t)0x00000003U)` | ADDRESS2\\[3:1\\] is masked, only ADDRESS2\\[7:4\\] are compared | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L247) |
| `ADDRESS2_MASK_BIT1_4` | `((uint32_t)0x00000004U)` | ADDRESS2\\[4:1\\] is masked, only ADDRESS2\\[7:5\\] are compared | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L248) |
| `ADDRESS2_MASK_BIT1_5` | `((uint32_t)0x00000005U)` | ADDRESS2\\[5:1\\] is masked, only ADDRESS2\\[7:6\\] are compared | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L249) |
| `ADDRESS2_MASK_BIT1_6` | `((uint32_t)0x00000006U)` | ADDRESS2\\[6:1\\] is masked, only ADDRESS2\\[7\\] are compared | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L250) |
| `ADDRESS2_MASK_ALL` | `((uint32_t)0x00000007U)` | all the ADDRESS2\\[7:1\\] bits are masked | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L251) |
| `BUSTOA_DETECT_SCL_LOW` | `((uint32_t)0x00000000U)` | BUSTOA is used to detect SCL low timeout | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L254) |
| `BUSTOA_DETECT_IDLE` | `I2C_TIMEOUT_TOIDLE` | BUSTOA is used to detect both SCL and SDA high timeout when the bus is idle | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L255) |
| `I2C_FLAG_TBE` | `I2C_STAT_TBE` | I2C_TDATA is empty during transmitting | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L258) |
| `I2C_FLAG_TI` | `I2C_STAT_TI` | transmit interrupt | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L259) |
| `I2C_FLAG_RBNE` | `I2C_STAT_RBNE` | I2C_RDATA is not empty during receiving | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L260) |
| `I2C_FLAG_ADDSEND` | `I2C_STAT_ADDSEND` | address received matches in slave mode | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L261) |
| `I2C_FLAG_NACK` | `I2C_STAT_NACK` | not acknowledge flag | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L262) |
| `I2C_FLAG_STPDET` | `I2C_STAT_STPDET` | STOP condition detected in slave mode | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L263) |
| `I2C_FLAG_TC` | `I2C_STAT_TC` | transfer complete in master mode | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L264) |
| `I2C_FLAG_TCR` | `I2C_STAT_TCR` | transfer complete reload | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L265) |
| `I2C_FLAG_BERR` | `I2C_STAT_BERR` | bus error | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L266) |
| `I2C_FLAG_LOSTARB` | `I2C_STAT_LOSTARB` | arbitration lost | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L267) |
| `I2C_FLAG_OUERR` | `I2C_STAT_OUERR` | overrun/underrun error in slave mode | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L268) |
| `I2C_FLAG_PECERR` | `I2C_STAT_PECERR` | PEC error | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L269) |
| `I2C_FLAG_TIMEOUT` | `I2C_STAT_TIMEOUT` | timeout flag | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L270) |
| `I2C_FLAG_SMBALT` | `I2C_STAT_SMBALT` | SMBus Alert | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L271) |
| `I2C_FLAG_I2CBSY` | `I2C_STAT_I2CBSY` | busy flag | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L272) |
| `I2C_FLAG_TR` | `I2C_STAT_TR` | whether the I2C is a transmitter or a receiver in slave mode | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_i2c.h#L273) |

## 类型定义

共 1 个 typedef 声明。

### 179 行

```c
typedef enum {
    I2C_INT_FLAG_TI      = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 1U, I2C_STAT_REG_OFFSET, 1U),          /*!< transmit interrupt flag */
    I2C_INT_FLAG_RBNE    = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 2U, I2C_STAT_REG_OFFSET, 2U),          /*!< I2C_RDATA is not empty during receiving interrupt flag */
    I2C_INT_FLAG_ADDSEND = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 3U, I2C_STAT_REG_OFFSET, 3U),          /*!< address received matches in slave mode interrupt flag */
    I2C_INT_FLAG_NACK    = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 4U, I2C_STAT_REG_OFFSET, 4U),          /*!< not acknowledge interrupt flag */
    I2C_INT_FLAG_STPDET  = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 5U, I2C_STAT_REG_OFFSET, 5U),          /*!< stop condition detected in slave mode interrupt flag */
    I2C_INT_FLAG_TC      = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 6U, I2C_STAT_REG_OFFSET, 6U),          /*!< transfer complete in master mode interrupt flag */
    I2C_INT_FLAG_TCR     = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 6U, I2C_STAT_REG_OFFSET, 7U),          /*!< transfer complete reload interrupt flag */
    I2C_INT_FLAG_BERR    = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 7U, I2C_STAT_REG_OFFSET, 8U),          /*!< bus error interrupt flag */
    I2C_INT_FLAG_LOSTARB = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 7U, I2C_STAT_REG_OFFSET, 9U),          /*!< arbitration lost interrupt flag */
    I2C_INT_FLAG_OUERR   = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 7U, I2C_STAT_REG_OFFSET, 10U),         /*!< overrun/underrun error in slave mode interrupt flag */
    I2C_INT_FLAG_PECERR  = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 7U, I2C_STAT_REG_OFFSET, 11U),         /*!< PEC error interrupt flag */
    I2C_INT_FLAG_TIMEOUT = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 7U, I2C_STAT_REG_OFFSET, 12U),         /*!< timeout interrupt flag */
    I2C_INT_FLAG_SMBALT  = I2C_REGIDX_BIT2(I2C_CTL0_REG_OFFSET, 7U, I2C_STAT_REG_OFFSET, 13U)          /*!< SMBus Alert interrupt flag */
} i2c_interrupt_flag_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
