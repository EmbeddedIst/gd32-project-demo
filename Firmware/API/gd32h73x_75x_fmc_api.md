# GD32H73X 75X FMC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_fmc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h)。
- 实现文件：[gd32h73x_75x_fmc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c)。

## 函数 API

提取到 52 个顶层函数声明/内联函数。

### `fmc_unlock`

```c
void fmc_unlock(void);
```

**说明：** unlock FMC_CTL register (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:455](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L455)；[gd32h73x_75x_fmc.c:79](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L79)。

### `fmc_lock`

```c
void fmc_lock(void);
```

**说明：** lock FMC_CTL register (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:457](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L457)；[gd32h73x_75x_fmc.c:94](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L94)。

### `fmc_sector_erase`

```c
fmc_state_enum fmc_sector_erase(uint32_t address);
```

**说明：** FMC erase sector (API_ID(0x0003U))
**参数：**
- `address` \\[in\\]: address to erase
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:459](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L459)；[gd32h73x_75x_fmc.c:116](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L116)。

### `fmc_typical_mass_erase`

```c
fmc_state_enum fmc_typical_mass_erase(void);
```

**说明：** FMC typical mass erase (API_ID(0x0004U))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:461](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L461)；[gd32h73x_75x_fmc.c:163](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L163)。

### `fmc_protection_removed_mass_erase`

```c
fmc_state_enum fmc_protection_removed_mass_erase(void);
```

**说明：** FMC protection-removed mass erase (API_ID(0x0005U))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:463](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L463)；[gd32h73x_75x_fmc.c:201](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L201)。

### `fmc_word_program`

```c
fmc_state_enum fmc_word_program(uint32_t address, uint32_t data);
```

**说明：** FMC program a word at the corresponding address (API_ID(0x0006U))
**参数：**
- `address` \\[in\\]: address to program
- `data` \\[in\\]: word to program
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:465](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L465)；[gd32h73x_75x_fmc.c:246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L246)。

### `fmc_doubleword_program`

```c
fmc_state_enum fmc_doubleword_program(uint32_t address, uint64_t data);
```

**说明：** FMC program a double-word at the corresponding address (API_ID(0x0007U))
**参数：**
- `address` \\[in\\]: address to program
- `data` \\[in\\]: double word to program
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:467](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L467)；[gd32h73x_75x_fmc.c:296](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L296)。

### `fmc_check_programming_area_enable`

```c
fmc_state_enum fmc_check_programming_area_enable(void);
```

**说明：** enable check programming area (API_ID(0x0008U))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:469](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L469)；[gd32h73x_75x_fmc.c:352](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L352)。

### `fmc_check_programming_area_disable`

```c
fmc_state_enum fmc_check_programming_area_disable(void);
```

**说明：** disable check programming area (API_ID(0x0009U))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:471](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L471)；[gd32h73x_75x_fmc.c:381](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L381)。

### `ob_unlock`

```c
void ob_unlock(void);
```

**说明：** unlock the option byte operation (API_ID(0x000AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:475](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L475)；[gd32h73x_75x_fmc.c:400](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L400)。

### `ob_lock`

```c
void ob_lock(void);
```

**说明：** lock the option byte operation (API_ID(0x000BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:477](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L477)；[gd32h73x_75x_fmc.c:415](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L415)。

### `ob_start`

```c
fmc_state_enum ob_start(void);
```

**说明：** send option bytes modification start command (API_ID(0x000CU))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:479](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L479)；[gd32h73x_75x_fmc.c:437](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L437)。

### `ob_factory_value_config`

```c
fmc_state_enum ob_factory_value_config(void);
```

**说明：** modify option byte to factory value (API_ID(0x000DU))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:481](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L481)；[gd32h73x_75x_fmc.c:464](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L464)。

### `ob_secure_access_mode_enable`

```c
fmc_state_enum ob_secure_access_mode_enable(void);
```

**说明：** enable secure access mode (API_ID(0x000EU))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:483](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L483)；[gd32h73x_75x_fmc.c:510](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L510)。

### `ob_secure_access_mode_disable`

```c
fmc_state_enum ob_secure_access_mode_disable(void);
```

**说明：** disable secure access mode (API_ID(0x000FU))
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:485](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L485)；[gd32h73x_75x_fmc.c:544](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L544)。

### `ob_security_protection_config`

```c
fmc_state_enum ob_security_protection_config(uint8_t ob_spc);
```

**说明：** configure the option byte security protection level (API_ID(0x0010U))
**参数：**
- `ob_spc` \\[in\\]: specify security protection level only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_NSPC: no protection
  - 取值/补充：FMC_LSPC: protection level low
  - 取值/补充：FMC_HSPC: protection level high
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:487](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L487)；[gd32h73x_75x_fmc.c:582](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L582)。

### `ob_bor_threshold_config`

```c
fmc_state_enum ob_bor_threshold_config(uint32_t ob_bor_th);
```

**说明：** configure the option byte BOR threshold value (API_ID(0x0011U))
**参数：**
- `ob_bor_th` \\[in\\]: option byte BOR threshold value only one parameter can be selected which is shown as below:
  - 取值/补充：OB_BOR_TH_VALUE3: BOR threshold value 3
  - 取值/补充：OB_BOR_TH_VALUE2: BOR threshold value 2
  - 取值/补充：OB_BOR_TH_VALUE1: BOR threshold value 1
  - 取值/补充：OB_BOR_TH_OFF: no BOR function
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:489](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L489)；[gd32h73x_75x_fmc.c:630](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L630)。

### `ob_low_power_config`

```c
fmc_state_enum ob_low_power_config(uint32_t ob_fwdgt, uint32_t ob_deepsleep, uint32_t ob_stdby, uint32_t ob_fwdg_suspend_deepsleep, uint32_t ob_fwdg_suspend_standby);
```

**说明：** configure low power related option byte (API_ID(0x0012U))
**参数：**
- `ob_fwdgt` \\[in\\]: option byte watchdog value only one parameter can be selected which is shown as below:
  - 取值/补充：OB_FWDGT_SW: software free watchdog
  - 取值/补充：OB_FWDGT_HW: hardware free watchdog
- `ob_deepsleep` \\[in\\]: option byte deepsleep reset value only one parameter can be selected which is shown as below:
  - 取值/补充：OB_DEEPSLEEP_NRST: no reset when entering deepsleep mode
  - 取值/补充：OB_DEEPSLEEP_RST: generate a reset instead of entering deepsleep mode
- `ob_stdby` \\[in\\]: option byte standby reset value only one parameter can be selected which is shown as below:
  - 取值/补充：OB_STDBY_NRST: no reset when entering standby mode
  - 取值/补充：OB_STDBY_RST: generate a reset instead of entering standby mode
- `ob_fwdg_suspend_deepsleep` \\[in\\]: option byte FWDG suspend status in deep-sleep mode only one parameter can be selected which is shown as below:
  - 取值/补充：OB_DPSLP_FWDGT_SUSPEND: free watchdog is suspended in deep-sleep mode
  - 取值/补充：OB_DPSLP_FWDGT_RUN: free watchdog is running in deep-sleep mode
- `ob_fwdg_suspend_standby` \\[in\\]: option byte FWDG suspend status in standby mode only one parameter can be selected which is shown as below:
  - 取值/补充：OB_STDBY_FWDGT_SUSPEND: free watchdog is suspended in standby mode
  - 取值/补充：OB_STDBY_FWDGT_RUN: free watchdog is running in standby mode
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:491](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L491)；[gd32h73x_75x_fmc.c:683](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L683)。

### `ob_tcm_ecc_config`

```c
fmc_state_enum ob_tcm_ecc_config(uint32_t ob_itcmecc, uint32_t ob_dtcm0ecc, uint32_t ob_dtcm1ecc);
```

**说明：** configure TCM ECC option byte (API_ID(0x0013U))
**参数：**
- `ob_itcmecc` \\[in\\]: ITCM ECC function enable bit only one parameter can be selected which is shown as below:
  - 取值/补充：OB_ITCMECCEN_DISABLE: disabled ITCM ECC function
  - 取值/补充：OB_ITCMECCEN_ENABLE: enabled ITCM ECC function
- `ob_dtcm0ecc` \\[in\\]: DTCM0 ECC function enable bit only one parameter can be selected which is shown as below:
  - 取值/补充：OB_DTCM0ECCEN_DISABLE: disabled DTCM0 ECC function
  - 取值/补充：OB_DTCM0ECCEN_ENABLE: enabled DTCM0 ECC function
- `ob_dtcm1ecc` \\[in\\]: DTCM1 ECC function enable bit only one parameter can be selected which is shown as below:
  - 取值/补充：OB_DTCM1ECCEN_DISABLE: disabled DTCM1 ECC function
  - 取值/补充：OB_DTCM1ECCEN_ENABLE: enabled DTCM1 ECC function
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:494](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L494)；[gd32h73x_75x_fmc.c:734](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L734)。

### `ob_iospeed_optimize_config`

```c
fmc_state_enum ob_iospeed_optimize_config(uint32_t ob_iospeed_op);
```

**说明：** configure I/O speed optimization option byte (API_ID(0x0014U))
**参数：**
- `ob_iospeed_op` \\[in\\]: configure I/O speed optimization, high-speed at low-voltage enable bit only one parameter
  can be selected which is shown as below:
  - 取值/补充：OB_IOSPDOPEN_DISABLE: disabled I/O speed optimization
  - 取值/补充：OB_IOSPDOPEN_ENABLE: enabled I/O speed optimization
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:496](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L496)；[gd32h73x_75x_fmc.c:773](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L773)。

### `ob_tcm_shared_ram_config`

```c
fmc_state_enum ob_tcm_shared_ram_config(uint32_t itcm_shared_ram_size, uint32_t dtcm_shared_ram_size);
```

**说明：** configure option byte TCM shared RAM size (API_ID(0x0015U)) ITCM RAM + DTCM RAM size should not exceed 512KB
**参数：**
- `itcm_shared_ram_size` \\[in\\]: ITCM shared RAM size only one parameter can be selected which is shown as below:
  - 取值/补充：OB_ITCM_SHARED_RAM_0KB: ITCM shared RAM size is 0KB
  - 取值/补充：OB_ITCM_SHARED_RAM_64KB: ITCM shared RAM size is 64KB
  - 取值/补充：OB_ITCM_SHARED_RAM_128KB: ITCM shared RAM size is 128KB
  - 取值/补充：OB_ITCM_SHARED_RAM_256KB: ITCM shared RAM size is 256KB
  - 取值/补充：OB_ITCM_SHARED_RAM_512KB: ITCM shared RAM size is 512KB
- `dtcm_shared_ram_size` \\[in\\]: DTCM shared RAM size only one parameter can be selected which is shown as below:
  - 取值/补充：OB_DTCM_SHARED_RAM_0KB: DTCM shared RAM size is 0KB
  - 取值/补充：OB_DTCM_SHARED_RAM_64KB: DTCM shared RAM size is 64KB
  - 取值/补充：OB_DTCM_SHARED_RAM_128KB: DTCM shared RAM size is 128KB
  - 取值/补充：OB_DTCM_SHARED_RAM_256KB: DTCM shared RAM size is 256KB
  - 取值/补充：OB_DTCM_SHARED_RAM_512KB: DTCM shared RAM size is 512KB
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:498](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L498)；[gd32h73x_75x_fmc.c:822](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L822)。

### `ob_data_program`

```c
fmc_state_enum ob_data_program(uint16_t ob_data);
```

**说明：** modify option byte DATA (API_ID(0x0016U))
**参数：**
- `ob_data` \\[in\\]: option bytes user data
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:500](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L500)；[gd32h73x_75x_fmc.c:873](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L873)。

### `ob_boot_address_config`

```c
fmc_state_enum ob_boot_address_config(uint8_t boot_pin, uint16_t boot_address);
```

**说明：** configure boot address (API_ID(0x0017U))
**参数：**
- `boot_pin` \\[in\\]: boot pin configuration only one parameter can be selected which is shown as below:
  - 取值/补充：BOOT_PIN_0: boot pin value is 0
  - 取值/补充：BOOT_PIN_1: boot pin value is 1
- `boot_address` \\[in\\]: specify the MSB of boot address
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:502](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L502)；[gd32h73x_75x_fmc.c:913](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L913)。

### `ob_dcrp_area_config`

```c
fmc_state_enum ob_dcrp_area_config(uint32_t dcrp_eren, uint32_t dcrp_start, uint32_t dcrp_end);
```

**说明：** configure DCRP area (API_ID(0x0018U))
**参数：**
- `dcrp_eren` \\[in\\]: DCRP area erase enable bit
  - 取值/补充：OB_DCRP_AREA_ERASE_DISABLE: DCRP area erase disable
  - 取值/补充：OB_DCRP_AREA_ERASE_ENABLE: DCRP area erase enable
- `dcrp_start` \\[in\\]: DCRP area start address, contain the first 4K-byte block of the DCRP area.(0 - 0x3BF)
- `dcrp_end` \\[in\\]: DCRP area end address, contain the last 4K-byte block of the DCRP area.(0 - 0x3BF)
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:504](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L504)；[gd32h73x_75x_fmc.c:962](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L962)。

### `ob_secure_area_config`

```c
fmc_state_enum ob_secure_area_config(uint32_t scr_eren, uint32_t scr_start, uint32_t scr_end);
```

**说明：** configure secure-access area (API_ID(0x0019U))
**参数：**
- `scr_eren` \\[in\\]: secure-access area erase enable bit
  - 取值/补充：OB_SCR_AREA_ERASE_DISABLE: secure-access area erase disable
  - 取值/补充：OB_SCR_AREA_ERASE_ENABLE: secure-access area erase enable
- `scr_start` \\[in\\]: secure-access area start address, contain the first 4K-byte block of the secure-access area.(0 - 0x3BF)
- `scr_end` \\[in\\]: secure-access area end address, contain the last 4K-byte block of the secure-access area.(0 - 0x3BF)
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:506](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L506)；[gd32h73x_75x_fmc.c:1011](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1011)。

### `ob_write_protection_enable`

```c
fmc_state_enum ob_write_protection_enable(uint32_t ob_wp);
```

**说明：** enable erase/program protection (API_ID(0x001AU))
**参数：**
- `ob_wp` \\[in\\]: specify sector to be erase/program protected one or more parameters can be selected which are shown as below:
  - 取值/补充：OB_WP_0 erase/program protect sector 0 ~ sector 15
  - 取值/补充：OB_WP_1: erase/program protect sector 16 ~ sector 31
  - 取值/补充：OB_WP_2: erase/program protect sector 32 ~ sector 47
  - 取值/补充：OB_WP_3: erase/program protect sector 48 ~ sector 63
  - 取值/补充：OB_WP_4: erase/program protect sector 64 ~ sector 79
  - 取值/补充：OB_WP_5: erase/program protect sector 80 ~ sector 95
  - 取值/补充：OB_WP_6: erase/program protect sector 96 ~ sector 111
  - 取值/补充：OB_WP_7: erase/program protect sector 112 ~ sector 127
  - 取值/补充：OB_WP_8: erase/program protect sector 128 ~ sector 143
  - 取值/补充：OB_WP_9: erase/program protect sector 144 ~ sector 159
  - 取值/补充：OB_WP_10: erase/program protect sector 160 ~ sector 175
  - 取值/补充：OB_WP_11: erase/program protect sector 176 ~ sector 191
  - 取值/补充：OB_WP_12: erase/program protect sector 192 ~ sector 207
  - 取值/补充：OB_WP_13: erase/program protect sector 208 ~ sector 223
  - 取值/补充：OB_WP_14: erase/program protect sector 224 ~ sector 239
  - 取值/补充：OB_WP_15: erase/program protect sector 240 ~ sector 255
  - 取值/补充：OB_WP_16: erase/program protect sector 256 ~ sector 383
  - 取值/补充：OB_WP_17: erase/program protect sector 384 ~ sector 511
  - 取值/补充：OB_WP_18: erase/program protect sector 512 ~ sector 639
  - 取值/补充：OB_WP_19: erase/program protect sector 640 ~ sector 767
  - 取值/补充：OB_WP_20: erase/program protect sector 768 ~ sector 895
  - 取值/补充：OB_WP_21: erase/program protect sector 896 ~ sector 959
  - 取值/补充：OB_WP_ALL: all sectors
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:508](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L508)；[gd32h73x_75x_fmc.c:1080](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1080)。

### `ob_write_protection_disable`

```c
fmc_state_enum ob_write_protection_disable(uint32_t ob_wp);
```

**说明：** disable erase/program protection (API_ID(0x001BU))
**参数：**
- `ob_wp` \\[in\\]: specify sector to be erase/program protected one or more parameters can be selected which are shown as below:
  - 取值/补充：OB_WP_0 ee/program protect sector 0 ~ sector 15
  - 取值/补充：OB_WP_1: erase/program protect sector 16 ~ sector 31
  - 取值/补充：OB_WP_2: erase/program protect sector 32 ~ sector 47
  - 取值/补充：OB_WP_3: erase/program protect sector 48 ~ sector 63
  - 取值/补充：OB_WP_4: erase/program protect sector 64 ~ sector 79
  - 取值/补充：OB_WP_5: erase/program protect sector 80 ~ sector 95
  - 取值/补充：OB_WP_6: erase/program protect sector 96 ~ sector 111
  - 取值/补充：OB_WP_7: erase/program protect sector 112 ~ sector 127
  - 取值/补充：OB_WP_8: erase/program protect sector 128 ~ sector 143
  - 取值/补充：OB_WP_9: erase/program protect sector 144 ~ sector 159
  - 取值/补充：OB_WP_10: erase/program protect sector 160 ~ sector 175
  - 取值/补充：OB_WP_11: erase/program protect sector 176 ~ sector 191
  - 取值/补充：OB_WP_12: erase/program protect sector 192 ~ sector 207
  - 取值/补充：OB_WP_13: erase/program protect sector 208 ~ sector 223
  - 取值/补充：OB_WP_14: erase/program protect sector 224 ~ sector 239
  - 取值/补充：OB_WP_15: erase/program protect sector 240 ~ sector 255
  - 取值/补充：OB_WP_16: erase/program protect sector 256 ~ sector 383
  - 取值/补充：OB_WP_17: erase/program protect sector 384 ~ sector 511
  - 取值/补充：OB_WP_18: erase/program protect sector 512 ~ sector 639
  - 取值/补充：OB_WP_19: erase/program protect sector 640 ~ sector 767
  - 取值/补充：OB_WP_20: erase/program protect sector 768 ~ sector 895
  - 取值/补充：OB_WP_21: erase/program protect sector 896 ~ sector 959
  - 取值/补充：OB_WP_ALL: all sectors
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:510](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L510)；[gd32h73x_75x_fmc.c:1136](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1136)。

### `ob_secure_mode_get`

```c
FlagStatus ob_secure_mode_get(void);
```

**说明：** get the option byte secure access mode (API_ID(0x001CU))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fmc.h:512](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L512)；[gd32h73x_75x_fmc.c:1158](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1158)。

### `ob_security_protection_flag_get`

```c
FlagStatus ob_security_protection_flag_get(void);
```

**说明：** get the option byte security protection level (API_ID(0x001DU))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fmc.h:514](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L514)；[gd32h73x_75x_fmc.c:1176](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1176)。

### `ob_bor_threshold_get`

```c
uint32_t ob_bor_threshold_get(void);
```

**说明：** get the option byte BOR threshold value (API_ID(0x001EU))
**返回值：**
- the BOR threshold value:
**注记：**
- OB_BOR_TH_VALUE3: BOR threshold value 3
- OB_BOR_TH_VALUE2: BOR threshold value 2
- OB_BOR_TH_VALUE1: BOR threshold value 1
- OB_BOR_TH_OFF: no BOR function

定义位置：[gd32h73x_75x_fmc.h:516](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L516)；[gd32h73x_75x_fmc.c:1198](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1198)。

### `ob_low_power_get`

```c
void ob_low_power_get(uint32_t *fwdgt, uint32_t *deepsleep, uint32_t *standby, uint32_t *fwdg_suspend_deepsleep, uint32_t *fwdg_suspend_standby);
```

**说明：** get low power related option byte (API_ID(0x001FU))
**参数：**
- `fwdgt` \\[out\\]: watchdog option
  - 取值/补充：OB_FWDGT_HW: hardware free watchdog
  - 取值/补充：OB_FWDGT_SW: software free watchdog
- `deepsleep` \\[out\\]: deepsleep reset option
  - 取值/补充：OB_DEEPSLEEP_RST: generate a reset instead of entering deepsleep mode
  - 取值/补充：OB_DEEPSLEEP_NRST: no reset when entering deepsleep mode
- `standby` \\[out\\]: standby reset option
  - 取值/补充：OB_STDBY_RST: generate a reset instead of entering standby mode
  - 取值/补充：OB_STDBY_NRST: no reset when entering standby mode
- `fwdg_suspend_deepsleep` \\[out\\]: FWDG suspend status in deepsleep mode option
  - 取值/补充：OB_DPSLP_FWDGT_SUSPEND: free watchdog is suspended in deepsleep mode
  - 取值/补充：OB_DPSLP_FWDGT_RUN: free watchdog is running in deepsleep mode
- `fwdg_suspend_standby` \\[out\\]: FWDG suspend status in standby mode option
  - 取值/补充：OB_STDBY_FWDGT_SUSPEND: free watchdog is suspended in standby mode
  - 取值/补充：OB_STDBY_FWDGT_RUN: free watchdog is running in standby mode
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:518](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L518)；[gd32h73x_75x_fmc.c:1223](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1223)。

### `ob_tcm_ecc_get`

```c
void ob_tcm_ecc_get(uint32_t *itcmecc_option, uint32_t *dtcm0ecc_option, uint32_t *dtcm1ecc_option);
```

**说明：** get TCM ECC configuration (API_ID(0x0020U))
**参数：**
- `itcmecc_option` \\[out\\]: CPU ITCM ECC function enable option
  - 取值/补充：OB_ITCMECCEN_DISABLE: ITCM ECC function disable
  - 取值/补充：OB_ITCMECCEN_ENABLE: ITCM ECC function enable
- `dtcm0ecc_option` \\[out\\]: CPU DTCM0 ECC function enable option
  - 取值/补充：OB_DTCM0ECCEN_DISABLE: DTCM0 ECC function disable
  - 取值/补充：OB_DTCM0ECCEN_ENABLE: DTCM0 ECC function enable
- `dtcm1ecc_option` \\[out\\]: CPU DTCM1 ECC function enable option
  - 取值/补充：OB_DTCM1ECCEN_DISABLE: DTCM1 ECC function disable
  - 取值/补充：OB_DTCM1ECCEN_ENABLE: DTCM1 ECC function enable
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:520](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L520)；[gd32h73x_75x_fmc.c:1258](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1258)。

### `ob_iospeed_optimize_get`

```c
FlagStatus ob_iospeed_optimize_get(void);
```

**说明：** get IO speed optimize configuration (API_ID(0x0021U))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fmc.h:522](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L522)；[gd32h73x_75x_fmc.c:1282](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1282)。

### `ob_itcm_shared_ram_size_get`

```c
uint32_t ob_itcm_shared_ram_size_get(void);
```

**说明：** get the option byte ITCM shared RAM size (API_ID(0x0022U))
**返回值：**
- ITCM shared RAM size in KB unit

定义位置：[gd32h73x_75x_fmc.h:524](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L524)；[gd32h73x_75x_fmc.c:1300](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1300)。

### `ob_dtcm_shared_ram_size_get`

```c
uint32_t ob_dtcm_shared_ram_size_get(void);
```

**说明：** get the option byte DTCM shared RAM size (API_ID(0x0023U))
**返回值：**
- DTCM shared RAM size in KB unit

定义位置：[gd32h73x_75x_fmc.h:526](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L526)；[gd32h73x_75x_fmc.c:1341](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1341)。

### `ob_data_get`

```c
uint16_t ob_data_get(void);
```

**说明：** get user data value (API_ID(0x0024U))
**返回值：**
- option bytes user data

定义位置：[gd32h73x_75x_fmc.h:528](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L528)；[gd32h73x_75x_fmc.c:1382](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1382)。

### `ob_boot_address_get`

```c
uint32_t ob_boot_address_get(uint8_t boot_pin);
```

**说明：** get boot address (API_ID(0x0025U))
**参数：**
- `boot_pin` \\[in\\]: boot pin configuration only one parameter can be selected which is shown as below:
  - 取值/补充：BOOT_PIN_0: boot pin value is 0
  - 取值/补充：BOOT_PIN_1: boot pin value is 1
**返回值：**
- boot_address: boot address

定义位置：[gd32h73x_75x_fmc.h:530](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L530)；[gd32h73x_75x_fmc.c:1396](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1396)。

### `ob_dcrp_area_get`

```c
uint8_t ob_dcrp_area_get(uint32_t *dcrp_erase_option, uint32_t *dcrp_area_start_addr, uint32_t *dcrp_area_end_addr);
```

**说明：** get DCRP area configuration (API_ID(0x0026U))
**参数：**
- `dcrp_erase_option` \\[out\\]: DCRP area erase option
  - 取值/补充：OB_DCRP_AREA_ERASE_DISABLE: DCRP area erase disable
  - 取值/补充：OB_DCRP_AREA_ERASE_ENABLE: DCRP area erase enable
- `dcrp_area_start_addr` \\[out\\]: DCRP area start address, contain the first 4K-byte block of the DCRP area.(0 - 0x3BF)
- `dcrp_area_end_addr` \\[out\\]: DCRP area end address, contain the last 4K-byte block of the DCRP area.(0 - 0x3BF)
**返回值：**
- state of DCRP area address
**注记：**
- INVLD_AREA_ADDRESS: the area address is invalid
- VLD_AREA_ADDRESS: the area address is valid

定义位置：[gd32h73x_75x_fmc.h:532](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L532)；[gd32h73x_75x_fmc.c:1425](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1425)。

### `ob_secure_area_get`

```c
uint8_t ob_secure_area_get(uint32_t *secure_erase_option, uint32_t *scr_area_start_addr, uint32_t *scr_area_end_addr);
```

**说明：** get secure-access area configuration (API_ID(0x0027U))
**参数：**
- `secure_erase_option` \\[out\\]: secure-access area erase option
  - 取值/补充：OB_SCR_AREA_ERASE_DISABLE: secure-access area erase disable
  - 取值/补充：OB_SCR_AREA_ERASE_ENABLE: secure-access area erase enable
- `scr_area_start_addr` \\[out\\]: secure-access area start address, contain the first 4K-byte block of the secure-access area.(0 - 0x3BF)
- `scr_area_end_addr` \\[out\\]: secure-access area end address, contain the last 4K-byte block of the secure-access area.(0 - 0x3BF)
**返回值：**
- state of secure-access area address
**注记：**
- INVLD_AREA_ADDRESS: the area address is invalid
- VLD_AREA_ADDRESS: the area address is valid

定义位置：[gd32h73x_75x_fmc.h:534](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L534)；[gd32h73x_75x_fmc.c:1480](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1480)。

### `ob_write_protection_get`

```c
uint32_t ob_write_protection_get(void);
```

**说明：** get the option byte erase/program protection (API_ID(0x0028U))
**返回值：**
- the FMC erase/program protection option byte value(0 - 0x3FFFFFFF)

定义位置：[gd32h73x_75x_fmc.h:536](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L536)；[gd32h73x_75x_fmc.c:1529](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1529)。

### `fmc_no_rtdec_config`

```c
fmc_state_enum fmc_no_rtdec_config(uint32_t nodec_area_start, uint32_t nodec_area_end);
```

**说明：** configure NO-RTDEC area (API_ID(0x0029U))
**参数：**
- `nodec_area_start` \\[in\\]: no rtdec area start address, contain the last 4K-byte block that reading main flash block without decryption.
- `nodec_area_end` \\[in\\]: no rtdec area end address, contain the first 4K-byte block that reading main flash block without decryption.
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:540](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L540)；[gd32h73x_75x_fmc.c:1552](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1552)。

### `fmc_aes_iv_config`

```c
fmc_state_enum fmc_aes_iv_config(uint32_t *aes_iv);
```

**说明：** configure AES initialization vector (API_ID(0x002AU))
**参数：**
- `aes_iv` \\[in\\]: high 96 bits of AES initialization vector
**返回值：**
- state of FMC
**注记：**
- FMC_READY: the operation has been completed
- FMC_BUSY: the operation is in progress
- FMC_WPERR: erase/program protection error
- FMC_PGSERR: program sequence error
- FMC_RPERR: read protection error
- FMC_RSERR: read secure error
- FMC_ECCCOR: one bit correct error
- FMC_ECCDET: two bits detect error
- FMC_OBMERR: option byte modify error
- FMC_TOERR: timeout error

定义位置：[gd32h73x_75x_fmc.h:542](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L542)；[gd32h73x_75x_fmc.c:1598](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1598)。

### `fmc_flash_ecc_get`

```c
FlagStatus fmc_flash_ecc_get(void);
```

**说明：** get Flash ECC function enable flag (API_ID(0x002BU))
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fmc.h:544](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L544)；[gd32h73x_75x_fmc.c:1633](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1633)。

### `fmc_no_rtdec_get`

```c
void fmc_no_rtdec_get(uint32_t *nodec_area_start, uint32_t *nodec_area_end);
```

**说明：** get NO-RTDEC area (API_ID(0x002CU))
**参数：**
- `nodec_area_start` \\[out\\]: no rtdec area start address, contain the last 4K-byte block that reading main flash block without decryption.
- `nodec_area_end` \\[out\\]: no rtdec area end address, contain the first 4K-byte block that reading main flash block without decryption.
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:546](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L546)；[gd32h73x_75x_fmc.c:1645](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1645)。

### `fmc_aes_iv_get`

```c
void fmc_aes_iv_get(uint32_t *aes_iv);
```

**说明：** get AES initialization vector (API_ID(0x002DU))
**参数：**
- `aes_iv` \\[out\\]: high 96 bits of AES initialization vector
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:548](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L548)；[gd32h73x_75x_fmc.c:1668](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1668)。

### `fmc_pid_get`

```c
void fmc_pid_get(uint32_t *pid);
```

**说明：** get product ID (API_ID(0x002EU))
**参数：**
- `pid` \\[out\\]: product ID
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:550](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L550)；[gd32h73x_75x_fmc.c:1692](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1692)。

### `fmc_flag_get`

```c
FlagStatus fmc_flag_get(fmc_flag_enum flag);
```

**说明：** get FMC flag status (API_ID(0x002FU))
**参数：**
- `flag` \\[in\\]: FMC flag only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_FLAG_BUSY: flash busy flag bit
  - 取值/补充：FMC_FLAG_END: flash end of operation flag bit
  - 取值/补充：FMC_FLAG_WPERR: flash erase/program protection error flag bit
  - 取值/补充：FMC_FLAG_PGSERR: flash program sequence error flag bit
  - 取值/补充：FMC_FLAG_RPERR: flash read protection error flag bit
  - 取值/补充：FMC_FLAG_RSERR: flash read secure error flag bit
  - 取值/补充：FMC_FLAG_ECCCOR: flash one bit correct error flag bit
  - 取值/补充：FMC_FLAG_ECCDET: flash two bits detect error flag bit
  - 取值/补充：FMC_FLAG_OBMERR: flash option byte modify error flag bit
  - 取值/补充：FMC_FLAG_FECC: flash ECC function flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fmc.h:554](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L554)；[gd32h73x_75x_fmc.c:1725](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1725)。

### `fmc_flag_clear`

```c
void fmc_flag_clear(fmc_flag_enum flag);
```

**说明：** clear FMC flag status (API_ID(0x0030U))
**参数：**
- `flag` \\[in\\]: FMC flag only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_FLAG_END: flash end of operation flag bit
  - 取值/补充：FMC_FLAG_WPERR: flash erase/program protection error flag bit
  - 取值/补充：FMC_FLAG_PGSERR: flash program sequence error flag bit
  - 取值/补充：FMC_FLAG_RPERR: flash read protection error flag bit
  - 取值/补充：FMC_FLAG_RSERR: flash read secure error flag bit
  - 取值/补充：FMC_FLAG_ECCCOR: flash one bit correct error flag bit
  - 取值/补充：FMC_FLAG_ECCDET: flash two bits detect error flag bit
  - 取值/补充：FMC_FLAG_OBMERR: flash option byte modify error flag bit
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:556](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L556)；[gd32h73x_75x_fmc.c:1753](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1753)。

### `fmc_interrupt_enable`

```c
void fmc_interrupt_enable(fmc_interrupt_enum interrupt);
```

**说明：** enable FMC interrupt (API_ID(0x0031U))
**参数：**
- `interrupt` \\[in\\]: the FMC interrupt source only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_INT_END : FMC end of program interrupt
  - 取值/补充：FMC_INT_WPERR: FMC erase/program protection error interrupt
  - 取值/补充：FMC_INT_PGSERR: FMC program sequence error interrupt
  - 取值/补充：FMC_INT_RPERR: FMC read protection error interrupt
  - 取值/补充：FMC_INT_RSERR: FMC read secure error interrupt
  - 取值/补充：FMC_INT_ECCCOR: FMC one bit correct error interrupt
  - 取值/补充：FMC_INT_ECCDET: FMC two bits detect error interrupt
  - 取值/补充：FMC_INT_OBMERR: FMC option byte modify error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:558](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L558)；[gd32h73x_75x_fmc.c:1774](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1774)。

### `fmc_interrupt_disable`

```c
void fmc_interrupt_disable(fmc_interrupt_enum interrupt);
```

**说明：** disable FMC interrupt (API_ID(0x0032U))
**参数：**
- `interrupt` \\[in\\]: the FMC interrupt source only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_INT_END : FMC end of program interrupt
  - 取值/补充：FMC_INT_WPERR: FMC erase/program protection error interrupt
  - 取值/补充：FMC_INT_PGSERR: FMC program sequence error interrupt
  - 取值/补充：FMC_INT_RPERR: FMC read protection error interrupt
  - 取值/补充：FMC_INT_RSERR: FMC read secure error interrupt
  - 取值/补充：FMC_INT_ECCCOR: FMC one bit correct error interrupt
  - 取值/补充：FMC_INT_ECCDET: FMC two bits detect error interrupt
  - 取值/补充：FMC_INT_OBMERR: FMC option byte modify error interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:560](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L560)；[gd32h73x_75x_fmc.c:1794](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1794)。

### `fmc_interrupt_flag_get`

```c
FlagStatus fmc_interrupt_flag_get(fmc_interrupt_flag_enum int_flag);
```

**说明：** get FMC interrupt flag status (API_ID(0x0033U))
**参数：**
- `int_flag` \\[in\\]: FMC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_INT_FLAG_END: flash end of operation interrupt flag
  - 取值/补充：FMC_INT_FLAG_WPERR: flash erase/program protection error interrupt flag
  - 取值/补充：FMC_INT_FLAG_PGSERR: flash program sequence error interrupt flag
  - 取值/补充：FMC_INT_FLAG_RPERR: flash read protection error interrupt flag
  - 取值/补充：FMC_INT_FLAG_RSERR: flash read secure error interrupt flag
  - 取值/补充：FMC_INT_FLAG_ECCCOR: flash one bit error detected and correct interrupt flag
  - 取值/补充：FMC_INT_FLAG_ECCDET: flash two bit errors detect interrupt flag
  - 取值/补充：FMC_INT_FLAG_OBMERR: option byte modify error flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_fmc.h:562](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L562)；[gd32h73x_75x_fmc.c:1814](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1814)。

### `fmc_interrupt_flag_clear`

```c
void fmc_interrupt_flag_clear(fmc_interrupt_flag_enum int_flag);
```

**说明：** clear FMC interrupt flag status (API_ID(0x0034U))
**参数：**
- `int_flag` \\[in\\]: FMC interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：FMC_INT_FLAG_END: flash end of operation interrupt flag
  - 取值/补充：FMC_INT_FLAG_WPERR: flash erase/program protection error interrupt flag
  - 取值/补充：FMC_INT_FLAG_PGSERR: flash program sequence error interrupt flag
  - 取值/补充：FMC_INT_FLAG_RPERR: flash read protection error interrupt flag
  - 取值/补充：FMC_INT_FLAG_RSERR: flash read secure error interrupt flag
  - 取值/补充：FMC_INT_FLAG_ECCCOR: flash one bit error detected and correct interrupt flag
  - 取值/补充：FMC_INT_FLAG_ECCDET: flash two bit errors detect interrupt flag
  - 取值/补充：FMC_INT_FLAG_OBMERR: option byte modify error flag
**返回值：**
- none

定义位置：[gd32h73x_75x_fmc.h:564](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L564)；[gd32h73x_75x_fmc.c:1847](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_fmc.c#L1847)。

## 宏、寄存器与常量

共 228 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `FMC` | `FMC_BASE` | FMC register base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L41) |
| `FMC_KEY` | `REG32((FMC) + 0x00000004U)` | FMC unlock key register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L44) |
| `FMC_OBKEY` | `REG32((FMC) + 0x00000008U)` | FMC option byte unlock key register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L45) |
| `FMC_CTL` | `REG32((FMC) + 0x0000000CU)` | FMC control register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L46) |
| `FMC_STAT` | `REG32((FMC) + 0x00000010U)` | FMC status register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L47) |
| `FMC_ADDR` | `REG32((FMC) + 0x00000014U)` | FMC address register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L48) |
| `FMC_OBCTL` | `REG32((FMC) + 0x00000018U)` | FMC option byte control register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L49) |
| `FMC_OBSTAT0_EFT` | `REG32((FMC) + 0x0000001CU)` | FMC effective option byte status 0 register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L50) |
| `FMC_OBSTAT0_MDF` | `REG32((FMC) + 0x00000020U)` | FMC modified option byte status 0 register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L51) |
| `FMC_DCRPADDR_EFT` | `REG32((FMC) + 0x00000028U)` | FMC effective DCRP address register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L52) |
| `FMC_DCRPADDR_MDF` | `REG32((FMC) + 0x0000002CU)` | FMC modified DCRP address register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L53) |
| `FMC_SCRADDR_EFT` | `REG32((FMC) + 0x00000030U)` | FMC effective secure address register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L54) |
| `FMC_SCRADDR_MDF` | `REG32((FMC) + 0x00000034U)` | FMC modified secure address register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L55) |
| `FMC_WP_EFT` | `REG32((FMC) + 0x00000038U)` | FMC effective erase/program protection register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L56) |
| `FMC_WP_MDF` | `REG32((FMC) + 0x0000003CU)` | FMC modified erase/program protection register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L57) |
| `FMC_BTADDR_EFT` | `REG32((FMC) + 0x00000040U)` | FMC effective boot address register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L58) |
| `FMC_BTADDR_MDF` | `REG32((FMC) + 0x00000044U)` | FMC modified boot address register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L59) |
| `FMC_OBSTAT1_EFT` | `REG32((FMC) + 0x00000050U)` | FMC effective option byte status 1 register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L60) |
| `FMC_OBSTAT1_MDF` | `REG32((FMC) + 0x00000054U)` | FMC modified option byte status 1 register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L61) |
| `FMC_NODEC` | `REG32((FMC) + 0x00000060U)` | FMC NO-RTDEC area register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L62) |
| `FMC_ECCADDR` | `REG32((FMC) + 0x00000064U)` | FMC ECC error address register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L63) |
| `FMC_AESIV0_EFT` | `REG32((FMC) + 0x00000068U)` | FMC effective AES IV 0 register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L64) |
| `FMC_AESIV1_EFT` | `REG32((FMC) + 0x0000006CU)` | FMC effective AES IV 1 register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L65) |
| `FMC_AESIV2_EFT` | `REG32((FMC) + 0x00000070U)` | FMC effective AES IV 2 register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L66) |
| `FMC_AESIV0_MDF` | `REG32((FMC) + 0x00000074U)` | FMC modified AES IV 0 register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L67) |
| `FMC_AESIV1_MDF` | `REG32((FMC) + 0x00000078U)` | FMC modified AES IV 1 register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L68) |
| `FMC_AESIV2_MDF` | `REG32((FMC) + 0x0000007CU)` | FMC modified AES IV 2 register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L69) |
| `FMC_PID0` | `REG32((FMC) + 0x00000100U)` | FMC product ID register 0 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L70) |
| `FMC_PID1` | `REG32((FMC) + 0x00000104U)` | FMC product ID register 1 | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L71) |
| `FMC_KEY_KEY` | `BITS(0,31)` | FMC_CTL unlock key bits | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L75) |
| `FMC_OBKEY_OBKEY` | `BITS(0,31)` | option byte unlock key bits | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L78) |
| `FMC_CTL_LK` | `BIT(0)` | FMC_CTL lock bit | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L81) |
| `FMC_CTL_PG` | `BIT(1)` | main flash program command bit | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L82) |
| `FMC_CTL_SER` | `BIT(2)` | main flash sector erase command bit | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L83) |
| `FMC_CTL_MER` | `BIT(3)` | main flash mass erase command bit | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L84) |
| `FMC_CTL_PGCHEN` | `BIT(4)` | check programming area enable bit | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L85) |
| `FMC_CTL_START` | `BIT(7)` | send erase command to FMC bit | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L86) |
| `FMC_CTL_ENDIE` | `BIT(16)` | end of operation interrupt enable bit | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L87) |
| `FMC_CTL_WPERRIE` | `BIT(17)` | erase/program protection error interrupt enable bit | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L88) |
| `FMC_CTL_PGSERRIE` | `BIT(18)` | program sequence error interrupt enable bit | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L89) |
| `FMC_CTL_RPERRIE` | `BIT(23)` | read protection error interrupt enable bit | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L90) |
| `FMC_CTL_RSERRIE` | `BIT(24)` | read secure error interrupt enable bit | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L91) |
| `FMC_CTL_ECCCORIE` | `BIT(25)` | one bit correct error interrupt enable bit | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L92) |
| `FMC_CTL_ECCDETIE` | `BIT(26)` | two bits detect error interrupt enable bit | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L93) |
| `FMC_STAT_BUSY` | `BIT(0)` | flash busy flag bit | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L96) |
| `FMC_STAT_ENDF` | `BIT(16)` | end of operation flag bit | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L97) |
| `FMC_STAT_WPERR` | `BIT(17)` | erase/program protection error flag bit | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L98) |
| `FMC_STAT_PGSERR` | `BIT(18)` | program sequence error flag bit | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L99) |
| `FMC_STAT_RPERR` | `BIT(23)` | read protection error flag bit | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L100) |
| `FMC_STAT_RSERR` | `BIT(24)` | read secure error flag bit | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L101) |
| `FMC_STAT_ECCCOR` | `BIT(25)` | one bit correct error flag bit | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L102) |
| `FMC_STAT_ECCDET` | `BIT(26)` | two bits detect error flag bit | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L103) |
| `FMC_STAT_OBMERR` | `BIT(30)` | option byte modify error flag | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L104) |
| `FMC_STAT_FECCF` | `BIT(31)` | flash ECC function flag | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L105) |
| `FMC_ADDR_ADDR` | `BITS(0,31)` | address of flash to be erased | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L108) |
| `FMC_OBCTL_OBLK` | `BIT(0)` | FMC_OBCTL lock bit | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L111) |
| `FMC_OBCTL_OBSTART` | `BIT(1)` | send option bytes modification start command to FMC | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L112) |
| `FMC_OBCTL_OBMERRIE` | `BIT(30)` | option byte modify error interrupt enable bit | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L113) |
| `FMC_OBSTAT0_EFT_BOR_TH` | `BITS(2,3)` | effective option byte brownout reset threshold value | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L116) |
| `FMC_OBSTAT0_EFT_NWDG_HW` | `BIT(4)` | effective option byte watchdog value | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L117) |
| `FMC_OBSTAT0_EFT_NRST_DPSLP` | `BIT(6)` | effective option byte deepsleep reset value | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L118) |
| `FMC_OBSTAT0_EFT_NRST_STDBY` | `BIT(7)` | effective option byte standby reset value | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L119) |
| `FMC_OBSTAT0_EFT_SPC` | `BITS(8,15)` | effective option byte security protection code | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L120) |
| `FMC_OBSTAT0_EFT_FWDGSPD_DPSLP` | `BIT(17)` | effective option byte watchdog suspend status in deepsleep mode | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L121) |
| `FMC_OBSTAT0_EFT_FWDGSPD_STDBY` | `BIT(18)` | effective option byte watchdog suspend status in standby mode | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L122) |
| `FMC_OBSTAT0_EFT_SCR` | `BIT(21)` | effective option byte security access mode status bit | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L123) |
| `FMC_OBSTAT0_EFT_ITCMECCEN` | `BIT(22)` | effective option byte ITCM ECC function enable status bit | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L124) |
| `FMC_OBSTAT0_EFT_DTCM0ECCEN` | `BIT(23)` | effective option byte DTCM0 ECC function enable status bit | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L125) |
| `FMC_OBSTAT0_EFT_DTCM1ECCEN` | `BIT(24)` | effective option byte DTCM1 ECC function enable status bit | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L126) |
| `FMC_OBSTAT0_EFT_IOSPDOPEN` | `BIT(29)` | effective option byte I/O speed optimization, high-speed at low-voltage enable status bit | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L127) |
| `FMC_OBSTAT0_MDF_BOR_TH` | `BITS(2,3)` | modified option byte brownout reset threshold value | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L130) |
| `FMC_OBSTAT0_MDF_NWDG_HW` | `BIT(4)` | modified option byte watchdog value | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L131) |
| `FMC_OBSTAT0_MDF_NRST_DPSLP` | `BIT(6)` | modified option byte deepsleep reset value | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L132) |
| `FMC_OBSTAT0_MDF_NRST_STDBY` | `BIT(7)` | modified option byte standby reset value | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L133) |
| `FMC_OBSTAT0_MDF_SPC` | `BITS(8,15)` | modified option byte security protection code | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L134) |
| `FMC_OBSTAT0_MDF_FWDGSPD_DPSLP` | `BIT(17)` | modified option byte watchdog suspend status in deepsleep mode | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L135) |
| `FMC_OBSTAT0_MDF_FWDGSPD_STDBY` | `BIT(18)` | modified option byte watchdog suspend status in standby mode | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L136) |
| `FMC_OBSTAT0_MDF_SCR` | `BIT(21)` | modified option byte security access mode status bit | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L137) |
| `FMC_OBSTAT0_MDF_ITCMECCEN` | `BIT(22)` | modified option byte ITCM ECC function enable status bit | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L138) |
| `FMC_OBSTAT0_MDF_DTCM0ECCEN` | `BIT(23)` | modified option byte DTCM0 ECC function enable status bit | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L139) |
| `FMC_OBSTAT0_MDF_DTCM1ECCEN` | `BIT(24)` | modified option byte DTCM1 ECC function enable status bit | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L140) |
| `FMC_OBSTAT0_MDF_IOSPDOPEN` | `BIT(29)` | modified option byte I/O speed optimization, high-speed at low-voltage enable status bit | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L141) |
| `FMC_DCRPADDR_EFT_DCRP_AREA_START` | `BITS(0,10)` | effective option byte DCRP area start status bits | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L144) |
| `FMC_DCRPADDR_EFT_DCRP_AREA_END` | `BITS(16,26)` | effective option byte DCRP area end status bits | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L145) |
| `FMC_DCRPADDR_EFT_DCRP_EREN` | `BIT(31)` | effective option byte DCRP area erase enable bit | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L146) |
| `FMC_DCRPADDR_MDF_DCRP_AREA_START` | `BITS(0,10)` | modified option byte DCRP area start status bits | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L149) |
| `FMC_DCRPADDR_MDF_DCRP_AREA_END` | `BITS(16,26)` | modified option byte DCRP area end status bits | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L150) |
| `FMC_DCRPADDR_MDF_DCRP_EREN` | `BIT(31)` | modified option byte DCRP area erase enable bit | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L151) |
| `FMC_SCRADDR_EFT_SCR_AREA_START` | `BITS(0,10)` | effective option byte secure-access area start status bits | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L154) |
| `FMC_SCRADDR_EFT_SCR_AREA_END` | `BITS(16,26)` | effective option byte secure-access area end status bits | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L155) |
| `FMC_SCRADDR_EFT_SCR_EREN` | `BIT(31)` | effective option byte secure-access area erase enable bit | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L156) |
| `FMC_SCRADDR_MDF_SCR_AREA_START` | `BITS(0,10)` | modified option byte secure-access area start status bits | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L159) |
| `FMC_SCRADDR_MDF_SCR_AREA_END` | `BITS(16,26)` | modified option byte secure-access area end status bits | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L160) |
| `FMC_SCRADDR_MDF_SCR_EREN` | `BIT(31)` | modified option byte secure-access area erase enable bit | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L161) |
| `FMC_WP_EFT_WP` | `BITS(0,21)` | effective option byte erase/program protection status bits | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L164) |
| `FMC_WP_MDF_WP` | `BITS(0,21)` | modified option byte erase/program protection status bits | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L167) |
| `FMC_BTADDR_EFT_BOOT_ADDR0` | `BITS(0,15)` | effective option byte boot address 0 | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L170) |
| `FMC_BTADDR_EFT_BOOT_ADDR1` | `BITS(16,31)` | effective option byte boot address 1 | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L171) |
| `FMC_BTADDR_MDF_BOOT_ADDR0` | `BITS(0,15)` | modified option byte boot address 0 | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L174) |
| `FMC_BTADDR_MDF_BOOT_ADDR1` | `BITS(16,31)` | modified option byte boot address 1 | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L175) |
| `FMC_OBSTAT1_EFT_ITCM_SZ_SHRRAM` | `BITS(0,3)` | effective option byte ITCM size of shared RAM | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L178) |
| `FMC_OBSTAT1_EFT_DTCM_SZ_SHRRAM` | `BITS(4,7)` | effective option byte DTCM size of shared RAM | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L179) |
| `FMC_OBSTAT1_EFT_DATA` | `BITS(16,31)` | effective option byte user data value | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L180) |
| `FMC_OBSTAT1_MDF_ITCM_SZ_SHRRAM` | `BITS(0,3)` | modified option byte ITCM size of shared RAM | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L183) |
| `FMC_OBSTAT1_MDF_DTCM_SZ_SHRRAM` | `BITS(4,7)` | modified option byte DTCM size of shared RAM | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L184) |
| `FMC_OBSTAT1_MDF_DATA` | `BITS(16,31)` | modified option byte user data value | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L185) |
| `FMC_NODEC_NODEC_AREA_START` | `BITS(0,10)` | NO-RTDEC area start status bits | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L188) |
| `FMC_NODEC_NODEC_AREA_END` | `BITS(16,26)` | NO-RTDEC area end status bits | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L189) |
| `FMC_ECCADDR_ECCADDR` | `BITS(0,31)` | address of byte where an ECC error is detected | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L192) |
| `FMC_AESIV0_EFT_AESIV` | `BITS(0,31)` | AES initialization vector status value 0 | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L195) |
| `FMC_AESIV1_EFT_AESIV` | `BITS(0,31)` | AES initialization vector status value 1 | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L198) |
| `FMC_AESIV2_EFT_AESIV` | `BITS(0,31)` | AES initialization vector status value 2 | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L201) |
| `FMC_AESIV0_MDF_AESIV` | `BITS(0,31)` | AES initialization vector configuration value 0 | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L204) |
| `FMC_AESIV1_MDF_AESIV` | `BITS(0,31)` | AES initialization vector configuration value 1 | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L207) |
| `FMC_AESIV2_MDF_AESIV` | `BITS(0,31)` | AES initialization vector configuration value 2 | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L210) |
| `FMC_PID0_PID` | `BITS(0,31)` | product ID 0 | \[213\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L213) |
| `FMC_PID1_PID` | `BITS(0,31)` | product ID 1 | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L216) |
| `FMC_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L234) |
| `FMC_REG_VAL(offset)` | `(REG32(FMC + (((uint32_t)(offset) & 0x0000FFFFU) >> 6)))` | — | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L235) |
| `FMC_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L236) |
| `FMC_REGIDX_BIT2(regidx, bitpos, regidx2, bitpos2)` | `(((uint32_t)(regidx2) << 22) \| (uint32_t)((bitpos2) << 16) \| (((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos)))` | — | \[237\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L237) |
| `FMC_REG_VAL2(offset)` | `(REG32(FMC + ((uint32_t)(offset) >> 22)))` | — | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L239) |
| `FMC_BIT_POS2(val)` | `(((uint32_t)(val) & 0x001F0000U) >> 16)` | — | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L240) |
| `FMC_STAT_REG_OFFSET` | `((uint32_t)0x00000010U)` | STAT register offset | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L243) |
| `FMC_CTL_REG_OFFSET` | `((uint32_t)0x0000000CU)` | CTL register offset | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L244) |
| `FMC_OBCTL_REG_OFFSET` | `((uint32_t)0x00000018U)` | OBCTL register offset | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L245) |
| `UNLOCK_KEY0` | `((uint32_t)0x45670123U)` | unlock key 0 | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L290) |
| `UNLOCK_KEY1` | `((uint32_t)0xCDEF89ABU)` | unlock key 1 | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L291) |
| `OB_UNLOCK_KEY0` | `((uint32_t)0x08192A3BU)` | option byte unlock key 0 | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L294) |
| `OB_UNLOCK_KEY1` | `((uint32_t)0x4C5D6E7FU)` | option byte unlock key 1 | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L295) |
| `OBSTAT0_BOR_TH(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2U))` | — | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L298) |
| `OB_BOR_TH_OFF` | `OBSTAT0_BOR_TH(0)` | no BOR function | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L299) |
| `OB_BOR_TH_VALUE1` | `OBSTAT0_BOR_TH(1)` | BOR threshold value 1 | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L300) |
| `OB_BOR_TH_VALUE2` | `OBSTAT0_BOR_TH(2)` | BOR threshold value 2 | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L301) |
| `OB_BOR_TH_VALUE3` | `OBSTAT0_BOR_TH(3)` | BOR threshold value 3 | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L302) |
| `OBSTAT0_NWDG_HW(regval)` | `(BIT(4) & ((uint32_t)(regval) << 4U))` | — | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L305) |
| `OB_FWDGT_HW` | `OBSTAT0_NWDG_HW(0)` | hardware free watchdog | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L306) |
| `OB_FWDGT_SW` | `OBSTAT0_NWDG_HW(1)` | software free watchdog | \[307\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L307) |
| `OBSTAT0_NRST_DPSLP(regval)` | `(BIT(6) & ((uint32_t)(regval) << 6U))` | — | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L310) |
| `OB_DEEPSLEEP_RST` | `OBSTAT0_NRST_DPSLP(0)` | generate a reset instead of entering deepsleep mode | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L311) |
| `OB_DEEPSLEEP_NRST` | `OBSTAT0_NRST_DPSLP(1)` | no reset when entering deepsleep mode | \[312\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L312) |
| `OBSTAT0_NRST_STDBY(regval)` | `(BIT(7) & ((uint32_t)(regval) << 7U))` | — | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L315) |
| `OB_STDBY_RST` | `OBSTAT0_NRST_STDBY(0)` | generate a reset instead of entering standby mode | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L316) |
| `OB_STDBY_NRST` | `OBSTAT0_NRST_STDBY(1)` | no reset when entering standby mode | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L317) |
| `OBSTAT0_FWDGSPD_DPSLP(regval)` | `(BIT(17) & ((uint32_t)(regval)<< 17U))` | — | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L320) |
| `OB_DPSLP_FWDGT_SUSPEND` | `OBSTAT0_FWDGSPD_DPSLP(0)` | free watchdog is suspended in deepsleep mode | \[321\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L321) |
| `OB_DPSLP_FWDGT_RUN` | `OBSTAT0_FWDGSPD_DPSLP(1)` | free watchdog is running in deepsleep mode | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L322) |
| `OBSTAT0_FWDGSPD_STDBY(regval)` | `(BIT(18) & ((uint32_t)(regval) << 18U))` | — | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L325) |
| `OB_STDBY_FWDGT_SUSPEND` | `OBSTAT0_FWDGSPD_STDBY(0)` | free watchdog is suspended in standby mode | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L326) |
| `OB_STDBY_FWDGT_RUN` | `OBSTAT0_FWDGSPD_STDBY(1)` | free watchdog is running in standby mode | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L327) |
| `OBSTAT0_SCR(regval)` | `(BIT(21) & ((uint32_t)(regval) << 21U))` | — | \[330\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L330) |
| `OB_SECURE_MODE_DISABLE` | `OBSTAT0_SCR(0)` | secure access mode disable | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L331) |
| `OB_SECURE_MODE_ENABLE` | `OBSTAT0_SCR(1)` | secure access mode enable | \[332\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L332) |
| `OBSTAT0_ITCMECCEN(regval)` | `(BIT(22) & ((uint32_t)(regval) << 22U))` | — | \[335\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L335) |
| `OB_ITCMECCEN_DISABLE` | `OBSTAT0_ITCMECCEN(0)` | ITCM ECC function disable | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L336) |
| `OB_ITCMECCEN_ENABLE` | `OBSTAT0_ITCMECCEN(1)` | ITCM ECC function enable | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L337) |
| `OBSTAT0_DTCM0ECCEN(regval)` | `(BIT(23) & ((uint32_t)(regval) << 23U))` | — | \[340\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L340) |
| `OB_DTCM0ECCEN_DISABLE` | `OBSTAT0_DTCM0ECCEN(0)` | DTCM0 ECC function disable | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L341) |
| `OB_DTCM0ECCEN_ENABLE` | `OBSTAT0_DTCM0ECCEN(1)` | DTCM0 ECC function enable | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L342) |
| `OBSTAT0_DTCM1ECCEN(regval)` | `(BIT(24) & ((uint32_t)(regval) << 24U))` | — | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L345) |
| `OB_DTCM1ECCEN_DISABLE` | `OBSTAT0_DTCM1ECCEN(0)` | DTCM1 ECC function disable | \[346\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L346) |
| `OB_DTCM1ECCEN_ENABLE` | `OBSTAT0_DTCM1ECCEN(1)` | DTCM1 ECC function enable | \[347\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L347) |
| `OBSTAT0_IOSPDOPEN(regval)` | `(BIT(29) & ((uint32_t)(regval) << 29U))` | — | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L350) |
| `OB_IOSPDOPEN_DISABLE` | `OBSTAT0_IOSPDOPEN(0)` | I/O speed optimization, high-speed at low-voltage diable | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L351) |
| `OB_IOSPDOPEN_ENABLE` | `OBSTAT0_IOSPDOPEN(1)` | I/O speed optimization, high-speed at low-voltage enable | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L352) |
| `FMC_NSPC` | `((uint8_t)0xAAU)` | no protection | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L355) |
| `FMC_LSPC` | `((uint8_t)0xBBU)` | protection level low | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L356) |
| `FMC_HSPC` | `((uint8_t)0xCCU)` | protection level high | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L357) |
| `OB_DCRPADDR_DCRP_EREN(regval)` | `(BIT(31) & ((uint32_t)(regval) << 31U))` | — | \[360\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L360) |
| `OB_DCRP_AREA_ERASE_DISABLE` | `OB_DCRPADDR_DCRP_EREN(0)` | DCRP area erase disable | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L361) |
| `OB_DCRP_AREA_ERASE_ENABLE` | `OB_DCRPADDR_DCRP_EREN(1)` | DCRP area erase enable | \[362\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L362) |
| `OB_SCRADDR_SCR_EREN(regval)` | `(BIT(31) & ((uint32_t)(regval) << 31U))` | — | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L365) |
| `OB_SCR_AREA_ERASE_DISABLE` | `OB_SCRADDR_SCR_EREN(0)` | secure-access area erase disable | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L366) |
| `OB_SCR_AREA_ERASE_ENABLE` | `OB_SCRADDR_SCR_EREN(1)` | secure-access area erase enable | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L367) |
| `OB_WP_0` | `BIT(0)` | erase/program protection of sector 0~15 | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L370) |
| `OB_WP_1` | `BIT(1)` | erase/program protection of sector 16~31 | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L371) |
| `OB_WP_2` | `BIT(2)` | erase/program protection of sector 32~47 | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L372) |
| `OB_WP_3` | `BIT(3)` | erase/program protection of sector 48~63 | \[373\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L373) |
| `OB_WP_4` | `BIT(4)` | erase/program protection of sector 64~79 | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L374) |
| `OB_WP_5` | `BIT(5)` | erase/program protection of sector 80~95 | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L375) |
| `OB_WP_6` | `BIT(6)` | erase/program protection of sector 96~111 | \[376\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L376) |
| `OB_WP_7` | `BIT(7)` | erase/program protection of sector 112~127 | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L377) |
| `OB_WP_8` | `BIT(8)` | erase/program protection of sector 128~143 | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L378) |
| `OB_WP_9` | `BIT(9)` | erase/program protection of sector 144~159 | \[379\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L379) |
| `OB_WP_10` | `BIT(10)` | erase/program protection of sector 160~175 | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L380) |
| `OB_WP_11` | `BIT(11)` | erase/program protection of sector 176~191 | \[381\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L381) |
| `OB_WP_12` | `BIT(12)` | erase/program protection of sector 192~207 | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L382) |
| `OB_WP_13` | `BIT(13)` | erase/program protection of sector 208~223 | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L383) |
| `OB_WP_14` | `BIT(14)` | erase/program protection of sector 224~239 | \[384\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L384) |
| `OB_WP_15` | `BIT(15)` | erase/program protection of sector 240~255 | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L385) |
| `OB_WP_16` | `BIT(16)` | erase/program protection of sector 256~383 | \[386\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L386) |
| `OB_WP_17` | `BIT(17)` | erase/program protection of sector 384~511 | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L387) |
| `OB_WP_18` | `BIT(18)` | erase/program protection of sector 512~639 | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L388) |
| `OB_WP_19` | `BIT(19)` | erase/program protection of sector 640~767 | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L389) |
| `OB_WP_20` | `BIT(20)` | erase/program protection of sector 768~895 | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L390) |
| `OB_WP_21` | `BIT(21)` | erase/program protection of sector 896~1023 | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L391) |
| `OB_WP_ALL` | `BITS(0,21)` | erase/program protection of all sectors | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L392) |
| `OBSTAT1_DTCM_SZ_SHRRAM(regval)` | `(BITS(4,7) & ((uint32_t)(regval) << 4U))` | — | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L395) |
| `OB_DTCM_SHARED_RAM_0KB` | `OBSTAT1_DTCM_SZ_SHRRAM(0)` | DTCM shared RAM size is 0KB | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L396) |
| `OB_DTCM_SHARED_RAM_64KB` | `OBSTAT1_DTCM_SZ_SHRRAM(7)` | DTCM shared RAM size is 64KB | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L397) |
| `OB_DTCM_SHARED_RAM_128KB` | `OBSTAT1_DTCM_SZ_SHRRAM(8)` | DTCM shared RAM size is 128KB | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L398) |
| `OB_DTCM_SHARED_RAM_256KB` | `OBSTAT1_DTCM_SZ_SHRRAM(9)` | DTCM shared RAM size is 256KB | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L399) |
| `OB_DTCM_SHARED_RAM_512KB` | `OBSTAT1_DTCM_SZ_SHRRAM(10)` | DTCM shared RAM size is 512KB | \[400\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L400) |
| `OBSTAT1_ITCM_SZ_SHRRAM(regval)` | `(BITS(0,3) & ((uint32_t)(regval)))` | — | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L403) |
| `OB_ITCM_SHARED_RAM_0KB` | `OBSTAT1_ITCM_SZ_SHRRAM(0)` | ITCM shared RAM size is 0KB | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L404) |
| `OB_ITCM_SHARED_RAM_64KB` | `OBSTAT1_ITCM_SZ_SHRRAM(7)` | ITCM shared RAM size is 64KB | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L405) |
| `OB_ITCM_SHARED_RAM_128KB` | `OBSTAT1_ITCM_SZ_SHRRAM(8)` | ITCM shared RAM size is 128KB | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L406) |
| `OB_ITCM_SHARED_RAM_256KB` | `OBSTAT1_ITCM_SZ_SHRRAM(9)` | ITCM shared RAM size is 256KB | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L407) |
| `OB_ITCM_SHARED_RAM_512KB` | `OBSTAT1_ITCM_SZ_SHRRAM(10)` | ITCM shared RAM size is 512KB | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L408) |
| `BOOT_PIN_0` | `((uint8_t)0x00U)` | boot pin value is 0 | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L411) |
| `BOOT_PIN_1` | `((uint8_t)0x01U)` | boot pin value is 1 | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L412) |
| `MAIN_FLASH_BASE_ADDRESS` | `((uint32_t)0x08000000U)` | main flash base address | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L414) |
| `SCR_SIZE_UNIT` | `((uint32_t)0x00001000U)` | secure-access area granularity | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L415) |
| `DCRP_SIZE_UNIT` | `((uint32_t)0x00001000U)` | DCRP area granularity | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L416) |
| `FMC_TIMEOUT_COUNT` | `((uint32_t)0xFFFFFFFFU)` | count to judge of FMC timeout | \[417\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L417) |
| `INVLD_AREA_ADDRESS` | `((uint8_t)0x00U)` | the area address is invalid | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L419) |
| `VLD_AREA_ADDRESS` | `((uint8_t)0x01U)` | the area address is valid | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L420) |
| `NOT_FMC_VALID_PAGEERASE_ADDR(addr)` | `(((addr) < 0x08000000U) \|\| ((addr) > 0x083BFFFFU))` | — | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L425) |
| `NOT_FMC_VALID_PROGRAM_ADDR(addr)` | `(((addr) < 0x08000000U) \|\| ((addr) > 0x083BFFFFU))` | — | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L427) |
| `NOT_FMC_SPC_VALUE(ob_spc)` | `(((ob_spc) != FMC_NSPC) && ((ob_spc) != FMC_LSPC) && ((ob_spc) != FMC_HSPC))` | — | \[429\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L429) |
| `NOT_FMC_ITCM_SHARED_RAM_VALUE(itcm_ram_size)` | `(((itcm_ram_size) != OB_ITCM_SHARED_RAM_0KB) && ((itcm_ram_size) != OB_ITCM_SHARED_RAM_64KB) && ((itcm_ram_size) != OB_ITCM_SHARED_RAM_128KB) && ((itcm_ram_size) != OB_ITCM_SHAR...` | — | \[431\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L431) |
| `NOT_FMC_DTCM_SHARED_RAM_VALUE(dtcm_ram_size)` | `(((dtcm_ram_size) != OB_DTCM_SHARED_RAM_0KB) && ((dtcm_ram_size) != OB_DTCM_SHARED_RAM_64KB) && ((dtcm_ram_size) != OB_DTCM_SHARED_RAM_128KB) && ((dtcm_ram_size) != OB_DTCM_SHAR...` | — | \[435\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L435) |
| `NOT_FMC_DCRP_AREA_START(dcrp_start)` | `((dcrp_start) > 0x3BFU)` | — | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L439) |
| `NOT_FMC_DCRP_AREA_END(dcrp_end)` | `((dcrp_end) > 0x3BFU)` | — | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L441) |
| `NOT_FMC_SCR_AREA_START(scr_start)` | `((scr_start) > 0x3BFU)` | — | \[443\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L443) |
| `NOT_FMC_SCR_AREA_END(scr_end)` | `((scr_end) > 0x3BFU)` | — | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L445) |
| `NOT_FMC_NODEC_AREA_START(nodec_start)` | `((nodec_start) > 0x3BFU)` | — | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L447) |
| `NOT_FMC_NODEC_AREA_END(nodec_end)` | `((nodec_end) > 0x3BFU)` | — | \[449\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_fmc.h#L449) |

## 类型定义

共 4 个 typedef 声明。

### 220 行

```c
typedef enum {
    FMC_READY = 0U,                                                        /*!< the operation has been completed */
    FMC_BUSY,                                                              /*!< the operation is in progress */
    FMC_WPERR,                                                             /*!< erase/program protection error */
    FMC_PGSERR,                                                            /*!< program sequence error */
    FMC_RPERR,                                                             /*!< read protection error */
    FMC_RSERR,                                                             /*!< read secure error */
    FMC_ECCCOR,                                                            /*!< one bit correct error */
    FMC_ECCDET,                                                            /*!< two bits detect error */
    FMC_OBMERR,                                                            /*!< option byte modify error */
    FMC_TOERR                                                              /*!< timeout error */
} fmc_state_enum;
```

### 248 行

```c
typedef enum {
    /* flags in STAT register */
    FMC_FLAG_BUSY = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 0U),               /*!< flash busy flag */
    FMC_FLAG_END = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 16U),               /*!< flash end of operation flag */
    FMC_FLAG_WPERR = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 17U),             /*!< flash erase/program protection error flag */
    FMC_FLAG_PGSERR = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 18U),            /*!< flash program sequence error flag */
    FMC_FLAG_RPERR = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 23U),             /*!< flash read protection error flag */
    FMC_FLAG_RSERR = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 24U),             /*!< flash read secure error flag */
    FMC_FLAG_ECCCOR = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 25U),            /*!< flash one bit correct error flag */
    FMC_FLAG_ECCDET = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 26U),            /*!< flash two bits detect error flag */
    FMC_FLAG_OBMERR = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 30U),            /*!< option byte modify error flag */
    FMC_FLAG_FECC = FMC_REGIDX_BIT(FMC_STAT_REG_OFFSET, 31U)               /*!< flash ECC function flag */
} fmc_flag_enum;
```

### 263 行

```c
typedef enum {
    /* interrupt flags in STAT register */
    FMC_INT_FLAG_END = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 16U, FMC_STAT_REG_OFFSET, 16U),                 /*!< flash end of operation interrupt flag */
    FMC_INT_FLAG_WPERR = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 17U, FMC_STAT_REG_OFFSET, 17U),               /*!< flash erase/program protection error interrupt flag */
    FMC_INT_FLAG_PGSERR = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 18U, FMC_STAT_REG_OFFSET, 18U),              /*!< flash program sequence error interrupt flag */
    FMC_INT_FLAG_RPERR = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 23U, FMC_STAT_REG_OFFSET, 23U),               /*!< flash read protection error interrupt flag */
    FMC_INT_FLAG_RSERR = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 24U, FMC_STAT_REG_OFFSET, 24U),               /*!< flash read secure error interrupt flag */
    FMC_INT_FLAG_ECCCOR = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 25U, FMC_STAT_REG_OFFSET, 25U),              /*!< flash one bit error detected and correct interrupt flag */
    FMC_INT_FLAG_ECCDET = FMC_REGIDX_BIT2(FMC_CTL_REG_OFFSET, 26U, FMC_STAT_REG_OFFSET, 26U),              /*!< flash two bit errors detect interrupt flag */
    FMC_INT_FLAG_OBMERR = FMC_REGIDX_BIT2(FMC_OBCTL_REG_OFFSET, 30U, FMC_STAT_REG_OFFSET, 30U)             /*!< option byte modify error flag */
} fmc_interrupt_flag_enum;
```

### 276 行

```c
typedef enum {
    /* interrupt in CTL register */
    FMC_INT_END = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 16U),                 /*!< FMC end of operation interrupt */
    FMC_INT_WPERR = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 17U),               /*!< FMC erase/program protection error interrupt */
    FMC_INT_PGSERR = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 18U),              /*!< FMC program sequence error interrupt */
    FMC_INT_RPERR = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 23U),               /*!< FMC read protection error interrupt */
    FMC_INT_RSERR = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 24U),               /*!< FMC read secure error interrupt */
    FMC_INT_ECCCOR = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 25U),              /*!< FMC one bit correct error interrupt */
    FMC_INT_ECCDET = FMC_REGIDX_BIT(FMC_CTL_REG_OFFSET, 26U),              /*!< FMC two bits detect error interrupt */
    /* interrupt in OBCTL register */
    FMC_INT_OBMERR = FMC_REGIDX_BIT(FMC_OBCTL_REG_OFFSET, 30U)             /*!< FMC option byte modify error interrupt */
} fmc_interrupt_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
