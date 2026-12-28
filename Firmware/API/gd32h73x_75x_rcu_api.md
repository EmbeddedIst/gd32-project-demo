# GD32H73X 75X RCU API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_rcu.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h)。
- 实现文件：[gd32h73x_75x_rcu.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c)。

## 函数 API

提取到 76 个顶层函数声明/内联函数。

### `rcu_deinit`

```c
void rcu_deinit(void);
```

**说明：** deinitialize the RCU (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2104](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2104)；[gd32h73x_75x_rcu.c:65](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L65)。

### `rcu_periph_clock_enable`

```c
void rcu_periph_clock_enable(rcu_periph_enum periph);
```

**说明：** enable the peripherals clock  (API_ID(0x0002U))
**参数：**
- `periph` \\[in\\]: RCU peripherals, refer to rcu_periph_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ENETx (x = 0,1): ENET1x clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxTX (x = 0,1): ENET1TX xclock (not for GD32H75E)
  - 取值/补充：RCU_ENETxRX (x = 0,1): ENET1RXx clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxPTP (x = 0,1): ENET1PTP clock (not for GD32H75E)
  - 取值/补充：RCU_USBHSx (x = 0,1): USBHS clock
  - 取值/补充：RCU_USBHSxULPI (x = 0,1): USBHSULPI clock
  - 取值/补充：RCU_DMAx (x = 0,1): DMA clock
  - 取值/补充：RCU_DMAMUX: DMAMUX clock
  - 取值/补充：RCU_DCI: DCI clock (not for GD32H75E)
  - 取值/补充：RCU_FAC: FAC clock
  - 取值/补充：RCU_SDIOx (x = 0,1): SDIO clock (not for GD32H75E)
  - 取值/补充：RCU_CAU: CAU clock (not for GD32H75E)
  - 取值/补充：RCU_HAU: HAU clock (not for GD32H75E)
  - 取值/补充：RCU_TRNG: TRNG clock
  - 取值/补充：RCU_TMU: TMU clock
  - 取值/补充：RCU_RAMECCMUx (x = 0,1): RAMECCMU clock
  - 取值/补充：RCU_EXMC: EXMC clock
  - 取值/补充：RCU_IPA: IPA clock (not for GD32H75E)
  - 取值/补充：RCU_MDMA: MDMMA clock
  - 取值/补充：RCU_OSPIM: OSPIM clock
  - 取值/补充：RCU_OSPIx (x = 0,1): OSPI0 clock
  - 取值/补充：RCU_RTDECx (x = 0,1): RTDEC0 clock (not for GD32H75E)
  - 取值/补充：RCU_CPU: CPU clock
  - 取值/补充：RCU_GPIOx (x = A,B,C,D,E,F,G,H,J,K): GPIO ports clock
  - 取值/补充：RCU_BKPSRAM: BKPSRAM clock
  - 取值/补充：RCU_CRC: CRC clock
  - 取值/补充：RCU_HWSEM: HWSEM clock (not for GD32H75E)
  - 取值/补充：RCU_TIMERx (x = 0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): TIMER clock (30,31 not for GD32H75E)
  - 取值/补充：RCU_RSPDIF: RSPDIF clock (not for GD32H75E)
  - 取值/补充：RCU_SPIx (x = 0,1,2,3,4,5): SPI clock
  - 取值/补充：RCU_MDIO: MDIO clock (not for GD32H75E)
  - 取值/补充：RCU_USARTx (x = 0,1,2,5): USART clock
  - 取值/补充：RCU_UARTx (x = 3,4,6,7): UART clock
  - 取值/补充：RCU_I2Cx (x = 0,1,2,3): I2C clock
  - 取值/补充：RCU_CTC: CTC clock
  - 取值/补充：RCU_DACHOLD: DACHOLD clock
  - 取值/补充：RCU_DAC: DAC clock
  - 取值/补充：RCU_ADCx (x = 0,1,2): ADC clock
  - 取值/补充：RCU_HPDF: HPDF clock
  - 取值/补充：RCU_SAIx (x = 0,1,2): SAI clock (not for GD32H75E)
  - 取值/补充：RCU_EDOUT: EDOUT clock
  - 取值/补充：RCU_TRIGSEL: TRIGSEL clock
  - 取值/补充：RCU_TLI: TLI clock (not for GD32H75E)
  - 取值/补充：RCU_WWDGT: WWDGT clock
  - 取值/补充：RCU_SYSCFG: SYSCFG clock
  - 取值/补充：RCU_CMP: CMP clock
  - 取值/补充：RCU_VREF: VREF clock
  - 取值/补充：RCU_LPDTS: LPDTS clock
  - 取值/补充：RCU_PMU: PMU clock
  - 取值/补充：RCU_RTC: RTC clock
  - 取值/补充：RCU_CANx (x = 0,1,2): can clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2106](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2106)；[gd32h73x_75x_rcu.c:169](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L169)。

### `rcu_periph_clock_disable`

```c
void rcu_periph_clock_disable(rcu_periph_enum periph);
```

**说明：** disable the peripherals clock (API_ID(0x0003U))
**参数：**
- `periph` \\[in\\]: RCU peripherals, refer to rcu_periph_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ENETx (x = 0,1): ENET clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxTX (x = 0,1): ENETTX clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxRX (x = 0,1): ENETRX clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxPTP (x = 0,1): ENETPTP clock (not for GD32H75E)
  - 取值/补充：RCU_USBHSx (x = 0,1): USBHS clock
  - 取值/补充：RCU_USBHSxULPI (x = 0,1): USBHSULPI clock
  - 取值/补充：RCU_DMAx (x = 0,1): DMA clock
  - 取值/补充：RCU_DMAMUX: DMAMUX clock
  - 取值/补充：RCU_DCI: DCI clock (not for GD32H75E)
  - 取值/补充：RCU_FAC: FAC clock
  - 取值/补充：RCU_SDIOx (x = 0,1): SDIO clock (not for GD32H75E)
  - 取值/补充：RCU_CAU: CAU clock (not for GD32H75E)
  - 取值/补充：RCU_HAU: HAU clock (not for GD32H75E)
  - 取值/补充：RCU_TRNG: TRNG clock
  - 取值/补充：RCU_TMU: TMU clock
  - 取值/补充：RCU_RAMECCMUx (x = 0,1): RAMECCMU clock
  - 取值/补充：RCU_EXMC: EXMC clock
  - 取值/补充：RCU_IPA: IPA clock (not for GD32H75E)
  - 取值/补充：RCU_MDMA: MDMMA clock
  - 取值/补充：RCU_OSPIM: OSPIM clock
  - 取值/补充：RCU_OSPIx (x = 0,1): OSPI0 clock
  - 取值/补充：RCU_RTDECx (x = 0,1): RTDEC0 clock (not for GD32H75E)
  - 取值/补充：RCU_CPU: CPU clock
  - 取值/补充：RCU_GPIOx (x = A,B,C,D,E,F,G,H,J,K): GPIO ports clock
  - 取值/补充：RCU_BKPSRAM: BKPSRAM clock
  - 取值/补充：RCU_CRC: CRC clock
  - 取值/补充：RCU_HWSEM: HWSEM clock (not for GD32H75E)
  - 取值/补充：RCU_TIMERx (x = 0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): TIMER clock (30,31 not for GD32H75E)
  - 取值/补充：RCU_RSPDIF: RSPDIF clock (not for GD32H75E)
  - 取值/补充：RCU_SPIx (x = 0,1,2,3,4,5): SPI clock
  - 取值/补充：RCU_MDIO: MDIO clock (not for GD32H75E)
  - 取值/补充：RCU_USARTx (x = 0,1,2,5): USART clock
  - 取值/补充：RCU_UARTx (x = 3,4,6,7): UART clock
  - 取值/补充：RCU_I2Cx (x = 0,1,2,3): I2C clock
  - 取值/补充：RCU_CTC: CTC clock
  - 取值/补充：RCU_DACHOLD: DACHOLD clock
  - 取值/补充：RCU_DAC: DAC clock
  - 取值/补充：RCU_ADCx (x = 0,1,2): ADC clock
  - 取值/补充：RCU_HPDF: HPDF clock
  - 取值/补充：RCU_SAIx (x = 0,1,2): SAI clock (not for GD32H75E)
  - 取值/补充：RCU_EDOUT: EDOUT clock
  - 取值/补充：RCU_TRIGSEL: TRIGSEL clock
  - 取值/补充：RCU_TLI: TLI clock (not for GD32H75E)
  - 取值/补充：RCU_WWDGT: WWDGT clock
  - 取值/补充：RCU_SYSCFG: SYSCFG clock
  - 取值/补充：RCU_CMP: CMP clock
  - 取值/补充：RCU_VREF: VREF clock
  - 取值/补充：RCU_LPDTS: LPDTS clock
  - 取值/补充：RCU_PMU: PMU clock
  - 取值/补充：RCU_RTC: RTC clock
  - 取值/补充：RCU_CANx (x = 0,1,2): can clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2108](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2108)；[gd32h73x_75x_rcu.c:232](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L232)。

### `rcu_periph_clock_sleep_enable`

```c
void rcu_periph_clock_sleep_enable(rcu_periph_sleep_enum periph);
```

**说明：** enable the peripherals clock when sleep mode (API_ID(0x0004U))
**参数：**
- `periph` \\[in\\]: RCU peripherals, refer to rcu_periph_sleep_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ENETx_SLP (x = 0,1): ENET clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxTX_SLP (x = 0,1): ENETTX clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxRX_SLP (x = 0,1): ENETRX clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxPTP_SLP (x = 0,1): ENETPTP clock (not for GD32H75E)
  - 取值/补充：RCU_USBHSx_SLP (x = 0,1): USBHS clock
  - 取值/补充：RCU_USBHSxULPI_SLP (x = 0,1): USBHSULPI clock
  - 取值/补充：RCU_SRAM0_SLP: SRAM0 clock
  - 取值/补充：RCU_SRAM1_SLP: SRAM1 clock
  - 取值/补充：RCU_DMAx_SLP (x = 0,1): DMA clock
  - 取值/补充：RCU_DMAMUX_SLP: DMAMUX clock
  - 取值/补充：RCU_DCI_SLP: DCI clock (not for GD32H75E)
  - 取值/补充：RCU_FAC_SLP: TRNG clock
  - 取值/补充：RCU_SDIOx_SLP (x = 0,1): SDIO clock (not for GD32H75E)
  - 取值/补充：RCU_CAU_SLP: CAU clock (not for GD32H75E)
  - 取值/补充：RCU_HAU_SLP: HAU clock (not for GD32H75E)
  - 取值/补充：RCU_TRNG_SLP: TRNG clock
  - 取值/补充：RCU_TMU_SLP: TMU clock
  - 取值/补充：RCU_RAMECCMUx_SLP (x = 0,1): RAMECCMU clock
  - 取值/补充：RCU_EXMC_SLP: EXMC clock
  - 取值/补充：RCU_IPA_SLP: IPA clock (not for GD32H75E)
  - 取值/补充：RCU_SDIOx_SLP (x = 0,1): SDIO clock (not for GD32H75E)
  - 取值/补充：RCU_MDMA_SLP: MDMMA clock
  - 取值/补充：RCU_OSPIM_SLP: OSPIM clock
  - 取值/补充：RCU_OSPIx_SLP (x = 0,1): OSPI0 clock
  - 取值/补充：RCU_RTDECx_SLP (x = 0,1): RTDEC0 clock (not for GD32H75E)
  - 取值/补充：RCU_AXISRAM_SLP: AXISRAM clock
  - 取值/补充：RCU_FMC_SLP: SRAM1 clock
  - 取值/补充：RCU_GPIOx_SLP (x = A,B,C,D,E,F,G,H,J,K): GPIO ports clock
  - 取值/补充：RCU_BKPSRAM_SLP: BKPSRAM clock
  - 取值/补充：RCU_CRC_SLP: CRC clock
  - 取值/补充：RCU_TIMERx_SLP (x = 0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): TIMER clock
  - 取值/补充：RCU_RSPDIF_SLP: RSPDIF clock (not for GD32H75E)
  - 取值/补充：RCU_SPIx_SLP (x = 0,1,2,3,4,5): SPI clock
  - 取值/补充：RCU_MDIO_SLP: MDIO clock (not for GD32H75E)
  - 取值/补充：RCU_USARTx_SLP (x = 0,1,2,5): USART clock
  - 取值/补充：RCU_UARTx_SLP (x = 3,4,6,7): UART clock
  - 取值/补充：RCU_I2Cx_SLP (x = 0,1,2,3): I2C clock
  - 取值/补充：RCU_CTC_SLP: CTC clock
  - 取值/补充：RCU_DACHOLD_SLP: DACHOLD clock
  - 取值/补充：RCU_DAC_SLP: DAC clock
  - 取值/补充：RCU_ADCx_SLP (x = 0,1,2): ADC clock
  - 取值/补充：RCU_HPDF_SLP: HPDF clock
  - 取值/补充：RCU_SAIx_SLP (x = 0,1,2): SAI clock (not for GD32H75E)
  - 取值/补充：RCU_EDOUT_SLP: EDOUT clock
  - 取值/补充：RCU_TRIGSEL_SLP: TRIGSEL clock
  - 取值/补充：RCU_TLI_SLP: TLI clock (not for GD32H75E)
  - 取值/补充：RCU_WWDGT_SLP: WWDGT clock
  - 取值/补充：RCU_SYSCFG_SLP: SYSCFG clock
  - 取值/补充：RCU_CMP_SLP: CMP clock
  - 取值/补充：RCU_VREF_SLP: VREF clock
  - 取值/补充：RCU_LPDTS_SLP: LPDTS clock
  - 取值/补充：RCU_PMU_SLP: PMU clock
  - 取值/补充：RCU_CANx_SLP (x = 0,1,2): can clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2110](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2110)；[gd32h73x_75x_rcu.c:297](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L297)。

### `rcu_periph_clock_sleep_disable`

```c
void rcu_periph_clock_sleep_disable(rcu_periph_sleep_enum periph);
```

**说明：** disable the peripherals clock when sleep mode (API_ID(0x0005U))
**参数：**
- `periph` \\[in\\]: RCU peripherals, refer to rcu_periph_sleep_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ENETx_SLP (x = 0,1): ENET clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxTX_SLP (x = 0,1): ENETTX clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxRX_SLP (x = 0,1): ENETRX clock (not for GD32H75E)
  - 取值/补充：RCU_ENETxPTP_SLP (x = 0,1): ENETPTP clock (not for GD32H75E)
  - 取值/补充：RCU_USBHSx_SLP (x = 0,1): USBHS clock
  - 取值/补充：RCU_USBHSxULPI_SLP (x = 0,1): USBHSULPI clock
  - 取值/补充：RCU_SRAM0_SLP: SRAM0 clock
  - 取值/补充：RCU_SRAM1_SLP: SRAM1 clock
  - 取值/补充：RCU_DMAx_SLP (x = 0,1): DMA clock
  - 取值/补充：RCU_DMAMUX_SLP: DMAMUX clock
  - 取值/补充：RCU_DCI_SLP: DCI clock (not for GD32H75E)
  - 取值/补充：RCU_FAC_SLP: TRNG clock
  - 取值/补充：RCU_SDIOx_SLP (x = 0,1): SDIO clock (not for GD32H75E)
  - 取值/补充：RCU_CAU_SLP: CAU clock (not for GD32H75E)
  - 取值/补充：RCU_HAU_SLP: HAU clock (not for GD32H75E)
  - 取值/补充：RCU_TRNG_SLP: TRNG clock
  - 取值/补充：RCU_TMU_SLP: TMU clock
  - 取值/补充：RCU_RAMECCMUx_SLP (x = 0,1): RAMECCMU clock
  - 取值/补充：RCU_EXMC_SLP: EXMC clock
  - 取值/补充：RCU_IPA_SLP: IPA clock (not for GD32H75E)
  - 取值/补充：RCU_SDIOx_SLP (x = 0,1): SDIO clock (not for GD32H75E)
  - 取值/补充：RCU_MDMA_SLP: MDMMA clock
  - 取值/补充：RCU_OSPIM_SLP: OSPIM clock
  - 取值/补充：RCU_OSPIx_SLP (x = 0,1): OSPI0 clock
  - 取值/补充：RCU_RTDECx_SLP (x = 0,1): RTDEC0 clock (not for GD32H75E)
  - 取值/补充：RCU_AXISRAM_SLP: AXISRAM clock
  - 取值/补充：RCU_FMC_SLP: SRAM1 clock
  - 取值/补充：RCU_GPIOx_SLP (x = A,B,C,D,E,F,G,H,J,K): GPIO ports clock
  - 取值/补充：RCU_BKPSRAM_SLP: BKPSRAM clock
  - 取值/补充：RCU_CRC_SLP: CRC clock
  - 取值/补充：RCU_TIMERx_SLP (x = 0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): TIMER clock
  - 取值/补充：RCU_RSPDIF_SLP: RSPDIF clock (not for GD32H75E)
  - 取值/补充：RCU_SPIx_SLP (x = 0,1,2,3,4,5): SPI clock
  - 取值/补充：RCU_MDIO_SLP: MDIO clock (not for GD32H75E)
  - 取值/补充：RCU_USARTx_SLP (x = 0,1,2,5): USART clock
  - 取值/补充：RCU_UARTx_SLP (x = 3,4,6,7): UART clock
  - 取值/补充：RCU_I2Cx_SLP (x = 0,1,2,3): I2C clock
  - 取值/补充：RCU_CTC_SLP: CTC clock
  - 取值/补充：RCU_DACHOLD_SLP: DACHOLD clock
  - 取值/补充：RCU_DAC_SLP: DAC clock
  - 取值/补充：RCU_ADCx_SLP (x = 0,1,2): ADC clock
  - 取值/补充：RCU_HPDF_SLP: HPDF clock
  - 取值/补充：RCU_SAIx_SLP (x = 0,1,2): SAI clock (not for GD32H75E)
  - 取值/补充：RCU_EDOUT_SLP: EDOUT clock
  - 取值/补充：RCU_TRIGSEL_SLP: TRIGSEL clock
  - 取值/补充：RCU_TLI_SLP: TLI clock (not for GD32H75E)
  - 取值/补充：RCU_WWDGT_SLP: WWDGT clock
  - 取值/补充：RCU_SYSCFG_SLP: SYSCFG clock
  - 取值/补充：RCU_CMP_SLP: CMP clock
  - 取值/补充：RCU_VREF_SLP: VREF clock
  - 取值/补充：RCU_LPDTS_SLP: LPDTS clock
  - 取值/补充：RCU_PMU_SLP: PMU clock
  - 取值/补充：RCU_CANx_SLP (x = 0,1,2): can clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2112](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2112)；[gd32h73x_75x_rcu.c:362](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L362)。

### `rcu_periph_reset_enable`

```c
void rcu_periph_reset_enable(rcu_periph_reset_enum periph_reset);
```

**说明：** reset the peripherals (API_ID(0x0006U))
**参数：**
- `periph_reset` \\[in\\]: RCU peripherals reset, refer to rcu_periph_reset_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ENETxRST (x = 0,1): reset ENET (not for GD32H75E)
  - 取值/补充：RCU_USBHSxRST (x = 0,1): reset USBHS
  - 取值/补充：RCU_DMAxRST (x = 0,1): reset DMA
  - 取值/补充：RCU_DMAMUXRST: reset DMAMUX
  - 取值/补充：RCU_DCIRST: reset DCI (not for GD32H75E)
  - 取值/补充：RCU_FACRST: reset FAC
  - 取值/补充：RCU_SDIOxRST (x = 0,1): reset SDIO (not for GD32H75E)
  - 取值/补充：RCU_CAURST: reset CAU (not for GD32H75E)
  - 取值/补充：RCU_HAURST: reset HAU (not for GD32H75E)
  - 取值/补充：RCU_TRNGRST: reset TRNG
  - 取值/补充：RCU_TMURST: reset TMU
  - 取值/补充：RCU_EXMCRST: reset EXMC
  - 取值/补充：RCU_IPARST: reset IPA (not for GD32H75E)
  - 取值/补充：RCU_MDMARST: reset MDMA
  - 取值/补充：RCU_OSPIMRST (x = 0,1): reset OSPIM
  - 取值/补充：RCU_OSPIxRST (x = 0,1): reset OSPI
  - 取值/补充：RCU_RTDECxRST (x = 0,1): reset RTDEC (not for GD32H75E)
  - 取值/补充：RCU_GPIOxRST (x = A,B,C,D,E,F,G,H,J,K): reset GPIO ports
  - 取值/补充：RCU_CRCRST: reset CRC
  - 取值/补充：RCU_HWSEMRST: reset HWSEM (not for GD32H75E)
  - 取值/补充：RCU_TIMERxRST (x = 0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): reset TIMER
  - 取值/补充：RCU_RSPDIFRST: reset RSPDIF (not for GD32H75E)
  - 取值/补充：RCU_SPIxRST (x = 0,1,2,3,4,5): reset SPI
  - 取值/补充：RCU_MDIORST: reset MDIO (not for GD32H75E)
  - 取值/补充：RCU_USARTxRST (x = 0,1,2,5): reset USART
  - 取值/补充：RCU_UARTxRST (x = 3,4,6,7): reset UART
  - 取值/补充：RCU_I2CxRST (x = 0,1,2,3): reset I2C
  - 取值/补充：RCU_CTCRST: reset CTC
  - 取值/补充：RCU_DACHOLDRST: reset DACHOLD
  - 取值/补充：RCU_DACRST: reset DAC
  - 取值/补充：RCU_ADCxRST (x = 0,1,2): reset ADC
  - 取值/补充：RCU_HPDFRST: reset HPDF
  - 取值/补充：RCU_SAIxRST (x = 0,1,2): reset SAI (not for GD32H75E)
  - 取值/补充：RCU_EDOUTRST: reset EDOUT
  - 取值/补充：RCU_TLIRST: reset TLI (not for GD32H75E)
  - 取值/补充：RCU_WWDGTRST: reset WWDGT
  - 取值/补充：RCU_SYSCFGRST: reset SYSCFG
  - 取值/补充：RCU_CMPRST: reset CMP
  - 取值/补充：RCU_VREFRST: reset VREF
  - 取值/补充：RCU_LPDTSRST: reset LPDTS
  - 取值/补充：RCU_PMURST: reset PMU
  - 取值/补充：RCU_CANxRST (x = 0,1,2): reset CAN
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2114](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2114)；[gd32h73x_75x_rcu.c:416](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L416)。

### `rcu_periph_reset_disable`

```c
void rcu_periph_reset_disable(rcu_periph_reset_enum periph_reset);
```

**说明：** disable reset the peripheral (API_ID(0x0007U))
**参数：**
- `periph_reset` \\[in\\]: RCU peripherals reset, refer to rcu_periph_reset_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ENETxRST (x = 0,1): reset ENET (not for GD32H75E)
  - 取值/补充：RCU_USBHSxRST (x = 0,1): reset USBHS
  - 取值/补充：RCU_DMAxRST (x = 0,1): reset DMA
  - 取值/补充：RCU_DMAMUXRST: reset DMAMUX
  - 取值/补充：RCU_DCIRST: reset DCI (not for GD32H75E)
  - 取值/补充：RCU_FACRST: reset FAC
  - 取值/补充：RCU_SDIOxRST (x = 0,1): reset SDIO (not for GD32H75E)
  - 取值/补充：RCU_CAURST: reset CAU (not for GD32H75E)
  - 取值/补充：RCU_HAURST: reset HAU (not for GD32H75E)
  - 取值/补充：RCU_TRNGRST: reset TRNG
  - 取值/补充：RCU_TMURST: reset TMU
  - 取值/补充：RCU_EXMCRST: reset EXMC
  - 取值/补充：RCU_IPARST: reset IPA (not for GD32H75E)
  - 取值/补充：RCU_MDMARST : reset MDMA
  - 取值/补充：RCU_OSPIMRST (x = 0,1): reset OSPIM
  - 取值/补充：RCU_OSPIxRST (x = 0,1): reset OSPI
  - 取值/补充：RCU_RTDECxRST (x = 0,1): reset RTDEC (not for GD32H75E)
  - 取值/补充：RCU_GPIOxRST (x = A,B,C,D,E,F,G,H,J,K): reset GPIO ports
  - 取值/补充：RCU_CRCRST: reset CRC
  - 取值/补充：RCU_HWSEMRST: reset HWSEM (not for GD32H75E)
  - 取值/补充：RCU_TIMERxRST (x = 0,1,2,3,4,5,6,7,14,15,16,22,23,30,31,40,41,42,43,44,50,51): reset TIMER (30,31 not for GD32H75E)
  - 取值/补充：RCU_RSPDIFRST: reset RSPDIF (not for GD32H75E)
  - 取值/补充：RCU_SPIxRST (x = 0,1,2,3,4,5): reset SPI
  - 取值/补充：RCU_MDIORST: reset MDIO (not for GD32H75E)
  - 取值/补充：RCU_USARTxRST (x = 0,1,2,5): reset USART
  - 取值/补充：RCU_UARTxRST (x = 3,4,6,7): reset UART
  - 取值/补充：RCU_I2CxRST (x = 0,1,2,3): reset I2C
  - 取值/补充：RCU_CTCRST: reset CTC
  - 取值/补充：RCU_DACHOLDRST: reset DACHOLD
  - 取值/补充：RCU_DACRST: reset DAC
  - 取值/补充：RCU_ADCxRST (x = 0,1,2): reset ADC
  - 取值/补充：RCU_HPDFRST: reset HPDF
  - 取值/补充：RCU_SAIxRST (x = 0,1,2): reset SAI (not for GD32H75E)
  - 取值/补充：RCU_EDOUTRST: reset EDOUT
  - 取值/补充：RCU_TLIRST: reset TLI (not for GD32H75E)
  - 取值/补充：RCU_WWDGTRST: reset WWDGT
  - 取值/补充：RCU_SYSCFGRST: reset SYSCFG
  - 取值/补充：RCU_CMPRST: reset CMP
  - 取值/补充：RCU_VREFRST: reset VREF
  - 取值/补充：RCU_LPDTSRST: reset LPDTS
  - 取值/补充：RCU_PMURST: reset PMU
  - 取值/补充：RCU_CANxRST (x = 0,1,2): reset CAN
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2116](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2116)；[gd32h73x_75x_rcu.c:470](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L470)。

### `rcu_bkp_reset_enable`

```c
void rcu_bkp_reset_enable(void);
```

**说明：** reset the BKP (API_ID(0x0008U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2118](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2118)；[gd32h73x_75x_rcu.c:481](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L481)。

### `rcu_bkp_reset_disable`

```c
void rcu_bkp_reset_disable(void);
```

**说明：** disable the BKP reset (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2120](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2120)；[gd32h73x_75x_rcu.c:492](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L492)。

### `rcu_system_clock_source_config`

```c
void rcu_system_clock_source_config(uint32_t ck_sys);
```

**说明：** configure the system clock source (API_ID(0x000AU))
**参数：**
- `ck_sys` \\[in\\]: system clock source select only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_CKSYSSRC_IRC64MDIV: select CK_IRC64MDIV as the CK_SYS source
  - 取值/补充：RCU_CKSYSSRC_HXTAL: select CK_HXTAL as the CK_SYS source
  - 取值/补充：RCU_CKSYSSRC_LPIRC4M: select CK_LPIRC4M as the CK_SYS source
  - 取值/补充：RCU_CKSYSSRC_PLL0P: select CK_PLL0P as the CK_SYS source
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2124](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2124)；[gd32h73x_75x_rcu.c:508](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L508)。

### `rcu_system_clock_source_get`

```c
uint32_t rcu_system_clock_source_get(void);
```

**说明：** get the system clock source (API_ID(0x000BU))
**返回值：**
- which clock is selected as CK_SYS source
**注记：**
- RCU_SCSS_IRC64MDIV: CK_IRC64MDIV is selected as the CK_SYS source
- RCU_SCSS_HXTAL: CK_HXTAL is selected as the CK_SYS source
- RCU_SCSS_LPIRC4M: CK_LPIRC4M is selected as the CK_SYS source
- RCU_SCSS_PLL0P: CK_PLL0P is selected as the CK_SYS source

定义位置：[gd32h73x_75x_rcu.h:2126](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2126)；[gd32h73x_75x_rcu.c:528](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L528)。

### `rcu_ahb_clock_config`

```c
void rcu_ahb_clock_config(uint32_t ck_ahb);
```

**说明：** configure the AHB clock prescaler selection (API_ID(0x000CU))
**参数：**
- `ck_ahb` \\[in\\]: AHB clock prescaler selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_AHB_CKSYS_DIVx: (x = 1, 2, 4, 8, 16, 64, 128, 256, 512): CK_AHB is CK_SYS/x
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2128](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2128)；[gd32h73x_75x_rcu.c:541](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L541)。

### `rcu_apb1_clock_config`

```c
void rcu_apb1_clock_config(uint32_t ck_apb1);
```

**说明：** configure the APB1 clock prescaler selection (API_ID(0x000DU))
**参数：**
- `ck_apb1` \\[in\\]: APB1 clock prescaler selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_APB1_CKAHB_DIV1: select CK_AHB as CK_APB1
  - 取值/补充：RCU_APB1_CKAHB_DIV2: select CK_AHB / 2 as CK_APB1
  - 取值/补充：RCU_APB1_CKAHB_DIV4: select CK_AHB / 4 as CK_APB1
  - 取值/补充：RCU_APB1_CKAHB_DIV8: select CK_AHB / 8 as CK_APB1
  - 取值/补充：RCU_APB1_CKAHB_DIV16: select CK_AHB / 16 as CK_APB1
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2130](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2130)；[gd32h73x_75x_rcu.c:563](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L563)。

### `rcu_apb2_clock_config`

```c
void rcu_apb2_clock_config(uint32_t ck_apb2);
```

**说明：** configure the APB2 clock prescaler selection (API_ID(0x000EU))
**参数：**
- `ck_apb2` \\[in\\]: APB2 clock prescaler selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_APB2_CKAHB_DIV1: select CK_AHB as CK_APB2
  - 取值/补充：RCU_APB2_CKAHB_DIV2: select CK_AHB / 2 as CK_APB2
  - 取值/补充：RCU_APB2_CKAHB_DIV4: select CK_AHB / 4 as CK_APB2
  - 取值/补充：RCU_APB2_CKAHB_DIV8: select CK_AHB / 8 as CK_APB2
  - 取值/补充：RCU_APB2_CKAHB_DIV16: select CK_AHB / 16 as CK_APB2
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2132](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2132)；[gd32h73x_75x_rcu.c:585](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L585)。

### `rcu_apb3_clock_config`

```c
void rcu_apb3_clock_config(uint32_t ck_apb3);
```

**说明：** configure the APB3 clock prescaler selection (API_ID(0x000FU))
**参数：**
- `ck_apb3` \\[in\\]: APB3 clock prescaler selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_APB3_CKAHB_DIV1: select CK_AHB as CK_APB3
  - 取值/补充：RCU_APB3_CKAHB_DIV2: select CK_AHB / 2 as CK_APB3
  - 取值/补充：RCU_APB3_CKAHB_DIV4: select CK_AHB / 4 as CK_APB3
  - 取值/补充：RCU_APB3_CKAHB_DIV8: select CK_AHB / 8 as CK_APB3
  - 取值/补充：RCU_APB3_CKAHB_DIV16: select CK_AHB/ 16 as CK_APB3
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2134](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2134)；[gd32h73x_75x_rcu.c:607](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L607)。

### `rcu_apb4_clock_config`

```c
void rcu_apb4_clock_config(uint32_t ck_apb4);
```

**说明：** configure the APB4 clock prescaler selection (API_ID(0x0010U))
**参数：**
- `ck_apb4` \\[in\\]: APB4 clock prescaler selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_APB4_CKAHB_DIV1: select CK_AHB as CK_APB4
  - 取值/补充：RCU_APB4_CKAHB_DIV2: select CK_AHB / 2 as CK_APB4
  - 取值/补充：RCU_APB4_CKAHB_DIV4: select CK_AHB / 4 as CK_APB4
  - 取值/补充：RCU_APB4_CKAHB_DIV8: select CK_AHB / 8 as CK_APB4
  - 取值/补充：RCU_APB4_CKAHB_DIV16: select CK_AHB / 16 as CK_APB4
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2136](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2136)；[gd32h73x_75x_rcu.c:629](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L629)。

### `rcu_ckout0_config`

```c
void rcu_ckout0_config(uint32_t ckout0_src, uint32_t ckout0_div);
```

**说明：** configure the CK_OUT0 clock source and divider (API_ID(0x0011U))
**参数：**
- `ckout0_src` \\[in\\]: CK_OUT0 clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_CKOUT0SRC_IRC64MDIV: IRC64M selected
  - 取值/补充：RCU_CKOUT0SRC_LXTAL: LXTAL selected
  - 取值/补充：RCU_CKOUT0SRC_HXTAL: HXTAL selected
  - 取值/补充：RCU_CKOUT0SRC_PLL0P: PLL0P selected
  - 取值/补充：RCU_CKOUT0SRC_IRC48M: IRC48M selected
  - 取值/补充：RCU_CKOUT0SRC_PER: PER selected
  - 取值/补充：RCU_CKOUT0SRC_USBHS060M: USBHS0 60M selected
  - 取值/补充：RCU_CKOUT0SRC_USBHS160M: USBHS1 60M selected
- `ckout0_div` \\[in\\]: CK_OUT0 divider
  - 取值/补充：RCU_CKOUT0_DIVx (x = 1,2,3,...15): CK_OUT0 is divided by x
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2138](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2138)；[gd32h73x_75x_rcu.c:656](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L656)。

### `rcu_ckout1_config`

```c
void rcu_ckout1_config(uint32_t ckout1_src, uint32_t ckout1_div);
```

**说明：** configure the CK_OUT1 clock source and divider (API_ID(0x0012U))
**参数：**
- `ckout1_src` \\[in\\]: CK_OUT1 clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_CKOUT1SRC_SYSTEMCLOCK: system clock selected
  - 取值/补充：RCU_CKOUT1SRC_PLL1R: PLL1R selected
  - 取值/补充：RCU_CKOUT1SRC_HXTAL: HXTAL selected
  - 取值/补充：RCU_CKOUT1SRC_PLL0P: PLL0P selected
  - 取值/补充：RCU_CKOUT1SRC_LPIRC4M: LPIRC4M selected
  - 取值/补充：RCU_CKOUT1SRC_IRC32K: IRC32K selected
  - 取值/补充：RCU_CKOUT1SRC_PLL2R: PLL2R selected
- `ckout1_div` \\[in\\]: CK_OUT1 divider
  - 取值/补充：RCU_CKOUT1_DIVx (x = 1,2,3,....15): CK_OUT1 is divided by x
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2140](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2140)；[gd32h73x_75x_rcu.c:682](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L682)。

### `rcu_pll_input_output_clock_range_config`

```c
void rcu_pll_input_output_clock_range_config(pll_idx_enum pll_idx, uint32_t ck_input, uint32_t ck_output);
```

**说明：** configure the pll input and output clock range (API_ID(0x0013U))
**参数：**
- `pll_idx` \\[in\\]: IDX_PLL, IDX_PLLx (x = 0,1,2)
- `ck_input` \\[in\\]: input clock range only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_PLLxRNG_1M_2M (x = 0,1,2): input clock frequency: 1-2MHz
  - 取值/补充：RCU_PLLxRNG_2M_4M (x = 0,1,2): input clock frequency: 2-4MHz
  - 取值/补充：RCU_PLLxRNG_4M_8M (x = 0,1,2): input clock frequency: 4-8MHz
  - 取值/补充：RCU_PLLxRNG_8M_16M: input clock frequency: 8-16MHz
- `ck_output` \\[in\\]: output clock range only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_PLLxVCO_192M_836M (x = 0,1,2): select wide VCO, range: 192-836MHz
  - 取值/补充：RCU_PLLxVCO_150M_420M (x = 0,1,2): select narrow VCO, range: 150-420MHz
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2143](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2143)；[gd32h73x_75x_rcu.c:708](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L708)。

### `rcu_pll_fractional_config`

```c
void rcu_pll_fractional_config(pll_idx_enum pll_idx, uint32_t pll_fracn);
```

**说明：** configure fractional part of the multiplication factor for PLL VCO (API_ID(0x0014U))
**参数：**
- `pll_idx` \\[in\\]: IDX_PLL, IDX_PLLx (x = 0,1,2)
- `pll_fracn` \\[in\\]: fractional part of the multiplication factor
  - 取值/补充：this parameter should be selected between 0 and 8191
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2145](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2145)；[gd32h73x_75x_rcu.c:739](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L739)。

### `rcu_pll_fractional_latch_enable`

```c
void rcu_pll_fractional_latch_enable(pll_idx_enum pll_idx);
```

**说明：** PLL fractional latch enable (API_ID(0x0015U))
**参数：**
- `pll_idx` \\[in\\]: IDX_PLL,IDX_PLLx (x = 0,1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2147](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2147)；[gd32h73x_75x_rcu.c:768](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L768)。

### `rcu_pll_fractional_latch_disable`

```c
void rcu_pll_fractional_latch_disable(pll_idx_enum pll_idx);
```

**说明：** PLL fractional latch disable (API_ID(0x0016U))
**参数：**
- `pll_idx` \\[in\\]: IDX_PLL, IDX_PLLx (x = 1,2)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2149](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2149)；[gd32h73x_75x_rcu.c:794](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L794)。

### `rcu_pll_source_config`

```c
void rcu_pll_source_config(uint32_t pll_src);
```

**说明：** configure PLL clock source (API_ID(0x0017U))
**参数：**
- `pll_src` \\[in\\]: PLL clock source selection
  - 取值/补充：RCU_PLLSRC_IRC64MDIV: select IRC64MDIV as PLL source clock
  - 取值/补充：RCU_PLLSRC_LPIRC4M: select LPIRC4M as PLL source clock
  - 取值/补充：RCU_PLLSRC_HXTAL: select HXTAL as PLL source clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2151](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2151)；[gd32h73x_75x_rcu.c:823](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L823)。

### `rcu_pll0_config`

```c
ErrStatus rcu_pll0_config(uint32_t pll0_psc, uint32_t pll0_n, uint32_t pll0_p, uint32_t pll0_q, uint32_t pll0_r);
```

**说明：** configure the main PLL0 clock (API_ID(0x0018U))
**参数：**
- `pll0_psc` \\[in\\]: the PLL0 VCO source clock prescaler
  - 取值/补充：this parameter should be selected between 1 and 63. When pll0_psc=0, the PLL0 VCO source clock prescaler close.
- `pll0_n` \\[in\\]: the PLL0 VCO clock multi factor
  - 取值/补充：this parameter should be selected between 9 and 512
- `pll0_p` \\[in\\]: the PLL0P output frequency division factor from PLL0 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
- `pll0_q` \\[in\\]: the PLL0 Q output frequency division factor from PLL0 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
- `pll0_r` \\[in\\]: the PLL0 R output frequency division factor from PLL0 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_rcu.h:2153](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2153)；[gd32h73x_75x_rcu.c:845](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L845)。

### `rcu_pll1_config`

```c
ErrStatus rcu_pll1_config(uint32_t pll1_psc, uint32_t pll1_n, uint32_t pll1_p, uint32_t pll1_q, uint32_t pll1_r);
```

**说明：** configure the PLL1 clock (API_ID(0x0019U))
**参数：**
- `pll1_psc` \\[in\\]: the PLL1 VCO source clock prescaler
  - 取值/补充：this parameter should be selected between 1 and 63. When pll1_psc = 0,the PLL1 VCO source clock prescaler close.
- `pll1_n` \\[in\\]: the PLL1 VCO clock multi factor
  - 取值/补充：this parameter should be selected between 9 and 512
- `pll1_p` \\[in\\]: the PLL1 P output frequency division factor from PLL1 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
- `pll1_q` \\[in\\]: the PLL1 Q output frequency division factor from PLL1 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
- `pll1_r` \\[in\\]: the PLL1 R output frequency division factor from PLL1 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_rcu.h:2155](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2155)；[gd32h73x_75x_rcu.c:882](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L882)。

### `rcu_pll2_config`

```c
ErrStatus rcu_pll2_config(uint32_t pll2_psc, uint32_t pll2_n, uint32_t pll2_p, uint32_t pll2_q, uint32_t pll2_r);
```

**说明：** configure the PLL2 clock (API_ID(0x001AU))
**参数：**
- `pll2_psc` \\[in\\]: the PLL2 VCO source clock prescaler
  - 取值/补充：this parameter should be selected between 0 and 63. When pll2_psc = 0,the PLL2 VCO source clock prescaler close
- `pll2_n` \\[in\\]: the PLL2 VCO clock multi factor
  - 取值/补充：this parameter should be selected between 9 and 512
- `pll2_p` \\[in\\]: the PLL2 P output frequency division factor from PLL2 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
- `pll2_q` \\[in\\]: the PLL2 Q output frequency division factor from PLL2 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
- `pll2_r` \\[in\\]: the PLL2 R output frequency division factor from PLL2 VCO clock
  - 取值/补充：this parameter should be selected between 1 and 128
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_rcu.h:2157](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2157)；[gd32h73x_75x_rcu.c:919](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L919)。

### `rcu_pll_clock_output_enable`

```c
void rcu_pll_clock_output_enable(uint32_t pllxy);
```

**说明：** enable the pllp pllq pllr divider output (API_ID(0x001BU))
**参数：**
- `pllxy` \\[in\\]: the output pll enable
  - 取值/补充：RCU_PLL0P: PLL0P divider output enable
  - 取值/补充：RCU_PLL0Q: PLL0Q divider output enable
  - 取值/补充：RCU_PLL0R: PLL0R divider output enable
  - 取值/补充：RCU_PLL1P: PLL1P divider output enable
  - 取值/补充：RCU_PLL1Q: PLL1Q divider output enable
  - 取值/补充：RCU_PLL1R: PLL1R divider output enable
  - 取值/补充：RCU_PLL2P: PLL2P divider output enable
  - 取值/补充：RCU_PLL2Q: PLL2Q divider output enable
  - 取值/补充：RCU_PLL2R: PLL2R divider output enable
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2159](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2159)；[gd32h73x_75x_rcu.c:954](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L954)。

### `rcu_pll_clock_output_disable`

```c
void rcu_pll_clock_output_disable(uint32_t pllxy);
```

**说明：** disable the pllp pllq pllr divider output (API_ID(0x001CU))
**参数：**
- `pllxy` \\[in\\]: the output pll disable
  - 取值/补充：RCU_PLL0P: PLL0P divider output disable
  - 取值/补充：RCU_PLL0Q: PLL0Q divider output disable
  - 取值/补充：RCU_PLL0R: PLL0R divider output disable
  - 取值/补充：RCU_PLL1P: PLL1P divider output disable
  - 取值/补充：RCU_PLL1Q: PLL1Q divider output disable
  - 取值/补充：RCU_PLL1R: PLL1R divider output disable
  - 取值/补充：RCU_PLL2P: PLL2P divider output disable
  - 取值/补充：RCU_PLL2Q: PLL2Q divider output disable
  - 取值/补充：RCU_PLL2R: PLL2R divider output disable
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2161](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2161)；[gd32h73x_75x_rcu.c:975](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L975)。

### `rcu_pllusb0_config`

```c
void rcu_pllusb0_config(uint32_t pllusb_presel, uint32_t pllusb_predv, uint32_t pllusb_mf, uint32_t usbhsdv);
```

**说明：** configure the PLLUSBHS0 clock (API_ID(0x001DU))
**参数：**
- `pllusb_presel` \\[in\\]: PLLUSBHSPRE clock selection
  - 取值/补充：this parameter should be selected RCU_PLLUSBHSPRE_HXTAL or RCU_PLLUSBHSPRE_IRC48M
- `pllusb_predv` \\[in\\]: the divider factor from PLLUSBHS clock
  - 取值/补充：this parameter should be selected between RCU_PLLUSBHSPRE_DIVx (x = 1...15)
- `pllusb_mf` \\[in\\]: PLLUSBHS0 clock multiplication factor
  - 取值/补充：this parameter should be selected RCU_PLLUSBHS_MULx (x = 16,17...127)
- `usbhsdv` \\[in\\]: the divider factor from USBHSDV clock
  - 取值/补充：this parameter should be selected RCU_USBHS_DIVx (x = 2,4...16)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2163](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2163)；[gd32h73x_75x_rcu.c:995](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L995)。

### `rcu_pllusb1_config`

```c
void rcu_pllusb1_config(uint32_t pllusb_presel, uint32_t pllusb_predv, uint32_t pllusb_mf, uint32_t usbhsdv);
```

**说明：** configure the PLLUSBHS1 clock (API_ID(0x001EU))
**参数：**
- `pllusb_presel` \\[in\\]: PLLUSBHSPRE clock selection
  - 取值/补充：this parameter should be selected RCU_PLLUSBHSPRE_HXTAL or RCU_PLLUSBHSPRE_IRC48M
- `pllusb_predv` \\[in\\]: the divider factor from PLLUSBHS clock
  - 取值/补充：this parameter should be selected between RCU_PLLUSBHSPRE_DIVx (x = 1...15)
- `pllusb_mf` \\[in\\]: PLLUSBHS1 clock multiplication factor
  - 取值/补充：this parameter should be selected RCU_PLLUSBHS_MULx (x = 16,17..127)
- `usbhsdv` \\[in\\]: the divider factor from USBHSDV clock
  - 取值/补充：this parameter should be selected RCU_USBHS_DIVx (x = 2,4...16)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2165](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2165)；[gd32h73x_75x_rcu.c:1019](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1019)。

### `rcu_rtc_clock_config`

```c
void rcu_rtc_clock_config(uint32_t rtc_clock_source);
```

**说明：** configure the RTC clock source selection (API_ID(0x001FU))
**参数：**
- `rtc_clock_source` \\[in\\]: RTC clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_RTCSRC_NONE: no clock selected
  - 取值/补充：RCU_RTCSRC_LXTAL: CK_LXTAL selected as RTC source clock
  - 取值/补充：RCU_RTCSRC_IRC32K: CK_IRC32K selected as RTC source clock
  - 取值/补充：RCU_RTCSRC_HXTAL_DIV_RTCDIV: CK_HXTAL / RTCDIV selected as RTC source clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2167](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2167)；[gd32h73x_75x_rcu.c:1040](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1040)。

### `rcu_rtc_div_config`

```c
void rcu_rtc_div_config(uint32_t rtc_div);
```

**说明：** configure the frequency division of RTC clock when HXTAL was selected as its clock source (API_ID(0x0020U))
**参数：**
- `rtc_div` \\[in\\]: RTC clock frequency division only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_RTC_HXTAL_NONE: no clock for RTC
  - 取值/补充：RCU_RTC_HXTAL_DIVx: RTCDIV clock select CK_HXTAL / x (x = 2,3...63)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2169](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2169)；[gd32h73x_75x_rcu.c:1059](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1059)。

### `rcu_ck48m_clock_config`

```c
void rcu_ck48m_clock_config(uint32_t ck48m_clock_source);
```

**说明：** configure the CK48M clock source selection (need to check the target clock whether to ready before enabling or
  switching dynamically) (API_ID(0x0021U))
**参数：**
- `ck48m_clock_source` \\[in\\]: CK48M clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_CK48MSRC_PLL48M: CK_PLL48M selected as CK48M source clock
  - 取值/补充：RCU_CK48MSRC_IRC48M: CK_IRC48M selected as CK48M source clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2171)；[gd32h73x_75x_rcu.c:1078](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1078)。

### `rcu_pll48m_clock_config`

```c
void rcu_pll48m_clock_config(uint32_t pll48m_clock_source);
```

**说明：** configure the PLL48M clock source selection (need to check the target clock whether to ready before enabling or
  switching dynamically) (API_ID(0x0022U))
**参数：**
- `pll48m_clock_source` \\[in\\]: PLL48M clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_PLL48MSRC_PLL0Q: CK_PLL0Q selected as PLL48M source clock
  - 取值/补充：RCU_PLL48MSRC_PLL2P: CK_PLL2P selected as PLL48M source clock
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2173)；[gd32h73x_75x_rcu.c:1097](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1097)。

### `rcu_irc64mdiv_clock_config`

```c
void rcu_irc64mdiv_clock_config(uint32_t ck_irc64mdiv);
```

**说明：** configure the IRC64M clock divider selection (API_ID(0x0023U))
**参数：**
- `ck_irc64mdiv` \\[in\\]: IRC64M clock divider selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_IRC64M_DIV1: CK_IRC64M / 1
  - 取值/补充：RCU_IRC64M_DIV2: CK_IRC64M / 2
  - 取值/补充：RCU_IRC64M_DIV4: CK_IRC64M / 4
  - 取值/补充：RCU_IRC64M_DIV8: CK_IRC64M / 8
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2175)；[gd32h73x_75x_rcu.c:1118](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1118)。

### `rcu_irc64mdiv_freq_get`

```c
uint32_t rcu_irc64mdiv_freq_get(void);
```

**说明：** get the irc64mdiv clock (API_ID(0x0024U))
**返回值：**
- clock frequency of irc64mdiv: 64000000, 32000000, 16000000, 8000000

定义位置：[gd32h73x_75x_rcu.h:2177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2177)；[gd32h73x_75x_rcu.c:1133](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1133)。

### `rcu_timer_clock_prescaler_config`

```c
void rcu_timer_clock_prescaler_config(uint32_t timer_clock_prescaler);
```

**说明：** configure the TIMER clock prescaler selection (API_ID(0x0025U))
**参数：**
- `timer_clock_prescaler` \\[in\\]: TIMER clock selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_TIMER_PSC_MUL2: if APB1PSC / APB2PSC in RCU_CFG0 register is 0b0xx (CK_APBx = CK_AHB) or 0b100 (CK_APBx =
    CK_AHB / 2), the TIMER clock is equal to CK_AHB (CK_TIMERx = CK_AHB). or else, the TIMER clock is twice the
    corresponding APB clock (TIMER in APB1 domain: CK_TIMERx = 2 x CK_APB1; TIMER in APB2 domain: CK_TIMERx = 2 x
    CK_APB2)
  - 取值/补充：RCU_TIMER_PSC_MUL4: if APB1PSC / APB2PSC in RCU_CFG0 register is 0b0xx(CK_APBx = CK_AHB), 0b100 (CK_APBx =
    CK_AHB / 2), or 0b101 (CK_APBx = CK_AHB / 4), the TIMER clock is equal to CK_AHB (CK_TIMERx = CK_AHB). or else, the
    TIMER clock is four timers the corresponding APB clock (TIMER in APB1 domain: CK_TIMERx = 4 x CK_APB1; TIMER in APB2
    domain: CK_TIMERx = 4 x CK_APB2)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2179](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2179)；[gd32h73x_75x_rcu.c:1167](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1167)。

### `rcu_spi_clock_config`

```c
void rcu_spi_clock_config(spi_idx_enum spi_idx, uint32_t ck_spi);
```

**说明：** configure the SPI / I2S clock source selection (need to check the target clock whether to ready before enabling
  or switching dynamically) (API_ID(0x0026U))
**参数：**
- `spi_idx` \\[in\\]: IDX_SPIx (x = 0,1,2,3,4,5)
- `ck_spi` \\[in\\]: SPI0 / SPI1 / SPI2 clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_SPISRC_PLL0Q: CK_SPI select PLL0Q
  - 取值/补充：RCU_SPISRC_PLL1P: CK_SPI select PLL1P
  - 取值/补充：RCU_SPISRC_PLL2P: CK_SPI select PLL2P
  - 取值/补充：RCU_SPISRC_I2S_CKIN: CK_SPI select I2SCKIN
  - 取值/补充：RCU_SPISRC_PER: CK_SPI select PER
- `ck_spi` \\[in\\]: SPI3 / SPI4 / SPI5 clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_SPISRC_APB2: CK_SPI select CKAPB2
  - 取值/补充：RCU_SPISRC_PLL1Q: CK_SPI select PLL1Q
  - 取值/补充：RCU_SPISRC_PLL2Q: CK_SPI select PLL2Q
  - 取值/补充：RCU_SPISRC_IRC64MDIV: CK_SPI select IRC64MDIV
  - 取值/补充：RCU_SPISRC_LPIRC4M: CK_SPI select LPIRC4M
  - 取值/补充：RCU_SPISRC_HXTAL: CK_SPI select HXTAL
  - 取值/补充：RCU_SPI5SRC_I2S_CKIN: CK_SPI select I2SCKIN (only for SPI5)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2181](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2181)；[gd32h73x_75x_rcu.c:1199](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1199)。

### `rcu_sdio_clock_config`

```c
void rcu_sdio_clock_config(sdio_idx_enum sdio_idx, uint32_t ck_sdio);
```

**说明：** configure the SDIO clock source selection (need to check the target clock whether to ready before enabling or
  switching dynamically) (API_ID(0x0027U))
**参数：**
- `sdio_idx` \\[in\\]: IDX_SDIOx (x = 0,1)
- `ck_sdio` \\[in\\]: SDIO clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_SDIO0SRC_PLL0Q: CK_SDIO0 select PLL0Q (only for SDIO0)
  - 取值/补充：RCU_SDIO0SRC_PLL1R: CK_SDIO0 select PLL1R (only for SDIO0)
  - 取值/补充：RCU_SDIO1SRC_PLL0Q: CK_SDIO1 select PLL0Q (only for SDIO1)
  - 取值/补充：RCU_SDIO1SRC_PLL1R: CK_SDIO1 select PLL1R (only for SDIO1)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2184](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2184)；[gd32h73x_75x_rcu.c:1250](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1250)。

### `rcu_deepsleep_wakeup_sys_clock_config`

```c
void rcu_deepsleep_wakeup_sys_clock_config(uint32_t ck_dspwussel);
```

**说明：** configure the Deep-sleep wakeup system clock source selection (API_ID(0x0028U))
**参数：**
- `ck_dspwussel` \\[in\\]: Deep-sleep wakeup system clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_DSPWUSSEL_IRC64MDIV: ck_dspwussel select IRC64MDIV
  - 取值/补充：RCU_DSPWUSSEL_LPIRC4M: ck_dspwussel select LPIRC4M
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2187](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2187)；[gd32h73x_75x_rcu.c:1278](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1278)。

### `rcu_tli_clock_div_config`

```c
void rcu_tli_clock_div_config(uint32_t pll2_r_div);
```

**说明：** configure the PLL2R divider used as input of TLI (API_ID(0x0029U))
**参数：**
- `pll2_r_div` \\[in\\]: PLL2R divider used as input of TLI only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_PLL2R_DIVx (x = 2,4,8,16): PLL2R divided x used as input of TLI
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2190](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2190)；[gd32h73x_75x_rcu.c:1294](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1294)。

### `rcu_usart_clock_config`

```c
void rcu_usart_clock_config(usart_idx_enum usart_idx, uint32_t ck_usart);
```

**说明：** configure the USARTx (x = 0,1,2,5) clock source selection (need to check the target clock whether to ready
  before enabling or switching dynamically) (API_ID(0x002AU))
**参数：**
- `usart_idx` \\[in\\]: IDX_USARTx (x = 0,1,2,5)
- `ck_usart` \\[in\\]: USART clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_USARTSRC_APB: CK_USART select CK_APB1(USART1 / USART2) or CK_APB2(USART0 / USART5)
  - 取值/补充：RCU_USARTSRC_AHB: CK_USART select CK_AHB
  - 取值/补充：RCU_USARTSRC_LXTAL: CK_USART select CK_LXTAL
  - 取值/补充：RCU_USARTSRC_IRC64MDIV: CK_USART select CK_IRC64MDIV
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2193](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2193)；[gd32h73x_75x_rcu.c:1317](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1317)。

### `rcu_i2c_clock_config`

```c
void rcu_i2c_clock_config(i2c_idx_enum i2c_idx, uint32_t ck_i2c);
```

**说明：** configure the I2Cx (x = 0,1,2,3) clock source selection (need to check the target clock whether to ready before
  enabling or switching dynamically) (API_ID(0x002BU))
**参数：**
- `i2c_idx` \\[in\\]: IDX_I2Cx (x = 0,1,2,3)
- `ck_i2c` \\[in\\]: I2C clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_I2CSRC_APB1: CK_I2C select CK_APB1
  - 取值/补充：RCU_I2CSRC_PLL2R: CK_I2C select CK_PLL2R
  - 取值/补充：RCU_I2CSRC_IRC64MDIV: CK_I2C select CK_IRC64MDIV
  - 取值/补充：RCU_I2CSRC_LPIRC4M: CK_I2C select CK_LPIRC4M
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2195](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2195)；[gd32h73x_75x_rcu.c:1357](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1357)。

### `rcu_can_clock_config`

```c
void rcu_can_clock_config(can_idx_enum can_idx, uint32_t ck_can);
```

**说明：** configure the CANx (x = 0,1,2) clock source selection (need to check the target clock whether to ready before
  enabling or switching dynamically) (API_ID(0x002CU))
**参数：**
- `can_idx` \\[in\\]: IDX_CANx (x = 0,1,2)
- `ck_can` \\[in\\]: CAN clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_CANSRC_HXTAL: CK_CAN select CK_HXTAL
  - 取值/补充：RCU_CANSRC_APB2: CK_CAN select CK_APB2
  - 取值/补充：RCU_CANSRC_APB2_DIV2: CK_CAN select CK_APB2 / 2
  - 取值/补充：RCU_CANSRC_IRC64MDIV: CK_CAN select CK_IRC64MDIV
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2197](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2197)；[gd32h73x_75x_rcu.c:1397](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1397)。

### `rcu_adc_clock_config`

```c
void rcu_adc_clock_config(adc_idx_enum adc_idx, uint32_t ck_adc);
```

**说明：** configure the ADCx (x = 0,1,2) clock source selection (API_ID(0x002DU))
**参数：**
- `adc_idx` \\[in\\]: IDX_ADCx (x = 0,1,2)
- `ck_adc` \\[in\\]: ADC clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_ADCSRC_PLL1P: CK_ADC select CK_PLL1P
  - 取值/补充：RCU_ADCSRC_PLL2R: CK_ADC select CK_PLL2R
  - 取值/补充：RCU_ADCSRC_PER: CK_ADC select CK_PER
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2199](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2199)；[gd32h73x_75x_rcu.c:1431](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1431)。

### `rcu_sai_clock_config`

```c
void rcu_sai_clock_config(sai_idx_enum sai_idx, uint32_t ck_sai);
```

**说明：** configure the SAIx (x = 0,1) clock source selection (need to check the target clock whether to ready before
  enabling or switching dynamically) (API_ID(0x002EU))
**参数：**
- `sai_idx` \\[in\\]: IDX_SAIx (x = 0,1)
- `ck_sai` \\[in\\]: SAI clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_SAISRC_PLL0Q: CK_SAI select CK_PLL0Q
  - 取值/补充：RCU_SAISRC_PLL1P: CK_SAI select CK_PLL2R
  - 取值/补充：RCU_SAISRC_PLL2P: CK_SAI select CK_PLL2P
  - 取值/补充：RCU_SAISRC_I2S_CKIN: CK_SAI select CK_PLL2R
  - 取值/补充：RCU_SAISRC_PER: CK_SAI select CK_PER
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2202](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2202)；[gd32h73x_75x_rcu.c:1464](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1464)。

### `rcu_sai2_block_clock_config`

```c
void rcu_sai2_block_clock_config(sai2b_idx_enum sai2b_idx, uint32_t ck_sai2b);
```

**说明：** configure the SAI2Bx (x = 0,1) clock source selection (need to check the target clock whether to ready before
  enabling or switching dynamically) (API_ID(0x002FU))
**参数：**
- `sai2b_idx` \\[in\\]: IDX_SAI2Bx (x = 0,1)
- `ck_sai2b` \\[in\\]: SAI clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_SAI2BSRC_PLL0Q: CK_SAI2B select CK_PLL0Q
  - 取值/补充：RCU_SAI2BSRC_PLL1P: CK_SAI2B select CK_PLL2R
  - 取值/补充：RCU_SAI2BSRC_PLL2P: CK_SAI2B select CK_PLL2P
  - 取值/补充：RCU_SAI2BSRC_I2S_CKIN: CK_SAI2B select I2S_CKIN
  - 取值/补充：RCU_SAI2BSRC_PER: CK_SAI2B select CK_PER
  - 取值/补充：RCU_SAI2BSRC_RSPDIF_SYMB: CK_SAI2B select CK_RSPDIF_SYMB
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2204](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2204)；[gd32h73x_75x_rcu.c:1496](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1496)。

### `rcu_rspdif_clock_config`

```c
void rcu_rspdif_clock_config(uint32_t ck_rspdif);
```

**说明：** configure the RSPDIF clock source selection (need to check the target clock whether to ready before enabling or
  switching dynamically) (API_ID(0x0030U))
**参数：**
- `ck_rspdif` \\[in\\]: RSPDIF clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_RSPDIFSRC_PLL0Q: CK_RSPDIF select CK_PLL0Q
  - 取值/补充：RCU_RSPDIFSRC_PLL1R: CK_RSPDIF select CK_PLL1R
  - 取值/补充：RCU_RSPDIFSRC_PLL2R: CK_RSPDIF select CK_PLL2R
  - 取值/补充：RCU_RSPDIFSRC_IRC64MDIV: CK_RSPDIF select CK_IRC64MDIV
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2206](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2206)；[gd32h73x_75x_rcu.c:1525](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1525)。

### `rcu_exmc_clock_config`

```c
void rcu_exmc_clock_config(uint32_t ck_exmc);
```

**说明：** configure the EXMC clock source selection (need to check the target clock whether to ready before enabling or
  switching dynamically) (API_ID(0x0031U))
**参数：**
- `ck_exmc` \\[in\\]: EXMC clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_EXMCSRC_AHB: CK_EXMC select CK_AHB
  - 取值/补充：RCU_EXMCSRC_PLL0Q: CK_EXMC select CK_PLL0Q
  - 取值/补充：RCU_EXMCSRC_PLL1R: CK_EXMC select CK_PLL1R
  - 取值/补充：RCU_EXMCSRC_PER: CK_EXMC select CK_PER
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2209](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2209)；[gd32h73x_75x_rcu.c:1544](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1544)。

### `rcu_hpdf_audio_clock_config`

```c
void rcu_hpdf_audio_clock_config(uint32_t ck_hpdfa);
```

**说明：** configure the HPDF audio clock source selection (need to check the target clock whether to ready before enabling
  or switching dynamically) (API_ID(0x0032U))
**参数：**
- `ck_hpdfa` \\[in\\]: HPDF audio clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HPDFASRC_PLL0Q: CK_HPDFAUDIO select CK_PLL0Q
  - 取值/补充：RCU_HPDFASRC_PLL1P: CK_HPDFAUDIO select CK_PLL1P
  - 取值/补充：RCU_HPDFASRC_PLL2P: CK_HPDFAUDIO select CK_PLL2P
  - 取值/补充：RCU_HPDFASRC_I2S_CKIN: CK_HPDFAUDIO select I2S_CKIN
  - 取值/补充：RCU_HPDFASRC_PER: CK_HPDFAUDIO select CK_PER
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2212](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2212)；[gd32h73x_75x_rcu.c:1564](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1564)。

### `rcu_hpdf_clock_config`

```c
void rcu_hpdf_clock_config(uint32_t ck_hpdf);
```

**说明：** configure the HPDF clock source selection (need to check the target clock whether to ready before enabling or
  switching dynamically) (API_ID(0x0033U))
**参数：**
- `ck_hpdf` \\[in\\]: HPDF clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HPDFSRC_APB2: CK_HPDF select CK_APB2
  - 取值/补充：RCU_HPDFSRC_AHB: CK_HPDF select CK_AHB
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2215](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2215)；[gd32h73x_75x_rcu.c:1581](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1581)。

### `rcu_per_clock_config`

```c
void rcu_per_clock_config(uint32_t ck_per);
```

**说明：** configure the PER clock source selection  (API_ID(0x0034U))
**参数：**
- `ck_per` \\[in\\]: PER clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_PERSRC_IRC64MDIV: CK_PER select CK_IRC64MDIV
  - 取值/补充：RCU_PERSRC_LPIRC4M: CK_PER select CK_LPIRC4M
  - 取值/补充：RCU_PERSRC_HXTAL: CK_PER select CK_HXTAL
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2217)；[gd32h73x_75x_rcu.c:1598](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1598)。

### `rcu_usbhs_pll1qpsc_config`

```c
void rcu_usbhs_pll1qpsc_config(usbhs_idx_enum usbhs_idx, uint32_t ck_usbhspsc);
```

**说明：** configure the PLL1Q prescaler (API_ID(0x0035U))
**参数：**
- `usbhs_idx` \\[in\\]: IDX_USBHSx (x = 0,1)
- `ck_usbhspsc` \\[in\\]: USBHS clock prescaler from CK_PLL1Q only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_USBHSPSC_DIV1: CK_PLL1Q / 1
  - 取值/补充：RCU_USBHSPSC_DIV2: CK_PLL1Q / 2
  - 取值/补充：RCU_USBHSPSC_DIV3: CK_PLL1Q / 3
  - 取值/补充：RCU_USBHSPSC_DIV4: CK_PLL1Q / 4
  - 取值/补充：RCU_USBHSPSC_DIV5: CK_PLL1Q / 5
  - 取值/补充：RCU_USBHSPSC_DIV6: CK_PLL1Q / 6
  - 取值/补充：RCU_USBHSPSC_DIV7: CK_PLL1Q / 7
  - 取值/补充：RCU_USBHSPSC_DIV8: CK_PLL1Q / 8
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2219](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2219)；[gd32h73x_75x_rcu.c:1621](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1621)。

### `rcu_usb48m_clock_config`

```c
void rcu_usb48m_clock_config(usbhs_idx_enum usbhs_idx, uint32_t ck_usb48m);
```

**说明：** configure the USBHS48MSEL clock source selection (API_ID(0x0036U))
**参数：**
- `usbhs_idx` \\[in\\]: IDX_USBHSx (x = 0,1)
- `ck_usb48m` \\[in\\]: USBHS48MSEL clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_USB48MSRC_PLL0R: CK_USB48M select CK_PLL0R
  - 取值/补充：RCU_USB48MSRC_PLLUSBHS: CK_USB48M select CK_PLLUSBHSx / USBHxSDV
  - 取值/补充：RCU_USB48MSRC_PLL1Q: CK_USB48M select CK_PLL1Q / USBHSxPSC
  - 取值/补充：RCU_USB48MSRC_IRC48M: CK_USB48M select CK_IRC48M
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2221](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2221)；[gd32h73x_75x_rcu.c:1651](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1651)。

### `rcu_usbhs_clock_config`

```c
void rcu_usbhs_clock_config(usbhs_idx_enum usbhs_idx, uint32_t ck_usbhs);
```

**说明：** configure the USBHSSEL clock source selection (API_ID(0x0037U))
**参数：**
- `usbhs_idx` \\[in\\]: IDX_USBHSx (x = 0,1)
- `ck_usbhs` \\[in\\]: USBHSSEL clock source selection only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_USBHSSEL_48M: CK_USBHS select 48M
  - 取值/补充：RCU_USBHSSEL_60M: CK_USBHS select 60M
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2223](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2223)；[gd32h73x_75x_rcu.c:1679](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1679)。

### `rcu_usbhs_clock_selection_enable`

```c
void rcu_usbhs_clock_selection_enable(usbhs_idx_enum usbhs_idx);
```

**说明：** enable the USBHS clock source selection (API_ID(0x0038U))
**参数：**
- `usbhs_idx` \\[in\\]: IDX_USBHSx (x = 0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2225](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2225)；[gd32h73x_75x_rcu.c:1703](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1703)。

### `rcu_usbhs_clock_selection_disable`

```c
void rcu_usbhs_clock_selection_disable(usbhs_idx_enum usbhs_idx);
```

**说明：** disable the USBHS clock source selection (API_ID(0x0039U))
**参数：**
- `usbhs_idx` \\[in\\]: IDX_USBxHS (x = 0,1)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2227](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2227)；[gd32h73x_75x_rcu.c:1725](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1725)。

### `rcu_lxtal_drive_capability_config`

```c
void rcu_lxtal_drive_capability_config(uint32_t lxtal_dricap);
```

**说明：** configure the LXTAL drive capability (API_ID(0x003AU))
**参数：**
- `lxtal_dricap` \\[in\\]: drive capability of LXTAL only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_LXTAL_LOWDRI: lower driving capability
  - 取值/补充：RCU_LXTAL_MED_LOWDRI: middle driving capability
  - 取值/补充：RCU_LXTAL_MED_HIGHDRI: higher driving capability
  - 取值/补充：RCU_LXTAL_HIGHDRI: stronger driving capability
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2231](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2231)；[gd32h73x_75x_rcu.c:1752](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1752)。

### `rcu_osci_stab_wait`

```c
ErrStatus rcu_osci_stab_wait(rcu_osci_type_enum osci);
```

**说明：** wait for oscillator stabilization flags is SET or oscillator startup is timeout (API_ID(0x003BU))
**参数：**
- `osci` \\[in\\]: oscillator types, refer to rcu_osci_type_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HXTAL: HXTAL
  - 取值/补充：RCU_LXTAL: LXTAL
  - 取值/补充：RCU_IRC64M: IRC64M
  - 取值/补充：RCU_IRC48M: IRC48M
  - 取值/补充：RCU_IRC32K: IRC32K
  - 取值/补充：RCU_LPIRC4M: LPIRC4M
  - 取值/补充：RCU_PLL0_CK: PLL0
  - 取值/补充：RCU_PLL1_CK: PLL1
  - 取值/补充：RCU_PLL2_CK: PLL2
  - 取值/补充：RCU_PLLUSBHS0_CK: PLLUSBHS0
  - 取值/补充：RCU_PLLUSBHS1_CK: PLLUSBHS1
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_rcu.h:2233](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2233)；[gd32h73x_75x_rcu.c:1781](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1781)。

### `rcu_osci_on`

```c
void rcu_osci_on(rcu_osci_type_enum osci);
```

**说明：** turn on the oscillator (API_ID(0x003CU))
**参数：**
- `osci` \\[in\\]: oscillator types, refer to rcu_osci_type_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HXTAL: HXTAL
  - 取值/补充：RCU_LXTAL: LXTAL
  - 取值/补充：RCU_IRC64M: IRC64M
  - 取值/补充：RCU_IRC48M: IRC48M
  - 取值/补充：RCU_IRC32K: IRC32K
  - 取值/补充：RCU_LPIRC4M: LPIRC4M
  - 取值/补充：RCU_PLL0_CK: PLL0
  - 取值/补充：RCU_PLL1_CK: PLL1
  - 取值/补充：RCU_PLL2_CK: PLL2
  - 取值/补充：RCU_PLLUSBHS0_CK: PLLUSBHS0
  - 取值/补充：RCU_PLLUSBHS1_CK: PLLUSBHS1
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2235](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2235)；[gd32h73x_75x_rcu.c:1946](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1946)。

### `rcu_osci_off`

```c
void rcu_osci_off(rcu_osci_type_enum osci);
```

**说明：** turn off the oscillator (API_ID(0x003DU))
**参数：**
- `osci` \\[in\\]: oscillator types, refer to rcu_osci_type_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HXTAL: HXTAL
  - 取值/补充：RCU_LXTAL: LXTAL
  - 取值/补充：RCU_IRC64M: IRC64M
  - 取值/补充：RCU_IRC48M: IRC48M
  - 取值/补充：RCU_IRC32K: IRC32K
  - 取值/补充：RCU_LPIRC4M: LPIRC4M
  - 取值/补充：RCU_PLL0_CK: PLL
  - 取值/补充：RCU_PLL1_CK: PLL1
  - 取值/补充：RCU_PLL2_CK: PLL2
  - 取值/补充：RCU_PLLUSBHS0_CK: PLLUSBHS0
  - 取值/补充：RCU_PLLUSBHS1_CK: PLLUSBHS1
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2237](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2237)；[gd32h73x_75x_rcu.c:1969](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1969)。

### `rcu_osci_bypass_mode_enable`

```c
void rcu_osci_bypass_mode_enable(rcu_osci_type_enum osci);
```

**说明：** enable the oscillator bypass mode, HXTALEN or LXTALEN must be reset before it (API_ID(0x003EU))
**参数：**
- `osci` \\[in\\]: oscillator types, refer to rcu_osci_type_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HXTAL: high speed crystal oscillator (HXTAL)
  - 取值/补充：RCU_LXTAL: low speed crystal oscillator (LXTAL)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2239](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2239)；[gd32h73x_75x_rcu.c:1983](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L1983)。

### `rcu_osci_bypass_mode_disable`

```c
void rcu_osci_bypass_mode_disable(rcu_osci_type_enum osci);
```

**说明：** disable the oscillator bypass mode, HXTALEN or LXTALEN must be reset before it (API_ID(0x003FU))
**参数：**
- `osci` \\[in\\]: oscillator types, refer to rcu_osci_type_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_HXTAL: high speed crystal oscillator (HXTAL)
  - 取值/补充：RCU_LXTAL: low speed crystal oscillator (LXTAL)
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2241](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2241)；[gd32h73x_75x_rcu.c:2014](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2014)。

### `rcu_irc64m_adjust_value_set`

```c
void rcu_irc64m_adjust_value_set(uint32_t irc64m_adjval);
```

**说明：** set the IRC64M adjust value (API_ID(0x0040U))
**参数：**
- `irc64m_adjvalrcu_clock_freq_get` \\[in\\]: IRC64M adjust value, must be between 0 and 0x7F
  - 取值/补充：0x00 - 0x7F
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2243](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2243)；[gd32h73x_75x_rcu.c:2043](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2043)。

### `rcu_lpirc4m_adjust_value_set`

```c
void rcu_lpirc4m_adjust_value_set(uint32_t lpirc4m_adjval);
```

**说明：** set the LPIRC4M adjust value (API_ID(0x0041U))
**参数：**
- `lpirc4M_adjval` \\[in\\]: LPIRC4M adjust value, must be between 0 and 0x3F
  - 取值/补充：0x00 - 0x3F
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2245](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2245)；[gd32h73x_75x_rcu.c:2060](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2060)。

### `rcu_hxtal_clock_monitor_enable`

```c
void rcu_hxtal_clock_monitor_enable(void);
```

**说明：** enable the HXTAL clock monitor (API_ID(0x0042U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2249](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2249)；[gd32h73x_75x_rcu.c:2076](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2076)。

### `rcu_hxtal_clock_monitor_disable`

```c
void rcu_hxtal_clock_monitor_disable(void);
```

**说明：** disable the HXTAL clock monitor (API_ID(0x0043U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2251](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2251)；[gd32h73x_75x_rcu.c:2087](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2087)。

### `rcu_lxtal_clock_monitor_enable`

```c
void rcu_lxtal_clock_monitor_enable(void);
```

**说明：** enable the LXTAL clock monitor (API_ID(0x0044U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2253](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2253)；[gd32h73x_75x_rcu.c:2098](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2098)。

### `rcu_lxtal_clock_monitor_disable`

```c
void rcu_lxtal_clock_monitor_disable(void);
```

**说明：** disable the LXTAL clock monitor (API_ID(0x0045U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2255](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2255)；[gd32h73x_75x_rcu.c:2109](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2109)。

### `rcu_clock_freq_get`

```c
uint32_t rcu_clock_freq_get(rcu_clock_freq_enum clock);
```

**说明：** get the system clock, bus and peripheral clock frequency (API_ID(0x0047U))
**参数：**
- `clock` \\[in\\]: the clock frequency which to get only one parameter can be selected which is shown as below:
  - 取值/补充：CK_SYS: system clock frequency
  - 取值/补充：CK_AHB: AHB clock frequency
  - 取值/补充：CK_APB1: APB1 clock frequency
  - 取值/补充：CK_APB2: APB2 clock frequency
  - 取值/补充：CK_APB3: APB3 clock frequency
  - 取值/补充：CK_APB4: APB4 clock frequency
  - 取值/补充：CK_PLL0P: PLL0P clock frequency
  - 取值/补充：CK_PLL0Q: PLL0Q clock frequency
  - 取值/补充：CK_PLL0R: PLL0R clock frequency
  - 取值/补充：CK_PLL1P: PLL1P clock frequency
  - 取值/补充：CK_PLL1Q: PLL1Q clock frequency
  - 取值/补充：CK_PLL1R: PLL1R clock frequency
  - 取值/补充：CK_PLL2P: PLL1P clock frequency
  - 取值/补充：CK_PLL2Q: PLL1Q clock frequency
  - 取值/补充：CK_PLL2R: PLL1R clock frequency
  - 取值/补充：CK_PER: PER clock frequency
  - 取值/补充：CK_USART0: USART0 clock frequency
  - 取值/补充：CK_USART1: USART1 clock frequency
  - 取值/补充：CK_USART2: USART2 clock frequency
  - 取值/补充：CK_USART5: USART5 clock frequency
  - 取值/补充：CK_IRC64MDIV: IRC64MDIV clock frequency
  - 取值/补充：CK_HXTAL: HXTAL clock frequency
  - 取值/补充：CK_LPIRC4M: LPIRC4M clock frequency
**返回值：**
- uint32_t: clock frequency of system, AHB, APB1, APB2, APB3, APB4, PLL, PER, USART, IRC64MDIV, HXTAL, LPIRC4M

定义位置：[gd32h73x_75x_rcu.h:2259](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2259)；[gd32h73x_75x_rcu.c:2171](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2171)。

### `rcu_flag_get`

```c
FlagStatus rcu_flag_get(rcu_flag_enum flag);
```

**说明：** get the clock stabilization and periphral reset flags (API_ID(0x0048U))
**参数：**
- `flag` \\[in\\]: the clock stabilization and periphral reset flags, refer to rcu_flag_enum only one parameter can be
  selected which is shown as below:
  - 取值/补充：RCU_FLAG_IRC64MSTB: IRC64M stabilization flag
  - 取值/补充：RCU_FLAG_HXTALSTB: HXTAL stabilization flag
  - 取值/补充：RCU_FLAG_PLL0STB: PLL0 stabilization flag
  - 取值/补充：RCU_FLAG_PLL1STB: PLL1 stabilization flag
  - 取值/补充：RCU_FLAG_PLL2STB: PLL2 stabilization flag
  - 取值/补充：RCU_FLAG_LXTALSTB: LXTAL stabilization flag
  - 取值/补充：RCU_FLAG_IRC32KSTB: IRC32K stabilization flag
  - 取值/补充：RCU_FLAG_IRC48MSTB: IRC48M stabilization flag
  - 取值/补充：RCU_FLAG_LPIRC4MSTB: LPIRC4M stabilization flag
  - 取值/补充：RCU_FLAG_PLLUSBHS0STB: PLLUSBHS0 stabilization flag
  - 取值/补充：RCU_FLAG_PLLUSBHS1STB: PLLUSBHS1 stabilization flag
  - 取值/补充：RCU_FLAG_LCKMD: LXTAL clock failure detection flags
  - 取值/补充：RCU_FLAG_BORRST: BOR reset flags
  - 取值/补充：RCU_FLAG_EPRST: external PIN reset flag
  - 取值/补充：RCU_FLAG_PORRST: Power reset flag
  - 取值/补充：RCU_FLAG_SWRST: software reset flag
  - 取值/补充：RCU_FLAG_FWDGTRST: free watchdog timer reset flag
  - 取值/补充：RCU_FLAG_WWDGTRST: window watchdog timer reset flag
  - 取值/补充：RCU_FLAG_LPRST: low-power reset flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rcu.h:2263](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2263)；[gd32h73x_75x_rcu.c:2663](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2663)。

### `rcu_all_reset_flag_clear`

```c
void rcu_all_reset_flag_clear(void);
```

**说明：** clear all the reset flag (API_ID(0x0049U))
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2265](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2265)；[gd32h73x_75x_rcu.c:2681](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2681)。

### `rcu_interrupt_enable`

```c
void rcu_interrupt_enable(rcu_int_enum interrupt);
```

**说明：** enable the stabilization interrupt (API_ID(0x004AU))
**参数：**
- `interrupt` \\[in\\]: clock stabilization interrupt, refer to rcu_int_enum Only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_INT_IRC32KSTB: IRC32K stabilization interrupt enable
  - 取值/补充：RCU_INT_LXTALSTB: LXTAL stabilization interrupt enable
  - 取值/补充：RCU_INT_IRC64MSTB: IRC64M stabilization interrupt enable
  - 取值/补充：RCU_INT_HXTALSTB: HXTAL stabilization interrupt enable
  - 取值/补充：RCU_INT_PLL0STB: PLL0 stabilization interrupt enable
  - 取值/补充：RCU_INT_PLL1STB: PLL1 stabilization interrupt enable
  - 取值/补充：RCU_INT_PLL2STB: PLL2 stabilization interrupt enable
  - 取值/补充：RCU_INT_IRC48MSTB: IRC48M stabilization interrupt enable
  - 取值/补充：RCU_INT_LPIRC4MSTB: LPIRC4M stabilization interrupt enable
  - 取值/补充：RCU_INT_PLLUSBHS0STB: PLLUSBHS0 stabilization interrupt enable
  - 取值/补充：RCU_INT_PLLUSBHS1STB: PLLUSBHS1 stabilization interrupt enable
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2267](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2267)；[gd32h73x_75x_rcu.c:2704](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2704)。

### `rcu_interrupt_disable`

```c
void rcu_interrupt_disable(rcu_int_enum interrupt);
```

**说明：** disable the stabilization interrupt (API_ID(0x004BU))
**参数：**
- `interrupt` \\[in\\]: clock stabilization interrupt, refer to rcu_int_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_INT_IRC32KSTB: IRC32K stabilization interrupt disable
  - 取值/补充：RCU_INT_LXTALSTB: LXTAL stabilization interrupt disable
  - 取值/补充：RCU_INT_IRC64MSTB: IRC64M stabilization interrupt disable
  - 取值/补充：RCU_INT_HXTALSTB: HXTAL stabilization interrupt disable
  - 取值/补充：RCU_INT_PLL0STB: PLL0 stabilization interrupt disable
  - 取值/补充：RCU_INT_PLL1STB: PLL1 stabilization interrupt disable
  - 取值/补充：RCU_INT_PLL2STB: PLL2 stabilization interrupt disable
  - 取值/补充：RCU_INT_IRC48MSTB: IRC48M stabilization interrupt disable
  - 取值/补充：RCU_INT_LPIRC4MSTB: LPIRC4M stabilization interrupt disable
  - 取值/补充：RCU_INT_PLLUSBHS0STB: PLLUSBHS0 stabilization interrupt disable
  - 取值/补充：RCU_INT_PLLUSBHS1STB: PLLUSBHS1 stabilization interrupt disable
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2269](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2269)；[gd32h73x_75x_rcu.c:2728](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2728)。

### `rcu_interrupt_flag_get`

```c
FlagStatus rcu_interrupt_flag_get(rcu_int_flag_enum int_flag);
```

**说明：** get the clock stabilization interrupt and ckm flags (API_ID(0x004CU))
**参数：**
- `int_flag` \\[in\\]: interrupt and ckm flags, refer to rcu_int_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：RCU_INT_FLAG_IRC32KSTB: IRC32K stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_LXTALSTB: LXTAL stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_IRC64MSTB: IRC64M stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_HXTALSTB: HXTAL stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_PLL0STB: PLL0 stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_PLL1STB: PLL1 stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_PLL2STB: PLL2 stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_CKM: HXTAL clock stuck interrupt flag
  - 取值/补充：RCU_INT_FLAG_LCKM: LXTAL clock stuck interrupt flag
  - 取值/补充：RCU_INT_FLAG_LPIRC4MSTB: LPIRC4M stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_IRC48MSTB: IRC48M stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_PLLUSBHS0STB: PLLUSBHS0 stabilization interrupt flag
  - 取值/补充：RCU_INT_FLAG_PLLUSBHS1STB: PLLUSBHS1 stabilization interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_rcu.h:2271](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2271)；[gd32h73x_75x_rcu.c:2753](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2753)。

### `rcu_interrupt_flag_clear`

```c
void rcu_interrupt_flag_clear(rcu_int_flag_clear_enum int_flag);
```

**说明：** clear the interrupt flags (API_ID(0x004DU))
**参数：**
- `int_flag` \\[in\\]: clock stabilization and stuck interrupt flags clear, refer to rcu_int_flag_clear_enum only one
  parameter can be selected which is shown as below:
  - 取值/补充：RCU_INT_FLAG_IRC32KSTB_CLR: IRC32K stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_LXTALSTB_CLR: LXTAL stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_IRC64MSTB_CLR: IRC64M stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_HXTALSTB_CLR: HXTAL stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_PLL0STB_CLR: PLL0 stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_PLL1STB_CLR: PLL1 stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_PLL2STB_CLR: PLL2 stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_CKM_CLR: clock stuck interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_LCKM_CLR: LXTAL clock stuck interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_LPIRC4MSTB_CLR: LPIRC4M stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_IRC48MSTB_CLR: IRC48M stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_PLLUSBHS0STB_CLR: PLLUSBHS0 stabilization interrupt flag clear
  - 取值/补充：RCU_INT_FLAG_PLLUSBHS1STB_CLR: PLLUSBHS1 stabilization interrupt flag clear
**返回值：**
- none

定义位置：[gd32h73x_75x_rcu.h:2273](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2273)；[gd32h73x_75x_rcu.c:2785](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_rcu.c#L2785)。

## 宏、寄存器与常量

共 1097 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `RCU` | `RCU_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L41) |
| `RCU_CTL` | `REG32(RCU + 0x00000000U)` | control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L44) |
| `RCU_PLL0` | `REG32(RCU + 0x00000004U)` | PLL0 register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L45) |
| `RCU_CFG0` | `REG32(RCU + 0x00000008U)` | clock configuration register 0 | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L46) |
| `RCU_INT` | `REG32(RCU + 0x0000000CU)` | clock interrupt register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L47) |
| `RCU_AHB1RST` | `REG32(RCU + 0x00000010U)` | AHB1 reset register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L48) |
| `RCU_AHB2RST` | `REG32(RCU + 0x00000014U)` | AHB2 reset register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L49) |
| `RCU_AHB3RST` | `REG32(RCU + 0x00000018U)` | AHB3 reset register | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L50) |
| `RCU_AHB4RST` | `REG32(RCU + 0x0000001CU)` | AHB4 reset register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L51) |
| `RCU_APB1RST` | `REG32(RCU + 0x00000020U)` | APB1 reset register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L52) |
| `RCU_APB2RST` | `REG32(RCU + 0x00000024U)` | APB2 reset register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L53) |
| `RCU_APB3RST` | `REG32(RCU + 0x00000028U)` | APB3 reset register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L54) |
| `RCU_APB4RST` | `REG32(RCU + 0x0000002CU)` | APB4 reset register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L55) |
| `RCU_AHB1EN` | `REG32(RCU + 0x00000030U)` | AHB1 enable register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L56) |
| `RCU_AHB2EN` | `REG32(RCU + 0x00000034U)` | AHB2 enable register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L57) |
| `RCU_AHB3EN` | `REG32(RCU + 0x00000038U)` | AHB3 enable register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L58) |
| `RCU_AHB4EN` | `REG32(RCU + 0x0000003CU)` | AHB4 enable register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L59) |
| `RCU_APB1EN` | `REG32(RCU + 0x00000040U)` | APB1 enable register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L60) |
| `RCU_APB2EN` | `REG32(RCU + 0x00000044U)` | APB2 enable register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L61) |
| `RCU_APB3EN` | `REG32(RCU + 0x00000048U)` | APB3 enable register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L62) |
| `RCU_APB4EN` | `REG32(RCU + 0x0000004CU)` | APB4 enable register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L63) |
| `RCU_AHB1SPEN` | `REG32(RCU + 0x00000050U)` | AHB1 sleep mode enable register | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L64) |
| `RCU_AHB2SPEN` | `REG32(RCU + 0x00000054U)` | AHB2 sleep mode enable register | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L65) |
| `RCU_AHB3SPEN` | `REG32(RCU + 0x00000058U)` | AHB3 sleep mode enable register | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L66) |
| `RCU_AHB4SPEN` | `REG32(RCU + 0x0000005CU)` | AHB4 sleep mode enable register | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L67) |
| `RCU_APB1SPEN` | `REG32(RCU + 0x00000060U)` | APB1 sleep mode enable register | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L68) |
| `RCU_APB2SPEN` | `REG32(RCU + 0x00000064U)` | APB2 sleep mode enable register | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L69) |
| `RCU_APB3SPEN` | `REG32(RCU + 0x00000068U)` | APB3 sleep mode enable register | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L70) |
| `RCU_APB4SPEN` | `REG32(RCU + 0x0000006CU)` | APB4 sleep mode enable register | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L71) |
| `RCU_BDCTL` | `REG32(RCU + 0x00000070U)` | backup domain control register | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L72) |
| `RCU_RSTSCK` | `REG32(RCU + 0x00000074U)` | reset source / clock register | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L73) |
| `RCU_PLLADDCTL` | `REG32(RCU + 0x00000080U)` | PLL clock additional control register | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L74) |
| `RCU_PLL1` | `REG32(RCU + 0x00000084U)` | PLL1 register | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L75) |
| `RCU_PLL2` | `REG32(RCU + 0x00000088U)` | PLL2 register | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L76) |
| `RCU_CFG1` | `REG32(RCU + 0x0000008CU)` | clock configuration register 1 | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L77) |
| `RCU_CFG2` | `REG32(RCU + 0x00000090U)` | clock configuration register 2 | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L78) |
| `RCU_CFG3` | `REG32(RCU + 0x00000094U)` | clock configuration register 3 | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L79) |
| `RCU_PLLALL` | `REG32(RCU + 0x00000098U)` | PLL configuration register | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L80) |
| `RCU_PLL0FRA` | `REG32(RCU + 0x0000009CU)` | PLL0 fraction configuration register | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L81) |
| `RCU_PLL1FRA` | `REG32(RCU + 0x000000A0U)` | PLL1 fraction configuration register | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L82) |
| `RCU_PLL2FRA` | `REG32(RCU + 0x000000A4U)` | PLL2 fraction configuration register | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L83) |
| `RCU_ADDCTL0` | `REG32(RCU + 0x000000C0U)` | additional clock control register 0 | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L84) |
| `RCU_ADDCTL1` | `REG32(RCU + 0x000000C4U)` | additional clock control register 1 | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L85) |
| `RCU_ADDINT` | `REG32(RCU + 0x000000CCU)` | additional clock interrupt register | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L86) |
| `RCU_CFG4` | `REG32(RCU + 0x000000D0U)` | clock configuration register 4 | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L87) |
| `RCU_USBCLKCTL` | `REG32(RCU + 0x000000D4U)` | USB clock control register | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L88) |
| `RCU_PLLUSBCFG` | `REG32(RCU + 0x000000D8U)` | PLLUSB configuration register | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L89) |
| `RCU_ADDAPB2RST` | `REG32(RCU + 0x000000E0U)` | APB2 additional reset register | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L90) |
| `RCU_ADDAPB2EN` | `REG32(RCU + 0x000000E4U)` | APB2 additional enable register | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L91) |
| `RCU_ADDAPB2SPEN` | `REG32(RCU + 0x000000E8U)` | APB2 additional sleep mode enable register | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L92) |
| `RCU_CFG5` | `REG32(RCU + 0x000000F0U)` | clock configuration register 5 | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L93) |
| `RCU_CTL_IRC64MADJ` | `BITS(0,6)` | high speed internal oscillator clock trim adjust value | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L97) |
| `RCU_CTL_IRC64MCALIB` | `BITS(7,15)` | high speed internal oscillator calibration value register | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L98) |
| `RCU_CTL_HXTALEN` | `BIT(16)` | external high speed oscillator enable | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L99) |
| `RCU_CTL_HXTALSTB` | `BIT(17)` | external crystal oscillator clock stabilization flag | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L100) |
| `RCU_CTL_HXTALBPS` | `BIT(18)` | external crystal oscillator clock bypass mode enable | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L101) |
| `RCU_CTL_CKMEN` | `BIT(19)` | HXTAL clock monitor enable | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L102) |
| `RCU_CTL_PLL0EN` | `BIT(24)` | PLL0 enable | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L103) |
| `RCU_CTL_PLL0STB` | `BIT(25)` | PLL0 clock stabilization flag | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L104) |
| `RCU_CTL_PLL1EN` | `BIT(26)` | PLL1 enable | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L105) |
| `RCU_CTL_PLL1STB` | `BIT(27)` | PLL1 clock stabilization flag | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L106) |
| `RCU_CTL_PLL2EN` | `BIT(28)` | PLL2 enable | \[107\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L107) |
| `RCU_CTL_PLL2STB` | `BIT(29)` | PLL2 clock stabilization flag | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L108) |
| `RCU_CTL_IRC64MEN` | `BIT(30)` | IRC64M high speed oscillator enable | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L109) |
| `RCU_CTL_IRC64MSTB` | `BIT(31)` | IRC64M high speed internal oscillator stabilization flag | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L110) |
| `RCU_PLL0_PLL0PSC` | `BITS(0,5)` | The PLL0 VCO source clock prescaler | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L113) |
| `RCU_PLL0_PLL0N` | `BITS(6,14)` | The PLL0 VCO clock multi factor | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L114) |
| `RCU_PLL0_PLL0P` | `BITS(16,22)` | The PLL0P output frequency division factor from PLL0 VCO clock | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L115) |
| `RCU_PLL0_PLL0R` | `BITS(24,30)` | the PLL0R output frequency division factor from PLL0 VCO clock | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L116) |
| `RCU_PLL0_PLLSTBSRC` | `BIT(31)` | PLLs stabilization signal sources | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L117) |
| `RCU_CFG0_SCS` | `BITS(0,1)` | system clock switch | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L120) |
| `RCU_CFG0_SCSS` | `BITS(2,3)` | system clock switch status | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L121) |
| `RCU_CFG0_AHBPSC` | `BITS(4,7)` | AHB prescaler selection | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L122) |
| `RCU_CFG0_APB1PSC` | `BITS(10,12)` | APB1 prescaler selection | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L123) |
| `RCU_CFG0_APB2PSC` | `BITS(13,15)` | APB2 prescaler selection | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L124) |
| `RCU_CFG0_RTCDIV` | `BITS(16,21)` | RTC clock divider factor | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L125) |
| `RCU_CFG0_APB4PSC` | `BITS(24,26)` | APB4 prescaler selection | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L126) |
| `RCU_CFG0_APB3PSC` | `BITS(27,29)` | APB3 prescaler selection | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L127) |
| `RCU_CFG0_I2C0SEL` | `BITS(30,31)` | I2C0 clock source selection | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L128) |
| `RCU_INT_IRC32KSTBIF` | `BIT(0)` | IRC32K stabilization interrupt flag | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L131) |
| `RCU_INT_LXTALSTBIF` | `BIT(1)` | LXTAL stabilization interrupt flag | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L132) |
| `RCU_INT_IRC64MSTBIF` | `BIT(2)` | IRC64M stabilization interrupt flag | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L133) |
| `RCU_INT_HXTALSTBIF` | `BIT(3)` | HXTAL stabilization interrupt flag | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L134) |
| `RCU_INT_PLL0STBIF` | `BIT(4)` | PLL0 stabilization interrupt flag | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L135) |
| `RCU_INT_PLL1STBIF` | `BIT(5)` | PLL1 stabilization interrupt flag | \[136\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L136) |
| `RCU_INT_PLL2STBIF` | `BIT(6)` | PLL2 stabilization interrupt flag | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L137) |
| `RCU_INT_CKMIF` | `BIT(7)` | HXTAL clock stuck interrupt flag | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L138) |
| `RCU_INT_IRC32KSTBIE` | `BIT(8)` | IRC32K stabilization interrupt enable | \[139\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L139) |
| `RCU_INT_LXTALSTBIE` | `BIT(9)` | LXTAL stabilization interrupt enable | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L140) |
| `RCU_INT_IRC64MSTBIE` | `BIT(10)` | IRC64M stabilization interrupt enable | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L141) |
| `RCU_INT_HXTALSTBIE` | `BIT(11)` | HXTAL stabilization interrupt enable | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L142) |
| `RCU_INT_PLL0STBIE` | `BIT(12)` | PLL0 stabilization interrupt enable | \[143\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L143) |
| `RCU_INT_PLL1STBIE` | `BIT(13)` | PLL1 stabilization interrupt enable | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L144) |
| `RCU_INT_PLL2STBIE` | `BIT(14)` | PLL2 stabilization interrupt enable | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L145) |
| `RCU_INT_IRC32KSTBIC` | `BIT(16)` | IRC32K stabilization interrupt clear | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L146) |
| `RCU_INT_LXTALSTBIC` | `BIT(17)` | LXTAL stabilization interrupt clear | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L147) |
| `RCU_INT_IRC64MSTBIC` | `BIT(18)` | IRC64M stabilization interrupt clear | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L148) |
| `RCU_INT_HXTALSTBIC` | `BIT(19)` | HXTAL stabilization interrupt clear | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L149) |
| `RCU_INT_PLL0STBIC` | `BIT(20)` | PLL0 stabilization interrupt clear | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L150) |
| `RCU_INT_PLL1STBIC` | `BIT(21)` | PLL1 stabilization interrupt clear | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L151) |
| `RCU_INT_PLL2STBIC` | `BIT(22)` | PLL2 stabilization interrupt clear | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L152) |
| `RCU_INT_CKMIC` | `BIT(23)` | HXTAL clock stuck interrupt clear | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L153) |
| `RCU_INT_LPIRC4MSTBIF` | `BIT(24)` | LPIRC4M stabilization interrupt flag | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L154) |
| `RCU_INT_LPIRC4MSTBIE` | `BIT(25)` | LPIRC4M stabilization interrupt enable | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L155) |
| `RCU_INT_LPIRC4MSTBIC` | `BIT(26)` | LPIRC4M stabilization interrupt clear | \[156\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L156) |
| `RCU_INT_LCKMIF` | `BIT(27)` | LXTAL clock stuck interrupt flag | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L157) |
| `RCU_INT_LCKMIC` | `BIT(28)` | LXTAL clock stuck interrupt clear | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L158) |
| `RCU_AHB1RST_ENET1RST` | `BIT(0)` | ENET1 reset | \[162\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L162) |
| `RCU_AHB1RST_USBHS0RST` | `BIT(14)` | USBHS0 reset | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L164) |
| `RCU_AHB1RST_DMA0RST` | `BIT(21)` | DMA0 reset | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L165) |
| `RCU_AHB1RST_DMA1RST` | `BIT(22)` | DMA1 reset | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L166) |
| `RCU_AHB1RST_DMAMUXRST` | `BIT(23)` | DMAMUX reset | \[167\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L167) |
| `RCU_AHB1RST_ENET0RST` | `BIT(25)` | ENET0 reset | \[169\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L169) |
| `RCU_AHB1RST_USBHS1RST` | `BIT(29)` | USBHS1 reset | \[171\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L171) |
| `RCU_AHB2RST_DCIRST` | `BIT(0)` | DCI reset | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L175) |
| `RCU_AHB2RST_FACRST` | `BIT(1)` | FAC reset | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L177) |
| `RCU_AHB2RST_SDIO1RST` | `BIT(2)` | SDIO1 reset | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L179) |
| `RCU_AHB2RST_CAURST` | `BIT(3)` | CAU reset | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L180) |
| `RCU_AHB2RST_HAURST` | `BIT(4)` | HAU reset | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L181) |
| `RCU_AHB2RST_TRNGRST` | `BIT(6)` | TRNG reset | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L183) |
| `RCU_AHB2RST_TMURST` | `BIT(7)` | TMU reset | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L184) |
| `RCU_AHB3RST_EXMCRST` | `BIT(0)` | EXMC reset | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L187) |
| `RCU_AHB3RST_IPARST` | `BIT(1)` | IPA reset | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L189) |
| `RCU_AHB3RST_SDIO0RST` | `BIT(2)` | SDIO0 reset | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L190) |
| `RCU_AHB3RST_MDMARST` | `BIT(3)` | MDMA reset | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L192) |
| `RCU_AHB3RST_OSPIMRST` | `BIT(4)` | OSPIM reset | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L193) |
| `RCU_AHB3RST_OSPI0RST` | `BIT(5)` | OSPI0 reset | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L194) |
| `RCU_AHB3RST_OSPI1RST` | `BIT(6)` | OSPI1 reset | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L195) |
| `RCU_AHB3RST_RTDEC0RST` | `BIT(8)` | RTDEC0 reset | \[197\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L197) |
| `RCU_AHB3RST_RTDEC1RST` | `BIT(9)` | RTDEC1 reset | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L198) |
| `RCU_AHB4RST_PARST` | `BIT(0)` | GPIO port A reset | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L202) |
| `RCU_AHB4RST_PBRST` | `BIT(1)` | GPIO port B reset | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L203) |
| `RCU_AHB4RST_PCRST` | `BIT(2)` | GPIO port C reset | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L204) |
| `RCU_AHB4RST_PDRST` | `BIT(3)` | GPIO port D reset | \[205\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L205) |
| `RCU_AHB4RST_PERST` | `BIT(4)` | GPIO port E reset | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L206) |
| `RCU_AHB4RST_PFRST` | `BIT(5)` | GPIO port F reset | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L207) |
| `RCU_AHB4RST_PGRST` | `BIT(6)` | GPIO port G reset | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L208) |
| `RCU_AHB4RST_PHRST` | `BIT(7)` | GPIO port H reset | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L209) |
| `RCU_AHB4RST_PJRST` | `BIT(8)` | GPIO port J reset | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L210) |
| `RCU_AHB4RST_PKRST` | `BIT(9)` | GPIO port K reset | \[211\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L211) |
| `RCU_AHB4RST_CRCRST` | `BIT(14)` | CRC reset | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L212) |
| `RCU_AHB4RST_HWSEMRST` | `BIT(15)` | HWSEM reset | \[214\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L214) |
| `RCU_APB1RST_TIMER1RST` | `BIT(0)` | TIMER1 reset | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L218) |
| `RCU_APB1RST_TIMER2RST` | `BIT(1)` | TIMER2 reset | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L219) |
| `RCU_APB1RST_TIMER3RST` | `BIT(2)` | TIMER3 reset | \[220\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L220) |
| `RCU_APB1RST_TIMER4RST` | `BIT(3)` | TIMER4 reset | \[221\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L221) |
| `RCU_APB1RST_TIMER5RST` | `BIT(4)` | TIMER5 reset | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L222) |
| `RCU_APB1RST_TIMER6RST` | `BIT(5)` | TIMER6 reset | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L223) |
| `RCU_APB1RST_TIMER22RST` | `BIT(6)` | TIMER22 reset | \[224\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L224) |
| `RCU_APB1RST_TIMER23RST` | `BIT(7)` | TIMER23 reset | \[225\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L225) |
| `RCU_APB1RST_TIMER30RST` | `BIT(8)` | TIMER30 reset | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L227) |
| `RCU_APB1RST_TIMER31RST` | `BIT(9)` | TIMER31 reset | \[228\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L228) |
| `RCU_APB1RST_TIMER50RST` | `BIT(10)` | TIMER50 reset | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L230) |
| `RCU_APB1RST_TIMER51RST` | `BIT(11)` | TIMER51 reset | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L231) |
| `RCU_APB1RST_RSPDIFRST` | `BIT(13)` | RSPDIF reset | \[233\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L233) |
| `RCU_APB1RST_SPI1RST` | `BIT(14)` | SPI1 reset | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L235) |
| `RCU_APB1RST_SPI2RST` | `BIT(15)` | SPI2 reset | \[236\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L236) |
| `RCU_APB1RST_MDIORST` | `BIT(16)` | MDIO reset | \[238\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L238) |
| `RCU_APB1RST_USART1RST` | `BIT(17)` | USART1 reset | \[240\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L240) |
| `RCU_APB1RST_USART2RST` | `BIT(18)` | USART2 reset | \[241\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L241) |
| `RCU_APB1RST_UART3RST` | `BIT(19)` | UART3 reset | \[242\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L242) |
| `RCU_APB1RST_UART4RST` | `BIT(20)` | UART4 reset | \[243\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L243) |
| `RCU_APB1RST_I2C0RST` | `BIT(21)` | I2C0 reset | \[244\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L244) |
| `RCU_APB1RST_I2C1RST` | `BIT(22)` | I2C1 reset | \[245\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L245) |
| `RCU_APB1RST_I2C2RST` | `BIT(23)` | I2C2 reset | \[246\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L246) |
| `RCU_APB1RST_I2C3RST` | `BIT(24)` | I2C3 reset | \[247\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L247) |
| `RCU_APB1RST_CTCRST` | `BIT(27)` | CTC reset | \[248\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L248) |
| `RCU_APB1RST_DACHOLDRST` | `BIT(28)` | DAC hold clock reset | \[249\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L249) |
| `RCU_APB1RST_DACRST` | `BIT(29)` | DAC reset | \[250\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L250) |
| `RCU_APB1RST_UART6RST` | `BIT(30)` | UART6 reset | \[251\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L251) |
| `RCU_APB1RST_UART7RST` | `BIT(31)` | UART7 reset | \[252\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L252) |
| `RCU_APB2RST_TIMER0RST` | `BIT(0)` | TIMER0 reset | \[255\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L255) |
| `RCU_APB2RST_TIMER7RST` | `BIT(1)` | TIMER7 reset | \[256\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L256) |
| `RCU_APB2RST_USART0RST` | `BIT(4)` | USART0 reset | \[257\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L257) |
| `RCU_APB2RST_USART5RST` | `BIT(5)` | USART5 reset | \[258\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L258) |
| `RCU_APB2RST_ADC0RST` | `BIT(8)` | ADC0 reset | \[259\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L259) |
| `RCU_APB2RST_ADC1RST` | `BIT(9)` | ADC1 reset | \[260\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L260) |
| `RCU_APB2RST_ADC2RST` | `BIT(10)` | ADC2 reset | \[261\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L261) |
| `RCU_APB2RST_SPI0RST` | `BIT(12)` | SPI0 reset | \[262\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L262) |
| `RCU_APB2RST_SPI3RST` | `BIT(13)` | SPI3 reset | \[263\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L263) |
| `RCU_APB2RST_TIMER14RST` | `BIT(16)` | TIMER14 reset | \[264\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L264) |
| `RCU_APB2RST_TIMER15RST` | `BIT(17)` | TIMER15 reset | \[265\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L265) |
| `RCU_APB2RST_TIMER16RST` | `BIT(18)` | TIMER16 reset | \[266\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L266) |
| `RCU_APB2RST_HPDFRST` | `BIT(19)` | HPDF reset | \[267\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L267) |
| `RCU_APB2RST_SPI4RST` | `BIT(20)` | SPI4 reset | \[268\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L268) |
| `RCU_APB2RST_SPI5RST` | `BIT(21)` | SPI5 reset | \[269\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L269) |
| `RCU_APB2RST_SAI0RST` | `BIT(22)` | SAI0 reset | \[271\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L271) |
| `RCU_APB2RST_SAI1RST` | `BIT(23)` | SAI1 reset | \[272\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L272) |
| `RCU_APB2RST_SAI2RST` | `BIT(24)` | SAI2 reset | \[273\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L273) |
| `RCU_APB2RST_TIMER40RST` | `BIT(25)` | TIMER40 reset | \[275\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L275) |
| `RCU_APB2RST_TIMER41RST` | `BIT(26)` | TIMER41 reset | \[276\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L276) |
| `RCU_APB2RST_TIMER42RST` | `BIT(27)` | TIMER42 reset | \[277\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L277) |
| `RCU_APB2RST_TIMER43RST` | `BIT(28)` | TIMER43 reset | \[278\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L278) |
| `RCU_APB2RST_TIMER44RST` | `BIT(29)` | TIMER44 reset | \[279\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L279) |
| `RCU_APB2RST_EDOUTRST` | `BIT(30)` | EDOUT reset | \[280\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L280) |
| `RCU_APB3RST_TLIRST` | `BIT(0)` | TLI reset | \[284\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L284) |
| `RCU_APB3RST_WWDGTRST` | `BIT(1)` | WWDGT reset | \[286\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L286) |
| `RCU_APB4RST_SYSCFGRST` | `BIT(0)` | SYSCFG reset | \[289\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L289) |
| `RCU_APB4RST_CMPRST` | `BIT(1)` | CMP reset | \[290\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L290) |
| `RCU_APB4RST_VREFRST` | `BIT(2)` | VREF reset | \[291\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L291) |
| `RCU_APB4RST_LPDTSRST` | `BIT(3)` | LPDTS reset | \[292\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L292) |
| `RCU_APB4RST_PMURST` | `BIT(4)` | PMU reset | \[293\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L293) |
| `RCU_AHB1EN_ENET1EN` | `BIT(0)` | ENET1 clock enable | \[297\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L297) |
| `RCU_AHB1EN_ENET1TXEN` | `BIT(1)` | ENET1 TX clock enable | \[298\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L298) |
| `RCU_AHB1EN_ENET1RXEN` | `BIT(2)` | ENET1 RX clock enable | \[299\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L299) |
| `RCU_AHB1EN_ENET1PTPEN` | `BIT(3)` | ENET1 PTP clock enable | \[300\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L300) |
| `RCU_AHB1EN_USBHS0EN` | `BIT(14)` | USBHS0 clock enable | \[302\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L302) |
| `RCU_AHB1EN_USBHS0ULPIEN` | `BIT(15)` | USBHS0 ULPI clock enable | \[303\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L303) |
| `RCU_AHB1EN_DMA0EN` | `BIT(21)` | DMA0 clock enable | \[304\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L304) |
| `RCU_AHB1EN_DMA1EN` | `BIT(22)` | DMA1 clock enable | \[305\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L305) |
| `RCU_AHB1EN_DMAMUXEN` | `BIT(23)` | DMAMUX clock enable | \[306\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L306) |
| `RCU_AHB1EN_ENET0EN` | `BIT(25)` | ENET0 clock enable | \[308\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L308) |
| `RCU_AHB1EN_ENET0TXEN` | `BIT(26)` | ENET0 TX clock enable | \[309\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L309) |
| `RCU_AHB1EN_ENET0RXEN` | `BIT(27)` | ENET0 RX clock enable | \[310\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L310) |
| `RCU_AHB1EN_ENET0PTPEN` | `BIT(28)` | ENET0 PTP clock enable | \[311\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L311) |
| `RCU_AHB1EN_USBHS1EN` | `BIT(29)` | USBHS1 clock enable | \[313\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L313) |
| `RCU_AHB1EN_USBHS1ULPIEN` | `BIT(30)` | USBHS1 ULPI clock enable | \[314\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L314) |
| `RCU_AHB2EN_DCIEN` | `BIT(0)` | DCI clock enable | \[318\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L318) |
| `RCU_AHB2EN_FACEN` | `BIT(1)` | FAC clock enable | \[320\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L320) |
| `RCU_AHB2EN_SDIO1EN` | `BIT(2)` | SDIO1 clock enable | \[322\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L322) |
| `RCU_AHB2EN_CAUEN` | `BIT(3)` | CAU clock enable | \[324\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L324) |
| `RCU_AHB2EN_HAUEN` | `BIT(4)` | HAU clock enable | \[325\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L325) |
| `RCU_AHB2EN_TRNGEN` | `BIT(6)` | TRNG clock enable | \[326\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L326) |
| `RCU_AHB2EN_TMUEN` | `BIT(7)` | TMU clock enable | \[327\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L327) |
| `RCU_AHB2EN_RAMECCMU1EN` | `BIT(8)` | RAMECCMU1 clock enable | \[328\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L328) |
| `RCU_AHB3EN_EXMCEN` | `BIT(0)` | EXMC clock enable | \[331\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L331) |
| `RCU_AHB3EN_IPAEN` | `BIT(1)` | IPA clock enable | \[333\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L333) |
| `RCU_AHB3EN_SDIO0EN` | `BIT(2)` | SDIO0 clock enable | \[334\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L334) |
| `RCU_AHB3EN_MDMAEN` | `BIT(3)` | MDMA clock enable | \[336\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L336) |
| `RCU_AHB3EN_OSPIMEN` | `BIT(4)` | OSPIM clock enable | \[337\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L337) |
| `RCU_AHB3EN_OSPI0EN` | `BIT(5)` | OSPI0 clock enable | \[338\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L338) |
| `RCU_AHB3EN_OSPI1EN` | `BIT(6)` | OSPI1 clock enable | \[339\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L339) |
| `RCU_AHB3EN_RTDEC0EN` | `BIT(8)` | RTDEC0 clock enable | \[341\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L341) |
| `RCU_AHB3EN_RTDEC1EN` | `BIT(9)` | RTDEC1 clock enable | \[342\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L342) |
| `RCU_AHB3EN_RAMECCMU0EN` | `BIT(10)` | RAMECCMU0 clock enable | \[344\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L344) |
| `RCU_AHB3EN_CPUEN` | `BIT(15)` | CPU clock enable | \[345\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L345) |
| `RCU_AHB4EN_PAEN` | `BIT(0)` | GPIO port A enable | \[348\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L348) |
| `RCU_AHB4EN_PBEN` | `BIT(1)` | GPIO port B enable | \[349\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L349) |
| `RCU_AHB4EN_PCEN` | `BIT(2)` | GPIO port C enable | \[350\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L350) |
| `RCU_AHB4EN_PDEN` | `BIT(3)` | GPIO port D enable | \[351\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L351) |
| `RCU_AHB4EN_PEEN` | `BIT(4)` | GPIO port E enable | \[352\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L352) |
| `RCU_AHB4EN_PFEN` | `BIT(5)` | GPIO port F enable | \[353\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L353) |
| `RCU_AHB4EN_PGEN` | `BIT(6)` | GPIO port G enable | \[354\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L354) |
| `RCU_AHB4EN_PHEN` | `BIT(7)` | GPIO port H enable | \[355\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L355) |
| `RCU_AHB4EN_PJEN` | `BIT(8)` | GPIO port J enable | \[356\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L356) |
| `RCU_AHB4EN_PKEN` | `BIT(9)` | GPIO port K enable | \[357\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L357) |
| `RCU_AHB4EN_BKPSRAMEN` | `BIT(13)` | Backup SRAM enable | \[358\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L358) |
| `RCU_AHB4EN_CRCEN` | `BIT(14)` | CRC enable | \[359\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L359) |
| `RCU_AHB4EN_HWSEMEN` | `BIT(15)` | HWSEM enable | \[361\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L361) |
| `RCU_APB1EN_TIMER1EN` | `BIT(0)` | TIMER1 enable | \[365\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L365) |
| `RCU_APB1EN_TIMER2EN` | `BIT(1)` | TIMER2 enable | \[366\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L366) |
| `RCU_APB1EN_TIMER3EN` | `BIT(2)` | TIMER3 enable | \[367\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L367) |
| `RCU_APB1EN_TIMER4EN` | `BIT(3)` | TIMER4 enable | \[368\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L368) |
| `RCU_APB1EN_TIMER5EN` | `BIT(4)` | TIMER5 enable | \[369\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L369) |
| `RCU_APB1EN_TIMER6EN` | `BIT(5)` | TIMER6 enable | \[370\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L370) |
| `RCU_APB1EN_TIMER22EN` | `BIT(6)` | TIMER22 enable | \[371\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L371) |
| `RCU_APB1EN_TIMER23EN` | `BIT(7)` | TIMER23 enable | \[372\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L372) |
| `RCU_APB1EN_TIMER30EN` | `BIT(8)` | TIMER30 enable | \[374\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L374) |
| `RCU_APB1EN_TIMER31EN` | `BIT(9)` | TIMER31 enable | \[375\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L375) |
| `RCU_APB1EN_TIMER50EN` | `BIT(10)` | TIMER50 enable | \[377\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L377) |
| `RCU_APB1EN_TIMER51EN` | `BIT(11)` | TIMER51 enable | \[378\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L378) |
| `RCU_APB1EN_RSPDIFEN` | `BIT(13)` | RSPDIF enable | \[380\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L380) |
| `RCU_APB1EN_SPI1EN` | `BIT(14)` | SPI1 enable | \[382\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L382) |
| `RCU_APB1EN_SPI2EN` | `BIT(15)` | SPI2 enable | \[383\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L383) |
| `RCU_APB1EN_MDIOEN` | `BIT(16)` | MDIO enable | \[385\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L385) |
| `RCU_APB1EN_USART1EN` | `BIT(17)` | USART1 enable | \[387\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L387) |
| `RCU_APB1EN_USART2EN` | `BIT(18)` | USART2 enable | \[388\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L388) |
| `RCU_APB1EN_UART3EN` | `BIT(19)` | UART3 enable | \[389\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L389) |
| `RCU_APB1EN_UART4EN` | `BIT(20)` | UART4 enable | \[390\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L390) |
| `RCU_APB1EN_I2C0EN` | `BIT(21)` | I2C0 enable | \[391\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L391) |
| `RCU_APB1EN_I2C1EN` | `BIT(22)` | I2C1 enable | \[392\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L392) |
| `RCU_APB1EN_I2C2EN` | `BIT(23)` | I2C2 enable | \[393\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L393) |
| `RCU_APB1EN_I2C3EN` | `BIT(24)` | I2C3 enable | \[394\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L394) |
| `RCU_APB1EN_CTCEN` | `BIT(27)` | CTC enable | \[395\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L395) |
| `RCU_APB1EN_DACHOLDEN` | `BIT(28)` | DAC hold clock enable | \[396\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L396) |
| `RCU_APB1EN_DACEN` | `BIT(29)` | DAC enable | \[397\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L397) |
| `RCU_APB1EN_UART6EN` | `BIT(30)` | UART6 enable | \[398\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L398) |
| `RCU_APB1EN_UART7EN` | `BIT(31)` | UART7 enable | \[399\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L399) |
| `RCU_APB2EN_TIMER0EN` | `BIT(0)` | TIMER0 enable | \[402\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L402) |
| `RCU_APB2EN_TIMER7EN` | `BIT(1)` | TIMER7 enable | \[403\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L403) |
| `RCU_APB2EN_USART0EN` | `BIT(4)` | USART0 enable | \[404\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L404) |
| `RCU_APB2EN_USART5EN` | `BIT(5)` | USART5 enable | \[405\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L405) |
| `RCU_APB2EN_ADC0EN` | `BIT(8)` | ADC0 enable | \[406\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L406) |
| `RCU_APB2EN_ADC1EN` | `BIT(9)` | ADC1 enable | \[407\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L407) |
| `RCU_APB2EN_ADC2EN` | `BIT(10)` | ADC2 enable | \[408\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L408) |
| `RCU_APB2EN_SPI0EN` | `BIT(12)` | SPI0 enable | \[409\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L409) |
| `RCU_APB2EN_SPI3EN` | `BIT(13)` | SPI3 enable | \[410\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L410) |
| `RCU_APB2EN_TIMER14EN` | `BIT(16)` | TIMER14 enable | \[411\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L411) |
| `RCU_APB2EN_TIMER15EN` | `BIT(17)` | TIMER15 enable | \[412\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L412) |
| `RCU_APB2EN_TIMER16EN` | `BIT(18)` | TIMER16 enable | \[413\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L413) |
| `RCU_APB2EN_HPDFEN` | `BIT(19)` | HPDF enable | \[414\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L414) |
| `RCU_APB2EN_SPI4EN` | `BIT(20)` | SPI4 enable | \[415\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L415) |
| `RCU_APB2EN_SPI5EN` | `BIT(21)` | SPI5 enable | \[416\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L416) |
| `RCU_APB2EN_SAI0EN` | `BIT(22)` | SAI0 enable | \[418\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L418) |
| `RCU_APB2EN_SAI1EN` | `BIT(23)` | SAI1 enable | \[419\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L419) |
| `RCU_APB2EN_SAI2EN` | `BIT(24)` | SAI2 enable | \[420\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L420) |
| `RCU_APB2EN_TIMER40EN` | `BIT(25)` | TIMER40 enable | \[422\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L422) |
| `RCU_APB2EN_TIMER41EN` | `BIT(26)` | TIMER41 enable | \[423\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L423) |
| `RCU_APB2EN_TIMER42EN` | `BIT(27)` | TIMER42 enable | \[424\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L424) |
| `RCU_APB2EN_TIMER43EN` | `BIT(28)` | TIMER43 enable | \[425\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L425) |
| `RCU_APB2EN_TIMER44EN` | `BIT(29)` | TIMER44 enable | \[426\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L426) |
| `RCU_APB2EN_EDOUTEN` | `BIT(30)` | EDOUT enable | \[427\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L427) |
| `RCU_APB2EN_TRGSELEN` | `BIT(31)` | TRGSEL enable | \[428\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L428) |
| `RCU_APB3EN_TLIEN` | `BIT(0)` | TLI enable | \[432\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L432) |
| `RCU_APB3EN_WWDGTEN` | `BIT(1)` | WWDGT enable | \[434\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L434) |
| `RCU_APB4EN_SYSCFGEN` | `BIT(0)` | SYSCFG enable | \[437\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L437) |
| `RCU_APB4EN_CMPEN` | `BIT(1)` | CMP enable | \[438\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L438) |
| `RCU_APB4EN_VREFEN` | `BIT(2)` | VREF enable | \[439\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L439) |
| `RCU_APB4EN_LPDTSEN` | `BIT(3)` | LPDTS enable | \[440\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L440) |
| `RCU_APB4EN_PMUEN` | `BIT(4)` | PMU enable | \[441\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L441) |
| `RCU_AHB1SPEN_ENET1SPEN` | `BIT(0)` | ENET1 clock enable when sleep mode | \[445\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L445) |
| `RCU_AHB1SPEN_ENET1TXSPEN` | `BIT(1)` | ENET1 TX clock enable when sleep mode | \[446\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L446) |
| `RCU_AHB1SPEN_ENET1RXSPEN` | `BIT(2)` | ENET1 RX clock enable when sleep mode | \[447\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L447) |
| `RCU_AHB1SPEN_ENET1PTPSPEN` | `BIT(3)` | ENET1 PTP clock enable when sleep mode | \[448\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L448) |
| `RCU_AHB1SPEN_USBHS0SPEN` | `BIT(14)` | USBHS0 clock enable when sleep mode | \[450\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L450) |
| `RCU_AHB1SPEN_USBHS0ULPISPEN` | `BIT(15)` | USBHS0ULPI clock enable when sleep mode | \[451\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L451) |
| `RCU_AHB1SPEN_SRAM0SPEN` | `BIT(16)` | SRAM0 clock enable when sleep mode | \[452\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L452) |
| `RCU_AHB1SPEN_SRAM1SPEN` | `BIT(17)` | SRAM1 clock enable when sleep mode | \[453\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L453) |
| `RCU_AHB1SPEN_DMA0SPEN` | `BIT(21)` | DMA0 clock enable when sleep mode | \[454\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L454) |
| `RCU_AHB1SPEN_DMA1SPEN` | `BIT(22)` | DMA1 clock enable when sleep mode | \[455\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L455) |
| `RCU_AHB1SPEN_DMAMUXSPEN` | `BIT(23)` | DMAMUX clock enable when sleep mode | \[456\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L456) |
| `RCU_AHB1SPEN_ENET0SPEN` | `BIT(25)` | ENET0 clock enable when sleep mode | \[458\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L458) |
| `RCU_AHB1SPEN_ENET0TXSPEN` | `BIT(26)` | ENET0 TX clock enable when sleep mode | \[459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L459) |
| `RCU_AHB1SPEN_ENET0RXSPEN` | `BIT(27)` | ENET0 RX clock enable when sleep mode | \[460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L460) |
| `RCU_AHB1SPEN_ENET0PTPSPEN` | `BIT(28)` | ENET0 PTP clock enable when sleep mode | \[461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L461) |
| `RCU_AHB1SPEN_USBHS1SPEN` | `BIT(29)` | USBHS1 clock enable when sleep mode | \[463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L463) |
| `RCU_AHB1SPEN_USBHS1ULPISPEN` | `BIT(30)` | USBHS1 ULPI clock enable when sleep mode | \[464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L464) |
| `RCU_AHB2SPEN_DCISPEN` | `BIT(0)` | DCI clock enable when sleep mode | \[468\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L468) |
| `RCU_AHB2SPEN_FACSPEN` | `BIT(1)` | FAC clock enable when sleep mode | \[470\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L470) |
| `RCU_AHB2SPEN_SDIO1SPEN` | `BIT(2)` | SDIO1 clock enable when sleep mode | \[472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L472) |
| `RCU_AHB2SPEN_CAUSPEN` | `BIT(3)` | CAU clock enable when sleep mode | \[474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L474) |
| `RCU_AHB2SPEN_HAUSPEN` | `BIT(4)` | HAU clock enable when sleep mode | \[475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L475) |
| `RCU_AHB2SPEN_TRNGSPEN` | `BIT(6)` | TRNG clock enable when sleep mode | \[476\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L476) |
| `RCU_AHB2SPEN_TMUSPEN` | `BIT(7)` | TMU clock enable when sleep mode | \[477\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L477) |
| `RCU_AHB2SPEN_RAMECCMU1SPEN` | `BIT(8)` | RAMECCMU1 clock enable when sleep mode | \[478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L478) |
| `RCU_AHB3SPEN_EXMCSPEN` | `BIT(0)` | EXMC clock enable when sleep mode | \[481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L481) |
| `RCU_AHB3SPEN_IPASPEN` | `BIT(1)` | IPA clock enable when sleep mode | \[483\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L483) |
| `RCU_AHB3SPEN_SDIO0SPEN` | `BIT(2)` | SDIO0 clock enable when sleep mode | \[484\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L484) |
| `RCU_AHB3SPEN_MDMASPEN` | `BIT(3)` | MDMA clock enable when sleep mode | \[486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L486) |
| `RCU_AHB3SPEN_OSPIMSPEN` | `BIT(4)` | OSPIM clock enable when sleep mode | \[487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L487) |
| `RCU_AHB3SPEN_OSPI0SPEN` | `BIT(5)` | OSPI0 clock enable when sleep mode | \[488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L488) |
| `RCU_AHB3SPEN_OSPI1SPEN` | `BIT(6)` | OSPI1 clock enable when sleep mode | \[489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L489) |
| `RCU_AHB3SPEN_RTDEC0SPEN` | `BIT(8)` | RTDEC0 clock enable when sleep mode | \[491\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L491) |
| `RCU_AHB3SPEN_RTDEC1SPEN` | `BIT(9)` | RTDEC1 clock enable when sleep mode | \[492\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L492) |
| `RCU_AHB2SPEN_RAMECCMU0SPEN` | `BIT(10)` | RAMECCMU0 clock enable when sleep mode | \[494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L494) |
| `RCU_AHB3SPEN_AXISRAMSPEN` | `BIT(14)` | AXISRAM clock enable when sleep mode | \[495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L495) |
| `RCU_AHB3SPEN_FMCSPEN` | `BIT(15)` | FMC clock enable when sleep mode | \[496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L496) |
| `RCU_AHB4SPEN_PASPEN` | `BIT(0)` | GPIO port A clock enable when sleep mode | \[499\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L499) |
| `RCU_AHB4SPEN_PBSPEN` | `BIT(1)` | GPIO port B clock enable when sleep mode | \[500\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L500) |
| `RCU_AHB4SPEN_PCSPEN` | `BIT(2)` | GPIO port C clock enable when sleep mode | \[501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L501) |
| `RCU_AHB4SPEN_PDSPEN` | `BIT(3)` | GPIO port D clock enable when sleep mode | \[502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L502) |
| `RCU_AHB4SPEN_PESPEN` | `BIT(4)` | GPIO port E clock enable when sleep mode | \[503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L503) |
| `RCU_AHB4SPEN_PFSPEN` | `BIT(5)` | GPIO port F clock enable when sleep mode | \[504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L504) |
| `RCU_AHB4SPEN_PGSPEN` | `BIT(6)` | GPIO port G clock enable when sleep mode | \[505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L505) |
| `RCU_AHB4SPEN_PHSPEN` | `BIT(7)` | GPIO port H clock enable when sleep mode | \[506\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L506) |
| `RCU_AHB4SPEN_PJSPEN` | `BIT(8)` | GPIO port J clock enable when sleep mode | \[507\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L507) |
| `RCU_AHB4SPEN_PKSPEN` | `BIT(9)` | GPIO port K clock enable when sleep mode | \[508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L508) |
| `RCU_AHB4SPEN_BKPSRAMSPEN` | `BIT(13)` | BKPSRAMEN clock enable when sleep mode | \[509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L509) |
| `RCU_AHB4SPEN_CRCSPEN` | `BIT(14)` | CRC clock enable when sleep mode | \[510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L510) |
| `RCU_APB1SPEN_TIMER1SPEN` | `BIT(0)` | TIMER1 clock enable when sleep mode | \[513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L513) |
| `RCU_APB1SPEN_TIMER2SPEN` | `BIT(1)` | TIMER2 clock enable when sleep mode | \[514\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L514) |
| `RCU_APB1SPEN_TIMER3SPEN` | `BIT(2)` | TIMER3 clock enable when sleep mode | \[515\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L515) |
| `RCU_APB1SPEN_TIMER4SPEN` | `BIT(3)` | TIMER4 clock enable when sleep mode | \[516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L516) |
| `RCU_APB1SPEN_TIMER5SPEN` | `BIT(4)` | TIMER5 clock enable when sleep mode | \[517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L517) |
| `RCU_APB1SPEN_TIMER6SPEN` | `BIT(5)` | TIMER6 clock enable when sleep mode | \[518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L518) |
| `RCU_APB1SPEN_TIMER22SPEN` | `BIT(6)` | TIMER22 clock enable when sleep mode | \[519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L519) |
| `RCU_APB1SPEN_TIMER23SPEN` | `BIT(7)` | TIMER23 clock enable when sleep mode | \[520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L520) |
| `RCU_APB1SPEN_TIMER30SPEN` | `BIT(8)` | TIMER30 clock enable when sleep mode | \[522\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L522) |
| `RCU_APB1SPEN_TIMER31SPEN` | `BIT(9)` | TIMER31 clock enable when sleep mode | \[523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L523) |
| `RCU_APB1SPEN_TIMER50SPEN` | `BIT(10)` | TIMER50 clock enable when sleep mode | \[525\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L525) |
| `RCU_APB1SPEN_TIMER51SPEN` | `BIT(11)` | TIMER51 clock enable when sleep mode | \[526\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L526) |
| `RCU_APB1SPEN_RSPDIFSPEN` | `BIT(13)` | RSPDIF clock enable when sleep mode | \[528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L528) |
| `RCU_APB1SPEN_SPI1SPEN` | `BIT(14)` | SPI1 clock enable when sleep mode | \[530\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L530) |
| `RCU_APB1SPEN_SPI2SPEN` | `BIT(15)` | SPI2 clock enable when sleep mode | \[531\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L531) |
| `RCU_APB1SPEN_MDIOSPEN` | `BIT(16)` | MDIO clock enable when sleep mode | \[533\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L533) |
| `RCU_APB1SPEN_USART1SPEN` | `BIT(17)` | USART1 clock enable when sleep mode | \[535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L535) |
| `RCU_APB1SPEN_USART2SPEN` | `BIT(18)` | USART2 clock enable when sleep mode | \[536\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L536) |
| `RCU_APB1SPEN_UART3SPEN` | `BIT(19)` | UART3 clock enable when sleep mode | \[537\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L537) |
| `RCU_APB1SPEN_UART4SPEN` | `BIT(20)` | UART4 clock enable when sleep mode | \[538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L538) |
| `RCU_APB1SPEN_I2C0SPEN` | `BIT(21)` | I2C0 clock enable when sleep mode | \[539\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L539) |
| `RCU_APB1SPEN_I2C1SPEN` | `BIT(22)` | I2C1 clock enable when sleep mode | \[540\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L540) |
| `RCU_APB1SPEN_I2C2SPEN` | `BIT(23)` | I2C2 clock enable when sleep mode | \[541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L541) |
| `RCU_APB1SPEN_I2C3SPEN` | `BIT(24)` | I2C3 clock enable when sleep mode | \[542\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L542) |
| `RCU_APB1SPEN_CTCSPEN` | `BIT(27)` | CTC clock enable when sleep mode | \[543\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L543) |
| `RCU_APB1SPEN_DACHOLDSPEN` | `BIT(28)` | DAC hold clock enable when sleep mode | \[544\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L544) |
| `RCU_APB1SPEN_DACSPEN` | `BIT(29)` | DAC clock enable when sleep mode | \[545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L545) |
| `RCU_APB1SPEN_UART6SPEN` | `BIT(30)` | UART6 clock enable when sleep mode | \[546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L546) |
| `RCU_APB1SPEN_UART7SPEN` | `BIT(31)` | UART7 clock enable when sleep mode | \[547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L547) |
| `RCU_APB2SPEN_TIMER0SPEN` | `BIT(0)` | TIMER0 clock enable when sleep mode | \[550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L550) |
| `RCU_APB2SPEN_TIMER7SPEN` | `BIT(1)` | TIMER7 clock enable when sleep mode | \[551\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L551) |
| `RCU_APB2SPEN_USART0SPEN` | `BIT(4)` | USART0 clock enable when sleep mode | \[552\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L552) |
| `RCU_APB2SPEN_USART5SPEN` | `BIT(5)` | USART5 clock enable when sleep mode | \[553\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L553) |
| `RCU_APB2SPEN_ADC0SPEN` | `BIT(8)` | ADC0 clock enable when sleep mode | \[554\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L554) |
| `RCU_APB2SPEN_ADC1SPEN` | `BIT(9)` | ADC1 clock enable when sleep mode | \[555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L555) |
| `RCU_APB2SPEN_ADC2SPEN` | `BIT(10)` | ADC2 clock enable when sleep mode | \[556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L556) |
| `RCU_APB2SPEN_SPI0SPEN` | `BIT(12)` | SPI0 clock enable when sleep mode | \[557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L557) |
| `RCU_APB2SPEN_SPI3SPEN` | `BIT(13)` | SPI3 clock enable when sleep mode | \[558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L558) |
| `RCU_APB2SPEN_TIMER14SPEN` | `BIT(16)` | TIMER14 clock enable when sleep mode | \[559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L559) |
| `RCU_APB2SPEN_TIMER15SPEN` | `BIT(17)` | TIMER15 clock enable when sleep mode | \[560\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L560) |
| `RCU_APB2SPEN_TIMER16SPEN` | `BIT(18)` | TIMER16 clock enable when sleep mode | \[561\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L561) |
| `RCU_APB2SPEN_HPDFSPEN` | `BIT(19)` | HPDF clock enable when sleep mode | \[562\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L562) |
| `RCU_APB2SPEN_SPI4SPEN` | `BIT(20)` | SPI4 clock enable when sleep mode | \[563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L563) |
| `RCU_APB2SPEN_SPI5SPEN` | `BIT(21)` | SPI5 clock enable when sleep mode | \[564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L564) |
| `RCU_APB2SPEN_SAI0SPEN` | `BIT(22)` | SAI0 clock enable when sleep mode | \[566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L566) |
| `RCU_APB2SPEN_SAI1SPEN` | `BIT(23)` | SAI1 clock enable when sleep mode | \[567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L567) |
| `RCU_APB2SPEN_SAI2SPEN` | `BIT(24)` | SAI2 clock enable when sleep mode | \[568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L568) |
| `RCU_APB2SPEN_TIMER40SPEN` | `BIT(25)` | TIMER40 clock enable when sleep mode | \[570\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L570) |
| `RCU_APB2SPEN_TIMER41SPEN` | `BIT(26)` | TIMER41 clock enable when sleep mode | \[571\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L571) |
| `RCU_APB2SPEN_TIMER42SPEN` | `BIT(27)` | TIMER42 clock enable when sleep mode | \[572\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L572) |
| `RCU_APB2SPEN_TIMER43SPEN` | `BIT(28)` | TIMER43 clock enable when sleep mode | \[573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L573) |
| `RCU_APB2SPEN_TIMER44SPEN` | `BIT(29)` | TIMER44 clock enable when sleep mode | \[574\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L574) |
| `RCU_APB2SPEN_EDOUTSPEN` | `BIT(30)` | EDOUT clock enable when sleep mode | \[575\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L575) |
| `RCU_APB2SPEN_TRIGSELSPEN` | `BIT(31)` | TRIGSEL clock enable when sleep mode | \[576\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L576) |
| `RCU_APB3SPEN_TLISPEN` | `BIT(0)` | TLI clock enable when sleep mode | \[580\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L580) |
| `RCU_APB3SPEN_WWDGTSPEN` | `BIT(1)` | WWDGT clock enable when sleep mode | \[582\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L582) |
| `RCU_APB4SPEN_SYSCFGSPEN` | `BIT(0)` | SYSCFG clock enable when sleep mode | \[585\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L585) |
| `RCU_APB4SPEN_CMPSPEN` | `BIT(1)` | CMP clock enable when sleep mode | \[586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L586) |
| `RCU_APB4SPEN_VREFSPEN` | `BIT(2)` | VREF clock enable when sleep mode | \[587\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L587) |
| `RCU_APB4SPEN_LPDTSSPEN` | `BIT(3)` | LPDTS clock enable when sleep mode | \[588\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L588) |
| `RCU_APB4SPEN_PMUSPEN` | `BIT(4)` | PMU clock enable when sleep mode | \[589\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L589) |
| `RCU_BDCTL_LXTALEN` | `BIT(0)` | LXTAL enable | \[592\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L592) |
| `RCU_BDCTL_LXTALSTB` | `BIT(1)` | low speed crystal oscillator stabilization flag | \[593\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L593) |
| `RCU_BDCTL_LXTALBPS` | `BIT(2)` | LXTAL bypass mode enable | \[594\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L594) |
| `RCU_BDCTL_LXTALDRI` | `BITS(3,4)` | LXTAL drive capability | \[595\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L595) |
| `RCU_BDCTL_LCKMEN` | `BIT(5)` | LXTAL clock monitor enable | \[596\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L596) |
| `RCU_BDCTL_LCKMD` | `BIT(6)` | LXTAL clock failure detection flag | \[597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L597) |
| `RCU_BDCTL_RTCSRC` | `BITS(8,9)` | RTC clock entry selection | \[598\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L598) |
| `RCU_BDCTL_RTCEN` | `BIT(15)` | RTC clock enable | \[599\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L599) |
| `RCU_BDCTL_BKPRST` | `BIT(16)` | backup domain reset | \[600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L600) |
| `RCU_RSTSCK_IRC32KEN` | `BIT(0)` | IRC32K enable | \[603\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L603) |
| `RCU_RSTSCK_IRC32KSTB` | `BIT(1)` | IRC32K stabilization flag | \[604\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L604) |
| `RCU_RSTSCK_RSTFC` | `BIT(24)` | reset flag clear | \[605\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L605) |
| `RCU_RSTSCK_BORRSTF` | `BIT(25)` | BOR reset flag | \[606\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L606) |
| `RCU_RSTSCK_EPRSTF` | `BIT(26)` | external pin reset flag | \[607\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L607) |
| `RCU_RSTSCK_PORRSTF` | `BIT(27)` | power reset flag | \[608\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L608) |
| `RCU_RSTSCK_SWRSTF` | `BIT(28)` | software reset flag | \[609\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L609) |
| `RCU_RSTSCK_FWDGTRSTF` | `BIT(29)` | free watchdog timer reset flag | \[610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L610) |
| `RCU_RSTSCK_WWDGTRSTF` | `BIT(30)` | window watchdog timer reset flag | \[611\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L611) |
| `RCU_RSTSCK_LPRSTF` | `BIT(31)` | low-power reset flag | \[612\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L612) |
| `RCU_PLLADDCTL_PLL0Q` | `BITS(0,6)` | the PLL0Q output frequency division factor from PLL0 VCO clock | \[615\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L615) |
| `RCU_PLLADDCTL_PLL1Q` | `BITS(8,14)` | the PLL1Q output frequency division factor from PLL1 VCO clock | \[616\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L616) |
| `RCU_PLLADDCTL_PLL2Q` | `BITS(16,22)` | the PLL2Q output frequency division factor from PLL2 VCO clock | \[617\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L617) |
| `RCU_PLLADDCTL_PLL0QEN` | `BIT(23)` | PLL0Q divider output enable | \[618\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L618) |
| `RCU_PLLADDCTL_PLL0REN` | `BIT(24)` | PLL0R divider output enable | \[619\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L619) |
| `RCU_PLLADDCTL_PLL0PEN` | `BIT(25)` | PLL0P divider output enable | \[620\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L620) |
| `RCU_PLLADDCTL_PLL1QEN` | `BIT(26)` | PLL1Q divider output enable | \[621\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L621) |
| `RCU_PLLADDCTL_PLL1REN` | `BIT(27)` | PLL1R divider output enable | \[622\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L622) |
| `RCU_PLLADDCTL_PLL1PEN` | `BIT(28)` | PLL1P divider output enable | \[623\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L623) |
| `RCU_PLLADDCTL_PLL2QEN` | `BIT(29)` | PLL2Q divider output enable | \[624\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L624) |
| `RCU_PLLADDCTL_PLL2REN` | `BIT(30)` | PLL2R divider output enable | \[625\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L625) |
| `RCU_PLLADDCTL_PLL2PEN` | `BIT(31)` | PLL2P divider output enable | \[626\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L626) |
| `RCU_PLL1_PLL1PSC` | `BITS(0,5)` | the PLL1 VCO source clock prescaler | \[629\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L629) |
| `RCU_PLL1_PLL1N` | `BITS(6,14)` | the PLL1 VCO clock multi factor | \[630\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L630) |
| `RCU_PLL1_PLL1P` | `BITS(16,22)` | the PLL1P output frequency division factor from PLL1 VCO clock | \[631\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L631) |
| `RCU_PLL1_PLL1R` | `BITS(24,30)` | the PLL1R output frequency division factor from PLL1 VCO clock | \[632\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L632) |
| `RCU_PLL2_PLL2PSC` | `BITS(0,5)` | the PLL2 VCO source clock prescaler | \[635\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L635) |
| `RCU_PLL2_PLL2N` | `BITS(6,14)` | the PLL2 VCO clock multi factor | \[636\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L636) |
| `RCU_PLL2_PLL2P` | `BITS(16,22)` | the PLL2P output frequency division factor from PLL2 VCO clock | \[637\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L637) |
| `RCU_PLL2_PLL2R` | `BITS(24,30)` | the PLL2R output frequency division factor from PLL2 VCO clock | \[638\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L638) |
| `RCU_CFG1_USART0SEL` | `BITS(0,1)` | USART0 clock source selection | \[641\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L641) |
| `RCU_CFG1_RSPDIFSEL` | `BITS(4,5)` | RSPDIF clock source selection | \[643\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L643) |
| `RCU_CFG1_CAN0SEL` | `BITS(8,9)` | CAN0 clock source selection | \[645\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L645) |
| `RCU_CFG1_CAN1SEL` | `BITS(10,11)` | CAN1 clock source selection | \[646\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L646) |
| `RCU_CFG1_CAN2SEL` | `BITS(12,13)` | CAN2 clock source selection | \[647\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L647) |
| `RCU_CFG1_PERSEL` | `BITS(14,15)` | CK_PER clock source selection | \[648\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L648) |
| `RCU_CFG1_PLL2RDIV` | `BITS(16,17)` | the divider factor from PLL2R clock | \[649\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L649) |
| `RCU_CFG1_USART1SEL` | `BITS(18,19)` | USART1 clock source selection | \[650\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L650) |
| `RCU_CFG1_USART2SEL` | `BITS(20,21)` | USART2 clock source selection | \[651\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L651) |
| `RCU_CFG1_USART5SEL` | `BITS(22,23)` | USART5 clock source selection | \[652\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L652) |
| `RCU_CFG1_TIMERSEL` | `BIT(24)` | TIMER clock selection | \[653\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L653) |
| `RCU_CFG1_HPDFSEL` | `BIT(31)` | HPDF clock source selection | \[654\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L654) |
| `RCU_CFG2_CKOUT0DIV` | `BITS(0,3)` | The CK_OUT0 divider which the CK_OUT0 frequency can be reduced | \[657\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L657) |
| `RCU_CFG2_CKOUT0SEL` | `BITS(4,6)` | CKOUT0 clock source selection | \[658\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L658) |
| `RCU_CFG2_CKOUT1DIV` | `BITS(8,11)` | The CK_OUT1 divider which the CK_OUT1 frequency can be reduced | \[659\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L659) |
| `RCU_CFG2_CKOUT1SEL` | `BITS(12,14)` | CKOUT1 clock source selection | \[660\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L660) |
| `RCU_CFG2_SAI0SEL` | `BITS(16,18)` | SAI0 clock source selection | \[662\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L662) |
| `RCU_CFG2_SAI1SEL` | `BITS(20,22)` | SAI1 clock source selection | \[663\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L663) |
| `RCU_CFG2_SAI2B0SEL` | `BITS(24,26)` | SAI2 Block 0 clock source selection | \[664\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L664) |
| `RCU_CFG2_SAI2B1SEL` | `BITS(28,30)` | SAI2 Block 1 clock source selection | \[665\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L665) |
| `RCU_CFG2_HPDFASEL` | `BITS(16,18)` | HPDF audio clock source selection | \[667\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L667) |
| `RCU_CFG3_I2C1SEL` | `BITS(0,1)` | I2C1 clock source selection | \[671\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L671) |
| `RCU_CFG3_I2C2SEL` | `BITS(2,3)` | I2C2 clock source selection | \[672\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L672) |
| `RCU_CFG3_I2C3SEL` | `BITS(4,5)` | I2C3 clock source selection | \[673\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L673) |
| `RCU_CFG3_SDIO1SEL` | `BIT(12)` | SDIO1 function clock source selection | \[675\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L675) |
| `RCU_CFG3_DSPWUSSEL` | `BIT(24)` | deep-sleep wakeup system clock source selection | \[677\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L677) |
| `RCU_CFG3_ADC01SEL` | `BITS(26,27)` | ADC0 and ADC1 clock source selection | \[678\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L678) |
| `RCU_CFG3_ADC2SEL` | `BITS(28,29)` | ADC2 clock source selection | \[679\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L679) |
| `RCU_PLLALL_PLL0RNG` | `BITS(0,1)` | PLL0 input clock range | \[682\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L682) |
| `RCU_PLLALL_PLL0VCOSEL` | `BIT(2)` | PLL0 VCO selection | \[683\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L683) |
| `RCU_PLLALL_PLL1RNG` | `BITS(4,5)` | PLL1 input clock range | \[684\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L684) |
| `RCU_PLLALL_PLL1VCOSEL` | `BIT(6)` | PLL1 VCO selection | \[685\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L685) |
| `RCU_PLLALL_PLL2RNG` | `BITS(8,9)` | PLL2 input clock range | \[686\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L686) |
| `RCU_PLLALL_PLL2VCOSEL` | `BIT(10)` | PLL2 VCO selection | \[687\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L687) |
| `RCU_PLLALL_PLLSEL` | `BITS(16,17)` | PLLs clock source selection | \[688\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L688) |
| `RCU_PLL0FRA_PLL0FRAN` | `BITS(0,12)` | fractional part of the multiplication factor for PLL0 VCO | \[691\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L691) |
| `RCU_PLL0FRA_PLL0FRAEN` | `BIT(15)` | PLL0 fractional latch enable | \[692\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L692) |
| `RCU_PLL1FRA_PLL1FRAN` | `BITS(0,12)` | fractional part of the multiplication factor for PLL1 VCO | \[695\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L695) |
| `RCU_PLL1FRA_PLL1FRAEN` | `BIT(15)` | PLL1 fractional latch enable | \[696\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L696) |
| `RCU_PLL2FRA_PLL2FRAN` | `BITS(0,12)` | fractional part of the multiplication factor for PLL2 VCO | \[699\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L699) |
| `RCU_PLL2FRA_PLL2FRAEN` | `BIT(15)` | PLL2 fractional latch enable | \[700\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L700) |
| `RCU_ADDCTL0_CK48MSEL` | `BIT(0)` | 48MHz clock selection | \[703\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L703) |
| `RCU_ADDCTL0_PLL48MSEL` | `BIT(1)` | PLL48M clock selection | \[704\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L704) |
| `RCU_ADDCTL0_IRC48MEN` | `BIT(16)` | internal 48MHz RC oscillator enable | \[705\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L705) |
| `RCU_ADDCTL0_IRC48MSTB` | `BIT(17)` | internal 48MHz RC oscillator clock stabilization flag | \[706\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L706) |
| `RCU_ADDCTL0_IRC48MCALB` | `BITS(24,31)` | internal 48MHz RC oscillator calibration value register | \[707\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L707) |
| `RCU_ADDCTL1_LPIRC4MEN` | `BIT(0)` | LPIRC4M clock enable | \[710\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L710) |
| `RCU_ADDCTL1_LPIRC4MSTB` | `BIT(1)` | LPIRC4M clock stabilization flag | \[711\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L711) |
| `RCU_ADDCTL1_LPIRC4MTRIM` | `BITS(2,7)` | LPIRC4M clock trim adjust value | \[712\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L712) |
| `RCU_ADDCTL1_LPIRC4MCAL` | `BITS(8,15)` | LPIRC4M clock calibration value | \[713\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L713) |
| `RCU_ADDCTL1_IRC64MDIV` | `BITS(16,17)` | IRC64M clock divider | \[714\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L714) |
| `RCU_ADDCTL1_LPIRC4MDSPEN` | `BIT(20)` | LPIRC4M clock enable in deepsleep mode | \[715\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L715) |
| `RCU_ADDCTL1_PLLUSBHS0EN` | `BIT(28)` | PLLUSBHS0 clock enable | \[716\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L716) |
| `RCU_ADDCTL1_PLLUSBHS0STB` | `BIT(29)` | PLLUSBHS0 clock stabilization flag | \[717\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L717) |
| `RCU_ADDCTL1_PLLUSBHS1EN` | `BIT(30)` | PLLUSBHS1 clock enable | \[718\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L718) |
| `RCU_ADDCTL1_PLLUSBHS1STB` | `BIT(31)` | PLLUSBHS1 clock stabilization flag | \[719\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L719) |
| `RCU_ADDINT_PLLUSBHS0STBIF` | `BIT(4)` | Internal PLL of USBHS0 stabilization interrupt flag | \[722\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L722) |
| `RCU_ADDINT_PLLUSBHS1STBIF` | `BIT(5)` | Internal PLL of USBHS1 stabilization interrupt flag | \[723\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L723) |
| `RCU_ADDINT_IRC48MSTBIF` | `BIT(6)` | IRC48M stabilization interrupt flag | \[724\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L724) |
| `RCU_ADDINT_PLLUSBHS0STBIE` | `BIT(12)` | Internal PLL of USBHS0 stabilization interrupt enable | \[725\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L725) |
| `RCU_ADDINT_PLLUSBHS1STBIE` | `BIT(13)` | Internal PLL of USBHS1 stabilization interrupt enable | \[726\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L726) |
| `RCU_ADDINT_IRC48MSTBIE` | `BIT(14)` | Internal 48 MHz RC oscillator stabilization interrupt enable | \[727\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L727) |
| `RCU_ADDINT_PLLUSBHS0STBIC` | `BIT(20)` | Internal PLL of USBHS0 stabilization interrupt clear | \[728\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L728) |
| `RCU_ADDINT_PLLUSBHS1STBIC` | `BIT(21)` | Internal PLL of USBHS1 stabilization interrupt clear | \[729\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L729) |
| `RCU_ADDINT_IRC48MSTBIC` | `BIT(22)` | Internal 48 MHz RC oscillator stabilization interrupt clear | \[730\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L730) |
| `RCU_CFG4_SDIO0SEL` | `BIT(0)` | SDIO0 clock source selection | \[734\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L734) |
| `RCU_CFG4_EXMCSEL` | `BITS(8,9)` | EXMC clock surce selection | \[736\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L736) |
| `RCU_USBCLKCTL_USBHS0SEL` | `BIT(1)` | USBHS0 clock selection | \[739\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L739) |
| `RCU_USBCLKCTL_PLLUSBHS0PRESEL` | `BIT(3)` | PLLUSBHS0 clock source selection | \[740\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L740) |
| `RCU_USBCLKCTL_USBHS0SWEN` | `BIT(4)` | USBHS0 clock source selection enable | \[741\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L741) |
| `RCU_USBCLKCTL_USBHS048MSEL` | `BITS(5,6)` | USBHS0 48M clock source selection | \[742\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L742) |
| `RCU_USBCLKCTL_USBHS1SEL` | `BIT(9)` | USBHS1 clock selection | \[743\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L743) |
| `RCU_USBCLKCTL_PLLUSBHS1PRESEL` | `BIT(11)` | PLLUSBHS1 clock source selection | \[744\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L744) |
| `RCU_USBCLKCTL_USBHS1SWEN` | `BIT(12)` | USBHS1 clock source selection enable | \[745\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L745) |
| `RCU_USBCLKCTL_USBHS148MSEL` | `BITS(13,14)` | USBHS1 48M clock source selection | \[746\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L746) |
| `RCU_USBCLKCTL_USBHS0PSC` | `BITS(16,18)` | USBHS0 clock prescaler selection | \[747\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L747) |
| `RCU_USBCLKCTL_USBHS1PSC` | `BITS(19,21)` | USBHS1 clock prescaler selection | \[748\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L748) |
| `RCU_PLLUSBCFG_PLLUSBHS0PREDV` | `BITS(0,3)` | the PLLUSBHS0PREDV clock prescaler | \[751\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L751) |
| `RCU_PLLUSBCFG_USBHS0DV` | `BITS(4,6)` | USBHS0 clock divider | \[752\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L752) |
| `RCU_PLLUSBCFG_PLLUSBHS0MF` | `BITS(8,14)` | the PLLUSBHS0 clock multiplication factor | \[753\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L753) |
| `RCU_PLLUSBCFG_PLLUSBHS1PREDV` | `BITS(16,19)` | the PLLUSBHS1PREDV clock prescaler | \[754\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L754) |
| `RCU_PLLUSBCFG_USBHS1DV` | `BITS(20,22)` | USBHS1 clock divider | \[755\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L755) |
| `RCU_PLLUSBCFG_PLLUSBHS1MF` | `BITS(24,30)` | the PLLUSBHS1 clock multiplication factor | \[756\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L756) |
| `RCU_ADDAPB2RST_CAN0RST` | `BIT(0)` | CAN0 reset | \[759\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L759) |
| `RCU_ADDAPB2RST_CAN1RST` | `BIT(1)` | CAN1 reset | \[760\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L760) |
| `RCU_ADDAPB2RST_CAN2RST` | `BIT(2)` | CAN2 reset | \[761\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L761) |
| `RCU_ADDAPB2EN_CAN0EN` | `BIT(0)` | CAN0 clock enable | \[764\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L764) |
| `RCU_ADDAPB2EN_CAN1EN` | `BIT(1)` | CAN1 clock enable | \[765\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L765) |
| `RCU_ADDAPB2EN_CAN2EN` | `BIT(2)` | CAN2 clock enable | \[766\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L766) |
| `RCU_ADDAPB2SPEN_CAN0SPEN` | `BIT(0)` | CAN0 clock enable when sleep mode | \[769\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L769) |
| `RCU_ADDAPB2SPEN_CAN1SPEN` | `BIT(1)` | CAN1 clock enable when sleep mode | \[770\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L770) |
| `RCU_ADDAPB2SPEN_CAN2SPEN` | `BIT(2)` | CAN2 clock enable when sleep mode | \[771\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L771) |
| `RCU_CFG5_SPI0SEL` | `BITS(0,2)` | SPI0 and I2S0 clock source selection | \[774\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L774) |
| `RCU_CFG5_SPI1SEL` | `BITS(4,6)` | SPI1 and I2S1 clock source selection | \[775\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L775) |
| `RCU_CFG5_SPI2SEL` | `BITS(8,10)` | SPI2 and I2S2 clock source selection | \[776\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L776) |
| `RCU_CFG5_SPI3SEL` | `BITS(12,14)` | SPI3 clock source selection | \[777\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L777) |
| `RCU_CFG5_SPI4SEL` | `BITS(16,18)` | SPI4 clock source selection | \[778\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L778) |
| `RCU_CFG5_SPI5SEL` | `BITS(20,22)` | SPI5 and I2S5 clock source selection | \[779\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L779) |
| `RCU_REGIDX_BIT(regidx, bitpos)` | `(((uint32_t)(regidx) << 6) \| (uint32_t)(bitpos))` | — | \[783\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L783) |
| `RCU_REG_VAL(periph)` | `(REG32(RCU + ((uint32_t)(periph) >> 6)))` | — | \[784\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L784) |
| `RCU_BIT_POS(val)` | `((uint32_t)(val) & 0x0000001FU)` | — | \[785\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L785) |
| `AHB1EN_REG_OFFSET` | `((uint32_t)0x00000030U)` | AHB1 enable register offset | \[789\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L789) |
| `AHB2EN_REG_OFFSET` | `((uint32_t)0x00000034U)` | AHB2 enable register offset | \[790\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L790) |
| `AHB3EN_REG_OFFSET` | `((uint32_t)0x00000038U)` | AHB3 enable register offset | \[791\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L791) |
| `AHB4EN_REG_OFFSET` | `((uint32_t)0x0000003CU)` | AHB4 enable register offset | \[792\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L792) |
| `APB1EN_REG_OFFSET` | `((uint32_t)0x00000040U)` | APB1 enable register offset | \[793\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L793) |
| `APB2EN_REG_OFFSET` | `((uint32_t)0x00000044U)` | APB2 enable register offset | \[794\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L794) |
| `APB3EN_REG_OFFSET` | `((uint32_t)0x00000048U)` | APB3 enable register offset | \[795\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L795) |
| `APB4EN_REG_OFFSET` | `((uint32_t)0x0000004CU)` | APB4 enable register offset | \[796\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L796) |
| `AHB1SPEN_REG_OFFSET` | `((uint32_t)0x00000050U)` | AHB1 sleep mode enable register offset | \[797\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L797) |
| `AHB2SPEN_REG_OFFSET` | `((uint32_t)0x00000054U)` | AHB2 sleep mode enable register offset | \[798\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L798) |
| `AHB3SPEN_REG_OFFSET` | `((uint32_t)0x00000058U)` | AHB3 sleep mode enable register offset | \[799\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L799) |
| `AHB4SPEN_REG_OFFSET` | `((uint32_t)0x0000005CU)` | AHB4 sleep mode enable register offset | \[800\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L800) |
| `APB1SPEN_REG_OFFSET` | `((uint32_t)0x00000060U)` | APB1 sleep mode enable register offset | \[801\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L801) |
| `APB2SPEN_REG_OFFSET` | `((uint32_t)0x00000064U)` | APB2 sleep mode enable register offset | \[802\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L802) |
| `APB3SPEN_REG_OFFSET` | `((uint32_t)0x00000068U)` | APB3 sleep mode enable register offset | \[803\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L803) |
| `APB4SPEN_REG_OFFSET` | `((uint32_t)0x0000006CU)` | APB4 sleep mode enable register offset | \[804\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L804) |
| `ADD_APB2EN_REG_OFFSET` | `((uint32_t)0x000000E4U)` | APB2 additional enable register offset | \[805\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L805) |
| `ADD_APB2SPEN_REG_OFFSET` | `((uint32_t)0x000000E8U)` | APB2 additional sleep mode enable register offset | \[806\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L806) |
| `AHB1RST_REG_OFFSET` | `((uint32_t)0x00000010U)` | AHB1 reset register offset | \[809\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L809) |
| `AHB2RST_REG_OFFSET` | `((uint32_t)0x00000014U)` | AHB2 reset register offset | \[810\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L810) |
| `AHB3RST_REG_OFFSET` | `((uint32_t)0x00000018U)` | AHB3 reset register offset | \[811\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L811) |
| `AHB4RST_REG_OFFSET` | `((uint32_t)0x0000001CU)` | AHB4 reset register offset | \[812\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L812) |
| `APB1RST_REG_OFFSET` | `((uint32_t)0x00000020U)` | APB1 reset register offset | \[813\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L813) |
| `APB2RST_REG_OFFSET` | `((uint32_t)0x00000024U)` | APB2 reset register offset | \[814\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L814) |
| `APB3RST_REG_OFFSET` | `((uint32_t)0x00000028U)` | APB3 reset register offset | \[815\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L815) |
| `APB4RST_REG_OFFSET` | `((uint32_t)0x0000002CU)` | APB4 reset register offset | \[816\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L816) |
| `ADD_APB2RST_REG_OFFSET` | `((uint32_t)0x000000E0U)` | APB2 additional reset register offset | \[817\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L817) |
| `RSTSCK_REG_OFFSET` | `((uint32_t)0x00000074U)` | reset source/clock register offset | \[818\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L818) |
| `CTL_REG_OFFSET` | `((uint32_t)0x00000000U)` | control register offset | \[821\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L821) |
| `BDCTL_REG_OFFSET` | `((uint32_t)0x00000070U)` | backup domain control register offset | \[822\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L822) |
| `ADDCTL0_REG_OFFSET` | `((uint32_t)0x000000C0U)` | additional clock control register 0 offset | \[823\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L823) |
| `ADDCTL1_REG_OFFSET` | `((uint32_t)0x000000C4U)` | additional clock control register 1 offset | \[824\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L824) |
| `INT_REG_OFFSET` | `((uint32_t)0x0000000CU)` | clock interrupt register offset | \[827\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L827) |
| `ADDINT_REG_OFFSET` | `((uint32_t)0x000000CCU)` | additional clock interrupt register offset | \[828\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L828) |
| `PLL0_REG_OFFSET` | `((uint32_t)0x00000004U)` | PLL0 register offset | \[831\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L831) |
| `CFG0_REG_OFFSET` | `((uint32_t)0x00000008U)` | clock configuration register 0 offset | \[832\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L832) |
| `PLL1_REG_OFFSET` | `((uint32_t)0x00000084U)` | PLL1 register offset | \[833\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L833) |
| `PLL2_REG_OFFSET` | `((uint32_t)0x00000088U)` | PLL2 register offset | \[834\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L834) |
| `CFG1_REG_OFFSET` | `((uint32_t)0x0000008CU)` | clock configuration register 1 offset | \[835\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L835) |
| `CFG2_REG_OFFSET` | `((uint32_t)0x00000090U)` | clock configuration register 2 offset | \[836\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L836) |
| `CFG3_REG_OFFSET` | `((uint32_t)0x00000094U)` | clock configuration register 3 offset | \[837\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L837) |
| `PLLALL_REG_OFFSET` | `((uint32_t)0x00000098U)` | PLL configuration register | \[838\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L838) |
| `PLL0FRA_REG_OFFSET` | `((uint32_t)0x0000009CU)` | PLL0 fraction configuration register | \[839\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L839) |
| `PLL1FRA_REG_OFFSET` | `((uint32_t)0x000000A0U)` | PLL1 fraction configuration register | \[840\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L840) |
| `PLL2FRA_REG_OFFSET` | `((uint32_t)0x000000A4U)` | PLL2 fraction configuration register | \[841\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L841) |
| `RCU_PLL0P` | `RCU_PLLADDCTL_PLL0PEN` | PLL0P divider output enable | \[1459\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1459) |
| `RCU_PLL0Q` | `RCU_PLLADDCTL_PLL0QEN` | PLL0Q divider output enable | \[1460\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1460) |
| `RCU_PLL0R` | `RCU_PLLADDCTL_PLL0REN` | PLL0R divider output enable | \[1461\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1461) |
| `RCU_PLL1P` | `RCU_PLLADDCTL_PLL1PEN` | PLL1P divider output enable | \[1462\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1462) |
| `RCU_PLL1Q` | `RCU_PLLADDCTL_PLL1QEN` | PLL1Q divider output enable | \[1463\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1463) |
| `RCU_PLL1R` | `RCU_PLLADDCTL_PLL1REN` | PLL1R divider output enable | \[1464\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1464) |
| `RCU_PLL2P` | `RCU_PLLADDCTL_PLL2PEN` | PLL2P divider output enable | \[1465\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1465) |
| `RCU_PLL2Q` | `RCU_PLLADDCTL_PLL2QEN` | PLL2Q divider output enable | \[1466\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1466) |
| `RCU_PLL2R` | `RCU_PLLADDCTL_PLL2REN` | PLL2R divider output enable | \[1467\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1467) |
| `CFG1_USART0SEL(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | — | \[1471\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1471) |
| `RCU_USARTSRC_APB` | `CFG1_USART0SEL(0)` | CK_USART select CK_APB | \[1472\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1472) |
| `RCU_USARTSRC_AHB` | `CFG1_USART0SEL(1)` | CK_USART select CK_AHB | \[1473\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1473) |
| `RCU_USARTSRC_LXTAL` | `CFG1_USART0SEL(2)` | CK_USART select CK_LXTAL | \[1474\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1474) |
| `RCU_USARTSRC_IRC64MDIV` | `CFG1_USART0SEL(3)` | CK_USART select CK_IRC16MDIV | \[1475\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1475) |
| `CFG3_I2C1SEL(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | — | \[1478\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1478) |
| `RCU_I2CSRC_APB1` | `CFG3_I2C1SEL(0)` | CK_I2C select CK_APB1 | \[1479\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1479) |
| `RCU_I2CSRC_PLL2R` | `CFG3_I2C1SEL(1)` | CK_I2C select CK_PLL2R | \[1480\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1480) |
| `RCU_I2CSRC_IRC64MDIV` | `CFG3_I2C1SEL(2)` | CK_I2C select CK_IRC64MDIV | \[1481\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1481) |
| `RCU_I2CSRC_LPIRC4M` | `CFG3_I2C1SEL(3)` | CK_I2C select CK_LPIRC4M | \[1482\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1482) |
| `CFG1_CAN0SEL(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | — | \[1485\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1485) |
| `RCU_CANSRC_HXTAL` | `CFG1_CAN0SEL(0)` | CK_CAN select CK_HXTAL | \[1486\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1486) |
| `RCU_CANSRC_APB2` | `CFG1_CAN0SEL(1)` | CK_CAN select CK_APB2 | \[1487\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1487) |
| `RCU_CANSRC_APB2_DIV2` | `CFG1_CAN0SEL(2)` | CK_CAN select CK_APB2/2 | \[1488\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1488) |
| `RCU_CANSRC_IRC64MDIV` | `CFG1_CAN0SEL(3)` | CK_CAN select CK_IRC64MDIV | \[1489\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1489) |
| `CFG1_RSPDIFSEL(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | — | \[1493\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1493) |
| `RCU_RSPDIFSRC_PLL0Q` | `CFG1_RSPDIFSEL(0)` | CK_RSPDIF select CK_PLL0Q | \[1494\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1494) |
| `RCU_RSPDIFSRC_PLL1R` | `CFG1_RSPDIFSEL(1)` | CK_RSPDIF select CK_PLL1R | \[1495\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1495) |
| `RCU_RSPDIFSRC_PLL2R` | `CFG1_RSPDIFSEL(2)` | CK_RSPDIF select CK_PLL2R | \[1496\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1496) |
| `RCU_RSPDIFSRC_IRC64MDIV` | `CFG1_RSPDIFSEL(3)` | CK_RSPDIF select CK_IRC64MDIV | \[1497\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1497) |
| `CFG4_EXMCSEL(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | — | \[1501\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1501) |
| `RCU_EXMCSRC_AHB` | `CFG4_EXMCSEL(0)` | CK_EXMC select CK_AHB | \[1502\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1502) |
| `RCU_EXMCSRC_PLL0Q` | `CFG4_EXMCSEL(1)` | CK_EXMC select CK_PLL0Q | \[1503\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1503) |
| `RCU_EXMCSRC_PLL1R` | `CFG4_EXMCSEL(2)` | CK_EXMC select CK_PLL1R | \[1504\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1504) |
| `RCU_EXMCSRC_PER` | `CFG4_EXMCSEL(3)` | CK_EXMC select CK_PER | \[1505\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1505) |
| `CFG5_SPI0SEL(regval)` | `(BITS(0,2) & ((uint32_t)(regval) << 0U))` | — | \[1508\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1508) |
| `RCU_SPISRC_PLL0Q` | `CFG5_SPI0SEL(0)` | CK_SPI select CK_PLL0Q | \[1509\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1509) |
| `RCU_SPISRC_PLL1P` | `CFG5_SPI0SEL(1)` | CK_SPI select CK_PLL1P | \[1510\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1510) |
| `RCU_SPISRC_PLL2P` | `CFG5_SPI0SEL(2)` | CK_SPI select CK_PLL2P | \[1511\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1511) |
| `RCU_SPISRC_I2S_CKIN` | `CFG5_SPI0SEL(3)` | CK_SPI select I2S_CKIN | \[1512\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1512) |
| `RCU_SPISRC_PER` | `CFG5_SPI0SEL(4)` | CK_SPI select CK_PER | \[1513\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1513) |
| `CFG5_SPI3SEL(regval)` | `(BITS(12,14) & ((uint32_t)(regval) << 12U))` | — | \[1516\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1516) |
| `RCU_SPISRC_APB2` | `CFG5_SPI3SEL(0)` | CK_SPI select CK_APB2 | \[1517\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1517) |
| `RCU_SPISRC_PLL1Q` | `CFG5_SPI3SEL(1)` | CK_SPI select CK_PLL1Q | \[1518\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1518) |
| `RCU_SPISRC_PLL2Q` | `CFG5_SPI3SEL(2)` | CK_SPI select CK_PLL2Q | \[1519\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1519) |
| `RCU_SPISRC_IRC64MDIV` | `CFG5_SPI3SEL(3)` | CK_SPI select CK_IRC64MDIV | \[1520\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1520) |
| `RCU_SPISRC_LPIRC4M` | `CFG5_SPI3SEL(4)` | CK_SPI select CK_LPIRC4M | \[1521\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1521) |
| `RCU_SPISRC_HXTAL` | `CFG5_SPI3SEL(5)` | CK_SPI select CK_HXTAL | \[1522\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1522) |
| `RCU_SPI5SRC_I2S_CKIN` | `CFG5_SPI3SEL(6)` | CK_SPI select I2S_CKIN | \[1523\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1523) |
| `RCU_SDIO0SRC_PLL0Q` | `(uint32_t)(0X00000000U)` | CK_SDIO0 select CK_PLL0Q | \[1527\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1527) |
| `RCU_SDIO0SRC_PLL1R` | `RCU_CFG4_SDIO0SEL` | CK_SDIO0 select CK_PLL1R | \[1528\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1528) |
| `RCU_SDIO1SRC_PLL0Q` | `(uint32_t)(0X00000000U)` | CK_SDIO1 select CK_PLL0Q | \[1529\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1529) |
| `RCU_SDIO1SRC_PLL1R` | `RCU_CFG3_SDIO1SEL` | CK_SDIO1 select CK_PLL1R | \[1530\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1530) |
| `RCU_DSPWUSSEL_IRC64MDIV` | `(uint32_t)(0X00000000U)` | CK_IRC64MDIV is selected as wake up system clock from deep-sleep mode | \[1534\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1534) |
| `RCU_DSPWUSSEL_LPIRC4M` | `RCU_CFG3_DSPWUSSEL` | CK_LPIRC4M is selected as wake up system clock from deep-sleep mode | \[1535\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1535) |
| `CFG3_ADC0SEL(regval)` | `(BITS(26,27) & ((uint32_t)(regval) << 26U))` | — | \[1538\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1538) |
| `RCU_ADCSRC_PLL1P` | `CFG3_ADC0SEL(0)` | CK_ADC select CK_PLL1P | \[1539\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1539) |
| `RCU_ADCSRC_PLL2R` | `CFG3_ADC0SEL(1)` | CK_ADC select CK_PLL2R | \[1540\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1540) |
| `RCU_ADCSRC_PER` | `CFG3_ADC0SEL(2)` | CK_ADC select CK_PER | \[1541\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1541) |
| `CFG2_HPDFASEL(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | — | \[1545\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1545) |
| `RCU_HPDFASRC_PLL0Q` | `CFG2_HPDFASEL(0)` | CK_HPDFAUDIO select CK_PLL0Q | \[1546\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1546) |
| `RCU_HPDFASRC_PLL1P` | `CFG2_HPDFASEL(1)` | CK_HPDFAUDIO select CK_PLL1P | \[1547\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1547) |
| `RCU_HPDFASRC_PLL2P` | `CFG2_HPDFASEL(2)` | CK_HPDFAUDIO select CK_PLL2P | \[1548\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1548) |
| `RCU_HPDFASRC_I2S_CKIN` | `CFG2_HPDFASEL(3)` | CK_HPDFAUDIO select I2S_CKIN | \[1549\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1549) |
| `RCU_HPDFASRC_PER` | `CFG2_HPDFASEL(4)` | CK_HPDFAUDIO select CK_PER | \[1550\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1550) |
| `CFG2_SAI0SEL(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | — | \[1555\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1555) |
| `RCU_SAISRC_PLL0Q` | `CFG2_SAI0SEL(0)` | CK_SAI0/1 select CK_PLL0Q | \[1556\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1556) |
| `RCU_SAISRC_PLL1P` | `CFG2_SAI0SEL(1)` | CK_SAI0/1 select CK_PLL1P | \[1557\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1557) |
| `RCU_SAISRC_PLL2P` | `CFG2_SAI0SEL(2)` | CK_SAI0/1 select CK_PLL2P | \[1558\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1558) |
| `RCU_SAISRC_I2S_CKIN` | `CFG2_SAI0SEL(3)` | CK_SAI0/1 select I2S_CKIN | \[1559\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1559) |
| `RCU_SAISRC_PER` | `CFG2_SAI0SEL(4)` | CK_SAI0/1 select CK_PER | \[1560\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1560) |
| `CFG2_SAI2B0SEL(regval)` | `(BITS(24,26) & ((uint32_t)(regval) << 24U))` | — | \[1563\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1563) |
| `RCU_SAI2BSRC_PLL0Q` | `CFG2_SAI2B0SEL(0)` | SAI2 block0/1 select CK_PLL0Q | \[1564\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1564) |
| `RCU_SAI2BSRC_PLL1P` | `CFG2_SAI2B0SEL(1)` | SAI2 block0/1 select CK_PLL1P | \[1565\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1565) |
| `RCU_SAI2BSRC_PLL2P` | `CFG2_SAI2B0SEL(2)` | SAI2 block0/1 select CK_PLL2P | \[1566\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1566) |
| `RCU_SAI2BSRC_I2S_CKIN` | `CFG2_SAI2B0SEL(3)` | SAI2 block0/1 select I2S_CKIN | \[1567\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1567) |
| `RCU_SAI2BSRC_PER` | `CFG2_SAI2B0SEL(4)` | SAI2 block0/1 select CK_PER | \[1568\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1568) |
| `RCU_SAI2BSRC_RSPDIF_SYMB` | `CFG2_SAI2B0SEL(5)` | SAI2 block0/1 select CK_RSPDIF_SYMB | \[1569\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1569) |
| `RCU_HPDFSRC_APB2` | `(uint32_t)(0X00000000U)` | CK_HPDF select CK_APB2 | \[1573\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1573) |
| `RCU_HPDFSRC_AHB` | `RCU_CFG1_HPDFSEL` | CK_HPDF select CK_AHB | \[1574\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1574) |
| `CFG1_PERSEL(regval)` | `(BITS(14,15) & ((uint32_t)(regval) << 14U))` | — | \[1577\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1577) |
| `RCU_PERSRC_IRC64MDIV` | `CFG1_PERSEL(0)` | CK_PER select CK_IRC64MDIV | \[1578\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1578) |
| `RCU_PERSRC_LPIRC4M` | `CFG1_PERSEL(1)` | CK_PER select CK_LPIRC4M | \[1579\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1579) |
| `RCU_PERSRC_HXTAL` | `CFG1_PERSEL(2)` | CK_PER select CK_HXTAL | \[1580\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1580) |
| `CFG0_SCS(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | — | \[1583\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1583) |
| `RCU_CKSYSSRC_IRC64MDIV` | `CFG0_SCS(0)` | system clock source select IRC64MDIV | \[1584\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1584) |
| `RCU_CKSYSSRC_HXTAL` | `CFG0_SCS(1)` | system clock source select HXTAL | \[1585\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1585) |
| `RCU_CKSYSSRC_LPIRC4M` | `CFG0_SCS(2)` | system clock source select LPIRC4M | \[1586\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1586) |
| `RCU_CKSYSSRC_PLL0P` | `CFG0_SCS(3)` | system clock source select PLL0P | \[1587\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1587) |
| `CFG0_SCSS(regval)` | `(BITS(2,3) & ((uint32_t)(regval) << 2U))` | — | \[1590\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1590) |
| `RCU_SCSS_IRC64MDIV` | `CFG0_SCSS(0)` | system clock source select CK_IRC64MDIV | \[1591\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1591) |
| `RCU_SCSS_HXTAL` | `CFG0_SCSS(1)` | system clock source select CK_HXTAL | \[1592\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1592) |
| `RCU_SCSS_LPIRC4M` | `CFG0_SCSS(2)` | system clock source select CK_LPIRC4M | \[1593\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1593) |
| `RCU_SCSS_PLL0P` | `CFG0_SCSS(3)` | system clock source select CK_PLL0P | \[1594\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1594) |
| `ADDCTL1_IRC64MDIV(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[1597\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1597) |
| `RCU_IRC64M_DIV1` | `ADDCTL1_IRC64MDIV(0)` | CK_IRC64MDIV is CK_IRC64M / 1 | \[1598\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1598) |
| `RCU_IRC64M_DIV2` | `ADDCTL1_IRC64MDIV(1)` | CK_IRC64MDIV is CK_IRC64M / 2 | \[1599\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1599) |
| `RCU_IRC64M_DIV4` | `ADDCTL1_IRC64MDIV(2)` | CK_IRC64MDIV is CK_IRC64M / 4 | \[1600\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1600) |
| `RCU_IRC64M_DIV8` | `ADDCTL1_IRC64MDIV(3)` | CK_IRC64MDIV is CK_IRC64M / 8 | \[1601\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1601) |
| `CFG0_AHBPSC(regval)` | `(BITS(4,7) & ((uint32_t)(regval) << 4U))` | — | \[1604\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1604) |
| `RCU_AHB_CKSYS_DIV1` | `CFG0_AHBPSC(0)` | AHB prescaler select CK_SYS | \[1605\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1605) |
| `RCU_AHB_CKSYS_DIV2` | `CFG0_AHBPSC(8)` | AHB prescaler select CK_SYS / 2 | \[1606\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1606) |
| `RCU_AHB_CKSYS_DIV4` | `CFG0_AHBPSC(9)` | AHB prescaler select CK_SYS / 4 | \[1607\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1607) |
| `RCU_AHB_CKSYS_DIV8` | `CFG0_AHBPSC(10)` | AHB prescaler select CK_SYS / 8 | \[1608\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1608) |
| `RCU_AHB_CKSYS_DIV16` | `CFG0_AHBPSC(11)` | AHB prescaler select CK_SYS / 16 | \[1609\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1609) |
| `RCU_AHB_CKSYS_DIV64` | `CFG0_AHBPSC(12)` | AHB prescaler select CK_SYS / 64 | \[1610\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1610) |
| `RCU_AHB_CKSYS_DIV128` | `CFG0_AHBPSC(13)` | AHB prescaler select CK_SYS / 128 | \[1611\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1611) |
| `RCU_AHB_CKSYS_DIV256` | `CFG0_AHBPSC(14)` | AHB prescaler select CK_SYS / 256 | \[1612\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1612) |
| `RCU_AHB_CKSYS_DIV512` | `CFG0_AHBPSC(15)` | AHB prescaler select CK_SYS / 512 | \[1613\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1613) |
| `CFG0_APB1PSC(regval)` | `(BITS(10,12) & ((uint32_t)(regval) << 10U))` | — | \[1616\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1616) |
| `RCU_APB1_CKAHB_DIV1` | `CFG0_APB1PSC(0)` | APB1 prescaler select CK_AHB | \[1617\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1617) |
| `RCU_APB1_CKAHB_DIV2` | `CFG0_APB1PSC(4)` | APB1 prescaler select CK_AHB / 2 | \[1618\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1618) |
| `RCU_APB1_CKAHB_DIV4` | `CFG0_APB1PSC(5)` | APB1 prescaler select CK_AHB / 4 | \[1619\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1619) |
| `RCU_APB1_CKAHB_DIV8` | `CFG0_APB1PSC(6)` | APB1 prescaler select CK_AHB / 8 | \[1620\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1620) |
| `RCU_APB1_CKAHB_DIV16` | `CFG0_APB1PSC(7)` | APB1 prescaler select CK_AHB / 16 | \[1621\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1621) |
| `CFG0_APB2PSC(regval)` | `(BITS(13,15) & ((uint32_t)(regval) << 13U))` | — | \[1624\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1624) |
| `RCU_APB2_CKAHB_DIV1` | `CFG0_APB2PSC(0)` | APB2 prescaler select CK_AHB | \[1625\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1625) |
| `RCU_APB2_CKAHB_DIV2` | `CFG0_APB2PSC(4)` | APB2 prescaler select CK_AHB / 2 | \[1626\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1626) |
| `RCU_APB2_CKAHB_DIV4` | `CFG0_APB2PSC(5)` | APB2 prescaler select CK_AHB / 4 | \[1627\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1627) |
| `RCU_APB2_CKAHB_DIV8` | `CFG0_APB2PSC(6)` | APB2 prescaler select CK_AHB / 8 | \[1628\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1628) |
| `RCU_APB2_CKAHB_DIV16` | `CFG0_APB2PSC(7)` | APB2 prescaler select CK_AHB / 16 | \[1629\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1629) |
| `CFG0_APB3PSC(regval)` | `(BITS(27,29) & ((uint32_t)(regval) << 27U))` | — | \[1632\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1632) |
| `RCU_APB3_CKAHB_DIV1` | `CFG0_APB3PSC(0)` | APB3 prescaler select CK_AHB | \[1633\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1633) |
| `RCU_APB3_CKAHB_DIV2` | `CFG0_APB3PSC(4)` | APB3 prescaler select CK_AHB / 2 | \[1634\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1634) |
| `RCU_APB3_CKAHB_DIV4` | `CFG0_APB3PSC(5)` | APB3 prescaler select CK_AHB / 4 | \[1635\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1635) |
| `RCU_APB3_CKAHB_DIV8` | `CFG0_APB3PSC(6)` | APB3 prescaler select CK_AHB / 8 | \[1636\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1636) |
| `RCU_APB3_CKAHB_DIV16` | `CFG0_APB3PSC(7)` | APB3 prescaler select CK_AHB / 16 | \[1637\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1637) |
| `CFG0_APB4PSC(regval)` | `(BITS(24,26) & ((uint32_t)(regval) << 24U))` | — | \[1640\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1640) |
| `RCU_APB4_CKAHB_DIV1` | `CFG0_APB4PSC(0)` | APB4 prescaler select CK_AHB | \[1641\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1641) |
| `RCU_APB4_CKAHB_DIV2` | `CFG0_APB4PSC(4)` | APB4 prescaler select CK_AHB / 2 | \[1642\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1642) |
| `RCU_APB4_CKAHB_DIV4` | `CFG0_APB4PSC(5)` | APB4 prescaler select CK_AHB / 4 | \[1643\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1643) |
| `RCU_APB4_CKAHB_DIV8` | `CFG0_APB4PSC(6)` | APB4 prescaler select CK_AHB / 8 | \[1644\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1644) |
| `RCU_APB4_CKAHB_DIV16` | `CFG0_APB4PSC(7)` | APB4 prescaler select CK_AHB / 16 | \[1645\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1645) |
| `CFG0_RTCDIV(regval)` | `(BITS(16,21) & ((uint32_t)(regval) << 16U))` | — | \[1648\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1648) |
| `RCU_RTC_HXTAL_NONE` | `CFG0_RTCDIV(0)` | no clock for RTC | \[1649\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1649) |
| `RCU_RTC_HXTAL_DIV2` | `CFG0_RTCDIV(2)` | RTCDIV clock select CK_HXTAL / 2 | \[1650\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1650) |
| `RCU_RTC_HXTAL_DIV3` | `CFG0_RTCDIV(3)` | RTCDIV clock select CK_HXTAL / 3 | \[1651\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1651) |
| `RCU_RTC_HXTAL_DIV4` | `CFG0_RTCDIV(4)` | RTCDIV clock select CK_HXTAL / 4 | \[1652\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1652) |
| `RCU_RTC_HXTAL_DIV5` | `CFG0_RTCDIV(5)` | RTCDIV clock select CK_HXTAL / 5 | \[1653\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1653) |
| `RCU_RTC_HXTAL_DIV6` | `CFG0_RTCDIV(6)` | RTCDIV clock select CK_HXTAL / 6 | \[1654\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1654) |
| `RCU_RTC_HXTAL_DIV7` | `CFG0_RTCDIV(7)` | RTCDIV clock select CK_HXTAL / 7 | \[1655\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1655) |
| `RCU_RTC_HXTAL_DIV8` | `CFG0_RTCDIV(8)` | RTCDIV clock select CK_HXTAL / 8 | \[1656\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1656) |
| `RCU_RTC_HXTAL_DIV9` | `CFG0_RTCDIV(9)` | RTCDIV clock select CK_HXTAL / 9 | \[1657\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1657) |
| `RCU_RTC_HXTAL_DIV10` | `CFG0_RTCDIV(10)` | RTCDIV clock select CK_HXTAL / 10 | \[1658\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1658) |
| `RCU_RTC_HXTAL_DIV11` | `CFG0_RTCDIV(11)` | RTCDIV clock select CK_HXTAL / 11 | \[1659\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1659) |
| `RCU_RTC_HXTAL_DIV12` | `CFG0_RTCDIV(12)` | RTCDIV clock select CK_HXTAL / 12 | \[1660\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1660) |
| `RCU_RTC_HXTAL_DIV13` | `CFG0_RTCDIV(13)` | RTCDIV clock select CK_HXTAL / 13 | \[1661\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1661) |
| `RCU_RTC_HXTAL_DIV14` | `CFG0_RTCDIV(14)` | RTCDIV clock select CK_HXTAL / 14 | \[1662\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1662) |
| `RCU_RTC_HXTAL_DIV15` | `CFG0_RTCDIV(15)` | RTCDIV clock select CK_HXTAL / 15 | \[1663\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1663) |
| `RCU_RTC_HXTAL_DIV16` | `CFG0_RTCDIV(16)` | RTCDIV clock select CK_HXTAL / 16 | \[1664\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1664) |
| `RCU_RTC_HXTAL_DIV17` | `CFG0_RTCDIV(17)` | RTCDIV clock select CK_HXTAL / 17 | \[1665\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1665) |
| `RCU_RTC_HXTAL_DIV18` | `CFG0_RTCDIV(18)` | RTCDIV clock select CK_HXTAL / 18 | \[1666\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1666) |
| `RCU_RTC_HXTAL_DIV19` | `CFG0_RTCDIV(19)` | RTCDIV clock select CK_HXTAL / 19 | \[1667\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1667) |
| `RCU_RTC_HXTAL_DIV20` | `CFG0_RTCDIV(20)` | RTCDIV clock select CK_HXTAL / 20 | \[1668\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1668) |
| `RCU_RTC_HXTAL_DIV21` | `CFG0_RTCDIV(21)` | RTCDIV clock select CK_HXTAL / 21 | \[1669\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1669) |
| `RCU_RTC_HXTAL_DIV22` | `CFG0_RTCDIV(22)` | RTCDIV clock select CK_HXTAL / 22 | \[1670\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1670) |
| `RCU_RTC_HXTAL_DIV23` | `CFG0_RTCDIV(23)` | RTCDIV clock select CK_HXTAL / 23 | \[1671\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1671) |
| `RCU_RTC_HXTAL_DIV24` | `CFG0_RTCDIV(24)` | RTCDIV clock select CK_HXTAL / 24 | \[1672\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1672) |
| `RCU_RTC_HXTAL_DIV25` | `CFG0_RTCDIV(25)` | RTCDIV clock select CK_HXTAL / 25 | \[1673\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1673) |
| `RCU_RTC_HXTAL_DIV26` | `CFG0_RTCDIV(26)` | RTCDIV clock select CK_HXTAL / 26 | \[1674\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1674) |
| `RCU_RTC_HXTAL_DIV27` | `CFG0_RTCDIV(27)` | RTCDIV clock select CK_HXTAL / 27 | \[1675\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1675) |
| `RCU_RTC_HXTAL_DIV28` | `CFG0_RTCDIV(28)` | RTCDIV clock select CK_HXTAL / 28 | \[1676\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1676) |
| `RCU_RTC_HXTAL_DIV29` | `CFG0_RTCDIV(29)` | RTCDIV clock select CK_HXTAL / 29 | \[1677\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1677) |
| `RCU_RTC_HXTAL_DIV30` | `CFG0_RTCDIV(30)` | RTCDIV clock select CK_HXTAL / 30 | \[1678\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1678) |
| `RCU_RTC_HXTAL_DIV31` | `CFG0_RTCDIV(31)` | RTCDIV clock select CK_HXTAL / 31 | \[1679\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1679) |
| `RCU_RTC_HXTAL_DIV32` | `CFG0_RTCDIV(32)` | RTCDIV clock select CK_HXTAL / 32 | \[1680\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1680) |
| `RCU_RTC_HXTAL_DIV33` | `CFG0_RTCDIV(33)` | RTCDIV clock select CK_HXTAL / 33 | \[1681\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1681) |
| `RCU_RTC_HXTAL_DIV34` | `CFG0_RTCDIV(34)` | RTCDIV clock select CK_HXTAL / 34 | \[1682\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1682) |
| `RCU_RTC_HXTAL_DIV35` | `CFG0_RTCDIV(35)` | RTCDIV clock select CK_HXTAL / 35 | \[1683\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1683) |
| `RCU_RTC_HXTAL_DIV36` | `CFG0_RTCDIV(36)` | RTCDIV clock select CK_HXTAL / 36 | \[1684\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1684) |
| `RCU_RTC_HXTAL_DIV37` | `CFG0_RTCDIV(37)` | RTCDIV clock select CK_HXTAL / 37 | \[1685\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1685) |
| `RCU_RTC_HXTAL_DIV38` | `CFG0_RTCDIV(38)` | RTCDIV clock select CK_HXTAL / 38 | \[1686\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1686) |
| `RCU_RTC_HXTAL_DIV39` | `CFG0_RTCDIV(39)` | RTCDIV clock select CK_HXTAL / 39 | \[1687\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1687) |
| `RCU_RTC_HXTAL_DIV40` | `CFG0_RTCDIV(40)` | RTCDIV clock select CK_HXTAL / 40 | \[1688\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1688) |
| `RCU_RTC_HXTAL_DIV41` | `CFG0_RTCDIV(41)` | RTCDIV clock select CK_HXTAL / 41 | \[1689\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1689) |
| `RCU_RTC_HXTAL_DIV42` | `CFG0_RTCDIV(42)` | RTCDIV clock select CK_HXTAL / 42 | \[1690\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1690) |
| `RCU_RTC_HXTAL_DIV43` | `CFG0_RTCDIV(43)` | RTCDIV clock select CK_HXTAL / 43 | \[1691\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1691) |
| `RCU_RTC_HXTAL_DIV44` | `CFG0_RTCDIV(44)` | RTCDIV clock select CK_HXTAL / 44 | \[1692\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1692) |
| `RCU_RTC_HXTAL_DIV45` | `CFG0_RTCDIV(45)` | RTCDIV clock select CK_HXTAL / 45 | \[1693\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1693) |
| `RCU_RTC_HXTAL_DIV46` | `CFG0_RTCDIV(46)` | RTCDIV clock select CK_HXTAL / 46 | \[1694\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1694) |
| `RCU_RTC_HXTAL_DIV47` | `CFG0_RTCDIV(47)` | RTCDIV clock select CK_HXTAL / 47 | \[1695\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1695) |
| `RCU_RTC_HXTAL_DIV48` | `CFG0_RTCDIV(48)` | RTCDIV clock select CK_HXTAL / 48 | \[1696\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1696) |
| `RCU_RTC_HXTAL_DIV49` | `CFG0_RTCDIV(49)` | RTCDIV clock select CK_HXTAL / 49 | \[1697\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1697) |
| `RCU_RTC_HXTAL_DIV50` | `CFG0_RTCDIV(50)` | RTCDIV clock select CK_HXTAL / 50 | \[1698\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1698) |
| `RCU_RTC_HXTAL_DIV51` | `CFG0_RTCDIV(51)` | RTCDIV clock select CK_HXTAL / 51 | \[1699\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1699) |
| `RCU_RTC_HXTAL_DIV52` | `CFG0_RTCDIV(52)` | RTCDIV clock select CK_HXTAL / 52 | \[1700\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1700) |
| `RCU_RTC_HXTAL_DIV53` | `CFG0_RTCDIV(53)` | RTCDIV clock select CK_HXTAL / 53 | \[1701\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1701) |
| `RCU_RTC_HXTAL_DIV54` | `CFG0_RTCDIV(54)` | RTCDIV clock select CK_HXTAL / 54 | \[1702\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1702) |
| `RCU_RTC_HXTAL_DIV55` | `CFG0_RTCDIV(55)` | RTCDIV clock select CK_HXTAL / 55 | \[1703\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1703) |
| `RCU_RTC_HXTAL_DIV56` | `CFG0_RTCDIV(56)` | RTCDIV clock select CK_HXTAL / 56 | \[1704\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1704) |
| `RCU_RTC_HXTAL_DIV57` | `CFG0_RTCDIV(57)` | RTCDIV clock select CK_HXTAL / 57 | \[1705\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1705) |
| `RCU_RTC_HXTAL_DIV58` | `CFG0_RTCDIV(58)` | RTCDIV clock select CK_HXTAL / 58 | \[1706\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1706) |
| `RCU_RTC_HXTAL_DIV59` | `CFG0_RTCDIV(59)` | RTCDIV clock select CK_HXTAL / 59 | \[1707\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1707) |
| `RCU_RTC_HXTAL_DIV60` | `CFG0_RTCDIV(60)` | RTCDIV clock select CK_HXTAL / 60 | \[1708\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1708) |
| `RCU_RTC_HXTAL_DIV61` | `CFG0_RTCDIV(61)` | RTCDIV clock select CK_HXTAL / 61 | \[1709\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1709) |
| `RCU_RTC_HXTAL_DIV62` | `CFG0_RTCDIV(62)` | RTCDIV clock select CK_HXTAL / 62 | \[1710\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1710) |
| `RCU_RTC_HXTAL_DIV63` | `CFG0_RTCDIV(63)` | RTCDIV clock select CK_HXTAL / 63 | \[1711\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1711) |
| `CFG2_CKOUT0DIV(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0U))` | — | \[1714\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1714) |
| `RCU_CKOUT0_DIV1` | `CFG2_CKOUT0DIV(1)` | CK_OUT0 is divided by 1 | \[1715\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1715) |
| `RCU_CKOUT0_DIV2` | `CFG2_CKOUT0DIV(2)` | CK_OUT0 is divided by 2 | \[1716\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1716) |
| `RCU_CKOUT0_DIV3` | `CFG2_CKOUT0DIV(3)` | CK_OUT0 is divided by 3 | \[1717\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1717) |
| `RCU_CKOUT0_DIV4` | `CFG2_CKOUT0DIV(4)` | CK_OUT0 is divided by 4 | \[1718\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1718) |
| `RCU_CKOUT0_DIV5` | `CFG2_CKOUT0DIV(5)` | CK_OUT0 is divided by 5 | \[1719\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1719) |
| `RCU_CKOUT0_DIV6` | `CFG2_CKOUT0DIV(6)` | CK_OUT0 is divided by 6 | \[1720\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1720) |
| `RCU_CKOUT0_DIV7` | `CFG2_CKOUT0DIV(7)` | CK_OUT0 is divided by 7 | \[1721\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1721) |
| `RCU_CKOUT0_DIV8` | `CFG2_CKOUT0DIV(8)` | CK_OUT0 is divided by 8 | \[1722\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1722) |
| `RCU_CKOUT0_DIV9` | `CFG2_CKOUT0DIV(9)` | CK_OUT0 is divided by 9 | \[1723\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1723) |
| `RCU_CKOUT0_DIV10` | `CFG2_CKOUT0DIV(10)` | CK_OUT0 is divided by 10 | \[1724\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1724) |
| `RCU_CKOUT0_DIV11` | `CFG2_CKOUT0DIV(11)` | CK_OUT0 is divided by 11 | \[1725\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1725) |
| `RCU_CKOUT0_DIV12` | `CFG2_CKOUT0DIV(12)` | CK_OUT0 is divided by 12 | \[1726\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1726) |
| `RCU_CKOUT0_DIV13` | `CFG2_CKOUT0DIV(13)` | CK_OUT0 is divided by 13 | \[1727\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1727) |
| `RCU_CKOUT0_DIV14` | `CFG2_CKOUT0DIV(14)` | CK_OUT0 is divided by 14 | \[1728\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1728) |
| `RCU_CKOUT0_DIV15` | `CFG2_CKOUT0DIV(15)` | CK_OUT0 is divided by 15 | \[1729\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1729) |
| `CFG2_CKOUT0SEL(regval)` | `(BITS(4,6) & ((uint32_t)(regval) << 4U))` | — | \[1732\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1732) |
| `RCU_CKOUT0SRC_IRC64MDIV` | `CFG2_CKOUT0SEL(0)` | internal 64MDIV RC oscillator clock selected | \[1733\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1733) |
| `RCU_CKOUT0SRC_LXTAL` | `CFG2_CKOUT0SEL(1)` | low speed crystal oscillator clock (LXTAL) selected | \[1734\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1734) |
| `RCU_CKOUT0SRC_HXTAL` | `CFG2_CKOUT0SEL(2)` | high speed crystal oscillator clock (HXTAL) selected | \[1735\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1735) |
| `RCU_CKOUT0SRC_PLL0P` | `CFG2_CKOUT0SEL(3)` | CK_PLL0P clock selected | \[1736\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1736) |
| `RCU_CKOUT0SRC_IRC48M` | `CFG2_CKOUT0SEL(4)` | CK_IRC48M clock selected | \[1737\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1737) |
| `RCU_CKOUT0SRC_PER` | `CFG2_CKOUT0SEL(5)` | CK_PER clock selected | \[1738\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1738) |
| `RCU_CKOUT0SRC_USBHS060M` | `CFG2_CKOUT0SEL(6)` | USBHS0 60M clock selected | \[1739\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1739) |
| `RCU_CKOUT0SRC_USBHS160M` | `CFG2_CKOUT0SEL(7)` | USBHS1 60M clock selected | \[1740\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1740) |
| `CFG2_CKOUT1DIV(regval)` | `(BITS(8,11) & ((uint32_t)(regval) << 8U))` | — | \[1743\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1743) |
| `RCU_CKOUT1_DIV1` | `CFG2_CKOUT1DIV(1)` | CK_OUT1 is divided by 1 | \[1744\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1744) |
| `RCU_CKOUT1_DIV2` | `CFG2_CKOUT1DIV(2)` | CK_OUT1 is divided by 2 | \[1745\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1745) |
| `RCU_CKOUT1_DIV3` | `CFG2_CKOUT1DIV(3)` | CK_OUT1 is divided by 3 | \[1746\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1746) |
| `RCU_CKOUT1_DIV4` | `CFG2_CKOUT1DIV(4)` | CK_OUT1 is divided by 4 | \[1747\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1747) |
| `RCU_CKOUT1_DIV5` | `CFG2_CKOUT1DIV(5)` | CK_OUT1 is divided by 5 | \[1748\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1748) |
| `RCU_CKOUT1_DIV6` | `CFG2_CKOUT1DIV(6)` | CK_OUT1 is divided by 6 | \[1749\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1749) |
| `RCU_CKOUT1_DIV7` | `CFG2_CKOUT1DIV(7)` | CK_OUT1 is divided by 7 | \[1750\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1750) |
| `RCU_CKOUT1_DIV8` | `CFG2_CKOUT1DIV(8)` | CK_OUT1 is divided by 8 | \[1751\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1751) |
| `RCU_CKOUT1_DIV9` | `CFG2_CKOUT1DIV(9)` | CK_OUT1 is divided by 9 | \[1752\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1752) |
| `RCU_CKOUT1_DIV10` | `CFG2_CKOUT1DIV(10)` | CK_OUT1 is divided by 10 | \[1753\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1753) |
| `RCU_CKOUT1_DIV11` | `CFG2_CKOUT1DIV(11)` | CK_OUT1 is divided by 11 | \[1754\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1754) |
| `RCU_CKOUT1_DIV12` | `CFG2_CKOUT1DIV(12)` | CK_OUT1 is divided by 12 | \[1755\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1755) |
| `RCU_CKOUT1_DIV13` | `CFG2_CKOUT1DIV(13)` | CK_OUT1 is divided by 13 | \[1756\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1756) |
| `RCU_CKOUT1_DIV14` | `CFG2_CKOUT1DIV(14)` | CK_OUT1 is divided by 14 | \[1757\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1757) |
| `RCU_CKOUT1_DIV15` | `CFG2_CKOUT1DIV(15)` | CK_OUT1 is divided by 15 | \[1758\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1758) |
| `CFG2_CKOUT1SEL(regval)` | `(BITS(12,14) & ((uint32_t)(regval) << 12U))` | — | \[1761\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1761) |
| `RCU_CKOUT1SRC_SYSTEMCLOCK` | `CFG2_CKOUT1SEL(0)` | system clock selected | \[1762\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1762) |
| `RCU_CKOUT1SRC_PLL1R` | `CFG2_CKOUT1SEL(1)` | CK_PLL1R clock selected | \[1763\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1763) |
| `RCU_CKOUT1SRC_HXTAL` | `CFG2_CKOUT1SEL(2)` | high speed crystal oscillator clock (HXTAL) selected | \[1764\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1764) |
| `RCU_CKOUT1SRC_PLL0P` | `CFG2_CKOUT1SEL(3)` | CK_PLL0P clock selected | \[1765\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1765) |
| `RCU_CKOUT1SRC_LPIRC4M` | `CFG2_CKOUT1SEL(4)` | CK_LPIRC4M clock selected | \[1766\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1766) |
| `RCU_CKOUT1SRC_IRC32K` | `CFG2_CKOUT1SEL(5)` | CK_IRC32K clock selected | \[1767\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1767) |
| `RCU_CKOUT1SRC_PLL2R` | `CFG2_CKOUT1SEL(6)` | CK_PLL2R clock selected | \[1768\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1768) |
| `CFG1_PLL2RDIV(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[1771\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1771) |
| `RCU_PLL2R_DIV2` | `CFG1_PLL2RDIV(0)` | CK_PLL2RDIV clock select CK_PLL2R / 2 | \[1772\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1772) |
| `RCU_PLL2R_DIV4` | `CFG1_PLL2RDIV(1)` | CK_PLL2RDIV clock select CK_PLL2R / 4 | \[1773\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1773) |
| `RCU_PLL2R_DIV8` | `CFG1_PLL2RDIV(2)` | CK_PLL2RDIV clock select CK_PLL2R / 8 | \[1774\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1774) |
| `RCU_PLL2R_DIV16` | `CFG1_PLL2RDIV(3)` | CK_PLL2RDIV clock select CK_PLL2R / 16 | \[1775\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1775) |
| `RCU_TIMER_PSC_MUL2` | `((uint32_t)(~RCU_CFG1_TIMERSEL)) /*!< if APB1PSC/APB2PSC in RCU_CFG0 register is 0b0xx(CK_APBx = CK_AHB)` | — | \[1778\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1778) |
| `RCU_TIMER_PSC_MUL4` | `RCU_CFG1_TIMERSEL /*!< if APB1PSC/APB2PSC in RCU_CFG0 register is 0b0xx(CK_APBx = CK_AHB),` | — | \[1782\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1782) |
| `RCU_PLL0PSC_DIV_MIN` | `((uint32_t)1U)` | PLL0PSC_DIV min value | \[1789\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1789) |
| `RCU_PLL0PSC_DIV_MAX` | `((uint32_t)63U)` | PLL0PSC_DIV max value | \[1790\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1790) |
| `RCU_PLL0N_MUL_MIN` | `((uint32_t)9U)` | PLL0N_MUL min value | \[1793\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1793) |
| `RCU_PLL0N_MUL_MAX` | `((uint32_t)512U)` | PLL0N_MUL max value | \[1794\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1794) |
| `RCU_PLL0P_DIV_MIN` | `((uint32_t)1U)` | PLL0P_DIV min value | \[1797\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1797) |
| `RCU_PLL0P_DIV_MAX` | `((uint32_t)128U)` | PLL0P_DIV max value | \[1798\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1798) |
| `RCU_PLL0R_DIV_MIN` | `((uint32_t)1U)` | PLL0R_DIV min value | \[1801\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1801) |
| `RCU_PLL0R_DIV_MAX` | `((uint32_t)128U)` | PLL0R_DIV max value | \[1802\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1802) |
| `RCU_PLL0Q_DIV_MIN` | `((uint32_t)1U)` | PLL0Q_DIV min value | \[1805\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1805) |
| `RCU_PLL0Q_DIV_MAX` | `((uint32_t)128U)` | PLL0Q_DIV max value | \[1806\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1806) |
| `PLLALL_PLLSEL(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | — | \[1809\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1809) |
| `RCU_PLLSRC_IRC64MDIV` | `PLLALL_PLLSEL(0)` | IRC64MDIV clock selected as source clock of PLL0, PLL1, PLL2 | \[1810\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1810) |
| `RCU_PLLSRC_LPIRC4M` | `PLLALL_PLLSEL(1)` | LPIRC4M  clock selected as source clock of PLL0, PLL1, PLL2 | \[1811\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1811) |
| `RCU_PLLSRC_HXTAL` | `PLLALL_PLLSEL(2)` | HXTAL clock selected as source clock of PLL0, PLL1, PLL2 | \[1812\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1812) |
| `CHECK_PLL0_PSC_VALID(val)` | `(((val) >= RCU_PLL0PSC_DIV_MIN) && ((val) <= RCU_PLL0PSC_DIV_MAX))` | — | \[1814\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1814) |
| `CHECK_PLL0_N_VALID(val)` | `(((val) >= RCU_PLL0N_MUL_MIN) && ((val) <= RCU_PLL0N_MUL_MAX))` | — | \[1815\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1815) |
| `CHECK_PLL0_P_VALID(val)` | `(((val) >= RCU_PLL0P_DIV_MIN) && ((val) <= RCU_PLL0P_DIV_MAX))` | — | \[1816\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1816) |
| `CHECK_PLL0_Q_VALID(val)` | `(((val) >= RCU_PLL0Q_DIV_MIN) && ((val) <= RCU_PLL0Q_DIV_MAX))` | — | \[1817\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1817) |
| `CHECK_PLL0_R_VALID(val)` | `(((val) >= RCU_PLL0R_DIV_MIN) && ((val) <= RCU_PLL0R_DIV_MAX))` | — | \[1818\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1818) |
| `BDCTL_LXTALDRI(regval)` | `(BITS(3,4) & ((uint32_t)(regval) << 3U))` | — | \[1822\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1822) |
| `RCU_LXTAL_LOWDRI` | `BDCTL_LXTALDRI(0)` | lower driving capability | \[1823\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1823) |
| `RCU_LXTAL_MED_LOWDRI` | `BDCTL_LXTALDRI(1)` | medium low driving capability | \[1824\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1824) |
| `RCU_LXTAL_MED_HIGHDRI` | `BDCTL_LXTALDRI(2)` | medium high driving capability | \[1825\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1825) |
| `RCU_LXTAL_HIGHDRI` | `BDCTL_LXTALDRI(3)` | higher driving capability | \[1826\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1826) |
| `BDCTL_RTCSRC(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | — | \[1829\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1829) |
| `RCU_RTCSRC_NONE` | `BDCTL_RTCSRC(0)` | no clock selected | \[1830\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1830) |
| `RCU_RTCSRC_LXTAL` | `BDCTL_RTCSRC(1)` | RTC source clock select LXTAL | \[1831\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1831) |
| `RCU_RTCSRC_IRC32K` | `BDCTL_RTCSRC(2)` | RTC source clock select IRC32K | \[1832\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1832) |
| `RCU_RTCSRC_HXTAL_DIV_RTCDIV` | `BDCTL_RTCSRC(3)` | RTC source clock select HXTAL/RTCDIV | \[1833\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1833) |
| `RCU_PLL1PSC_DIV_MIN` | `((uint32_t)1U)` | PLL1PSC_DIV min value | \[1837\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1837) |
| `RCU_PLL1PSC_DIV_MAX` | `((uint32_t)63U)` | PLL1PSC_DIV max value | \[1838\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1838) |
| `RCU_PLL1N_MUL_MIN` | `((uint32_t)9U)` | PLL1N_MUL min value | \[1841\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1841) |
| `RCU_PLL1N_MUL_MAX` | `((uint32_t)512U)` | PLL1N_MUL max value | \[1842\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1842) |
| `RCU_PLL1P_DIV_MIN` | `((uint32_t)1U)` | PLL1P_DIV min value | \[1845\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1845) |
| `RCU_PLL1P_DIV_MAX` | `((uint32_t)128U)` | PLL1P_DIV max value | \[1846\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1846) |
| `RCU_PLL1Q_DIV_MIN` | `((uint32_t)1U)` | PLL1Q_DIV min value | \[1849\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1849) |
| `RCU_PLL1Q_DIV_MAX` | `((uint32_t)128U)` | PLL1Q_DIV max value | \[1850\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1850) |
| `RCU_PLL1R_DIV_MIN` | `((uint32_t)1U)` | PLL1R_DIV min value | \[1853\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1853) |
| `RCU_PLL1R_DIV_MAX` | `((uint32_t)128U)` | PLL1R_DIV max value | \[1854\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1854) |
| `RCU_PLL2PSC_DIV_MIN` | `((uint32_t)1U)` | PLL2PSC_DIV min value | \[1858\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1858) |
| `RCU_PLL2PSC_DIV_MAX` | `((uint32_t)63U)` | PLL2PSC_DIV max value | \[1859\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1859) |
| `RCU_PLL2N_MUL_MIN` | `((uint32_t)9U)` | PLL2N_MUL min value | \[1862\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1862) |
| `RCU_PLL2N_MUL_MAX` | `((uint32_t)512U)` | PLL2N_MUL max value | \[1863\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1863) |
| `RCU_PLL2P_DIV_MIN` | `((uint32_t)1U)` | PLL2P_DIV min value | \[1866\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1866) |
| `RCU_PLL2P_DIV_MAX` | `((uint32_t)128U)` | PLL2P_DIV max value | \[1867\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1867) |
| `RCU_PLL2Q_DIV_MIN` | `((uint32_t)1U)` | PLL2Q_DIV min value | \[1870\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1870) |
| `RCU_PLL2Q_DIV_MAX` | `((uint32_t)128U)` | PLL2Q_DIV max value | \[1871\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1871) |
| `RCU_PLL2R_DIV_MIN` | `((uint32_t)1U)` | PLL2R_DIV min value | \[1874\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1874) |
| `RCU_PLL2R_DIV_MAX` | `((uint32_t)128U)` | PLL2R_DIV max value | \[1875\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1875) |
| `CHECK_PLL1_PSC_VALID(val)` | `(((val) >= RCU_PLL1PSC_DIV_MIN) && ((val) <= RCU_PLL1PSC_DIV_MAX))` | — | \[1877\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1877) |
| `CHECK_PLL1_N_VALID(val)` | `(((val) >= RCU_PLL1N_MUL_MIN) && ((val) <= RCU_PLL1N_MUL_MAX))` | — | \[1878\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1878) |
| `CHECK_PLL1_P_VALID(val)` | `(((val) >= RCU_PLL1P_DIV_MIN) && ((val) <= RCU_PLL1P_DIV_MAX))` | — | \[1879\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1879) |
| `CHECK_PLL1_Q_VALID(val)` | `(((val) >= RCU_PLL1Q_DIV_MIN) && ((val) <= RCU_PLL1Q_DIV_MAX))` | — | \[1880\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1880) |
| `CHECK_PLL1_R_VALID(val)` | `(((val) >= RCU_PLL1R_DIV_MIN) && ((val) <= RCU_PLL1R_DIV_MAX))` | — | \[1881\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1881) |
| `CHECK_PLL2_PSC_VALID(val)` | `(((val) >= RCU_PLL2PSC_DIV_MIN) && ((val) <= RCU_PLL2PSC_DIV_MAX))` | — | \[1883\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1883) |
| `CHECK_PLL2_N_VALID(val)` | `(((val) >= (RCU_PLL2N_MUL_MIN)) && ((val) <= RCU_PLL2N_MUL_MAX))` | — | \[1884\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1884) |
| `CHECK_PLL2_P_VALID(val)` | `(((val) >= RCU_PLL2P_DIV_MIN) && ((val) <= RCU_PLL2P_DIV_MAX))` | — | \[1885\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1885) |
| `CHECK_PLL2_Q_VALID(val)` | `(((val) >= RCU_PLL2Q_DIV_MIN) && ((val) <= RCU_PLL2Q_DIV_MAX))` | — | \[1886\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1886) |
| `CHECK_PLL2_R_VALID(val)` | `(((val) >= RCU_PLL2R_DIV_MIN) && ((val) <= RCU_PLL2R_DIV_MAX))` | — | \[1887\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1887) |
| `PLLALL_PLL0RNG(regval)` | `(BITS(0,1) & ((uint32_t)(regval) << 0U))` | — | \[1890\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1890) |
| `RCU_PLL0RNG_1M_2M` | `PLLALL_PLL0RNG(0)` | PLL0 input clock frequency: 1-2MHz | \[1891\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1891) |
| `RCU_PLL0RNG_2M_4M` | `PLLALL_PLL0RNG(1)` | PLL0 input clock frequency: 2-4MHz | \[1892\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1892) |
| `RCU_PLL0RNG_4M_8M` | `PLLALL_PLL0RNG(2)` | PLL0 input clock frequency: 4-8MHz | \[1893\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1893) |
| `RCU_PLL0RNG_8M_16M` | `PLLALL_PLL0RNG(3)` | PLL0 input clock frequency: 8-16MHz | \[1894\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1894) |
| `PLLALL_PLL1RNG(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | — | \[1897\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1897) |
| `RCU_PLL1RNG_1M_2M` | `PLLALL_PLL1RNG(0)` | PLL1 input clock frequency: 1-2MHz | \[1898\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1898) |
| `RCU_PLL1RNG_2M_4M` | `PLLALL_PLL1RNG(1)` | PLL1 input clock frequency: 2-4MHz | \[1899\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1899) |
| `RCU_PLL1RNG_4M_8M` | `PLLALL_PLL1RNG(2)` | PLL1 input clock frequency: 4-8MHz | \[1900\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1900) |
| `RCU_PLL1RNG_8M_16M` | `PLLALL_PLL1RNG(3)` | PLL1 input clock frequency: 8-16MHz | \[1901\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1901) |
| `PLLALL_PLL2RNG(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | — | \[1904\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1904) |
| `RCU_PLL2RNG_1M_2M` | `PLLALL_PLL2RNG(0)` | PLL2 input clock frequency: 1-2MHz | \[1905\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1905) |
| `RCU_PLL2RNG_2M_4M` | `PLLALL_PLL2RNG(1)` | PLL2 input clock frequency: 2-4MHz | \[1906\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1906) |
| `RCU_PLL2RNG_4M_8M` | `PLLALL_PLL2RNG(2)` | PLL2 input clock frequency: 4-8MHz | \[1907\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1907) |
| `RCU_PLL2RNG_8M_16M` | `PLLALL_PLL2RNG(3)` | PLL2 input clock frequency: 8-16MHz | \[1908\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1908) |
| `RCU_PLL0VCO_192M_836M` | `((uint32_t)0x00000000U)` | PLL0 select wide VCO, range: 192-836MHz | \[1911\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1911) |
| `RCU_PLL0VCO_150M_420M` | `RCU_PLLALL_PLL0VCOSEL` | PLL0 select narrow VCO, range: 150-420MHz | \[1912\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1912) |
| `RCU_PLL1VCO_192M_836M` | `((uint32_t)0x00000000U)` | PLL1 select wide VCO, range: 192-836MHz | \[1915\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1915) |
| `RCU_PLL1VCO_150M_420M` | `RCU_PLLALL_PLL1VCOSEL` | PLL1 select narrow VCO, range: 150-420MHz | \[1916\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1916) |
| `RCU_PLL2VCO_192M_836M` | `((uint32_t)0x00000000U)` | PLL2 select wide VCO, range: 192-836MHz | \[1919\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1919) |
| `RCU_PLL2VCO_150M_420M` | `RCU_PLLALL_PLL2VCOSEL` | PLL2 select narrow VCO, range: 150-420MHz | \[1920\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1920) |
| `RCU_CK48MSRC_PLL48M` | `((uint32_t)0x00000000U)` | CK48M source clock select PLL48M | \[1924\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1924) |
| `RCU_CK48MSRC_IRC48M` | `RCU_ADDCTL0_CK48MSEL` | CK48M source clock select IRC48M | \[1925\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1925) |
| `RCU_PLL48MSRC_PLL0Q` | `((uint32_t)0x00000000U)` | PLL48M source clock select PLL0Q | \[1928\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1928) |
| `RCU_PLL48MSRC_PLL2P` | `RCU_ADDCTL0_PLL48MSEL` | PLL48M source clock select PLL2P | \[1929\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1929) |
| `RCU_USBHSSEL_48M` | `((uint32_t)0x00000000U)` | 48M selected as USBHS source clock | \[1932\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1932) |
| `RCU_USBHSSEL_60M` | `RCU_USBCLKCTL_USBHS0SEL` | 60M selected as USBHS source clock | \[1933\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1933) |
| `RCU_PLLUSBHSPRE_HXTAL` | `((uint32_t)0x00000000U)` | CK_HATAL selected as PLLUSBHS source clock | \[1936\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1936) |
| `RCU_PLLUSBHSPRE_IRC48M` | `RCU_USBCLKCTL_PLLUSBHS0PRESEL` | CK_IRC48M selected as PLLUSBHS source clock | \[1937\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1937) |
| `PLLUSBCFG_PLLUSBHSPREDV(regval)` | `(BITS(0,3) & ((uint32_t)(regval) << 0U))` | — | \[1940\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1940) |
| `RCU_PLLUSBHSPRE_DIV1` | `PLLUSBCFG_PLLUSBHSPREDV(1)` | PLLUSBHSPREDV input source clock divided by 1 | \[1941\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1941) |
| `RCU_PLLUSBHSPRE_DIV2` | `PLLUSBCFG_PLLUSBHSPREDV(2)` | PLLUSBHSPREDV input source clock divided by 2 | \[1942\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1942) |
| `RCU_PLLUSBHSPRE_DIV3` | `PLLUSBCFG_PLLUSBHSPREDV(3)` | PLLUSBHSPREDV input source clock divided by 3 | \[1943\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1943) |
| `RCU_PLLUSBHSPRE_DIV4` | `PLLUSBCFG_PLLUSBHSPREDV(4)` | PLLUSBHSPREDV input source clock divided by 4 | \[1944\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1944) |
| `RCU_PLLUSBHSPRE_DIV5` | `PLLUSBCFG_PLLUSBHSPREDV(5)` | PLLUSBHSPREDV input source clock divided by 5 | \[1945\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1945) |
| `RCU_PLLUSBHSPRE_DIV6` | `PLLUSBCFG_PLLUSBHSPREDV(6)` | PLLUSBHSPREDV input source clock divided by 6 | \[1946\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1946) |
| `RCU_PLLUSBHSPRE_DIV7` | `PLLUSBCFG_PLLUSBHSPREDV(7)` | PLLUSBHSPREDV input source clock divided by 7 | \[1947\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1947) |
| `RCU_PLLUSBHSPRE_DIV8` | `PLLUSBCFG_PLLUSBHSPREDV(8)` | PLLUSBHSPREDV input source clock divided by 8 | \[1948\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1948) |
| `RCU_PLLUSBHSPRE_DIV9` | `PLLUSBCFG_PLLUSBHSPREDV(9)` | PLLUSBHSPREDV input source clock divided by 9 | \[1949\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1949) |
| `RCU_PLLUSBHSPRE_DIV10` | `PLLUSBCFG_PLLUSBHSPREDV(10)` | PLLUSBHSPREDV input source clock divided by 10 | \[1950\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1950) |
| `RCU_PLLUSBHSPRE_DIV11` | `PLLUSBCFG_PLLUSBHSPREDV(11)` | PLLUSBHSPREDV input source clock divided by 11 | \[1951\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1951) |
| `RCU_PLLUSBHSPRE_DIV12` | `PLLUSBCFG_PLLUSBHSPREDV(12)` | PLLUSBHSPREDV input source clock divided by 12 | \[1952\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1952) |
| `RCU_PLLUSBHSPRE_DIV13` | `PLLUSBCFG_PLLUSBHSPREDV(13)` | PLLUSBHSPREDV input source clock divided by 13 | \[1953\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1953) |
| `RCU_PLLUSBHSPRE_DIV14` | `PLLUSBCFG_PLLUSBHSPREDV(14)` | PLLUSBHSPREDV input source clock divided by 14 | \[1954\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1954) |
| `RCU_PLLUSBHSPRE_DIV15` | `PLLUSBCFG_PLLUSBHSPREDV(15)` | PLLUSBHSPREDV input source clock divided by 15 | \[1955\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1955) |
| `PLLUSBCFG_USBHSDV(regval)` | `(BITS(4,6) & ((uint32_t)(regval) << 4U))` | — | \[1958\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1958) |
| `RCU_USBHS_DIV2` | `PLLUSBCFG_USBHSDV(0)` | USBHSDV input source clock divided by 2 | \[1959\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1959) |
| `RCU_USBHS_DIV4` | `PLLUSBCFG_USBHSDV(1)` | USBHSDV input source clock divided by 4 | \[1960\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1960) |
| `RCU_USBHS_DIV6` | `PLLUSBCFG_USBHSDV(2)` | USBHSDV input source clock divided by 6 | \[1961\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1961) |
| `RCU_USBHS_DIV8` | `PLLUSBCFG_USBHSDV(3)` | USBHSDV input source clock divided by 8 | \[1962\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1962) |
| `RCU_USBHS_DIV10` | `PLLUSBCFG_USBHSDV(4)` | USBHSDV input source clock divided by 10 | \[1963\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1963) |
| `RCU_USBHS_DIV12` | `PLLUSBCFG_USBHSDV(5)` | USBHSDV input source clock divided by 12 | \[1964\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1964) |
| `RCU_USBHS_DIV14` | `PLLUSBCFG_USBHSDV(6)` | USBHSDV input source clock divided by 14 | \[1965\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1965) |
| `RCU_USBHS_DIV16` | `PLLUSBCFG_USBHSDV(7)` | USBHSDV input source clock divided by 16 | \[1966\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1966) |
| `PLLUSBCFG_PLLUSBHSMF(regval)` | `(BITS(8,14) & ((uint32_t)(regval) << 8U))` | — | \[1969\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1969) |
| `RCU_PLLUSBHS_MUL16` | `PLLUSBCFG_PLLUSBHSMF(16)` | PLLUSBHS source clock multiply by 16 | \[1970\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1970) |
| `RCU_PLLUSBHS_MUL17` | `PLLUSBCFG_PLLUSBHSMF(17)` | PLLUSBHS source clock multiply by 17 | \[1971\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1971) |
| `RCU_PLLUSBHS_MUL18` | `PLLUSBCFG_PLLUSBHSMF(18)` | PLLUSBHS source clock multiply by 18 | \[1972\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1972) |
| `RCU_PLLUSBHS_MUL19` | `PLLUSBCFG_PLLUSBHSMF(19)` | PLLUSBHS source clock multiply by 19 | \[1973\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1973) |
| `RCU_PLLUSBHS_MUL20` | `PLLUSBCFG_PLLUSBHSMF(20)` | PLLUSBHS source clock multiply by 20 | \[1974\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1974) |
| `RCU_PLLUSBHS_MUL21` | `PLLUSBCFG_PLLUSBHSMF(21)` | PLLUSBHS source clock multiply by 21 | \[1975\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1975) |
| `RCU_PLLUSBHS_MUL22` | `PLLUSBCFG_PLLUSBHSMF(22)` | PLLUSBHS source clock multiply by 22 | \[1976\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1976) |
| `RCU_PLLUSBHS_MUL23` | `PLLUSBCFG_PLLUSBHSMF(23)` | PLLUSBHS source clock multiply by 23 | \[1977\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1977) |
| `RCU_PLLUSBHS_MUL24` | `PLLUSBCFG_PLLUSBHSMF(24)` | PLLUSBHS source clock multiply by 24 | \[1978\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1978) |
| `RCU_PLLUSBHS_MUL25` | `PLLUSBCFG_PLLUSBHSMF(25)` | PLLUSBHS source clock multiply by 25 | \[1979\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1979) |
| `RCU_PLLUSBHS_MUL26` | `PLLUSBCFG_PLLUSBHSMF(26)` | PLLUSBHS source clock multiply by 26 | \[1980\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1980) |
| `RCU_PLLUSBHS_MUL27` | `PLLUSBCFG_PLLUSBHSMF(27)` | PLLUSBHS source clock multiply by 27 | \[1981\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1981) |
| `RCU_PLLUSBHS_MUL28` | `PLLUSBCFG_PLLUSBHSMF(28)` | PLLUSBHS source clock multiply by 28 | \[1982\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1982) |
| `RCU_PLLUSBHS_MUL29` | `PLLUSBCFG_PLLUSBHSMF(29)` | PLLUSBHS source clock multiply by 29 | \[1983\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1983) |
| `RCU_PLLUSBHS_MUL30` | `PLLUSBCFG_PLLUSBHSMF(30)` | PLLUSBHS source clock multiply by 30 | \[1984\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1984) |
| `RCU_PLLUSBHS_MUL31` | `PLLUSBCFG_PLLUSBHSMF(31)` | PLLUSBHS source clock multiply by 31 | \[1985\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1985) |
| `RCU_PLLUSBHS_MUL32` | `PLLUSBCFG_PLLUSBHSMF(32)` | PLLUSBHS source clock multiply by 32 | \[1986\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1986) |
| `RCU_PLLUSBHS_MUL33` | `PLLUSBCFG_PLLUSBHSMF(33)` | PLLUSBHS source clock multiply by 33 | \[1987\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1987) |
| `RCU_PLLUSBHS_MUL34` | `PLLUSBCFG_PLLUSBHSMF(34)` | PLLUSBHS source clock multiply by 34 | \[1988\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1988) |
| `RCU_PLLUSBHS_MUL35` | `PLLUSBCFG_PLLUSBHSMF(35)` | PLLUSBHS source clock multiply by 35 | \[1989\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1989) |
| `RCU_PLLUSBHS_MUL36` | `PLLUSBCFG_PLLUSBHSMF(36)` | PLLUSBHS source clock multiply by 36 | \[1990\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1990) |
| `RCU_PLLUSBHS_MUL37` | `PLLUSBCFG_PLLUSBHSMF(37)` | PLLUSBHS source clock multiply by 37 | \[1991\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1991) |
| `RCU_PLLUSBHS_MUL38` | `PLLUSBCFG_PLLUSBHSMF(38)` | PLLUSBHS source clock multiply by 38 | \[1992\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1992) |
| `RCU_PLLUSBHS_MUL39` | `PLLUSBCFG_PLLUSBHSMF(39)` | PLLUSBHS source clock multiply by 39 | \[1993\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1993) |
| `RCU_PLLUSBHS_MUL40` | `PLLUSBCFG_PLLUSBHSMF(40)` | PLLUSBHS source clock multiply by 40 | \[1994\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1994) |
| `RCU_PLLUSBHS_MUL41` | `PLLUSBCFG_PLLUSBHSMF(41)` | PLLUSBHS source clock multiply by 41 | \[1995\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1995) |
| `RCU_PLLUSBHS_MUL42` | `PLLUSBCFG_PLLUSBHSMF(42)` | PLLUSBHS source clock multiply by 42 | \[1996\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1996) |
| `RCU_PLLUSBHS_MUL43` | `PLLUSBCFG_PLLUSBHSMF(43)` | PLLUSBHS source clock multiply by 43 | \[1997\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1997) |
| `RCU_PLLUSBHS_MUL44` | `PLLUSBCFG_PLLUSBHSMF(44)` | PLLUSBHS source clock multiply by 44 | \[1998\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1998) |
| `RCU_PLLUSBHS_MUL45` | `PLLUSBCFG_PLLUSBHSMF(45)` | PLLUSBHS source clock multiply by 45 | \[1999\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L1999) |
| `RCU_PLLUSBHS_MUL46` | `PLLUSBCFG_PLLUSBHSMF(46)` | PLLUSBHS source clock multiply by 46 | \[2000\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2000) |
| `RCU_PLLUSBHS_MUL47` | `PLLUSBCFG_PLLUSBHSMF(47)` | PLLUSBHS source clock multiply by 47 | \[2001\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2001) |
| `RCU_PLLUSBHS_MUL48` | `PLLUSBCFG_PLLUSBHSMF(48)` | PLLUSBHS source clock multiply by 48 | \[2002\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2002) |
| `RCU_PLLUSBHS_MUL49` | `PLLUSBCFG_PLLUSBHSMF(49)` | PLLUSBHS source clock multiply by 49 | \[2003\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2003) |
| `RCU_PLLUSBHS_MUL50` | `PLLUSBCFG_PLLUSBHSMF(50)` | PLLUSBHS source clock multiply by 50 | \[2004\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2004) |
| `RCU_PLLUSBHS_MUL51` | `PLLUSBCFG_PLLUSBHSMF(51)` | PLLUSBHS source clock multiply by 51 | \[2005\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2005) |
| `RCU_PLLUSBHS_MUL52` | `PLLUSBCFG_PLLUSBHSMF(52)` | PLLUSBHS source clock multiply by 52 | \[2006\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2006) |
| `RCU_PLLUSBHS_MUL53` | `PLLUSBCFG_PLLUSBHSMF(53)` | PLLUSBHS source clock multiply by 53 | \[2007\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2007) |
| `RCU_PLLUSBHS_MUL54` | `PLLUSBCFG_PLLUSBHSMF(54)` | PLLUSBHS source clock multiply by 54 | \[2008\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2008) |
| `RCU_PLLUSBHS_MUL55` | `PLLUSBCFG_PLLUSBHSMF(55)` | PLLUSBHS source clock multiply by 55 | \[2009\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2009) |
| `RCU_PLLUSBHS_MUL56` | `PLLUSBCFG_PLLUSBHSMF(56)` | PLLUSBHS source clock multiply by 56 | \[2010\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2010) |
| `RCU_PLLUSBHS_MUL57` | `PLLUSBCFG_PLLUSBHSMF(57)` | PLLUSBHS source clock multiply by 57 | \[2011\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2011) |
| `RCU_PLLUSBHS_MUL58` | `PLLUSBCFG_PLLUSBHSMF(58)` | PLLUSBHS source clock multiply by 58 | \[2012\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2012) |
| `RCU_PLLUSBHS_MUL59` | `PLLUSBCFG_PLLUSBHSMF(59)` | PLLUSBHS source clock multiply by 59 | \[2013\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2013) |
| `RCU_PLLUSBHS_MUL60` | `PLLUSBCFG_PLLUSBHSMF(60)` | PLLUSBHS source clock multiply by 60 | \[2014\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2014) |
| `RCU_PLLUSBHS_MUL61` | `PLLUSBCFG_PLLUSBHSMF(61)` | PLLUSBHS source clock multiply by 61 | \[2015\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2015) |
| `RCU_PLLUSBHS_MUL62` | `PLLUSBCFG_PLLUSBHSMF(62)` | PLLUSBHS source clock multiply by 62 | \[2016\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2016) |
| `RCU_PLLUSBHS_MUL63` | `PLLUSBCFG_PLLUSBHSMF(63)` | PLLUSBHS source clock multiply by 63 | \[2017\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2017) |
| `RCU_PLLUSBHS_MUL64` | `PLLUSBCFG_PLLUSBHSMF(64)` | PLLUSBHS source clock multiply by 64 | \[2018\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2018) |
| `RCU_PLLUSBHS_MUL65` | `PLLUSBCFG_PLLUSBHSMF(65)` | PLLUSBHS source clock multiply by 65 | \[2019\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2019) |
| `RCU_PLLUSBHS_MUL66` | `PLLUSBCFG_PLLUSBHSMF(66)` | PLLUSBHS source clock multiply by 66 | \[2020\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2020) |
| `RCU_PLLUSBHS_MUL67` | `PLLUSBCFG_PLLUSBHSMF(67)` | PLLUSBHS source clock multiply by 67 | \[2021\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2021) |
| `RCU_PLLUSBHS_MUL68` | `PLLUSBCFG_PLLUSBHSMF(68)` | PLLUSBHS source clock multiply by 68 | \[2022\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2022) |
| `RCU_PLLUSBHS_MUL69` | `PLLUSBCFG_PLLUSBHSMF(69)` | PLLUSBHS source clock multiply by 69 | \[2023\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2023) |
| `RCU_PLLUSBHS_MUL70` | `PLLUSBCFG_PLLUSBHSMF(70)` | PLLUSBHS source clock multiply by 70 | \[2024\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2024) |
| `RCU_PLLUSBHS_MUL71` | `PLLUSBCFG_PLLUSBHSMF(71)` | PLLUSBHS source clock multiply by 71 | \[2025\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2025) |
| `RCU_PLLUSBHS_MUL72` | `PLLUSBCFG_PLLUSBHSMF(72)` | PLLUSBHS source clock multiply by 72 | \[2026\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2026) |
| `RCU_PLLUSBHS_MUL73` | `PLLUSBCFG_PLLUSBHSMF(73)` | PLLUSBHS source clock multiply by 73 | \[2027\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2027) |
| `RCU_PLLUSBHS_MUL74` | `PLLUSBCFG_PLLUSBHSMF(74)` | PLLUSBHS source clock multiply by 74 | \[2028\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2028) |
| `RCU_PLLUSBHS_MUL75` | `PLLUSBCFG_PLLUSBHSMF(75)` | PLLUSBHS source clock multiply by 75 | \[2029\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2029) |
| `RCU_PLLUSBHS_MUL76` | `PLLUSBCFG_PLLUSBHSMF(76)` | PLLUSBHS source clock multiply by 76 | \[2030\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2030) |
| `RCU_PLLUSBHS_MUL77` | `PLLUSBCFG_PLLUSBHSMF(77)` | PLLUSBHS source clock multiply by 77 | \[2031\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2031) |
| `RCU_PLLUSBHS_MUL78` | `PLLUSBCFG_PLLUSBHSMF(78)` | PLLUSBHS source clock multiply by 78 | \[2032\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2032) |
| `RCU_PLLUSBHS_MUL79` | `PLLUSBCFG_PLLUSBHSMF(79)` | PLLUSBHS source clock multiply by 79 | \[2033\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2033) |
| `RCU_PLLUSBHS_MUL80` | `PLLUSBCFG_PLLUSBHSMF(80)` | PLLUSBHS source clock multiply by 80 | \[2034\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2034) |
| `RCU_PLLUSBHS_MUL81` | `PLLUSBCFG_PLLUSBHSMF(81)` | PLLUSBHS source clock multiply by 81 | \[2035\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2035) |
| `RCU_PLLUSBHS_MUL82` | `PLLUSBCFG_PLLUSBHSMF(82)` | PLLUSBHS source clock multiply by 82 | \[2036\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2036) |
| `RCU_PLLUSBHS_MUL83` | `PLLUSBCFG_PLLUSBHSMF(83)` | PLLUSBHS source clock multiply by 83 | \[2037\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2037) |
| `RCU_PLLUSBHS_MUL84` | `PLLUSBCFG_PLLUSBHSMF(84)` | PLLUSBHS source clock multiply by 84 | \[2038\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2038) |
| `RCU_PLLUSBHS_MUL85` | `PLLUSBCFG_PLLUSBHSMF(85)` | PLLUSBHS source clock multiply by 85 | \[2039\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2039) |
| `RCU_PLLUSBHS_MUL86` | `PLLUSBCFG_PLLUSBHSMF(86)` | PLLUSBHS source clock multiply by 86 | \[2040\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2040) |
| `RCU_PLLUSBHS_MUL87` | `PLLUSBCFG_PLLUSBHSMF(87)` | PLLUSBHS source clock multiply by 87 | \[2041\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2041) |
| `RCU_PLLUSBHS_MUL88` | `PLLUSBCFG_PLLUSBHSMF(88)` | PLLUSBHS source clock multiply by 88 | \[2042\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2042) |
| `RCU_PLLUSBHS_MUL89` | `PLLUSBCFG_PLLUSBHSMF(89)` | PLLUSBHS source clock multiply by 89 | \[2043\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2043) |
| `RCU_PLLUSBHS_MUL90` | `PLLUSBCFG_PLLUSBHSMF(90)` | PLLUSBHS source clock multiply by 90 | \[2044\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2044) |
| `RCU_PLLUSBHS_MUL91` | `PLLUSBCFG_PLLUSBHSMF(91)` | PLLUSBHS source clock multiply by 91 | \[2045\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2045) |
| `RCU_PLLUSBHS_MUL92` | `PLLUSBCFG_PLLUSBHSMF(92)` | PLLUSBHS source clock multiply by 92 | \[2046\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2046) |
| `RCU_PLLUSBHS_MUL93` | `PLLUSBCFG_PLLUSBHSMF(93)` | PLLUSBHS source clock multiply by 93 | \[2047\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2047) |
| `RCU_PLLUSBHS_MUL94` | `PLLUSBCFG_PLLUSBHSMF(94)` | PLLUSBHS source clock multiply by 94 | \[2048\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2048) |
| `RCU_PLLUSBHS_MUL95` | `PLLUSBCFG_PLLUSBHSMF(95)` | PLLUSBHS source clock multiply by 95 | \[2049\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2049) |
| `RCU_PLLUSBHS_MUL96` | `PLLUSBCFG_PLLUSBHSMF(96)` | PLLUSBHS source clock multiply by 96 | \[2050\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2050) |
| `RCU_PLLUSBHS_MUL97` | `PLLUSBCFG_PLLUSBHSMF(97)` | PLLUSBHS source clock multiply by 97 | \[2051\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2051) |
| `RCU_PLLUSBHS_MUL98` | `PLLUSBCFG_PLLUSBHSMF(98)` | PLLUSBHS source clock multiply by 98 | \[2052\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2052) |
| `RCU_PLLUSBHS_MUL99` | `PLLUSBCFG_PLLUSBHSMF(99)` | PLLUSBHS source clock multiply by 99 | \[2053\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2053) |
| `RCU_PLLUSBHS_MUL100` | `PLLUSBCFG_PLLUSBHSMF(100)` | PLLUSBHS source clock multiply by 100 | \[2054\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2054) |
| `RCU_PLLUSBHS_MUL101` | `PLLUSBCFG_PLLUSBHSMF(101)` | PLLUSBHS source clock multiply by 101 | \[2055\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2055) |
| `RCU_PLLUSBHS_MUL102` | `PLLUSBCFG_PLLUSBHSMF(102)` | PLLUSBHS source clock multiply by 102 | \[2056\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2056) |
| `RCU_PLLUSBHS_MUL103` | `PLLUSBCFG_PLLUSBHSMF(103)` | PLLUSBHS source clock multiply by 103 | \[2057\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2057) |
| `RCU_PLLUSBHS_MUL104` | `PLLUSBCFG_PLLUSBHSMF(104)` | PLLUSBHS source clock multiply by 104 | \[2058\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2058) |
| `RCU_PLLUSBHS_MUL105` | `PLLUSBCFG_PLLUSBHSMF(105)` | PLLUSBHS source clock multiply by 105 | \[2059\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2059) |
| `RCU_PLLUSBHS_MUL106` | `PLLUSBCFG_PLLUSBHSMF(106)` | PLLUSBHS source clock multiply by 106 | \[2060\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2060) |
| `RCU_PLLUSBHS_MUL107` | `PLLUSBCFG_PLLUSBHSMF(107)` | PLLUSBHS source clock multiply by 107 | \[2061\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2061) |
| `RCU_PLLUSBHS_MUL108` | `PLLUSBCFG_PLLUSBHSMF(108)` | PLLUSBHS source clock multiply by 108 | \[2062\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2062) |
| `RCU_PLLUSBHS_MUL109` | `PLLUSBCFG_PLLUSBHSMF(109)` | PLLUSBHS source clock multiply by 109 | \[2063\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2063) |
| `RCU_PLLUSBHS_MUL110` | `PLLUSBCFG_PLLUSBHSMF(110)` | PLLUSBHS source clock multiply by 110 | \[2064\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2064) |
| `RCU_PLLUSBHS_MUL111` | `PLLUSBCFG_PLLUSBHSMF(111)` | PLLUSBHS source clock multiply by 111 | \[2065\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2065) |
| `RCU_PLLUSBHS_MUL112` | `PLLUSBCFG_PLLUSBHSMF(112)` | PLLUSBHS source clock multiply by 112 | \[2066\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2066) |
| `RCU_PLLUSBHS_MUL113` | `PLLUSBCFG_PLLUSBHSMF(113)` | PLLUSBHS source clock multiply by 113 | \[2067\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2067) |
| `RCU_PLLUSBHS_MUL114` | `PLLUSBCFG_PLLUSBHSMF(114)` | PLLUSBHS source clock multiply by 114 | \[2068\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2068) |
| `RCU_PLLUSBHS_MUL115` | `PLLUSBCFG_PLLUSBHSMF(115)` | PLLUSBHS source clock multiply by 115 | \[2069\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2069) |
| `RCU_PLLUSBHS_MUL116` | `PLLUSBCFG_PLLUSBHSMF(116)` | PLLUSBHS source clock multiply by 116 | \[2070\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2070) |
| `RCU_PLLUSBHS_MUL117` | `PLLUSBCFG_PLLUSBHSMF(117)` | PLLUSBHS source clock multiply by 117 | \[2071\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2071) |
| `RCU_PLLUSBHS_MUL118` | `PLLUSBCFG_PLLUSBHSMF(118)` | PLLUSBHS source clock multiply by 118 | \[2072\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2072) |
| `RCU_PLLUSBHS_MUL119` | `PLLUSBCFG_PLLUSBHSMF(119)` | PLLUSBHS source clock multiply by 119 | \[2073\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2073) |
| `RCU_PLLUSBHS_MUL120` | `PLLUSBCFG_PLLUSBHSMF(120)` | PLLUSBHS source clock multiply by 120 | \[2074\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2074) |
| `RCU_PLLUSBHS_MUL121` | `PLLUSBCFG_PLLUSBHSMF(121)` | PLLUSBHS source clock multiply by 121 | \[2075\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2075) |
| `RCU_PLLUSBHS_MUL122` | `PLLUSBCFG_PLLUSBHSMF(122)` | PLLUSBHS source clock multiply by 122 | \[2076\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2076) |
| `RCU_PLLUSBHS_MUL123` | `PLLUSBCFG_PLLUSBHSMF(123)` | PLLUSBHS source clock multiply by 123 | \[2077\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2077) |
| `RCU_PLLUSBHS_MUL124` | `PLLUSBCFG_PLLUSBHSMF(124)` | PLLUSBHS source clock multiply by 124 | \[2078\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2078) |
| `RCU_PLLUSBHS_MUL125` | `PLLUSBCFG_PLLUSBHSMF(125)` | PLLUSBHS source clock multiply by 125 | \[2079\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2079) |
| `RCU_PLLUSBHS_MUL126` | `PLLUSBCFG_PLLUSBHSMF(126)` | PLLUSBHS source clock multiply by 126 | \[2080\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2080) |
| `RCU_PLLUSBHS_MUL127` | `PLLUSBCFG_PLLUSBHSMF(127)` | PLLUSBHS source clock multiply by 127 | \[2081\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2081) |
| `USBCLKCTL_USBHSPSC(regval)` | `(BITS(16,18) & ((uint32_t)(regval) << 16U))` | — | \[2084\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2084) |
| `RCU_USBHSPSC_DIV1` | `USBCLKCTL_USBHSPSC(0)` | USBHS prescaler select CK_PLL1Q / 1 | \[2085\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2085) |
| `RCU_USBHSPSC_DIV2` | `USBCLKCTL_USBHSPSC(1)` | USBHS prescaler select CK_PLL1Q / 2 | \[2086\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2086) |
| `RCU_USBHSPSC_DIV3` | `USBCLKCTL_USBHSPSC(2)` | USBHS prescaler select CK_PLL1Q / 3 | \[2087\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2087) |
| `RCU_USBHSPSC_DIV4` | `USBCLKCTL_USBHSPSC(3)` | USBHS prescaler select CK_PLL1Q / 4 | \[2088\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2088) |
| `RCU_USBHSPSC_DIV5` | `USBCLKCTL_USBHSPSC(4)` | USBHS prescaler select CK_PLL1Q / 5 | \[2089\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2089) |
| `RCU_USBHSPSC_DIV6` | `USBCLKCTL_USBHSPSC(5)` | USBHS prescaler select CK_PLL1Q / 6 | \[2090\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2090) |
| `RCU_USBHSPSC_DIV7` | `USBCLKCTL_USBHSPSC(6)` | USBHS prescaler select CK_PLL1Q / 7 | \[2091\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2091) |
| `RCU_USBHSPSC_DIV8` | `USBCLKCTL_USBHSPSC(7)` | USBHS prescaler select CK_PLL1Q / 8 | \[2092\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2092) |
| `USBCLKCTL_USB48MSEL(regval)` | `(BITS(5,6) & ((uint32_t)(regval) << 5U))` | — | \[2095\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2095) |
| `RCU_USB48MSRC_PLL0R` | `USBCLKCTL_USB48MSEL(0)` | select PLL0R as USABHS 48MHz clock source | \[2096\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2096) |
| `RCU_USB48MSRC_PLLUSBHS` | `USBCLKCTL_USB48MSEL(1)` | select PLLUSBHS / USBHSDV as USABHS 48MHz clock source | \[2097\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2097) |
| `RCU_USB48MSRC_PLL1Q` | `USBCLKCTL_USB48MSEL(2)` | select PLL1Q / USBHSPSC as USABHS 48MHz clock source | \[2098\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2098) |
| `RCU_USB48MSRC_IRC48M` | `USBCLKCTL_USB48MSEL(3)` | select IRC48M as USABHS 48MHz clock source | \[2099\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_rcu.h#L2099) |

## 类型定义

共 19 个 typedef 声明。

### 844 行

```c
typedef enum {
    /* AHB1 peripherals */
#ifndef GD32H75E    
    RCU_ENET1      = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 0U),                         /*!< ENET1 clock */
    RCU_ENET1TX    = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 1U),                         /*!< ENET1 TX clock */
    RCU_ENET1RX    = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 2U),                         /*!< ENET1 RX clock */
    RCU_ENET1PTP   = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 3U),                         /*!< ENET1 PTP clock */
#endif /* not GD32H75E */
    RCU_USBHS0     = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 14U),                        /*!< USBHS0 clock */
    RCU_USBHS0ULPI = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 15U),                        /*!< USBHS0 ULPI clock */
    RCU_DMA0       = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 21U),                        /*!< DMA0 clock */
    RCU_DMA1       = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 22U),                        /*!< DMA1 clock */
    RCU_DMAMUX     = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 23U),                        /*!< DMAMUX clock */
#ifndef GD32H75E
    RCU_ENET0      = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 25U),                        /*!< ENET0 clock */
    RCU_ENET0TX    = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 26U),                        /*!< ENET0 TX clock */
    RCU_ENET0RX    = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 27U),                        /*!< ENET0 RX clock */
    RCU_ENET0PTP   = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 28U),                        /*!< ENET0 PTP clock */
#endif /* not GD32H75E */
    RCU_USBHS1     = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 29U),                        /*!< USBHS1 clock */
    RCU_USBHS1ULPI = RCU_REGIDX_BIT(AHB1EN_REG_OFFSET, 30U),                        /*!< USBHS1 ULPI clock */
    /* AHB2 peripherals */
#ifndef GD32H75E
    RCU_DCI        = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 0U),                         /*!< DCI clock */
#endif /* not GD32H75E */
    RCU_FAC        = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 1U),                         /*!< FAC clock */
#ifndef GD32H75E
    RCU_SDIO1      = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 2U),                         /*!< SDIO1 clock */
#endif /* not GD32H75E */
    RCU_CAU        = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 3U),                         /*!< CAU clock */
    RCU_HAU        = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 4U),                         /*!< HAU clock */
    RCU_TRNG       = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 6U),                         /*!< TRNG clock */
    RCU_TMU        = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 7U),                         /*!< TMU clock */
    RCU_RAMECCMU1  = RCU_REGIDX_BIT(AHB2EN_REG_OFFSET, 8U),                         /*!< RAMECCMU1 clock */
    /* AHB3 peripherals */
    RCU_EXMC       = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 0U),                         /*!< EXMC clock */
#ifndef GD32H75E
    RCU_IPA        = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 1U),                         /*!< IPA clock */
    RCU_SDIO0      = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 2U),                         /*!< SDIO0 clock */
#endif /* not GD32H75E */
    RCU_MDMA       = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 3U),                         /*!< MDMMA clock */
    RCU_OSPIM      = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 4U),                         /*!< OSPIM clock */
    RCU_OSPI0      = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 5U),                         /*!< OSPI0 clock */
    RCU_OSPI1      = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 6U),                         /*!< OSPI1 clock */
#ifndef GD32H75E
    RCU_RTDEC0     = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 8U),                         /*!< RTDEC0 clock */
    RCU_RTDEC1     = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 9U),                         /*!< RTDEC1 clock */
#endif /* not GD32H75E */ 
    RCU_RAMECCMU0  = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 10U),                        /*!< RAMECCMU0 clock */
    RCU_CPU        = RCU_REGIDX_BIT(AHB3EN_REG_OFFSET, 15U),                        /*!< CPU clock */
    /* AHB4 peripherals */
    RCU_GPIOA      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 0U),                         /*!< GPIOA clock */
    RCU_GPIOB      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 1U),                         /*!< GPIOB clock */
    RCU_GPIOC      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 2U),                         /*!< GPIOC clock */
    RCU_GPIOD      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 3U),                         /*!< GPIOD clock */
    RCU_GPIOE      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 4U),                         /*!< GPIOE clock */
    RCU_GPIOF      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 5U),                         /*!< GPIOF clock */
    RCU_GPIOG      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 6U),                         /*!< GPIOG clock */
    RCU_GPIOH      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 7U),                         /*!< GPIOH clock */
    RCU_GPIOJ      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 8U),                         /*!< GPIOJ clock */
    RCU_GPIOK      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 9U),                         /*!< GPIOK clock */
    RCU_BKPSRAM    = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 13U),                        /*!< BKPSRAM clock */
    RCU_CRC        = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 14U),                        /*!< CRC clock */
#ifndef GD32H75E
    RCU_HWSEM      = RCU_REGIDX_BIT(AHB4EN_REG_OFFSET, 15U),                        /*!< HWSEM  clock */
#endif /* not GD32H75E */
    /* APB1 peripherals */
    RCU_TIMER1     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 0U),                         /*!< TIMER1 clock */
    RCU_TIMER2     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 1U),                         /*!< TIMER2 clock */
    RCU_TIMER3     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 2U),                         /*!< TIMER3 clock */
    RCU_TIMER4     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 3U),                         /*!< TIMER4 clock */
    RCU_TIMER5     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 4U),                         /*!< TIMER5 clock */
    RCU_TIMER6     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 5U),                         /*!< TIMER6 clock */
    RCU_TIMER22    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 6U),                         /*!< TIMER22 clock */
    RCU_TIMER23    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 7U),                         /*!< TIMER23 clock */
#ifndef GD32H75E
    RCU_TIMER30    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 8U),                         /*!< TIMER30 clock */
    RCU_TIMER31    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 9U),                         /*!< TIMER31 clock */
#endif /* not GD32H75E */
    RCU_TIMER50    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 10U),                        /*!< TIMER50 clock */
    RCU_TIMER51    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 11U),                        /*!< TIMER51 clock */
#ifndef GD32H75E
    RCU_RSPDIF     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 13U),                        /*!< RSPDIF clock */
#endif /* not GD32H75E */
    RCU_SPI1       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 14U),                        /*!< SPI1 clock */
    RCU_SPI2       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 15U),                        /*!< SPI2 clock */
#ifndef GD32H75E
    RCU_MDIO       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 16U),                        /*!< MDIO clock */
#endif /* not GD32H75E */
    RCU_USART1     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 17U),                        /*!< USART1 clock */
    RCU_USART2     = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 18U),                        /*!< USART2 clock */
    RCU_UART3      = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 19U),                        /*!< UART3 clock */
    RCU_UART4      = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 20U),                        /*!< UART4 clock */
    RCU_I2C0       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 21U),                        /*!< I2C0 clock */
    RCU_I2C1       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 22U),                        /*!< I2C1 clock */
    RCU_I2C2       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 23U),                        /*!< I2C2 clock */
    RCU_I2C3       = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 24U),                        /*!< I2C3 clock */
    RCU_CTC        = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 27U),                        /*!< CTC clock */
    RCU_DACHOLD    = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 28U),                        /*!< DACHOLD clock */
    RCU_DAC        = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 29U),                        /*!< DAC clock */
    RCU_UART6      = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 30U),                        /*!< UART6 clock */
    RCU_UART7      = RCU_REGIDX_BIT(APB1EN_REG_OFFSET, 31U),                        /*!< UART7 clock */
    /* APB2 peripherals */
    RCU_TIMER0     = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 0U),                         /*!< TIMER0 clock */
    RCU_TIMER7     = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 1U),                         /*!< TIMER7 clock */
    RCU_USART0     = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 4U),                         /*!< USART0 clock */
    RCU_USART5     = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 5U),                         /*!< USART5 clock */
    RCU_ADC0       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 8U),                         /*!< ADC0 clock */
    RCU_ADC1       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 9U),                         /*!< ADC1 clock */
    RCU_ADC2       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 10U),                        /*!< ADC2 clock */
    RCU_SPI0       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 12U),                        /*!< SPI0 clock */
    RCU_SPI3       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 13U),                        /*!< SPI3 clock */
    RCU_TIMER14    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 16U),                        /*!< TIMER14 clock */
    RCU_TIMER15    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 17U),                        /*!< TIMER15 clock */
    RCU_TIMER16    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 18U),                        /*!< TIMER16 clock */
    RCU_HPDF       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 19U),                        /*!< HPDF clock */
    RCU_SPI4       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 20U),                        /*!< SPI4 clock */
    RCU_SPI5       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 21U),                        /*!< SPI5 clock */
#ifndef GD32H75E
    RCU_SAI0       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 22U),                        /*!< SAI0 clock */
    RCU_SAI1       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 23U),                        /*!< SAI1 clock */
    RCU_SAI2       = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 24U),                        /*!< SAI2 clock */
#endif /* not GD32H75E */
    RCU_TIMER40    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 25U),                        /*!< TIMER40 clock */
    RCU_TIMER41    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 26U),                        /*!< TIMER41 clock */
    RCU_TIMER42    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 27U),                        /*!< TIMER42 clock */
    RCU_TIMER43    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 28U),                        /*!< TIMER43 clock */
    RCU_TIMER44    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 29U),                        /*!< TIMER44 clock */
    RCU_EDOUT      = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 30U),                        /*!< EDOUT clock */
    RCU_TRIGSEL    = RCU_REGIDX_BIT(APB2EN_REG_OFFSET, 31U),                        /*!< TRIGSEL clock */
    /* APB3 peripherals */
#ifndef GD32H75E
    RCU_TLI        = RCU_REGIDX_BIT(APB3EN_REG_OFFSET, 0U),                         /*!< TLI clock */
#endif /* not GD32H75E */
    RCU_WWDGT      = RCU_REGIDX_BIT(APB3EN_REG_OFFSET, 1U),                         /*!< WWDGT clock */
    /* APB4 peripherals */
    RCU_SYSCFG     = RCU_REGIDX_BIT(APB4EN_REG_OFFSET, 0U),                         /*!< SYSCFG  clock */
    RCU_CMP        = RCU_REGIDX_BIT(APB4EN_REG_OFFSET, 1U),                         /*!< CMP clock */
    RCU_VREF       = RCU_REGIDX_BIT(APB4EN_REG_OFFSET, 2U),                         /*!< VREF clock */
    RCU_LPDTS      = RCU_REGIDX_BIT(APB4EN_REG_OFFSET, 3U),                         /*!< LPDTS clock */
    RCU_PMU        = RCU_REGIDX_BIT(APB4EN_REG_OFFSET, 4U),                         /*!< PMU clock */
    RCU_RTC        = RCU_REGIDX_BIT(BDCTL_REG_OFFSET, 15U),                         /*!< RTC clock */
    /* APB2 additional peripherals */
    RCU_CAN0       = RCU_REGIDX_BIT(ADD_APB2EN_REG_OFFSET, 0U),                     /*!< CAN0 clock */
    RCU_CAN1       = RCU_REGIDX_BIT(ADD_APB2EN_REG_OFFSET, 1U),                     /*!< CAN1 clock */
    RCU_CAN2       = RCU_REGIDX_BIT(ADD_APB2EN_REG_OFFSET, 2U)                      /*!< CAN2 clock */
} rcu_periph_enum;
```

### 993 行

```c
typedef enum {
    /* AHB1 peripherals */
#ifndef GD32H75E
    RCU_ENET1_SLP       = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 0U),                  /*!< ENET1 clock when sleep mode */
    RCU_ENET1TX_SLP     = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 1U),                  /*!< ENET1 TX clock when sleep mode */
    RCU_ENET1RX_SLP     = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 2U),                  /*!< ENET1 RX clock when sleep mode */
    RCU_ENET1PTP_SLP    = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 3U),                  /*!< ENET1 PTP clock when sleep mode */
#endif /* not GD32H75E */
    RCU_USBHS0_SLP      = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 14U),                 /*!< USBHS0 clock when sleep mode */
    RCU_USBHS0ULPI_SLP  = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 15U),                 /*!< USBHS0ULPI clock when sleep mode */
    RCU_SRAM0_SLP       = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 16U),                 /*!< SRAM0 clock when sleep mode */
    RCU_SRAM1_SLP       = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 17U),                 /*!< SRAM1 clock when sleep mode */
    RCU_DMA0_SLP        = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 21U),                 /*!< DMA0 clock when sleep mode */
    RCU_DMA1_SLP        = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 22U),                 /*!< DMA1 clock when sleep mode */
    RCU_DMAMUX_SLP      = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 23U),                 /*!< DMAMUX clock when sleep mode */
#ifndef GD32H75E
    RCU_ENET0_SLP       = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 25U),                 /*!< ENET0 clock when sleep mode */
    RCU_ENET0TX_SLP     = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 26U),                 /*!< ENET0 TX clock when sleep mode */
    RCU_ENET0RX_SLP     = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 27U),                 /*!< ENET0 RX clock when sleep mode */
    RCU_ENET0PTP_SLP    = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 28U),                 /*!< ENET0 PTP clock when sleep mode */
#endif /* not GD32H75E */
    RCU_USBHS1_SLP      = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 29U),                 /*!< USBHS1 clock when sleep mode */
    RCU_USBHS1ULPI_SLP  = RCU_REGIDX_BIT(AHB1SPEN_REG_OFFSET, 30U),                 /*!< USBHS1ULPI clock when sleep mode */
    /* AHB2 peripherals */
#ifndef GD32H75E
    RCU_DCI_SLP         = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 0U),                  /*!< DCI clock when sleep mode */
#endif /* not GD32H75E */
    RCU_FAC_SLP         = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 1U),                  /*!< FAC clock when sleep mode */
#ifndef GD32H75E
    RCU_SDIO1_SLP       = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 2U),                  /*!< SDIO1 clock when sleep mode */
#endif /* not GD32H75E */
    RCU_CAU_SLP         = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 3U),                  /*!< CAU clock when sleep mode */
    RCU_HAU_SLP         = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 4U),                  /*!< HAU clock when sleep mode */
    RCU_TRNG_SLP        = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 6U),                  /*!< TRNG clock when sleep mode */
    RCU_TMU_SLP         = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 7U),                  /*!< TMU clock when sleep mode */
    RCU_RAMECCMU1_SLP   = RCU_REGIDX_BIT(AHB2SPEN_REG_OFFSET, 8U),                  /*!< RAMECCMU1 clock when sleep mode */
    /* AHB3 peripherals */
    RCU_EXMC_SLP        = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 0U),                  /*!< EXMC clock when sleep mode */
#ifndef GD32H75E
    RCU_IPA_SLP         = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 1U),                  /*!< IPA clock when sleep mode */
    RCU_SDIO0_SLP       = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 2U),                  /*!< SDIO0 clock when sleep mode */
#endif /* not GD32H75E */
    RCU_MDMA_SLP        = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 3U),                  /*!< MDMMA clock when sleep mode */
    RCU_OSPIM_SLP       = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 4U),                  /*!< OSPIM clock when sleep mode */
    RCU_OSPI0_SLP       = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 5U),                  /*!< OSPI0 clock when sleep mode */
    RCU_OSPI1_SLP       = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 6U),                  /*!< OSPI1 clock when sleep mode */
#ifndef GD32H75E
    RCU_RTDEC0_SLP      = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 8U),                  /*!< RTDEC0 clock when sleep mode */
    RCU_RTDEC1_SLP      = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 9U),                  /*!< RTDEC1 clock when sleep mode */
#endif /* not GD32H75E */
    RCU_RAMECCMU0_SLP   = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 10U),                 /*!< RAMECCMU0 clock when sleep mode */
    RCU_AXISRAM_SLP     = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 14U),                 /*!< AXISRAM clock when sleep mode */
    RCU_FMC_SLP         = RCU_REGIDX_BIT(AHB3SPEN_REG_OFFSET, 15U),                 /*!< FMC clock when sleep mode */
    /* AHB4 peripherals */
    RCU_GPIOA_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 0U),                  /*!< GPIOA clock when sleep mode */
    RCU_GPIOB_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 1U),                  /*!< GPIOB clock when sleep mode */
    RCU_GPIOC_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 2U),                  /*!< GPIOC clock when sleep mode */
    RCU_GPIOD_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 3U),                  /*!< GPIOD clock when sleep mode */
    RCU_GPIOE_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 4U),                  /*!< GPIOE clock when sleep mode */
    RCU_GPIOF_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 5U),                  /*!< GPIOF clock when sleep mode */
    RCU_GPIOG_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 6U),                  /*!< GPIOG clock when sleep mode */
    RCU_GPIOH_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 7U),                  /*!< GPIOH clock when sleep mode */
    RCU_GPIOJ_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 8U),                  /*!< GPIOJ clock when sleep mode */
    RCU_GPIOK_SLP       = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 9U),                  /*!< GPIOK clock when sleep mode */
    RCU_BKPSRAM_SLP     = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 13U),                 /*!< BKPSRAM clock when sleep mode */
    RCU_CRC_SLP         = RCU_REGIDX_BIT(AHB4SPEN_REG_OFFSET, 14U),                 /*!< CRC clock when sleep mode */
    /* APB1 peripherals */
    RCU_TIMER1_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 0U),                  /*!< TIMER1 clock when sleep mode */
    RCU_TIMER2_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 1U),                  /*!< TIMER2 clock when sleep mode */
    RCU_TIMER3_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 2U),                  /*!< TIMER3 clock when sleep mode */
    RCU_TIMER4_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 3U),                  /*!< TIMER4 clock when sleep mode */
    RCU_TIMER5_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 4U),                  /*!< TIMER5 clock when sleep mode */
    RCU_TIMER6_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 5U),                  /*!< TIMER6 clock when sleep mode */
    RCU_TIMER22_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 6U),                  /*!< TIMER22 clock when sleep mode */
    RCU_TIMER23_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 7U),                  /*!< TIMER23 clock when sleep mode */
#ifndef GD32H75E
    RCU_TIMER30_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 8U),                  /*!< TIMER30 clock when sleep mode */
    RCU_TIMER31_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 9U),                  /*!< TIMER31 clock when sleep mode */
#endif /* not GD32H75E */
    RCU_TIMER50_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 10U),                 /*!< TIMER50 clock when sleep mode */
    RCU_TIMER51_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 11U),                 /*!< TIMER51 clock when sleep mode */
#ifndef GD32H75E
    RCU_RSPDIF_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 13U),                 /*!< RSPDIF clock when sleep mode */
#endif /* not GD32H75E */
    RCU_SPI1_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 14U),                 /*!< SPI1 clock when sleep mode */
    RCU_SPI2_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 15U),                 /*!< SPI2 clock when sleep mode */
#ifndef GD32H75E
    RCU_MDIO_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 16U),                 /*!< MDIO clock when sleep mode */
#endif /* not GD32H75E */
    RCU_USART1_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 17U),                 /*!< USART1 clock when sleep mode */
    RCU_USART2_SLP      = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 18U),                 /*!< USART2 clock when sleep mode */
    RCU_UART3_SLP       = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 19U),                 /*!< UART3 clock when sleep mode */
    RCU_UART4_SLP       = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 20U),                 /*!< UART4 clock when sleep mode */
    RCU_I2C0_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 21U),                 /*!< I2C0 clock when sleep mode */
    RCU_I2C1_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 22U),                 /*!< I2C1 clock when sleep mode */
    RCU_I2C2_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 23U),                 /*!< I2C2 clock when sleep mode */
    RCU_I2C3_SLP        = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 24U),                 /*!< I2C3 clock when sleep mode */
    RCU_CTC_SLP         = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 27U),                 /*!< CTC clock when sleep mode */
    RCU_DACHOLD_SLP     = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 28U),                 /*!< DACHOLD clock when sleep mode */
    RCU_DAC_SLP         = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 29U),                 /*!< DAC clock when sleep mode */
    RCU_UART6_SLP       = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 30U),                 /*!< UART6 clock when sleep mode */
    RCU_UART7_SLP       = RCU_REGIDX_BIT(APB1SPEN_REG_OFFSET, 31U),                 /*!< UART7 clock when sleep mode */
    /* APB2 peripherals */
    RCU_TIMER0_SLP      = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 0U),                  /*!< TIMER0 clock when sleep mode */
    RCU_TIMER7_SLP      = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 1U),                  /*!< TIMER7 clock when sleep mode */
    RCU_USART0_SLP      = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 4U),                  /*!< USART0 clock when sleep mode */
    RCU_USART5_SLP      = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 5U),                  /*!< USART5 clock when sleep mode */
    RCU_ADC0_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 8U),                  /*!< ADC0 clock when sleep mode */
    RCU_ADC1_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 9U),                  /*!< ADC1 clock when sleep mode */
    RCU_ADC2_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 10U),                 /*!< ADC2 clock when sleep mode */
    RCU_SPI0_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 12U),                 /*!< SPI0 clock when sleep mode */
    RCU_SPI3_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 13U),                 /*!< SPI3 clock when sleep mode */
    RCU_TIMER14_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 16U),                 /*!< TIMER14 clock when sleep mode */
    RCU_TIMER15_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 17U),                 /*!< TIMER15 clock when sleep mode */
    RCU_TIMER16_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 18U),                 /*!< TIMER16 clock when sleep mode */
    RCU_HPDF_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 19U),                 /*!< HPDF clock when sleep mode */
    RCU_SPI4_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 20U),                 /*!< SPI4 clock when sleep mode */
    RCU_SPI5_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 21U),                 /*!< SPI5 clock when sleep mode */
#ifndef GD32H75E
    RCU_SAI0_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 22U),                 /*!< SAI0 clock when sleep mode */
    RCU_SAI1_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 23U),                 /*!< SAI1 clock when sleep mode */
    RCU_SAI2_SLP        = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 24U),                 /*!< SAI2 clock when sleep mode */
#endif /* not GD32H75E */
    RCU_TIMER40_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 25U),                 /*!< TIMER40 clock when sleep mode */
    RCU_TIMER41_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 26U),                 /*!< TIMER41 clock when sleep mode */
    RCU_TIMER42_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 27U),                 /*!< TIMER42 clock when sleep mode */
    RCU_TIMER43_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 28U),                 /*!< TIMER43 clock when sleep mode */
    RCU_TIMER44_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 29U),                 /*!< TIMER44 clock when sleep mode */
    RCU_EDOUT_SLP       = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 30U),                 /*!< EDOUT clock when sleep mode */
    RCU_TRIGSEL_SLP     = RCU_REGIDX_BIT(APB2SPEN_REG_OFFSET, 31U),                 /*!< TRIGSEL clock when sleep mode */
    /* APB3 peripherals */
#ifndef GD32H75E
    RCU_TLI_SLP         = RCU_REGIDX_BIT(APB3SPEN_REG_OFFSET, 0U),                  /*!< TLI clock when sleep mode */
#endif /* not GD32H75E */
    RCU_WWDGT_SLP       = RCU_REGIDX_BIT(APB3SPEN_REG_OFFSET, 1U),                  /*!< WWDGT clock when sleep mode */
    /* APB4 peripherals */
    RCU_SYSCFG_SLP      = RCU_REGIDX_BIT(APB4SPEN_REG_OFFSET, 0U),                  /*!< SYSCFG clock when sleep mode */
    RCU_CMP_SLP         = RCU_REGIDX_BIT(APB4SPEN_REG_OFFSET, 1U),                  /*!< CMP clock when sleep mode */
    RCU_VREF_SLP        = RCU_REGIDX_BIT(APB4SPEN_REG_OFFSET, 2U),                  /*!< VREF clock when sleep mode */
    RCU_LPDTS_SLP       = RCU_REGIDX_BIT(APB4SPEN_REG_OFFSET, 3U),                  /*!< LPDTS clock when sleep mode */
    RCU_PMU_SLP         = RCU_REGIDX_BIT(APB4SPEN_REG_OFFSET, 4U),                  /*!< PMU clock when sleep mode */
    /* APB2 additional peripherals */
    RCU_CAN0_SLP        = RCU_REGIDX_BIT(ADD_APB2SPEN_REG_OFFSET, 0U),              /*!< CAN0 clock when sleep mode */
    RCU_CAN1_SLP        = RCU_REGIDX_BIT(ADD_APB2SPEN_REG_OFFSET, 1U),              /*!< CAN1 clock when sleep mode */
    RCU_CAN2_SLP        = RCU_REGIDX_BIT(ADD_APB2SPEN_REG_OFFSET, 2U)               /*!< CAN2 clock when sleep mode */
} rcu_periph_sleep_enum;
```

### 1141 行

```c
typedef enum {
    /* AHB1 peripherals */
#ifndef GD32H75E
    RCU_ENET1RST     = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 0U),                      /*!< ENET1 clock reset */
#endif /* not GD32H75E */
    RCU_USBHS0RST    = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 14U),                     /*!< USBHS0 clock reset */
    RCU_DMA0RST      = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 21U),                     /*!< DMA0 clock reset */
    RCU_DMA1RST      = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 22U),                     /*!< DMA1 clock reset */
    RCU_DMAMUXRST    = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 23U),                     /*!< DMAMUX clock reset */
#ifndef GD32H75E
    RCU_ENET0RST     = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 25U),                     /*!< ENET clock reset */
#endif /* not GD32H75E */
    RCU_USBHS1RST    = RCU_REGIDX_BIT(AHB1RST_REG_OFFSET, 29U),                     /*!< USBHS1HS clock reset */
    /* AHB2 peripherals */
#ifndef GD32H75E
    RCU_DCIRST       = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 0U),                      /*!< DCI clock reset */
#endif /* not GD32H75E */
    RCU_FACRST       = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 1U),                      /*!< FAC clock reset */
#ifndef GD32H75E
    RCU_SDIO1RST     = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 2U),                      /*!< SDIO1 clock reset */
#endif /* not GD32H75E */
    RCU_CAURST       = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 3U),                      /*!< CAU clock reset */
    RCU_HAURST       = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 4U),                      /*!< HAU clock reset */
    RCU_TRNGRST      = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 6U),                      /*!< TRNG clock reset */
    RCU_TMURST       = RCU_REGIDX_BIT(AHB2RST_REG_OFFSET, 7U),                      /*!< TMU clock reset */
    /* AHB3 peripherals */
    RCU_EXMCRST      = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 0U),                      /*!< EXMC clock reset */
#ifndef GD32H75E
    RCU_IPARST       = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 1U),                      /*!< IPA clock reset */
    RCU_SDIO0RST     = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 2U),                      /*!< SDIO0 clock reset */
#endif /* not GD32H75E */
    RCU_MDMARST      = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 3U),                      /*!< MDMMA clock reset */
    RCU_OSPIMRST     = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 4U),                      /*!< OSPIM clock reset */
    RCU_OSPI0RST     = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 5U),                      /*!< OSPI0 clock reset */
    RCU_OSPI1RST     = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 6U),                      /*!< OSPI1 clock reset */
#ifndef GD32H75E
    RCU_RTDEC0RST    = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 8U),                      /*!< RTDEC0 clock reset */
    RCU_RTDEC1RST    = RCU_REGIDX_BIT(AHB3RST_REG_OFFSET, 9U),                      /*!< RTDEC1 clock reset */
#endif /* not GD32H75E */
    /* AHB4 peripherals */
    RCU_GPIOARST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 0U),                      /*!< GPIOA clock reset */
    RCU_GPIOBRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 1U),                      /*!< GPIOB clock reset */
    RCU_GPIOCRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 2U),                      /*!< GPIOC clock reset */
    RCU_GPIODRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 3U),                      /*!< GPIOD clock reset */
    RCU_GPIOERST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 4U),                      /*!< GPIOE clock reset */
    RCU_GPIOFRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 5U),                      /*!< GPIOF clock reset */
    RCU_GPIOGRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 6U),                      /*!< GPIOG clock reset */
    RCU_GPIOHRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 7U),                      /*!< GPIOH clock reset */
    RCU_GPIOJRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 8U),                      /*!< GPIOJ clock reset */
    RCU_GPIOKRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 9U),                      /*!< GPIOK clock reset */
    RCU_CRCRST       = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 14U),                     /*!< CRC clock reset */
#ifndef GD32H75E
    RCU_HWSEMRST     = RCU_REGIDX_BIT(AHB4RST_REG_OFFSET, 15U),                     /*!< HWSEM clock reset */
#endif /* not GD32H75E */
    /* APB1 peripherals */
    RCU_TIMER1RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 0U),                      /*!< TIMER1 clock reset */
    RCU_TIMER2RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 1U),                      /*!< TIMER2 clock reset */
    RCU_TIMER3RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 2U),                      /*!< TIMER3 clock reset */
    RCU_TIMER4RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 3U),                      /*!< TIMER4 clock reset */
    RCU_TIMER5RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 4U),                      /*!< TIMER5 clock reset */
    RCU_TIMER6RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 5U),                      /*!< TIMER6 clock reset */
    RCU_TIMER22RST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 6U),                      /*!< TIMER22 clock reset */
    RCU_TIMER23RST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 7U),                      /*!< TIMER23 clock reset */
#ifndef GD32H75E
    RCU_TIMER30RST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 8U),                      /*!< TIMER30 clock reset */
    RCU_TIMER31RST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 9U),                      /*!< TIMER31 clock reset */
#endif /* not GD32H75E */
    RCU_TIMER50RST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 10U),                     /*!< TIMER50 clock reset */
    RCU_TIMER51RST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 11U),                     /*!< TIMER51 clock reset */
#ifndef GD32H75E
    RCU_RSPDIFRST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 13U),                     /*!< RSPDIF clock reset */
#endif /* not GD32H75E */
    RCU_SPI1RST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 14U),                     /*!< SPI1 clock reset */
    RCU_SPI2RST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 15U),                     /*!< SPI2 clock reset */
#ifndef GD32H75E
    RCU_MDIORST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 16U),                     /*!< MDIO clock reset */
#endif /* not GD32H75E */
    RCU_USART1RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 17U),                     /*!< USART1 clock reset */
    RCU_USART2RST    = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 18U),                     /*!< USART2 clock reset */
    RCU_UART3RST     = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 19U),                     /*!< UART3 clock reset */
    RCU_UART4RST     = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 20U),                     /*!< UART4 clock reset */
    RCU_I2C0RST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 21U),                     /*!< I2C0 clock reset */
    RCU_I2C1RST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 22U),                     /*!< I2C1 clock reset */
    RCU_I2C2RST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 23U),                     /*!< I2C2 clock reset */
    RCU_I2C3RST      = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 24U),                     /*!< I2C3 clock reset */
    RCU_CTCRST       = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 27U),                     /*!< CTC clock reset */
    RCU_DACHOLDRST   = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 28U),                     /*!< DACHOLD clock reset */
    RCU_DACRST       = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 29U),                     /*!< DAC clock reset */
    RCU_UART6RST     = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 30U),                     /*!< UART6 clock reset */
    RCU_UART7RST     = RCU_REGIDX_BIT(APB1RST_REG_OFFSET, 31U),                     /*!< UART7 clock reset */
    /* APB2 peripherals */
    RCU_TIMER0RST    = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 0U),                      /*!< TIMER0 clock reset */
    RCU_TIMER7RST    = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 1U),                      /*!< TIMER7 clock reset */
    RCU_USART0RST    = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 4U),                      /*!< USART0 clock reset */
    RCU_USART5RST    = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 5U),                      /*!< USART5 clock reset */
    RCU_ADC0RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 8U),                      /*!< ADC0 clock reset */
    RCU_ADC1RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 9U),                      /*!< ADC1 clock reset */
    RCU_ADC2RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 10U),                     /*!< ADC2 clock reset */
    RCU_SPI0RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 12U),                     /*!< SPI0 clock reset */
    RCU_SPI3RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 13U),                     /*!< SPI3 clock reset */
    RCU_TIMER14RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 16U),                     /*!< TIMER14 clock reset */
    RCU_TIMER15RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 17U),                     /*!< TIMER15 clock reset */
    RCU_TIMER16RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 18U),                     /*!< TIMER16 clock reset */
    RCU_HPDFRST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 19U),                     /*!< HPDF clock reset */
    RCU_SPI4RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 20U),                     /*!< SPI4 clock reset */
    RCU_SPI5RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 21U),                     /*!< SPI5 clock reset */
#ifndef GD32H75E
    RCU_SAI0RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 22U),                     /*!< SAI0 clock reset */
    RCU_SAI1RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 23U),                     /*!< SAI1 clock reset */
    RCU_SAI2RST      = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 24U),                     /*!< SAI2 clock reset */
#endif /* not GD32H75E */
    RCU_TIMER40RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 25U),                     /*!< TIMER40 clock reset */
    RCU_TIMER41RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 26U),                     /*!< TIMER41 clock reset */
    RCU_TIMER42RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 27U),                     /*!< TIMER42 clock reset */
    RCU_TIMER43RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 28U),                     /*!< TIMER43 clock reset */
    RCU_TIMER44RST   = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 29U),                     /*!< TIMER44 clock reset */
    RCU_EDOUTRST     = RCU_REGIDX_BIT(APB2RST_REG_OFFSET, 30U),                     /*!< EDOUT clock reset */
    /* APB3 peripherals */
#ifndef GD32H75E
    RCU_TLIRST       = RCU_REGIDX_BIT(APB3RST_REG_OFFSET, 0U),                      /*!< TLI clock reset */
#endif /* not GD32H75E */
    RCU_WWDGTRST     = RCU_REGIDX_BIT(APB3RST_REG_OFFSET, 1U),                      /*!< WWDGT clock reset */
    /* APB4 peripherals */
    RCU_SYSCFGRST    = RCU_REGIDX_BIT(APB4RST_REG_OFFSET, 0U),                      /*!< SYSCFG clock reset */
    RCU_CMPRST       = RCU_REGIDX_BIT(APB4RST_REG_OFFSET, 1U),                      /*!< CMP clock reset */
    RCU_VREFRST      = RCU_REGIDX_BIT(APB4RST_REG_OFFSET, 2U),                      /*!< VREF clock reset */
    RCU_LPDTSRST     = RCU_REGIDX_BIT(APB4RST_REG_OFFSET, 3U),                      /*!< LPDTS clock reset */
    RCU_PMURST       = RCU_REGIDX_BIT(APB4RST_REG_OFFSET, 4U),                      /*!< PMU clock reset */
    /* APB2 additional peripherals */
    RCU_CAN0RST      = RCU_REGIDX_BIT(ADD_APB2RST_REG_OFFSET, 0U),                  /*!< CAN0 clock reset */
    RCU_CAN1RST      = RCU_REGIDX_BIT(ADD_APB2RST_REG_OFFSET, 1U),                  /*!< CAN1 clock reset */
    RCU_CAN2RST      = RCU_REGIDX_BIT(ADD_APB2RST_REG_OFFSET, 2U)                   /*!< CAN2 clock reset */
} rcu_periph_reset_enum;
```

### 1276 行

```c
typedef enum {
    /* clock stabilization flags */
    RCU_FLAG_IRC64MSTB     = RCU_REGIDX_BIT(CTL_REG_OFFSET, 31U),                   /*!< IRC64M stabilization flags */
    RCU_FLAG_HXTALSTB      = RCU_REGIDX_BIT(CTL_REG_OFFSET, 17U),                   /*!< HXTAL stabilization flags */
    RCU_FLAG_PLL0STB       = RCU_REGIDX_BIT(CTL_REG_OFFSET, 25U),                   /*!< PLL0 stabilization flags */
    RCU_FLAG_PLL1STB       = RCU_REGIDX_BIT(CTL_REG_OFFSET, 27U),                   /*!< PLL1 stabilization flags */
    RCU_FLAG_PLL2STB       = RCU_REGIDX_BIT(CTL_REG_OFFSET, 29U),                   /*!< PLL2 stabilization flags */
    RCU_FLAG_LXTALSTB      = RCU_REGIDX_BIT(BDCTL_REG_OFFSET, 1U),                  /*!< LXTAL stabilization flags */
    RCU_FLAG_IRC32KSTB     = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 1U),                 /*!< IRC32K stabilization flags */
    RCU_FLAG_IRC48MSTB     = RCU_REGIDX_BIT(ADDCTL0_REG_OFFSET, 17U),               /*!< IRC48M stabilization flags */
    RCU_FLAG_LPIRC4MSTB    = RCU_REGIDX_BIT(ADDCTL1_REG_OFFSET, 1U),                /*!< LPIRC4M stabilization flags */
    RCU_FLAG_PLLUSBHS0STB  = RCU_REGIDX_BIT(ADDCTL1_REG_OFFSET, 29U),               /*!< PLLUSBHS0 stabilization flags */
    RCU_FLAG_PLLUSBHS1STB  = RCU_REGIDX_BIT(ADDCTL1_REG_OFFSET, 31U),               /*!< PLLUSBHS1 stabilization flags */
    /* clock failure flag */
    RCU_FLAG_LCKMD         = RCU_REGIDX_BIT(BDCTL_REG_OFFSET, 6U),                  /*!< LXTAL clock failure detection flags */
    /* reset source flags */
    RCU_FLAG_BORRST        = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 25U),                /*!< BOR reset flags */
    RCU_FLAG_EPRST         = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 26U),                /*!< External PIN reset flags */
    RCU_FLAG_PORRST        = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 27U),                /*!< power reset flags */
    RCU_FLAG_SWRST         = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 28U),                /*!< Software reset flags */
    RCU_FLAG_FWDGTRST      = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 29U),                /*!< FWDGT reset flags */
    RCU_FLAG_WWDGTRST      = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 30U),                /*!< WWDGT reset flags */
    RCU_FLAG_LPRST         = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 31U)                 /*!< low-power reset flags */
} rcu_flag_enum;
```

### 1302 行

```c
typedef enum {
    RCU_INT_FLAG_IRC32KSTB      = RCU_REGIDX_BIT(INT_REG_OFFSET, 0U),               /*!< IRC32K stabilization interrupt flag */
    RCU_INT_FLAG_LXTALSTB       = RCU_REGIDX_BIT(INT_REG_OFFSET, 1U),               /*!< LXTAL stabilization interrupt flag */
    RCU_INT_FLAG_IRC64MSTB      = RCU_REGIDX_BIT(INT_REG_OFFSET, 2U),               /*!< IRC64M stabilization interrupt flag */
    RCU_INT_FLAG_HXTALSTB       = RCU_REGIDX_BIT(INT_REG_OFFSET, 3U),               /*!< HXTAL stabilization interrupt flag */
    RCU_INT_FLAG_PLL0STB        = RCU_REGIDX_BIT(INT_REG_OFFSET, 4U),               /*!< PLL0 stabilization interrupt flag */
    RCU_INT_FLAG_PLL1STB        = RCU_REGIDX_BIT(INT_REG_OFFSET, 5U),               /*!< PLL1 stabilization interrupt flag */
    RCU_INT_FLAG_PLL2STB        = RCU_REGIDX_BIT(INT_REG_OFFSET, 6U),               /*!< PLL2 stabilization interrupt flag */
    RCU_INT_FLAG_CKM            = RCU_REGIDX_BIT(INT_REG_OFFSET, 7U),               /*!< HXTAL clock stuck interrupt flag */
    RCU_INT_FLAG_LCKM           = RCU_REGIDX_BIT(INT_REG_OFFSET, 27U),              /*!< LXTAL clock stuck interrupt flag */
    RCU_INT_FLAG_LPIRC4MSTB     = RCU_REGIDX_BIT(INT_REG_OFFSET, 24U),              /*!< LPIRC4M stabilization interrupt flag */
    RCU_INT_FLAG_IRC48MSTB      = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 6U),            /*!< IRC48M stabilization interrupt flag */
    RCU_INT_FLAG_PLLUSBHS0STB   = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 4U),            /*!< PLLUSBHS0 stabilization interrupt flag */
    RCU_INT_FLAG_PLLUSBHS1STB   = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 5U)             /*!< PLLUSBHS1 stabilization interrupt flag */
} rcu_int_flag_enum;
```

### 1319 行

```c
typedef enum {
    RCU_INT_FLAG_IRC32KSTB_CLR      = RCU_REGIDX_BIT(INT_REG_OFFSET, 16U),          /*!< IRC32K stabilization interrupt flags clear */
    RCU_INT_FLAG_LXTALSTB_CLR       = RCU_REGIDX_BIT(INT_REG_OFFSET, 17U),          /*!< LXTAL stabilization interrupt flags clear */
    RCU_INT_FLAG_IRC64MSTB_CLR      = RCU_REGIDX_BIT(INT_REG_OFFSET, 18U),          /*!< IRC64M stabilization interrupt flags clear */
    RCU_INT_FLAG_HXTALSTB_CLR       = RCU_REGIDX_BIT(INT_REG_OFFSET, 19U),          /*!< HXTAL stabilization interrupt flags clear */
    RCU_INT_FLAG_PLL0STB_CLR        = RCU_REGIDX_BIT(INT_REG_OFFSET, 20U),          /*!< PLL0 stabilization interrupt flags clear */
    RCU_INT_FLAG_PLL1STB_CLR        = RCU_REGIDX_BIT(INT_REG_OFFSET, 21U),          /*!< PLL1 stabilization interrupt flags clear */
    RCU_INT_FLAG_PLL2STB_CLR        = RCU_REGIDX_BIT(INT_REG_OFFSET, 22U),          /*!< PLL2 stabilization interrupt flags clear */
    RCU_INT_FLAG_CKM_CLR            = RCU_REGIDX_BIT(INT_REG_OFFSET, 23U),          /*!< HXTAL clock stuck interrupt flags clear */
    RCU_INT_FLAG_LCKM_CLR           = RCU_REGIDX_BIT(INT_REG_OFFSET, 28U),          /*!< LXTAL clock stuck interrupt flags clear */
    RCU_INT_FLAG_LPIRC4MSTB_CLR     = RCU_REGIDX_BIT(INT_REG_OFFSET, 26U),          /*!< LPIRC4M  stabilization interrupt flag clear */
    RCU_INT_FLAG_IRC48MSTB_CLR      = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 22U),       /*!< IRC48M stabilization interrupt flag clear */
    RCU_INT_FLAG_PLLUSBHS0STB_CLR   = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 20U),       /*!< PLLUSBHS0 stabilization interrupt flag clear */
    RCU_INT_FLAG_PLLUSBHS1STB_CLR   = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 21U)        /*!< PLLUSBHS1 stabilization interrupt flag clear */
} rcu_int_flag_clear_enum;
```

### 1336 行

```c
typedef enum {
    RCU_INT_IRC32KSTB               = RCU_REGIDX_BIT(INT_REG_OFFSET, 8U),           /*!< IRC32K stabilization interrupt */
    RCU_INT_LXTALSTB                = RCU_REGIDX_BIT(INT_REG_OFFSET, 9U),           /*!< LXTAL stabilization interrupt */
    RCU_INT_IRC64MSTB               = RCU_REGIDX_BIT(INT_REG_OFFSET, 10U),          /*!< IRC64M stabilization interrupt */
    RCU_INT_HXTALSTB                = RCU_REGIDX_BIT(INT_REG_OFFSET, 11U),          /*!< HXTAL stabilization interrupt */
    RCU_INT_PLL0STB                 = RCU_REGIDX_BIT(INT_REG_OFFSET, 12U),          /*!< PLL0 stabilization interrupt */
    RCU_INT_PLL1STB                 = RCU_REGIDX_BIT(INT_REG_OFFSET, 13U),          /*!< PLL1 stabilization interrupt */
    RCU_INT_PLL2STB                 = RCU_REGIDX_BIT(INT_REG_OFFSET, 14U),          /*!< PLL2 stabilization interrupt */
    RCU_INT_IRC48MSTB               = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 14U),       /*!< internal 48 MHz RC oscillator stabilization interrupt */
    RCU_INT_LPIRC4MSTB              = RCU_REGIDX_BIT(INT_REG_OFFSET, 25U),          /*!< LPIRC4M stabilization interrupt */
    RCU_INT_PLLUSBHS0STB            = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 12U),       /*!< PLLUSBHS0 stabilization interrupt */
    RCU_INT_PLLUSBHS1STB            = RCU_REGIDX_BIT(ADDINT_REG_OFFSET, 13U)        /*!< PLLUSBHS1 stabilization interrupt */
} rcu_int_enum;
```

### 1351 行

```c
typedef enum {
    RCU_HXTAL                       = RCU_REGIDX_BIT(CTL_REG_OFFSET, 16U),          /*!< HXTAL */
    RCU_LXTAL                       = RCU_REGIDX_BIT(BDCTL_REG_OFFSET, 0U),         /*!< LXTAL */
    RCU_IRC64M                      = RCU_REGIDX_BIT(CTL_REG_OFFSET, 30U),          /*!< IRC64M */
    RCU_IRC48M                      = RCU_REGIDX_BIT(ADDCTL0_REG_OFFSET, 16U),      /*!< IRC48M */
    RCU_IRC32K                      = RCU_REGIDX_BIT(RSTSCK_REG_OFFSET, 0U),        /*!< IRC32K */
    RCU_LPIRC4M                     = RCU_REGIDX_BIT(ADDCTL1_REG_OFFSET, 0U),       /*!< LPIRC4M */
    RCU_PLL0_CK                     = RCU_REGIDX_BIT(CTL_REG_OFFSET, 24U),          /*!< PLL0 */
    RCU_PLL1_CK                     = RCU_REGIDX_BIT(CTL_REG_OFFSET, 26U),          /*!< PLL1 */
    RCU_PLL2_CK                     = RCU_REGIDX_BIT(CTL_REG_OFFSET, 28U),          /*!< PLL2 */
    RCU_PLLUSBHS0_CK                = RCU_REGIDX_BIT(ADDCTL1_REG_OFFSET, 28U),      /*!< PLLUSBHS0 */
    RCU_PLLUSBHS1_CK                = RCU_REGIDX_BIT(ADDCTL1_REG_OFFSET, 30U)       /*!< PLLUSBHS1 */
} rcu_osci_type_enum;
```

### 1366 行

```c
typedef enum {
    CK_SYS = 0U,                                                                    /*!< system clock */
    CK_AHB,                                                                         /*!< AHB clock */
    CK_APB1,                                                                        /*!< APB1 clock */
    CK_APB2,                                                                        /*!< APB2 clock */
    CK_APB3,                                                                        /*!< APB3 clock */
    CK_APB4,                                                                        /*!< APB4 clock */
    CK_PLL0P,                                                                       /*!< PLL0P clock */
    CK_PLL0Q,                                                                       /*!< PLL0Q clock */
    CK_PLL0R,                                                                       /*!< PLL0R clock */
    CK_PLL1P,                                                                       /*!< PLL1P clock */
    CK_PLL1Q,                                                                       /*!< PLL1Q clock */
    CK_PLL1R,                                                                       /*!< PLL1R clock */
    CK_PLL2P,                                                                       /*!< PLL2P clock */
    CK_PLL2Q,                                                                       /*!< PLL2Q clock */
    CK_PLL2R,                                                                       /*!< PLL2R clock */
    CK_PER,                                                                         /*!< PER clock */
    CK_USART0,                                                                      /*!< USART0 clock */
    CK_USART1,                                                                      /*!< USART1 clock */
    CK_USART2,                                                                      /*!< USART2 clock */
    CK_USART5,                                                                      /*!< USART5 clock */
    CK_IRC64MDIV,                                                                   /*!< IRC64MDIV clock */
    CK_HXTAL,                                                                       /*!< HXTAL clock */
    CK_LPIRC4M                                                                      /*!< LPIRC4M clock */
} rcu_clock_freq_enum;
```

### 1392 行

```c
typedef enum {
    IDX_USART0 = 0U,                                                                /*!< idnex of USART0 */
    IDX_USART1,                                                                     /*!< idnex of USART1 */
    IDX_USART2,                                                                     /*!< idnex of USART2 */
    IDX_USART5                                                                      /*!< idnex of USART5 */
} usart_idx_enum;
```

### 1399 行

```c
typedef enum {
    IDX_I2C0 = 0U,                                                                  /*!< idnex of I2C0 */
    IDX_I2C1,                                                                       /*!< idnex of I2C1 */
    IDX_I2C2,                                                                       /*!< idnex of I2C2 */
    IDX_I2C3,                                                                       /*!< idnex of I2C2 */
} i2c_idx_enum;
```

### 1406 行

```c
typedef enum {
    IDX_CAN0 = 0U,                                                                  /*!< idnex of CAN0 */
    IDX_CAN1,                                                                       /*!< idnex of CAN1 */
    IDX_CAN2,                                                                       /*!< idnex of CAN2 */
} can_idx_enum;
```

### 1413 行

```c
typedef enum {
    IDX_SAI0 = 0U,                                                                  /*!< idnex of SAI0 */
    IDX_SAI1                                                                        /*!< idnex of SAI1 */
} sai_idx_enum;
```

### 1418 行

```c
typedef enum {
    IDX_SAI2B0 = 0U,                                                                /*!< idnex of SAI2B0 */
    IDX_SAI2B1                                                                      /*!< idnex of SAI2B1 */
} sai2b_idx_enum;
```

### 1424 行

```c
typedef enum {
    IDX_ADC0 = 0U,                                                                  /*!< idnex of ADC0 */
    IDX_ADC1,                                                                       /*!< idnex of ADC1 */
    IDX_ADC2                                                                        /*!< idnex of ADC2 */
} adc_idx_enum;
```

### 1430 行

```c
typedef enum {
    IDX_USBHS0 = 0U,                                                                /*!< idnex of USBHS0 */
    IDX_USBHS1                                                                      /*!< idnex of USBHS1 */
} usbhs_idx_enum;
```

### 1435 行

```c
typedef enum {
    IDX_PLL0 = 0U,                                                                  /*!< idnex of PLL0 */
    IDX_PLL1,                                                                       /*!< idnex of PLL1 */
    IDX_PLL2                                                                        /*!< idnex of PLL2 */
} pll_idx_enum;
```

### 1442 行

```c
typedef enum {
    IDX_SDIO0 = 0U,                                                                 /*!< idnex of SDIO0 */
    IDX_SDIO1                                                                       /*!< idnex of SDIO1 */
} sdio_idx_enum;
```

### 1448 行

```c
typedef enum {
    IDX_SPI0 = 0U,                                                                  /*!< idnex of SPI0 */
    IDX_SPI1,                                                                       /*!< idnex of SPI1 */
    IDX_SPI2,                                                                       /*!< idnex of SPI2 */
    IDX_SPI3,                                                                       /*!< idnex of SPI3 */
    IDX_SPI4,                                                                       /*!< idnex of SPI4 */
    IDX_SPI5                                                                        /*!< idnex of SPI5 */
} spi_idx_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
