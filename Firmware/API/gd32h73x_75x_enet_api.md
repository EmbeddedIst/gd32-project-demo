# GD32H73X 75X ENET API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_enet.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h)。
- 实现文件：[gd32h73x_75x_enet.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c)。

## 函数 API

提取到 93 个顶层函数声明/内联函数。

### `enet_deinit`

```c
void enet_deinit(uint32_t enet_periph);
```

**说明：** deinitialize the ENET, and reset structure parameters for ENET initialization (API_ID(0x0001U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1437](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1437)；[gd32h73x_75x_enet.c:80](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L80)。

### `enet_initpara_reset`

```c
void enet_initpara_reset(void);
```

**说明：** reset the ENET initpara struct, call it before using enet_initpara_config() (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1439](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1439)；[gd32h73x_75x_enet.c:106](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L106)。

### `enet_initpara_config`

```c
void enet_initpara_config(enet_option_enum option, uint32_t para);
```

**说明：** configure the parameters which are usually less cared for initialization (API_ID(0x0003U)) note -- this function
  must be called before enet_init(), otherwise configuration will be no effect
**参数：**
- `option` \\[in\\]: different function option, which is related to several parameters, only one parameter can be
  selected which is shown as below, refer to enet_option_enum
  - 取值/补充：FORWARD_OPTION: choose to configure the frame forward related parameters
  - 取值/补充：DMABUS_OPTION: choose to configure the DMA bus mode related parameters
  - 取值/补充：DMA_MAXBURST_OPTION: choose to configure the DMA max burst related parameters
  - 取值/补充：DMA_ARBITRATION_OPTION: choose to configure the DMA arbitration related parameters
  - 取值/补充：STORE_OPTION: choose to configure the store forward mode related parameters
  - 取值/补充：DMA_OPTION: choose to configure the DMA descriptor related parameters
  - 取值/补充：VLAN_OPTION: choose to configure vlan related parameters
  - 取值/补充：FLOWCTL_OPTION: choose to configure flow control related parameters
  - 取值/补充：HASHH_OPTION: choose to configure hash high
  - 取值/补充：HASHL_OPTION: choose to configure hash low
  - 取值/补充：FILTER_OPTION: choose to configure frame filter related parameters
  - 取值/补充：HALFDUPLEX_OPTION: choose to configure halfduplex mode related parameters
  - 取值/补充：TIMER_OPTION: choose to configure time counter related parameters
  - 取值/补充：INTERFRAMEGAP_OPTION: choose to configure the inter frame gap related parameters
- `para` \\[in\\]: the related parameters according to the option all the related parameters should be configured which
  are shown as below FORWARD_OPTION related parameters: -  ENET_AUTO_PADCRC_DROP_ENABLE/ ENET_AUTO_PADCRC_DROP_DISABLE ;
  -  ENET_TYPEFRAME_CRC_DROP_ENABLE/ ENET_TYPEFRAME_CRC_DROP_DISABLE ; -  ENET_FORWARD_ERRFRAMES_ENABLE/
  ENET_FORWARD_ERRFRAMES_DISABLE ; -  ENET_FORWARD_UNDERSZ_GOODFRAMES_ENABLE/ ENET_FORWARD_UNDERSZ_GOODFRAMES_DISABLE .
  DMABUS_OPTION related parameters: -  ENET_ADDRESS_ALIGN_ENABLE/ ENET_ADDRESS_ALIGN_DISABLE ; -
  ENET_FIXED_BURST_ENABLE/ ENET_FIXED_BURST_DISABLE ; -  ENET_MIXED_BURST_ENABLE/ ENET_MIXED_BURST_DISABLE ;
  DMA_MAXBURST_OPTION related parameters: -  ENET_RXDP_1BEAT/ ENET_RXDP_2BEAT/ ENET_RXDP_4BEAT/ ENET_RXDP_8BEAT/
  ENET_RXDP_16BEAT/ ENET_RXDP_32BEAT/ ENET_RXDP_4xPGBL_4BEAT/ ENET_RXDP_4xPGBL_8BEAT/ ENET_RXDP_4xPGBL_16BEAT/
  ENET_RXDP_4xPGBL_32BEAT/ ENET_RXDP_4xPGBL_64BEAT/ ENET_RXDP_4xPGBL_128BEAT ; -  ENET_PGBL_1BEAT/ ENET_PGBL_2BEAT/
  ENET_PGBL_4BEAT/ ENET_PGBL_8BEAT/ ENET_PGBL_16BEAT/ ENET_PGBL_32BEAT/ ENET_PGBL_4xPGBL_4BEAT/ ENET_PGBL_4xPGBL_8BEAT/
  ENET_PGBL_4xPGBL_16BEAT/ ENET_PGBL_4xPGBL_32BEAT/ ENET_PGBL_4xPGBL_64BEAT/ ENET_PGBL_4xPGBL_128BEAT ; -
  ENET_RXTX_DIFFERENT_PGBL/ ENET_RXTX_SAME_PGBL ; DMA_ARBITRATION_OPTION related parameters: -
  ENET_ARBITRATION_RXPRIORTX -  ENET_ARBITRATION_RXTX_1_1/ ENET_ARBITRATION_RXTX_2_1/ ENET_ARBITRATION_RXTX_3_1/
  ENET_ARBITRATION_RXTX_4_1/. STORE_OPTION related parameters: -  ENET_RX_MODE_STOREFORWARD/ ENET_RX_MODE_CUTTHROUGH ; -
  ENET_TX_MODE_STOREFORWARD/ ENET_TX_MODE_CUTTHROUGH ; -  ENET_RX_THRESHOLD_64BYTES/ ENET_RX_THRESHOLD_32BYTES/
  ENET_RX_THRESHOLD_96BYTES/ ENET_RX_THRESHOLD_128BYTES ; -  ENET_TX_THRESHOLD_64BYTES/ ENET_TX_THRESHOLD_128BYTES/
  ENET_TX_THRESHOLD_192BYTES/ ENET_TX_THRESHOLD_256BYTES/ ENET_TX_THRESHOLD_40BYTES/ ENET_TX_THRESHOLD_32BYTES/
  ENET_TX_THRESHOLD_24BYTES/ ENET_TX_THRESHOLD_16BYTES . DMA_OPTION related parameters: -  ENET_FLUSH_RXFRAME_ENABLE/
  ENET_FLUSH_RXFRAME_DISABLE ; -  ENET_SECONDFRAME_OPT_ENABLE/ ENET_SECONDFRAME_OPT_DISABLE ; -
  ENET_ENHANCED_DESCRIPTOR/ ENET_NORMAL_DESCRIPTOR . VLAN_OPTION related parameters: -  ENET_VLANTAGCOMPARISON_12BIT/
  ENET_VLANTAGCOMPARISON_16BIT ; -  MAC_VLT_VLTI(regval) . FLOWCTL_OPTION related parameters: -  MAC_FCTL_PTM(regval) ;
  -  ENET_ZERO_QUANTA_PAUSE_ENABLE/ ENET_ZERO_QUANTA_PAUSE_DISABLE ; -  ENET_PAUSETIME_MINUS4/ ENET_PAUSETIME_MINUS28/
  ENET_PAUSETIME_MINUS144/ENET_PAUSETIME_MINUS256 ; -  ENET_MAC0_AND_UNIQUE_ADDRESS_PAUSEDETECT/ ENET_UNIQUE_PAUSEDETECT
  ; -  ENET_RX_FLOWCONTROL_ENABLE/ ENET_RX_FLOWCONTROL_DISABLE ; -  ENET_TX_FLOWCONTROL_ENABLE/
  ENET_TX_FLOWCONTROL_DISABLE ; -  ENET_ACTIVE_THRESHOLD_256BYTES/ ENET_ACTIVE_THRESHOLD_512BYTES ; -
  ENET_ACTIVE_THRESHOLD_768BYTES/ ENET_ACTIVE_THRESHOLD_1024BYTES ; -  ENET_ACTIVE_THRESHOLD_1280BYTES/
  ENET_ACTIVE_THRESHOLD_1536BYTES ; -  ENET_ACTIVE_THRESHOLD_1792BYTES ; -  ENET_DEACTIVE_THRESHOLD_256BYTES/
  ENET_DEACTIVE_THRESHOLD_512BYTES ; -  ENET_DEACTIVE_THRESHOLD_768BYTES/ ENET_DEACTIVE_THRESHOLD_1024BYTES ; -
  ENET_DEACTIVE_THRESHOLD_1280BYTES/ ENET_DEACTIVE_THRESHOLD_1536BYTES ; -  ENET_DEACTIVE_THRESHOLD_1792BYTES .
  HASHH_OPTION related parameters: -  0x0~0xFFFF FFFFU HASHL_OPTION related parameters: -  0x0~0xFFFF FFFFU
  FILTER_OPTION related parameters: -  ENET_SRC_FILTER_NORMAL_ENABLE/ ENET_SRC_FILTER_INVERSE_ENABLE/
  ENET_SRC_FILTER_DISABLE ; -  ENET_DEST_FILTER_INVERSE_ENABLE/ ENET_DEST_FILTER_INVERSE_DISABLE ; -
  ENET_MULTICAST_FILTER_HASH_OR_PERFECT/ ENET_MULTICAST_FILTER_HASH/ ENET_MULTICAST_FILTER_PERFECT/
  ENET_MULTICAST_FILTER_NONE ; -  ENET_UNICAST_FILTER_EITHER/ ENET_UNICAST_FILTER_HASH/ ENET_UNICAST_FILTER_PERFECT ; -
  ENET_PCFRM_PREVENT_ALL/ ENET_PCFRM_PREVENT_PAUSEFRAME/ ENET_PCFRM_FORWARD_ALL/ ENET_PCFRM_FORWARD_FILTERED .
  HALFDUPLEX_OPTION related parameters: -  ENET_CARRIERSENSE_ENABLE/ ENET_CARRIERSENSE_DISABLE ; -
  ENET_RECEIVEOWN_ENABLE/ ENET_RECEIVEOWN_DISABLE ; -  ENET_RETRYTRANSMISSION_ENABLE/ ENET_RETRYTRANSMISSION_DISABLE ; -
  ENET_BACKOFFLIMIT_10/ ENET_BACKOFFLIMIT_8/ ENET_BACKOFFLIMIT_4/ ENET_BACKOFFLIMIT_1 ; -  ENET_DEFERRALCHECK_ENABLE/
  ENET_DEFERRALCHECK_DISABLE . TIMER_OPTION related parameters: -  ENET_WATCHDOG_ENABLE/ ENET_WATCHDOG_DISABLE ; -
  ENET_JABBER_ENABLE/ ENET_JABBER_DISABLE ; INTERFRAMEGAP_OPTION related parameters: -  ENET_INTERFRAMEGAP_96BIT/
  ENET_INTERFRAMEGAP_88BIT/ ENET_INTERFRAMEGAP_80BIT/ ENET_INTERFRAMEGAP_72BIT/ ENET_INTERFRAMEGAP_64BIT/
  ENET_INTERFRAMEGAP_56BIT/ ENET_INTERFRAMEGAP_48BIT/ ENET_INTERFRAMEGAP_40BIT .
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1441](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1441)；[gd32h73x_75x_enet.c:236](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L236)。

### `enet_init`

```c
ErrStatus enet_init(uint32_t enet_periph, enet_mediamode_enum mediamode, enet_chksumconf_enum checksum, enet_frmrecept_enum recept);
```

**说明：** initialize ENET peripheral with generally concerned parameters and the less cared parameters (API_ID(0x0004U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mediamode` \\[in\\]: PHY mode and mac loopback configurations, only one parameter can be selected which is shown as
  below, refer to enet_mediamode_enum
  - 取值/补充：ENET_100M_FULLDUPLEX: 100Mbit/s, full-duplex
  - 取值/补充：ENET_100M_HALFDUPLEX: 100Mbit/s, half-duplex
  - 取值/补充：ENET_10M_FULLDUPLEX: 10Mbit/s, full-duplex
  - 取值/补充：ENET_10M_HALFDUPLEX: 10Mbit/s, half-duplex
  - 取值/补充：ENET_LOOPBACKMODE: MAC in loopback mode at the MII
- `checksum` \\[in\\]: IP frame checksum offload function, only one parameter can be selected which is shown as below, refer to enet_mediamode_enum
  - 取值/补充：ENET_NO_AUTOCHECKSUM: disable IP frame checksum function
  - 取值/补充：ENET_AUTOCHECKSUM_DROP_FAILFRAMES: enable IP frame checksum function
  - 取值/补充：ENET_AUTOCHECKSUM_ACCEPT_FAILFRAMES: enable IP frame checksum function, and the received frame with only
    payload error but no other errors will not be dropped
- `recept` \\[in\\]: frame filter function, only one parameter can be selected which is shown as below, refer to enet_frmrecept_enum
  - 取值/补充：ENET_PROMISCUOUS_MODE: promiscuous mode enabled
  - 取值/补充：ENET_RECEIVEALL: all received frame are forwarded to application
  - 取值/补充：ENET_BROADCAST_FRAMES_PASS: the address filters pass all received broadcast frames
  - 取值/补充：ENET_BROADCAST_FRAMES_DROP: the address filters filter all incoming broadcast frames
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_enet.h:1443](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1443)；[gd32h73x_75x_enet.c:344](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L344)。

### `enet_software_reset`

```c
ErrStatus enet_software_reset(uint32_t enet_periph);
```

**说明：** reset all core internal registers located in CLK_TX and CLK_RX (API_ID(0x0005U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_enet.h:1445](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1445)；[gd32h73x_75x_enet.c:564](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L564)。

### `enet_rxframe_size_get`

```c
uint32_t enet_rxframe_size_get(uint32_t enet_periph);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1447](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1447)。

### `enet_descriptors_chain_init`

```c
void enet_descriptors_chain_init(uint32_t enet_periph, enet_dmadirection_enum direction);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1449](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1449)。

### `enet_descriptors_ring_init`

```c
void enet_descriptors_ring_init(uint32_t enet_periph, enet_dmadirection_enum direction);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1451](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1451)。

### `enet_frame_receive`

```c
ErrStatus enet_frame_receive(uint32_t enet_periph, uint8_t buffer[], uint32_t bufsize);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1453](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1453)。

### `enet_frame_transmit`

```c
ErrStatus enet_frame_transmit(uint32_t enet_periph, uint8_t buffer[], uint32_t length);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1457](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1457)。

### `enet_transmit_checksum_config`

```c
ErrStatus enet_transmit_checksum_config(enet_descriptors_struct *desc, uint32_t checksum);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1461](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1461)。

### `enet_enable`

```c
void enet_enable(uint32_t enet_periph);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1463](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1463)。

### `enet_disable`

```c
void enet_disable(uint32_t enet_periph);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1465](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1465)。

### `enet_mac_address_set`

```c
void enet_mac_address_set(uint32_t enet_periph, enet_macaddress_enum mac_addr, uint8_t paddr[]);
```

**说明：** set MAC address (API_ID(0x0006U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mac_addr` \\[in\\]: select which MAC address will be set, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_ADDRESS0: set MAC address 0 filter
  - 取值/补充：ENET_MAC_ADDRESS1: set MAC address 1 filter
  - 取值/补充：ENET_MAC_ADDRESS2: set MAC address 2 filter
  - 取值/补充：ENET_MAC_ADDRESS3: set MAC address 3 filter
- `paddr` \\[in\\]: the buffer pointer which stores the MAC address (little-endian store, such as MAC address is
  aa:bb:cc:dd:ee:22, the buffer is {22, ee, dd, cc, bb, aa})
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1467](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1467)；[gd32h73x_75x_enet.c:601](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L601)。

### `enet_mac_address_get`

```c
ErrStatus enet_mac_address_get(uint32_t enet_periph, enet_macaddress_enum mac_addr, uint8_t paddr[], uint8_t bufsize);
```

**说明：** get MAC address (API_ID(0x0007U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mac_addr` \\[in\\]: select which MAC address will be get, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_ADDRESS0: get MAC address 0 filter
  - 取值/补充：ENET_MAC_ADDRESS1: get MAC address 1 filter
  - 取值/补充：ENET_MAC_ADDRESS2: get MAC address 2 filter
  - 取值/补充：ENET_MAC_ADDRESS3: get MAC address 3 filter
- `paddr` \\[out\\]: the buffer pointer which is stored the MAC address (little-endian store, such as MAC address is
  aa:bb:cc:dd:ee:22, the buffer is {22, ee, dd, cc, bb, aa})
- `bufsize` \\[in\\]: refer to the size of the buffer which stores the MAC address
  - 取值/补充：6 - 255
**返回值：**
- ErrStatus: ERROR, SUCCESS

定义位置：[gd32h73x_75x_enet.h:1469](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1469)；[gd32h73x_75x_enet.c:622](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L622)。

### `enet_tx_enable`

```c
void enet_tx_enable(uint32_t enet_periph);
```

**说明：** ENET Tx function enable (include MAC and DMA module) (API_ID(0x0008U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1473](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1473)；[gd32h73x_75x_enet.c:645](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L645)。

### `enet_tx_disable`

```c
void enet_tx_disable(uint32_t enet_periph);
```

**说明：** ENET Tx function disable (include MAC and DMA module) (API_ID(0x0009U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1475](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1475)；[gd32h73x_75x_enet.c:658](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L658)。

### `enet_rx_enable`

```c
void enet_rx_enable(uint32_t enet_periph);
```

**说明：** ENET Rx function enable (include MAC and DMA module) (API_ID(0x000AU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1477](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1477)；[gd32h73x_75x_enet.c:671](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L671)。

### `enet_rx_disable`

```c
void enet_rx_disable(uint32_t enet_periph);
```

**说明：** ENET Rx function disable (include MAC and DMA module) (API_ID(0x000BU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1479](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1479)；[gd32h73x_75x_enet.c:683](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L683)。

### `enet_registers_get`

```c
void enet_registers_get(uint32_t enet_periph, enet_registers_type_enum type, uint32_t preg[], uint32_t num);
```

**说明：** put registers value into the application buffer (API_ID(0x000CU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `type` \\[in\\]: register type which will be get, refer to enet_registers_type_enum, only one parameter can be selected which is shown as below
  - 取值/补充：ALL_MAC_REG: get the registers within the offset scope between ENET_MAC_CFG and ENET_MAC_FCTH
  - 取值/补充：ALL_MSC_REG: get the registers within the offset scope between ENET_MSC_CTL and ENET_MSC_RGUFCNT
  - 取值/补充：ALL_PTP_REG: get the registers within the offset scope between ENET_PTP_TSCTL and ENET_PTP_PPSCTL
  - 取值/补充：ALL_DMA_REG: get the registers within the offset scope between ENET_DMA_BCTL and ENET_DMA_CRBADDR
- `num` \\[in\\]: the number of registers that the user wants to get
- `preg` \\[out\\]: the application buffer pointer for storing the register value
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1481](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1481)；[gd32h73x_75x_enet.c:702](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L702)。

### `enet_debug_status_get`

```c
uint32_t enet_debug_status_get(uint32_t enet_periph, uint32_t mac_debug);
```

**说明：** get the ENET debug status from the debug register (API_ID(0x000DU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mac_debug` \\[in\\]: ENET debug status, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_RECEIVER_NOT_IDLE: MAC receiver is not in idle state
  - 取值/补充：ENET_RX_ASYNCHRONOUS_FIFO_STATE: Rx asynchronous FIFO status
  - 取值/补充：ENET_RXFIFO_WRITING: RxFIFO is doing write operation
  - 取值/补充：ENET_RXFIFO_READ_STATUS: RxFIFO read operation status
  - 取值/补充：ENET_RXFIFO_STATE: RxFIFO state
  - 取值/补充：ENET_MAC_TRANSMITTER_NOT_IDLE: MAC transmitter is not in idle state
  - 取值/补充：ENET_MAC_TRANSMITTER_STATUS: status of MAC transmitter
  - 取值/补充：ENET_PAUSE_CONDITION_STATUS: pause condition status
  - 取值/补充：ENET_TXFIFO_READ_STATUS: TxFIFO read operation status
  - 取值/补充：ENET_TXFIFO_WRITING: TxFIFO is doing write operation
  - 取值/补充：ENET_TXFIFO_NOT_EMPTY: TxFIFO is not empty
  - 取值/补充：ENET_TXFIFO_FULL: TxFIFO is full
**返回值：**
- value of the status users want to get

定义位置：[gd32h73x_75x_enet.h:1483](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1483)；[gd32h73x_75x_enet.c:750](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L750)。

### `enet_address_filter_enable`

```c
void enet_address_filter_enable(uint32_t enet_periph, enet_macaddress_enum mac_addr);
```

**说明：** enable the MAC address filter (API_ID(0x000EU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mac_addr` \\[in\\]: select which MAC address will be enabled, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_ADDRESS1: enable MAC address 1 filter
  - 取值/补充：ENET_MAC_ADDRESS2: enable MAC address 2 filter
  - 取值/补充：ENET_MAC_ADDRESS3: enable MAC address 3 filter
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1485](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1485)；[gd32h73x_75x_enet.c:790](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L790)。

### `enet_address_filter_disable`

```c
void enet_address_filter_disable(uint32_t enet_periph, enet_macaddress_enum mac_addr);
```

**说明：** disable the MAC address filter (API_ID(0x000FU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mac_addr` \\[in\\]: select which MAC address will be disabled, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_ADDRESS1: disable MAC address 1 filter
  - 取值/补充：ENET_MAC_ADDRESS2: disable MAC address 2 filter
  - 取值/补充：ENET_MAC_ADDRESS3: disable MAC address 3 filter
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1487](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1487)；[gd32h73x_75x_enet.c:806](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L806)。

### `enet_address_filter_config`

```c
void enet_address_filter_config(uint32_t enet_periph, enet_macaddress_enum mac_addr, uint32_t addr_mask, uint32_t filter_type);
```

**说明：** configure the MAC address filter (API_ID(0x0010U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mac_addr` \\[in\\]: select which MAC address will be configured, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_ADDRESS1: configure MAC address 1 filter
  - 取值/补充：ENET_MAC_ADDRESS2: configure MAC address 2 filter
  - 取值/补充：ENET_MAC_ADDRESS3: configure MAC address 3 filter
- `addr_mask` \\[in\\]: select which MAC address bytes will be masked, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_ADDRESS_MASK_BYTE0: mask ENET_MAC_ADDR1L\\[7:0\\] bits
  - 取值/补充：ENET_ADDRESS_MASK_BYTE1: mask ENET_MAC_ADDR1L\\[15:8\\] bits
  - 取值/补充：ENET_ADDRESS_MASK_BYTE2: mask ENET_MAC_ADDR1L\\[23:16\\] bits
  - 取值/补充：ENET_ADDRESS_MASK_BYTE3: mask ENET_MAC_ADDR1L \\[31:24\\] bits
  - 取值/补充：ENET_ADDRESS_MASK_BYTE4: mask ENET_MAC_ADDR1H \\[7:0\\] bits
  - 取值/补充：ENET_ADDRESS_MASK_BYTE5: mask ENET_MAC_ADDR1H \\[15:8\\] bits
- `filter_type` \\[in\\]: select which MAC address filter type will be selected, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_ADDRESS_FILTER_SA: The MAC address is used to compare with the SA field of the received frame
  - 取值/补充：ENET_ADDRESS_FILTER_DA: The MAC address is used to compare with the DA field of the received frame
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1489](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1489)；[gd32h73x_75x_enet.c:834](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L834)。

### `enet_phy_config`

```c
ErrStatus enet_phy_config(uint32_t enet_periph);
```

**说明：** PHY interface configuration (configure SMI clock and reset PHY chip) (API_ID(0x0011U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_enet.h:1491](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1491)；[gd32h73x_75x_enet.c:853](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L853)。

### `enet_phy_write_read`

```c
ErrStatus enet_phy_write_read(uint32_t enet_periph, enet_phydirection_enum direction, uint16_t phy_address, uint16_t phy_reg, uint16_t *pvalue);
```

**说明：** write to / read from a PHY register (API_ID(0x0012U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `direction` \\[in\\]: only one parameter can be selected which is shown as below
  - 取值/补充：ENET_PHY_WRITE: write data to phy register
  - 取值/补充：ENET_PHY_READ:  read data from phy register
- `phy_address` \\[in\\]: 0x0 - 0x1F, the address of the PHY chip
- `phy_reg` \\[in\\]: 0x0 - 0x1F, the register address of the PHY chip
- `pvalue` \\[in\\]: the value will be written to the PHY register in ENET_PHY_WRITE direction
- `pvalue` \\[out\\]: the value will be read from the PHY register in ENET_PHY_READ direction
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_enet.h:1493](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1493)；[gd32h73x_75x_enet.c:904](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L904)。

### `enet_phyloopback_enable`

```c
ErrStatus enet_phyloopback_enable(uint32_t enet_periph, uint16_t phy_address);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1495](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1495)。

### `enet_phyloopback_disable`

```c
ErrStatus enet_phyloopback_disable(uint32_t enet_periph, uint16_t phy_address);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1497](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1497)。

### `enet_forward_feature_enable`

```c
void enet_forward_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable ENET forward feature (API_ID(0x0013U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET forward mode, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_AUTO_PADCRC_DROP: the function of the MAC strips the Pad/FCS field on received frames
  - 取值/补充：ENET_TYPEFRAME_CRC_DROP: the function that FCS field(last 4 bytes) of frame will be dropped before forwarding
  - 取值/补充：ENET_FORWARD_ERRFRAMES: the function that all frame received with error except runt error are forwarded to memory
  - 取值/补充：ENET_FORWARD_UNDERSZ_GOODFRAMES: the function that forwarding undersized good frames
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1499](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1499)；[gd32h73x_75x_enet.c:960](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L960)。

### `enet_forward_feature_disable`

```c
void enet_forward_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable ENET forward feature (API_ID(0x0014U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET forward mode, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_AUTO_PADCRC_DROP: the function of the MAC strips the Pad/FCS field on received frames
  - 取值/补充：ENET_TYPEFRAME_CRC_DROP: the function that FCS field(last 4 bytes) of frame will be dropped before forwarding
  - 取值/补充：ENET_FORWARD_ERRFRAMES: the function that all frame received with error except runt error are forwarded to memory
  - 取值/补充：ENET_FORWARD_UNDERSZ_GOODFRAMES: the function that forwarding undersized good frames
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1501](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1501)；[gd32h73x_75x_enet.c:983](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L983)。

### `enet_filter_feature_enable`

```c
void enet_filter_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable ENET filter feature (API_ID(0x0015U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET filter mode, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_SRC_FILTER: filter source address function
  - 取值/补充：ENET_SRC_FILTER_INVERSE: inverse source address filtering result function
  - 取值/补充：ENET_DEST_FILTER_INVERSE: inverse DA filtering result function
  - 取值/补充：ENET_MULTICAST_FILTER_PASS: pass all multicast frames function
  - 取值/补充：ENET_MULTICAST_FILTER_HASH_MODE: HASH multicast filter function
  - 取值/补充：ENET_UNICAST_FILTER_HASH_MODE: HASH unicast filter function
  - 取值/补充：ENET_FILTER_MODE_EITHER: HASH or perfect filter function
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1503](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1503)；[gd32h73x_75x_enet.c:1009](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1009)。

### `enet_filter_feature_disable`

```c
void enet_filter_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable ENET filter feature (API_ID(0x0016U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET filter mode, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_SRC_FILTER: filter source address function
  - 取值/补充：ENET_SRC_FILTER_INVERSE: inverse source address filtering result function
  - 取值/补充：ENET_DEST_FILTER_INVERSE: inverse DA filtering result function
  - 取值/补充：ENET_MULTICAST_FILTER_PASS: pass all multicast frames function
  - 取值/补充：ENET_MULTICAST_FILTER_HASH_MODE: HASH multicast filter function
  - 取值/补充：ENET_UNICAST_FILTER_HASH_MODE: HASH unicast filter function
  - 取值/补充：ENET_FILTER_MODE_EITHER: HASH or perfect filter function
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1505](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1505)；[gd32h73x_75x_enet.c:1029](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1029)。

### `enet_pauseframe_generate`

```c
ErrStatus enet_pauseframe_generate(uint32_t enet_periph);
```

**说明：** generate the pause frame, ENET will send pause frame after enable transmit flow control (API_ID(0x0017U)) this
  function only use in full-duplex mode
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_enet.h:1509](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1509)；[gd32h73x_75x_enet.c:1041](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1041)。

### `enet_pauseframe_detect_config`

```c
void enet_pauseframe_detect_config(uint32_t enet_periph, uint32_t detect);
```

**说明：** configure the pause frame detect type (API_ID(0x0018U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `detect` \\[in\\]: pause frame detect type, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC0_AND_UNIQUE_ADDRESS_PAUSEDETECT: besides the unique multicast address, MAC can also use the MAC0 address to detecting pause frame
  - 取值/补充：ENET_UNIQUE_PAUSEDETECT: only the unique multicast address for pause frame which is specified in IEEE802.3 can be detected
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1511](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1511)；[gd32h73x_75x_enet.c:1067](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1067)。

### `enet_pauseframe_config`

```c
void enet_pauseframe_config(uint32_t enet_periph, uint32_t pausetime, uint32_t pause_threshold);
```

**说明：** configure the pause frame parameters (API_ID(0x0019U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `pausetime` \\[in\\]: pause time in transmit pause control frame
- `pause_threshold` \\[in\\]: the threshold of the pause timer for retransmitting frames automatically, this value must
  make sure to be less than configured pause time, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_PAUSETIME_MINUS4: pause time minus 4 slot times
  - 取值/补充：ENET_PAUSETIME_MINUS28: pause time minus 28 slot times
  - 取值/补充：ENET_PAUSETIME_MINUS144: pause time minus 144 slot times
  - 取值/补充：ENET_PAUSETIME_MINUS256: pause time minus 256 slot times
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1513](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1513)；[gd32h73x_75x_enet.c:1087](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1087)。

### `enet_flowcontrol_threshold_config`

```c
void enet_flowcontrol_threshold_config(uint32_t enet_periph, uint32_t deactive, uint32_t active);
```

**说明：** configure the threshold of the flow control(deactive and active threshold) (API_ID(0x001AU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `deactive` \\[in\\]: the threshold of the deactive flow control, this value should always be less than active flow
  control value, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_256BYTES: threshold level is 256 bytes
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_512BYTES: threshold level is 512 bytes
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_768BYTES: threshold level is 768 bytes
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_1024BYTES: threshold level is 1024 bytes
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_1280BYTES: threshold level is 1280 bytes
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_1536BYTES: threshold level is 1536 bytes
  - 取值/补充：ENET_DEACTIVE_THRESHOLD_1792BYTES: threshold level is 1792 bytes
- `active` \\[in\\]: the threshold of the active flow control, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_ACTIVE_THRESHOLD_256BYTES: threshold level is 256 bytes
  - 取值/补充：ENET_ACTIVE_THRESHOLD_512BYTES: threshold level is 512 bytes
  - 取值/补充：ENET_ACTIVE_THRESHOLD_768BYTES: threshold level is 768 bytes
  - 取值/补充：ENET_ACTIVE_THRESHOLD_1024BYTES: threshold level is 1024 bytes
  - 取值/补充：ENET_ACTIVE_THRESHOLD_1280BYTES: threshold level is 1280 bytes
  - 取值/补充：ENET_ACTIVE_THRESHOLD_1536BYTES: threshold level is 1536 bytes
  - 取值/补充：ENET_ACTIVE_THRESHOLD_1792BYTES: threshold level is 1792 bytes
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1515](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1515)；[gd32h73x_75x_enet.c:1118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1118)。

### `enet_flowcontrol_feature_enable`

```c
void enet_flowcontrol_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable ENET flow control feature (API_ID(0x001BU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET flow control mode one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_ZERO_QUANTA_PAUSE: the automatic zero-quanta generation function
  - 取值/补充：ENET_TX_FLOWCONTROL: the flow control operation in the MAC
  - 取值/补充：ENET_RX_FLOWCONTROL: decoding function for the received pause frame and process it
  - 取值/补充：ENET_BACK_PRESSURE: back pressure operation in the MAC(only use in half-duplex mode)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1517](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1517)；[gd32h73x_75x_enet.c:1135](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1135)。

### `enet_flowcontrol_feature_disable`

```c
void enet_flowcontrol_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable ENET flow control feature (API_ID(0x001CU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET flow control mode one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_ZERO_QUANTA_PAUSE: the automatic zero-quanta generation function
  - 取值/补充：ENET_TX_FLOWCONTROL: the flow control operation in the MAC
  - 取值/补充：ENET_RX_FLOWCONTROL: decoding function for the received pause frame and process it
  - 取值/补充：ENET_BACK_PRESSURE: back pressure operation in the MAC(only use in half-duplex mode)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1519](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1519)；[gd32h73x_75x_enet.c:1160](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1160)。

### `enet_dmaprocess_state_get`

```c
uint32_t enet_dmaprocess_state_get(uint32_t enet_periph, enet_dmadirection_enum direction);
```

**说明：** get the dma transmit/receive process state (API_ID(0x001DU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `direction` \\[in\\]: choose the direction of dma process which users want to check, refer to enet_dmadirection_enum,
  only one parameter can be selected which is shown as below
  - 取值/补充：ENET_DMA_TX: dma transmit process
  - 取值/补充：ENET_DMA_RX: dma receive process
**返回值：**
- state of dma process, the value range shows below: ENET_RX_STATE_STOPPED, ENET_RX_STATE_FETCHING,
  ENET_RX_STATE_WAITING, ENET_RX_STATE_SUSPENDED, ENET_RX_STATE_CLOSING, ENET_RX_STATE_QUEUING, ENET_TX_STATE_STOPPED,
  ENET_TX_STATE_FETCHING, ENET_TX_STATE_WAITING, ENET_TX_STATE_READING, ENET_TX_STATE_SUSPENDED, ENET_TX_STATE_CLOSING

定义位置：[gd32h73x_75x_enet.h:1523](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1523)；[gd32h73x_75x_enet.c:1186](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1186)。

### `enet_dmaprocess_resume`

```c
void enet_dmaprocess_resume(uint32_t enet_periph, enet_dmadirection_enum direction);
```

**说明：** poll the DMA transmission/reception enable by writing any value to the ENET_DMA_TPEN/ENET_DMA_RPEN register,
  this will make the DMA to resume transmission/reception (API_ID(0x001EU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `direction` \\[in\\]: choose the direction of DMA process which users want to resume, refer to enet_dmadirection_enum,
  only one parameter can be selected which is shown as below
  - 取值/补充：ENET_DMA_TX: DMA transmit process
  - 取值/补充：ENET_DMA_RX: DMA receive process
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1525](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1525)；[gd32h73x_75x_enet.c:1204](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1204)。

### `enet_rxprocess_check_recovery`

```c
void enet_rxprocess_check_recovery(uint32_t enet_periph);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1527](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1527)。

### `enet_txfifo_flush`

```c
ErrStatus enet_txfifo_flush(uint32_t enet_periph);
```

**说明：** flush the ENET transmit FIFO, and wait until the flush operation completes (API_ID(0x001FU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- ErrStatus: ERROR or SUCCESS

定义位置：[gd32h73x_75x_enet.h:1529](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1529)；[gd32h73x_75x_enet.c:1219](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1219)。

### `enet_current_desc_address_get`

```c
uint32_t enet_current_desc_address_get(uint32_t enet_periph, enet_desc_reg_enum addr_get);
```

**说明：** get the transmit/receive address of current descriptor, or current buffer, or descriptor table (API_ID(0x0020U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `addr_get` \\[in\\]: choose the address which users want to get, refer to enet_desc_reg_enum, only one parameter can
  be selected which is shown as below
  - 取值/补充：ENET_RX_DESC_TABLE: the start address of the receive descriptor table
  - 取值/补充：ENET_RX_CURRENT_DESC: the start descriptor address of the current receive descriptor read by the RxDMA controller
  - 取值/补充：ENET_RX_CURRENT_BUFFER: the current receive buffer address being read by the RxDMA controller
  - 取值/补充：ENET_TX_DESC_TABLE: the start address of the transmit descriptor table
  - 取值/补充：ENET_TX_CURRENT_DESC: the start descriptor address of the current transmit descriptor read by the TxDMA controller
  - 取值/补充：ENET_TX_CURRENT_BUFFER: the current transmit buffer address being read by the TxDMA controller
**返回值：**
- address value

定义位置：[gd32h73x_75x_enet.h:1531](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1531)；[gd32h73x_75x_enet.c:1256](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1256)。

### `enet_desc_information_get`

```c
uint32_t enet_desc_information_get(uint32_t enet_periph, enet_descriptors_struct *desc, enet_descstate_enum info_get);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1533](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1533)。

### `enet_missed_frame_counter_get`

```c
void enet_missed_frame_counter_get(uint32_t enet_periph, uint32_t *rxfifo_drop, uint32_t *rxdma_drop);
```

**说明：** get the number of missed frames during receiving (API_ID(0x0021U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `rxfifo_drop` \\[out\\]: pointer to the number of frames dropped by RxFIFO
- `rxdma_drop` \\[out\\]: pointer to the number of frames missed by the RxDMA controller
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1535](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1535)；[gd32h73x_75x_enet.c:1271](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1271)。

### `enet_desc_flag_get`

```c
FlagStatus enet_desc_flag_get(enet_descriptors_struct *desc, uint32_t desc_flag);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1539](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1539)。

### `enet_desc_flag_set`

```c
void enet_desc_flag_set(enet_descriptors_struct *desc, uint32_t desc_flag);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1541](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1541)。

### `enet_desc_flag_clear`

```c
void enet_desc_flag_clear(enet_descriptors_struct *desc, uint32_t desc_flag);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1543](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1543)。

### `enet_rx_desc_immediate_receive_complete_interrupt`

```c
void enet_rx_desc_immediate_receive_complete_interrupt(enet_descriptors_struct *desc);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1545](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1545)。

### `enet_rx_desc_delay_receive_complete_interrupt`

```c
void enet_rx_desc_delay_receive_complete_interrupt(uint32_t enet_periph, enet_descriptors_struct *desc, uint32_t delay_time);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1547](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1547)。

### `enet_rxframe_drop`

```c
void enet_rxframe_drop(uint32_t enet_periph);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1549](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1549)。

### `enet_dma_feature_enable`

```c
void enet_dma_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable DMA feature (API_ID(0x0022U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of DMA mode, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_NO_FLUSH_RXFRAME: RxDMA does not flush frames function
  - 取值/补充：ENET_SECONDFRAME_OPT: TxDMA controller operate on second frame function
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1551](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1551)；[gd32h73x_75x_enet.c:1300](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1300)。

### `enet_dma_feature_disable`

```c
void enet_dma_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable DMA feature (API_ID(0x0023U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of DMA mode, one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_NO_FLUSH_RXFRAME: RxDMA does not flush frames function
  - 取值/补充：ENET_SECONDFRAME_OPT: TxDMA controller operate on second frame function
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1553](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1553)；[gd32h73x_75x_enet.c:1315](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1315)。

### `enet_rx_desc_enhanced_status_get`

```c
uint32_t enet_rx_desc_enhanced_status_get(enet_descriptors_struct *desc, uint32_t desc_status);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1559](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1559)。

### `enet_desc_select_enhanced_mode`

```c
void enet_desc_select_enhanced_mode(uint32_t enet_periph);
```

**说明：** configure descriptor to work in enhanced mode (API_ID(0x0024U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1561](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1561)；[gd32h73x_75x_enet.c:1327](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1327)。

### `enet_ptp_enhanced_descriptors_chain_init`

```c
void enet_ptp_enhanced_descriptors_chain_init(uint32_t enet_periph, enet_dmadirection_enum direction);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1563](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1563)。

### `enet_ptp_enhanced_descriptors_ring_init`

```c
void enet_ptp_enhanced_descriptors_ring_init(uint32_t enet_periph, enet_dmadirection_enum direction);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1565](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1565)。

### `enet_ptpframe_receive_enhanced_mode`

```c
ErrStatus enet_ptpframe_receive_enhanced_mode(uint32_t enet_periph, uint8_t buffer[], uint32_t bufsize, uint32_t timestamp[]);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1567](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1567)。

### `enet_ptpframe_transmit_enhanced_mode`

```c
ErrStatus enet_ptpframe_transmit_enhanced_mode(uint32_t enet_periph, uint8_t buffer[], uint32_t length, uint32_t timestamp[]);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1571](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1571)。

### `enet_desc_select_normal_mode`

```c
void enet_desc_select_normal_mode(uint32_t enet_periph);
```

**说明：** configure descriptor to work in normal mode (API_ID(0x0025U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1578](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1578)；[gd32h73x_75x_enet.c:1340](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1340)。

### `enet_ptp_normal_descriptors_chain_init`

```c
void enet_ptp_normal_descriptors_chain_init(uint32_t enet_periph, enet_dmadirection_enum direction, enet_descriptors_struct desc_ptptab[]);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1580](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1580)。

### `enet_ptp_normal_descriptors_ring_init`

```c
void enet_ptp_normal_descriptors_ring_init(uint32_t enet_periph, enet_dmadirection_enum direction, enet_descriptors_struct desc_ptptab[]);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1582](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1582)。

### `enet_ptpframe_receive_normal_mode`

```c
ErrStatus enet_ptpframe_receive_normal_mode(uint32_t enet_periph, uint8_t buffer[], uint32_t bufsize, uint32_t timestamp[]);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1584](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1584)。

### `enet_ptpframe_transmit_normal_mode`

```c
ErrStatus enet_ptpframe_transmit_normal_mode(uint32_t enet_periph, uint8_t buffer[], uint32_t length, uint32_t timestamp[]);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1588](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1588)。

### `enet_wum_filter_register_pointer_reset`

```c
void enet_wum_filter_register_pointer_reset(uint32_t enet_periph);
```

**说明：** wakeup frame filter register pointer reset (API_ID(0x0026U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1596](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1596)；[gd32h73x_75x_enet.c:1353](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1353)。

### `enet_wum_filter_config`

```c
void enet_wum_filter_config(uint32_t enet_periph, uint32_t pdata[]);
```

**说明：** set the remote wakeup frame registers (API_ID(0x0027U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `pdata` \\[in\\]: pointer to buffer data which is written to remote wakeup frame registers (8 words total)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1598](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1598)；[gd32h73x_75x_enet.c:1365](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1365)。

### `enet_wum_feature_enable`

```c
void enet_wum_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable wakeup management features (API_ID(0x0028U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_WUM_POWER_DOWN: power down mode
  - 取值/补充：ENET_WUM_MAGIC_PACKET_FRAME: enable a wakeup event due to magic packet reception
  - 取值/补充：ENET_WUM_WAKE_UP_FRAME: enable a wakeup event due to wakeup frame reception
  - 取值/补充：ENET_WUM_GLOBAL_UNICAST: any received unicast frame passed filter is considered to be a wakeup frame
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1600](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1600)；[gd32h73x_75x_enet.c:1386](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1386)。

### `enet_wum_feature_disable`

```c
void enet_wum_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable wakeup management features (API_ID(0x0029U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_WUM_MAGIC_PACKET_FRAME: enable a wakeup event due to magic packet reception
  - 取值/补充：ENET_WUM_WAKE_UP_FRAME: enable a wakeup event due to wakeup frame reception
  - 取值/补充：ENET_WUM_GLOBAL_UNICAST: any received unicast frame passed filter is considered to be a wakeup frame
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1602](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1602)；[gd32h73x_75x_enet.c:1401](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1401)。

### `enet_msc_counters_reset`

```c
void enet_msc_counters_reset(uint32_t enet_periph);
```

**说明：** reset the MAC statistics counters (API_ID(0x002AU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1606](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1606)；[gd32h73x_75x_enet.c:1412](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1412)。

### `enet_msc_feature_enable`

```c
void enet_msc_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable the MAC statistics counter features (API_ID(0x002BU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_MSC_COUNTER_STOP_ROLLOVER: counter stop rollover
  - 取值/补充：ENET_MSC_RESET_ON_READ: reset on read
  - 取值/补充：ENET_MSC_COUNTERS_FREEZE: MSC counter freeze
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1608](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1608)；[gd32h73x_75x_enet.c:1428](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1428)。

### `enet_msc_feature_disable`

```c
void enet_msc_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable the MAC statistics counter features (API_ID(0x002CU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_MSC_COUNTER_STOP_ROLLOVER: counter stop rollover
  - 取值/补充：ENET_MSC_RESET_ON_READ: reset on read
  - 取值/补充：ENET_MSC_COUNTERS_FREEZE: MSC counter freeze
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1610](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1610)；[gd32h73x_75x_enet.c:1443](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1443)。

### `enet_msc_counters_preset_config`

```c
void enet_msc_counters_preset_config(uint32_t enet_periph, enet_msc_preset_enum mode);
```

**说明：** configure MAC statistics counters preset mode (API_ID(0x002DU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `mode` \\[in\\]: MSC counters preset mode, refer to enet_msc_preset_enum, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MSC_PRESET_NONE: do not preset MSC counter
  - 取值/补充：ENET_MSC_PRESET_HALF: preset all MSC counters to almost-half(0x7FFF FFF0) value
  - 取值/补充：ENET_MSC_PRESET_FULL: preset all MSC counters to almost-full(0xFFFF FFF0) value
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1612](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1612)；[gd32h73x_75x_enet.c:1459](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1459)。

### `enet_msc_counters_get`

```c
uint32_t enet_msc_counters_get(uint32_t enet_periph, enet_msc_counter_enum counter);
```

**说明：** get MAC statistics counter (API_ID(0x002EU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `counter` \\[in\\]: MSC counters which is selected, refer to enet_msc_counter_enum, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MSC_TX_SCCNT: MSC transmitted good frames after a single collision counter
  - 取值/补充：ENET_MSC_TX_MSCCNT: MSC transmitted good frames after more than a single collision counter
  - 取值/补充：ENET_MSC_TX_TGFCNT: MSC transmitted good frames counter
  - 取值/补充：ENET_MSC_RX_RFCECNT: MSC received frames with CRC error counter
  - 取值/补充：ENET_MSC_RX_RFAECNT: MSC received frames with alignment error counter
  - 取值/补充：ENET_MSC_RX_RGUFCNT: MSC received good unicast frames counter
**返回值：**
- the MSC counter value

定义位置：[gd32h73x_75x_enet.h:1614](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1614)；[gd32h73x_75x_enet.c:1479](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1479)。

### `enet_ptp_feature_enable`

```c
void enet_ptp_feature_enable(uint32_t enet_periph, uint32_t feature);
```

**说明：** enable the PTP features (API_ID(0x002FU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET PTP mode one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_RXTX_TIMESTAMP: timestamp function for transmit and receive frames
  - 取值/补充：ENET_PTP_TIMESTAMP_INT: timestamp interrupt trigger
  - 取值/补充：ENET_ALL_RX_TIMESTAMP: all received frames are taken snapshot
  - 取值/补充：ENET_NONTYPE_FRAME_SNAPSHOT: take snapshot when received non type frame
  - 取值/补充：ENET_IPV6_FRAME_SNAPSHOT: take snapshot for IPv6 frame
  - 取值/补充：ENET_IPV4_FRAME_SNAPSHOT: take snapshot for IPv4 frame
  - 取值/补充：ENET_PTP_FRAME_USE_MACADDRESS_FILTER: use MAC address1-3 to filter the PTP frame
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1618](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1618)；[gd32h73x_75x_enet.c:1501](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1501)。

### `enet_ptp_feature_disable`

```c
void enet_ptp_feature_disable(uint32_t enet_periph, uint32_t feature);
```

**说明：** disable the PTP features (API_ID(0x0030U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `feature` \\[in\\]: the feature of ENET PTP mode one or more parameters can be selected which are shown as below
  - 取值/补充：ENET_RXTX_TIMESTAMP: timestamp function for transmit and receive frames
  - 取值/补充：ENET_PTP_TIMESTAMP_INT: timestamp interrupt trigger
  - 取值/补充：ENET_ALL_RX_TIMESTAMP: all received frames are taken snapshot
  - 取值/补充：ENET_NONTYPE_FRAME_SNAPSHOT: take snapshot when received non type frame
  - 取值/补充：ENET_IPV6_FRAME_SNAPSHOT: take snapshot for IPv6 frame
  - 取值/补充：ENET_IPV4_FRAME_SNAPSHOT: take snapshot for IPv4 frame
  - 取值/补充：ENET_PTP_FRAME_USE_MACADDRESS_FILTER: use MAC address1-3 to filter the PTP frame
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1620](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1620)；[gd32h73x_75x_enet.c:1521](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1521)。

### `enet_ptp_timestamp_function_config`

```c
ErrStatus enet_ptp_timestamp_function_config(uint32_t enet_periph, enet_ptp_function_enum func);
```

**说明：** configure the PTP timestamp function (API_ID(0x0031U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `func` \\[in\\]: only one parameter can be selected which is shown as below
  - 取值/补充：ENET_CKNT_ORDINARY: type of ordinary clock node type for timestamp
  - 取值/补充：ENET_CKNT_BOUNDARY: type of boundary clock node type for timestamp
  - 取值/补充：ENET_CKNT_END_TO_END: type of end-to-end transparent clock node type for timestamp
  - 取值/补充：ENET_CKNT_PEER_TO_PEER: type of peer-to-peer transparent clock node type for timestamp
  - 取值/补充：ENET_PTP_ADDEND_UPDATE: addend register update
  - 取值/补充：ENET_PTP_SYSTIME_UPDATE: timestamp update
  - 取值/补充：ENET_PTP_SYSTIME_INIT: timestamp initialize
  - 取值/补充：ENET_PTP_FINEMODE: the system timestamp uses the fine method for updating
  - 取值/补充：ENET_PTP_COARSEMODE: the system timestamp uses the coarse method for updating
  - 取值/补充：ENET_SUBSECOND_DIGITAL_ROLLOVER: digital rollover mode
  - 取值/补充：ENET_SUBSECOND_BINARY_ROLLOVER: binary rollover mode
  - 取值/补充：ENET_SNOOPING_PTP_VERSION_2: version 2
  - 取值/补充：ENET_SNOOPING_PTP_VERSION_1: version 1
  - 取值/补充：ENET_EVENT_TYPE_MESSAGES_SNAPSHOT: only event type messages are taken snapshot
  - 取值/补充：ENET_ALL_TYPE_MESSAGES_SNAPSHOT: all type messages are taken snapshot except announce, management and signaling message
  - 取值/补充：ENET_MASTER_NODE_MESSAGE_SNAPSHOT: snapshot is only take for master node message
  - 取值/补充：ENET_SLAVE_NODE_MESSAGE_SNAPSHOT: snapshot is only taken for slave node message
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_enet.h:1622](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1622)；[gd32h73x_75x_enet.c:1551](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1551)。

### `enet_ptp_subsecond_increment_config`

```c
void enet_ptp_subsecond_increment_config(uint32_t enet_periph, uint32_t subsecond);
```

**说明：** configure system time subsecond increment value (API_ID(0x0032U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `subsecond` \\[in\\]: the value will be added to the subsecond value of system time, this value must be between 0 and 0xFF
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1624](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1624)；[gd32h73x_75x_enet.c:1625](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1625)。

### `enet_ptp_timestamp_addend_config`

```c
void enet_ptp_timestamp_addend_config(uint32_t enet_periph, uint32_t add);
```

**说明：** adjusting the clock frequency only in fine update mode (API_ID(0x0033U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `add` \\[in\\]: the value will be added to the accumulator register to achieve time synchronization
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1626](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1626)；[gd32h73x_75x_enet.c:1637](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1637)。

### `enet_ptp_timestamp_update_config`

```c
void enet_ptp_timestamp_update_config(uint32_t enet_periph, uint32_t sign, uint32_t second, uint32_t subsecond);
```

**说明：** initialize or add/subtract to second of the system time (API_ID(0x0034U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `sign` \\[in\\]: timestamp update positive or negative sign, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_PTP_ADD_TO_TIME: timestamp update value is added to system time
  - 取值/补充：ENET_PTP_SUBSTRACT_FROM_TIME: timestamp update value is subtracted from system time
- `second` \\[in\\]: initializing or adding/subtracting to second of the system time
- `subsecond` \\[in\\]: the current subsecond of the system time with 0.46 ns accuracy if required accuracy is 20 ns
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1628](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1628)；[gd32h73x_75x_enet.c:1655](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1655)。

### `enet_ptp_expected_time_config`

```c
void enet_ptp_expected_time_config(uint32_t enet_periph, uint32_t second, uint32_t nanosecond);
```

**说明：** configure the expected target time (API_ID(0x0035U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `second` \\[in\\]: the expected target second time
- `nanosecond` \\[in\\]: the expected target nanosecond time (signed)
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1630](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1630)；[gd32h73x_75x_enet.c:1669](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1669)。

### `enet_ptp_system_time_get`

```c
void enet_ptp_system_time_get(uint32_t enet_periph, enet_ptp_systime_struct *systime_struct);
```

**说明：** get the current system time (API_ID(0x0036U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `systime_struct` \\[out\\]: pointer to a enet_ptp_systime_struct structure which contains parameters of PTP system
  time members of the structure and the member values are shown as below: second: 0x0 - 0xFFFF FFFF nanosecond: 0x0 -
  0x7FFF FFFF * 10^9 / 2^31 sign: ENET_PTP_TIME_POSITIVE, ENET_PTP_TIME_NEGATIVE
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1632](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1632)；[gd32h73x_75x_enet.c:1686](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1686)。

### `enet_ptp_pps_output_frequency_config`

```c
void enet_ptp_pps_output_frequency_config(uint32_t enet_periph, uint32_t freq);
```

**说明：** configure the PPS output frequency (API_ID(0x0037U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `freq` \\[in\\]: PPS output frequency, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_PPSOFC_1HZ: PPS output 1Hz frequency
  - 取值/补充：ENET_PPSOFC_2HZ: PPS output 2Hz frequency
  - 取值/补充：ENET_PPSOFC_4HZ: PPS output 4Hz frequency
  - 取值/补充：ENET_PPSOFC_8HZ: PPS output 8Hz frequency
  - 取值/补充：ENET_PPSOFC_16HZ: PPS output 16Hz frequency
  - 取值/补充：ENET_PPSOFC_32HZ: PPS output 32Hz frequency
  - 取值/补充：ENET_PPSOFC_64HZ: PPS output 64Hz frequency
  - 取值/补充：ENET_PPSOFC_128HZ: PPS output 128Hz frequency
  - 取值/补充：ENET_PPSOFC_256HZ: PPS output 256Hz frequency
  - 取值/补充：ENET_PPSOFC_512HZ: PPS output 512Hz frequency
  - 取值/补充：ENET_PPSOFC_1024HZ: PPS output 1024Hz frequency
  - 取值/补充：ENET_PPSOFC_2048HZ: PPS output 2048Hz frequency
  - 取值/补充：ENET_PPSOFC_4096HZ: PPS output 4096Hz frequency
  - 取值/补充：ENET_PPSOFC_8192HZ: PPS output 8192Hz frequency
  - 取值/补充：ENET_PPSOFC_16384HZ: PPS output 16384Hz frequency
  - 取值/补充：ENET_PPSOFC_32768HZ: PPS output 32768Hz frequency
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1634](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1634)；[gd32h73x_75x_enet.c:1733](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1733)。

### `enet_ptp_start`

```c
void enet_ptp_start(uint32_t enet_periph, int32_t updatemethod, uint32_t init_sec, uint32_t init_subsec, uint32_t carry_cfg, uint32_t accuracy_cfg);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1636](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1636)。

### `enet_ptp_finecorrection_adjfreq`

```c
void enet_ptp_finecorrection_adjfreq(uint32_t enet_periph, int32_t carry_cfg);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1638](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1638)。

### `enet_ptp_coarsecorrection_systime_update`

```c
void enet_ptp_coarsecorrection_systime_update(uint32_t enet_periph, enet_ptp_systime_struct *systime_struct);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1640](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1640)。

### `enet_ptp_finecorrection_settime`

```c
void enet_ptp_finecorrection_settime(uint32_t enet_periph, enet_ptp_systime_struct *systime_struct);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_enet.h:1642](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1642)。

### `enet_ptp_flag_get`

```c
FlagStatus enet_ptp_flag_get(uint32_t enet_periph, uint32_t flag);
```

**说明：** get the ptp flag status (API_ID(0x0038U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `flag` \\[in\\]: ptp flag status to be checked
  - 取值/补充：ENET_PTP_ADDEND_UPDATE: addend register update
  - 取值/补充：ENET_PTP_SYSTIME_UPDATE: timestamp update
  - 取值/补充：ENET_PTP_SYSTIME_INIT: timestamp initialize
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_enet.h:1644](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1644)；[gd32h73x_75x_enet.c:1748](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1748)。

### `enet_flag_get`

```c
FlagStatus enet_flag_get(uint32_t enet_periph, enet_flag_enum enet_flag);
```

**说明：** get the ENET MAC/MSC/PTP/DMA status flag (API_ID(0x0039U))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `enet_flag` \\[in\\]: ENET status flag, refer to enet_flag_enum, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_FLAG_MPKR: magic packet received flag
  - 取值/补充：ENET_MAC_FLAG_WUFR: wakeup frame received flag
  - 取值/补充：ENET_MAC_FLAG_FLOWCONTROL: flow control status flag
  - 取值/补充：ENET_MAC_FLAG_WUM: WUM status flag
  - 取值/补充：ENET_MAC_FLAG_MSC: MSC status flag
  - 取值/补充：ENET_MAC_FLAG_MSCR: MSC receive status flag
  - 取值/补充：ENET_MAC_FLAG_MSCT: MSC transmit status flag
  - 取值/补充：ENET_MAC_FLAG_TMST: time stamp trigger status flag
  - 取值/补充：ENET_PTP_FLAG_TSSCO: timestamp second counter overflow flag
  - 取值/补充：ENET_PTP_FLAG_TTM: target time match flag
  - 取值/补充：ENET_MSC_FLAG_RFCE: received frames CRC error flag
  - 取值/补充：ENET_MSC_FLAG_RFAE: received frames alignment error flag
  - 取值/补充：ENET_MSC_FLAG_RGUF: received good unicast frames flag
  - 取值/补充：ENET_MSC_FLAG_TGFSC: transmitted good frames single collision flag
  - 取值/补充：ENET_MSC_FLAG_TGFMSC: transmitted good frames more single collision flag
  - 取值/补充：ENET_MSC_FLAG_TGF: transmitted good frames flag
  - 取值/补充：ENET_DMA_FLAG_TS: transmit status flag
  - 取值/补充：ENET_DMA_FLAG_TPS: transmit process stopped status flag
  - 取值/补充：ENET_DMA_FLAG_TBU: transmit buffer unavailable status flag
  - 取值/补充：ENET_DMA_FLAG_TJT: transmit jabber timeout status flag
  - 取值/补充：ENET_DMA_FLAG_RO: receive overflow status flag
  - 取值/补充：ENET_DMA_FLAG_TU: transmit underflow status flag
  - 取值/补充：ENET_DMA_FLAG_RS: receive status flag
  - 取值/补充：ENET_DMA_FLAG_RBU: receive buffer unavailable status flag
  - 取值/补充：ENET_DMA_FLAG_RPS: receive process stopped status flag
  - 取值/补充：ENET_DMA_FLAG_RWT: receive watchdog timeout status flag
  - 取值/补充：ENET_DMA_FLAG_ET: early transmit status flag
  - 取值/补充：ENET_DMA_FLAG_FBE: fatal bus error status flag
  - 取值/补充：ENET_DMA_FLAG_ER: early receive status flag
  - 取值/补充：ENET_DMA_FLAG_AI: abnormal interrupt summary flag
  - 取值/补充：ENET_DMA_FLAG_NI: normal interrupt summary flag
  - 取值/补充：ENET_DMA_FLAG_EB_DMA_ERROR: DMA error flag
  - 取值/补充：ENET_DMA_FLAG_EB_TRANSFER_ERROR: transfer error flag
  - 取值/补充：ENET_DMA_FLAG_EB_ACCESS_ERROR: access error flag
  - 取值/补充：ENET_DMA_FLAG_MSC: MSC status flag
  - 取值/补充：ENET_DMA_FLAG_WUM: WUM status flag
  - 取值/补充：ENET_DMA_FLAG_TST: timestamp trigger status flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_enet.h:1647](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1647)；[gd32h73x_75x_enet.c:1804](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1804)。

### `enet_flag_clear`

```c
void enet_flag_clear(uint32_t enet_periph, enet_flag_clear_enum enet_flag);
```

**说明：** clear the ENET DMA status flag (API_ID(0x003AU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `enet_flag` \\[in\\]: ENET DMA flag clear, refer to enet_flag_clear_enum only one parameter can be selected which is shown as below
  - 取值/补充：ENET_DMA_FLAG_TS_CLR: transmit status flag clear
  - 取值/补充：ENET_DMA_FLAG_TPS_CLR: transmit process stopped status flag clear
  - 取值/补充：ENET_DMA_FLAG_TBU_CLR: transmit buffer unavailable status flag clear
  - 取值/补充：ENET_DMA_FLAG_TJT_CLR: transmit jabber timeout status flag clear
  - 取值/补充：ENET_DMA_FLAG_RO_CLR: receive overflow status flag clear
  - 取值/补充：ENET_DMA_FLAG_TU_CLR: transmit underflow status flag clear
  - 取值/补充：ENET_DMA_FLAG_RS_CLR: receive status flag clear
  - 取值/补充：ENET_DMA_FLAG_RBU_CLR: receive buffer unavailable status flag clear
  - 取值/补充：ENET_DMA_FLAG_RPS_CLR: receive process stopped status flag clear
  - 取值/补充：ENET_DMA_FLAG_RWT_CLR: receive watchdog timeout status flag clear
  - 取值/补充：ENET_DMA_FLAG_ET_CLR: early transmit status flag clear
  - 取值/补充：ENET_DMA_FLAG_FBE_CLR: fatal bus error status flag clear
  - 取值/补充：ENET_DMA_FLAG_ER_CLR: early receive status flag clear
  - 取值/补充：ENET_DMA_FLAG_AI_CLR: abnormal interrupt summary flag clear
  - 取值/补充：ENET_DMA_FLAG_NI_CLR: normal interrupt summary flag clear
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1649](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1649)；[gd32h73x_75x_enet.c:1838](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1838)。

### `enet_interrupt_enable`

```c
void enet_interrupt_enable(uint32_t enet_periph, enet_int_enum enet_int);
```

**说明：** enable ENET MAC/MSC/DMA interrupt (API_ID(0x003BU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `enet_int` \\[in\\]: ENET interrupt, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_INT_WUMIM: WUM interrupt mask
  - 取值/补充：ENET_MAC_INT_TMSTIM: timestamp trigger interrupt mask
  - 取值/补充：ENET_MSC_INT_RFCEIM: received frame CRC error interrupt mask
  - 取值/补充：ENET_MSC_INT_RFAEIM: received frames alignment error interrupt mask
  - 取值/补充：ENET_MSC_INT_RGUFIM: received good unicast frames interrupt mask
  - 取值/补充：ENET_MSC_INT_TGFSCIM: transmitted good frames single collision interrupt mask
  - 取值/补充：ENET_MSC_INT_TGFMSCIM: transmitted good frames more single collision interrupt mask
  - 取值/补充：ENET_MSC_INT_TGFIM: transmitted good frames interrupt mask
  - 取值/补充：ENET_DMA_INT_TIE: transmit interrupt enable
  - 取值/补充：ENET_DMA_INT_TPSIE: transmit process stopped interrupt enable
  - 取值/补充：ENET_DMA_INT_TBUIE: transmit buffer unavailable interrupt enable
  - 取值/补充：ENET_DMA_INT_TJTIE: transmit jabber timeout interrupt enable
  - 取值/补充：ENET_DMA_INT_ROIE: receive overflow interrupt enable
  - 取值/补充：ENET_DMA_INT_TUIE: transmit underflow interrupt enable
  - 取值/补充：ENET_DMA_INT_RIE: receive interrupt enable
  - 取值/补充：ENET_DMA_INT_RBUIE: receive buffer unavailable interrupt enable
  - 取值/补充：ENET_DMA_INT_RPSIE: receive process stopped interrupt enable
  - 取值/补充：ENET_DMA_INT_RWTIE: receive watchdog timeout interrupt enable
  - 取值/补充：ENET_DMA_INT_ETIE: early transmit interrupt enable
  - 取值/补充：ENET_DMA_INT_FBEIE: fatal bus error interrupt enable
  - 取值/补充：ENET_DMA_INT_ERIE: early receive interrupt enable
  - 取值/补充：ENET_DMA_INT_AIE: abnormal interrupt summary enable
  - 取值/补充：ENET_DMA_INT_NIE: normal interrupt summary enable
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1651](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1651)；[gd32h73x_75x_enet.c:1875](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1875)。

### `enet_interrupt_disable`

```c
void enet_interrupt_disable(uint32_t enet_periph, enet_int_enum enet_int);
```

**说明：** disable ENET MAC/MSC/DMA interrupt (API_ID(0x003CU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `enet_int` \\[in\\]: ENET interrupt, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_INT_WUMIM: WUM interrupt mask
  - 取值/补充：ENET_MAC_INT_TMSTIM: timestamp trigger interrupt mask
  - 取值/补充：ENET_MSC_INT_RFCEIM: received frame CRC error interrupt mask
  - 取值/补充：ENET_MSC_INT_RFAEIM: received frames alignment error interrupt mask
  - 取值/补充：ENET_MSC_INT_RGUFIM: received good unicast frames interrupt mask
  - 取值/补充：ENET_MSC_INT_TGFSCIM: transmitted good frames single collision interrupt mask
  - 取值/补充：ENET_MSC_INT_TGFMSCIM: transmitted good frames more single collision interrupt mask
  - 取值/补充：ENET_MSC_INT_TGFIM: transmitted good frames interrupt mask
  - 取值/补充：ENET_DMA_INT_TIE: transmit interrupt enable
  - 取值/补充：ENET_DMA_INT_TPSIE: transmit process stopped interrupt enable
  - 取值/补充：ENET_DMA_INT_TBUIE: transmit buffer unavailable interrupt enable
  - 取值/补充：ENET_DMA_INT_TJTIE: transmit jabber timeout interrupt enable
  - 取值/补充：ENET_DMA_INT_ROIE: receive overflow interrupt enable
  - 取值/补充：ENET_DMA_INT_TUIE: transmit underflow interrupt enable
  - 取值/补充：ENET_DMA_INT_RIE: receive interrupt enable
  - 取值/补充：ENET_DMA_INT_RBUIE: receive buffer unavailable interrupt enable
  - 取值/补充：ENET_DMA_INT_RPSIE: receive process stopped interrupt enable
  - 取值/补充：ENET_DMA_INT_RWTIE: receive watchdog timeout interrupt enable
  - 取值/补充：ENET_DMA_INT_ETIE: early transmit interrupt enable
  - 取值/补充：ENET_DMA_INT_FBEIE: fatal bus error interrupt enable
  - 取值/补充：ENET_DMA_INT_ERIE: early receive interrupt enable
  - 取值/补充：ENET_DMA_INT_AIE: abnormal interrupt summary enable
  - 取值/补充：ENET_DMA_INT_NIE: normal interrupt summary enable
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1653](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1653)；[gd32h73x_75x_enet.c:1917](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1917)。

### `enet_interrupt_flag_get`

```c
FlagStatus enet_interrupt_flag_get(uint32_t enet_periph, enet_int_flag_enum int_flag);
```

**说明：** get ENET MAC/MSC/DMA interrupt flag (API_ID(0x003DU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `int_flag` \\[in\\]: ENET interrupt flag, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_MAC_INT_FLAG_WUM: WUM status flag
  - 取值/补充：ENET_MAC_INT_FLAG_MSC: MSC status flag
  - 取值/补充：ENET_MAC_INT_FLAG_MSCR: MSC receive status flag
  - 取值/补充：ENET_MAC_INT_FLAG_MSCT: MSC transmit status flag
  - 取值/补充：ENET_MAC_INT_FLAG_TMST: time stamp trigger status flag
  - 取值/补充：ENET_MSC_INT_FLAG_RFCE: received frames CRC error flag
  - 取值/补充：ENET_MSC_INT_FLAG_RFAE: received frames alignment error flag
  - 取值/补充：ENET_MSC_INT_FLAG_RGUF: received good unicast frames flag
  - 取值/补充：ENET_MSC_INT_FLAG_TGFSC: transmitted good frames single collision flag
  - 取值/补充：ENET_MSC_INT_FLAG_TGFMSC: transmitted good frames more single collision flag
  - 取值/补充：ENET_MSC_INT_FLAG_TGF: transmitted good frames flag
  - 取值/补充：ENET_DMA_INT_FLAG_TS: transmit status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TPS: transmit process stopped status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TBU: transmit buffer unavailable status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TJT: transmit jabber timeout status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RO: receive overflow status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TU: transmit underflow status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RS: receive status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RBU: receive buffer unavailable status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RPS: receive process stopped status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RWT: receive watchdog timeout status flag
  - 取值/补充：ENET_DMA_INT_FLAG_ET: early transmit status flag
  - 取值/补充：ENET_DMA_INT_FLAG_FBE: fatal bus error status flag
  - 取值/补充：ENET_DMA_INT_FLAG_ER: early receive status flag
  - 取值/补充：ENET_DMA_INT_FLAG_AI: abnormal interrupt summary flag
  - 取值/补充：ENET_DMA_INT_FLAG_NI: normal interrupt summary flag
  - 取值/补充：ENET_DMA_INT_FLAG_MSC: MSC status flag
  - 取值/补充：ENET_DMA_INT_FLAG_WUM: WUM status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TST: timestamp trigger status flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_enet.h:1655](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1655)；[gd32h73x_75x_enet.c:1965](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1965)。

### `enet_interrupt_flag_clear`

```c
void enet_interrupt_flag_clear(uint32_t enet_periph, enet_int_flag_clear_enum int_flag_clear);
```

**说明：** clear ENET DMA interrupt flag (API_ID(0x003EU))
**参数：**
- `enet_periph` \\[in\\]: ENETx(x=0,1)
- `int_flag_clear` \\[in\\]: clear ENET interrupt flag, only one parameter can be selected which is shown as below
  - 取值/补充：ENET_DMA_INT_FLAG_TS_CLR: transmit status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TPS_CLR: transmit process stopped status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TBU_CLR: transmit buffer unavailable status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TJT_CLR: transmit jabber timeout status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RO_CLR: receive overflow status flag
  - 取值/补充：ENET_DMA_INT_FLAG_TU_CLR: transmit underflow status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RS_CLR: receive status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RBU_CLR: receive buffer unavailable status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RPS_CLR: receive process stopped status flag
  - 取值/补充：ENET_DMA_INT_FLAG_RWT_CLR: receive watchdog timeout status flag
  - 取值/补充：ENET_DMA_INT_FLAG_ET_CLR: early transmit status flag
  - 取值/补充：ENET_DMA_INT_FLAG_FBE_CLR: fatal bus error status flag
  - 取值/补充：ENET_DMA_INT_FLAG_ER_CLR: early receive status flag
  - 取值/补充：ENET_DMA_INT_FLAG_AI_CLR: abnormal interrupt summary flag
  - 取值/补充：ENET_DMA_INT_FLAG_NI_CLR: normal interrupt summary flag
**返回值：**
- none

定义位置：[gd32h73x_75x_enet.h:1657](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1657)；[gd32h73x_75x_enet.c:1999](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_enet.c#L1999)。

## 宏、寄存器与常量

共 736 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `ENET0` | `ENET_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L41) |
| `ENET1` | `(ENET_BASE + 0x00002000U)` | — | \[42\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L42) |
| `ENET_MAC_CFG(enetx)` | `REG32((enetx) + 0x00000000U)` | ethernet MAC configuration register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L45) |
| `ENET_MAC_FRMF(enetx)` | `REG32((enetx) + 0x00000004U)` | ethernet MAC frame filter register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L46) |
| `ENET_MAC_HLH(enetx)` | `REG32((enetx) + 0x00000008U)` | ethernet MAC hash list high register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L47) |
| `ENET_MAC_HLL(enetx)` | `REG32((enetx) + 0x0000000CU)` | ethernet MAC hash list low register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L48) |
| `ENET_MAC_PHY_CTL(enetx)` | `REG32((enetx) + 0x00000010U)` | ethernet MAC PHY control register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L49) |
| `ENET_MAC_PHY_DATA(enetx)` | `REG32((enetx) + 0x00000014U)` | ethernet MAC PHY data register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L50) |
| `ENET_MAC_FCTL(enetx)` | `REG32((enetx) + 0x00000018U)` | ethernet MAC flow control register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L51) |
| `ENET_MAC_VLT(enetx)` | `REG32((enetx) + 0x0000001CU)` | ethernet MAC VLAN tag register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L52) |
| `ENET_MAC_RWFF(enetx)` | `REG32((enetx) + 0x00000028U)` | ethernet MAC remote wakeup frame filter register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L53) |
| `ENET_MAC_WUM(enetx)` | `REG32((enetx) + 0x0000002CU)` | ethernet MAC wakeup management register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L54) |
| `ENET_MAC_DBG(enetx)` | `REG32((enetx) + 0x00000034U)` | ethernet MAC debug register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L55) |
| `ENET_MAC_INTF(enetx)` | `REG32((enetx) + 0x00000038U)` | ethernet MAC interrupt flag register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L56) |
| `ENET_MAC_INTMSK(enetx)` | `REG32((enetx) + 0x0000003CU)` | ethernet MAC interrupt mask register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L57) |
| `ENET_MAC_ADDR0H(enetx)` | `REG32((enetx) + 0x00000040U)` | ethernet MAC address 0 high register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L58) |
| `ENET_MAC_ADDR0L(enetx)` | `REG32((enetx) + 0x00000044U)` | ethernet MAC address 0 low register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L59) |
| `ENET_MAC_ADDR1H(enetx)` | `REG32((enetx) + 0x00000048U)` | ethernet MAC address 1 high register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L60) |
| `ENET_MAC_ADDR1L(enetx)` | `REG32((enetx) + 0x0000004CU)` | ethernet MAC address 1 low register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L61) |
| `ENET_MAC_ADDR2H(enetx)` | `REG32((enetx) + 0x00000050U)` | ethernet MAC address 2 high register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L62) |
| `ENET_MAC_ADDR2L(enetx)` | `REG32((enetx) + 0x00000054U)` | ethernet MAC address 2 low register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L63) |
| `ENET_MAC_ADDR3H(enetx)` | `REG32((enetx) + 0x00000058U)` | ethernet MAC address 3 high register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L64) |
| `ENET_MAC_ADDR3L(enetx)` | `REG32((enetx) + 0x0000005CU)` | ethernet MAC address 3 low register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L65) |
| `ENET_MAC_FCTH(enetx)` | `REG32((enetx) + 0x00001080U)` | ethernet MAC flow control threshold register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L66) |
| `ENET_MSC_CTL(enetx)` | `REG32((enetx) + 0x00000100U)` | ethernet MSC control register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L67) |
| `ENET_MSC_RINTF(enetx)` | `REG32((enetx) + 0x00000104U)` | ethernet MSC receive interrupt flag register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L68) |
| `ENET_MSC_TINTF(enetx)` | `REG32((enetx) + 0x00000108U)` | ethernet MSC transmit interrupt flag register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L69) |
| `ENET_MSC_RINTMSK(enetx)` | `REG32((enetx) + 0x0000010CU)` | ethernet MSC receive interrupt mask register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L70) |
| `ENET_MSC_TINTMSK(enetx)` | `REG32((enetx) + 0x00000110U)` | ethernet MSC transmit interrupt mask register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L71) |
| `ENET_MSC_SCCNT(enetx)` | `REG32((enetx) + 0x0000014CU)` | ethernet MSC transmitted good frames after a single collision counter register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L72) |
| `ENET_MSC_MSCCNT(enetx)` | `REG32((enetx) + 0x00000150U)` | ethernet MSC transmitted good frames after more than a single collision counter register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L73) |
| `ENET_MSC_TGFCNT(enetx)` | `REG32((enetx) + 0x00000168U)` | ethernet MSC transmitted good frames counter register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L74) |
| `ENET_MSC_RFCECNT(enetx)` | `REG32((enetx) + 0x00000194U)` | ethernet MSC received frames with CRC error counter register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L75) |
| `ENET_MSC_RFAECNT(enetx)` | `REG32((enetx) + 0x00000198U)` | ethernet MSC received frames with alignment error counter register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L76) |
| `ENET_MSC_RGUFCNT(enetx)` | `REG32((enetx) + 0x000001C4U)` | ethernet MSC received good unicast frames counter register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L77) |
| `ENET_PTP_TSCTL(enetx)` | `REG32((enetx) + 0x00000700U)` | ethernet PTP time stamp control register | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L78) |
| `ENET_PTP_SSINC(enetx)` | `REG32((enetx) + 0x00000704U)` | ethernet PTP subsecond increment register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L79) |
| `ENET_PTP_TSH(enetx)` | `REG32((enetx) + 0x00000708U)` | ethernet PTP time stamp high register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L80) |
| `ENET_PTP_TSL(enetx)` | `REG32((enetx) + 0x0000070CU)` | ethernet PTP time stamp low register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L81) |
| `ENET_PTP_TSUH(enetx)` | `REG32((enetx) + 0x00000710U)` | ethernet PTP time stamp update high register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L82) |
| `ENET_PTP_TSUL(enetx)` | `REG32((enetx) + 0x00000714U)` | ethernet PTP time stamp update low register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L83) |
| `ENET_PTP_TSADDEND(enetx)` | `REG32((enetx) + 0x00000718U)` | ethernet PTP time stamp addend register | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L84) |
| `ENET_PTP_ETH(enetx)` | `REG32((enetx) + 0x0000071CU)` | ethernet PTP expected time high register | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L85) |
| `ENET_PTP_ETL(enetx)` | `REG32((enetx) + 0x00000720U)` | ethernet PTP expected time low register | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L86) |
| `ENET_PTP_TSF(enetx)` | `REG32((enetx) + 0x00000728U)` | ethernet PTP time stamp flag register | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L87) |
| `ENET_PTP_PPSCTL(enetx)` | `REG32((enetx) + 0x0000072CU)` | ethernet PTP PPS control register | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L88) |
| `ENET_DMA_BCTL(enetx)` | `REG32((enetx) + 0x00001000U)` | ethernet DMA bus control register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L89) |
| `ENET_DMA_TPEN(enetx)` | `REG32((enetx) + 0x00001004U)` | ethernet DMA transmit poll enable register | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L90) |
| `ENET_DMA_RPEN(enetx)` | `REG32((enetx) + 0x00001008U)` | ethernet DMA receive poll enable register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L91) |
| `ENET_DMA_RDTADDR(enetx)` | `REG32((enetx) + 0x0000100CU)` | ethernet DMA receive descriptor table address register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L92) |
| `ENET_DMA_TDTADDR(enetx)` | `REG32((enetx) + 0x00001010U)` | ethernet DMA transmit descriptor table address register | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L93) |
| `ENET_DMA_STAT(enetx)` | `REG32((enetx) + 0x00001014U)` | ethernet DMA status register | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L94) |
| `ENET_DMA_CTL(enetx)` | `REG32((enetx) + 0x00001018U)` | ethernet DMA control register | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L95) |
| `ENET_DMA_INTEN(enetx)` | `REG32((enetx) + 0x0000101CU)` | ethernet DMA interrupt enable register | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L96) |
| `ENET_DMA_MFBOCNT(enetx)` | `REG32((enetx) + 0x00001020U)` | ethernet DMA missed frame and buffer overflow counter register | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L97) |
| `ENET_DMA_RSWDC(enetx)` | `REG32((enetx) + 0x00001024U)` | ethernet DMA receive state watchdog counter register | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L98) |
| `ENET_DMA_CTDADDR(enetx)` | `REG32((enetx) + 0x00001048U)` | ethernet DMA current transmit descriptor address register | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L99) |
| `ENET_DMA_CRDADDR(enetx)` | `REG32((enetx) + 0x0000104CU)` | ethernet DMA current receive descriptor address register | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L100) |
| `ENET_DMA_CTBADDR(enetx)` | `REG32((enetx) + 0x00001050U)` | ethernet DMA current transmit buffer address register | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L101) |
| `ENET_DMA_CRBADDR(enetx)` | `REG32((enetx) + 0x00001054U)` | ethernet DMA current receive buffer address register | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L102) |
| `ENET_MAC_CFG_REN` | `BIT(2)` | receiver enable | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L106) |
| `ENET_MAC_CFG_TEN` | `BIT(3)` | transmitter enable | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L107) |
| `ENET_MAC_CFG_DFC` | `BIT(4)` | defferal check | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L108) |
| `ENET_MAC_CFG_BOL` | `BITS(5,6)` | back-off limit | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L109) |
| `ENET_MAC_CFG_APCD` | `BIT(7)` | automatic pad/CRC drop | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L110) |
| `ENET_MAC_CFG_RTD` | `BIT(9)` | retry disable | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L111) |
| `ENET_MAC_CFG_IPFCO` | `BIT(10)` | IP frame checksum offload | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L112) |
| `ENET_MAC_CFG_DPM` | `BIT(11)` | duplex mode | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L113) |
| `ENET_MAC_CFG_LBM` | `BIT(12)` | loopback mode | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L114) |
| `ENET_MAC_CFG_ROD` | `BIT(13)` | receive own disable | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L115) |
| `ENET_MAC_CFG_SPD` | `BIT(14)` | fast eneternet speed | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L116) |
| `ENET_MAC_CFG_CSD` | `BIT(16)` | carrier sense disable | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L117) |
| `ENET_MAC_CFG_IGBS` | `BITS(17,19)` | inter-frame gap bit selection | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L118) |
| `ENET_MAC_CFG_JBD` | `BIT(22)` | jabber disable | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L119) |
| `ENET_MAC_CFG_WDD` | `BIT(23)` | watchdog disable | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L120) |
| `ENET_MAC_CFG_TFCD` | `BIT(25)` | type frame CRC dropping | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L121) |
| `ENET_MAC_FRMF_PM` | `BIT(0)` | promiscuous mode | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L124) |
| `ENET_MAC_FRMF_HUF` | `BIT(1)` | hash unicast filter | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L125) |
| `ENET_MAC_FRMF_HMF` | `BIT(2)` | hash multicast filter | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L126) |
| `ENET_MAC_FRMF_DAIFLT` | `BIT(3)` | destination address inverse filtering enable | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L127) |
| `ENET_MAC_FRMF_MFD` | `BIT(4)` | multicast filter disable | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L128) |
| `ENET_MAC_FRMF_BFRMD` | `BIT(5)` | broadcast frame disable | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L129) |
| `ENET_MAC_FRMF_PCFRM` | `BITS(6,7)` | pass control frames | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L130) |
| `ENET_MAC_FRMF_SAIFLT` | `BIT(8)` | source address inverse filtering | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L131) |
| `ENET_MAC_FRMF_SAFLT` | `BIT(9)` | source address filter | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L132) |
| `ENET_MAC_FRMF_HPFLT` | `BIT(10)` | hash or perfect filter | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L133) |
| `ENET_MAC_FRMF_FAR` | `BIT(31)` | frames all receive | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L134) |
| `ENET_MAC_HLH_HLH` | `BITS(0,31)` | hash list high | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L137) |
| `ENET_MAC_HLL_HLL` | `BITS(0,31)` | hash list low | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L140) |
| `ENET_MAC_PHY_CTL_PB` | `BIT(0)` | PHY busy | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L143) |
| `ENET_MAC_PHY_CTL_PW` | `BIT(1)` | PHY write | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L144) |
| `ENET_MAC_PHY_CTL_CLR` | `BITS(2,4)` | clock range | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L145) |
| `ENET_MAC_PHY_CTL_PR` | `BITS(6,10)` | PHY register | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L146) |
| `ENET_MAC_PHY_CTL_PA` | `BITS(11,15)` | PHY address | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L147) |
| `ENET_MAC_PHY_DATA_PD` | `BITS(0,15)` | PHY data | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L150) |
| `ENET_MAC_FCTL_FLCBBKPA` | `BIT(0)` | flow control busy(in full duplex mode)/backpressure activate(in half duplex mode) | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L153) |
| `ENET_MAC_FCTL_TFCEN` | `BIT(1)` | transmit flow control enable | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L154) |
| `ENET_MAC_FCTL_RFCEN` | `BIT(2)` | receive flow control enable | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L155) |
| `ENET_MAC_FCTL_UPFDT` | `BIT(3)` | unicast pause frame detect | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L156) |
| `ENET_MAC_FCTL_PLTS` | `BITS(4,5)` | pause low threshold | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L157) |
| `ENET_MAC_FCTL_DZQP` | `BIT(7)` | disable zero-quanta pause | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L158) |
| `ENET_MAC_FCTL_PTM` | `BITS(16,31)` | pause time | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L159) |
| `ENET_MAC_VLT_VLTI` | `BITS(0,15)` | VLAN tag identifier(for receive frames) | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L162) |
| `ENET_MAC_VLT_VLTC` | `BIT(16)` | 12-bit VLAN tag comparison | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L163) |
| `ENET_MAC_RWFF_DATA` | `BITS(0,31)` | wakeup frame filter register data | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L166) |
| `ENET_MAC_WUM_PWD` | `BIT(0)` | power down | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L169) |
| `ENET_MAC_WUM_MPEN` | `BIT(1)` | magic packet enable | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L170) |
| `ENET_MAC_WUM_WFEN` | `BIT(2)` | wakeup frame enable | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L171) |
| `ENET_MAC_WUM_MPKR` | `BIT(5)` | magic packet received | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L172) |
| `ENET_MAC_WUM_WUFR` | `BIT(6)` | wakeup frame received | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L173) |
| `ENET_MAC_WUM_GU` | `BIT(9)` | global unicast | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L174) |
| `ENET_MAC_WUM_WUFFRPR` | `BIT(31)` | wakeup frame filter register pointer reset | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L175) |
| `ENET_MAC_DBG_MRNI` | `BIT(0)` | MAC receive state not idle | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L178) |
| `ENET_MAC_DBG_RXAFS` | `BITS(1,2)` | Rx asynchronous FIFO status | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L179) |
| `ENET_MAC_DBG_RXFW` | `BIT(4)` | RxFIFO is writing | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L180) |
| `ENET_MAC_DBG_RXFRS` | `BITS(5,6)` | RxFIFO read operation status | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L181) |
| `ENET_MAC_DBG_RXFS` | `BITS(8,9)` | RxFIFO state | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L182) |
| `ENET_MAC_DBG_MTNI` | `BIT(16)` | MAC transmit state not idle | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L183) |
| `ENET_MAC_DBG_SOMT` | `BITS(17,18)` | status of mac transmitter | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L184) |
| `ENET_MAC_DBG_PCS` | `BIT(19)` | pause condition status | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L185) |
| `ENET_MAC_DBG_TXFRS` | `BITS(20,21)` | TxFIFO read operation status | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L186) |
| `ENET_MAC_DBG_TXFW` | `BIT(22)` | TxFIFO is writing | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L187) |
| `ENET_MAC_DBG_TXFNE` | `BIT(24)` | TxFIFO not empty flag | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L188) |
| `ENET_MAC_DBG_TXFF` | `BIT(25)` | TxFIFO full flag | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L189) |
| `ENET_MAC_INTF_WUM` | `BIT(3)` | WUM status | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L192) |
| `ENET_MAC_INTF_MSC` | `BIT(4)` | MSC status | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L193) |
| `ENET_MAC_INTF_MSCR` | `BIT(5)` | MSC receive status | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L194) |
| `ENET_MAC_INTF_MSCT` | `BIT(6)` | MSC transmit status | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L195) |
| `ENET_MAC_INTF_TMST` | `BIT(9)` | timestamp trigger status | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L196) |
| `ENET_MAC_INTMSK_WUMIM` | `BIT(3)` | WUM interrupt mask | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L199) |
| `ENET_MAC_INTMSK_TMSTIM` | `BIT(9)` | timestamp trigger interrupt mask | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L200) |
| `ENET_MAC_ADDR0H_ADDR0H` | `BITS(0,15)` | MAC address0 high | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L203) |
| `ENET_MAC_ADDR0H_MO` | `BIT(31)` | always read 1 and must be kept | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L204) |
| `ENET_MAC_ADDR0L_ADDR0L` | `BITS(0,31)` | MAC address0 low | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L207) |
| `ENET_MAC_ADDR1H_ADDR1H` | `BITS(0,15)` | MAC address1 high | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L210) |
| `ENET_MAC_ADDR1H_MB` | `BITS(24,29)` | mask byte | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L211) |
| `ENET_MAC_ADDR1H_SAF` | `BIT(30)` | source address filter | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L212) |
| `ENET_MAC_ADDR1H_AFE` | `BIT(31)` | address filter enable | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L213) |
| `ENET_MAC_ADDR1L_ADDR1L` | `BITS(0,31)` | MAC address1 low | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L216) |
| `ENET_MAC_ADDR2H_ADDR2H` | `BITS(0,15)` | MAC address2 high | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L219) |
| `ENET_MAC_ADDR2H_MB` | `BITS(24,29)` | mask byte | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L220) |
| `ENET_MAC_ADDR2H_SAF` | `BIT(30)` | source address filter | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L221) |
| `ENET_MAC_ADDR2H_AFE` | `BIT(31)` | address filter enable | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L222) |
| `ENET_MAC_ADDR2L_ADDR2L` | `BITS(0,31)` | MAC address2 low | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L225) |
| `ENET_MAC_ADDR3H_ADDR3H` | `BITS(0,15)` | MAC address3 high | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L228) |
| `ENET_MAC_ADDR3H_MB` | `BITS(24,29)` | mask byte | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L229) |
| `ENET_MAC_ADDR3H_SAF` | `BIT(30)` | source address filter | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L230) |
| `ENET_MAC_ADDR3H_AFE` | `BIT(31)` | address filter enable | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L231) |
| `ENET_MAC_ADDR3L_ADDR3L` | `BITS(0,31)` | MAC address3 low | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L234) |
| `ENET_MAC_FCTH_RFA` | `BITS(0,2)` | threshold of active flow control | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L237) |
| `ENET_MAC_FCTH_RFD` | `BITS(4,6)` | threshold of deactive flow control | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L238) |
| `ENET_MSC_CTL_CTR` | `BIT(0)` | counter reset | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L241) |
| `ENET_MSC_CTL_CTSR` | `BIT(1)` | counter stop rollover | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L242) |
| `ENET_MSC_CTL_RTOR` | `BIT(2)` | reset on read | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L243) |
| `ENET_MSC_CTL_MCFZ` | `BIT(3)` | MSC counter freeze | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L244) |
| `ENET_MSC_CTL_PMC` | `BIT(4)` | preset MSC counter | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L245) |
| `ENET_MSC_CTL_AFHPM` | `BIT(5)` | almost full or half preset mode | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L246) |
| `ENET_MSC_RINTF_RFCE` | `BIT(5)` | received frames CRC error | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L249) |
| `ENET_MSC_RINTF_RFAE` | `BIT(6)` | received frames alignment error | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L250) |
| `ENET_MSC_RINTF_RGUF` | `BIT(17)` | receive good unicast frames | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L251) |
| `ENET_MSC_TINTF_TGFSC` | `BIT(14)` | transmitted good frames single collision | \[254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L254) |
| `ENET_MSC_TINTF_TGFMSC` | `BIT(15)` | transmitted good frames more single collision | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L255) |
| `ENET_MSC_TINTF_TGF` | `BIT(21)` | transmitted good frames | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L256) |
| `ENET_MSC_RINTMSK_RFCEIM` | `BIT(5)` | received frame CRC error interrupt mask | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L259) |
| `ENET_MSC_RINTMSK_RFAEIM` | `BIT(6)` | received frames alignment error interrupt mask | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L260) |
| `ENET_MSC_RINTMSK_RGUFIM` | `BIT(17)` | received good unicast frames interrupt mask | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L261) |
| `ENET_MSC_TINTMSK_TGFSCIM` | `BIT(14)` | transmitted good frames single collision interrupt mask | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L264) |
| `ENET_MSC_TINTMSK_TGFMSCIM` | `BIT(15)` | transmitted good frames more single collision interrupt mask | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L265) |
| `ENET_MSC_TINTMSK_TGFIM` | `BIT(21)` | transmitted good frames interrupt mask | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L266) |
| `ENET_MSC_SCCNT_SCC` | `BITS(0,31)` | transmitted good frames single collision counter | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L269) |
| `ENET_MSC_MSCCNT_MSCC` | `BITS(0,31)` | transmitted good frames more one single collision counter | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L272) |
| `ENET_MSC_TGFCNT_TGF` | `BITS(0,31)` | transmitted good frames counter | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L275) |
| `ENET_MSC_RFCECNT_RFCER` | `BITS(0,31)` | received frames with CRC error counter | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L278) |
| `ENET_MSC_RFAECNT_RFAER` | `BITS(0,31)` | received frames alignment error counter | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L281) |
| `ENET_MSC_RGUFCNT_RGUF` | `BITS(0,31)` | received good unicast frames counter | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L284) |
| `ENET_PTP_TSCTL_TMSEN` | `BIT(0)` | timestamp enable | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L287) |
| `ENET_PTP_TSCTL_TMSFCU` | `BIT(1)` | timestamp fine or coarse update | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L288) |
| `ENET_PTP_TSCTL_TMSSTI` | `BIT(2)` | timestamp system time initialize | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L289) |
| `ENET_PTP_TSCTL_TMSSTU` | `BIT(3)` | timestamp system time update | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L290) |
| `ENET_PTP_TSCTL_TMSITEN` | `BIT(4)` | timestamp interrupt trigger enable | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L291) |
| `ENET_PTP_TSCTL_TMSARU` | `BIT(5)` | timestamp addend register update | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L292) |
| `ENET_PTP_TSCTL_ARFSEN` | `BIT(8)` | all received frames snapshot enable | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L293) |
| `ENET_PTP_TSCTL_SCROM` | `BIT(9)` | subsecond counter rollover mode | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L294) |
| `ENET_PTP_TSCTL_PFSV` | `BIT(10)` | PTP frame snooping version | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L295) |
| `ENET_PTP_TSCTL_ESEN` | `BIT(11)` | received Ethernet snapshot enable | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L296) |
| `ENET_PTP_TSCTL_IP6SEN` | `BIT(12)` | received IPv6 snapshot enable | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L297) |
| `ENET_PTP_TSCTL_IP4SEN` | `BIT(13)` | received IPv4 snapshot enable | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L298) |
| `ENET_PTP_TSCTL_ETMSEN` | `BIT(14)` | received event type message snapshot enable | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L299) |
| `ENET_PTP_TSCTL_MNMSEN` | `BIT(15)` | received master node message snapshot enable | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L300) |
| `ENET_PTP_TSCTL_CKNT` | `BITS(16,17)` | clock node type for time stamp | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L301) |
| `ENET_PTP_TSCTL_MAFEN` | `BIT(18)` | MAC address filter enable for PTP frame | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L302) |
| `ENET_PTP_SSINC_STMSSI` | `BITS(0,7)` | system time subsecond increment | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L305) |
| `ENET_PTP_TSH_STMS` | `BITS(0,31)` | system time second | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L308) |
| `ENET_PTP_TSL_STMSS` | `BITS(0,30)` | system time subseconds | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L311) |
| `ENET_PTP_TSL_STS` | `BIT(31)` | system time sign | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L312) |
| `ENET_PTP_TSUH_TMSUS` | `BITS(0,31)` | timestamp update seconds | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L315) |
| `ENET_PTP_TSUL_TMSUSS` | `BITS(0,30)` | timestamp update subseconds | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L318) |
| `ENET_PTP_TSUL_TMSUPNS` | `BIT(31)` | timestamp update positive or negative sign | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L319) |
| `ENET_PTP_TSADDEND_TMSA` | `BITS(0,31)` | timestamp addend | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L322) |
| `ENET_PTP_ETH_ETSH` | `BITS(0,31)` | expected time high | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L325) |
| `ENET_PTP_ETL_ETSL` | `BITS(0,31)` | expected time low | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L328) |
| `ENET_PTP_TSF_TSSCO` | `BIT(0)` | timestamp second counter overflow | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L331) |
| `ENET_PTP_TSF_TTM` | `BIT(1)` | target time match | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L332) |
| `ENET_PTP_PPSCTL_PPSOFC` | `BITS(0,3)` | PPS output frequency configure | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L335) |
| `ENET_DMA_BCTL_SWR` | `BIT(0)` | software reset | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L338) |
| `ENET_DMA_BCTL_DAB` | `BIT(1)` | DMA arbitration | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L339) |
| `ENET_DMA_BCTL_DPSL` | `BITS(2,6)` | descriptor skip length | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L340) |
| `ENET_DMA_BCTL_DFM` | `BIT(7)` | descriptor format mode | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L341) |
| `ENET_DMA_BCTL_PGBL` | `BITS(8,13)` | programmable burst length | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L342) |
| `ENET_DMA_BCTL_RTPR` | `BITS(14,15)` | RxDMA and TxDMA transfer priority ratio | \[343\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L343) |
| `ENET_DMA_BCTL_FB` | `BIT(16)` | fixed Burst | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L344) |
| `ENET_DMA_BCTL_RXDP` | `BITS(17,22)` | RxDMA PGBL | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L345) |
| `ENET_DMA_BCTL_UIP` | `BIT(23)` | use independent PGBL | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L346) |
| `ENET_DMA_BCTL_FPBL` | `BIT(24)` | four times PGBL mode | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L347) |
| `ENET_DMA_BCTL_AA` | `BIT(25)` | address-aligned | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L348) |
| `ENET_DMA_BCTL_MB` | `BIT(26)` | mixed burst | \[349\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L349) |
| `ENET_DMA_TPEN_TPE` | `BITS(0,31)` | transmit poll enable | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L352) |
| `ENET_DMA_RPEN_RPE` | `BITS(0,31)` | receive poll enable | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L355) |
| `ENET_DMA_RDTADDR_SRT` | `BITS(0,31)` | start address of receive table | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L358) |
| `ENET_DMA_TDTADDR_STT` | `BITS(0,31)` | start address of transmit table | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L361) |
| `ENET_DMA_STAT_TS` | `BIT(0)` | transmit status | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L364) |
| `ENET_DMA_STAT_TPS` | `BIT(1)` | transmit process stopped status | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L365) |
| `ENET_DMA_STAT_TBU` | `BIT(2)` | transmit buffer unavailable status | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L366) |
| `ENET_DMA_STAT_TJT` | `BIT(3)` | transmit jabber timeout status | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L367) |
| `ENET_DMA_STAT_RO` | `BIT(4)` | receive overflow status | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L368) |
| `ENET_DMA_STAT_TU` | `BIT(5)` | transmit underflow status | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L369) |
| `ENET_DMA_STAT_RS` | `BIT(6)` | receive status | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L370) |
| `ENET_DMA_STAT_RBU` | `BIT(7)` | receive buffer unavailable status | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L371) |
| `ENET_DMA_STAT_RPS` | `BIT(8)` | receive process stopped status | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L372) |
| `ENET_DMA_STAT_RWT` | `BIT(9)` | receive watchdog timeout status | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L373) |
| `ENET_DMA_STAT_ET` | `BIT(10)` | early transmit status | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L374) |
| `ENET_DMA_STAT_FBE` | `BIT(13)` | fatal bus error status | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L375) |
| `ENET_DMA_STAT_ER` | `BIT(14)` | early receive status | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L376) |
| `ENET_DMA_STAT_AI` | `BIT(15)` | abnormal interrupt summary | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L377) |
| `ENET_DMA_STAT_NI` | `BIT(16)` | normal interrupt summary | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L378) |
| `ENET_DMA_STAT_RP` | `BITS(17,19)` | receive process state | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L379) |
| `ENET_DMA_STAT_TP` | `BITS(20,22)` | transmit process state | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L380) |
| `ENET_DMA_STAT_EB` | `BITS(23,25)` | error bits status | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L381) |
| `ENET_DMA_STAT_MSC` | `BIT(27)` | MSC status | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L382) |
| `ENET_DMA_STAT_WUM` | `BIT(28)` | WUM status | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L383) |
| `ENET_DMA_STAT_TST` | `BIT(29)` | timestamp trigger status | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L384) |
| `ENET_DMA_CTL_SRE` | `BIT(1)` | start/stop receive enable | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L387) |
| `ENET_DMA_CTL_OSF` | `BIT(2)` | operate on second frame | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L388) |
| `ENET_DMA_CTL_RTHC` | `BITS(3,4)` | receive threshold control | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L389) |
| `ENET_DMA_CTL_FUF` | `BIT(6)` | forward undersized good frames | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L390) |
| `ENET_DMA_CTL_FERF` | `BIT(7)` | forward error frames | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L391) |
| `ENET_DMA_CTL_STE` | `BIT(13)` | start/stop transmission enable | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L392) |
| `ENET_DMA_CTL_TTHC` | `BITS(14,16)` | transmit threshold control | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L393) |
| `ENET_DMA_CTL_FTF` | `BIT(20)` | flush transmit FIFO | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L394) |
| `ENET_DMA_CTL_TSFD` | `BIT(21)` | transmit store-and-forward | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L395) |
| `ENET_DMA_CTL_DAFRF` | `BIT(24)` | disable flushing of received frames | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L396) |
| `ENET_DMA_CTL_RSFD` | `BIT(25)` | receive store-and-forward | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L397) |
| `ENET_DMA_CTL_DTCERFD` | `BIT(26)` | dropping of TCP/IP checksum error frames disable | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L398) |
| `ENET_DMA_INTEN_TIE` | `BIT(0)` | transmit interrupt enable | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L401) |
| `ENET_DMA_INTEN_TPSIE` | `BIT(1)` | transmit process stopped interrupt enable | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L402) |
| `ENET_DMA_INTEN_TBUIE` | `BIT(2)` | transmit buffer unavailable interrupt enable | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L403) |
| `ENET_DMA_INTEN_TJTIE` | `BIT(3)` | transmit jabber timeout interrupt enable | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L404) |
| `ENET_DMA_INTEN_ROIE` | `BIT(4)` | receive overflow interrupt enable | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L405) |
| `ENET_DMA_INTEN_TUIE` | `BIT(5)` | transmit underflow interrupt enable | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L406) |
| `ENET_DMA_INTEN_RIE` | `BIT(6)` | receive interrupt enable | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L407) |
| `ENET_DMA_INTEN_RBUIE` | `BIT(7)` | receive buffer unavailable interrupt enable | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L408) |
| `ENET_DMA_INTEN_RPSIE` | `BIT(8)` | receive process stopped interrupt enable | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L409) |
| `ENET_DMA_INTEN_RWTIE` | `BIT(9)` | receive watchdog timeout interrupt enable | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L410) |
| `ENET_DMA_INTEN_ETIE` | `BIT(10)` | early transmit interrupt enable | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L411) |
| `ENET_DMA_INTEN_FBEIE` | `BIT(13)` | fatal bus error interrupt enable | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L412) |
| `ENET_DMA_INTEN_ERIE` | `BIT(14)` | early receive interrupt enable | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L413) |
| `ENET_DMA_INTEN_AIE` | `BIT(15)` | abnormal interrupt summary enable | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L414) |
| `ENET_DMA_INTEN_NIE` | `BIT(16)` | normal interrupt summary enable | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L415) |
| `ENET_DMA_MFBOCNT_MSFC` | `BITS(0,15)` | missed frames by the controller | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L418) |
| `ENET_DMA_MFBOCNT_MSFA` | `BITS(17,27)` | missed frames by the application | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L419) |
| `ENET_DMA_RSWDC_WDCFRS` | `BITS(0,7)` | watchdog counter for receive status (RS) | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L422) |
| `ENET_DMA_CTDADDR_TDAP` | `BITS(0,31)` | transmit descriptor address pointer | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L425) |
| `ENET_DMA_CRDADDR_RDAP` | `BITS(0,31)` | receive descriptor address pointer | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L428) |
| `ENET_DMA_CTBADDR_TBAP` | `BITS(0,31)` | transmit buffer address pointer | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L431) |
| `ENET_DMA_CRBADDR_RBAP` | `BITS(0,31)` | receive buffer address pointer | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L434) |
| `ENET_TDES0_DB` | `BIT(0)` | deferred | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L437) |
| `ENET_TDES0_UFE` | `BIT(1)` | underflow error | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L438) |
| `ENET_TDES0_EXD` | `BIT(2)` | excessive deferral | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L439) |
| `ENET_TDES0_COCNT` | `BITS(3,6)` | collision count | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L440) |
| `ENET_TDES0_VFRM` | `BIT(7)` | VLAN frame | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L441) |
| `ENET_TDES0_ECO` | `BIT(8)` | excessive collision | \[442\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L442) |
| `ENET_TDES0_LCO` | `BIT(9)` | late collision | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L443) |
| `ENET_TDES0_NCA` | `BIT(10)` | no carrier | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L444) |
| `ENET_TDES0_LCA` | `BIT(11)` | loss of carrier | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L445) |
| `ENET_TDES0_IPPE` | `BIT(12)` | IP payload error | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L446) |
| `ENET_TDES0_FRMF` | `BIT(13)` | frame flushed | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L447) |
| `ENET_TDES0_JT` | `BIT(14)` | jabber timeout | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L448) |
| `ENET_TDES0_ES` | `BIT(15)` | error summary | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L449) |
| `ENET_TDES0_IPHE` | `BIT(16)` | IP header error | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L450) |
| `ENET_TDES0_TTMSS` | `BIT(17)` | transmit timestamp status | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L451) |
| `ENET_TDES0_TCHM` | `BIT(20)` | the second address chained mode | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L452) |
| `ENET_TDES0_TERM` | `BIT(21)` | transmit end of ring mode | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L453) |
| `ENET_TDES0_CM` | `BITS(22,23)` | checksum mode | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L454) |
| `ENET_TDES0_TTSEN` | `BIT(25)` | transmit timestamp function enable | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L455) |
| `ENET_TDES0_DPAD` | `BIT(26)` | disable adding pad | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L456) |
| `ENET_TDES0_DCRC` | `BIT(27)` | disable CRC | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L457) |
| `ENET_TDES0_FSG` | `BIT(28)` | first segment | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L458) |
| `ENET_TDES0_LSG` | `BIT(29)` | last segment | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L459) |
| `ENET_TDES0_INTC` | `BIT(30)` | interrupt on completion | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L460) |
| `ENET_TDES0_DAV` | `BIT(31)` | DAV bit | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L461) |
| `ENET_TDES1_TB1S` | `BITS(0,12)` | transmit buffer 1 size | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L464) |
| `ENET_TDES1_TB2S` | `BITS(16,28)` | transmit buffer 2 size | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L465) |
| `ENET_TDES2_TB1AP` | `BITS(0,31)` | transmit buffer 1 address pointer/transmit frame timestamp low 32-bit value | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L468) |
| `ENET_TDES3_TB2AP` | `BITS(0,31)` | transmit buffer 2 address pointer (or next descriptor address) / transmit frame timestamp high 32-bit value | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L471) |
| `SELECT_DESCRIPTORS_ENHANCED_MODE` | `0U` | — | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L474) |
| `ENET_TDES6_TTSL` | `BITS(0,31)` | transmit frame timestamp low 32-bit value | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L479) |
| `ENET_TDES7_TTSH` | `BITS(0,31)` | transmit frame timestamp high 32-bit value | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L482) |
| `ENET_RDES0_PCERR` | `BIT(0)` | payload checksum error | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L486) |
| `ENET_RDES0_EXSV` | `BIT(0)` | extended status valid | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L487) |
| `ENET_RDES0_CERR` | `BIT(1)` | CRC error | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L488) |
| `ENET_RDES0_DBERR` | `BIT(2)` | dribble bit error | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L489) |
| `ENET_RDES0_RERR` | `BIT(3)` | receive error | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L490) |
| `ENET_RDES0_RWDT` | `BIT(4)` | receive watchdog timeout | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L491) |
| `ENET_RDES0_FRMT` | `BIT(5)` | frame type | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L492) |
| `ENET_RDES0_LCO` | `BIT(6)` | late collision | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L493) |
| `ENET_RDES0_IPHERR` | `BIT(7)` | IP frame header error | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L494) |
| `ENET_RDES0_TSV` | `BIT(7)` | timestamp valid | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L495) |
| `ENET_RDES0_LDES` | `BIT(8)` | last descriptor | \[496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L496) |
| `ENET_RDES0_FDES` | `BIT(9)` | first descriptor | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L497) |
| `ENET_RDES0_VTAG` | `BIT(10)` | VLAN tag | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L498) |
| `ENET_RDES0_OERR` | `BIT(11)` | overflow Error | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L499) |
| `ENET_RDES0_LERR` | `BIT(12)` | length error | \[500\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L500) |
| `ENET_RDES0_SAFF` | `BIT(13)` | SA filter fail | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L501) |
| `ENET_RDES0_DERR` | `BIT(14)` | descriptor error | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L502) |
| `ENET_RDES0_ERRS` | `BIT(15)` | error summary | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L503) |
| `ENET_RDES0_FRML` | `BITS(16,29)` | frame length | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L504) |
| `ENET_RDES0_DAFF` | `BIT(30)` | destination address filter fail | \[505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L505) |
| `ENET_RDES0_DAV` | `BIT(31)` | descriptor available | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L506) |
| `ENET_RDES1_RB1S` | `BITS(0,12)` | receive buffer 1 size | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L509) |
| `ENET_RDES1_RCHM` | `BIT(14)` | receive chained mode for second address | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L510) |
| `ENET_RDES1_RERM` | `BIT(15)` | receive end of ring mode | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L511) |
| `ENET_RDES1_RB2S` | `BITS(16,28)` | receive buffer 2 size | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L512) |
| `ENET_RDES1_DINTC` | `BIT(31)` | disable interrupt on completion | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L513) |
| `ENET_RDES2_RB1AP` | `BITS(0,31)` | receive buffer 1 address pointer / receive frame timestamp low 32-bit | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L516) |
| `ENET_RDES3_RB2AP` | `BITS(0,31)` | receive buffer 2 address pointer (next descriptor address)/receive frame timestamp high 32-bit value | \[519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L519) |
| `ENET_RDES4_IPPLDT` | `BITS(0,2)` | IP frame payload type | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L523) |
| `ENET_RDES4_IPHERR` | `BIT(3)` | IP frame header error | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L524) |
| `ENET_RDES4_IPPLDERR` | `BIT(4)` | IP frame payload error | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L525) |
| `ENET_RDES4_IPCKSB` | `BIT(5)` | IP frame checksum bypassed | \[526\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L526) |
| `ENET_RDES4_IPF4` | `BIT(6)` | IP frame in version 4 | \[527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L527) |
| `ENET_RDES4_IPF6` | `BIT(7)` | IP frame in version 6 | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L528) |
| `ENET_RDES4_PTPMT` | `BITS(8,11)` | PTP message type | \[529\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L529) |
| `ENET_RDES4_PTPOEF` | `BIT(12)` | PTP on ethernet frame | \[530\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L530) |
| `ENET_RDES4_PTPVF` | `BIT(13)` | PTP version format | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L531) |
| `ENET_RDES6_RTSL` | `BITS(0,31)` | receive frame timestamp low 32-bit value | \[534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L534) |
| `ENET_RDES7_RTSH` | `BITS(0,31)` | receive frame timestamp high 32-bit value | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L537) |
| `ENET_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6U) \| (uint32_t)(bitpos))` | — | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L542) |
| `ENET_REG_VAL(enetx, periph)` | `(REG32((enetx) + ((uint32_t)(periph) >> 6U)))` | — | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L543) |
| `ENET_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L544) |
| `ENET_RANGE(hclk, n, m)` | `(((hclk) >= (n))&&((hclk) < (m)))` | — | \[547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L547) |
| `ENET_SET_MACADDRH(p)` | `(((uint32_t)(p)\[5\] << 8U) \| (uint32_t)(p)\\[4\\])` | — | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L550) |
| `ENET_SET_MACADDRL(p)` | `(((uint32_t)(p)\[3\] << 24U) \| ((uint32_t)(p)\\[2\\] << 16U) \| ((uint32_t)(p)\[1\] << 8U) \| (uint32_t)(p)\[0\])` | — | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L551) |
| `ENET_ADDRH_BASE(enetx)` | `((enetx) + 0x40U)` | — | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L552) |
| `ENET_ADDRL_BASE(enetx)` | `((enetx) + 0x44U)` | — | \[553\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L553) |
| `ENET_GET_MACADDR(enetx, offset, n)` | `((uint8_t)((REG32((ENET_ADDRL_BASE(enetx) + (offset)) - (((n) / 4U) * 4U)) >> (8U * ((n) % 4U))) & 0xFFU))` | — | \[554\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L554) |
| `MAC_FCTL_REG_OFFSET` | `0x00000018U` | MAC flow control register offset | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L557) |
| `MAC_WUM_REG_OFFSET` | `0x0000002CU` | MAC wakeup management register offset | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L558) |
| `MAC_INTF_REG_OFFSET` | `0x00000038U` | MAC interrupt flag register offset | \[559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L559) |
| `MAC_INTMSK_REG_OFFSET` | `0x0000003CU` | MAC interrupt mask register offset | \[560\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L560) |
| `MSC_RINTF_REG_OFFSET` | `0x00000104U` | MSC receive interrupt flag register offset | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L562) |
| `MSC_TINTF_REG_OFFSET` | `0x00000108U` | MSC transmit interrupt flag register offset | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L563) |
| `MSC_RINTMSK_REG_OFFSET` | `0x0000010CU` | MSC receive interrupt mask register offset | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L564) |
| `MSC_TINTMSK_REG_OFFSET` | `0x00000110U` | MSC transmit interrupt mask register offset | \[565\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L565) |
| `MSC_SCCNT_REG_OFFSET` | `0x0000014CU` | MSC transmitted good frames after a single collision counter register offset | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L566) |
| `MSC_MSCCNT_REG_OFFSET` | `0x00000150U` | MSC transmitted good frames after more than a single collision counter register offset | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L567) |
| `MSC_TGFCNT_REG_OFFSET` | `0x00000168U` | MSC transmitted good frames counter register offset | \[568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L568) |
| `MSC_RFCECNT_REG_OFFSET` | `0x00000194U` | MSC received frames with CRC error counter register offset | \[569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L569) |
| `MSC_RFAECNT_REG_OFFSET` | `0x00000198U` | MSC received frames with alignment error counter register offset | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L570) |
| `MSC_RGUFCNT_REG_OFFSET` | `0x000001C4U` | MSC received good unicast frames counter register offset | \[571\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L571) |
| `PTP_TSF_REG_OFFSET` | `0x00000728U` | PTP time stamp flag register offset | \[573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L573) |
| `DMA_STAT_REG_OFFSET` | `0x00001014U` | DMA status register offset | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L575) |
| `DMA_INTEN_REG_OFFSET` | `0x0000101CU` | DMA interrupt enable register offset | \[576\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L576) |
| `DMA_TDTADDR_REG_OFFSET` | `0x00001010U` | DMA transmit descriptor table address register offset | \[577\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L577) |
| `DMA_CTDADDR_REG_OFFSET` | `0x00001048U` | DMA current transmit descriptor address register | \[578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L578) |
| `DMA_CTBADDR_REG_OFFSET` | `0x00001050U` | DMA current transmit buffer address register | \[579\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L579) |
| `DMA_RDTADDR_REG_OFFSET` | `0x0000100CU` | DMA receive descriptor table address register | \[580\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L580) |
| `DMA_CRDADDR_REG_OFFSET` | `0x0000104CU` | DMA current receive descriptor address register | \[581\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L581) |
| `DMA_CRBADDR_REG_OFFSET` | `0x00001054U` | DMA current receive buffer address register | \[582\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L582) |
| `MAC_CFG_BOL(regval)` | `(BITS(5,6) & ((uint32_t)(regval) << 5U))` | write value to ENET_MAC_CFG_BOL bit field | \[897\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L897) |
| `ENET_BACKOFFLIMIT_10` | `MAC_CFG_BOL(0)` | min (n, 10) | \[898\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L898) |
| `ENET_BACKOFFLIMIT_8` | `MAC_CFG_BOL(1)` | min (n, 8) | \[899\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L899) |
| `ENET_BACKOFFLIMIT_4` | `MAC_CFG_BOL(2)` | min (n, 4) | \[900\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L900) |
| `ENET_BACKOFFLIMIT_1` | `MAC_CFG_BOL(3)` | min (n, 1) | \[901\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L901) |
| `MAC_CFG_IGBS(regval)` | `(BITS(17,19) & ((uint32_t)(regval) << 17U))` | write value to ENET_MAC_CFG_IGBS bit field | \[903\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L903) |
| `ENET_INTERFRAMEGAP_96BIT` | `MAC_CFG_IGBS(0)` | minimum 96 bit times | \[904\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L904) |
| `ENET_INTERFRAMEGAP_88BIT` | `MAC_CFG_IGBS(1)` | minimum 88 bit times | \[905\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L905) |
| `ENET_INTERFRAMEGAP_80BIT` | `MAC_CFG_IGBS(2)` | minimum 80 bit times | \[906\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L906) |
| `ENET_INTERFRAMEGAP_72BIT` | `MAC_CFG_IGBS(3)` | minimum 72 bit times | \[907\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L907) |
| `ENET_INTERFRAMEGAP_64BIT` | `MAC_CFG_IGBS(4)` | minimum 64 bit times | \[908\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L908) |
| `ENET_INTERFRAMEGAP_56BIT` | `MAC_CFG_IGBS(5)` | minimum 56 bit times | \[909\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L909) |
| `ENET_INTERFRAMEGAP_48BIT` | `MAC_CFG_IGBS(6)` | minimum 48 bit times | \[910\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L910) |
| `ENET_INTERFRAMEGAP_40BIT` | `MAC_CFG_IGBS(7)` | minimum 40 bit times | \[911\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L911) |
| `ENET_TYPEFRAME_CRC_DROP_ENABLE` | `ENET_MAC_CFG_TFCD` | FCS field(last 4 bytes) of frame will be dropped before forwarding | \[913\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L913) |
| `ENET_TYPEFRAME_CRC_DROP_DISABLE` | `((uint32_t)0x00000000U)` | FCS field(last 4 bytes) of frame will not be dropped before forwarding | \[914\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L914) |
| `ENET_TYPEFRAME_CRC_DROP` | `ENET_MAC_CFG_TFCD` | the function that FCS field(last 4 bytes) of frame will be dropped before forwarding | \[915\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L915) |
| `ENET_WATCHDOG_ENABLE` | `((uint32_t)0x00000000U)` | the MAC allows no more than 2048 bytes of the frame being received | \[917\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L917) |
| `ENET_WATCHDOG_DISABLE` | `ENET_MAC_CFG_WDD` | the MAC disables the watchdog timer on the receiver, and can receive frames of up to 16384 bytes | \[918\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L918) |
| `ENET_JABBER_ENABLE` | `((uint32_t)0x00000000U)` | the maximum transmission byte is 2048 | \[920\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L920) |
| `ENET_JABBER_DISABLE` | `ENET_MAC_CFG_JBD` | the maximum transmission byte can be 16384 | \[921\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L921) |
| `ENET_CARRIERSENSE_ENABLE` | `((uint32_t)0x00000000U)` | the MAC transmitter generates carrier sense error and aborts the transmission | \[923\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L923) |
| `ENET_CARRIERSENSE_DISABLE` | `ENET_MAC_CFG_CSD` | the MAC transmitter ignores the MII CRS signal during frame transmission in half-duplex mode | \[924\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L924) |
| `ENET_SPEEDMODE_10M` | `((uint32_t)0x00000000U)` | 10 Mbit/s | \[926\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L926) |
| `ENET_SPEEDMODE_100M` | `ENET_MAC_CFG_SPD` | 100 Mbit/s | \[927\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L927) |
| `ENET_RECEIVEOWN_ENABLE` | `((uint32_t)0x00000000U)` | the MAC receives all packets that are given by the PHY while transmitting | \[929\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L929) |
| `ENET_RECEIVEOWN_DISABLE` | `ENET_MAC_CFG_ROD` | the MAC disables the reception of frames in half-duplex mode | \[930\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L930) |
| `ENET_LOOPBACKMODE_ENABLE` | `ENET_MAC_CFG_LBM` | the MAC operates in loopback mode at the MII | \[932\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L932) |
| `ENET_LOOPBACKMODE_DISABLE` | `((uint32_t)0x00000000U)` | the MAC operates in normal mode | \[933\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L933) |
| `ENET_MODE_FULLDUPLEX` | `ENET_MAC_CFG_DPM` | full-duplex mode enable | \[935\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L935) |
| `ENET_MODE_HALFDUPLEX` | `((uint32_t)0x00000000U)` | half-duplex mode enable | \[936\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L936) |
| `ENET_CHECKSUMOFFLOAD_ENABLE` | `ENET_MAC_CFG_IPFCO` | IP frame checksum offload function enabled for received IP frame | \[938\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L938) |
| `ENET_CHECKSUMOFFLOAD_DISABLE` | `((uint32_t)0x00000000U)` | the checksum offload function in the receiver is disabled | \[939\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L939) |
| `ENET_RETRYTRANSMISSION_ENABLE` | `((uint32_t)0x00000000U)` | the MAC attempts retries up to 16 times based on the settings of BOL | \[941\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L941) |
| `ENET_RETRYTRANSMISSION_DISABLE` | `ENET_MAC_CFG_RTD` | the MAC attempts only 1 transmission | \[942\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L942) |
| `ENET_AUTO_PADCRC_DROP_ENABLE` | `ENET_MAC_CFG_APCD` | the MAC strips the Pad/FCS field on received frames | \[944\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L944) |
| `ENET_AUTO_PADCRC_DROP_DISABLE` | `((uint32_t)0x00000000U)` | the MAC forwards all received frames without modify it | \[945\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L945) |
| `ENET_AUTO_PADCRC_DROP` | `ENET_MAC_CFG_APCD` | the function of the MAC strips the Pad/FCS field on received frames | \[946\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L946) |
| `ENET_DEFERRALCHECK_ENABLE` | `ENET_MAC_CFG_DFC` | the deferral check function is enabled in the MAC | \[948\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L948) |
| `ENET_DEFERRALCHECK_DISABLE` | `((uint32_t)0x00000000U)` | the deferral check function is disabled | \[949\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L949) |
| `MAC_FRMF_PCFRM(regval)` | `(BITS(6,7) & ((uint32_t)(regval) << 6U))` | write value to ENET_MAC_FRMF_PCFRM bit field | \[952\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L952) |
| `ENET_PCFRM_PREVENT_ALL` | `MAC_FRMF_PCFRM(0)` | MAC prevents all control frames from reaching the application | \[953\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L953) |
| `ENET_PCFRM_PREVENT_PAUSEFRAME` | `MAC_FRMF_PCFRM(1)` | MAC only forwards all other control frames except pause control frame | \[954\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L954) |
| `ENET_PCFRM_FORWARD_ALL` | `MAC_FRMF_PCFRM(2)` | MAC forwards all control frames to application even if they fail the address filter | \[955\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L955) |
| `ENET_PCFRM_FORWARD_FILTERED` | `MAC_FRMF_PCFRM(3)` | MAC forwards control frames that only pass the address filter | \[956\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L956) |
| `ENET_RX_FILTER_DISABLE` | `ENET_MAC_FRMF_FAR` | all received frame are forwarded to application | \[958\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L958) |
| `ENET_RX_FILTER_ENABLE` | `((uint32_t)0x00000000U)` | only the frame passed the filter can be forwarded to application | \[959\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L959) |
| `ENET_SRC_FILTER_NORMAL_ENABLE` | `ENET_MAC_FRMF_SAFLT` | filter source address | \[961\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L961) |
| `ENET_SRC_FILTER_INVERSE_ENABLE` | `(ENET_MAC_FRMF_SAFLT \| ENET_MAC_FRMF_SAIFLT)` | inverse source address filtering result | \[962\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L962) |
| `ENET_SRC_FILTER_DISABLE` | `((uint32_t)0x00000000U)` | source address function in filter disable | \[963\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L963) |
| `ENET_SRC_FILTER` | `ENET_MAC_FRMF_SAFLT` | filter source address function | \[964\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L964) |
| `ENET_SRC_FILTER_INVERSE` | `ENET_MAC_FRMF_SAIFLT` | inverse source address filtering result function | \[965\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L965) |
| `ENET_BROADCASTFRAMES_ENABLE` | `((uint32_t)0x00000000U)` | the address filters pass all received broadcast frames | \[967\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L967) |
| `ENET_BROADCASTFRAMES_DISABLE` | `ENET_MAC_FRMF_BFRMD` | the address filters filter all incoming broadcast frames | \[968\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L968) |
| `ENET_DEST_FILTER_INVERSE_ENABLE` | `ENET_MAC_FRMF_DAIFLT` | inverse DA filtering result | \[970\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L970) |
| `ENET_DEST_FILTER_INVERSE_DISABLE` | `((uint32_t)0x00000000U)` | not inverse DA filtering result | \[971\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L971) |
| `ENET_DEST_FILTER_INVERSE` | `ENET_MAC_FRMF_DAIFLT` | inverse DA filtering result function | \[972\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L972) |
| `ENET_PROMISCUOUS_ENABLE` | `ENET_MAC_FRMF_PM` | promiscuous mode enabled | \[974\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L974) |
| `ENET_PROMISCUOUS_DISABLE` | `((uint32_t)0x00000000U)` | promiscuous mode disabled | \[975\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L975) |
| `ENET_MULTICAST_FILTER_HASH_OR_PERFECT` | `(ENET_MAC_FRMF_HMF \| ENET_MAC_FRMF_HPFLT)` | pass multicast frames that match either the perfect or the hash filtering | \[977\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L977) |
| `ENET_MULTICAST_FILTER_HASH` | `ENET_MAC_FRMF_HMF` | pass multicast frames that match the hash filtering | \[978\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L978) |
| `ENET_MULTICAST_FILTER_PERFECT` | `((uint32_t)0x00000000U)` | pass multicast frames that match the perfect filtering | \[979\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L979) |
| `ENET_MULTICAST_FILTER_NONE` | `ENET_MAC_FRMF_MFD` | all multicast frames are passed | \[980\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L980) |
| `ENET_MULTICAST_FILTER_PASS` | `ENET_MAC_FRMF_MFD` | pass all multicast frames function | \[981\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L981) |
| `ENET_MULTICAST_FILTER_HASH_MODE` | `ENET_MAC_FRMF_HMF` | HASH multicast filter function | \[982\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L982) |
| `ENET_FILTER_MODE_EITHER` | `ENET_MAC_FRMF_HPFLT` | HASH or perfect filter function | \[983\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L983) |
| `ENET_UNICAST_FILTER_EITHER` | `(ENET_MAC_FRMF_HUF \| ENET_MAC_FRMF_HPFLT)` | pass unicast frames that match either the perfect or the hash filtering | \[985\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L985) |
| `ENET_UNICAST_FILTER_HASH` | `ENET_MAC_FRMF_HUF` | pass unicast frames that match the hash filtering | \[986\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L986) |
| `ENET_UNICAST_FILTER_PERFECT` | `((uint32_t)0x00000000U)` | pass unicast frames that match the perfect filtering | \[987\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L987) |
| `ENET_UNICAST_FILTER_HASH_MODE` | `ENET_MAC_FRMF_HUF` | HASH unicast filter function | \[988\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L988) |
| `MAC_PHY_CTL_CLR(regval)` | `(BITS(2,4) & ((uint32_t)(regval) << 2U))` | write value to ENET_MAC_PHY_CTL_CLR bit field | \[991\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L991) |
| `ENET_MDC_HCLK_DIV42` | `MAC_PHY_CTL_CLR(0)` | HCLK:60-100 MHz; MDC clock= HCLK/42 | \[992\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L992) |
| `ENET_MDC_HCLK_DIV62` | `MAC_PHY_CTL_CLR(1)` | HCLK:100-150 MHz; MDC clock= HCLK/62 | \[993\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L993) |
| `ENET_MDC_HCLK_DIV16` | `MAC_PHY_CTL_CLR(2)` | HCLK:20-35 MHz; MDC clock= HCLK/16 | \[994\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L994) |
| `ENET_MDC_HCLK_DIV26` | `MAC_PHY_CTL_CLR(3)` | HCLK:35-60 MHz; MDC clock= HCLK/26 | \[995\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L995) |
| `ENET_MDC_HCLK_DIV102` | `MAC_PHY_CTL_CLR(4)` | HCLK:150-250 MHz; MDC clock= HCLK/102 | \[996\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L996) |
| `ENET_MDC_HCLK_DIV124` | `MAC_PHY_CTL_CLR(5)` | HCLK:250-300 MHz; MDC clock= HCLK/124 | \[997\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L997) |
| `ENET_MDC_HCLK_DIV142` | `MAC_PHY_CTL_CLR(6)` | HCLK:300-350 MHz; MDC clock= HCLK/142 | \[998\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L998) |
| `MAC_PHY_CTL_PR(regval)` | `(BITS(6,10) & ((uint32_t)(regval) << 6U))` | write value to ENET_MAC_PHY_CTL_PR bit field | \[1001\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1001) |
| `MAC_PHY_CTL_PA(regval)` | `(BITS(11,15) & ((uint32_t)(regval) << 11U))` | write value to ENET_MAC_PHY_CTL_PA bit field | \[1003\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1003) |
| `MAC_PHY_DATA_PD(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0U))` | write value to ENET_MAC_PHY_DATA_PD bit field | \[1006\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1006) |
| `MAC_FCTL_PLTS(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | write value to ENET_MAC_FCTL_PLTS bit field | \[1009\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1009) |
| `ENET_PAUSETIME_MINUS4` | `MAC_FCTL_PLTS(0)` | pause time minus 4 slot times | \[1010\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1010) |
| `ENET_PAUSETIME_MINUS28` | `MAC_FCTL_PLTS(1)` | pause time minus 28 slot times | \[1011\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1011) |
| `ENET_PAUSETIME_MINUS144` | `MAC_FCTL_PLTS(2)` | pause time minus 144 slot times | \[1012\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1012) |
| `ENET_PAUSETIME_MINUS256` | `MAC_FCTL_PLTS(3)` | pause time minus 256 slot times | \[1013\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1013) |
| `ENET_ZERO_QUANTA_PAUSE_ENABLE` | `((uint32_t)0x00000000U)` | enable the automatic zero-quanta generation function | \[1015\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1015) |
| `ENET_ZERO_QUANTA_PAUSE_DISABLE` | `ENET_MAC_FCTL_DZQP` | disable the automatic zero-quanta generation function | \[1016\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1016) |
| `ENET_ZERO_QUANTA_PAUSE` | `ENET_MAC_FCTL_DZQP` | the automatic zero-quanta generation function | \[1017\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1017) |
| `ENET_MAC0_AND_UNIQUE_ADDRESS_PAUSEDETECT` | `ENET_MAC_FCTL_UPFDT` | besides the unique multicast address, MAC also use the MAC0 address to detect pause frame | \[1019\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1019) |
| `ENET_UNIQUE_PAUSEDETECT` | `((uint32_t)0x00000000U)` | only the unique multicast address for pause frame which is specified in IEEE802.3 can be detected | \[1020\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1020) |
| `ENET_RX_FLOWCONTROL_ENABLE` | `ENET_MAC_FCTL_RFCEN` | enable decoding function for the received pause frame and process it | \[1022\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1022) |
| `ENET_RX_FLOWCONTROL_DISABLE` | `((uint32_t)0x00000000U)` | decode function for pause frame is disabled | \[1023\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1023) |
| `ENET_RX_FLOWCONTROL` | `ENET_MAC_FCTL_RFCEN` | decoding function for the received pause frame and process it | \[1024\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1024) |
| `ENET_TX_FLOWCONTROL_ENABLE` | `ENET_MAC_FCTL_TFCEN` | enable the flow control operation in the MAC | \[1026\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1026) |
| `ENET_TX_FLOWCONTROL_DISABLE` | `((uint32_t)0x00000000U)` | disable the flow control operation in the MAC | \[1027\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1027) |
| `ENET_TX_FLOWCONTROL` | `ENET_MAC_FCTL_TFCEN` | the flow control operation in the MAC | \[1028\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1028) |
| `ENET_BACK_PRESSURE_ENABLE` | `ENET_MAC_FCTL_FLCBBKPA` | enable the back pressure operation in the MAC | \[1030\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1030) |
| `ENET_BACK_PRESSURE_DISABLE` | `((uint32_t)0x00000000U)` | disable the back pressure operation in the MAC | \[1031\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1031) |
| `ENET_BACK_PRESSURE` | `ENET_MAC_FCTL_FLCBBKPA` | the back pressure operation in the MAC | \[1032\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1032) |
| `MAC_FCTL_PTM(regval)` | `(BITS(16,31) & ((uint32_t)(regval) << 16U))` | write value to ENET_MAC_FCTL_PTM bit field | \[1034\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1034) |
| `MAC_VLT_VLTI(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0U))` | write value to ENET_MAC_VLT_VLTI bit field | \[1036\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1036) |
| `ENET_VLANTAGCOMPARISON_12BIT` | `ENET_MAC_VLT_VLTC` | only low 12 bits of the VLAN tag are used for comparison | \[1038\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1038) |
| `ENET_VLANTAGCOMPARISON_16BIT` | `((uint32_t)0x00000000U)` | all 16 bits of the VLAN tag are used for comparison | \[1039\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1039) |
| `ENET_WUM_FLAG_WUFFRPR` | `ENET_MAC_WUM_WUFFRPR` | wakeup frame filter register poniter reset | \[1042\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1042) |
| `ENET_WUM_FLAG_WUFR` | `ENET_MAC_WUM_WUFR` | wakeup frame received | \[1043\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1043) |
| `ENET_WUM_FLAG_MPKR` | `ENET_MAC_WUM_MPKR` | magic packet received | \[1044\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1044) |
| `ENET_WUM_POWER_DOWN` | `ENET_MAC_WUM_PWD` | power down mode | \[1045\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1045) |
| `ENET_WUM_MAGIC_PACKET_FRAME` | `ENET_MAC_WUM_MPEN` | enable a wakeup event due to magic packet reception | \[1046\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1046) |
| `ENET_WUM_WAKE_UP_FRAME` | `ENET_MAC_WUM_WFEN` | enable a wakeup event due to wakeup frame reception | \[1047\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1047) |
| `ENET_WUM_GLOBAL_UNICAST` | `ENET_MAC_WUM_GU` | any received unicast frame passed filter is considered to be a wakeup frame | \[1048\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1048) |
| `ENET_MAC_RECEIVER_NOT_IDLE` | `ENET_MAC_DBG_MRNI` | MAC receiver is not in idle state | \[1051\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1051) |
| `ENET_RX_ASYNCHRONOUS_FIFO_STATE` | `ENET_MAC_DBG_RXAFS` | Rx asynchronous FIFO status | \[1052\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1052) |
| `ENET_RXFIFO_WRITING` | `ENET_MAC_DBG_RXFW` | RxFIFO is doing write operation | \[1053\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1053) |
| `ENET_RXFIFO_READ_STATUS` | `ENET_MAC_DBG_RXFRS` | RxFIFO read operation status | \[1054\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1054) |
| `ENET_RXFIFO_STATE` | `ENET_MAC_DBG_RXFS` | RxFIFO state | \[1055\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1055) |
| `ENET_MAC_TRANSMITTER_NOT_IDLE` | `ENET_MAC_DBG_MTNI` | MAC transmitter is not in idle state | \[1056\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1056) |
| `ENET_MAC_TRANSMITTER_STATUS` | `ENET_MAC_DBG_SOMT` | status of MAC transmitter | \[1057\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1057) |
| `ENET_PAUSE_CONDITION_STATUS` | `ENET_MAC_DBG_PCS` | pause condition status | \[1058\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1058) |
| `ENET_TXFIFO_READ_STATUS` | `ENET_MAC_DBG_TXFRS` | TxFIFO read operation status | \[1059\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1059) |
| `ENET_TXFIFO_WRITING` | `ENET_MAC_DBG_TXFW` | TxFIFO is doing write operation | \[1060\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1060) |
| `ENET_TXFIFO_NOT_EMPTY` | `ENET_MAC_DBG_TXFNE` | TxFIFO is not empty | \[1061\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1061) |
| `ENET_TXFIFO_FULL` | `ENET_MAC_DBG_TXFF` | TxFIFO is full | \[1062\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1062) |
| `GET_MAC_DBG_RXAFS(regval)` | `GET_BITS((regval), 1U, 2U)` | get value of ENET_MAC_DBG_RXAFS bit field | \[1064\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1064) |
| `GET_MAC_DBG_RXFRS(regval)` | `GET_BITS((regval), 5U, 6U)` | get value of ENET_MAC_DBG_RXFRS bit field | \[1066\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1066) |
| `GET_MAC_DBG_RXFS(regval)` | `GET_BITS((regval), 8U, 9U)` | get value of ENET_MAC_DBG_RXFS bit field | \[1068\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1068) |
| `GET_MAC_DBG_SOMT(regval)` | `GET_BITS((regval), 17U, 18U)` | get value of ENET_MAC_DBG_SOMT bit field | \[1070\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1070) |
| `GET_MAC_DBG_TXFRS(regval)` | `GET_BITS((regval), 20U, 21U)` | get value of ENET_MAC_DBG_TXFRS bit field | \[1072\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1072) |
| `MAC_ADDR0H_ADDR0H(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0U))` | write value to ENET_MAC_ADDR0H_ADDR0H bit field | \[1075\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1075) |
| `MAC_ADDR123H_ADDR123H(regval)` | `(BITS(0,15) & ((uint32_t)(regval) << 0U))` | write value to ENET_MAC_ADDRxH_ADDRxH(x=1,2,3) bit field | \[1078\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1078) |
| `ENET_ADDRESS_MASK_BYTE0` | `BIT(24)` | low register bits \\[7:0\\] | \[1080\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1080) |
| `ENET_ADDRESS_MASK_BYTE1` | `BIT(25)` | low register bits \\[15:8\\] | \[1081\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1081) |
| `ENET_ADDRESS_MASK_BYTE2` | `BIT(26)` | low register bits \\[23:16\\] | \[1082\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1082) |
| `ENET_ADDRESS_MASK_BYTE3` | `BIT(27)` | low register bits \\[31:24\\] | \[1083\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1083) |
| `ENET_ADDRESS_MASK_BYTE4` | `BIT(28)` | high register bits \\[7:0\\] | \[1084\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1084) |
| `ENET_ADDRESS_MASK_BYTE5` | `BIT(29)` | high register bits \\[15:8\\] | \[1085\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1085) |
| `ENET_ADDRESS_FILTER_SA` | `BIT(30)` | use MAC address\\[47:0\\] is to compare with the SA fields of the received frame | \[1087\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1087) |
| `ENET_ADDRESS_FILTER_DA` | `((uint32_t)0x00000000U)` | use MAC address\\[47:0\\] is to compare with the DA fields of the received frame | \[1088\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1088) |
| `MAC_FCTH_RFA(regval)` | `((BITS(0,2) & ((uint32_t)(regval) << 0U)) << 8U)` | write value to ENET_MAC_FCTH_RFA bit field | \[1091\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1091) |
| `ENET_ACTIVE_THRESHOLD_256BYTES` | `MAC_FCTH_RFA(0)` | threshold level is 256 bytes | \[1092\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1092) |
| `ENET_ACTIVE_THRESHOLD_512BYTES` | `MAC_FCTH_RFA(1)` | threshold level is 512 bytes | \[1093\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1093) |
| `ENET_ACTIVE_THRESHOLD_768BYTES` | `MAC_FCTH_RFA(2)` | threshold level is 768 bytes | \[1094\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1094) |
| `ENET_ACTIVE_THRESHOLD_1024BYTES` | `MAC_FCTH_RFA(3)` | threshold level is 1024 bytes | \[1095\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1095) |
| `ENET_ACTIVE_THRESHOLD_1280BYTES` | `MAC_FCTH_RFA(4)` | threshold level is 1280 bytes | \[1096\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1096) |
| `ENET_ACTIVE_THRESHOLD_1536BYTES` | `MAC_FCTH_RFA(5)` | threshold level is 1536 bytes | \[1097\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1097) |
| `ENET_ACTIVE_THRESHOLD_1792BYTES` | `MAC_FCTH_RFA(6)` | threshold level is 1792 bytes | \[1098\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1098) |
| `MAC_FCTH_RFD(regval)` | `((BITS(4,6) & ((uint32_t)(regval) << 4U)) << 8U)` | write value to ENET_MAC_FCTH_RFD bit field | \[1100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1100) |
| `ENET_DEACTIVE_THRESHOLD_256BYTES` | `MAC_FCTH_RFD(0)` | threshold level is 256 bytes | \[1101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1101) |
| `ENET_DEACTIVE_THRESHOLD_512BYTES` | `MAC_FCTH_RFD(1)` | threshold level is 512 bytes | \[1102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1102) |
| `ENET_DEACTIVE_THRESHOLD_768BYTES` | `MAC_FCTH_RFD(2)` | threshold level is 768 bytes | \[1103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1103) |
| `ENET_DEACTIVE_THRESHOLD_1024BYTES` | `MAC_FCTH_RFD(3)` | threshold level is 1024 bytes | \[1104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1104) |
| `ENET_DEACTIVE_THRESHOLD_1280BYTES` | `MAC_FCTH_RFD(4)` | threshold level is 1280 bytes | \[1105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1105) |
| `ENET_DEACTIVE_THRESHOLD_1536BYTES` | `MAC_FCTH_RFD(5)` | threshold level is 1536 bytes | \[1106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1106) |
| `ENET_DEACTIVE_THRESHOLD_1792BYTES` | `MAC_FCTH_RFD(6)` | threshold level is 1792 bytes | \[1107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1107) |
| `ENET_MSC_COUNTER_STOP_ROLLOVER` | `ENET_MSC_CTL_CTSR` | counter stop rollover | \[1110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1110) |
| `ENET_MSC_RESET_ON_READ` | `ENET_MSC_CTL_RTOR` | reset on read | \[1111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1111) |
| `ENET_MSC_COUNTERS_FREEZE` | `ENET_MSC_CTL_MCFZ` | MSC counter freeze | \[1112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1112) |
| `PTP_TSCTL_CKNT(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | write value to ENET_PTP_TSCTL_CKNT bit field | \[1115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1115) |
| `ENET_RXTX_TIMESTAMP` | `ENET_PTP_TSCTL_TMSEN` | enable timestamp function for transmit and receive frames | \[1117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1117) |
| `ENET_PTP_TIMESTAMP_INT` | `ENET_PTP_TSCTL_TMSITEN` | timestamp interrupt trigger enable | \[1118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1118) |
| `ENET_ALL_RX_TIMESTAMP` | `ENET_PTP_TSCTL_ARFSEN` | all received frames are taken snapshot | \[1119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1119) |
| `ENET_NONTYPE_FRAME_SNAPSHOT` | `ENET_PTP_TSCTL_ESEN` | take snapshot when received non type frame | \[1120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1120) |
| `ENET_IPV6_FRAME_SNAPSHOT` | `ENET_PTP_TSCTL_IP6SEN` | take snapshot for IPv6 frame | \[1121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1121) |
| `ENET_IPV4_FRAME_SNAPSHOT` | `ENET_PTP_TSCTL_IP4SEN` | take snapshot for IPv4 frame | \[1122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1122) |
| `ENET_PTP_FRAME_USE_MACADDRESS_FILTER` | `ENET_PTP_TSCTL_MAFEN` | enable MAC address1-3 to filter the PTP frame | \[1123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1123) |
| `PTP_SSINC_STMSSI(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0U))` | write value to ENET_PTP_SSINC_STMSSI bit field | \[1126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1126) |
| `GET_PTP_TSL_STMSS(regval)` | `GET_BITS((uint32_t)(regval), 0U, 30U)` | get value of ENET_PTP_TSL_STMSS bit field | \[1129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1129) |
| `ENET_PTP_TIME_POSITIVE` | `((uint32_t)0x00000000U)` | time value is positive | \[1131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1131) |
| `ENET_PTP_TIME_NEGATIVE` | `ENET_PTP_TSL_STS` | time value is negative | \[1132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1132) |
| `GET_PTP_TSL_STS(regval)` | `(((regval) & BIT(31)) >> (31U))` | get value of ENET_PTP_TSL_STS bit field | \[1134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1134) |
| `PTP_TSUL_TMSUSS(regval)` | `(BITS(0,30) & ((uint32_t)(regval) << 0U))` | write value to ENET_PTP_TSUL_TMSUSS bit field | \[1137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1137) |
| `ENET_PTP_ADD_TO_TIME` | `((uint32_t)0x00000000U)` | timestamp update value is added to system time | \[1139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1139) |
| `ENET_PTP_SUBSTRACT_FROM_TIME` | `ENET_PTP_TSUL_TMSUPNS` | timestamp update value is subtracted from system time | \[1140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1140) |
| `PTP_PPSCTL_PPSOFC(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0U))` | write value to ENET_PTP_PPSCTL_PPSOFC bit field | \[1143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1143) |
| `ENET_PPSOFC_1HZ` | `PTP_PPSCTL_PPSOFC(0)` | PPS output 1Hz frequency | \[1144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1144) |
| `ENET_PPSOFC_2HZ` | `PTP_PPSCTL_PPSOFC(1)` | PPS output 2Hz frequency | \[1145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1145) |
| `ENET_PPSOFC_4HZ` | `PTP_PPSCTL_PPSOFC(2)` | PPS output 4Hz frequency | \[1146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1146) |
| `ENET_PPSOFC_8HZ` | `PTP_PPSCTL_PPSOFC(3)` | PPS output 8Hz frequency | \[1147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1147) |
| `ENET_PPSOFC_16HZ` | `PTP_PPSCTL_PPSOFC(4)` | PPS output 16Hz frequency | \[1148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1148) |
| `ENET_PPSOFC_32HZ` | `PTP_PPSCTL_PPSOFC(5)` | PPS output 32Hz frequency | \[1149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1149) |
| `ENET_PPSOFC_64HZ` | `PTP_PPSCTL_PPSOFC(6)` | PPS output 64Hz frequency | \[1150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1150) |
| `ENET_PPSOFC_128HZ` | `PTP_PPSCTL_PPSOFC(7)` | PPS output 128Hz frequency | \[1151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1151) |
| `ENET_PPSOFC_256HZ` | `PTP_PPSCTL_PPSOFC(8)` | PPS output 256Hz frequency | \[1152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1152) |
| `ENET_PPSOFC_512HZ` | `PTP_PPSCTL_PPSOFC(9)` | PPS output 512Hz frequency | \[1153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1153) |
| `ENET_PPSOFC_1024HZ` | `PTP_PPSCTL_PPSOFC(10)` | PPS output 1024Hz frequency | \[1154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1154) |
| `ENET_PPSOFC_2048HZ` | `PTP_PPSCTL_PPSOFC(11)` | PPS output 2048Hz frequency | \[1155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1155) |
| `ENET_PPSOFC_4096HZ` | `PTP_PPSCTL_PPSOFC(12)` | PPS output 4096Hz frequency | \[1156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1156) |
| `ENET_PPSOFC_8192HZ` | `PTP_PPSCTL_PPSOFC(13)` | PPS output 8192Hz frequency | \[1157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1157) |
| `ENET_PPSOFC_16384HZ` | `PTP_PPSCTL_PPSOFC(14)` | PPS output 16384Hz frequency | \[1158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1158) |
| `ENET_PPSOFC_32768HZ` | `PTP_PPSCTL_PPSOFC(15)` | PPS output 32768Hz frequency | \[1159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1159) |
| `DMA_BCTL_DPSL(regval)` | `(BITS(2,6) & ((uint32_t)(regval) << 2U))` | write value to ENET_DMA_BCTL_DPSL bit field | \[1162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1162) |
| `GET_DMA_BCTL_DPSL(regval)` | `GET_BITS((regval),2,6)` | get value of ENET_DMA_BCTL_DPSL bit field | \[1163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1163) |
| `ENET_ENHANCED_DESCRIPTOR` | `ENET_DMA_BCTL_DFM` | enhanced mode descriptor | \[1165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1165) |
| `ENET_NORMAL_DESCRIPTOR` | `((uint32_t)0x00000000U)` | normal mode descriptor | \[1166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1166) |
| `DMA_BCTL_PGBL(regval)` | `(BITS(8,13) & ((uint32_t)(regval) << 8U))` | write value to ENET_DMA_BCTL_PGBL bit field | \[1168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1168) |
| `ENET_PGBL_1BEAT` | `DMA_BCTL_PGBL(1)` | maximum number of beats is 1 | \[1169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1169) |
| `ENET_PGBL_2BEAT` | `DMA_BCTL_PGBL(2)` | maximum number of beats is 2 | \[1170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1170) |
| `ENET_PGBL_4BEAT` | `DMA_BCTL_PGBL(4)` | maximum number of beats is 4 | \[1171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1171) |
| `ENET_PGBL_8BEAT` | `DMA_BCTL_PGBL(8)` | maximum number of beats is 8 | \[1172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1172) |
| `ENET_PGBL_16BEAT` | `DMA_BCTL_PGBL(16)` | maximum number of beats is 16 | \[1173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1173) |
| `ENET_PGBL_32BEAT` | `DMA_BCTL_PGBL(32)` | maximum number of beats is 32 | \[1174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1174) |
| `ENET_PGBL_4xPGBL_4BEAT` | `(DMA_BCTL_PGBL(1)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats is 4 | \[1175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1175) |
| `ENET_PGBL_4xPGBL_8BEAT` | `(DMA_BCTL_PGBL(2)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats is 8 | \[1176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1176) |
| `ENET_PGBL_4xPGBL_16BEAT` | `(DMA_BCTL_PGBL(4)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats is 16 | \[1177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1177) |
| `ENET_PGBL_4xPGBL_32BEAT` | `(DMA_BCTL_PGBL(8)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats is 32 | \[1178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1178) |
| `ENET_PGBL_4xPGBL_64BEAT` | `(DMA_BCTL_PGBL(16)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats is 64 | \[1179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1179) |
| `ENET_PGBL_4xPGBL_128BEAT` | `(DMA_BCTL_PGBL(32)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats is 128 | \[1180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1180) |
| `DMA_BCTL_RTPR(regval)` | `(BITS(14,15) & ((uint32_t)(regval) << 14U))` | write value to ENET_DMA_BCTL_RTPR bit field | \[1182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1182) |
| `ENET_ARBITRATION_RXTX_1_1` | `DMA_BCTL_RTPR(0)` | receive and transmit priority ratio is 1:1 | \[1183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1183) |
| `ENET_ARBITRATION_RXTX_2_1` | `DMA_BCTL_RTPR(1)` | receive and transmit priority ratio is 2:1 | \[1184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1184) |
| `ENET_ARBITRATION_RXTX_3_1` | `DMA_BCTL_RTPR(2)` | receive and transmit priority ratio is 3:1 | \[1185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1185) |
| `ENET_ARBITRATION_RXTX_4_1` | `DMA_BCTL_RTPR(3)` | receive and transmit priority ratio is 4:1 | \[1186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1186) |
| `ENET_ARBITRATION_RXPRIORTX` | `ENET_DMA_BCTL_DAB` | RxDMA has higher priority than TxDMA | \[1187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1187) |
| `ENET_FIXED_BURST_ENABLE` | `ENET_DMA_BCTL_FB` | AHB can only use SINGLE/INCR4/INCR8/INCR16 during start of normal burst transfers | \[1189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1189) |
| `ENET_FIXED_BURST_DISABLE` | `((uint32_t)0x00000000U)` | AHB can use SINGLE/INCR burst transfer operations | \[1190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1190) |
| `DMA_BCTL_RXDP(regval)` | `(BITS(17,22) & ((uint32_t)(regval) << 17U))` | write value to ENET_DMA_BCTL_RXDP bit field | \[1192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1192) |
| `ENET_RXDP_1BEAT` | `DMA_BCTL_RXDP(1)` | maximum number of beats 1 | \[1193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1193) |
| `ENET_RXDP_2BEAT` | `DMA_BCTL_RXDP(2)` | maximum number of beats 2 | \[1194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1194) |
| `ENET_RXDP_4BEAT` | `DMA_BCTL_RXDP(4)` | maximum number of beats 4 | \[1195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1195) |
| `ENET_RXDP_8BEAT` | `DMA_BCTL_RXDP(8)` | maximum number of beats 8 | \[1196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1196) |
| `ENET_RXDP_16BEAT` | `DMA_BCTL_RXDP(16)` | maximum number of beats 16 | \[1197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1197) |
| `ENET_RXDP_32BEAT` | `DMA_BCTL_RXDP(32)` | maximum number of beats 32 | \[1198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1198) |
| `ENET_RXDP_4xPGBL_4BEAT` | `(DMA_BCTL_RXDP(1)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats 4 | \[1199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1199) |
| `ENET_RXDP_4xPGBL_8BEAT` | `(DMA_BCTL_RXDP(2)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats 8 | \[1200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1200) |
| `ENET_RXDP_4xPGBL_16BEAT` | `(DMA_BCTL_RXDP(4)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats 16 | \[1201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1201) |
| `ENET_RXDP_4xPGBL_32BEAT` | `(DMA_BCTL_RXDP(8)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats 32 | \[1202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1202) |
| `ENET_RXDP_4xPGBL_64BEAT` | `(DMA_BCTL_RXDP(16)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats 64 | \[1203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1203) |
| `ENET_RXDP_4xPGBL_128BEAT` | `(DMA_BCTL_RXDP(32)\|ENET_DMA_BCTL_FPBL)` | maximum number of beats 128 | \[1204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1204) |
| `ENET_RXTX_DIFFERENT_PGBL` | `ENET_DMA_BCTL_UIP` | RxDMA uses the RXDP\\[5:0\\], while TxDMA uses the PGBL\\[5:0\\] | \[1206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1206) |
| `ENET_RXTX_SAME_PGBL` | `((uint32_t)0x00000000U)` | RxDMA/TxDMA uses PGBL\\[5:0\\] | \[1207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1207) |
| `ENET_ADDRESS_ALIGN_ENABLE` | `ENET_DMA_BCTL_AA` | enabled address-aligned | \[1209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1209) |
| `ENET_ADDRESS_ALIGN_DISABLE` | `((uint32_t)0x00000000U)` | disable address-aligned | \[1210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1210) |
| `ENET_MIXED_BURST_ENABLE` | `ENET_DMA_BCTL_MB` | AHB master interface transfer burst length greater than 16 with INCR | \[1212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1212) |
| `ENET_MIXED_BURST_DISABLE` | `((uint32_t)0x00000000U)` | AHB master interface only transfer fixed burst length with 16 and below | \[1213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1213) |
| `GET_DMA_STAT_RP(regval)` | `GET_BITS((uint32_t)(regval), 17U, 19U)` | get value of ENET_DMA_STAT_RP bit field | \[1216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1216) |
| `ENET_RX_STATE_STOPPED` | `((uint32_t)0x00000000U)` | reset or stop rx command issued | \[1217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1217) |
| `ENET_RX_STATE_FETCHING` | `BIT(17)` | fetching the Rx descriptor | \[1218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1218) |
| `ENET_RX_STATE_WAITING` | `(BIT(17)\|BIT(18))` | waiting for receive packet | \[1219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1219) |
| `ENET_RX_STATE_SUSPENDED` | `BIT(19)` | Rx descriptor unavailable | \[1220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1220) |
| `ENET_RX_STATE_CLOSING` | `(BIT(17)\|BIT(19))` | closing receive descriptor | \[1221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1221) |
| `ENET_RX_STATE_QUEUING` | `ENET_DMA_STAT_RP` | transferring the receive packet data from recevie buffer to host memory | \[1222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1222) |
| `GET_DMA_STAT_TP(regval)` | `GET_BITS((uint32_t)(regval), 20U, 22U)` | get value of ENET_DMA_STAT_TP bit field | \[1224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1224) |
| `ENET_TX_STATE_STOPPED` | `((uint32_t)0x00000000U)` | reset or stop Tx Command issued | \[1225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1225) |
| `ENET_TX_STATE_FETCHING` | `BIT(20)` | fetching the Tx descriptor | \[1226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1226) |
| `ENET_TX_STATE_WAITING` | `BIT(21)` | waiting for status | \[1227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1227) |
| `ENET_TX_STATE_READING` | `(BIT(20)\|BIT(21))` | reading the data from host memory buffer and queuing it to transmit buffer | \[1228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1228) |
| `ENET_TX_STATE_SUSPENDED` | `(BIT(21)\|BIT(22))` | Tx descriptor unavailabe or transmit buffer underflow | \[1229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1229) |
| `ENET_TX_STATE_CLOSING` | `ENET_DMA_STAT_TP` | closing Tx descriptor | \[1230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1230) |
| `GET_DMA_STAT_EB(regval)` | `GET_BITS((uint32_t)(regval), 23U, 25U)` | get value of ENET_DMA_STAT_EB bit field | \[1232\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1232) |
| `ENET_ERROR_TXDATA_TRANSFER` | `BIT(23)` | error during data transfer by TxDMA or RxDMA | \[1233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1233) |
| `ENET_ERROR_READ_TRANSFER` | `BIT(24)` | error during write transfer or read transfer | \[1234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1234) |
| `ENET_ERROR_DESC_ACCESS` | `BIT(25)` | error during descriptor or buffer access | \[1235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1235) |
| `DMA_CTL_RTHC(regval)` | `(BITS(3,4) & ((uint32_t)(regval) << 3U))` | write value to ENET_DMA_CTL_RTHC bit field | \[1238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1238) |
| `ENET_RX_THRESHOLD_64BYTES` | `DMA_CTL_RTHC(0)` | threshold level is 64 Bytes | \[1239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1239) |
| `ENET_RX_THRESHOLD_32BYTES` | `DMA_CTL_RTHC(1)` | threshold level is 32 Bytes | \[1240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1240) |
| `ENET_RX_THRESHOLD_96BYTES` | `DMA_CTL_RTHC(2)` | threshold level is 96 Bytes | \[1241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1241) |
| `ENET_RX_THRESHOLD_128BYTES` | `DMA_CTL_RTHC(3)` | threshold level is 128 Bytes | \[1242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1242) |
| `DMA_CTL_TTHC(regval)` | `(BITS(14,16) & ((uint32_t)(regval) << 14U))` | write value to ENET_DMA_CTL_TTHC bit field | \[1244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1244) |
| `ENET_TX_THRESHOLD_64BYTES` | `DMA_CTL_TTHC(0)` | threshold level is 64 Bytes | \[1245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1245) |
| `ENET_TX_THRESHOLD_128BYTES` | `DMA_CTL_TTHC(1)` | threshold level is 128 Bytes | \[1246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1246) |
| `ENET_TX_THRESHOLD_192BYTES` | `DMA_CTL_TTHC(2)` | threshold level is 192 Bytes | \[1247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1247) |
| `ENET_TX_THRESHOLD_256BYTES` | `DMA_CTL_TTHC(3)` | threshold level is 256 Bytes | \[1248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1248) |
| `ENET_TX_THRESHOLD_40BYTES` | `DMA_CTL_TTHC(4)` | threshold level is 40 Bytes | \[1249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1249) |
| `ENET_TX_THRESHOLD_32BYTES` | `DMA_CTL_TTHC(5)` | threshold level is 32 Bytes | \[1250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1250) |
| `ENET_TX_THRESHOLD_24BYTES` | `DMA_CTL_TTHC(6)` | threshold level is 24 Bytes | \[1251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1251) |
| `ENET_TX_THRESHOLD_16BYTES` | `DMA_CTL_TTHC(7)` | threshold level is 16 Bytes | \[1252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1252) |
| `ENET_TCPIP_CKSUMERROR_ACCEPT` | `ENET_DMA_CTL_DTCERFD` | Rx frame with only payload error but no other errors will not be dropped | \[1254\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1254) |
| `ENET_TCPIP_CKSUMERROR_DROP` | `((uint32_t)0x00000000U)` | all error frames will be dropped when FERF = 0 | \[1255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1255) |
| `ENET_RX_MODE_STOREFORWARD` | `ENET_DMA_CTL_RSFD` | RxFIFO operates in store-and-forward mode | \[1257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1257) |
| `ENET_RX_MODE_CUTTHROUGH` | `((uint32_t)0x00000000U)` | RxFIFO operates in cut-through mode | \[1258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1258) |
| `ENET_FLUSH_RXFRAME_ENABLE` | `((uint32_t)0x00000000U)` | RxDMA flushes all frames | \[1260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1260) |
| `ENET_FLUSH_RXFRAME_DISABLE` | `ENET_DMA_CTL_DAFRF` | RxDMA does not flush any frames | \[1261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1261) |
| `ENET_NO_FLUSH_RXFRAME` | `ENET_DMA_CTL_DAFRF` | RxDMA does not flush frames function | \[1262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1262) |
| `ENET_TX_MODE_STOREFORWARD` | `ENET_DMA_CTL_TSFD` | TxFIFO operates in store-and-forward mode | \[1264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1264) |
| `ENET_TX_MODE_CUTTHROUGH` | `((uint32_t)0x00000000U)` | TxFIFO operates in cut-through mode | \[1265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1265) |
| `ENET_FORWARD_ERRFRAMES_ENABLE` | `(ENET_DMA_CTL_FERF << 2U)` | all frame received with error except runt error are forwarded to memory | \[1267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1267) |
| `ENET_FORWARD_ERRFRAMES_DISABLE` | `((uint32_t)0x00000000U)` | RxFIFO drop error frame | \[1268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1268) |
| `ENET_FORWARD_ERRFRAMES` | `(ENET_DMA_CTL_FERF << 2U)` | the function that all frame received with error except runt error are forwarded to memory | \[1269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1269) |
| `ENET_FORWARD_UNDERSZ_GOODFRAMES_ENABLE` | `(ENET_DMA_CTL_FUF << 2U)` | forward undersized good frames | \[1271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1271) |
| `ENET_FORWARD_UNDERSZ_GOODFRAMES_DISABLE` | `((uint32_t)0x00000000U)` | RxFIFO drops all frames whose length is less than 64 bytes | \[1272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1272) |
| `ENET_FORWARD_UNDERSZ_GOODFRAMES` | `(ENET_DMA_CTL_FUF << 2U)` | the function that forwarding undersized good frames | \[1273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1273) |
| `ENET_SECONDFRAME_OPT_ENABLE` | `ENET_DMA_CTL_OSF` | TxDMA controller operate on second frame mode enable | \[1275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1275) |
| `ENET_SECONDFRAME_OPT_DISABLE` | `((uint32_t)0x00000000U)` | TxDMA controller operate on second frame mode disable | \[1276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1276) |
| `ENET_SECONDFRAME_OPT` | `ENET_DMA_CTL_OSF` | TxDMA controller operate on second frame function | \[1277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1277) |
| `GET_DMA_MFBOCNT_MSFC(regval)` | `GET_BITS((regval), 0U, 15U)` | get value of ENET_DMA_MFBOCNT_MSFC bit fiel | \[1280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1280) |
| `GET_DMA_MFBOCNT_MSFA(regval)` | `GET_BITS((regval), 17U, 27U)` | get value of ENET_DMA_MFBOCNT_MSFA bit field | \[1281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1281) |
| `DMA_RSWDC_WDCFRS(regval)` | `(BITS(0,7) & ((uint32_t)(regval) << 0U))` | write value to ENET_DMA_RSWDC_WDCFRS bit field | \[1284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1284) |
| `TDES0_CONT(regval)` | `(BITS(3,6) & ((uint32_t)(regval) << 3U))` | write value to ENET DMA TDES0 CONT bit field | \[1287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1287) |
| `GET_TDES0_COCNT(regval)` | `GET_BITS((regval), 3U, 6U)` | get value of ENET DMA TDES0 CONT bit field | \[1288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1288) |
| `TDES0_CM(regval)` | `(BITS(22,23) & ((uint32_t)(regval) << 22U))` | write value to ENET DMA TDES0 CM bit field | \[1290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1290) |
| `ENET_CHECKSUM_DISABLE` | `TDES0_CM(0)` | checksum insertion disabled | \[1291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1291) |
| `ENET_CHECKSUM_IPV4HEADER` | `TDES0_CM(1)` | only IP header checksum calculation and insertion are enabled | \[1292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1292) |
| `ENET_CHECKSUM_TCPUDPICMP_SEGMENT` | `TDES0_CM(2)` | TCP/UDP/ICMP checksum insertion calculated but pseudo-header | \[1293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1293) |
| `ENET_CHECKSUM_TCPUDPICMP_FULL` | `TDES0_CM(3)` | TCP/UDP/ICMP checksum insertion fully calculated | \[1294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1294) |
| `TDES1_TB1S(regval)` | `(BITS(0,12) & ((uint32_t)(regval) << 0U))` | write value to ENET DMA TDES1 TB1S bit field | \[1297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1297) |
| `TDES1_TB2S(regval)` | `(BITS(16,28) & ((uint32_t)(regval) << 16U))` | write value to ENET DMA TDES1 TB2S bit field | \[1299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1299) |
| `RDES0_FRML(regval)` | `(BITS(16,29) & ((uint32_t)(regval) << 16U))` | write value to ENET DMA RDES0 FRML bit field | \[1302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1302) |
| `GET_RDES0_FRML(regval)` | `GET_BITS((regval), 16U, 29U)` | get value of ENET DMA RDES0 FRML bit field | \[1303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1303) |
| `ENET_RECEIVE_COMPLETE_INT_ENABLE` | `((uint32_t)0x00000000U)` | RS bit immediately set after Rx completed | \[1306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1306) |
| `ENET_RECEIVE_COMPLETE_INT_DISABLE` | `ENET_RDES1_DINTC` | RS bit not immediately set after Rx completed | \[1307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1307) |
| `GET_RDES1_RB1S(regval)` | `GET_BITS((regval), 0U, 12U)` | get value of ENET DMA RDES1 RB1S bit field | \[1309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1309) |
| `GET_RDES1_RB2S(regval)` | `GET_BITS((regval), 16U, 28U)` | get value of ENET DMA RDES1 RB2S bit field | \[1311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1311) |
| `RDES4_IPPLDT(regval)` | `(BITS(0,2) & ((uint32_t)(regval) << 0U))` | write value to ENET DMA RDES4 IPPLDT bit field | \[1314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1314) |
| `GET_RDES4_IPPLDT(regval)` | `GET_BITS((regval), 0U, 2U)` | get value of ENET DMA RDES4 IPPLDT bit field | \[1315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1315) |
| `RDES4_PTPMT(regval)` | `(BITS(8,11) & ((uint32_t)(regval) << 8U))` | write value to ENET DMA RDES4 PTPMT bit field | \[1317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1317) |
| `GET_RDES4_PTPMT(regval)` | `GET_BITS((regval), 8U, 11U)` | get value of ENET DMA RDES4 PTPMT bit field | \[1318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1318) |
| `MAC_CFG_MASK` | `((uint32_t)0xFD30810FU)` | ENET_MAC_CFG register mask | \[1321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1321) |
| `MAC_FCTL_MASK` | `((uint32_t)0x0000FF41U)` | ENET_MAC_FCTL register mask | \[1322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1322) |
| `DMA_CTL_MASK` | `((uint32_t)0xF8DE3F23U)` | ENET_DMA_CTL register mask | \[1323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1323) |
| `DMA_BCTL_MASK` | `((uint32_t)0xF800007DU)` | ENET_DMA_BCTL register mask | \[1324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1324) |
| `ENET_MSC_PRESET_MASK` | `(~(ENET_MSC_CTL_PMC \| ENET_MSC_CTL_AFHPM))` | ENET_MSC_CTL preset mask | \[1325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1325) |
| `ENET_DMATXDESC_SIZE` | `0x00000020U` | TxDMA enhanced descriptor size | \[1328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1328) |
| `ENET_DMARXDESC_SIZE` | `0x00000020U` | RxDMA enhanced descriptor size | \[1329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1329) |
| `ENET_DMATXDESC_SIZE` | `0x00000010U` | TxDMA descriptor size | \[1331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1331) |
| `ENET_DMARXDESC_SIZE` | `0x00000010U` | RxDMA descriptor size | \[1332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1332) |
| `ENET_WAKEUP_REGISTER_LENGTH` | `8U` | remote wake-up frame register length | \[1358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1358) |
| `ENET_MAX_FRAME_SIZE` | `1524U` | header + frame_extra + payload + CRC | \[1361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1361) |
| `ENET_DELAY_TO` | `((uint32_t)0x0004FFFFU)` | ENET delay timeout | \[1364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1364) |
| `ENET_RESET_TO` | `((uint32_t)0x000004FFU)` | ENET reset timeout | \[1365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1365) |
| `IF_USE_EXTERNPHY_LIB` | `0U` | — | \[1367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1367) |
| `ENET_RXBUF_NUM` | `5U` | ethernet Rx DMA descriptor number | \[1373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1373) |
| `ENET_TXBUF_NUM` | `5U` | ethernet Tx DMA descriptor number | \[1377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1377) |
| `ENET_RXBUF_SIZE` | `ENET_MAX_FRAME_SIZE` | ethernet receive buffer size | \[1381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1381) |
| `ENET_TXBUF_SIZE` | `ENET_MAX_FRAME_SIZE` | ethernet transmit buffer size | \[1385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1385) |
| `DP83848` | `0U` | — | \[1389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1389) |
| `LAN8700` | `1U` | — | \[1390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1390) |
| `PHY_TYPE` | `DP83848` | — | \[1391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1391) |
| `PHY_READ_TO` | `((uint32_t)0x0004FFFFU)` | PHY read timeout | \[1394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1394) |
| `PHY_WRITE_TO` | `((uint32_t)0x0004FFFFU)` | PHY write timeout | \[1395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1395) |
| `PHY_RESETDELAY` | `((uint32_t)0x008FFFFFU)` | PHY reset delay | \[1398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1398) |
| `PHY_CONFIGDELAY` | `((uint32_t)0x00FFFFFFU)` | PHY configure delay | \[1399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1399) |
| `PHY_REG_BCR` | `0U` | tranceiver basic control register | \[1402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1402) |
| `PHY_REG_BSR` | `1U` | tranceiver basic status register | \[1403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1403) |
| `PHY_RESET` | `((uint16_t)0x8000U)` | PHY reset | \[1406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1406) |
| `PHY_LOOPBACK` | `((uint16_t)0x4000U)` | enable phy loop-back mode | \[1407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1407) |
| `PHY_FULLDUPLEX_100M` | `((uint16_t)0x2100U)` | configure speed to 100 Mbit/s and the full-duplex mode | \[1408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1408) |
| `PHY_HALFDUPLEX_100M` | `((uint16_t)0x2000U)` | configure speed to 100 Mbit/s and the half-duplex mode | \[1409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1409) |
| `PHY_FULLDUPLEX_10M` | `((uint16_t)0x0100U)` | configure speed to 10 Mbit/s and the full-duplex mode | \[1410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1410) |
| `PHY_HALFDUPLEX_10M` | `((uint16_t)0x0000U)` | configure speed to 10 Mbit/s and the half-duplex mode | \[1411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1411) |
| `PHY_AUTONEGOTIATION` | `((uint16_t)0x1000U)` | enable auto-negotiation function | \[1412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1412) |
| `PHY_RESTART_AUTONEGOTIATION` | `((uint16_t)0x0200U)` | restart auto-negotiation function | \[1413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1413) |
| `PHY_POWERDOWN` | `((uint16_t)0x0800U)` | enable the power down mode | \[1414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1414) |
| `PHY_ISOLATE` | `((uint16_t)0x0400U)` | isolate PHY from MII | \[1415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1415) |
| `PHY_AUTONEGO_COMPLETE` | `((uint16_t)0x0020U)` | auto-negotioation process completed | \[1418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1418) |
| `PHY_LINKED_STATUS` | `((uint16_t)0x0004U)` | valid link established | \[1419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1419) |
| `PHY_JABBER_DETECTION` | `((uint16_t)0x0002U)` | jabber condition detected | \[1420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1420) |
| `PHY_SR` | `31U` | tranceiver status register | \[1423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1423) |
| `PHY_SPEED_STATUS` | `((uint16_t)0x0004U)` | configured information of speed: 10Mbit/s | \[1424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1424) |
| `PHY_DUPLEX_STATUS` | `((uint16_t)0x0010U)` | configured information of duplex: full-duplex | \[1425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1425) |
| `PHY_SR` | `16U` | tranceiver status register | \[1427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1427) |
| `PHY_SPEED_STATUS` | `((uint16_t)0x0002U)` | configured information of speed: 10Mbit/s | \[1428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1428) |
| `PHY_DUPLEX_STATUS` | `((uint16_t)0x0004U)` | configured information of duplex: full-duplex | \[1429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1429) |
| `ENET_NOCOPY_FRAME_RECEIVE(enet_periph)` | `enet_frame_receive((enet_periph), NULL, 0U)` | — | \[1455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1455) |
| `ENET_NOCOPY_FRAME_TRANSMIT(enet_periph, len)` | `enet_frame_transmit((enet_periph), NULL, (len))` | — | \[1459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1459) |
| `ENET_NOCOPY_PTPFRAME_RECEIVE_ENHANCED_MODE(enet_periph, ptr)` | `enet_ptpframe_receive_enhanced_mode((enet_periph), NULL, 0U, (ptr))` | — | \[1569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1569) |
| `ENET_NOCOPY_PTPFRAME_TRANSMIT_ENHANCED_MODE(enet_periph, len, ptr)` | `enet_ptpframe_transmit_enhanced_mode((enet_periph), NULL, (len), (ptr))` | — | \[1573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1573) |
| `ENET_NOCOPY_PTPFRAME_RECEIVE_NORMAL_MODE(enet_periph, ptr)` | `enet_ptpframe_receive_normal_mode((enet_periph), NULL, 0U, (ptr))` | — | \[1586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1586) |
| `ENET_NOCOPY_PTPFRAME_TRANSMIT_NORMAL_MODE(enet_periph, len, ptr)` | `enet_ptpframe_transmit_normal_mode((enet_periph), NULL, (len), (ptr))` | — | \[1590\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_enet.h#L1590) |

## 类型定义

共 22 个 typedef 声明。

### 585 行

```c
typedef enum {
    /* ENET_MAC_WUM register */
    ENET_MAC_FLAG_MPKR              = ENET_REGIDX_BIT(MAC_WUM_REG_OFFSET, 5U),      /*!< magic packet received flag */
    ENET_MAC_FLAG_WUFR              = ENET_REGIDX_BIT(MAC_WUM_REG_OFFSET, 6U),      /*!< wakeup frame received flag */
    /* ENET_MAC_FCTL register */
    ENET_MAC_FLAG_FLOWCONTROL       = ENET_REGIDX_BIT(MAC_FCTL_REG_OFFSET, 0U),     /*!< flow control status flag */
    /* ENET_MAC_INTF register */
    ENET_MAC_FLAG_WUM               = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 3U),     /*!< WUM status flag */
    ENET_MAC_FLAG_MSC               = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 4U),     /*!< MSC status flag */
    ENET_MAC_FLAG_MSCR              = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 5U),     /*!< MSC receive status flag */
    ENET_MAC_FLAG_MSCT              = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 6U),     /*!< MSC transmit status flag */
    ENET_MAC_FLAG_TMST              = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 9U),     /*!< timestamp trigger status flag */
    /* ENET_PTP_TSF register */
    ENET_PTP_FLAG_TSSCO             = ENET_REGIDX_BIT(PTP_TSF_REG_OFFSET, 0U),      /*!< timestamp second counter overflow flag */
    ENET_PTP_FLAG_TTM               = ENET_REGIDX_BIT(PTP_TSF_REG_OFFSET, 1U),      /*!< target time match flag */
    /* ENET_MSC_RINTF register */
    ENET_MSC_FLAG_RFCE              = ENET_REGIDX_BIT(MSC_RINTF_REG_OFFSET, 5U),    /*!< received frames CRC error flag */
    ENET_MSC_FLAG_RFAE              = ENET_REGIDX_BIT(MSC_RINTF_REG_OFFSET, 6U),    /*!< received frames alignment error flag */
    ENET_MSC_FLAG_RGUF              = ENET_REGIDX_BIT(MSC_RINTF_REG_OFFSET, 17U),   /*!< received good unicast frames flag */
    /* ENET_MSC_TINTF register */
    ENET_MSC_FLAG_TGFSC             = ENET_REGIDX_BIT(MSC_TINTF_REG_OFFSET, 14U),   /*!< transmitted good frames single collision flag */
    ENET_MSC_FLAG_TGFMSC            = ENET_REGIDX_BIT(MSC_TINTF_REG_OFFSET, 15U),   /*!< transmitted good frames more single collision flag */
    ENET_MSC_FLAG_TGF               = ENET_REGIDX_BIT(MSC_TINTF_REG_OFFSET, 21U),   /*!< transmitted good frames flag */
    /* ENET_DMA_STAT register */
    ENET_DMA_FLAG_TS                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 0U),     /*!< transmit status flag */
    ENET_DMA_FLAG_TPS               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 1U),     /*!< transmit process stopped status flag */
    ENET_DMA_FLAG_TBU               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 2U),     /*!< transmit buffer unavailable status flag */
    ENET_DMA_FLAG_TJT               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 3U),     /*!< transmit jabber timeout status flag */
    ENET_DMA_FLAG_RO                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 4U),     /*!< receive overflow status flag */
    ENET_DMA_FLAG_TU                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 5U),     /*!< transmit underflow status flag */
    ENET_DMA_FLAG_RS                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 6U),     /*!< receive status flag */
    ENET_DMA_FLAG_RBU               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 7U),     /*!< receive buffer unavailable status flag */
    ENET_DMA_FLAG_RPS               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 8U),     /*!< receive process stopped status flag */
    ENET_DMA_FLAG_RWT               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 9U),     /*!< receive watchdog timeout status flag */
    ENET_DMA_FLAG_ET                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 10U),    /*!< early transmit status flag */
    ENET_DMA_FLAG_FBE               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 13U),    /*!< fatal bus error status flag */
    ENET_DMA_FLAG_ER                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 14U),    /*!< early receive status flag */
    ENET_DMA_FLAG_AI                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 15U),    /*!< abnormal interrupt summary flag */
    ENET_DMA_FLAG_NI                = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 16U),    /*!< normal interrupt summary flag */
    ENET_DMA_FLAG_EB_DMA_ERROR      = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 23U),    /*!< error during data transfer by RxDMA/TxDMA flag */
    ENET_DMA_FLAG_EB_TRANSFER_ERROR = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 24U),    /*!< error during write/read transfer flag */
    ENET_DMA_FLAG_EB_ACCESS_ERROR   = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 25U),    /*!< error during data buffer/descriptor access flag */
    ENET_DMA_FLAG_MSC               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 27U),    /*!< MSC status flag */
    ENET_DMA_FLAG_WUM               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 28U),    /*!< WUM status flag */
    ENET_DMA_FLAG_TST               = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 29U)     /*!< timestamp trigger status flag */
} enet_flag_enum;
```

### 633 行

```c
typedef enum {
    /* ENET_DMA_STAT register */
    ENET_DMA_FLAG_TS_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 0U),     /*!< transmit status flag */
    ENET_DMA_FLAG_TPS_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 1U),     /*!< transmit process stopped status flag */
    ENET_DMA_FLAG_TBU_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 2U),     /*!< transmit buffer unavailable status flag */
    ENET_DMA_FLAG_TJT_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 3U),     /*!< transmit jabber timeout status flag */
    ENET_DMA_FLAG_RO_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 4U),     /*!< receive overflow status flag */
    ENET_DMA_FLAG_TU_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 5U),     /*!< transmit underflow status flag */
    ENET_DMA_FLAG_RS_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 6U),     /*!< receive status flag */
    ENET_DMA_FLAG_RBU_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 7U),     /*!< receive buffer unavailable status flag */
    ENET_DMA_FLAG_RPS_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 8U),     /*!< receive process stopped status flag */
    ENET_DMA_FLAG_RWT_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 9U),     /*!< receive watchdog timeout status flag */
    ENET_DMA_FLAG_ET_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 10U),    /*!< early transmit status flag */
    ENET_DMA_FLAG_FBE_CLR           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 13U),    /*!< fatal bus error status flag */
    ENET_DMA_FLAG_ER_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 14U),    /*!< early receive status flag */
    ENET_DMA_FLAG_AI_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 15U),    /*!< abnormal interrupt summary flag */
    ENET_DMA_FLAG_NI_CLR            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 16U)     /*!< normal interrupt summary flag */
} enet_flag_clear_enum;
```

### 653 行

```c
typedef enum {
    /* ENET_MAC_INTMSK register */
    ENET_MAC_INT_WUMIM              = ENET_REGIDX_BIT(MAC_INTMSK_REG_OFFSET, 3U),   /*!< WUM interrupt mask */
    ENET_MAC_INT_TMSTIM             = ENET_REGIDX_BIT(MAC_INTMSK_REG_OFFSET, 9U),   /*!< timestamp trigger interrupt mask */
    /* ENET_MSC_RINTMSK register */
    ENET_MSC_INT_RFCEIM             = ENET_REGIDX_BIT(MSC_RINTMSK_REG_OFFSET, 5U),  /*!< received frame CRC error interrupt mask */
    ENET_MSC_INT_RFAEIM             = ENET_REGIDX_BIT(MSC_RINTMSK_REG_OFFSET, 6U),  /*!< received frames alignment error interrupt mask */
    ENET_MSC_INT_RGUFIM             = ENET_REGIDX_BIT(MSC_RINTMSK_REG_OFFSET, 17U), /*!< received good unicast frames interrupt mask */
    /* ENET_MSC_TINTMSK register */
    ENET_MSC_INT_TGFSCIM            = ENET_REGIDX_BIT(MSC_TINTMSK_REG_OFFSET, 14U), /*!< transmitted good frames single collision interrupt mask */
    ENET_MSC_INT_TGFMSCIM           = ENET_REGIDX_BIT(MSC_TINTMSK_REG_OFFSET, 15U), /*!< transmitted good frames more single collision interrupt mask */
    ENET_MSC_INT_TGFIM              = ENET_REGIDX_BIT(MSC_TINTMSK_REG_OFFSET, 21U), /*!< transmitted good frames interrupt mask */
    /* ENET_DMA_INTEN register */
    ENET_DMA_INT_TIE                = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 0U),    /*!< transmit interrupt enable */
    ENET_DMA_INT_TPSIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 1U),    /*!< transmit process stopped interrupt enable */
    ENET_DMA_INT_TBUIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 2U),    /*!< transmit buffer unavailable interrupt enable */
    ENET_DMA_INT_TJTIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 3U),    /*!< transmit jabber timeout interrupt enable */
    ENET_DMA_INT_ROIE               = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 4U),    /*!< receive overflow interrupt enable */
    ENET_DMA_INT_TUIE               = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 5U),    /*!< transmit underflow interrupt enable */
    ENET_DMA_INT_RIE                = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 6U),    /*!< receive interrupt enable */
    ENET_DMA_INT_RBUIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 7U),    /*!< receive buffer unavailable interrupt enable */
    ENET_DMA_INT_RPSIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 8U),    /*!< receive process stopped interrupt enable */
    ENET_DMA_INT_RWTIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 9U),    /*!< receive watchdog timeout interrupt enable */
    ENET_DMA_INT_ETIE               = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 10U),   /*!< early transmit interrupt enable */
    ENET_DMA_INT_FBEIE              = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 13U),   /*!< fatal bus error interrupt enable */
    ENET_DMA_INT_ERIE               = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 14U),   /*!< early receive interrupt enable */
    ENET_DMA_INT_AIE                = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 15U),   /*!< abnormal interrupt summary enable */
    ENET_DMA_INT_NIE                = ENET_REGIDX_BIT(DMA_INTEN_REG_OFFSET, 16U)    /*!< normal interrupt summary enable */
} enet_int_enum;
```

### 684 行

```c
typedef enum {
    /* ENET_MAC_INTF register */
    ENET_MAC_INT_FLAG_WUM           = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 3U),     /*!< WUM status flag */
    ENET_MAC_INT_FLAG_MSC           = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 4U),     /*!< MSC status flag */
    ENET_MAC_INT_FLAG_MSCR          = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 5U),     /*!< MSC receive status flag */
    ENET_MAC_INT_FLAG_MSCT          = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 6U),     /*!< MSC transmit status flag */
    ENET_MAC_INT_FLAG_TMST          = ENET_REGIDX_BIT(MAC_INTF_REG_OFFSET, 9U),     /*!< timestamp trigger status flag */
    /* ENET_MSC_RINTF register */
    ENET_MSC_INT_FLAG_RFCE          = ENET_REGIDX_BIT(MSC_RINTF_REG_OFFSET, 5U),    /*!< received frames CRC error flag */
    ENET_MSC_INT_FLAG_RFAE          = ENET_REGIDX_BIT(MSC_RINTF_REG_OFFSET, 6U),    /*!< received frames alignment error flag */
    ENET_MSC_INT_FLAG_RGUF          = ENET_REGIDX_BIT(MSC_RINTF_REG_OFFSET, 17U),   /*!< received good unicast frames flag */
    /* ENET_MSC_TINTF register */
    ENET_MSC_INT_FLAG_TGFSC         = ENET_REGIDX_BIT(MSC_TINTF_REG_OFFSET, 14U),   /*!< transmitted good frames single collision flag */
    ENET_MSC_INT_FLAG_TGFMSC        = ENET_REGIDX_BIT(MSC_TINTF_REG_OFFSET, 15U),   /*!< transmitted good frames more single collision flag */
    ENET_MSC_INT_FLAG_TGF           = ENET_REGIDX_BIT(MSC_TINTF_REG_OFFSET, 21U),   /*!< transmitted good frames flag */
    /* ENET_DMA_STAT register */
    ENET_DMA_INT_FLAG_TS            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 0U),     /*!< transmit status flag */
    ENET_DMA_INT_FLAG_TPS           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 1U),     /*!< transmit process stopped status flag */
    ENET_DMA_INT_FLAG_TBU           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 2U),     /*!< transmit buffer unavailable status flag */
    ENET_DMA_INT_FLAG_TJT           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 3U),     /*!< transmit jabber timeout status flag */
    ENET_DMA_INT_FLAG_RO            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 4U),     /*!< receive overflow status flag */
    ENET_DMA_INT_FLAG_TU            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 5U),     /*!< transmit underflow status flag */
    ENET_DMA_INT_FLAG_RS            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 6U),     /*!< receive status flag */
    ENET_DMA_INT_FLAG_RBU           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 7U),     /*!< receive buffer unavailable status flag */
    ENET_DMA_INT_FLAG_RPS           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 8U),     /*!< receive process stopped status flag */
    ENET_DMA_INT_FLAG_RWT           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 9U),     /*!< receive watchdog timeout status flag */
    ENET_DMA_INT_FLAG_ET            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 10U),    /*!< early transmit status flag */
    ENET_DMA_INT_FLAG_FBE           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 13U),    /*!< fatal bus error status flag */
    ENET_DMA_INT_FLAG_ER            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 14U),    /*!< early receive status flag */
    ENET_DMA_INT_FLAG_AI            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 15U),    /*!< abnormal interrupt summary flag */
    ENET_DMA_INT_FLAG_NI            = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 16U),    /*!< normal interrupt summary flag */
    ENET_DMA_INT_FLAG_MSC           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 27U),    /*!< MSC status flag */
    ENET_DMA_INT_FLAG_WUM           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 28U),    /*!< WUM status flag */
    ENET_DMA_INT_FLAG_TST           = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 29U)     /*!< timestamp trigger status flag */
} enet_int_flag_enum;
```

### 721 行

```c
typedef enum {
    /* ENET_DMA_STAT register */
    ENET_DMA_INT_FLAG_TS_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 0U),     /*!< transmit status flag */
    ENET_DMA_INT_FLAG_TPS_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 1U),     /*!< transmit process stopped status flag */
    ENET_DMA_INT_FLAG_TBU_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 2U),     /*!< transmit buffer unavailable status flag */
    ENET_DMA_INT_FLAG_TJT_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 3U),     /*!< transmit jabber timeout status flag */
    ENET_DMA_INT_FLAG_RO_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 4U),     /*!< receive overflow status flag */
    ENET_DMA_INT_FLAG_TU_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 5U),     /*!< transmit underflow status flag */
    ENET_DMA_INT_FLAG_RS_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 6U),     /*!< receive status flag */
    ENET_DMA_INT_FLAG_RBU_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 7U),     /*!< receive buffer unavailable status flag */
    ENET_DMA_INT_FLAG_RPS_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 8U),     /*!< receive process stopped status flag */
    ENET_DMA_INT_FLAG_RWT_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 9U),     /*!< receive watchdog timeout status flag */
    ENET_DMA_INT_FLAG_ET_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 10U),    /*!< early transmit status flag */
    ENET_DMA_INT_FLAG_FBE_CLR       = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 13U),    /*!< fatal bus error status flag */
    ENET_DMA_INT_FLAG_ER_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 14U),    /*!< early receive status flag */
    ENET_DMA_INT_FLAG_AI_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 15U),    /*!< abnormal interrupt summary flag */
    ENET_DMA_INT_FLAG_NI_CLR        = ENET_REGIDX_BIT(DMA_STAT_REG_OFFSET, 16U)     /*!< normal interrupt summary flag */
} enet_int_flag_clear_enum;
```

### 741 行

```c
typedef enum {
    ENET_RX_DESC_TABLE              = DMA_RDTADDR_REG_OFFSET,                       /*!< RX descriptor table */
    ENET_RX_CURRENT_DESC            = DMA_CRDADDR_REG_OFFSET,                       /*!< current RX descriptor */
    ENET_RX_CURRENT_BUFFER          = DMA_CRBADDR_REG_OFFSET,                       /*!< current RX buffer */
    ENET_TX_DESC_TABLE              = DMA_TDTADDR_REG_OFFSET,                       /*!< TX descriptor table */
    ENET_TX_CURRENT_DESC            = DMA_CTDADDR_REG_OFFSET,                       /*!< current TX descriptor */
    ENET_TX_CURRENT_BUFFER          = DMA_CTBADDR_REG_OFFSET                        /*!< current TX buffer */
} enet_desc_reg_enum;
```

### 751 行

```c
typedef enum {
    ENET_MSC_TX_SCCNT               = MSC_SCCNT_REG_OFFSET,                         /*!< MSC transmitted good frames after a single collision counter */
    ENET_MSC_TX_MSCCNT              = MSC_MSCCNT_REG_OFFSET,                        /*!< MSC transmitted good frames after more than a single collision counter */
    ENET_MSC_TX_TGFCNT              = MSC_TGFCNT_REG_OFFSET,                        /*!< MSC transmitted good frames counter */
    ENET_MSC_RX_RFCECNT             = MSC_RFCECNT_REG_OFFSET,                       /*!< MSC received frames with CRC error counter */
    ENET_MSC_RX_RFAECNT             = MSC_RFAECNT_REG_OFFSET,                       /*!< MSC received frames with alignment error counter */
    ENET_MSC_RX_RGUFCNT             = MSC_RGUFCNT_REG_OFFSET                        /*!< MSC received good unicast frames counter */
} enet_msc_counter_enum;
```

### 761 行

```c
typedef enum {
    FORWARD_OPTION                  = BIT(0),                                       /*!< configure the frame forward related parameters */
    DMABUS_OPTION                   = BIT(1),                                       /*!< configure the DMA bus mode related parameters */
    DMA_MAXBURST_OPTION             = BIT(2),                                       /*!< configure the DMA max burst related parameters */
    DMA_ARBITRATION_OPTION          = BIT(3),                                       /*!< configure the DMA arbitration related parameters */
    STORE_OPTION                    = BIT(4),                                       /*!< configure the store forward mode related parameters */
    DMA_OPTION                      = BIT(5),                                       /*!< configure the DMA control related parameters */
    VLAN_OPTION                     = BIT(6),                                       /*!< configure the VLAN tag related parameters */
    FLOWCTL_OPTION                  = BIT(7),                                       /*!< configure the flow control related parameters */
    HASHH_OPTION                    = BIT(8),                                       /*!< configure the hash list high 32-bit related parameters */
    HASHL_OPTION                    = BIT(9),                                       /*!< configure the hash list low 32-bit related parameters */
    FILTER_OPTION                   = BIT(10),                                      /*!< configure the frame filter control related parameters */
    HALFDUPLEX_OPTION               = BIT(11),                                      /*!< configure the halfduplex related parameters */
    TIMER_OPTION                    = BIT(12),                                      /*!< configure the frame timer related parameters */
    INTERFRAMEGAP_OPTION            = BIT(13)                                       /*!< configure the inter frame gap related parameters */
} enet_option_enum;
```

### 779 行

```c
typedef enum {
    ENET_100M_FULLDUPLEX            = (ENET_MAC_CFG_SPD | ENET_MAC_CFG_DPM),        /*!< 100Mbit/s, full-duplex */
    ENET_100M_HALFDUPLEX            = ENET_MAC_CFG_SPD,                             /*!< 100Mbit/s, half-duplex */
    ENET_10M_FULLDUPLEX             = ENET_MAC_CFG_DPM,                             /*!< 10Mbit/s, full-duplex */
    ENET_10M_HALFDUPLEX             = (uint32_t)0x00000000U,                        /*!< 10Mbit/s, half-duplex */
    ENET_LOOPBACKMODE               = (ENET_MAC_CFG_LBM | ENET_MAC_CFG_DPM)         /*!< MAC in loopback mode at the MII */
} enet_mediamode_enum;
```

### 788 行

```c
typedef enum {
    ENET_NO_AUTOCHECKSUM                = (uint32_t)0x00000000U,                      /*!< disable IP frame checksum function */
    ENET_AUTOCHECKSUM_DROP_FAILFRAMES   = ENET_MAC_CFG_IPFCO,                         /*!< enable IP frame checksum function */
    ENET_AUTOCHECKSUM_ACCEPT_FAILFRAMES = (ENET_MAC_CFG_IPFCO | ENET_DMA_CTL_DTCERFD) /*!< enable IP frame checksum function, and the received frame
                                                                                         with only payload error but no other errors will not be dropped */
} enet_chksumconf_enum;
```

### 796 行

```c
typedef enum {
    ENET_PROMISCUOUS_MODE           = ENET_MAC_FRMF_PM,                             /*!< promiscuous mode enabled */
    ENET_RECEIVEALL                 = (int32_t)ENET_MAC_FRMF_FAR,                   /*!< all received frame are forwarded to application */
    ENET_BROADCAST_FRAMES_PASS      = (uint32_t)0x00000000U,                        /*!< the address filters pass all received broadcast frames */
    ENET_BROADCAST_FRAMES_DROP      = ENET_MAC_FRMF_BFRMD                           /*!< the address filters filter all incoming broadcast frames */
} enet_frmrecept_enum;
```

### 804 行

```c
typedef enum {
    ALL_MAC_REG                     = 0U,                                           /*!< MAC register group */
    ALL_MSC_REG                     = 22U,                                          /*!< MSC register group */
    ALL_PTP_REG                     = 33U,                                          /*!< PTP register group */
    ALL_DMA_REG                     = 44U                                           /*!< DMA register group */
} enet_registers_type_enum;
```

### 812 行

```c
typedef enum {
    ENET_DMA_TX                     = ENET_DMA_STAT_TP,                             /*!< DMA transmit direction */
    ENET_DMA_RX                     = ENET_DMA_STAT_RP                              /*!< DMA receive direction */
} enet_dmadirection_enum;
```

### 818 行

```c
typedef enum {
    ENET_PHY_READ                   = (uint32_t)0x00000000U,                        /*!< read PHY */
    ENET_PHY_WRITE                  = ENET_MAC_PHY_CTL_PW                           /*!< write PHY */
} enet_phydirection_enum;
```

### 824 行

```c
typedef enum {
    ENET_REG_READ,                                                                  /*!< read register */
    ENET_REG_WRITE                                                                  /*!< write register */
} enet_regdirection_enum;
```

### 830 行

```c
typedef enum {
    ENET_MAC_ADDRESS0               = ((uint32_t)0x00000000U),                      /*!< MAC address0 */
    ENET_MAC_ADDRESS1               = ((uint32_t)0x00000008U),                      /*!< MAC address1 */
    ENET_MAC_ADDRESS2               = ((uint32_t)0x00000010U),                      /*!< MAC address2 */
    ENET_MAC_ADDRESS3               = ((uint32_t)0x00000018U)                       /*!< MAC address3 */
} enet_macaddress_enum;
```

### 838 行

```c
typedef enum {
    TXDESC_COLLISION_COUNT,                                                         /*!< the number of collisions occurred before the frame was transmitted */
    TXDESC_BUFFER_1_ADDR,                                                           /*!< transmit frame buffer 1 address */
    RXDESC_FRAME_LENGTH,                                                            /*!< the byte length of the received frame that was transferred to the buffer */
    RXDESC_BUFFER_1_SIZE,                                                           /*!< receive buffer 1 size */
    RXDESC_BUFFER_2_SIZE,                                                           /*!< receive buffer 2 size */
    RXDESC_BUFFER_1_ADDR                                                            /*!< receive frame buffer 1 address */
} enet_descstate_enum;
```

### 848 行

```c
typedef enum {
    ENET_MSC_PRESET_NONE            = 0U,                                           /*!< do not preset MSC counter */
    ENET_MSC_PRESET_HALF            = ENET_MSC_CTL_PMC,                             /*!< preset all MSC counters to almost-half(0x7FFF FFF0) value */
    ENET_MSC_PRESET_FULL            = ENET_MSC_CTL_PMC | ENET_MSC_CTL_AFHPM         /*!< preset all MSC counters to almost-full(0xFFFF FFF0) value */
} enet_msc_preset_enum;
```

### 855 行

```c
typedef struct {
    uint32_t option_enable;                                                         /*!< select which function to configure */
    uint32_t forward_frame;                                                         /*!< frame forward related parameters */
    uint32_t dmabus_mode;                                                           /*!< DMA bus mode related parameters */
    uint32_t dma_maxburst;                                                          /*!< DMA max burst related parameters */
    uint32_t dma_arbitration;                                                       /*!< DMA Tx and Rx arbitration related parameters */
    uint32_t store_forward_mode;                                                    /*!< store forward mode related parameters */
    uint32_t dma_function;                                                          /*!< DMA control related parameters */
    uint32_t vlan_config;                                                           /*!< VLAN tag related parameters */
    uint32_t flow_control;                                                          /*!< flow control related parameters */
    uint32_t hashtable_high;                                                        /*!< hash list high 32-bit related parameters */
    uint32_t hashtable_low;                                                         /*!< hash list low 32-bit related parameters */
    uint32_t framesfilter_mode;                                                     /*!< frame filter control related parameters */
    uint32_t halfduplex_param;                                                      /*!< halfduplex related parameters */
    uint32_t timer_config;                                                          /*!< frame timer related parameters */
    uint32_t interframegap;                                                         /*!< inter frame gap related parameters */
} enet_initpara_struct;
```

### 874 行

```c
typedef struct {
    uint32_t status;                                                                /*!< status */
    uint32_t control_buffer_size;                                                   /*!< control and buffer1, buffer2 lengths */
    uint32_t buffer1_addr;                                                          /*!< buffer1 address pointer/timestamp low */
    uint32_t buffer2_next_desc_addr;                                                /*!< buffer2 or next descriptor address pointer/timestamp high */

#if SELECT_DESCRIPTORS_ENHANCED_MODE
    uint32_t extended_status;                                                       /*!< extended status */
    uint32_t reserved;                                                              /*!< reserved */
    uint32_t timestamp_low;                                                         /*!< timestamp low */
    uint32_t timestamp_high;                                                        /*!< timestamp high */
#endif /* SELECT_DESCRIPTORS_ENHANCED_MODE */

} enet_descriptors_struct;
```

### 890 行

```c
typedef struct {
    uint32_t second;                                                                /*!< second of system time */
    uint32_t nanosecond;                                                            /*!< nanosecond of system time */
    uint32_t sign;                                                                  /*!< sign of system time */
} enet_ptp_systime_struct;
```

### 1336 行

```c
typedef enum {
    ENET_CKNT_ORDINARY                = PTP_TSCTL_CKNT(0),                                      /*!< type of ordinary clock node type for timestamp */
    ENET_CKNT_BOUNDARY                = PTP_TSCTL_CKNT(1),                                      /*!< type of boundary clock node type for timestamp */
    ENET_CKNT_END_TO_END              = PTP_TSCTL_CKNT(2),                                      /*!< type of end-to-end transparent clock node type for timestamp */
    ENET_CKNT_PEER_TO_PEER            = PTP_TSCTL_CKNT(3),                                      /*!< type of peer-to-peer transparent clock node type for timestamp */
    ENET_PTP_SYSTIME_INIT             = ENET_PTP_TSCTL_TMSSTI,                                  /*!< timestamp initialize */
    ENET_PTP_SYSTIME_UPDATE           = ENET_PTP_TSCTL_TMSSTU,                                  /*!< timestamp update */
    ENET_PTP_ADDEND_UPDATE            = ENET_PTP_TSCTL_TMSARU,                                  /*!< addend register update */
    ENET_PTP_FINEMODE                 = (int32_t)(ENET_PTP_TSCTL_TMSFCU | BIT(31)),             /*!< the system timestamp uses the fine method for updating */
    ENET_PTP_COARSEMODE               = ENET_PTP_TSCTL_TMSFCU,                                  /*!< the system timestamp uses the coarse method for updating */
    ENET_SUBSECOND_DIGITAL_ROLLOVER   = (int32_t)(ENET_PTP_TSCTL_SCROM | BIT(31)),              /*!< digital rollover mode */
    ENET_SUBSECOND_BINARY_ROLLOVER    = ENET_PTP_TSCTL_SCROM,                                   /*!< binary rollover mode */
    ENET_SNOOPING_PTP_VERSION_2       = (int32_t)(ENET_PTP_TSCTL_PFSV | BIT(31)),               /*!< version 2 */
    ENET_SNOOPING_PTP_VERSION_1       = ENET_PTP_TSCTL_PFSV,                                    /*!< version 1 */
    ENET_EVENT_TYPE_MESSAGES_SNAPSHOT = (int32_t)(ENET_PTP_TSCTL_ETMSEN | BIT(31)),             /*!< only event type messages are taken snapshot */
    ENET_ALL_TYPE_MESSAGES_SNAPSHOT   = ENET_PTP_TSCTL_ETMSEN,                                  /*!< all type messages are taken snapshot except announce, management and signaling message */
    ENET_MASTER_NODE_MESSAGE_SNAPSHOT = (int32_t)(ENET_PTP_TSCTL_MNMSEN | BIT(31)),             /*!< snapshot is only take for master node message */
    ENET_SLAVE_NODE_MESSAGE_SNAPSHOT  = ENET_PTP_TSCTL_MNMSEN                                   /*!< snapshot is only taken for slave node message */
} enet_ptp_function_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
