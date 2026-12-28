# GD32H73X 75X CAN API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_can.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h)。
- 实现文件：[gd32h73x_75x_can.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c)。

## 函数 API

提取到 57 个顶层函数声明/内联函数。

### `can_deinit`

```c
void can_deinit(uint32_t can_periph);
```

**说明：** deinitialize CAN (API_ID(0x0001U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1158](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1158)；[gd32h73x_75x_can.c:55](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L55)。

### `can_software_reset`

```c
ErrStatus can_software_reset(uint32_t can_periph);
```

**说明：** reset CAN internal state machines and CAN registers (API_ID(0x0002U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1160](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1160)；[gd32h73x_75x_can.c:82](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L82)。

### `can_init`

```c
ErrStatus can_init(uint32_t can_periph, can_parameter_struct *can_parameter_init);
```

**说明：** CAN module initialization (API_ID(0x0003U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `can_parameter_init` \\[in\\]: can parameter struct internal_counter_source: CAN_TIMER_SOURCE_BIT_CLOCK,
  CAN_TIMER_SOURCE_EXTERNAL_TIME_TICK self_reception: ENABLE, DISABLE mb_tx_order: CAN_TX_HIGH_PRIORITY_MB_FIRST,
  CAN_TX_LOW_NUM_MB_FIRST mb_tx_abort_enable: ENABLE, DISABLE local_priority_enable: ENABLE, DISABLE mb_rx_ide_rtr_type:
  CAN_IDE_RTR_COMPARED, CAN_IDE_RTR_FILTERED mb_remote_frame: CAN_GEN_REMOTE_RESPONSE_FRAME,
  CAN_STORE_REMOTE_REQUEST_FRAME rx_private_filter_queue_enable: ENABLE, DISABLE edge_filter_enable: ENABLE, DISABLE
  protocol_exception_enable: ENABLE, DISABLE rx_filter_order: CAN_RX_FILTER_ORDER_FIFO_FIRST,
  CAN_RX_FILTER_ORDER_MAILBOX_FIRST memory_size: CAN_MEMSIZE_1_UNIT, CAN_MEMSIZE_2_UNIT, CAN_MEMSIZE_3_UNIT,
  CAN_MEMSIZE_4_UNIT, CAN_MEMSIZE_5_UNIT, CAN_MEMSIZE_6_UNIT, CAN_MEMSIZE_7_UNIT, CAN_MEMSIZE_8_UNIT,
  CAN_MEMSIZE_9_UNIT, CAN_MEMSIZE_10_UNIT, CAN_MEMSIZE_11_UNIT, CAN_MEMSIZE_12_UNIT, CAN_MEMSIZE_13_UNIT,
  CAN_MEMSIZE_14_UNIT, CAN_MEMSIZE_15_UNIT, CAN_MEMSIZE_16_UNIT, CAN_MEMSIZE_17_UNIT, CAN_MEMSIZE_18_UNIT,
  CAN_MEMSIZE_19_UNIT, CAN_MEMSIZE_20_UNIT, CAN_MEMSIZE_21_UNIT, CAN_MEMSIZE_22_UNIT, CAN_MEMSIZE_23_UNIT,
  CAN_MEMSIZE_24_UNIT, CAN_MEMSIZE_25_UNIT, CAN_MEMSIZE_26_UNIT, CAN_MEMSIZE_27_UNIT, CAN_MEMSIZE_28_UNIT,
  CAN_MEMSIZE_29_UNIT, CAN_MEMSIZE_30_UNIT, CAN_MEMSIZE_31_UNIT, CAN_MEMSIZE_32_UNIT mb_public_filter: 0x00000000 ~
  0xFFFFFFFF prescaler: 1~1024 resync_jump_width: 1~32 prop_time_segment: 1~64 time_segment_1: 1~32 time_segment_2: 1~32
**返回值：**
- ERROR or SUCCESS
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1162](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1162)；[gd32h73x_75x_can.c:135](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L135)。

### `can_struct_para_init`

```c
void can_struct_para_init(can_struct_type_enum type, void *p_struct);
```

**说明：** initialize CAN parameter structure with a default value (API_ID(0x0004U))
**参数：**
- `type` \\[in\\]: the type of CAN parameter struct only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_INIT_STRUCT: the CAN initial struct
  - 取值/补充：CAN_FD_INIT_STRUCT: the CAN FD initial struct
  - 取值/补充：CAN_FIFO_INIT_STRUCT: the CAN FIFO initial struct
  - 取值/补充：CAN_PN_MODE_INIT_STRUCT: the CAN Pretended Networking mode initial struct
  - 取值/补充：CAN_PN_MODE_FILTER_STRUCT: the CAN Pretended Networking mode filter struct
  - 取值/补充：CAN_MDSC_STRUCT: mailbox descriptor strcut
  - 取值/补充：CAN_FDES_STRUCT: Rx fifo descriptor strcut
  - 取值/补充：CAN_FIFO_ID_FILTER_STRUCT: Rx fifo id filter strcut
  - 取值/补充：CAN_CRC_STRUCT: CRC strcut
  - 取值/补充：CAN_ERRCNT_STRUCT: error counter strcut
- `p_struct` \\[in\\]: the pointer of the specific struct
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1164](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1164)；[gd32h73x_75x_can.c:245](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L245)。

### `can_private_filter_config`

```c
void can_private_filter_config(uint32_t can_periph, uint32_t index, uint32_t filter_data);
```

**说明：** configure receive fifo/mailbox private filter (API_ID(0x0005U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index
- `filter_data` \\[in\\]: filter data to configure
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1166](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1166)；[gd32h73x_75x_can.c:379](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L379)。

### `can_operation_mode_enter`

```c
ErrStatus can_operation_mode_enter(uint32_t can_periph, can_operation_modes_enum mode);
```

**说明：** enter the corresponding mode (API_ID(0x0006U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `mode` \\[in\\]: the mode to enter only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_NORMAL_MODE: normal mode
  - 取值/补充：CAN_MONITOR_MODE: monitor mode
  - 取值/补充：CAN_LOOPBACK_SILENT_MODE: loopback mode
  - 取值/补充：CAN_INACTIVE_MODE: inactive mode
  - 取值/补充：CAN_DISABLE_MODE: disable mode
  - 取值/补充：CAN_PN_MODE: Pretended Networking mode
**返回值：**
- ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1170](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1170)；[gd32h73x_75x_can.c:407](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L407)。

### `can_operation_mode_get`

```c
can_operation_modes_enum can_operation_mode_get(uint32_t can_periph);
```

**说明：** get operation mode (API_ID(0x0007U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- can_operation_modes_enum

定义位置：[gd32h73x_75x_can.h:1172](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1172)；[gd32h73x_75x_can.c:486](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L486)。

### `can_inactive_mode_exit`

```c
ErrStatus can_inactive_mode_exit(uint32_t can_periph);
```

**说明：** exit inactive mode (API_ID(0x0008U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1174](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1174)；[gd32h73x_75x_can.c:521](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L521)。

### `can_pn_mode_exit`

```c
ErrStatus can_pn_mode_exit(uint32_t can_periph);
```

**说明：** exit Pretended Networking mode (API_ID(0x0009U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1176](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1176)；[gd32h73x_75x_can.c:549](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L549)。

### `can_fd_config`

```c
void can_fd_config(uint32_t can_periph, can_fd_parameter_struct *can_fd_para_init);
```

**说明：** can FD initialize (API_ID(0x000AU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `can_fd_para_init` \\[in\\]: can fd parameter struct iso_can_fd_enable: ENABLE, DISABLE bitrate_switch_enable: ENABLE,
  DISABLE mailbox_data_size: CAN_MAILBOX_DATA_SIZE_8_BYTES, CAN_MAILBOX_DATA_SIZE_16_BYTES,
  CAN_MAILBOX_DATA_SIZE_32_BYTES, CAN_MAILBOX_DATA_SIZE_64_BYTES tdc_enable: ENABLE, DISABLE tdc_offset: 0 ~ 31
  prescaler: 1~1024 resync_jump_width: 1~8 prop_time_segment: 0~31 time_segment_1: 1~8 time_segment_2: 1~8
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1180](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1180)；[gd32h73x_75x_can.c:585](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L585)。

### `can_bitrate_switch_enable`

```c
void can_bitrate_switch_enable(uint32_t can_periph);
```

**说明：** enable bit rate switching (API_ID(0x000BU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1182](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1182)；[gd32h73x_75x_can.c:633](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L633)。

### `can_bitrate_switch_disable`

```c
void can_bitrate_switch_disable(uint32_t can_periph);
```

**说明：** disable bit rate switching (API_ID(0x000CU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1184](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1184)；[gd32h73x_75x_can.c:644](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L644)。

### `can_tdc_get`

```c
uint32_t can_tdc_get(uint32_t can_periph);
```

**说明：** get transmitter delay compensation value (API_ID(0x000DU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- 0 - 0x3F

定义位置：[gd32h73x_75x_can.h:1186](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1186)；[gd32h73x_75x_can.c:655](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L655)。

### `can_tdc_enable`

```c
void can_tdc_enable(uint32_t can_periph);
```

**说明：** enable transmitter delay compensation (API_ID(0x000EU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1188](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1188)；[gd32h73x_75x_can.c:670](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L670)。

### `can_tdc_disable`

```c
void can_tdc_disable(uint32_t can_periph);
```

**说明：** disable transmitter delay compensation (API_ID(0x000FU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1190](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1190)；[gd32h73x_75x_can.c:681](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L681)。

### `can_rx_fifo_config`

```c
void can_rx_fifo_config(uint32_t can_periph, can_fifo_parameter_struct *can_fifo_para_init);
```

**说明：** configure rx FIFO (API_ID(0x0010U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `can_fifo_para_init` \\[in\\]: fifo parameter struct dma_enable: ENABLE, DISABLE filter_format_and_number:
  CAN_RXFIFO_FILTER_A_NUM_8, CAN_RXFIFO_FILTER_A_NUM_16, CAN_RXFIFO_FILTER_A_NUM_24, CAN_RXFIFO_FILTER_A_NUM_32,
  CAN_RXFIFO_FILTER_A_NUM_40, CAN_RXFIFO_FILTER_A_NUM_48, CAN_RXFIFO_FILTER_A_NUM_56, CAN_RXFIFO_FILTER_A_NUM_64,
  CAN_RXFIFO_FILTER_A_NUM_72, CAN_RXFIFO_FILTER_A_NUM_80, CAN_RXFIFO_FILTER_A_NUM_88, CAN_RXFIFO_FILTER_A_NUM_96,
  CAN_RXFIFO_FILTER_A_NUM_104, CAN_RXFIFO_FILTER_B_NUM_16, CAN_RXFIFO_FILTER_B_NUM_32, CAN_RXFIFO_FILTER_B_NUM_48,
  CAN_RXFIFO_FILTER_B_NUM_64, CAN_RXFIFO_FILTER_B_NUM_80, CAN_RXFIFO_FILTER_B_NUM_96, CAN_RXFIFO_FILTER_B_NUM_112,
  CAN_RXFIFO_FILTER_B_NUM_128, CAN_RXFIFO_FILTER_B_NUM_144, CAN_RXFIFO_FILTER_B_NUM_160, CAN_RXFIFO_FILTER_B_NUM_176,
  CAN_RXFIFO_FILTER_B_NUM_192, CAN_RXFIFO_FILTER_B_NUM_208, CAN_RXFIFO_FILTER_C_NUM_32, CAN_RXFIFO_FILTER_C_NUM_64,
  CAN_RXFIFO_FILTER_C_NUM_96, CAN_RXFIFO_FILTER_C_NUM_128, CAN_RXFIFO_FILTER_C_NUM_160, CAN_RXFIFO_FILTER_C_NUM_192,
  CAN_RXFIFO_FILTER_C_NUM_224, CAN_RXFIFO_FILTER_C_NUM_256, CAN_RXFIFO_FILTER_C_NUM_288, CAN_RXFIFO_FILTER_C_NUM_320,
  CAN_RXFIFO_FILTER_C_NUM_352, CAN_RXFIFO_FILTER_C_NUM_384, CAN_RXFIFO_FILTER_C_NUM_416, CAN_RXFIFO_FILTER_D
  fifo_public_filter: 0x00000000 ~ 0xFFFFFFFF
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1194](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1194)；[gd32h73x_75x_can.c:707](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L707)。

### `can_rx_fifo_filter_table_config`

```c
void can_rx_fifo_filter_table_config(uint32_t can_periph, can_rx_fifo_id_filter_struct id_filter_table[]);
```

**说明：** configure rx FIFO filter table (API_ID(0x0011U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `id_filter_table` \\[in\\]: id filter table struct remote_frame: CAN_DATA_FRAME_ACCEPTED, CAN_REMOTE_FRAME_ACCEPTED
  extended_frame: CAN_STANDARD_FRAME_ACCEPTED, CAN_EXTENDED_FRAME_ACCEPTED id: 11 bits for standard frame, 29 bits for
  extended frame
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1196](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1196)；[gd32h73x_75x_can.c:757](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L757)。

### `can_rx_fifo_read`

```c
void can_rx_fifo_read(uint32_t can_periph, can_rx_fifo_struct *rx_fifo);
```

**说明：** read rx FIFO data (API_ID(0x0012U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `rx_fifo` \\[out\\]: rx FIFO struct
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1198](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1198)；[gd32h73x_75x_can.c:876](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L876)。

### `can_rx_fifo_filter_matching_number_get`

```c
uint32_t can_rx_fifo_filter_matching_number_get(uint32_t can_periph);
```

**说明：** get rx FIFO filter matching number (API_ID(0x0013U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- filter number

定义位置：[gd32h73x_75x_can.h:1200](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1200)；[gd32h73x_75x_can.c:915](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L915)。

### `can_rx_fifo_clear`

```c
void can_rx_fifo_clear(uint32_t can_periph);
```

**说明：** clear rx FIFO (API_ID(0x0014U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1202](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1202)；[gd32h73x_75x_can.c:928](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L928)。

### `can_ram_address_get`

```c
uint32_t can_ram_address_get(uint32_t can_periph, uint32_t index);
```

**说明：** get mailbox RAM address (API_ID(0x0015U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index, 0-31
**返回值：**
- pointer to the mailbox address

定义位置：[gd32h73x_75x_can.h:1206](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1206)；[gd32h73x_75x_can.c:940](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L940)。

### `can_mailbox_config`

```c
void can_mailbox_config(uint32_t can_periph, uint32_t index, can_mailbox_descriptor_struct *mdpara);
```

**说明：** configure mailbox (API_ID(0x0016U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
- `mdpara` \\[in\\]: mailbox descriptor struct rtr: 0, 1 ide: 0, 1 id: 0 - 0x1FFFFFFF code: CAN_MB_RX_STATUS_INACTIVE,
  CAN_MB_RX_STATUS_FULL, CAN_MB_RX_STATUS_EMPTY, CAN_MB_RX_STATUS_OVERRUN, CAN_MB_RX_STATUS_RANSWER,
  CAN_MB_RX_STATUS_BUSY, CAN_MB_TX_STATUS_INACTIVE, CAN_MB_TX_STATUS_ABORT, CAN_MB_TX_STATUS_DATA data_bytes: 0 - 64
  data: point to the data esi: 0, 1 fdf: 0, 1 brs: 0, 1 prio: 0 - 7
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1208](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1208)；[gd32h73x_75x_can.c:985](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L985)。

### `can_mailbox_transmit_abort`

```c
void can_mailbox_transmit_abort(uint32_t can_periph, uint32_t index);
```

**说明：** abort mailbox transmit (API_ID(0x0017U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1210](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1210)；[gd32h73x_75x_can.c:1080](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1080)。

### `can_mailbox_transmit_inactive`

```c
void can_mailbox_transmit_inactive(uint32_t can_periph, uint32_t index);
```

**说明：** inactive transmit mailbox (API_ID(0x0018U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1212](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1212)；[gd32h73x_75x_can.c:1109](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1109)。

### `can_mailbox_receive_data_read`

```c
ErrStatus can_mailbox_receive_data_read(uint32_t can_periph, uint32_t index, can_mailbox_descriptor_struct *mdpara);
```

**说明：** read receive mailbox data (API_ID(0x0019U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
- `mdpara` \\[out\\]: mailbox descriptor struct
**返回值：**
- ERROR or SUCCESS
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_can.h:1214](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1214)；[gd32h73x_75x_can.c:1140](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1140)。

### `can_mailbox_receive_lock`

```c
void can_mailbox_receive_lock(uint32_t can_periph, uint32_t index);
```

**说明：** lock the receive mailbox (API_ID(0x001AU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1216](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1216)；[gd32h73x_75x_can.c:1212](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1212)。

### `can_mailbox_receive_unlock`

```c
void can_mailbox_receive_unlock(uint32_t can_periph);
```

**说明：** unlock the receive mailbox (API_ID(0x001BU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1218](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1218)；[gd32h73x_75x_can.c:1233](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1233)。

### `can_mailbox_receive_inactive`

```c
void can_mailbox_receive_inactive(uint32_t can_periph, uint32_t index);
```

**说明：** inactive the receive mailbox (API_ID(0x001CU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1220](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1220)；[gd32h73x_75x_can.c:1247](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1247)。

### `can_mailbox_code_get`

```c
uint32_t can_mailbox_code_get(uint32_t can_periph, uint32_t index);
```

**说明：** get mailbox code value (API_ID(0x001DU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: mailbox index(0~31) only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
**返回值：**
- mailbox code

定义位置：[gd32h73x_75x_can.h:1222](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1222)；[gd32h73x_75x_can.c:1276](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1276)。

### `can_error_counter_config`

```c
void can_error_counter_config(uint32_t can_periph, can_error_counter_struct *errcnt_struct);
```

**说明：** configure error counter (API_ID(0x001EU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `errcnt_struct` \\[in\\]: fd_data_phase_rx_errcnt: 0-255 fd_data_phase_tx_errcnt: 0-255 rx_errcnt: 0-255 tx_errcnt: 0-255
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1226](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1226)；[gd32h73x_75x_can.c:1303](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1303)。

### `can_error_counter_get`

```c
void can_error_counter_get(uint32_t can_periph, can_error_counter_struct *errcnt_struct);
```

**说明：** get error counter (API_ID(0x001FU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `errcnt_struct` \\[out\\]: fd_data_phase_rx_errcnt: 0-255 fd_data_phase_tx_errcnt: 0-255 rx_errcnt: 0-255 tx_errcnt: 0-255
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1228](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1228)；[gd32h73x_75x_can.c:1326](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1326)。

### `can_error_state_get`

```c
can_error_state_enum can_error_state_get(uint32_t can_periph);
```

**说明：** get error state indicator (API_ID(0x0020U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- CAN_ERROR_STATE_ACTIVE, CAN_ERROR_STATE_PASSIVE or CAN_ERROR_STATE_BUS_OFF

定义位置：[gd32h73x_75x_can.h:1230](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1230)；[gd32h73x_75x_can.c:1350](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1350)。

### `can_crc_get`

```c
void can_crc_get(uint32_t can_periph, can_crc_struct *crc_struct);
```

**说明：** get mailbox CRC value (API_ID(0x0021U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `crc_struct` \\[out\\]: classical_frm_mb_number: 0 - 0x1F classical_frm_transmitted_crc: 0 - 0x7FFF
  classical_fd_frm_mb_number: 0 - 0x1F classical_fd_frm_transmitted_crc: 0 - 0x1FFFFF
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1232](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1232)；[gd32h73x_75x_can.c:1374](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1374)。

### `can_pn_mode_config`

```c
void can_pn_mode_config(uint32_t can_periph, can_pn_mode_config_struct *pnmod_config);
```

**说明：** configure Pretended Networking mode parameter (API_ID(0x0022U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `pnmod_config` \\[in\\]: Pretended Networking mode config struct timeout_int: ENABLE, DISABLE match_int: ENABLE,
  DISABLE num_matches: 1 ~ 255 match_timeout: 0 ~ 0xFFFF frame_filter: CAN_PN_FRAME_FILTERING_ID,
  CAN_PN_FRAME_FILTERING_ID_DATA CAN_PN_FRAME_FILTERING_ID_NMM, CAN_PN_FRAME_FILTERING_ID_DATA_NMM id_filter:
  CAN_PN_ID_FILTERING_EXACT, CAN_PN_ID_FILTERING_GREATER CAN_PN_ID_FILTERING_SMALLER, CAN_PN_ID_FILTERING_RANGE
  data_filter: CAN_PN_DATA_FILTERING_EXACT, CAN_PN_DATA_FILTERING_GREATER CAN_PN_DATA_FILTERING_SMALLER,
  CAN_PN_DATA_FILTERING_RANGE
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1236](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1236)；[gd32h73x_75x_can.c:1409](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1409)。

### `can_pn_mode_filter_config`

```c
void can_pn_mode_filter_config(uint32_t can_periph, can_pn_mode_filter_struct *expect, can_pn_mode_filter_struct *filter);
```

**说明：** configure Pretended Networking mode filter (API_ID(0x0023U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `expect` \\[in\\]: Pretended Networking mode struct of expected wakeup frame rtr: SET, RESET ide: SET, RESET id:
  0~0x7FF | CAN_STANDARD, or 0~0x1FFFFFFF | CAN_EXTENDED dlc_high_threshold: 0~8 dlc_low_threshold: 0~8 payload\\[0\\]:
  0x00000000~0xFFFFFFFF payload\\[1\\]: 0x00000000~0xFFFFFFFF
- `filter` \\[in\\]: Pretended Networking mode struct of filter data remote_frame: SET, RESET extended_frame: SET, RESET
  id: 0~0x7FF | CAN_STANDARD, or 0~0x1FFFFFFF | CAN_EXTENDED. Used as id filter data, or id expected high threshold.
  payload\\[0\\]: 0x00000000~0xFFFFFFFF. Used as payload filter data, or payload expected high threshold.
  payload\\[1\\]: 0x00000000~0xFFFFFFFF. Used as payload filter data, or payload expected high threshold.
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1238](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1238)；[gd32h73x_75x_can.c:1457](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1457)。

### `can_pn_mode_num_of_match_get`

```c
int32_t can_pn_mode_num_of_match_get(uint32_t can_periph);
```

**说明：** get matching message counter of Pretended Networking mode (API_ID(0x0024U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- 0~255 or -1

定义位置：[gd32h73x_75x_can.h:1240](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1240)；[gd32h73x_75x_can.c:1541](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1541)。

### `can_pn_mode_data_read`

```c
void can_pn_mode_data_read(uint32_t can_periph, uint32_t index, can_mailbox_descriptor_struct *mdpara);
```

**说明：** get matching message (API_ID(0x0025U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `index` \\[in\\]: Pretended Networking mailbox index only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
- `mdpara` \\[out\\]: wakeup message information
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1242](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1242)；[gd32h73x_75x_can.c:1564](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1564)。

### `can_self_reception_enable`

```c
void can_self_reception_enable(uint32_t can_periph);
```

**说明：** enable self reception (API_ID(0x0026U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1246](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1246)；[gd32h73x_75x_can.c:1614](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1614)。

### `can_self_reception_disable`

```c
void can_self_reception_disable(uint32_t can_periph);
```

**说明：** disable self reception (API_ID(0x0027U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1248](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1248)；[gd32h73x_75x_can.c:1625](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1625)。

### `can_transmit_abort_enable`

```c
void can_transmit_abort_enable(uint32_t can_periph);
```

**说明：** enable transmit abort (API_ID(0x0028U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1250](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1250)；[gd32h73x_75x_can.c:1636](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1636)。

### `can_transmit_abort_disable`

```c
void can_transmit_abort_disable(uint32_t can_periph);
```

**说明：** disable transmit abort (API_ID(0x0029U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1252](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1252)；[gd32h73x_75x_can.c:1647](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1647)。

### `can_auto_busoff_recovery_enable`

```c
void can_auto_busoff_recovery_enable(uint32_t can_periph);
```

**说明：** enable auto bus off recovery mode (API_ID(0x002AU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1254](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1254)；[gd32h73x_75x_can.c:1658](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1658)。

### `can_auto_busoff_recovery_disable`

```c
void can_auto_busoff_recovery_disable(uint32_t can_periph);
```

**说明：** disable auto bus off recovery mode (API_ID(0x002BU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1256](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1256)；[gd32h73x_75x_can.c:1669](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1669)。

### `can_time_sync_enable`

```c
void can_time_sync_enable(uint32_t can_periph);
```

**说明：** enable time sync mode (API_ID(0x002CU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1258](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1258)；[gd32h73x_75x_can.c:1680](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1680)。

### `can_time_sync_disable`

```c
void can_time_sync_disable(uint32_t can_periph);
```

**说明：** disable time sync mode (API_ID(0x002DU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1260](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1260)；[gd32h73x_75x_can.c:1691](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1691)。

### `can_edge_filter_mode_enable`

```c
void can_edge_filter_mode_enable(uint32_t can_periph);
```

**说明：** enable edge filter mode (API_ID(0x002EU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1262](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1262)；[gd32h73x_75x_can.c:1702](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1702)。

### `can_edge_filter_mode_disable`

```c
void can_edge_filter_mode_disable(uint32_t can_periph);
```

**说明：** disable edge filter mode (API_ID(0x002FU))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1264](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1264)；[gd32h73x_75x_can.c:1713](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1713)。

### `can_ped_mode_enable`

```c
void can_ped_mode_enable(uint32_t can_periph);
```

**说明：** enable protocol exception detection mode (API_ID(0x0030U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1266](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1266)；[gd32h73x_75x_can.c:1724](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1724)。

### `can_ped_mode_disable`

```c
void can_ped_mode_disable(uint32_t can_periph);
```

**说明：** disable protocol exception detection mode (API_ID(0x0031U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1268](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1268)；[gd32h73x_75x_can.c:1735](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1735)。

### `can_arbitration_delay_bits_config`

```c
void can_arbitration_delay_bits_config(uint32_t can_periph, uint32_t delay_bits);
```

**说明：** configure arbitration delay bits (API_ID(0x0032U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `delay_bits` \\[in\\]: delay bits only one parameter can be selected which is shown as below:
  - 取值/补充：0 - 31
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1270](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1270)；[gd32h73x_75x_can.c:1749](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1749)。

### `can_bsp_mode_config`

```c
void can_bsp_mode_config(uint32_t can_periph, uint32_t sampling_mode);
```

**说明：** configure bit sampling mode (API_ID(0x0033U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `sampling_mode` \\[in\\]: bit sampling mode only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_BSP_MODE_ONE_SAMPLE: one sample for received bit
  - 取值/补充：CAN_BSP_MODE_THREE_SAMPLES: three samples for received bit
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1272](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1272)；[gd32h73x_75x_can.c:1765](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1765)。

### `can_flag_get`

```c
FlagStatus can_flag_get(uint32_t can_periph, can_flag_enum flag);
```

**说明：** get CAN flag (API_ID(0x0034U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `flag` \\[in\\]: CAN flags, refer to can_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_FLAG_CAN_PN: Pretended Networking state flag
  - 取值/补充：CAN_FLAG_SOFT_RST: software reset flag
  - 取值/补充：CAN_FLAG_ERR_SUMMARY: error summary flag
  - 取值/补充：CAN_FLAG_BUSOFF: bus off flag
  - 取值/补充：CAN_FLAG_RECEIVING: receiving state flag
  - 取值/补充：CAN_FLAG_TRANSMITTING: transmitting state flag
  - 取值/补充：CAN_FLAG_IDLE: IDLE state flag
  - 取值/补充：CAN_FLAG_RX_WARNING: receive warning flag
  - 取值/补充：CAN_FLAG_TX_WARNING: transmit warning flag
  - 取值/补充：CAN_FLAG_STUFF_ERR: stuff error flag
  - 取值/补充：CAN_FLAG_FORM_ERR: form error flag
  - 取值/补充：CAN_FLAG_CRC_ERR: CRC error flag
  - 取值/补充：CAN_FLAG_ACK_ERR: ACK error flag
  - 取值/补充：CAN_FLAG_BIT_DOMINANT_ERR: bit dominant error flag
  - 取值/补充：CAN_FLAG_BIT_RECESSIVE_ERR: bit recessive error flag
  - 取值/补充：CAN_FLAG_SYNC_ERR: synchronization flag
  - 取值/补充：CAN_FLAG_BUSOFF_RECOVERY: bus off recovery flag
  - 取值/补充：CAN_FLAG_ERR_SUMMARY_FD: fd error summary flag
  - 取值/补充：CAN_FLAG_ERR_OVERRUN: error overrun flag
  - 取值/补充：CAN_FLAG_STUFF_ERR_FD: stuff error in FD data phase flag
  - 取值/补充：CAN_FLAG_FORM_ERR_FD: form error in FD data phase flag
  - 取值/补充：CAN_FLAG_CRC_ERR_FD: CRC error in FD data phase flag
  - 取值/补充：CAN_FLAG_BIT_DOMINANT_ERR_FD: bit dominant error in FD data phase flag
  - 取值/补充：CAN_FLAG_BIT_RECESSIVE_ERR_FD: bit recessive error in FD data phase flag
  - 取值/补充：CAN_FLAG_MBx(x=0~31): mailbox x flag
  - 取值/补充：CAN_FLAG_FIFO_AVAILABLE: fifo available flag
  - 取值/补充：CAN_FLAG_FIFO_WARNING: fifo warning flag
  - 取值/补充：CAN_FLAG_FIFO_OVERFLOW: fifo overflow flag
  - 取值/补充：CAN_FLAG_WAKEUP_MATCH: Pretended Networking match flag
  - 取值/补充：CAN_FLAG_WAKEUP_TIMEOUT: Pretended Networking timeout wakeup flag
  - 取值/补充：CAN_FLAG_TDC_OUT_OF_RANGE: transmitter delay is out of compensation range flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_can.h:1276](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1276)；[gd32h73x_75x_can.c:1815](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1815)。

### `can_flag_clear`

```c
void can_flag_clear(uint32_t can_periph, can_flag_enum flag);
```

**说明：** clear CAN flag (API_ID(0x0035U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `flag` \\[in\\]: CAN flags, refer to can_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_FLAG_ERR_SUMMARY: error summary flag
  - 取值/补充：CAN_FLAG_BUSOFF: bus off flag
  - 取值/补充：CAN_FLAG_BUSOFF_RECOVERY: bus off recovery flag
  - 取值/补充：CAN_FLAG_ERR_SUMMARY_FD: fd error summary flag
  - 取值/补充：CAN_FLAG_ERR_OVERRUN: error overrun flag
  - 取值/补充：CAN_FLAG_MBx(x=0~31): mailbox x flag
  - 取值/补充：CAN_FLAG_FIFO_AVAILABLE: fifo available flag
  - 取值/补充：CAN_FLAG_FIFO_WARNING: fifo warning flag
  - 取值/补充：CAN_FLAG_FIFO_OVERFLOW: fifo overflow flag
  - 取值/补充：CAN_FLAG_WAKEUP_MATCH: Pretended Networking match flag
  - 取值/补充：CAN_FLAG_WAKEUP_TIMEOUT: Pretended Networking timeout wakeup flag
  - 取值/补充：CAN_FLAG_TDC_OUT_OF_RANGE: transmitter delay is out of compensation range flag
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1278](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1278)；[gd32h73x_75x_can.c:1847](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1847)。

### `can_interrupt_enable`

```c
ErrStatus can_interrupt_enable(uint32_t can_periph, can_interrupt_enum interrupt);
```

**说明：** enable CAN interrupt (API_ID(0x0036U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `interrupt` \\[in\\]: CAN interrupt, refer to can_interrupt_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_INT_ERR_SUMMARY: error interrupt
  - 取值/补充：CAN_INT_RX_WARNING: receive warning interrupt
  - 取值/补充：CAN_INT_TX_WARNING: transmit warning interrupt
  - 取值/补充：CAN_INT_BUSOFF: bus off interrupt
  - 取值/补充：CAN_INT_BUSOFF_RECOVERY: bus off recovery interrupt
  - 取值/补充：CAN_INT_ERR_SUMMARY_FD: fd error interrupt
  - 取值/补充：CAN_INT_MBx(x=0~31): mailbox x interrupt
  - 取值/补充：CAN_INT_FIFO_AVAILABLE: fifo available interrupt
  - 取值/补充：CAN_INT_FIFO_WARNING: fifo warning interrupt
  - 取值/补充：CAN_INT_FIFO_OVERFLOW: fifo overflow interrupt
  - 取值/补充：CAN_INT_WAKEUP_MATCH: Pretended Networking match interrupt
  - 取值/补充：CAN_INT_WAKEUP_TIMEOUT: Pretended Networking timeout wakeup interrupt
**返回值：**
- ERROR or SUCCESS

定义位置：[gd32h73x_75x_can.h:1280](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1280)；[gd32h73x_75x_can.c:1876](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1876)。

### `can_interrupt_disable`

```c
ErrStatus can_interrupt_disable(uint32_t can_periph, can_interrupt_enum interrupt);
```

**说明：** disable CAN interrupt (API_ID(0x0037U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `interrupt` \\[in\\]: CAN interrupt, refer to can_interrupt_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_INT_ERR_SUMMARY: error interrupt
  - 取值/补充：CAN_INT_RX_WARNING: receive warning interrupt
  - 取值/补充：CAN_INT_TX_WARNING: transmit warning interrupt
  - 取值/补充：CAN_INT_BUSOFF: bus off interrupt
  - 取值/补充：CAN_INT_BUSOFF_RECOVERY: bus off recovery interrupt
  - 取值/补充：CAN_INT_ERR_SUMMARY_FD: fd error interrupt
  - 取值/补充：CAN_INT_MBx(x=0~31): mailbox x interrupt
  - 取值/补充：CAN_INT_FIFO_AVAILABLE: fifo available interrupt
  - 取值/补充：CAN_INT_FIFO_WARNING: fifo warning interrupt
  - 取值/补充：CAN_INT_FIFO_OVERFLOW: fifo overflow interrupt
  - 取值/补充：CAN_INT_WAKEUP_MATCH: Pretended Networking match interrupt
  - 取值/补充：CAN_INT_WAKEUP_TIMEOUT: Pretended Networking timeout wakeup interrupt
**返回值：**
- ERROR or SUCCESS

定义位置：[gd32h73x_75x_can.h:1282](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1282)；[gd32h73x_75x_can.c:1920](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1920)。

### `can_interrupt_flag_get`

```c
FlagStatus can_interrupt_flag_get(uint32_t can_periph, can_interrupt_flag_enum int_flag);
```

**说明：** get CAN interrupt flag (API_ID(0x0038U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `int_flag` \\[in\\]: CAN interrupt flags, refer to can_interrupt_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_INT_FLAG_ERR_SUMMARY: error summary interrupt flag
  - 取值/补充：CAN_INT_FLAG_BUSOFF: bus off interrupt flag
  - 取值/补充：CAN_INT_FLAG_RX_WARNING: receive warning interrupt flag
  - 取值/补充：CAN_INT_FLAG_TX_WARNING: transmit warning interrupt flag
  - 取值/补充：CAN_INT_FLAG_BUSOFF_RECOVERY: bus off recovery interrupt flag
  - 取值/补充：CAN_INT_FLAG_ERR_SUMMARY_FD: fd error summary interrupt flag
  - 取值/补充：CAN_INT_FLAG_MBx(x=0~31): mailbox x interrupt flag
  - 取值/补充：CAN_INT_FLAG_FIFO_AVAILABLE: fifo available interrupt flag
  - 取值/补充：CAN_INT_FLAG_FIFO_WARNING: fifo warning interrupt flag
  - 取值/补充：CAN_INT_FLAG_FIFO_OVERFLOW: fifo overflow interrupt flag
  - 取值/补充：CAN_INT_FLAG_WAKEUP_MATCH: Pretended Networking match interrupt flag
  - 取值/补充：CAN_INT_FLAG_WAKEUP_TIMEOUT: Pretended Networking timeout wakeup interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_can.h:1284](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1284)；[gd32h73x_75x_can.c:1964](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1964)。

### `can_interrupt_flag_clear`

```c
void can_interrupt_flag_clear(uint32_t can_periph, can_interrupt_flag_enum int_flag);
```

**说明：** clear CAN interrupt flag (API_ID(0x0039U))
**参数：**
- `can_periph` \\[in\\]: CANx(x=0,1,2)
- `int_flag` \\[in\\]: CAN interrupt flags, refer to can_interrupt_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：CAN_INT_FLAG_ERR_SUMMARY: error summary interrupt flag
  - 取值/补充：CAN_INT_FLAG_BUSOFF: bus off interrupt flag
  - 取值/补充：CAN_INT_FLAG_RX_WARNING: receive warning interrupt flag
  - 取值/补充：CAN_INT_FLAG_TX_WARNING: transmit warning interrupt flag
  - 取值/补充：CAN_INT_FLAG_BUSOFF_RECOVERY: bus off recovery interrupt flag
  - 取值/补充：CAN_INT_FLAG_ERR_SUMMARY_FD: fd error summary interrupt flag
  - 取值/补充：CAN_INT_FLAG_MBx(x=0~31): mailbox x interrupt flag
  - 取值/补充：CAN_INT_FLAG_FIFO_AVAILABLE: fifo available interrupt flag
  - 取值/补充：CAN_INT_FLAG_FIFO_WARNING: fifo warning interrupt flag
  - 取值/补充：CAN_INT_FLAG_FIFO_OVERFLOW: fifo overflow interrupt flag
  - 取值/补充：CAN_INT_FLAG_WAKEUP_MATCH: Pretended Networking match interrupt flag
  - 取值/补充：CAN_INT_FLAG_WAKEUP_TIMEOUT: Pretended Networking timeout wakeup interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_can.h:1286](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1286)；[gd32h73x_75x_can.c:1996](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_can.c#L1996)。

## 宏、寄存器与常量

共 629 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CAN0` | `CAN_BASE` | CAN0 base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L41) |
| `CAN1` | `(CAN_BASE + 0x00001000U)` | CAN1 base address | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L42) |
| `CAN2` | `(CAN_BASE + 0x00002000U)` | CAN2 base address | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L43) |
| `CAN_RAM(canx)` | `((uint32_t)((canx) + 0x00000080U))` | can ram base address | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L44) |
| `CAN_PN_RAM(canx)` | `((uint32_t)((canx) + 0x00000B40U))` | Pretended Networking ram base address | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L45) |
| `CAN_CTL0(canx)` | `REG32((canx) + 0x00000000U)` | CAN control register 0 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L48) |
| `CAN_CTL1(canx)` | `REG32((canx) + 0x00000004U)` | CAN control register 1 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L49) |
| `CAN_TIMER(canx)` | `REG32((canx) + 0x00000008U)` | CAN timer register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L50) |
| `CAN_RMPUBF(canx)` | `REG32((canx) + 0x00000010U)` | CAN receive mailbox public filter register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L51) |
| `CAN_ERR0(canx)` | `REG32((canx) + 0x0000001CU)` | CAN error register 0 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L52) |
| `CAN_ERR1(canx)` | `REG32((canx) + 0x00000020U)` | CAN error register 1 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L53) |
| `CAN_INTEN(canx)` | `REG32((canx) + 0x00000028U)` | CAN interrupt enable register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L54) |
| `CAN_STAT(canx)` | `REG32((canx) + 0x00000030U)` | CAN status register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L55) |
| `CAN_CTL2(canx)` | `REG32((canx) + 0x00000034U)` | CAN control register 2 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L56) |
| `CAN_CRCC(canx)` | `REG32((canx) + 0x00000044U)` | CAN crc for classical frame register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L57) |
| `CAN_RFIFOPUBF(canx)` | `REG32((canx) + 0x00000048U)` | CAN receive fifo public filter register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L58) |
| `CAN_RFIFOIFMN(canx)` | `REG32((canx) + 0x0000004CU)` | CAN receive fifo identifier filter matching number register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L59) |
| `CAN_BT(canx)` | `REG32((canx) + 0x00000050U)` | CAN bit timing register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L60) |
| `CAN_RFIFOMPF0(canx)` | `REG32((canx) + 0x00000880U)` | CAN receive fifo / mailbox private filter 0 register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L61) |
| `CAN_RFIFOMPF1(canx)` | `REG32((canx) + 0x00000884U)` | CAN receive fifo / mailbox private filter 1 register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L62) |
| `CAN_RFIFOMPF2(canx)` | `REG32((canx) + 0x00000888U)` | CAN receive fifo / mailbox private filter 2 register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L63) |
| `CAN_RFIFOMPF3(canx)` | `REG32((canx) + 0x0000088CU)` | CAN receive fifo / mailbox private filter 3 register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L64) |
| `CAN_RFIFOMPF4(canx)` | `REG32((canx) + 0x00000890U)` | CAN receive fifo / mailbox private filter 4 register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L65) |
| `CAN_RFIFOMPF5(canx)` | `REG32((canx) + 0x00000894U)` | CAN receive fifo / mailbox private filter 5 register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L66) |
| `CAN_RFIFOMPF6(canx)` | `REG32((canx) + 0x00000898U)` | CAN receive fifo / mailbox private filter 6 register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L67) |
| `CAN_RFIFOMPF7(canx)` | `REG32((canx) + 0x0000089CU)` | CAN receive fifo / mailbox private filter 7 register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L68) |
| `CAN_RFIFOMPF8(canx)` | `REG32((canx) + 0x000008A0U)` | CAN receive fifo / mailbox private filter 8 register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L69) |
| `CAN_RFIFOMPF9(canx)` | `REG32((canx) + 0x000008A4U)` | CAN receive fifo / mailbox private filter 9 register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L70) |
| `CAN_RFIFOMPF10(canx)` | `REG32((canx) + 0x000008A8U)` | CAN receive fifo / mailbox private filter 10 register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L71) |
| `CAN_RFIFOMPF11(canx)` | `REG32((canx) + 0x000008ACU)` | CAN receive fifo / mailbox private filter 11 register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L72) |
| `CAN_RFIFOMPF12(canx)` | `REG32((canx) + 0x000008B0U)` | CAN receive fifo / mailbox private filter 12 register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L73) |
| `CAN_RFIFOMPF13(canx)` | `REG32((canx) + 0x000008B4U)` | CAN receive fifo / mailbox private filter 13 register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L74) |
| `CAN_RFIFOMPF14(canx)` | `REG32((canx) + 0x000008B8U)` | CAN receive fifo / mailbox private filter 14 register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L75) |
| `CAN_RFIFOMPF15(canx)` | `REG32((canx) + 0x000008BCU)` | CAN receive fifo / mailbox private filter 15 register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L76) |
| `CAN_RFIFOMPF16(canx)` | `REG32((canx) + 0x000008C0U)` | CAN receive fifo / mailbox private filter 16 register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L77) |
| `CAN_RFIFOMPF17(canx)` | `REG32((canx) + 0x000008C4U)` | CAN receive fifo / mailbox private filter 17 register | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L78) |
| `CAN_RFIFOMPF18(canx)` | `REG32((canx) + 0x000008C8U)` | CAN receive fifo / mailbox private filter 18 register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L79) |
| `CAN_RFIFOMPF19(canx)` | `REG32((canx) + 0x000008CCU)` | CAN receive fifo / mailbox private filter 19 register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L80) |
| `CAN_RFIFOMPF20(canx)` | `REG32((canx) + 0x000008D0U)` | CAN receive fifo / mailbox private filter 20 register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L81) |
| `CAN_RFIFOMPF21(canx)` | `REG32((canx) + 0x000008D4U)` | CAN receive fifo / mailbox private filter 21 register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L82) |
| `CAN_RFIFOMPF22(canx)` | `REG32((canx) + 0x000008D8U)` | CAN receive fifo / mailbox private filter 22 register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L83) |
| `CAN_RFIFOMPF23(canx)` | `REG32((canx) + 0x000008DCU)` | CAN receive fifo / mailbox private filter 23 register | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L84) |
| `CAN_RFIFOMPF24(canx)` | `REG32((canx) + 0x000008E0U)` | CAN receive fifo / mailbox private filter 24 register | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L85) |
| `CAN_RFIFOMPF25(canx)` | `REG32((canx) + 0x000008E4U)` | CAN receive fifo / mailbox private filter 25 register | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L86) |
| `CAN_RFIFOMPF26(canx)` | `REG32((canx) + 0x000008E8U)` | CAN receive fifo / mailbox private filter 26 register | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L87) |
| `CAN_RFIFOMPF27(canx)` | `REG32((canx) + 0x000008ECU)` | CAN receive fifo / mailbox private filter 27 register | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L88) |
| `CAN_RFIFOMPF28(canx)` | `REG32((canx) + 0x000008F0U)` | CAN receive fifo / mailbox private filter 28 register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L89) |
| `CAN_RFIFOMPF29(canx)` | `REG32((canx) + 0x000008F4U)` | CAN receive fifo / mailbox private filter 29 register | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L90) |
| `CAN_RFIFOMPF30(canx)` | `REG32((canx) + 0x000008F8U)` | CAN receive fifo / mailbox private filter 30 register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L91) |
| `CAN_RFIFOMPF31(canx)` | `REG32((canx) + 0x000008FCU)` | CAN receive fifo / mailbox private filter 31 register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L92) |
| `CAN_PN_CTL0(canx)` | `REG32((canx) + 0x00000B00U)` | Pretended Networking mode control register 0 | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L93) |
| `CAN_PN_TO(canx)` | `REG32((canx) + 0x00000B04U)` | Pretended Networking mode timeout register | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L94) |
| `CAN_PN_STAT(canx)` | `REG32((canx) + 0x00000B08U)` | Pretended Networking mode status register | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L95) |
| `CAN_PN_EID0(canx)` | `REG32((canx) + 0x00000B0CU)` | Pretended Networking mode expected identifier 0 register | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L96) |
| `CAN_PN_EDLC(canx)` | `REG32((canx) + 0x00000B10U)` | Pretended Networking mode expected dlc register | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L97) |
| `CAN_PN_EDL0(canx)` | `REG32((canx) + 0x00000B14U)` | Pretended Networking mode expected data low 0 register | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L98) |
| `CAN_PN_EDL1(canx)` | `REG32((canx) + 0x00000B18U)` | Pretended Networking mode expected data low 1 register | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L99) |
| `CAN_PN_IFEID1(canx)` | `REG32((canx) + 0x00000B1CU)` | Pretended Networking mode identifier filter / expected identifier 1 register | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L100) |
| `CAN_PN_DF0EDH0(canx)` | `REG32((canx) + 0x00000B20U)` | Pretended Networking mode data 0 filter / expected data high 0 register | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L101) |
| `CAN_PN_DF1EDH1(canx)` | `REG32((canx) + 0x00000B24U)` | Pretended Networking mode data 1 filter / expected data high 1 register | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L102) |
| `CAN_PN_RWM0CS(canx)` | `REG32((canx) + 0x00000B40U)` | Pretended Networking mode received wakeup mailbox 0 control status information register | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L103) |
| `CAN_PN_RWM0I(canx)` | `REG32((canx) + 0x00000B44U)` | Pretended Networking mode received wakeup mailbox 0 identifier register | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L104) |
| `CAN_PN_RWM0D0(canx)` | `REG32((canx) + 0x00000B48U)` | Pretended Networking mode received wakeup mailbox 0 data 0 register | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L105) |
| `CAN_PN_RWM0D1(canx)` | `REG32((canx) + 0x00000B4CU)` | Pretended Networking mode received wakeup mailbox 0 data 1 register | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L106) |
| `CAN_PN_RWM1CS(canx)` | `REG32((canx) + 0x00000B50U)` | Pretended Networking mode received wakeup mailbox 1 control status information register | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L107) |
| `CAN_PN_RWM1I(canx)` | `REG32((canx) + 0x00000B54U)` | Pretended Networking mode received wakeup mailbox 1 identifier register | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L108) |
| `CAN_PN_RWM1D0(canx)` | `REG32((canx) + 0x00000B58U)` | Pretended Networking mode received wakeup mailbox 1 data 0 register | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L109) |
| `CAN_PN_RWM1D1(canx)` | `REG32((canx) + 0x00000B5CU)` | Pretended Networking mode received wakeup mailbox 1 data 1 register | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L110) |
| `CAN_PN_RWM2CS(canx)` | `REG32((canx) + 0x00000B60U)` | Pretended Networking mode received wakeup mailbox 2 control status information register | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L111) |
| `CAN_PN_RWM2I(canx)` | `REG32((canx) + 0x00000B64U)` | Pretended Networking mode received wakeup mailbox 2 identifier register | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L112) |
| `CAN_PN_RWM2D0(canx)` | `REG32((canx) + 0x00000B68U)` | Pretended Networking mode received wakeup mailbox 2 data 0 register | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L113) |
| `CAN_PN_RWM2D1(canx)` | `REG32((canx) + 0x00000B6CU)` | Pretended Networking mode received wakeup mailbox 2 data 1 register | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L114) |
| `CAN_PN_RWM3CS(canx)` | `REG32((canx) + 0x00000B70U)` | Pretended Networking mode received wakeup mailbox 3 control status information register | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L115) |
| `CAN_PN_RWM3I(canx)` | `REG32((canx) + 0x00000B74U)` | Pretended Networking mode received wakeup mailbox 3 identifier register | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L116) |
| `CAN_PN_RWM3D0(canx)` | `REG32((canx) + 0x00000B78U)` | Pretended Networking mode received wakeup mailbox 3 data 0 register | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L117) |
| `CAN_PN_RWM3D1(canx)` | `REG32((canx) + 0x00000B7CU)` | Pretended Networking mode received wakeup mailbox 3 data 1 register | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L118) |
| `CAN_FDCTL(canx)` | `REG32((canx) + 0x00000C00U)` | CAN FD control register | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L119) |
| `CAN_FDBT(canx)` | `REG32((canx) + 0x00000C04U)` | CAN bit timing register | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L120) |
| `CAN_CRCCFD(canx)` | `REG32((canx) + 0x00000C08U)` | CAN CRC for classical and FD frame register | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L121) |
| `CAN_CTL0_MSZ` | `BITS(0, 4)` | memory size | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L125) |
| `CAN_CTL0_FS` | `BITS(8, 9)` | format selection | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L126) |
| `CAN_CTL0_FDEN` | `BIT(11)` | CAN FD operation enable | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L127) |
| `CAN_CTL0_MST` | `BIT(12)` | mailbox stop transmission | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L128) |
| `CAN_CTL0_LAPRIOEN` | `BIT(13)` | enable local arbitration priority | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L129) |
| `CAN_CTL0_PNMOD` | `BIT(14)` | Pretended Networking mode selection | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L130) |
| `CAN_CTL0_DMAEN` | `BIT(15)` | enable DMA | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L131) |
| `CAN_CTL0_RPFQEN` | `BIT(16)` | enable rx private filters enable & rx mailbox queue | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L132) |
| `CAN_CTL0_SRDIS` | `BIT(17)` | enable self reception | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L133) |
| `CAN_CTL0_PNS` | `BIT(18)` | Pretended Networking state | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L134) |
| `CAN_CTL0_PNEN` | `BIT(19)` | enable Pretended Networking mode | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L135) |
| `CAN_CTL0_LPS` | `BIT(20)` | low power state | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L136) |
| `CAN_CTL0_WERREN` | `BIT(21)` | enable error warning | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L137) |
| `CAN_CTL0_INAS` | `BIT(24)` | inactive mode state | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L138) |
| `CAN_CTL0_SWRST` | `BIT(25)` | software reset | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L139) |
| `CAN_CTL0_NRDY` | `BIT(27)` | not ready | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L140) |
| `CAN_CTL0_HALT` | `BIT(28)` | halt CAN | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L141) |
| `CAN_CTL0_RFEN` | `BIT(29)` | rx fifo enable | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L142) |
| `CAN_CTL0_INAMOD` | `BIT(30)` | enable inactive mode | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L143) |
| `CAN_CTL0_CANDIS` | `BIT(31)` | disable CAN | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L144) |
| `CAN_CTL1_MMOD` | `BIT(3)` | monitor mode | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L147) |
| `CAN_CTL1_MTO` | `BIT(4)` | mailbox transmission order | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L148) |
| `CAN_CTL1_TSYNC` | `BIT(5)` | enable time synchronization | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L149) |
| `CAN_CTL1_ABORDIS` | `BIT(6)` | not enable automatic bus off recovery | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L150) |
| `CAN_CTL1_BSPMOD` | `BIT(7)` | bit sampling mode | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L151) |
| `CAN_CTL1_RWERRIE` | `BIT(10)` | enable rx error warning interrupt | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L152) |
| `CAN_CTL1_TWERRIE` | `BIT(11)` | enable tx error warning interrupt | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L153) |
| `CAN_CTL1_LSCMOD` | `BIT(12)` | loopback and silent communication mode | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L154) |
| `CAN_CTL1_ERRSIE` | `BIT(14)` | enable error summary interrupt | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L155) |
| `CAN_CTL1_BOIE` | `BIT(15)` | enable bus off interrupt | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L156) |
| `CAN_TIMER_CNT` | `BITS(0,15)` | counter value | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L159) |
| `CAN_RMPUBF_MFD0` | `BIT(0)` | mailbox filter data bit 0 | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L162) |
| `CAN_RMPUBF_MFD1` | `BIT(1)` | mailbox filter data bit 1 | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L163) |
| `CAN_RMPUBF_MFD2` | `BIT(2)` | mailbox filter data bit 2 | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L164) |
| `CAN_RMPUBF_MFD3` | `BIT(3)` | mailbox filter data bit 3 | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L165) |
| `CAN_RMPUBF_MFD4` | `BIT(4)` | mailbox filter data bit 4 | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L166) |
| `CAN_RMPUBF_MFD5` | `BIT(5)` | mailbox filter data bit 5 | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L167) |
| `CAN_RMPUBF_MFD6` | `BIT(6)` | mailbox filter data bit 6 | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L168) |
| `CAN_RMPUBF_MFD7` | `BIT(7)` | mailbox filter data bit 7 | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L169) |
| `CAN_RMPUBF_MFD8` | `BIT(8)` | mailbox filter data bit 8 | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L170) |
| `CAN_RMPUBF_MFD9` | `BIT(9)` | mailbox filter data bit 9 | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L171) |
| `CAN_RMPUBF_MFD10` | `BIT(10)` | mailbox filter data bit 10 | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L172) |
| `CAN_RMPUBF_MFD11` | `BIT(11)` | mailbox filter data bit 11 | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L173) |
| `CAN_RMPUBF_MFD12` | `BIT(12)` | mailbox filter data bit 12 | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L174) |
| `CAN_RMPUBF_MFD13` | `BIT(13)` | mailbox filter data bit 13 | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L175) |
| `CAN_RMPUBF_MFD14` | `BIT(14)` | mailbox filter data bit 14 | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L176) |
| `CAN_RMPUBF_MFD15` | `BIT(15)` | mailbox filter data bit 15 | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L177) |
| `CAN_RMPUBF_MFD16` | `BIT(16)` | mailbox filter data bit 16 | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L178) |
| `CAN_RMPUBF_MFD17` | `BIT(17)` | mailbox filter data bit 17 | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L179) |
| `CAN_RMPUBF_MFD18` | `BIT(18)` | mailbox filter data bit 18 | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L180) |
| `CAN_RMPUBF_MFD19` | `BIT(19)` | mailbox filter data bit 19 | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L181) |
| `CAN_RMPUBF_MFD20` | `BIT(20)` | mailbox filter data bit 20 | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L182) |
| `CAN_RMPUBF_MFD21` | `BIT(21)` | mailbox filter data bit 21 | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L183) |
| `CAN_RMPUBF_MFD22` | `BIT(22)` | mailbox filter data bit 22 | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L184) |
| `CAN_RMPUBF_MFD23` | `BIT(23)` | mailbox filter data bit 23 | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L185) |
| `CAN_RMPUBF_MFD24` | `BIT(24)` | mailbox filter data bit 24 | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L186) |
| `CAN_RMPUBF_MFD25` | `BIT(25)` | mailbox filter data bit 25 | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L187) |
| `CAN_RMPUBF_MFD26` | `BIT(26)` | mailbox filter data bit 26 | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L188) |
| `CAN_RMPUBF_MFD27` | `BIT(27)` | mailbox filter data bit 27 | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L189) |
| `CAN_RMPUBF_MFD28` | `BIT(28)` | mailbox filter data bit 28 | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L190) |
| `CAN_RMPUBF_MFD29` | `BIT(29)` | mailbox filter data bit 29 | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L191) |
| `CAN_RMPUBF_MFD30` | `BIT(30)` | mailbox filter data bit 30 | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L192) |
| `CAN_RMPUBF_MFD31` | `BIT(31)` | mailbox filter data bit 31 | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L193) |
| `CAN_ERR0_TECNT` | `BITS(0, 7)` | transmit error count defined by the CAN standard | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L196) |
| `CAN_ERR0_RECNT` | `BITS(8, 15)` | receive error count defined by the CAN standard | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L197) |
| `CAN_ERR0_TEFCNT` | `BITS(16, 23)` | transmit error count for the data phase of FD frames with BRS bit set | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L198) |
| `CAN_ERR0_REFCNT` | `BITS(24, 31)` | receive error count for the data phase of FD frames with BRS bit set | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L199) |
| `CAN_ERR1_ERRSF` | `BIT(1)` | error summary flag | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L202) |
| `CAN_ERR1_BOF` | `BIT(2)` | bus off flag | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L203) |
| `CAN_ERR1_RS` | `BIT(3)` | receiving state | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L204) |
| `CAN_ERR1_ERRSI` | `BITS(4, 5)` | error state indicator | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L205) |
| `CAN_ERR1_TS` | `BIT(6)` | transmitting state | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L206) |
| `CAN_ERR1_IDLEF` | `BIT(7)` | idle flag | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L207) |
| `CAN_ERR1_RWERRF` | `BIT(8)` | rx error warning flag | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L208) |
| `CAN_ERR1_TWERRF` | `BIT(9)` | tx error warning flag | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L209) |
| `CAN_ERR1_STFERR` | `BIT(10)` | stuff error | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L210) |
| `CAN_ERR1_FMERR` | `BIT(11)` | form error | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L211) |
| `CAN_ERR1_CRCERR` | `BIT(12)` | CRC error | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L212) |
| `CAN_ERR1_ACKERR` | `BIT(13)` | ACK error | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L213) |
| `CAN_ERR1_BDERR` | `BIT(14)` | bit dominant error for all format frames | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L214) |
| `CAN_ERR1_BRERR` | `BIT(15)` | bit recessive error for all format frames | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L215) |
| `CAN_ERR1_RWERRIF` | `BIT(16)` | rx error warning interrupt flag | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L216) |
| `CAN_ERR1_TWERRIF` | `BIT(17)` | tx error warning interrupt flag | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L217) |
| `CAN_ERR1_SYN` | `BIT(18)` | synchronization flag | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L218) |
| `CAN_ERR1_BORF` | `BIT(19)` | bus off recovery flag | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L219) |
| `CAN_ERR1_ERRFSF` | `BIT(20)` | error summary flag for data phase of FD frames with BRS bit set | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L220) |
| `CAN_ERR1_ERROVR` | `BIT(21)` | error overrun | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L221) |
| `CAN_ERR1_STFFERR` | `BIT(26)` | stuff error in data phase of FD frames with BRS bit set | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L222) |
| `CAN_ERR1_FMFERR` | `BIT(27)` | form error in data phase of FD frames with BRS bit set | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L223) |
| `CAN_ERR1_CRCFERR` | `BIT(28)` | CRC error in data phase of FD frames with BRS bit set | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L224) |
| `CAN_ERR1_BDFERR` | `BIT(30)` | bit dominant error in data phase of FD frames with BRS bit set | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L225) |
| `CAN_ERR1_BRFERR` | `BIT(31)` | bit recessive error in data phase of FD frames with BRS bit set | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L226) |
| `CAN_INTEN_MIE0` | `BIT(0)` | enable message 0 transmission and reception interrupt | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L229) |
| `CAN_INTEN_MIE1` | `BIT(1)` | enable message 1 transmission and reception interrupt | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L230) |
| `CAN_INTEN_MIE2` | `BIT(2)` | enable message 2 transmission and reception interrupt | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L231) |
| `CAN_INTEN_MIE3` | `BIT(3)` | enable message 3 transmission and reception interrupt | \[232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L232) |
| `CAN_INTEN_MIE4` | `BIT(4)` | enable message 4 transmission and reception interrupt | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L233) |
| `CAN_INTEN_MIE5` | `BIT(5)` | enable message 5 transmission and reception interrupt | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L234) |
| `CAN_INTEN_MIE6` | `BIT(6)` | enable message 6 transmission and reception interrupt | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L235) |
| `CAN_INTEN_MIE7` | `BIT(7)` | enable message 7 transmission and reception interrupt | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L236) |
| `CAN_INTEN_MIE8` | `BIT(8)` | enable message 8 transmission and reception interrupt | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L237) |
| `CAN_INTEN_MIE9` | `BIT(9)` | enable message 9 transmission and reception interrupt | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L238) |
| `CAN_INTEN_MIE10` | `BIT(10)` | enable message 10 transmission and reception interrupt | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L239) |
| `CAN_INTEN_MIE11` | `BIT(11)` | enable message 11 transmission and reception interrupt | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L240) |
| `CAN_INTEN_MIE12` | `BIT(12)` | enable message 12 transmission and reception interrupt | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L241) |
| `CAN_INTEN_MIE13` | `BIT(13)` | enable message 13 transmission and reception interrupt | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L242) |
| `CAN_INTEN_MIE14` | `BIT(14)` | enable message 14 transmission and reception interrupt | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L243) |
| `CAN_INTEN_MIE15` | `BIT(15)` | enable message 15 transmission and reception interrupt | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L244) |
| `CAN_INTEN_MIE16` | `BIT(16)` | enable message 16 transmission and reception interrupt | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L245) |
| `CAN_INTEN_MIE17` | `BIT(17)` | enable message 17 transmission and reception interrupt | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L246) |
| `CAN_INTEN_MIE18` | `BIT(18)` | enable message 18 transmission and reception interrupt | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L247) |
| `CAN_INTEN_MIE19` | `BIT(19)` | enable message 19 transmission and reception interrupt | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L248) |
| `CAN_INTEN_MIE20` | `BIT(20)` | enable message 20 transmission and reception interrupt | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L249) |
| `CAN_INTEN_MIE21` | `BIT(21)` | enable message 21 transmission and reception interrupt | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L250) |
| `CAN_INTEN_MIE22` | `BIT(22)` | enable message 22 transmission and reception interrupt | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L251) |
| `CAN_INTEN_MIE23` | `BIT(23)` | enable message 23 transmission and reception interrupt | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L252) |
| `CAN_INTEN_MIE24` | `BIT(24)` | enable message 24 transmission and reception interrupt | \[253\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L253) |
| `CAN_INTEN_MIE25` | `BIT(25)` | enable message 25 transmission and reception interrupt | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L254) |
| `CAN_INTEN_MIE26` | `BIT(26)` | enable message 26 transmission and reception interrupt | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L255) |
| `CAN_INTEN_MIE27` | `BIT(27)` | enable message 27 transmission and reception interrupt | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L256) |
| `CAN_INTEN_MIE28` | `BIT(28)` | enable message 28 transmission and reception interrupt | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L257) |
| `CAN_INTEN_MIE29` | `BIT(29)` | enable message 29 transmission and reception interrupt | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L258) |
| `CAN_INTEN_MIE30` | `BIT(30)` | enable message 30 transmission and reception interrupt | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L259) |
| `CAN_INTEN_MIE31` | `BIT(31)` | enable message 31 transmission and reception interrupt | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L260) |
| `CAN_STAT_MS0_RFC` | `BIT(0)` | mailbox 0 state / clear rx fifo bit | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L263) |
| `CAN_STAT_MS1_RES` | `BIT(1)` | mailbox 1 state | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L264) |
| `CAN_STAT_MS2_RES` | `BIT(2)` | mailbox 2 state | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L265) |
| `CAN_STAT_MS3_RES` | `BIT(3)` | mailbox 3 state | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L266) |
| `CAN_STAT_MS4_RES` | `BIT(4)` | mailbox 4 state | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L267) |
| `CAN_STAT_MS5_RFNE` | `BIT(5)` | mailbox 5 state / rx fifo not empty | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L268) |
| `CAN_STAT_MS6_RFW` | `BIT(6)` | mailbox 6 state / rx fifo warning | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L269) |
| `CAN_STAT_MS7_RFO` | `BIT(7)` | mailbox 7 state / rx fifo overflow | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L270) |
| `CAN_STAT_MS8` | `BIT(8)` | mailbox 8 state | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L271) |
| `CAN_STAT_MS9` | `BIT(9)` | mailbox 9 state | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L272) |
| `CAN_STAT_MS10` | `BIT(10)` | mailbox 10 state | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L273) |
| `CAN_STAT_MS11` | `BIT(11)` | mailbox 11 state | \[274\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L274) |
| `CAN_STAT_MS12` | `BIT(12)` | mailbox 12 state | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L275) |
| `CAN_STAT_MS13` | `BIT(13)` | mailbox 13 state | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L276) |
| `CAN_STAT_MS14` | `BIT(14)` | mailbox 14 state | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L277) |
| `CAN_STAT_MS15` | `BIT(15)` | mailbox 15 state | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L278) |
| `CAN_STAT_MS16` | `BIT(16)` | mailbox 16 state | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L279) |
| `CAN_STAT_MS17` | `BIT(17)` | mailbox 17 state | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L280) |
| `CAN_STAT_MS18` | `BIT(18)` | mailbox 18 state | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L281) |
| `CAN_STAT_MS19` | `BIT(19)` | mailbox 19 state | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L282) |
| `CAN_STAT_MS20` | `BIT(20)` | mailbox 20 state | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L283) |
| `CAN_STAT_MS21` | `BIT(21)` | mailbox 21 state | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L284) |
| `CAN_STAT_MS22` | `BIT(22)` | mailbox 22 state | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L285) |
| `CAN_STAT_MS23` | `BIT(23)` | mailbox 23 state | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L286) |
| `CAN_STAT_MS24` | `BIT(24)` | mailbox 24 state | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L287) |
| `CAN_STAT_MS25` | `BIT(25)` | mailbox 25 state | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L288) |
| `CAN_STAT_MS26` | `BIT(26)` | mailbox 26 state | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L289) |
| `CAN_STAT_MS27` | `BIT(27)` | mailbox 27 state | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L290) |
| `CAN_STAT_MS28` | `BIT(28)` | mailbox 28 state | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L291) |
| `CAN_STAT_MS29` | `BIT(29)` | mailbox 29 state | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L292) |
| `CAN_STAT_MS30` | `BIT(30)` | mailbox 30 state | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L293) |
| `CAN_STAT_MS31` | `BIT(31)` | mailbox 31 state | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L294) |
| `CAN_CTL2_EFDIS` | `BIT(11)` | disable edge filtering | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L297) |
| `CAN_CTL2_ISO` | `BIT(12)` | ISO CAN FD | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L298) |
| `CAN_CTL2_PREEN` | `BIT(14)` | protocol exception detection enable by CAN standard | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L299) |
| `CAN_CTL2_ITSRC` | `BIT(15)` | internal counter source | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L300) |
| `CAN_CTL2_IDERTR_RMF` | `BIT(16)` | IDE and RTR field filter type for rx mailbox reception | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L301) |
| `CAN_CTL2_RRFRMS` | `BIT(17)` | remote request frame is stored | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L302) |
| `CAN_CTL2_RFO` | `BIT(18)` | receive filter order | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L303) |
| `CAN_CTL2_ASD` | `BITS(19, 23)` | arbitration start delay | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L304) |
| `CAN_CTL2_RFFN` | `BITS(24, 27)` | rx fifo filter number | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L305) |
| `CAN_CTL2_BORIE` | `BIT(30)` | enable bus off recovery interrupt | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L306) |
| `CAN_CTL2_ERRFSIE` | `BIT(31)` | error summary interrupt enable bit for data phase of FD frames with BRS bit set | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L307) |
| `CAN_CRCC_CRCTC` | `BITS(0, 14)` | transmitted CRC value for classical frames | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L310) |
| `CAN_CRCC_ANTM` | `BITS(16, 20)` | associated number of mailbox for transmitting the CRCTC\\[14:0\\] value | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L311) |
| `CAN_RFIFOPUBF_FFD0` | `BIT(0)` | rx fifo filter data bit 0 | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L314) |
| `CAN_RFIFOPUBF_FFD1` | `BIT(1)` | rx fifo filter data bit 1 | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L315) |
| `CAN_RFIFOPUBF_FFD2` | `BIT(2)` | rx fifo filter data bit 2 | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L316) |
| `CAN_RFIFOPUBF_FFD3` | `BIT(3)` | rx fifo filter data bit 3 | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L317) |
| `CAN_RFIFOPUBF_FFD4` | `BIT(4)` | rx fifo filter data bit 4 | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L318) |
| `CAN_RFIFOPUBF_FFD5` | `BIT(5)` | rx fifo filter data bit 5 | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L319) |
| `CAN_RFIFOPUBF_FFD6` | `BIT(6)` | rx fifo filter data bit 6 | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L320) |
| `CAN_RFIFOPUBF_FFD7` | `BIT(7)` | rx fifo filter data bit 7 | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L321) |
| `CAN_RFIFOPUBF_FFD8` | `BIT(8)` | rx fifo filter data bit 8 | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L322) |
| `CAN_RFIFOPUBF_FFD9` | `BIT(9)` | rx fifo filter data bit 9 | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L323) |
| `CAN_RFIFOPUBF_FFD10` | `BIT(10)` | rx fifo filter data bit 10 | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L324) |
| `CAN_RFIFOPUBF_FFD11` | `BIT(11)` | rx fifo filter data bit 11 | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L325) |
| `CAN_RFIFOPUBF_FFD12` | `BIT(12)` | rx fifo filter data bit 12 | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L326) |
| `CAN_RFIFOPUBF_FFD13` | `BIT(13)` | rx fifo filter data bit 13 | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L327) |
| `CAN_RFIFOPUBF_FFD14` | `BIT(14)` | rx fifo filter data bit 14 | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L328) |
| `CAN_RFIFOPUBF_FFD15` | `BIT(15)` | rx fifo filter data bit 15 | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L329) |
| `CAN_RFIFOPUBF_FFD16` | `BIT(16)` | rx fifo filter data bit 16 | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L330) |
| `CAN_RFIFOPUBF_FFD17` | `BIT(17)` | rx fifo filter data bit 17 | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L331) |
| `CAN_RFIFOPUBF_FFD18` | `BIT(18)` | rx fifo filter data bit 18 | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L332) |
| `CAN_RFIFOPUBF_FFD19` | `BIT(19)` | rx fifo filter data bit 19 | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L333) |
| `CAN_RFIFOPUBF_FFD20` | `BIT(20)` | rx fifo filter data bit 20 | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L334) |
| `CAN_RFIFOPUBF_FFD21` | `BIT(21)` | rx fifo filter data bit 21 | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L335) |
| `CAN_RFIFOPUBF_FFD22` | `BIT(22)` | rx fifo filter data bit 22 | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L336) |
| `CAN_RFIFOPUBF_FFD23` | `BIT(23)` | rx fifo filter data bit 23 | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L337) |
| `CAN_RFIFOPUBF_FFD24` | `BIT(24)` | rx fifo filter data bit 24 | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L338) |
| `CAN_RFIFOPUBF_FFD25` | `BIT(25)` | rx fifo filter data bit 25 | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L339) |
| `CAN_RFIFOPUBF_FFD26` | `BIT(26)` | rx fifo filter data bit 26 | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L340) |
| `CAN_RFIFOPUBF_FFD27` | `BIT(27)` | rx fifo filter data bit 27 | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L341) |
| `CAN_RFIFOPUBF_FFD28` | `BIT(28)` | rx fifo filter data bit 28 | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L342) |
| `CAN_RFIFOPUBF_FFD29` | `BIT(29)` | rx fifo filter data bit 29 | \[343\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L343) |
| `CAN_RFIFOPUBF_FFD30` | `BIT(30)` | rx fifo filter data bit 30 | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L344) |
| `CAN_RFIFOPUBF_FFD31` | `BIT(31)` | rx fifo filter data bit 31 | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L345) |
| `CAN_RFIFOIFMN_IDFMN` | `BITS(0, 8)` | identifier filter matching number | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L348) |
| `CAN_BT_PBS2` | `BITS(0, 4)` | phase buffer segment 2 | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L351) |
| `CAN_BT_PBS1` | `BITS(5, 9)` | phase buffer segment 1 | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L352) |
| `CAN_BT_PTS` | `BITS(10, 15)` | propagation time segment | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L353) |
| `CAN_BT_SJW` | `BITS(16, 20)` | resynchronization jump width | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L354) |
| `CAN_BT_BAUDPSC` | `BITS(21, 30)` | baud rate prescaler | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L355) |
| `CAN_RFIFOMPF_FMFD0` | `BIT(0)` | fifo / mailbox filter data bit 0 | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L358) |
| `CAN_RFIFOMPF_FMFD1` | `BIT(1)` | fifo / mailbox filter data bit 1 | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L359) |
| `CAN_RFIFOMPF_FMFD2` | `BIT(2)` | fifo / mailbox filter data bit 2 | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L360) |
| `CAN_RFIFOMPF_FMFD3` | `BIT(3)` | fifo / mailbox filter data bit 3 | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L361) |
| `CAN_RFIFOMPF_FMFD4` | `BIT(4)` | fifo / mailbox filter data bit 4 | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L362) |
| `CAN_RFIFOMPF_FMFD5` | `BIT(5)` | fifo / mailbox filter data bit 5 | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L363) |
| `CAN_RFIFOMPF_FMFD6` | `BIT(6)` | fifo / mailbox filter data bit 6 | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L364) |
| `CAN_RFIFOMPF_FMFD7` | `BIT(7)` | fifo / mailbox filter data bit 7 | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L365) |
| `CAN_RFIFOMPF_FMFD8` | `BIT(8)` | fifo / mailbox filter data bit 8 | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L366) |
| `CAN_RFIFOMPF_FMFD9` | `BIT(9)` | fifo / mailbox filter data bit 9 | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L367) |
| `CAN_RFIFOMPF_FMFD10` | `BIT(10)` | fifo / mailbox filter data bit 10 | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L368) |
| `CAN_RFIFOMPF_FMFD11` | `BIT(11)` | fifo / mailbox filter data bit 11 | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L369) |
| `CAN_RFIFOMPF_FMFD12` | `BIT(12)` | fifo / mailbox filter data bit 12 | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L370) |
| `CAN_RFIFOMPF_FMFD13` | `BIT(13)` | fifo / mailbox filter data bit 13 | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L371) |
| `CAN_RFIFOMPF_FMFD14` | `BIT(14)` | fifo / mailbox filter data bit 14 | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L372) |
| `CAN_RFIFOMPF_FMFD15` | `BIT(15)` | fifo / mailbox filter data bit 15 | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L373) |
| `CAN_RFIFOMPF_FMFD16` | `BIT(16)` | fifo / mailbox filter data bit 16 | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L374) |
| `CAN_RFIFOMPF_FMFD17` | `BIT(17)` | fifo / mailbox filter data bit 17 | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L375) |
| `CAN_RFIFOMPF_FMFD18` | `BIT(18)` | fifo / mailbox filter data bit 18 | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L376) |
| `CAN_RFIFOMPF_FMFD19` | `BIT(19)` | fifo / mailbox filter data bit 19 | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L377) |
| `CAN_RFIFOMPF_FMFD20` | `BIT(20)` | fifo / mailbox filter data bit 20 | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L378) |
| `CAN_RFIFOMPF_FMFD21` | `BIT(21)` | fifo / mailbox filter data bit 21 | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L379) |
| `CAN_RFIFOMPF_FMFD22` | `BIT(22)` | fifo / mailbox filter data bit 22 | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L380) |
| `CAN_RFIFOMPF_FMFD23` | `BIT(23)` | fifo / mailbox filter data bit 23 | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L381) |
| `CAN_RFIFOMPF_FMFD24` | `BIT(24)` | fifo / mailbox filter data bit 24 | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L382) |
| `CAN_RFIFOMPF_FMFD25` | `BIT(25)` | fifo / mailbox filter data bit 25 | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L383) |
| `CAN_RFIFOMPF_FMFD26` | `BIT(26)` | fifo / mailbox filter data bit 26 | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L384) |
| `CAN_RFIFOMPF_FMFD27` | `BIT(27)` | fifo / mailbox filter data bit 27 | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L385) |
| `CAN_RFIFOMPF_FMFD28` | `BIT(28)` | fifo / mailbox filter data bit 28 | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L386) |
| `CAN_RFIFOMPF_FMFD29` | `BIT(29)` | fifo / mailbox filter data bit 29 | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L387) |
| `CAN_RFIFOMPF_FMFD30` | `BIT(30)` | fifo / mailbox filter data bit 30 | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L388) |
| `CAN_RFIFOMPF_FMFD31` | `BIT(31)` | fifo / mailbox filter data bit 31 | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L389) |
| `CAN_PN_CTL0_FFT` | `BITS(0, 1)` | frame filtering type in Pretended Networking mode | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L392) |
| `CAN_PN_CTL0_IDFT` | `BITS(2, 3)` | ID field filtering type in Pretended Networking mode | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L393) |
| `CAN_PN_CTL0_DATAFT` | `BITS(4, 5)` | data field filtering type in Pretended Networking mode | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L394) |
| `CAN_PN_CTL0_NMM` | `BITS(8, 15)` | number of messages matching times | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L395) |
| `CAN_PN_CTL0_WMIE` | `BIT(16)` | enable wakeup match interrupt | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L396) |
| `CAN_PN_CTL0_WTOIE` | `BIT(17)` | enable wakeup timeout interrupt | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L397) |
| `CAN_PN_TO_WTO` | `BITS(0, 15)` | wakeup timeout | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L400) |
| `CAN_PN_STAT_MMCNTS` | `BIT(7)` | matching message counter state | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L403) |
| `CAN_PN_STAT_MMCNT` | `BITS(8, 15)` | matching message counter in Pretended Networking mode | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L404) |
| `CAN_PN_STAT_WMS` | `BIT(16)` | wakeup match flag status | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L405) |
| `CAN_PN_STAT_WTOS` | `BIT(17)` | wakeup timeout flag status | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L406) |
| `CAN_PN_EID0_EID_ELT` | `BITS(0, 28)` | expected ID field / expected ID low threshold in Pretended Networking mode | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L409) |
| `CAN_PN_EID0_ERTR` | `BIT(29)` | expected RTR in Pretended Networking mode | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L410) |
| `CAN_PN_EID0_EIDE` | `BIT(30)` | expected IDE in Pretended Networking mode | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L411) |
| `CAN_PN_EDLC_DLCEHT` | `BITS(0, 3)` | DLC expected high threshold in Pretended Networking mode | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L414) |
| `CAN_PN_EDLC_DLCELT` | `BITS(16, 19)` | DLC expected low threshold in Pretended Networking mode | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L415) |
| `CAN_PN_EDL0_DB3ELT` | `BITS(0, 7)` | data byte 3 expected low threshold in Pretended Networking mode | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L418) |
| `CAN_PN_EDL0_DB2ELT` | `BITS(8, 15)` | data byte 2 expected low threshold in Pretended Networking mode | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L419) |
| `CAN_PN_EDL0_DB1ELT` | `BITS(16, 23)` | data byte 1 expected low threshold in Pretended Networking mode | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L420) |
| `CAN_PN_EDL0_DB0ELT` | `BITS(24, 31)` | data byte 0 expected low threshold in Pretended Networking mode | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L421) |
| `CAN_PN_EDL1_DB7ELT` | `BITS(0, 7)` | data byte 7 expected low threshold in Pretended Networking mode | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L424) |
| `CAN_PN_EDL1_DB6ELT` | `BITS(8, 15)` | data byte 6 expected low threshold in Pretended Networking mode | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L425) |
| `CAN_PN_EDL1_DB5ELT` | `BITS(16, 23)` | data byte 5 expected low threshold in Pretended Networking mode | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L426) |
| `CAN_PN_EDL1_DB4ELT` | `BITS(24, 31)` | data byte 4 expected low threshold in Pretended Networking mode | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L427) |
| `CAN_PN_IFEID1_IDFD_EHT` | `BITS(0, 28)` | IDE filter data in Pretended Networking mode | \[430\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L430) |
| `CAN_PN_IFEID1_RTRFD` | `BIT(29)` | RTR filter data in Pretended Networking mode | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L431) |
| `CAN_PN_IFEID1_IDEFD` | `BIT(30)` | ID filter data / ID expected high threshold in Pretended Networking mode | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L432) |
| `CAN_PN_DF0EDH0_DB3FD_EHT` | `BITS(0, 7)` | data byte 3 filter data / data byte 3 expected high threshold in Pretended Networking mode | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L435) |
| `CAN_PN_DF0EDH0_DB2FD_EHT` | `BITS(8, 15)` | data byte 2 filter data / data byte 2 expected high threshold in Pretended Networking mode | \[436\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L436) |
| `CAN_PN_DF0EDH0_DB1FD_EHT` | `BITS(16, 23)` | data byte 1 filter data / data byte 1 expected high threshold in Pretended Networking mode | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L437) |
| `CAN_PN_DF0EDH0_DB0FD_EHT` | `BITS(24, 31)` | data byte 0 filter data / data byte 0 expected high threshold in Pretended Networking mode | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L438) |
| `CAN_PN_DF1EDH1_DB7FD_EHT` | `BITS(0, 7)` | data byte 7 filter data / data byte 7 expected high threshold in Pretended Networking mode | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L441) |
| `CAN_PN_DF1EDH1_DB6FD_EHT` | `BITS(8, 15)` | data byte 6 filter data / data byte 6 expected high threshold in Pretended Networking mode | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L442) |
| `CAN_PN_DF1EDH1_DB5FD_EHT` | `BITS(16, 23)` | data byte 5 filter data / data byte 5 expected high threshold in Pretended Networking mode | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L443) |
| `CAN_PN_DF1EDH1_DB4FD_EHT` | `BITS(24, 31)` | data byte 4 filter data / data byte 4 expected high threshold in Pretended Networking mode | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L444) |
| `CAN_PN_RWMXCS_RDLC` | `BITS(16, 19)` | received DLC bits | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L447) |
| `CAN_PN_RWMXCS_RRTR` | `BIT(20)` | received RTR bit | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L448) |
| `CAN_PN_RWMXCS_RIDE` | `BIT(21)` | received IDE bit | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L449) |
| `CAN_PN_RWMXCS_RSRR` | `BIT(22)` | received SRR bit | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L450) |
| `CAN_PN_RWMXI_RID` | `BITS(0, 28)` | received ID bits | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L453) |
| `CAN_PN_RWMXD0_RDB3` | `BITS(0, 7)` | received data byte 3 | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L456) |
| `CAN_PN_RWMXD0_RDB2` | `BITS(8, 15)` | received data byte 2 | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L457) |
| `CAN_PN_RWMXD0_RDB1` | `BITS(16, 23)` | received data byte 1 | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L458) |
| `CAN_PN_RWMXD0_RDB0` | `BITS(24, 31)` | received data byte 0 | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L459) |
| `CAN_PN_RWMXD1_RDB7` | `BITS(0, 7)` | received data byte 7 | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L462) |
| `CAN_PN_RWMXD1_RDB6` | `BITS(8, 15)` | received data byte 6 | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L463) |
| `CAN_PN_RWMXD1_RDB5` | `BITS(16, 23)` | received data byte 5 | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L464) |
| `CAN_PN_RWMXD1_RDB4` | `BITS(24, 31)` | received data byte 4 | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L465) |
| `CAN_FDCTL_TDCV` | `BITS(0, 5)` | transmitter delay compensation value | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L468) |
| `CAN_FDCTL_TDCO` | `BITS(8, 12)` | transmitter delay compensation offset | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L469) |
| `CAN_FDCTL_TDCS` | `BIT(14)` | transmitter delay compensation status | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L470) |
| `CAN_FDCTL_TDCEN` | `BIT(15)` | transmitter delay compensation enable | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L471) |
| `CAN_FDCTL_MDSZ` | `BITS(16, 17)` | mailbox data size | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L472) |
| `CAN_FDCTL_BRSEN` | `BIT(31)` | bit rate of data switch enable | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L473) |
| `CAN_FDBT_DPBS2` | `BITS(0, 2)` | phase buffer segment 2 for data bit time | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L476) |
| `CAN_FDBT_DPBS1` | `BITS(5, 7)` | phase buffer segment 1 for data bit time | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L477) |
| `CAN_FDBT_DPTS` | `BITS(10, 14)` | propagation time segment for data bit time | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L478) |
| `CAN_FDBT_DSJW` | `BITS(16, 18)` | resynchronization jump width for data bit time | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L479) |
| `CAN_FDBT_DBAUDPSC` | `BITS(20, 29)` | baud rate prescaler for data bit time | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L480) |
| `CAN_CRCCFD_CRCTCI` | `BITS(0, 20)` | transmitted CRC value for classical and ISO / non-ISO frames | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L483) |
| `CAN_CRCCFD_ANTM` | `BITS(24, 28)` | associated number of mailbox for transmitting the CRCTCI\\[20:0\\] value | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L484) |
| `CAN_MDES0_TIMESTAMP` | `BITS(0, 15)` | free-running counter timestamp | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L487) |
| `CAN_MDES0_DLC` | `BITS(16, 19)` | data length code in bytes | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L488) |
| `CAN_MDES0_RTR` | `BIT(20)` | remote transmission request | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L489) |
| `CAN_MDES0_IDE` | `BIT(21)` | ID extended bit | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L490) |
| `CAN_MDES0_SRR` | `BIT(22)` | substitute remote request | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L491) |
| `CAN_MDES0_CODE` | `BITS(24, 27)` | mailbox code | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L492) |
| `CAN_MDES0_ESI` | `BIT(29)` | error state indicator | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L493) |
| `CAN_MDES0_BRS` | `BIT(30)` | bit rate switch | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L494) |
| `CAN_MDES0_FDF` | `BIT(31)` | FD format indicator | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L495) |
| `CAN_MDES1_ID_EXD` | `BITS(0, 17)` | identifier for extended frame | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L498) |
| `CAN_MDES1_ID_STD` | `BITS(18, 28)` | identifier for standard frame | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L499) |
| `CAN_MDES1_PRIO` | `BITS(29, 31)` | local priority | \[500\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L500) |
| `CAN_FDES0_TIMESTAMP` | `BITS(0, 15)` | free-running counter timestamp | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L503) |
| `CAN_FDES0_DLC` | `BITS(16, 19)` | data length code in bytes | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L504) |
| `CAN_FDES0_RTR` | `BIT(20)` | remote transmission request | \[505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L505) |
| `CAN_FDES0_IDE` | `BIT(21)` | ID extended bit | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L506) |
| `CAN_FDES0_SRR` | `BIT(22)` | substitute remote request | \[507\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L507) |
| `CAN_FDES0_IDFMN` | `BITS(23, 31)` | identifier filter matching number | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L508) |
| `CAN_FDES1_ID_EXT` | `BITS(0, 17)` | identifier for extended frame | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L511) |
| `CAN_FDES1_ID_STD` | `BITS(18, 28)` | identifier for standard frame | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L512) |
| `CAN_FDESX_ID_EXD_A` | `BITS(0, 28)` | extended ID in format A | \[515\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L515) |
| `CAN_FDESX_ID_STD_A` | `BITS(18, 28)` | standard ID in format A | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L516) |
| `CAN_FDESX_IDE_A` | `BIT(30)` | ID extended frame for format A | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L517) |
| `CAN_FDESX_RTR_A` | `BIT(31)` | remote frame for format A | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L518) |
| `CAN_FDESX_ID_EXD_B_1` | `BITS(0, 13)` | extended ID 1 in format B | \[521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L521) |
| `CAN_FDESX_ID_STD_B_1` | `BITS(3, 13)` | standard ID 1 in format B | \[522\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L522) |
| `CAN_FDESX_IDE_B1` | `BIT(14)` | ID extended frame 1 for format B | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L523) |
| `CAN_FDESX_RTR_B1` | `BIT(15)` | remote frame 1 for format B | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L524) |
| `CAN_FDESX_ID_EXD_B_0` | `BITS(16, 29)` | extended ID 0 in format B | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L525) |
| `CAN_FDESX_ID_STD_B_0` | `BITS(19, 29)` | standard ID 0 in format B | \[526\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L526) |
| `CAN_FDESX_IDE_B0` | `BIT(30)` | ID extended frame 0 for format B | \[527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L527) |
| `CAN_FDESX_RTR_B0` | `BIT(31)` | remote frame 0 for format B | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L528) |
| `CAN_FDESX_ID_C_3` | `BITS(0, 7)` | ID for frame 3 for format C | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L531) |
| `CAN_FDESX_ID_C_2` | `BITS(8, 15)` | ID for frame 2 for format C | \[532\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L532) |
| `CAN_FDESX_ID_C_1` | `BITS(16, 23)` | ID for frame 1 for format C | \[533\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L533) |
| `CAN_FDESX_ID_C_0` | `BITS(24, 31)` | ID for frame 0 for format C | \[534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L534) |
| `CAN_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6U) \| (uint32_t)(bitpos))` | — | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L538) |
| `CAN_REG_VAL(canx, offset)` | `(REG32((uint32_t)(canx) + ((uint32_t)(offset) >> 6U)))` | — | \[539\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L539) |
| `CAN_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[540\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L540) |
| `CAN_RFIFOMPF(canx, num)` | `REG32((canx) + 0x00000880U + (num) * 0x00000004U)` | CAN receive fifo / mailbox private filter x register | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L541) |
| `CTL0_REG_OFFSET` | `((uint32_t)0x00000000U)` | CTL0 register offset | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L544) |
| `CTL1_REG_OFFSET` | `((uint32_t)0x00000004U)` | CTL1 register offset | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L545) |
| `ERR1_REG_OFFSET` | `((uint32_t)0x00000020U)` | ERR1 register offset | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L546) |
| `INTEN_REG_OFFSET` | `((uint32_t)0x00000028U)` | INTEN register offset | \[547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L547) |
| `STAT_REG_OFFSET` | `((uint32_t)0x00000030U)` | STAT register offset | \[548\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L548) |
| `CTL2_REG_OFFSET` | `((uint32_t)0x00000034U)` | CTL2 register offset | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L549) |
| `PN_CTL0_REG_OFFSET` | `((uint32_t)0x00000B00U)` | PN_CTL0 register offset | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L550) |
| `PN_STAT_REG_OFFSET` | `((uint32_t)0x00000B08U)` | PN_STAT register offset | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L551) |
| `FDCTL_REG_OFFSET` | `((uint32_t)0x00000C00U)` | FDCTL register offset | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L552) |
| `CTL0_MSZ(regval)` | `(CAN_CTL0_MSZ & ((uint32_t)(regval) << 0U))` | write value to CAN_CTL0_MSZ bit field | \[877\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L877) |
| `CAN_MEMSIZE_1_UNIT` | `CTL0_MSZ(0U)` | 1 unit for message transmission and reception | \[878\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L878) |
| `CAN_MEMSIZE_2_UNIT` | `CTL0_MSZ(1U)` | 2 units for message transmission and reception | \[879\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L879) |
| `CAN_MEMSIZE_3_UNIT` | `CTL0_MSZ(2U)` | 3 units for message transmission and reception | \[880\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L880) |
| `CAN_MEMSIZE_4_UNIT` | `CTL0_MSZ(3U)` | 4 units for message transmission and reception | \[881\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L881) |
| `CAN_MEMSIZE_5_UNIT` | `CTL0_MSZ(4U)` | 5 units for message transmission and reception | \[882\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L882) |
| `CAN_MEMSIZE_6_UNIT` | `CTL0_MSZ(5U)` | 6 units for message transmission and reception | \[883\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L883) |
| `CAN_MEMSIZE_7_UNIT` | `CTL0_MSZ(6U)` | 7 units for message transmission and reception | \[884\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L884) |
| `CAN_MEMSIZE_8_UNIT` | `CTL0_MSZ(7U)` | 8 units for message transmission and reception | \[885\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L885) |
| `CAN_MEMSIZE_9_UNIT` | `CTL0_MSZ(8U)` | 9 units for message transmission and reception | \[886\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L886) |
| `CAN_MEMSIZE_10_UNIT` | `CTL0_MSZ(9U)` | 10 units for message transmission and reception | \[887\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L887) |
| `CAN_MEMSIZE_11_UNIT` | `CTL0_MSZ(10U)` | 11 units for message transmission and reception | \[888\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L888) |
| `CAN_MEMSIZE_12_UNIT` | `CTL0_MSZ(11U)` | 12 units for message transmission and reception | \[889\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L889) |
| `CAN_MEMSIZE_13_UNIT` | `CTL0_MSZ(12U)` | 13 units for message transmission and reception | \[890\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L890) |
| `CAN_MEMSIZE_14_UNIT` | `CTL0_MSZ(13U)` | 14 units for message transmission and reception | \[891\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L891) |
| `CAN_MEMSIZE_15_UNIT` | `CTL0_MSZ(14U)` | 15 units for message transmission and reception | \[892\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L892) |
| `CAN_MEMSIZE_16_UNIT` | `CTL0_MSZ(15U)` | 16 units for message transmission and reception | \[893\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L893) |
| `CAN_MEMSIZE_17_UNIT` | `CTL0_MSZ(16U)` | 17 units for message transmission and reception | \[894\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L894) |
| `CAN_MEMSIZE_18_UNIT` | `CTL0_MSZ(17U)` | 18 units for message transmission and reception | \[895\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L895) |
| `CAN_MEMSIZE_19_UNIT` | `CTL0_MSZ(18U)` | 19 units for message transmission and reception | \[896\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L896) |
| `CAN_MEMSIZE_20_UNIT` | `CTL0_MSZ(19U)` | 20 units for message transmission and reception | \[897\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L897) |
| `CAN_MEMSIZE_21_UNIT` | `CTL0_MSZ(20U)` | 21 units for message transmission and reception | \[898\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L898) |
| `CAN_MEMSIZE_22_UNIT` | `CTL0_MSZ(21U)` | 22 units for message transmission and reception | \[899\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L899) |
| `CAN_MEMSIZE_23_UNIT` | `CTL0_MSZ(22U)` | 23 units for message transmission and reception | \[900\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L900) |
| `CAN_MEMSIZE_24_UNIT` | `CTL0_MSZ(23U)` | 24 units for message transmission and reception | \[901\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L901) |
| `CAN_MEMSIZE_25_UNIT` | `CTL0_MSZ(24U)` | 25 units for message transmission and reception | \[902\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L902) |
| `CAN_MEMSIZE_26_UNIT` | `CTL0_MSZ(25U)` | 26 units for message transmission and reception | \[903\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L903) |
| `CAN_MEMSIZE_27_UNIT` | `CTL0_MSZ(26U)` | 27 units for message transmission and reception | \[904\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L904) |
| `CAN_MEMSIZE_28_UNIT` | `CTL0_MSZ(27U)` | 28 units for message transmission and reception | \[905\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L905) |
| `CAN_MEMSIZE_29_UNIT` | `CTL0_MSZ(28U)` | 29 units for message transmission and reception | \[906\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L906) |
| `CAN_MEMSIZE_30_UNIT` | `CTL0_MSZ(29U)` | 30 units for message transmission and reception | \[907\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L907) |
| `CAN_MEMSIZE_31_UNIT` | `CTL0_MSZ(30U)` | 31 units for message transmission and reception | \[908\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L908) |
| `CAN_MEMSIZE_32_UNIT` | `CTL0_MSZ(31U)` | 32 units for message transmission and reception | \[909\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L909) |
| `CTL0_FS(regval)` | `(CAN_CTL0_FS & ((uint32_t)(regval) << 8U))` | write value to CAN_CTL0_FS bit field | \[911\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L911) |
| `CAN_FIFO_FILTER_FORMAT_A` | `CTL0_FS(0U)` | FIFO filter format A | \[912\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L912) |
| `CAN_FIFO_FILTER_FORMAT_B` | `CTL0_FS(1U)` | FIFO filter format B | \[913\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L913) |
| `CAN_FIFO_FILTER_FORMAT_C` | `CTL0_FS(2U)` | FIFO filter format C | \[914\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L914) |
| `CAN_FIFO_FILTER_FORMAT_D` | `CTL0_FS(3U)` | FIFO filter format D | \[915\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L915) |
| `GET_CTL0_FS(regval)` | `GET_BITS((regval),8,9)` | get CAN_CTL0_FS bit field | \[917\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L917) |
| `CAN_TX_HIGH_PRIORITY_MB_FIRST` | `((uint32_t)0x00000000U)` | highest priority mailbox first | \[920\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L920) |
| `CAN_TX_LOW_NUM_MB_FIRST` | `CAN_CTL1_MTO` | low number mailbox first | \[921\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L921) |
| `CAN_BSP_MODE_ONE_SAMPLE` | `((uint32_t)0x00000000U)` | one sample for the received bit | \[923\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L923) |
| `CAN_BSP_MODE_THREE_SAMPLES` | `CAN_CTL1_BSPMOD` | three sample for received bit | \[924\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L924) |
| `GET_ERR0_REFCNT(regval)` | `GET_BITS((regval),24,31)` | get receive error counter for data phase of FD frames with BRS bit set | \[927\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L927) |
| `GET_ERR0_TEFCNT(regval)` | `GET_BITS((regval),16,23)` | get transmit error counter for data phase of FD frames with BRS bit set | \[928\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L928) |
| `GET_ERR0_RECNT(regval)` | `GET_BITS((regval),8,15)` | get receive error counter defined by the CAN standard | \[929\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L929) |
| `GET_ERR0_TECNT(regval)` | `GET_BITS((regval),0,7)` | get transmit error counter defined by the CAN standard | \[930\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L930) |
| `ERR0_REFCNT(regval)` | `(BITS(24,31) & ((uint32_t)(regval) << 24U))` | set receive error counter for data phase of FD frames with BRS bit set | \[931\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L931) |
| `ERR0_TEFCNT(regval)` | `(BITS(16,23) & ((uint32_t)(regval) << 16U))` | set transmit error counter for data phase of FD frames with BRS bit set | \[932\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L932) |
| `ERR0_RECNT(regval)` | `(BITS(8,15) & ((uint32_t)(regval) << 8U))` | set receive error counter defined by the CAN standard | \[933\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L933) |
| `ERR0_TECNT(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0U))` | set transmit error counter defined by the CAN standard | \[934\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L934) |
| `GET_ERR1_ERRSI(regval)` | `GET_BITS((regval),4,5)` | read CAN_ERR1_ERRSI bit field | \[937\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L937) |
| `STAT_MS(regval)` | `BIT(regval)` | write value to CAN_STAT_MS bit field | \[940\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L940) |
| `CAN_TIMER_SOURCE_BIT_CLOCK` | `((uint32_t)0x00000000U)` | internal counter source is CAN bit clock | \[943\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L943) |
| `CAN_TIMER_SOURCE_EXTERNAL_TIME_TICK` | `CAN_CTL2_ITSRC` | internal counter source is external time tick | \[944\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L944) |
| `CAN_IDE_RTR_COMPARED` | `((uint32_t)0x00000000U)` | always compare IDE bit, never compare RTR bit | \[946\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L946) |
| `CAN_IDE_RTR_FILTERED` | `CAN_CTL2_IDERTR_RMF` | filtering IDE and RTR fields | \[947\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L947) |
| `CAN_GEN_REMOTE_RESPONSE_FRAME` | `((uint32_t)0x00000000U)` | remote response frame is generated when a mailbox with CODE RANSWER is found with the same ID | \[949\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L949) |
| `CAN_STORE_REMOTE_REQUEST_FRAME` | `CAN_CTL2_RRFRMS` | remote request frame is stored as a data frame without automatic remote response frame transmitted | \[950\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L950) |
| `CAN_RX_FILTER_ORDER_FIFO_FIRST` | `((uint32_t)0x00000000U)` | receive search FIFO first | \[952\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L952) |
| `CAN_RX_FILTER_ORDER_MAILBOX_FIRST` | `CAN_CTL2_RFO` | receive search mailbox first | \[953\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L953) |
| `CTL2_ASD(regval)` | `(BITS(19,23) & ((uint32_t)(regval) << 19U))` | write value to CAN_CTL2_ASD bit field | \[955\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L955) |
| `CTL2_RFFN(regval)` | `(BITS(24,27) & ((uint32_t)(regval) << 24U))` | write value to CAN_CTL2_RFFN bit field | \[957\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L957) |
| `GET_CTL2_RFFN(regval)` | `GET_BITS((regval),24,27)` | get CAN_CTL2_RFFN bit field | \[958\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L958) |
| `CAN_RXFIFO_FILTER_A_NUM_8` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(0U))` | FIFO ID filter format A and 8 filters | \[959\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L959) |
| `CAN_RXFIFO_FILTER_A_NUM_16` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(1U))` | FIFO ID filter format A and 16 filters | \[960\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L960) |
| `CAN_RXFIFO_FILTER_A_NUM_24` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(2U))` | FIFO ID filter format A and 24 filters | \[961\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L961) |
| `CAN_RXFIFO_FILTER_A_NUM_32` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(3U))` | FIFO ID filter format A and 32 filters | \[962\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L962) |
| `CAN_RXFIFO_FILTER_A_NUM_40` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(4U))` | FIFO ID filter format A and 40 filters | \[963\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L963) |
| `CAN_RXFIFO_FILTER_A_NUM_48` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(5U))` | FIFO ID filter format A and 48 filters | \[964\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L964) |
| `CAN_RXFIFO_FILTER_A_NUM_56` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(6U))` | FIFO ID filter format A and 56 filters | \[965\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L965) |
| `CAN_RXFIFO_FILTER_A_NUM_64` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(7U))` | FIFO ID filter format A and 64 filters | \[966\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L966) |
| `CAN_RXFIFO_FILTER_A_NUM_72` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(8U))` | FIFO ID filter format A and 72 filters | \[967\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L967) |
| `CAN_RXFIFO_FILTER_A_NUM_80` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(9U))` | FIFO ID filter format A and 80 filters | \[968\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L968) |
| `CAN_RXFIFO_FILTER_A_NUM_88` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(10U))` | FIFO ID filter format A and 88 filters | \[969\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L969) |
| `CAN_RXFIFO_FILTER_A_NUM_96` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(11U))` | FIFO ID filter format A and 96 filters | \[970\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L970) |
| `CAN_RXFIFO_FILTER_A_NUM_104` | `(CAN_FIFO_FILTER_FORMAT_A \| CTL2_RFFN(12U))` | FIFO ID filter format A and 104 filters | \[971\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L971) |
| `CAN_RXFIFO_FILTER_B_NUM_16` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(0U))` | FIFO ID filter format B and 16 filters | \[972\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L972) |
| `CAN_RXFIFO_FILTER_B_NUM_32` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(1U))` | FIFO ID filter format B and 32 filters | \[973\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L973) |
| `CAN_RXFIFO_FILTER_B_NUM_48` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(2U))` | FIFO ID filter format B and 48 filters | \[974\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L974) |
| `CAN_RXFIFO_FILTER_B_NUM_64` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(3U))` | FIFO ID filter format B and 64 filters | \[975\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L975) |
| `CAN_RXFIFO_FILTER_B_NUM_80` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(4U))` | FIFO ID filter format B and 80 filters | \[976\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L976) |
| `CAN_RXFIFO_FILTER_B_NUM_96` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(5U))` | FIFO ID filter format B and 96 filters | \[977\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L977) |
| `CAN_RXFIFO_FILTER_B_NUM_112` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(6U))` | FIFO ID filter format B and 112 filters | \[978\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L978) |
| `CAN_RXFIFO_FILTER_B_NUM_128` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(7U))` | FIFO ID filter format B and 128 filters | \[979\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L979) |
| `CAN_RXFIFO_FILTER_B_NUM_144` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(8U))` | FIFO ID filter format B and 144 filters | \[980\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L980) |
| `CAN_RXFIFO_FILTER_B_NUM_160` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(9U))` | FIFO ID filter format B and 160 filters | \[981\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L981) |
| `CAN_RXFIFO_FILTER_B_NUM_176` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(10U))` | FIFO ID filter format B and 176 filters | \[982\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L982) |
| `CAN_RXFIFO_FILTER_B_NUM_192` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(11U))` | FIFO ID filter format B and 192 filters | \[983\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L983) |
| `CAN_RXFIFO_FILTER_B_NUM_208` | `(CAN_FIFO_FILTER_FORMAT_B \| CTL2_RFFN(12U))` | FIFO ID filter format B and 208 filters | \[984\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L984) |
| `CAN_RXFIFO_FILTER_C_NUM_32` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(0U))` | FIFO ID filter format C and 32 filters | \[985\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L985) |
| `CAN_RXFIFO_FILTER_C_NUM_64` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(1U))` | FIFO ID filter format C and 64 filters | \[986\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L986) |
| `CAN_RXFIFO_FILTER_C_NUM_96` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(2U))` | FIFO ID filter format C and 96 filters | \[987\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L987) |
| `CAN_RXFIFO_FILTER_C_NUM_128` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(3U))` | FIFO ID filter format C and 128 filters | \[988\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L988) |
| `CAN_RXFIFO_FILTER_C_NUM_160` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(4U))` | FIFO ID filter format C and 160 filters | \[989\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L989) |
| `CAN_RXFIFO_FILTER_C_NUM_192` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(5U))` | FIFO ID filter format C and 192 filters | \[990\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L990) |
| `CAN_RXFIFO_FILTER_C_NUM_224` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(6U))` | FIFO ID filter format C and 224 filters | \[991\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L991) |
| `CAN_RXFIFO_FILTER_C_NUM_256` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(7U))` | FIFO ID filter format C and 256 filters | \[992\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L992) |
| `CAN_RXFIFO_FILTER_C_NUM_288` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(8U))` | FIFO ID filter format C and 288 filters | \[993\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L993) |
| `CAN_RXFIFO_FILTER_C_NUM_320` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(9U))` | FIFO ID filter format C and 320 filters | \[994\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L994) |
| `CAN_RXFIFO_FILTER_C_NUM_352` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(10U))` | FIFO ID filter format C and 352 filters | \[995\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L995) |
| `CAN_RXFIFO_FILTER_C_NUM_384` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(11U))` | FIFO ID filter format C and 384 filters | \[996\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L996) |
| `CAN_RXFIFO_FILTER_C_NUM_416` | `(CAN_FIFO_FILTER_FORMAT_C \| CTL2_RFFN(12U))` | FIFO ID filter format C and 416 filters | \[997\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L997) |
| `CAN_RXFIFO_FILTER_D` | `CAN_FIFO_FILTER_FORMAT_D` | FIFO ID filter format D | \[998\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L998) |
| `GET_CRCC_ANTM(regval)` | `GET_BITS((regval),16,20)` | get associated number of mailbox for transmitting the CRCTC\\[14:0\\] value | \[1001\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1001) |
| `GET_CRCC_CRCTC(regval)` | `GET_BITS((regval),0,14)` | get transmitted CRC value for classical frames | \[1002\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1002) |
| `GET_RFIFOIFMN_IDFMN(regval)` | `GET_BITS((regval),0,8)` | get identifier filter matching number | \[1005\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1005) |
| `BT_PBS2(regval)` | `(BITS(0,4) & ((uint32_t)(regval) << 0U))` | write value to CAN_BT_PBS2 bit field | \[1008\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1008) |
| `BT_PBS1(regval)` | `(BITS(5,9) & ((uint32_t)(regval) << 5U))` | write value to CAN_BT_PBS1 bit field | \[1009\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1009) |
| `BT_PTS(regval)` | `(BITS(10,15) & ((uint32_t)(regval) << 10U))` | write value to CAN_BT_PTS bit field | \[1010\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1010) |
| `BT_SJW(regval)` | `(BITS(16,20) & ((uint32_t)(regval) << 16U))` | write value to CAN_BT_SJW bit field | \[1011\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1011) |
| `BT_BAUDPSC(regval)` | `(BITS(21,30) & ((uint32_t)(regval) << 21U))` | write value to CAN_BT_BAUDPSC bit field | \[1012\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1012) |
| `GET_FDCTL_MDSZ(regval)` | `GET_BITS((regval),16,17)` | get mailbox data size | \[1015\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1015) |
| `PN_CTL0_FFT(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | write value to CAN_PN_CTL0_FFT bit field | \[1018\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1018) |
| `CAN_PN_FRAME_FILTERING_ID` | `PN_CTL0_FFT(0U)` | all fields except DATA field, DLC field are filtered | \[1019\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1019) |
| `CAN_PN_FRAME_FILTERING_ID_DATA` | `PN_CTL0_FFT(1U)` | all fields are filtered | \[1020\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1020) |
| `CAN_PN_FRAME_FILTERING_ID_NMM` | `PN_CTL0_FFT(2U)` | all fields except DATA field, DLC field are filtered with NMM\\[7:0\\] matching times | \[1021\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1021) |
| `CAN_PN_FRAME_FILTERING_ID_DATA_NMM` | `PN_CTL0_FFT(3U)` | all fields are filtered with NMM\\[7:0\\] matching times | \[1022\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1022) |
| `PN_CTL0_IDFT(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2U))` | write value to CAN_PN_CTL0_IDFT bit field | \[1024\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1024) |
| `CAN_PN_ID_FILTERING_EXACT` | `PN_CTL0_IDFT(0U)` | DATA field equal to the expected data field | \[1025\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1025) |
| `CAN_PN_ID_FILTERING_GREATER` | `PN_CTL0_IDFT(1U)` | DATA field greater than or equal to the expected data | \[1026\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1026) |
| `CAN_PN_ID_FILTERING_SMALLER` | `PN_CTL0_IDFT(2U)` | DATA field greater than or equal to the expected data | \[1027\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1027) |
| `CAN_PN_ID_FILTERING_RANGE` | `PN_CTL0_IDFT(3U)` | DATA field is between expected data high threshold and low threshold | \[1028\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1028) |
| `PN_CTL0_DATAFT(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | write value to CAN_PN_CTL0_DATAFT bit field | \[1030\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1030) |
| `CAN_PN_DATA_FILTERING_EXACT` | `PN_CTL0_DATAFT(0U)` | ID field equal to the expected identifie | \[1031\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1031) |
| `CAN_PN_DATA_FILTERING_GREATER` | `PN_CTL0_DATAFT(1U)` | ID field greater than or equal to the expected identifier | \[1032\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1032) |
| `CAN_PN_DATA_FILTERING_SMALLER` | `PN_CTL0_DATAFT(2U)` | ID field smaller than or equal to the expected identifier | \[1033\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1033) |
| `CAN_PN_DATA_FILTERING_RANGE` | `PN_CTL0_DATAFT(3U)` | ID field is between expected idetifier high threshold and low threshold | \[1034\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1034) |
| `PN_CTL0_NMM(regval)` | `(BITS(8,15) & ((uint32_t)(regval) << 8U))` | write value to CAN_PN_CTL0_NMM bit field | \[1036\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1036) |
| `PN_CTL0_WMIE(regval)` | `(BIT(16) & ((uint32_t)(regval) << 16U))` | write value to CAN_PN_CTL0_WMIE bit | \[1038\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1038) |
| `PN_CTL0_WTOIE(regval)` | `(BIT(17) & ((uint32_t)(regval) << 17U))` | write value to CAN_PN_CTL0_WTOIE bit | \[1040\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1040) |
| `PN_TO_WTO(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0U))` | write value to CAN_PN_TO_WTO bit field | \[1043\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1043) |
| `GET_PN_STAT_MMCNT(regval)` | `GET_BITS((regval),8,15)` | get matching message counter in Pretended Networking mode | \[1046\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1046) |
| `PN_EID0_EIDF_ELT_STD(regval)` | `(BITS(18,28) & ((uint32_t)(regval) << 18U))` | write value to CAN_PN_EID0_EIDF_ELT bit field for standard frames | \[1049\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1049) |
| `PN_EID0_EIDF_ELT_EXD(regval)` | `(BITS(0,28) & ((uint32_t)(regval) << 0U))` | write value to CAN_PN_EID0_EIDF_ELT bit field for extended frames | \[1050\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1050) |
| `PN_EDLC_DLCEHT(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0U))` | write value to CAN_PN_EDLC_DLCEHT bit field | \[1053\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1053) |
| `PN_EDLC_DLCELT(regval)` | `(BITS(16,19) & ((uint32_t)(regval) << 16U))` | write value to CAN_PN_EDLC_DLCELT bit field | \[1054\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1054) |
| `PN_IFEID1_IDEFD_STD(regval)` | `(BITS(18,28) & ((uint32_t)(regval) << 18U))` | write value to CAN_PN_IFEID1_IDEFD bit field for standard frames | \[1057\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1057) |
| `PN_IFEID1_IDEFD_EXD(regval)` | `(BITS(0,28) & ((uint32_t)(regval) << 0U))` | write value to CAN_PN_IFEID1_IDEFD bit field for extended frames | \[1058\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1058) |
| `GET_FDCTL_TDCV(regval)` | `GET_BITS((regval),0,5)` | get transmitter delay compensation value | \[1061\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1061) |
| `FDCTL_TDCO(regval)` | `(BITS(8,12) & ((uint32_t)(regval) << 8U))` | write value to CAN_FDCTL_TDCO bit field | \[1063\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1063) |
| `FDCTL_MDSZ(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | write value to CAN_FDCTL_MDSZ bit field | \[1065\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1065) |
| `CAN_MAILBOX_DATA_SIZE_8_BYTES` | `FDCTL_MDSZ(0U)` | mailbox data size is 8 bytes | \[1066\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1066) |
| `CAN_MAILBOX_DATA_SIZE_16_BYTES` | `FDCTL_MDSZ(1U)` | mailbox data size is 16 bytes | \[1067\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1067) |
| `CAN_MAILBOX_DATA_SIZE_32_BYTES` | `FDCTL_MDSZ(2U)` | mailbox data size is 32 bytes | \[1068\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1068) |
| `CAN_MAILBOX_DATA_SIZE_64_BYTES` | `FDCTL_MDSZ(3U)` | mailbox data size is 64 bytes | \[1069\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1069) |
| `FDBT_DPBS2(regval)` | `(BITS(0,2) & ((uint32_t)(regval) << 0U))` | write value to CAN_FDBT_DPBS2 bit field | \[1072\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1072) |
| `FDBT_DPBS1(regval)` | `(BITS(5,7) & ((uint32_t)(regval) << 5U))` | write value to CAN_FDBT_DPBS1 bit field | \[1073\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1073) |
| `FDBT_DPTS(regval)` | `(BITS(10,14) & ((uint32_t)(regval) << 10U))` | write value to CAN_FDBT_DPTS bit field | \[1074\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1074) |
| `FDBT_DSJW(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | write value to CAN_FDBT_DSJW bit field | \[1075\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1075) |
| `FDBT_DBAUDPSC(regval)` | `(BITS(20,29) & ((uint32_t)(regval) << 20U))` | write value to CAN_FDBT_DBAUDPSC bit field | \[1076\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1076) |
| `GET_CRCCFD_CRCTCI(regval)` | `GET_BITS((regval),0,20)` | get transmitted CRC value for classical and ISO / non-ISO FD frames | \[1079\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1079) |
| `GET_CRCCFD_ANTM(regval)` | `GET_BITS((regval),24,28)` | get associated number of mailbox for transmitting the CRCTCI\\[20:0\\] value | \[1080\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1080) |
| `MDES0_DLC(regval)` | `(BITS(16,19) & ((uint32_t)(regval) << 16U))` | write value to MDES0 descriptor DLC bit field | \[1083\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1083) |
| `GET_MDES0_DLC(regval)` | `GET_BITS((regval),16,19)` | get MDES0 descriptor DLC bit field | \[1085\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1085) |
| `MDES0_CODE(regval)` | `(((uint32_t)(regval) << 24U) & CAN_MDES0_CODE)` | — | \[1087\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1087) |
| `CAN_MB_RX_STATUS_INACTIVE` | `(0U)` | mailbox receive status inactive | \[1088\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1088) |
| `CAN_MB_RX_STATUS_FULL` | `(2U)` | mailbox receive status full | \[1089\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1089) |
| `CAN_MB_RX_STATUS_EMPTY` | `(4U)` | mailbox receive status empty | \[1090\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1090) |
| `CAN_MB_RX_STATUS_OVERRUN` | `(6U)` | mailbox receive status overrun | \[1091\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1091) |
| `CAN_MB_RX_STATUS_RANSWER` | `(10U)` | mailbox receive status answer | \[1092\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1092) |
| `CAN_MB_RX_STATUS_BUSY` | `(1U)` | mailbox receive status busy | \[1093\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1093) |
| `CAN_MB_TX_STATUS_INACTIVE` | `(8U)` | mailbox transmit status inactive | \[1094\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1094) |
| `CAN_MB_TX_STATUS_ABORT` | `(9U)` | mailbox transmit status abort | \[1095\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1095) |
| `CAN_MB_TX_STATUS_DATA` | `(12U)` | mailbox transmit status data | \[1096\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1096) |
| `GET_MDES0_CODE(regval)` | `GET_BITS((regval),24,27)` | get MDES0 descriptor CODE bit field | \[1098\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1098) |
| `GET_MDES1_ID_EXD(regval)` | `GET_BITS((regval),0,28)` | get MDES1 descriptor ID_STD and ID_EXD bit field | \[1101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1101) |
| `MDES1_ID_EXD(regval)` | `(BITS(0,28) & ((uint32_t)(regval) << 0U))` | write value to MDES1 descriptor ID_STD and ID_EXD bit field | \[1102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1102) |
| `GET_MDES1_ID_STD(regval)` | `GET_BITS((regval),18,28)` | get MDES1 descriptor ID_STD bit field | \[1104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1104) |
| `MDES1_ID_STD(regval)` | `(BITS(18,28) & ((uint32_t)(regval) << 18U))` | write value to MDES1 descriptor ID_STD bit field | \[1105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1105) |
| `MDES1_PRIO(regval)` | `(BITS(29,31) & ((uint32_t)(regval) << 29U))` | write value to MDES1 descriptor PRIO bit field | \[1107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1107) |
| `GET_FDES1_ID_EXD(regval)` | `GET_BITS((regval),0,28)` | get FDES1 descriptor ID_STD and ID_EXD bit field | \[1110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1110) |
| `FDES1_ID_EXD(regval)` | `(BITS(0,28) & ((uint32_t)(regval) << 0U))` | write value to FDES1 descriptor ID_STD and ID_EXD bit field | \[1111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1111) |
| `GET_FDES1_ID_STD(regval)` | `GET_BITS((regval),18,28)` | get FDES1 descriptor ID_STD bit field | \[1113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1113) |
| `FDES1_ID_STD(regval)` | `(BITS(18,28) & ((uint32_t)(regval) << 18U))` | write value to FDES1 descriptor ID_STD bit field | \[1114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1114) |
| `CAN_DATA_FRAME_ACCEPTED` | `((uint32_t)0x00000000U)` | remote frames are rejected and data frames can be stored | \[1117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1117) |
| `CAN_REMOTE_FRAME_ACCEPTED` | `((uint32_t)0x00000001U)` | remote frames can be stored and data frames are rejected | \[1118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1118) |
| `CAN_STANDARD_FRAME_ACCEPTED` | `((uint32_t)0x00000000U)` | extended frames are rejected and standard frames can be stored | \[1120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1120) |
| `CAN_EXTENDED_FRAME_ACCEPTED` | `((uint32_t)0x00000001U)` | extended frames can be stored and standard frames are rejected | \[1121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1121) |
| `FIFO_FILTER_ID_EXD_A(val)` | `(((uint32_t)(val) << 0U) & CAN_FDESX_ID_EXD_A)` | valid extended ID filter field in format A | \[1123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1123) |
| `FIFO_FILTER_ID_STD_A(val)` | `(((uint32_t)(val) << 18U) & CAN_FDESX_ID_STD_A)` | valid standard ID filter field in format A | \[1124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1124) |
| `FIFO_FILTER_ID_EXD_B0(val)` | `(GET_BITS((val),15,28) << 16U)` | valid extended ID filter field in format B | \[1125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1125) |
| `FIFO_FILTER_ID_EXD_B1(val)` | `(GET_BITS((val),15,28) << 0U)` | valid extended ID filter field in format B | \[1126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1126) |
| `FIFO_FILTER_ID_STD_B0(val)` | `(GET_BITS((val),0,10) << 19U)` | valid standard ID filter field in format B | \[1127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1127) |
| `FIFO_FILTER_ID_STD_B1(val)` | `(GET_BITS((val),0,10) << 3U)` | valid standard ID filter field in format B | \[1128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1128) |
| `FIFO_FILTER_ID_EXD_C0(val)` | `(GET_BITS((val),21,28) << 24U)` | valid extended ID filter field in format C | \[1129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1129) |
| `FIFO_FILTER_ID_EXD_C1(val)` | `(GET_BITS((val),21,28) << 16U)` | valid extended ID filter field in format C | \[1130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1130) |
| `FIFO_FILTER_ID_EXD_C2(val)` | `(GET_BITS((val),21,28) << 8U)` | valid extended ID filter field in format C | \[1131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1131) |
| `FIFO_FILTER_ID_EXD_C3(val)` | `(GET_BITS((val),21,28) << 0U)` | valid extended ID filter field in format C | \[1132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1132) |
| `FIFO_FILTER_ID_STD_C0(val)` | `(GET_BITS((val),3,10) << 24U)` | valid standard ID filter field in format C | \[1133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1133) |
| `FIFO_FILTER_ID_STD_C1(val)` | `(GET_BITS((val),3,10) << 16U)` | valid standard ID filter field in format C | \[1134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1134) |
| `FIFO_FILTER_ID_STD_C2(val)` | `(GET_BITS((val),3,10) << 8U)` | valid standard ID filter field in format C | \[1135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1135) |
| `FIFO_FILTER_ID_STD_C3(val)` | `(GET_BITS((val),3,10) << 0U)` | valid standard ID filter field in format C | \[1136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1136) |
| `CAN_DELAY` | `((uint32_t)0x01FFFFFFU)` | state timeout | \[1139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1139) |
| `CAN_MAX_MAILBOX_NUM` | `32U` | the supported maximum mailbox number | \[1140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1140) |
| `CAN_MAX_RAM_SIZE` | `(CAN_MAX_MAILBOX_NUM * 4U)` | the maximum RAM size used for CAN mailbox | \[1141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1141) |
| `CAN_STANDARD` | `BIT(31)` | standard frames | \[1142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1142) |
| `CAN_EXTENDED` | `((uint32_t)0x00000000U)` | extended frames | \[1143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1143) |
| `NOT_CAN_MAILBOX_INDEX(param)` | `((param) > 31U)` | — | \[1148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1148) |
| `NOT_CAN_PN_MB_INDEX(param)` | `((param) > 3U)` | — | \[1150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1150) |
| `NOT_CAN_DATA_BYTES(param)` | `((param) > 64U)` | — | \[1152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_can.h#L1152) |

## 类型定义

共 16 个 typedef 声明。

### 555 行

```c
typedef enum {
    /* interrupt in CLT1 register */
    CAN_INT_RX_WARNING            = CAN_REGIDX_BIT(CTL1_REG_OFFSET, 10U),                /*!< receive warning interrupt */
    CAN_INT_TX_WARNING            = CAN_REGIDX_BIT(CTL1_REG_OFFSET, 11U),                /*!< transmit warning interrupt */
    CAN_INT_ERR_SUMMARY           = CAN_REGIDX_BIT(CTL1_REG_OFFSET, 14U),                /*!< error interrupt */
    CAN_INT_BUSOFF                = CAN_REGIDX_BIT(CTL1_REG_OFFSET, 15U),                /*!< bus off interrupt */
    /* interrupt in CLT2 register */
    CAN_INT_BUSOFF_RECOVERY       = CAN_REGIDX_BIT(CTL2_REG_OFFSET, 30U),                /*!< bus off recovery interrupt */
    CAN_INT_ERR_SUMMARY_FD        = CAN_REGIDX_BIT(CTL2_REG_OFFSET, 31U),                /*!< fd error interrupt */
    /* interrupt in INTEN register */
    CAN_INT_MB0                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 0U),                /*!< mailbox 0 interrupt */
    CAN_INT_MB1                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 1U),                /*!< mailbox 1 interrupt */
    CAN_INT_MB2                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 2U),                /*!< mailbox 2 interrupt */
    CAN_INT_MB3                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 3U),                /*!< mailbox 3 interrupt */
    CAN_INT_MB4                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 4U),                /*!< mailbox 4 interrupt */
    CAN_INT_MB5                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 5U),                /*!< mailbox 5 interrupt */
    CAN_INT_MB6                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 6U),                /*!< mailbox 6 interrupt */
    CAN_INT_MB7                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 7U),                /*!< mailbox 7 interrupt */
    CAN_INT_MB8                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 8U),                /*!< mailbox 8 interrupt */
    CAN_INT_MB9                   = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 9U),                /*!< mailbox 9 interrupt */
    CAN_INT_MB10                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 10U),               /*!< mailbox 10 interrupt */
    CAN_INT_MB11                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 11U),               /*!< mailbox 11 interrupt */
    CAN_INT_MB12                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 12U),               /*!< mailbox 12 interrupt */
    CAN_INT_MB13                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 13U),               /*!< mailbox 13 interrupt */
    CAN_INT_MB14                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 14U),               /*!< mailbox 14 interrupt */
    CAN_INT_MB15                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 15U),               /*!< mailbox 15 interrupt */
    CAN_INT_MB16                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 16U),               /*!< mailbox 16 interrupt */
    CAN_INT_MB17                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 17U),               /*!< mailbox 17 interrupt */
    CAN_INT_MB18                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 18U),               /*!< mailbox 18 interrupt */
    CAN_INT_MB19                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 19U),               /*!< mailbox 19 interrupt */
    CAN_INT_MB20                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 20U),               /*!< mailbox 20 interrupt */
    CAN_INT_MB21                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 21U),               /*!< mailbox 21 interrupt */
    CAN_INT_MB22                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 22U),               /*!< mailbox 22 interrupt */
    CAN_INT_MB23                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 23U),               /*!< mailbox 23 interrupt */
    CAN_INT_MB24                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 24U),               /*!< mailbox 24 interrupt */
    CAN_INT_MB25                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 25U),               /*!< mailbox 25 interrupt */
    CAN_INT_MB26                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 26U),               /*!< mailbox 26 interrupt */
    CAN_INT_MB27                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 27U),               /*!< mailbox 27 interrupt */
    CAN_INT_MB28                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 28U),               /*!< mailbox 28 interrupt */
    CAN_INT_MB29                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 29U),               /*!< mailbox 29 interrupt */
    CAN_INT_MB30                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 30U),               /*!< mailbox 30 interrupt */
    CAN_INT_MB31                  = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 31U),               /*!< mailbox 31 interrupt */
    CAN_INT_FIFO_AVAILABLE        = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 5U),                /*!< fifo available interrupt */
    CAN_INT_FIFO_WARNING          = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 6U),                /*!< fifo warning interrupt */
    CAN_INT_FIFO_OVERFLOW         = CAN_REGIDX_BIT(INTEN_REG_OFFSET, 7U),                /*!< fifo overflow interrupt */
    /* interrupt in PN_CTL0 register */
    CAN_INT_WAKEUP_MATCH          = CAN_REGIDX_BIT(PN_CTL0_REG_OFFSET, 16U),             /*!< Pretended Networking match interrupt */
    CAN_INT_WAKEUP_TIMEOUT        = CAN_REGIDX_BIT(PN_CTL0_REG_OFFSET, 17U)              /*!< Pretended Networking timeout wakeup interrupt */
} can_interrupt_enum;
```

### 606 行

```c
typedef enum {
    /* flags in CTL0 register */
    CAN_FLAG_CAN_PN            = CAN_REGIDX_BIT(CTL0_REG_OFFSET, 18U),                   /*!< Pretended Networking state flag */
    CAN_FLAG_SOFT_RST             = CAN_REGIDX_BIT(CTL0_REG_OFFSET, 25U),                /*!< software reset flag */
    /* flags in ERR1 register */
    CAN_FLAG_ERR_SUMMARY          = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 1U),                 /*!< error summary flag */
    CAN_FLAG_BUSOFF               = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 2U),                 /*!< bus off flag */
    CAN_FLAG_RECEIVING            = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 3U),                 /*!< receiving state flag */
    CAN_FLAG_TRANSMITTING         = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 6U),                 /*!< transmitting state flag */
    CAN_FLAG_IDLE                 = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 7U),                 /*!< IDLE state flag */
    CAN_FLAG_RX_WARNING           = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 8U),                 /*!< receive warning flag */
    CAN_FLAG_TX_WARNING           = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 9U),                 /*!< transmit warning flag */
    CAN_FLAG_STUFF_ERR            = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 10U),                /*!< stuff error flag */
    CAN_FLAG_FORM_ERR             = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 11U),                /*!< form error flag */
    CAN_FLAG_CRC_ERR              = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 12U),                /*!< CRC error flag */
    CAN_FLAG_ACK_ERR              = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 13U),                /*!< ACK error flag */
    CAN_FLAG_BIT_DOMINANT_ERR     = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 14U),                /*!< bit dominant error flag */
    CAN_FLAG_BIT_RECESSIVE_ERR    = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 15U),                /*!< bit recessive error flag */
    CAN_FLAG_SYNC_ERR             = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 18U),                /*!< synchronization flag */
    CAN_FLAG_BUSOFF_RECOVERY      = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 19U),                /*!< bus off recovery flag */
    CAN_FLAG_ERR_SUMMARY_FD       = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 20U),                /*!< FD error summary flag */
    CAN_FLAG_ERR_OVERRUN          = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 21U),                /*!< error overrun flag */
    CAN_FLAG_STUFF_ERR_FD         = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 26U),                /*!< stuff error in FD data phase flag */
    CAN_FLAG_FORM_ERR_FD          = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 27U),                /*!< form error in FD data phase flag */
    CAN_FLAG_CRC_ERR_FD           = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 28U),                /*!< CRC error in FD data phase flag */
    CAN_FLAG_BIT_DOMINANT_ERR_FD  = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 30U),                /*!< bit dominant error in FD data phase flag */
    CAN_FLAG_BIT_RECESSIVE_ERR_FD = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 31U),                /*!< bit recessive error in FD data phase flag */
    /* flags in STAT register */
    CAN_FLAG_MB0                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 0U),                 /*!< mailbox 0 flag */
    CAN_FLAG_MB1                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 1U),                 /*!< mailbox 1 flag */
    CAN_FLAG_MB2                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 2U),                 /*!< mailbox 2 flag */
    CAN_FLAG_MB3                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 3U),                 /*!< mailbox 3 flag */
    CAN_FLAG_MB4                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 4U),                 /*!< mailbox 4 flag */
    CAN_FLAG_MB5                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 5U),                 /*!< mailbox 5 flag */
    CAN_FLAG_MB6                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 6U),                 /*!< mailbox 6 flag */
    CAN_FLAG_MB7                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 7U),                 /*!< mailbox 7 flag */
    CAN_FLAG_MB8                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 8U),                 /*!< mailbox 8 flag */
    CAN_FLAG_MB9                  = CAN_REGIDX_BIT(STAT_REG_OFFSET, 9U),                 /*!< mailbox 9 flag */
    CAN_FLAG_MB10                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 10U),                /*!< mailbox 10 flag */
    CAN_FLAG_MB11                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 11U),                /*!< mailbox 11 flag */
    CAN_FLAG_MB12                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 12U),                /*!< mailbox 12 flag */
    CAN_FLAG_MB13                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 13U),                /*!< mailbox 13 flag */
    CAN_FLAG_MB14                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 14U),                /*!< mailbox 14 flag */
    CAN_FLAG_MB15                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 15U),                /*!< mailbox 15 flag */
    CAN_FLAG_MB16                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 16U),                /*!< mailbox 16 flag */
    CAN_FLAG_MB17                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 17U),                /*!< mailbox 17 flag */
    CAN_FLAG_MB18                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 18U),                /*!< mailbox 18 flag */
    CAN_FLAG_MB19                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 19U),                /*!< mailbox 19 flag */
    CAN_FLAG_MB20                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 20U),                /*!< mailbox 20 flag */
    CAN_FLAG_MB21                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 21U),                /*!< mailbox 21 flag */
    CAN_FLAG_MB22                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 22U),                /*!< mailbox 22 flag */
    CAN_FLAG_MB23                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 23U),                /*!< mailbox 23 flag */
    CAN_FLAG_MB24                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 24U),                /*!< mailbox 24 flag */
    CAN_FLAG_MB25                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 25U),                /*!< mailbox 25 flag */
    CAN_FLAG_MB26                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 26U),                /*!< mailbox 26 flag */
    CAN_FLAG_MB27                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 27U),                /*!< mailbox 27 flag */
    CAN_FLAG_MB28                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 28U),                /*!< mailbox 28 flag */
    CAN_FLAG_MB29                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 29U),                /*!< mailbox 29 flag */
    CAN_FLAG_MB30                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 30U),                /*!< mailbox 30 flag */
    CAN_FLAG_MB31                 = CAN_REGIDX_BIT(STAT_REG_OFFSET, 31U),                /*!< mailbox 31 flag */
    CAN_FLAG_FIFO_AVAILABLE       = CAN_REGIDX_BIT(STAT_REG_OFFSET, 5U),                 /*!< fifo available flag */
    CAN_FLAG_FIFO_WARNING         = CAN_REGIDX_BIT(STAT_REG_OFFSET, 6U),                 /*!< fifo warning flag */
    CAN_FLAG_FIFO_OVERFLOW        = CAN_REGIDX_BIT(STAT_REG_OFFSET, 7U),                 /*!< fifo overflow flag */
    /* flags in PN_STAT register */
    CAN_FLAG_WAKEUP_MATCH         = CAN_REGIDX_BIT(PN_STAT_REG_OFFSET, 16U),             /*!< Pretended Networking match flag */
    CAN_FLAG_WAKEUP_TIMEOUT       = CAN_REGIDX_BIT(PN_STAT_REG_OFFSET, 17U),             /*!< Pretended Networking timeout wakeup flag */
    /* flags in FDCTL register */
    CAN_FLAG_TDC_OUT_OF_RANGE     = CAN_REGIDX_BIT(FDCTL_REG_OFFSET, 14U),               /*!< transmitter delay is out of compensation range flag */
} can_flag_enum;
```

### 677 行

```c
typedef enum {
    /* interrupt flags in ERR1 register */
    CAN_INT_FLAG_ERR_SUMMARY      = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 1U),                 /*!< error summary interrupt flag */
    CAN_INT_FLAG_BUSOFF           = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 2U),                 /*!< bus off interrupt flag */
    CAN_INT_FLAG_RX_WARNING       = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 16U),                /*!< receive warning interrupt flag */
    CAN_INT_FLAG_TX_WARNING       = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 17U),                /*!< transmit warning interrupt flag */
    CAN_INT_FLAG_BUSOFF_RECOVERY  = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 19U),                /*!< bus off recovery interrupt flag */
    CAN_INT_FLAG_ERR_SUMMARY_FD   = CAN_REGIDX_BIT(ERR1_REG_OFFSET, 20U),                /*!< fd error summary interrupt flag */
    /* interrupt flags in STAT register */
    CAN_INT_FLAG_MB0              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 0U),                 /*!< mailbox 0 interrupt flag */
    CAN_INT_FLAG_MB1              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 1U),                 /*!< mailbox 1 interrupt flag */
    CAN_INT_FLAG_MB2              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 2U),                 /*!< mailbox 2 interrupt flag */
    CAN_INT_FLAG_MB3              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 3U),                 /*!< mailbox 3 interrupt flag */
    CAN_INT_FLAG_MB4              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 4U),                 /*!< mailbox 4 interrupt flag */
    CAN_INT_FLAG_MB5              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 5U),                 /*!< mailbox 5 interrupt flag */
    CAN_INT_FLAG_MB6              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 6U),                 /*!< mailbox 6 interrupt flag */
    CAN_INT_FLAG_MB7              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 7U),                 /*!< mailbox 7 interrupt flag */
    CAN_INT_FLAG_MB8              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 8U),                 /*!< mailbox 8 interrupt flag */
    CAN_INT_FLAG_MB9              = CAN_REGIDX_BIT(STAT_REG_OFFSET, 9U),                 /*!< mailbox 9 interrupt flag */
    CAN_INT_FLAG_MB10             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 10U),                /*!< mailbox 10 interrupt flag */
    CAN_INT_FLAG_MB11             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 11U),                /*!< mailbox 11 interrupt flag */
    CAN_INT_FLAG_MB12             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 12U),                /*!< mailbox 12 interrupt flag */
    CAN_INT_FLAG_MB13             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 13U),                /*!< mailbox 13 interrupt flag */
    CAN_INT_FLAG_MB14             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 14U),                /*!< mailbox 14 interrupt flag */
    CAN_INT_FLAG_MB15             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 15U),                /*!< mailbox 15 interrupt flag */
    CAN_INT_FLAG_MB16             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 16U),                /*!< mailbox 16 interrupt flag */
    CAN_INT_FLAG_MB17             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 17U),                /*!< mailbox 17 interrupt flag */
    CAN_INT_FLAG_MB18             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 18U),                /*!< mailbox 18 interrupt flag */
    CAN_INT_FLAG_MB19             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 19U),                /*!< mailbox 19 interrupt flag */
    CAN_INT_FLAG_MB20             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 20U),                /*!< mailbox 20 interrupt flag */
    CAN_INT_FLAG_MB21             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 21U),                /*!< mailbox 21 interrupt flag */
    CAN_INT_FLAG_MB22             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 22U),                /*!< mailbox 22 interrupt flag */
    CAN_INT_FLAG_MB23             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 23U),                /*!< mailbox 23 interrupt flag */
    CAN_INT_FLAG_MB24             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 24U),                /*!< mailbox 24 interrupt flag */
    CAN_INT_FLAG_MB25             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 25U),                /*!< mailbox 25 interrupt flag */
    CAN_INT_FLAG_MB26             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 26U),                /*!< mailbox 26 interrupt flag */
    CAN_INT_FLAG_MB27             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 27U),                /*!< mailbox 27 interrupt flag */
    CAN_INT_FLAG_MB28             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 28U),                /*!< mailbox 28 interrupt flag */
    CAN_INT_FLAG_MB29             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 29U),                /*!< mailbox 29 interrupt flag */
    CAN_INT_FLAG_MB30             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 30U),                /*!< mailbox 30 interrupt flag */
    CAN_INT_FLAG_MB31             = CAN_REGIDX_BIT(STAT_REG_OFFSET, 31U),                /*!< mailbox 31 interrupt flag */
    CAN_INT_FLAG_FIFO_AVAILABLE   = CAN_REGIDX_BIT(STAT_REG_OFFSET, 5U),                 /*!< fifo available interrupt flag */
    CAN_INT_FLAG_FIFO_WARNING     = CAN_REGIDX_BIT(STAT_REG_OFFSET, 6U),                 /*!< fifo warning interrupt flag */
    CAN_INT_FLAG_FIFO_OVERFLOW    = CAN_REGIDX_BIT(STAT_REG_OFFSET, 7U),                 /*!< fifo overflow interrupt flag */
    /* interrupt flags in PN_STAT register */
    CAN_INT_FLAG_WAKEUP_MATCH     = CAN_REGIDX_BIT(PN_STAT_REG_OFFSET, 16U),             /*!< Pretended Networking match interrupt flag */
    CAN_INT_FLAG_WAKEUP_TIMEOUT   = CAN_REGIDX_BIT(PN_STAT_REG_OFFSET, 17U)              /*!< Pretended Networking timeout wakeup interrupt flag */
} can_interrupt_flag_enum;
```

### 727 行

```c
typedef enum {
    CAN_NORMAL_MODE               = 0U,                                                  /*!< normal mode */
    CAN_MONITOR_MODE              = 1U,                                                  /*!< monitor mode */
    CAN_LOOPBACK_SILENT_MODE      = 2U,                                                  /*!< loopback mode */
    CAN_INACTIVE_MODE             = 3U,                                                  /*!< inactive mode */
    CAN_DISABLE_MODE              = 4U,                                                  /*!< disable mode */
    CAN_PN_MODE                   = 5U                                                   /*!< Pretended Networking mode */
} can_operation_modes_enum;
```

### 737 行

```c
typedef enum {
    CAN_INIT_STRUCT               = 0U,                                                  /*!< CAN initialize parameters struct */
    CAN_FD_INIT_STRUCT            = 1U,                                                  /*!< CAN FD parameters struct */
    CAN_FIFO_INIT_STRUCT          = 2U,                                                  /*!< CAN fifo parameters struct */
    CAN_PN_MODE_INIT_STRUCT       = 3U,                                                  /*!< Pretended Networking mode parameter strcut */
    CAN_PN_MODE_FILTER_STRUCT     = 4U,                                                  /*!< Pretended Networking mode filter parameter strcut */
    CAN_MDSC_STRUCT               = 5U,                                                  /*!< mailbox descriptor strcut */
    CAN_FDES_STRUCT               = 6U,                                                  /*!< Rx fifo descriptor strcut */
    CAN_FIFO_ID_FILTER_STRUCT     = 7U,                                                  /*!< Rx fifo id filter strcut */
    CAN_CRC_STRUCT                = 8U,                                                  /*!< CRC strcut */
    CAN_ERRCNT_STRUCT             = 9U,                                                  /*!< error counter strcut */
} can_struct_type_enum;
```

### 751 行

```c
typedef enum {
    CAN_ERROR_STATE_ACTIVE        = 0U,                                                  /*!< CAN in error active */
    CAN_ERROR_STATE_PASSIVE       = 1U,                                                  /*!< CAN in error passive */
    CAN_ERROR_STATE_BUS_OFF       = 2U                                                   /*!< CAN in bus off */
} can_error_state_enum;
```

### 758 行

```c
typedef struct {
    uint8_t fd_data_phase_rx_errcnt;                                                     /*!< receive error counter for data phase of FD frames with BRS bit set */
    uint8_t fd_data_phase_tx_errcnt;                                                     /*!< transmit error count for the data phase of FD frames with BRS bit set */
    uint8_t rx_errcnt;                                                                   /*!< receive error count defined by the CAN standard */
    uint8_t tx_errcnt;                                                                   /*!< transmit error count defined by the CAN standard */
} can_error_counter_struct;
```

### 766 行

```c
typedef struct {
    uint32_t internal_counter_source;                                                    /*!< internal counter source */
    uint32_t mb_tx_order;                                                                /*!< mailbox transmit order */
    uint32_t mb_rx_ide_rtr_type;                                                         /*!< IDE and RTR field filter type  */
    uint32_t mb_remote_frame;                                                            /*!< remote request frame is stored */
    uint8_t self_reception;                                                              /*!< enable or disable self reception */
    uint8_t mb_tx_abort_enable;                                                          /*!< enable or disable transmit abort */
    uint8_t local_priority_enable;                                                       /*!< enable or disable local priority */
    uint8_t rx_private_filter_queue_enable;                                              /*!< private filter and queue enable */
    uint32_t edge_filter_enable;                                                         /*!< edge filter enable*/
    uint32_t protocol_exception_enable;                                                  /*!< protocol exception enable */
    uint32_t rx_filter_order;                                                            /*!< receive filter order */
    uint32_t memory_size;                                                                /*!< memory size */
    uint32_t mb_public_filter;                                                           /*!< mailbox public filter */
    uint32_t prescaler;                                                                  /*!< baud rate prescaler */
    uint8_t resync_jump_width;                                                           /*!< resynchronization jump width */
    uint8_t prop_time_segment;                                                           /*!< propagation time segment */
    uint8_t time_segment_1;                                                              /*!< time segment 1 */
    uint8_t time_segment_2;                                                              /*!< time segment 2 */
} can_parameter_struct;
```

### 788 行

```c
typedef struct {
    uint32_t timestamp : 16;                                                             /*!< free-running counter timestamp */
    uint32_t dlc : 4;                                                                    /*!< data length code in bytes */
    uint32_t rtr : 1;                                                                    /*!< remote transmission request */
    uint32_t ide : 1;                                                                    /*!< ID extended bit */
    uint32_t srr : 1;                                                                    /*!< substitute remote request */
    uint32_t reserve1 : 1;                                                               /*!< reserve bit 1 */
    uint32_t code : 4;                                                                   /*!< mailbox code */
    uint32_t reserve2 : 1;                                                               /*!< reserve bit 2 */
    uint32_t esi : 1;                                                                    /*!< error state indicator */
    uint32_t brs : 1;                                                                    /*!< bit rate switch */
    uint32_t fdf : 1;                                                                    /*!< FD format indicator */
    uint32_t id : 29;                                                                    /*!< identifier for frame */
    uint32_t prio : 3;                                                                   /*!< local priority */
    uint8_t data[64];                                                                    /*!< data */
    uint32_t data_bytes;                                                                 /*!< data bytes */
    uint8_t padding;                                                                     /*!< FD mode padding data */
} can_mailbox_descriptor_struct;
```

### 808 行

```c
typedef struct {
    uint32_t timestamp : 16;                                                             /*!< free-running counter timestamp */
    uint32_t dlc : 4;                                                                    /*!< data length code in bytes */
    uint32_t rtr : 1;                                                                    /*!< remote transmission request */
    uint32_t ide : 1;                                                                    /*!< ID extended bit */
    uint32_t srr : 1;                                                                    /*!< substitute remote request */
    uint32_t idhit : 9;                                                                  /*!< identifier filter matching number */
    uint32_t id;                                                                         /*!< identifier for frame */
    uint32_t data[2];                                                                    /*!< fifo data */
} can_rx_fifo_struct;
```

### 820 行

```c
typedef struct {
    uint32_t iso_can_fd_enable;                                                          /*!< ISO CAN FD protocol enable */
    uint32_t bitrate_switch_enable;                                                      /*!< data bit rate switch */
    uint32_t mailbox_data_size;                                                          /*!< mailbox data size */
    uint32_t tdc_enable;                                                                 /*!< transmitter delay compensation enable */
    uint32_t tdc_offset;                                                                 /*!< transmitter delay compensation offset */
    uint32_t prescaler;                                                                  /*!< baud rate prescaler */
    uint8_t resync_jump_width;                                                           /*!< resynchronization jump width */
    uint8_t prop_time_segment;                                                           /*!< propagation time segment */
    uint8_t time_segment_1;                                                              /*!< time segment 1 */
    uint8_t time_segment_2;                                                              /*!< time segment 2 */
} can_fd_parameter_struct;
```

### 834 行

```c
typedef struct {
    uint32_t remote_frame;                                                               /*!< expected remote frame*/
    uint32_t extended_frame;                                                             /*!< expected extended frame */
    uint32_t id;                                                                         /*!< expected id */
} can_rx_fifo_id_filter_struct;
```

### 841 行

```c
typedef struct {
    uint8_t dma_enable;                                                                  /*!< DMA enable */
    uint32_t filter_format_and_number;                                                   /*!< FIFO ID filter format and number */
    uint32_t fifo_public_filter;                                                         /*!< FIFO ID public filter */
} can_fifo_parameter_struct;
```

### 848 行

```c
typedef struct {
    uint32_t rtr;                                                                        /*!< remote frame */
    uint32_t ide;                                                                        /*!< extended frame */
    uint32_t id;                                                                         /*!< id */
    uint32_t dlc_high_threshold;                                                         /*!< DLC expected high threshold */
    uint32_t dlc_low_threshold;                                                          /*!< DLC expected low threshold */
    uint32_t payload[2];                                                                 /*!< data */
} can_pn_mode_filter_struct;
```

### 858 行

```c
typedef struct {
    uint32_t timeout_int;                                                                /*!< enable or disable timeout interrupt */
    uint32_t match_int;                                                                  /*!< enable or disable match interrupt */
    uint32_t num_matches;                                                                /*!< set number of message matching times */
    uint32_t match_timeout;                                                              /*!< set wakeup timeout value */
    uint32_t frame_filter;                                                               /*!< set frame filtering type */
    uint32_t id_filter;                                                                  /*!< set id filtering type */
    uint32_t data_filter;                                                                /*!< set data filtering type */
} can_pn_mode_config_struct;
```

### 869 行

```c
typedef struct {
    uint32_t classical_frm_mb_number;                                                    /*!< associated number of mailbox for transmitting the CRCTC[14:0] value */
    uint32_t classical_frm_transmitted_crc;                                              /*!< transmitted CRC value for classical frames */
    uint32_t classical_fd_frm_mb_number;                                                 /*!< associated number of mailbox for transmitting the CRCTCI[20:0] value */
    uint32_t classical_fd_frm_transmitted_crc;                                           /*!< transmitted CRC value for classical and ISO / non-ISO FD frames */
} can_crc_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
