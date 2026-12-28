# GD32H73X 75X SAI API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_sai.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h)。
- 实现文件：[gd32h73x_75x_sai.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c)。

## 函数 API

提取到 38 个顶层函数声明/内联函数。

### `sai_deinit`

```c
void sai_deinit(uint32_t sai_periph);
```

**说明：** reset SAI (API_ID(0x0001U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x = 0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:465](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L465)；[gd32h73x_75x_sai.c:48](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L48)。

### `sai_struct_para_init`

```c
void sai_struct_para_init(sai_parameter_struct *sai_init_struct);
```

**说明：** initialize the parameter of SAI structure with a default value (API_ID(0x0002U))
**参数：**
- `sai_init_struct` \\[out\\]: the initialization data needed to initialize SAI
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:467](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L467)；[gd32h73x_75x_sai.c:77](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L77)。

### `sai_frame_struct_para_init`

```c
void sai_frame_struct_para_init(sai_frame_parameter_struct *sai_frame_init_struct);
```

**说明：** initialize the parameter of SAI frame structure with a default value (API_ID(0x0003U))
**参数：**
- `sai_frame_init_struct` \\[out\\]: the initialization data needed to initialize SAI frame
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:469](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L469)；[gd32h73x_75x_sai.c:108](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L108)。

### `sai_slot_struct_para_init`

```c
void sai_slot_struct_para_init(sai_slot_parameter_struct *sai_slot_init_struct);
```

**说明：** initialize the parameter of SAI slot structure with a default value (API_ID(0x0004U))
**参数：**
- `sai_slot_init_struct` \\[out\\]: the initialization data needed to initialize SAI slot
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:471](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L471)；[gd32h73x_75x_sai.c:132](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L132)。

### `sai_init`

```c
void sai_init(uint32_t sai_periph, uint32_t block, sai_parameter_struct *sai_struct);
```

**说明：** initialize SAI (API_ID(0x0005U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x = 0,1)
- `sai_struct` \\[in\\]: SAI parameter initialization stuct members of the structure and the member values are shown as
  below: operating_mode: SAI_MASTER_TRANSMITTER, SAI_MASTER_RECEIVER, SAI_SLAVE_TRANSMITTER, SAI_SLAVE_RECEIVER;
  protocol: SAI_PROTOCOL_POLYMORPHIC, SAI_PROTOCOL_SPDIF, SAI_PROTOCOL_AC97 data_width: SAI_DATA_WIDTH_xBIT (x = 8, 10,
  16, 20, 24, 32) shift_dir: SAI_SHIFT_MSB, SAI_SHIFT_LSB sample_edge: SAI_SAMPEDGE_FALLING, SAI_SAMPEDGE_RISING
  sync_mode: SAI_SYNCMODE_ASYNC, SAI_SYNCMODE_OTHERBLOCK, SAI_SYNCMODE_EXTERNALSAI output_drive: SAI_OUTPUT_WITH_SAIEN,
  SAI_OUTPUT_NOW clk_div_bypass: SAI_CLKDIV_BYPASS_OFF, SAI_CLKDIV_BYPASS_ON mck_div: SAI_MCLKDIV_x (x = 1,2,..,63)
  mck_oversampling: SAI_MASTERCLK_OVERSAMP_256, SAI_MASTERCLK_OVERSAMP_512 mck_enable: SAI_MASTERCLK_DISABLE,
  SAI_MASTERCLK_ENABLE fifo_threshold: SAI_FIFOTH_EMPTY, SAI_FIFOTH_QUARTER, SAI_FIFOTH_HALF, SAI_FIFOTH_THREE_QUARTER,
  SAI_FIFOTH_FULL
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:473](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L473)；[gd32h73x_75x_sai.c:172](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L172)。

### `sai_frame_init`

```c
void sai_frame_init(uint32_t sai_periph, uint32_t block, sai_frame_parameter_struct *sai_frame_struct);
```

**说明：** initialize SAI frame (API_ID(0x0006U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `sai_frame_struct` \\[in\\]: SAI frame parameter initialization stuct members of the structure and the member values
  are shown as below: frame_width: 1~256, frame width frame_sync_width: 1~128, frame synchronization active width
  frame_sync_function: SAI_FS_FUNC_START, SAI_FS_FUNC_START_CHANNEL frame_sync_polarity: SAI_FS_POLARITY_LOW,
  SAI_FS_POLARITY_HIGH frame_sync_offset: SAI_FS_OFFSET_BEGINNING, SAI_FS_OFFSET_ONEBITBEFORE
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:475](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L475)；[gd32h73x_75x_sai.c:228](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L228)。

### `sai_slot_init`

```c
void sai_slot_init(uint32_t sai_periph, uint32_t block, sai_slot_parameter_struct *sai_slot_struct);
```

**说明：** initialize SAI slot (API_ID(0x0007U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `sai_slot_struct` \\[in\\]: SAI slot parameter initialization stuct members of the structure and the member values are
  shown as below: slot_number: 1~16, slot number slot_width: SAI_SLOT_WIDTH_DATA, SAI_SLOT_WIDTH_16BIT,
  SAI_SLOT_WIDTH_32BIT data_offset: 0~31, data offset slot_active: one or more parameters can be selected,
  SAI_SLOT_ACTIVE_NONE, SAI_SLOT_ACTIVE_x(x=0..15), SAI_SLOT_ACTIVE_ALL
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:477](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L477)；[gd32h73x_75x_sai.c:270](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L270)。

### `sai_enable`

```c
void sai_enable(uint32_t sai_periph, uint32_t block);
```

**说明：** SAI enable (API_ID(0x0008U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:479](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L479)；[gd32h73x_75x_sai.c:304](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L304)。

### `sai_disable`

```c
void sai_disable(uint32_t sai_periph, uint32_t block);
```

**说明：** SAI disable (API_ID(0x0009U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:481](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L481)；[gd32h73x_75x_sai.c:318](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L318)。

### `sai_sdoutput_config`

```c
void sai_sdoutput_config(uint32_t sai_periph, uint32_t block, uint32_t sdout);
```

**说明：** SAI serial data near inactive slot output management (API_ID(0x000AU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `sdout` \\[in\\]: serial data output management only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_SDLINE_DRIVE: SD line output is driven entirely during the audio frame
  - 取值/补充：SAI_SDLINE_RELEASE: SD line output is released near inactive slots
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:485](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L485)；[gd32h73x_75x_sai.c:336](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L336)。

### `sai_monomode_config`

```c
void sai_monomode_config(uint32_t sai_periph, uint32_t block, uint32_t mono);
```

**说明：** configure SAI mono mode (API_ID(0x000BU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
- `mono` \\[in\\]: stereo and mono mode selection only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_STEREO_MODE: stereo mode
  - 取值/补充：SAI_MONO_MODE: mono mode
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:487](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L487)；[gd32h73x_75x_sai.c:355](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L355)。

### `sai_companding_config`

```c
void sai_companding_config(uint32_t sai_periph, uint32_t block, uint32_t compander, uint32_t complement);
```

**说明：** configure SAI companding mode (API_ID(0x000CU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
- `compander` \\[in\\]: compander mode only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_COMPANDER_OFF: no compansion applies
  - 取值/补充：SAI_COMPANDER_ULAW: u-law algorithm
  - 取值/补充：SAI_COMPANDER_ALAW: A-law algorithm
- `complement` \\[in\\]: complement mode only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_COMPLEMENT_1S: data represented in 1's complement form
  - 取值/补充：SAI_COMPLEMENT_2S: data represented in 2's complement form
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:489](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L489)；[gd32h73x_75x_sai.c:379](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L379)。

### `sai_mute_enable`

```c
void sai_mute_enable(uint32_t sai_periph, uint32_t block);
```

**说明：** SAI mute detected enable or mute send enable (API_ID(0x000DU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:492](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L492)；[gd32h73x_75x_sai.c:398](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L398)。

### `sai_mute_disable`

```c
void sai_mute_disable(uint32_t sai_periph, uint32_t block);
```

**说明：** SAI mute detected disable or mute send disable (API_ID(0x000EU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:494](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L494)；[gd32h73x_75x_sai.c:412](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L412)。

### `sai_mute_value_config`

```c
void sai_mute_value_config(uint32_t sai_periph, uint32_t block, uint32_t value);
```

**说明：** configure SAI mute value (API_ID(0x000FU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
- `value` \\[in\\]: mute value only one parameter can be selected which are shown as below:
  - 取值/补充：SAI_MUTESENT_0: 0 is sent via the serial data line when mute is on
  - 取值/补充：SAI_MUTESENT_LASTFREAM: If SLOTNUM is less or equals to two, last frame is sent via the serial data line
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:496](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L496)；[gd32h73x_75x_sai.c:430](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L430)。

### `sai_mute_count_config`

```c
void sai_mute_count_config(uint32_t sai_periph, uint32_t block, uint32_t count);
```

**说明：** configure SAI mute frame count (API_ID(0x0010U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
- `count` \\[in\\]: 0~63, mute frame count
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:498](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L498)；[gd32h73x_75x_sai.c:446](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L446)。

### `sai_data_transmit`

```c
void sai_data_transmit(uint32_t sai_periph, uint32_t block, uint32_t data);
```

**说明：** SAI transmit data (API_ID(0x0011U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
- `data` \\[in\\]: 32-bit data
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:500](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L500)；[gd32h73x_75x_sai.c:473](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L473)。

### `sai_data_receive`

```c
uint32_t sai_data_receive(uint32_t sai_periph, uint32_t block);
```

**说明：** SAI receive data (API_ID(0x0012U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- received data

定义位置：[gd32h73x_75x_sai.h:502](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L502)；[gd32h73x_75x_sai.c:487](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L487)。

### `sai_fifo_status_get`

```c
sai_fifo_state_enum sai_fifo_status_get(uint32_t sai_periph, uint32_t block);
```

**说明：** get SAI fifo status (API_ID(0x0013U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- state of fifo
**注记：**
- FIFO_EMPTY: empty
- FIFO_EMPTY_TO_1_4_FULL: empty < fifo_level <= 1/4_full
- FIFO_1_4_FULL_TO_1_2_FULL: 1/4_full < fifo_level <= 1/2_full
- FIFO_1_2_FULL_TO_3_4_FULL: 1/2_full < fifo_level <= 3/4_full
- FIFO_3_4_FULL_TO_FULL: 3/4_full < fifo_level < full
- FIFO_FULL: full

定义位置：[gd32h73x_75x_sai.h:504](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L504)；[gd32h73x_75x_sai.c:511](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L511)。

### `sai_fifo_flush`

```c
void sai_fifo_flush(uint32_t sai_periph, uint32_t block);
```

**说明：** SAI fifo flush (API_ID(0x0014U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:506](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L506)；[gd32h73x_75x_sai.c:541](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L541)。

### `sai_dma_enable`

```c
void sai_dma_enable(uint32_t sai_periph, uint32_t block);
```

**说明：** enable SAI dma (API_ID(0x0015U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:510](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L510)；[gd32h73x_75x_sai.c:555](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L555)。

### `sai_dma_disable`

```c
void sai_dma_disable(uint32_t sai_periph, uint32_t block);
```

**说明：** disable SAI dma (API_ID(0x0016U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx (x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:512](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L512)；[gd32h73x_75x_sai.c:569](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L569)。

### `sai_sync_input_config`

```c
void sai_sync_input_config(uint32_t sai_periph, uint32_t input);
```

**说明：** SAI synchronization input select (API_ID(0x0017U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `input` \\[in\\]: specify which external SAI to be select for synchronization only one parameter can be selected which are shown as below:
  - 取值/补充：SAI_SYNCINPUT_SAI0: SAI1 or SAI2 selects the synchronization coming from SAI0
  - 取值/补充：SAI_SYNCINPUT_SAI1: SAI0 or SAI2 selects the synchronization coming from SAI1
  - 取值/补充：SAI_SYNCINPUT_SAI2: SAI0 or SAI1 selects the synchronization coming from SAI2
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:516](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L516)；[gd32h73x_75x_sai.c:585](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L585)。

### `sai_sync_output_config`

```c
void sai_sync_output_config(uint32_t sai_periph, uint32_t output);
```

**说明：** SAI synchronization output select (API_ID(0x0018U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `output` \\[in\\]: specify which block to be used for further synchronization for others SAI only one parameter can be
  selected which are shown as below:
  - 取值/补充：SAI_SYNCOUTPUT_OFF: no synchronization output signals
  - 取值/补充：SAI_SYNCOUTPUT_BLOCK0: block 0 used for further synchronization for others SAI
  - 取值/补充：SAI_SYNCOUTPUT_BLOCK1: block 1 used for further synchronization for others SAI
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:518](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L518)；[gd32h73x_75x_sai.c:605](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L605)。

### `sai_pdm_enable`

```c
void sai_pdm_enable(uint32_t sai_periph);
```

**说明：** enable SAI pdm mode (API_ID(0x0019U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:522](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L522)；[gd32h73x_75x_sai.c:620](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L620)。

### `sai_pdm_disable`

```c
void sai_pdm_disable(uint32_t sai_periph);
```

**说明：** disable SAI pdm mode (API_ID(0x001AU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:524](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L524)；[gd32h73x_75x_sai.c:631](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L631)。

### `sai_pdm_microphone_number_config`

```c
void sai_pdm_microphone_number_config(uint32_t sai_periph, uint32_t microphonenum);
```

**说明：** configure SAI pdm mode microphone number (API_ID(0x001BU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `microphonenum` \\[in\\]: 2, 4, 6 or 8(not applicable to GD32H73x_75x), select microphones number
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:526](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L526)；[gd32h73x_75x_sai.c:643](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L643)。

### `sai_pdm_delay_config`

```c
void sai_pdm_delay_config(uint32_t sai_periph, uint32_t microphone, uint32_t delay);
```

**说明：** configure SAI pdm mode microphone delay (API_ID(0x001CU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `microphone` \\[in\\]: specify which microphone delay parameter to config only one parameter can be selected which are shown as below:
  - 取值/补充：SAI_PDM_MICROPHONE0_L: microphone 0 channel left
  - 取值/补充：SAI_PDM_MICROPHONE0_R: microphone 0 channel right
  - 取值/补充：SAI_PDM_MICROPHONE1_L: microphone 1 channel left
  - 取值/补充：SAI_PDM_MICROPHONE1_R: microphone 1 channel right
  - 取值/补充：SAI_PDM_MICROPHONE2_L: microphone 2 channel left
  - 取值/补充：SAI_PDM_MICROPHONE2_R: microphone 2 channel right
  - 取值/补充：SAI_PDM_MICROPHONE3_L: microphone 3 channel left, (not applicable to GD32H73x_75x)
  - 取值/补充：SAI_PDM_MICROPHONE3_R: microphone 3 channel right, (not applicable to GD32H73x_75x)
- `delay` \\[in\\]: 0~7, the microphone data flow delay period
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:528](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L528)；[gd32h73x_75x_sai.c:676](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L676)。

### `sai_pdm_clk0_enable`

```c
void sai_pdm_clk0_enable(uint32_t sai_periph);
```

**说明：** enable SAI pdm mode clock line 0 (API_ID(0x001DU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:530](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L530)；[gd32h73x_75x_sai.c:700](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L700)。

### `sai_pdm_clk0_disable`

```c
void sai_pdm_clk0_disable(uint32_t sai_periph);
```

**说明：** disable SAI pdm mode clock line 0 (API_ID(0x001EU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:532](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L532)；[gd32h73x_75x_sai.c:711](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L711)。

### `sai_pdm_clk1_enable`

```c
void sai_pdm_clk1_enable(uint32_t sai_periph);
```

**说明：** enable SAI pdm mode clock line 1 (API_ID(0x001FU))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:534](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L534)；[gd32h73x_75x_sai.c:722](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L722)。

### `sai_pdm_clk1_disable`

```c
void sai_pdm_clk1_disable(uint32_t sai_periph);
```

**说明：** disable SAI pdm mode clock line 1 (API_ID(0x0020U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:536](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L536)；[gd32h73x_75x_sai.c:733](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L733)。

### `sai_interrupt_enable`

```c
void sai_interrupt_enable(uint32_t sai_periph, uint32_t block, uint32_t interrupt);
```

**说明：** enable the SAI interrupt (API_ID(0x0021U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `interrupt` \\[in\\]: specify which interrupt to enable one or more parameters can be selected which are shown as below:
  - 取值/补充：SAI_INT_OUERR: FIFO overrun or underrun interrupt enable
  - 取值/补充：SAI_INT_MTDET: mute detection interrupt enable
  - 取值/补充：SAI_INT_ERRCK: error clock interrupt enable
  - 取值/补充：SAI_INT_FFREQ: FIFO request interrupt enable
  - 取值/补充：SAI_INT_ACNRDY: audio codec not ready interrupt enable
  - 取值/补充：SAI_INT_FSADET: frame synchronization advanced detection interrupt enable
  - 取值/补充：SAI_INT_FSPDET: frame synchronization postpone detection interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:540](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L540)；[gd32h73x_75x_sai.c:756](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L756)。

### `sai_interrupt_disable`

```c
void sai_interrupt_disable(uint32_t sai_periph, uint32_t block, uint32_t interrupt);
```

**说明：** disable the SAI interrupt (API_ID(0x0022U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `interrupt` \\[in\\]: specify which interrupt to disable one or more parameters can be selected which are shown as below:
  - 取值/补充：SAI_INT_OUERR: FIFO overrun or underrun interrupt
  - 取值/补充：SAI_INT_MTDET: mute detection interrupt
  - 取值/补充：SAI_INT_ERRCK: error clock interrupt
  - 取值/补充：SAI_INT_FFREQ: FIFO request interrupt
  - 取值/补充：SAI_INT_ACNRDY: audio codec not ready interrupt
  - 取值/补充：SAI_INT_FSADET: frame synchronization advanced detection interrupt
  - 取值/补充：SAI_INT_FSPDET: frame synchronization postpone detection interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:542](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L542)；[gd32h73x_75x_sai.c:779](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L779)。

### `sai_interrupt_flag_get`

```c
FlagStatus sai_interrupt_flag_get(uint32_t sai_periph, uint32_t block, uint32_t interrupt);
```

**说明：** get the SAI interrupt flag (API_ID(0x0023U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `interrupt` \\[in\\]: specify which interrupt flag to get only one parameter can be selected which are shown as below:
  - 取值/补充：SAI_FLAG_OUERR: FIFO overrun or underrun interrupt flag
  - 取值/补充：SAI_FLAG_MTDET: mute detection interrupt flag
  - 取值/补充：SAI_FLAG_ERRCK: error clock interrupt flag
  - 取值/补充：SAI_FLAG_FFREQ: FIFO request interrupt flag
  - 取值/补充：SAI_FLAG_ACNRDY: audio codec not ready interrupt flag
  - 取值/补充：SAI_FLAG_FSADET: frame synchronization advanced detection interrupt flag
  - 取值/补充：SAI_FLAG_FSPDET: frame synchronization postpone detection interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_sai.h:544](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L544)；[gd32h73x_75x_sai.c:802](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L802)。

### `sai_interrupt_flag_clear`

```c
void sai_interrupt_flag_clear(uint32_t sai_periph, uint32_t block, uint32_t interrupt);
```

**说明：** clear the SAI interrupt flag (API_ID(0x0024U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `interrupt` \\[in\\]: specify which interrupt flag to clear one or more parameters can be selected which are shown as below:
  - 取值/补充：SAI_FLAG_OUERR: FIFO overrun or underrun interrupt flag
  - 取值/补充：SAI_FLAG_MTDET: mute detection interrupt flag
  - 取值/补充：SAI_FLAG_ERRCK: error clock interrupt flag
  - 取值/补充：SAI_FLAG_ACNRDY: audio codec not ready interrupt flag
  - 取值/补充：SAI_FLAG_FSADET: frame synchronization advanced detection interrupt flag
  - 取值/补充：SAI_FLAG_FSPDET: frame synchronization postpone detection interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:546](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L546)；[gd32h73x_75x_sai.c:833](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L833)。

### `sai_flag_get`

```c
FlagStatus sai_flag_get(uint32_t sai_periph, uint32_t block, uint32_t flag);
```

**说明：** get the SAI flag (API_ID(0x0025U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `flag` \\[in\\]: specify which flag to get only one parameter can be selected which are shown as below:
  - 取值/补充：SAI_FLAG_OUERR: FIFO overrun or underrun flag
  - 取值/补充：SAI_FLAG_MTDET: mute detection flag
  - 取值/补充：SAI_FLAG_ERRCK: error clock flag
  - 取值/补充：SAI_FLAG_FFREQ: FIFO request flag
  - 取值/补充：SAI_FLAG_ACNRDY: audio codec not ready flag
  - 取值/补充：SAI_FLAG_FSADET: frame synchronization advanced detection flag
  - 取值/补充：SAI_FLAG_FSPDET: frame synchronization postpone detection flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_sai.h:548](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L548)；[gd32h73x_75x_sai.c:856](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L856)。

### `sai_flag_clear`

```c
void sai_flag_clear(uint32_t sai_periph, uint32_t block, uint32_t flag);
```

**说明：** clear the SAI flag (API_ID(0x0026U))
**参数：**
- `sai_periph` \\[in\\]: SAIx(x=0,1,2)
- `block` \\[in\\]: specify which bolck is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：SAI_BLOCKx(x=0,1)
- `flag` \\[in\\]: specify which flag to clear one or more parameters can be selected which are shown as below:
  - 取值/补充：SAI_FLAG_OUERR: FIFO overrun or underrun flag
  - 取值/补充：SAI_FLAG_MTDET: mute detection flag
  - 取值/补充：SAI_FLAG_ERRCK: error clock flag
  - 取值/补充：SAI_FLAG_ACNRDY: audio codec not ready flag
  - 取值/补充：SAI_FLAG_FSADET: frame synchronization advanced detection flag
  - 取值/补充：SAI_FLAG_FSPDET: frame synchronization postpone detection flag
**返回值：**
- none

定义位置：[gd32h73x_75x_sai.h:550](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L550)；[gd32h73x_75x_sai.c:885](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_sai.c#L885)。

## 宏、寄存器与常量

共 288 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `SAI0` | `(SAI_BASE + 0x00000000U)` | SAI0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L41) |
| `SAI1` | `(SAI_BASE + 0x00000400U)` | SAI1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L42) |
| `SAI2` | `(SAI_BASE + 0x00000800U)` | SAI2 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L43) |
| `SAI_SYNCFG(saix)` | `REG32((saix) + 0x00000000U)` | SAI synchronize configuration register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L46) |
| `SAI_B0CFG0(saix)` | `REG32((saix) + 0x00000004U)` | SAI block 0 configuration register0 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L47) |
| `SAI_B0CFG1(saix)` | `REG32((saix) + 0x00000008U)` | SAI block 0 configuration register1 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L48) |
| `SAI_B0FCFG(saix)` | `REG32((saix) + 0x0000000CU)` | SAI block 0 frame configuration register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L49) |
| `SAI_B0SCFG(saix)` | `REG32((saix) + 0x00000010U)` | SAI block 0 slot configuration register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L50) |
| `SAI_B0INTEN(saix)` | `REG32((saix) + 0x00000014U)` | SAI block 0 interrupt enable register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L51) |
| `SAI_B0STAT(saix)` | `REG32((saix) + 0x00000018U)` | SAI block 0 status register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L52) |
| `SAI_B0INTC(saix)` | `REG32((saix) + 0x0000001CU)` | SAI block 0 interrupt flag clear register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L53) |
| `SAI_B0DATA(saix)` | `REG32((saix) + 0x00000020U)` | SAI block 0 data register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L54) |
| `SAI_B1CFG0(saix)` | `REG32((saix) + 0x00000024U)` | SAI block 1 configuration register0 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L55) |
| `SAI_B1CFG1(saix)` | `REG32((saix) + 0x00000028U)` | SAI block 1 configuration register1 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L56) |
| `SAI_B1FCFG(saix)` | `REG32((saix) + 0x0000002CU)` | SAI block 1 frame configuration register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L57) |
| `SAI_B1SCFG(saix)` | `REG32((saix) + 0x00000030U)` | SAI block 1 slot configuration register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L58) |
| `SAI_B1INTEN(saix)` | `REG32((saix) + 0x00000034U)` | SAI block 1 interrupt enable register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L59) |
| `SAI_B1STAT(saix)` | `REG32((saix) + 0x00000038U)` | SAI block 1 status register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L60) |
| `SAI_B1INTC(saix)` | `REG32((saix) + 0x0000003CU)` | SAI block 1 interrupt flag clear register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L61) |
| `SAI_B1DATA(saix)` | `REG32((saix) + 0x00000040U)` | SAI block 1 data register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L62) |
| `SAI_PDMCTL(saix)` | `REG32((saix) + 0x00000044U)` | SAI PDM control register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L63) |
| `SAI_PDMCFG(saix)` | `REG32((saix) + 0x00000048U)` | SAI PDM configuration register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L64) |
| `SAI_CFG0(saix, blocky)` | `REG32(((saix) + 0x00000004U) + 0x20U * (blocky))` | SAI block configuration register0 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L66) |
| `SAI_CFG1(saix, blocky)` | `REG32(((saix) + 0x00000008U) + 0x20U * (blocky))` | SAI block configuration register1 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L67) |
| `SAI_FCFG(saix, blocky)` | `REG32(((saix) + 0x0000000CU) + 0x20U * (blocky))` | SAI block frame configuration register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L68) |
| `SAI_SCFG(saix, blocky)` | `REG32(((saix) + 0x00000010U) + 0x20U * (blocky))` | SAI block slot configuration register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L69) |
| `SAI_INTEN(saix, blocky)` | `REG32(((saix) + 0x00000014U) + 0x20U * (blocky))` | SAI block interrupt enable register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L70) |
| `SAI_STAT(saix, blocky)` | `REG32(((saix) + 0x00000018U) + 0x20U * (blocky))` | SAI block status register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L71) |
| `SAI_INTC(saix, blocky)` | `REG32(((saix) + 0x0000001CU) + 0x20U * (blocky))` | SAI block interrupt flag clear register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L72) |
| `SAI_DATA(saix, blocky)` | `REG32(((saix) + 0x00000020U) + 0x20U * (blocky))` | SAI block data register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L73) |
| `SAI_SYNCFG_SYNI` | `BITS(0,1)` | synchronization inputs | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L77) |
| `SAI_SYNCFG_SYNO` | `BITS(4,5)` | synchronization outputs | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L78) |
| `SAI_CFG0_OPTMOD` | `BITS(0,1)` | operating mode | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L81) |
| `SAI_CFG0_PROT` | `BITS(2,3)` | protocol selection | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L82) |
| `SAI_CFG0_DATAWD` | `BITS(5,7)` | data width | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L83) |
| `SAI_CFG0_SHIFTDIR` | `BIT(8)` | shift direction | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L84) |
| `SAI_CFG0_SAMPEDGE` | `BIT(9)` | sampling clock edge | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L85) |
| `SAI_CFG0_SYNCMOD` | `BITS(10,11)` | synchronization mode | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L86) |
| `SAI_CFG0_MONO` | `BIT(12)` | stereo and mono mode selection | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L87) |
| `SAI_CFG0_ODRIV` | `BIT(13)` | output drive | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L88) |
| `SAI_CFG0_SAIEN` | `BIT(16)` | sai sub-block enable | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L89) |
| `SAI_CFG0_DMAEN` | `BIT(17)` | DMA enable | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L90) |
| `SAI_CFG0_BYPASS` | `BIT(19)` | clock divider logic bypass | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L91) |
| `SAI_CFG0_MDIV` | `BITS(20,25)` | master clock divider ratio | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L92) |
| `SAI_CFG0_MOSPR` | `BIT(26)` | the master clock oversampling rate | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L93) |
| `SAI_CFG0_MCLKEN` | `BIT(27)` | the master clock enable | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L94) |
| `SAI_CFG1_FFTH` | `BITS(0,2)` | FIFO threshold | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L97) |
| `SAI_CFG1_FLUSH` | `BIT(3)` | FIFO flush | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L98) |
| `SAI_CFG1_SDOM` | `BIT(4)` | serial data output management | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L99) |
| `SAI_CFG1_MT` | `BIT(5)` | mute mode on | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L100) |
| `SAI_CFG1_MTVAL` | `BIT(6)` | mute value | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L101) |
| `SAI_CFG1_MTFCNT` | `BITS(7,12)` | mute frame count | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L102) |
| `SAI_CFG1_CPLMOD` | `BIT(13)` | complement mode | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L103) |
| `SAI_CFG1_CPAMOD` | `BITS(14,15)` | compander mode | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L104) |
| `SAI_FCFG_FWD` | `BITS(0,7)` | frame width | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L107) |
| `SAI_FCFG_FSAWD` | `BITS(8,14)` | frame synchronization active width | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L108) |
| `SAI_FCFG_FSFUNC` | `BIT(16)` | frame synchronization function | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L109) |
| `SAI_FCFG_FSPL` | `BIT(17)` | Frame synchronization active polarity | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L110) |
| `SAI_FCFG_FSOST` | `BIT(18)` | frame synchronization offset | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L111) |
| `SAI_SCFG_DATAOST` | `BITS(0,4)` | data offset | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L114) |
| `SAI_SCFG_SLOTWD` | `BITS(6,7)` | slot width | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L115) |
| `SAI_SCFG_SLOTNUM` | `BITS(8,11)` | slot number within frame | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L116) |
| `SAI_SCFG_SLOTAV` | `BITS(16,31)` | slot activation vector | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L117) |
| `SAI_INTEN_OUERRIE` | `BIT(0)` | FIFO overrun or underrun interrupt enable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L120) |
| `SAI_INTEN_MTDETIE` | `BIT(1)` | mute detection interrupt enable | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L121) |
| `SAI_INTEN_ERRCKIE` | `BIT(2)` | error clock interrupt enable | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L122) |
| `SAI_INTEN_FFREQIE` | `BIT(3)` | FIFO request interrupt enable | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L123) |
| `SAI_INTEN_ACNRDYIE` | `BIT(4)` | audio codec not ready interrupt enable | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L124) |
| `SAI_INTEN_FSADETIE` | `BIT(5)` | frame synchronization advanced detection interrupt enable | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L125) |
| `SAI_INTEN_FSPDETIE` | `BIT(6)` | frame synchronization postpone detection interrupt enable | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L126) |
| `SAI_STAT_OUERR` | `BIT(0)` | FIFO overrun or underrun | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L129) |
| `SAI_STAT_MTDET` | `BIT(1)` | mute detection | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L130) |
| `SAI_STAT_ERRCK` | `BIT(2)` | error clock | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L131) |
| `SAI_STAT_FFREQ` | `BIT(3)` | FIFO request | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L132) |
| `SAI_STAT_ACNRDY` | `BIT(4)` | audio codec not ready | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L133) |
| `SAI_STAT_FSADET` | `BIT(5)` | frame synchronization advanced detection | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L134) |
| `SAI_STAT_FSPDET` | `BIT(6)` | frame synchronization postpone detection | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L135) |
| `SAI_STAT_FFSTAT` | `BITS(16,18)` | FIFO status | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L136) |
| `SAI_INTC_OUERRC` | `BIT(0)` | FIFO overrun or underrun interrupt clear | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L139) |
| `SAI_INTC_MTDETC` | `BIT(1)` | mute detection interrupt clear | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L140) |
| `SAI_INTC_ERRCKC` | `BIT(2)` | error clock interrupt clear | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L141) |
| `SAI_INTC_ACNRDYC` | `BIT(4)` | audio codec not ready interrupt clear | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L142) |
| `SAI_INTC_FSADETC` | `BIT(5)` | frame synchronization advanced detection interrupt clear | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L143) |
| `SAI_INTC_FSPDETC` | `BIT(6)` | frame synchronization postpone detection interrupt clear | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L144) |
| `SAI_DATA_DATA` | `BITS(0,31)` | transfer data or receive data | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L147) |
| `SAI_PDMCTL_PDMEN` | `BIT(0)` | PDM enable | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L150) |
| `SAI_PDMCTL_MICNUMSEL` | `BITS(4,5)` | microphones number selected | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L151) |
| `SAI_PDMCTL_CLKL0EN` | `BIT(8)` | PDM clock line 0 enable | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L152) |
| `SAI_PDMCTL_CLKL1EN` | `BIT(9)` | PDM clock line 1 enable | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L153) |
| `SAI_PDMCFG_DPL0` | `BITS(0,2)` | the 0 group of left channel microphone data flow delay period | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L156) |
| `SAI_PDMCFG_DPR0` | `BITS(4,6)` | the 0 group of right channel microphone data flow delay period | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L157) |
| `SAI_PDMCFG_DPL1` | `BITS(8,10)` | the 1st group of left channel microphone data flow delay period | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L158) |
| `SAI_PDMCFG_DPR1` | `BITS(12,14)` | the 1st group of right channel microphone data flow delay period | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L159) |
| `SAI_PDMCFG_DPL2` | `BITS(16,18)` | the 2nd group of left channel microphone data flow delay period | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L160) |
| `SAI_PDMCFG_DPR2` | `BITS(20,22)` | the 2nd group of right channel microphone data flow delay period | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L161) |
| `SAI_PDMCFG_DPL3` | `BITS(24,26)` | the 3rd group of left channel microphone data flow delay period | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L162) |
| `SAI_PDMCFG_DPR3` | `BITS(28,30)` | the 3rd group of right channel microphone data flow delay period | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L163) |
| `SYNCFG_SYNO(regval)` | `(BITS(4,5)&((uint32_t)(regval) << 4U))` | — | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L210) |
| `SAI_SYNCOUTPUT_OFF` | `SYNCFG_SYNO(0)` | no synchronization output signals | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L211) |
| `SAI_SYNCOUTPUT_BLOCK0` | `SYNCFG_SYNO(1)` | block 0 used for further synchronization for others SAI | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L212) |
| `SAI_SYNCOUTPUT_BLOCK1` | `SYNCFG_SYNO(2)` | block 1 used for further synchronization for others SAI | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L213) |
| `SYNCFG_SYNI(regval)` | `(BITS(0,1)&((uint32_t)(regval) << 0U))` | — | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L216) |
| `SAI_SYNCINPUT_SAI0` | `SYNCFG_SYNI(0)` | SAI 1 / 2 selects the synchronization coming from SAI 0 | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L217) |
| `SAI_SYNCINPUT_SAI1` | `SYNCFG_SYNI(1)` | SAI 0 / 2 selects the synchronization coming from SAI 1 | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L218) |
| `SAI_SYNCINPUT_SAI2` | `SYNCFG_SYNI(2)` | SAI 0 / 1 selects the synchronization coming from SAI 2 | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L219) |
| `SAI_MCLK_DISABLE` | `((uint32_t)0x00000000U)` | the master clock is enable when SAI enable | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L222) |
| `SAI_MCLK_ENABLE` | `SAI_CFG0_MCLKEN` | the master clock is enable now | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L223) |
| `SAI_MCLK_OVERSAMP_256` | `((uint32_t)0x00000000U)` | MCLK = 256 * Ffs | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L226) |
| `SAI_MCLK_OVERSAMP_512` | `SAI_CFG0_MOSPR` | MCLK = 512 * Ffs | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L227) |
| `CFG0_MDIV(regval)` | `(BITS(20,25)&((uint32_t)(regval) << 20U))` | — | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L230) |
| `SAI_MCLKDIV_1` | `CFG0_MDIV(0)` | primary frequency divider logic bypass | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L231) |
| `SAI_MCLKDIV_2` | `CFG0_MDIV(2)` | SAI clock is divided by 2 | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L232) |
| `SAI_MCLKDIV_3` | `CFG0_MDIV(3)` | SAI clock is divided by 3 | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L233) |
| `SAI_MCLKDIV_4` | `CFG0_MDIV(4)` | SAI clock is divided by 4 | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L234) |
| `SAI_MCLKDIV_5` | `CFG0_MDIV(5)` | SAI clock is divided by 5 | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L235) |
| `SAI_MCLKDIV_6` | `CFG0_MDIV(6)` | SAI clock is divided by 6 | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L236) |
| `SAI_MCLKDIV_7` | `CFG0_MDIV(7)` | SAI clock is divided by 7 | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L237) |
| `SAI_MCLKDIV_8` | `CFG0_MDIV(8)` | SAI clock is divided by 8 | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L238) |
| `SAI_MCLKDIV_9` | `CFG0_MDIV(9)` | SAI clock is divided by 9 | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L239) |
| `SAI_MCLKDIV_10` | `CFG0_MDIV(10)` | SAI clock is divided by 10 | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L240) |
| `SAI_MCLKDIV_11` | `CFG0_MDIV(11)` | SAI clock is divided by 11 | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L241) |
| `SAI_MCLKDIV_12` | `CFG0_MDIV(12)` | SAI clock is divided by 12 | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L242) |
| `SAI_MCLKDIV_13` | `CFG0_MDIV(13)` | SAI clock is divided by 13 | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L243) |
| `SAI_MCLKDIV_14` | `CFG0_MDIV(14)` | SAI clock is divided by 14 | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L244) |
| `SAI_MCLKDIV_15` | `CFG0_MDIV(15)` | SAI clock is divided by 15 | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L245) |
| `SAI_MCLKDIV_16` | `CFG0_MDIV(16)` | SAI clock is divided by 16 | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L246) |
| `SAI_MCLKDIV_17` | `CFG0_MDIV(17)` | SAI clock is divided by 17 | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L247) |
| `SAI_MCLKDIV_18` | `CFG0_MDIV(18)` | SAI clock is divided by 18 | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L248) |
| `SAI_MCLKDIV_19` | `CFG0_MDIV(19)` | SAI clock is divided by 19 | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L249) |
| `SAI_MCLKDIV_20` | `CFG0_MDIV(20)` | SAI clock is divided by 20 | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L250) |
| `SAI_MCLKDIV_21` | `CFG0_MDIV(21)` | SAI clock is divided by 21 | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L251) |
| `SAI_MCLKDIV_22` | `CFG0_MDIV(22)` | SAI clock is divided by 22 | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L252) |
| `SAI_MCLKDIV_23` | `CFG0_MDIV(23)` | SAI clock is divided by 23 | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L253) |
| `SAI_MCLKDIV_24` | `CFG0_MDIV(24)` | SAI clock is divided by 24 | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L254) |
| `SAI_MCLKDIV_25` | `CFG0_MDIV(25)` | SAI clock is divided by 25 | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L255) |
| `SAI_MCLKDIV_26` | `CFG0_MDIV(26)` | SAI clock is divided by 26 | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L256) |
| `SAI_MCLKDIV_27` | `CFG0_MDIV(27)` | SAI clock is divided by 27 | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L257) |
| `SAI_MCLKDIV_28` | `CFG0_MDIV(28)` | SAI clock is divided by 28 | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L258) |
| `SAI_MCLKDIV_29` | `CFG0_MDIV(29)` | SAI clock is divided by 29 | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L259) |
| `SAI_MCLKDIV_30` | `CFG0_MDIV(30)` | SAI clock is divided by 30 | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L260) |
| `SAI_MCLKDIV_31` | `CFG0_MDIV(31)` | SAI clock is divided by 31 | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L261) |
| `SAI_MCLKDIV_32` | `CFG0_MDIV(32)` | SAI clock is divided by 32 | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L262) |
| `SAI_MCLKDIV_33` | `CFG0_MDIV(33)` | SAI clock is divided by 33 | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L263) |
| `SAI_MCLKDIV_34` | `CFG0_MDIV(34)` | SAI clock is divided by 34 | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L264) |
| `SAI_MCLKDIV_35` | `CFG0_MDIV(35)` | SAI clock is divided by 35 | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L265) |
| `SAI_MCLKDIV_36` | `CFG0_MDIV(36)` | SAI clock is divided by 36 | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L266) |
| `SAI_MCLKDIV_37` | `CFG0_MDIV(37)` | SAI clock is divided by 37 | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L267) |
| `SAI_MCLKDIV_38` | `CFG0_MDIV(38)` | SAI clock is divided by 38 | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L268) |
| `SAI_MCLKDIV_39` | `CFG0_MDIV(39)` | SAI clock is divided by 39 | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L269) |
| `SAI_MCLKDIV_40` | `CFG0_MDIV(40)` | SAI clock is divided by 40 | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L270) |
| `SAI_MCLKDIV_41` | `CFG0_MDIV(41)` | SAI clock is divided by 41 | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L271) |
| `SAI_MCLKDIV_42` | `CFG0_MDIV(42)` | SAI clock is divided by 42 | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L272) |
| `SAI_MCLKDIV_43` | `CFG0_MDIV(43)` | SAI clock is divided by 43 | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L273) |
| `SAI_MCLKDIV_44` | `CFG0_MDIV(44)` | SAI clock is divided by 44 | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L274) |
| `SAI_MCLKDIV_45` | `CFG0_MDIV(45)` | SAI clock is divided by 45 | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L275) |
| `SAI_MCLKDIV_46` | `CFG0_MDIV(46)` | SAI clock is divided by 46 | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L276) |
| `SAI_MCLKDIV_47` | `CFG0_MDIV(47)` | SAI clock is divided by 47 | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L277) |
| `SAI_MCLKDIV_48` | `CFG0_MDIV(48)` | SAI clock is divided by 48 | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L278) |
| `SAI_MCLKDIV_49` | `CFG0_MDIV(49)` | SAI clock is divided by 49 | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L279) |
| `SAI_MCLKDIV_50` | `CFG0_MDIV(50)` | SAI clock is divided by 50 | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L280) |
| `SAI_MCLKDIV_51` | `CFG0_MDIV(51)` | SAI clock is divided by 51 | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L281) |
| `SAI_MCLKDIV_52` | `CFG0_MDIV(52)` | SAI clock is divided by 52 | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L282) |
| `SAI_MCLKDIV_53` | `CFG0_MDIV(53)` | SAI clock is divided by 53 | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L283) |
| `SAI_MCLKDIV_54` | `CFG0_MDIV(54)` | SAI clock is divided by 54 | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L284) |
| `SAI_MCLKDIV_55` | `CFG0_MDIV(55)` | SAI clock is divided by 55 | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L285) |
| `SAI_MCLKDIV_56` | `CFG0_MDIV(56)` | SAI clock is divided by 56 | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L286) |
| `SAI_MCLKDIV_57` | `CFG0_MDIV(57)` | SAI clock is divided by 57 | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L287) |
| `SAI_MCLKDIV_58` | `CFG0_MDIV(58)` | SAI clock is divided by 58 | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L288) |
| `SAI_MCLKDIV_59` | `CFG0_MDIV(59)` | SAI clock is divided by 59 | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L289) |
| `SAI_MCLKDIV_60` | `CFG0_MDIV(60)` | SAI clock is divided by 60 | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L290) |
| `SAI_MCLKDIV_61` | `CFG0_MDIV(61)` | SAI clock is divided by 61 | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L291) |
| `SAI_MCLKDIV_62` | `CFG0_MDIV(62)` | SAI clock is divided by 62 | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L292) |
| `SAI_MCLKDIV_63` | `CFG0_MDIV(63)` | SAI clock is divided by 63 | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L293) |
| `SAI_CLKDIV_BYPASS_OFF` | `((uint32_t)0x00000000U)` | clock divider ratio is applied to both primary and secondary divider logic | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L296) |
| `SAI_CLKDIV_BYPASS_ON` | `SAI_CFG0_BYPASS` | clock divider logic is bypassed | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L297) |
| `SAI_OUTPUT_WITH_SAIEN` | `((uint32_t)0x00000000U)` | SAI sub-block output driven only when SAIEN is set | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L300) |
| `SAI_OUTPUT_NOW` | `SAI_CFG0_ODRIV` | SAI sub-block output driven according to ODRIV setting | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L301) |
| `SAI_STEREO_MODE` | `((uint32_t)0x00000000U)` | stereo mode | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L304) |
| `SAI_MONO_MODE` | `SAI_CFG0_MONO` | mono mode | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L305) |
| `CFG0_SYNCMOD(regval)` | `(BITS(10,11)&((uint32_t)(regval) << 10U))` | — | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L308) |
| `SAI_SYNCMODE_ASYNC` | `CFG0_SYNCMOD(0)` | asynchronous with the other sub-block | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L309) |
| `SAI_SYNCMODE_OTHERBLOCK` | `CFG0_SYNCMOD(1)` | synchronous with the other sub-block | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L310) |
| `SAI_SYNCMODE_EXTERNALSAI` | `CFG0_SYNCMOD(2)` | synchronous with an external SAI audio sub-block | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L311) |
| `SAI_SAMPEDGE_FALLING` | `((uint32_t)0x00000000U)` | data sampled on SCK falling edge | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L314) |
| `SAI_SAMPEDGE_RISING` | `SAI_CFG0_SAMPEDGE` | data sampled on SCK rising edge | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L315) |
| `SAI_SHIFT_MSB` | `((uint32_t)0x00000000U)` | data is shifted with MSB first | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L318) |
| `SAI_SHIFT_LSB` | `SAI_CFG0_SHIFTDIR` | data is shifted with LSB first | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L319) |
| `CFG0_DW(regval)` | `(BITS(5,7)&((uint32_t)(regval) << 5U))` | — | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L322) |
| `SAI_DATAWIDTH_8BIT` | `CFG0_DW(2)` | SAI data width 8 bit | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L323) |
| `SAI_DATAWIDTH_10BIT` | `CFG0_DW(3)` | SAI data width 10 bit | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L324) |
| `SAI_DATAWIDTH_16BIT` | `CFG0_DW(4)` | SAI data width 16 bit | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L325) |
| `SAI_DATAWIDTH_20BIT` | `CFG0_DW(5)` | SAI data width 20 bit | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L326) |
| `SAI_DATAWIDTH_24BIT` | `CFG0_DW(6)` | SAI data width 24 bit | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L327) |
| `SAI_DATAWIDTH_32BIT` | `CFG0_DW(7)` | SAI data width 32 bit | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L328) |
| `CFG0_PROTOCOL(regval)` | `(BITS(2,3)&((uint32_t)(regval) << 2U))` | — | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L331) |
| `SAI_PROTOCOL_POLYMORPHIC` | `CFG0_PROTOCOL(0)` | polymorphic | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L332) |
| `SAI_PROTOCOL_SPDIF` | `CFG0_PROTOCOL(1)` | SPDIF | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L333) |
| `SAI_PROTOCOL_AC97` | `CFG0_PROTOCOL(2)` | AC97 | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L334) |
| `CFG0_OPERATING(regval)` | `(BITS(0,1)&((uint32_t)(regval) << 0U))` | — | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L337) |
| `SAI_MASTER_TRANSMITTER` | `CFG0_OPERATING(0)` | master transmitter | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L338) |
| `SAI_MASTER_RECEIVER` | `CFG0_OPERATING(1)` | master receiver | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L339) |
| `SAI_SLAVE_TRANSMITTER` | `CFG0_OPERATING(2)` | slave transmitter | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L340) |
| `SAI_SLAVE_RECEIVER` | `CFG0_OPERATING(3)` | slave receiver | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L341) |
| `CFG1_COMPANDER(regval)` | `(BITS(14,15)&((uint32_t)(regval) << 14U))` | — | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L344) |
| `SAI_COMPANDER_OFF` | `CFG1_COMPANDER(0)` | no compansion applies | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L345) |
| `SAI_COMPANDER_ULAW` | `CFG1_COMPANDER(2)` | u-law algorithm | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L346) |
| `SAI_COMPANDER_ALAW` | `CFG1_COMPANDER(3)` | A-law algorithm | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L347) |
| `SAI_COMPLEMENT_1S` | `((uint32_t)0x00000000U)` | data represented in 1's complement form | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L350) |
| `SAI_COMPLEMENT_2S` | `SAI_CFG1_CPLMOD` | data represented in 2's complement form | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L351) |
| `SAI_MUTESENT_0` | `((uint32_t)0x00000000U)` | 0 is sent via the serial data line when mute is on | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L354) |
| `SAI_MUTESENT_LASTFRAME` | `SAI_CFG1_MTVAL` | if SLOTNB is less or equals to two, last frame is sent via the serial data line | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L355) |
| `SAI_MUTE_OFF` | `((uint32_t)0x00000000U)` | mute mode off | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L358) |
| `SAI_MUTE_ON` | `SAI_CFG1_MT` | mute mode on | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L359) |
| `SAI_SDLINE_DRIVE` | `((uint32_t)0x00000000U)` | SD line output is driven entirely during the audio frame | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L362) |
| `SAI_SDLINE_RELEASE` | `SAI_CFG1_SDOM` | SD line output is released near inactive slots | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L363) |
| `CFG1_FFTH(regval)` | `(BITS(0,2)&((uint32_t)(regval) << 0U))` | — | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L366) |
| `SAI_FIFOTH_EMPTY` | `CFG1_FFTH(0)` | FIFO threshold empty | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L367) |
| `SAI_FIFOTH_QUARTER` | `CFG1_FFTH(1)` | FIFO threshold quarter full | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L368) |
| `SAI_FIFOTH_HALF` | `CFG1_FFTH(2)` | FIFO threshold half full | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L369) |
| `SAI_FIFOTH_THREE_QUARTER` | `CFG1_FFTH(3)` | FIFO threshold three quarter full | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L370) |
| `SAI_FIFOTH_FULL` | `CFG1_FFTH(4)` | FIFO threshold full | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L371) |
| `SAI_FS_OFFSET_BEGINNING` | `((uint32_t)0x00000000U)` | FS active edge asserted at the beginning of the first bit of the first slot | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L374) |
| `SAI_FS_OFFSET_ONEBITBEFORE` | `SAI_FCFG_FSOST` | FS active edge asserted one bit cycle before normal FS when FSOST is 0 | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L375) |
| `SAI_FS_POLARITY_LOW` | `((uint32_t)0x00000000U)` | FS low active polarity | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L378) |
| `SAI_FS_POLARITY_HIGH` | `SAI_FCFG_FSPL` | FS high active polarity | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L379) |
| `SAI_FS_FUNC_START` | `((uint32_t)0x00000000U)` | FS only defines frame start | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L382) |
| `SAI_FS_FUNC_START_CHANNEL` | `SAI_FCFG_FSFUNC` | FS define both frame start and channel number | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L383) |
| `SAI_SLOT_ACTIVE_NONE` | `((uint32_t)0x00000000U)` | all slot inactive | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L386) |
| `SAI_SLOT_ACTIVE_0` | `BIT(16)` | slot 0 active | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L387) |
| `SAI_SLOT_ACTIVE_1` | `BIT(17)` | slot 1 active | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L388) |
| `SAI_SLOT_ACTIVE_2` | `BIT(18)` | slot 2 active | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L389) |
| `SAI_SLOT_ACTIVE_3` | `BIT(19)` | slot 3 active | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L390) |
| `SAI_SLOT_ACTIVE_4` | `BIT(20)` | slot 4 active | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L391) |
| `SAI_SLOT_ACTIVE_5` | `BIT(21)` | slot 5 active | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L392) |
| `SAI_SLOT_ACTIVE_6` | `BIT(22)` | slot 6 active | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L393) |
| `SAI_SLOT_ACTIVE_7` | `BIT(23)` | slot 7 active | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L394) |
| `SAI_SLOT_ACTIVE_8` | `BIT(24)` | slot 8 active | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L395) |
| `SAI_SLOT_ACTIVE_9` | `BIT(25)` | slot 9 active | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L396) |
| `SAI_SLOT_ACTIVE_10` | `BIT(26)` | slot 10 active | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L397) |
| `SAI_SLOT_ACTIVE_11` | `BIT(27)` | slot 11 active | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L398) |
| `SAI_SLOT_ACTIVE_12` | `BIT(28)` | slot 12 active | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L399) |
| `SAI_SLOT_ACTIVE_13` | `BIT(29)` | slot 13 active | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L400) |
| `SAI_SLOT_ACTIVE_14` | `BIT(30)` | slot 14 active | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L401) |
| `SAI_SLOT_ACTIVE_15` | `BIT(31)` | slot 15 active | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L402) |
| `SAI_SLOT_ACTIVE_ALL` | `BITS(16,31)` | slot all active | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L403) |
| `SCFG_SW(regval)` | `(BITS(6,7)&((uint32_t)(regval) << 6U))` | — | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L406) |
| `SAI_SLOT_WIDTH_DATA` | `SCFG_SW(0)` | slot width equals data width | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L407) |
| `SAI_SLOT_WIDTH_16BIT` | `SCFG_SW(1)` | slot width of 16-bits | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L408) |
| `SAI_SLOT_WIDTH_32BIT` | `SCFG_SW(2)` | slot width of 32-bits | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L409) |
| `SAI_INT_OUERR` | `SAI_INTEN_OUERRIE` | FIFO overrun or underrun interrupt enable | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L412) |
| `SAI_INT_MTDET` | `SAI_INTEN_MTDETIE` | mute detection interrupt enable | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L413) |
| `SAI_INT_ERRCK` | `SAI_INTEN_ERRCKIE` | error clock interrupt enable | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L414) |
| `SAI_INT_FFREQ` | `SAI_INTEN_FFREQIE` | FIFO request interrupt enable | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L415) |
| `SAI_INT_ACNRDY` | `SAI_INTEN_ACNRDYIE` | audio codec not ready interrupt enable | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L416) |
| `SAI_INT_FSADET` | `SAI_INTEN_FSADETIE` | frame synchronization advanced detection interrupt enable | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L417) |
| `SAI_INT_FSPDET` | `SAI_INTEN_FSPDETIE` | frame synchronization postpone detection interrupt enable | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L418) |
| `SAI_FLAG_OUERR` | `SAI_STAT_OUERR` | FIFO overrun or underrun flag | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L421) |
| `SAI_FLAG_MTDET` | `SAI_STAT_MTDET` | mute detection flag | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L422) |
| `SAI_FLAG_ERRCK` | `SAI_STAT_ERRCK` | error clock flag | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L423) |
| `SAI_FLAG_FFREQ` | `SAI_STAT_FFREQ` | FIFO request flag | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L424) |
| `SAI_FLAG_ACNRDY` | `SAI_STAT_ACNRDY` | audio codec not ready flag | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L425) |
| `SAI_FLAG_FSADET` | `SAI_STAT_FSADET` | frame synchronization advanced detection flag | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L426) |
| `SAI_FLAG_FSPDET` | `SAI_STAT_FSPDET` | frame synchronization postpone detection flag | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L427) |
| `STAT_FFSTAT(regval)` | `(BITS(16,18)&((uint32_t)(regval) << 16U))` | — | \[430\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L430) |
| `SAI_FIFO_STAT_EMPTY` | `STAT_FFSTAT(0)` | FIFO status empty | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L431) |
| `SAI_FIFO_STAT_QUARTER` | `STAT_FFSTAT(1)` | receiver: empty < FIFO <= 1/4,  transmitter: empty <  FIFO < 1/4 | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L432) |
| `SAI_FIFO_STAT_HALF` | `STAT_FFSTAT(2)` | receiver: 1/4   < FIFO <= 1/2,  transmitter: 1/4   <= FIFO < 1/2 | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L433) |
| `SAI_FIFO_STAT_THREE_QUARTER` | `STAT_FFSTAT(3)` | receiver: 1/2   < FIFO <= 3/4,  transmitter: 1/2   <= FIFO < 3/4 | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L434) |
| `SAI_FIFO_STAT_NEARFULL` | `STAT_FFSTAT(4)` | receiver: 3/4   < FIFO <  full, transmitter: 3/4   <= FIFO < full | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L435) |
| `SAI_FIFO_STAT_FULL` | `STAT_FFSTAT(5)` | FIFO status full | \[436\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L436) |
| `SAI_PDM_MICROPHONE0_L` | `((uint32_t)0x00000000U)` | the group 0 left channel microphone | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L439) |
| `SAI_PDM_MICROPHONE0_R` | `((uint32_t)0x00000001U)` | the group 0 right channel microphone | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L440) |
| `SAI_PDM_MICROPHONE1_L` | `((uint32_t)0x00000002U)` | the group 1 left channel microphone | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L441) |
| `SAI_PDM_MICROPHONE1_R` | `((uint32_t)0x00000003U)` | the group 1 right channel microphone | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L442) |
| `SAI_PDM_MICROPHONE2_L` | `((uint32_t)0x00000004U)` | the group 2 left channel microphone | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L443) |
| `SAI_PDM_MICROPHONE2_R` | `((uint32_t)0x00000005U)` | the group 2 right channel microphone | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L444) |
| `SAI_PDM_MICROPHONE3_L` | `((uint32_t)0x00000006U)` | the group 3 left channel microphone | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L445) |
| `SAI_PDM_MICROPHONE3_R` | `((uint32_t)0x00000007U)` | the group 3 right channel microphone | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L446) |
| `SAI_BLOCK0` | `((uint32_t)0x00000000U)` | Block 0 | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L448) |
| `SAI_BLOCK1` | `((uint32_t)0x00000001U)` | Block 1 | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L449) |
| `NOT_SAI_FRAME_WIDTH(width)` | `(((width) < 1U) \|\| ((width) > 256U))` | invalid frame width | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L452) |
| `NOT_SAI_FRAME_SYNC_WIDTH(width)` | `(((width) < 1U) \|\| ((width) > 128U))` | invalid frame synchronization width | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L453) |
| `NOT_SAI_SLOT_NUMBER(number)` | `(((number) < 1U) \|\| ((number) > 16U))` | invalid slot number | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L454) |
| `NOT_SAI_DATA_OFFSET(offset)` | `((offset) > 31U)` | invalid data offset | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L455) |
| `NOT_SAI_MUTE_FRAME_COUNT(count)` | `((count) > 63U)` | invalid mute frame count | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L456) |
| `NOT_SAI_PDM_MICROPHONE_NUMBER(number)` | `(((number) != 2U) && ((number) != 4U) && ((number) != 6U) && ((number) != 8U))` | invalid PDM microphone number | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L457) |
| `NOT_SAI_PDM_MICROPHONE(microphone)` | `((microphone) > SAI_PDM_MICROPHONE3_R)` | invalid PDM microphone selection | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L459) |
| `NOT_SAI_PDM_DELAY(delay)` | `((delay) > 7U)` | invalid PDM microphone delay | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_sai.h#L460) |

## 类型定义

共 4 个 typedef 声明。

### 167 行

```c
typedef struct {
    uint32_t operating_mode;                                                        /*!< operating mode */
    uint32_t protocol;                                                              /*!< protocol selection */
    uint32_t data_width;                                                            /*!< data width */
    uint32_t shift_dir;                                                             /*!< shift direction */
    uint32_t sample_edge;                                                           /*!< sampling clock edge */
    uint32_t sync_mode;                                                             /*!< synchronization mode */
    uint32_t output_drive;                                                          /*!< output drive */
    uint32_t clk_div_bypass;                                                        /*!< clock divider logic bypass */
    uint32_t mclk_div;                                                              /*!< master clock divider ratio */
    uint32_t mclk_oversampling;                                                     /*!< the master clock oversampling rate */
    uint32_t mclk_enable;                                                           /*!< the master clock enable */
    uint32_t fifo_threshold;                                                        /*!< FIFO threshold */
} sai_parameter_struct;
```

### 183 行

```c
typedef struct {
    uint32_t frame_width;                                                           /*!< frame width */
    uint32_t frame_sync_width;                                                      /*!< frame synchronization active width */
    uint32_t frame_sync_function;                                                   /*!< frame synchronization function */
    uint32_t frame_sync_polarity;                                                   /*!< frame synchronization active polarity */
    uint32_t frame_sync_offset;                                                     /*!< frame synchronization offset */
} sai_frame_parameter_struct;
```

### 192 行

```c
typedef struct {
    uint32_t slot_number;                                                           /*!< slot number */
    uint32_t slot_width;                                                            /*!< slot width */
    uint32_t data_offset;                                                           /*!< data offset */
    uint32_t slot_active;                                                           /*!< slot activation vector */
} sai_slot_parameter_struct;
```

### 200 行

```c
typedef enum {
    FIFO_EMPTY  = 0U,                                                               /*!< empty */
    FIFO_EMPTY_TO_1_4_FULL,                                                         /*!< empty < fifo_level <= 1/4_full. */
    FIFO_1_4_FULL_TO_1_2_FULL,                                                      /*!< 1/4_full < fifo_level <= 1/2_full. */
    FIFO_1_2_FULL_TO_3_4_FULL,                                                      /*!< 1/2_full < fifo_level <= 3/4_full. */
    FIFO_3_4_FULL_TO_FULL,                                                          /*!< 3/4_full < fifo_level < full */
    FIFO_FULL                                                                       /*!< full */
} sai_fifo_state_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
