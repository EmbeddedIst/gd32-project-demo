# GD32H73X 75X MDMA API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_mdma.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h)。
- 实现文件：[gd32h73x_75x_mdma.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c)。

## 函数 API

提取到 38 个顶层函数声明/内联函数。

### `mdma_deinit`

```c
void mdma_deinit(void);
```

**说明：** deinitialize MDMA (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:491](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L491)；[gd32h73x_75x_mdma.c:57](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L57)。

### `mdma_channel_deinit`

```c
void mdma_channel_deinit(mdma_channel_enum channelx);
```

**说明：** deinitialize MDMA registers of a channel (API_ID(0x0002U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel is deinitialized only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:493](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L493)；[gd32h73x_75x_mdma.c:72](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L72)。

### `mdma_para_struct_init`

```c
void mdma_para_struct_init(mdma_parameter_struct *init_struct);
```

**说明：** initialize the MDMA single data mode parameters structure with the default values (API_ID(0x0003U))
**参数：**
- `init_struct` \\[out\\]: the initialization data needed to initialize MDMA channel
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:495](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L495)；[gd32h73x_75x_mdma.c:93](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L93)。

### `mdma_multi_block_para_struct_init`

```c
void mdma_multi_block_para_struct_init(mdma_multi_block_parameter_struct *block_init_struct);
```

**说明：** initialize the MDMA multi block transfer mode parameters structure with the default values (API_ID(0x0004U))
**参数：**
- `block_init_struct` \\[out\\]: the initialization data needed to initialize MDMA multi block transfer
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:497](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L497)；[gd32h73x_75x_mdma.c:132](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L132)。

### `mdma_link_node_para_struct_init`

```c
void mdma_link_node_para_struct_init(mdma_link_node_parameter_struct *node);
```

**说明：** initialize the MDMA link node configuration structure with the default values (API_ID(0x0005U))
**参数：**
- `node` \\[out\\]: the initialization data needed to initialize link node
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:499](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L499)；[gd32h73x_75x_mdma.c:155](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L155)。

### `mdma_init`

```c
void mdma_init(mdma_channel_enum channelx, mdma_parameter_struct *init_struct);
```

**说明：** initialize MDMA channel with MDMA parameter structure (API_ID(0x0006U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `init_struct` \\[in\\]: the data needed to initialize MDMA single data mode and the member values are shown as below:
  request: MDMA_REQUEST_DMA0_CH0_FTFIF, MDMA_REQUEST_DMA0_CH1_FTFIF, MDMA_REQUEST_DMA0_CH2_FTFIF,
  MDMA_REQUEST_DMA0_CH3_FTFIF, MDMA_REQUEST_DMA0_CH4_FTFIF, MDMA_REQUEST_DMA0_CH5_FTFIF, MDMA_REQUEST_DMA0_CH6_FTFIF,
  MDMA_REQUEST_DMA0_CH7_FTFIF, MDMA_REQUEST_DMA1_CH0_FTFIF, MDMA_REQUEST_DMA1_CH1_FTFIF, MDMA_REQUEST_DMA1_CH2_FTFIF,
  MDMA_REQUEST_DMA1_CH3_FTFIF, MDMA_REQUEST_DMA1_CH4_FTFIF, MDMA_REQUEST_DMA1_CH5_FTFIF, MDMA_REQUEST_DMA1_CH6_FTFIF,
  MDMA_REQUEST_DMA1_CH7_FTFIF, MDMA_REQUEST_OSPI0_FT, MDMA_REQUEST_OSPI0_TC, MDMA_REQUEST_OSPI1_FT,
  MDMA_REQUEST_OSPI1_TC, MDMA_REQUEST_SW, MDMA_REQUEST_TLI_INT (not applicable for GD32H75E), MDMA_REQUEST_IPA_CLUT_TRIG
  (not applicable for GD32H75E), MDMA_REQUEST_IPA_TC_TRIG (not applicable for GD32H75E), MDMA_REQUEST_IPA_TWM_TRIG (not
  applicable for GD32H75E), MDMA_REQUEST_SDIO0_DATA_END (not applicable for GD32H75E), MDMA_REQUEST_SDIO0_BUF_END (not
  applicable for GD32H75E), MDMA_REQUEST_SDIO0_CMD_END (not applicable for GD32H75E) trans_trig_mode:
  MDMA_BUFFER_TRANSFER, MDMA_BLOCK_TRANSFER, MDMA_MULTI_BLOCK_TRANSFER, MDMA_COMPLETE_TRANSFER priority:
  MDMA_PRIORITY_LOW, MDMA_PRIORITY_MEDIUM, MDMA_PRIORITY_HIGH, MDMA_PRIORITY_ULTRA_HIGH endianness:
  MDMA_LITTLE_ENDIANNESS, MDMA_BYTE_ENDIANNESS_EXCHANGE, MDMA_HALFWORD_ENDIANNESS_EXCHANGE,
  MDMA_WORD_ENDIANNESS_EXCHANGE source_inc: MDMA_SOURCE_INCREASE_DISABLE, MDMA_SOURCE_INCREASE_8BIT,
  MDMA_SOURCE_INCREASE_16BIT, MDMA_SOURCE_INCREASE_32BIT, MDMA_SOURCE_INCREASE_64BIT, MDMA_SOURCE_DECREASE_8BIT,
  MDMA_SOURCE_DECREASE_16BIT, MDMA_SOURCE_DECREASE_32BIT, MDMA_SOURCE_DECREASE_64BIT dest_inc:
  MDMA_DESTINATION_INCREASE_DISABLE, MDMA_DESTINATION_INCREASE_8BIT, MDMA_DESTINATION_INCREASE_16BIT,
  MDMA_DESTINATION_INCREASE_32BIT, MDMA_DESTINATION_INCREASE_64BIT, MDMA_DESTINATION_DECREASE_8BIT,
  MDMA_DESTINATION_DECREASE_16BIT, MDMA_DESTINATION_DECREASE_32BIT, MDMA_DESTINATION_DECREASE_64BIT source_data_size:
  MDMA_SOURCE_DATASIZE_8BIT, MDMA_SOURCE_DATASIZE_16BIT, MDMA_SOURCE_DATASIZE_32BIT, MDMA_SOURCE_DATASIZE_64BIT
  dest_data_size: MDMA_DESTINATION_DATASIZE_8BIT, MDMA_DESTINATION_DATASIZE_16BIT, MDMA_DESTINATION_DATASIZE_32BIT,
  MDMA_DESTINATION_DATASIZE_64BIT data_alignment: MDMA_DATAALIGN_PKEN, MDMA_DATAALIGN_RIGHT,
  MDMA_DATAALIGN_RIGHT_SIGNED, MDMA_DATAALIGN_LEFT buff_trans_len: the number of bytes to be transferred is
  (buff_trans_len+1), buff_trans_len ranges from 0 to 127 source_burst: MDMA_SOURCE_BURST_SINGLE,
  MDMA_SOURCE_BURST_2BEATS, MDMA_SOURCE_BURST_4BEATS, MDMA_SOURCE_BURST_8BEATS, MDMA_SOURCE_BURST_16BEATS,
  MDMA_SOURCE_BURST_32BEATS, MDMA_SOURCE_BURST_64BEATS, MDMA_SOURCE_BURST_128BEATS dest_burst:
  MDMA_DESTINATION_BURST_SINGLE, MDMA_DESTINATION_BURST_2BEATS, MDMA_DESTINATION_BURST_4BEATS,
  MDMA_DESTINATION_BURST_8BEATS, MDMA_DESTINATION_BURST_16BEATS, MDMA_DESTINATION_BURST_32BEATS,
  MDMA_DESTINATION_BURST_64BEATS, MDMA_DESTINATION_BURST_128BEATS mask_addr: mask address, ranges from 0x00000000 to
  0xFFFFFFFF mask_data: mask data, ranges from 0x00000000 to 0xFFFFFFFF source_addr: source address, ranges from
  0x00000000 to 0xFFFFFFFF destination_addr: destination address, ranges from 0x00000000 to 0xFFFFFFFF
  tbytes_num_in_block: transfer byte number of a block transfer, ranges from 0x00000000 to 0x0001FFFF source_bus:
  MDMA_SOURCE_AXI, MDMA_SOURCE_AHB_TCM destination_bus: MDMA_DESTINATION_AXI, MDMA_DESTINATION_AHB_TCM
  bufferable_write_mode: MDMA_BUFFERABLE_WRITE_ENABLE, MDMA_BUFFERABLE_WRITE_DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:501](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L501)；[gd32h73x_75x_mdma.c:217](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L217)。

### `mdma_buffer_block_mode_config`

```c
void mdma_buffer_block_mode_config(mdma_channel_enum channelx, uint32_t saddr, uint32_t daddr, uint32_t tbnum);
```

**说明：** configure MDMA buffer/block transfer mode (API_ID(0x0007U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `saddr` \\[in\\]: source address, ranges from 0x00000000 to 0xFFFFFFFF
- `daddr` \\[in\\]: destination address, ranges from 0x00000000 to 0xFFFFFFFF
- `tbnum` \\[in\\]: number of bytes to transfer, ranges from 0x00000000 to 0x00010000
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:503](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L503)；[gd32h73x_75x_mdma.c:301](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L301)。

### `mdma_multi_block_mode_config`

```c
void mdma_multi_block_mode_config(mdma_channel_enum channelx, uint32_t tbnum, mdma_multi_block_parameter_struct *block_init_struct);
```

**说明：** configure MDMA multi block transfer mode (API_ID(0x0008U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `tbnum` \\[in\\]: number of bytes to transfer in block, range from 0x00000000 to 0x00000FFF
- `block_init_struct` \\[in\\]: the data needed to initialize MDMA multi block mode, the member values are shown as
  below: block_num: multi block number, ranges from 0x00000000 to 0x00000FFF saddr_update_val: source address update
  value, ranges from 0x0000 to 0xFFFF dstaddr_update_val: destination address update value, ranges from 0x0000 to 0xFFFF
  saddr_update_dir: source address update direction, UPDATE_DIR_INCREASE, UPDATE_DIR_DECREASE dstaddr_update_dir:
  destination address update direction, UPDATE_DIR_INCREASE, UPDATE_DIR_DECREASE
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:505](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L505)；[gd32h73x_75x_mdma.c:333](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L333)。

### `mdma_node_create`

```c
void mdma_node_create(mdma_link_node_parameter_struct *node, mdma_multi_block_parameter_struct *block_init_struct, mdma_parameter_struct *init_struct);
```

**说明：** create MDMA link list node (API_ID(0x0009U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel is initialized only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `node` \\[out\\]: link node structure to create, members of the structure are shown as below: chxcfg_reg: channel
  configure register chxbtcfg_reg: channel block transfer configure register chxsaddr_reg: channel source address
  register chxdaddr_reg: channel destination address register chxmbaddru_reg: channel multi-block address update
  register chxladdr_reg: channel link address register chxctl1_reg: channel control register 1 chxmaddr_reg: channel
  mask address register chxmdata_reg: channel mask data register
- `block_init_struct` \\[in\\]: mdma muti block structure, members of the structure and the member values are shown as
  below: block_num: multi-block number, ranges from 0x00000000 to 0x00000FFF saddr_update_val: source address update
  value, ranges from 0x0000 to 0xFFFF dstaddr_update_val: destination address update value, ranges from 0x0000 to 0xFFFF
  saddr_update_dir: source address update direction, UPDATE_DIR_INCREASE, UPDATE_DIR_DECREASE dstaddr_update_dir:
  destination address update direction, UPDATE_DIR_INCREASE, UPDATE_DIR_DECREASE
- `init_struct` \\[in\\]: the data needed to initialize MDMA single data mode, members of the structure and the member
  values are shown as below: request: MDMA_REQUEST_x, x is the type of request trans_trig_mode: MDMA_BUFFER_TRANSFER,
  MDMA_BLOCK_TRANSFER, MDMA_MULTI_BLOCK_TRANSFER, MDMA_COMPLETE_TRANSFER priority: MDMA_PRIORITY_LOW,
  MDMA_PRIORITY_MEDIUM, MDMA_PRIORITY_HIGH, MDMA_PRIORITY_ULTRA_HIGH endianness: MDMA_LITTLE_ENDIANNESS,
  MDMA_BYTE_ENDIANNESS_EXCHANGE, MDMA_HALFWORD_ENDIANNESS_EXCHANGE, MDMA_WORD_ENDIANNESS_EXCHANGE source_inc:
  MDMA_SOURCE_INCREASE_DISABLE, MDMA_SOURCE_INCREASE_8BIT, MDMA_SOURCE_INCREASE_16BIT, MDMA_SOURCE_INCREASE_32BIT,
  MDMA_SOURCE_INCREASE_64BIT, MDMA_SOURCE_DECREASE_8BIT, MDMA_SOURCE_DECREASE_16BIT, MDMA_SOURCE_DECREASE_32BIT,
  MDMA_SOURCE_DECREASE_64BIT dest_inc: MDMA_DESTINATION_INCREASE_DISABLE, MDMA_DESTINATION_INCREASE_8BIT,
  MDMA_DESTINATION_INCREASE__16BIT, MDMA_DESTINATION_INCREASE_32BIT, MDMA_DESTINATION_INCREASE_64BIT,
  MDMA_DESTINATION_DECREASE_8BIT, MDMA_DESTINATION_DECREASE_16BIT, MDMA_DESTINATION_DECREASE_32BIT,
  MDMA_DESTINATION_DECREASE_64BIT source_data_size: MDMA_SOURCE_DATASIZE_8BIT, MDMA_SOURCE_DATASIZE_16BIT,
  MDMA_SOURCE_DATASIZE_32BIT, MDMA_SOURCE_DATASIZE_64BIT dest_data_size: MDMA_DESTINATION_DATASIZE_8BIT,
  MDMA_DESTINATION_DATASIZE_16BIT, MDMA_DESTINATION_DATASIZE_32BIT, MDMA_DESTINATION_DATASIZE_64BIT data_alignment:
  MDMA_DATAALIGN_PKEN, MDMA_DATAALIGN_RIGHT, MDMA_DATAALIGN_RIGHT_SIGNED, MDMA_DATAALIGN_LEFT buff_trans_len: the number
  of bytes to be transferred is (buff_trans_len+1), buff_trans_len ranges from 0 to 127 source_burst:
  MDMA_SOURCE_BURST_SINGLE, MDMA_SOURCE_BURST_2BEATS, MDMA_SOURCE_BURST_4BEATS, MDMA_SOURCE_BURST_8BEATS,
  MDMA_SOURCE_BURST_16BEATS, MDMA_SOURCE_BURST_32BEATS, MDMA_SOURCE_BURST_64BEATS, MDMA_SOURCE_BURST_128BEATS
  dest_burst: MDMA_DESTINATION_BURST_SINGLE, MDMA_DESTINATION_BURST_2BEATS, MDMA_DESTINATION_BURST_4BEATS,
  MDMA_DESTINATION_BURST_8BEATS, MDMA_DESTINATION_BURST_16BEATS, MDMA_DESTINATION_BURST_32BEATS,
  MDMA_DESTINATION_BURST_64BEATS, MDMA_DESTINATION_BURST_128BEATS mask_addr: mask address, ranges from 0x00000000 to
  0xFFFFFFFF mask_data: mask data, ranges from 0x00000000 to 0xFFFFFFFF source_addr: source address, ranges from
  0x00000000 to 0xFFFFFFFF destination_addr: destination address, ranges from 0x00000000 to 0xFFFFFFFF
  tbytes_num_in_block: transfer byte number of a block transfer, ranges from 0x00000000 to 0x0001FFFF source_bus:
  MDMA_SOURCE_AXI, MDMA_SOURCE_AHB_TCM destination_bus: MDMA_DESTINATION_AXI, MDMA_DESTINATION_AHB_TCM
  bufferable_write_mode: MDMA_BUFFERABLE_WRITE_ENABLE, MDMA_BUFFERABLE_WRITE_DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:507](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L507)；[gd32h73x_75x_mdma.c:425](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L425)。

### `mdma_node_add`

```c
void mdma_node_add(mdma_link_node_parameter_struct *pre_node, mdma_link_node_parameter_struct *new_node);
```

**说明：** MDMA add node to link list (API_ID(0x000AU))
**参数：**
- `pre_node` \\[in\\]: previous structure node pointer, members of the structure and the member values are shown as
  below: chxcfg_reg: channel configure register chxbtcfg_reg: channel block transfer configure register chxsaddr_reg:
  channel source address register chxdaddr_reg: channel destination address register chxmbaddru_reg: channel multi-block
  address update register chxladdr_reg: channel link address register chxctl1_reg: channel control register 1
  chxmaddr_reg: channel mask address register chxmdata_reg: channel mask data register
- `new_node` \\[in\\]: new node pointer, members of the structure and the member values are shown as below: chxcfg_reg:
  channel configure register chxbtcfg_reg: channel block transfer configure register chxsaddr_reg: channel source
  address register chxdaddr_reg: channel destination address register chxmbaddru_reg: channel multi-block address update
  register chxladdr_reg: channel link address register chxctl1_reg: channel control register 1 chxmaddr_reg: channel
  mask address register chxmdata_reg: channel mask data register
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:509](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L509)；[gd32h73x_75x_mdma.c:539](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L539)。

### `mdma_node_delete`

```c
ErrStatus mdma_node_delete(mdma_link_node_parameter_struct *pre_node, mdma_link_node_parameter_struct *unused_node);
```

**说明：** MDMA disconnect link list node (API_ID(0x000BU))
**参数：**
- `pre_node` \\[in\\]: previous structure node pointer, members of the structure and the member values are shown as
  below: chxcfg_reg: channel configure register chxbtcfg_reg: channel block transfer configure register chxsaddr_reg:
  channel source address register chxdaddr_reg: channel destination address register chxmbaddru_reg: channel multi-block
  address update register chxladdr_reg: channel link address register chxctl1_reg: channel control register 1
  chxmaddr_reg: channel mask address register chxmdata_reg: channel mask data register
- `unused_node` \\[in\\]: unused link list node pointer, members of the structure and the member values are shown as
  below: chxcfg_reg: channel configure register chxbtcfg_reg: channel block transfer configure register chxsaddr_reg:
  channel source address register chxdaddr_reg: channel destination address register chxmbaddru_reg: channel multi-block
  address update register chxladdr_reg: channel link address register chxctl1_reg: channel control register 1
  chxmaddr_reg: channel mask address register chxmdata_reg: channel mask data register
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_mdma.h:511](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L511)；[gd32h73x_75x_mdma.c:579](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L579)。

### `mdma_secure_mode_config`

```c
void mdma_secure_mode_config(mdma_channel_enum channelx, uint32_t mode);
```

**说明：** configure secure mode of a channel (API_ID(0x000CU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to set peripheral base address only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `mode` \\[in\\]: secure mode only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_SECURE_MODE_ENABLE: enable secure mode
  - 取值/补充：MDMA_SECURE_MODE_DISABLE: disable secure mode
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:515](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L515)；[gd32h73x_75x_mdma.c:616](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L616)。

### `mdma_destination_address_config`

```c
void mdma_destination_address_config(mdma_channel_enum channelx, uint32_t address);
```

**说明：** configure MDMA destination base address (API_ID(0x000DU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to set peripheral base address only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `address` \\[in\\]: destination base address, ranges from 0x00000000 to 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:517](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L517)；[gd32h73x_75x_mdma.c:631](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L631)。

### `mdma_source_address_config`

```c
void mdma_source_address_config(mdma_channel_enum channelx, uint32_t address);
```

**说明：** configure MDMA source base address (API_ID(0x000EU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to set Memory base address only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `address` \\[in\\]: source base address, ranges from 0x00000000 to 0xFFFFFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:519](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L519)；[gd32h73x_75x_mdma.c:645](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L645)。

### `mdma_destination_bus_config`

```c
void mdma_destination_bus_config(mdma_channel_enum channelx, uint32_t bus);
```

**说明：** configure MDMA destination bus (API_ID(0x000FU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to set bus only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `bus` \\[in\\]: destination bus
  - 取值/补充：MDMA_DESTINATION_AXI: destination bus is the system bus or AXI bus
  - 取值/补充：MDMA_DESTINATION_AHB_TCM: destination bus is AHB bus or TCM
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:521](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L521)；[gd32h73x_75x_mdma.c:661](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L661)。

### `mdma_source_bus_config`

```c
void mdma_source_bus_config(mdma_channel_enum channelx, uint32_t bus);
```

**说明：** configure MDMA source bus (API_ID(0x0010U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to set bus only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `bus` \\[in\\]: source bus
  - 取值/补充：MDMA_SOURCE_AXI: source bus is the system bus or AXI bus
  - 取值/补充：MDMA_SOURCE_AHB_TCM: source bus is AHB bus or TCM
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:523](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L523)；[gd32h73x_75x_mdma.c:678](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L678)。

### `mdma_priority_config`

```c
void mdma_priority_config(mdma_channel_enum channelx, uint32_t priority);
```

**说明：** configure priority level of MDMA channel (API_ID(0x0011U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `priority` \\[in\\]: priority level of this channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_PRIORITY_LOW: low priority
  - 取值/补充：MDMA_PRIORITY_MEDIUM: medium priority
  - 取值/补充：MDMA_PRIORITY_HIGH: high priority
  - 取值/补充：MDMA_PRIORITY_ULTRA_HIGH: ultra high priority
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:525](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L525)；[gd32h73x_75x_mdma.c:698](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L698)。

### `mdma_endianness_config`

```c
void mdma_endianness_config(mdma_channel_enum channelx, uint32_t endianness);
```

**说明：** configure endianness of MDMA channel (API_ID(0x0012U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `endianness` \\[in\\]: MDMA endianness only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_LITTLE_ENDIANNESS: little endianness preserve
  - 取值/补充：MDMA_BYTE_ENDIANNESS_EXCHANGE: exchange the order of the bytes in a half-word
  - 取值/补充：MDMA_HALFWORD_ENDIANNESS_EXCHANGE: exchange the order of the half-words in a word
  - 取值/补充：MDMA_WORD_ENDIANNESS_EXCHANGE: exchange the order of the words in a double word
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:527](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L527)；[gd32h73x_75x_mdma.c:719](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L719)。

### `mdma_alignment_config`

```c
void mdma_alignment_config(mdma_channel_enum channelx, uint32_t alignment);
```

**说明：** configure data alignment of MDMA channel (API_ID(0x0013U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `alignment` \\[in\\]: MDMA data alignment only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_DATAALIGN_PKEN: pack/unpack the source data to match the destination data size
  - 取值/补充：MDMA_DATAALIGN_RIGHT: right aligned, padded with 0s (default)
  - 取值/补充：MDMA_DATAALIGN_RIGHT_SIGNED: right aligned with sign extended, note: this mode is allowed only if the source
    data size is smaller than destination data size
  - 取值/补充：MDMA_DATAALIGN_LEFT: left aligned, padded with 0s in low bytes position when source data size smaller than
    destination data size, and only high byte of source is written when source data size larger than destination data
    size
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:529](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L529)；[gd32h73x_75x_mdma.c:748](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L748)。

### `mdma_source_burst_beats_config`

```c
void mdma_source_burst_beats_config(mdma_channel_enum channelx, uint32_t sbeat);
```

**说明：** configure transfer burst beats of source (API_ID(0x0014U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `sbeat` \\[in\\]: source transfer burst beats
  - 取值/补充：MDMA_SOURCE_BURST_SINGLE: single burst
  - 取值/补充：MDMA_SOURCE_BURST_2BEATS: 2-beat incrementing burst
  - 取值/补充：MDMA_SOURCE_BURST_4BEATS: 4-beat incrementing burst
  - 取值/补充：MDMA_SOURCE_BURST_8BEATS: 8-beat incrementing burst
  - 取值/补充：MDMA_SOURCE_BURST_16BEATS: 16-beat incrementing burst
  - 取值/补充：MDMA_SOURCE_BURST_32BEATS: 32-beat incrementing burst
  - 取值/补充：MDMA_SOURCE_BURST_64BEATS: 64-beat incrementing burst
  - 取值/补充：MDMA_SOURCE_BURST_128BEATS: 128-beat incrementing burst
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:531](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L531)；[gd32h73x_75x_mdma.c:780](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L780)。

### `mdma_destination_burst_beats_config`

```c
void mdma_destination_burst_beats_config(mdma_channel_enum channelx, uint32_t dbeat);
```

**说明：** configure transfer burst beats of destination (API_ID(0x0015U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `dbeat` \\[in\\]: destination transfer burst beats only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_DESTINATION_BURST_SINGLE: single burst
  - 取值/补充：MDMA_DESTINATION_BURST_2BEATS: 2-beat incrementing burst
  - 取值/补充：MDMA_DESTINATION_BURST_4BEATS: 4-beat incrementing burst
  - 取值/补充：MDMA_DESTINATION_BURST_8BEATS: 8-beat incrementing burst
  - 取值/补充：MDMA_DESTINATION_BURST_16BEATS: 16-beat incrementing burst
  - 取值/补充：MDMA_DESTINATION_BURST_32BEATS: 32-beat incrementing burst
  - 取值/补充：MDMA_DESTINATION_BURST_64BEATS: 64-beat incrementing burst
  - 取值/补充：MDMA_DESTINATION_BURST_128BEATS: 128-beat incrementing burst
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:533](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L533)；[gd32h73x_75x_mdma.c:805](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L805)。

### `mdma_source_width_config`

```c
void mdma_source_width_config(mdma_channel_enum channelx, uint32_t swidth);
```

**说明：** configure data size of source (API_ID(0x0016U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `swidth` \\[in\\]: source data size only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_SOURCE_DATASIZE_8BIT: data size of source is 8-bit
  - 取值/补充：MDMA_SOURCE_DATASIZE_16BIT: data size of source is 16-bit
  - 取值/补充：MDMA_SOURCE_DATASIZE_32BIT: data size of source is 32-bit
  - 取值/补充：MDMA_SOURCE_DATASIZE_64BIT: data size of source is 64-bit
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:535](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L535)；[gd32h73x_75x_mdma.c:826](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L826)。

### `mdma_destination_width_config`

```c
void mdma_destination_width_config(mdma_channel_enum channelx, uint32_t dwidth);
```

**说明：** configure data size of destination (API_ID(0x0017U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `dwidth` \\[in\\]: destination data size only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_DESTINATION_DATASIZE_8BIT: data size of destination is 8-bit
  - 取值/补充：MDMA_DESTINATION_DATASIZE_16BIT: data size of destination is 16-bit
  - 取值/补充：MDMA_DESTINATION_DATASIZE_32BIT: data size of destination is 32-bit
  - 取值/补充：MDMA_DESTINATION_DATASIZE_64BIT: data size of destination is 64-bit
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:537](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L537)；[gd32h73x_75x_mdma.c:847](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L847)。

### `mdma_source_increment_config`

```c
void mdma_source_increment_config(mdma_channel_enum channelx, uint32_t sinc);
```

**说明：** configure source address increment mode (API_ID(0x0018U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `sinc` \\[in\\]: source address increment mode only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_SOURCE_INCREASE_DISABLE: no increment
  - 取值/补充：MDMA_SOURCE_INCREASE_8BIT: source address is increased by 8-bit
  - 取值/补充：MDMA_SOURCE_INCREASE_16BIT: source address is increased by 16-bit
  - 取值/补充：MDMA_SOURCE_INCREASE_32BIT: source address is increased by 32-bit
  - 取值/补充：MDMA_SOURCE_INCREASE_64BIT: source address is increased by 64-bit
  - 取值/补充：MDMA_SOURCE_DECREASE_8BIT: source address is decreased by 8-bit
  - 取值/补充：MDMA_SOURCE_DECREASE_16BIT: source address is decreased by 16-bit
  - 取值/补充：MDMA_SOURCE_DECREASE_32BIT: source address is decreased by 32-bit
  - 取值/补充：MDMA_SOURCE_DECREASE_64BIT: source address is decreased by 64-bit
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:539](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L539)；[gd32h73x_75x_mdma.c:873](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L873)。

### `mdma_destination_increment_config`

```c
void mdma_destination_increment_config(mdma_channel_enum channelx, uint32_t dinc);
```

**说明：** configure destination address increment mode (API_ID(0x0019U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `dinc` \\[in\\]: destination address increment mode only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_DESTINATION_INCREASE_DISABLE: no increment
  - 取值/补充：MDMA_DESTINATION_INCREASE_8BIT: destination address is increased by 8-bit
  - 取值/补充：MDMA_DESTINATION_INCREASE_16BIT: destination address is increased by 16-bit
  - 取值/补充：MDMA_DESTINATION_INCREASE_32BIT: destination address is increased by 32-bit
  - 取值/补充：MDMA_DESTINATION_INCREASE_64BIT: destination address is increased by 64-bit
  - 取值/补充：MDMA_DESTINATION_DECREASE_8BIT: destination address is decreased by 8-bit
  - 取值/补充：MDMA_DESTINATION_DECREASE_16BIT: destination address is decreased by 16-bit
  - 取值/补充：MDMA_DESTINATION_DECREASE_32BIT: destination address is decreased by 32-bit
  - 取值/补充：MDMA_DESTINATION_DECREASE_64BIT: destination address is decreased by 64-bit
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:541](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L541)；[gd32h73x_75x_mdma.c:907](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L907)。

### `mdma_channel_bufferable_write_enable`

```c
void mdma_channel_bufferable_write_enable(mdma_channel_enum channelx);
```

**说明：** enable MDMA channel bufferable write mode (API_ID(0x001AU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:543](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L543)；[gd32h73x_75x_mdma.c:930](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L930)。

### `mdma_channel_bufferable_write_disable`

```c
void mdma_channel_bufferable_write_disable(mdma_channel_enum channelx);
```

**说明：** disable MDMA channel bufferable write mode (API_ID(0x001BU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:545](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L545)；[gd32h73x_75x_mdma.c:943](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L943)。

### `mdma_channel_software_request_enable`

```c
void mdma_channel_software_request_enable(mdma_channel_enum channelx);
```

**说明：** enable MDMA channel software request (API_ID(0x001CU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:547](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L547)；[gd32h73x_75x_mdma.c:956](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L956)。

### `mdma_channel_enable`

```c
void mdma_channel_enable(mdma_channel_enum channelx);
```

**说明：** enable MDMA channel (API_ID(0x001DU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:549](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L549)；[gd32h73x_75x_mdma.c:969](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L969)。

### `mdma_channel_disable`

```c
void mdma_channel_disable(mdma_channel_enum channelx);
```

**说明：** disable MDMA channel (API_ID(0x001EU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:551](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L551)；[gd32h73x_75x_mdma.c:982](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L982)。

### `mdma_transfer_error_direction_get`

```c
uint32_t mdma_transfer_error_direction_get(mdma_channel_enum channelx);
```

**说明：** get MDMA transfer error direction (API_ID(0x001FU))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- transfer error direction: MDMA_READ_ERROR or MDMA_WRITE_ERROR

定义位置：[gd32h73x_75x_mdma.h:553](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L553)；[gd32h73x_75x_mdma.c:995](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L995)。

### `mdma_transfer_error_address_get`

```c
uint32_t mdma_transfer_error_address_get(mdma_channel_enum channelx);
```

**说明：** get MDMA transfer error address (API_ID(0x0020U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
**返回值：**
- the low 7 bits of the transfer error address

定义位置：[gd32h73x_75x_mdma.h:555](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L555)；[gd32h73x_75x_mdma.c:1008](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1008)。

### `mdma_flag_get`

```c
FlagStatus mdma_flag_get(mdma_channel_enum channelx, uint32_t flag);
```

**说明：** get MDMA flag (API_ID(0x0021U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to clear flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `flag` \\[in\\]: specify get which flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_FLAG_ERR: transfer error flag
  - 取值/补充：MDMA_FLAG_CHTCF: channel transfer complete flag
  - 取值/补充：MDMA_FLAG_MBTCF: multi-block transfer complete flag
  - 取值/补充：MDMA_FLAG_BTCF: block transfer complete flag
  - 取值/补充：MDMA_FLAG_TCF: buffer transfer complete flag
  - 取值/补充：MDMA_FLAG_REQAF: request active flag
  - 取值/补充：MDMA_FLAG_LDTERR: link data transfer error flag in the last transfer of the channel
  - 取值/补充：MDMA_FLAG_MDTERR: mask data error flag
  - 取值/补充：MDMA_FLAG_ASERR: address and size error flag
  - 取值/补充：MDMA_FLAG_BZERR: block size error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_mdma.h:559](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L559)；[gd32h73x_75x_mdma.c:1033](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1033)。

### `mdma_flag_clear`

```c
void mdma_flag_clear(mdma_channel_enum channelx, uint32_t flag);
```

**说明：** clear MDMA flag (API_ID(0x0022U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to clear flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `flag` \\[in\\]: specify clear which flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_FLAG_ERR: transfer error flag
  - 取值/补充：MDMA_FLAG_CHTCF: channel transfer complete flag
  - 取值/补充：MDMA_FLAG_MBTCF: multi-block transfer complete flag
  - 取值/补充：MDMA_FLAG_BTCF: block transfer complete flag
  - 取值/补充：MDMA_FLAG_TCF: buffer transfer complete flag
  - 取值/补充：MDMA_FLAG_LDTERR: link data transfer error flag in the last transfer of the channel
  - 取值/补充：MDMA_FLAG_MDTERR: mask data error flag
  - 取值/补充：MDMA_FLAG_ASERR: address and size error flag
  - 取值/补充：MDMA_FLAG_BZERR: block size error flag
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:561](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L561)；[gd32h73x_75x_mdma.c:1084](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1084)。

### `mdma_interrupt_enable`

```c
void mdma_interrupt_enable(mdma_channel_enum channelx, uint32_t interrupt);
```

**说明：** enable MDMA interrupt (API_ID(0x0023U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `interrupt` \\[in\\]: specify which interrupt to enbale one or more parameters can be selected which are shown as below:
  - 取值/补充：MDMA_INT_ERR: transfer error interrupt
  - 取值/补充：MDMA_INT_CHTC: channel transfer complete interrupt
  - 取值/补充：MDMA_INT_MBTC: multi-block transfer complete interrupt
  - 取值/补充：MDMA_INT_BTC: block transfer complete interrupt
  - 取值/补充：MDMA_INT_TC: buffer transfer complete interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:563](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L563)；[gd32h73x_75x_mdma.c:1116](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1116)。

### `mdma_interrupt_disable`

```c
void mdma_interrupt_disable(mdma_channel_enum channelx, uint32_t interrupt);
```

**说明：** disable MDMA interrupt (API_ID(0x0024U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `interrupt` \\[in\\]: specify which interrupt to disbale one or more parameters can be selected which are shown as below:
  - 取值/补充：MDMA_INT_ERR: transfer error interrupt
  - 取值/补充：MDMA_INT_CHTC: channel transfer complete interrupt
  - 取值/补充：MDMA_INT_MBTC: multi-block transfer complete interrupt
  - 取值/补充：MDMA_INT_BTC: block transfer complete interrupt
  - 取值/补充：MDMA_INT_TC: buffer transfer complete interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:565](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L565)；[gd32h73x_75x_mdma.c:1136](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1136)。

### `mdma_interrupt_flag_get`

```c
FlagStatus mdma_interrupt_flag_get(mdma_channel_enum channelx, uint32_t int_flag);
```

**说明：** get MDMA interrupt flag (API_ID(0x0025U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to get flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `int_flag` \\[in\\]: specify get which flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_INT_FLAG_ERR: transfer error interrupt flag
  - 取值/补充：MDMA_INT_FLAG_CHTCF: channel transfer complete interrupt flag
  - 取值/补充：MDMA_INT_FLAG_MBTCF: multi-block transfer complete interrupt flag
  - 取值/补充：MDMA_INT_FLAG_BTCF: block transfer complete interrupt flag
  - 取值/补充：MDMA_INT_FLAG_TCF: buffer transfer complete interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_mdma.h:567](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L567)；[gd32h73x_75x_mdma.c:1156](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1156)。

### `mdma_interrupt_flag_clear`

```c
void mdma_interrupt_flag_clear(mdma_channel_enum channelx, uint32_t int_flag);
```

**说明：** clear MDMA interrupt flag (API_ID(0x0026U))
**参数：**
- `channelx` \\[in\\]: specify which MDMA channel to clear flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_CHx(x=0..15)
- `int_flag` \\[in\\]: specify clear which flag only one parameter can be selected which is shown as below:
  - 取值/补充：MDMA_INT_FLAG_ERR: transfer error interrupt flag
  - 取值/补充：MDMA_INT_FLAG_CHTCF: channel transfer complete interrupt flag
  - 取值/补充：MDMA_INT_FLAG_MBTCF: multi-block transfer complete interrupt flag
  - 取值/补充：MDMA_INT_FLAG_BTCF: block transfer complete interrupt flag
  - 取值/补充：MDMA_INT_FLAG_TCF: buffer transfer complete interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_mdma.h:569](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L569)；[gd32h73x_75x_mdma.c:1214](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_mdma.c#L1214)。

## 宏、寄存器与常量

共 237 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `MDMA` | `(MDMA_BASE)` | MDMA base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L41) |
| `MDMA_GINTF` | `REG32(MDMA + 0x00000000U)` | MDMA global interrupt flag register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L44) |
| `MDMA_CHXSTAT0(mdma_chx)` | `REG32(MDMA + 0x00000040U + (0x40U * (mdma_chx)))` | MDMA channel x status register 0 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L46) |
| `MDMA_CHXSTATC(mdma_chx)` | `REG32(MDMA + 0x00000044U + (0x40U * (mdma_chx)))` | MDMA channel x status clear register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L47) |
| `MDMA_CHXSTAT1(mdma_chx)` | `REG32(MDMA + 0x00000048U + (0x40U * (mdma_chx)))` | MDMA channel x status register 1 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L48) |
| `MDMA_CHXCTL0(mdma_chx)` | `REG32(MDMA + 0x0000004CU + (0x40U * (mdma_chx)))` | MDMA channel x control register 0 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L49) |
| `MDMA_CHXCFG(mdma_chx)` | `REG32(MDMA + 0x00000050U + (0x40U * (mdma_chx)))` | MDMA channel x configure register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L50) |
| `MDMA_CHXBTCFG(mdma_chx)` | `REG32(MDMA + 0x00000054U + (0x40U * (mdma_chx)))` | MDMA channel x block transfer configure register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L51) |
| `MDMA_CHXSADDR(mdma_chx)` | `REG32(MDMA + 0x00000058U + (0x40U * (mdma_chx)))` | MDMA channel x source address register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L52) |
| `MDMA_CHXDADDR(mdma_chx)` | `REG32(MDMA + 0x0000005CU + (0x40U * (mdma_chx)))` | MDMA channel x destination address register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L53) |
| `MDMA_CHXMBADDRU(mdma_chx)` | `REG32(MDMA + 0x00000060U + (0x40U * (mdma_chx)))` | MDMA channel x multi-block address update register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L54) |
| `MDMA_CHXLADDR(mdma_chx)` | `REG32(MDMA + 0x00000064U + (0x40U * (mdma_chx)))` | MDMA channel x link address register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L55) |
| `MDMA_CHXCTL1(mdma_chx)` | `REG32(MDMA + 0x00000068U + (0x40U * (mdma_chx)))` | MDMA channel x control register 1 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L56) |
| `MDMA_CHXMADDR(mdma_chx)` | `REG32(MDMA + 0x00000070U + (0x40U * (mdma_chx)))` | MDMA channel x mask address register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L57) |
| `MDMA_CHXMDATA(mdma_chx)` | `REG32(MDMA + 0x00000074U + (0x40U * (mdma_chx)))` | MDMA channel x mask data register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L58) |
| `MDMA_GINTF_GIF0` | `BIT(0)` | global interrupt flag of channel 0 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L62) |
| `MDMA_GINTF_GIF1` | `BIT(1)` | global interrupt flag of channel 1 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L63) |
| `MDMA_GINTF_GIF2` | `BIT(2)` | global interrupt flag of channel 2 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L64) |
| `MDMA_GINTF_GIF3` | `BIT(3)` | global interrupt flag of channel 3 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L65) |
| `MDMA_GINTF_GIF4` | `BIT(4)` | global interrupt flag of channel 4 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L66) |
| `MDMA_GINTF_GIF5` | `BIT(5)` | global interrupt flag of channel 5 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L67) |
| `MDMA_GINTF_GIF6` | `BIT(6)` | global interrupt flag of channel 6 | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L68) |
| `MDMA_GINTF_GIF7` | `BIT(7)` | global interrupt flag of channel 7 | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L69) |
| `MDMA_GINTF_GIF8` | `BIT(8)` | global interrupt flag of channel 8 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L70) |
| `MDMA_GINTF_GIF9` | `BIT(9)` | global interrupt flag of channel 9 | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L71) |
| `MDMA_GINTF_GIF10` | `BIT(10)` | global interrupt flag of channel 10 | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L72) |
| `MDMA_GINTF_GIF11` | `BIT(11)` | global interrupt flag of channel 11 | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L73) |
| `MDMA_GINTF_GIF12` | `BIT(12)` | global interrupt flag of channel 12 | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L74) |
| `MDMA_GINTF_GIF13` | `BIT(13)` | global interrupt flag of channel 13 | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L75) |
| `MDMA_GINTF_GIF14` | `BIT(14)` | global interrupt flag of channel 14 | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L76) |
| `MDMA_GINTF_GIF15` | `BIT(15)` | global interrupt flag of channel 15 | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L77) |
| `MDMA_CHXSTAT0_ERR` | `BIT(0)` | channel x transfer error flag | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L80) |
| `MDMA_CHXSTAT0_CHTCF` | `BIT(1)` | channel x channel transfer complete flag | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L81) |
| `MDMA_CHXSTAT0_MBTCF` | `BIT(2)` | channel x multi-block transfer complete flag | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L82) |
| `MDMA_CHXSTAT0_BTCF` | `BIT(3)` | channel x block transfer complete flag | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L83) |
| `MDMA_CHXSTAT0_TCF` | `BIT(4)` | channel x buffer transfer complete flag | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L84) |
| `MDMA_CHXSTAT0_REQAF` | `BIT(16)` | channel x request active flag | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L85) |
| `MDMA_CHXSTATC_ERRC` | `BIT(0)` | channel x transfer error flag clear | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L88) |
| `MDMA_CHXSTATC_CHTCFC` | `BIT(1)` | channel x channel transfer complete flag clear | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L89) |
| `MDMA_CHXSTATC_MBTCFC` | `BIT(2)` | channel x multi-block transfer complete flag clear | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L90) |
| `MDMA_CHXSTATC_BTCFC` | `BIT(3)` | channel x block transfer complete flag clear | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L91) |
| `MDMA_CHXSTATC_TCFC` | `BIT(4)` | channel x buffer transfer complete flag clear | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L92) |
| `MDMA_CHXSTAT1_ERRADDR` | `BITS(0,6)` | transfer error address | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L95) |
| `MDMA_CHXSTAT1_TERRD` | `BIT(7)` | transfer error direction | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L96) |
| `MDMA_CHXSTAT1_LDTERR` | `BIT(8)` | link data transfer error flag in the last transfer of the channel | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L97) |
| `MDMA_CHXSTAT1_MDTERR` | `BIT(9)` | mask data error flag | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L98) |
| `MDMA_CHXSTAT1_ASERR` | `BIT(10)` | address and size error flag | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L99) |
| `MDMA_CHXSTAT1_BZERR` | `BIT(11)` | block size error flag | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L100) |
| `MDMA_CHXCTL0_CHEN` | `BIT(0)` | channel enable | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L103) |
| `MDMA_CHXCTL0_ERRIE` | `BIT(1)` | transfer error interrupt enable | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L104) |
| `MDMA_CHXCTL0_CHTCIE` | `BIT(2)` | channel transfer complete interrupt enable | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L105) |
| `MDMA_CHXCTL0_MBTCIE` | `BIT(3)` | multi-block transfer complete interrupt enable | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L106) |
| `MDMA_CHXCTL0_BTCIE` | `BIT(4)` | block transfer complete interrupt enable | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L107) |
| `MDMA_CHXCTL0_TCIE` | `BIT(5)` | buffer transfer complete interrupt enable | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L108) |
| `MDMA_CHXCTL0_PRIO` | `BITS(6,7)` | priority level | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L109) |
| `MDMA_CHXCTL0_SMODEN` | `BIT(8)` | secure mode enable | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L110) |
| `MDMA_CHXCTL0_BES` | `BIT(12)` | byte endianess swapping in half word | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L111) |
| `MDMA_CHXCTL0_HWES` | `BIT(13)` | half word endianess swapping in word | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L112) |
| `MDMA_CHXCTL0_WES` | `BIT(14)` | word endianess swapping in double word | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L113) |
| `MDMA_CHXCTL0_SWREQ` | `BIT(16)` | software request | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L114) |
| `MDMA_CHXCFG_SIMOD` | `BITS(0,1)` | source increment mode | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L117) |
| `MDMA_CHXCFG_DIMOD` | `BITS(2,3)` | destination increment mode | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L118) |
| `MDMA_CHXCFG_SWIDTH` | `BITS(4,5)` | data size of source | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L119) |
| `MDMA_CHXCFG_DWIDTH` | `BITS(6,7)` | data size of destination | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L120) |
| `MDMA_CHXCFG_SIOS` | `BITS(8,9)` | offset size of source increment | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L121) |
| `MDMA_CHXCFG_DIOS` | `BITS(10,11)` | offset size of destination  increment | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L122) |
| `MDMA_CHXCFG_SBURST` | `BITS(12,14)` | transfer burst type of source | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L123) |
| `MDMA_CHXCFG_DBURST` | `BITS(15,17)` | transfer burst type of destination | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L124) |
| `MDMA_CHXCFG_BTLEN` | `BITS(18,24)` | buffer transfer length | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L125) |
| `MDMA_CHXCFG_PKEN` | `BIT(25)` | pack enable | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L126) |
| `MDMA_CHXCFG_PAMOD` | `BITS(26,27)` | padding and alignement mode | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L127) |
| `MDMA_CHXCFG_TRIGMOD` | `BITS(28,29)` | trigger mode | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L128) |
| `MDMA_CHXCFG_SWREQMOD` | `BIT(30)` | software request mode | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L129) |
| `MDMA_CHXCFG_BWMOD` | `BIT(31)` | bufferable write mode | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L130) |
| `MDMA_CHXBTCFG_TBNUM` | `BITS(0,16)` | transfer byte number in block | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L133) |
| `MDMA_CHXBTCFG_SADDRUM` | `BIT(18)` | multi-block source address update mode | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L134) |
| `MDMA_CHXBTCFG_DADDRUM` | `BIT(19)` | multi-block destination address update mode | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L135) |
| `MDMA_CHXBTCFG_BRNUM` | `BITS(20,31)` | multi-block number | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L136) |
| `MDMA_CHXSADDR_SADDR` | `BITS(0,31)` | source address | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L139) |
| `MDMA_CHXDADDR_DADDR` | `BITS(0,31)` | destination address | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L142) |
| `MDMA_CHXMBADDRU_SADDRUV` | `BITS(0,15)` | source address update value | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L145) |
| `MDMA_CHXMBADDRU_DADDRUV` | `BITS(16,31)` | destination address update value | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L146) |
| `MDMA_CHXLADDR_LADDR` | `BITS(0,31)` | link address | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L149) |
| `MDMA_CHXCTL1_TRIGSEL` | `BITS(0,5)` | trigger select | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L152) |
| `MDMA_CHXCTL1_SBSEL` | `BIT(16)` | source bus select | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L153) |
| `MDMA_CHXCTL1_DBSEL` | `BIT(17)` | destination bus select | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L154) |
| `MDMA_CHXMADDR_MADDR` | `BITS(0,31)` | mask address | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L157) |
| `MDMA_CHXMDATA_MDATA` | `BITS(0,31)` | mask data | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L160) |
| `CHXCTL1_TRIGSEL(regval)` | `(BITS(0,5) & ((uint32_t)(regval) << 0U))` | trigger select | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L237) |
| `MDMA_REQUEST_DMA0_CH0_FTFIF` | `CHXCTL1_TRIGSEL(0)` | MDMA hardware request is DMA0 channel 0 transfer complete flag | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L238) |
| `MDMA_REQUEST_DMA0_CH1_FTFIF` | `CHXCTL1_TRIGSEL(1)` | MDMA hardware request is DMA0 channel 1 transfer complete flag | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L239) |
| `MDMA_REQUEST_DMA0_CH2_FTFIF` | `CHXCTL1_TRIGSEL(2)` | MDMA hardware request is DMA0 channel 2 transfer complete flag | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L240) |
| `MDMA_REQUEST_DMA0_CH3_FTFIF` | `CHXCTL1_TRIGSEL(3)` | MDMA hardware request is DMA0 channel 3 transfer complete flag | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L241) |
| `MDMA_REQUEST_DMA0_CH4_FTFIF` | `CHXCTL1_TRIGSEL(4)` | MDMA hardware request is DMA0 channel 4 transfer complete flag | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L242) |
| `MDMA_REQUEST_DMA0_CH5_FTFIF` | `CHXCTL1_TRIGSEL(5)` | MDMA hardware request is DMA0 channel 5 transfer complete flag | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L243) |
| `MDMA_REQUEST_DMA0_CH6_FTFIF` | `CHXCTL1_TRIGSEL(6)` | MDMA hardware request is DMA0 channel 6 transfer complete flag | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L244) |
| `MDMA_REQUEST_DMA0_CH7_FTFIF` | `CHXCTL1_TRIGSEL(7)` | MDMA hardware request is DMA0 channel 7 transfer complete flag | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L245) |
| `MDMA_REQUEST_DMA1_CH0_FTFIF` | `CHXCTL1_TRIGSEL(8)` | MDMA hardware request is DMA1 channel 0 transfer complete flag | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L246) |
| `MDMA_REQUEST_DMA1_CH1_FTFIF` | `CHXCTL1_TRIGSEL(9)` | MDMA hardware request is DMA1 channel 1 transfer complete flag | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L247) |
| `MDMA_REQUEST_DMA1_CH2_FTFIF` | `CHXCTL1_TRIGSEL(10)` | MDMA hardware request is DMA1 channel 2 transfer complete flag | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L248) |
| `MDMA_REQUEST_DMA1_CH3_FTFIF` | `CHXCTL1_TRIGSEL(11)` | MDMA hardware request is DMA1 channel 3 transfer complete flag | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L249) |
| `MDMA_REQUEST_DMA1_CH4_FTFIF` | `CHXCTL1_TRIGSEL(12)` | MDMA hardware request is DMA1 channel 4 transfer complete flag | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L250) |
| `MDMA_REQUEST_DMA1_CH5_FTFIF` | `CHXCTL1_TRIGSEL(13)` | MDMA hardware request is DMA1 channel 5 transfer complete flag | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L251) |
| `MDMA_REQUEST_DMA1_CH6_FTFIF` | `CHXCTL1_TRIGSEL(14)` | MDMA hardware request is DMA1 channel 6 transfer complete flag | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L252) |
| `MDMA_REQUEST_DMA1_CH7_FTFIF` | `CHXCTL1_TRIGSEL(15)` | MDMA hardware request is DMA1 channel 7 transfer complete flag | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L253) |
| `MDMA_REQUEST_TLI_INT` | `CHXCTL1_TRIGSEL(16)` | MDMA hardware request is TLI interrupt flag | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L255) |
| `MDMA_REQUEST_OSPI0_FT` | `CHXCTL1_TRIGSEL(22)` | MDMA hardware request is OSPI0_FT | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L257) |
| `MDMA_REQUEST_OSPI0_TC` | `CHXCTL1_TRIGSEL(23)` | MDMA hardware request is OSPI0_TC | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L258) |
| `MDMA_REQUEST_IPA_CLUT_TRIG` | `CHXCTL1_TRIGSEL(24)` | MDMA hardware request is IPA_CLUT_TRIG | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L260) |
| `MDMA_REQUEST_IPA_TC_TRIG` | `CHXCTL1_TRIGSEL(25)` | MDMA hardware request is IPA_TC_TRIG | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L261) |
| `MDMA_REQUEST_IPA_TWM_TRIG` | `CHXCTL1_TRIGSEL(26)` | MDMA hardware request is IPA_TWM_TRIG | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L262) |
| `MDMA_REQUEST_SDIO0_DATA_END` | `CHXCTL1_TRIGSEL(29)` | MDMA hardware request is SDIO0_DATA_END signal | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L263) |
| `MDMA_REQUEST_SDIO0_BUF_END` | `CHXCTL1_TRIGSEL(30)` | MDMA hardware request is SDIO0_BUF_END signal | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L264) |
| `MDMA_REQUEST_SDIO0_CMD_END` | `CHXCTL1_TRIGSEL(31)` | MDMA hardware request is SDIO0_CMD_END signal | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L265) |
| `MDMA_REQUEST_OSPI1_FT` | `CHXCTL1_TRIGSEL(32)` | MDMA hardware request is OSPI1_FT | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L267) |
| `MDMA_REQUEST_OSPI1_TC` | `CHXCTL1_TRIGSEL(33)` | MDMA hardware request is OSPI1_TC | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L268) |
| `MDMA_REQUEST_SW` | `((uint32_t)0x40000000U)` | MDMA software request | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L269) |
| `CHCFG_TRIGMOD(regval)` | `(BITS(28,29) & ((uint32_t)(regval) << 28U))` | trigger mode | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L272) |
| `MDMA_BUFFER_TRANSFER` | `CHCFG_TRIGMOD(0)` | software request or hardware request triggers a buffer transfer | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L273) |
| `MDMA_BLOCK_TRANSFER` | `CHCFG_TRIGMOD(1)` | software request or hardware request triggers a block transfer | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L274) |
| `MDMA_MULTI_BLOCK_TRANSFER` | `CHCFG_TRIGMOD(2)` | software request or hardware request triggers a multi-block transfer | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L275) |
| `MDMA_COMPLETE_TRANSFER` | `CHCFG_TRIGMOD(3)` | software request or hardware request triggers a complete data transfer (for example, link mode) | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L276) |
| `CHCTL0_PRIO(regval)` | `(BITS(6,7) & ((uint32_t)(regval) << 6U))` | — | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L279) |
| `MDMA_PRIORITY_LOW` | `CHCTL0_PRIO(0)` | priority level: low | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L280) |
| `MDMA_PRIORITY_MEDIUM` | `CHCTL0_PRIO(1)` | priority level: medium | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L281) |
| `MDMA_PRIORITY_HIGH` | `CHCTL0_PRIO(2)` | priority level: high | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L282) |
| `MDMA_PRIORITY_ULTRA_HIGH` | `CHCTL0_PRIO(3)` | priority level: very high | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L283) |
| `MDMA_LITTLE_ENDIANNESS` | `((uint32_t)0x00000000U)` | little endianness | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L286) |
| `MDMA_BYTE_ENDIANNESS_EXCHANGE` | `((uint32_t)MDMA_CHXCTL0_BES)` | exchange the order of the bytes in a half-word | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L287) |
| `MDMA_HALFWORD_ENDIANNESS_EXCHANGE` | `((uint32_t)MDMA_CHXCTL0_HWES)` | exchange the order of the half-words in a word | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L288) |
| `MDMA_WORD_ENDIANNESS_EXCHANGE` | `((uint32_t)MDMA_CHXCTL0_WES)` | exchange the order of the words in a double word | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L289) |
| `CHCFG_SIMOD(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | source increased/decreased mode | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L292) |
| `CHCFG_SIOS(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | offset size of source increment | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L293) |
| `MDMA_SOURCE_INCREASE_DISABLE` | `CHCFG_SIMOD(0)` | no increment | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L294) |
| `MDMA_SOURCE_INCREASE_8BIT` | `(CHCFG_SIMOD(2) \| CHCFG_SIOS(0))` | source address is increased by 8-bit | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L295) |
| `MDMA_SOURCE_INCREASE_16BIT` | `(CHCFG_SIMOD(2) \| CHCFG_SIOS(1))` | source address is increased by 16-bit | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L296) |
| `MDMA_SOURCE_INCREASE_32BIT` | `(CHCFG_SIMOD(2) \| CHCFG_SIOS(2))` | source address is increased by 32-bit | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L297) |
| `MDMA_SOURCE_INCREASE_64BIT` | `(CHCFG_SIMOD(2) \| CHCFG_SIOS(3))` | source address is increased by 64-bit | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L298) |
| `MDMA_SOURCE_DECREASE_8BIT` | `(CHCFG_SIMOD(3) \| CHCFG_SIOS(0))` | source address is decreased by 8-bit | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L299) |
| `MDMA_SOURCE_DECREASE_16BIT` | `(CHCFG_SIMOD(3) \| CHCFG_SIOS(1))` | source address is decreased by 16-bit | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L300) |
| `MDMA_SOURCE_DECREASE_32BIT` | `(CHCFG_SIMOD(3) \| CHCFG_SIOS(2))` | source address is decreased by 32-bit | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L301) |
| `MDMA_SOURCE_DECREASE_64BIT` | `(CHCFG_SIMOD(3) \| CHCFG_SIOS(3))` | source address is decreased by 64-bit | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L302) |
| `CHCFG_DIMOD(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2U))` | destination increased/decreased mode | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L305) |
| `CHCFG_DIOS(regval)` | `(BITS(10,11) & ((uint32_t)(regval) << 10U))` | offset size of destination increment | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L306) |
| `MDMA_DESTINATION_INCREASE_DISABLE` | `CHCFG_DIMOD(0)` | no increment | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L307) |
| `MDMA_DESTINATION_INCREASE_8BIT` | `(CHCFG_DIMOD(2) \| CHCFG_DIOS(0))` | destination address is increased by 8-bit | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L308) |
| `MDMA_DESTINATION_INCREASE_16BIT` | `(CHCFG_DIMOD(2) \| CHCFG_DIOS(1))` | destination address is increased by 16-bit | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L309) |
| `MDMA_DESTINATION_INCREASE_32BIT` | `(CHCFG_DIMOD(2) \| CHCFG_DIOS(2))` | destination address is increased by 32-bit | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L310) |
| `MDMA_DESTINATION_INCREASE_64BIT` | `(CHCFG_DIMOD(2) \| CHCFG_DIOS(3))` | destination address is increased by 64-bit | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L311) |
| `MDMA_DESTINATION_DECREASE_8BIT` | `(CHCFG_DIMOD(3) \| CHCFG_DIOS(0))` | destination address is decreased by 8-bit | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L312) |
| `MDMA_DESTINATION_DECREASE_16BIT` | `(CHCFG_DIMOD(3) \| CHCFG_DIOS(1))` | destination address is decreased by 16-bit | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L313) |
| `MDMA_DESTINATION_DECREASE_32BIT` | `(CHCFG_DIMOD(3) \| CHCFG_DIOS(2))` | destination address is decreased by 32-bit | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L314) |
| `MDMA_DESTINATION_DECREASE_64BIT` | `(CHCFG_DIMOD(3) \| CHCFG_DIOS(3))` | destination address is decreased by 64-bit | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L315) |
| `CHCFG_SWIDTH(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | data size of source | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L318) |
| `MDMA_SOURCE_DATASIZE_8BIT` | `CHCFG_SWIDTH(0)` | data size of source is 8-bit | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L319) |
| `MDMA_SOURCE_DATASIZE_16BIT` | `CHCFG_SWIDTH(1)` | data size of source is 16-bit | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L320) |
| `MDMA_SOURCE_DATASIZE_32BIT` | `CHCFG_SWIDTH(2)` | data size of source is 32-bit | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L321) |
| `MDMA_SOURCE_DATASIZE_64BIT` | `CHCFG_SWIDTH(3)` | data size of source is 64-bit | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L322) |
| `CHCFG_DWIDTH(regval)` | `(BITS(6,7) & ((uint32_t)(regval) << 6U))` | data size of destination | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L325) |
| `MDMA_DESTINATION_DATASIZE_8BIT` | `CHCFG_DWIDTH(0)` | data size of destination is 8-bit | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L326) |
| `MDMA_DESTINATION_DATASIZE_16BIT` | `CHCFG_DWIDTH(1)` | data size of destination is 16-bit | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L327) |
| `MDMA_DESTINATION_DATASIZE_32BIT` | `CHCFG_DWIDTH(2)` | data size of destination is 32-bit | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L328) |
| `MDMA_DESTINATION_DATASIZE_64BIT` | `CHCFG_DWIDTH(3)` | data size of destination is 64-bit | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L329) |
| `CHCFG_PAMOD(regval)` | `(BITS(26,27) & ((uint32_t)(regval) << 26U))` | padding and alignement mode | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L332) |
| `MDMA_DATAALIGN_PKEN` | `((uint32_t)MDMA_CHXCFG_PKEN)` | pack/unpack the source data to match the destination data size | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L333) |
| `MDMA_DATAALIGN_RIGHT` | `CHCFG_PAMOD(0)` | right aligned, padded with 0s (default) | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L334) |
| `MDMA_DATAALIGN_RIGHT_SIGNED` | `CHCFG_PAMOD(1)` | right aligned with sign extended, note: this mode is allowed only if the source data size is smaller than destination data size | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L335) |
| `MDMA_DATAALIGN_LEFT` | `CHCFG_PAMOD(2)` | left aligned, padded with 0s in low bytes position when source data size smaller than destination data size, and only high byte of source is written when source data size larger than destination data size | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L336) |
| `CHCFG_SBURST(regval)` | `(BITS(12,14) & ((uint32_t)(regval) << 12U))` | transfer burst type of source | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L339) |
| `MDMA_SOURCE_BURST_SINGLE` | `CHCFG_SBURST(0)` | single burst | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L340) |
| `MDMA_SOURCE_BURST_2BEATS` | `CHCFG_SBURST(1)` | 2-beat incrementing burst | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L341) |
| `MDMA_SOURCE_BURST_4BEATS` | `CHCFG_SBURST(2)` | 4-beat incrementing burst | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L342) |
| `MDMA_SOURCE_BURST_8BEATS` | `CHCFG_SBURST(3)` | 8-beat incrementing burst | \[343\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L343) |
| `MDMA_SOURCE_BURST_16BEATS` | `CHCFG_SBURST(4)` | 16-beat incrementing burst | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L344) |
| `MDMA_SOURCE_BURST_32BEATS` | `CHCFG_SBURST(5)` | 32-beat incrementing burst | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L345) |
| `MDMA_SOURCE_BURST_64BEATS` | `CHCFG_SBURST(6)` | 64-beat incrementing burst | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L346) |
| `MDMA_SOURCE_BURST_128BEATS` | `CHCFG_SBURST(7)` | 128-beat incrementing burst | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L347) |
| `CHCFG_DBURST(regval)` | `(BITS(15,17) & ((uint32_t)(regval) << 15U))` | transfer burst type of destination | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L350) |
| `MDMA_DESTINATION_BURST_SINGLE` | `CHCFG_DBURST(0)` | single burst | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L351) |
| `MDMA_DESTINATION_BURST_2BEATS` | `CHCFG_DBURST(1)` | 2-beat incrementing burst | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L352) |
| `MDMA_DESTINATION_BURST_4BEATS` | `CHCFG_DBURST(2)` | 4-beat incrementing burst | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L353) |
| `MDMA_DESTINATION_BURST_8BEATS` | `CHCFG_DBURST(3)` | 8-beat incrementing burst | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L354) |
| `MDMA_DESTINATION_BURST_16BEATS` | `CHCFG_DBURST(4)` | 16-beat incrementing burst | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L355) |
| `MDMA_DESTINATION_BURST_32BEATS` | `CHCFG_DBURST(5)` | 32-beat incrementing burst | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L356) |
| `MDMA_DESTINATION_BURST_64BEATS` | `CHCFG_DBURST(6)` | 64-beat incrementing burst | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L357) |
| `MDMA_DESTINATION_BURST_128BEATS` | `CHCFG_DBURST(7)` | 128-beat incrementing burst | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L358) |
| `MDMA_SOURCE_AXI` | `((uint32_t)0x00000000U)` | source bus of channel x is the system bus or AXI bus | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L361) |
| `MDMA_SOURCE_AHB_TCM` | `MDMA_CHXCTL1_SBSEL` | source bus of channel x is AHB bus or TCM | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L362) |
| `MDMA_DESTINATION_AXI` | `((uint32_t)0x00000000U)` | destination bus of channel x is the system bus or AXI bus | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L365) |
| `MDMA_DESTINATION_AHB_TCM` | `MDMA_CHXCTL1_DBSEL` | destination bus of channel x is AHB bus or TCM | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L366) |
| `MDMA_READ_ERROR` | `((uint32_t)0x00000000U)` | read access error | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L369) |
| `MDMA_WRITE_ERROR` | `MDMA_CHXSTAT1_TERRD` | write access error | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L370) |
| `MDMA_BUFFERABLE_WRITE_DISABLE` | `((uint32_t)0x00000000U)` | diable bufferable write mode | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L373) |
| `MDMA_BUFFERABLE_WRITE_ENABLE` | `MDMA_CHXCFG_BWMOD` | enable bufferable write mode | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L374) |
| `MDMA_SECURE_MODE_DISABLE` | `((uint32_t)0x00000000U)` | diable secure mode | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L377) |
| `MDMA_SECURE_MODE_ENABLE` | `MDMA_CHXCTL0_SMODEN` | enable secure mode | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L378) |
| `STAT1_FLAG` | `BIT(31)` | flag to indicate that flag is in STAT1 register | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L381) |
| `MDMA_FLAG_ERR` | `MDMA_CHXSTAT0_ERR` | channel x transfer error flag | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L382) |
| `MDMA_FLAG_CHTCF` | `MDMA_CHXSTAT0_CHTCF` | channel x channel transfer complete flag | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L383) |
| `MDMA_FLAG_MBTCF` | `MDMA_CHXSTAT0_MBTCF` | channel x multi-block transfer complete flag | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L384) |
| `MDMA_FLAG_BTCF` | `MDMA_CHXSTAT0_BTCF` | channel x block transfer complete flag | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L385) |
| `MDMA_FLAG_TCF` | `MDMA_CHXSTAT0_TCF` | channel x buffer transfer complete flag | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L386) |
| `MDMA_FLAG_REQAF` | `MDMA_CHXSTAT0_REQAF` | channel x request active flag | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L387) |
| `MDMA_FLAG_LDTERR` | `(MDMA_CHXSTAT1_LDTERR \| STAT1_FLAG)` | link data transfer error flag in the last transfer of the channel | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L388) |
| `MDMA_FLAG_MDTERR` | `(MDMA_CHXSTAT1_MDTERR \| STAT1_FLAG)` | mask data error flag | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L389) |
| `MDMA_FLAG_ASERR` | `(MDMA_CHXSTAT1_ASERR \| STAT1_FLAG)` | address and size error flag | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L390) |
| `MDMA_FLAG_BZERR` | `(MDMA_CHXSTAT1_BZERR \| STAT1_FLAG)` | block size error flag | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L391) |
| `MDMA_INT_ERR` | `MDMA_CHXCTL0_ERRIE` | transfer error interrupt | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L394) |
| `MDMA_INT_CHTC` | `MDMA_CHXCTL0_CHTCIE` | channel transfer complete interrupt | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L395) |
| `MDMA_INT_MBTC` | `MDMA_CHXCTL0_MBTCIE` | multi-block transfer complete interrupt | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L396) |
| `MDMA_INT_BTC` | `MDMA_CHXCTL0_BTCIE` | block transfer complete interrupt | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L397) |
| `MDMA_INT_TC` | `MDMA_CHXCTL0_TCIE` | buffer transfer complete interrupt | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L398) |
| `MDMA_INT_FLAG_ERR` | `MDMA_CHXSTAT0_ERR` | transfer error interrupt flag | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L401) |
| `MDMA_INT_FLAG_CHTCF` | `MDMA_CHXSTAT0_CHTCF` | channel transfer complete interrupt flag | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L402) |
| `MDMA_INT_FLAG_MBTCF` | `MDMA_CHXSTAT0_MBTCF` | multi-block transfer complete interrupt flag | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L403) |
| `MDMA_INT_FLAG_BTCF` | `MDMA_CHXSTAT0_BTCF` | block transfer complete interrupt flag | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L404) |
| `MDMA_INT_FLAG_TCF` | `MDMA_CHXSTAT0_TCF` | buffer transfer complete interrupt flag | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L405) |
| `MDMA_REQUEST_HIGH` | `MDMA_REQUEST_OSPI1_TC` | — | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L410) |
| `NOT_MDMA_REQUEST(request)` | `(((MDMA_REQUEST_HIGH < (request)) && (MDMA_REQUEST_SW != (request))) \|\| (CHXCTL1_TRIGSEL(16U) == (request)) \|\| (CHXCTL1_TRIGSEL(17U) == (request)) \|\| (CHXCTL1_TRIGSEL(18U)...` | — | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L413) |
| `NOT_MDMA_REQUEST(request)` | `(((MDMA_REQUEST_HIGH < (request)) && (MDMA_REQUEST_SW != (request))) \|\| (CHXCTL1_TRIGSEL(17U) == (request)) \|\| (CHXCTL1_TRIGSEL(18U) == (request)) \|\| (CHXCTL1_TRIGSEL(19U)...` | — | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L420) |
| `NOT_MDMA_TRANS_TRIG(trans_trig_mode)` | `((MDMA_BUFFER_TRANSFER != (trans_trig_mode)) && (MDMA_BLOCK_TRANSFER != (trans_trig_mode)) && (MDMA_MULTI_BLOCK_TRANSFER != (trans_trig_mode)) && (MDMA_COMPLETE_TRANSFER != (tra...` | — | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L427) |
| `NOT_MDMA_ENDIANNESS(endianness)` | `((MDMA_LITTLE_ENDIANNESS != (endianness)) && (MDMA_BYTE_ENDIANNESS_EXCHANGE != (endianness)) && (MDMA_HALFWORD_ENDIANNESS_EXCHANGE != (endianness)) && (MDMA_WORD_ENDIANNESS_EXCH...` | — | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L431) |
| `NOT_MDMA_SOURCE_INC(source_inc)` | `((MDMA_SOURCE_INCREASE_DISABLE != (source_inc)) && (MDMA_SOURCE_INCREASE_8BIT != (source_inc)) && (MDMA_SOURCE_INCREASE_16BIT != (source_inc)) && (MDMA_SOURCE_INCREASE_32BIT != ...` | — | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L435) |
| `NOT_MDMA_DEST_INC(dest_inc)` | `((MDMA_DESTINATION_INCREASE_DISABLE != (dest_inc)) && (MDMA_DESTINATION_INCREASE_8BIT != (dest_inc)) && (MDMA_DESTINATION_INCREASE_16BIT != (dest_inc)) && (MDMA_DESTINATION_INCR...` | — | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L442) |
| `NOT_MDMA_DATA_ALIGN(data_alignment)` | `((MDMA_DATAALIGN_PKEN != (data_alignment)) && (MDMA_DATAALIGN_RIGHT != (data_alignment)) && (MDMA_DATAALIGN_RIGHT_SIGNED != (data_alignment)) && (MDMA_DATAALIGN_LEFT != (data_al...` | — | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L449) |
| `NOT_MDMA_BUFF_TRANS_LEN_HIGH` | `127U` | — | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L453) |
| `NOT_MDMA_BUFF_TRANS_LEN(buff_trans_len)` | `(NOT_MDMA_BUFF_TRANS_LEN_HIGH < (buff_trans_len))` | — | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L454) |
| `NOT_MDMA_TBYTES_NUM_HIGH` | `0x0001FFFFU` | — | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L457) |
| `NOT_MDMA_TBYTES_NUM(tbytes_num)` | `(NOT_MDMA_TBYTES_NUM_HIGH < (tbytes_num))` | — | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L458) |
| `NOT_MDMA_TBNUM_OF_BLOCK_TRANS_MODE_HIGH` | `0x10000U` | — | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L461) |
| `NOT_MDMA_TBNUM_OF_BLOCK_TRANS_MODE(tbnum)` | `(NOT_MDMA_TBNUM_OF_BLOCK_TRANS_MODE_HIGH < (tbnum))` | — | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L462) |
| `NOT_MDMA_TBNUM_OF_MULTI_BLOCK_TRANS_MODE_HIGH` | `0xFFFU` | — | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L465) |
| `NOT_MDMA_TBNUM_OF_MULTI_BLOCK_TRANS_MODE(tbnum)` | `(NOT_MDMA_TBNUM_OF_MULTI_BLOCK_TRANS_MODE_HIGH < (tbnum))` | — | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L466) |
| `NOT_MDMA_MULTI_BLOCK_NUM_HIGH` | `0xFFFU` | — | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L469) |
| `NOT_MDMA_MULTI_BLOCK_NUM(block_num)` | `(NOT_MDMA_MULTI_BLOCK_NUM_HIGH < (block_num))` | — | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L470) |
| `NOT_MDMA_FLAG(flag)` | `((MDMA_FLAG_ERR != (flag)) && (MDMA_FLAG_CHTCF != (flag)) && (MDMA_FLAG_MBTCF != (flag)) && (MDMA_FLAG_BTCF != (flag)) && (MDMA_FLAG_TCF != (flag)) && (MDMA_FLAG_REQAF != (flag)...` | — | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L473) |
| `NOT_MDMA_CLEAR_FLAG(flag)` | `((MDMA_FLAG_ERR != (flag)) && (MDMA_FLAG_CHTCF != (flag)) && (MDMA_FLAG_MBTCF != (flag)) && (MDMA_FLAG_BTCF != (flag)) && (MDMA_FLAG_TCF != (flag)) && (MDMA_FLAG_LDTERR != (flag...` | — | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_mdma.h#L480) |

## 类型定义

共 5 个 typedef 声明。

### 164 行

```c
typedef struct {            
    uint32_t request;                                                                                       /*!< specifies the MDMA request */
    uint32_t trans_trig_mode;                                                                               /*!< specifies the trigger transfer mode */
    uint32_t priority;                                                                                      /*!< specifies the software priority for the MDMA channelx */
    uint32_t endianness;                                                                                    /*!< specifies if the MDMA transactions preserve the little endianness */
    uint32_t source_inc;                                                                                    /*!< specifies the source increment mode */
    uint32_t dest_inc;                                                                                      /*!< specifies the destination increment mode */
    uint32_t source_data_size;                                                                              /*!< specifies the source data size */
    uint32_t dest_data_size;                                                                                /*!< specifies the destination data size */
    uint32_t data_alignment;                                                                                /*!< specifies the source to destination memory data packing/padding mode */
    uint32_t buff_trans_len;                                                                                /*!< specifies the buffer transfer length (number of bytes) */
    uint32_t source_burst;                                                                                  /*!< specifies the burst transfer configuration for the source memory transfers */
    uint32_t dest_burst;                                                                                    /*!< specifies the burst transfer configuration for the destination memory transfers */
    uint32_t mask_addr;                                                                                     /*!< mask address */
    uint32_t mask_data;                                                                                     /*!< mask data */
    uint32_t source_addr;                                                                                   /*!< specifies the source address */
    uint32_t destination_addr;                                                                              /*!< specifies the destination address */
    uint32_t tbytes_num_in_block;                                                                           /*!< specifies the transfer bytes number in a buffer or block transfer */
    uint32_t source_bus;                                                                                    /*!< specifies the source bus */
    uint32_t destination_bus;                                                                               /*!< specifies the destination bus */
    uint32_t bufferable_write_mode;                                                                         /*!< specifies the bufferable write mode */
} mdma_parameter_struct;
```

### 188 行

```c
typedef enum {
    UPDATE_DIR_INCREASE = 0,                                                                                /*!< MDMA address update increase */
    UPDATE_DIR_DECREASE = 1,                                                                                /*!< MDMA address update decrease */
} mdma_add_update_dir_enum;
```

### 194 行

```c
typedef struct {
    uint32_t block_num;                                                                                     /*!< multi-block number */
    uint16_t saddr_update_val;                                                                              /*!< source address update value */
    uint16_t dstaddr_update_val;                                                                            /*!< destination address update value */
    mdma_add_update_dir_enum saddr_update_dir;                                                              /*!< source address update direction */
    mdma_add_update_dir_enum dstaddr_update_dir;                                                            /*!< destination address update direction */
} mdma_multi_block_parameter_struct;
```

### 203 行

```c
typedef struct {
    __IO uint32_t chxcfg_reg;                                                                               /*!< channel x configure register */
    __IO uint32_t chxbtcfg_reg;                                                                             /*!< channel x block transfer configure register */
    __IO uint32_t chxsaddr_reg;                                                                             /*!< channel x source address register */
    __IO uint32_t chxdaddr_reg;                                                                             /*!< channel x destination address register */
    __IO uint32_t chxmbaddru_reg;                                                                           /*!< channel x multi-block address update register */
    __IO uint32_t chxladdr_reg;                                                                             /*!< channel x link address register */
    __IO uint32_t chxctl1_reg;                                                                              /*!< channel x control register 1 */
    __IO uint32_t reserved;                                                                                 /*!< channel x reserved register */
    __IO uint32_t chxmaddr_reg;                                                                             /*!< channel x mask address register */
    __IO uint32_t chxmdata_reg;                                                                             /*!< channel x mask data register */
} mdma_link_node_parameter_struct;
```

### 217 行

```c
typedef enum {
    MDMA_CH0 = 0,                                                                                           /*!< MDMA channel 0 */
    MDMA_CH1,                                                                                               /*!< MDMA channel 1 */
    MDMA_CH2,                                                                                               /*!< MDMA channel 2 */
    MDMA_CH3,                                                                                               /*!< MDMA channel 3 */
    MDMA_CH4,                                                                                               /*!< MDMA channel 4 */
    MDMA_CH5,                                                                                               /*!< MDMA channel 5 */
    MDMA_CH6,                                                                                               /*!< MDMA channel 6 */
    MDMA_CH7,                                                                                               /*!< MDMA channel 7 */
    MDMA_CH8,                                                                                               /*!< MDMA channel 8 */
    MDMA_CH9,                                                                                               /*!< MDMA channel 9 */
    MDMA_CH10,                                                                                              /*!< MDMA channel 10 */
    MDMA_CH11,                                                                                              /*!< MDMA channel 11 */
    MDMA_CH12,                                                                                              /*!< MDMA channel 12 */
    MDMA_CH13,                                                                                              /*!< MDMA channel 13 */
    MDMA_CH14,                                                                                              /*!< MDMA channel 14 */
    MDMA_CH15                                                                                               /*!< MDMA channel 15 */
} mdma_channel_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
