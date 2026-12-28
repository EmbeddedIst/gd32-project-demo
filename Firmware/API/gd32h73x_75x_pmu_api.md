# GD32H73X 75X PMU API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_pmu.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h)。
- 实现文件：[gd32h73x_75x_pmu.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c)。

## 函数 API

提取到 34 个顶层函数声明/内联函数。

### `pmu_deinit`

```c
void pmu_deinit(void);
```

**说明：** reset PMU register (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:223](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L223)；[gd32h73x_75x_pmu.c:47](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L47)。

### `pmu_lvd_select`

```c
void pmu_lvd_select(uint32_t lvdt_n);
```

**说明：** select low voltage detector threshold (API_ID(0x0002U))
**参数：**
- `lvdt_n` \\[in\\]: voltage threshold of low voltage detector only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_LVDT_0: voltage threshold is 1.9V
  - 取值/补充：PMU_LVDT_1: voltage threshold is 2.1V
  - 取值/补充：PMU_LVDT_2: voltage threshold is 2.2V
  - 取值/补充：PMU_LVDT_3: voltage threshold is 2.4V
  - 取值/补充：PMU_LVDT_4: voltage threshold is 2.5V
  - 取值/补充：PMU_LVDT_5: voltage threshold is 2.7V
  - 取值/补充：PMU_LVDT_6: voltage threshold is 2.9V
  - 取值/补充：PMU_LVDT_7: input analog voltage on PB7 (compared with 1.2V)
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:226](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L226)；[gd32h73x_75x_pmu.c:69](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L69)。

### `pmu_lvd_enable`

```c
void pmu_lvd_enable(void);
```

**说明：** enable PMU lvd (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:228](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L228)；[gd32h73x_75x_pmu.c:86](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L86)。

### `pmu_lvd_disable`

```c
void pmu_lvd_disable(void);
```

**说明：** disable PMU lvd (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:230](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L230)；[gd32h73x_75x_pmu.c:97](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L97)。

### `pmu_vavd_select`

```c
void pmu_vavd_select(uint32_t vavdt_n);
```

**说明：** select analog voltage detector threshold (API_ID(0x0005U))
**参数：**
- `vavdt_n` \\[in\\]: voltage threshold of analog voltage detector only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_VAVDVC_0: voltage threshold of analog voltage detector is 1.7V
  - 取值/补充：PMU_VAVDVC_1: voltage threshold of analog voltage detector is 2.1V
  - 取值/补充：PMU_VAVDVC_2: voltage threshold of analog voltage detector is 2.5V
  - 取值/补充：PMU_VAVDVC_3: voltage threshold of analog voltage detector is 2.8V
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:232](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L232)；[gd32h73x_75x_pmu.c:113](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L113)。

### `pmu_vavd_enable`

```c
void pmu_vavd_enable(void);
```

**说明：** enable PMU analog voltage detector (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:234](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L234)；[gd32h73x_75x_pmu.c:130](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L130)。

### `pmu_vavd_disable`

```c
void pmu_vavd_disable(void);
```

**说明：** disable PMU analog voltage detector (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:236](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L236)；[gd32h73x_75x_pmu.c:141](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L141)。

### `pmu_vovd_enable`

```c
void pmu_vovd_enable(void);
```

**说明：** enable PMU Vcore core voltage detector (API_ID(0x0008U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:238](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L238)；[gd32h73x_75x_pmu.c:152](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L152)。

### `pmu_vovd_disable`

```c
void pmu_vovd_disable(void);
```

**说明：** disable PMU Vcore core voltage detector (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:240](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L240)；[gd32h73x_75x_pmu.c:163](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L163)。

### `pmu_ldo_output_select`

```c
void pmu_ldo_output_select(uint32_t ldo_n);
```

**说明：** control the Vcore core voltage level (API_ID(0x000AU))
**参数：**
- `ldo_n` \\[in\\]: LDO output voltage select only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_LDOVS_0: LDO output voltage 0.8V mode
  - 取值/补充：PMU_LDOVS_1: LDO output voltage 0.85V mode
  - 取值/补充：PMU_LDOVS_2: LDO output voltage 0.9V mode
  - 取值/补充：PMU_LDOVS_3: LDO output voltage 0.95V mode
  - 取值/补充：PMU_LDOVS_4: LDO output voltage 0.975V mode
  - 取值/补充：PMU_LDOVS_5: LDO output voltage 1V mode
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:242](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L242)；[gd32h73x_75x_pmu.c:181](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L181)。

### `pmu_sldo_output_select`

```c
void pmu_sldo_output_select(uint32_t sldo_n);
```

**说明：** Deep-sleep mode Vcore core voltage select (API_ID(0x000BU))
**参数：**
- `sldo` \\[in\\]: SLDOVS output voltage select only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_SLDOVS_0: SLDOVS scale 0.6V
  - 取值/补充：PMU_SLDOVS_1: SLDOVS scale 0.7V
  - 取值/补充：PMU_SLDOVS_2: SLDOVS scale 0.8V
  - 取值/补充：PMU_SLDOVS_3: SLDOVS scale 0.9V
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:244](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L244)；[gd32h73x_75x_pmu.c:208](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L208)。

### `pmu_vbat_charging_select`

```c
void pmu_vbat_charging_select(uint32_t resistor);
```

**说明：** PMU VBAT battery charging resistor selection (API_ID(0x000CU))
**参数：**
- `resistor` \\[in\\]: VBAT battery charging resistor select only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_VCRSEL_5K: 5kOhms resistor is selected for charing VBAT battery
  - 取值/补充：PMU_VCRSEL_1P5K: 1.5kOhms resistor is selected for charing VBAT battery
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:247](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L247)；[gd32h73x_75x_pmu.c:226](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L226)。

### `pmu_vbat_charging_enable`

```c
void pmu_vbat_charging_enable(void);
```

**说明：** enable VBAT battery charging (API_ID(0x000DU))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:249](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L249)；[gd32h73x_75x_pmu.c:238](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L238)。

### `pmu_vbat_charging_disable`

```c
void pmu_vbat_charging_disable(void);
```

**说明：** disable VBAT battery charging (API_ID(0x000EU))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:251](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L251)；[gd32h73x_75x_pmu.c:249](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L249)。

### `pmu_vbat_temp_moniter_enable`

```c
void pmu_vbat_temp_moniter_enable(void);
```

**说明：** enable VBAT and temperature monitoring (API_ID(0x000FU))
**返回值：**
- none
**注记：**
- note: PMU_CTL0_BKPWEN bit should be set before calling this function.

定义位置：[gd32h73x_75x_pmu.h:253](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L253)；[gd32h73x_75x_pmu.c:261](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L261)。

### `pmu_vbat_temp_moniter_disable`

```c
void pmu_vbat_temp_moniter_disable(void);
```

**说明：** disable VBAT and temperature monitoring (API_ID(0x0010U))
**返回值：**
- PMU_CTL0_BKPWEN bit should be set before calling this function.

定义位置：[gd32h73x_75x_pmu.h:255](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L255)；[gd32h73x_75x_pmu.c:272](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L272)。

### `pmu_usb_regulator_enable`

```c
void pmu_usb_regulator_enable(void);
```

**说明：** enable USB regulator (API_ID(0x0011U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:259](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L259)；[gd32h73x_75x_pmu.c:283](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L283)。

### `pmu_usb_regulator_disable`

```c
void pmu_usb_regulator_disable(void);
```

**说明：** disable USB regulator (API_ID(0x0012U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:261](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L261)；[gd32h73x_75x_pmu.c:294](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L294)。

### `pmu_usb_voltage_detector_enable`

```c
void pmu_usb_voltage_detector_enable(void);
```

**说明：** enable VDD33USB voltage level detector (API_ID(0x0013U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:263](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L263)；[gd32h73x_75x_pmu.c:305](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L305)。

### `pmu_usb_voltage_detector_disable`

```c
void pmu_usb_voltage_detector_disable(void);
```

**说明：** disable VDD33USB voltage level detector (API_ID(0x0014U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:265](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L265)；[gd32h73x_75x_pmu.c:316](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L316)。

### `pmu_smps_ldo_supply_config`

```c
ErrStatus pmu_smps_ldo_supply_config(uint32_t smpsmode);
```

**说明：** power supply configurations (API_ID(0x0015U))
**参数：**
- `smpsmode` \\[in\\]: power supply mode select only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_LDO_SUPPLY: Vcore domains are suppplied from the LDO
  - 取值/补充：PMU_DIRECT_SMPS_SUPPLY: Vcore domains are suppplied from the SMPS only
  - 取值/补充：PMU_BYPASS: the SMPS disabled and the LDO Bypass. The Vcore domains are supplied from an external source
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_pmu.h:268](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L268)；[gd32h73x_75x_pmu.c:333](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L333)。

### `pmu_to_sleepmode`

```c
void pmu_to_sleepmode(uint8_t sleepmodecmd);
```

**说明：** enter sleep mode (API_ID(0x0016U))
**参数：**
- `sleepmodecmd` \\[in\\]: sleep mode command only one parameter can be selected which is shown as below:
  - 取值/补充：WFI_CMD: use WFI command
  - 取值/补充：WFE_CMD: use WFE command
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:272](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L272)；[gd32h73x_75x_pmu.c:370](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L370)。

### `pmu_to_deepsleepmode`

```c
void pmu_to_deepsleepmode(uint8_t deepsleepmodecmd);
```

**说明：** enter deepsleep mode (API_ID(0x0017U))
**参数：**
- `deepsleepmodecmd` \\[in\\]: deepsleep mode command only one parameter can be selected which is shown as below:
  - 取值/补充：WFI_CMD: use WFI command
  - 取值/补充：WFE_CMD: use WFE command
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:274](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L274)；[gd32h73x_75x_pmu.c:401](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L401)。

### `pmu_to_standbymode`

```c
void pmu_to_standbymode(void);
```

**说明：** enter standby mode (API_ID(0x0018U))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:276](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L276)；[gd32h73x_75x_pmu.c:434](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L434)。

### `pmu_wakeup_pin_enable`

```c
void pmu_wakeup_pin_enable(uint32_t wakeup_pin);
```

**说明：** enable PMU wakeup pin (API_ID(0x0019U))
**参数：**
- `wakeup_pin` \\[in\\]: wakeup pin select one or more parameters can be selected which is shown as below:
  - 取值/补充：PMU_WAKEUP_PIN0: WKUP Pin 0
  - 取值/补充：PMU_WAKEUP_PIN1: WKUP Pin 1
  - 取值/补充：PMU_WAKEUP_PIN3: WKUP Pin 3
  - 取值/补充：PMU_WAKEUP_PIN5: WKUP Pin 5
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:278](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L278)；[gd32h73x_75x_pmu.c:469](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L469)。

### `pmu_wakeup_pin_disable`

```c
void pmu_wakeup_pin_disable(uint32_t wakeup_pin);
```

**说明：** disable PMU wakeup pin (API_ID(0x001AU))
**参数：**
- `wakeup_pin` \\[in\\]: wakeup pin select one or more parameters can be selected which is shown as below:
  - 取值/补充：PMU_WAKEUP_PIN0: WKUP Pin 0
  - 取值/补充：PMU_WAKEUP_PIN1: WKUP Pin 1
  - 取值/补充：PMU_WAKEUP_PIN3: WKUP Pin 3
  - 取值/补充：PMU_WAKEUP_PIN5: WKUP Pin 5
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:280](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L280)；[gd32h73x_75x_pmu.c:485](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L485)。

### `pmu_backup_write_enable`

```c
void pmu_backup_write_enable(void);
```

**说明：** enable backup domain write (API_ID(0x001BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:284](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L284)；[gd32h73x_75x_pmu.c:496](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L496)。

### `pmu_backup_write_disable`

```c
void pmu_backup_write_disable(void);
```

**说明：** disable backup domain write (API_ID(0x001CU))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:286](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L286)；[gd32h73x_75x_pmu.c:507](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L507)。

### `pmu_backup_voltage_stabilizer_enable`

```c
ErrStatus pmu_backup_voltage_stabilizer_enable(void);
```

**说明：** enable backup voltage stabilizer (API_ID(0x001DU))
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function includes timeout exit scenarios.
- Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_pmu.h:288](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L288)；[gd32h73x_75x_pmu.c:520](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L520)。

### `pmu_backup_voltage_stabilizer_disable`

```c
void pmu_backup_voltage_stabilizer_disable(void);
```

**说明：** disable backup voltage stabilizer (API_ID(0x001EU))
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:290](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L290)；[gd32h73x_75x_pmu.c:541](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L541)。

### `pmu_enter_deepsleep_wait_time_config`

```c
void pmu_enter_deepsleep_wait_time_config(uint32_t wait_time);
```

**说明：** configure IRC counter before enter Deep-sleep mode (API_ID(0x001FU))
**参数：**
- `wait_time` \\[in\\]: 0x0~0x1F, IRC counter before enter Deep-sleep mode
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:293](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L293)；[gd32h73x_75x_pmu.c:552](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L552)。

### `pmu_exit_deepsleep_wait_time_config`

```c
void pmu_exit_deepsleep_wait_time_config(uint32_t wait_time);
```

**说明：** configure IRC counter before exit Deep-sleep mode (API_ID(0x0020U))
**参数：**
- `wait_time` \\[in\\]: 0x0~0xFFF, IRC counter before exit Deep-sleep mode
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:295](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L295)；[gd32h73x_75x_pmu.c:574](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L574)。

### `pmu_flag_get`

```c
FlagStatus pmu_flag_get(uint32_t flag);
```

**说明：** get flag state (API_ID(0x0021U))
**参数：**
- `flag` \\[in\\]: flag bit to get only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_FLAG_WAKEUP: wakeup flag
  - 取值/补充：PMU_FLAG_STANDBY: standby flag
  - 取值/补充：PMU_FLAG_LVDF: low voltage detector status flag
  - 取值/补充：PMU_FLAG_VAVDF: VDDA analog voltage detector voltage output on VDDA flag
  - 取值/补充：PMU_FLAG_VOVDF: peripheral voltage on VDDA detector flag
  - 取值/补充：PMU_FLAG_VBATLF: VBAT level monitoring versus low threshold
  - 取值/补充：PMU_FLAG_VBATHF: VBAT level monitoring versus high threshold
  - 取值/补充：PMU_FLAG_TEMPLF: temperature level monitoring versus low threshold
  - 取值/补充：PMU_FLAG_TEMPHF: temperature level monitoring versus high threshold
  - 取值/补充：PMU_FLAG_DVSRF: step-down voltage stabilizer ready flag bit
  - 取值/补充：PMU_FLAG_USB33RF: USB supply ready flag bit
  - 取值/补充：PMU_FLAG_PWRRF: power Ready flag bit.
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_pmu.h:299](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L299)；[gd32h73x_75x_pmu.c:609](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L609)。

### `pmu_flag_clear`

```c
void pmu_flag_clear(uint32_t flag_reset);
```

**说明：** clear flag bit (API_ID(0x0022U))
**参数：**
- `flag_reset` \\[in\\]: flag bit to be cleared only one parameter can be selected which is shown as below:
  - 取值/补充：PMU_FLAG_WAKEUP: wakeup flag
  - 取值/补充：PMU_FLAG_STANDBY: standby flag
**返回值：**
- none

定义位置：[gd32h73x_75x_pmu.h:301](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L301)；[gd32h73x_75x_pmu.c:634](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_pmu.c#L634)。

## 宏、寄存器与常量

共 115 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `PMU` | `PMU_BASE` | PMU base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L41) |
| `PMU_CTL0` | `REG32((PMU) + 0x00000000U)` | PMU control register 0 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L44) |
| `PMU_CS` | `REG32((PMU) + 0x00000004U)` | PMU control and status register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L45) |
| `PMU_CTL1` | `REG32((PMU) + 0x00000008U)` | PMU control register 1 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L46) |
| `PMU_CTL2` | `REG32((PMU) + 0x00000010U)` | PMU control register 2 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L47) |
| `PMU_CTL3` | `REG32((PMU) + 0x00000014U)` | PMU control register 3 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L48) |
| `PMU_PAR` | `REG32((PMU) + 0x00000018U)` | PMU parameter register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L49) |
| `PMU_CTL0_STBMOD` | `BIT(1)` | standby mode | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L53) |
| `PMU_CTL0_WURST` | `BIT(2)` | wakeup flag reset | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L54) |
| `PMU_CTL0_STBRST` | `BIT(3)` | standby flag reset | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L55) |
| `PMU_CTL0_LVDEN` | `BIT(4)` | low voltage detector enable | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L56) |
| `PMU_CTL0_LVDT` | `BITS(5,7)` | low voltage detector threshold | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L57) |
| `PMU_CTL0_BKPWEN` | `BIT(8)` | backup domain write enable | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L58) |
| `PMU_CTL0_SLDOVS` | `BITS(14,15)` | deep sleep mode mode LDO output voltage select | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L59) |
| `PMU_CTL0_VAVDEN` | `BIT(16)` | VDDA analog voltage detector enable | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L60) |
| `PMU_CTL0_VAVDVC` | `BITS(17,18)` | VDDA analog voltage detector level configure bits | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L61) |
| `PMU_CTL0_VOVDEN` | `BIT(19)` | peripheral voltage on Vcore detector enable bit | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L62) |
| `PMU_CS_WUF` | `BIT(0)` | wakeup flag | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L65) |
| `PMU_CS_STBF` | `BIT(1)` | standby flag | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L66) |
| `PMU_CS_LVDF` | `BIT(2)` | low voltage detector status flag | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L67) |
| `PMU_CS_WUPEN0` | `BIT(8)` | wakeup pin0(PA0) enable | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L68) |
| `PMU_CS_WUPEN1` | `BIT(9)` | wakeup pin1(PA2) enable | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L69) |
| `PMU_CS_WUPEN3` | `BIT(11)` | wakeup pin3(PC13) enable | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L70) |
| `PMU_CS_WUPEN5` | `BIT(13)` | wakeup pin5(PC1) enable | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L71) |
| `PMU_CS_VAVDF` | `BIT(16)` | VDDA analog voltage detector voltage output on VDDA flag | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L72) |
| `PMU_CS_VOVDF` | `BIT(20)` | peripheral voltage on Vcore detector flag bit | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L73) |
| `PMU_CTL1_BKPVSEN` | `BIT(0)` | backup voltage stabilizer enable | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L76) |
| `PMU_CTL1_VBTMEN` | `BIT(4)` | VBAT and temperature monitoring enable | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L77) |
| `PMU_CTL1_BKPVSRF` | `BIT(16)` | backup regulator ready | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L78) |
| `PMU_CTL1_VBATLF` | `BIT(20)` | VBAT level monitoring versus low threshold | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L79) |
| `PMU_CTL1_VBATHF` | `BIT(21)` | VBAT level monitoring versus high threshold | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L80) |
| `PMU_CTL1_TEMPLF` | `BIT(22)` | temperature level monitoring versus low threshold | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L81) |
| `PMU_CTL1_TEMPHF` | `BIT(23)` | temperature level monitoring versus high threshold | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L82) |
| `PMU_CTL2_BYPASS` | `BIT(0)` | power management unit bypass control bit | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L85) |
| `PMU_CTL2_LDOEN` | `BIT(1)` | Low drop-out voltage stabilizer enable bit | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L86) |
| `PMU_CTL2_DVSEN` | `BIT(2)` | step-down voltage stabilizer enable bit | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L87) |
| `PMU_CTL2_VCEN` | `BIT(8)` | VBAT battery charging enable | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L88) |
| `PMU_CTL2_VCRSEL` | `BIT(9)` | VBAT battery charging resistor selection | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L89) |
| `PMU_CTL2_DVSRF` | `BIT(16)` | step-down voltage stabilizer ready flag bit | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L90) |
| `PMU_CTL2_VUSB33DEN` | `BIT(24)` | VDD33USB voltage level detector enable bit | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L91) |
| `PMU_CTL2_USBSEN` | `BIT(25)` | USB voltage stabilizer enable | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L92) |
| `PMU_CTL2_USB33RF` | `BIT(26)` | USB supply ready flag | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L93) |
| `PMU_CTL3_LDOVS` | `BITS(12,14)` | voltage scaling selection according to performance | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L96) |
| `PMU_CTL3_VOVRF` | `BIT(16)` | Vcore voltage ready bit | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L97) |
| `PMU_PAR_CNT` | `BITS(0,11)` | exit deep-sleep mode wait time count configure bits | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L100) |
| `PMU_PAR_TSW_IRCCNT` | `BITS(16,20)` | when enter deep-sleep, switch to IRC wait clock | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L101) |
| `CTL0_LVDT(regval)` | `(BITS(5,7) & ((uint32_t)(regval) << 5U))` | — | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L105) |
| `PMU_LVDT_0` | `CTL0_LVDT(0)` | voltage threshold is 1.9V | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L106) |
| `PMU_LVDT_1` | `CTL0_LVDT(1)` | voltage threshold is 2.1V | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L107) |
| `PMU_LVDT_2` | `CTL0_LVDT(2)` | voltage threshold is 2.2V | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L108) |
| `PMU_LVDT_3` | `CTL0_LVDT(3)` | voltage threshold is 2.4V | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L109) |
| `PMU_LVDT_4` | `CTL0_LVDT(4)` | voltage threshold is 2.5V | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L110) |
| `PMU_LVDT_5` | `CTL0_LVDT(5)` | voltage threshold is 2.7V | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L111) |
| `PMU_LVDT_6` | `CTL0_LVDT(6)` | voltage threshold is 2.9V | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L112) |
| `PMU_LVDT_7` | `CTL0_LVDT(7)` | input analog voltage on PB7 (compared with 1.2V) | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L113) |
| `CTL0_SLDOVS(regval)` | `(BITS(14,15) & ((uint32_t)(regval) << 14U))` | — | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L116) |
| `PMU_SLDOVS_0` | `CTL0_SLDOVS(0)` | SLDOVS scale 0.6V | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L117) |
| `PMU_SLDOVS_1` | `CTL0_SLDOVS(1)` | SLDOVS scale 0.7V | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L118) |
| `PMU_SLDOVS_2` | `CTL0_SLDOVS(2)` | SLDOVS scale 0.8V (default) | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L119) |
| `PMU_SLDOVS_3` | `CTL0_SLDOVS(3)` | SLDOVS scale 0.9V | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L120) |
| `CTL0_VAVDVC(regval)` | `(BITS(17,18) & ((uint32_t)(regval) << 17U))` | — | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L123) |
| `PMU_VAVDVC_0` | `CTL0_VAVDVC(0)` | voltage threshold is 1.7V | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L124) |
| `PMU_VAVDVC_1` | `CTL0_VAVDVC(1)` | voltage threshold is 2.1V | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L125) |
| `PMU_VAVDVC_2` | `CTL0_VAVDVC(2)` | voltage threshold is 2.5V | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L126) |
| `PMU_VAVDVC_3` | `CTL0_VAVDVC(3)` | voltage threshold is 2.8V | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L127) |
| `CTL2_VCRSEL(regval)` | `(BIT(9) & ((uint32_t)(regval) << 9U))` | — | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L130) |
| `PMU_VCRSEL_5K` | `CTL2_VCRSEL(0)` | 5 kOhms resistor is selected for charing VBAT battery | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L131) |
| `PMU_VCRSEL_1P5K` | `CTL2_VCRSEL(1)` | 1.5 kOhms resistor is selected for charing VBAT battery | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L132) |
| `CTL3_LDOVS(regval)` | `(BITS(12,14) & ((uint32_t)(regval) << 12U))` | — | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L135) |
| `PMU_LDOVS_0` | `CTL3_LDOVS(0)` | LDO output voltage 0.8V mode | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L136) |
| `PMU_LDOVS_1` | `CTL3_LDOVS(1)` | LDO output voltage 0.85V mode | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L137) |
| `PMU_LDOVS_2` | `CTL3_LDOVS(2)` | LDO output voltage 0.9V mode | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L138) |
| `PMU_LDOVS_3` | `CTL3_LDOVS(3)` | LDO output voltage 0.95V mode | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L139) |
| `PMU_LDOVS_4` | `CTL3_LDOVS(4)` | LDO output voltage 0.975V mode | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L140) |
| `PMU_LDOVS_5` | `CTL3_LDOVS(5)` | LDO output voltage 1V mode | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L141) |
| `PMU_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L144) |
| `PMU_REG_VAL(periph)` | `(REG32(PMU + ((uint32_t)(periph) >> 6U)))` | — | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L145) |
| `PMU_BIT_POS(val)` | `((uint32_t)(val) & 0x1FU)` | — | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L146) |
| `PMU_CTL0_OFFSET` | `(0x00000000U)` | PMU control register 0 offset | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L148) |
| `PMU_CS_OFFSET` | `(0x00000004U)` | PMU control and status register offset | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L149) |
| `PMU_CTL1_OFFSET` | `(0x00000008U)` | PMU control register 1 offset | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L150) |
| `PMU_CTL2_OFFSET` | `(0x00000010U)` | PMU control register 2 offset | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L151) |
| `PMU_CTL3_OFFSET` | `(0x00000014U)` | PMU control register 3 offset | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L152) |
| `PMU_PAR_OFFSET` | `(0x00000018U)` | PMU parameter register offset | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L153) |
| `PMU_FLAG_WAKEUP` | `PMU_REGIDX_BIT(PMU_CS_OFFSET, 0)` | wakeup flag | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L155) |
| `PMU_FLAG_STANDBY` | `PMU_REGIDX_BIT(PMU_CS_OFFSET, 1)` | standby flag | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L156) |
| `PMU_FLAG_LVDF` | `PMU_REGIDX_BIT(PMU_CS_OFFSET, 2)` | low voltage detector status flag | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L157) |
| `PMU_FLAG_VAVDF` | `PMU_REGIDX_BIT(PMU_CS_OFFSET, 16)` | VDDA analog voltage detector voltage output on VDDA flag | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L158) |
| `PMU_FLAG_VOVDF` | `PMU_REGIDX_BIT(PMU_CS_OFFSET, 20)` | peripheral voltage on VDDA detector flag | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L159) |
| `PMU_FLAG_BKPVSRF` | `PMU_REGIDX_BIT(PMU_CTL1_OFFSET, 16)` | backup voltage stabilizer ready flag | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L160) |
| `PMU_FLAG_VBATLF` | `PMU_REGIDX_BIT(PMU_CTL1_OFFSET, 20)` | VBAT level monitoring versus low threshold | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L161) |
| `PMU_FLAG_VBATHF` | `PMU_REGIDX_BIT(PMU_CTL1_OFFSET, 21)` | VBAT level monitoring versus high threshold | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L162) |
| `PMU_FLAG_TEMPLF` | `PMU_REGIDX_BIT(PMU_CTL1_OFFSET, 22)` | temperature level monitoring versus low threshold | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L163) |
| `PMU_FLAG_TEMPHF` | `PMU_REGIDX_BIT(PMU_CTL1_OFFSET, 23)` | temperature level monitoring versus high threshold | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L164) |
| `PMU_FLAG_DVSRF` | `PMU_REGIDX_BIT(PMU_CTL2_OFFSET, 16)` | step-down voltage stabilizer ready flag bit | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L165) |
| `PMU_FLAG_USB33RF` | `PMU_REGIDX_BIT(PMU_CTL2_OFFSET, 26)` | USB supply ready flag bit | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L166) |
| `PMU_FLAG_PWRRF` | `PMU_REGIDX_BIT(PMU_CTL3_OFFSET, 16)` | Power Ready flag bit | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L167) |
| `PMU_WAKEUP_PIN0` | `PMU_CS_WUPEN0` | wakeup pin 0 | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L170) |
| `PMU_WAKEUP_PIN1` | `PMU_CS_WUPEN1` | wakeup pin 1 | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L171) |
| `PMU_WAKEUP_PIN3` | `PMU_CS_WUPEN3` | wakeup pin 3 | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L172) |
| `PMU_WAKEUP_PIN5` | `PMU_CS_WUPEN5` | wakeup pin 5 | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L173) |
| `PMU_LDO_SUPPLY` | `PMU_CTL2_LDOEN` | Vcore domains are suppplied from the LDO | \[176\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L176) |
| `PMU_DIRECT_SMPS_SUPPLY` | `PMU_CTL2_DVSEN` | Vcore domains are suppplied from the SMPS only | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L177) |
| `PMU_BYPASS` | `PMU_CTL2_BYPASS` | The SMPS disabled and the LDO Bypass. The Vcore domains are supplied from an external source | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L178) |
| `WFI_CMD` | `((uint8_t)0x00U)` | use WFI command | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L181) |
| `WFE_CMD` | `((uint8_t)0x01U)` | use WFE command | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L182) |
| `PMU_LDO_CFG_TIMEOUT_COUNT` | `((uint32_t)0x000FFFFFU)` | count to judge of PMU ldo configuration timeout | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L184) |
| `PMU_BKUP_TIMEOUT_COUNT` | `((uint32_t)0x000FFFFFU)` | count to judge of PMU backup voltage stabilizer configuration timeout | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L185) |
| `NOT_PMU_LDO(ldo_n)` | `(((ldo_n) != PMU_LDOVS_0) && ((ldo_n) != PMU_LDOVS_1) && ((ldo_n) != PMU_LDOVS_2) && ((ldo_n) != PMU_LDOVS_3) && ((ldo_n) != PMU_LDOVS_4) && ((ldo_n) != PMU_LDOVS_5))` | — | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L191) |
| `NOT_PMU_SMPS_LDO_SUPPLY(smpsmode)` | `(((smpsmode) != PMU_LDO_SUPPLY) && ((smpsmode) != PMU_DIRECT_SMPS_SUPPLY) && ((smpsmode) != PMU_BYPASS))` | — | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L196) |
| `NOT_PMU_CMD(cmd)` | `(((cmd) != WFI_CMD) && ((cmd) != WFE_CMD))` | — | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L200) |
| `NOT_PMU_ENTER_DEEPSLEEP_WAIT_TIME(wait_time)` | `((wait_time) > 0x1FU)` | — | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L203) |
| `NOT_PMU_EXIT_DEEPSLEEP_WAIT_TIME(wait_time)` | `((wait_time) > 0xFFFU)` | — | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L206) |
| `NOT_PMU_FLAG(flag)` | `(((flag) != PMU_FLAG_WAKEUP) && ((flag) != PMU_FLAG_STANDBY) && ((flag) != PMU_FLAG_LVDF) && ((flag) != PMU_FLAG_VAVDF) && ((flag) != PMU_FLAG_VOVDF) && ((flag) != PMU_FLAG_VBAT...` | — | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L209) |
| `NOT_PMU_FLAG_RESET(flag_reset)` | `(((flag_reset) != PMU_FLAG_WAKEUP) && ((flag_reset) != PMU_FLAG_STANDBY))` | — | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_pmu.h#L217) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
