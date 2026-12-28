# GD32H73X 75X SYSCFG API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_syscfg.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h)。
- 实现文件：[gd32h73x_75x_syscfg.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c)。

## 函数 API

提取到 23 个顶层函数声明/内联函数。

### `syscfg_deinit`

```c
void syscfg_deinit(void);
```

**说明：** reset the SYSCFG registers (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:581](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L581)；[gd32h73x_75x_syscfg.c:49](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L49)。

### `syscfg_i2c_fast_mode_plus_enable`

```c
void syscfg_i2c_fast_mode_plus_enable(uint32_t i2c_fmp);
```

**说明：** enable I2Cx(x=0,1,2,3) fast mode plus or I2C fast mode plus PBx(x=6,7,8,9) (API_ID(0x0002U))
**参数：**
- `i2c_fmp` \\[in\\]: one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_I2C0_FMP: I2C0 fast mode plus
  - 取值/补充：SYSCFG_I2C1_FMP: I2C1 fast mode plus
  - 取值/补充：SYSCFG_I2C2_FMP: I2C2 fast mode plus
  - 取值/补充：SYSCFG_I2C3_FMP: I2C3 fast mode plus
  - 取值/补充：SYSCFG_I2C_FMP_PB6: I2C fast mode plus on PB6 pin
  - 取值/补充：SYSCFG_I2C_FMP_PB7: I2C fast mode plus on PB7 pin
  - 取值/补充：SYSCFG_I2C_FMP_PB8: I2C fast mode plus on PB8 pin
  - 取值/补充：SYSCFG_I2C_FMP_PB9: I2C fast mode plus on PB9 pin
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:585](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L585)；[gd32h73x_75x_syscfg.c:70](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L70)。

### `syscfg_i2c_fast_mode_plus_disable`

```c
void syscfg_i2c_fast_mode_plus_disable(uint32_t i2c_fmp);
```

**说明：** disable I2Cx(x=0,1,2,3) fast mode plus or I2C fast mode plus PBx(x=6,7,8,9) (API_ID(0x0003U))
**参数：**
- `i2c_fmp` \\[in\\]: one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_I2C0_FMP: I2C0 fast mode plus
  - 取值/补充：SYSCFG_I2C1_FMP: I2C1 fast mode plus
  - 取值/补充：SYSCFG_I2C2_FMP: I2C2 fast mode plus
  - 取值/补充：SYSCFG_I2C3_FMP: I2C3 fast mode plus
  - 取值/补充：SYSCFG_I2C_FMP_PB6: I2C fast mode plus on PB6 pin
  - 取值/补充：SYSCFG_I2C_FMP_PB7: I2C fast mode plus on PB7 pin
  - 取值/补充：SYSCFG_I2C_FMP_PB8: I2C fast mode plus on PB8 pin
  - 取值/补充：SYSCFG_I2C_FMP_PB9: I2C fast mode plus on PB9 pin
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:587](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L587)；[gd32h73x_75x_syscfg.c:90](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L90)。

### `syscfg_analog_switch_enable`

```c
void syscfg_analog_switch_enable(uint32_t gpio_answ);
```

**说明：** open analog switch (Pxy and Pxy_C are separated pads) (API_ID(0x0004U))
**参数：**
- `gpio_answ` \\[in\\]: GPIO analog switch one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_PA0_ANALOG_SWITCH: PA0 analog switch
  - 取值/补充：SYSCFG_PA1_ANALOG_SWITCH: PA1 analog switch
  - 取值/补充：SYSCFG_PC2_ANALOG_SWITCH: PC2 analog switch
  - 取值/补充：SYSCFG_PC3_ANALOG_SWITCH: PC3 analog switch
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:589](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L589)；[gd32h73x_75x_syscfg.c:106](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L106)。

### `syscfg_analog_switch_disable`

```c
void syscfg_analog_switch_disable(uint32_t gpio_answ);
```

**说明：** close analog switch (Pxy and Pxy_C are connected through the analog switch) (API_ID(0x0005U))
**参数：**
- `gpio_answ` \\[in\\]: GPIO analog switch one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_PA0_ANALOG_SWITCH: PA0 analog switch
  - 取值/补充：SYSCFG_PA1_ANALOG_SWITCH: PA1 analog switch
  - 取值/补充：SYSCFG_PC2_ANALOG_SWITCH: PC2 analog switch
  - 取值/补充：SYSCFG_PC3_ANALOG_SWITCH: PC3 analog switch
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:591](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L591)；[gd32h73x_75x_syscfg.c:122](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L122)。

### `syscfg_enet_phy_interface_config`

```c
void syscfg_enet_phy_interface_config(uint32_t ethernet, uint32_t phy_interface);
```

**说明：** configure the PHY interface for the ethernet MAC (API_ID(0x0006U))
**参数：**
- `ethernet` \\[in\\]: ENETx(x=0,1)
- `phy_interface` \\[in\\]: specifies the media interface mode only one parameter can be selected which is shown as below:
  - 取值/补充：SYSCFG_ENET_PHY_MII: MII mode is selected
  - 取值/补充：SYSCFG_ENET_PHY_RMII: RMII mode is selected
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:594](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L594)；[gd32h73x_75x_syscfg.c:138](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L138)。

### `syscfg_exti_line_config`

```c
void syscfg_exti_line_config(uint8_t exti_port, uint8_t exti_pin);
```

**说明：** configure the GPIO pin as EXTI Line (API_ID(0x0007U))
**参数：**
- `exti_port` \\[in\\]: specify the GPIO port used in EXTI only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_SOURCE_GPIOx(x = A,B,C,D,E,F,G,H,J,K): EXTI GPIO port
- `exti_pin` \\[in\\]: specify the EXTI line only one parameter can be selected which is shown as below:
  - 取值/补充：EXTI_SOURCE_PINx(GPIOA x = 0..15,GPIOB x = 0..15,GPIOC x = 0..15,GPIOD x = 0..15,GPIOE x = 0..15, GPIOF x =
    0..15,GPIOG x = 0..15,GPIOH x = 0..15,GPIOJ x = 8,9,10,11, GPIOK x = 0,1,2,4,5,6): EXTI GPIO pin
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:597](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L597)；[gd32h73x_75x_syscfg.c:170](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L170)。

### `syscfg_lockup_enable`

```c
void syscfg_lockup_enable(uint32_t lockup);
```

**说明：** enable module lockup function (function can be disabled by system reset) (API_ID(0x0008U))
**参数：**
- `lockup` \\[in\\]: one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_LVD_LOCKUP: LVD signal
  - 取值/补充：SYSCFG_CPU_LOCKUP: CPU lockup signal
  - 取值/补充：SYSCFG_BKPRAM_LOCKUP: Region 2 backup SRAM ECC double error signal
  - 取值/补充：SYSCFG_SRAM1_LOCKUP: Region 1 SRAM1 ECC double error signal
  - 取值/补充：SYSCFG_SRAM0_LOCKUP: Region 1 SRAM0 ECC double error signal
  - 取值/补充：SYSCFG_DTCM_LOCKUP: Region 0 DTCM ECC double error signal
  - 取值/补充：SYSCFG_ITCM_LOCKUP: Region 0 ITCM-RAM ECC double error signal
  - 取值/补充：SYSCFG_AXIRAM_LOCKUP: Region 0 AXI-SRAM ECC double error signal
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:599](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L599)；[gd32h73x_75x_syscfg.c:242](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L242)。

### `syscfg_timer_input_source_select`

```c
void syscfg_timer_input_source_select(timer_channel_input_enum timer_input);
```

**说明：** select timer channel input source (API_ID(0x0009U))
**参数：**
- `timer_input` \\[in\\]: TIMER channel input select, refer to timer_channel_input_enum
  - 取值/补充：TIMER7_CI0_INPUT_TIMER7_CH0: select CMP1 output as TIMER7 CI0
  - 取值/补充：TIMER7_CI0_INPUT_CMP1_OUT: select TIMER7 CH0 as TIMER7 CI0
  - 取值/补充：TIMER7_CI1_INPUT_TIMER7_CH1: select TIMER7 CH1 as TIMER7 CI1
  - 取值/补充：TIMER7_CI2_INPUT_TIMER7_CH2: select TIMER7 CH2 as TIMER7 CI2
  - 取值/补充：TIMER7_CI3_INPUT_TIMER7_CH3: select TIMER7 CH3 as TIMER7 CI3
  - 取值/补充：TIMER0_CI0_INPUT_TIMER0_CH0: select CMP0 output as TIMER0 CI0
  - 取值/补充：TIMER0_CI0_INPUT_CMP0_OUT: select TIMER0 CH0 as TIMER0 CI0
  - 取值/补充：TIMER0_CI1_INPUT_TIMER0_CH1: select TIMER0 CH1 as TIMER0 CI1
  - 取值/补充：TIMER0_CI2_INPUT_TIMER0_CH2: select TIMER0 CH2 as TIMER0 CI2
  - 取值/补充：TIMER0_CI3_INPUT_TIMER0_CH3: select TIMER0 CH3 as TIMER0 CI3
  - 取值/补充：TIMER2_CI0_INPUT_TIMER2_CH0: select TIMER2 CH0 as TIMER2 CI0
  - 取值/补充：TIMER2_CI0_INPUT_CMP0_OUT: select CMP0 as TIMER2 CI0
  - 取值/补充：TIMER2_CI0_INPUT_CMP1_OUT: select CMP1 as TIMER2 CI0
  - 取值/补充：TIMER2_CI0_INPUT_CMP0_OR_CMP1_OUT: select CMP0 or CMP1 as TIMER2 CI0
  - 取值/补充：TIMER2_CI1_INPUT_TIMER2_CH1: select TIMER2 CH1 as TIMER2 CI1
  - 取值/补充：TIMER2_CI2_INPUT_TIMER2_CH2: select TIMER2 CH2 as TIMER2 CI2
  - 取值/补充：TIMER2_CI3_INPUT_TIMER2_CH3: select TIMER2 CH3 as TIMER2 CI3
  - 取值/补充：TIMER1_CI0_INPUT_TIMER1_CH0: select TIMER1 CH0 as TIMER1 CI0
  - 取值/补充：TIMER1_CI1_INPUT_TIMER1_CH1: select TIMER1 CH1 as TIMER1 CI1
  - 取值/补充：TIMER1_CI2_INPUT_TIMER1_CH2: select TIMER1 CH2 as TIMER1 CI2
  - 取值/补充：TIMER1_CI3_INPUT_TIMER1_CH3: select TIMER1 CH3 as TIMER1 CI3
  - 取值/补充：TIMER1_CI3_INPUT_CMP0_OUT: select CMP0 output as TIMER1 CI3
  - 取值/补充：TIMER1_CI3_INPUT_CMP1_OUT: select CMP1 output as TIMER1 CI3
  - 取值/补充：TIMER1_CI3_INPUT_CMP0_OR_CMP1_OUT: select CMP0 or CMP1 output as TIMER1 CI3
  - 取值/补充：TIMER4_CI0_INPUT_TIMER4_CH0: select TIMER4 CH0 as TIMER4 CI0
  - 取值/补充：TIMER4_CI1_INPUT_TIMER4_CH1: select TIMER4 CH1 as TIMER4 CI1
  - 取值/补充：TIMER4_CI2_INPUT_TIMER4_CH2: select TIMER4 CH2 as TIMER4 CI2
  - 取值/补充：TIMER4_CI3_INPUT_TIMER4_CH3: select TIMER4 CH3 as TIMER4 CI3
  - 取值/补充：TIMER3_CI0_INPUT_TIMER3_CH0: select TIMER3 CH0 as TIMER3 CI0
  - 取值/补充：TIMER3_CI1_INPUT_TIMER3_CH1: select TIMER3 CH1 as TIMER3 CI1
  - 取值/补充：TIMER3_CI2_INPUT_TIMER3_CH2: select TIMER3 CH2 as TIMER3 CI2
  - 取值/补充：TIMER3_CI3_INPUT_TIMER3_CH3: select TIMER3 CH3 as TIMER3 CI3
  - 取值/补充：TIMER23_CI0_INPUT_TIMER23_CH0: select TIMER23 CH0 as TIMER23 CI0
  - 取值/补充：TIMER23_CI1_INPUT_TIMER23_CH1: select TIMER23 CH1 as TIMER23 CI1
  - 取值/补充：TIMER23_CI2_INPUT_TIMER23_CH2: select TIMER23 CH2 as TIMER23 CI2
  - 取值/补充：TIMER23_CI3_INPUT_TIMER23_CH3: select TIMER23 CH3 as TIMER23 CI3
  - 取值/补充：TIMER22_CI0_INPUT_TIMER22_CH0: select TIMER22 CH0 as TIMER22 CI0
  - 取值/补充：TIMER22_CI1_INPUT_TIMER22_CH1: select TIMER22 CH1 as TIMER22 CI1
  - 取值/补充：TIMER22_CI2_INPUT_TIMER22_CH2: select TIMER22 CH2 as TIMER22 CI2
  - 取值/补充：TIMER22_CI3_INPUT_TIMER22_CH3: select TIMER22 CH3 as TIMER22 CI3
  - 取值/补充：TIMER22_CI3_INPUT_CMP0_OUT: select CMP0 output as TIMER22 CI3
  - 取值/补充：TIMER22_CI3_INPUT_CMP1_OUT: select CMP1 output as TIMER22 CI3
  - 取值/补充：TIMER22_CI3_INPUT_CMP0_OR_CMP1_OUT: select CMP0 or CMP1 output as TIMER22 CI3
  - 取值/补充：TIMER31_CI0_INPUT_TIMER31_CH0: select TIMER31 CH0 as TIMER31 CI0
  - 取值/补充：TIMER31_CI0_INPUT_CMP0_OUT: select CMP0 output as TIMER31 CI0
  - 取值/补充：TIMER31_CI0_INPUT_CMP1_OUT: select CMP1 output as TIMER31 CI0
  - 取值/补充：TIMER31_CI0_INPUT_CMP0_OR_CMP1_OUT: select CMP0 or CMP1 output as TIMER31 CI0
  - 取值/补充：TIMER31_CI1_INPUT_TIMER31_CH1: select TIMER31 CH1 as TIMER31 CI1
  - 取值/补充：TIMER31_CI2_INPUT_TIMER31_CH2: select TIMER31 CH2 as TIMER31 CI2
  - 取值/补充：TIMER31_CI3_INPUT_TIMER31_CH3: select TIMER31 CH3 as TIMER31 CI3
  - 取值/补充：TIMER30_CI0_INPUT_TIMER30_CH0: select TIMER30 CH0 as TIMER30 CI0
  - 取值/补充：TIMER30_CI0_INPUT_CMP0_OUT: select CMP0 output as TIMER30 CI0
  - 取值/补充：TIMER30_CI0_INPUT_CMP1_OUT: select CMP1 output as TIMER30 CI0
  - 取值/补充：TIMER30_CI0_INPUT_CMP0_OR_CMP1_OUT: select CMP0 or CMP1 output as TIMER30 CI0
  - 取值/补充：TIMER30_CI1_INPUT_TIMER30_CH1: select TIMER30 CH1 as TIMER30 CI1
  - 取值/补充：TIMER30_CI2_INPUT_TIMER30_CH2: select TIMER30 CH2 as TIMER30 CI2
  - 取值/补充：TIMER30_CI3_INPUT_TIMER30_CH3: select TIMER30 CH3 as TIMER30 CI3
  - 取值/补充：TIMER14_CI0_INPUT_TIMER14_CH0: select TIMER14 CH0 as TIMER14 CI0
  - 取值/补充：TIMER14_CI0_INPUT_TIMER1_CH0: select TIMER1 CH0 as TIMER14 CI0
  - 取值/补充：TIMER14_CI0_INPUT_TIMER2_CH0: select TIMER2 CH0 as TIMER14 CI0
  - 取值/补充：TIMER14_CI0_INPUT_TIMER3_CH0: select TIMER3 CH0 as TIMER14 CI0
  - 取值/补充：TIMER14_CI0_INPUT_LXTAL: select LXTAL as TIMER14 CI0
  - 取值/补充：TIMER14_CI0_INPUT_LPIRC4M: select LPIRC4M as TIMER14 CI0
  - 取值/补充：TIMER14_CI0_INPUT_CKOUT1: select CKOUT1 as TIMER14 CI0
  - 取值/补充：TIMER14_CI1_INPUT_TIMER14_CH1: select TIMER14 CH1 as TIMER14 CI1
  - 取值/补充：TIMER14_CI1_INPUT_TIMER1_CH1: select TIMER1 CH1 as TIMER14 CI1
  - 取值/补充：TIMER14_CI1_INPUT_TIMER2_CH1: select TIMER2 CH1 as TIMER14 CI1
  - 取值/补充：TIMER14_CI1_INPUT_TIMER3_CH1: select TIMER3 CH1 as TIMER14 CI1
  - 取值/补充：TIMER40_CI0_INPUT_TIMER40_CH0: select TIMER40 CH0 as TIMER40 CI0
  - 取值/补充：TIMER40_CI0_INPUT_TIMER2_CH0: select TIMER2 CH0 as TIMER40 CI0
  - 取值/补充：TIMER40_CI0_INPUT_TIMER3_CH0: select TIMER3 CH0 as TIMER40 CI0
  - 取值/补充：TIMER40_CI0_INPUT_TIMER4_CH0: select TIMER4 CH0 as TIMER40 CI0
  - 取值/补充：TIMER40_CI0_INPUT_LXTAL: select LXTAL as TIMER40 CI0
  - 取值/补充：TIMER40_CI0_INPUT_LPIRC4M: select LPIRC4M as TIMER40 CI0
  - 取值/补充：TIMER40_CI0_INPUT_CKOUT1: select CKOUT1 as TIMER40 CI0
  - 取值/补充：TIMER40_CI1_INPUT_TIMER40_CH1: select TIMER40 CH1 as TIMER40 CI1
  - 取值/补充：TIMER40_CI1_INPUT_TIMER2_CH1: select TIMER2 CH1 as TIMER40 CI1
  - 取值/补充：TIMER40_CI1_INPUT_TIMER3_CH1: select TIMER3 CH1 as TIMER40 CI1
  - 取值/补充：TIMER40_CI1_INPUT_TIMER4_CH1: select TIMER4 CH1 as TIMER40 CI1
  - 取值/补充：TIMER41_CI0_INPUT_TIMER41_CH0: select TIMER41 CH0 as TIMER41 CI0
  - 取值/补充：TIMER41_CI0_INPUT_TIMER3_CH0: select TIMER3 CH0 as TIMER41 CI0
  - 取值/补充：TIMER41_CI0_INPUT_TIMER4_CH0: select TIMER4 CH0 as TIMER41 CI0
  - 取值/补充：TIMER41_CI0_INPUT_TIMER22_CH0: select TIMER22 CH0 as TIMER41 CI0
  - 取值/补充：TIMER41_CI0_INPUT_LXTAL: select LXTAL as TIMER41 CI0
  - 取值/补充：TIMER41_CI0_INPUT_LPIRC4M: select LPIRC4M as TIMER41 CI0
  - 取值/补充：TIMER41_CI0_INPUT_CKOUT1: select CKOUT1 as TIMER41 CI0
  - 取值/补充：TIMER41_CI1_INPUT_TIMER41_CH1: select TIMER41 CH1 as TIMER41 CI1
  - 取值/补充：TIMER41_CI1_INPUT_TIMER3_CH1: select TIMER3 CH1 as TIMER41 CI1
  - 取值/补充：TIMER41_CI1_INPUT_TIMER4_CH1: select TIMER4 CH1 as TIMER41 CI1
  - 取值/补充：TIMER41_CI1_INPUT_TIMER22_CH1: select TIMER22 CH1 as TIMER41 CI1
  - 取值/补充：TIMER42_CI0_INPUT_TIMER42_CH0: select TIMER42 CH0 as TIMER42 CI0
  - 取值/补充：TIMER42_CI0_INPUT_TIMER4_CH0: select TIMER4 CH0 as TIMER42 CI0
  - 取值/补充：TIMER42_CI0_INPUT_TIMER22_CH0: select TIMER22 CH0 as TIMER42 CI0
  - 取值/补充：TIMER42_CI0_INPUT_TIMER23_CH0: select TIMER23 CH0 as TIMER42 CI0
  - 取值/补充：TIMER42_CI0_INPUT_LXTAL: select LXTAL as TIMER42 CI0
  - 取值/补充：TIMER42_CI0_INPUT_LPIRC4M: select LPIRC4M as TIMER42 CI0
  - 取值/补充：TIMER42_CI0_INPUT_CKOUT1: select CKOUT1 as TIMER42 CI0
  - 取值/补充：TIMER42_CI1_INPUT_TIMER42_CH1: select TIMER42 CH1 as TIMER42 CI1
  - 取值/补充：TIMER42_CI1_INPUT_TIMER4_CH1: select TIMER4 CH1 as TIMER42 CI1
  - 取值/补充：TIMER42_CI1_INPUT_TIMER22_CH1: select TIMER22 CH1 as TIMER42 CI1
  - 取值/补充：TIMER42_CI1_INPUT_TIMER23_CH1: select TIMER23 CH1 as TIMER42 CI1
  - 取值/补充：TIMER15_CI0_INPUT_TIMER15_CH0: select TIMER15 CH0 as TIMER15 CI0
  - 取值/补充：TIMER15_CI0_INPUT_IRC32K: select IRC32K as TIMER15 CI0
  - 取值/补充：TIMER15_CI0_INPUT_LXTAL: select LXTAL as TIMER15 CI0
  - 取值/补充：TIMER15_CI0_INPUT_WKUP_IT: select WKUP IT as TIMER15 CI0
  - 取值/补充：TIMER16_CI0_INPUT_TIMER16_CH0: select TIMER16 CH0 as TIMER16 CI0
  - 取值/补充：TIMER16_CI0_INPUT_RSPDIF: select RSPDIF FS as TIMER16 CI0
  - 取值/补充：TIMER16_CI0_INPUT_HXTAL_RTCDIV: select HXTAL/RTCDIV 1M as TIMER16 CI0
  - 取值/补充：TIMER16_CI0_INPUT_CKOUT0: select CKOUT0 as TIMER16 CI0
  - 取值/补充：TIMER43_CI0_INPUT_TIMER43_CH0: select TIMER43 CH0 as TIMER43 CI0
  - 取值/补充：TIMER43_CI0_INPUT_TIMER22_CH0: select TIMER22 CH0 as TIMER43 CI0
  - 取值/补充：TIMER43_CI0_INPUT_TIMER23_CH0: select TIMER23 CH0 as TIMER43 CI0
  - 取值/补充：TIMER43_CI0_INPUT_TIMER30_CH0: select TIMER30 CH0 as TIMER43 CI0
  - 取值/补充：TIMER43_CI0_INPUT_LXTAL: select LXTAL as TIMER43 CI0
  - 取值/补充：TIMER43_CI0_INPUT_LPIRC4M: select LPIRC4M as TIMER43 CI0
  - 取值/补充：TIMER43_CI0_INPUT_CKOUT1: select CKOUT1 as TIMER43 CI0
  - 取值/补充：TIMER43_CI1_INPUT_TIMER43_CH1: select TIMER43 CH1 as TIMER43 CI1
  - 取值/补充：TIMER43_CI1_INPUT_TIMER22_CH1: select TIMER22 CH1 as TIMER43 CI1
  - 取值/补充：TIMER43_CI1_INPUT_TIMER23_CH1: select TIMER23 CH1 as TIMER43 CI1
  - 取值/补充：TIMER43_CI1_INPUT_TIMER30_CH1: select TIMER30 CH1 as TIMER43 CI1
  - 取值/补充：TIMER44_CI0_INPUT_TIMER44_CH0: select TIMER44 CH0 as TIMER44 CI0
  - 取值/补充：TIMER44_CI0_INPUT_TIMER23_CH0: select TIMER23 CH0 as TIMER44 CI0
  - 取值/补充：TIMER44_CI0_INPUT_TIMER30_CH0: select TIMER30 CH0 as TIMER44 CI0
  - 取值/补充：TIMER44_CI0_INPUT_TIMER31_CH0: select TIMER31 CH0 as TIMER44 CI0
  - 取值/补充：TIMER44_CI0_INPUT_LXTAL: select LXTAL as TIMER44 CI0
  - 取值/补充：TIMER44_CI0_INPUT_LPIRC4M: select LPIRC4M as TIMER44 CI0
  - 取值/补充：TIMER44_CI0_INPUT_CKOUT1: select CKOUT1 as TIMER44 CI0
  - 取值/补充：TIMER44_CI1_INPUT_TIMER44_CH1: select TIMER44 CH1 as TIMER44 CI1
  - 取值/补充：TIMER44_CI1_INPUT_TIMER23_CH1: select TIMER23 CH1 as TIMER44 CI1
  - 取值/补充：TIMER44_CI1_INPUT_TIMER30_CH1: select TIMER30 CH1 as TIMER44 CI1
  - 取值/补充：TIMER44_CI1_INPUT_TIMER31_CH1: select TIMER31 CH1 as TIMER44 CI1
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:601](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L601)；[gd32h73x_75x_syscfg.c:384](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L384)。

### `syscfg_io_compensation_config`

```c
void syscfg_io_compensation_config(uint32_t syscfg_cps);
```

**说明：** configure the I/O compensation cell (API_ID(0x000AU))
**参数：**
- `syscfg_cps` \\[in\\]: specifies the I/O compensation cell mode only one parameter can be selected which is shown as below:
  - 取值/补充：SYSCFG_IO_COMPENSATION_ENABLE: I/O compensation cell is enabled
  - 取值/补充：SYSCFG_IO_COMPENSATION_DISABLE: I/O compensation cell is disabled
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:605](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L605)；[gd32h73x_75x_syscfg.c:448](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L448)。

### `syscfg_io_low_voltage_speed_optimization_enable`

```c
void syscfg_io_low_voltage_speed_optimization_enable(void);
```

**说明：** enable I/O speed optimization, high-speed at low-voltage (API_ID(0x000BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:607](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L607)；[gd32h73x_75x_syscfg.c:464](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L464)。

### `syscfg_io_low_voltage_speed_optimization_disable`

```c
void syscfg_io_low_voltage_speed_optimization_disable(void);
```

**说明：** disable I/O speed optimization, high-speed at low-voltage (API_ID(0x000CU))
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:609](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L609)；[gd32h73x_75x_syscfg.c:475](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L475)。

### `syscfg_pnmos_compensation_code_set`

```c
void syscfg_pnmos_compensation_code_set(uint32_t mos, uint32_t code);
```

**说明：** set P/N MOS compensation value (API_ID(0x000DU))
**参数：**
- `mos` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：NMOS_COMPENSATION: NMOS
  - 取值/补充：PMOS_COMPENSATION: PMOS
- `code` \\[in\\]: P/N MOS compensation value
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:611](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L611)；[gd32h73x_75x_syscfg.c:490](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L490)。

### `syscfg_secure_sram_size_set`

```c
void syscfg_secure_sram_size_set(uint32_t size);
```

**说明：** set secure SRAM size (API_ID(0x000EU))
**参数：**
- `size` \\[in\\]: SRAM size only one parameter can be selected which is shown as below:
  - 取值/补充：SECURE_SRAM_SIZE_0KB: secure SRAM size is 0KB
  - 取值/补充：SECURE_SRAM_SIZE_32KB: secure SRAM size is 32KB
  - 取值/补充：SECURE_SRAM_SIZE_64KB: secure SRAM size is 64KB
  - 取值/补充：SECURE_SRAM_SIZE_128KB: secure SRAM size is 128KB
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:615](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L615)；[gd32h73x_75x_syscfg.c:519](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L519)。

### `syscfg_secure_sram_size_get`

```c
uint32_t syscfg_secure_sram_size_get(void);
```

**说明：** get secure SRAM size (API_ID(0x000FU))
**返回值：**
- SRAM size
**注记：**
- SECURE_SRAM_SIZE_0KB: secure SRAM size is 0KB
- SECURE_SRAM_SIZE_32KB: secure SRAM size is 32KB
- SECURE_SRAM_SIZE_64KB: secure SRAM size is 64KB
- SECURE_SRAM_SIZE_128KB: secure SRAM size is 128KB

定义位置：[gd32h73x_75x_syscfg.h:617](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L617)；[gd32h73x_75x_syscfg.c:535](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L535)。

### `syscfg_bootmode_get`

```c
uint32_t syscfg_bootmode_get(void);
```

**说明：** get BOOT mode (API_ID(0x0010U))
**返回值：**
- boot mode
**注记：**
- BOOT_SRAM: BOOT from SRAM (ITCM/DTCM/RAM shared/AXI SRAM)
- BOOT_SECURITY: BOOT from Security
- BOOT_SYSTEM: BOOT_SYS (BootLoader)
- BOOT_USER_FLASH: BOOT_USER (User flash OSPI0/1)

定义位置：[gd32h73x_75x_syscfg.h:619](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L619)；[gd32h73x_75x_syscfg.c:554](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L554)。

### `syscfg_tcm_wait_state_enable`

```c
void syscfg_tcm_wait_state_enable(void);
```

**说明：** enable TCM wait state (API_ID(0x0011U))
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:621](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L621)；[gd32h73x_75x_syscfg.c:569](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L569)。

### `syscfg_tcm_wait_state_disable`

```c
void syscfg_tcm_wait_state_disable(void);
```

**说明：** disable TCM wait state (API_ID(0x0012U))
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:623](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L623)；[gd32h73x_75x_syscfg.c:580](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L580)。

### `syscfg_fpu_interrupt_enable`

```c
void syscfg_fpu_interrupt_enable(uint32_t fpu_int);
```

**说明：** enable FPU interrupt (API_ID(0x0013U))
**参数：**
- `fpu_int` \\[in\\]: FPU interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_FPUINT_INEXACT: inexact interrupt
  - 取值/补充：SYSCFG_FPUINT_INPUT_ABNORMAL: input abnormal interrupt
  - 取值/补充：SYSCFG_FPUINT_OVERFLOW: overflow interrupt
  - 取值/补充：SYSCFG_FPUINT_UNDERFLOW: underflow interrupt
  - 取值/补充：SYSCFG_FPUINT_DIV0: divide-by-zero interrupt
  - 取值/补充：SYSCFG_FPUINT_INVALID_OPERATION: invalid operation interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:627](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L627)；[gd32h73x_75x_syscfg.c:598](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L598)。

### `syscfg_fpu_interrupt_disable`

```c
void syscfg_fpu_interrupt_disable(uint32_t fpu_int);
```

**说明：** disable FPU interrupt (API_ID(0x0014U))
**参数：**
- `fpu_int` \\[in\\]: FPU interrupt one or more parameters can be selected which are shown as below:
  - 取值/补充：SYSCFG_FPUINT_INEXACT: inexact interrupt
  - 取值/补充：SYSCFG_FPUINT_INPUT_ABNORMAL: input abnormal interrupt
  - 取值/补充：SYSCFG_FPUINT_OVERFLOW: overflow interrupt
  - 取值/补充：SYSCFG_FPUINT_UNDERFLOW: underflow interrupt
  - 取值/补充：SYSCFG_FPUINT_DIV0: divide-by-zero interrupt
  - 取值/补充：SYSCFG_FPUINT_INVALID_OPERATION: invalid operation interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_syscfg.h:629](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L629)；[gd32h73x_75x_syscfg.c:616](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L616)。

### `syscfg_compensation_flag_get`

```c
FlagStatus syscfg_compensation_flag_get(uint32_t cps_flag);
```

**说明：** get compensation cell flags (API_ID(0x0015U))
**参数：**
- `cps_flag` \\[in\\]: compensation flag
  - 取值/补充：SYSCFG_FLAG_IO_LOW_VOLTAGE: I/O in low voltage state flag, product supply voltage is working below 2.5V
  - 取值/补充：SYSCFG_FLAG_COMPENSATION_READY: I/O compensation cell ready flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_syscfg.h:631](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L631)；[gd32h73x_75x_syscfg.c:629](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L629)。

### `syscfg_cpu_cache_status_get`

```c
uint32_t syscfg_cpu_cache_status_get(uint32_t cache, uint32_t status);
```

**说明：** get the ICACHE or DCACHE detection and error information (API_ID(0x0016U))
**参数：**
- `cache` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：ICACHE_STATUS: select ICACHE
  - 取值/补充：DCACHE_STATUS: select DCACHE
- `status` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：CPU_CACHE_ERROR_DETECTION: select detection information
  - 取值/补充：CPU_CACHE_ERROR_BANK: select error information
**返回值：**
- value

定义位置：[gd32h73x_75x_syscfg.h:633](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L633)；[gd32h73x_75x_syscfg.c:659](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L659)。

### `syscfg_brownout_reset_threshold_level_get`

```c
uint32_t syscfg_brownout_reset_threshold_level_get(void);
```

**说明：** get brownout reset threshold level (API_ID(0x0017U))
**返回值：**
- BOR level
**注记：**
- BOR_OFF: no BOR function
- BOR_THRESHOLD_VAL1: BOR threshold value 1
- BOR_THRESHOLD_VAL2: BOR threshold value 2
- BOR_THRESHOLD_VAL3: BOR threshold value 3

定义位置：[gd32h73x_75x_syscfg.h:635](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L635)；[gd32h73x_75x_syscfg.c:705](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_syscfg.c#L705)。

## 宏、寄存器与常量

共 300 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `SYSCFG` | `SYSCFG_BASE` | SYSCFG base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L41) |
| `SYSCFG_PMCFG` | `REG32(SYSCFG + 0x00000004U)` | SYSCFG peripheral mode configuration register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L44) |
| `SYSCFG_EXTISS0` | `REG32(SYSCFG + 0x00000008U)` | EXTI sources selection register 0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L45) |
| `SYSCFG_EXTISS1` | `REG32(SYSCFG + 0x0000000CU)` | EXTI sources selection register 1 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L46) |
| `SYSCFG_EXTISS2` | `REG32(SYSCFG + 0x00000010U)` | EXTI sources selection register 2 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L47) |
| `SYSCFG_EXTISS3` | `REG32(SYSCFG + 0x00000014U)` | EXTI sources selection register 3 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L48) |
| `SYSCFG_LKCTL` | `REG32(SYSCFG + 0x00000018U)` | SYSCFG lock control register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L49) |
| `SYSCFG_CPSCTL` | `REG32(SYSCFG + 0x00000020U)` | SYSCFG I/O compensation control register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L50) |
| `SYSCFG_CPSCCCFG` | `REG32(SYSCFG + 0x00000028U)` | SYSCFG I/O compensation cell code configuration | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L51) |
| `SYSCFG_TIMERCISEL0` | `REG32(SYSCFG + 0x00000034U)` | SYSCFG timer input selection register 0 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L52) |
| `SYSCFG_TIMERCISEL1` | `REG32(SYSCFG + 0x00000038U)` | SYSCFG timer input selection register 1 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L53) |
| `SYSCFG_TIMERCISEL2` | `REG32(SYSCFG + 0x0000003CU)` | SYSCFG timer input selection register 2 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L54) |
| `SYSCFG_TIMERCISEL3` | `REG32(SYSCFG + 0x00000040U)` | SYSCFG timer input selection register 3 | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L55) |
| `SYSCFG_TIMERCISEL4` | `REG32(SYSCFG + 0x00000044U)` | SYSCFG timer input selection register 4 | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L56) |
| `SYSCFG_TIMERCISEL5` | `REG32(SYSCFG + 0x00000048U)` | SYSCFG timer input selection register 5 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L57) |
| `SYSCFG_TIMERCISEL6` | `REG32(SYSCFG + 0x0000004CU)` | SYSCFG timer input selection register 6 | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L58) |
| `SYSCFG_CPUICAC` | `REG32(SYSCFG + 0x00000054U)` | SYSCFG CPU icache error status register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L59) |
| `SYSCFG_CPUDCAC` | `REG32(SYSCFG + 0x00000058U)` | SYSCFG CPU dcache error status register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L60) |
| `SYSCFG_FPUINTEN` | `REG32(SYSCFG + 0x0000005CU)` | SYSCFG FPU interrupt enable register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L61) |
| `SYSCFG_SRAMCFG0` | `REG32(SYSCFG + 0x00000064U)` | SYSCFG SRAM configuration register 0 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L62) |
| `SYSCFG_SRAMCFG1` | `REG32(SYSCFG + 0x00000068U)` | SYSCFG SRAM configuration register 1 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L63) |
| `SYSCFG_USERCFG` | `REG32(SYSCFG + 0x00000300U)` | SYSCFG user configuration register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L64) |
| `SYSCFG_PMCFG_I2C0FMPEN` | `BIT(0)` | I2C0 fast mode plus enable | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L67) |
| `SYSCFG_PMCFG_I2C1FMPEN` | `BIT(1)` | I2C1 fast mode plus enable | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L68) |
| `SYSCFG_PMCFG_I2C2FMPEN` | `BIT(2)` | I2C2 fast mode plus enable | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L69) |
| `SYSCFG_PMCFG_I2C3FMPEN` | `BIT(3)` | I2C3 fast mode plus enable | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L70) |
| `SYSCFG_PMCFG_PB6FMPEN` | `BIT(4)` | I2C fast mode plus on PB6 pin enable | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L71) |
| `SYSCFG_PMCFG_PB7FMPEN` | `BIT(5)` | I2C fast mode plus on PB7 pin enable | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L72) |
| `SYSCFG_PMCFG_PB8FMPEN` | `BIT(6)` | I2C fast mode plus on PB8 pin enable | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L73) |
| `SYSCFG_PMCFG_PB9FMPEN` | `BIT(7)` | I2C fast mode plus on PB9 pin enable | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L74) |
| `SYSCFG_PMCFG_ENET1_PHY_SEL` | `BIT(22)` | Ethernet1 PHY interface selection | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L75) |
| `SYSCFG_PMCFG_ENET0_PHY_SEL` | `BIT(23)` | Ethernet0 PHY interface selection | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L76) |
| `SYSCFG_PMCFG_PA0SWON` | `BIT(24)` | PA0 switch open | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L77) |
| `SYSCFG_PMCFG_PA1SWON` | `BIT(25)` | PA1 switch open | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L78) |
| `SYSCFG_PMCFG_PC2SWON` | `BIT(26)` | PC2 switch open | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L79) |
| `SYSCFG_PMCFG_PC3SWON` | `BIT(27)` | PC3 switch open | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L80) |
| `SYSCFG_EXTISS0_EXTI0_SS` | `BITS(0,3)` | EXTI 0 configuration | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L83) |
| `SYSCFG_EXTISS0_EXTI1_SS` | `BITS(4,7)` | EXTI 1 configuration | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L84) |
| `SYSCFG_EXTISS0_EXTI2_SS` | `BITS(8,11)` | EXTI 2 configuration | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L85) |
| `SYSCFG_EXTISS0_EXTI3_SS` | `BITS(12,15)` | EXTI 3 configuration | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L86) |
| `SYSCFG_EXTISS1_EXTI4_SS` | `BITS(0,3)` | EXTI 4 configuration | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L89) |
| `SYSCFG_EXTISS1_EXTI5_SS` | `BITS(4,7)` | EXTI 5 configuration | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L90) |
| `SYSCFG_EXTISS1_EXTI6_SS` | `BITS(8,11)` | EXTI 6 configuration | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L91) |
| `SYSCFG_EXTISS1_EXTI7_SS` | `BITS(12,15)` | EXTI 7 configuration | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L92) |
| `SYSCFG_EXTISS2_EXTI8_SS` | `BITS(0,3)` | EXTI 8 configuration | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L95) |
| `SYSCFG_EXTISS2_EXTI9_SS` | `BITS(4,7)` | EXTI 9 configuration | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L96) |
| `SYSCFG_EXTISS2_EXTI10_SS` | `BITS(8,11)` | EXTI 10 configuration | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L97) |
| `SYSCFG_EXTISS2_EXTI11_SS` | `BITS(12,15)` | EXTI 11 configuration | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L98) |
| `SYSCFG_EXTISS3_EXTI12_SS` | `BITS(0,3)` | EXTI 12 configuration | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L101) |
| `SYSCFG_EXTISS3_EXTI13_SS` | `BITS(4,7)` | EXTI 13 configuration | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L102) |
| `SYSCFG_EXTISS3_EXTI14_SS` | `BITS(8,11)` | EXTI 14 configuration | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L103) |
| `SYSCFG_EXTISS3_EXTI15_SS` | `BITS(12,15)` | EXTI 15 configuration | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L104) |
| `SYSCFG_LKCTL_LVD_LOCK` | `BIT(2)` | programmable voltage detector lockup | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L107) |
| `SYSCFG_LKCTL_CPU_LOCK` | `BIT(6)` | CPU lockup | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L108) |
| `SYSCFG_LKCTL_BKPRAM_LOCK` | `BIT(7)` | Region 2 backup SRAM ECC double error lockup | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L109) |
| `SYSCFG_LKCTL_SRAM1_LOCK` | `BIT(11)` | Region 1 SRAM1 ECC double error lockup | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L110) |
| `SYSCFG_LKCTL_SRAM0_LOCK` | `BIT(12)` | Region 1 SRAM0 ECC double error lockup | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L111) |
| `SYSCFG_LKCTL_DTCM_LOCK` | `BIT(13)` | Region 0 DTCM ECC double error lock | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L112) |
| `SYSCFG_LKCTL_ITCM_LOCK` | `BIT(14)` | Region 0 ITCM-RAM ECC double error lock | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L113) |
| `SYSCFG_LKCTL_AXIRAM_LOCK` | `BIT(15)` | Region 0 AXI-SRAM ECC double error lock | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L114) |
| `SYSCFG_CPSCTL_CPS_EN` | `BIT(0)` | I/O compensation cell enable | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L117) |
| `SYSCFG_CPSCTL_CPS_RDY` | `BIT(8)` | Compensation cell ready flag | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L118) |
| `SYSCFG_CPSCTL_IOSPDOP` | `BIT(16)` | I/O speed optimization, high-speed at low-voltage | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L119) |
| `SYSCFG_CPSCTL_IOLV` | `BIT(23)` | I/O in low voltage state | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L120) |
| `SYSCFG_CPSCCCFG_NCPSCC` | `BITS(0,3)` | NMOS compensation cell code | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L123) |
| `SYSCFG_CPSCCCFG_PCPSCC` | `BITS(4,7)` | PMOS compensation cell code | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L124) |
| `SYSCFG_TIMER7_CI0_SEL` | `BITS(0,3)` | selects TIMER7_CI0 input | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L127) |
| `SYSCFG_TIMER7_CI1_SEL` | `BITS(4,7)` | selects TIMER7_CI1 input | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L128) |
| `SYSCFG_TIMER7_CI2_SEL` | `BITS(8,11)` | selects TIMER7_CI2 input | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L129) |
| `SYSCFG_TIMER7_CI3_SEL` | `BITS(12,15)` | selects TIMER7_CI3 input | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L130) |
| `SYSCFG_TIMER0_CI0_SEL` | `BITS(16,19)` | selects TIMER0_CI0 input | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L131) |
| `SYSCFG_TIMER0_CI1_SEL` | `BITS(20,23)` | selects TIMER0_CI1 input | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L132) |
| `SYSCFG_TIMER0_CI2_SEL` | `BITS(24,27)` | selects TIMER0_CI2 input | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L133) |
| `SYSCFG_TIMER0_CI3_SEL` | `BITS(28,31)` | selects TIMER0_CI3 input | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L134) |
| `SYSCFG_TIMER2_CI0_SEL` | `BITS(0,3)` | selects TIMER2_CI0 input | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L137) |
| `SYSCFG_TIMER2_CI1_SEL` | `BITS(4,7)` | selects TIMER2_CI1 input | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L138) |
| `SYSCFG_TIMER2_CI2_SEL` | `BITS(8,11)` | selects TIMER2_CI2 input | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L139) |
| `SYSCFG_TIMER2_CI3_SEL` | `BITS(12,15)` | selects TIMER2_CI3 input | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L140) |
| `SYSCFG_TIMER1_CI0_SEL` | `BITS(16,19)` | selects TIMER1_CI0 input | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L141) |
| `SYSCFG_TIMER1_CI1_SEL` | `BITS(20,23)` | selects TIMER1_CI1 input | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L142) |
| `SYSCFG_TIMER1_CI2_SEL` | `BITS(24,27)` | selects TIMER1_CI2 input | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L143) |
| `SYSCFG_TIMER1_CI3_SEL` | `BITS(28,31)` | selects TIMER1_CI3 input | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L144) |
| `SYSCFG_TIMER4_CI0_SEL` | `BITS(0,3)` | selects TIMER4_CI0 input | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L147) |
| `SYSCFG_TIMER4_CI1_SEL` | `BITS(4,7)` | selects TIMER4_CI1 input | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L148) |
| `SYSCFG_TIMER4_CI2_SEL` | `BITS(8,11)` | selects TIMER4_CI2 input | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L149) |
| `SYSCFG_TIMER4_CI3_SEL` | `BITS(12,15)` | selects TIMER4_CI3 input | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L150) |
| `SYSCFG_TIMER3_CI0_SEL` | `BITS(16,19)` | selects TIMER3_CI0 input | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L151) |
| `SYSCFG_TIMER3_CI1_SEL` | `BITS(20,23)` | selects TIMER3_CI1 input | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L152) |
| `SYSCFG_TIMER3_CI2_SEL` | `BITS(24,27)` | selects TIMER3_CI2 input | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L153) |
| `SYSCFG_TIMER3_CI3_SEL` | `BITS(28,31)` | selects TIMER3_CI3 input | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L154) |
| `SYSCFG_TIMER23_CI0_SEL` | `BITS(0,3)` | selects TIMER23_CI0 input | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L157) |
| `SYSCFG_TIMER23_CI1_SEL` | `BITS(4,7)` | selects TIMER23_CI1 input | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L158) |
| `SYSCFG_TIMER23_CI2_SEL` | `BITS(8,11)` | selects TIMER23_CI2 input | \[159\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L159) |
| `SYSCFG_TIMER23_CI3_SEL` | `BITS(12,15)` | selects TIMER23_CI3 input | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L160) |
| `SYSCFG_TIMER22_CI0_SEL` | `BITS(16,19)` | selects TIMER22_CI0 input | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L161) |
| `SYSCFG_TIMER22_CI1_SEL` | `BITS(20,23)` | selects TIMER22_CI1 input | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L162) |
| `SYSCFG_TIMER22_CI2_SEL` | `BITS(24,27)` | selects TIMER22_CI2 input | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L163) |
| `SYSCFG_TIMER22_CI3_SEL` | `BITS(28,31)` | selects TIMER22_CI3 input | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L164) |
| `SYSCFG_TIMER31_CI0_SEL` | `BITS(0,3)` | selects TIMER31_CI0 input | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L167) |
| `SYSCFG_TIMER31_CI1_SEL` | `BITS(4,7)` | selects TIMER31_CI1 input | \[168\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L168) |
| `SYSCFG_TIMER31_CI2_SEL` | `BITS(8,11)` | selects TIMER31_CI2 input | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L169) |
| `SYSCFG_TIMER31_CI3_SEL` | `BITS(12,15)` | selects TIMER31_CI3 input | \[170\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L170) |
| `SYSCFG_TIMER30_CI0_SEL` | `BITS(16,19)` | selects TIMER30_CI0 input | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L171) |
| `SYSCFG_TIMER30_CI1_SEL` | `BITS(20,23)` | selects TIMER30_CI1 input | \[172\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L172) |
| `SYSCFG_TIMER30_CI2_SEL` | `BITS(24,27)` | selects TIMER30_CI2 input | \[173\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L173) |
| `SYSCFG_TIMER30_CI3_SEL` | `BITS(28,31)` | selects TIMER30_CI3 input | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L174) |
| `SYSCFG_TIMER14_CI0_SEL` | `BITS(0,3)` | selects TIMER14_CI0 input | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L177) |
| `SYSCFG_TIMER14_CI1_SEL` | `BITS(4,7)` | selects TIMER14_CI1 input | \[178\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L178) |
| `SYSCFG_TIMER40_CI0_SEL` | `BITS(8,11)` | selects TIMER40_CI0 input | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L179) |
| `SYSCFG_TIMER40_CI1_SEL` | `BITS(12,15)` | selects TIMER40_CI1 input | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L180) |
| `SYSCFG_TIMER41_CI0_SEL` | `BITS(16,19)` | selects TIMER41_CI0 input | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L181) |
| `SYSCFG_TIMER41_CI1_SEL` | `BITS(20,23)` | selects TIMER41_CI1 input | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L182) |
| `SYSCFG_TIMER42_CI0_SEL` | `BITS(24,27)` | selects TIMER42_CI0 input | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L183) |
| `SYSCFG_TIMER42_CI1_SEL` | `BITS(28,31)` | selects TIMER42_CI1 input | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L184) |
| `SYSCFG_TIMER15_CI0_SEL` | `BITS(0,3)` | selects TIMER15_CI0 input | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L187) |
| `SYSCFG_TIMER16_CI0_SEL` | `BITS(4,7)` | selects TIMER16_CI0 input | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L188) |
| `SYSCFG_TIMER43_CI0_SEL` | `BITS(8,11)` | selects TIMER43_CI0 input | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L189) |
| `SYSCFG_TIMER43_CI1_SEL` | `BITS(12,15)` | selects TIMER43_CI1 input | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L190) |
| `SYSCFG_TIMER44_CI0_SEL` | `BITS(16,19)` | selects TIMER44_CI0 input | \[191\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L191) |
| `SYSCFG_TIMER44_CI1_SEL` | `BITS(20,23)` | selects TIMER44_CI1 input | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L192) |
| `SYSCFG_CPUICAC_CPU_ICERR` | `BITS(6,27)` | CPU ICACHE error bank information | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L195) |
| `SYSCFG_CPUICAC_CPU_ICDET` | `BITS(28,31)` | CPU ICACHE error detection information | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L196) |
| `SYSCFG_CPUDCAC_CPU_DCERR` | `BITS(6,27)` | CPU DCACHE error bank information | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L199) |
| `SYSCFG_CPUDCAC_CPU_DCDET` | `BITS(28,31)` | CPU DCACHE error detection information | \[200\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L200) |
| `SYSCFG_FPUINTEN_IOPIE` | `BIT(0)` | invalid operation interrupt enable | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L203) |
| `SYSCFG_FPUINTEN_DZIE` | `BIT(1)` | divide-by-zero interrupt enable | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L204) |
| `SYSCFG_FPUINTEN_UFIE` | `BIT(2)` | underflow interrupt enable | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L205) |
| `SYSCFG_FPUINTEN_OVFIE` | `BIT(3)` | overflow interrupt enable | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L206) |
| `SYSCFG_FPUINTEN_IDIE` | `BIT(4)` | input abnormal interrupt enable | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L207) |
| `SYSCFG_FPUINTEN_IXIE` | `BIT(5)` | inexact interrupt enable | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L208) |
| `SYSCFG_SRAMCFG0_SECURE_SRAM_SIZE` | `BITS(0,1)` | size of secure sram | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L211) |
| `SYSCFG_SRAMCFG1_TCM_WAITSTATE` | `BIT(0)` | TCM wait state configuration | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L214) |
| `SYSCFG_TIMERCFG_TSCFG0` | `BITS(0,4)` | TIMER trigger selection | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L217) |
| `SYSCFG_TIMERCFG_TSCFG1` | `BITS(5,9)` | TIMER trigger selection | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L218) |
| `SYSCFG_TIMERCFG_TSCFG2` | `BITS(10,14)` | TIMER trigger selection | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L219) |
| `SYSCFG_TIMERCFG_TSCFG3` | `BITS(16,20)` | TIMER trigger selection | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L220) |
| `SYSCFG_TIMERCFG_TSCFG4` | `BITS(21,25)` | TIMER trigger selection | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L221) |
| `SYSCFG_TIMERCFG_TSCFG5` | `BITS(26,30)` | TIMER trigger selection | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L222) |
| `SYSCFG_TIMERCFG_TSCFG6` | `BITS(0,4)` | TIMER trigger selection | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L223) |
| `SYSCFG_TIMERCFG_TSCFG7` | `BITS(5,9)` | TIMER trigger selection | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L224) |
| `SYSCFG_TIMERCFG_TSCFG8` | `BITS(10,14)` | TIMER trigger selection | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L225) |
| `SYSCFG_TIMERCFG_TSCFG9` | `BITS(16,20)` | TIMER trigger selection | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L226) |
| `SYSCFG_TIMERCFG_TSCFG10` | `BITS(21,25)` | TIMER trigger selection | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L227) |
| `SYSCFG_TIMERCFG_TSCFG11` | `BITS(26,30)` | TIMER trigger selection | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L228) |
| `SYSCFG_TIMERCFG_TSCFG12` | `BITS(0,4)` | TIMER trigger selection | \[229\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L229) |
| `SYSCFG_TIMERCFG_TSCFG13` | `BITS(5,9)` | TIMER trigger selection | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L230) |
| `SYSCFG_TIMERCFG_TSCFG14` | `BITS(10,14)` | TIMER trigger selection | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L231) |
| `SYSCFG_USERCFG_BOR_TH` | `BITS(0,1)` | BOR threshold status bits | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L234) |
| `SYSCFG_USERCFG_BOOT_MODE` | `BITS(4,6)` | BOOT mode | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L235) |
| `SYSCFG_I2C0_FMP` | `SYSCFG_PMCFG_I2C0FMPEN` | I2C0 fast mode plus | \[239\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L239) |
| `SYSCFG_I2C1_FMP` | `SYSCFG_PMCFG_I2C1FMPEN` | I2C1 fast mode plus | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L240) |
| `SYSCFG_I2C2_FMP` | `SYSCFG_PMCFG_I2C2FMPEN` | I2C2 fast mode plus | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L241) |
| `SYSCFG_I2C3_FMP` | `SYSCFG_PMCFG_I2C3FMPEN` | I2C3 fast mode plus | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L242) |
| `SYSCFG_I2C_FMP_PB6` | `SYSCFG_PMCFG_PB6FMPEN` | I2C fast mode plus on PB6 pin | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L243) |
| `SYSCFG_I2C_FMP_PB7` | `SYSCFG_PMCFG_PB7FMPEN` | I2C fast mode plus on PB7 pin | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L244) |
| `SYSCFG_I2C_FMP_PB8` | `SYSCFG_PMCFG_PB8FMPEN` | I2C fast mode plus on PB8 pin | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L245) |
| `SYSCFG_I2C_FMP_PB9` | `SYSCFG_PMCFG_PB9FMPEN` | I2C fast mode plus on PB9 pin | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L246) |
| `SYSCFG_PA0_ANALOG_SWITCH` | `SYSCFG_PMCFG_PA0SWON` | PA0 analog switch | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L249) |
| `SYSCFG_PA1_ANALOG_SWITCH` | `SYSCFG_PMCFG_PA1SWON` | PA1 analog switch | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L250) |
| `SYSCFG_PC2_ANALOG_SWITCH` | `SYSCFG_PMCFG_PC2SWON` | PC2 analog switch | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L251) |
| `SYSCFG_PC3_ANALOG_SWITCH` | `SYSCFG_PMCFG_PC3SWON` | PC3 analog switch | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L252) |
| `SYSCFG_ENET_PHY_MII` | `((uint32_t)0x00000000U)` | Ethernet PHY interface | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L255) |
| `SYSCFG_ENET_PHY_RMII` | `((uint32_t)0x00000001U)` | Ethernet PHY interface | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L256) |
| `ENET0_MEDIA_INTERFACE(regval)` | `(SYSCFG_PMCFG_ENET0_PHY_SEL & ((uint32_t)(regval) << 23U))` | — | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L259) |
| `ENET1_MEDIA_INTERFACE(regval)` | `(SYSCFG_PMCFG_ENET1_PHY_SEL & ((uint32_t)(regval) << 22U))` | — | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L261) |
| `EXTISS0` | `((uint8_t)0x00U)` | EXTI source select register 0 | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L264) |
| `EXTISS1` | `((uint8_t)0x01U)` | EXTI source select register 1 | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L265) |
| `EXTISS2` | `((uint8_t)0x02U)` | EXTI source select register 2 | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L266) |
| `EXTISS3` | `((uint8_t)0x03U)` | EXTI source select register 3 | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L267) |
| `EXTI_SS_MASK` | `BITS(0,3)` | EXTI source select mask | \[270\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L270) |
| `EXTI_SS_JSTEP` | `((uint8_t)(0x04U))` | EXTI source select jumping step | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L273) |
| `EXTI_SS_MSTEP(pin)` | `(EXTI_SS_JSTEP * ((pin) % EXTI_SS_JSTEP))` | EXTI source select moving step | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L276) |
| `EXTI_SOURCE_GPIOA` | `((uint8_t)0x00U)` | EXTI GPIOA configuration | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L279) |
| `EXTI_SOURCE_GPIOB` | `((uint8_t)0x01U)` | EXTI GPIOB configuration | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L280) |
| `EXTI_SOURCE_GPIOC` | `((uint8_t)0x02U)` | EXTI GPIOC configuration | \[281\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L281) |
| `EXTI_SOURCE_GPIOD` | `((uint8_t)0x03U)` | EXTI GPIOD configuration | \[282\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L282) |
| `EXTI_SOURCE_GPIOE` | `((uint8_t)0x04U)` | EXTI GPIOE configuration | \[283\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L283) |
| `EXTI_SOURCE_GPIOF` | `((uint8_t)0x05U)` | EXTI GPIOF configuration | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L284) |
| `EXTI_SOURCE_GPIOG` | `((uint8_t)0x06U)` | EXTI GPIOG configuration | \[285\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L285) |
| `EXTI_SOURCE_GPIOH` | `((uint8_t)0x07U)` | EXTI GPIOH configuration | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L286) |
| `EXTI_SOURCE_GPIOJ` | `((uint8_t)0x09U)` | EXTI GPIOJ configuration | \[287\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L287) |
| `EXTI_SOURCE_GPIOK` | `((uint8_t)0x0AU)` | EXTI GPIOK configuration | \[288\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L288) |
| `EXTI_SOURCE_PIN0` | `((uint8_t)0x00U)` | EXTI GPIO pin0 configuration | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L291) |
| `EXTI_SOURCE_PIN1` | `((uint8_t)0x01U)` | EXTI GPIO pin1 configuration | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L292) |
| `EXTI_SOURCE_PIN2` | `((uint8_t)0x02U)` | EXTI GPIO pin2 configuration | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L293) |
| `EXTI_SOURCE_PIN3` | `((uint8_t)0x03U)` | EXTI GPIO pin3 configuration | \[294\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L294) |
| `EXTI_SOURCE_PIN4` | `((uint8_t)0x04U)` | EXTI GPIO pin4 configuration | \[295\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L295) |
| `EXTI_SOURCE_PIN5` | `((uint8_t)0x05U)` | EXTI GPIO pin5 configuration | \[296\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L296) |
| `EXTI_SOURCE_PIN6` | `((uint8_t)0x06U)` | EXTI GPIO pin6 configuration | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L297) |
| `EXTI_SOURCE_PIN7` | `((uint8_t)0x07U)` | EXTI GPIO pin7 configuration | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L298) |
| `EXTI_SOURCE_PIN8` | `((uint8_t)0x08U)` | EXTI GPIO pin8 configuration | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L299) |
| `EXTI_SOURCE_PIN9` | `((uint8_t)0x09U)` | EXTI GPIO pin9 configuration | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L300) |
| `EXTI_SOURCE_PIN10` | `((uint8_t)0x0AU)` | EXTI GPIO pin10 configuration | \[301\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L301) |
| `EXTI_SOURCE_PIN11` | `((uint8_t)0x0BU)` | EXTI GPIO pin11 configuration | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L302) |
| `EXTI_SOURCE_PIN12` | `((uint8_t)0x0CU)` | EXTI GPIO pin12 configuration | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L303) |
| `EXTI_SOURCE_PIN13` | `((uint8_t)0x0DU)` | EXTI GPIO pin13 configuration | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L304) |
| `EXTI_SOURCE_PIN14` | `((uint8_t)0x0EU)` | EXTI GPIO pin14 configuration | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L305) |
| `EXTI_SOURCE_PIN15` | `((uint8_t)0x0FU)` | EXTI GPIO pin15 configuration | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L306) |
| `PMOS_COMPENSATION` | `((uint8_t)0x00U)` | PMOS compensation | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L309) |
| `NMOS_COMPENSATION` | `((uint8_t)0x01U)` | NMOS compensation | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L310) |
| `TIMERCISEL0` | `((uint8_t)0x00U)` | TIMER input select register 0 | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L313) |
| `TIMERCISEL1` | `((uint8_t)0x01U)` | TIMER input select register 1 | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L314) |
| `TIMERCISEL2` | `((uint8_t)0x02U)` | TIMER input select register 2 | \[315\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L315) |
| `TIMERCISEL3` | `((uint8_t)0x03U)` | TIMER input select register 3 | \[316\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L316) |
| `TIMERCISEL4` | `((uint8_t)0x04U)` | TIMER input select register 4 | \[317\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L317) |
| `TIMERCISEL5` | `((uint8_t)0x05U)` | TIMER input select register 5 | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L318) |
| `TIMERCISEL6` | `((uint8_t)0x06U)` | TIMER input select register 6 | \[319\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L319) |
| `TIMER_REGIDX_BIT(regidx, bitpos, value)` | `(((uint32_t)(regidx) << 24U) \| (uint32_t)((bitpos) << 16U) \| ((uint32_t)(value)))` | — | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L322) |
| `TIMER_REG_INDEX(val)` | `(((uint32_t)(val) & 0xFF000000U) >> 24U)` | — | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L324) |
| `TIMER_BIT_POS(val)` | `(((uint32_t)(val) & 0x00FF0000U) >> 16U)` | — | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L325) |
| `TIMER_SEL_VAL(val)` | `((uint32_t)(val) & 0x000000FFU)` | — | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L326) |
| `TIMER_SMCFG_TRGSEL_NONE` | `((uint8_t)0x00U)` | trigger input is none | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L464) |
| `TIMER_SMCFG_TRGSEL_ITI0` | `((uint8_t)0x01U)` | internal trigger 0 | \[465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L465) |
| `TIMER_SMCFG_TRGSEL_ITI1` | `((uint8_t)0x02U)` | internal trigger 1 | \[466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L466) |
| `TIMER_SMCFG_TRGSEL_ITI2` | `((uint8_t)0x03U)` | internal trigger 2 | \[467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L467) |
| `TIMER_SMCFG_TRGSEL_ITI3` | `((uint8_t)0x04U)` | internal trigger 3 | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L468) |
| `TIMER_SMCFG_TRGSEL_CI0F_ED` | `((uint8_t)0x05U)` | TI0 edge detector | \[469\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L469) |
| `TIMER_SMCFG_TRGSEL_CI0FE0` | `((uint8_t)0x06U)` | filtered TIMER input 0 | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L470) |
| `TIMER_SMCFG_TRGSEL_CI1FE1` | `((uint8_t)0x07U)` | filtered TIMER input 1 | \[471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L471) |
| `TIMER_SMCFG_TRGSEL_ETIFP` | `((uint8_t)0x08U)` | external trigger | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L472) |
| `TIMER_SMCFG_TRGSEL_CI2FE2` | `((uint8_t)0x09U)` | filtered TIMER input 2 | \[473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L473) |
| `TIMER_SMCFG_TRGSEL_CI3FE3` | `((uint8_t)0x0AU)` | filtered TIMER input 3 | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L474) |
| `TIMER_SMCFG_TRGSEL_MCI0FEM0` | `((uint8_t)0x0BU)` | filtered output of multi mode channel 0 | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L475) |
| `TIMER_SMCFG_TRGSEL_MCI1FEM1` | `((uint8_t)0x0CU)` | filtered output of multi mode channel 1 | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L476) |
| `TIMER_SMCFG_TRGSEL_MCI2FEM2` | `((uint8_t)0x0DU)` | filtered output of multi mode channel 2 | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L477) |
| `TIMER_SMCFG_TRGSEL_MCI3FEM3` | `((uint8_t)0x0EU)` | filtered output of multi mode channel 3 | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L478) |
| `TIMER_SMCFG_TRGSEL_ITI12` | `((uint8_t)0x11U)` | internal trigger input 12 | \[479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L479) |
| `TIMER_SMCFG_TRGSEL_ITI13` | `((uint8_t)0x12U)` | internal trigger input 13 | \[480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L480) |
| `TIMER_SMCFG_TRGSEL_ITI14` | `((uint8_t)0x13U)` | internal trigger input 14 | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L481) |
| `TIMER_L0_SMCFG_TRGSEL_ITI4` | `((uint8_t)0x09U)` | internal trigger 4 for General-L0 timer | \[482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L482) |
| `TIMER_L0_SMCFG_TRGSEL_ITI5` | `((uint8_t)0x0AU)` | internal trigger 5 for General-L0 timer | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L483) |
| `TIMER_L0_SMCFG_TRGSEL_ITI7` | `((uint8_t)0x0CU)` | internal trigger 7 for General-L0 timer | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L484) |
| `TIMER_L0_SMCFG_TRGSEL_ITI9` | `((uint8_t)0x0EU)` | internal trigger 9 for General-L0 timer | \[485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L485) |
| `TIMER_L0_SMCFG_TRGSEL_ITI10` | `((uint8_t)0x0FU)` | internal trigger 10 for General-L0 timer | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L486) |
| `TIMER_L0_SMCFG_TRGSEL_ITI11` | `((uint8_t)0x10U)` | internal trigger 11 for General-L0 timer | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L487) |
| `TIMER_QUAD_DECODER_MODE0` | `((uint8_t)0x00U)` | quadrature decoder mode 0 | \[490\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L490) |
| `TIMER_QUAD_DECODER_MODE1` | `((uint8_t)0x01U)` | quadrature decoder mode 1 | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L491) |
| `TIMER_QUAD_DECODER_MODE2` | `((uint8_t)0x02U)` | quadrature decoder mode 2 | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L492) |
| `TIMER_SLAVE_MODE_RESTART` | `((uint8_t)0x03U)` | restart mode | \[493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L493) |
| `TIMER_SLAVE_MODE_PAUSE` | `((uint8_t)0x04U)` | pause mode | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L494) |
| `TIMER_SLAVE_MODE_EVENT` | `((uint8_t)0x05U)` | event mode | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L495) |
| `TIMER_SLAVE_MODE_EXTERNAL0` | `((uint8_t)0x06U)` | external clock mode 0 | \[496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L496) |
| `TIMER_SLAVE_MODE_RESTART_EVENT` | `((uint8_t)0x07U)` | restart + event mode | \[497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L497) |
| `TIMER_NONQUAD_DECODER_MODE0` | `((uint8_t)0x08U)` | non-quadrature decoder mode 0 | \[498\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L498) |
| `TIMER_NONQUAD_DECODER_MODE1` | `((uint8_t)0x09U)` | non-quadrature decoder mode 1 | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L499) |
| `TIMER_SLAVE_MODE_DISABLE` | `((uint8_t)0x0FU)` | slave mode disable | \[500\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L500) |
| `SYSCFG_TIMERCFG0(syscfg_timerx)` | `REG32(SYSCFG + 0x100U + (syscfg_timerx) * 0x0CU)` | TIMERx configuration register | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L502) |
| `SYSCFG_TIMERCFG1(syscfg_timerx)` | `REG32(SYSCFG + 0x104U + (syscfg_timerx) * 0x0CU)` | TIMERx configuration register | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L503) |
| `SYSCFG_TIMERCFG2(syscfg_timerx)` | `REG32(SYSCFG + 0x108U + (syscfg_timerx) * 0x0CU)` | TIMERx configuration register | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L504) |
| `SYSCFG_TIMER0` | `((uint8_t)0x00U)` | SYSCFG TIMER0 | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L506) |
| `SYSCFG_TIMER1` | `((uint8_t)0x01U)` | SYSCFG TIMER1 | \[507\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L507) |
| `SYSCFG_TIMER2` | `((uint8_t)0x02U)` | SYSCFG TIMER2 | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L508) |
| `SYSCFG_TIMER3` | `((uint8_t)0x03U)` | SYSCFG TIMER3 | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L509) |
| `SYSCFG_TIMER4` | `((uint8_t)0x04U)` | SYSCFG TIMER4 | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L510) |
| `SYSCFG_TIMER7` | `((uint8_t)0x05U)` | SYSCFG TIMER7 | \[511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L511) |
| `SYSCFG_TIMER14` | `((uint8_t)0x06U)` | SYSCFG TIMER14 | \[512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L512) |
| `SYSCFG_TIMER22` | `((uint8_t)0x07U)` | SYSCFG TIMER22 | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L513) |
| `SYSCFG_TIMER23` | `((uint8_t)0x08U)` | SYSCFG TIMER23 | \[514\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L514) |
| `SYSCFG_TIMER30` | `((uint8_t)0x09U)` | SYSCFG TIMER30 | \[515\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L515) |
| `SYSCFG_TIMER31` | `((uint8_t)0x0AU)` | SYSCFG TIMER31 | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L516) |
| `SYSCFG_TIMER40` | `((uint8_t)0x0BU)` | SYSCFG TIMER40 | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L517) |
| `SYSCFG_TIMER41` | `((uint8_t)0x0CU)` | SYSCFG TIMER41 | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L518) |
| `SYSCFG_TIMER42` | `((uint8_t)0x0DU)` | SYSCFG TIMER42 | \[519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L519) |
| `SYSCFG_TIMER43` | `((uint8_t)0x0EU)` | SYSCFG TIMER43 | \[520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L520) |
| `SYSCFG_TIMER44` | `((uint8_t)0x0FU)` | SYSCFG TIMER44 | \[521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L521) |
| `TIMER_IS_MASK` | `BITS(0,3)` | TIMER source select mask | \[524\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L524) |
| `ICACHE_STATUS` | `((uint32_t)0x00000000U)` | select ICACHE | \[527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L527) |
| `DCACHE_STATUS` | `((uint32_t)0x00000001U)` | select DCACHE | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L528) |
| `CPU_CACHE_ERROR_DETECTION` | `((uint32_t)0x00000000U)` | select detection information | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L531) |
| `CPU_CACHE_ERROR_BANK` | `((uint32_t)0x00000001U)` | select error information | \[532\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L532) |
| `SECURE_SRAM_SIZE_0KB` | `((uint32_t)0x00000000U)` | secure SRAM size is 0KB | \[535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L535) |
| `SECURE_SRAM_SIZE_32KB` | `((uint32_t)0x00000001U)` | secure SRAM size is 32KB | \[536\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L536) |
| `SECURE_SRAM_SIZE_64KB` | `((uint32_t)0x00000002U)` | secure SRAM size is 64KB | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L537) |
| `SECURE_SRAM_SIZE_128KB` | `((uint32_t)0x00000003U)` | secure SRAM size is 128KB | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L538) |
| `SYSCFG_IO_COMPENSATION_ENABLE` | `((uint32_t)0x00000001U)` | I/O compensation cell enable | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L541) |
| `SYSCFG_IO_COMPENSATION_DISABLE` | `((uint32_t)0x00000000U)` | I/O compensation cell disable | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L542) |
| `SYSCFG_LVD_LOCKUP` | `SYSCFG_LKCTL_LVD_LOCK` | LVD signal connected | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L545) |
| `SYSCFG_CPU_LOCKUP` | `SYSCFG_LKCTL_CPU_LOCK` | CPU lockup signal connected | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L546) |
| `SYSCFG_BKPRAM_LOCKUP` | `SYSCFG_LKCTL_BKPRAM_LOCK` | Region 2 backup SRAM ECC double error signal connected | \[547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L547) |
| `SYSCFG_SRAM1_LOCKUP` | `SYSCFG_LKCTL_SRAM1_LOCK` | Region 1 SRAM1 ECC double error signal connected | \[548\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L548) |
| `SYSCFG_SRAM0_LOCKUP` | `SYSCFG_LKCTL_SRAM0_LOCK` | Region 1 SRAM0 ECC double error signal connected | \[549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L549) |
| `SYSCFG_DTCM_LOCKUP` | `SYSCFG_LKCTL_DTCM_LOCK` | Region 0 DTCM ECC double error signal connected | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L550) |
| `SYSCFG_ITCM_LOCKUP` | `SYSCFG_LKCTL_ITCM_LOCK` | Region 0 ITCM-RAM ECC double error signal connected | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L551) |
| `SYSCFG_AXIRAM_LOCKUP` | `SYSCFG_LKCTL_AXIRAM_LOCK` | Region 0 AXI-SRAM ECC double error signal connected | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L552) |
| `SYSCFG_FLAG_IO_LOW_VOLTAGE` | `SYSCFG_CPSCTL_IOLV` | I/O in low voltage state flag, product supply voltage is working below 2.5V | \[555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L555) |
| `SYSCFG_FLAG_COMPENSATION_READY` | `SYSCFG_CPSCTL_CPS_RDY` | I/O compensation cell ready flag | \[556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L556) |
| `SYSCFG_FPUINT_INEXACT` | `SYSCFG_FPUINTEN_IXIE` | inexact interrupt | \[559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L559) |
| `SYSCFG_FPUINT_INPUT_ABNORMAL` | `SYSCFG_FPUINTEN_IDIE` | input abnormal interrupt | \[560\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L560) |
| `SYSCFG_FPUINT_OVERFLOW` | `SYSCFG_FPUINTEN_OVFIE` | overflow interrupt | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L561) |
| `SYSCFG_FPUINT_UNDERFLOW` | `SYSCFG_FPUINTEN_UFIE` | underflow interrupt | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L562) |
| `SYSCFG_FPUINT_DIV0` | `SYSCFG_FPUINTEN_DZIE` | divide-by-zero interrupt | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L563) |
| `SYSCFG_FPUINT_INVALID_OPERATION` | `SYSCFG_FPUINTEN_IOPIE` | invalid operation interrupt | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L564) |
| `BOOT_SRAM` | `((uint32_t)0x00000000U)` | BOOT from SRAM (ITCM/DTCM/RAM shared/AXI SRAM) | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L567) |
| `BOOT_SECURITY` | `((uint32_t)0x00000001U)` | BOOT from Security | \[568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L568) |
| `BOOT_SYSTEM` | `((uint32_t)0x00000002U)` | BOOT_SYS (BootLoader) | \[569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L569) |
| `BOOT_USER_FLASH` | `((uint32_t)0x00000003U)` | BOOT_USER (User flash OSPI0/1) | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L570) |
| `BOR_OFF` | `((uint32_t)0x00000000U)` | no BOR function | \[573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L573) |
| `BOR_THRESHOLD_VAL1` | `((uint32_t)0x00000001U)` | BOR threshold value 1 | \[574\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L574) |
| `BOR_THRESHOLD_VAL2` | `((uint32_t)0x00000002U)` | BOR threshold value 2 | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L575) |
| `BOR_THRESHOLD_VAL3` | `((uint32_t)0x00000003U)` | BOR threshold value 3 | \[576\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_syscfg.h#L576) |

## 类型定义

共 1 个 typedef 声明。

### 329 行

```c
typedef enum {
    TIMER7_CI0_INPUT_TIMER7_CH0         = TIMER_REGIDX_BIT(TIMERCISEL0, 0U, 0U),        /*!< select CMP1 output as TIMER7 CI0 */
    TIMER7_CI0_INPUT_CMP1_OUT           = TIMER_REGIDX_BIT(TIMERCISEL0, 0U, 1U),        /*!< select TIMER7 CH0 as TIMER7 CI0 */
    TIMER7_CI1_INPUT_TIMER7_CH1         = TIMER_REGIDX_BIT(TIMERCISEL0, 4U, 0U),        /*!< select TIMER7 CH1 as TIMER7 CI1 */
    TIMER7_CI2_INPUT_TIMER7_CH2         = TIMER_REGIDX_BIT(TIMERCISEL0, 8U, 0U),        /*!< select TIMER7 CH2 as TIMER7 CI2 */
    TIMER7_CI3_INPUT_TIMER7_CH3         = TIMER_REGIDX_BIT(TIMERCISEL0, 12U, 0U),       /*!< select TIMER7 CH3 as TIMER7 CI3 */
    TIMER0_CI0_INPUT_TIMER0_CH0         = TIMER_REGIDX_BIT(TIMERCISEL0, 16U, 0U),       /*!< select CMP0 output as TIMER0 CI0 */
    TIMER0_CI0_INPUT_CMP0_OUT           = TIMER_REGIDX_BIT(TIMERCISEL0, 16U, 1U),       /*!< select TIMER0 CH0 as TIMER0 CI0 */
    TIMER0_CI1_INPUT_TIMER0_CH1         = TIMER_REGIDX_BIT(TIMERCISEL0, 20U, 0U),       /*!< select TIMER0 CH1 as TIMER0 CI1 */
    TIMER0_CI2_INPUT_TIMER0_CH2         = TIMER_REGIDX_BIT(TIMERCISEL0, 24U, 0U),       /*!< select TIMER0 CH2 as TIMER0 CI2 */
    TIMER0_CI3_INPUT_TIMER0_CH3         = TIMER_REGIDX_BIT(TIMERCISEL0, 28U, 0U),       /*!< select TIMER0 CH3 as TIMER0 CI3 */
    TIMER2_CI0_INPUT_TIMER2_CH0         = TIMER_REGIDX_BIT(TIMERCISEL1, 0U, 0U),        /*!< select TIMER2 CH0 as TIMER2 CI0 */
    TIMER2_CI0_INPUT_CMP0_OUT           = TIMER_REGIDX_BIT(TIMERCISEL1, 0U, 1U),        /*!< select CMP0 as TIMER2 CI0 */
    TIMER2_CI0_INPUT_CMP1_OUT           = TIMER_REGIDX_BIT(TIMERCISEL1, 0U, 2U),        /*!< select CMP1 as TIMER2 CI0 */
    TIMER2_CI0_INPUT_CMP0_OR_CMP1_OUT   = TIMER_REGIDX_BIT(TIMERCISEL1, 0U, 3U),        /*!< select CMP0 or CMP1 as TIMER2 CI0 */
    TIMER2_CI1_INPUT_TIMER2_CH1         = TIMER_REGIDX_BIT(TIMERCISEL1, 4U, 0U),        /*!< select TIMER2 CH1 as TIMER2 CI1 */
    TIMER2_CI2_INPUT_TIMER2_CH2         = TIMER_REGIDX_BIT(TIMERCISEL1, 8U, 0U),        /*!< select TIMER2 CH2 as TIMER2 CI2 */
    TIMER2_CI3_INPUT_TIMER2_CH3         = TIMER_REGIDX_BIT(TIMERCISEL1, 12U, 0U),       /*!< select TIMER2 CH3 as TIMER2 CI3 */
    TIMER1_CI0_INPUT_TIMER1_CH0         = TIMER_REGIDX_BIT(TIMERCISEL1, 16U, 0U),       /*!< select TIMER1 CH0 as TIMER1 CI0 */
    TIMER1_CI1_INPUT_TIMER1_CH1         = TIMER_REGIDX_BIT(TIMERCISEL1, 20U, 0U),       /*!< select TIMER1 CH1 as TIMER1 CI1 */
    TIMER1_CI2_INPUT_TIMER1_CH2         = TIMER_REGIDX_BIT(TIMERCISEL1, 24U, 0U),       /*!< select TIMER1 CH2 as TIMER1 CI2 */
    TIMER1_CI3_INPUT_TIMER1_CH3         = TIMER_REGIDX_BIT(TIMERCISEL1, 28U, 0U),       /*!< select TIMER1 CH3 as TIMER1 CI3 */
    TIMER1_CI3_INPUT_CMP0_OUT           = TIMER_REGIDX_BIT(TIMERCISEL1, 28U, 1U),       /*!< select CMP0 output as TIMER1 CI3 */
    TIMER1_CI3_INPUT_CMP1_OUT           = TIMER_REGIDX_BIT(TIMERCISEL1, 28U, 2U),       /*!< select CMP1 output as TIMER1 CI3 */
    TIMER1_CI3_INPUT_CMP0_OR_CMP1_OUT   = TIMER_REGIDX_BIT(TIMERCISEL1, 28U, 3U),       /*!< select CMP0 or CMP1 output as TIMER1 CI3 */
    TIMER4_CI0_INPUT_TIMER4_CH0         = TIMER_REGIDX_BIT(TIMERCISEL2, 0U, 0U),        /*!< select TIMER4 CH0 as TIMER4 CI0 */
    TIMER4_CI1_INPUT_TIMER4_CH1         = TIMER_REGIDX_BIT(TIMERCISEL2, 4U, 0U),        /*!< select TIMER4 CH1 as TIMER4 CI1 */
    TIMER4_CI2_INPUT_TIMER4_CH2         = TIMER_REGIDX_BIT(TIMERCISEL2, 8U, 0U),        /*!< select TIMER4 CH2 as TIMER4 CI2 */
    TIMER4_CI3_INPUT_TIMER4_CH3         = TIMER_REGIDX_BIT(TIMERCISEL2, 12U, 0U),       /*!< select TIMER4 CH3 as TIMER4 CI3 */
    TIMER3_CI0_INPUT_TIMER3_CH0         = TIMER_REGIDX_BIT(TIMERCISEL2, 16U, 0U),       /*!< select TIMER3 CH0 as TIMER3 CI0 */
    TIMER3_CI1_INPUT_TIMER3_CH1         = TIMER_REGIDX_BIT(TIMERCISEL2, 20U, 0U),       /*!< select TIMER3 CH1 as TIMER3 CI1 */
    TIMER3_CI2_INPUT_TIMER3_CH2         = TIMER_REGIDX_BIT(TIMERCISEL2, 24U, 0U),       /*!< select TIMER3 CH2 as TIMER3 CI2 */
    TIMER3_CI3_INPUT_TIMER3_CH3         = TIMER_REGIDX_BIT(TIMERCISEL2, 28U, 0U),       /*!< select TIMER3 CH3 as TIMER3 CI3 */
    TIMER23_CI0_INPUT_TIMER23_CH0       = TIMER_REGIDX_BIT(TIMERCISEL3, 0U, 0U),        /*!< select TIMER23 CH0 as TIMER23 CI0 */
    TIMER23_CI1_INPUT_TIMER23_CH1       = TIMER_REGIDX_BIT(TIMERCISEL3, 4U, 0U),        /*!< select TIMER23 CH1 as TIMER23 CI1 */
    TIMER23_CI2_INPUT_TIMER23_CH2       = TIMER_REGIDX_BIT(TIMERCISEL3, 8U, 0U),        /*!< select TIMER23 CH2 as TIMER23 CI2 */
    TIMER23_CI3_INPUT_TIMER23_CH3       = TIMER_REGIDX_BIT(TIMERCISEL3, 12U, 0U),       /*!< select TIMER23 CH3 as TIMER23 CI3 */
    TIMER22_CI0_INPUT_TIMER22_CH0       = TIMER_REGIDX_BIT(TIMERCISEL3, 16U, 0U),       /*!< select TIMER22 CH0 as TIMER22 CI0 */
    TIMER22_CI1_INPUT_TIMER22_CH1       = TIMER_REGIDX_BIT(TIMERCISEL3, 20U, 0U),       /*!< select TIMER22 CH1 as TIMER22 CI1 */
    TIMER22_CI2_INPUT_TIMER22_CH2       = TIMER_REGIDX_BIT(TIMERCISEL3, 24U, 0U),       /*!< select TIMER22 CH2 as TIMER22 CI2 */
    TIMER22_CI3_INPUT_TIMER22_CH3       = TIMER_REGIDX_BIT(TIMERCISEL3, 28U, 0U),       /*!< select TIMER22 CH3 as TIMER22 CI3 */
    TIMER22_CI3_INPUT_CMP0_OUT          = TIMER_REGIDX_BIT(TIMERCISEL3, 28U, 1U),       /*!< select CMP0 output as TIMER22 CI3 */
    TIMER22_CI3_INPUT_CMP1_OUT          = TIMER_REGIDX_BIT(TIMERCISEL3, 28U, 2U),       /*!< select CMP1 output as TIMER22 CI3 */
    TIMER22_CI3_INPUT_CMP0_OR_CMP1_OUT  = TIMER_REGIDX_BIT(TIMERCISEL3, 28U, 3U),       /*!< select CMP0 or CMP1 output as TIMER22 CI3 */
    TIMER31_CI0_INPUT_TIMER31_CH0       = TIMER_REGIDX_BIT(TIMERCISEL4, 0U, 0U),        /*!< select TIMER31 CH0 as TIMER31 CI0 */
    TIMER31_CI0_INPUT_CMP0_OUT          = TIMER_REGIDX_BIT(TIMERCISEL4, 0U, 1U),        /*!< select CMP0 output as TIMER31 CI0 */
    TIMER31_CI0_INPUT_CMP1_OUT          = TIMER_REGIDX_BIT(TIMERCISEL4, 0U, 2U),        /*!< select CMP1 output as TIMER31 CI0 */
    TIMER31_CI0_INPUT_CMP0_OR_CMP1_OUT  = TIMER_REGIDX_BIT(TIMERCISEL4, 0U, 3U),        /*!< select CMP0 or CMP1 output as TIMER31 CI0 */
    TIMER31_CI1_INPUT_TIMER31_CH1       = TIMER_REGIDX_BIT(TIMERCISEL4, 4U, 0U),        /*!< select TIMER31 CH1 as TIMER31 CI1 */
    TIMER31_CI2_INPUT_TIMER31_CH2       = TIMER_REGIDX_BIT(TIMERCISEL4, 8U, 0U),        /*!< select TIMER31 CH2 as TIMER31 CI2 */
    TIMER31_CI3_INPUT_TIMER31_CH3       = TIMER_REGIDX_BIT(TIMERCISEL4, 12U, 0U),       /*!< select TIMER31 CH3 as TIMER31 CI3 */
    TIMER30_CI0_INPUT_TIMER30_CH0       = TIMER_REGIDX_BIT(TIMERCISEL4, 16U, 0U),       /*!< select TIMER30 CH0 as TIMER30 CI0 */
    TIMER30_CI0_INPUT_CMP0_OUT          = TIMER_REGIDX_BIT(TIMERCISEL4, 16U, 1U),       /*!< select CMP0 output as TIMER30 CI0 */
    TIMER30_CI0_INPUT_CMP1_OUT          = TIMER_REGIDX_BIT(TIMERCISEL4, 16U, 2U),       /*!< select CMP1 output as TIMER30 CI0 */
    TIMER30_CI0_INPUT_CMP0_OR_CMP1_OUT  = TIMER_REGIDX_BIT(TIMERCISEL4, 16U, 3U),       /*!< select CMP0 or CMP1 output as TIMER30 CI0 */
    TIMER30_CI1_INPUT_TIMER30_CH1       = TIMER_REGIDX_BIT(TIMERCISEL4, 20U, 0U),       /*!< select TIMER30 CH1 as TIMER30 CI1 */
    TIMER30_CI2_INPUT_TIMER30_CH2       = TIMER_REGIDX_BIT(TIMERCISEL4, 24U, 0U),       /*!< select TIMER30 CH2 as TIMER30 CI2 */
    TIMER30_CI3_INPUT_TIMER30_CH3       = TIMER_REGIDX_BIT(TIMERCISEL4, 28U, 0U),       /*!< select TIMER30 CH3 as TIMER30 CI3 */
    TIMER14_CI0_INPUT_TIMER14_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 0U),        /*!< select TIMER14 CH0 as TIMER14 CI0 */
    TIMER14_CI0_INPUT_TIMER1_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 1U),        /*!< select TIMER1 CH0 as TIMER14 CI0 */
    TIMER14_CI0_INPUT_TIMER2_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 2U),        /*!< select TIMER2 CH0 as TIMER14 CI0 */
    TIMER14_CI0_INPUT_TIMER3_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 3U),        /*!< select TIMER3 CH0 as TIMER14 CI0 */
    TIMER14_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 4U),        /*!< select LXTAL as TIMER14 CI0 */
    TIMER14_CI0_INPUT_LPIRC4M           = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 5U),        /*!< select LPIRC4M as TIMER14 CI0 */
    TIMER14_CI0_INPUT_CKOUT1            = TIMER_REGIDX_BIT(TIMERCISEL5, 0U, 6U),        /*!< select CKOUT1 as TIMER14 CI0 */
    TIMER14_CI1_INPUT_TIMER14_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 4U, 0U),        /*!< select TIMER14 CH1 as TIMER14 CI1 */
    TIMER14_CI1_INPUT_TIMER1_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 4U, 1U),        /*!< select TIMER1 CH1 as TIMER14 CI1 */
    TIMER14_CI1_INPUT_TIMER2_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 4U, 2U),        /*!< select TIMER2 CH1 as TIMER14 CI1 */
    TIMER14_CI1_INPUT_TIMER3_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 4U, 3U),        /*!< select TIMER3 CH1 as TIMER14 CI1 */
    TIMER40_CI0_INPUT_TIMER40_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 0U),        /*!< select TIMER40 CH0 as TIMER40 CI0 */
    TIMER40_CI0_INPUT_TIMER2_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 1U),        /*!< select TIMER2 CH0 as TIMER40 CI0 */
    TIMER40_CI0_INPUT_TIMER3_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 2U),        /*!< select TIMER3 CH0 as TIMER40 CI0 */
    TIMER40_CI0_INPUT_TIMER4_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 3U),        /*!< select TIMER4 CH0 as TIMER40 CI0 */
    TIMER40_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 4U),        /*!< select LXTAL as TIMER40 CI0 */
    TIMER40_CI0_INPUT_LPIRC4M           = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 5U),        /*!< select LPIRC4M as TIMER40 CI0 */
    TIMER40_CI0_INPUT_CKOUT1            = TIMER_REGIDX_BIT(TIMERCISEL5, 8U, 6U),        /*!< select CKOUT1 as TIMER40 CI0 */
    TIMER40_CI1_INPUT_TIMER40_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 12U, 0U),       /*!< select TIMER40 CH1 as TIMER40 CI0 */
    TIMER40_CI1_INPUT_TIMER2_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 12U, 1U),       /*!< select TIMER2 CH1 as TIMER40 CI0 */
    TIMER40_CI1_INPUT_TIMER3_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 12U, 2U),       /*!< select TIMER3 CH1 as TIMER40 CI0 */
    TIMER40_CI1_INPUT_TIMER4_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 12U, 3U),       /*!< select TIMER4 CH1 as TIMER40 CI0 */
    TIMER41_CI0_INPUT_TIMER41_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 0U),       /*!< select TIMER41 CH0 as TIMER41 CI0 */
    TIMER41_CI0_INPUT_TIMER3_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 1U),       /*!< select TIMER3 CH0 as TIMER41 CI0 */
    TIMER41_CI0_INPUT_TIMER4_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 2U),       /*!< select TIMER4 CH0 as TIMER41 CI0 */
    TIMER41_CI0_INPUT_TIMER22_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 3U),       /*!< select TIMER22 CH0 as TIMER41 CI0 */
    TIMER41_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 4U),       /*!< select LXTAL as TIMER41 CI0 */
    TIMER41_CI0_INPUT_LPIRC4M           = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 5U),       /*!< select LPIRC4M as TIMER41 CI0 */
    TIMER41_CI0_INPUT_CKOUT1            = TIMER_REGIDX_BIT(TIMERCISEL5, 16U, 6U),       /*!< select CKOUT1 as TIMER41 CI0 */
    TIMER41_CI1_INPUT_TIMER41_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 20U, 0U),       /*!< select TIMER41 CH1 as TIMER41 CI1 */
    TIMER41_CI1_INPUT_TIMER3_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 20U, 1U),       /*!< select TIMER3 CH1 as TIMER41 CI1 */
    TIMER41_CI1_INPUT_TIMER4_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 20U, 2U),       /*!< select TIMER4 CH1 as TIMER41 CI1 */
    TIMER41_CI1_INPUT_TIMER22_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 20U, 3U),       /*!< select TIMER22 CH1 as TIMER41 CI1 */
    TIMER42_CI0_INPUT_TIMER42_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 0U),       /*!< select TIMER42 CH0 as TIMER42 CI0 */
    TIMER42_CI0_INPUT_TIMER4_CH0        = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 1U),       /*!< select TIMER4 CH0 as TIMER42 CI0 */
    TIMER42_CI0_INPUT_TIMER22_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 2U),       /*!< select TIMER22 CH0 as TIMER42 CI0 */
    TIMER42_CI0_INPUT_TIMER23_CH0       = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 3U),       /*!< select TIMER23 CH0 as TIMER42 CI0 */
    TIMER42_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 4U),       /*!< select LXTAL as TIMER42 CI0 */
    TIMER42_CI0_INPUT_LPIRC4M           = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 5U),       /*!< select LPIRC4M as TIMER42 CI0 */
    TIMER42_CI0_INPUT_CKOUT1            = TIMER_REGIDX_BIT(TIMERCISEL5, 24U, 6U),       /*!< select CKOUT1 as TIMER42 CI0 */
    TIMER42_CI1_INPUT_TIMER42_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 28U, 0U),       /*!< select TIMER42 CH1 as TIMER42 CI1 */
    TIMER42_CI1_INPUT_TIMER4_CH1        = TIMER_REGIDX_BIT(TIMERCISEL5, 28U, 1U),       /*!< select TIMER4 CH1 as TIMER42 CI1 */
    TIMER42_CI1_INPUT_TIMER22_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 28U, 2U),       /*!< select TIMER22 CH1 as TIMER42 CI1 */
    TIMER42_CI1_INPUT_TIMER23_CH1       = TIMER_REGIDX_BIT(TIMERCISEL5, 28U, 3U),       /*!< select TIMER23 CH1 as TIMER42 CI1 */
    TIMER15_CI0_INPUT_TIMER15_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 0U, 0U),        /*!< select TIMER15 CH0 as TIMER15 CI0 */
    TIMER15_CI0_INPUT_IRC32K            = TIMER_REGIDX_BIT(TIMERCISEL6, 0U, 1U),        /*!< select IRC32K as TIMER15 CI0 */
    TIMER15_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL6, 0U, 2U),        /*!< select LXTAL as TIMER15 CI0 */
    TIMER15_CI0_INPUT_WKUP_IT           = TIMER_REGIDX_BIT(TIMERCISEL6, 0U, 3U),        /*!< select WKUP IT as TIMER15 CI0 */
    TIMER16_CI0_INPUT_TIMER16_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 4U, 0U),        /*!< select TIMER16 CH0 as TIMER16 CI0 */
    TIMER16_CI0_INPUT_RSPDIF            = TIMER_REGIDX_BIT(TIMERCISEL6, 4U, 1U),        /*!< select RSPDIF FS as TIMER16 CI0 */
    TIMER16_CI0_INPUT_HXTAL_RTCDIV      = TIMER_REGIDX_BIT(TIMERCISEL6, 4U, 2U),        /*!< select HXTAL/RTCDIV 1M as TIMER16 CI0 */
    TIMER16_CI0_INPUT_CKOUT0            = TIMER_REGIDX_BIT(TIMERCISEL6, 4U, 3U),        /*!< select CKOUT0 as TIMER16 CI0 */
    TIMER43_CI0_INPUT_TIMER43_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 0U),        /*!< select TIMER43 CH0 as TIMER43 CI0 */
    TIMER43_CI0_INPUT_TIMER22_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 1U),        /*!< select TIMER22 CH0 as TIMER43 CI0 */
    TIMER43_CI0_INPUT_TIMER23_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 2U),        /*!< select TIMER23 CH0 as TIMER43 CI0 */
    TIMER43_CI0_INPUT_TIMER30_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 3U),        /*!< select TIMER30 CH0 as TIMER43 CI0 */
    TIMER43_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 4U),        /*!< select LXTAL as TIMER43 CI0 */
    TIMER43_CI0_INPUT_LPIRC4M           = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 5U),        /*!< select LPIRC4M as TIMER43 CI0 */
    TIMER43_CI0_INPUT_CKOUT1            = TIMER_REGIDX_BIT(TIMERCISEL6, 8U, 6U),        /*!< select CKOUT1 as TIMER43 CI0 */
    TIMER43_CI1_INPUT_TIMER43_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 12U, 0U),       /*!< select TIMER43 CH1 as TIMER43 CI1 */
    TIMER43_CI1_INPUT_TIMER22_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 12U, 1U),       /*!< select TIMER22 CH1 as TIMER43 CI1 */
    TIMER43_CI1_INPUT_TIMER23_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 12U, 2U),       /*!< select TIMER23 CH1 as TIMER43 CI1 */
    TIMER43_CI1_INPUT_TIMER30_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 12U, 3U),       /*!< select TIMER30 CH1 as TIMER43 CI1 */
    TIMER44_CI0_INPUT_TIMER44_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 0U),       /*!< select TIMER44 CH0 as TIMER44 CI0 */
    TIMER44_CI0_INPUT_TIMER23_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 1U),       /*!< select TIMER23 CH0 as TIMER44 CI0 */
    TIMER44_CI0_INPUT_TIMER30_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 2U),       /*!< select TIMER30 CH0 as TIMER44 CI0 */
    TIMER44_CI0_INPUT_TIMER31_CH0       = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 3U),       /*!< select TIMER31 CH0 as TIMER44 CI0 */
    TIMER44_CI0_INPUT_LXTAL             = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 4U),       /*!< select LXTAL as TIMER44 CI0 */
    TIMER44_CI0_INPUT_LPIRC4M           = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 5U),       /*!< select LPIRC4M as TIMER44 CI0 */
    TIMER44_CI0_INPUT_CKOUT1            = TIMER_REGIDX_BIT(TIMERCISEL6, 16U, 6U),       /*!< select CKOUT1 as TIMER44 CI0 */
    TIMER44_CI1_INPUT_TIMER44_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 20U, 0U),       /*!< select TIMER44 CH1 as TIMER44 CI1 */
    TIMER44_CI1_INPUT_TIMER23_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 20U, 1U),       /*!< select TIMER23 CH1 as TIMER44 CI1 */
    TIMER44_CI1_INPUT_TIMER30_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 20U, 2U),       /*!< select TIMER30 CH1 as TIMER44 CI1 */
    TIMER44_CI1_INPUT_TIMER31_CH1       = TIMER_REGIDX_BIT(TIMERCISEL6, 20U, 3U),       /*!< select TIMER31 CH1 as TIMER44 CI1 */
} timer_channel_input_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
