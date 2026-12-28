# GD32H73X 75X RSPDIF API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_rspdif.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h)。
- 实现文件：[gd32h73x_75x_rspdif.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c)。

## 函数 API

提取到 26 个顶层函数声明/内联函数。

### `rspdif_deinit`

```c
void rspdif_deinit(void);
```

**说明：** reset the RSPDIF (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:279](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L279)；[gd32h73x_75x_rspdif.c:64](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L64)。

### `rspdif_struct_para_init`

```c
void rspdif_struct_para_init(rspdif_parameter_struct *rspdif_struct);
```

**说明：** initialize the parameters of RSPDIF structure with the default values (API_ID(0x0002U))
**参数：**
- `rspdif_parameter_struct` \\[out\\]: the initialized structure rspdif_parameter_struct pointer
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:281](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L281)；[gd32h73x_75x_rspdif.c:76](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L76)。

### `rspdif_init`

```c
void rspdif_init(rspdif_parameter_struct *rspdif_struct);
```

**说明：** initialize the RSPDIF parameters (API_ID(0x0003U))
**参数：**
- `rspdif_struct` \\[in\\]: RSPDIF parameter initialization structure and the member values are shown as below:
  input_sel          : RSPDIF_INPUT_INx (x = 0 ~ 3) max_retrie         : RSPDIF_MAXRETRIES_NONE, RSPDIF_MAXRETRIES_3,
  RSPDIF_MAXRETRIES_15, RSPDIF_MAXRETRIES_63 wait_activity      : RSPDIF_WAIT_FOR_ACTIVITY_OFF,
  RSPDIF_WAIT_FOR_ACTIVITY_ON channel_sel        : RSPDIF_CHANNEL_A, RSPDIF_CHANNEL_B sample_format      :
  RSPDIF_DATAFORMAT_LSB, RSPDIF_DATAFORMAT_MSB, RSPDIF_DATAFORMAT_32BITS sound_mode         : RSPDIF_STEREOMODE_DISABLE,
  RSPDIF_STEREOMODE_ENABLE pre_type           : RSPDIF_PREAMBLE_TYPE_MASK_OFF, RSPDIF_PREAMBLE_TYPE_MASK_ON
  channel_status_bit : RSPDIF_CHANNEL_STATUS_MASK_OFF, RSPDIF_CHANNEL_STATUS_MASK_ON validity_bit       :
  RSPDIF_VALIDITY_MASK_OFF, RSPDIF_VALIDITY_MASK_ON parity_error_bit   : RSPDIF_PERROR_MASK_OFF, RSPDIF_PERROR_MASK_ON
  symbol_clk         : RSPDIF_BACKUP_SYMBOL_CLK_OFF, RSPDIF_BACKUP_SYMBOL_CLK_ON bak_symbol_clk     :
  RSPDIF_SYMBOL_CLK_OFF, RSPDIF_SYMBOL_CLK_ON
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:283](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L283)；[gd32h73x_75x_rspdif.c:118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L118)。

### `rspdif_enable`

```c
void rspdif_enable(uint32_t mode);
```

**说明：** specifies the RSPDIF peripheral state (API_ID(0x0004U))
**参数：**
- `mode` \\[in\\]: RSPDIF enable mode only one parameter can be selected which is shown as below:
  - 取值/补充：RSPDIF_STATE_SYNC: enable RSPDIF synchronization only
  - 取值/补充：RSPDIF_STATE_RCV : enable RSPDIF receiver
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:285](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L285)；[gd32h73x_75x_rspdif.c:170](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L170)。

### `rspdif_disable`

```c
void rspdif_disable(void);
```

**说明：** disable RSPDIF (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:287](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L287)；[gd32h73x_75x_rspdif.c:190](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L190)。

### `rspdif_symbol_clock_enable`

```c
void rspdif_symbol_clock_enable(void);
```

**说明：** enable RSPDIF symbol clock (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:291](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L291)；[gd32h73x_75x_rspdif.c:202](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L202)。

### `rspdif_symbol_clock_disable`

```c
void rspdif_symbol_clock_disable(void);
```

**说明：** disable RSPDIF symbol clock (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:293](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L293)；[gd32h73x_75x_rspdif.c:213](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L213)。

### `rspdif_backup_symbol_clock_enable`

```c
void rspdif_backup_symbol_clock_enable(void);
```

**说明：** enable RSPDIF backup symbol clock (API_ID(0x0008U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:295](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L295)；[gd32h73x_75x_rspdif.c:224](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L224)。

### `rspdif_backup_symbol_clock_disable`

```c
void rspdif_backup_symbol_clock_disable(void);
```

**说明：** disable RSPDIF backup symbol clock (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:297](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L297)；[gd32h73x_75x_rspdif.c:235](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L235)。

### `rspdif_dma_enable`

```c
void rspdif_dma_enable(void);
```

**说明：** enable the RSPDIF receiver DMA (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:301](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L301)；[gd32h73x_75x_rspdif.c:246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L246)。

### `rspdif_dma_disable`

```c
void rspdif_dma_disable(void);
```

**说明：** disable the RSPDIF receiver DMA (API_ID(0x000BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:303](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L303)；[gd32h73x_75x_rspdif.c:257](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L257)。

### `rspdif_control_buffer_dma_enable`

```c
void rspdif_control_buffer_dma_enable(void);
```

**说明：** enable the RSPDIF control buffer DMA (API_ID(0x000CU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:305](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L305)；[gd32h73x_75x_rspdif.c:268](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L268)。

### `rspdif_control_buffer_dma_disable`

```c
void rspdif_control_buffer_dma_disable(void);
```

**说明：** disable the RSPDIF control buffer DMA (API_ID(0x000DU))
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:307](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L307)；[gd32h73x_75x_rspdif.c:279](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L279)。

### `rspdif_data_read`

```c
void rspdif_data_read(rspdif_data_struct *data_struct);
```

**说明：** RSPDIF read data (API_ID(0x000EU))
**参数：**
- `data_struct` \\[out\\]: RSPDIF data structure and the member values are shown as below: format         :
  RSPDIF_DATAFORMAT_LSB, RSPDIF_DATAFORMAT_MSB,RSPDIF_DATAFORMAT_32BITS preamble       :
  RSPDIF_PREAMBLE_NONE,RSPDIF_PREAMBLE_B,RSPDIF_PREAMBLE_M,RSPDIF_PREAMBLE_W channel_status : 0 or 1 user_bit       : 0
  or 1 validity       : 0 or 1 parity_err     : 0 or 1 data0          : 0 ~ 65535 data1          : 0 ~ 65535
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:311](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L311)；[gd32h73x_75x_rspdif.c:298](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L298)。

### `rspdif_duration_of_symbols_get`

```c
uint32_t rspdif_duration_of_symbols_get(void);
```

**说明：** get duration of 5 symbols counted using rspdif_ck (API_ID(0x000FU))
**返回值：**
- duration of 5 symbols counted using rspdif_ck

定义位置：[gd32h73x_75x_rspdif.h:315](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L315)；[gd32h73x_75x_rspdif.c:373](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L373)。

### `rspdif_user_data_get`

```c
uint32_t rspdif_user_data_get(void);
```

**说明：** get user data information (API_ID(0x0010U))
**返回值：**
- user data information

定义位置：[gd32h73x_75x_rspdif.h:317](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L317)；[gd32h73x_75x_rspdif.c:384](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L384)。

### `rspdif_channel_status_get`

```c
uint32_t rspdif_channel_status_get(void);
```

**说明：** get channel status information (API_ID(0x0011U))
**返回值：**
- channel status information

定义位置：[gd32h73x_75x_rspdif.h:319](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L319)；[gd32h73x_75x_rspdif.c:395](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L395)。

### `rspdif_start_block_status_get`

```c
FlagStatus rspdif_start_block_status_get(void);
```

**说明：** get start of block (API_ID(0x0012U))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rspdif.h:321](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L321)；[gd32h73x_75x_rspdif.c:406](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L406)。

### `rspdif_low_threshold_get`

```c
uint32_t rspdif_low_threshold_get(void);
```

**说明：** get threshold low estimation (API_ID(0x0013U))
**返回值：**
- low threshold value

定义位置：[gd32h73x_75x_rspdif.h:323](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L323)；[gd32h73x_75x_rspdif.c:425](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L425)。

### `rspdif_high_threshold_get`

```c
uint32_t rspdif_high_threshold_get(void);
```

**说明：** get threshold high estimation (API_ID(0x0014U))
**返回值：**
- high threshold value

定义位置：[gd32h73x_75x_rspdif.h:325](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L325)；[gd32h73x_75x_rspdif.c:436](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L436)。

### `rspdif_flag_get`

```c
FlagStatus rspdif_flag_get(uint32_t flag);
```

**说明：** get RSPDIF flag status (API_ID(0x0015U))
**参数：**
- `flag` \\[in\\]: RSPDIF flag status only one parameter can be selected which is shown as below:
  - 取值/补充：RSPDIF_FLAG_RBNE     : RSPDIF RX buffer is not empty
  - 取值/补充：RSPDIF_FLAG_CBNE     : RSPDIF RX control buffer is not empty
  - 取值/补充：RSPDIF_FLAG_PERR     : RSPDIF parity error
  - 取值/补充：RSPDIF_FLAG_RXORERR  : RSPDIF RX overrun error
  - 取值/补充：RSPDIF_FLAG_SYNDB    : RSPDIF synchronization block detected
  - 取值/补充：RSPDIF_FLAG_SYNDO    : RSPDIF synchronization done
  - 取值/补充：RSPDIF_FLAG_FRERR    : RSPDIF frame error
  - 取值/补充：RSPDIF_FLAG_SYNERR   : RSPDIF synchronization error
  - 取值/补充：RSPDIF_FLAG_TMOUTERR : RSPDIF time out error
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rspdif.h:329](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L329)；[gd32h73x_75x_rspdif.c:457](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L457)。

### `rspdif_flag_clear`

```c
void rspdif_flag_clear(uint32_t flag);
```

**说明：** clear RSPDIF flag (API_ID(0x0016U))
**参数：**
- `flag` \\[in\\]: RSPDIF flag status one or more parameters can be selected which is shown as below:
  - 取值/补充：RSPDIF_FLAG_PERR    : RSPDIF parity error
  - 取值/补充：RSPDIF_FLAG_RXORERR : RSPDIF RX overrun error
  - 取值/补充：RSPDIF_FLAG_SYNDB   : RSPDIF synchronization block detected
  - 取值/补充：RSPDIF_FLAG_SYNDO   : RSPDIF synchronization done
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:331](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L331)；[gd32h73x_75x_rspdif.c:481](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L481)。

### `rspdif_interrupt_enable`

```c
void rspdif_interrupt_enable(uint32_t interrupt);
```

**说明：** enable RSPDIF interrupt (API_ID(0x0017U))
**参数：**
- `interrupt` \\[in\\]: RSPDIF interrupt one or more parameters can be selected which is shown as below:
  - 取值/补充：RSPDIF_INT_RBNE   : RSPDIF RX buffer is not empty interrupt
  - 取值/补充：RSPDIF_INT_CBNE   : RSPDIF RX control buffer is not empty interrupt
  - 取值/补充：RSPDIF_INT_PERR   : RSPDIF parity error interrupt
  - 取值/补充：RSPDIF_INT_RXORERR: RSPDIF RX overrun error interrupt
  - 取值/补充：RSPDIF_INT_SYNDB  : RSPDIF synchronization block detected interrupt
  - 取值/补充：RSPDIF_INT_SYNDO  : RSPDIF synchronization done interrupt
  - 取值/补充：RSPDIF_INT_RXDCERR: RSPDIF data decoding error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:333](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L333)；[gd32h73x_75x_rspdif.c:500](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L500)。

### `rspdif_interrupt_disable`

```c
void rspdif_interrupt_disable(uint32_t interrupt);
```

**说明：** disable RSPDIF interrupt (API_ID(0x0018U))
**参数：**
- `interrupt` \\[in\\]: RSPDIF interrupt one or more parameters can be selected which is shown as below:
  - 取值/补充：RSPDIF_INT_RBNE   : RSPDIF RX buffer is not empty interrupt
  - 取值/补充：RSPDIF_INT_CBNE   : RSPDIF RX control buffer is not empty interrupt
  - 取值/补充：RSPDIF_INT_PERR   : RSPDIF parity error interrupt
  - 取值/补充：RSPDIF_INT_RXORERR: RSPDIF RX overrun error interrupt
  - 取值/补充：RSPDIF_INT_SYNDB  : RSPDIF synchronization block detected interrupt
  - 取值/补充：RSPDIF_INT_SYNDO  : RSPDIF synchronization done interrupt
  - 取值/补充：RSPDIF_INT_RXDCERR: RSPDIF data decoding error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:335](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L335)；[gd32h73x_75x_rspdif.c:519](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L519)。

### `rspdif_interrupt_flag_get`

```c
FlagStatus rspdif_interrupt_flag_get(rspdif_interrupt_flag_enum int_flag);
```

**说明：** get RSPDIF interrupt flag status (API_ID(0x0019U))
**参数：**
- `int_flag` \\[in\\]: RSPDIF interrupt flag status only one parameter can be selected which is shown as below:
  - 取值/补充：RSPDIF_INT_FLAG_RBNE     : RSPDIF RX buffer is not empty interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_CBNE     : RSPDIF RX control buffer is not empty interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_PERR     : RSPDIF parity error interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_RXORERR  : RSPDIF RX overrun error interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_SYNDB    : RSPDIF synchronization block detected interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_SYNDO    : RSPDIF synchronization done interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_FRERR    : RSPDIF frame error interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_SYNERR   : RSPDIF synchronization error interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_TMOUTERR : RSPDIF time out error interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rspdif.h:337](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L337)；[gd32h73x_75x_rspdif.c:540](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L540)。

### `rspdif_interrupt_flag_clear`

```c
void rspdif_interrupt_flag_clear(rspdif_interrupt_flag_enum int_flag);
```

**说明：** clear RSPDIF interrupt flag status (API_ID(0x001AU))
**参数：**
- `int_flag` \\[in\\]: RSPDIF interrupt flag status only one parameter can be selected which is shown as below:
  - 取值/补充：RSPDIF_INT_FLAG_PERR    : RSPDIF parity error interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_RXORERR : RSPDIF RX overrun error interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_SYNDB   : RSPDIF synchronization block detected interrupt flag
  - 取值/补充：RSPDIF_INT_FLAG_SYNDO   : RSPDIF synchronization done interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_rspdif.h:339](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L339)；[gd32h73x_75x_rspdif.c:571](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rspdif.c#L571)。

## 宏、寄存器与常量

共 129 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `RSPDIF` | `RSPDIF_BASE` | RSPDIF base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L41) |
| `RSPDIF_CTL` | `REG32(RSPDIF + 0x00000000U)` | RSPDIF control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L44) |
| `RSPDIF_INTEN` | `REG32(RSPDIF + 0x00000004U)` | RSPDIF interrupt enable register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L45) |
| `RSPDIF_STAT` | `REG32(RSPDIF + 0x00000008U)` | RSPDIF status register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L46) |
| `RSPDIF_STATC` | `REG32(RSPDIF + 0x0000000CU)` | RSPDIF status flag clear register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L47) |
| `RSPDIF_DATA` | `REG32(RSPDIF + 0x00000010U)` | RSPDIF RX data register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L48) |
| `RSPDIF_CHSTAT` | `REG32(RSPDIF + 0x00000014U)` | RSPDIF RX channel status register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L49) |
| `RSPDIF_DTH` | `REG32(RSPDIF + 0x00000018U)` | RSPDIF RX data threshold register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L50) |
| `RSPDIF_DATA_F0` | `REG32(RSPDIF + 0x00000010U)` | RSPDIF RX data register format 0 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L52) |
| `RSPDIF_DATA_F1` | `REG32(RSPDIF + 0x00000010U)` | RSPDIF RX data register format 1 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L53) |
| `RSPDIF_DATA_F2` | `REG32(RSPDIF + 0x00000010U)` | RSPDIF RX data register format 2 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L54) |
| `RSPDIF_CTL_RXCFG` | `BITS(0,1)` | RSPDIF configuration | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L58) |
| `RSPDIF_CTL_DMAREN` | `BIT(2)` | RSPDIF receiver DMA enable for data flow | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L59) |
| `RSPDIF_CTL_RXSTEOMEN` | `BIT(3)` | RSPDIF RX stereo mode enable | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L60) |
| `RSPDIF_CTL_RXDF` | `BITS(4,5)` | RSPDIF RX data format selection | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L61) |
| `RSPDIF_CTL_PNCPEN` | `BIT(6)` | RSPDIF parity error bit no copy enable bit | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L62) |
| `RSPDIF_CTL_VNCPEN` | `BIT(7)` | RSPDIF validity bit no copy enable bit | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L63) |
| `RSPDIF_CTL_CUNCPEN` | `BIT(8)` | RSPDIF channel status and user bits no copy enable bit | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L64) |
| `RSPDIF_CTL_PTNCPEN` | `BIT(9)` | RSPDIF preamble type bits no copy enable bit | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L65) |
| `RSPDIF_CTL_DMACBEN` | `BIT(10)` | RSPDIF control buffer DMA enable for control flow | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L66) |
| `RSPDIF_CTL_CFCHSEL` | `BIT(11)` | RSPDIF the control flow acquires channel state source selection | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L67) |
| `RSPDIF_CTL_MAXRT` | `BITS(12,13)` | RSPDIF maximum number of retries allowed during the RSPDIF synchronization phase | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L68) |
| `RSPDIF_CTL_WFRXA` | `BIT(14)` | RSPDIF wait for the four valid transition signal of the selected RSPDIF channel | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L69) |
| `RSPDIF_CTL_RXCHSEL` | `BITS(16,18)` | RSPDIF input channel selection | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L70) |
| `RSPDIF_CTL_SCKEN` | `BIT(20)` | RSPDIF symbol clock enable | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L71) |
| `RSPDIF_CTL_BKSCKEN` | `BIT(21)` | RSPDIF backup symbol clock enable | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L72) |
| `RSPDIF_INTEN_RBNEIE` | `BIT(0)` | RSPDIF_DATA register no empty interrupt enable | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L75) |
| `RSPDIF_INTEN_CBNEIE` | `BIT(1)` | RSPDIF_CHSTAT register no empty interrupt enable | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L76) |
| `RSPDIF_INTEN_PERRIE` | `BIT(2)` | RSPDIF parity error interrupt enable | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L77) |
| `RSPDIF_INTEN_RXORERRIE` | `BIT(3)` | RSPDIF RX overrun error interrupt enable | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L78) |
| `RSPDIF_INTEN_SYNDBIE` | `BIT(4)` | RSPDIF synchronization block detected interrupt enable | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L79) |
| `RSPDIF_INTEN_SYNDOIE` | `BIT(5)` | RSPDIF synchronization done interrupt enable | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L80) |
| `RSPDIF_INTEN_RXDCERRIE` | `BIT(6)` | RSPDIF data decoding error interrupt enable | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L81) |
| `RSPDIF_STAT_RBNE` | `BIT(0)` | RSPDIF_DATA register is not empty | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L84) |
| `RSPDIF_STAT_CBNE` | `BIT(1)` | RSPDIF_CHSTAT control buffer is not empty | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L85) |
| `RSPDIF_STAT_PERR` | `BIT(2)` | RSPDIF parity error | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L86) |
| `RSPDIF_STAT_RXORERR` | `BIT(3)` | RSPDIF RX overrun error | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L87) |
| `RSPDIF_STAT_SYNDB` | `BIT(4)` | RSPDIF synchronization block detected | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L88) |
| `RSPDIF_STAT_SYNDO` | `BIT(5)` | RSPDIF synchronization done | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L89) |
| `RSPDIF_STAT_FRERR` | `BIT(6)` | RSPDIF frame error | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L90) |
| `RSPDIF_STAT_SYNERR` | `BIT(7)` | RSPDIF synchronization error | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L91) |
| `RSPDIF_STAT_TMOUTERR` | `BIT(8)` | RSPDIF timeout error | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L92) |
| `RSPDIF_STAT_CKCNT5` | `BITS(16,30)` | the number of consecutive time clock cycles | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L93) |
| `RSPDIF_STATC_PERRC` | `BIT(2)` | RSPDIF clears the parity error flag | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L96) |
| `RSPDIF_STATC_RXORERRC` | `BIT(3)` | RSPDIF clears the RX overrun error flag | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L97) |
| `RSPDIF_STATC_SYNDBC` | `BIT(4)` | RSPDIF clears the synchronization block detected flag | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L98) |
| `RSPDIF_STATC_SYNDOC` | `BIT(5)` | RSPDIF clears the synchronization done flag | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L99) |
| `RSPDIF_DATA_F0_DATA0` | `BITS(0,23)` | data value | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L103) |
| `RSPDIF_DATA_F0_P` | `BIT(24)` | parity error bit | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L104) |
| `RSPDIF_DATA_F0_V` | `BIT(25)` | validity bit | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L105) |
| `RSPDIF_DATA_F0_U` | `BIT(26)` | user bit | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L106) |
| `RSPDIF_DATA_F0_C` | `BIT(27)` | channel status bit | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L107) |
| `RSPDIF_DATA_F0_PREF` | `BITS(28,29)` | preamble type | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L108) |
| `RSPDIF_DATA_F1_P` | `BIT(0)` | parity error bit | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L111) |
| `RSPDIF_DATA_F1_V` | `BIT(1)` | validity bit | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L112) |
| `RSPDIF_DATA_F1_U` | `BIT(2)` | user bit | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L113) |
| `RSPDIF_DATA_F1_C` | `BIT(3)` | channel status bit | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L114) |
| `RSPDIF_DATA_F1_PREF` | `BITS(4,5)` | preamble type | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L115) |
| `RSPDIF_DATA_F1_DATA0` | `BITS(8,31)` | data value | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L116) |
| `RSPDIF_DATA_F2_DATA1` | `BITS(0,15)` | stereo mode: this field contains the channel B data mono mode: this field contains the more recent value | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L119) |
| `RSPDIF_DATA_F2_DATA2` | `BITS(16,31)` | stereo mode: this field contains the channel A data mono mode: this field contains the oldest value | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L121) |
| `RSPDIF_CHSTAT_USER` | `BITS(0,15)` | user data information | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L125) |
| `RSPDIF_CHSTAT_CHS` | `BITS(16,23)` | channel A status information | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L126) |
| `RSPDIF_CHSTAT_SOB` | `BIT(24)` | start of block | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L127) |
| `RSPDIF_DTH_THHI` | `BITS(0,12)` | high threshold | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L130) |
| `RSPDIF_DTH_THLO` | `BITS(16,28)` | low threshold | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L131) |
| `RSPDIF_REG_VAL(offset)` | `REG32((RSPDIF) + (((uint32_t)(offset) & 0x0000FFFFU) >> 6))` | — | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L163) |
| `RSPDIF_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L164) |
| `RSPDIF_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L165) |
| `RSPDIF_REG_VAL2(offset)` | `REG32((RSPDIF) + ((uint32_t)(offset) >> 22))` | — | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L168) |
| `RSPDIF_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L169) |
| `RSPDIF_CTL_REG_OFFSET` | `((uint32_t)0x00000000U)` | CTL register offset | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L172) |
| `RSPDIF_STAT_REG_OFFSET` | `((uint32_t)0x00000008U)` | STAT register offset | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L173) |
| `CTL_RXCFG(regval)` | `(BITS(0,1) & ((uint32_t)(regval)))` | — | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L189) |
| `RSPDIF_STATE_IDLE` | `CTL_RXCFG(0)` | disable RSPDIF | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L190) |
| `RSPDIF_STATE_SYNC` | `CTL_RXCFG(1)` | enable RSPDIF synchronization only | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L191) |
| `RSPDIF_STATE_RCV` | `CTL_RXCFG(3)` | enable RSPDIF | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L192) |
| `RSPDIF_STEREOMODE_DISABLE` | `((uint32_t)0x00000000U)` | MONO mode | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L195) |
| `RSPDIF_STEREOMODE_ENABLE` | `((uint32_t)RSPDIF_CTL_RXSTEOMEN)` | STEREO mode | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L196) |
| `CTL_RXDF(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4))` | — | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L199) |
| `RSPDIF_DATAFORMAT_LSB` | `CTL_RXDF(0)` | the data format is described in the RSPDIF_DATA_F0 register, audio data is right aligned (LSB) | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L200) |
| `RSPDIF_DATAFORMAT_MSB` | `CTL_RXDF(1)` | the data format is described in the RSPDIF_DATA_F1 register, audio data is left aligned (MSB) | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L201) |
| `RSPDIF_DATAFORMAT_32BITS` | `CTL_RXDF(2)` | the data format is described in the RSPDIF_DATA_F2 register, which packs two 16-bit audio data into one 32-bit data | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L202) |
| `RSPDIF_PREAMBLE_TYPE_MASK_OFF` | `((uint32_t)0x00000000U)` | copy the preamble type bit into the RSPDIF_DATA | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L205) |
| `RSPDIF_PREAMBLE_TYPE_MASK_ON` | `((uint32_t)RSPDIF_CTL_PTNCPEN)` | do not copy the preamble type bit into the RSPDIF_DATA, but write 0 instead | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L206) |
| `RSPDIF_CHANNEL_STATUS_MASK_OFF` | `((uint32_t)0x00000000U)` | copy the channel status and user bit into the RSPDIF_DATA | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L209) |
| `RSPDIF_CHANNEL_STATUS_MASK_ON` | `((uint32_t)RSPDIF_CTL_CUNCPEN)` | do not copy the channel status and user bit into the RSPDIF_DATA, but write 0 instead | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L210) |
| `RSPDIF_VALIDITY_MASK_OFF` | `((uint32_t)0x00000000U)` | copy the validity bit into the RSPDIF_DATA | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L213) |
| `RSPDIF_VALIDITY_MASK_ON` | `((uint32_t)RSPDIF_CTL_VNCPEN)` | do not copy the validity bit into the RSPDIF_DATA, but write 0 instead | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L214) |
| `RSPDIF_PERROR_MASK_OFF` | `((uint32_t)0x00000000U)` | copy the parity error bit into the RSPDIF_DATA | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L217) |
| `RSPDIF_PERROR_MASK_ON` | `((uint32_t)RSPDIF_CTL_PNCPEN)` | do not copy the parity error bit into the RSPDIF_DATA, but write 0 instead | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L218) |
| `CTL_MAXRT(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12))` | — | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L221) |
| `RSPDIF_MAXRETRIES_NONE` | `CTL_MAXRT(0)` | no retry | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L222) |
| `RSPDIF_MAXRETRIES_3` | `CTL_MAXRT(1)` | allow up to 3 retries | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L223) |
| `RSPDIF_MAXRETRIES_15` | `CTL_MAXRT(2)` | allow up to 15 retries | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L224) |
| `RSPDIF_MAXRETRIES_63` | `CTL_MAXRT(3)` | allow up to 63 retries | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L225) |
| `RSPDIF_WAIT_FOR_ACTIVITY_OFF` | `((uint32_t)0x00000000U)` | RSPDIF does not wait for the valid conversion signal from the selected RSPDIF channel | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L228) |
| `RSPDIF_WAIT_FOR_ACTIVITY_ON` | `((uint32_t)RSPDIF_CTL_WFRXA)` | RSPDIF wait for the valid conversion signal from the selected RSPDIF channel | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L229) |
| `CTL_RXCHSEL(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16))` | — | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L232) |
| `RSPDIF_INPUT_IN0` | `CTL_RXCHSEL(0)` | RSPDIF_CH0 selected | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L233) |
| `RSPDIF_INPUT_IN1` | `CTL_RXCHSEL(1)` | RSPDIF_CH1 selected | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L234) |
| `RSPDIF_INPUT_IN2` | `CTL_RXCHSEL(2)` | RSPDIF_CH2 selected | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L235) |
| `RSPDIF_INPUT_IN3` | `CTL_RXCHSEL(3)` | RSPDIF_CH3 selected | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L236) |
| `RSPDIF_SYMBOL_CLK_OFF` | `((uint32_t)0x00000000U)` | the RSPDIF does not generate a symbol clock | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L239) |
| `RSPDIF_SYMBOL_CLK_ON` | `RSPDIF_CTL_SCKEN` | the RSPDIF generates a symbol clock | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L240) |
| `RSPDIF_BACKUP_SYMBOL_CLK_OFF` | `((uint32_t)0x00000000U)` | the RSPDIF does not generate a backup symbol clock | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L243) |
| `RSPDIF_BACKUP_SYMBOL_CLK_ON` | `RSPDIF_CTL_BKSCKEN` | the RSPDIF generates a backup symbol clock if SCKEN = 1 | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L244) |
| `RSPDIF_CHANNEL_A` | `((uint32_t)0x00000000U)` | gets channel status from channel A | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L247) |
| `RSPDIF_CHANNEL_B` | `((uint32_t)RSPDIF_CTL_CFCHSEL)` | gets channel status from channel B | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L248) |
| `RSPDIF_PREAMBLE_NONE` | `((uint32_t)0x00000000U)` | RSPDIF preamble received not used | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L251) |
| `RSPDIF_PREAMBLE_B` | `((uint32_t)0x00000001U)` | RSPDIF Preamble B received | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L252) |
| `RSPDIF_PREAMBLE_M` | `((uint32_t)0x00000002U)` | RSPDIF Preamble M received | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L253) |
| `RSPDIF_PREAMBLE_W` | `((uint32_t)0x00000003U)` | RSPDIF Preamble W received | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L254) |
| `RSPDIF_INT_RBNE` | `RSPDIF_INTEN_RBNEIE` | RSPDIF RX buffer no empty interrupt enable | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L257) |
| `RSPDIF_INT_CBNE` | `RSPDIF_INTEN_CBNEIE` | RSPDIF RX control buffer no empty interrupt enable | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L258) |
| `RSPDIF_INT_PERR` | `RSPDIF_INTEN_PERRIE` | RSPDIF parity error interrupt enable | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L259) |
| `RSPDIF_INT_RXORERR` | `RSPDIF_INTEN_RXORERRIE` | RSPDIF RX overrun error interrupt enable | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L260) |
| `RSPDIF_INT_SYNDB` | `RSPDIF_INTEN_SYNDBIE` | RSPDIF synchronization block detected interrupt enable | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L261) |
| `RSPDIF_INT_SYNDO` | `RSPDIF_INTEN_SYNDOIE` | RSPDIF synchronization done interrupt enable | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L262) |
| `RSPDIF_INT_RXDCERR` | `RSPDIF_INTEN_RXDCERRIE` | RSPDIF data decoding error interrupt enable | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L263) |
| `RSPDIF_FLAG_RBNE` | `RSPDIF_STAT_RBNE` | RSPDIF RX buffer is not empty | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L266) |
| `RSPDIF_FLAG_CBNE` | `RSPDIF_STAT_CBNE` | RSPDIF RX control buffer is not empty | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L267) |
| `RSPDIF_FLAG_PERR` | `RSPDIF_STAT_PERR` | RSPDIF parity error | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L268) |
| `RSPDIF_FLAG_RXORERR` | `RSPDIF_STAT_RXORERR` | RSPDIF RX overrun error | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L269) |
| `RSPDIF_FLAG_SYNDB` | `RSPDIF_STAT_SYNDB` | RSPDIF synchronization block detected | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L270) |
| `RSPDIF_FLAG_SYNDO` | `RSPDIF_STAT_SYNDO` | RSPDIF synchronization done | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L271) |
| `RSPDIF_FLAG_FRERR` | `RSPDIF_STAT_FRERR` | RSPDIF frame error | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L272) |
| `RSPDIF_FLAG_SYNERR` | `RSPDIF_STAT_SYNERR` | RSPDIF synchronization error | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L273) |
| `RSPDIF_FLAG_TMOUTERR` | `RSPDIF_STAT_TMOUTERR` | RSPDIF time out error | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rspdif.h#L274) |

## 类型定义

共 3 个 typedef 声明。

### 135 行

```c
typedef struct {
    uint32_t input_sel;                                                             /*!< the RSPDIF input selection */
    uint32_t max_retrie;                                                            /*!< the RSPDIF maximum allowed re-tries during synchronization phase */
    uint32_t wait_activity;                                                         /*!< the RSPDIF wait for activity on the selected input */
    uint32_t channel_sel;                                                           /*!< whether swapping the channel status from channel A or B */
    uint32_t sample_format;                                                         /*!< the RSPDIF data samples format (LSB, MSB, ...) */
    uint32_t sound_mode;                                                            /*!< the RSPDIF is in stereo or mono mode */
    uint32_t pre_type;                                                              /*!< whether copy the preamble type value into the RSPDIF_DATA */
    uint32_t channel_status_bit;                                                    /*!< whether the channel status and user bits are copied or not into the received frame */
    uint32_t validity_bit;                                                          /*!< whether the validity bit is copied or not into the received frame */
    uint32_t parity_error_bit;                                                      /*!< whether the parity error bit is copied or not into the received frame */
    uint32_t symbol_clk;                                                            /*!< the RSPDIF symbol clock generation */
    uint32_t bak_symbol_clk;                                                        /*!< the RSPDIF backup symbol clock generation */
} rspdif_parameter_struct;
```

### 151 行

```c
typedef struct {
    uint32_t format;                                                                /*!< the data format */
    uint32_t preamble;                                                              /*!< the preamble type */
    uint32_t channel_status;                                                        /*!< channel status bit */
    uint32_t user_bit;                                                              /*!< user bit */
    uint32_t validity;                                                              /*!< validity bit */
    uint32_t parity_err;                                                            /*!< parity error bit */
    uint32_t data0;                                                                 /*!< data value 0 */
    uint32_t data1;                                                                 /*!< data value 1 */
} rspdif_data_struct;
```

### 176 行

```c
typedef enum {
    RSPDIF_INT_FLAG_RBNE     = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 0U, RSPDIF_STAT_REG_OFFSET, 0U),  /*!< RSPDIF RX buffer is not empty interrupt flag */
    RSPDIF_INT_FLAG_CBNE     = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 1U, RSPDIF_STAT_REG_OFFSET, 1U),  /*!< RSPDIF RX control buffer is not empty interrupt flag */
    RSPDIF_INT_FLAG_PERR     = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 2U, RSPDIF_STAT_REG_OFFSET, 2U),  /*!< RSPDIF parity error interrupt flag */
    RSPDIF_INT_FLAG_RXORERR  = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 3U, RSPDIF_STAT_REG_OFFSET, 3U),  /*!< RSPDIF RX overrun error interrupt flag */
    RSPDIF_INT_FLAG_SYNDB    = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 4U, RSPDIF_STAT_REG_OFFSET, 4U),  /*!< RSPDIF synchronization block detected interrupt flag */
    RSPDIF_INT_FLAG_SYNDO    = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 5U, RSPDIF_STAT_REG_OFFSET, 5U),  /*!< RSPDIF synchronization done interrupt flag */
    RSPDIF_INT_FLAG_FRERR    = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 6U, RSPDIF_STAT_REG_OFFSET, 6U),  /*!< RSPDIF frame error interrupt flag */
    RSPDIF_INT_FLAG_SYNERR   = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 6U, RSPDIF_STAT_REG_OFFSET, 7U),  /*!< RSPDIF synchronization error interrupt flag */
    RSPDIF_INT_FLAG_TMOUTERR = RSPDIF_REGIDX_BIT2(RSPDIF_CTL_REG_OFFSET, 6U, RSPDIF_STAT_REG_OFFSET, 8U)   /*!< RSPDIF time out error interrupt flag */
} rspdif_interrupt_flag_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
