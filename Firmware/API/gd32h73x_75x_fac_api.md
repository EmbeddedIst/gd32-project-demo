# GD32H73X 75X FAC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_fac.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h)。
- 实现文件：[gd32h73x_75x_fac.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c)。

## 函数 API

提取到 30 个顶层函数声明/内联函数。

### `fac_deinit`

```c
void fac_deinit(void);
```

**说明：** reset FAC peripheral (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L217)；[gd32h73x_75x_fac.c:44](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L44)。

### `fac_struct_para_init`

```c
void fac_struct_para_init(fac_parameter_struct* fac_parameter);
```

**说明：** initialize the FAC filter parameter struct with the default values (API_ID(0x0002U))
**参数：**
- `fac_parameter` \\[in\\]: fac parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:219](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L219)；[gd32h73x_75x_fac.c:56](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L56)。

### `fac_fixed_data_preload_init`

```c
void fac_fixed_data_preload_init(fac_fixed_data_preload_struct *init_struct);
```

**说明：** initialize the FAC fixed data preload parameter struct with the default values (API_ID(0x0003U))
**参数：**
- `fac_parameter` \\[in\\]: fac parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:221](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L221)；[gd32h73x_75x_fac.c:87](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L87)。

### `fac_float_data_preload_init`

```c
void fac_float_data_preload_init(fac_float_data_preload_struct *init_struct);
```

**说明：** initialize the FAC float data preload parameter struct with the default values (API_ID(0x0004U))
**参数：**
- `fac_parameter` \\[in\\]: fac parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:223](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L223)；[gd32h73x_75x_fac.c:113](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L113)。

### `fac_init`

```c
void fac_init(fac_parameter_struct* fac_parameter);
```

**说明：** initialize the FAC peripheral  (API_ID(0x0005U))
**参数：**
- `fac_parameter` \\[in\\]: the data needed to initialize FAC input_addr: x0 buffer base address, 0..255 input_size: x0
  buffer size, 0..255 input_threshold: FAC_THRESHOLD_1, FAC_THRESHOLD_2, FAC_THRESHOLD_4, FAC_THRESHOLD_8 coeff_addr: x1
  buffer base address, 0..255 coeff_size: x1 buffer size, 0..255 output_addr: Y buffer base address, 0..255 output_size:
  Y buffer size, 0..255 output_threshold: FAC_THRESHOLD_1, FAC_THRESHOLD_2, FAC_THRESHOLD_4, FAC_THRESHOLD_8 clip:
  enable or disable the clipping feature ipp: value IPP (vector length, number of filter taps, etc.) ipq: value IPQ
  (vector length, etc.) ipr: value IPR (gain, etc.)
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:225](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L225)；[gd32h73x_75x_fac.c:153](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L153)。

### `fac_fixed_buffer_preload`

```c
void fac_fixed_buffer_preload(fac_fixed_data_preload_struct* init_struct);
```

**说明：** FAC preload X0 X1 Y fixed buffer  (API_ID(0x0006U))
**参数：**
- `init_struct` \\[in\\]: FAC preload init struct coeffa_size: size of the coefficient vector A,0~255 coeffa_ctx: \\[IIR
  only\\] content of the coefficient vector A coeffb_size: size of the coefficient vector B coeffb_ctx: size of the
  coefficient vector B input_size: size of the input data,0~255 input_ctx: content of the input data output_size: size
  of the output data,0~255 output_ctx: content of the output data only one parameter can be selected which is shown as
  below:
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:227](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L227)；[gd32h73x_75x_fac.c:200](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L200)。

### `fac_float_buffer_preload`

```c
void fac_float_buffer_preload(fac_float_data_preload_struct* init_struct);
```

**说明：** FAC preload X0 X1 Y float buffer  (API_ID(0x0007U))
**参数：**
- `init_struct` \\[in\\]: FAC preload init struct coeffa_size: size of the coefficient vector A,0~255 coeffa_ctx: \\[IIR
  only\\] content of the coefficient vector A coeffb_size: size of the coefficient vector B coeffb_ctx: size of the
  coefficient vector B input_size: size of the input data,0~255 input_ctx: content of the input data output_size: size
  of the output data,0~255 output_ctx: content of the output data only one parameter can be selected which is shown as
  below:
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:229](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L229)；[gd32h73x_75x_fac.c:256](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L256)。

### `fac_fixed_data_preload`

```c
void fac_fixed_data_preload(uint8_t size, int16_t array[]);
```

**说明：** FAC preload fixed data pointer  (API_ID(0x0008U))
**参数：**
- `array` \\[in\\]: 16-bit data
- `size` \\[in\\]: size of data
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:231](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L231)；[gd32h73x_75x_fac.c:303](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L303)。

### `fac_float_data_preload`

```c
void fac_float_data_preload(uint8_t size, float array[]);
```

**说明：** FAC preload float data pointer  (API_ID(0x0009U))
**参数：**
- `data` \\[in\\]: 32-bit data
- `size` \\[in\\]: size of data
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:233](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L233)；[gd32h73x_75x_fac.c:319](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L319)。

### `fac_reset`

```c
void fac_reset(void);
```

**说明：** FAC reset write and read pointers. the internal control logic,FAC_STAT register and the FAC_PARACFG register is reset  (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:236](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L236)；[gd32h73x_75x_fac.c:333](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L333)。

### `fac_clip_config`

```c
void fac_clip_config(uint8_t cpmod);
```

**说明：** configure the FAC clip feature  (API_ID(0x000BU))
**参数：**
- `cpmod` \\[in\\]: the state of clip only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_CP_ENABLE: ENABLE CLIP
  - 取值/补充：FAC_CP_DISABLE: DISABLE CLIP
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:238](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L238)；[gd32h73x_75x_fac.c:347](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L347)。

### `fac_float_enable`

```c
void fac_float_enable(void);
```

**说明：** enable FAC float point format  (API_ID(0x000CU))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:240](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L240)；[gd32h73x_75x_fac.c:362](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L362)。

### `fac_float_disable`

```c
void fac_float_disable(void);
```

**说明：** disable FAC float point format  (API_ID(0x000DU))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:242](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L242)；[gd32h73x_75x_fac.c:373](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L373)。

### `fac_dma_enable`

```c
void fac_dma_enable(uint32_t dma_req);
```

**说明：** enable the FAC DMA  (API_ID(0x000EU))
**参数：**
- `dma_req` \\[in\\]: dma transfer type only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_DMA_READ: read buffer dma
  - 取值/补充：FAC_DMA_WRITE: write buffer dma
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:244](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L244)；[gd32h73x_75x_fac.c:387](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L387)。

### `fac_dma_disable`

```c
void fac_dma_disable(uint32_t dma_req);
```

**说明：** disable the FAC DMA  (API_ID(0x000FU))
**参数：**
- `dma_req` \\[in\\]: dma transfer type only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_DMA_READ: read buffer dma
  - 取值/补充：FAC_DMA_WRITE: write buffer dma
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:246](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L246)；[gd32h73x_75x_fac.c:401](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L401)。

### `fac_x0_config`

```c
void fac_x0_config(uint32_t watermark, uint8_t baseaddr, uint8_t bufsize);
```

**说明：** FAC configure input buffer (API_ID(0x0010U))
**参数：**
- `watermark` \\[in\\]: threshold of input buffer FAC_THRESHOLD_1, FAC_THRESHOLD_2, FAC_THRESHOLD_4, FAC_THRESHOLD_8
- `baseaddr` \\[in\\]: base address of input buffer, 0..255
- `bufsize` \\[in\\]: buffer size of input buffer, 0..255
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:248](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L248)；[gd32h73x_75x_fac.c:416](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L416)。

### `fac_x1_config`

```c
void fac_x1_config(uint8_t baseaddr, uint8_t bufsize);
```

**说明：** FAC configure coefficient buffer (API_ID(0x0011U))
**参数：**
- `baseaddr` \\[in\\]: base address of coefficient buffer, 0..255
- `bufsize` \\[in\\]: buffer size of coefficient buffer, 0..255
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:250](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L250)；[gd32h73x_75x_fac.c:438](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L438)。

### `fac_y_config`

```c
void fac_y_config(uint32_t watermark, uint8_t baseaddr, uint8_t bufsize);
```

**说明：** FAC configure output buffer (API_ID(0x0012U))
**参数：**
- `watermark` \\[in\\]: threshold of output buffer FAC_THRESHOLD_1, FAC_THRESHOLD_2, FAC_THRESHOLD_4, FAC_THRESHOLD_8
- `baseaddr` \\[in\\]: base address of output buffer, 0..255
- `bufsize` \\[in\\]: buffer size of output buffer, 0..255
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:252](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L252)；[gd32h73x_75x_fac.c:459](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L459)。

### `fac_function_config`

```c
void fac_function_config(fac_parameter_struct* fac_parameter);
```

**说明：** FAC configure execute function (API_ID(0x0013U))
**参数：**
- `func` \\[in\\]: select function to excute FUNC_CONVO_FIR, FUNC_IIR_DIRECT_FORM_1
- `ipp` \\[in\\]: parameter of forward coefficient
- `ipq` \\[in\\]: parameter of backward coefficient
- `ipr` \\[in\\]: parameter of gain
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:254](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L254)；[gd32h73x_75x_fac.c:484](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L484)。

### `fac_start`

```c
void fac_start(void);
```

**说明：** start the fac (API_ID(0x0014U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:256](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L256)；[gd32h73x_75x_fac.c:509](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L509)。

### `fac_stop`

```c
void fac_stop(void);
```

**说明：** stop the fac (API_ID(0x0015U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:258](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L258)；[gd32h73x_75x_fac.c:521](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L521)。

### `fac_finish_calculate`

```c
void fac_finish_calculate(void);
```

**说明：** finish the filter calculate (API_ID(0x0016U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:260](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L260)；[gd32h73x_75x_fac.c:533](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L533)。

### `fac_fixed_data_write`

```c
void fac_fixed_data_write(int16_t data);
```

**说明：** FAC write data with fixed ponit format (API_ID(0x0017U))
**参数：**
- `data` \\[in\\]: 16-bit data
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:264](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L264)；[gd32h73x_75x_fac.c:555](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L555)。

### `fac_fixed_data_read`

```c
int16_t fac_fixed_data_read(void);
```

**说明：** FAC read data with fixed point format (API_ID(0x0018U))
**返回值：**
- 16-bit data

定义位置：[gd32h73x_75x_fac.h:266](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L266)；[gd32h73x_75x_fac.c:566](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L566)。

### `fac_float_data_write`

```c
void fac_float_data_write(float data);
```

**说明：** FAC write data with float ponit format (API_ID(0x0019U))
**参数：**
- `data` \\[in\\]: 16-bit data
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:268](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L268)；[gd32h73x_75x_fac.c:578](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L578)。

### `fac_float_data_read`

```c
float fac_float_data_read(void);
```

**说明：** FAC read data with fixed point format (API_ID(0x001AU))
**返回值：**
- 16-bit data

定义位置：[gd32h73x_75x_fac.h:270](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L270)；[gd32h73x_75x_fac.c:589](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L589)。

### `fac_interrupt_enable`

```c
void fac_interrupt_enable(uint32_t interrupt);
```

**说明：** enable the FAC Interrupt (API_ID(0x001BU))
**参数：**
- `interrupt` \\[in\\]: FAC Interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_CTL_RIE: Read buffer interrupt
  - 取值/补充：FAC_CTL_WIE: Write buffer interrupt
  - 取值/补充：FAC_CTL_OFEIE: Overflow error interrupt
  - 取值/补充：FAC_CTL_UFEIE: Underflow error interrupt
  - 取值/补充：FAC_CTL_STEIE: Saturation error interrupt
  - 取值/补充：FAC_CTL_GSTEIE: gain saturation error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:274](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L274)；[gd32h73x_75x_fac.c:609](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L609)。

### `fac_interrupt_disable`

```c
void fac_interrupt_disable(uint32_t interrupt);
```

**说明：** disable the FAC Interrupt (API_ID(0x001CU))
**参数：**
- `interrupt` \\[in\\]: FAC Interrupt only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_CTL_RIE: Read buffer interrupt
  - 取值/补充：FAC_CTL_WIE: Write buffer interrupt
  - 取值/补充：FAC_CTL_OFEIE: Overflow error interrupt
  - 取值/补充：FAC_CTL_UFEIE: Underflow error interrupt
  - 取值/补充：FAC_CTL_STEIE: Saturation error interrupt
  - 取值/补充：FAC_CTL_GSTEIE: gain saturation error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_fac.h:276](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L276)；[gd32h73x_75x_fac.c:627](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L627)。

### `fac_interrupt_flag_get`

```c
FlagStatus fac_interrupt_flag_get(uint8_t interrupt);
```

**说明：** get FAC interrupt flag status (API_ID(0x001DU))
**参数：**
- `interrupt` \\[in\\]: FAC interrupt flag status only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_INT_FLAG_YBEF: Y buffer read interrupt flag
  - 取值/补充：FAC_INT_FLAG_X0BFF: X0 buffer write interrupt flag
  - 取值/补充：FAC_INT_FLAG_OFEF: overflow error interrupt flag
  - 取值/补充：FAC_INT_FLAG_UFEF: underflow error interrupt flag
  - 取值/补充：FAC_INT_FLAG_STEF: saturation error interrupt flag
  - 取值/补充：FAC_INT_FLAG_GSTEF: gain saturation error interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fac.h:278](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L278)；[gd32h73x_75x_fac.c:645](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L645)。

### `fac_flag_get`

```c
FlagStatus fac_flag_get(uint32_t flag);
```

**说明：** get FAC flag status (API_ID(0x001EU))
**参数：**
- `flag` \\[in\\]: FAC flag status only one parameter can be selected which is shown as below:
  - 取值/补充：FAC_FLAG_YBEF: Y buffer empty flag
  - 取值/补充：FAC_FLAG_X0BFF: X0 buffer full flag
  - 取值/补充：FAC_FLAG_OFEF: overflow error flag
  - 取值/补充：FAC_FLAG_UFEF: underflow error flag
  - 取值/补充：FAC_FLAG_STEF: saturation error flag
  - 取值/补充：FAC_FLAG_GSTEF: gain saturation error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fac.h:280](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L280)；[gd32h73x_75x_fac.c:706](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fac.c#L706)。

## 宏、寄存器与常量

共 84 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `FAC` | `FAC_BASE` | FAC base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L41) |
| `REG16_INT(addr)` | `(*(volatile int16_t *)(uint32_t)(addr))` | — | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L43) |
| `REG32_FLOAT(addr)` | `(*(volatile float *)(uint32_t)(addr))` | — | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L44) |
| `FAC_X0BCFG` | `REG32((FAC) + 0x00000000U)` | FAC X0 buffer configure register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L47) |
| `FAC_X1BCFG` | `REG32((FAC) + 0x00000004U)` | FAC X1 buffer configure register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L48) |
| `FAC_YBCFG` | `REG32((FAC) + 0x00000008U)` | FAC Y buffer configure register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L49) |
| `FAC_PARACFG` | `REG32((FAC) + 0x0000000CU)` | FAC Parameter configure register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L50) |
| `FAC_CTL` | `REG32((FAC) + 0x00000010U)` | FAC Control register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L51) |
| `FAC_STAT` | `REG32((FAC) + 0x00000014U)` | FAC Status register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L52) |
| `FAC_WDATA` | `REG32((FAC) + 0x00000018U)` | FAC write data register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L53) |
| `FAC_RDATA` | `REG32((FAC) + 0x0000001CU)` | FAC read data register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L54) |
| `FAC_WDATA_INT` | `REG16_INT((FAC) + 0x00000018U)` | FAC write data register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L56) |
| `FAC_WDATA_FLOAT` | `REG32_FLOAT((FAC) + 0x00000018U)` | FAC write data register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L57) |
| `FAC_RDATA_INT` | `REG16_INT((FAC) + 0x0000001CU)` | FAC read data register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L59) |
| `FAC_RDATA_FLOAT` | `REG32_FLOAT((FAC) + 0x0000001CU)` | FAC read data register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L60) |
| `FAC_X0BCFG_X0B_ADDR` | `BITS(0,7)` | X0 buffer base address | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L64) |
| `FAC_X0BCFG_X0B_SIZE` | `BITS(8,15)` | X0 buffer allocated size | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L65) |
| `FAC_X0BCFG_X0_WBFF` | `BITS(24,25)` | watermark for buffer full flag | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L66) |
| `FAC_X1BCFG_X1B_ADDR` | `BITS(0,7)` | X1 buffer base address | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L69) |
| `FAC_X1BCFG_X1B_SIZE` | `BITS(8,15)` | X1 buffer allocated size | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L70) |
| `FAC_YBCFG_YB_ADDR` | `BITS(0,7)` | Y buffer base address | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L73) |
| `FAC_YBCFG_YB_SIZE` | `BITS(8,15)` | Y buffer allocated size | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L74) |
| `FAC_YBCFG_Y_WBEF` | `BITS(24,25)` | watermark for buffer empty flag | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L75) |
| `FAC_PARACFG_IPP` | `BITS(0,7)` | input parameter IPP | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L78) |
| `FAC_PARACFG_IPQ` | `BITS(8,15)` | input parameter IPQ | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L79) |
| `FAC_PARACFG_IPR` | `BITS(16,23)` | input parameter IPR | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L80) |
| `FAC_PARACFG_FUN` | `BITS(24,30)` | function | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L81) |
| `FAC_PARACFG_EXE` | `BIT(31)` | execution | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L82) |
| `FAC_CTL_RIE` | `BIT(0)` | read interrupt enable | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L85) |
| `FAC_CTL_WIE` | `BIT(1)` | write interrupt enable | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L86) |
| `FAC_CTL_OFEIE` | `BIT(2)` | overflow error interrupt enable | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L87) |
| `FAC_CTL_UFEIE` | `BIT(3)` | underflow error interrupt enable | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L88) |
| `FAC_CTL_STEIE` | `BIT(4)` | saturation error interrupt enable | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L89) |
| `FAC_CTL_GSTEIE` | `BIT(5)` | gain saturation error interrupt enable | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L90) |
| `FAC_CTL_DREN` | `BIT(8)` | DMA read channel enable | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L91) |
| `FAC_CTL_DWEN` | `BIT(9)` | DMA write channel enable | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L92) |
| `FAC_CTL_FLTEN` | `BIT(14)` | floating point format enable | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L93) |
| `FAC_CTL_CPEN` | `BIT(15)` | clipping enable | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L94) |
| `FAC_CTL_RST` | `BIT(16)` | reset FAC unit | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L95) |
| `FAC_STAT_YBEF` | `BIT(0)` | Y buffer empty flag | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L98) |
| `FAC_STAT_X0BFF` | `BIT(1)` | X0 buffer full flag | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L99) |
| `FAC_STAT_OFEF` | `BIT(8)` | overflow error flag | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L100) |
| `FAC_STAT_UFEF` | `BIT(9)` | underflow error flag | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L101) |
| `FAC_STAT_STEF` | `BIT(10)` | saturation error flag | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L102) |
| `FAC_STAT_GSTEF` | `BIT(11)` | gain saturation error flag | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L103) |
| `FAC_WDATA_WDATA` | `BITS(0,15)` | Write data | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L106) |
| `FAC_RDATA_RDATA` | `BITS(0,15)` | Read data | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L109) |
| `PARACFG_FUN(regval)` | `(FAC_PARACFG_FUN & ((uint32_t)(regval) << 24))` | — | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L157) |
| `FUNC_LOAD_X0` | `PARACFG_FUN(1)` | load_X0_buffer | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L158) |
| `FUNC_LOAD_X1` | `PARACFG_FUN(2)` | load_X1_buffer | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L159) |
| `FUNC_LOAD_Y` | `PARACFG_FUN(3)` | load_Y_buffer | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L160) |
| `FUNC_CONVO_FIR` | `PARACFG_FUN(8)` | convolution (FIR filter) | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L161) |
| `FUNC_IIR_DIRECT_FORM_1` | `PARACFG_FUN(9)` | IIR filter (direct form 1) | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L162) |
| `X0BCFG_X0_WBFF(regval)` | `(FAC_X0BCFG_X0_WBFF & ((uint32_t)(regval) << 24))` | — | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L165) |
| `FAC_THRESHOLD_1` | `X0BCFG_X0_WBFF(0)` | full/empty flag when buffer less than 1 | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L166) |
| `FAC_THRESHOLD_2` | `X0BCFG_X0_WBFF(1)` | full/empty flag when buffer less than 2 | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L167) |
| `FAC_THRESHOLD_4` | `X0BCFG_X0_WBFF(2)` | full/empty flag when buffer less than 4 | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L168) |
| `FAC_THRESHOLD_8` | `X0BCFG_X0_WBFF(3)` | full/empty flag when buffer less than 8 | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L169) |
| `FAC_CP_DISABLE` | `((uint8_t)0x00U)` | clipping disabled | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L172) |
| `FAC_CP_ENABLE` | `((uint8_t)0x01U)` | clipping enabled | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L173) |
| `PARACFG_EXE(regval)` | `(FAC_PARACFG_EXE & ((uint32_t)(regval) << 31))` | — | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L176) |
| `FAC_FUNC_START` | `PARACFG_EXE(0)` | start execution function | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L177) |
| `FAC_FUNC_STOP` | `PARACFG_EXE(1)` | stop execution function | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L178) |
| `FAC_DMA_READ` | `FAC_CTL_DREN` | enable dma read | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L181) |
| `FAC_DMA_WRITE` | `FAC_CTL_DWEN` | enable dma write | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L182) |
| `FAC_INT_FLAG_YBEF` | `((uint8_t)0x00U)` | Y buffer empty interrupt flag | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L185) |
| `FAC_INT_FLAG_X0BFF` | `((uint8_t)0x01U)` | X0 buffer full interrupt flag | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L186) |
| `FAC_INT_FLAG_OFEF` | `((uint8_t)0x02U)` | Overflow error interrupt flag | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L187) |
| `FAC_INT_FLAG_UFEF` | `((uint8_t)0x03U)` | underflow error interrupt flag | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L188) |
| `FAC_INT_FLAG_STEF` | `((uint8_t)0x04U)` | saturation error interrupt flag | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L189) |
| `FAC_INT_FLAG_GSTEF` | `((uint8_t)0x05U)` | gain saturation error interrupt flag | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L190) |
| `FAC_FLAG_YBEF` | `FAC_STAT_YBEF` | Y buffer empty flag | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L193) |
| `FAC_FLAG_X0BFF` | `FAC_STAT_X0BFF` | X0 buffer full flag | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L194) |
| `FAC_FLAG_OFEF` | `FAC_STAT_OFEF` | overflow error flag | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L195) |
| `FAC_FLAG_UFEF` | `FAC_STAT_UFEF` | underflow error flag | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L196) |
| `FAC_FLAG_STEF` | `FAC_STAT_STEF` | saturation error flag | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L197) |
| `FAC_FLAG_GSTEF` | `FAC_STAT_GSTEF` | gain saturation error flag | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L198) |
| `NOT_FAC_THRESHOLD(input_threshold)` | `(((input_threshold) != FAC_THRESHOLD_1) && ((input_threshold) != FAC_THRESHOLD_2) && ((input_threshold) != FAC_THRESHOLD_4) && ((input_threshold) != FAC_THRESHOLD_8))` | — | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L200) |
| `NOT_FAC_CPMODE(cpmod)` | `(((cpmod) != FAC_CP_ENABLE) && ((cpmod) != FAC_CP_DISABLE))` | — | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L202) |
| `NOT_FAC_DMA_REQ(dma_req)` | `(((dma_req) != FAC_DMA_READ) && ((dma_req) != FAC_DMA_WRITE))` | — | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L203) |
| `NOT_FAC_FUNC(func)` | `(((func) != FUNC_CONVO_FIR) && ((func) != FUNC_IIR_DIRECT_FORM_1))` | — | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L204) |
| `NOT_FAC_INTERRUPT(interrupt)` | `(((interrupt) != FAC_CTL_RIE) && ((interrupt) != FAC_CTL_WIE) && ((interrupt) != FAC_CTL_OFEIE) && ((interrupt) != FAC_CTL_UFEIE) && ((interrupt) != FAC_CTL_STEIE) && ((interrup...` | — | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L205) |
| `NOT_FAC_INTERRUPT_FLAG(interrupt)` | `(((interrupt) != FAC_INT_FLAG_YBEF) && ((interrupt) != FAC_INT_FLAG_X0BFF) && ((interrupt) != FAC_INT_FLAG_OFEF) && ((interrupt) != FAC_INT_FLAG_UFEF) && ((interrupt) != FAC_INT...` | — | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L208) |
| `NOT_FAC_FLAG(flag)` | `(((flag) != FAC_FLAG_YBEF) && ((flag) != FAC_FLAG_X0BFF) && ((flag) != FAC_FLAG_OFEF) && ((flag) != FAC_FLAG_UFEF) && ((flag) != FAC_FLAG_STEF) && ((flag) != FAC_FLAG_GSTEF))` | — | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fac.h#L211) |

## 类型定义

共 3 个 typedef 声明。

### 113 行

```c
typedef struct
{
    uint8_t input_addr;                                                  /*!< base address of the input buffer (X0) */
    uint8_t input_size;                                                  /*!< size of input buffer */
    uint8_t coeff_addr;                                                  /*!< base address of the coefficient buffer (X1) */
    uint8_t coeff_size;                                                  /*!< size of coefficient buffer */
    uint8_t output_addr;                                                 /*!< base address of the output buffer (Y) */
    uint8_t output_size;                                                 /*!< size of output buffer */
    uint8_t ipp;                                                         /*!< value P (vector length, number of filter taps, etc.) */
    uint8_t ipq;                                                         /*!< value Q (vector length, etc.) */
    uint8_t ipr;                                                         /*!< value R (gain, etc.) */
    uint32_t input_threshold;                                            /*!< threshold of input buffer full */
    uint32_t output_threshold;                                           /*!< threshold of output buffer empty */
    uint32_t clip;                                                       /*!< enable or disable the clipping feature */
    uint32_t func;                                                       /*!< FAC functions select */
}fac_parameter_struct;
```

### 131 行

```c
typedef struct
{
    uint8_t coeffa_size;                                                 /*!< size of the coefficient vector A */
    int16_t *coeffa_ctx;                                                 /*!< [IIR only] content of the coefficient vector A */
    uint8_t coeffb_size;                                                 /*!< size of the coefficient vector B */
    int16_t *coeffb_ctx;                                                 /*!< content of the coefficient vector B */
    uint8_t input_size;                                                  /*!< Size of the input data */
    int16_t *input_ctx;                                                  /*!< content of the input data */
    uint8_t output_size;                                                 /*!< size of the output data */
    int16_t *output_ctx;                                                 /*!< content of the output data */
}fac_fixed_data_preload_struct;
```

### 144 行

```c
typedef struct
{
    uint8_t coeffa_size;                                                 /*!< size of the coefficient vector A */
    float *coeffa_ctx;                                                   /*!< [IIR only] content of the coefficient vector A */
    uint8_t coeffb_size;                                                 /*!< size of the coefficient vector B */
    float *coeffb_ctx;                                                   /*!< content of the coefficient vector B */
    uint8_t input_size;                                                  /*!< size of the input data */
    float *input_ctx;                                                    /*!< content of the input data */
    uint8_t  output_size;                                                /*!< size of the output data */
    float *output_ctx;                                                   /*!< content of the output data */
}fac_float_data_preload_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
