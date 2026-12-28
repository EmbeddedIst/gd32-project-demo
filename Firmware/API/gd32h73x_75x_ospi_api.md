# GD32H73X 75X OSPI API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_ospi.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h)。
- 实现文件：[gd32h73x_75x_ospi.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c)。

## 函数 API

提取到 79 个顶层函数声明/内联函数。

### `ospi_deinit`

```c
void ospi_deinit(uint32_t ospi_periph);
```

**说明：** reset the OSPI peripheral (API_ID: 0x0001U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:630](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L630)；[gd32h73x_75x_ospi.c:45](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L45)。

### `ospi_struct_init`

```c
void ospi_struct_init(ospi_parameter_struct *ospi_struct);
```

**说明：** initialize the parameters of OSPI struct with default values (API_ID: 0x0002U)
**参数：**
- `ospi_struct` \\[out\\]: the initialized struct ospi_parameter_struct pointer
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:632](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L632)；[gd32h73x_75x_ospi.c:69](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L69)。

### `ospi_init`

```c
void ospi_init(uint32_t ospi_periph, ospi_parameter_struct *ospi_struct);
```

**说明：** initialize OSPI parameter
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `ospi_struct` \\[out\\]: OSPI parameter initialization stuct members of the structure and the member values are shown
  as below: prescaler: between 0 and 255 fifo_threshold: OSPI_FIFO_THRESHOLD_x (x = 1, 2, ..., 31, 32) sample_shift:
  OSPI_SAMPLE_SHIFTING_NONE, OSPI_SAMPLE_SHIFTING_HALF_CYCLE device_size: OSPI_MESZ_x_BYTES (x = 2, 4, 8, ..., 512,
  1024) OSPI_MESZ_x_KBS (x = 2, 4, 8, ..., 512, 1024) OSPI_MESZ_x_MBS (x = 2, 4, 8, ..., 2048, 4096) cs_hightime:
  OSPI_CS_HIGH_TIME_x_CYCLE (x = 1, 2, ..., 63, 64) memory_type: OSPI_MICRON_MODE, OSPI_MACRONIX_MODE,
  OSPI_STANDARD_MODE OSPI_MACRONIX_RAM_MODE, wrap_size: OSPI_DIRECT, OSPI_WRAP_16BYTES, OSPI_WRAP_32BYTES
  OSPI_WRAP_64BYTES, OSPI_WRAP_128BYTES delay_hold_cycle: OSPI_DELAY_HOLD_NONE, OSPI_DELAY_HOLD_QUARTER_CYCLE
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_ospi.h:634](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L634)；[gd32h73x_75x_ospi.c:110](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L110)。

### `ospi_enable`

```c
void ospi_enable(uint32_t ospi_periph);
```

**说明：** enable OSPI (API_ID: 0x0004U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:636](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L636)；[gd32h73x_75x_ospi.c:152](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L152)。

### `ospi_disable`

```c
void ospi_disable(uint32_t ospi_periph);
```

**说明：** disable OSPI (API_ID: 0x0005U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:638](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L638)；[gd32h73x_75x_ospi.c:163](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L163)。

### `ospi_device_memory_type_config`

```c
void ospi_device_memory_type_config(uint32_t ospi_periph, uint32_t dtysel);
```

**说明：** configure device memory type (API_ID: 0x0006U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dtysel` \\[in\\]: OSPI device type select only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_MICRON_MODE: micron mode
  - 取值/补充：OSPI_MACRONIX_MODE: micronix mode
  - 取值/补充：OSPI_STANDARD_MODE: standard mode
  - 取值/补充：OSPI_MACRONIX_RAM_MODE: micronix ram mode
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:642](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L642)；[gd32h73x_75x_ospi.c:180](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L180)。

### `ospi_device_memory_size_config`

```c
void ospi_device_memory_size_config(uint32_t ospi_periph, uint32_t mesz);
```

**说明：** configure device memory size (API_ID: 0x0007U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `mesz` \\[in\\]: device memory size only one parameter can be selected which is shown as below: OSPI_MESZ_x_BYTES (x =
  2, 4, 8, ..., 512, 1024) OSPI_MESZ_x_KBS (x = 2, 4, 8, ..., 512, 1024) OSPI_MESZ_x_MBS (x = 2, 4, 8, ..., 2048, 4096)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:644](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L644)；[gd32h73x_75x_ospi.c:197](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L197)。

### `ospi_functional_mode_config`

```c
void ospi_functional_mode_config(uint32_t ospi_periph, uint32_t fmod);
```

**说明：** select functional mode (API_ID: 0x0008U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `fmod` \\[in\\]: OSPI functional mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INDIRECT_WRITE: OSPI indirect write mode
  - 取值/补充：OSPI_INDIRECT_READ: OSPI indirect read mode
  - 取值/补充：OSPI_STATUS_POLLING: OSPI status polling mode
  - 取值/补充：OSPI_MEMORY_MAPPED: OSPI memory mapped mode
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:648](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L648)；[gd32h73x_75x_ospi.c:215](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L215)。

### `ospi_status_polling_config`

```c
void ospi_status_polling_config(uint32_t ospi_periph, uint32_t stop, uint32_t mode);
```

**说明：** configure status polling mode (API_ID: 0x0009U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `stop` \\[in\\]: OSPI automatic stop
  - 取值/补充：OSPI_AUTOMATIC_STOP_MATCH: status polling mode stop in match
- `mode` \\[in\\]: OSPI match mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_MATCH_MODE_AND: status polling match mode and
  - 取值/补充：OSPI_MATCH_MODE_OR: status polling match mode or
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:650](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L650)；[gd32h73x_75x_ospi.c:233](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L233)。

### `ospi_status_mask_config`

```c
void ospi_status_mask_config(uint32_t ospi_periph, uint32_t mask);
```

**说明：** configure status mask (API_ID: 0x000AU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `mask` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:652](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L652)；[gd32h73x_75x_ospi.c:246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L246)。

### `ospi_status_match_config`

```c
void ospi_status_match_config(uint32_t ospi_periph, uint32_t match);
```

**说明：** configure status match (API_ID: 0x000BU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `match` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:654](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L654)；[gd32h73x_75x_ospi.c:259](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L259)。

### `ospi_interval_cycle_config`

```c
void ospi_interval_cycle_config(uint32_t ospi_periph, uint16_t interval);
```

**说明：** configure interval cycle (API_ID: 0x000CU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `interval` \\[in\\]: between 0 and 0xFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:656](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L656)；[gd32h73x_75x_ospi.c:272](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L272)。

### `ospi_fifo_level_config`

```c
void ospi_fifo_level_config(uint32_t ospi_periph, uint32_t ftl);
```

**说明：** configure OSPI fifo threshold level (API_ID: 0x000DU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `ftl` \\[in\\]: FIFO threshold level only one parameter can be selected which is shown as below: OSPI_FIFO_THRESHOLD_x (x = 1, 2, ..., 31, 32)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:660](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L660)；[gd32h73x_75x_ospi.c:287](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L287)。

### `ospi_chip_select_high_cycle_config`

```c
void ospi_chip_select_high_cycle_config(uint32_t ospi_periph, uint32_t cshc);
```

**说明：** configure chip select high cycle (API_ID: 0x000EU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `cshc` \\[in\\]: OSPI chip select high cycle only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_CS_HIGH_TIME_x_CYCLE (x = 1, 2, ..., 63, 64)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:662](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L662)；[gd32h73x_75x_ospi.c:302](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L302)。

### `ospi_prescaler_config`

```c
void ospi_prescaler_config(uint32_t ospi_periph, uint32_t psc);
```

**说明：** configure OSPI prescaler (API_ID: 0x000FU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `psc` \\[in\\]: between 0 and 0xFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:664](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L664)；[gd32h73x_75x_ospi.c:315](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L315)。

### `ospi_send_instruction_mode_config`

```c
void ospi_send_instruction_mode_config(uint32_t ospi_periph, uint32_t sioo);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_ospi.h:666](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L666)。

### `ospi_dummy_cycles_config`

```c
void ospi_dummy_cycles_config(uint32_t ospi_periph, uint32_t dumyc);
```

**说明：** configure dummy cycles number (API_ID: 0x0010U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dumyc` \\[in\\]: number of dummy cycles only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DUMYC_CYCLES_x (x = 0, 1, 2, ..., 30, 31)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:668](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L668)；[gd32h73x_75x_ospi.c:330](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L330)。

### `ospi_delay_hold_cycle_config`

```c
void ospi_delay_hold_cycle_config(uint32_t ospi_periph, uint32_t dehqc);
```

**说明：** delay hold 1/4 cycle (API_ID: 0x0011U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dehqc` \\[in\\]: OSPI delay hold quarter cycle only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DELAY_HOLD_NONE: OSPI no delay hold cycle
  - 取值/补充：OSPI_DELAY_HOLD_QUARTER_CYCLE: OSPI delay hold 1/4 cycle
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:670](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L670)；[gd32h73x_75x_ospi.c:346](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L346)。

### `ospi_sample_shift_config`

```c
void ospi_sample_shift_config(uint32_t ospi_periph, uint32_t ssample);
```

**说明：** configure sample shift (API_ID: 0x0012U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `ssample` \\[in\\]: OSPI sample shift only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_SAMPLE_SHIFTING_NONE: OSPI no sample shift
  - 取值/补充：OSPI_SAMPLE_SHIFTING_HALF_CYCLE: OSPI have 1/2 cycle sample shift
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:672](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L672)；[gd32h73x_75x_ospi.c:362](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L362)。

### `ospi_data_length_config`

```c
void ospi_data_length_config(uint32_t ospi_periph, uint32_t dtlen);
```

**说明：** configure data length (API_ID: 0x0013U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dtlen` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:676](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L676)；[gd32h73x_75x_ospi.c:375](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L375)。

### `ospi_instruction_config`

```c
void ospi_instruction_config(uint32_t ospi_periph, uint32_t instruction);
```

**说明：** configure OSPI instruction (API_ID: 0x0014U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `instruction` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:678](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L678)；[gd32h73x_75x_ospi.c:388](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L388)。

### `ospi_instruction_mode_config`

```c
void ospi_instruction_mode_config(uint32_t ospi_periph, uint32_t imod);
```

**说明：** configure OSPI instruction mode (API_ID: 0x0015U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `imod` \\[in\\]: OSPI instruction mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INSTRUCTION_NONE: no instruction mode
  - 取值/补充：OSPI_INSTRUCTION_1_LINE: instruction mode on a single line
  - 取值/补充：OSPI_INSTRUCTION_2_LINES: instruction mode on two lines
  - 取值/补充：OSPI_INSTRUCTION_4_LINES: instruction mode on four lines
  - 取值/补充：OSPI_INSTRUCTION_8_LINES: instruction mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:680](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L680)；[gd32h73x_75x_ospi.c:406](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L406)。

### `ospi_instruction_size_config`

```c
void ospi_instruction_size_config(uint32_t ospi_periph, uint32_t inssz);
```

**说明：** configure OSPI instruction size (API_ID: 0x0016U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `inssz` \\[in\\]: OSPI instruction size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INSTRUCTION_8_BITS: instruction size on 8-bit address
  - 取值/补充：OSPI_INSTRUCTION_16_BITS: instruction size on 16-bit address
  - 取值/补充：OSPI_INSTRUCTION_24_BITS: instruction size on 24-bit address
  - 取值/补充：OSPI_INSTRUCTION_32_BITS: instruction size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:682](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L682)；[gd32h73x_75x_ospi.c:424](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L424)。

### `ospi_address_config`

```c
void ospi_address_config(uint32_t ospi_periph, uint32_t addr);
```

**说明：** configure OSPI address (API_ID: 0x0017U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addr` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:684](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L684)；[gd32h73x_75x_ospi.c:437](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L437)。

### `ospi_address_mode_config`

```c
void ospi_address_mode_config(uint32_t ospi_periph, uint32_t addrmod);
```

**说明：** configure OSPI address mode (API_ID: 0x0018U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrmod` \\[in\\]: OSPI address mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRESS_NONE: no address mode
  - 取值/补充：OSPI_ADDRESS_1_LINE: address mode on a single line
  - 取值/补充：OSPI_ADDRESS_2_LINES: address mode on two lines
  - 取值/补充：OSPI_ADDRESS_4_LINES: address mode on four lines
  - 取值/补充：OSPI_ADDRESS_8_LINES: address mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:686](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L686)；[gd32h73x_75x_ospi.c:455](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L455)。

### `ospi_address_dtr_config`

```c
void ospi_address_dtr_config(uint32_t ospi_periph, uint32_t addrdtr);
```

**说明：** configure OSPI address dtr (API_ID: 0x0019U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrdtr` \\[in\\]: OSPI address double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRDTR_MODE_DISABLE: address double transfer rate mode disable
  - 取值/补充：OSPI_ADDRDTR_MODE_ENABLE: address double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:688](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L688)；[gd32h73x_75x_ospi.c:471](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L471)。

### `ospi_address_size_config`

```c
void ospi_address_size_config(uint32_t ospi_periph, uint32_t addrsz);
```

**说明：** configure OSPI address size (API_ID: 0x001AU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrsz` \\[in\\]: OSPI address size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRESS_8_BITS: address size on 8-bit address
  - 取值/补充：OSPI_ADDRESS_16_BITS: address size on 16-bit address
  - 取值/补充：OSPI_ADDRESS_24_BITS: address size on 24-bit address
  - 取值/补充：OSPI_ADDRESS_32_BITS: address size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:690](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L690)；[gd32h73x_75x_ospi.c:489](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L489)。

### `ospi_alternate_byte_config`

```c
void ospi_alternate_byte_config(uint32_t ospi_periph, uint32_t alte);
```

**说明：** configure OSPI alternate byte (API_ID: 0x001BU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `alte` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:692](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L692)；[gd32h73x_75x_ospi.c:502](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L502)。

### `ospi_alternate_byte_mode_config`

```c
void ospi_alternate_byte_mode_config(uint32_t ospi_periph, uint32_t atlemod);
```

**说明：** configure OSPI alternate byte mode (API_ID: 0x001CU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `atlemod` \\[in\\]: OSPI alternate bytes mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ALTERNATE_BYTES_NONE: no alternate bytes mode
  - 取值/补充：OSPI_ALTERNATE_BYTES_1_LINE: alternate mode on a single line
  - 取值/补充：OSPI_ALTERNATE_BYTES_2_LINES: alternate bytes mode on two lines
  - 取值/补充：OSPI_ALTERNATE_BYTES_4_LINES: alternate bytes mode on four lines
  - 取值/补充：OSPI_ALTERNATE_BYTES_8_LINES: alternate bytes mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:694](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L694)；[gd32h73x_75x_ospi.c:520](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L520)。

### `ospi_alternate_byte_dtr_config`

```c
void ospi_alternate_byte_dtr_config(uint32_t ospi_periph, uint32_t abdtr);
```

**说明：** configure OSPI alternate byte dtr (API_ID: 0x001DU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `abdtr` \\[in\\]: OSPI alternate bytes double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ABDTR_MODE_DISABLE: alternate bytes double transfer rate mode disable
  - 取值/补充：OSPI_ABDTR_MODE_ENABLE: alternate bytes double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:696](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L696)；[gd32h73x_75x_ospi.c:536](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L536)。

### `ospi_alternate_byte_size_config`

```c
void ospi_alternate_byte_size_config(uint32_t ospi_periph, uint32_t altesz);
```

**说明：** configure OSPI alternate byte size (API_ID: 0x001EU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `altesz` \\[in\\]: OSPI alternate bytes size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ALTERNATE_BYTES_8_BITS: alternate bytes size on 8-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_16_BITS: alternate bytes size on 16-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_24_BITS: alternate bytes size on 24-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_32_BITS: alternate bytes size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:698](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L698)；[gd32h73x_75x_ospi.c:554](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L554)。

### `ospi_data_mode_config`

```c
void ospi_data_mode_config(uint32_t ospi_periph, uint32_t datamod);
```

**说明：** configure data mode (API_ID: 0x001FU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `datamod` \\[in\\]: OSPI data mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DATA_NONE: no data mode
  - 取值/补充：OSPI_DATA_1_LINE: data mode on a single line
  - 取值/补充：OSPI_DATA_2_LINES: data mode on two lines
  - 取值/补充：OSPI_DATA_4_LINES: data mode on four lines
  - 取值/补充：OSPI_DATA_8_LINES: data mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:700](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L700)；[gd32h73x_75x_ospi.c:573](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L573)。

### `ospi_data_dtr_config`

```c
void ospi_data_dtr_config(uint32_t ospi_periph, uint32_t dadtr);
```

**说明：** configure data dtr (API_ID: 0x0020U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dadtr` \\[in\\]: OSPI data double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DADTR_MODE_DISABLE: data double transfer rate mode disable
  - 取值/补充：OSPI_DADTR_MODE_ENABLE: data double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:702](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L702)；[gd32h73x_75x_ospi.c:589](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L589)。

### `ospi_data_transmit`

```c
void ospi_data_transmit(uint32_t ospi_periph, uint32_t data);
```

**说明：** OSPI transmit data (API_ID: 0x0021U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `data` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:704](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L704)；[gd32h73x_75x_ospi.c:602](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L602)。

### `ospi_data_receive`

```c
uint32_t ospi_data_receive(uint32_t ospi_periph);
```

**说明：** OSPI receive data (API_ID: 0x0022U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- between 0 and 0xFFFFFFFF

定义位置：[gd32h73x_75x_ospi.h:706](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L706)；[gd32h73x_75x_ospi.c:613](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L613)。

### `ospi_dma_enable`

```c
void ospi_dma_enable(uint32_t ospi_periph);
```

**说明：** enable OSPI DMA (API_ID: 0x0023U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:710](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L710)；[gd32h73x_75x_ospi.c:624](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L624)。

### `ospi_dma_disable`

```c
void ospi_dma_disable(uint32_t ospi_periph);
```

**说明：** disable OSPI DMA (API_ID: 0x0024U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:712](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L712)；[gd32h73x_75x_ospi.c:635](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L635)。

### `ospi_wrap_size_config`

```c
void ospi_wrap_size_config(uint32_t ospi_periph, uint32_t wpsz);
```

**说明：** configure wrap size (API_ID: 0x0025U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `wpsz` \\[in\\]: OSPI wrap size set only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DIRECT: external memory indirect device does not support wrap read
  - 取值/补充：OSPI_WRAP_16BYTES: external memory device supports wrap size of 16 bytes
  - 取值/补充：OSPI_WRAP_32BYTES: external memory device supports wrap size of 32 bytes
  - 取值/补充：OSPI_WRAP_64BYTES: external memory device supports wrap size of 64 bytes
  - 取值/补充：OSPI_WRAP_128BYTES: external memory device supports wrap size of 128 bytes
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:716](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L716)；[gd32h73x_75x_ospi.c:653](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L653)。

### `ospi_wrap_instruction_config`

```c
void ospi_wrap_instruction_config(uint32_t ospi_periph, uint32_t instruction);
```

**说明：** configure wrap instruction (API_ID: 0x0026U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `instruction` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:718](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L718)；[gd32h73x_75x_ospi.c:666](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L666)。

### `ospi_wrap_instruction_mode_config`

```c
void ospi_wrap_instruction_mode_config(uint32_t ospi_periph, uint32_t imod);
```

**说明：** configure wrap instruction mode (API_ID: 0x0027U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `imod` \\[in\\]: OSPI instruction mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INSTRUCTION_NONE: no instruction mode
  - 取值/补充：OSPI_INSTRUCTION_1_LINE: instruction mode on a single line
  - 取值/补充：OSPI_INSTRUCTION_2_LINES: instruction mode on two lines
  - 取值/补充：OSPI_INSTRUCTION_4_LINES: instruction mode on four lines
  - 取值/补充：OSPI_INSTRUCTION_8_LINES: instruction mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:720](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L720)；[gd32h73x_75x_ospi.c:684](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L684)。

### `ospi_wrap_instruction_size_config`

```c
void ospi_wrap_instruction_size_config(uint32_t ospi_periph, uint32_t inssz);
```

**说明：** configure wrap instruction size (API_ID: 0x0028U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `inssz` \\[in\\]: OSPI instruction size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INSTRUCTION_8_BITS: instruction size on 8-bit address
  - 取值/补充：OSPI_INSTRUCTION_16_BITS: instruction size on 16-bit address
  - 取值/补充：OSPI_INSTRUCTION_24_BITS: instruction size on 24-bit address
  - 取值/补充：OSPI_INSTRUCTION_32_BITS: instruction size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:722](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L722)；[gd32h73x_75x_ospi.c:702](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L702)。

### `ospi_wrap_address_config`

```c
void ospi_wrap_address_config(uint32_t ospi_periph, uint32_t addr);
```

**说明：** configure wrap address (API_ID: 0x0029U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addr` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:724](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L724)；[gd32h73x_75x_ospi.c:715](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L715)。

### `ospi_wrap_address_mode_config`

```c
void ospi_wrap_address_mode_config(uint32_t ospi_periph, uint32_t addrmod);
```

**说明：** configure wrap address mode (API_ID: 0x002AU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrmod` \\[in\\]: OSPI address mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRESS_NONE: no address mode
  - 取值/补充：OSPI_ADDRESS_1_LINE: address mode on a single line
  - 取值/补充：OSPI_ADDRESS_2_LINES: address mode on two lines
  - 取值/补充：OSPI_ADDRESS_4_LINES: address mode on four lines
  - 取值/补充：OSPI_ADDRESS_8_LINES: address mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:726](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L726)；[gd32h73x_75x_ospi.c:733](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L733)。

### `ospi_wrap_address_dtr_config`

```c
void ospi_wrap_address_dtr_config(uint32_t ospi_periph, uint32_t addrdtr);
```

**说明：** configure wrap address dtr (API_ID: 0x002BU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrdtr` \\[in\\]: OSPI address double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRDTR_MODE_DISABLE: address double transfer rate mode disable
  - 取值/补充：OSPI_ADDRDTR_MODE_ENABLE: address double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:728](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L728)；[gd32h73x_75x_ospi.c:749](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L749)。

### `ospi_wrap_address_size_config`

```c
void ospi_wrap_address_size_config(uint32_t ospi_periph, uint32_t addrsz);
```

**说明：** configure wrap address size (API_ID: 0x002CU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrsz` \\[in\\]: OSPI address size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRESS_8_BITS: address size on 8-bit address
  - 取值/补充：OSPI_ADDRESS_16_BITS: address size on 16-bit address
  - 取值/补充：OSPI_ADDRESS_24_BITS: address size on 24-bit address
  - 取值/补充：OSPI_ADDRESS_32_BITS: address size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:730](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L730)；[gd32h73x_75x_ospi.c:767](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L767)。

### `ospi_wrap_alternate_byte_config`

```c
void ospi_wrap_alternate_byte_config(uint32_t ospi_periph, uint32_t alte);
```

**说明：** configure wrap alternate byte (API_ID: 0x002DU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `alte` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:732](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L732)；[gd32h73x_75x_ospi.c:780](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L780)。

### `ospi_wrap_alternate_byte_mode_config`

```c
void ospi_wrap_alternate_byte_mode_config(uint32_t ospi_periph, uint32_t atlemod);
```

**说明：** configure wrap alternate byte mode (API_ID: 0x002EU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `atlemod` \\[in\\]: OSPI alternate bytes mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ALTERNATE_BYTES_NONE: no alternate bytes mode
  - 取值/补充：OSPI_ALTERNATE_BYTES_1_LINE: alternate mode on a single line
  - 取值/补充：OSPI_ALTERNATE_BYTES_2_LINES: alternate bytes mode on two lines
  - 取值/补充：OSPI_ALTERNATE_BYTES_4_LINES: alternate bytes mode on four lines
  - 取值/补充：OSPI_ALTERNATE_BYTES_8_LINES: alternate bytes mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:734](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L734)；[gd32h73x_75x_ospi.c:798](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L798)。

### `ospi_wrap_alternate_byte_dtr_config`

```c
void ospi_wrap_alternate_byte_dtr_config(uint32_t ospi_periph, uint32_t abdtr);
```

**说明：** configure wrap alternate byte dtr (API_ID: 0x002FU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `abdtr` \\[in\\]: OSPI alternate bytes double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ABDTR_MODE_DISABLE: alternate bytes double transfer rate mode disable
  - 取值/补充：OSPI_ABDTR_MODE_ENABLE: alternate bytes double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:736](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L736)；[gd32h73x_75x_ospi.c:814](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L814)。

### `ospi_wrap_alternate_byte_size_config`

```c
void ospi_wrap_alternate_byte_size_config(uint32_t ospi_periph, uint32_t altesz);
```

**说明：** configure wrap alternate byte size (API_ID: 0x0030U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `altesz` \\[in\\]: OSPI alternate bytes size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ALTERNATE_BYTES_8_BITS: alternate bytes size on 8-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_16_BITS: alternate bytes size on 16-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_24_BITS: alternate bytes size on 24-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_32_BITS: alternate bytes size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:738](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L738)；[gd32h73x_75x_ospi.c:832](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L832)。

### `ospi_wrap_data_mode_config`

```c
void ospi_wrap_data_mode_config(uint32_t ospi_periph, uint32_t datamod);
```

**说明：** configure wrap data mode (API_ID: 0x0031U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `datamod` \\[in\\]: OSPI data mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DATA_NONE: no data mode
  - 取值/补充：OSPI_DATA_1_LINE: data mode on a single line
  - 取值/补充：OSPI_DATA_2_LINES: data mode on two lines
  - 取值/补充：OSPI_DATA_4_LINES: data mode on four lines
  - 取值/补充：OSPI_DATA_8_LINES: data mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:740](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L740)；[gd32h73x_75x_ospi.c:851](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L851)。

### `ospi_wrap_data_dtr_config`

```c
void ospi_wrap_data_dtr_config(uint32_t ospi_periph, uint32_t dadtr);
```

**说明：** configure wrap data dtr (API_ID: 0x0032U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dadtr` \\[in\\]: OSPI data double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DADTR_MODE_DISABLE: data double transfer rate mode disable
  - 取值/补充：OSPI_DADTR_MODE_ENABLE: data double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:742](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L742)；[gd32h73x_75x_ospi.c:867](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L867)。

### `ospi_wrap_dummy_cycles_config`

```c
void ospi_wrap_dummy_cycles_config(uint32_t ospi_periph, uint32_t dumyc);
```

**说明：** configure wrap dummy cycles number (API_ID: 0x0033U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dumyc` \\[in\\]: between 0 and 0x1F
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:745](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L745)；[gd32h73x_75x_ospi.c:880](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L880)。

### `ospi_wrap_delay_hold_cycle_config`

```c
void ospi_wrap_delay_hold_cycle_config(uint32_t ospi_periph, uint32_t dehqc);
```

**说明：** delay hold 1/4 cycle in wrap (API_ID: 0x0034U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dehqc` \\[in\\]: OSPI delay hold quarter cycle only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_WRAP_DELAY_HOLD_NONE: OSPI wrap no delay hold cycle
  - 取值/补充：OSPI_WRAP_DELAY_HOLD_QUARTER_CYCLE: OSPI wrap delay hold 1/4 cycle
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:747](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L747)；[gd32h73x_75x_ospi.c:896](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L896)。

### `ospi_wrap_sample_shift_config`

```c
void ospi_wrap_sample_shift_config(uint32_t ospi_periph, uint32_t ssample);
```

**说明：** configure sample shift in wrap (API_ID: 0x0035U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `ssample` \\[in\\]: OSPI sample shift only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_SAMPLE_SHIFTING_NONE: OSPI no sample shift
  - 取值/补充：OSPI_SAMPLE_SHIFTING_HALF_CYCLE: OSPI have 1/2 cycle sample shift
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:749](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L749)；[gd32h73x_75x_ospi.c:912](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L912)。

### `ospi_write_instruction_config`

```c
void ospi_write_instruction_config(uint32_t ospi_periph, uint32_t instruction);
```

**说明：** configure write instruction (API_ID: 0x0036U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `instruction` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:753](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L753)；[gd32h73x_75x_ospi.c:925](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L925)。

### `ospi_write_instruction_mode_config`

```c
void ospi_write_instruction_mode_config(uint32_t ospi_periph, uint32_t imod);
```

**说明：** configure write instruction mode (API_ID: 0x0037U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `imod` \\[in\\]: OSPI instruction mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INSTRUCTION_NONE: no instruction mode
  - 取值/补充：OSPI_INSTRUCTION_1_LINE: instruction mode on a single line
  - 取值/补充：OSPI_INSTRUCTION_2_LINES: instruction mode on two lines
  - 取值/补充：OSPI_INSTRUCTION_4_LINES: instruction mode on four lines
  - 取值/补充：OSPI_INSTRUCTION_8_LINES: instruction mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:755](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L755)；[gd32h73x_75x_ospi.c:943](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L943)。

### `ospi_write_instruction_size_config`

```c
void ospi_write_instruction_size_config(uint32_t ospi_periph, uint32_t inssz);
```

**说明：** configure write instruction size (API_ID: 0x0038U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `inssz` \\[in\\]: OSPI instruction size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INSTRUCTION_8_BITS: instruction size on 8-bit address
  - 取值/补充：OSPI_INSTRUCTION_16_BITS: instruction size on 16-bit address
  - 取值/补充：OSPI_INSTRUCTION_24_BITS: instruction size on 24-bit address
  - 取值/补充：OSPI_INSTRUCTION_32_BITS: instruction size on 32-bit address
- `instruction` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:757](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L757)；[gd32h73x_75x_ospi.c:962](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L962)。

### `ospi_write_address_config`

```c
void ospi_write_address_config(uint32_t ospi_periph, uint32_t addr);
```

**说明：** configure write address (API_ID: 0x0039U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addr` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:759](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L759)；[gd32h73x_75x_ospi.c:975](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L975)。

### `ospi_write_address_mode_config`

```c
void ospi_write_address_mode_config(uint32_t ospi_periph, uint32_t addrmod);
```

**说明：** configure write address mode (API_ID: 0x003AU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrmod` \\[in\\]: OSPI address mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRESS_NONE: no address mode
  - 取值/补充：OSPI_ADDRESS_1_LINE: address mode on a single line
  - 取值/补充：OSPI_ADDRESS_2_LINES: address mode on two lines
  - 取值/补充：OSPI_ADDRESS_4_LINES: address mode on four lines
  - 取值/补充：OSPI_ADDRESS_8_LINES: address mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:761](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L761)；[gd32h73x_75x_ospi.c:993](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L993)。

### `ospi_write_address_dtr_config`

```c
void ospi_write_address_dtr_config(uint32_t ospi_periph, uint32_t addrdtr);
```

**说明：** configure write address dtr (API_ID: 0x003BU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrdtr` \\[in\\]: OSPI address double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRDTR_MODE_DISABLE: address double transfer rate mode disable
  - 取值/补充：OSPI_ADDRDTR_MODE_ENABLE: address double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:763](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L763)；[gd32h73x_75x_ospi.c:1009](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1009)。

### `ospi_write_address_size_config`

```c
void ospi_write_address_size_config(uint32_t ospi_periph, uint32_t addrsz);
```

**说明：** configure write address size (API_ID: 0x003CU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `addrsz` \\[in\\]: OSPI address size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ADDRESS_8_BITS: address size on 8-bit address
  - 取值/补充：OSPI_ADDRESS_16_BITS: address size on 16-bit address
  - 取值/补充：OSPI_ADDRESS_24_BITS: address size on 24-bit address
  - 取值/补充：OSPI_ADDRESS_32_BITS: address size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:765](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L765)；[gd32h73x_75x_ospi.c:1027](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1027)。

### `ospi_write_alternate_byte_config`

```c
void ospi_write_alternate_byte_config(uint32_t ospi_periph, uint32_t alte);
```

**说明：** configure write alternate byte (API_ID: 0x003DU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `alte` \\[in\\]: between 0 and 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:767](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L767)；[gd32h73x_75x_ospi.c:1040](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1040)。

### `ospi_write_alternate_byte_mode_config`

```c
void ospi_write_alternate_byte_mode_config(uint32_t ospi_periph, uint32_t atlemod);
```

**说明：** configure write alternate bytes mode (API_ID: 0x003EU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `atlemod` \\[in\\]: OSPI alternate bytes mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ALTERNATE_BYTES_NONE: no alternate bytes mode
  - 取值/补充：OSPI_ALTERNATE_BYTES_1_LINE: alternate mode on a single line
  - 取值/补充：OSPI_ALTERNATE_BYTES_2_LINES: alternate bytes mode on two lines
  - 取值/补充：OSPI_ALTERNATE_BYTES_4_LINES: alternate bytes mode on four lines
  - 取值/补充：OSPI_ALTERNATE_BYTES_8_LINES: alternate bytes mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:769](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L769)；[gd32h73x_75x_ospi.c:1058](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1058)。

### `ospi_write_alternate_byte_dtr_config`

```c
void ospi_write_alternate_byte_dtr_config(uint32_t ospi_periph, uint32_t abdtr);
```

**说明：** configure write alternate byte dtr (API_ID: 0x003FU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `abdtr` \\[in\\]: OSPI alternate bytes double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ABDTR_MODE_DISABLE: alternate bytes double transfer rate mode disable
  - 取值/补充：OSPI_ABDTR_MODE_ENABLE: alternate bytes double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:771](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L771)；[gd32h73x_75x_ospi.c:1074](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1074)。

### `ospi_write_alternate_byte_size_config`

```c
void ospi_write_alternate_byte_size_config(uint32_t ospi_periph, uint32_t altesz);
```

**说明：** configure write alternate byte size (API_ID: 0x0040U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `altesz` \\[in\\]: OSPI alternate bytes size only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_ALTERNATE_BYTES_8_BITS: alternate bytes size on 8-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_16_BITS: alternate bytes size on 16-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_24_BITS: alternate bytes size on 24-bit address
  - 取值/补充：OSPI_ALTERNATE_BYTES_32_BITS: alternate bytes size on 32-bit address
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:773](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L773)；[gd32h73x_75x_ospi.c:1092](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1092)。

### `ospi_write_data_mode_config`

```c
void ospi_write_data_mode_config(uint32_t ospi_periph, uint32_t datamod);
```

**说明：** configure write data mode (API_ID: 0x0041U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `datamod` \\[in\\]: OSPI data mode only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DATA_NONE: no data mode
  - 取值/补充：OSPI_DATA_1_LINE: data mode on a single line
  - 取值/补充：OSPI_DATA_2_LINES: data mode on two lines
  - 取值/补充：OSPI_DATA_4_LINES: data mode on four lines
  - 取值/补充：OSPI_DATA_8_LINES: data mode on eight lines
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:775](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L775)；[gd32h73x_75x_ospi.c:1111](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1111)。

### `ospi_write_data_dtr_config`

```c
void ospi_write_data_dtr_config(uint32_t ospi_periph, uint32_t dadtr);
```

**说明：** configure write data dtr (API_ID: 0x0042U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dadtr` \\[in\\]: OSPI data double transfer rate only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_DADTR_MODE_DISABLE: data double transfer rate mode disable
  - 取值/补充：OSPI_DADTR_MODE_ENABLE: data double transfer rate mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:777](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L777)；[gd32h73x_75x_ospi.c:1127](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1127)。

### `ospi_write_dummy_cycles_config`

```c
void ospi_write_dummy_cycles_config(uint32_t ospi_periph, uint32_t dumyc);
```

**说明：** configure write dummy cycles number (API_ID: 0x0043U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `dumyc` \\[in\\]: number of dummy cycles
  - 取值/补充：OSPI_DUMYC_CYCLES_x (x = 0, 1, 2, ..., 30, 31)
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:779](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L779)；[gd32h73x_75x_ospi.c:1141](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1141)。

### `ospi_command_config`

```c
void ospi_command_config(uint32_t ospi_periph, ospi_parameter_struct *ospi_struct, ospi_regular_cmd_struct *cmd_struct);
```

**说明：** configure OSPI regular command parameter (API_ID: 0x0044U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `ospi_struct` \\[in\\]: OSPI parameter initialization stuct members of the structure and the member values are shown
  as below: prescaler: between 0 and 255 fifo_threshold: OSPI_FIFO_THRESHOLD_x (x = 1, 2, ..., 31, 32) sample_shift:
  OSPI_SAMPLE_SHIFTING_NONE, OSPI_SAMPLE_SHIFTING_HALF_CYCLE device_size: OSPI_MESZ_x_BYTES (x = 2, 4, 8, ..., 512,
  1024) OSPI_MESZ_x_KBS (x = 2, 4, 8, ..., 512, 1024) OSPI_MESZ_x_MBS (x = 2, 4, 8, ..., 2048, 4096) cs_hightime:
  OSPI_CS_HIGH_TIME_x_CYCLE (x = 1, 2, ..., 63, 64) memory_type: OSPI_MICRON_MODE, OSPI_MACRONIX_MODE,
  OSPI_STANDARD_MODE OSPI_MACRONIX_RAM_MODE wrap_size: OSPI_DIRECT, OSPI_WRAP_16BYTES, OSPI_WRAP_32BYTES
  OSPI_WRAP_64BYTES, OSPI_WRAP_128BYTES
- `cmd_struct` \\[in\\]: structure that contains the command configuration information and the member values are shown
  as below: operation_type: OSPI_OPTYPE_COMMON_CFG, OSPI_OPTYPE_READ_CFG OSPI_OPTYPE_WRITE_CFG, OSPI_OPTYPE_WRAP_CFG
  instruction: between 0 and 0xFFFFFFFF ins_mode: OSPI_INSTRUCTION_NONE, OSPI_INSTRUCTION_1_LINE,
  OSPI_INSTRUCTION_2_LINES OSPI_INSTRUCTION_4_LINES, OSPI_INSTRUCTION_8_LINES ins_size: OSPI_INSTRUCTION_8_BITS,
  OSPI_INSTRUCTION_16_BITS OSPI_INSTRUCTION_24_BITS, OSPI_INSTRUCTION_32_BITS address: between 0 and 0xFFFFFFFF
  addr_mode: OSPI_ADDRESS_NONE, OSPI_ADDRESS_1_LINE, OSPI_ADDRESS_2_LINES OSPI_ADDRESS_4_LINES, OSPI_ADDRESS_8_LINES
  address_size: OSPI_ADDRESS_8_BITS, OSPI_ADDRESS_16_BITS OSPI_ADDRESS_24_BITS, OSPI_ADDRESS_32_BITS addr_dtr_mode:
  OSPI_ADDRDTR_MODE_DISABLE, OSPI_ADDTR_MODE_ENABLE alter_bytes: between 0 and 0xFFFFFFFF alter_bytes_mode:
  OSPI_ALTERNATE_BYTES_NONE, OSPI_ALTERNATE_BYTES_1_LINE OSPI_ALTERNATE_BYTES_2_LINES, OSPI_ALTERNATE_BYTES_4_LINES
  OSPI_ALTERNATE_BYTES_8_LINES alter_bytes_size: OSPI_ALTERNATE_BYTES_8_BITS, OSPI_ALTERNATE_BYTES_16_BITS
  OSPI_ALTERNATE_BYTES_24_BITS, OSPI_ALTERNATE_BYTES_32_BITS alter_bytes_dtr_mode: OSPI_ABDTR_MODE_DISABLE,
  OSPI_ABDTR_MODE_ENABLE data_mode: OSPI_DATA_NONE, OSPI_DATA_1_LINE, OSPI_DATA_2_LINES OSPI_DATA_4_LINES,
  OSPI_DATA_8_LINES nbdata: between 1 and 0xFFFFFFFF data_dtr_mode: OSPI_DADTR_MODE_DISABLE, OSPI_DADTR_MODE_ENABLE
  dummy_cycles: OSPI_DUMYC_CYCLES_x (x = 0, 1, 2, ..., 30, 31)
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_ospi.h:782](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L782)；[gd32h73x_75x_ospi.c:1195](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1195)。

### `ospi_transmit`

```c
void ospi_transmit(uint32_t ospi_periph, uint8_t *pdata);
```

**说明：** transmit data (this function is used only in indirect write mode) (API_ID: 0x0045U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `pdata` \\[in\\]: pointer to data buffer
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_ospi.h:784](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L784)；[gd32h73x_75x_ospi.c:1235](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1235)。

### `ospi_receive`

```c
void ospi_receive(uint32_t ospi_periph, uint8_t *pdata);
```

**说明：** receive data (this function is used only in indirect read mode) (API_ID: 0x0046U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `pdata` \\[in\\]: pointer to data buffer
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_ospi.h:786](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L786)；[gd32h73x_75x_ospi.c:1279](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1279)。

### `ospi_autopolling_mode`

```c
void ospi_autopolling_mode(uint32_t ospi_periph, ospi_parameter_struct *ospi_struct, ospi_autopolling_struct *autopl_cfg_struct);
```

**说明：** configure the OSPI automatic polling mode (this function is used only in automatic polling mode) (API_ID: 0x0047U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `ospi_struct` \\[in\\]: OSPI parameter initialization stuct members of the structure and the member values are shown
  as below: prescaler: between 0 and 255 fifo_threshold: OSPI_FIFO_THRESHOLD_x (x = 1, 2, ..., 31, 32) sample_shift:
  OSPI_SAMPLE_SHIFTING_NONE, OSPI_SAMPLE_SHIFTING_HALF_CYCLE device_size: OSPI_MESZ_x_BYTES (x = 2, 4, 8, ..., 512,
  1024) OSPI_MESZ_x_KBS (x = 2, 4, 8, ..., 512, 1024) OSPI_MESZ_x_MBS (x = 2, 4, 8, ..., 2048, 4096) cs_hightime:
  OSPI_CS_HIGH_TIME_x_CYCLE (x = 1, 2, ..., 63, 64) memory_type: OSPI_MICRON_MODE, OSPI_MACRONIX_MODE,
  OSPI_STANDARD_MODE OSPI_MACRONIX_RAM_MODE wrap_size: OSPI_DIRECT, OSPI_WRAP_16BYTES, OSPI_WRAP_32BYTES
  OSPI_WRAP_64BYTES, OSPI_WRAP_128BYTES
- `autopl_cfg_struct` \\[in\\]: OSPI autopolling stuct members of the structure and the member values are shown as
  below: match: between 0 and 0xFFFFFFFF mask: between 0 and 0xFFFFFFFF interval: between 0 and 0xFFFF match_mode:
  OSPI_MATCH_MODE_AND, OSPI_MATCH_MODE_OR automatic_stop: OSPI_AUTOMATIC_STOP_MATCH
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_ospi.h:788](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L788)；[gd32h73x_75x_ospi.c:1353](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1353)。

### `ospi_interrupt_enable`

```c
void ospi_interrupt_enable(uint32_t ospi_periph, uint32_t interrupt);
```

**说明：** enable OSPI interrupt  (API_ID: 0x0049U)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `interrupt` \\[in\\]: OSPI interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INT_TERR: transfer error interrupt
  - 取值/补充：OSPI_INT_TC: transfer complete interrupt
  - 取值/补充：OSPI_INT_FT: fifo threshold interrupt
  - 取值/补充：OSPI_INT_SM: status match interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:792](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L792)；[gd32h73x_75x_ospi.c:1578](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1578)。

### `ospi_interrupt_disable`

```c
void ospi_interrupt_disable(uint32_t ospi_periph, uint32_t interrupt);
```

**说明：** disable OSPI interrupt  (API_ID: 0x004AU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `interrupt` \\[in\\]: OSPI interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INT_TERR: transfer error interrupt
  - 取值/补充：OSPI_INT_TC: transfer complete interrupt
  - 取值/补充：OSPI_INT_FT: fifo threshold interrupt
  - 取值/补充：OSPI_INT_SM: status match interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:794](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L794)；[gd32h73x_75x_ospi.c:1596](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1596)。

### `ospi_fifo_level_get`

```c
uint32_t ospi_fifo_level_get(uint32_t ospi_periph);
```

**说明：** get OSPI fifo level (API_ID: 0x004BU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
**返回值：**
- 6-bit fifo level

定义位置：[gd32h73x_75x_ospi.h:796](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L796)；[gd32h73x_75x_ospi.c:1607](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1607)。

### `ospi_flag_get`

```c
FlagStatus ospi_flag_get(uint32_t ospi_periph, uint32_t flag);
```

**说明：** get OSPI flag status (API_ID: 0x004CU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `flag` \\[in\\]: OSPI flag status only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_FLAG_TERR: transfer error flag
  - 取值/补充：OSPI_FLAG_TC: transfer complete flag
  - 取值/补充：OSPI_FLAG_FT: fifo threshold flag
  - 取值/补充：OSPI_FLAG_SM: status match flag
  - 取值/补充：OSPI_FLAG_BUSY: busy flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_ospi.h:798](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L798)；[gd32h73x_75x_ospi.c:1627](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1627)。

### `ospi_flag_clear`

```c
void ospi_flag_clear(uint32_t ospi_periph, uint32_t flag);
```

**说明：** clear OSPI flag status (API_ID: 0x004DU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `flag` \\[in\\]: OSPI flag status only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_FLAG_TERR: transfer error flag
  - 取值/补充：OSPI_FLAG_TC: transfer complete flag
  - 取值/补充：OSPI_FLAG_SM: status match flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:800](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L800)；[gd32h73x_75x_ospi.c:1649](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1649)。

### `ospi_interrupt_flag_get`

```c
FlagStatus ospi_interrupt_flag_get(uint32_t ospi_periph, uint32_t int_flag);
```

**说明：** get OSPI interrupt flag status (API_ID: 0x004EU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `int_flag` \\[in\\]: OSPI interrupt flag status only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INT_FLAG_TERR: transfer error interrupt flag
  - 取值/补充：OSPI_INT_FLAG_TC: transfer complete interrupt flag
  - 取值/补充：OSPI_INT_FLAG_FT: fifo threshold interrupt flag
  - 取值/补充：OSPI_INT_FLAG_SM: status match interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_ospi.h:802](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L802)；[gd32h73x_75x_ospi.c:1666](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1666)。

### `ospi_interrupt_flag_clear`

```c
void ospi_interrupt_flag_clear(uint32_t ospi_periph, uint32_t int_flag);
```

**说明：** clear OSPI interrupt flag status (API_ID: 0x004FU)
**参数：**
- `ospi_periph` \\[in\\]: OSPIx(x=0,1)
- `int_flag` \\[in\\]: OSPI interrupt flag status only one parameter can be selected which is shown as below:
  - 取值/补充：OSPI_INT_FLAG_TERR: transfer error interrupt flag
  - 取值/补充：OSPI_INT_FLAG_TC: transfer complete interrupt flag
  - 取值/补充：OSPI_INT_FLAG_SM: status match interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ospi.h:804](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L804)；[gd32h73x_75x_ospi.c:1695](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospi.c#L1695)。

## 宏、寄存器与常量

共 359 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `OSPI0` | `OSPI_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L41) |
| `OSPI1` | `(OSPI_BASE + 0x00005000U)` | — | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L42) |
| `OSPI_CTL(ospix)` | `REG32((ospix) + 0x00000000U)` | OSPI control register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L45) |
| `OSPI_DCFG0(ospix)` | `REG32((ospix) + 0x00000008U)` | OSPI device configuration register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L46) |
| `OSPI_DCFG1(ospix)` | `REG32((ospix) + 0x0000000CU)` | OSPI device configuration register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L47) |
| `OSPI_STAT(ospix)` | `REG32((ospix) + 0x00000020U)` | OSPI status register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L48) |
| `OSPI_STATC(ospix)` | `REG32((ospix) + 0x00000024U)` | OSPI status clear register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L49) |
| `OSPI_DTLEN(ospix)` | `REG32((ospix) + 0x00000040U)` | OSPI data length register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L50) |
| `OSPI_ADDR(ospix)` | `REG32((ospix) + 0x00000048U)` | OSPI address register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L51) |
| `OSPI_DATA(ospix)` | `REG32((ospix) + 0x00000050U)` | OSPI data register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L52) |
| `OSPI_STATMK(ospix)` | `REG32((ospix) + 0x00000080U)` | OSPI status mask register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L53) |
| `OSPI_STATMATCH(ospix)` | `REG32((ospix) + 0x00000088U)` | OSPI status match register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L54) |
| `OSPI_INTERVAL(ospix)` | `REG32((ospix) + 0x00000090U)` | OSPI interval register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L55) |
| `OSPI_TCFG(ospix)` | `REG32((ospix) + 0x00000100U)` | OSPI transfer configuration register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L56) |
| `OSPI_TIMCFG(ospix)` | `REG32((ospix) + 0x00000108U)` | OSPI timing configuration register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L57) |
| `OSPI_INS(ospix)` | `REG32((ospix) + 0x00000110U)` | OSPI instruction register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L58) |
| `OSPI_ALTE(ospix)` | `REG32((ospix) + 0x00000120U)` | OSPI alternate bytes register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L59) |
| `OSPI_WPTCFG(ospix)` | `REG32((ospix) + 0x00000140U)` | OSPI wrap transfer configuration register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L60) |
| `OSPI_WPTIMCFG(ospix)` | `REG32((ospix) + 0x00000148U)` | OSPI wrap timing configuration register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L61) |
| `OSPI_WPINS(ospix)` | `REG32((ospix) + 0x00000150U)` | OSPI wrap instruction register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L62) |
| `OSPI_WPALTE(ospix)` | `REG32((ospix) + 0x00000160U)` | OSPI wrap alternate bytes register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L63) |
| `OSPI_WTCFG(ospix)` | `REG32((ospix) + 0x00000180U)` | OSPI write transfer configuration register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L64) |
| `OSPI_WTIMCFG(ospix)` | `REG32((ospix) + 0x00000188U)` | OSPI write timing configuration register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L65) |
| `OSPI_WINS(ospix)` | `REG32((ospix) + 0x00000190U)` | OSPI write instruction register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L66) |
| `OSPI_WALTE(ospix)` | `REG32((ospix) + 0x000001A0U)` | OSPI write alternate bytes register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L67) |
| `OSPI_CTL_OSPIEN` | `BIT(0)` | enable the quadspi | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L71) |
| `OSPI_CTL_DMAEN` | `BIT(2)` | dma enable | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L73) |
| `OSPI_CTL_FTL` | `BITS(8,12)` | fifo threshold level | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L74) |
| `OSPI_CTL_TERRIE` | `BIT(16)` | transfer error interrupt enable | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L75) |
| `OSPI_CTL_TCIE` | `BIT(17)` | transfer complete interrupt enable | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L76) |
| `OSPI_CTL_FTIE` | `BIT(18)` | fifo threshold interrupt enable | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L77) |
| `OSPI_CTL_SMIE` | `BIT(19)` | status match interrupt enable | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L78) |
| `OSPI_CTL_SPS` | `BIT(22)` | status polling mode stop | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L79) |
| `OSPI_CTL_SPMOD` | `BIT(23)` | status polling match mode | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L80) |
| `OSPI_CTL_FMOD` | `BITS(28,29)` | functional mode select | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L81) |
| `OSPI_DCFG0_CSHC` | `BITS(8,13)` | chip select high cycle | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L84) |
| `OSPI_DCFG0_MESZ` | `BITS(16,20)` | memory size | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L85) |
| `OSPI_DCFG0_DTYSEL` | `BITS(24,26)` | select device type | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L86) |
| `OSPI_DCFG1_PSC` | `BITS(0,7)` | prescaler set | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L89) |
| `OSPI_DCFG1_WPSZ` | `BITS(16,18)` | wrap size | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L90) |
| `OSPI_STAT_TERR` | `BIT(0)` | transfer error flag | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L93) |
| `OSPI_STAT_TC` | `BIT(1)` | transfer complete flag | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L94) |
| `OSPI_STAT_FT` | `BIT(2)` | fifo threshold flag | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L95) |
| `OSPI_STAT_SM` | `BIT(3)` | status match flag | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L96) |
| `OSPI_STAT_BUSY` | `BIT(5)` | busy flag | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L97) |
| `OSPI_STAT_FL` | `BITS(8,13)` | fifo level | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L98) |
| `OSPI_STATC_TERRC` | `BIT(0)` | clear transfer error flag | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L101) |
| `OSPI_STATC_TCC` | `BIT(1)` | clear transfer complete flag | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L102) |
| `OSPI_STATC_SMC` | `BIT(3)` | clear status match flag | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L103) |
| `OSPI_DTLEN_DTLEN` | `BITS(0,31)` | data length | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L106) |
| `OSPI_ADDR_ADDR` | `BITS(0,31)` | address to be send to the external flash memory | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L109) |
| `OSPI_DATA_DATA` | `BITS(0,31)` | data to be transferred through the flash memory | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L112) |
| `OSPI_STATMK_MASK` | `BITS(0,31)` | status mask | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L115) |
| `OSPI_STATMATCH_MATCH` | `BITS(0,31)` | status match | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L118) |
| `OSPI_INTERVAL_INTERVAL` | `BITS(0,15)` | interval cycle | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L121) |
| `OSPI_TCFG_IMOD` | `BITS(0,2)` | instruction mode | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L124) |
| `OSPI_TCFG_INSSZ` | `BITS(4,5)` | instruction size | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L125) |
| `OSPI_TCFG_ADDRMOD` | `BITS(8,10)` | address mode | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L126) |
| `OSPI_TCFG_ADDRDTR` | `BIT(11)` | address double transfer rate | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L127) |
| `OSPI_TCFG_ADDRSZ` | `BITS(12,13)` | address size | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L128) |
| `OSPI_TCFG_ALTEMOD` | `BITS(16,18)` | alternate bytes mode | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L129) |
| `OSPI_TCFG_ABDTR` | `BIT(19)` | alternate bytes double transfer rate | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L130) |
| `OSPI_TCFG_ALTESZ` | `BITS(20,21)` | alternate bytes size | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L131) |
| `OSPI_TCFG_DATAMOD` | `BITS(24,26)` | data mode | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L132) |
| `OSPI_TCFG_DADTR` | `BIT(27)` | data double transfer rate | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L133) |
| `OSPI_TIMCFG_DUMYC` | `BITS(0,4)` | number of dummy cycles | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L136) |
| `OSPI_TIMCFG_DEHQC` | `BIT(27)` | delay hold quarter cycle | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L137) |
| `OSPI_TIMCFG_SSAMPLE` | `BIT(30)` | sample shift | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L138) |
| `OSPI_INS_INSTRUCTION` | `BITS(0,31)` | command information to be send to the flash memory | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L141) |
| `OSPI_ALTE_ALTE` | `BITS(0,31)` | alternate bytes to be send to the flash memory | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L144) |
| `OSPI_WPTCFG_IMOD` | `BITS(0,2)` | instruction mode | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L147) |
| `OSPI_WPTCFG_INSSZ` | `BITS(4,5)` | instruction size | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L148) |
| `OSPI_WPTCFG_ADDRMOD` | `BITS(8,10)` | address mode | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L149) |
| `OSPI_WPTCFG_ADDRDTR` | `BIT(11)` | address double transfer rate | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L150) |
| `OSPI_WPTCFG_ADDRSZ` | `BITS(12,13)` | address size | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L151) |
| `OSPI_WPTCFG_ALTEMOD` | `BITS(16,18)` | alternate bytes mode | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L152) |
| `OSPI_WPTCFG_ABDTR` | `BIT(19)` | alternate bytes double transfer rate | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L153) |
| `OSPI_WPTCFG_ALTESZ` | `BITS(20,21)` | alternate bytes size | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L154) |
| `OSPI_WPTCFG_DATAMOD` | `BITS(24,26)` | data mode | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L155) |
| `OSPI_WPTCFG_DADTR` | `BIT(27)` | data double transfer rate | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L156) |
| `OSPI_WPTIMCFG_DUMYC` | `BITS(0,4)` | number of dummy cycles | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L159) |
| `OSPI_WPTIMCFG_DEHQC` | `BIT(28)` | delay hold quarter cycle | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L160) |
| `OSPI_WPTIMCFG_SSAMPLE` | `BIT(30)` | sample shift | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L161) |
| `OSPI_WPINS_INSTRUCTION` | `BITS(0,31)` | command information to be send to the flash memory | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L164) |
| `OSPI_WPALTE_ALTE` | `BITS(0,31)` | optional data to be send to the flash memory | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L167) |
| `OSPI_WTCFG_IMOD` | `BITS(0,2)` | instruction mode | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L170) |
| `OSPI_WTCFG_INSSZ` | `BITS(4,5)` | instruction size | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L171) |
| `OSPI_WTCFG_ADDRMOD` | `BITS(8,10)` | address mode | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L172) |
| `OSPI_WTCFG_ADDRDTR` | `BIT(11)` | address double transfer rate | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L173) |
| `OSPI_WTCFG_ADDRSZ` | `BITS(12,13)` | address size | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L174) |
| `OSPI_WTCFG_ALTEMOD` | `BITS(16,18)` | alternate bytes mode | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L175) |
| `OSPI_WTCFG_ABDTR` | `BIT(19)` | alternate bytes double transfer rate | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L176) |
| `OSPI_WTCFG_ALTESZ` | `BITS(20,21)` | alternate bytes size | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L177) |
| `OSPI_WTCFG_DATAMOD` | `BITS(24,26)` | data mode | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L178) |
| `OSPI_WTCFG_DADTR` | `BIT(27)` | data double transfer rate | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L179) |
| `OSPI_WTIMCFG_DUMYC` | `BITS(0,4)` | number of dummy cycles | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L182) |
| `OSPI_WINS_INSTRUCTION` | `BITS(0,31)` | command information to be send to the flash memory | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L185) |
| `OSPI_WALTE_ALTE` | `BITS(0,31)` | optional data to be send to the flash memory | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L188) |
| `OSPI_HBLCFG_LMOD` | `BIT(0)` | latency mode | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L191) |
| `OSPI_HBLCFG_WZLAT` | `BIT(1)` | write zero latency | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L192) |
| `OSPI_HBLCFG_ACCTM` | `BITS(8,15)` | access time | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L193) |
| `OSPI_HBLCFG_RWRTM` | `BITS(16,23)` | read write recovery time | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L194) |
| `OSPI_AUTOMATIC_STOP_MATCH` | `OSPI_CTL_SPS` | status polling mode stop in match | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L273) |
| `OSPI_MATCH_MODE_AND` | `0x00000000U` | OSPI status polling match mode and | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L276) |
| `OSPI_MATCH_MODE_OR` | `OSPI_CTL_SPMOD` | OSPI status polling match mode or | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L277) |
| `OSPI_FMOD(regval)` | `(BITS(28,29) & ((uint32_t)(regval) << 28U))` | — | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L280) |
| `OSPI_INDIRECT_WRITE` | `OSPI_FMOD(0)` | OSPI indirect write mode | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L281) |
| `OSPI_INDIRECT_READ` | `OSPI_FMOD(1)` | OSPI indirect read mode | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L282) |
| `OSPI_STATUS_POLLING` | `OSPI_FMOD(2)` | OSPI status polling mode | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L283) |
| `OSPI_MEMORY_MAPPED` | `OSPI_FMOD(3)` | OSPI memory mapped mode | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L284) |
| `OSPI_FTL(regval)` | `(BITS(8,12) & ((uint32_t)(regval) << 8U))` | — | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L287) |
| `OSPI_FIFO_THRESHOLD_1` | `OSPI_FTL(0) /*!< in indirect write mode, there are 1 or more free bytes available to be written to the FIFO,` | — | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L288) |
| `OSPI_FIFO_THRESHOLD_2` | `OSPI_FTL(1) /*!< in indirect write mode, there are 2 or more free bytes available to be written to the FIFO,` | — | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L290) |
| `OSPI_FIFO_THRESHOLD_3` | `OSPI_FTL(2) /*!< in indirect write mode, there are 3 or more free bytes available to be written to the FIFO,` | — | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L292) |
| `OSPI_FIFO_THRESHOLD_4` | `OSPI_FTL(3) /*!< in indirect write mode, there are 4 or more free bytes available to be written to the FIFO,` | — | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L294) |
| `OSPI_FIFO_THRESHOLD_5` | `OSPI_FTL(4) /*!< in indirect write mode, there are 5 or more free bytes available to be written to the FIFO,` | — | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L296) |
| `OSPI_FIFO_THRESHOLD_6` | `OSPI_FTL(5) /*!< in indirect write mode, there are 6 or more free bytes available to be written to the FIFO,` | — | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L298) |
| `OSPI_FIFO_THRESHOLD_7` | `OSPI_FTL(6) /*!< in indirect write mode, there are 7 or more free bytes available to be written to the FIFO,` | — | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L300) |
| `OSPI_FIFO_THRESHOLD_8` | `OSPI_FTL(7) /*!< in indirect write mode, there are 8 or more free bytes available to be written to the FIFO,` | — | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L302) |
| `OSPI_FIFO_THRESHOLD_9` | `OSPI_FTL(8) /*!< in indirect write mode, there are 9 or more free bytes available to be written to the FIFO,` | — | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L304) |
| `OSPI_FIFO_THRESHOLD_10` | `OSPI_FTL(9) /*!< in indirect write mode, there are 10 or more free bytes available to be written to the FIFO,` | — | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L306) |
| `OSPI_FIFO_THRESHOLD_11` | `OSPI_FTL(10) /*!< in indirect write mode, there are 11 or more free bytes available to be written to the FIFO,` | — | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L308) |
| `OSPI_FIFO_THRESHOLD_12` | `OSPI_FTL(11) /*!< in indirect write mode, there are 12 or more free bytes available to be written to the FIFO,` | — | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L310) |
| `OSPI_FIFO_THRESHOLD_13` | `OSPI_FTL(12) /*!< in indirect write mode, there are 13 or more free bytes available to be written to the FIFO,` | — | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L312) |
| `OSPI_FIFO_THRESHOLD_14` | `OSPI_FTL(13) /*!< in indirect write mode, there are 14 or more free bytes available to be written to the FIFO,` | — | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L314) |
| `OSPI_FIFO_THRESHOLD_15` | `OSPI_FTL(14) /*!< in indirect write mode, there are 15 or more free bytes available to be written to the FIFO,` | — | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L316) |
| `OSPI_FIFO_THRESHOLD_16` | `OSPI_FTL(15) /*!< in indirect write mode, there are 16 or more free bytes available to be written to the FIFO,` | — | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L318) |
| `OSPI_FIFO_THRESHOLD_17` | `OSPI_FTL(16) /*!< in indirect write mode, there are 17 or more free bytes available to be written to the FIFO,` | — | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L320) |
| `OSPI_FIFO_THRESHOLD_18` | `OSPI_FTL(17) /*!< in indirect write mode, there are 18 or more free bytes available to be written to the FIFO,` | — | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L322) |
| `OSPI_FIFO_THRESHOLD_19` | `OSPI_FTL(18) /*!< in indirect write mode, there are 19 or more free bytes available to be written to the FIFO,` | — | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L324) |
| `OSPI_FIFO_THRESHOLD_20` | `OSPI_FTL(19) /*!< in indirect write mode, there are 20 or more free bytes available to be written to the FIFO,` | — | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L326) |
| `OSPI_FIFO_THRESHOLD_21` | `OSPI_FTL(20) /*!< in indirect write mode, there are 21 or more free bytes available to be written to the FIFO,` | — | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L328) |
| `OSPI_FIFO_THRESHOLD_22` | `OSPI_FTL(21) /*!< in indirect write mode, there are 22 or more free bytes available to be written to the FIFO,` | — | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L330) |
| `OSPI_FIFO_THRESHOLD_23` | `OSPI_FTL(22) /*!< in indirect write mode, there are 23 or more free bytes available to be written to the FIFO,` | — | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L332) |
| `OSPI_FIFO_THRESHOLD_24` | `OSPI_FTL(23) /*!< in indirect write mode, there are 24 or more free bytes available to be written to the FIFO,` | — | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L334) |
| `OSPI_FIFO_THRESHOLD_25` | `OSPI_FTL(24) /*!< in indirect write mode, there are 25 or more free bytes available to be written to the FIFO,` | — | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L336) |
| `OSPI_FIFO_THRESHOLD_26` | `OSPI_FTL(25) /*!< in indirect write mode, there are 26 or more free bytes available to be written to the FIFO,` | — | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L338) |
| `OSPI_FIFO_THRESHOLD_27` | `OSPI_FTL(26) /*!< in indirect write mode, there are 27 or more free bytes available to be written to the FIFO,` | — | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L340) |
| `OSPI_FIFO_THRESHOLD_28` | `OSPI_FTL(27) /*!< in indirect write mode, there are 28 or more free bytes available to be written to the FIFO,` | — | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L342) |
| `OSPI_FIFO_THRESHOLD_29` | `OSPI_FTL(28) /*!< in indirect write mode, there are 29 or more free bytes available to be written to the FIFO,` | — | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L344) |
| `OSPI_FIFO_THRESHOLD_30` | `OSPI_FTL(29) /*!< in indirect write mode, there are 30 or more free bytes available to be written to the FIFO,` | — | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L346) |
| `OSPI_FIFO_THRESHOLD_31` | `OSPI_FTL(30) /*!< in indirect write mode, there are 31 or more free bytes available to be written to the FIFO,` | — | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L348) |
| `OSPI_FIFO_THRESHOLD_32` | `OSPI_FTL(31) /*!< in indirect write mode, there are 32 or more free bytes available to be written to the FIFO,` | — | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L350) |
| `OSPI_CSHC(regval)` | `(BITS(8,13) & ((uint32_t)(regval) << 8U))` | — | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L354) |
| `OSPI_CS_HIGH_TIME_1_CYCLE` | `OSPI_CSHC(0)` | OSPI csn stays high for at least 1 cycle | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L355) |
| `OSPI_CS_HIGH_TIME_2_CYCLE` | `OSPI_CSHC(1)` | OSPI csn stays high for at least 2 cycle | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L356) |
| `OSPI_CS_HIGH_TIME_3_CYCLE` | `OSPI_CSHC(2)` | OSPI csn stays high for at least 3 cycle | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L357) |
| `OSPI_CS_HIGH_TIME_4_CYCLE` | `OSPI_CSHC(3)` | OSPI csn stays high for at least 4 cycle | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L358) |
| `OSPI_CS_HIGH_TIME_5_CYCLE` | `OSPI_CSHC(4)` | OSPI csn stays high for at least 5 cycle | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L359) |
| `OSPI_CS_HIGH_TIME_6_CYCLE` | `OSPI_CSHC(5)` | OSPI csn stays high for at least 6 cycle | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L360) |
| `OSPI_CS_HIGH_TIME_7_CYCLE` | `OSPI_CSHC(6)` | OSPI csn stays high for at least 7 cycle | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L361) |
| `OSPI_CS_HIGH_TIME_8_CYCLE` | `OSPI_CSHC(7)` | OSPI csn stays high for at least 8 cycle | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L362) |
| `OSPI_CS_HIGH_TIME_9_CYCLE` | `OSPI_CSHC(8)` | OSPI csn stays high for at least 9 cycle | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L363) |
| `OSPI_CS_HIGH_TIME_10_CYCLE` | `OSPI_CSHC(9)` | OSPI csn stays high for at least 10 cycle | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L364) |
| `OSPI_CS_HIGH_TIME_11_CYCLE` | `OSPI_CSHC(10)` | OSPI csn stays high for at least 11 cycle | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L365) |
| `OSPI_CS_HIGH_TIME_12_CYCLE` | `OSPI_CSHC(11)` | OSPI csn stays high for at least 12 cycle | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L366) |
| `OSPI_CS_HIGH_TIME_13_CYCLE` | `OSPI_CSHC(12)` | OSPI csn stays high for at least 13 cycle | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L367) |
| `OSPI_CS_HIGH_TIME_14_CYCLE` | `OSPI_CSHC(13)` | OSPI csn stays high for at least 14 cycle | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L368) |
| `OSPI_CS_HIGH_TIME_15_CYCLE` | `OSPI_CSHC(14)` | OSPI csn stays high for at least 15 cycle | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L369) |
| `OSPI_CS_HIGH_TIME_16_CYCLE` | `OSPI_CSHC(15)` | OSPI csn stays high for at least 16 cycle | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L370) |
| `OSPI_CS_HIGH_TIME_17_CYCLE` | `OSPI_CSHC(16)` | OSPI csn stays high for at least 17 cycle | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L371) |
| `OSPI_CS_HIGH_TIME_18_CYCLE` | `OSPI_CSHC(17)` | OSPI csn stays high for at least 18 cycle | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L372) |
| `OSPI_CS_HIGH_TIME_19_CYCLE` | `OSPI_CSHC(18)` | OSPI csn stays high for at least 19 cycle | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L373) |
| `OSPI_CS_HIGH_TIME_20_CYCLE` | `OSPI_CSHC(19)` | OSPI csn stays high for at least 20 cycle | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L374) |
| `OSPI_CS_HIGH_TIME_21_CYCLE` | `OSPI_CSHC(20)` | OSPI csn stays high for at least 21 cycle | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L375) |
| `OSPI_CS_HIGH_TIME_22_CYCLE` | `OSPI_CSHC(21)` | OSPI csn stays high for at least 22 cycle | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L376) |
| `OSPI_CS_HIGH_TIME_23_CYCLE` | `OSPI_CSHC(22)` | OSPI csn stays high for at least 23 cycle | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L377) |
| `OSPI_CS_HIGH_TIME_24_CYCLE` | `OSPI_CSHC(23)` | OSPI csn stays high for at least 24 cycle | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L378) |
| `OSPI_CS_HIGH_TIME_25_CYCLE` | `OSPI_CSHC(24)` | OSPI csn stays high for at least 25 cycle | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L379) |
| `OSPI_CS_HIGH_TIME_26_CYCLE` | `OSPI_CSHC(25)` | OSPI csn stays high for at least 26 cycle | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L380) |
| `OSPI_CS_HIGH_TIME_27_CYCLE` | `OSPI_CSHC(26)` | OSPI csn stays high for at least 27 cycle | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L381) |
| `OSPI_CS_HIGH_TIME_28_CYCLE` | `OSPI_CSHC(27)` | OSPI csn stays high for at least 28 cycle | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L382) |
| `OSPI_CS_HIGH_TIME_29_CYCLE` | `OSPI_CSHC(28)` | OSPI csn stays high for at least 29 cycle | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L383) |
| `OSPI_CS_HIGH_TIME_30_CYCLE` | `OSPI_CSHC(29)` | OSPI csn stays high for at least 30 cycle | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L384) |
| `OSPI_CS_HIGH_TIME_31_CYCLE` | `OSPI_CSHC(30)` | OSPI csn stays high for at least 31 cycle | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L385) |
| `OSPI_CS_HIGH_TIME_32_CYCLE` | `OSPI_CSHC(31)` | OSPI csn stays high for at least 32 cycle | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L386) |
| `OSPI_CS_HIGH_TIME_33_CYCLE` | `OSPI_CSHC(32)` | OSPI csn stays high for at least 33 cycle | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L387) |
| `OSPI_CS_HIGH_TIME_34_CYCLE` | `OSPI_CSHC(33)` | OSPI csn stays high for at least 34 cycle | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L388) |
| `OSPI_CS_HIGH_TIME_35_CYCLE` | `OSPI_CSHC(34)` | OSPI csn stays high for at least 35 cycle | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L389) |
| `OSPI_CS_HIGH_TIME_36_CYCLE` | `OSPI_CSHC(35)` | OSPI csn stays high for at least 36 cycle | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L390) |
| `OSPI_CS_HIGH_TIME_37_CYCLE` | `OSPI_CSHC(36)` | OSPI csn stays high for at least 37 cycle | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L391) |
| `OSPI_CS_HIGH_TIME_38_CYCLE` | `OSPI_CSHC(37)` | OSPI csn stays high for at least 38 cycle | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L392) |
| `OSPI_CS_HIGH_TIME_39_CYCLE` | `OSPI_CSHC(38)` | OSPI csn stays high for at least 39 cycle | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L393) |
| `OSPI_CS_HIGH_TIME_40_CYCLE` | `OSPI_CSHC(39)` | OSPI csn stays high for at least 40 cycle | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L394) |
| `OSPI_CS_HIGH_TIME_41_CYCLE` | `OSPI_CSHC(40)` | OSPI csn stays high for at least 41 cycle | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L395) |
| `OSPI_CS_HIGH_TIME_42_CYCLE` | `OSPI_CSHC(41)` | OSPI csn stays high for at least 42 cycle | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L396) |
| `OSPI_CS_HIGH_TIME_43_CYCLE` | `OSPI_CSHC(42)` | OSPI csn stays high for at least 43 cycle | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L397) |
| `OSPI_CS_HIGH_TIME_44_CYCLE` | `OSPI_CSHC(43)` | OSPI csn stays high for at least 44 cycle | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L398) |
| `OSPI_CS_HIGH_TIME_45_CYCLE` | `OSPI_CSHC(44)` | OSPI csn stays high for at least 45 cycle | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L399) |
| `OSPI_CS_HIGH_TIME_46_CYCLE` | `OSPI_CSHC(45)` | OSPI csn stays high for at least 46 cycle | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L400) |
| `OSPI_CS_HIGH_TIME_47_CYCLE` | `OSPI_CSHC(46)` | OSPI csn stays high for at least 47 cycle | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L401) |
| `OSPI_CS_HIGH_TIME_48_CYCLE` | `OSPI_CSHC(47)` | OSPI csn stays high for at least 48 cycle | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L402) |
| `OSPI_CS_HIGH_TIME_49_CYCLE` | `OSPI_CSHC(48)` | OSPI csn stays high for at least 49 cycle | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L403) |
| `OSPI_CS_HIGH_TIME_50_CYCLE` | `OSPI_CSHC(49)` | OSPI csn stays high for at least 50 cycle | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L404) |
| `OSPI_CS_HIGH_TIME_51_CYCLE` | `OSPI_CSHC(50)` | OSPI csn stays high for at least 51 cycle | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L405) |
| `OSPI_CS_HIGH_TIME_52_CYCLE` | `OSPI_CSHC(51)` | OSPI csn stays high for at least 52 cycle | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L406) |
| `OSPI_CS_HIGH_TIME_53_CYCLE` | `OSPI_CSHC(52)` | OSPI csn stays high for at least 53 cycle | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L407) |
| `OSPI_CS_HIGH_TIME_54_CYCLE` | `OSPI_CSHC(53)` | OSPI csn stays high for at least 54 cycle | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L408) |
| `OSPI_CS_HIGH_TIME_55_CYCLE` | `OSPI_CSHC(54)` | OSPI csn stays high for at least 55 cycle | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L409) |
| `OSPI_CS_HIGH_TIME_56_CYCLE` | `OSPI_CSHC(55)` | OSPI csn stays high for at least 56 cycle | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L410) |
| `OSPI_CS_HIGH_TIME_57_CYCLE` | `OSPI_CSHC(56)` | OSPI csn stays high for at least 57 cycle | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L411) |
| `OSPI_CS_HIGH_TIME_58_CYCLE` | `OSPI_CSHC(57)` | OSPI csn stays high for at least 58 cycle | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L412) |
| `OSPI_CS_HIGH_TIME_59_CYCLE` | `OSPI_CSHC(58)` | OSPI csn stays high for at least 59 cycle | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L413) |
| `OSPI_CS_HIGH_TIME_60_CYCLE` | `OSPI_CSHC(59)` | OSPI csn stays high for at least 60 cycle | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L414) |
| `OSPI_CS_HIGH_TIME_61_CYCLE` | `OSPI_CSHC(60)` | OSPI csn stays high for at least 61 cycle | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L415) |
| `OSPI_CS_HIGH_TIME_62_CYCLE` | `OSPI_CSHC(61)` | OSPI csn stays high for at least 62 cycle | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L416) |
| `OSPI_CS_HIGH_TIME_63_CYCLE` | `OSPI_CSHC(62)` | OSPI csn stays high for at least 63 cycle | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L417) |
| `OSPI_CS_HIGH_TIME_64_CYCLE` | `OSPI_CSHC(63)` | OSPI csn stays high for at least 64 cycle | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L418) |
| `OSPI_MESZ(regval)` | `(BITS(16,20) & ((uint32_t)(regval) << 16U))` | — | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L421) |
| `OSPI_MESZ_2_BYTES` | `OSPI_MESZ(0)` | the size of external memory is 2 bytes | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L422) |
| `OSPI_MESZ_4_BYTES` | `OSPI_MESZ(1)` | the size of external memory is 4 bytes | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L423) |
| `OSPI_MESZ_8_BYTES` | `OSPI_MESZ(2)` | the size of external memory is 8 bytes | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L424) |
| `OSPI_MESZ_16_BYTES` | `OSPI_MESZ(3)` | the size of external memory is 16 bytes | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L425) |
| `OSPI_MESZ_32_BYTES` | `OSPI_MESZ(4)` | the size of external memory is 32 bytes | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L426) |
| `OSPI_MESZ_64_BYTES` | `OSPI_MESZ(5)` | the size of external memory is 64 bytes | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L427) |
| `OSPI_MESZ_128_BYTES` | `OSPI_MESZ(6)` | the size of external memory is 128 bytes | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L428) |
| `OSPI_MESZ_256_BYTES` | `OSPI_MESZ(7)` | the size of external memory is 256 bytes | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L429) |
| `OSPI_MESZ_512_BYTES` | `OSPI_MESZ(8)` | the size of external memory is 512 bytes | \[430\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L430) |
| `OSPI_MESZ_1024_BYTES` | `OSPI_MESZ(9)` | the size of external memory is 1024 bytes | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L431) |
| `OSPI_MESZ_2_KBS` | `OSPI_MESZ(10)` | the size of external memory is 2 KB | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L432) |
| `OSPI_MESZ_4_KBS` | `OSPI_MESZ(11)` | the size of external memory is 4 KB | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L433) |
| `OSPI_MESZ_8_KBS` | `OSPI_MESZ(12)` | the size of external memory is 8 KB | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L434) |
| `OSPI_MESZ_16_KBS` | `OSPI_MESZ(13)` | the size of external memory is 16 KB | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L435) |
| `OSPI_MESZ_32_KBS` | `OSPI_MESZ(14)` | the size of external memory is 32 KB | \[436\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L436) |
| `OSPI_MESZ_64_KBS` | `OSPI_MESZ(15)` | the size of external memory is 64 KB | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L437) |
| `OSPI_MESZ_128_KBS` | `OSPI_MESZ(16)` | the size of external memory is 128 KB | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L438) |
| `OSPI_MESZ_256_KBS` | `OSPI_MESZ(17)` | the size of external memory is 256 KB | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L439) |
| `OSPI_MESZ_512_KBS` | `OSPI_MESZ(18)` | the size of external memory is 512 KB | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L440) |
| `OSPI_MESZ_1024_KBS` | `OSPI_MESZ(19)` | the size of external memory is 1024 KBS | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L441) |
| `OSPI_MESZ_2_MBS` | `OSPI_MESZ(20)` | the size of external memory is 2 MB | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L442) |
| `OSPI_MESZ_4_MBS` | `OSPI_MESZ(21)` | the size of external memory is 4 MB | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L443) |
| `OSPI_MESZ_8_MBS` | `OSPI_MESZ(22)` | the size of external memory is 8 MB | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L444) |
| `OSPI_MESZ_16_MBS` | `OSPI_MESZ(23)` | the size of external memory is 16 MB | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L445) |
| `OSPI_MESZ_32_MBS` | `OSPI_MESZ(24)` | the size of external memory is 32 MB | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L446) |
| `OSPI_MESZ_64_MBS` | `OSPI_MESZ(25)` | the size of external memory is 64 MB | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L447) |
| `OSPI_MESZ_128_MBS` | `OSPI_MESZ(26)` | the size of external memory is 128 MB | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L448) |
| `OSPI_MESZ_256_MBS` | `OSPI_MESZ(27)` | the size of external memory is 256 MB | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L449) |
| `OSPI_MESZ_512_MBS` | `OSPI_MESZ(28)` | the size of external memory is 512 MB | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L450) |
| `OSPI_MESZ_1024_MBS` | `OSPI_MESZ(29)` | the size of external memory is 1024 MB | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L451) |
| `OSPI_MESZ_2048_MBS` | `OSPI_MESZ(30)` | the size of external memory is 2048 MB | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L452) |
| `OSPI_MESZ_4096_MBS` | `OSPI_MESZ(31)` | the size of external memory is 4096 MB | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L453) |
| `OSPI_DTYSEL(regval)` | `(BITS(24,26) & ((uint32_t)(regval) << 24U))` | — | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L456) |
| `OSPI_MICRON_MODE` | `OSPI_DTYSEL(0)` | device type select micron mode | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L457) |
| `OSPI_MACRONIX_MODE` | `OSPI_DTYSEL(1)` | device type select micronix mode | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L458) |
| `OSPI_STANDARD_MODE` | `OSPI_DTYSEL(2)` | device type select standard mode | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L459) |
| `OSPI_MACRONIX_RAM_MODE` | `OSPI_DTYSEL(3)` | device type select micronix ram mode | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L460) |
| `OSPI_RESERVE_MODE` | `OSPI_DTYSEL(7)` | reserve mode, not use | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L461) |
| `OSPI_PSC(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0U))` | — | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L464) |
| `OSPI_WPSZ(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | — | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L467) |
| `OSPI_DIRECT` | `OSPI_WPSZ(0)` | external memory indirect device does not support wrap read | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L468) |
| `OSPI_WRAP_16BYTES` | `OSPI_WPSZ(2)` | external memory device supports wrap size of 16 bytes | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L469) |
| `OSPI_WRAP_32BYTES` | `OSPI_WPSZ(3)` | external memory device supports wrap size of 32 bytes | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L470) |
| `OSPI_WRAP_64BYTES` | `OSPI_WPSZ(4)` | external memory device supports wrap size of 64 bytes | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L471) |
| `OSPI_WRAP_128BYTES` | `OSPI_WPSZ(5)` | external memory device supports wrap size of 128 bytes | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L472) |
| `OSPI_OPTYPE_COMMON_CFG` | `((uint32_t)0x00000000U)` | common configuration (indirect or auto-polling mode) | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L476) |
| `OSPI_OPTYPE_READ_CFG` | `((uint32_t)0x00000001U)` | read configuration (memory-mapped mode) | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L477) |
| `OSPI_OPTYPE_WRITE_CFG` | `((uint32_t)0x00000002U)` | write configuration (memory-mapped mode) | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L478) |
| `OSPI_OPTYPE_WRAP_CFG` | `((uint32_t)0x00000003U)` | wrap configuration (memory-mapped mode) | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L479) |
| `OSPI_IMOD(regval)` | `(BITS(0,2) & ((uint32_t)(regval) << 0U))` | — | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L482) |
| `OSPI_INSTRUCTION_NONE` | `OSPI_IMOD(0)` | no instruction mode | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L483) |
| `OSPI_INSTRUCTION_1_LINE` | `OSPI_IMOD(1)` | instruction mode on a single line | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L484) |
| `OSPI_INSTRUCTION_2_LINES` | `OSPI_IMOD(2)` | instruction mode on two lines | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L485) |
| `OSPI_INSTRUCTION_4_LINES` | `OSPI_IMOD(3)` | instruction mode on four lines | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L486) |
| `OSPI_INSTRUCTION_8_LINES` | `OSPI_IMOD(4)` | instruction mode on eight lines | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L487) |
| `OSPI_INSSZ(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | — | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L490) |
| `OSPI_INSTRUCTION_8_BITS` | `OSPI_INSSZ(0)` | instruction size on 8-bit address | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L491) |
| `OSPI_INSTRUCTION_16_BITS` | `OSPI_INSSZ(1)` | instruction size on 16-bit address | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L492) |
| `OSPI_INSTRUCTION_24_BITS` | `OSPI_INSSZ(2)` | instruction size on 24-bit address | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L493) |
| `OSPI_INSTRUCTION_32_BITS` | `OSPI_INSSZ(3)` | instruction size on 32-bit address | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L494) |
| `OSPI_ADDRMOD(regval)` | `(BITS(8,10) & ((uint32_t)(regval) << 8U))` | — | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L497) |
| `OSPI_ADDRESS_NONE` | `OSPI_ADDRMOD(0)` | no address mode | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L498) |
| `OSPI_ADDRESS_1_LINE` | `OSPI_ADDRMOD(1)` | address mode on a single line | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L499) |
| `OSPI_ADDRESS_2_LINES` | `OSPI_ADDRMOD(2)` | address mode on two lines | \[500\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L500) |
| `OSPI_ADDRESS_4_LINES` | `OSPI_ADDRMOD(3)` | address mode on four lines | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L501) |
| `OSPI_ADDRESS_8_LINES` | `OSPI_ADDRMOD(4)` | address mode on eight lines | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L502) |
| `OSPI_ADDRSZ(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12U))` | — | \[505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L505) |
| `OSPI_ADDRESS_8_BITS` | `OSPI_ADDRSZ(0)` | address size on 8-bit address | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L506) |
| `OSPI_ADDRESS_16_BITS` | `OSPI_ADDRSZ(1)` | address size on 16-bit address | \[507\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L507) |
| `OSPI_ADDRESS_24_BITS` | `OSPI_ADDRSZ(2)` | address size on 24-bit address | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L508) |
| `OSPI_ADDRESS_32_BITS` | `OSPI_ADDRSZ(3)` | address size on 32-bit address | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L509) |
| `OSPI_ADDRDTR_MODE_DISABLE` | `0x00000000U` | address double transfer rate mode disable | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L512) |
| `OSPI_ADDRDTR_MODE_ENABLE` | `OSPI_TCFG_ADDRDTR` | address double transfer rate mode disable | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L513) |
| `OSPI_ALTEMOD(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | — | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L516) |
| `OSPI_ALTERNATE_BYTES_NONE` | `OSPI_ALTEMOD(0)` | no alternate bytes mode | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L517) |
| `OSPI_ALTERNATE_BYTES_1_LINE` | `OSPI_ALTEMOD(1)` | alternate bytes mode on a single line | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L518) |
| `OSPI_ALTERNATE_BYTES_2_LINES` | `OSPI_ALTEMOD(2)` | alternate bytes mode on two lines | \[519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L519) |
| `OSPI_ALTERNATE_BYTES_4_LINES` | `OSPI_ALTEMOD(3)` | alternate bytes mode on four lines | \[520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L520) |
| `OSPI_ALTERNATE_BYTES_8_LINES` | `OSPI_ALTEMOD(4)` | alternate bytes mode on eight lines | \[521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L521) |
| `OSPI_ALTESZ(regval)` | `(BITS(20,21) & ((uint32_t)(regval) << 20U))` | — | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L524) |
| `OSPI_ALTERNATE_BYTES_8_BITS` | `OSPI_ALTESZ(0)` | alternate bytes size on 8-bit address | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L525) |
| `OSPI_ALTERNATE_BYTES_16_BITS` | `OSPI_ALTESZ(1)` | alternate bytes size on 16-bit address | \[526\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L526) |
| `OSPI_ALTERNATE_BYTES_24_BITS` | `OSPI_ALTESZ(2)` | alternate bytes size on 24-bit address | \[527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L527) |
| `OSPI_ALTERNATE_BYTES_32_BITS` | `OSPI_ALTESZ(3)` | alternate bytes size on 32-bit address | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L528) |
| `OSPI_ABDTR_MODE_DISABLE` | `0x00000000U` | alternate bytes double transfer rate mode disable | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L531) |
| `OSPI_ABDTR_MODE_ENABLE` | `OSPI_TCFG_ABDTR` | alternate bytes double transfer rate mode enable | \[532\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L532) |
| `OSPI_DATAMOD(regval)` | `(BITS(24,26) & ((uint32_t)(regval) << 24U))` | — | \[535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L535) |
| `OSPI_DATA_NONE` | `OSPI_DATAMOD(0)` | no data mode | \[536\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L536) |
| `OSPI_DATA_1_LINE` | `OSPI_DATAMOD(1)` | data mode on a single line | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L537) |
| `OSPI_DATA_2_LINES` | `OSPI_DATAMOD(2)` | data mode on two lines | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L538) |
| `OSPI_DATA_4_LINES` | `OSPI_DATAMOD(3)` | data mode on four lines | \[539\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L539) |
| `OSPI_DATA_8_LINES` | `OSPI_DATAMOD(4)` | data mode on eight lines | \[540\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L540) |
| `OSPI_DADTR_MODE_DISABLE` | `0x00000000U` | data double transfer rate mode disable | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L543) |
| `OSPI_DADTR_MODE_ENABLE` | `OSPI_TCFG_DADTR` | data double transfer rate mode enable | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L544) |
| `OSPI_DUMYC(regval)` | `(BITS(0,4) & ((uint32_t)(regval) << 0U))` | — | \[547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L547) |
| `OSPI_DUMYC_CYCLES_0` | `OSPI_DUMYC(0)` | duration of the dummy instruction phase is 0 cycle | \[548\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L548) |
| `OSPI_DUMYC_CYCLES_1` | `OSPI_DUMYC(1)` | duration of the dummy instruction phase is 1 cycle | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L549) |
| `OSPI_DUMYC_CYCLES_2` | `OSPI_DUMYC(2)` | duration of the dummy instruction phase is 2 cycle | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L550) |
| `OSPI_DUMYC_CYCLES_3` | `OSPI_DUMYC(3)` | duration of the dummy instruction phase is 3 cycle | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L551) |
| `OSPI_DUMYC_CYCLES_4` | `OSPI_DUMYC(4)` | duration of the dummy instruction phase is 4 cycle | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L552) |
| `OSPI_DUMYC_CYCLES_5` | `OSPI_DUMYC(5)` | duration of the dummy instruction phase is 5 cycle | \[553\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L553) |
| `OSPI_DUMYC_CYCLES_6` | `OSPI_DUMYC(6)` | duration of the dummy instruction phase is 6 cycle | \[554\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L554) |
| `OSPI_DUMYC_CYCLES_7` | `OSPI_DUMYC(7)` | duration of the dummy instruction phase is 7 cycle | \[555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L555) |
| `OSPI_DUMYC_CYCLES_8` | `OSPI_DUMYC(8)` | duration of the dummy instruction phase is 8 cycle | \[556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L556) |
| `OSPI_DUMYC_CYCLES_9` | `OSPI_DUMYC(9)` | duration of the dummy instruction phase is 9 cycle | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L557) |
| `OSPI_DUMYC_CYCLES_10` | `OSPI_DUMYC(10)` | duration of the dummy instruction phase is 10 cycle | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L558) |
| `OSPI_DUMYC_CYCLES_11` | `OSPI_DUMYC(11)` | duration of the dummy instruction phase is 11 cycle | \[559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L559) |
| `OSPI_DUMYC_CYCLES_12` | `OSPI_DUMYC(12)` | duration of the dummy instruction phase is 12 cycle | \[560\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L560) |
| `OSPI_DUMYC_CYCLES_13` | `OSPI_DUMYC(13)` | duration of the dummy instruction phase is 13 cycle | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L561) |
| `OSPI_DUMYC_CYCLES_14` | `OSPI_DUMYC(14)` | duration of the dummy instruction phase is 14 cycle | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L562) |
| `OSPI_DUMYC_CYCLES_15` | `OSPI_DUMYC(15)` | duration of the dummy instruction phase is 15 cycle | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L563) |
| `OSPI_DUMYC_CYCLES_16` | `OSPI_DUMYC(16)` | duration of the dummy instruction phase is 16 cycle | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L564) |
| `OSPI_DUMYC_CYCLES_17` | `OSPI_DUMYC(17)` | duration of the dummy instruction phase is 17 cycle | \[565\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L565) |
| `OSPI_DUMYC_CYCLES_18` | `OSPI_DUMYC(18)` | duration of the dummy instruction phase is 18 cycle | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L566) |
| `OSPI_DUMYC_CYCLES_19` | `OSPI_DUMYC(19)` | duration of the dummy instruction phase is 19 cycle | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L567) |
| `OSPI_DUMYC_CYCLES_20` | `OSPI_DUMYC(20)` | duration of the dummy instruction phase is 20 cycle | \[568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L568) |
| `OSPI_DUMYC_CYCLES_21` | `OSPI_DUMYC(21)` | duration of the dummy instruction phase is 21 cycle | \[569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L569) |
| `OSPI_DUMYC_CYCLES_22` | `OSPI_DUMYC(22)` | duration of the dummy instruction phase is 22 cycle | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L570) |
| `OSPI_DUMYC_CYCLES_23` | `OSPI_DUMYC(23)` | duration of the dummy instruction phase is 23 cycle | \[571\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L571) |
| `OSPI_DUMYC_CYCLES_24` | `OSPI_DUMYC(24)` | duration of the dummy instruction phase is 24 cycle | \[572\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L572) |
| `OSPI_DUMYC_CYCLES_25` | `OSPI_DUMYC(25)` | duration of the dummy instruction phase is 25 cycle | \[573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L573) |
| `OSPI_DUMYC_CYCLES_26` | `OSPI_DUMYC(26)` | duration of the dummy instruction phase is 26 cycle | \[574\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L574) |
| `OSPI_DUMYC_CYCLES_27` | `OSPI_DUMYC(27)` | duration of the dummy instruction phase is 27 cycle | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L575) |
| `OSPI_DUMYC_CYCLES_28` | `OSPI_DUMYC(28)` | duration of the dummy instruction phase is 28 cycle | \[576\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L576) |
| `OSPI_DUMYC_CYCLES_29` | `OSPI_DUMYC(29)` | duration of the dummy instruction phase is 29 cycle | \[577\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L577) |
| `OSPI_DUMYC_CYCLES_30` | `OSPI_DUMYC(30)` | duration of the dummy instruction phase is 30 cycle | \[578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L578) |
| `OSPI_DUMYC_CYCLES_31` | `OSPI_DUMYC(31)` | duration of the dummy instruction phase is 31 cycle | \[579\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L579) |
| `OSPI_DELAY_HOLD_NONE` | `0x00000000U` | OSPI no delay hold cycle | \[582\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L582) |
| `OSPI_DELAY_HOLD_QUARTER_CYCLE` | `OSPI_TIMCFG_DEHQC` | OSPI delay hold 1/4 cycle | \[583\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L583) |
| `OSPI_SAMPLE_SHIFTING_NONE` | `0x00000000U` | OSPI no sample shift | \[586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L586) |
| `OSPI_SAMPLE_SHIFTING_HALF_CYCLE` | `OSPI_TIMCFG_SSAMPLE` | OSPI have 1/2 cycle sample shift | \[587\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L587) |
| `OSPI_WRAP_DELAY_HOLD_NONE` | `0x00000000U` | OSPI wrap no delay hold cycle | \[590\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L590) |
| `OSPI_WRAP_DELAY_HOLD_QUARTER_CYCLE` | `OSPI_WPTIMCFG_DEHQC` | OSPI wrap delay hold 1/4 cycle | \[591\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L591) |
| `OSPI_INT_TERR` | `OSPI_CTL_TERRIE` | transfer error interrupt enable | \[594\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L594) |
| `OSPI_INT_TC` | `OSPI_CTL_TCIE` | transfer complete interrupt enable | \[595\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L595) |
| `OSPI_INT_FT` | `OSPI_CTL_FTIE` | fifo threshold interrupt enable | \[596\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L596) |
| `OSPI_INT_SM` | `OSPI_CTL_SMIE` | status match interrupt enable | \[597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L597) |
| `OSPI_FLAG_TERR` | `OSPI_STAT_TERR` | transfer error flag | \[600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L600) |
| `OSPI_FLAG_TC` | `OSPI_STAT_TC` | transfer complete flag | \[601\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L601) |
| `OSPI_FLAG_FT` | `OSPI_STAT_FT` | fifo threshold flag | \[602\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L602) |
| `OSPI_FLAG_SM` | `OSPI_STAT_SM` | status match flag | \[603\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L603) |
| `OSPI_FLAG_BUSY` | `OSPI_STAT_BUSY` | busy flag | \[604\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L604) |
| `OSPI_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[607\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L607) |
| `OSPI_REG_VAL(ospix, offset)` | `(REG32((ospix) + (((uint32_t)(offset) & 0x0000FFFFU) >> 6)))` | — | \[608\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L608) |
| `OSPI_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[609\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L609) |
| `OSPI_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L610) |
| `OSPI_REG_VAL2(ospix, offset)` | `(REG32((ospix) + ((uint32_t)(offset) >> 22)))` | — | \[612\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L612) |
| `OSPI_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[613\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L613) |
| `OSPI_CTL_REG_OFFSET` | `((uint32_t)0x00000000U)` | CTL register offset | \[616\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L616) |
| `OSPI_STAT_REG_OFFSET` | `((uint32_t)0x00000020U)` | STAT register offset | \[617\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospi.h#L617) |

## 类型定义

共 4 个 typedef 声明。

### 198 行

```c
typedef struct {
    uint32_t prescaler;                                                        /*! specifies the prescaler factor for generating clock based on the kernel clock.
                                                                                this parameter can be a number between 0 and 255 */
    uint32_t fifo_threshold;                                                   /*! specifies the threshold number of bytes in the FIFO (used only in indirect mode)
                                                                                this parameter can be a value between 1 and 31 */
    uint32_t sample_shift;                                                     /*! specifies the sample shift. The data is sampled 1/2 clock cycle delay later to
                                                                                take in account external signal delays. (it should be OSPI_SAMPLE_SHIFTING_NONE in DTR mode) */
    uint32_t device_size;                                                      /*! specifies the device size. FlashSize+1 is effectively the number of address bits
                                                                                required to address the flash memory. The flash capacity can be up to 4GB
                                                                                (addressed using 32 bits) in indirect mode, but the addressable space in
                                                                                memory-mapped mode is limited to 256MB
                                                                                this parameter can be a number between 0 and 31 */
    uint32_t cs_hightime;                                                      /*! specifies the chip select high time. chipselecthightime+1 defines the minimum number
                                                                                of clock cycles which the chip select must remain high between commands. */
    uint32_t memory_type;                                                      /*! it indicates the external device type connected to the OSPI. */

    uint32_t wrap_size;                                                        /*! it indicates the wrap-size corresponding the external device configuration. */

    uint32_t delay_hold_cycle;                                                 /*! it allows to hold to 1/4 cycle the data. */
} ospi_parameter_struct;
```

### 220 行

```c
typedef struct {
    uint32_t operation_type;                                                   /*! it indicates if the configuration applies to the common regsiters or
                                                                                to the registers for the write operation (these registers are only
                                                                                used for memory-mapped mode). */
    uint32_t instruction;                                                      /*! it contains the instruction to be sent to the device.
                                                                                this parameter can be a value between 0 and 0xFFFFFFFF */
    uint32_t ins_mode;                                                         /*! it indicates the mode of the instruction */

    uint32_t ins_size;                                                         /*! it indicates the size of the instruction */

    uint32_t address;                                                          /*! it contains the address to be sent to the device.
                                                                                this parameter can be a value between 0 and 0xFFFFFFFF */
    uint32_t addr_mode;                                                        /*! it indicates the mode of the address */

    uint32_t addr_size;                                                        /*! it indicates the size of the address */

    uint32_t addr_dtr_mode;                                                    /*! it enables or not the DTR mode for the address phase */

    uint32_t alter_bytes;                                                      /*! it contains the alternate bytes to be sent to the device.
                                                                                this parameter can be a value between 0 and 0xFFFFFFFF */
    uint32_t alter_bytes_mode;                                                 /*! it indicates the mode of the alternate bytes */

    uint32_t alter_bytes_size;                                                 /*! it indicates the size of the alternate bytes */

    uint32_t alter_bytes_dtr_mode;                                             /*! it enables or not the DTR mode for the alternate bytes phase */

    uint32_t data_mode;                                                        /*! it indicates the mode of the data */

    uint32_t nbdata;                                                           /*! it indicates the number of data transferred with this command.
                                                                                this field is only used for indirect mode.
                                                                                this parameter can be a value between 1 and 0xFFFFFFFF */
    uint32_t data_dtr_mode;                                                    /*! it enables or not the DTR mode for the data phase */

    uint32_t dummy_cycles;                                                     /*! it indicates the number of dummy cycles inserted before data phase.
                                                                                this parameter can be a value between 0 and 31 */
} ospi_regular_cmd_struct;
```

### 258 行

```c
typedef struct {
    uint32_t match;                                                            /*! specifies the value to be compared with the masked status register to get a match.
                                                                                this parameter can be any value between 0 and 0xFFFFFFFF */
    uint32_t mask;                                                             /*! specifies the mask to be applied to the status bytes received.
                                                                                this parameter can be any value between 0 and 0xFFFFFFFF */
    uint32_t interval;                                                         /*! specifies the number of clock cycles between two read during automatic polling phases.
                                                                                this parameter can be any value between 0 and 0xFFFF */
    uint32_t match_mode;                                                       /*! specifies the method used for determining a match */

    uint32_t automatic_stop;                                                   /*! specifies if automatic polling is stopped after a match */

} ospi_autopolling_struct;
```

### 620 行

```c
typedef enum {
    OSPI_INT_FLAG_TERR      = OSPI_REGIDX_BIT2(OSPI_CTL_REG_OFFSET, 16U, OSPI_STAT_REG_OFFSET, 0U),          /*!< transfer error interrupt flag */
    OSPI_INT_FLAG_TC        = OSPI_REGIDX_BIT2(OSPI_CTL_REG_OFFSET, 17U, OSPI_STAT_REG_OFFSET, 1U),          /*!< transfer complete interrupt enable */
    OSPI_INT_FLAG_FT        = OSPI_REGIDX_BIT2(OSPI_CTL_REG_OFFSET, 18U, OSPI_STAT_REG_OFFSET, 2U),          /*!< fifo threshold interrupt flag */
    OSPI_INT_FLAG_SM        = OSPI_REGIDX_BIT2(OSPI_CTL_REG_OFFSET, 19U, OSPI_STAT_REG_OFFSET, 3U),          /*!< status match interrupt flag */
} ospi_interrupt_flag_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
