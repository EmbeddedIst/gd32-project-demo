# GD32H73X 75X DCI API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_dci.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h)。
- 实现文件：[gd32h73x_75x_dci.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c)。

## 函数 API

提取到 28 个顶层函数声明/内联函数。

### `dci_deinit`

```c
void dci_deinit(void);
```

**说明：** DCI deinit
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:216](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L216)；[gd32h73x_75x_dci.c:49](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L49)。

### `dci_init`

```c
void dci_init(dci_parameter_struct *dci_struct);
```

**说明：** initialize DCI registers (API_ID(0x0001U))
**参数：**
- `dci_struct` \\[in\\]: DCI parameter initialization structure members of the structure and the member values are shown
  as below: capture_mode    : DCI_CAPTURE_MODE_CONTINUOUS, DCI_CAPTURE_MODE_SNAPSHOT colck_polarity  :
  DCI_CK_POLARITY_FALLING, DCI_CK_POLARITY_RISING hsync_polarity  : DCI_HSYNC_POLARITY_LOW, DCI_HSYNC_POLARITY_HIGH
  vsync_polarity  : DCI_VSYNC_POLARITY_LOW, DCI_VSYNC_POLARITY_HIGH frame_rate      : DCI_FRAME_RATE_ALL,
  DCI_FRAME_RATE_1_2, DCI_FRAME_RATE_1_4 interface_format: DCI_INTERFACE_FORMAT_8BITS, DCI_INTERFACE_FORMAT_10BITS,
  DCI_INTERFACE_FORMAT_12BITS, DCI_INTERFACE_FORMAT_14BITS
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:218](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L218)；[gd32h73x_75x_dci.c:69](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L69)。

### `dci_enable`

```c
void dci_enable(void);
```

**说明：** enable DCI function
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:220](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L220)；[gd32h73x_75x_dci.c:99](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L99)。

### `dci_disable`

```c
void dci_disable(void);
```

**说明：** disable DCI function
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:222](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L222)；[gd32h73x_75x_dci.c:110](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L110)。

### `dci_capture_enable`

```c
void dci_capture_enable(void);
```

**说明：** enable DCI capture
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:224](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L224)；[gd32h73x_75x_dci.c:121](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L121)。

### `dci_capture_disable`

```c
void dci_capture_disable(void);
```

**说明：** disable DCI capture
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:226](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L226)；[gd32h73x_75x_dci.c:132](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L132)。

### `dci_external_vsync_enable`

```c
void dci_external_vsync_enable(void);
```

**说明：** enable DCI external vsync function in CCIR progressive mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:228](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L228)；[gd32h73x_75x_dci.c:143](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L143)。

### `dci_external_vsync_disable`

```c
void dci_external_vsync_disable(void);
```

**说明：** disable DCI external vsync function in CCIR progressive mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:230](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L230)；[gd32h73x_75x_dci.c:154](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L154)。

### `dci_automatic_error_correction_enable`

```c
void dci_automatic_error_correction_enable(void);
```

**说明：** enable DCI automatic error correction function in CCIR interlaced mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:232](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L232)；[gd32h73x_75x_dci.c:165](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L165)。

### `dci_automatic_error_correction_disable`

```c
void dci_automatic_error_correction_disable(void);
```

**说明：** disable DCI automatic error correction function in CCIR interlaced mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:234](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L234)；[gd32h73x_75x_dci.c:176](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L176)。

### `dci_jpeg_enable`

```c
void dci_jpeg_enable(void);
```

**说明：** enable DCI jpeg mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:236](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L236)；[gd32h73x_75x_dci.c:187](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L187)。

### `dci_jpeg_disable`

```c
void dci_jpeg_disable(void);
```

**说明：** disable DCI jpeg mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:238](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L238)；[gd32h73x_75x_dci.c:198](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L198)。

### `dci_crop_window_enable`

```c
void dci_crop_window_enable(void);
```

**说明：** enable cropping window function
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:242](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L242)；[gd32h73x_75x_dci.c:209](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L209)。

### `dci_crop_window_disable`

```c
void dci_crop_window_disable(void);
```

**说明：** disable cropping window function
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:244](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L244)；[gd32h73x_75x_dci.c:220](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L220)。

### `dci_ccir_enable`

```c
void dci_ccir_enable(void);
```

**说明：** CCIR mode enable
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:246](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L246)；[gd32h73x_75x_dci.c:268](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L268)。

### `dci_ccir_disable`

```c
void dci_ccir_disable(void);
```

**说明：** CCIR mode disable
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:248](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L248)；[gd32h73x_75x_dci.c:279](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L279)。

### `dci_ccir_mode_select`

```c
void dci_ccir_mode_select(uint32_t ccir_mode);
```

**说明：** CCIR mode select
**参数：**
- `ccir_mode` \\[in\\]: specify which mode to select only one parameter can be selected which is shown as below:
  - 取值/补充：CCIR_PROGRESSIVE_MODE: CCIR progressive mode
  - 取值/补充：CCIR_INTERLACE_MODE: CCIR interlace mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:250](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L250)；[gd32h73x_75x_dci.c:293](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L293)。

### `dci_crop_window_config`

```c
void dci_crop_window_config(uint16_t start_x, uint16_t start_y, uint16_t size_width, uint16_t size_height);
```

**说明：** configure DCI cropping window
**参数：**
- `start_x` \\[in\\]: window horizontal start position
- `start_y` \\[in\\]: window vertical start position
- `size_width` \\[in\\]: window horizontal size
- `size_height` \\[in\\]: window vertical size
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:252](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L252)；[gd32h73x_75x_dci.c:234](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L234)。

### `dci_embedded_sync_enable`

```c
void dci_embedded_sync_enable(void);
```

**说明：** enable embedded synchronous mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:254](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L254)；[gd32h73x_75x_dci.c:246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L246)。

### `dci_embedded_sync_disable`

```c
void dci_embedded_sync_disable(void);
```

**说明：** disble embedded synchronous mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:256](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L256)；[gd32h73x_75x_dci.c:257](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L257)。

### `dci_sync_codes_config`

```c
void dci_sync_codes_config(uint8_t frame_start, uint8_t line_start, uint8_t line_end, uint8_t frame_end);
```

**说明：** config synchronous codes in embedded synchronous mode
**参数：**
- `frame_start` \\[in\\]: frame start code in embedded synchronous mode
- `line_start` \\[in\\]: line start code in embedded synchronous mode
- `line_end` \\[in\\]: line end code in embedded synchronous mode
- `frame_end` \\[in\\]: frame end code in embedded synchronous mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:258](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L258)；[gd32h73x_75x_dci.c:311](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L311)。

### `dci_sync_codes_unmask_config`

```c
void dci_sync_codes_unmask_config(uint8_t frame_start, uint8_t line_start, uint8_t line_end, uint8_t frame_end);
```

**说明：** config synchronous codes unmask in embedded synchronous mode
**参数：**
- `frame_start` \\[in\\]: frame start code unmask bits in embedded synchronous mode
- `line_start` \\[in\\]: line start code unmask bits in embedded synchronous mode
- `line_end` \\[in\\]: line end code unmask bits in embedded synchronous mode
- `frame_end` \\[in\\]: frame end code unmask bits in embedded synchronous mode
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:260](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L260)；[gd32h73x_75x_dci.c:326](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L326)。

### `dci_data_read`

```c
uint32_t dci_data_read(void);
```

**说明：** read DCI data register
**返回值：**
- data

定义位置：[gd32h73x_75x_dci.h:262](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L262)；[gd32h73x_75x_dci.c:338](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L338)。

### `dci_flag_get`

```c
FlagStatus dci_flag_get(uint32_t flag);
```

**说明：** get specified flag
**参数：**
- `flag` \\[in\\]: specify which flag to get only one parameter can be selected which is shown as below:
  - 取值/补充：DCI_FLAG_HS: HS line status
  - 取值/补充：DCI_FLAG_VS: VS line status
  - 取值/补充：DCI_FLAG_FV: FIFO valid
  - 取值/补充：DCI_FLAG_EF: end of frame flag
  - 取值/补充：DCI_FLAG_OVR: FIFO overrun flag
  - 取值/补充：DCI_FLAG_ESE: embedded synchronous error flag
  - 取值/补充：DCI_FLAG_VSYNC: vsync flag
  - 取值/补充：DCI_FLAG_EL: end of line flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_dci.h:266](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L266)；[gd32h73x_75x_dci.c:358](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L358)。

### `dci_interrupt_enable`

```c
void dci_interrupt_enable(uint32_t interrupt);
```

**说明：** enable specified DCI interrupt
**参数：**
- `interrupt` \\[in\\]: specify which interrupt to enable one or more parameter can be selected which is shown as below:
  - 取值/补充：DCI_INT_EF: end of frame interrupt
  - 取值/补充：DCI_INT_OVR: FIFO overrun interrupt
  - 取值/补充：DCI_INT_ESE: embedded synchronous error interrupt
  - 取值/补充：DCI_INT_VSYNC: vsync interrupt
  - 取值/补充：DCI_INT_EL: end of line interrupt
  - 取值/补充：DCI_INT_F0: CCIR field 0 interrupt
  - 取值/补充：DCI_INT_F1: CCIR field 1 interrupt
  - 取值/补充：DCI_INT_COF: CCIR change of field interrupt
  - 取值/补充：DCI_INT_CCE: CCIR error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:268](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L268)；[gd32h73x_75x_dci.c:393](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L393)。

### `dci_interrupt_disable`

```c
void dci_interrupt_disable(uint32_t interrupt);
```

**说明：** disable specified DCI interrupt
**参数：**
- `interrupt` \\[in\\]: specify which interrupt to disable one or more parameter can be selected which is shown as below:
  - 取值/补充：DCI_INT_EF: end of frame interrupt
  - 取值/补充：DCI_INT_OVR: FIFO overrun interrupt
  - 取值/补充：DCI_INT_ESE: embedded synchronous error interrupt
  - 取值/补充：DCI_INT_VSYNC: vsync interrupt
  - 取值/补充：DCI_INT_EL: end of line interrupt
  - 取值/补充：DCI_INT_F0: CCIR field 0 interrupt
  - 取值/补充：DCI_INT_F1: CCIR field 1 interrupt
  - 取值/补充：DCI_INT_COF: CCIR change of field interrupt
  - 取值/补充：DCI_INT_CCE: CCIR error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:270](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L270)；[gd32h73x_75x_dci.c:414](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L414)。

### `dci_interrupt_flag_get`

```c
FlagStatus dci_interrupt_flag_get(uint32_t int_flag);
```

**说明：** get specified interrupt flag
**参数：**
- `int_flag` \\[in\\]: specify which flag to get one or more parameter can be selected which is shown as below:
  - 取值/补充：DCI_INT_FLAG_EF: end of frame interrupt flag
  - 取值/补充：DCI_INT_FLAG_OVR: FIFO overrun interrupt flag
  - 取值/补充：DCI_INT_FLAG_ESE: embedded synchronous error interrupt flag
  - 取值/补充：DCI_INT_FLAG_VSYNC: vsync interrupt flag
  - 取值/补充：DCI_INT_FLAG_EL: end of line interrupt flag
  - 取值/补充：DCI_INT_FLAG_F0: CCIR field 0 interrupt flag
  - 取值/补充：DCI_INT_FLAG_F1: CCIR field 1 interrupt flag
  - 取值/补充：DCI_INT_FLAG_COF: CCIR change of field interrupt flag
  - 取值/补充：DCI_INT_FLAG_CCE: CCIR error interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_dci.h:272](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L272)；[gd32h73x_75x_dci.c:435](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L435)。

### `dci_interrupt_flag_clear`

```c
void dci_interrupt_flag_clear(uint32_t int_flag);
```

**说明：** clear specified interrupt flag
**参数：**
- `int_flag` \\[in\\]: specify which flag to clear one or more parameter can be selected which is shown as below:
  - 取值/补充：DCI_INT_FLAG_EF: end of frame interrupt flag
  - 取值/补充：DCI_INT_FLAG_OVR: FIFO overrun interrupt flag
  - 取值/补充：DCI_INT_FLAG_ESE: embedded synchronous error interrupt flag
  - 取值/补充：DCI_INT_FLAG_VSYNC: vsync interrupt flag
  - 取值/补充：DCI_INT_FLAG_EL: end of line interrupt flag
  - 取值/补充：DCI_INT_FLAG_COF: CCIR change of field interrupt flag
  - 取值/补充：DCI_INT_FLAG_CCE: CCIR error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_dci.h:274](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L274)；[gd32h73x_75x_dci.c:462](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_dci.c#L462)。

## 宏、寄存器与常量

共 123 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `DCI` | `DCI_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L41) |
| `DCI_CTL` | `REG32(DCI + 0x00000000U)` | DCI control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L44) |
| `DCI_STAT0` | `REG32(DCI + 0x00000004U)` | DCI status register 0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L45) |
| `DCI_STAT1` | `REG32(DCI + 0x00000008U)` | DCI status register 1 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L46) |
| `DCI_INTEN` | `REG32(DCI + 0x0000000CU)` | DCI interrupt enable register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L47) |
| `DCI_INTF` | `REG32(DCI + 0x00000010U)` | DCI interrupt flag register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L48) |
| `DCI_INTC` | `REG32(DCI + 0x00000014U)` | DCI interrupt clear register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L49) |
| `DCI_SC` | `REG32(DCI + 0x00000018U)` | DCI synchronization codes register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L50) |
| `DCI_SCUMSK` | `REG32(DCI + 0x0000001CU)` | DCI synchronization codes unmask register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L51) |
| `DCI_CWSPOS` | `REG32(DCI + 0x00000020U)` | DCI cropping window start position register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L52) |
| `DCI_CWSZ` | `REG32(DCI + 0x00000024U)` | DCI cropping window size register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L53) |
| `DCI_DATA` | `REG32(DCI + 0x00000028U)` | DCI data register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L54) |
| `DCI_CTL_CAP` | `BIT(0)` | capture enable | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L58) |
| `DCI_CTL_SNAP` | `BIT(1)` | snapshot mode | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L59) |
| `DCI_CTL_WDEN` | `BIT(2)` | window enable | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L60) |
| `DCI_CTL_JM` | `BIT(3)` | JPEG mode | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L61) |
| `DCI_CTL_ESM` | `BIT(4)` | embedded synchronous mode | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L62) |
| `DCI_CTL_CKS` | `BIT(5)` | clock polarity selection | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L63) |
| `DCI_CTL_HPS` | `BIT(6)` | horizontal polarity selection | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L64) |
| `DCI_CTL_VPS` | `BIT(7)` | vertical polarity selection | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L65) |
| `DCI_CTL_FR` | `BITS(8,9)` | frame rate | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L66) |
| `DCI_CTL_DCIF` | `BITS(10,11)` | digital camera interface format | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L67) |
| `DCI_CTL_CCEN` | `BIT(12)` | CCIR enable | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L68) |
| `DCI_CTL_CCMOD` | `BIT(13)` | CCIR mode select | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L69) |
| `DCI_CTL_DCIEN` | `BIT(14)` | DCI enable | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L70) |
| `DCI_CTL_AECEN` | `BIT(15)` | automatic error correction enable, 1bit correction | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L71) |
| `DCI_CTL_EVSEN` | `BIT(16)` | external vsync enable | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L72) |
| `DCI_STAT0_HS` | `BIT(0)` | HS line status | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L75) |
| `DCI_STAT0_VS` | `BIT(1)` | VS line status | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L76) |
| `DCI_STAT0_FV` | `BIT(2)` | FIFO valid | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L77) |
| `DCI_STAT1_EFF` | `BIT(0)` | end of frame flag | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L80) |
| `DCI_STAT1_OVRF` | `BIT(1)` | FIFO overrun flag | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L81) |
| `DCI_STAT1_ESEF` | `BIT(2)` | embedded synchronous error flag | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L82) |
| `DCI_STAT1_VSF` | `BIT(3)` | vsync flag | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L83) |
| `DCI_STAT1_ELF` | `BIT(4)` | end of line flag | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L84) |
| `DCI_STAT1_F0F` | `BIT(5)` | CCIR field 0 | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L85) |
| `DCI_STAT1_F1F` | `BIT(6)` | CCIR field 1 | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L86) |
| `DCI_STAT1_COFF` | `BIT(7)` | CCIR change of field flag | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L87) |
| `DCI_STAT1_CCEF` | `BIT(8)` | CCIR error flag | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L88) |
| `DCI_INTEN_EFIE` | `BIT(0)` | end of frame interrupt enable | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L91) |
| `DCI_INTEN_OVRIE` | `BIT(1)` | FIFO overrun interrupt enable | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L92) |
| `DCI_INTEN_ESEIE` | `BIT(2)` | embedded synchronous error interrupt enable | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L93) |
| `DCI_INTEN_VSIE` | `BIT(3)` | vsync interrupt enable | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L94) |
| `DCI_INTEN_ELIE` | `BIT(4)` | end of line interrupt enable | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L95) |
| `DCI_INTEN_F0IE` | `BIT(5)` | CCIR field 0 interrupt enable | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L96) |
| `DCI_INTEN_F1IE` | `BIT(6)` | CCIR field 1 interrupt enable | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L97) |
| `DCI_INTEN_COFIE` | `BIT(7)` | CCIR change of field interrupt enable | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L98) |
| `DCI_INTEN_CCEIE` | `BIT(8)` | CCIR error interrupt enable | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L99) |
| `DCI_INTF_EFIF` | `BIT(0)` | end of frame interrupt flag | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L102) |
| `DCI_INTF_OVRIF` | `BIT(1)` | FIFO overrun interrupt flag | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L103) |
| `DCI_INTF_ESEIF` | `BIT(2)` | embedded synchronous error interrupt flag | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L104) |
| `DCI_INTF_VSIF` | `BIT(3)` | vsync interrupt flag | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L105) |
| `DCI_INTF_ELIF` | `BIT(4)` | end of line interrupt flag | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L106) |
| `DCI_INTF_F0IF` | `BIT(5)` | CCIR field 0 interrupt flag | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L107) |
| `DCI_INTF_F1IF` | `BIT(6)` | CCIR field 1 interrupt flag | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L108) |
| `DCI_INTF_COFIF` | `BIT(7)` | CCIR change of field interrupt flag | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L109) |
| `DCI_INTF_CCEIF` | `BIT(8)` | CCIR error interrupt flag | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L110) |
| `DCI_INTC_EFFC` | `BIT(0)` | clear end of frame flag | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L113) |
| `DCI_INTC_OVRFC` | `BIT(1)` | clear FIFO overrun flag | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L114) |
| `DCI_INTC_ESEFC` | `BIT(2)` | clear embedded synchronous error flag | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L115) |
| `DCI_INTC_VSFC` | `BIT(3)` | vsync flag clear | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L116) |
| `DCI_INTC_ELFC` | `BIT(4)` | end of line flag clear | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L117) |
| `DCI_INTC_F0FC` | `BIT(5)` | CCIR field 0 interrupt flag clear | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L118) |
| `DCI_INTC_F1FC` | `BIT(6)` | CCIR field 1 interrupt flag clear | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L119) |
| `DCI_INTC_COFFC` | `BIT(7)` | CCIR change of field flag clear | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L120) |
| `DCI_INTC_CCEFC` | `BIT(8)` | CCIR error flag clear | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L121) |
| `DCI_SC_FS` | `BITS(0,7)` | frame start code in embedded synchronous mode | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L124) |
| `DCI_SC_LS` | `BITS(8,15)` | line start code in embedded synchronous mode | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L125) |
| `DCI_SC_LE` | `BITS(16,23)` | line end code in embedded synchronous mode | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L126) |
| `DCI_SC_FE` | `BITS(24,31)` | frame end code in embedded synchronous mode | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L127) |
| `DCI_SCUMSK_FSM` | `BITS(0,7)` | frame start code unmask bits in embedded synchronous mode | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L130) |
| `DCI_SCUMSK_LSM` | `BITS(8,15)` | line start code unmask bits in embedded synchronous mode | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L131) |
| `DCI_SCUMSK_LEM` | `BITS(16,23)` | line end code unmask bits in embedded synchronous mode | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L132) |
| `DCI_SCUMSK_FEM` | `BITS(24,31)` | frame end code unmask bits in embedded synchronous mode | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L133) |
| `DCI_CWSPOS_WHSP` | `BITS(0,13)` | window horizontal start position | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L136) |
| `DCI_CWSPOS_WVSP` | `BITS(16,28)` | window vertical start position | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L137) |
| `DCI_CWSZ_WHSZ` | `BITS(0,13)` | window horizontal size | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L140) |
| `DCI_CWSZ_WVSZ` | `BITS(16,29)` | window vertical size | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L141) |
| `CCIR_PROGRESSIVE_MODE` | `((uint32_t)0x00000000U)` | CCIR progressive mode | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L155) |
| `CCIR_INTERLACE_MODE` | `DCI_CTL_CCMOD` | CCIR interlace mode | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L156) |
| `DCI_CAPTURE_MODE_CONTINUOUS` | `((uint32_t)0x00000000U)` | continuous capture mode | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L158) |
| `DCI_CAPTURE_MODE_SNAPSHOT` | `DCI_CTL_SNAP` | snapshot capture mode | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L159) |
| `DCI_CK_POLARITY_FALLING` | `((uint32_t)0x00000000U)` | capture at falling edge | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L161) |
| `DCI_CK_POLARITY_RISING` | `DCI_CTL_CKS` | capture at rising edge | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L162) |
| `DCI_HSYNC_POLARITY_LOW` | `((uint32_t)0x00000000U)` | low level during blanking period | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L164) |
| `DCI_HSYNC_POLARITY_HIGH` | `DCI_CTL_HPS` | high level during blanking period | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L165) |
| `DCI_VSYNC_POLARITY_LOW` | `((uint32_t)0x00000000U)` | low level during blanking period | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L167) |
| `DCI_VSYNC_POLARITY_HIGH` | `DCI_CTL_VPS` | high level during blanking period | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L168) |
| `CTL_FR(regval)` | `(BITS(8,9)&((uint32_t)(regval) << 8))` | — | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L170) |
| `DCI_FRAME_RATE_ALL` | `CTL_FR(0)` | capture all frames | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L171) |
| `DCI_FRAME_RATE_1_2` | `CTL_FR(1)` | capture one in 2 frames | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L172) |
| `DCI_FRAME_RATE_1_4` | `CTL_FR(2)` | capture one in 4 frames | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L173) |
| `CTL_DCIF(regval)` | `(BITS(10,11)&((uint32_t)(regval) << 10))` | — | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L175) |
| `DCI_INTERFACE_FORMAT_8BITS` | `CTL_DCIF(0)` | 8-bit data on every pixel clock | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L176) |
| `DCI_INTERFACE_FORMAT_10BITS` | `CTL_DCIF(1)` | 10-bit data on every pixel clock | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L177) |
| `DCI_INTERFACE_FORMAT_12BITS` | `CTL_DCIF(2)` | 12-bit data on every pixel clock | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L178) |
| `DCI_INTERFACE_FORMAT_14BITS` | `CTL_DCIF(3)` | 14-bit data on every pixel clock | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L179) |
| `DCI_INT_EF` | `BIT(0)` | end of frame interrupt | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L182) |
| `DCI_INT_OVR` | `BIT(1)` | FIFO overrun interrupt | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L183) |
| `DCI_INT_ESE` | `BIT(2)` | embedded synchronous error interrupt | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L184) |
| `DCI_INT_VSYNC` | `BIT(3)` | vsync interrupt | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L185) |
| `DCI_INT_EL` | `BIT(4)` | end of line interrupt | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L186) |
| `DCI_INT_F0` | `BIT(5)` | CCIR field 0 interrupt | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L187) |
| `DCI_INT_F1` | `BIT(6)` | CCIR field 1 interrupt | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L188) |
| `DCI_INT_COF` | `BIT(7)` | CCIR change of field interrupt | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L189) |
| `DCI_INT_CCE` | `BIT(8)` | CCIR error interrupt | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L190) |
| `DCI_INT_FLAG_EF` | `BIT(0)` | end of frame interrupt flag | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L193) |
| `DCI_INT_FLAG_OVR` | `BIT(1)` | FIFO overrun interrupt flag | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L194) |
| `DCI_INT_FLAG_ESE` | `BIT(2)` | embedded synchronous error interrupt flag | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L195) |
| `DCI_INT_FLAG_VSYNC` | `BIT(3)` | vsync interrupt flag | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L196) |
| `DCI_INT_FLAG_EL` | `BIT(4)` | end of line interrupt flag | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L197) |
| `DCI_INT_FLAG_F0` | `BIT(5)` | CCIR field 0 interrupt flag | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L198) |
| `DCI_INT_FLAG_F1` | `BIT(6)` | CCIR field 1 interrupt flag | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L199) |
| `DCI_INT_FLAG_COF` | `BIT(7)` | CCIR change of field interrupt flag | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L200) |
| `DCI_INT_FLAG_CCE` | `BIT(8)` | CCIR error interrupt flag | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L201) |
| `DCI_FLAG_HS` | `DCI_STAT0_HS` | HS line status | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L204) |
| `DCI_FLAG_VS` | `DCI_STAT0_VS` | VS line status | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L205) |
| `DCI_FLAG_FV` | `DCI_STAT0_FV` | FIFO valid | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L206) |
| `DCI_FLAG_EF` | `(DCI_STAT1_EFF \| BIT(31))` | end of frame flag | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L207) |
| `DCI_FLAG_OVR` | `(DCI_STAT1_OVRF \| BIT(31))` | FIFO overrun flag | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L208) |
| `DCI_FLAG_ESE` | `(DCI_STAT1_ESEF \| BIT(31))` | embedded synchronous error flag | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L209) |
| `DCI_FLAG_VSYNC` | `(DCI_STAT1_VSF \| BIT(31))` | vsync flag | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L210) |
| `DCI_FLAG_EL` | `(DCI_STAT1_ELF \| BIT(31))` | end of line flag | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_dci.h#L211) |

## 类型定义

共 1 个 typedef 声明。

### 145 行

```c
typedef struct {
    uint32_t capture_mode;                                           /*!< DCI capture mode: continuous or snapshot */
    uint32_t clock_polarity;                                         /*!< clock polarity selection */
    uint32_t hsync_polarity;                                         /*!< horizontal polarity selection */
    uint32_t vsync_polarity;                                         /*!< vertical polarity selection */
    uint32_t frame_rate;                                             /*!< frame capture rate */
    uint32_t interface_format;                                       /*!< digital camera interface format */
} dci_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
