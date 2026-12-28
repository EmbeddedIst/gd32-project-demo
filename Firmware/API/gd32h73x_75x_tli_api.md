# GD32H73X 75X TLI API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_tli.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h)。
- 实现文件：[gd32h73x_75x_tli.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c)。

## 函数 API

提取到 27 个顶层函数声明/内联函数。

### `tli_deinit`

```c
void tli_deinit(void);
```

**说明：** deinitialize TLI registers (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:314](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L314)；[gd32h73x_75x_tli.c:48](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L48)。

### `tli_struct_para_init`

```c
void tli_struct_para_init(tli_parameter_struct *tli_struct);
```

**说明：** initialize the parameters of TLI parameter structure with the default values, it is suggested that call this
  function after a tli_parameter_struct structure is defined (API_ID(0x0002U))
**参数：**
- `tli_struct` \\[out\\]: the data needed to initialize TLI synpsz_vpsz: size of the vertical synchronous pulse
  synpsz_hpsz: size of the horizontal synchronous pulse backpsz_vbpsz: size of the vertical back porch plus synchronous
  pulse backpsz_hbpsz: size of the horizontal back porch plus synchronous pulse activesz_vasz: size of the vertical
  active area width plus back porch and synchronous pulse activesz_hasz: size of the horizontal active area width plus
  back porch and synchronous pulse totalsz_vtsz: vertical total size of the display, including active area, back porch,
  synchronous totalsz_htsz: vorizontal total size of the display, including active area, back porch, synchronous
  backcolor_red: background value red backcolor_green: background value green backcolor_blue: background value blue
  signalpolarity_hs: TLI_HSYN_ACTIVE_LOW,TLI_HSYN_ACTIVE_HIGH signalpolarity_vs:
  TLI_VSYN_ACTIVE_LOW,TLI_VSYN_ACTIVE_HIGH signalpolarity_de: TLI_DE_ACTIVE_LOW,TLI_DE_ACTIVE_HIGH
  signalpolarity_pixelck: TLI_PIXEL_CLOCK_TLI,TLI_PIXEL_CLOCK_INVERTEDTLI
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:317](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L317)；[gd32h73x_75x_tli.c:76](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L76)。

### `tli_init`

```c
void tli_init(tli_parameter_struct *tli_struct);
```

**说明：** initialize TLI display timing parameters (API_ID(0x0003U))
**参数：**
- `tli_struct` \\[in\\]: the data needed to initialize TLI synpsz_vpsz: size of the vertical synchronous pulse
  synpsz_hpsz: size of the horizontal synchronous pulse backpsz_vbpsz: size of the vertical back porch plus synchronous
  pulse backpsz_hbpsz: size of the horizontal back porch plus synchronous pulse activesz_vasz: size of the vertical
  active area width plus back porch and synchronous pulse activesz_hasz: size of the horizontal active area width plus
  back porch and synchronous pulse totalsz_vtsz: vertical total size of the display, including active area, back porch,
  synchronous totalsz_htsz: vorizontal total size of the display, including active area, back porch, synchronous
  backcolor_red: background value red backcolor_green: background value green backcolor_blue: background value blue
  signalpolarity_hs: TLI_HSYN_ACTIVE_LOW,TLI_HSYN_ACTIVE_HIGH signalpolarity_vs:
  TLI_VSYN_ACTIVE_LOW,TLI_VSYN_ACTIVE_HIGH signalpolarity_de: TLI_DE_ACTIVE_LOW,TLI_DE_ACTIVE_HIGH
  signalpolarity_pixelck: TLI_PIXEL_CLOCK_TLI,TLI_PIXEL_CLOCK_INVERTEDTLI
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:319](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L319)；[gd32h73x_75x_tli.c:125](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L125)。

### `tli_dither_config`

```c
void tli_dither_config(uint8_t dither_stat);
```

**说明：** configure TLI dither function (API_ID(0x0004U))
**参数：**
- `dither_stat` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：TLI_DITHER_ENABLE
  - 取值/补充：TLI_DITHER_DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:321](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L321)；[gd32h73x_75x_tli.c:164](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L164)。

### `tli_enable`

```c
void tli_enable(void);
```

**说明：** enable TLI (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:323](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L323)；[gd32h73x_75x_tli.c:179](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L179)。

### `tli_disable`

```c
void tli_disable(void);
```

**说明：** disable TLI (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:325](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L325)；[gd32h73x_75x_tli.c:190](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L190)。

### `tli_reload_config`

```c
void tli_reload_config(uint8_t reload_mod);
```

**说明：** configure TLI reload mode (API_ID(0x0007U))
**参数：**
- `reload_mod` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：TLI_FRAME_BLANK_RELOAD_EN
  - 取值/补充：TLI_REQUEST_RELOAD_EN
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:327](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L327)；[gd32h73x_75x_tli.c:204](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L204)。

### `tli_layer_struct_para_init`

```c
void tli_layer_struct_para_init(tli_layer_parameter_struct *layer_struct);
```

**说明：** initialize the parameters of TLI layer structure with the default values, it is suggested that call this
  function after a tli_layer_parameter_struct structure is defined (API_ID(0x0008U))
**参数：**
- `layer_struct` \\[out\\]: TLI Layer parameter struct layer_window_rightpos: window right position
  layer_window_leftpos: window left position layer_window_bottompos: window bottom position layer_window_toppos: window
  top position layer_ppf: LAYER_PPF_ARGB8888,LAYER_PPF_RGB888,LAYER_PPF_RGB565,
  LAYER_PPF_ARG1555,LAYER_PPF_ARGB4444,LAYER_PPF_L8, LAYER_PPF_AL44,LAYER_PPF_AL88 layer_sa: specified alpha
  layer_default_alpha: the default color alpha layer_default_red: the default color red layer_default_green: the default
  color green layer_default_blue: the default color blue layer_acf1: LAYER_ACF1_SA,LAYER_ACF1_PASA layer_acf2:
  LAYER_ACF2_SA,LAYER_ACF2_PASA layer_frame_bufaddr: frame buffer base address layer_frame_buf_stride_offset: frame
  buffer stride offset layer_frame_line_length: frame line length layer_frame_total_line_number: frame total line number
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:332](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L332)；[gd32h73x_75x_tli.c:240](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L240)。

### `tli_layer_init`

```c
void tli_layer_init(uint32_t layerx,tli_layer_parameter_struct *layer_struct);
```

**说明：** initialize TLI layer (API_ID(0x0009U))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
- `layer_struct` \\[in\\]: TLI Layer parameter struct layer_window_rightpos: window right position layer_window_leftpos:
  window left position layer_window_bottompos: window bottom position layer_window_toppos: window top position
  layer_ppf: LAYER_PPF_ARGB8888,LAYER_PPF_RGB888,LAYER_PPF_RGB565, LAYER_PPF_ARG1555,LAYER_PPF_ARGB4444,LAYER_PPF_L8,
  LAYER_PPF_AL44,LAYER_PPF_AL88 layer_sa: specified alpha layer_default_alpha: the default color alpha
  layer_default_red: the default color red layer_default_green: the default color green layer_default_blue: the default
  color blue layer_acf1: LAYER_ACF1_SA,LAYER_ACF1_PASA layer_acf2: LAYER_ACF2_SA,LAYER_ACF2_PASA layer_frame_bufaddr:
  frame buffer base address layer_frame_buf_stride_offset: frame buffer stride offset layer_frame_line_length: frame
  line length layer_frame_total_line_number: frame total line number
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:334](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L334)；[gd32h73x_75x_tli.c:294](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L294)。

### `tli_layer_frame_bufaddr_config`

```c
void tli_layer_frame_bufaddr_config(uint32_t layerx, uint32_t address);
```

**说明：** configure the TLI layer frame buffer address (API_ID(0x000AU))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
- `address` \\[in\\]: frame buffer address
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:336](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L336)；[gd32h73x_75x_tli.c:344](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L344)。

### `tli_layer_window_offset_modify`

```c
void tli_layer_window_offset_modify(uint32_t layerx,uint16_t offset_x,uint16_t offset_y);
```

**说明：** reconfigure window position (API_ID(0x000BU))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
- `offset_x` \\[in\\]: new horizontal offset
- `offset_y` \\[in\\]: new vertical offset
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:338](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L338)；[gd32h73x_75x_tli.c:357](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L357)。

### `tli_lut_struct_para_init`

```c
void tli_lut_struct_para_init(tli_layer_lut_parameter_struct *lut_struct);
```

**说明：** initialize the parameters of TLI layer LUT structure with the default values, it is suggested that call this
  function after a tli_layer_lut_parameter_struct structure is defined (API_ID(0x000CU))
**参数：**
- `lut_struct` \\[out\\]: TLI layer LUT parameter struct layer_table_addr: look up table write address
  layer_lut_channel_red: red channel of a LUT entry layer_lut_channel_green: green channel of a LUT entry
  layer_lut_channel_blue: blue channel of a LUT entry
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:341](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L341)；[gd32h73x_75x_tli.c:409](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L409)。

### `tli_lut_init`

```c
void tli_lut_init(uint32_t layerx,tli_layer_lut_parameter_struct *lut_struct);
```

**说明：** initialize TLI layer LUT (API_ID(0x000DU))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
- `lut_struct` \\[in\\]: TLI layer LUT parameter struct layer_table_addr: look up table write address
  layer_lut_channel_red: red channel of a LUT entry layer_lut_channel_green: green channel of a LUT entry
  layer_lut_channel_blue: blue channel of a LUT entry
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:343](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L343)；[gd32h73x_75x_tli.c:437](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L437)。

### `tli_color_key_init`

```c
void tli_color_key_init(uint32_t layerx,uint8_t redkey,uint8_t greenkey,uint8_t bluekey);
```

**说明：** initialize TLI layer color key (API_ID(0x000EU))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
- `redkey` \\[in\\]: color key red
- `greenkey` \\[in\\]: color key green
- `bluekey` \\[in\\]: color key blue
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:345](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L345)；[gd32h73x_75x_tli.c:462](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L462)。

### `tli_layer_enable`

```c
void tli_layer_enable(uint32_t layerx);
```

**说明：** enable TLI layer (API_ID(0x000FU))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:347](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L347)；[gd32h73x_75x_tli.c:473](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L473)。

### `tli_layer_disable`

```c
void tli_layer_disable(uint32_t layerx);
```

**说明：** disable TLI layer (API_ID(0x0010U))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:349](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L349)；[gd32h73x_75x_tli.c:484](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L484)。

### `tli_color_key_enable`

```c
void tli_color_key_enable(uint32_t layerx);
```

**说明：** enable TLI layer color keying (API_ID(0x0011U))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:351](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L351)；[gd32h73x_75x_tli.c:495](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L495)。

### `tli_color_key_disable`

```c
void tli_color_key_disable(uint32_t layerx);
```

**说明：** disable TLI layer color keying (API_ID(0x0012U))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:353](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L353)；[gd32h73x_75x_tli.c:506](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L506)。

### `tli_lut_enable`

```c
void tli_lut_enable(uint32_t layerx);
```

**说明：** enable TLI layer LUT (API_ID(0x0013U))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:355](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L355)；[gd32h73x_75x_tli.c:517](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L517)。

### `tli_lut_disable`

```c
void tli_lut_disable(uint32_t layerx);
```

**说明：** disable TLI layer LUT (API_ID(0x0014U))
**参数：**
- `layerx` \\[in\\]: LAYERx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:357](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L357)；[gd32h73x_75x_tli.c:528](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L528)。

### `tli_line_mark_set`

```c
void tli_line_mark_set(uint16_t line_num);
```

**说明：** set line mark value (API_ID(0x0015U))
**参数：**
- `line_num` \\[in\\]: line number
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:360](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L360)；[gd32h73x_75x_tli.c:539](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L539)。

### `tli_current_pos_get`

```c
uint32_t tli_current_pos_get(void);
```

**说明：** get current displayed position (API_ID(0x0016U))
**返回值：**
- position of current pixel

定义位置：[gd32h73x_75x_tli.h:362](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L362)；[gd32h73x_75x_tli.c:551](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L551)。

### `tli_interrupt_enable`

```c
void tli_interrupt_enable(uint32_t int_flag);
```

**说明：** enable TLI interrupt (API_ID(0x0017U))
**参数：**
- `int_flag` \\[in\\]: TLI interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TLI_INT_LM: line mark interrupt
  - 取值/补充：TLI_INT_FE: FIFO error interrupt
  - 取值/补充：TLI_INT_TE: transaction error interrupt
  - 取值/补充：TLI_INT_LCR: layer configuration reloaded interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:366](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L366)；[gd32h73x_75x_tli.c:567](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L567)。

### `tli_interrupt_disable`

```c
void tli_interrupt_disable(uint32_t int_flag);
```

**说明：** disable TLI interrupt (API_ID(0x0018U))
**参数：**
- `int_flag` \\[in\\]: TLI interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TLI_INT_LM: line mark interrupt
  - 取值/补充：TLI_INT_FE: FIFO error interrupt
  - 取值/补充：TLI_INT_TE: transaction error interrupt
  - 取值/补充：TLI_INT_LCR: layer configuration reloaded interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:368](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L368)；[gd32h73x_75x_tli.c:583](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L583)。

### `tli_interrupt_flag_get`

```c
FlagStatus tli_interrupt_flag_get(uint32_t int_flag);
```

**说明：** get TLI interrupt flag (API_ID(0x0019U))
**参数：**
- `int_flag` \\[in\\]: TLI interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TLI_INT_FLAG_LM: line mark interrupt flag
  - 取值/补充：TLI_INT_FLAG_FE: FIFO error interrupt flag
  - 取值/补充：TLI_INT_FLAG_TE: transaction error interrupt flag
  - 取值/补充：TLI_INT_FLAG_LCR: layer configuration reloaded interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_tli.h:370](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L370)；[gd32h73x_75x_tli.c:599](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L599)。

### `tli_interrupt_flag_clear`

```c
void tli_interrupt_flag_clear(uint32_t int_flag);
```

**说明：** clear TLI interrupt flag (API_ID(0x001AU))
**参数：**
- `int_flag` \\[in\\]: TLI interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：TLI_INT_FLAG_LM: line mark interrupt flag
  - 取值/补充：TLI_INT_FLAG_FE: FIFO error interrupt flag
  - 取值/补充：TLI_INT_FLAG_TE: transaction error interrupt flag
  - 取值/补充：TLI_INT_FLAG_LCR: layer configuration reloaded interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_tli.h:372](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L372)；[gd32h73x_75x_tli.c:623](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L623)。

### `tli_flag_get`

```c
FlagStatus tli_flag_get(uint32_t flag);
```

**说明：** get TLI flag or state in TLI_INTF register or TLI_STAT register (API_ID(0x001BU))
**参数：**
- `flag` \\[in\\]: TLI flags or states only one parameter can be selected which is shown as below:
  - 取值/补充：TLI_FLAG_VDE: current VDE state
  - 取值/补充：TLI_FLAG_HDE: current HDE state
  - 取值/补充：TLI_FLAG_VS: current VS status of the TLI
  - 取值/补充：TLI_FLAG_HS: current HS status of the TLI
  - 取值/补充：TLI_FLAG_LM: line mark interrupt flag
  - 取值/补充：TLI_FLAG_FE: FIFO error interrupt flag
  - 取值/补充：TLI_FLAG_TE: transaction error interrupt flag
  - 取值/补充：TLI_FLAG_LCR: layer configuration reloaded interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_tli.h:374](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L374)；[gd32h73x_75x_tli.c:643](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_tli.c#L643)。

## 宏、寄存器与常量

共 129 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `TLI` | `TLI_BASE` | TLI base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L41) |
| `LAYER0` | `(TLI_BASE + 0x00000084U)` | TLI layer0 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L43) |
| `LAYER1` | `(TLI_BASE + 0x00000104U)` | TLI layer1 base address | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L44) |
| `TLI_SPSZ` | `REG32(TLI + 0x00000008U)` | TLI synchronous pulse size register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L47) |
| `TLI_BPSZ` | `REG32(TLI + 0x0000000CU)` | TLI back-porch size register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L48) |
| `TLI_ASZ` | `REG32(TLI + 0x00000010U)` | TLI active size register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L49) |
| `TLI_TSZ` | `REG32(TLI + 0x00000014U)` | TLI total size register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L50) |
| `TLI_CTL` | `REG32(TLI + 0x00000018U)` | TLI control register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L51) |
| `TLI_RL` | `REG32(TLI + 0x00000024U)` | TLI reload Layer register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L52) |
| `TLI_BGC` | `REG32(TLI + 0x0000002CU)` | TLI background color register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L53) |
| `TLI_INTEN` | `REG32(TLI + 0x00000034U)` | TLI interrupt enable register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L54) |
| `TLI_INTF` | `REG32(TLI + 0x00000038U)` | TLI interrupt flag register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L55) |
| `TLI_INTC` | `REG32(TLI + 0x0000003CU)` | TLI interrupt flag clear register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L56) |
| `TLI_LM` | `REG32(TLI + 0x00000040U)` | TLI line mark register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L57) |
| `TLI_CPPOS` | `REG32(TLI + 0x00000044U)` | TLI current pixel position register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L58) |
| `TLI_STAT` | `REG32(TLI + 0x00000048U)` | TLI status register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L59) |
| `TLI_LXCTL(layerx)` | `REG32((layerx) + 0x00000000U)` | TLI layer x control register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L60) |
| `TLI_LXHPOS(layerx)` | `REG32((layerx) + 0x00000004U)` | TLI layer x horizontal position parameters register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L61) |
| `TLI_LXVPOS(layerx)` | `REG32((layerx) + 0x00000008U)` | TLI layer x vertical position parameters register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L62) |
| `TLI_LXCKEY(layerx)` | `REG32((layerx) + 0x0000000CU)` | TLI layer x color key register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L63) |
| `TLI_LXPPF(layerx)` | `REG32((layerx) + 0x00000010U)` | TLI layer x packeted pixel format register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L64) |
| `TLI_LXSA(layerx)` | `REG32((layerx) + 0x00000014U)` | TLI layer x specified alpha register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L65) |
| `TLI_LXDC(layerx)` | `REG32((layerx) + 0x00000018U)` | TLI layer x default color register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L66) |
| `TLI_LXBLEND(layerx)` | `REG32((layerx) + 0x0000001CU)` | TLI layer x blending register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L67) |
| `TLI_LXFBADDR(layerx)` | `REG32((layerx) + 0x00000028U)` | TLI layer x frame base address register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L68) |
| `TLI_LXFLLEN(layerx)` | `REG32((layerx) + 0x0000002CU)` | TLI layer x frame line length register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L69) |
| `TLI_LXFTLN(layerx)` | `REG32((layerx) + 0x00000030U)` | TLI layer x frame total line number register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L70) |
| `TLI_LXLUT(layerx)` | `REG32((layerx) + 0x00000040U)` | TLI layer x look up table register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L71) |
| `TLI_SPSZ_VPSZ` | `BITS(0,11)` | size of the vertical synchronous pulse | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L75) |
| `TLI_SPSZ_HPSZ` | `BITS(16,27)` | size of the horizontal synchronous pulse | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L76) |
| `TLI_BPSZ_VBPSZ` | `BITS(0,11)` | size of the vertical back porch plus synchronous pulse | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L79) |
| `TLI_BPSZ_HBPSZ` | `BITS(16,27)` | size of the horizontal back porch plus synchronous pulse | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L80) |
| `TLI_ASZ_VASZ` | `BITS(0,11)` | size of the vertical active area width plus back porch and synchronous pulse | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L83) |
| `TLI_ASZ_HASZ` | `BITS(16,27)` | size of the horizontal active area width plus back porch and synchronous pulse | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L84) |
| `TLI_TSZ_VTSZ` | `BITS(0,11)` | vertical total size of the display, including active area, back porch, synchronous pulse and front porch | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L87) |
| `TLI_TSZ_HTSZ` | `BITS(16,27)` | horizontal total size of the display, including active area, back porch, synchronous pulse and front porch | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L88) |
| `TLI_CTL_TLIEN` | `BIT(0)` | TLI enable bit | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L91) |
| `TLI_CTL_BDB` | `BITS(4,6)` | blue channel dither bits number | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L92) |
| `TLI_CTL_GDB` | `BITS(8,10)` | green channel dither bits number | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L93) |
| `TLI_CTL_RDB` | `BITS(12,14)` | red channel dither bits number | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L94) |
| `TLI_CTL_DFEN` | `BIT(16)` | dither function enable | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L95) |
| `TLI_CTL_CLKPS` | `BIT(28)` | pixel clock polarity selection | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L96) |
| `TLI_CTL_DEPS` | `BIT(29)` | data enable polarity selection | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L97) |
| `TLI_CTL_VPPS` | `BIT(30)` | vertical pulse polarity selection | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L98) |
| `TLI_CTL_HPPS` | `BIT(31)` | horizontal pulse polarity selection | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L99) |
| `TLI_RL_RQR` | `BIT(0)` | request reload | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L102) |
| `TLI_RL_FBR` | `BIT(1)` | frame blank reload | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L103) |
| `TLI_BGC_BVB` | `BITS(0,7)` | background value blue | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L106) |
| `TLI_BGC_BVG` | `BITS(8,15)` | background value green | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L107) |
| `TLI_BGC_BVR` | `BITS(16,23)` | background value red | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L108) |
| `TLI_INTEN_LMIE` | `BIT(0)` | line mark interrupt enable | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L111) |
| `TLI_INTEN_FEIE` | `BIT(1)` | FIFO error interrupt enable | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L112) |
| `TLI_INTEN_TEIE` | `BIT(2)` | transaction error interrupt enable | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L113) |
| `TLI_INTEN_LCRIE` | `BIT(3)` | layer configuration reloaded interrupt enable | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L114) |
| `TLI_INTF_LMF` | `BIT(0)` | line mark flag | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L117) |
| `TLI_INTF_FEF` | `BIT(1)` | FIFO error flag | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L118) |
| `TLI_INTF_TEF` | `BIT(2)` | transaction error flag | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L119) |
| `TLI_INTF_LCRF` | `BIT(3)` | layer configuration reloaded flag | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L120) |
| `TLI_INTC_LMC` | `BIT(0)` | line mark flag clear | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L123) |
| `TLI_INTC_FEC` | `BIT(1)` | FIFO error flag clear | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L124) |
| `TLI_INTC_TEC` | `BIT(2)` | transaction error flag clear | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L125) |
| `TLI_INTC_LCRC` | `BIT(3)` | layer configuration reloaded flag clear | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L126) |
| `TLI_LM_LM` | `BITS(0,10)` | line mark value | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L129) |
| `TLI_CPPOS_VPOS` | `BITS(0,15)` | vertical position | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L132) |
| `TLI_CPPOS_HPOS` | `BITS(16,31)` | horizontal position | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L133) |
| `TLI_STAT_VDE` | `BIT(0)` | current VDE status | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L136) |
| `TLI_STAT_HDE` | `BIT(1)` | current HDE status | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L137) |
| `TLI_STAT_VS` | `BIT(2)` | current VS status of the TLI | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L138) |
| `TLI_STAT_HS` | `BIT(3)` | current HS status of the TLI | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L139) |
| `TLI_LXCTL_LEN` | `BIT(0)` | layer enable | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L142) |
| `TLI_LXCTL_CKEYEN` | `BIT(1)` | color keying enable | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L143) |
| `TLI_LXCTL_LUTEN` | `BIT(4)` | LUT enable | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L144) |
| `TLI_LXHPOS_WLP` | `BITS(0,11)` | window left position | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L147) |
| `TLI_LXHPOS_WRP` | `BITS(16,27)` | window right position | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L148) |
| `TLI_LXVPOS_WTP` | `BITS(0,11)` | window top position | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L151) |
| `TLI_LXVPOS_WBP` | `BITS(16,27)` | window bottom position | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L152) |
| `TLI_LXCKEY_CKEYB` | `BITS(0,7)` | color key blue | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L155) |
| `TLI_LXCKEY_CKEYG` | `BITS(8,15)` | color key green | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L156) |
| `TLI_LXCKEY_CKEYR` | `BITS(16,23)` | color key red | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L157) |
| `TLI_LXPPF_PPF` | `BITS(0,2)` | packed pixel format | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L160) |
| `TLI_LXSA_SA` | `BITS(0,7)` | specified alpha | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L163) |
| `TLI_LXDC_DCB` | `BITS(0,7)` | the default color blue | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L166) |
| `TLI_LXDC_DCG` | `BITS(8,15)` | the default color green | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L167) |
| `TLI_LXDC_DCR` | `BITS(16,23)` | the default color red | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L168) |
| `TLI_LXDC_DCA` | `BITS(24,31)` | the default color alpha | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L169) |
| `TLI_LXBLEND_ACF2` | `BITS(0,2)` | alpha calculation factor 2 of blending method | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L172) |
| `TLI_LXBLEND_ACF1` | `BITS(8,10)` | alpha calculation factor 1 of blending method | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L173) |
| `TLI_LXFBADDR_FBADD` | `BITS(0,31)` | frame buffer base address | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L176) |
| `TLI_LXFLLEN_FLL` | `BITS(0,13)` | frame line length | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L179) |
| `TLI_LXFLLEN_STDOFF` | `BITS(16,29)` | frame buffer stride offset | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L180) |
| `TLI_LXFTLN_FTLN` | `BITS(0,10)` | frame total line number | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L183) |
| `TLI_LXLUT_TB` | `BITS(0,7)` | blue channel of a LUT entry | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L186) |
| `TLI_LXLUT_TG` | `BITS(8,15)` | green channel of a LUT entry | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L187) |
| `TLI_LXLUT_TR` | `BITS(16,23)` | red channel of a LUT entry | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L188) |
| `TLI_LXLUT_TADD` | `BITS(24,31)` | look up table write address | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L189) |
| `TLI_FLAG_VDE` | `TLI_STAT_VDE` | current VDE status | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L256) |
| `TLI_FLAG_HDE` | `TLI_STAT_HDE` | current HDE status | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L257) |
| `TLI_FLAG_VS` | `TLI_STAT_VS` | current VS status of the TLI | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L258) |
| `TLI_FLAG_HS` | `TLI_STAT_HS` | current HS status of the TLI | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L259) |
| `TLI_FLAG_LM` | `BIT(0) \| BIT(31)` | line mark interrupt flag | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L260) |
| `TLI_FLAG_FE` | `BIT(1) \| BIT(31)` | FIFO error interrupt flag | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L261) |
| `TLI_FLAG_TE` | `BIT(2) \| BIT(31)` | transaction error interrupt flag | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L262) |
| `TLI_FLAG_LCR` | `BIT(3) \| BIT(31)` | layer configuration reloaded interrupt flag | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L263) |
| `TLI_INT_LM` | `BIT(0)` | line mark interrupt | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L266) |
| `TLI_INT_FE` | `BIT(1)` | FIFO error interrupt | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L267) |
| `TLI_INT_TE` | `BIT(2)` | transaction error interrupt | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L268) |
| `TLI_INT_LCR` | `BIT(3)` | layer configuration reloaded interrupt | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L269) |
| `TLI_INT_FLAG_LM` | `BIT(0)` | line mark interrupt flag | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L272) |
| `TLI_INT_FLAG_FE` | `BIT(1)` | FIFO error interrupt flag | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L273) |
| `TLI_INT_FLAG_TE` | `BIT(2)` | transaction error interrupt flag | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L274) |
| `TLI_INT_FLAG_LCR` | `BIT(3)` | layer configuration reloaded interrupt flag | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L275) |
| `TLI_FRAME_BLANK_RELOAD_EN` | `((uint8_t)0x00U)` | the layer configuration will be reloaded at frame blank | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L278) |
| `TLI_REQUEST_RELOAD_EN` | `((uint8_t)0x01U)` | the layer configuration will be reloaded after this bit sets | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L279) |
| `TLI_DITHER_DISABLE` | `((uint8_t)0x00U)` | dither function disable | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L282) |
| `TLI_DITHER_ENABLE` | `((uint8_t)0x01U)` | dither function enable | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L283) |
| `TLI_HSYN_ACTIVE_LOW` | `((uint32_t)0x00000000U)` | horizontal synchronous pulse active low | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L286) |
| `TLI_HSYN_ACTIVE_HIGH` | `TLI_CTL_HPPS` | horizontal synchronous pulse active high | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L287) |
| `TLI_VSYN_ACTIVE_LOW` | `((uint32_t)0x00000000U)` | vertical synchronous pulse active low | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L290) |
| `TLI_VSYN_ACTIVE_HIGH` | `TLI_CTL_VPPS` | vertical synchronous pulse active high | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L291) |
| `TLI_PIXEL_CLOCK_TLI` | `((uint32_t)0x00000000U)` | pixel clock is TLI clock | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L294) |
| `TLI_PIXEL_CLOCK_INVERTEDTLI` | `TLI_CTL_CLKPS` | pixel clock is inverted TLI clock | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L295) |
| `TLI_DE_ACTIVE_LOW` | `((uint32_t)0x00000000U)` | data enable active low | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L298) |
| `TLI_DE_ACTIVE_HIGH` | `TLI_CTL_DEPS` | data enable active high | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L299) |
| `LXBLEND_ACF1(regval)` | `(BITS(8,10) & ((uint32_t)(regval) << 8U))` | — | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L302) |
| `LAYER_ACF1_SA` | `LXBLEND_ACF1(4)` | normalization specified alpha | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L303) |
| `LAYER_ACF1_PASA` | `LXBLEND_ACF1(6)` | normalization pixel alpha * normalization specified alpha | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L304) |
| `LXBLEND_ACF2(regval)` | `(BITS(0,2) & ((uint32_t)(regval)))` | — | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L307) |
| `LAYER_ACF2_SA` | `LXBLEND_ACF2(5)` | normalization specified alpha | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L308) |
| `LAYER_ACF2_PASA` | `LXBLEND_ACF2(7)` | normalization pixel alpha * normalization specified alpha | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_tli.h#L309) |

## 类型定义

共 4 个 typedef 声明。

### 193 行

```c
typedef struct
{   
    uint16_t synpsz_vpsz;                                                   /*!< size of the vertical synchronous pulse */
    uint16_t synpsz_hpsz;                                                   /*!< size of the horizontal synchronous pulse */
    uint16_t backpsz_vbpsz;                                                 /*!< size of the vertical back porch plus synchronous pulse */
    uint16_t backpsz_hbpsz;                                                 /*!< size of the horizontal back porch plus synchronous pulse */
    uint32_t activesz_vasz;                                                 /*!< size of the vertical active area width plus back porch and synchronous pulse */
    uint32_t activesz_hasz;                                                 /*!< size of the horizontal active area width plus back porch and synchronous pulse */
    uint32_t totalsz_vtsz;                                                  /*!< vertical total size of the display */
    uint32_t totalsz_htsz;                                                  /*!< horizontal total size of the display */
    uint32_t backcolor_red;                                                 /*!< background value red */
    uint32_t backcolor_green;                                               /*!< background value green */
    uint32_t backcolor_blue;                                                /*!< background value blue */
    uint32_t signalpolarity_hs;                                             /*!< horizontal pulse polarity selection */
    uint32_t signalpolarity_vs;                                             /*!< vertical pulse polarity selection */
    uint32_t signalpolarity_de;                                             /*!< data enable polarity selection */
    uint32_t signalpolarity_pixelck;                                        /*!< pixel clock polarity selection */
}tli_parameter_struct;
```

### 213 行

```c
typedef struct
{
    uint16_t layer_window_rightpos;                                         /*!< window right position */
    uint16_t layer_window_leftpos;                                          /*!< window left position */
    uint16_t layer_window_bottompos;                                        /*!< window bottom position */
    uint16_t layer_window_toppos;                                           /*!< window top position */
    uint32_t layer_ppf;                                                     /*!< packeted pixel format */
    uint8_t  layer_sa;                                                      /*!< specified alpha */
    uint8_t  layer_default_alpha;                                           /*!< the default color alpha */
    uint8_t  layer_default_red;                                             /*!< the default color red */
    uint8_t  layer_default_green;                                           /*!< the default color green */
    uint8_t  layer_default_blue;                                            /*!< the default color blue */
    uint32_t layer_acf1;                                                    /*!< alpha calculation factor 1 of blending method */
    uint32_t layer_acf2;                                                    /*!< alpha calculation factor 2 of blending method */
    uint32_t layer_frame_bufaddr;                                           /*!< frame buffer base address */
    uint16_t layer_frame_buf_stride_offset;                                 /*!< frame buffer stride offset */
    uint16_t layer_frame_line_length;                                       /*!< frame line length */
    uint16_t layer_frame_total_line_number;                                 /*!< frame total line number */
}tli_layer_parameter_struct;
```

### 234 行

```c
typedef struct
{
    uint32_t layer_table_addr;                                              /*!< look up table write address */
    uint8_t layer_lut_channel_red;                                          /*!< red channel of a LUT entry */
    uint8_t layer_lut_channel_green;                                        /*!< green channel of a LUT entry */
    uint8_t layer_lut_channel_blue;                                         /*!< blue channel of a LUT entry */
}tli_layer_lut_parameter_struct;
```

### 243 行

```c
typedef enum 
{
     LAYER_PPF_ARGB8888 = 0U,                                               /*!< layerx pixel format ARGB8888 */
     LAYER_PPF_RGB888,                                                      /*!< layerx pixel format RGB888 */
     LAYER_PPF_RGB565,                                                      /*!< layerx pixel format RGB565 */
     LAYER_PPF_ARGB1555,                                                    /*!< layerx pixel format ARGB1555 */
     LAYER_PPF_ARGB4444,                                                    /*!< layerx pixel format ARGB4444 */
     LAYER_PPF_L8,                                                          /*!< layerx pixel format L8 */
     LAYER_PPF_AL44,                                                        /*!< layerx pixel format AL44 */
     LAYER_PPF_AL88                                                         /*!< layerx pixel format AL88 */
}tli_layer_ppf_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
