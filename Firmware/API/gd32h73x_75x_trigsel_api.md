# GD32H73X 75X TRIGSEL API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_trigsel.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h)。
- 实现文件：[gd32h73x_75x_trigsel.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c)。

## 函数 API

提取到 5 个顶层函数声明/内联函数。

### `trigsel_deinit`

```c
void trigsel_deinit(void);
```

**说明：** deinitialize TRIGSEL (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trigsel.h:338](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L338)；[gd32h73x_75x_trigsel.c:48](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c#L48)。

### `trigsel_init`

```c
void trigsel_init(trigsel_periph_enum target_periph, trigsel_source_enum trigger_source);
```

**说明：** set the trigger input signal for target peripheral (API_ID(0x0002U))
**参数：**
- `target_periph` \\[in\\]: target peripheral value only one parameter can be selected which is shown as below:
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT0: output target peripheral TRIGSEL_OUT0 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT1: output target peripheral TRIGSEL_OUT1 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT2: output target peripheral TRIGSEL_OUT2 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT3: output target peripheral TRIGSEL_OUT3 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT4: output target peripheral TRIGSEL_OUT4 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT5: output target peripheral TRIGSEL_OUT5 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT6: output target peripheral TRIGSEL_OUT6 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT7: output target peripheral TRIGSEL_OUT7 pin
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_ROUTRG: output target peripheral ADC0_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_INSTRG: output target peripheral ADC0_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_ROUTRG: output target peripheral ADC1_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_INSTRG: output target peripheral ADC1_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_ROUTRG: output target peripheral ADC2_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_INSTRG: output target peripheral ADC2_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT0_EXTRG: output target peripheral DAC0_OUT0_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT1_EXTRG: output target peripheral DAC0_OUT1_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN0: output target peripheral TIMER0_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN1: output target peripheral TIMER0_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN2: output target peripheral TIMER0_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN0: output target peripheral TIMER7_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN1: output target peripheral TIMER7_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN2: output target peripheral TIMER7_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_BRKIN0: output target peripheral TIMER14_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER15_BRKIN0: output target peripheral TIMER15_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER16_BRKIN0: output target peripheral TIMER16_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_BRKIN0: output target peripheral TIMER40_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_BRKIN0: output target peripheral TIMER41_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_BRKIN0: output target peripheral TIMER42_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_BRKIN0: output target peripheral TIMER43_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_BRKIN0: output target peripheral TIMER44_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_CAN0_EX_TIME_TICK: output target peripheral CAN0_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN1_EX_TIME_TICK: output target peripheral CAN1_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN2_EX_TIME_TICK: output target peripheral CAN2_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_LPDTS_TRG: output target peripheral LPDTS_TRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ETI: output target peripheral TIMER0_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ETI: output target peripheral TIMER1_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ETI: output target peripheral TIMER2_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ETI: output target peripheral TIMER3_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ETI: output target peripheral TIMER4_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ETI: output target peripheral TIMER7_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ETI: output target peripheral TIMER22_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ETI: output target peripheral TIMER23_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ETI: output target peripheral TIMER30_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ETI: output target peripheral TIMER31_ETI
  - 取值/补充：TRIGSEL_OUTPUT_EDOUT_TRG: output target peripheral EDOUT_TRG
  - 取值/补充：TRIGSEL_OUTPUT_HPDF_ITR: output target peripheral HPDF_ITR
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ITI14: output target peripheral TIMER0_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ITI14: output target peripheral TIMER1_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ITI14: output target peripheral TIMER2_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ITI14: output target peripheral TIMER3_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ITI14: output target peripheral TIMER4_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ITI14: output target peripheral TIMER7_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_ITI14: output target peripheral TIMER14_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ITI14: output target peripheral TIMER22_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ITI14: output target peripheral TIMER23_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ITI14: output target peripheral TIMER30_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ITI14: output target peripheral TIMER31_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_ITI14: output target peripheral TIMER40_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_ITI14: output target peripheral TIMER41_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_ITI14: output target peripheral TIMER42_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_ITI14: output target peripheral TIMER43_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_ITI14: output target peripheral TIMER44_ITI14
- `trigger_source` \\[in\\]: trigger source value only one parameter can be selected which is shown as below:
  - 取值/补充：TRIGSEL_INPUT_0: trigger input source 0
  - 取值/补充：TRIGSEL_INPUT_1: trigger input source 1
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN0: trigger input source TRIGSEL_IN0 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN1: trigger input source TRIGSEL_IN1 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN2: trigger input source TRIGSEL_IN2 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN3: trigger input source TRIGSEL_IN3 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN4: trigger input source TRIGSEL_IN4 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN5: trigger input source TRIGSEL_IN5 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN6: trigger input source TRIGSEL_IN6 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN7: trigger input source TRIGSEL_IN7 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN8: trigger input source TRIGSEL_IN8 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN9: trigger input source TRIGSEL_IN9 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN10: trigger input source TRIGSEL_IN10 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN11: trigger input source TRIGSEL_IN11 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN12: trigger input source TRIGSEL_IN12 pin
  - 取值/补充：TRIGSEL_INPUT_TRIGSEL_IN13: trigger input source TRIGSEL_IN13 pin
  - 取值/补充：TRIGSEL_INPUT_LXTAL_TRG: trigger input source LXTAL_TRG
  - 取值/补充：TRIGSEL_INPUT_TIMER0_TRGO0: trigger input source TIMER0 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER0_TRGO1: trigger input source TIMER0 TRGO1
  - 取值/补充：TRIGSEL_INPUT_TIMER0_CH0: trigger input source TIMER0 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER0_CH1: trigger input source TIMER0 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER0_CH2: trigger input source TIMER0 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER0_CH3: trigger input source TIMER0 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER0_MCH0: trigger input source TIMER0 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER0_MCH1: trigger input source TIMER0 MCH1
  - 取值/补充：TRIGSEL_INPUT_TIMER0_MCH2: trigger input source TIMER0 MCH2
  - 取值/补充：TRIGSEL_INPUT_TIMER0_MCH3: trigger input source TIMER0 MCH3
  - 取值/补充：TRIGSEL_INPUT_TIMER0_BRKIN0: trigger input source TIMER0 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER0_BRKIN1: trigger input source TIMER0 BRKIN1
  - 取值/补充：TRIGSEL_INPUT_TIMER0_BRKIN2: trigger input source TIMER0 BRKIN2
  - 取值/补充：TRIGSEL_INPUT_TIMER0_ETI: trigger input source TIMER0 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER1_TRGO0: trigger input source TIMER1 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER1_CH0: trigger input source TIMER1 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER1_CH1: trigger input source TIMER1 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER1_CH2: trigger input source TIMER1 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER1_CH3: trigger input source TIMER1 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER1_ETI: trigger input source TIMER1 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER2_TRGO0: trigger input source TIMER2 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER2_CH0: trigger input source TIMER2 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER2_CH1: trigger input source TIMER2 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER2_CH2: trigger input source TIMER2 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER2_CH3: trigger input source TIMER2 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER2_ETI: trigger input source TIMER2 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER3_TRGO0: trigger input source TIMER3 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER3_CH0: trigger input source TIMER3 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER3_CH1: trigger input source TIMER3 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER3_CH2: trigger input source TIMER3 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER3_CH3: trigger input source TIMER3 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER3_ETI: trigger input source TIMER3 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER4_TRGO0: trigger input source TIMER4 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER4_CH0: trigger input source TIMER4 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER4_CH1: trigger input source TIMER4 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER4_CH2: trigger input source TIMER4 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER4_CH3: trigger input source TIMER4 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER4_ETI: trigger input source TIMER4 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER5_TRGO0: trigger input source TIMER5 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER6_TRGO0: trigger input source TIMER6 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER7_TRGO0: trigger input source TIMER7 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER7_TRGO1: trigger input source TIMER7 TRGO1
  - 取值/补充：TRIGSEL_INPUT_TIMER7_CH0: trigger input source TIMER7 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER7_CH1: trigger input source TIMER7 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER7_CH2: trigger input source TIMER7 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER7_CH3: trigger input source TIMER7 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER7_MCH0: trigger input source TIMER7 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER7_MCH1: trigger input source TIMER7 MCH1
  - 取值/补充：TRIGSEL_INPUT_TIMER7_MCH2: trigger input source TIMER7 MCH2
  - 取值/补充：TRIGSEL_INPUT_TIMER7_MCH3: trigger input source TIMER7 MCH3
  - 取值/补充：TRIGSEL_INPUT_TIMER7_BRKIN0: trigger input source TIMER7 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER7_BRKIN1: trigger input source TIMER7 BRKIN1
  - 取值/补充：TRIGSEL_INPUT_TIMER7_BRKIN2: trigger input source TIMER7 BRKIN2
  - 取值/补充：TRIGSEL_INPUT_TIMER7_ETI: trigger input source TIMER7 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER14_TRGO0: trigger input source TIMER14 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER14_CH0: trigger input source TIMER14 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER14_CH1: trigger input source TIMER14 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER14_MCH0: trigger input source TIMER14 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER14_BRKIN0: trigger input source TIMER14 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER15_CH0: trigger input source TIMER15 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER15_MCH0: trigger input source TIMER15 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER15_BRKIN0: trigger input source TIMER15 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER16_CH0: trigger input source TIMER16 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER16_MCH0: trigger input source TIMER16 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER16_BRKIN0: trigger input source TIMER16 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER22_TRGO0: trigger input source TIMER22 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER22_CH0: trigger input source TIMER22 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER22_CH1: trigger input source TIMER22 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER22_CH2: trigger input source TIMER22 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER22_CH3: trigger input source TIMER22 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER22_ETI: trigger input source TIMER22 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER23_TRGO0: trigger input source TIMER23 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER23_CH0: trigger input source TIMER23 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER23_CH1: trigger input source TIMER23 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER23_CH2: trigger input source TIMER23 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER23_CH3: trigger input source TIMER23 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER23_ETI: trigger input source TIMER23 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER30_TRGO0: trigger input source TIMER30 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER30_CH0: trigger input source TIMER30 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER30_CH1: trigger input source TIMER30 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER30_CH2: trigger input source TIMER30 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER30_CH3: trigger input source TIMER30 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER30_ETI: trigger input source TIMER30 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER31_TRGO0: trigger input source TIMER31 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER31_CH0: trigger input source TIMER31 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER31_CH1: trigger input source TIMER31 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER31_CH2: trigger input source TIMER31 CH2
  - 取值/补充：TRIGSEL_INPUT_TIMER31_CH3: trigger input source TIMER31 CH3
  - 取值/补充：TRIGSEL_INPUT_TIMER31_ETI: trigger input source TIMER31 ETI
  - 取值/补充：TRIGSEL_INPUT_TIMER40_TRGO0: trigger input source TIMER40 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER40_CH0: trigger input source TIMER40 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER40_CH1: trigger input source TIMER40 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER40_MCH0: trigger input source TIMER40 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER40_BRKIN0: trigger input source TIMER40 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER41_TRGO0: trigger input source TIMER41 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER41_CH0: trigger input source TIMER41 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER41_CH1: trigger input source TIMER41 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER41_MCH0: trigger input source TIMER41 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER41_BRKIN0: trigger input source TIMER41 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER42_TRGO0: trigger input source TIMER42 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER42_CH0: trigger input source TIMER42 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER42_CH1: trigger input source TIMER42 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER42_MCH0: trigger input source TIMER42 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER42_BRKIN0: trigger input source TIMER42 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER43_TRGO0: trigger input source TIMER43 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER43_CH0: trigger input source TIMER43 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER43_CH1: trigger input source TIMER43 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER43_MCH0: trigger input source TIMER43 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER43_BRKIN0: trigger input source TIMER43 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER44_TRGO0: trigger input source TIMER44 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER44_CH0: trigger input source TIMER44 CH0
  - 取值/补充：TRIGSEL_INPUT_TIMER44_CH1: trigger input source TIMER44 CH1
  - 取值/补充：TRIGSEL_INPUT_TIMER44_MCH0: trigger input source TIMER44 MCH0
  - 取值/补充：TRIGSEL_INPUT_TIMER44_BRKIN0: trigger input source TIMER44 BRKIN0
  - 取值/补充：TRIGSEL_INPUT_TIMER50_TRGO0: trigger input source TIMER50 TRGO0
  - 取值/补充：TRIGSEL_INPUT_TIMER51_TRGO0: trigger input source TIMER51 TRGO0
  - 取值/补充：TRIGSEL_INPUT_RTC_ALARM: trigger input source RTC alarm
  - 取值/补充：TRIGSEL_INPUT_RTC_TPTS: trigger input source RTC tamper and time-stamp
  - 取值/补充：TRIGSEL_INPUT_ADC0_WD0_OUT: trigger input source ADC0 watchdog0 output
  - 取值/补充：TRIGSEL_INPUT_ADC0_WD1_OUT: trigger input source ADC0 watchdog1 output
  - 取值/补充：TRIGSEL_INPUT_ADC0_WD2_OUT: trigger input source ADC0 watchdog2 output
  - 取值/补充：TRIGSEL_INPUT_ADC1_WD0_OUT: trigger input source ADC1 watchdog0 output
  - 取值/补充：TRIGSEL_INPUT_ADC1_WD1_OUT: trigger input source ADC1 watchdog1 output
  - 取值/补充：TRIGSEL_INPUT_ADC1_WD2_OUT: trigger input source ADC1 watchdog2 output
  - 取值/补充：TRIGSEL_INPUT_ADC2_WD0_OUT: trigger input source ADC2 watchdog0 output
  - 取值/补充：TRIGSEL_INPUT_ADC2_WD1_OUT: trigger input source ADC2 watchdog1 output
  - 取值/补充：TRIGSEL_INPUT_ADC2_WD2_OUT: trigger input source ADC2 watchdog2 output
  - 取值/补充：TRIGSEL_INPUT_CMP0_OUT: trigger input source CMP0_OUT
  - 取值/补充：TRIGSEL_INPUT_CMP1_OUT: trigger input source CMP1_OUT
  - 取值/补充：TRIGSEL_INPUT_SAI0_FS0: trigger input source SAI0_FS0
  - 取值/补充：TRIGSEL_INPUT_SAI0_FS1: trigger input source SAI0_FS1
  - 取值/补充：TRIGSEL_INPUT_SAI2_FS0: trigger input source SAI2_FS0
  - 取值/补充：TRIGSEL_INPUT_SAI2_FS1: trigger input source SAI2_FS1
**返回值：**
- none

定义位置：[gd32h73x_75x_trigsel.h:340](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L340)；[gd32h73x_75x_trigsel.c:328](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c#L328)。

### `trigsel_trigger_source_get`

```c
trigsel_source_enum trigsel_trigger_source_get(trigsel_periph_enum target_periph);
```

**说明：** get the trigger input signal for target peripheral (API_ID(0x0003U))
**参数：**
- `target_periph` \\[in\\]: target peripheral value only one parameter can be selected which is shown as below:
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT0: output target peripheral TRIGSEL_OUT0 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT1: output target peripheral TRIGSEL_OUT1 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT2: output target peripheral TRIGSEL_OUT2 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT3: output target peripheral TRIGSEL_OUT3 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT4: output target peripheral TRIGSEL_OUT4 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT5: output target peripheral TRIGSEL_OUT5 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT6: output target peripheral TRIGSEL_OUT6 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT7: output target peripheral TRIGSEL_OUT7 pin
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_ROUTRG: output target peripheral ADC0_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_INSTRG: output target peripheral ADC0_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_ROUTRG: output target peripheral ADC1_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_INSTRG: output target peripheral ADC1_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_ROUTRG: output target peripheral ADC2_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_INSTRG: output target peripheral ADC2_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT0_EXTRG: output target peripheral DAC0_OUT0_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT1_EXTRG: output target peripheral DAC0_OUT1_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN0: output target peripheral TIMER0_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN1: output target peripheral TIMER0_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN2: output target peripheral TIMER0_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN0: output target peripheral TIMER7_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN1: output target peripheral TIMER7_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN2: output target peripheral TIMER7_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_BRKIN0: output target peripheral TIMER14_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER15_BRKIN0: output target peripheral TIMER15_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER16_BRKIN0: output target peripheral TIMER16_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_BRKIN0: output target peripheral TIMER40_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_BRKIN0: output target peripheral TIMER41_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_BRKIN0: output target peripheral TIMER42_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_BRKIN0: output target peripheral TIMER43_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_BRKIN0: output target peripheral TIMER44_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_CAN0_EX_TIME_TICK: output target peripheral CAN0_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN1_EX_TIME_TICK: output target peripheral CAN1_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN2_EX_TIME_TICK: output target peripheral CAN2_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_LPDTS_TRG: output target peripheral LPDTS_TRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ETI: output target peripheral TIMER0_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ETI: output target peripheral TIMER1_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ETI: output target peripheral TIMER2_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ETI: output target peripheral TIMER3_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ETI: output target peripheral TIMER4_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ETI: output target peripheral TIMER7_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ETI: output target peripheral TIMER22_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ETI: output target peripheral TIMER23_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ETI: output target peripheral TIMER30_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ETI: output target peripheral TIMER31_ETI
  - 取值/补充：TRIGSEL_OUTPUT_EDOUT_TRG: output target peripheral EDOUT_TRG
  - 取值/补充：TRIGSEL_OUTPUT_HPDF_ITR: output target peripheral HPDF_ITR
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ITI14: output target peripheral TIMER0_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ITI14: output target peripheral TIMER1_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ITI14: output target peripheral TIMER2_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ITI14: output target peripheral TIMER3_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ITI14: output target peripheral TIMER4_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ITI14: output target peripheral TIMER7_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_ITI14: output target peripheral TIMER14_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ITI14: output target peripheral TIMER22_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ITI14: output target peripheral TIMER23_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ITI14: output target peripheral TIMER30_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ITI14: output target peripheral TIMER31_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_ITI14: output target peripheral TIMER40_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_ITI14: output target peripheral TIMER41_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_ITI14: output target peripheral TIMER42_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_ITI14: output target peripheral TIMER43_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_ITI14: output target peripheral TIMER44_ITI14
**返回值：**
- trigger_source: trigger source value(0~177)

定义位置：[gd32h73x_75x_trigsel.h:342](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L342)；[gd32h73x_75x_trigsel.c:406](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c#L406)。

### `trigsel_register_lock_set`

```c
void trigsel_register_lock_set(trigsel_periph_enum target_periph);
```

**说明：** lock the trigger register (API_ID(0x0004U))
**参数：**
- `target_periph` \\[in\\]: target peripheral value only one parameter can be selected which is shown as below:
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT0: output target peripheral TRIGSEL_OUT0 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT1: output target peripheral TRIGSEL_OUT1 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT2: output target peripheral TRIGSEL_OUT2 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT3: output target peripheral TRIGSEL_OUT3 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT4: output target peripheral TRIGSEL_OUT4 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT5: output target peripheral TRIGSEL_OUT5 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT6: output target peripheral TRIGSEL_OUT6 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT7: output target peripheral TRIGSEL_OUT7 pin
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_ROUTRG: output target peripheral ADC0_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_INSTRG: output target peripheral ADC0_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_ROUTRG: output target peripheral ADC1_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_INSTRG: output target peripheral ADC1_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_ROUTRG: output target peripheral ADC2_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_INSTRG: output target peripheral ADC2_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT0_EXTRG: output target peripheral DAC0_OUT0_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT1_EXTRG: output target peripheral DAC0_OUT1_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN0: output target peripheral TIMER0_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN1: output target peripheral TIMER0_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN2: output target peripheral TIMER0_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN0: output target peripheral TIMER7_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN1: output target peripheral TIMER7_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN2: output target peripheral TIMER7_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_BRKIN0: output target peripheral TIMER14_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER15_BRKIN0: output target peripheral TIMER15_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER16_BRKIN0: output target peripheral TIMER16_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_BRKIN0: output target peripheral TIMER40_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_BRKIN0: output target peripheral TIMER41_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_BRKIN0: output target peripheral TIMER42_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_BRKIN0: output target peripheral TIMER43_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_BRKIN0: output target peripheral TIMER44_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_CAN0_EX_TIME_TICK: output target peripheral CAN0_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN1_EX_TIME_TICK: output target peripheral CAN1_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN2_EX_TIME_TICK: output target peripheral CAN2_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_LPDTS_TRG: output target peripheral LPDTS_TRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ETI: output target peripheral TIMER0_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ETI: output target peripheral TIMER1_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ETI: output target peripheral TIMER2_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ETI: output target peripheral TIMER3_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ETI: output target peripheral TIMER4_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ETI: output target peripheral TIMER7_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ETI: output target peripheral TIMER22_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ETI: output target peripheral TIMER23_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ETI: output target peripheral TIMER30_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ETI: output target peripheral TIMER31_ETI
  - 取值/补充：TRIGSEL_OUTPUT_EDOUT_TRG: output target peripheral EDOUT_TRG
  - 取值/补充：TRIGSEL_OUTPUT_HPDF_ITR: output target peripheral HPDF_ITR
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ITI14: output target peripheral TIMER0_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ITI14: output target peripheral TIMER1_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ITI14: output target peripheral TIMER2_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ITI14: output target peripheral TIMER3_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ITI14: output target peripheral TIMER4_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ITI14: output target peripheral TIMER7_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_ITI14: output target peripheral TIMER14_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ITI14: output target peripheral TIMER22_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ITI14: output target peripheral TIMER23_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ITI14: output target peripheral TIMER30_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ITI14: output target peripheral TIMER31_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_ITI14: output target peripheral TIMER40_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_ITI14: output target peripheral TIMER41_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_ITI14: output target peripheral TIMER42_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_ITI14: output target peripheral TIMER43_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_ITI14: output target peripheral TIMER44_ITI14
**返回值：**
- none

定义位置：[gd32h73x_75x_trigsel.h:344](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L344)；[gd32h73x_75x_trigsel.c:484](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c#L484)。

### `trigsel_register_lock_get`

```c
FlagStatus trigsel_register_lock_get(trigsel_periph_enum target_periph);
```

**说明：** get the trigger register lock status (API_ID(0x0005U))
**参数：**
- `target_periph` \\[in\\]: target peripheral value only one parameter can be selected which is shown as below:
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT0: output target peripheral TRIGSEL_OUT0 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT1: output target peripheral TRIGSEL_OUT1 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT2: output target peripheral TRIGSEL_OUT2 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT3: output target peripheral TRIGSEL_OUT3 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT4: output target peripheral TRIGSEL_OUT4 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT5: output target peripheral TRIGSEL_OUT5 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT6: output target peripheral TRIGSEL_OUT6 pin
  - 取值/补充：TRIGSEL_OUTPUT_TRIGSEL_OUT7: output target peripheral TRIGSEL_OUT7 pin
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_ROUTRG: output target peripheral ADC0_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC0_INSTRG: output target peripheral ADC0_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_ROUTRG: output target peripheral ADC1_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC1_INSTRG: output target peripheral ADC1_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_ROUTRG: output target peripheral ADC2_ROUTRG
  - 取值/补充：TRIGSEL_OUTPUT_ADC2_INSTRG: output target peripheral ADC2_INSTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT0_EXTRG: output target peripheral DAC0_OUT0_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_DAC0_OUT1_EXTRG: output target peripheral DAC0_OUT1_EXTRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN0: output target peripheral TIMER0_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN1: output target peripheral TIMER0_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_BRKIN2: output target peripheral TIMER0_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN0: output target peripheral TIMER7_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN1: output target peripheral TIMER7_BRKIN1
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_BRKIN2: output target peripheral TIMER7_BRKIN2
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_BRKIN0: output target peripheral TIMER14_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER15_BRKIN0: output target peripheral TIMER15_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER16_BRKIN0: output target peripheral TIMER16_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_BRKIN0: output target peripheral TIMER40_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_BRKIN0: output target peripheral TIMER41_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_BRKIN0: output target peripheral TIMER42_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_BRKIN0: output target peripheral TIMER43_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_BRKIN0: output target peripheral TIMER44_BRKIN0
  - 取值/补充：TRIGSEL_OUTPUT_CAN0_EX_TIME_TICK: output target peripheral CAN0_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN1_EX_TIME_TICK: output target peripheral CAN1_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_CAN2_EX_TIME_TICK: output target peripheral CAN2_EX_TIME_TICK
  - 取值/补充：TRIGSEL_OUTPUT_LPDTS_TRG: output target peripheral LPDTS_TRG
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ETI: output target peripheral TIMER0_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ETI: output target peripheral TIMER1_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ETI: output target peripheral TIMER2_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ETI: output target peripheral TIMER3_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ETI: output target peripheral TIMER4_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ETI: output target peripheral TIMER7_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ETI: output target peripheral TIMER22_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ETI: output target peripheral TIMER23_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ETI: output target peripheral TIMER30_ETI
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ETI: output target peripheral TIMER31_ETI
  - 取值/补充：TRIGSEL_OUTPUT_EDOUT_TRG: output target peripheral EDOUT_TRG
  - 取值/补充：TRIGSEL_OUTPUT_HPDF_ITR: output target peripheral HPDF_ITR
  - 取值/补充：TRIGSEL_OUTPUT_TIMER0_ITI14: output target peripheral TIMER0_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER1_ITI14: output target peripheral TIMER1_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER2_ITI14: output target peripheral TIMER2_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER3_ITI14: output target peripheral TIMER3_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER4_ITI14: output target peripheral TIMER4_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER7_ITI14: output target peripheral TIMER7_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER14_ITI14: output target peripheral TIMER14_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER22_ITI14: output target peripheral TIMER22_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER23_ITI14: output target peripheral TIMER23_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER30_ITI14: output target peripheral TIMER30_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER31_ITI14: output target peripheral TIMER31_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER40_ITI14: output target peripheral TIMER40_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER41_ITI14: output target peripheral TIMER41_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER42_ITI14: output target peripheral TIMER42_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER43_ITI14: output target peripheral TIMER43_ITI14
  - 取值/补充：TRIGSEL_OUTPUT_TIMER44_ITI14: output target peripheral TIMER44_ITI14
**返回值：**
- SET or RESET

定义位置：[gd32h73x_75x_trigsel.h:346](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L346)；[gd32h73x_75x_trigsel.c:559](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trigsel.c#L559)。

## 宏、寄存器与常量

共 56 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `TRIGSEL` | `TRIGSEL_BASE` | TRIGSEL base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L41) |
| `TRIGSEL_EXTOUT0` | `REG32((TRIGSEL) + 0x00000000U)` | TRIGSEL trigger selection for EXTOUT0 register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L44) |
| `TRIGSEL_EXTOUT1` | `REG32((TRIGSEL) + 0x00000004U)` | TRIGSEL trigger selection for EXTOUT1 register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L45) |
| `TRIGSEL_EXTOUT2` | `REG32((TRIGSEL) + 0x00000008U)` | TRIGSEL trigger selection for EXTOUT2 register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L46) |
| `TRIGSEL_EXTOUT3` | `REG32((TRIGSEL) + 0x0000000CU)` | TRIGSEL trigger selection for EXTOUT3 register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L47) |
| `TRIGSEL_ADC0` | `REG32((TRIGSEL) + 0x00000010U)` | TRIGSEL trigger selection for ADC0 register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L48) |
| `TRIGSEL_ADC1` | `REG32((TRIGSEL) + 0x00000014U)` | TRIGSEL trigger selection for ADC1 register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L49) |
| `TRIGSEL_ADC2` | `REG32((TRIGSEL) + 0x00000018U)` | TRIGSEL trigger selection for ADC2 register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L50) |
| `TRIGSEL_DAC0OUT0` | `REG32((TRIGSEL) + 0x0000001CU)` | TRIGSEL trigger selection for DAC0_OUT0 register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L51) |
| `TRIGSEL_DAC0OUT1` | `REG32((TRIGSEL) + 0x00000020U)` | TRIGSEL trigger selection for DAC0_OUT1 register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L52) |
| `TRIGSEL_TIMER0BRKIN` | `REG32((TRIGSEL) + 0x00000024U)` | TRIGSEL trigger selection for TIMER0_BRKIN register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L53) |
| `TRIGSEL_TIMER7BRKIN` | `REG32((TRIGSEL) + 0x00000028U)` | TRIGSEL trigger selection for TIMER7_BRKIN register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L54) |
| `TRIGSEL_TIMER14BRKIN` | `REG32((TRIGSEL) + 0x0000002CU)` | TRIGSEL trigger selection for TIMER14_BRKIN register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L55) |
| `TRIGSEL_TIMER15BRKIN` | `REG32((TRIGSEL) + 0x00000030U)` | TRIGSEL trigger selection for TIMER15_BRKIN register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L56) |
| `TRIGSEL_TIMER16BRKIN` | `REG32((TRIGSEL) + 0x00000034U)` | TRIGSEL trigger selection for TIMER16_BRKIN register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L57) |
| `TRIGSEL_TIMER40BRKIN` | `REG32((TRIGSEL) + 0x00000038U)` | TRIGSEL trigger selection for TIMER40_BRKIN register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L58) |
| `TRIGSEL_TIMER41BRKIN` | `REG32((TRIGSEL) + 0x0000003CU)` | TRIGSEL trigger selection for TIMER41_BRKIN register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L59) |
| `TRIGSEL_TIMER42BRKIN` | `REG32((TRIGSEL) + 0x00000040U)` | TRIGSEL trigger selection for TIMER42_BRKIN register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L60) |
| `TRIGSEL_TIMER43BRKIN` | `REG32((TRIGSEL) + 0x00000044U)` | TRIGSEL trigger selection for TIMER43_BRKIN register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L61) |
| `TRIGSEL_TIMER44BRKIN` | `REG32((TRIGSEL) + 0x00000048U)` | TRIGSEL trigger selection for TIMER44_BRKIN register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L62) |
| `TRIGSEL_CAN0` | `REG32((TRIGSEL) + 0x0000004CU)` | TRIGSEL trigger selection for CAN0 register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L63) |
| `TRIGSEL_CAN1` | `REG32((TRIGSEL) + 0x00000050U)` | TRIGSEL trigger selection for CAN1 register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L64) |
| `TRIGSEL_CAN2` | `REG32((TRIGSEL) + 0x00000054U)` | TRIGSEL trigger selection for CAN2 register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L65) |
| `TRIGSEL_LPDTS` | `REG32((TRIGSEL) + 0x00000058U)` | TRIGSEL trigger selection for LPDTS register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L66) |
| `TRIGSEL_TIMER0ETI` | `REG32((TRIGSEL) + 0x0000005CU)` | TRIGSEL trigger selection for TIMER0_ETI register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L67) |
| `TRIGSEL_TIMER1ETI` | `REG32((TRIGSEL) + 0x00000060U)` | TRIGSEL trigger selection for TIMER1_ETI register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L68) |
| `TRIGSEL_TIMER2ETI` | `REG32((TRIGSEL) + 0x00000064U)` | TRIGSEL trigger selection for TIMER2_ETI register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L69) |
| `TRIGSEL_TIMER3ETI` | `REG32((TRIGSEL) + 0x00000068U)` | TRIGSEL trigger selection for TIMER3_ETI register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L70) |
| `TRIGSEL_TIMER4ETI` | `REG32((TRIGSEL) + 0x0000006CU)` | TRIGSEL trigger selection for TIMER4_ETI register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L71) |
| `TRIGSEL_TIMER7ETI` | `REG32((TRIGSEL) + 0x00000070U)` | TRIGSEL trigger selection for TIMER7_ETI register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L72) |
| `TRIGSEL_TIMER22ETI` | `REG32((TRIGSEL) + 0x00000074U)` | TRIGSEL trigger selection for TIMER22_ETI register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L73) |
| `TRIGSEL_TIMER23ETI` | `REG32((TRIGSEL) + 0x00000078U)` | TRIGSEL trigger selection for TIMER23_ETI register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L74) |
| `TRIGSEL_TIMER30ETI` | `REG32((TRIGSEL) + 0x0000007CU)` | TRIGSEL trigger selection for TIMER30_ETI register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L76) |
| `TRIGSEL_TIMER31ETI` | `REG32((TRIGSEL) + 0x00000080U)` | TRIGSEL trigger selection for TIMER31_ETI register | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L77) |
| `TRIGSEL_EDOUT` | `REG32((TRIGSEL) + 0x00000084U)` | TRIGSEL trigger selection for EDOUT register | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L79) |
| `TRIGSEL_HPDF` | `REG32((TRIGSEL) + 0x00000088U)` | TRIGSEL trigger selection for HPDF register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L80) |
| `TRIGSEL_TIMER0ITI14` | `REG32((TRIGSEL) + 0x0000008CU)` | TRIGSEL trigger selection for TIMER0_ITI14 register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L81) |
| `TRIGSEL_TIMER1ITI14` | `REG32((TRIGSEL) + 0x00000090U)` | TRIGSEL trigger selection for TIMER1_ITI14 register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L82) |
| `TRIGSEL_TIMER2ITI14` | `REG32((TRIGSEL) + 0x00000094U)` | TRIGSEL trigger selection for TIMER2_ITI14 register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L83) |
| `TRIGSEL_TIMER3ITI14` | `REG32((TRIGSEL) + 0x00000098U)` | TRIGSEL trigger selection for TIMER3_ITI14 register | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L84) |
| `TRIGSEL_TIMER4ITI14` | `REG32((TRIGSEL) + 0x0000009CU)` | TRIGSEL trigger selection for TIMER4_ITI14 register | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L85) |
| `TRIGSEL_TIMER7ITI14` | `REG32((TRIGSEL) + 0x000000A0U)` | TRIGSEL trigger selection for TIMER7_ITI14 register | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L86) |
| `TRIGSEL_TIMER14ITI14` | `REG32((TRIGSEL) + 0x000000A4U)` | TRIGSEL trigger selection for TIMER14_ITI14 register | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L87) |
| `TRIGSEL_TIMER22ITI14` | `REG32((TRIGSEL) + 0x000000A8U)` | TRIGSEL trigger selection for TIMER22_ITI14 register | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L88) |
| `TRIGSEL_TIMER23ITI14` | `REG32((TRIGSEL) + 0x000000ACU)` | TRIGSEL trigger selection for TIMER23_ITI14 register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L89) |
| `TRIGSEL_TIMER30ITI14` | `REG32((TRIGSEL) + 0x000000B0U)` | TRIGSEL trigger selection for TIMER30_ITI14 register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L91) |
| `TRIGSEL_TIMER31ITI14` | `REG32((TRIGSEL) + 0x000000B4U)` | TRIGSEL trigger selection for TIMER31_ITI14 register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L92) |
| `TRIGSEL_TIMER40ITI14` | `REG32((TRIGSEL) + 0x000000B8U)` | TRIGSEL trigger selection for TIMER40_ITI14 register | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L94) |
| `TRIGSEL_TIMER41ITI14` | `REG32((TRIGSEL) + 0x000000BCU)` | TRIGSEL trigger selection for TIMER41_ITI14 register | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L95) |
| `TRIGSEL_TIMER42ITI14` | `REG32((TRIGSEL) + 0x000000C0U)` | TRIGSEL trigger selection for TIMER42_ITI14 register | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L96) |
| `TRIGSEL_TIMER43ITI14` | `REG32((TRIGSEL) + 0x000000C4U)` | TRIGSEL trigger selection for TIMER43_ITI14 register | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L97) |
| `TRIGSEL_TIMER44ITI14` | `REG32((TRIGSEL) + 0x000000C8U)` | TRIGSEL trigger selection for TIMER44_ITI14 register | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L98) |
| `TRIGSEL_TARGET_INSEL0` | `BITS(0,7)` | trigger input source selection for output0 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L102) |
| `TRIGSEL_TARGET_INSEL1` | `BITS(8,15)` | trigger input source selection for output1 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L103) |
| `TRIGSEL_TARGET_INSEL2` | `BITS(16,23)` | trigger input source selection for output2 | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L104) |
| `TRIGSEL_TARGET_LK` | `BIT(31)` | TRIGSEL register lock | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trigsel.h#L105) |

## 类型定义

共 2 个 typedef 声明。

### 109 行

```c
typedef enum
{
    TRIGSEL_INPUT_0                       = ((uint8_t)0x00U),               /*!< trigger input source 0 */
    TRIGSEL_INPUT_1                       = ((uint8_t)0x01U),               /*!< trigger input source 1 */
    TRIGSEL_INPUT_TRIGSEL_IN0             = ((uint8_t)0x02U),               /*!< trigger input source TRIGSEL_IN0 pin */
    TRIGSEL_INPUT_TRIGSEL_IN1             = ((uint8_t)0x03U),               /*!< trigger input source TRIGSEL_IN1 pin */
    TRIGSEL_INPUT_TRIGSEL_IN2             = ((uint8_t)0x04U),               /*!< trigger input source TRIGSEL_IN2 pin */
    TRIGSEL_INPUT_TRIGSEL_IN3             = ((uint8_t)0x05U),               /*!< trigger input source TRIGSEL_IN3 pin */
    TRIGSEL_INPUT_TRIGSEL_IN4             = ((uint8_t)0x06U),               /*!< trigger input source TRIGSEL_IN4 pin */
    TRIGSEL_INPUT_TRIGSEL_IN5             = ((uint8_t)0x07U),               /*!< trigger input source TRIGSEL_IN5 pin */
    TRIGSEL_INPUT_TRIGSEL_IN6             = ((uint8_t)0x08U),               /*!< trigger input source TRIGSEL_IN6 pin */
    TRIGSEL_INPUT_TRIGSEL_IN7             = ((uint8_t)0x09U),               /*!< trigger input source TRIGSEL_IN7 pin */
    TRIGSEL_INPUT_TRIGSEL_IN8             = ((uint8_t)0x0AU),               /*!< trigger input source TRIGSEL_IN8 pin */
    TRIGSEL_INPUT_TRIGSEL_IN9             = ((uint8_t)0x0BU),               /*!< trigger input source TRIGSEL_IN9 pin */
    TRIGSEL_INPUT_TRIGSEL_IN10            = ((uint8_t)0x0CU),               /*!< trigger input source TRIGSEL_IN10 pin */
    TRIGSEL_INPUT_TRIGSEL_IN11            = ((uint8_t)0x0DU),               /*!< trigger input source TRIGSEL_IN11 pin */
    TRIGSEL_INPUT_TRIGSEL_IN12            = ((uint8_t)0x0EU),               /*!< trigger input source TRIGSEL_IN12 pin */
    TRIGSEL_INPUT_TRIGSEL_IN13            = ((uint8_t)0x0FU),               /*!< trigger input source TRIGSEL_IN13 pin */
    TRIGSEL_INPUT_LXTAL_TRG               = ((uint8_t)0x10U),               /*!< trigger input source LXTAL_TRG */
    TRIGSEL_INPUT_TIMER0_TRGO0            = ((uint8_t)0x11U),               /*!< trigger input source TIMER0 TRGO0 */
    TRIGSEL_INPUT_TIMER0_TRGO1            = ((uint8_t)0x12U),               /*!< trigger input source TIMER0 TRGO1 */
    TRIGSEL_INPUT_TIMER0_CH0              = ((uint8_t)0x13U),               /*!< trigger input source TIMER0 CH0 */
    TRIGSEL_INPUT_TIMER0_CH1              = ((uint8_t)0x14U),               /*!< trigger input source TIMER0 CH1 */
    TRIGSEL_INPUT_TIMER0_CH2              = ((uint8_t)0x15U),               /*!< trigger input source TIMER0 CH2 */
    TRIGSEL_INPUT_TIMER0_CH3              = ((uint8_t)0x16U),               /*!< trigger input source TIMER0 CH3 */
    TRIGSEL_INPUT_TIMER0_MCH0             = ((uint8_t)0x17U),               /*!< trigger input source TIMER0 MCH0 */
    TRIGSEL_INPUT_TIMER0_MCH1             = ((uint8_t)0x18U),               /*!< trigger input source TIMER0 MCH1 */
    TRIGSEL_INPUT_TIMER0_MCH2             = ((uint8_t)0x19U),               /*!< trigger input source TIMER0 MCH2 */
    TRIGSEL_INPUT_TIMER0_MCH3             = ((uint8_t)0x1AU),               /*!< trigger input source TIMER0 MCH3 */
    TRIGSEL_INPUT_TIMER0_BRKIN0           = ((uint8_t)0x21U),               /*!< trigger input source TIMER0 BRKIN0 */
    TRIGSEL_INPUT_TIMER0_BRKIN1           = ((uint8_t)0x22U),               /*!< trigger input source TIMER0 BRKIN1 */
    TRIGSEL_INPUT_TIMER0_BRKIN2           = ((uint8_t)0x23U),               /*!< trigger input source TIMER0 BRKIN2 */
    TRIGSEL_INPUT_TIMER0_ETI              = ((uint8_t)0x24U),               /*!< trigger input source TIMER0 ETI */
    TRIGSEL_INPUT_TIMER1_TRGO0            = ((uint8_t)0x25U),               /*!< trigger input source TIMER1 TRGO0 */
    TRIGSEL_INPUT_TIMER1_CH0              = ((uint8_t)0x26U),               /*!< trigger input source TIMER1 CH0 */
    TRIGSEL_INPUT_TIMER1_CH1              = ((uint8_t)0x27U),               /*!< trigger input source TIMER1 CH1 */
    TRIGSEL_INPUT_TIMER1_CH2              = ((uint8_t)0x28U),               /*!< trigger input source TIMER1 CH2 */
    TRIGSEL_INPUT_TIMER1_CH3              = ((uint8_t)0x29U),               /*!< trigger input source TIMER1 CH3 */
    TRIGSEL_INPUT_TIMER1_ETI              = ((uint8_t)0x2AU),               /*!< trigger input source TIMER1 ETI */
    TRIGSEL_INPUT_TIMER2_TRGO0            = ((uint8_t)0x2BU),               /*!< trigger input source TIMER2 TRGO0 */
    TRIGSEL_INPUT_TIMER2_CH0              = ((uint8_t)0x2CU),               /*!< trigger input source TIMER2 CH0 */
    TRIGSEL_INPUT_TIMER2_CH1              = ((uint8_t)0x2DU),               /*!< trigger input source TIMER2 CH1 */
    TRIGSEL_INPUT_TIMER2_CH2              = ((uint8_t)0x2EU),               /*!< trigger input source TIMER2 CH2 */
    TRIGSEL_INPUT_TIMER2_CH3              = ((uint8_t)0x2FU),               /*!< trigger input source TIMER2 CH3 */
    TRIGSEL_INPUT_TIMER2_ETI              = ((uint8_t)0x30U),               /*!< trigger input source TIMER2 ETI */
    TRIGSEL_INPUT_TIMER3_TRGO0            = ((uint8_t)0x31U),               /*!< trigger input source TIMER3 TRGO0 */
    TRIGSEL_INPUT_TIMER3_CH0              = ((uint8_t)0x32U),               /*!< trigger input source TIMER3 CH0 */
    TRIGSEL_INPUT_TIMER3_CH1              = ((uint8_t)0x33U),               /*!< trigger input source TIMER3 CH1 */
    TRIGSEL_INPUT_TIMER3_CH2              = ((uint8_t)0x34U),               /*!< trigger input source TIMER3 CH2 */
    TRIGSEL_INPUT_TIMER3_CH3              = ((uint8_t)0x35U),               /*!< trigger input source TIMER3 CH3 */
    TRIGSEL_INPUT_TIMER3_ETI              = ((uint8_t)0x36U),               /*!< trigger input source TIMER3 ETI */
    TRIGSEL_INPUT_TIMER4_TRGO0            = ((uint8_t)0x37U),               /*!< trigger input source TIMER4 TRGO0 */
    TRIGSEL_INPUT_TIMER4_CH0              = ((uint8_t)0x38U),               /*!< trigger input source TIMER4 CH0 */
    TRIGSEL_INPUT_TIMER4_CH1              = ((uint8_t)0x39U),               /*!< trigger input source TIMER4 CH1 */
    TRIGSEL_INPUT_TIMER4_CH2              = ((uint8_t)0x3AU),               /*!< trigger input source TIMER4 CH2 */
    TRIGSEL_INPUT_TIMER4_CH3              = ((uint8_t)0x3BU),               /*!< trigger input source TIMER4 CH3 */
    TRIGSEL_INPUT_TIMER4_ETI              = ((uint8_t)0x3CU),               /*!< trigger input source TIMER4 ETI */
    TRIGSEL_INPUT_TIMER5_TRGO0            = ((uint8_t)0x3DU),               /*!< trigger input source TIMER5 TRGO0 */
    TRIGSEL_INPUT_TIMER6_TRGO0            = ((uint8_t)0x3EU),               /*!< trigger input source TIMER6 TRGO0 */
    TRIGSEL_INPUT_TIMER7_TRGO0            = ((uint8_t)0x3FU),               /*!< trigger input source TIMER7 TRGO0 */
    TRIGSEL_INPUT_TIMER7_TRGO1            = ((uint8_t)0x40U),               /*!< trigger input source TIMER7 TRGO1 */
    TRIGSEL_INPUT_TIMER7_CH0              = ((uint8_t)0x41U),               /*!< trigger input source TIMER7 CH0 */
    TRIGSEL_INPUT_TIMER7_CH1              = ((uint8_t)0x42U),               /*!< trigger input source TIMER7 CH1 */
    TRIGSEL_INPUT_TIMER7_CH2              = ((uint8_t)0x43U),               /*!< trigger input source TIMER7 CH2 */
    TRIGSEL_INPUT_TIMER7_CH3              = ((uint8_t)0x44U),               /*!< trigger input source TIMER7 CH3 */
    TRIGSEL_INPUT_TIMER7_MCH0             = ((uint8_t)0x45U),               /*!< trigger input source TIMER7 MCH0 */
    TRIGSEL_INPUT_TIMER7_MCH1             = ((uint8_t)0x46U),               /*!< trigger input source TIMER7 MCH1 */
    TRIGSEL_INPUT_TIMER7_MCH2             = ((uint8_t)0x47U),               /*!< trigger input source TIMER7 MCH2 */
    TRIGSEL_INPUT_TIMER7_MCH3             = ((uint8_t)0x48U),               /*!< trigger input source TIMER7 MCH3 */
    TRIGSEL_INPUT_TIMER7_BRKIN0           = ((uint8_t)0x4FU),               /*!< trigger input source TIMER7 BRKIN0 */
    TRIGSEL_INPUT_TIMER7_BRKIN1           = ((uint8_t)0x50U),               /*!< trigger input source TIMER7 BRKIN1 */
    TRIGSEL_INPUT_TIMER7_BRKIN2           = ((uint8_t)0x51U),               /*!< trigger input source TIMER7 BRKIN2 */
    TRIGSEL_INPUT_TIMER7_ETI              = ((uint8_t)0x52U),               /*!< trigger input source TIMER7 ETI */
    TRIGSEL_INPUT_TIMER14_TRGO0           = ((uint8_t)0x53U),               /*!< trigger input source TIMER14 TRGO0 */
    TRIGSEL_INPUT_TIMER14_CH0             = ((uint8_t)0x54U),               /*!< trigger input source TIMER14 CH0 */
    TRIGSEL_INPUT_TIMER14_CH1             = ((uint8_t)0x55U),               /*!< trigger input source TIMER14 CH1 */
    TRIGSEL_INPUT_TIMER14_MCH0            = ((uint8_t)0x56U),               /*!< trigger input source TIMER14 MCH0 */
    TRIGSEL_INPUT_TIMER14_BRKIN0          = ((uint8_t)0x59U),               /*!< trigger input source TIMER14 BRKIN0 */
    TRIGSEL_INPUT_TIMER15_CH0             = ((uint8_t)0x5AU),               /*!< trigger input source TIMER15 CH0 */
    TRIGSEL_INPUT_TIMER15_MCH0            = ((uint8_t)0x5BU),               /*!< trigger input source TIMER15 MCH0 */
    TRIGSEL_INPUT_TIMER15_BRKIN0          = ((uint8_t)0x5EU),               /*!< trigger input source TIMER15 BRKIN0 */
    TRIGSEL_INPUT_TIMER16_CH0             = ((uint8_t)0x5FU),               /*!< trigger input source TIMER16 CH0 */
    TRIGSEL_INPUT_TIMER16_MCH0            = ((uint8_t)0x60U),               /*!< trigger input source TIMER16 MCH0 */
    TRIGSEL_INPUT_TIMER16_BRKIN0          = ((uint8_t)0x63U),               /*!< trigger input source TIMER16 BRKIN0 */
    TRIGSEL_INPUT_TIMER22_TRGO0           = ((uint8_t)0x64U),               /*!< trigger input source TIMER22 TRGO0 */
    TRIGSEL_INPUT_TIMER22_CH0             = ((uint8_t)0x65U),               /*!< trigger input source TIMER22 CH0 */
    TRIGSEL_INPUT_TIMER22_CH1             = ((uint8_t)0x66U),               /*!< trigger input source TIMER22 CH1 */
    TRIGSEL_INPUT_TIMER22_CH2             = ((uint8_t)0x67U),               /*!< trigger input source TIMER22 CH2 */
    TRIGSEL_INPUT_TIMER22_CH3             = ((uint8_t)0x68U),               /*!< trigger input source TIMER22 CH3 */
    TRIGSEL_INPUT_TIMER22_ETI             = ((uint8_t)0x69U),               /*!< trigger input source TIMER22 ETI */
    TRIGSEL_INPUT_TIMER23_TRGO0           = ((uint8_t)0x6AU),               /*!< trigger input source TIMER23 TRGO0 */
    TRIGSEL_INPUT_TIMER23_CH0             = ((uint8_t)0x6BU),               /*!< trigger input source TIMER23 CH0 */
    TRIGSEL_INPUT_TIMER23_CH1             = ((uint8_t)0x6CU),               /*!< trigger input source TIMER23 CH1 */
    TRIGSEL_INPUT_TIMER23_CH2             = ((uint8_t)0x6DU),               /*!< trigger input source TIMER23 CH2 */
    TRIGSEL_INPUT_TIMER23_CH3             = ((uint8_t)0x6EU),               /*!< trigger input source TIMER23 CH3 */
    TRIGSEL_INPUT_TIMER23_ETI             = ((uint8_t)0x6FU),               /*!< trigger input source TIMER23 ETI */
#ifndef GD32H75E
    TRIGSEL_INPUT_TIMER30_TRGO0           = ((uint8_t)0x70U),               /*!< trigger input source TIMER30 TRGO0 */
    TRIGSEL_INPUT_TIMER30_CH0             = ((uint8_t)0x71U),               /*!< trigger input source TIMER30 CH0 */
    TRIGSEL_INPUT_TIMER30_CH1             = ((uint8_t)0x72U),               /*!< trigger input source TIMER30 CH1 */
    TRIGSEL_INPUT_TIMER30_CH2             = ((uint8_t)0x73U),               /*!< trigger input source TIMER30 CH2 */
    TRIGSEL_INPUT_TIMER30_CH3             = ((uint8_t)0x74U),               /*!< trigger input source TIMER30 CH3 */
    TRIGSEL_INPUT_TIMER30_ETI             = ((uint8_t)0x75U),               /*!< trigger input source TIMER30 ETI */
    TRIGSEL_INPUT_TIMER31_TRGO0           = ((uint8_t)0x76U),               /*!< trigger input source TIMER31 TRGO0 */
    TRIGSEL_INPUT_TIMER31_CH0             = ((uint8_t)0x77U),               /*!< trigger input source TIMER31 CH0 */
    TRIGSEL_INPUT_TIMER31_CH1             = ((uint8_t)0x78U),               /*!< trigger input source TIMER31 CH1 */
    TRIGSEL_INPUT_TIMER31_CH2             = ((uint8_t)0x79U),               /*!< trigger input source TIMER31 CH2 */
    TRIGSEL_INPUT_TIMER31_CH3             = ((uint8_t)0x7AU),               /*!< trigger input source TIMER31 CH3 */
    TRIGSEL_INPUT_TIMER31_ETI             = ((uint8_t)0x7BU),               /*!< trigger input source TIMER31 ETI */
#endif /* GD32H75E */
    TRIGSEL_INPUT_TIMER40_TRGO0           = ((uint8_t)0x7CU),               /*!< trigger input source TIMER40 TRGO0 */
    TRIGSEL_INPUT_TIMER40_CH0             = ((uint8_t)0x7DU),               /*!< trigger input source TIMER40 CH0 */
    TRIGSEL_INPUT_TIMER40_CH1             = ((uint8_t)0x7EU),               /*!< trigger input source TIMER40 CH1 */
    TRIGSEL_INPUT_TIMER40_MCH0            = ((uint8_t)0x7FU),               /*!< trigger input source TIMER40 MCH0 */
    TRIGSEL_INPUT_TIMER40_BRKIN0          = ((uint8_t)0x82U),               /*!< trigger input source TIMER40 BRKIN0 */
    TRIGSEL_INPUT_TIMER41_TRGO0           = ((uint8_t)0x83U),               /*!< trigger input source TIMER41 TRGO0 */
    TRIGSEL_INPUT_TIMER41_CH0             = ((uint8_t)0x84U),               /*!< trigger input source TIMER41 CH0 */
    TRIGSEL_INPUT_TIMER41_CH1             = ((uint8_t)0x85U),               /*!< trigger input source TIMER41 CH1 */
    TRIGSEL_INPUT_TIMER41_MCH0            = ((uint8_t)0x86U),               /*!< trigger input source TIMER41 MCH0 */
    TRIGSEL_INPUT_TIMER41_BRKIN0          = ((uint8_t)0x89U),               /*!< trigger input source TIMER41 BRKIN0 */
    TRIGSEL_INPUT_TIMER42_TRGO0           = ((uint8_t)0x8AU),               /*!< trigger input source TIMER42 TRGO0 */
    TRIGSEL_INPUT_TIMER42_CH0             = ((uint8_t)0x8BU),               /*!< trigger input source TIMER42 CH0 */
    TRIGSEL_INPUT_TIMER42_CH1             = ((uint8_t)0x8CU),               /*!< trigger input source TIMER42 CH1 */
    TRIGSEL_INPUT_TIMER42_MCH0            = ((uint8_t)0x8DU),               /*!< trigger input source TIMER42 MCH0 */
    TRIGSEL_INPUT_TIMER42_BRKIN0          = ((uint8_t)0x90U),               /*!< trigger input source TIMER42 BRKIN0 */
    TRIGSEL_INPUT_TIMER43_TRGO0           = ((uint8_t)0x91U),               /*!< trigger input source TIMER43 TRGO0 */
    TRIGSEL_INPUT_TIMER43_CH0             = ((uint8_t)0x92U),               /*!< trigger input source TIMER43 CH0 */
    TRIGSEL_INPUT_TIMER43_CH1             = ((uint8_t)0x93U),               /*!< trigger input source TIMER43 CH1 */
    TRIGSEL_INPUT_TIMER43_MCH0            = ((uint8_t)0x94U),               /*!< trigger input source TIMER43 MCH0 */
    TRIGSEL_INPUT_TIMER43_BRKIN0          = ((uint8_t)0x97U),               /*!< trigger input source TIMER43 BRKIN0 */
    TRIGSEL_INPUT_TIMER44_TRGO0           = ((uint8_t)0x98U),               /*!< trigger input source TIMER44 TRGO0 */
    TRIGSEL_INPUT_TIMER44_CH0             = ((uint8_t)0x99U),               /*!< trigger input source TIMER44 CH0 */
    TRIGSEL_INPUT_TIMER44_CH1             = ((uint8_t)0x9AU),               /*!< trigger input source TIMER44 CH1 */
    TRIGSEL_INPUT_TIMER44_MCH0            = ((uint8_t)0x9BU),               /*!< trigger input source TIMER44 MCH0 */
    TRIGSEL_INPUT_TIMER44_BRKIN0          = ((uint8_t)0x9EU),               /*!< trigger input source TIMER44 BRKIN0 */
    TRIGSEL_INPUT_TIMER50_TRGO0           = ((uint8_t)0x9FU),               /*!< trigger input source TIMER50 TRGO0 */
    TRIGSEL_INPUT_TIMER51_TRGO0           = ((uint8_t)0xA0U),               /*!< trigger input source TIMER51 TRGO0 */
    TRIGSEL_INPUT_RTC_ALARM               = ((uint8_t)0xA1U),               /*!< trigger input source RTC alarm */
    TRIGSEL_INPUT_RTC_TPTS                = ((uint8_t)0xA2U),               /*!< trigger input source RTC tamper and time-stamp */
    TRIGSEL_INPUT_ADC0_WD0_OUT            = ((uint8_t)0xA3U),               /*!< trigger input source ADC0 watchdog0 output */
    TRIGSEL_INPUT_ADC0_WD1_OUT            = ((uint8_t)0xA4U),               /*!< trigger input source ADC0 watchdog1 output */
    TRIGSEL_INPUT_ADC0_WD2_OUT            = ((uint8_t)0xA5U),               /*!< trigger input source ADC0 watchdog2 output */
    TRIGSEL_INPUT_ADC1_WD0_OUT            = ((uint8_t)0xA6U),               /*!< trigger input source ADC1 watchdog0 output */
    TRIGSEL_INPUT_ADC1_WD1_OUT            = ((uint8_t)0xA7U),               /*!< trigger input source ADC1 watchdog1 output */
    TRIGSEL_INPUT_ADC1_WD2_OUT            = ((uint8_t)0xA8U),               /*!< trigger input source ADC1 watchdog2 output */
    TRIGSEL_INPUT_ADC2_WD0_OUT            = ((uint8_t)0xA9U),               /*!< trigger input source ADC2 watchdog0 output */
    TRIGSEL_INPUT_ADC2_WD1_OUT            = ((uint8_t)0xAAU),               /*!< trigger input source ADC2 watchdog1 output */
    TRIGSEL_INPUT_ADC2_WD2_OUT            = ((uint8_t)0xABU),               /*!< trigger input source ADC2 watchdog2 output */
    TRIGSEL_INPUT_CMP0_OUT                = ((uint8_t)0xACU),               /*!< trigger input source CMP0_OUT */
    TRIGSEL_INPUT_CMP1_OUT                = ((uint8_t)0xADU),               /*!< trigger input source CMP1_OUT */
    TRIGSEL_INPUT_SAI0_FS0                = ((uint8_t)0xAEU),               /*!< trigger input source SAI0_FS0 */
    TRIGSEL_INPUT_SAI0_FS1                = ((uint8_t)0xAFU),               /*!< trigger input source SAI0_FS1 */
    TRIGSEL_INPUT_SAI2_FS0                = ((uint8_t)0xB0U),               /*!< trigger input source SAI2_FS0 */
    TRIGSEL_INPUT_SAI2_FS1                = ((uint8_t)0xB1U),               /*!< trigger input source SAI2_FS1 */
}trigsel_source_enum;
```

### 266 行

```c
typedef enum
{
    TRIGSEL_OUTPUT_TRIGSEL_OUT0           = ((uint8_t)0x00U),               /*!< output target peripheral TRIGSEL_OUT0 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT1           = ((uint8_t)0x01U),               /*!< output target peripheral TRIGSEL_OUT1 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT2           = ((uint8_t)0x04U),               /*!< output target peripheral TRIGSEL_OUT2 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT3           = ((uint8_t)0x05U),               /*!< output target peripheral TRIGSEL_OUT3 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT4           = ((uint8_t)0x08U),               /*!< output target peripheral TRIGSEL_OUT4 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT5           = ((uint8_t)0x09U),               /*!< output target peripheral TRIGSEL_OUT5 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT6           = ((uint8_t)0x0CU),               /*!< output target peripheral TRIGSEL_OUT6 pin */
    TRIGSEL_OUTPUT_TRIGSEL_OUT7           = ((uint8_t)0x0DU),               /*!< output target peripheral TRIGSEL_OUT7 pin */
    TRIGSEL_OUTPUT_ADC0_ROUTRG            = ((uint8_t)0x10U),               /*!< output target peripheral ADC0_ROUTRG */
    TRIGSEL_OUTPUT_ADC0_INSTRG            = ((uint8_t)0x11U),               /*!< output target peripheral ADC0_INSTRG */
    TRIGSEL_OUTPUT_ADC1_ROUTRG            = ((uint8_t)0x14U),               /*!< output target peripheral ADC1_ROUTRG */
    TRIGSEL_OUTPUT_ADC1_INSTRG            = ((uint8_t)0x15U),               /*!< output target peripheral ADC1_INSTRG */
    TRIGSEL_OUTPUT_ADC2_ROUTRG            = ((uint8_t)0x18U),               /*!< output target peripheral ADC2_ROUTRG */
    TRIGSEL_OUTPUT_ADC2_INSTRG            = ((uint8_t)0x19U),               /*!< output target peripheral ADC2_INSTRG */
    TRIGSEL_OUTPUT_DAC0_OUT0_EXTRG        = ((uint8_t)0x1CU),               /*!< output target peripheral DAC0_OUT0_EXTRG */
    TRIGSEL_OUTPUT_DAC0_OUT1_EXTRG        = ((uint8_t)0x20U),               /*!< output target peripheral DAC0_OUT1_EXTRG */
    TRIGSEL_OUTPUT_TIMER0_BRKIN0          = ((uint8_t)0x24U),               /*!< output target peripheral TIMER0_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER0_BRKIN1          = ((uint8_t)0x25U),               /*!< output target peripheral TIMER0_BRKIN1 */
    TRIGSEL_OUTPUT_TIMER0_BRKIN2          = ((uint8_t)0x26U),               /*!< output target peripheral TIMER0_BRKIN2 */
    TRIGSEL_OUTPUT_TIMER7_BRKIN0          = ((uint8_t)0x28U),               /*!< output target peripheral TIMER7_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER7_BRKIN1          = ((uint8_t)0x29U),               /*!< output target peripheral TIMER7_BRKIN1 */
    TRIGSEL_OUTPUT_TIMER7_BRKIN2          = ((uint8_t)0x2AU),               /*!< output target peripheral TIMER7_BRKIN2 */
    TRIGSEL_OUTPUT_TIMER14_BRKIN0         = ((uint8_t)0x2CU),               /*!< output target peripheral TIMER14_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER15_BRKIN0         = ((uint8_t)0x30U),               /*!< output target peripheral TIMER15_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER16_BRKIN0         = ((uint8_t)0x34U),               /*!< output target peripheral TIMER16_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER40_BRKIN0         = ((uint8_t)0x38U),               /*!< output target peripheral TIMER40_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER41_BRKIN0         = ((uint8_t)0x3CU),               /*!< output target peripheral TIMER41_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER42_BRKIN0         = ((uint8_t)0x40U),               /*!< output target peripheral TIMER42_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER43_BRKIN0         = ((uint8_t)0x44U),               /*!< output target peripheral TIMER43_BRKIN0 */
    TRIGSEL_OUTPUT_TIMER44_BRKIN0         = ((uint8_t)0x48U),               /*!< output target peripheral TIMER44_BRKIN0 */
    TRIGSEL_OUTPUT_CAN0_EX_TIME_TICK      = ((uint8_t)0x4CU),               /*!< output target peripheral CAN0_EX_TIME_TICK */
    TRIGSEL_OUTPUT_CAN1_EX_TIME_TICK      = ((uint8_t)0x50U),               /*!< output target peripheral CAN1_EX_TIME_TICK */
    TRIGSEL_OUTPUT_CAN2_EX_TIME_TICK      = ((uint8_t)0x54U),               /*!< output target peripheral CAN2_EX_TIME_TICK */
    TRIGSEL_OUTPUT_LPDTS_TRG              = ((uint8_t)0x58U),               /*!< output target peripheral LPDTS_TRG */
    TRIGSEL_OUTPUT_TIMER0_ETI             = ((uint8_t)0x5CU),               /*!< output target peripheral TIMER0_ETI */
    TRIGSEL_OUTPUT_TIMER1_ETI             = ((uint8_t)0x60U),               /*!< output target peripheral TIMER1_ETI */
    TRIGSEL_OUTPUT_TIMER2_ETI             = ((uint8_t)0x64U),               /*!< output target peripheral TIMER2_ETI */
    TRIGSEL_OUTPUT_TIMER3_ETI             = ((uint8_t)0x68U),               /*!< output target peripheral TIMER3_ETI */
    TRIGSEL_OUTPUT_TIMER4_ETI             = ((uint8_t)0x6CU),               /*!< output target peripheral TIMER4_ETI */
    TRIGSEL_OUTPUT_TIMER7_ETI             = ((uint8_t)0x70U),               /*!< output target peripheral TIMER7_ETI */
    TRIGSEL_OUTPUT_TIMER22_ETI            = ((uint8_t)0x74U),               /*!< output target peripheral TIMER22_ETI */
    TRIGSEL_OUTPUT_TIMER23_ETI            = ((uint8_t)0x78U),               /*!< output target peripheral TIMER23_ETI */
#ifndef GD32H75E
    TRIGSEL_OUTPUT_TIMER30_ETI            = ((uint8_t)0x7CU),               /*!< output target peripheral TIMER30_ETI */
    TRIGSEL_OUTPUT_TIMER31_ETI            = ((uint8_t)0x80U),               /*!< output target peripheral TIMER31_ETI */
#endif /* GD32H75E */
    TRIGSEL_OUTPUT_EDOUT_TRG              = ((uint8_t)0x84U),               /*!< output target peripheral EDOUT_TRG */
    TRIGSEL_OUTPUT_HPDF_ITR               = ((uint8_t)0x88U),               /*!< output target peripheral HPDF_ITR */
    TRIGSEL_OUTPUT_TIMER0_ITI14           = ((uint8_t)0x8CU),               /*!< output target peripheral TIMER0_ITI14 */
    TRIGSEL_OUTPUT_TIMER1_ITI14           = ((uint8_t)0x90U),               /*!< output target peripheral TIMER1_ITI14 */
    TRIGSEL_OUTPUT_TIMER2_ITI14           = ((uint8_t)0x94U),               /*!< output target peripheral TIMER2_ITI14 */
    TRIGSEL_OUTPUT_TIMER3_ITI14           = ((uint8_t)0x98U),               /*!< output target peripheral TIMER3_ITI14 */
    TRIGSEL_OUTPUT_TIMER4_ITI14           = ((uint8_t)0x9CU),               /*!< output target peripheral TIMER4_ITI14 */
    TRIGSEL_OUTPUT_TIMER7_ITI14           = ((uint8_t)0xA0U),               /*!< output target peripheral TIMER7_ITI14 */
    TRIGSEL_OUTPUT_TIMER14_ITI14          = ((uint8_t)0xA4U),               /*!< output target peripheral TIMER14_ITI14 */
    TRIGSEL_OUTPUT_TIMER22_ITI14          = ((uint8_t)0xA8U),               /*!< output target peripheral TIMER22_ITI14 */
    TRIGSEL_OUTPUT_TIMER23_ITI14          = ((uint8_t)0xACU),               /*!< output target peripheral TIMER23_ITI14 */
#ifndef GD32H75E
    TRIGSEL_OUTPUT_TIMER30_ITI14          = ((uint8_t)0xB0U),               /*!< output target peripheral TIMER30_ITI14 */
    TRIGSEL_OUTPUT_TIMER31_ITI14          = ((uint8_t)0xB4U),               /*!< output target peripheral TIMER31_ITI14 */
#endif /* GD32H75E */
    TRIGSEL_OUTPUT_TIMER40_ITI14          = ((uint8_t)0xB8U),               /*!< output target peripheral TIMER40_ITI14 */
    TRIGSEL_OUTPUT_TIMER41_ITI14          = ((uint8_t)0xBCU),               /*!< output target peripheral TIMER41_ITI14 */
    TRIGSEL_OUTPUT_TIMER42_ITI14          = ((uint8_t)0xC0U),               /*!< output target peripheral TIMER42_ITI14 */
    TRIGSEL_OUTPUT_TIMER43_ITI14          = ((uint8_t)0xC4U),               /*!< output target peripheral TIMER43_ITI14 */
    TRIGSEL_OUTPUT_TIMER44_ITI14          = ((uint8_t)0xC8U),               /*!< output target peripheral TIMER44_ITI14 */
}trigsel_periph_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
