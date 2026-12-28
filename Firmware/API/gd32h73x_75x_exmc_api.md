# GD32H73X 75X EXMC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_exmc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h)。
- 实现文件：[gd32h73x_75x_exmc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c)。

## 函数 API

提取到 33 个顶层函数声明/内联函数。

### `exmc_norsram_deinit`

```c
void exmc_norsram_deinit(uint32_t exmc_norsram_region);
```

**说明：** deinitialize EXMC NOR/SRAM region (API_ID(0x0001U))
**参数：**
- `exmc_norsram_region` \\[in\\]: select the region of bank0 only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK0_NORSRAM_REGIONx(x=0..3): EXMC BANK0 REGIONx
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:564](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L564)；[gd32h73x_75x_exmc.c:125](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L125)。

### `exmc_norsram_struct_para_init`

```c
void exmc_norsram_struct_para_init(exmc_norsram_parameter_struct *exmc_norsram_init_struct);
```

**说明：** initialize exmc_norsram_parameter_struct with the default values (API_ID(0x0002U))
**参数：**
- `exmc_norsram_init_struct` \\[out\\]: the initialized struct exmc_norsram_parameter_struct pointer
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:566](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L566)；[gd32h73x_75x_exmc.c:139](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L139)。

### `exmc_norsram_init`

```c
void exmc_norsram_init(exmc_norsram_parameter_struct *exmc_norsram_init_struct);
```

**说明：** initialize EXMC NOR/SRAM region (API_ID(0x0003U))
**参数：**
- `exmc_norsram_init_struct` \\[in\\]: configure the EXMC NOR/SRAM parameter norsram_region: EXMC_BANK0_NORSRAM_REGIONx,
  x=0~3 write_mode: EXMC_ASYN_WRITE, EXMC_SYN_WRITE extended_mode: ENABLE or DISABLE asyn_wait: ENABLE or DISABLE
  nwait_signal: ENABLE or DISABLE memory_write: ENABLE or DISABLE nwait_config: EXMC_NWAIT_CONFIG_BEFORE,
  EXMC_NWAIT_CONFIG_DURING nwait_polarity: EXMC_NWAIT_POLARITY_LOW, EXMC_NWAIT_POLARITY_HIGH burst_mode: ENABLE or
  DISABLE databus_width: EXMC_NOR_DATABUS_WIDTH_8B, EXMC_NOR_DATABUS_WIDTH_16B, EXMC_NOR_DATABUS_WIDTH_32B memory_type:
  EXMC_MEMORY_TYPE_SRAM, EXMC_MEMORY_TYPE_PSRAM, EXMC_MEMORY_TYPE_NOR address_data_mux: ENABLE or DISABLE
  cram_page_size: EXMC_CRAM_AUTO_SPLIT, EXMC_CRAM_PAGE_SIZE_128_BYTES, EXMC_CRAM_PAGE_SIZE_256_BYTES,
  EXMC_CRAM_PAGE_SIZE_512_BYTES, EXMC_CRAM_PAGE_SIZE_1024_BYTES read_write_timing: struct
  exmc_norsram_timing_parameter_struct set the time asyn_access_mode: EXMC_ACCESS_MODE_A, EXMC_ACCESS_MODE_B,
  EXMC_ACCESS_MODE_C, EXMC_ACCESS_MODE_D syn_data_latency: EXMC_DATALAT_x_CLK, x=2~17 syn_clk_division:
  EXMC_SYN_CLOCK_RATIO_x_CLK, x=2~16 bus_latency: 0x0U~0xFU asyn_data_setuptime: 1~255 asyn_address_holdtime: 1~15
  asyn_address_setuptime: 0~15 write_timing: struct exmc_norsram_timing_parameter_struct set the time asyn_access_mode:
  EXMC_ACCESS_MODE_A, EXMC_ACCESS_MODE_B, EXMC_ACCESS_MODE_C, EXMC_ACCESS_MODE_D syn_data_latency: EXMC_DATALAT_x_CLK,
  x=2~17 syn_clk_division: EXMC_SYN_CLOCK_RATIO_x_CLK, x=2~16 bus_latency: 0~15 asyn_data_setuptime: 1~255
  asyn_address_holdtime: 1~15 asyn_address_setuptime: 0~15
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:568](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L568)；[gd32h73x_75x_exmc.c:207](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L207)。

### `exmc_norsram_enable`

```c
void exmc_norsram_enable(uint32_t exmc_norsram_region);
```

**说明：** enable EXMC NOR/PSRAM bank region (API_ID(0x0004U))
**参数：**
- `exmc_norsram_region` \\[in\\]: specify the region of NOR/PSRAM bank only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK0_NORSRAM_REGIONx(x=0..3): EXMC BANK0 REGIONx
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:570](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L570)；[gd32h73x_75x_exmc.c:281](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L281)。

### `exmc_norsram_disable`

```c
void exmc_norsram_disable(uint32_t exmc_norsram_region);
```

**说明：** disable EXMC NOR/PSRAM bank region (API_ID(0x0005U))
**参数：**
- `exmc_norsram_region` \\[in\\]: specify the region of NOR/PSRAM Bank only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK0_NORSRAM_REGIONx(x=0..3): EXMC BANK0 REGIONx
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:572](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L572)；[gd32h73x_75x_exmc.c:294](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L294)。

### `exmc_nand_deinit`

```c
void exmc_nand_deinit(void);
```

**说明：** deinitialize EXMC NAND bank (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:575](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L575)；[gd32h73x_75x_exmc.c:305](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L305)。

### `exmc_nand_struct_para_init`

```c
void exmc_nand_struct_para_init(exmc_nand_parameter_struct *exmc_nand_init_struct);
```

**说明：** initialize exmc_nand_parameter_struct with the default values (API_ID(0x0007U))
**参数：**
- `exmc_nand_init_struct` \\[out\\]: the initialized struct exmc_nand_parameter_struct pointer
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:577](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L577)；[gd32h73x_75x_exmc.c:320](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L320)。

### `exmc_nand_init`

```c
void exmc_nand_init(exmc_nand_parameter_struct *exmc_nand_init_struct);
```

**说明：** initialize EXMC NAND bank (API_ID(0x0008U))
**参数：**
- `exmc_nand_init_struct` \\[in\\]: configure the EXMC NAND parameter ecc_size:
  EXMC_ECC_SIZE_xBYTES,x=256,512,1024,2048,4096 atr_latency: EXMC_ALE_RE_DELAY_x_CK_EXMC,x=1~16 ctr_latency:
  EXMC_CLE_RE_DELAY_x_CK_EXMC,x=1~16 ecc_logic: ENABLE or DISABLE databus_width:
  EXMC_NAND_DATABUS_WIDTH_8B,EXMC_NAND_DATABUS_WIDTH_16B wait_feature: ENABLE or DISABLE common_space_timing: struct
  exmc_nand_timing_parameter_struct set the time databus_hiztime: 1~255 holdtime: 1~254 waittime: 2~255 setuptime: 1~255
  attribute_space_timing: struct exmc_nand_timing_parameter_struct set the time databus_hiztime: 0~254 holdtime: 1~254
  waittime: 2~255 setuptime: 1~255
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:579](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L579)；[gd32h73x_75x_exmc.c:363](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L363)。

### `exmc_nand_enable`

```c
void exmc_nand_enable(void);
```

**说明：** enable NAND bank (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:581](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L581)；[gd32h73x_75x_exmc.c:408](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L408)。

### `exmc_nand_disable`

```c
void exmc_nand_disable(void);
```

**说明：** disable NAND bank (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:583](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L583)；[gd32h73x_75x_exmc.c:419](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L419)。

### `exmc_sdram_deinit`

```c
void exmc_sdram_deinit(uint32_t exmc_sdram_device);
```

**说明：** deinitialize EXMC SDRAM device (API_ID(0x000BU))
**参数：**
- `exmc_sdram_device` \\[in\\]: select the SRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_SDRAM_DEVICEx(x=0, 1)
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:586](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L586)；[gd32h73x_75x_exmc.c:432](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L432)。

### `exmc_sdram_struct_para_init`

```c
void exmc_sdram_struct_para_init(exmc_sdram_parameter_struct *exmc_sdram_init_struct);
```

**说明：** initialize exmc_sdram_parameter_struct with the default values (API_ID(0x000CU))
**参数：**
- `exmc_sdram_init_struct` \\[out\\]: the initialized struct exmc_sdram_parameter_struct pointer
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:588](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L588)；[gd32h73x_75x_exmc.c:448](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L448)。

### `exmc_sdram_init`

```c
void exmc_sdram_init(exmc_sdram_parameter_struct *exmc_sdram_init_struct);
```

**说明：** initialize EXMC SDRAM device (API_ID(0x000DU))
**参数：**
- `exmc_sdram_init_struct` \\[in\\]: configure the EXMC SDRAM parameter sdram_device:
  EXMC_SDRAM_DEVICE0,EXMC_SDRAM_DEVICE1 pipeline_read_delay: EXMC_PIPELINE_DELAY_x_CK_EXMC,x=0~2 burst_read_switch:
  ENABLE or DISABLE sdclock_config:
  EXMC_SDCLK_DISABLE,EXMC_SDCLK_PERIODS_2_CK_EXMC,EXMC_SDCLK_PERIODS_3_CK_EXMC,EXMC_SDCLK_PERIODS_4_CK_EXMC,EXMC_SDCLK_PERIODS_5_CK_EXMC
  write_protection: ENABLE or DISABLE cas_latency: EXMC_CAS_LATENCY_x_SDCLK,x=1~3 internal_bank_number:
  EXMC_SDRAM_2_INTER_BANK,EXMC_SDRAM_4_INTER_BANK data_width:
  EXMC_SDRAM_DATABUS_WIDTH_8B,EXMC_SDRAM_DATABUS_WIDTH_16B,EXMC_SDRAM_DATABUS_WIDTH_32B row_address_width:
  EXMC_SDRAM_ROW_ADDRESS_x,x=11~13 column_address_width: EXMC_SDRAM_COW_ADDRESS_x,x=8~11 timing:
  exmc_sdram_timing_parameter_struct set the time row_to_column_delay: 1~16 row_precharge_delay: 1~16
  write_recovery_delay: 1~16 auto_refresh_delay: 1~16 row_address_select_delay: 1~16 exit_selfrefresh_delay: 1~16
  load_mode_register_delay: 1~16
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:590](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L590)；[gd32h73x_75x_exmc.c:497](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L497)。

### `exmc_norsram_sdram_remap_config`

```c
void exmc_norsram_sdram_remap_config(uint32_t bank_remap);
```

**说明：** configure NOR/PSRAM and SDRAM remap (API_ID(0x000EU))
**参数：**
- `bank_remap` \\[in\\]: NOR/PSRAM and SDRAM map address only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK_REMAP_DEFAULT: default mapping
  - 取值/补充：EXMC_BANK_NORPSRAM_SDRAM_SWAP: NOR/PSRAM bank and SDRAM device 0 swapped
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:595](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L595)；[gd32h73x_75x_exmc.c:576](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L576)。

### `exmc_norsram_sdram_remap_get`

```c
uint32_t exmc_norsram_sdram_remap_get(void);
```

**说明：** get NOR/PSRAM and SDRAM remap configuration (API_ID(0x000FU))
**返回值：**
- bank remap value
**注记：**
- EXMC_BANK_REMAP_DEFAULT: default mapping
- EXMC_BANK_NORPSRAM_SDRAM_SWAP: NOR/PSRAM bank and SDRAM device 0 swapped

定义位置：[gd32h73x_75x_exmc.h:597](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L597)；[gd32h73x_75x_exmc.c:592](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L592)。

### `exmc_norsram_consecutive_clock_config`

```c
void exmc_norsram_consecutive_clock_config(uint32_t clock_mode);
```

**说明：** configure consecutive clock mode (consecutive clock is only supported in EXMC BANK0 REGION0) (API_ID(0x0010U))
**参数：**
- `clock_mode` \\[in\\]: specify when the clock is generated only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_CLOCK_SYN_MODE: the clock is generated only during synchronous access
  - 取值/补充：EXMC_CLOCK_UNCONDITIONALLY: the clock is generated unconditionally
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:599](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L599)；[gd32h73x_75x_exmc.c:610](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L610)。

### `exmc_norsram_page_size_config`

```c
void exmc_norsram_page_size_config(uint32_t exmc_norsram_region, uint32_t page_size);
```

**说明：** configure CRAM page size (API_ID(0x0011U))
**参数：**
- `exmc_norsram_region` \\[in\\]: select the region of bank0 only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK0_NORSRAM_REGIONx(x=0..3)
- `page_size` \\[in\\]: CRAM page size only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_CRAM_AUTO_SPLIT: the clock is generated only during synchronous access
  - 取值/补充：EXMC_CRAM_PAGE_SIZE_128_BYTES: page size is 128 bytes
  - 取值/补充：EXMC_CRAM_PAGE_SIZE_256_BYTES: page size is 256 bytes
  - 取值/补充：EXMC_CRAM_PAGE_SIZE_512_BYTES: page size is 512 bytes
  - 取值/补充：EXMC_CRAM_PAGE_SIZE_1024_BYTES: page size is 1024 bytes
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:601](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L601)；[gd32h73x_75x_exmc.c:634](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L634)。

### `exmc_nand_ecc_config`

```c
void exmc_nand_ecc_config(ControlStatus newvalue);
```

**说明：** enable or disable the EXMC NAND ECC function (API_ID(0x0012U))
**参数：**
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:604](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L604)；[gd32h73x_75x_exmc.c:648](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L648)。

### `exmc_ecc_get`

```c
uint32_t exmc_ecc_get(void);
```

**说明：** get the EXMC ECC value (API_ID(0x0013U))
**返回值：**
- the error correction code(ECC) value

定义位置：[gd32h73x_75x_exmc.h:606](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L606)；[gd32h73x_75x_exmc.c:665](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L665)。

### `exmc_sdram_readsample_enable`

```c
void exmc_sdram_readsample_enable(void);
```

**说明：** enable read sample function (API_ID(0x0014U))
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:609](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L609)；[gd32h73x_75x_exmc.c:676](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L676)。

### `exmc_sdram_readsample_disable`

```c
void exmc_sdram_readsample_disable(void);
```

**说明：** disable read sample function (API_ID(0x0015U))
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:611](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L611)；[gd32h73x_75x_exmc.c:687](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L687)。

### `exmc_sdram_readsample_config`

```c
void exmc_sdram_readsample_config(uint32_t delay_cell, uint32_t extra_clk);
```

**说明：** configure the delayed sample clock of read data (API_ID(0x0016U))
**参数：**
- `delay_cell` \\[in\\]: SDRAM the delayed sample clock of read data only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_SDRAM_x_DELAY_CELL(x=0..15)
- `extra_clk` \\[in\\]: sample cycle of read data only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_SDRAM_READSAMPLE_0_EXTRACK: add 0 extra CK_EXMC cycle to the read data sample clock besides the delay chain
  - 取值/补充：EXMC_SDRAM_READSAMPLE_1_EXTRACK: add 1 extra CK_EXMC cycle to the read data sample clock besides the delay chain
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:613](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L613)；[gd32h73x_75x_exmc.c:704](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L704)。

### `exmc_sdram_command_config`

```c
void exmc_sdram_command_config(exmc_sdram_command_parameter_struct *exmc_sdram_command_init_struct);
```

**说明：** configure the SDRAM memory command (API_ID(0x0017U))
**参数：**
- `exmc_sdram_command_init_struct` \\[in\\]: initialize EXMC SDRAM command mode_register_content: auto_refresh_number:
  EXMC_SDRAM_AUTO_REFLESH_x_SDCLK, x=1~15 bank_select: EXMC_SDRAM_DEVICE0_SELECT, EXMC_SDRAM_DEVICE1_SELECT command:
  EXMC_SDRAM_NORMAL_OPERATION, EXMC_SDRAM_CLOCK_ENABLE, EXMC_SDRAM_PRECHARGE_ALL, EXMC_SDRAM_AUTO_REFRESH,
  EXMC_SDRAM_LOAD_MODE_REGISTER, EXMC_SDRAM_SELF_REFRESH, EXMC_SDRAM_POWERDOWN_ENTRY
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:615](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L615)；[gd32h73x_75x_exmc.c:727](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L727)。

### `exmc_sdram_refresh_count_set`

```c
void exmc_sdram_refresh_count_set(uint32_t exmc_count);
```

**说明：** set auto-refresh interval (API_ID(0x0018U))
**参数：**
- `exmc_count` \\[in\\]: the number SDRAM clock cycles unit between two successive auto-refresh commands, 0x00000000~0x00001FFF
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:617](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L617)；[gd32h73x_75x_exmc.c:749](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L749)。

### `exmc_sdram_autorefresh_number_set`

```c
void exmc_sdram_autorefresh_number_set(uint32_t exmc_number);
```

**说明：** set the number of successive auto-refresh command (API_ID(0x0019U))
**参数：**
- `exmc_number` \\[in\\]: the number of successive Auto-refresh cycles will be send, 1~15
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:619](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L619)；[gd32h73x_75x_exmc.c:762](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L762)。

### `exmc_sdram_write_protection_config`

```c
void exmc_sdram_write_protection_config(uint32_t exmc_sdram_device, ControlStatus newvalue);
```

**说明：** configure the write protection function (API_ID(0x001AU))
**参数：**
- `exmc_sdram_device` \\[in\\]: specify the SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_SDRAM_DEVICEx(x=0,1)
- `newvalue` \\[in\\]: ENABLE or DISABLE
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:621](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L621)；[gd32h73x_75x_exmc.c:778](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L778)。

### `exmc_sdram_bankstatus_get`

```c
uint32_t exmc_sdram_bankstatus_get(uint32_t exmc_sdram_device);
```

**说明：** get the status of SDRAM device0 or device1 (API_ID(0x001BU))
**参数：**
- `exmc_sdram_device` \\[in\\]: specify the SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_SDRAM_DEVICEx(x=0,1)
**返回值：**
- the status of SDRAM device

定义位置：[gd32h73x_75x_exmc.h:623](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L623)；[gd32h73x_75x_exmc.c:795](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L795)。

### `exmc_flag_get`

```c
FlagStatus exmc_flag_get(uint32_t exmc_bank, uint32_t flag);
```

**说明：** get EXMC flag status (API_ID(0x001CU))
**参数：**
- `exmc_bank` \\[in\\]: specify the NAND bank or SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK2_NAND: the NAND bank2
  - 取值/补充：EXMC_SDRAM_DEVICE0: the SDRAM device0
  - 取值/补充：EXMC_SDRAM_DEVICE1: the SDRAM device1
- `flag` \\[in\\]: EXMC status and flag only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_NAND_FLAG_LEVEL: interrupt high-level status
  - 取值/补充：EXMC_NAND_FLAG_RISE: interrupt rising edge status
  - 取值/补充：EXMC_NAND_FLAG_FALL: interrupt falling edge status
  - 取值/补充：EXMC_NAND_FLAG_FIFOE: FIFO empty flag
  - 取值/补充：EXMC_SDRAM_FLAG_REFRESH: refresh error interrupt flag
  - 取值/补充：EXMC_SDRAM_FLAG_NREADY: not ready status
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_exmc.h:627](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L627)；[gd32h73x_75x_exmc.c:826](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L826)。

### `exmc_flag_clear`

```c
void exmc_flag_clear(uint32_t exmc_bank, uint32_t flag);
```

**说明：** clear EXMC flag status (API_ID(0x001DU))
**参数：**
- `exmc_bank` \\[in\\]: specify the NAND bank or SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK2_NAND: the NAND bank2
  - 取值/补充：EXMC_SDRAM_DEVICE0: the SDRAM device0
  - 取值/补充：EXMC_SDRAM_DEVICE1: the SDRAM device1
- `flag` \\[in\\]: EXMC status and flag only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_NAND_FLAG_LEVEL: interrupt high-level status
  - 取值/补充：EXMC_NAND_FLAG_RISE: interrupt rising edge status
  - 取值/补充：EXMC_NAND_FLAG_FALL: interrupt falling edge status
  - 取值/补充：EXMC_NAND_FLAG_FIFOE: FIFO empty flag
  - 取值/补充：EXMC_SDRAM_FLAG_REFRESH: refresh error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:629](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L629)；[gd32h73x_75x_exmc.c:865](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L865)。

### `exmc_interrupt_enable`

```c
void exmc_interrupt_enable(uint32_t exmc_bank, uint32_t interrupt);
```

**说明：** enable EXMC interrupt (API_ID(0x001EU))
**参数：**
- `exmc_bank` \\[in\\]: specify the NAND bank or SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK2_NAND: the NAND bank2
  - 取值/补充：EXMC_SDRAM_DEVICE0: the SDRAM device0
  - 取值/补充：EXMC_SDRAM_DEVICE1: the SDRAM device1
- `interrupt` \\[in\\]: specify get which interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_NAND_INT_LEVEL: high-level interrupt
  - 取值/补充：EXMC_NAND_INT_RISE: rising edge interrupt
  - 取值/补充：EXMC_NAND_INT_FALL: falling edge interrupt
  - 取值/补充：EXMC_SDRAM_INT_REFRESH: refresh error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:631](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L631)；[gd32h73x_75x_exmc.c:892](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L892)。

### `exmc_interrupt_disable`

```c
void exmc_interrupt_disable(uint32_t exmc_bank, uint32_t interrupt);
```

**说明：** disable EXMC interrupt (API_ID(0x001FU))
**参数：**
- `exmc_bank` \\[in\\]: specify the NAND bank or SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK2_NAND: the NAND bank2
  - 取值/补充：EXMC_SDRAM_DEVICE0: the SDRAM device0
  - 取值/补充：EXMC_SDRAM_DEVICE1: the SDRAM device1
- `interrupt` \\[in\\]: specify get which interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_NAND_INT_LEVEL: high-level interrupt
  - 取值/补充：EXMC_NAND_INT_RISE: rising edge interrupt
  - 取值/补充：EXMC_NAND_INT_FALL: falling edge interrupt
  - 取值/补充：EXMC_SDRAM_INT_REFRESH: refresh error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:633](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L633)；[gd32h73x_75x_exmc.c:919](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L919)。

### `exmc_interrupt_flag_get`

```c
FlagStatus exmc_interrupt_flag_get(uint32_t exmc_bank, uint32_t interrupt);
```

**说明：** get EXMC interrupt flag (API_ID(0x0020U))
**参数：**
- `exmc_bank` \\[in\\]: specify the NAND bank or SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK2_NAND: the NAND bank2
  - 取值/补充：EXMC_SDRAM_DEVICE0: the SDRAM device0
  - 取值/补充：EXMC_SDRAM_DEVICE1: the SDRAM device1
- `interrupt` \\[in\\]: EXMC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_NAND_INT_FLAG_LEVEL: high-level interrupt flag
  - 取值/补充：EXMC_NAND_INT_FLAG_RISE: rising edge interrupt flag
  - 取值/补充：EXMC_NAND_INT_FLAG_FALL: falling edge interrupt flag
  - 取值/补充：EXMC_SDRAM_INT_FLAG_REFRESH: refresh error interrupt and flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_exmc.h:635](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L635)；[gd32h73x_75x_exmc.c:946](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L946)。

### `exmc_interrupt_flag_clear`

```c
void exmc_interrupt_flag_clear(uint32_t exmc_bank, uint32_t interrupt);
```

**说明：** clear EXMC interrupt flag (API_ID(0x0021U))
**参数：**
- `exmc_bank` \\[in\\]: specify the NAND bank or SDRAM device only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_BANK2_NAND: the NAND bank2
  - 取值/补充：EXMC_SDRAM_DEVICE0: the SDRAM device0
  - 取值/补充：EXMC_SDRAM_DEVICE1: the SDRAM device1
- `interrupt` \\[in\\]: EXMC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：EXMC_NAND_INT_FLAG_LEVEL: high-level interrupt and flag
  - 取值/补充：EXMC_NAND_INT_FLAG_RISE: rising edge interrupt and flag
  - 取值/补充：EXMC_NAND_INT_FLAG_FALL: falling edge interrupt and flag
  - 取值/补充：EXMC_SDRAM_INT_FLAG_REFRESH: refresh error interrupt and flag
**返回值：**
- none

定义位置：[gd32h73x_75x_exmc.h:637](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L637)；[gd32h73x_75x_exmc.c:990](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_exmc.c#L990)。

## 宏、寄存器与常量

共 322 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `EXMC` | `EXMC_BASE` | EXMC register base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L41) |
| `EXMC_SNCTL0` | `REG32(EXMC + 0x00000000U)` | EXMC SRAM/NOR flash control register for region0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L45) |
| `EXMC_SNTCFG0` | `REG32(EXMC + 0x00000004U)` | EXMC SRAM/NOR flash timing configuration register for region0 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L46) |
| `EXMC_SNWTCFG0` | `REG32(EXMC + 0x00000104U)` | EXMC SRAM/NOR flash write timing configuration register for region0 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L47) |
| `EXMC_SNCTL1` | `REG32(EXMC + 0x00000008U)` | EXMC SRAM/NOR flash control register for region1 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L48) |
| `EXMC_SNTCFG1` | `REG32(EXMC + 0x0000000CU)` | EXMC SRAM/NOR flash timing configuration register for region1 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L49) |
| `EXMC_SNWTCFG1` | `REG32(EXMC + 0x0000010CU)` | EXMC SRAM/NOR flash write timing configuration register for region1 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L50) |
| `EXMC_SNCTL2` | `REG32(EXMC + 0x00000010U)` | EXMC SRAM/NOR flash control register for region2 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L51) |
| `EXMC_SNTCFG2` | `REG32(EXMC + 0x00000014U)` | EXMC SRAM/NOR flash timing configuration register for region2 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L52) |
| `EXMC_SNWTCFG2` | `REG32(EXMC + 0x00000114U)` | EXMC SRAM/NOR flash write timing configuration register for region2 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L53) |
| `EXMC_SNCTL3` | `REG32(EXMC + 0x00000018U)` | EXMC SRAM/NOR flash control register for region3 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L54) |
| `EXMC_SNTCFG3` | `REG32(EXMC + 0x0000001CU)` | EXMC SRAM/NOR flash timing configuration register for region3 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L55) |
| `EXMC_SNWTCFG3` | `REG32(EXMC + 0x0000011CU)` | EXMC SRAM/NOR flash write timing configuration register for region3 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L56) |
| `EXMC_NCTL` | `REG32(EXMC + 0x00000080U)` | EXMC NAND control register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L59) |
| `EXMC_NINTEN` | `REG32(EXMC + 0x00000084U)` | EXMC NAND interrupt enable register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L60) |
| `EXMC_NCTCFG` | `REG32(EXMC + 0x00000088U)` | EXMC NAND common space timing configuration register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L61) |
| `EXMC_NATCFG` | `REG32(EXMC + 0x0000008CU)` | EXMC NAND attribute space timing configuration register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L62) |
| `EXMC_NECC` | `REG32(EXMC + 0x00000094U)` | EXMC NAND ECC register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L63) |
| `EXMC_SDCTL0` | `REG32(EXMC + 0x00000140U)` | EXMC SDRAM control register for device0 | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L66) |
| `EXMC_SDTCFG0` | `REG32(EXMC + 0x00000148U)` | EXMC SDRAM timing configuration register register for device0 | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L67) |
| `EXMC_SDCTL1` | `REG32(EXMC + 0x00000144U)` | EXMC SDRAM control register for device1 | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L68) |
| `EXMC_SDTCFG1` | `REG32(EXMC + 0x0000014CU)` | EXMC SDRAM timing configuration register register for device1 | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L69) |
| `EXMC_SDCMD` | `REG32(EXMC + 0x00000150U)` | EXMC SDRAM command register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L70) |
| `EXMC_SDARI` | `REG32(EXMC + 0x00000154U)` | EXMC SDRAM auto-refresh interval register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L71) |
| `EXMC_SDSTAT` | `REG32(EXMC + 0x00000158U)` | EXMC SDRAM status register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L72) |
| `EXMC_SDRSCTL` | `REG32(EXMC + 0x00000180U)` | EXMC SDRAM read sample control register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L73) |
| `EXMC_SNCTL_NRBKEN` | `BIT(0)` | NOR region enable | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L77) |
| `EXMC_SNCTL_NRMUX` | `BIT(1)` | NOR region memory address/data multiplexing enable | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L78) |
| `EXMC_SNCTL_NRTP` | `BITS(2,3)` | NOR region memory type | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L79) |
| `EXMC_SNCTL_NRW` | `BITS(4,5)` | NOR region memory data bus width | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L80) |
| `EXMC_SNCTL_NREN` | `BIT(6)` | NOR flash access enable | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L81) |
| `EXMC_SNCTL_SBRSTEN` | `BIT(8)` | synchronous burst enable | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L82) |
| `EXMC_SNCTL_NRWTPOL` | `BIT(9)` | NWAIT signal polarity | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L83) |
| `EXMC_SNCTL_NRWTCFG` | `BIT(11)` | NWAIT signal configuration, only work in synchronous mode | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L84) |
| `EXMC_SNCTL_WEN` | `BIT(12)` | write enable | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L85) |
| `EXMC_SNCTL_NRWTEN` | `BIT(13)` | NWAIT signal enable | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L86) |
| `EXMC_SNCTL_EXMODEN` | `BIT(14)` | extended mode enable | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L87) |
| `EXMC_SNCTL_ASYNCWTEN` | `BIT(15)` | asynchronous wait enable | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L88) |
| `EXMC_SNCTL_CPS` | `BITS(16,18)` | CRAM page size | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L89) |
| `EXMC_SNCTL_SYNCWR` | `BIT(19)` | synchronous write configuration | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L90) |
| `EXMC_SNCTL_CCK` | `BIT(20)` | consecutive clock configuration | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L91) |
| `EXMC_SNCTL_BKREMAP` | `BITS(24,25)` | bank remap | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L92) |
| `EXMC_SNTCFG_ASET` | `BITS(0,3)` | asynchronous address setup time | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L95) |
| `EXMC_SNTCFG_AHLD` | `BITS(4,7)` | asynchronous address hold time | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L96) |
| `EXMC_SNTCFG_DSET` | `BITS(8,15)` | asynchronous data setup time | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L97) |
| `EXMC_SNTCFG_BUSLAT` | `BITS(16,19)` | bus latency | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L98) |
| `EXMC_SNTCFG_CKDIV` | `BITS(20,23)` | synchronous clock divide ratio | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L99) |
| `EXMC_SNTCFG_DLAT` | `BITS(24,27)` | synchronous data latency for NOR flash | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L100) |
| `EXMC_SNTCFG_ASYNCMOD` | `BITS(28,29)` | asynchronous access mode | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L101) |
| `EXMC_SNWTCFG_WASET` | `BITS(0,3)` | asynchronous address setup time | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L104) |
| `EXMC_SNWTCFG_WAHLD` | `BITS(4,7)` | asynchronous address hold time | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L105) |
| `EXMC_SNWTCFG_WDSET` | `BITS(8,15)` | asynchronous data setup time | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L106) |
| `EXMC_SNWTCFG_WBUSLAT` | `BITS(16,19)` | bus latency | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L107) |
| `EXMC_SNWTCFG_WASYNCMOD` | `BITS(28,29)` | asynchronous access mode | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L108) |
| `EXMC_NCTL_NDWTEN` | `BIT(1)` | wait function enable | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L111) |
| `EXMC_NCTL_NDBKEN` | `BIT(2)` | NAND bank enable | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L112) |
| `EXMC_NCTL_NDW` | `BITS(4,5)` | NAND bank memory data bus width | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L113) |
| `EXMC_NCTL_ECCEN` | `BIT(6)` | ECC enable | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L114) |
| `EXMC_NCTL_CTR` | `BITS(9,12)` | CLE to RE delay | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L115) |
| `EXMC_NCTL_ATR` | `BITS(13,16)` | ALE to RE delay | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L116) |
| `EXMC_NCTL_ECCSZ` | `BITS(17,19)` | ECC size | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L117) |
| `EXMC_NINTEN_INTRS` | `BIT(0)` | rising edge interrupt status bit | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L120) |
| `EXMC_NINTEN_INTHS` | `BIT(1)` | high-level interrupt status bit | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L121) |
| `EXMC_NINTEN_INTFS` | `BIT(2)` | falling edge interrupt status bit | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L122) |
| `EXMC_NINTEN_INTREN` | `BIT(3)` | rising edge detection interrupt enable bit | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L123) |
| `EXMC_NINTEN_INTHEN` | `BIT(4)` | high-level detection interrupt enable bit | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L124) |
| `EXMC_NINTEN_INTFEN` | `BIT(5)` | falling edge detection interrupt enable bit | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L125) |
| `EXMC_NINTEN_FFEPT` | `BIT(6)` | FIFO empty flag | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L126) |
| `EXMC_NCTCFG_COMSET` | `BITS(0,7)` | common memory setup time | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L129) |
| `EXMC_NCTCFG_COMWAIT` | `BITS(8,15)` | common memory wait time | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L130) |
| `EXMC_NCTCFG_COMHLD` | `BITS(16,23)` | common memory hold time | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L131) |
| `EXMC_NCTCFG_COMHIZ` | `BITS(24,31)` | common memory data bus HiZ time | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L132) |
| `EXMC_NATCFG_ATTSET` | `BITS(0,7)` | attribute memory setup time | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L135) |
| `EXMC_NATCFG_ATTWAIT` | `BITS(8,15)` | attribute memory wait time | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L136) |
| `EXMC_NATCFG_ATTHLD` | `BITS(16,23)` | attribute memory hold time | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L137) |
| `EXMC_NATCFG_ATTHIZ` | `BITS(24,31)` | attribute memory data bus HiZ time | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L138) |
| `EXMC_NECC_ECC` | `BITS(0,31)` | ECC result | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L141) |
| `EXMC_SDCTL_CAW` | `BITS(0,1)` | column address bit width | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L144) |
| `EXMC_SDCTL_RAW` | `BITS(2,3)` | row address bit width | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L145) |
| `EXMC_SDCTL_SDW` | `BITS(4,5)` | SDRAM data bus width | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L146) |
| `EXMC_SDCTL_NBK` | `BIT(6)` | number of banks | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L147) |
| `EXMC_SDCTL_CL` | `BIT(7,8)` | CAS Latency | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L148) |
| `EXMC_SDCTL_WPEN` | `BIT(9)` | write protection enable | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L149) |
| `EXMC_SDCTL_SDCLK` | `BITS(10,11)` | SDRAM clock configuration | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L150) |
| `EXMC_SDCTL_BRSTRD` | `BIT(12)` | burst read enable bit | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L151) |
| `EXMC_SDCTL_PIPED` | `BITS(13,14)` | pipeline delay | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L152) |
| `EXMC_SDCTL_SDCLK_2` | `BIT(15)` | bit 2 SDCLK | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L153) |
| `EXMC_SDTCFG_LMRD` | `BITS(0,3)` | load mode register delay | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L156) |
| `EXMC_SDTCFG_XSRD` | `BITS(4,7)` | exit self-refresh delay | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L157) |
| `EXMC_SDTCFG_RASD` | `BITS(8,11)` | row address select delay | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L158) |
| `EXMC_SDTCFG_ARFD` | `BITS(12,15)` | auto refresh delay | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L159) |
| `EXMC_SDTCFG_WRD` | `BITS(16,19)` | write recovery delay | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L160) |
| `EXMC_SDTCFG_RPD` | `BITS(20,23)` | row precharge delay | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L161) |
| `EXMC_SDTCFG_RCD` | `BITS(24,27)` | row to column delay | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L162) |
| `EXMC_SDCMD_CMD` | `BITS(0,2)` | command | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L165) |
| `EXMC_SDCMD_DS1` | `BIT(3)` | select device1 | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L166) |
| `EXMC_SDCMD_DS0` | `BIT(4)` | select device0 | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L167) |
| `EXMC_SDCMD_NARF` | `BITS(5,8)` | number of successive auto-refresh | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L168) |
| `EXMC_SDCMD_MRC` | `BITS(9,21)` | mode register content | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L169) |
| `EXMC_SDARI_REC` | `BIT(0)` | refresh error flag clear | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L172) |
| `EXMC_SDARI_ARINTV` | `BITS(1,13)` | auto-refresh interval | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L173) |
| `EXMC_SDARI_REIE` | `BIT(14)` | refresh error interrupt enable bit | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L174) |
| `EXMC_SDSDAT_REIF` | `BIT(0)` | refresh error interrupt flag | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L177) |
| `EXMC_SDSDAT_STA0` | `BITS(1,2)` | device0 status | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L178) |
| `EXMC_SDSDAT_STA1` | `BITS(3,4)` | device1 status | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L179) |
| `EXMC_SDSDAT_NRDY` | `BIT(5)` | not ready status | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L180) |
| `EXMC_SDRSCTL_RSEN` | `BIT(0)` | read sample enable bit | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L183) |
| `EXMC_SDRSCTL_SSCR` | `BIT(1)` | select sample cycle of read data | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L184) |
| `EXMC_SDRSCTL_SDSC` | `BITS(4,7)` | select the delayed sample clock of read data | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L185) |
| `EXMC_SNCTL(region)` | `REG32(EXMC + 0x08U*((uint32_t)(region)))` | EXMC SRAM/NOR flash control registers, region = 0,1,2,3 | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L275) |
| `EXMC_SNTCFG(region)` | `REG32(EXMC + 0x04U + 0x08U*((uint32_t)(region)))` | EXMC SRAM/NOR flash timing configuration registers, region = 0,1,2,3 | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L276) |
| `EXMC_SNWTCFG(region)` | `REG32(EXMC + 0x104U + 0x08U*((uint32_t)(region)))` | EXMC SRAM/NOR flash write timing configuration registers, region = 0,1,2,3 | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L277) |
| `EXMC_SDCTL(device)` | `REG32(EXMC + 0x140U + 0x4U*(((uint32_t)(device)) - 0x4U))` | EXMC SDRAM control registers,device = 0,1 | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L279) |
| `EXMC_SDTCFG(device)` | `REG32(EXMC + 0x148U + 0x4U*(((uint32_t)(device)) - 0x4U))` | EXMC SDRAM timing configuration registers,device = 0,1 | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L280) |
| `SNCTL_BKREMAP(regval)` | `(BITS(24,25) & ((uint32_t)(regval) << 24))` | — | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L283) |
| `EXMC_BANK_REMAP_DEFAULT` | `SNCTL_BKREMAP(0)` | default mapping | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L284) |
| `EXMC_BANK_NORPSRAM_SDRAM_SWAP` | `SNCTL_BKREMAP(1)` | swap NOR/PSRAM bank and SDRAM device 0 address mapping | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L285) |
| `SNCTL_CPS(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16))` | — | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L288) |
| `EXMC_CRAM_AUTO_SPLIT` | `SNCTL_CPS(0)` | automatic burst split on page boundary crossing | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L289) |
| `EXMC_CRAM_PAGE_SIZE_128_BYTES` | `SNCTL_CPS(1)` | page size is 128 bytes | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L290) |
| `EXMC_CRAM_PAGE_SIZE_256_BYTES` | `SNCTL_CPS(2)` | page size is 256 bytes | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L291) |
| `EXMC_CRAM_PAGE_SIZE_512_BYTES` | `SNCTL_CPS(3)` | page size is 512 bytes | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L292) |
| `EXMC_CRAM_PAGE_SIZE_1024_BYTES` | `SNCTL_CPS(4)` | page size is 1024 bytes | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L293) |
| `SNCTL_NRW(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4))` | — | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L296) |
| `EXMC_NOR_DATABUS_WIDTH_8B` | `SNCTL_NRW(0)` | NOR data width is 8 bits | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L297) |
| `EXMC_NOR_DATABUS_WIDTH_16B` | `SNCTL_NRW(1)` | NOR data width is 16 bits | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L298) |
| `EXMC_NOR_DATABUS_WIDTH_32B` | `SNCTL_NRW(2)` | NOR data width is 32 bits | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L299) |
| `SNCTL_NRTP(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2))` | — | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L302) |
| `EXMC_MEMORY_TYPE_SRAM` | `SNCTL_NRTP(0)` | SRAM,ROM | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L303) |
| `EXMC_MEMORY_TYPE_PSRAM` | `SNCTL_NRTP(1)` | PSRAM,CRAM | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L304) |
| `EXMC_MEMORY_TYPE_NOR` | `SNCTL_NRTP(2)` | NOR flash | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L305) |
| `SNTCFG_ASYNCMOD(regval)` | `(BITS(28,29) & ((uint32_t)(regval) << 28))` | — | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L308) |
| `EXMC_ACCESS_MODE_A` | `SNTCFG_ASYNCMOD(0)` | mode A access | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L309) |
| `EXMC_ACCESS_MODE_B` | `SNTCFG_ASYNCMOD(1)` | mode B access | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L310) |
| `EXMC_ACCESS_MODE_C` | `SNTCFG_ASYNCMOD(2)` | mode C access | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L311) |
| `EXMC_ACCESS_MODE_D` | `SNTCFG_ASYNCMOD(3)` | mode D access | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L312) |
| `SNTCFG_DLAT(regval)` | `(BITS(24,27) & ((uint32_t)(regval) << 24))` | — | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L315) |
| `EXMC_DATALAT_2_CLK` | `SNTCFG_DLAT(0)` | data latency of first burst access is 2 EXMC_CLK | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L316) |
| `EXMC_DATALAT_3_CLK` | `SNTCFG_DLAT(1)` | data latency of first burst access is 3 EXMC_CLK | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L317) |
| `EXMC_DATALAT_4_CLK` | `SNTCFG_DLAT(2)` | data latency of first burst access is 4 EXMC_CLK | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L318) |
| `EXMC_DATALAT_5_CLK` | `SNTCFG_DLAT(3)` | data latency of first burst access is 5 EXMC_CLK | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L319) |
| `EXMC_DATALAT_6_CLK` | `SNTCFG_DLAT(4)` | data latency of first burst access is 6 EXMC_CLK | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L320) |
| `EXMC_DATALAT_7_CLK` | `SNTCFG_DLAT(5)` | data latency of first burst access is 7 EXMC_CLK | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L321) |
| `EXMC_DATALAT_8_CLK` | `SNTCFG_DLAT(6)` | data latency of first burst access is 8 EXMC_CLK | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L322) |
| `EXMC_DATALAT_9_CLK` | `SNTCFG_DLAT(7)` | data latency of first burst access is 9 EXMC_CLK | \[323\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L323) |
| `EXMC_DATALAT_10_CLK` | `SNTCFG_DLAT(8)` | data latency of first burst access is 10 EXMC_CLK | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L324) |
| `EXMC_DATALAT_11_CLK` | `SNTCFG_DLAT(9)` | data latency of first burst access is 11 EXMC_CLK | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L325) |
| `EXMC_DATALAT_12_CLK` | `SNTCFG_DLAT(10)` | data latency of first burst access is 12 EXMC_CLK | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L326) |
| `EXMC_DATALAT_13_CLK` | `SNTCFG_DLAT(11)` | data latency of first burst access is 13 EXMC_CLK | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L327) |
| `EXMC_DATALAT_14_CLK` | `SNTCFG_DLAT(12)` | data latency of first burst access is 14 EXMC_CLK | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L328) |
| `EXMC_DATALAT_15_CLK` | `SNTCFG_DLAT(13)` | data latency of first burst access is 15 EXMC_CLK | \[329\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L329) |
| `EXMC_DATALAT_16_CLK` | `SNTCFG_DLAT(14)` | data latency of first burst access is 16 EXMC_CLK | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L330) |
| `EXMC_DATALAT_17_CLK` | `SNTCFG_DLAT(15)` | data latency of first burst access is 17 EXMC_CLK | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L331) |
| `SNTCFG_CKDIV(regval)` | `(BITS(20,23) & ((uint32_t)(regval) << 20))` | — | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L334) |
| `EXMC_SYN_CLOCK_RATIO_DISABLE` | `SNTCFG_CKDIV(0)` | no EXMC_CLK output | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L335) |
| `EXMC_SYN_CLOCK_RATIO_2_CLK` | `SNTCFG_CKDIV(1)` | EXMC_CLK period = 2*CK_EXMC period | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L336) |
| `EXMC_SYN_CLOCK_RATIO_3_CLK` | `SNTCFG_CKDIV(2)` | EXMC_CLK period = 3*CK_EXMC period | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L337) |
| `EXMC_SYN_CLOCK_RATIO_4_CLK` | `SNTCFG_CKDIV(3)` | EXMC_CLK period = 4*CK_EXMC period | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L338) |
| `EXMC_SYN_CLOCK_RATIO_5_CLK` | `SNTCFG_CKDIV(4)` | EXMC_CLK period = 5*CK_EXMC period | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L339) |
| `EXMC_SYN_CLOCK_RATIO_6_CLK` | `SNTCFG_CKDIV(5)` | EXMC_CLK period = 6*CK_EXMC period | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L340) |
| `EXMC_SYN_CLOCK_RATIO_7_CLK` | `SNTCFG_CKDIV(6)` | EXMC_CLK period = 7*CK_EXMC period | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L341) |
| `EXMC_SYN_CLOCK_RATIO_8_CLK` | `SNTCFG_CKDIV(7)` | EXMC_CLK period = 8*CK_EXMC period | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L342) |
| `EXMC_SYN_CLOCK_RATIO_9_CLK` | `SNTCFG_CKDIV(8)` | EXMC_CLK period = 9*CK_EXMC period | \[343\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L343) |
| `EXMC_SYN_CLOCK_RATIO_10_CLK` | `SNTCFG_CKDIV(9)` | EXMC_CLK period = 10*CK_EXMC period | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L344) |
| `EXMC_SYN_CLOCK_RATIO_11_CLK` | `SNTCFG_CKDIV(10)` | EXMC_CLK period = 11*CK_EXMC period | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L345) |
| `EXMC_SYN_CLOCK_RATIO_12_CLK` | `SNTCFG_CKDIV(11)` | EXMC_CLK period = 12*CK_EXMC period | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L346) |
| `EXMC_SYN_CLOCK_RATIO_13_CLK` | `SNTCFG_CKDIV(12)` | EXMC_CLK period = 13*CK_EXMC period | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L347) |
| `EXMC_SYN_CLOCK_RATIO_14_CLK` | `SNTCFG_CKDIV(13)` | EXMC_CLK period = 14*CK_EXMC period | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L348) |
| `EXMC_SYN_CLOCK_RATIO_15_CLK` | `SNTCFG_CKDIV(14)` | EXMC_CLK period = 15*CK_EXMC period | \[349\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L349) |
| `EXMC_SYN_CLOCK_RATIO_16_CLK` | `SNTCFG_CKDIV(15)` | EXMC_CLK period = 16*CK_EXMC period | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L350) |
| `NCTL_ECCSZ(regval)` | `(BITS(17,19) & ((uint32_t)(regval) << 17))` | — | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L353) |
| `EXMC_ECC_SIZE_256BYTES` | `NCTL_ECCSZ(0)` | ECC size is 256 bytes | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L354) |
| `EXMC_ECC_SIZE_512BYTES` | `NCTL_ECCSZ(1)` | ECC size is 512 bytes | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L355) |
| `EXMC_ECC_SIZE_1024BYTES` | `NCTL_ECCSZ(2)` | ECC size is 1024 bytes | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L356) |
| `EXMC_ECC_SIZE_2048BYTES` | `NCTL_ECCSZ(3)` | ECC size is 2048 bytes | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L357) |
| `EXMC_ECC_SIZE_4096BYTES` | `NCTL_ECCSZ(4)` | ECC size is 4096 bytes | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L358) |
| `EXMC_ECC_SIZE_8192BYTES` | `NCTL_ECCSZ(5)` | ECC size is 8192 bytes | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L359) |
| `NCTL_ATR(regval)` | `(BITS(13,16) & ((uint32_t)(regval) << 13))` | — | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L362) |
| `EXMC_ALE_RE_DELAY_1_CK_EXMC` | `NCTL_ATR(0)` | ALE to RE delay = 1*CK_EXMC | \[363\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L363) |
| `EXMC_ALE_RE_DELAY_2_CK_EXMC` | `NCTL_ATR(1)` | ALE to RE delay = 2*CK_EXMC | \[364\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L364) |
| `EXMC_ALE_RE_DELAY_3_CK_EXMC` | `NCTL_ATR(2)` | ALE to RE delay = 3*CK_EXMC | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L365) |
| `EXMC_ALE_RE_DELAY_4_CK_EXMC` | `NCTL_ATR(3)` | ALE to RE delay = 4*CK_EXMC | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L366) |
| `EXMC_ALE_RE_DELAY_5_CK_EXMC` | `NCTL_ATR(4)` | ALE to RE delay = 5*CK_EXMC | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L367) |
| `EXMC_ALE_RE_DELAY_6_CK_EXMC` | `NCTL_ATR(5)` | ALE to RE delay = 6*CK_EXMC | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L368) |
| `EXMC_ALE_RE_DELAY_7_CK_EXMC` | `NCTL_ATR(6)` | ALE to RE delay = 7*CK_EXMC | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L369) |
| `EXMC_ALE_RE_DELAY_8_CK_EXMC` | `NCTL_ATR(7)` | ALE to RE delay = 8*CK_EXMC | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L370) |
| `EXMC_ALE_RE_DELAY_9_CK_EXMC` | `NCTL_ATR(8)` | ALE to RE delay = 9*CK_EXMC | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L371) |
| `EXMC_ALE_RE_DELAY_10_CK_EXMC` | `NCTL_ATR(9)` | ALE to RE delay = 10*CK_EXMC | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L372) |
| `EXMC_ALE_RE_DELAY_11_CK_EXMC` | `NCTL_ATR(10)` | ALE to RE delay = 11*CK_EXMC | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L373) |
| `EXMC_ALE_RE_DELAY_12_CK_EXMC` | `NCTL_ATR(11)` | ALE to RE delay = 12*CK_EXMC | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L374) |
| `EXMC_ALE_RE_DELAY_13_CK_EXMC` | `NCTL_ATR(12)` | ALE to RE delay = 13*CK_EXMC | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L375) |
| `EXMC_ALE_RE_DELAY_14_CK_EXMC` | `NCTL_ATR(13)` | ALE to RE delay = 14*CK_EXMC | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L376) |
| `EXMC_ALE_RE_DELAY_15_CK_EXMC` | `NCTL_ATR(14)` | ALE to RE delay = 15*CK_EXMC | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L377) |
| `EXMC_ALE_RE_DELAY_16_CK_EXMC` | `NCTL_ATR(15)` | ALE to RE delay = 16*CK_EXMC | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L378) |
| `NCTL_CTR(regval)` | `(BITS(9,12) & ((uint32_t)(regval) << 9))` | — | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L381) |
| `EXMC_CLE_RE_DELAY_1_CK_EXMC` | `NCTL_CTR(0)` | CLE to RE delay = 1*CK_EXMC | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L382) |
| `EXMC_CLE_RE_DELAY_2_CK_EXMC` | `NCTL_CTR(1)` | CLE to RE delay = 2*CK_EXMC | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L383) |
| `EXMC_CLE_RE_DELAY_3_CK_EXMC` | `NCTL_CTR(2)` | CLE to RE delay = 3*CK_EXMC | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L384) |
| `EXMC_CLE_RE_DELAY_4_CK_EXMC` | `NCTL_CTR(3)` | CLE to RE delay = 4*CK_EXMC | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L385) |
| `EXMC_CLE_RE_DELAY_5_CK_EXMC` | `NCTL_CTR(4)` | CLE to RE delay = 5*CK_EXMC | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L386) |
| `EXMC_CLE_RE_DELAY_6_CK_EXMC` | `NCTL_CTR(5)` | CLE to RE delay = 6*CK_EXMC | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L387) |
| `EXMC_CLE_RE_DELAY_7_CK_EXMC` | `NCTL_CTR(6)` | CLE to RE delay = 7*CK_EXMC | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L388) |
| `EXMC_CLE_RE_DELAY_8_CK_EXMC` | `NCTL_CTR(7)` | CLE to RE delay = 8*CK_EXMC | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L389) |
| `EXMC_CLE_RE_DELAY_9_CK_EXMC` | `NCTL_CTR(8)` | CLE to RE delay = 9*CK_EXMC | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L390) |
| `EXMC_CLE_RE_DELAY_10_CK_EXMC` | `NCTL_CTR(9)` | CLE to RE delay = 10*CK_EXMC | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L391) |
| `EXMC_CLE_RE_DELAY_11_CK_EXMC` | `NCTL_CTR(10)` | CLE to RE delay = 11*CK_EXMC | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L392) |
| `EXMC_CLE_RE_DELAY_12_CK_EXMC` | `NCTL_CTR(11)` | CLE to RE delay = 12*CK_EXMC | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L393) |
| `EXMC_CLE_RE_DELAY_13_CK_EXMC` | `NCTL_CTR(12)` | CLE to RE delay = 13*CK_EXMC | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L394) |
| `EXMC_CLE_RE_DELAY_14_CK_EXMC` | `NCTL_CTR(13)` | CLE to RE delay = 14*CK_EXMC | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L395) |
| `EXMC_CLE_RE_DELAY_15_CK_EXMC` | `NCTL_CTR(14)` | CLE to RE delay = 15*CK_EXMC | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L396) |
| `EXMC_CLE_RE_DELAY_16_CK_EXMC` | `NCTL_CTR(15)` | CLE to RE delay = 16*CK_EXMC | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L397) |
| `NCTL_NDW(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4))` | — | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L400) |
| `EXMC_NAND_DATABUS_WIDTH_8B` | `NCTL_NDW(0)` | NAND data width is 8 bits | \[401\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L401) |
| `EXMC_NAND_DATABUS_WIDTH_16B` | `NCTL_NDW(1)` | NAND data width is 16 bits | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L402) |
| `SDCTL_PIPED(regval)` | `(BITS(13,14) & ((uint32_t)(regval) << 13))` | — | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L405) |
| `EXMC_PIPELINE_DELAY_0_CK_EXMC` | `SDCTL_PIPED(0)` | 0 CK_EXMC clock cycle delay | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L406) |
| `EXMC_PIPELINE_DELAY_1_CK_EXMC` | `SDCTL_PIPED(1)` | 1 CK_EXMC clock cycle delay | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L407) |
| `EXMC_PIPELINE_DELAY_2_CK_EXMC` | `SDCTL_PIPED(2)` | 2 CK_EXMC clock cycle delay | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L408) |
| `SDCTL_SDCLK(regval)` | `(BITS(10,11) & ((uint32_t)(regval) << 10))` | — | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L411) |
| `EXMC_SDCLK_DISABLE` | `SDCTL_SDCLK(0)` | SDCLK memory clock disabled | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L412) |
| `EXMC_SDCLK_PERIODS_2_CK_EXMC` | `SDCTL_SDCLK(2)` | SDCLK memory period = 2*CK_EXMC | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L413) |
| `EXMC_SDCLK_PERIODS_3_CK_EXMC` | `SDCTL_SDCLK(3)` | SDCLK memory period = 3*CK_EXMC | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L414) |
| `EXMC_SDCLK_PERIODS_4_CK_EXMC` | `(EXMC_SDCTL_SDCLK_2 \| SDCTL_SDCLK(2))` | SDCLK memory period = 4*CK_EXMC | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L415) |
| `EXMC_SDCLK_PERIODS_5_CK_EXMC` | `(EXMC_SDCTL_SDCLK_2 \| SDCTL_SDCLK(3))` | SDCLK memory period = 5*CK_EXMC | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L416) |
| `SDCTL_CL(regval)` | `(BITS(7,8) & ((uint32_t)(regval) << 7))` | — | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L419) |
| `EXMC_CAS_LATENCY_1_SDCLK` | `SDCTL_CL(1)` | CAS latency is 1 memory clock cycle | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L420) |
| `EXMC_CAS_LATENCY_2_SDCLK` | `SDCTL_CL(2)` | CAS latency is 2 memory clock cycle | \[421\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L421) |
| `EXMC_CAS_LATENCY_3_SDCLK` | `SDCTL_CL(3)` | CAS latency is 3 memory clock cycle | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L422) |
| `SDCTL_SDW(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4))` | — | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L425) |
| `EXMC_SDRAM_DATABUS_WIDTH_8B` | `SDCTL_SDW(0)` | SDRAM data width 8 bits | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L426) |
| `EXMC_SDRAM_DATABUS_WIDTH_16B` | `SDCTL_SDW(1)` | SDRAM data width 16 bits | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L427) |
| `EXMC_SDRAM_DATABUS_WIDTH_32B` | `SDCTL_SDW(2)` | SDRAM data width 32 bits | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L428) |
| `SDCTL_RAW(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2))` | — | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L431) |
| `EXMC_SDRAM_ROW_ADDRESS_11` | `SDCTL_RAW(0)` | row address bit width is 11 bits | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L432) |
| `EXMC_SDRAM_ROW_ADDRESS_12` | `SDCTL_RAW(1)` | row address bit width is 12 bits | \[433\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L433) |
| `EXMC_SDRAM_ROW_ADDRESS_13` | `SDCTL_RAW(2)` | row address bit width is 13 bits | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L434) |
| `SDCTL_CAW(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0))` | — | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L437) |
| `EXMC_SDRAM_COW_ADDRESS_8` | `SDCTL_CAW(0)` | column address bit width is 8 bits | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L438) |
| `EXMC_SDRAM_COW_ADDRESS_9` | `SDCTL_CAW(1)` | column address bit width is 9 bits | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L439) |
| `EXMC_SDRAM_COW_ADDRESS_10` | `SDCTL_CAW(2)` | column address bit width is 10 bits | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L440) |
| `EXMC_SDRAM_COW_ADDRESS_11` | `SDCTL_CAW(3)` | column address bit width is 11 bits | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L441) |
| `SDCMD_NARF(regval)` | `(BITS(5,8) & ((uint32_t)(regval) << 5))` | — | \[444\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L444) |
| `EXMC_SDRAM_AUTO_REFLESH_1_SDCLK` | `SDCMD_NARF(0)` | 1 auto-refresh cycle | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L445) |
| `EXMC_SDRAM_AUTO_REFLESH_2_SDCLK` | `SDCMD_NARF(1)` | 2 auto-refresh cycles | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L446) |
| `EXMC_SDRAM_AUTO_REFLESH_3_SDCLK` | `SDCMD_NARF(2)` | 3 auto-refresh cycles | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L447) |
| `EXMC_SDRAM_AUTO_REFLESH_4_SDCLK` | `SDCMD_NARF(3)` | 4 auto-refresh cycles | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L448) |
| `EXMC_SDRAM_AUTO_REFLESH_5_SDCLK` | `SDCMD_NARF(4)` | 5 auto-refresh cycles | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L449) |
| `EXMC_SDRAM_AUTO_REFLESH_6_SDCLK` | `SDCMD_NARF(5)` | 6 auto-refresh cycles | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L450) |
| `EXMC_SDRAM_AUTO_REFLESH_7_SDCLK` | `SDCMD_NARF(6)` | 7 auto-refresh cycles | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L451) |
| `EXMC_SDRAM_AUTO_REFLESH_8_SDCLK` | `SDCMD_NARF(7)` | 8 auto-refresh cycles | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L452) |
| `EXMC_SDRAM_AUTO_REFLESH_9_SDCLK` | `SDCMD_NARF(8)` | 9 auto-refresh cycles | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L453) |
| `EXMC_SDRAM_AUTO_REFLESH_10_SDCLK` | `SDCMD_NARF(9)` | 10 auto-refresh cycles | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L454) |
| `EXMC_SDRAM_AUTO_REFLESH_11_SDCLK` | `SDCMD_NARF(10)` | 11 auto-refresh cycles | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L455) |
| `EXMC_SDRAM_AUTO_REFLESH_12_SDCLK` | `SDCMD_NARF(11)` | 12 auto-refresh cycles | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L456) |
| `EXMC_SDRAM_AUTO_REFLESH_13_SDCLK` | `SDCMD_NARF(12)` | 13 auto-refresh cycles | \[457\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L457) |
| `EXMC_SDRAM_AUTO_REFLESH_14_SDCLK` | `SDCMD_NARF(13)` | 14 auto-refresh cycles | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L458) |
| `EXMC_SDRAM_AUTO_REFLESH_15_SDCLK` | `SDCMD_NARF(14)` | 15 auto-refresh cycles | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L459) |
| `SDCMD_CMD(regval)` | `(BITS(0,2) & ((uint32_t)(regval) << 0))` | — | \[462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L462) |
| `EXMC_SDRAM_NORMAL_OPERATION` | `SDCMD_CMD(0)` | normal operation command | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L463) |
| `EXMC_SDRAM_CLOCK_ENABLE` | `SDCMD_CMD(1)` | clock enable command | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L464) |
| `EXMC_SDRAM_PRECHARGE_ALL` | `SDCMD_CMD(2)` | precharge all command | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L465) |
| `EXMC_SDRAM_AUTO_REFRESH` | `SDCMD_CMD(3)` | auto-refresh command | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L466) |
| `EXMC_SDRAM_LOAD_MODE_REGISTER` | `SDCMD_CMD(4)` | load mode register command | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L467) |
| `EXMC_SDRAM_SELF_REFRESH` | `SDCMD_CMD(5)` | self-refresh command | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L468) |
| `EXMC_SDRAM_POWERDOWN_ENTRY` | `SDCMD_CMD(6)` | power-down entry command | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L469) |
| `SDRSCTL_SDSC(regval)` | `(BITS(4,7) & ((uint32_t)(regval) << 4))` | — | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L472) |
| `EXMC_SDRAM_0_DELAY_CELL` | `SDRSCTL_SDSC(0)` | select the clock after 0 delay cell | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L473) |
| `EXMC_SDRAM_1_DELAY_CELL` | `SDRSCTL_SDSC(1)` | select the clock after 1 delay cell | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L474) |
| `EXMC_SDRAM_2_DELAY_CELL` | `SDRSCTL_SDSC(2)` | select the clock after 2 delay cell | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L475) |
| `EXMC_SDRAM_3_DELAY_CELL` | `SDRSCTL_SDSC(3)` | select the clock after 3 delay cell | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L476) |
| `EXMC_SDRAM_4_DELAY_CELL` | `SDRSCTL_SDSC(4)` | select the clock after 4 delay cell | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L477) |
| `EXMC_SDRAM_5_DELAY_CELL` | `SDRSCTL_SDSC(5)` | select the clock after 5 delay cell | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L478) |
| `EXMC_SDRAM_6_DELAY_CELL` | `SDRSCTL_SDSC(6)` | select the clock after 6 delay cell | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L479) |
| `EXMC_SDRAM_7_DELAY_CELL` | `SDRSCTL_SDSC(7)` | select the clock after 7 delay cell | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L480) |
| `EXMC_SDRAM_8_DELAY_CELL` | `SDRSCTL_SDSC(8)` | select the clock after 8 delay cell | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L481) |
| `EXMC_SDRAM_9_DELAY_CELL` | `SDRSCTL_SDSC(9)` | select the clock after 9 delay cell | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L482) |
| `EXMC_SDRAM_10_DELAY_CELL` | `SDRSCTL_SDSC(10)` | select the clock after 10 delay cell | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L483) |
| `EXMC_SDRAM_11_DELAY_CELL` | `SDRSCTL_SDSC(11)` | select the clock after 11 delay cell | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L484) |
| `EXMC_SDRAM_12_DELAY_CELL` | `SDRSCTL_SDSC(12)` | select the clock after 12 delay cell | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L485) |
| `EXMC_SDRAM_13_DELAY_CELL` | `SDRSCTL_SDSC(13)` | select the clock after 13 delay cell | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L486) |
| `EXMC_SDRAM_14_DELAY_CELL` | `SDRSCTL_SDSC(14)` | select the clock after 14 delay cell | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L487) |
| `EXMC_SDRAM_15_DELAY_CELL` | `SDRSCTL_SDSC(15)` | select the clock after 15 delay cell | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L488) |
| `EXMC_BANK0_NORSRAM_REGION0` | `((uint32_t)0x00000000U)` | bank0 NOR/SRAM region0 | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L491) |
| `EXMC_BANK0_NORSRAM_REGION1` | `((uint32_t)0x00000001U)` | bank0 NOR/SRAM region1 | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L492) |
| `EXMC_BANK0_NORSRAM_REGION2` | `((uint32_t)0x00000002U)` | bank0 NOR/SRAM region2 | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L493) |
| `EXMC_BANK0_NORSRAM_REGION3` | `((uint32_t)0x00000003U)` | bank0 NOR/SRAM region3 | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L494) |
| `EXMC_CLOCK_SYN_MODE` | `((uint32_t)0x00000000U)` | EXMC_CLK is generated only during synchronous access | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L497) |
| `EXMC_CLOCK_UNCONDITIONALLY` | `EXMC_SNCTL_CCK` | EXMC_CLK is generated unconditionally | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L498) |
| `EXMC_ASYN_WRITE` | `((uint32_t)0x00000000U)` | asynchronous write mode | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L501) |
| `EXMC_SYN_WRITE` | `EXMC_SNCTL_SYNCWR` | synchronous write mode | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L502) |
| `EXMC_NWAIT_CONFIG_BEFORE` | `((uint32_t)0x00000000U)` | NWAIT signal is active one data cycle before wait state | \[505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L505) |
| `EXMC_NWAIT_CONFIG_DURING` | `EXMC_SNCTL_NRWTCFG` | NWAIT signal is active during wait state | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L506) |
| `EXMC_NWAIT_POLARITY_LOW` | `((uint32_t)0x00000000U)` | low level is active of NWAIT | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L509) |
| `EXMC_NWAIT_POLARITY_HIGH` | `EXMC_SNCTL_NRWTPOL` | high level is active of NWAIT | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L510) |
| `EXMC_BANK2_NAND` | `((uint32_t)0x00000002U)` | NAND flash bank2 | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L513) |
| `EXMC_SDRAM_DEVICE0` | `((uint32_t)0x00000004U)` | SDRAM device0 | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L516) |
| `EXMC_SDRAM_DEVICE1` | `((uint32_t)0x00000005U)` | SDRAM device1 | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L517) |
| `EXMC_SDRAM_2_INTER_BANK` | `((uint32_t)0x00000000U)` | 2 internal banks | \[520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L520) |
| `EXMC_SDRAM_4_INTER_BANK` | `EXMC_SDCTL_NBK` | 4 internal banks | \[521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L521) |
| `EXMC_SDRAM_DEVICE0_UNSELECT` | `((uint32_t)0x00000000U)` | SDRAM device0 unselect | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L524) |
| `EXMC_SDRAM_DEVICE0_SELECT` | `EXMC_SDCMD_DS0` | SDRAM device0 select | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L525) |
| `EXMC_SDRAM_DEVICE1_UNSELECT` | `((uint32_t)0x00000000U)` | SDRAM device1 unselect | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L528) |
| `EXMC_SDRAM_DEVICE1_SELECT` | `EXMC_SDCMD_DS1` | SDRAM device1 select | \[529\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L529) |
| `EXMC_SDRAM_DEVICE_NORMAL` | `((uint32_t)0x00000000U)` | normal status | \[532\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L532) |
| `EXMC_SDRAM_DEVICE_SELF_REFRESH` | `((uint32_t)0x00000001U)` | self refresh status | \[533\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L533) |
| `EXMC_SDRAM_DEVICE_POWER_DOWN` | `((uint32_t)0x00000002U)` | power down status | \[534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L534) |
| `EXMC_SDRAM_READSAMPLE_0_EXTRACK` | `((uint32_t)0x00000000U)` | add 0 extra CK_EXMC cycle to the read data sample clock besides the delay chain | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L537) |
| `EXMC_SDRAM_READSAMPLE_1_EXTRACK` | `EXMC_SDRSCTL_SSCR` | add 1 extra CK_EXMC cycle to the read data sample clock besides the delay chain | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L538) |
| `EXMC_NAND_FLAG_RISE` | `EXMC_NINTEN_INTRS` | rising edge interrupt status | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L541) |
| `EXMC_NAND_FLAG_LEVEL` | `EXMC_NINTEN_INTHS` | high-level interrupt status | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L542) |
| `EXMC_NAND_FLAG_FALL` | `EXMC_NINTEN_INTFS` | falling edge interrupt status | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L543) |
| `EXMC_NAND_FLAG_FIFOE` | `EXMC_NINTEN_FFEPT` | FIFO empty flag | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L544) |
| `EXMC_SDRAM_FLAG_REFRESH` | `EXMC_SDSDAT_REIF` | refresh error interrupt flag | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L545) |
| `EXMC_SDRAM_FLAG_NREADY` | `EXMC_SDSDAT_NRDY` | not ready status | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L546) |
| `EXMC_NAND_INT_RISE` | `EXMC_NINTEN_INTREN` | rising edge interrupt | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L549) |
| `EXMC_NAND_INT_LEVEL` | `EXMC_NINTEN_INTHEN` | high-level interrupt | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L550) |
| `EXMC_NAND_INT_FALL` | `EXMC_NINTEN_INTFEN` | falling edge interrupt | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L551) |
| `EXMC_SDRAM_INT_REFRESH` | `EXMC_SDARI_REIE` | refresh error interrupt | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L552) |
| `EXMC_NAND_INT_FLAG_RISE` | `EXMC_NINTEN_INTREN` | rising edge interrupt flag | \[555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L555) |
| `EXMC_NAND_INT_FLAG_LEVEL` | `EXMC_NINTEN_INTHEN` | high-level interrupt flag | \[556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L556) |
| `EXMC_NAND_INT_FLAG_FALL` | `EXMC_NINTEN_INTFEN` | falling edge interrupt flag | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L557) |
| `EXMC_SDRAM_INT_FLAG_REFRESH` | `EXMC_SDARI_REIE` | refresh error interrupt flag | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_exmc.h#L558) |

## 类型定义

共 7 个 typedef 声明。

### 189 行

```c
typedef struct {
    uint32_t asyn_access_mode;                                            /*!< asynchronous access mode */
    uint32_t syn_data_latency;                                            /*!< configure the data latency */
    uint32_t syn_clk_division;                                            /*!< configure the clock divide ratio */
    uint32_t bus_latency;                                                 /*!< configure the bus latency */
    uint32_t asyn_data_setuptime;                                         /*!< configure the data setup time, asynchronous access mode valid */
    uint32_t asyn_address_holdtime;                                       /*!< configure the address hold time, asynchronous access mode valid */
    uint32_t asyn_address_setuptime;                                      /*!< configure the address setup time, asynchronous access mode valid */
} exmc_norsram_timing_parameter_struct;
```

### 200 行

```c
typedef struct {
    uint32_t norsram_region;                                              /*!< select the region of EXMC NOR/PSRAM region */
    uint32_t address_data_mux;                                            /*!< specify whether the data bus and address bus are multiplexed */
    uint32_t memory_type;                                                 /*!< specify the type of external memory */
    uint32_t databus_width;                                               /*!< specify the databus width of external memory */
    uint32_t burst_mode;                                                  /*!< enable or disable the burst mode */
    uint32_t nwait_polarity;                                              /*!< specify the polarity of NWAIT signal from memory */
    uint32_t nwait_config;                                                /*!< NWAIT signal configuration */
    uint32_t memory_write;                                                /*!< enable or disable the write operation */
    uint32_t nwait_signal;                                                /*!< enable or disable the NWAIT signal while in synchronous bust mode */
    uint32_t extended_mode;                                               /*!< enable or disable the extended mode */
    uint32_t asyn_wait;                                                   /*!< enable or disable the asynchronous wait function */
    uint32_t cram_page_size;                                              /*!< specify CRAM page size */
    uint32_t write_mode;                                                  /*!< the write mode, synchronous mode or asynchronous mode */
    exmc_norsram_timing_parameter_struct
    *read_write_timing;              /*!< timing parameters for read and write if the extendedmode is not used or the timing
                                                                               parameters for read if the extendedmode is used */
    exmc_norsram_timing_parameter_struct *write_timing;                   /*!< timing parameters for write when the extendedmode is used */
} exmc_norsram_parameter_struct;
```

### 221 行

```c
typedef struct {
    uint32_t databus_hiztime;                                             /*!< configure the dadtabus HiZ time for write operation */
    uint32_t holdtime;                                                    /*!< configure the address hold time(or the data hold time for write operation) */
    uint32_t waittime;                                                    /*!< configure the minimum wait time */
    uint32_t setuptime;                                                   /*!< configure the address setup time */
} exmc_nand_timing_parameter_struct;
```

### 229 行

```c
typedef struct {
    uint32_t ecc_size;                                                    /*!< the page size for the ECC calculation */
    uint32_t atr_latency;                                                 /*!< configure the latency of ALE low to RB low */
    uint32_t ctr_latency;                                                 /*!< configure the latency of CLE low to RB low */
    uint32_t ecc_logic;                                                   /*!< enable or disable the ECC calculation logic */
    uint32_t databus_width;                                               /*!< the NAND flash databus width */
    uint32_t wait_feature;                                                /*!< enable or disable the wait feature */
    exmc_nand_timing_parameter_struct *common_space_timing;               /*!< the timing parameters for NAND flash common space */
    exmc_nand_timing_parameter_struct *attribute_space_timing;            /*!< the timing parameters for NAND flash attribute space */
} exmc_nand_parameter_struct;
```

### 241 行

```c
typedef struct {
    uint32_t row_to_column_delay;                                         /*!< configure the row to column delay */
    uint32_t row_precharge_delay;                                         /*!< configure the row precharge delay */
    uint32_t write_recovery_delay;                                        /*!< configure the write recovery delay */
    uint32_t auto_refresh_delay;                                          /*!< configure the auto refresh delay */
    uint32_t row_address_select_delay;                                    /*!< configure the row address select delay */
    uint32_t exit_selfrefresh_delay;                                      /*!< configure the exit self-refresh delay */
    uint32_t load_mode_register_delay;                                    /*!< configure the load mode register delay */
} exmc_sdram_timing_parameter_struct;
```

### 252 行

```c
typedef struct {
    uint32_t sdram_device;                                                /*!< device of SDRAM */
    uint32_t pipeline_read_delay;                                         /*!< the delay for reading data after CAS latency in CK_EXMC clock cycles */
    uint32_t burst_read_switch;                                           /*!< enable or disable the burst read */
    uint32_t sdclock_config;                                              /*!< the SDCLK memory clock for both SDRAM devices */
    uint32_t write_protection;                                            /*!< enable or disable SDRAM device write protection function */
    uint32_t cas_latency;                                                 /*!< configure the SDRAM CAS latency */
    uint32_t internal_bank_number;                                        /*!< the number of internal bank */
    uint32_t data_width;                                                  /*!< the databus width of SDRAM memory */
    uint32_t row_address_width;                                           /*!< the bit width of a row address */
    uint32_t column_address_width;                                        /*!< the bit width of a column address */
    exmc_sdram_timing_parameter_struct *timing;                           /*!< the timing parameters for write and read SDRAM */
} exmc_sdram_parameter_struct;
```

### 267 行

```c
typedef struct {
    uint32_t mode_register_content;                                       /*!< the SDRAM mode register content */
    uint32_t auto_refresh_number;                                         /*!< the number of successive auto-refresh cycles will be send when CMD = 011 */
    uint32_t bank_select;                                                 /*!< the bank which command will be sent to */
    uint32_t command;                                                     /*!< the commands that will be sent to SDRAM */
} exmc_sdram_command_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
