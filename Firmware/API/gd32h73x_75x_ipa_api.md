# GD32H73X 75X IPA API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_ipa.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h)。
- 实现文件：[gd32h73x_75x_ipa.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c)。

## 函数 API

提取到 37 个顶层函数声明/内联函数。

### `ipa_deinit`

```c
void ipa_deinit(void);
```

**说明：** deinitialize IPA registers (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:406](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L406)；[gd32h73x_75x_ipa.c:67](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L67)。

### `ipa_transfer_enable`

```c
void ipa_transfer_enable(void);
```

**说明：** enable IPA transfer (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:408](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L408)；[gd32h73x_75x_ipa.c:79](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L79)。

### `ipa_transfer_hangup_enable`

```c
void ipa_transfer_hangup_enable(void);
```

**说明：** enable IPA transfer hang up (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:410](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L410)；[gd32h73x_75x_ipa.c:90](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L90)。

### `ipa_transfer_hangup_disable`

```c
void ipa_transfer_hangup_disable(void);
```

**说明：** disable IPA transfer hang up (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:412](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L412)；[gd32h73x_75x_ipa.c:101](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L101)。

### `ipa_transfer_stop_enable`

```c
void ipa_transfer_stop_enable(void);
```

**说明：** enable IPA transfer stop (API_ID(0x0005U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:414](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L414)；[gd32h73x_75x_ipa.c:112](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L112)。

### `ipa_transfer_stop_disable`

```c
void ipa_transfer_stop_disable(void);
```

**说明：** disable IPA transfer stop (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:416](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L416)；[gd32h73x_75x_ipa.c:123](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L123)。

### `ipa_foreground_lut_loading_enable`

```c
void ipa_foreground_lut_loading_enable(void);
```

**说明：** enable IPA foreground LUT loading (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:418](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L418)；[gd32h73x_75x_ipa.c:134](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L134)。

### `ipa_background_lut_loading_enable`

```c
void ipa_background_lut_loading_enable(void);
```

**说明：** enable IPA background LUT loading (API_ID(0x0008U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:420](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L420)；[gd32h73x_75x_ipa.c:145](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L145)。

### `ipa_pixel_format_convert_mode_set`

```c
void ipa_pixel_format_convert_mode_set(uint32_t pfcm);
```

**说明：** set pixel format convert mode, the function is invalid when the IPA transfer is enabled (API_ID(0x0009U))
**参数：**
- `pfcm` \\[in\\]: pixel format convert mode only one parameter can be selected which is shown as below:
  - 取值/补充：IPA_FGTODE: foreground memory to destination memory without pixel format convert
  - 取值/补充：IPA_FGTODE_PF_CONVERT: foreground memory to destination memory with pixel format convert
  - 取值/补充：IPA_FGBGTODE: blending foreground and background memory to destination memory
  - 取值/补充：IPA_FILL_UP_DE: fill up destination memory with specific color
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:422](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L422)；[gd32h73x_75x_ipa.c:161](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L161)。

### `ipa_foreground_interlace_mode_enable`

```c
void ipa_foreground_interlace_mode_enable(void);
```

**说明：** enable foreground interlace mode (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:424](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L424)；[gd32h73x_75x_ipa.c:173](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L173)。

### `ipa_foreground_interlace_mode_disable`

```c
void ipa_foreground_interlace_mode_disable(void);
```

**说明：** disable foreground interlace mode (API_ID(0x000BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:426](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L426)；[gd32h73x_75x_ipa.c:184](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L184)。

### `ipa_foreground_struct_para_init`

```c
void ipa_foreground_struct_para_init(ipa_foreground_parameter_struct *foreground_struct);
```

**说明：** initialize the structure of IPA foreground parameter struct with the default values, it is (API_ID(0x000CU))
  suggested that call this function after an ipa_foreground_parameter_struct structure is defined
**参数：**
- `foreground_struct` \\[out\\]: the data needed to initialize foreground
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:431](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L431)；[gd32h73x_75x_ipa.c:196](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L196)。

### `ipa_foreground_init`

```c
void ipa_foreground_init(ipa_foreground_parameter_struct *foreground_struct);
```

**说明：** initialize foreground parameters (API_ID(0x000DU))
**参数：**
- `foreground_struct` \\[in\\]: the data needed to initialize foreground foreground_memaddr: foreground memory base
  address foreground_lineoff: foreground line offset foreground_prealpha: foreground pre-defined alpha value
  foreground_alpha_algorithm: IPA_FG_ALPHA_MODE_0,IPA_FG_ALPHA_MODE_1,IPA_FG_ALPHA_MODE_2 foreground_pf: foreground
  pixel format(FOREGROUND_PPF_ARGB8888, FOREGROUND_PPF_RGB888, FOREGROUND_PPF_RGB565, FOREGROUND_PPF_ARGB1555,
  FOREGROUND_PPF_ARGB4444, FOREGROUND_PPF_L8, FOREGROUND_PPF_AL44, FOREGROUND_PPF_AL88, FOREGROUND_PPF_L4,
  FOREGROUND_PPF_A8, FOREGROUND_PPF_A4, FOREGROUND_PPF_YUV444_1P, FOREGROUND_PPF_UYVY422_1P, FOREGROUND_PPF_VYUY422_1P,
  FOREGROUND_PPF_YUV420_2P, FOREGROUND_PPF_YVU420_2P) foreground_prered: foreground pre-defined red value
  foreground_pregreen: foreground pre-defined green value foreground_preblue: foreground pre-defined blue value
  foreground_interlace_mode: ENABLE, DISABLE foreground_efuv_memaddr: foreground even frame / UV memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:433](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L433)；[gd32h73x_75x_ipa.c:238](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L238)。

### `ipa_background_struct_para_init`

```c
void ipa_background_struct_para_init(ipa_background_parameter_struct *background_struct);
```

**说明：** initialize the structure of IPA background parameter struct with the default values, it is (API_ID(0x000EU))
  suggested that call this function after an ipa_background_parameter_struct structure is defined
**参数：**
- `background_struct` \\[out\\]: the data needed to initialize background
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:436](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L436)；[gd32h73x_75x_ipa.c:286](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L286)。

### `ipa_background_init`

```c
void ipa_background_init(ipa_background_parameter_struct *background_struct);
```

**说明：** initialize background parameters (API_ID(0x000FU))
**参数：**
- `background_struct` \\[in\\]: the data needed to initialize background background_memaddr: background memory base
  address background_lineoff: background line offset background_prealpha: background pre-defined alpha value
  background_alpha_algorithm: IPA_BG_ALPHA_MODE_0, IPA_FG_ALPHA_MODE_1, IPA_FG_ALPHA_MODE_2 background_pf: background
  pixel format(BACKGROUND_PPF_ARGB8888, BACKGROUND_PPF_RGB888, BACKGROUND_PPF_RGB565, BACKGROUND_PPF_ARGB1555,
  BACKGROUND_PPF_ARGB4444, BACKGROUND_PPF_L8, BACKGROUND_PPF_AL44, BACKGROUND_PPF_AL88, BACKGROUND_PPF_L4,
  BACKGROUND_PPF_A8, BACKGROUND_PPF_A4) background_prered: background pre-defined red value background_pregreen:
  background pre-defined green value background_preblue: background pre-defined blue value
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:438](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L438)；[gd32h73x_75x_ipa.c:322](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L322)。

### `ipa_destination_struct_para_init`

```c
void ipa_destination_struct_para_init(ipa_destination_parameter_struct *destination_struct);
```

**说明：** initialize the structure of IPA destination parameter struct with the default values, it is (API_ID(0x0010U))
  suggested that call this function after an ipa_destination_parameter_struct structure is defined
**参数：**
- `destination_struct` \\[out\\]: the data needed to initialize destination parameter
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:441](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L441)；[gd32h73x_75x_ipa.c:365](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L365)。

### `ipa_destination_init`

```c
void ipa_destination_init(ipa_destination_parameter_struct *destination_struct);
```

**说明：** initialize destination parameters (API_ID(0x0011U))
**参数：**
- `destination_struct` \\[in\\]: the data needed to initialize destination parameters destination_pf: IPA_DPF_ARGB8888,
  IPA_DPF_RGB888, IPA_DPF_RGB565, IPA_DPF_ARGB1555, IPA_DPF_ARGB4444, refer to ipa_dpf_enum destination_lineoff:
  destination line offset destination_prealpha: destination pre-defined alpha value destination_prered: destination
  pre-defined red value destination_pregreen: destination pre-defined green value destination_preblue: destination
  pre-defined blue value destination_memaddr: destination memory base address image_width: width of the image to be
  processed image_height: height of the image to be processed image_rotate: DESTINATION_ROTATE_0, DESTINATION_ROTATE_90,
  DESTINATION_ROTATE_180, DESTINATION_ROTATE_270 image_hor_decimation: DESTINATION_HORDECIMATE_DISABLE,
  DESTINATION_HORDECIMATE_2, DESTINATION_HORDECIMATE_4, DESTINATION_HORDECIMATE_8 image_ver_decimation:
  DESTINATION_VERDECIMATE_DISABLE, DESTINATION_VERDECIMATE_2, DESTINATION_VERDECIMATE_4, DESTINATION_VERDECIMATE_8
  image_bilinear_xscale: x scaling factor image_bilinear_yscale: y scaling factor image_scaling_width: width of the
  image after scaling image_scaling_height: height of the image after scaling
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:443](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L443)；[gd32h73x_75x_ipa.c:419](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L419)。

### `ipa_foreground_lut_init`

```c
void ipa_foreground_lut_init(uint8_t fg_lut_num, uint8_t fg_lut_pf, uint32_t fg_lut_addr);
```

**说明：** initialize IPA foreground LUT parameters (API_ID(0x0012U))
**参数：**
- `fg_lut_num` \\[in\\]: foreground LUT number of pixel
- `fg_lut_pf` \\[in\\]: foreground LUT pixel format(IPA_LUT_PF_ARGB8888, IPA_LUT_PF_RGB888)
- `fg_lut_addr` \\[in\\]: foreground LUT memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:445](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L445)；[gd32h73x_75x_ipa.c:508](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L508)。

### `ipa_background_lut_init`

```c
void ipa_background_lut_init(uint8_t bg_lut_num, uint8_t bg_lut_pf, uint32_t bg_lut_addr);
```

**说明：** initialize IPA background LUT parameters (API_ID(0x0013U))
**参数：**
- `bg_lut_num` \\[in\\]: background LUT number of pixel
- `bg_lut_pf` \\[in\\]: background LUT pixel format(IPA_LUT_PF_ARGB8888, IPA_LUT_PF_RGB888)
- `bg_lut_addr` \\[in\\]: background LUT memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:447](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L447)；[gd32h73x_75x_ipa.c:543](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L543)。

### `ipa_foreground_memaddr_config`

```c
void ipa_foreground_memaddr_config(uint32_t address);
```

**说明：** configure foreground memory base address (API_ID(0x0021U))
**参数：**
- `address` \\[in\\]: memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:449](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L449)；[gd32h73x_75x_ipa.c:576](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L576)。

### `ipa_background_memaddr_config`

```c
void ipa_background_memaddr_config(uint32_t address);
```

**说明：** configure background memory base address (API_ID(0x0022U))
**参数：**
- `address` \\[in\\]: memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:451](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L451)；[gd32h73x_75x_ipa.c:587](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L587)。

### `ipa_destination_memaddr_config`

```c
void ipa_destination_memaddr_config(uint32_t address);
```

**说明：** configure destination memory base address (API_ID(0x0023U))
**参数：**
- `address` \\[in\\]: memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:453](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L453)；[gd32h73x_75x_ipa.c:598](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L598)。

### `ipa_foreground_lut_memaddr_config`

```c
void ipa_foreground_lut_memaddr_config(uint32_t address);
```

**说明：** configure foreground LUT memory base address (API_ID(0x0024U))
**参数：**
- `address` \\[in\\]: memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:455](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L455)；[gd32h73x_75x_ipa.c:609](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L609)。

### `ipa_background_lut_memaddr_config`

```c
void ipa_background_lut_memaddr_config(uint32_t address);
```

**说明：** configure background LUT memory base address (API_ID(0x0025U))
**参数：**
- `address` \\[in\\]: memory base address
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:457](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L457)；[gd32h73x_75x_ipa.c:620](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L620)。

### `ipa_line_mark_config`

```c
void ipa_line_mark_config(uint16_t line_num);
```

**说明：** configure IPA line mark (API_ID(0x0014U))
**参数：**
- `line_num` \\[in\\]: line number
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:461](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L461)；[gd32h73x_75x_ipa.c:631](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L631)。

### `ipa_inter_timer_config`

```c
void ipa_inter_timer_config(uint8_t timer_cfg);
```

**说明：** inter-timer enable or disable (API_ID(0x0015U))
**参数：**
- `timer_cfg` \\[in\\]: IPA_INTER_TIMER_ENABLE,IPA_INTER_TIMER_DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:463](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L463)；[gd32h73x_75x_ipa.c:642](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L642)。

### `ipa_interval_clock_num_config`

```c
void ipa_interval_clock_num_config(uint8_t clk_num);
```

**说明：** configure the number of clock cycles interval (API_ID(0x0016U))
**参数：**
- `clk_num` \\[in\\]: the number of clock cycles
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:465](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L465)；[gd32h73x_75x_ipa.c:661](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L661)。

### `ipa_color_conversion_struct_para_init`

```c
void ipa_color_conversion_struct_para_init(ipa_conversion_parameter_struct *conversion_struct, ipa_colorspace_enum colorspace);
```

**说明：** configure the color space conversion parameter (API_ID(0x0017U))
**参数：**
- `colorspace` \\[in\\]: the color space IPA_COLORSPACE_YUV: using default YUV parameter to initialization struct
  IPA_COLORSPACE_YCBCR: using default YCbCr parameter to initialization struct
- `conversion_struct` \\[out\\]: the data needed to configure color conversion parameters
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:468](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L468)；[gd32h73x_75x_ipa.c:676](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L676)。

### `ipa_color_conversion_config`

```c
void ipa_color_conversion_config(ipa_conversion_parameter_struct *conversion_struct);
```

**说明：** configure the color space conversion parameter (API_ID(0x0018U))
**参数：**
- `conversion_struct` \\[in\\]: the data needed to configure color conversion parameters color_space:
  IPA_COLORSPACE_YUV, IPA_COLORSPACE_YCBCR y_offset: offset implicit in the Y data uv_offset: offset implicit in the UV
  data coef_c0: Y multiplier coefficient coef_c1: V/Cr red multiplier coefficient coef_c2: V/Cr green multiplier
  coefficient coef_c3: U/Cb green multiplier coefficient coef_c4: U/Cb blue multiplier coefficient
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:470](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L470)；[gd32h73x_75x_ipa.c:724](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L724)。

### `ipa_foreground_scaling_config`

```c
void ipa_foreground_scaling_config(uint32_t horizontal_decimation, uint32_t vertical_decimation, uint32_t image_scaling_width, uint32_t image_scaling_height);
```

**说明：** configure IPA foreground scaling, including horizontal/vertical pre-decimation factors and X/Y scaling factors (API_ID(0x0019U))
**参数：**
- `horizontal_decimation` \\[in\\]: horizontal scaling value only one parameter can be selected which is shown as below:
  - 取值/补充：DESTINATION_HORDECIMATE_DISABLE: disable horizontal decimate
  - 取值/补充：DESTINATION_HORDECIMATE_2: horizontal decimated by 2
  - 取值/补充：DESTINATION_HORDECIMATE_4: horizontal decimated by 4
  - 取值/补充：DESTINATION_HORDECIMATE_8: horizontal decimated by 8
- `vertical_decimation` \\[in\\]: vertical scaling value only one parameter can be selected which is shown as below:
  - 取值/补充：DESTINATION_VERDECIMATE_DISABLE: disable vertical decimate
  - 取值/补充：DESTINATION_VERDECIMATE_2: vertical decimated by 2
  - 取值/补充：DESTINATION_VERDECIMATE_4: vertical decimated by 4
  - 取值/补充：DESTINATION_VERDECIMATE_8: vertical decimated by 8
- `image_scaling_width` \\[in\\]: image scaling factor of width
- `image_scaling_height` \\[in\\]: image scaling factor of height
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:472](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L472)；[gd32h73x_75x_ipa.c:786](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L786)。

### `ipa_destination_scaling_config`

```c
void ipa_destination_scaling_config(uint32_t dest_scaling_width, uint32_t dest_scaling_height);
```

**说明：** configure IPA destination scaling, including width/height of image to be processed (API_ID(0x001AU))
**参数：**
- `dest_scaling_width` \\[in\\]: width of destination image after scaling
- `dest_scaling_height` \\[in\\]: height of destination image after scaling
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:475](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L475)；[gd32h73x_75x_ipa.c:805](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L805)。

### `ipa_flag_get`

```c
FlagStatus ipa_flag_get(uint32_t flag);
```

**说明：** get IPA flag status in IPA_INTF register (API_ID(0x001BU))
**参数：**
- `flag` \\[in\\]: IPA flags one or more parameters can be selected which are shown as below:
  - 取值/补充：IPA_FLAG_TAE: transfer access error interrupt flag
  - 取值/补充：IPA_FLAG_FTF: full transfer finish interrupt flag
  - 取值/补充：IPA_FLAG_TLM: transfer line mark interrupt flag
  - 取值/补充：IPA_FLAG_LAC: LUT access conflict interrupt flag
  - 取值/补充：IPA_FLAG_LLF: LUT loading finish interrupt flag
  - 取值/补充：IPA_FLAG_WCF: wrong configuration interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:479](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L479)；[gd32h73x_75x_ipa.c:825](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L825)。

### `ipa_flag_clear`

```c
void ipa_flag_clear(uint32_t flag);
```

**说明：** clear IPA flag in IPA_INTF register (API_ID(0x001CU))
**参数：**
- `flag` \\[in\\]: IPA flags one or more parameters can be selected which are shown as below:
  - 取值/补充：IPA_FLAG_TAE: transfer access error interrupt flag
  - 取值/补充：IPA_FLAG_FTF: full transfer finish interrupt flag
  - 取值/补充：IPA_FLAG_TLM: transfer line mark interrupt flag
  - 取值/补充：IPA_FLAG_LAC: LUT access conflict interrupt flag
  - 取值/补充：IPA_FLAG_LLF: LUT loading finish interrupt flag
  - 取值/补充：IPA_FLAG_WCF: wrong configuration interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:481](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L481)；[gd32h73x_75x_ipa.c:849](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L849)。

### `ipa_interrupt_enable`

```c
void ipa_interrupt_enable(uint32_t int_flag);
```

**说明：** enable IPA interrupt (API_ID(0x001DU))
**参数：**
- `int_flag` \\[in\\]: IPA interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：IPA_INT_TAE: transfer access error interrupt
  - 取值/补充：IPA_INT_FTF: full transfer finish interrupt
  - 取值/补充：IPA_INT_TLM: transfer line mark interrupt
  - 取值/补充：IPA_INT_LAC: LUT access conflict interrupt
  - 取值/补充：IPA_INT_LLF: LUT loading finish interrupt
  - 取值/补充：IPA_INT_WCF: wrong configuration interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:483](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L483)；[gd32h73x_75x_ipa.c:867](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L867)。

### `ipa_interrupt_disable`

```c
void ipa_interrupt_disable(uint32_t int_flag);
```

**说明：** disable IPA interrupt (API_ID(0x001EU))
**参数：**
- `int_flag` \\[in\\]: IPA interrupt flags one or more parameters can be selected which are shown as below:
  - 取值/补充：IPA_INT_TAE: transfer access error interrupt
  - 取值/补充：IPA_INT_FTF: full transfer finish interrupt
  - 取值/补充：IPA_INT_TLM: transfer line mark interrupt
  - 取值/补充：IPA_INT_LAC: LUT access conflict interrupt
  - 取值/补充：IPA_INT_LLF: LUT loading finish interrupt
  - 取值/补充：IPA_INT_WCF: wrong configuration interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:485](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L485)；[gd32h73x_75x_ipa.c:885](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L885)。

### `ipa_interrupt_flag_get`

```c
FlagStatus ipa_interrupt_flag_get(uint32_t int_flag);
```

**说明：** get IPA interrupt flag (API_ID(0x001FU))
**参数：**
- `int_flag` \\[in\\]: IPA interrupt flag flags one or more parameters can be selected which are shown as below:
  - 取值/补充：IPA_INT_FLAG_TAE: transfer access error interrupt flag
  - 取值/补充：IPA_INT_FLAG_FTF: full transfer finish interrupt flag
  - 取值/补充：IPA_INT_FLAG_TLM: transfer line mark interrupt flag
  - 取值/补充：IPA_INT_FLAG_LAC: LUT access conflict interrupt flag
  - 取值/补充：IPA_INT_FLAG_LLF: LUT loading finish interrupt flag
  - 取值/补充：IPA_INT_FLAG_WCF: wrong configuration interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:487](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L487)；[gd32h73x_75x_ipa.c:903](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L903)。

### `ipa_interrupt_flag_clear`

```c
void ipa_interrupt_flag_clear(uint32_t int_flag);
```

**说明：** clear IPA interrupt flag (API_ID(0x0020U))
**参数：**
- `int_flag` \\[in\\]: IPA interrupt flag flags one or more parameters can be selected which are shown as below:
  - 取值/补充：IPA_INT_FLAG_TAE: transfer access error interrupt flag
  - 取值/补充：IPA_INT_FLAG_FTF: full transfer finish interrupt flag
  - 取值/补充：IPA_INT_FLAG_TLM: transfer line mark interrupt flag
  - 取值/补充：IPA_INT_FLAG_LAC: LUT access conflict interrupt flag
  - 取值/补充：IPA_INT_FLAG_LLF: LUT loading finish interrupt flag
  - 取值/补充：IPA_INT_FLAG_WCF: wrong configuration interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_ipa.h:489](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L489)；[gd32h73x_75x_ipa.c:927](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ipa.c#L927)。

## 宏、寄存器与常量

共 195 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `IPA` | `IPA_BASE` | IPA base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L43) |
| `IPA_CTL` | `REG32(IPA + 0x00000000U)` | IPA control register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L47) |
| `IPA_INTF` | `REG32(IPA + 0x00000004U)` | IPA interrupt flag register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L48) |
| `IPA_INTC` | `REG32(IPA + 0x00000008U)` | IPA interrupt flag clear register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L49) |
| `IPA_FMADDR` | `REG32(IPA + 0x0000000CU)` | IPA foreground memory base address register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L50) |
| `IPA_FLOFF` | `REG32(IPA + 0x00000010U)` | IPA foreground line offset register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L51) |
| `IPA_BMADDR` | `REG32(IPA + 0x00000014U)` | IPA background memory base address register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L52) |
| `IPA_BLOFF` | `REG32(IPA + 0x00000018U)` | IPA background line offset register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L53) |
| `IPA_FPCTL` | `REG32(IPA + 0x0000001CU)` | IPA foreground pixel control register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L54) |
| `IPA_FPV` | `REG32(IPA + 0x00000020U)` | IPA foreground pixel value register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L55) |
| `IPA_BPCTL` | `REG32(IPA + 0x00000024U)` | IPA background pixel control register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L56) |
| `IPA_BPV` | `REG32(IPA + 0x00000028U)` | IPA background pixel value register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L57) |
| `IPA_FLMADDR` | `REG32(IPA + 0x0000002CU)` | IPA foreground LUT memory base address register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L58) |
| `IPA_BLMADDR` | `REG32(IPA + 0x00000030U)` | IPA background LUT memory base address register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L59) |
| `IPA_DPCTL` | `REG32(IPA + 0x00000034U)` | IPA destination pixel control register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L60) |
| `IPA_DPV` | `REG32(IPA + 0x00000038U)` | IPA destination pixel value register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L61) |
| `IPA_DMADDR` | `REG32(IPA + 0x0000003CU)` | IPA destination memory base address register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L62) |
| `IPA_DLOFF` | `REG32(IPA + 0x00000040U)` | IPA destination line offset register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L63) |
| `IPA_IMS` | `REG32(IPA + 0x00000044U)` | IPA image size register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L64) |
| `IPA_LM` | `REG32(IPA + 0x00000048U)` | IPA line mark register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L65) |
| `IPA_ITCTL` | `REG32(IPA + 0x0000004CU)` | IPA inter-timer control register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L66) |
| `IPA_BSCTL` | `REG32(IPA + 0x00000050U)` | IPA bilinear scaling control register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L67) |
| `IPA_DIMS` | `REG32(IPA + 0x00000054U)` | IPA scaling image size register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L68) |
| `IPA_EF_UV_MADDR` | `REG32(IPA + 0x0000005CU)` | IPA foreground even frame/UV memory base address register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L69) |
| `IPA_CSCC_CFG0` | `REG32(IPA + 0x00000060U)` | IPA color space conversion coefficient 0 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L70) |
| `IPA_CSCC_CFG1` | `REG32(IPA + 0x00000064U)` | IPA color space conversion coefficient 1 | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L71) |
| `IPA_CSCC_CFG2` | `REG32(IPA + 0x00000068U)` | IPA color space conversion coefficient 2 | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L72) |
| `IPA_CTL_TEN` | `BIT(0)` | transfer enable | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L75) |
| `IPA_CTL_THU` | `BIT(1)` | transfer hang up | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L76) |
| `IPA_CTL_TST` | `BIT(2)` | transfer stop | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L77) |
| `IPA_CTL_TAEIE` | `BIT(8)` | enable bit for transfer access error interrupt | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L78) |
| `IPA_CTL_FTFIE` | `BIT(9)` | enable bit for full transfer finish interrupt | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L79) |
| `IPA_CTL_TLMIE` | `BIT(10)` | enable bit for transfer line mark interrupt | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L80) |
| `IPA_CTL_LACIE` | `BIT(11)` | enable bit for LUT access conflict interrupt | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L81) |
| `IPA_CTL_LLFIE` | `BIT(12)` | enable bit for LUT loading finish interrupt | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L82) |
| `IPA_CTL_WCFIE` | `BIT(13)` | enable bit for wrong configuration interrupt | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L83) |
| `IPA_CTL_PFCM` | `BITS(16,17)` | pixel format convert mode | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L84) |
| `IPA_INTF_TAEIF` | `BIT(0)` | transfer access error interrupt flag | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L87) |
| `IPA_INTF_FTFIF` | `BIT(1)` | full transfer finish interrupt flag | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L88) |
| `IPA_INTF_TLMIF` | `BIT(2)` | transfer line mark interrupt flag | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L89) |
| `IPA_INTF_LACIF` | `BIT(3)` | LUT access conflict interrupt flag | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L90) |
| `IPA_INTF_LLFIF` | `BIT(4)` | LUT loading finish interrupt flag | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L91) |
| `IPA_INTF_WCFIF` | `BIT(5)` | wrong configuration interrupt flag | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L92) |
| `IPA_INTC_TAEIFC` | `BIT(0)` | clear bit for transfer access error interrupt flag | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L95) |
| `IPA_INTC_FTFIFC` | `BIT(1)` | clear bit for full transfer finish interrupt flag | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L96) |
| `IPA_INTC_TLMIFC` | `BIT(2)` | clear bit for transfer line mark interrupt flag | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L97) |
| `IPA_INTC_LACIFC` | `BIT(3)` | clear bit for LUT access conflict interrupt flag | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L98) |
| `IPA_INTC_LLFIFC` | `BIT(4)` | clear bit for LUT loading finish interrupt flag | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L99) |
| `IPA_INTC_WCFIFC` | `BIT(5)` | clear bit for wrong configuration interrupt flag | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L100) |
| `IPA_FMADDR_FMADDR` | `BITS(0,31)` | foreground memory base address | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L103) |
| `IPA_FLOFF_FLOFF` | `BITS(0,13)` | foreground line offset | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L106) |
| `IPA_BMADDR_BMADDR` | `BITS(0,31)` | background memory base address | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L109) |
| `IPA_BLOFF_BLOFF` | `BITS(0,13)` | background line offset | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L112) |
| `IPA_FPCTL_FPF` | `BITS(0,3)` | foreground pixel format | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L115) |
| `IPA_FPCTL_FLPF` | `BIT(4)` | foreground LUT pixel format | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L116) |
| `IPA_FPCTL_FLLEN` | `BIT(5)` | foreground LUT loading enable | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L117) |
| `IPA_FPCTL_FCNP` | `BITS(8,15)` | foreground LUT number of pixel | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L118) |
| `IPA_FPCTL_FAVCA` | `BITS(16,17)` | foreground alpha value calculation algorithm | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L119) |
| `IPA_FPCTL_FIIMEN` | `BIT(23)` | foreground input interlace mode enable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L120) |
| `IPA_FPCTL_FPDAV` | `BITS(24,31)` | foreground pre-defined alpha value | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L121) |
| `IPA_FPV_FPDBV` | `BITS(0,7)` | foreground pre-defined red value | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L124) |
| `IPA_FPV_FPDGV` | `BITS(8,15)` | foreground pre-defined green value | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L125) |
| `IPA_FPV_FPDRV` | `BITS(16,23)` | foreground pre-defined red value | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L126) |
| `IPA_BPCTL_BPF` | `BITS(0,3)` | background pixel format | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L129) |
| `IPA_BPCTL_BLPF` | `BIT(4)` | background LUT pixel format | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L130) |
| `IPA_BPCTL_BLLEN` | `BIT(5)` | background LUT loading enable | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L131) |
| `IPA_BPCTL_BCNP` | `BITS(8,15)` | background LUT number of pixel | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L132) |
| `IPA_BPCTL_BAVCA` | `BITS(16,17)` | background alpha value calculation algorithm | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L133) |
| `IPA_BPCTL_BPDAV` | `BITS(24,31)` | background pre-defined alpha value | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L134) |
| `IPA_BPV_BPDBV` | `BITS(0,7)` | background pre-defined blue value | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L137) |
| `IPA_BPV_BPDGV` | `BITS(8,15)` | background pre-defined green value | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L138) |
| `IPA_BPV_BPDRV` | `BITS(16,23)` | background pre-defined red value | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L139) |
| `IPA_FLMADDR_FLMADDR` | `BITS(0,31)` | foreground LUT memory base address | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L142) |
| `IPA_BLMADDR_BLMADDR` | `BITS(0,31)` | background LUT memory base address | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L145) |
| `IPA_DPCTL_DPF` | `BITS(0,2)` | destination pixel control register | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L148) |
| `IPA_DPCTL_ROT` | `BITS(8,9)` | destination image rotation angle | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L149) |
| `IPA_DPCTL_HORDEC` | `BITS(16,17)` | destination horizontal pre decimation filter control | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L150) |
| `IPA_DPCTL_VERDEC` | `BITS(18,19)` | destination vertical pre decimation filter control | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L151) |
| `IPA_DPV_DPDBV_0` | `BITS(0,7)` | destination pre-defined blue value | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L155) |
| `IPA_DPV_DPDGV_0` | `BITS(8,15)` | destination pre-defined green value | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L156) |
| `IPA_DPV_DPDRV_0` | `BITS(16,23)` | destination pre-defined red value | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L157) |
| `IPA_DPV_DPDAV_0` | `BITS(24,31)` | destination pre-defined alpha value | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L158) |
| `IPA_DPV_DPDBV_1` | `BITS(0,7)` | destination pre-defined blue value | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L161) |
| `IPA_DPV_DPDGV_1` | `BITS(8,15)` | destination pre-defined green value | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L162) |
| `IPA_DPV_DPDRV_1` | `BITS(16,23)` | destination pre-defined red value | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L163) |
| `IPA_DPV_DPDBV_2` | `BITS(0,4)` | destination pre-defined blue value | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L166) |
| `IPA_DPV_DPDGV_2` | `BITS(5,10)` | destination pre-defined green value | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L167) |
| `IPA_DPV_DPDRV_2` | `BITS(11,15)` | destination pre-defined red value | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L168) |
| `IPA_DPV_DPDBV_3` | `BITS(0,4)` | destination pre-defined blue value | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L171) |
| `IPA_DPV_DPDGV_3` | `BITS(5,9)` | destination pre-defined green value | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L172) |
| `IPA_DPV_DPDRV_3` | `BITS(10,14)` | destination pre-defined red value | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L173) |
| `IPA_DPV_DPDAV_3` | `BIT(15)` | destination pre-defined alpha value | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L174) |
| `IPA_DPV_DPDBV_4` | `BITS(0,3)` | destination pre-defined blue value | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L177) |
| `IPA_DPV_DPDGV_4` | `BITS(4,7)` | destination pre-defined green value | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L178) |
| `IPA_DPV_DPDRV_4` | `BITS(8,11)` | destination pre-defined red value | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L179) |
| `IPA_DPV_DPDAV_4` | `BITS(12,15)` | destination pre-defined alpha value | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L180) |
| `IPA_DMADDR_DMADDR` | `BITS(0,31)` | destination memory base address | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L183) |
| `IPA_DLOFF_DLOFF` | `BITS(0,13)` | destination line offset | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L186) |
| `IPA_IMS_HEIGHT` | `BITS(0,15)` | height of the image to be processed | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L189) |
| `IPA_IMS_WIDTH` | `BITS(16,29)` | width of the image to be processed | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L190) |
| `IPA_LM_LM` | `BITS(0,15)` | line mark | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L193) |
| `IPA_ITCTL_ITEN` | `BIT(0)` | inter-timer enable | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L196) |
| `IPA_ITCTL_NCCI` | `BITS(8,15)` | number of clock cycles interval | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L197) |
| `IPA_BSCTL_XSCALE` | `BITS(0,13)` | foreground X scaling factor | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L200) |
| `IPA_BSCTL_YSCALE` | `BITS(16,29)` | foreground Y scaling factor | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L201) |
| `IPA_DIMS_DHEIGHT` | `BITS(0,15)` | destination height after scaling | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L204) |
| `IPA_DIMS_DWIDTH` | `BITS(16,29)` | destination width after scaling | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L205) |
| `IPA_EF_UV_MADDR_EFUVMADDR` | `BITS(0,31)` | foreground even frame/UV memory base address | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L208) |
| `IPA_CSCC_CFG0_YOFF` | `BITS(0,8)` | offset implicit in the Y data | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L211) |
| `IPA_CSCC_CFG0_UVOFF` | `BITS(9,17)` | offset implicit in the UV data | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L212) |
| `IPA_CSCC_CFG0_C0` | `BITS(18,28)` | Y multiplier coefficient | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L213) |
| `IPA_CSCC_CFG0_CONVMOD` | `BIT(31)` | color space convert mode | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L214) |
| `IPA_CSCC_CFG1_C4` | `BITS(0,10)` | blue U/Cb multiplier coefficient | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L217) |
| `IPA_CSCC_CFG1_C1` | `BITS(16,26)` | red V/Cr multiplier coefficient | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L218) |
| `IPA_CSCC_CFG2_C3` | `BITS(0,10)` | green U/Cb multiplier coefficient | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L221) |
| `IPA_CSCC_CFG2_C2` | `BITS(16,26)` | green V/Cr multiplier coefficient | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L222) |
| `IPA_LUT_PF_ARGB8888` | `((uint8_t)0x00U)` | LUT pixel format ARGB8888 | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L299) |
| `IPA_LUT_PF_RGB888` | `((uint8_t)0x01U)` | LUT pixel format RGB888 | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L300) |
| `IPA_INTER_TIMER_DISABLE` | `((uint8_t)0x00U)` | inter-timer disable | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L303) |
| `IPA_INTER_TIMER_ENABLE` | `((uint8_t)0x01U)` | inter-timer enable | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L304) |
| `CTL_PFCM(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L307) |
| `IPA_FGTODE` | `CTL_PFCM(0)` | foreground memory to destination memory without pixel format convert | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L308) |
| `IPA_FGTODE_PF_CONVERT` | `CTL_PFCM(1)` | foreground memory to destination memory with pixel format convert | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L309) |
| `IPA_FGBGTODE` | `CTL_PFCM(2)` | blending foreground and background memory to destination memory | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L310) |
| `IPA_FILL_UP_DE` | `CTL_PFCM(3)` | fill up destination memory with specific color | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L311) |
| `FPCTL_FAVCA(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L314) |
| `IPA_FG_ALPHA_MODE_0` | `FPCTL_FAVCA(0)` | no effect | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L315) |
| `IPA_FG_ALPHA_MODE_1` | `FPCTL_FAVCA(1)` | FPDAV\\[7:0\\] is selected as the foreground alpha value | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L316) |
| `IPA_FG_ALPHA_MODE_2` | `FPCTL_FAVCA(2)` | FPDAV\\[7:0\\] multiplied by read alpha value | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L317) |
| `BPCTL_BAVCA(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L320) |
| `IPA_BG_ALPHA_MODE_0` | `BPCTL_BAVCA(0)` | no effect | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L321) |
| `IPA_BG_ALPHA_MODE_1` | `BPCTL_BAVCA(1)` | BPDAV\\[7:0\\] is selected as the background alpha value | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L322) |
| `IPA_BG_ALPHA_MODE_2` | `BPCTL_BAVCA(2)` | BPDAV\\[7:0\\] multiplied by read alpha value | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L323) |
| `FPCTL_PPF(regval)` | `(BITS(0,3) & ((uint32_t)(regval)))` | — | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L326) |
| `FOREGROUND_PPF_ARGB8888` | `FPCTL_PPF(0)` | foreground pixel format ARGB8888 | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L327) |
| `FOREGROUND_PPF_RGB888` | `FPCTL_PPF(1)` | foreground pixel format RGB888 | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L328) |
| `FOREGROUND_PPF_RGB565` | `FPCTL_PPF(2)` | foreground pixel format RGB565 | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L329) |
| `FOREGROUND_PPF_ARGB1555` | `FPCTL_PPF(3)` | foreground pixel format ARGB1555 | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L330) |
| `FOREGROUND_PPF_ARGB4444` | `FPCTL_PPF(4)` | foreground pixel format ARGB4444 | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L331) |
| `FOREGROUND_PPF_L8` | `FPCTL_PPF(5)` | foreground pixel format L8 | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L332) |
| `FOREGROUND_PPF_AL44` | `FPCTL_PPF(6)` | foreground pixel format AL44 | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L333) |
| `FOREGROUND_PPF_AL88` | `FPCTL_PPF(7)` | foreground pixel format AL88 | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L334) |
| `FOREGROUND_PPF_L4` | `FPCTL_PPF(8)` | foreground pixel format L4 | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L335) |
| `FOREGROUND_PPF_A8` | `FPCTL_PPF(9)` | foreground pixel format A8 | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L336) |
| `FOREGROUND_PPF_A4` | `FPCTL_PPF(10)` | foreground pixel format A4 | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L337) |
| `FOREGROUND_PPF_YUV444_1P` | `FPCTL_PPF(11)` | foreground pixel format YUV444 | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L338) |
| `FOREGROUND_PPF_UYVY422_1P` | `FPCTL_PPF(12)` | foreground pixel format UYVY422 1 plane | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L339) |
| `FOREGROUND_PPF_VYUY422_1P` | `FPCTL_PPF(13)` | foreground pixel format VYUY422 1 plane | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L340) |
| `FOREGROUND_PPF_YUV420_2P` | `FPCTL_PPF(14)` | foreground pixel format YUV420 2 plane | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L341) |
| `FOREGROUND_PPF_YVU420_2P` | `FPCTL_PPF(15)` | foreground pixel format YVU420 2 plane | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L342) |
| `BPCTL_PPF(regval)` | `(BITS(0,3) & ((uint32_t)(regval)))` | — | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L345) |
| `BACKGROUND_PPF_ARGB8888` | `BPCTL_PPF(0)` | background pixel format ARGB8888 | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L346) |
| `BACKGROUND_PPF_RGB888` | `BPCTL_PPF(1)` | background pixel format RGB888 | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L347) |
| `BACKGROUND_PPF_RGB565` | `BPCTL_PPF(2)` | background pixel format RGB565 | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L348) |
| `BACKGROUND_PPF_ARGB1555` | `BPCTL_PPF(3)` | background pixel format ARGB1555 | \[349\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L349) |
| `BACKGROUND_PPF_ARGB4444` | `BPCTL_PPF(4)` | background pixel format ARGB4444 | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L350) |
| `BACKGROUND_PPF_L8` | `BPCTL_PPF(5)` | background pixel format L8 | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L351) |
| `BACKGROUND_PPF_AL44` | `BPCTL_PPF(6)` | background pixel format AL44 | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L352) |
| `BACKGROUND_PPF_AL88` | `BPCTL_PPF(7)` | background pixel format AL88 | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L353) |
| `BACKGROUND_PPF_L4` | `BPCTL_PPF(8)` | background pixel format L4 | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L354) |
| `BACKGROUND_PPF_A8` | `BPCTL_PPF(9)` | background pixel format A8 | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L355) |
| `BACKGROUND_PPF_A4` | `BPCTL_PPF(10)` | background pixel format A4 | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L356) |
| `DPCTL_ROT(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | — | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L359) |
| `DESTINATION_ROTATE_0` | `DPCTL_ROT(0)` | destination rotate 0 degree | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L360) |
| `DESTINATION_ROTATE_90` | `DPCTL_ROT(1)` | destination rotate 90 degree | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L361) |
| `DESTINATION_ROTATE_180` | `DPCTL_ROT(2)` | destination rotate 180 degree | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L362) |
| `DESTINATION_ROTATE_270` | `DPCTL_ROT(3)` | destination rotate 270 degree | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L363) |
| `DPCTL_HORDEC(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L366) |
| `DESTINATION_HORDECIMATE_DISABLE` | `DPCTL_HORDEC(0)` | disable horizontal decimate | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L367) |
| `DESTINATION_HORDECIMATE_2` | `DPCTL_HORDEC(1)` | horizontal decimated by 2 | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L368) |
| `DESTINATION_HORDECIMATE_4` | `DPCTL_HORDEC(2)` | horizontal decimated by 4 | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L369) |
| `DESTINATION_HORDECIMATE_8` | `DPCTL_HORDEC(3)` | horizontal decimated by 8 | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L370) |
| `DPCTL_VERDEC(regval)` | `(BITS(18,19) & ((uint32_t)(regval) << 18U))` | — | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L373) |
| `DESTINATION_VERDECIMATE_DISABLE` | `DPCTL_VERDEC(0)` | disable verticle decimate | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L374) |
| `DESTINATION_VERDECIMATE_2` | `DPCTL_VERDEC(1)` | verticle decimated by 2 | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L375) |
| `DESTINATION_VERDECIMATE_4` | `DPCTL_VERDEC(2)` | verticle decimated by 4 | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L376) |
| `DESTINATION_VERDECIMATE_8` | `DPCTL_VERDEC(3)` | verticle decimated by 8 | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L377) |
| `IPA_FLAG_TAE` | `IPA_INTF_TAEIF` | transfer access error interrupt flag | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L380) |
| `IPA_FLAG_FTF` | `IPA_INTF_FTFIF` | full transfer finish interrupt flag | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L381) |
| `IPA_FLAG_TLM` | `IPA_INTF_TLMIF` | transfer line mark interrupt flag | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L382) |
| `IPA_FLAG_LAC` | `IPA_INTF_LACIF` | LUT access conflict interrupt flag | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L383) |
| `IPA_FLAG_LLF` | `IPA_INTF_LLFIF` | LUT loading finish interrupt flag | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L384) |
| `IPA_FLAG_WCF` | `IPA_INTF_WCFIF` | wrong configuration interrupt flag | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L385) |
| `IPA_INT_TAE` | `IPA_CTL_TAEIE` | transfer access error interrupt | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L388) |
| `IPA_INT_FTF` | `IPA_CTL_FTFIE` | full transfer finish interrupt | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L389) |
| `IPA_INT_TLM` | `IPA_CTL_TLMIE` | transfer line mark interrupt | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L390) |
| `IPA_INT_LAC` | `IPA_CTL_LACIE` | LUT access conflict interrupt | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L391) |
| `IPA_INT_LLF` | `IPA_CTL_LLFIE` | LUT loading finish interrupt | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L392) |
| `IPA_INT_WCF` | `IPA_CTL_WCFIE` | wrong configuration interrupt | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L393) |
| `IPA_INT_FLAG_TAE` | `IPA_INTF_TAEIF` | transfer access error interrupt flag | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L396) |
| `IPA_INT_FLAG_FTF` | `IPA_INTF_FTFIF` | full transfer finish interrupt flag | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L397) |
| `IPA_INT_FLAG_TLM` | `IPA_INTF_TLMIF` | transfer line mark interrupt flag | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L398) |
| `IPA_INT_FLAG_LAC` | `IPA_INTF_LACIF` | LUT access conflict interrupt flag | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L399) |
| `IPA_INT_FLAG_LLF` | `IPA_INTF_LLFIF` | LUT loading finish interrupt flag | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L400) |
| `IPA_INT_FLAG_WCF` | `IPA_INTF_WCFIF` | wrong configuration interrupt flag | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ipa.h#L401) |

## 类型定义

共 6 个 typedef 声明。

### 226 行

```c
typedef struct {
    uint32_t foreground_memaddr;                          /*!< foreground memory base address */
    uint32_t foreground_lineoff;                          /*!< foreground line offset */
    uint32_t foreground_prealpha;                         /*!< foreground pre-defined alpha value */
    uint32_t foreground_alpha_algorithm;                  /*!< foreground alpha value calculation algorithm */
    uint32_t foreground_pf;                               /*!< foreground pixel format */
    uint32_t foreground_prered;                           /*!< foreground pre-defined red value */
    uint32_t foreground_pregreen;                         /*!< foreground pre-defined green value */
    uint32_t foreground_preblue;                          /*!< foreground pre-defined blue value */
    uint32_t foreground_interlace_mode;                   /*!< foreground input interlace mode enable */
    uint32_t foreground_efuv_memaddr;                     /*!< foreground even frame / UV memory base address */
} ipa_foreground_parameter_struct;
```

### 240 行

```c
typedef struct {
    uint32_t background_memaddr;                          /*!< background memory base address */
    uint32_t background_lineoff;                          /*!< background line offset */
    uint32_t background_prealpha;                         /*!< background pre-defined alpha value */
    uint32_t background_alpha_algorithm;                  /*!< background alpha value calculation algorithm */
    uint32_t background_pf;                               /*!< background pixel format */
    uint32_t background_prered;                           /*!< background pre-defined red value */
    uint32_t background_pregreen;                         /*!< background pre-defined green value */
    uint32_t background_preblue;                          /*!< background pre-defined blue value */
} ipa_background_parameter_struct;
```

### 252 行

```c
typedef struct {
    uint32_t destination_memaddr;                         /*!< destination memory base address */
    uint32_t destination_lineoff;                         /*!< destination line offset */
    uint32_t destination_prealpha;                        /*!< destination pre-defined alpha value */
    uint32_t destination_pf;                              /*!< destination pixel format */
    uint32_t destination_prered;                          /*!< destination pre-defined red value */
    uint32_t destination_pregreen;                        /*!< destination pre-defined green value */
    uint32_t destination_preblue;                         /*!< destination pre-defined blue value */
    uint32_t image_width;                                 /*!< width of the image to be processed */
    uint32_t image_height;                                /*!< height of the image to be processed */
    uint32_t image_rotate;                                /*!< angle of image rotation */
    uint32_t image_hor_decimation;                        /*!< image horizontal pre-decimation in width */
    uint32_t image_ver_decimation;                        /*!< image vertical pre-decimation in height */
    uint32_t image_bilinear_xscale;                       /*!< bilinear scaling x factor */
    uint32_t image_bilinear_yscale;                       /*!< bilinear scaling y factor */
    uint32_t image_scaling_width;                         /*!< width of the image after scaling */
    uint32_t image_scaling_height;                        /*!< height of the image after scaling */
} ipa_destination_parameter_struct;
```

### 272 行

```c
typedef enum {
    IPA_DPF_ARGB8888 = 0U,                                /*!< destination pixel format ARGB8888 */
    IPA_DPF_RGB888,                                       /*!< destination pixel format RGB888 */
    IPA_DPF_RGB565,                                       /*!< destination pixel format RGB565 */
    IPA_DPF_ARGB1555,                                     /*!< destination pixel format ARGB1555 */
    IPA_DPF_ARGB4444                                      /*!< destination pixel format ARGB4444 */
} ipa_dpf_enum;
```

### 281 行

```c
typedef struct {
    uint32_t color_space;                                 /*!< color space convert mode */
    uint32_t y_offset;                                    /*!< offset implicit in the Y data */
    uint32_t uv_offset;                                   /*!< offset implicit in the UV data */
    uint32_t coef_c0;                                     /*!< Y multiplier coefficient */
    uint32_t coef_c1;                                     /*!< V/Cr red multiplier coefficient */
    uint32_t coef_c2;                                     /*!< V/Cr green multiplier coefficient */
    uint32_t coef_c3;                                     /*!< U/Cb green multiplier coefficient */
    uint32_t coef_c4;                                     /*!< U/Cb blue multiplier coefficient */
} ipa_conversion_parameter_struct;
```

### 293 行

```c
typedef enum {
    IPA_COLORSPACE_YUV = 0U,                              /*!< IPA color conversion using YUV parameter */
    IPA_COLORSPACE_YCBCR                                  /*!< IPA color conversion using YCbCr parameter */
} ipa_colorspace_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
