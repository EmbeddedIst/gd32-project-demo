# GD32H73X 75X ERR REPORT API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_err_report.h](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 1 个顶层函数声明/内联函数。

### `fw_debug_report_err`

```c
void fw_debug_report_err(uint16_t moduleid, uint16_t apiid, uint8_t errid);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[gd32h73x_75x_err_report.h:125](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L125)。

## 宏、寄存器与常量

共 59 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `ERR_REPORT_BUFFER_SIZE` | `2U` | — | \[41\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L41) |
| `ADC_MODULE_ID` | `((uint8_t)0x01U)` | ADC module ID | \[44\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L44) |
| `AXIIM_MODULE_ID` | `((uint8_t)0x02U)` | AXIIM module ID | \[45\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L45) |
| `CAN_MODULE_ID` | `((uint8_t)0x03U)` | CAN module ID | \[46\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L46) |
| `CAU_MODULE_ID` | `((uint8_t)0x04U)` | CAU module ID | \[47\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L47) |
| `CMP_MODULE_ID` | `((uint8_t)0x05U)` | CMP module ID | \[48\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L48) |
| `CPDM_MODULE_ID` | `((uint8_t)0x06U)` | CPDM module ID | \[49\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L49) |
| `CRC_MODULE_ID` | `((uint8_t)0x07U)` | CRC module ID | \[50\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L50) |
| `CTC_MODULE_ID` | `((uint8_t)0x08U)` | CTC module ID | \[51\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L51) |
| `DAC_MODULE_ID` | `((uint8_t)0x09U)` | DAC module ID | \[52\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L52) |
| `DBG_MODULE_ID` | `((uint8_t)0x0AU)` | DBG module ID | \[53\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L53) |
| `DCI_MODULE_ID` | `((uint8_t)0x0BU)` | DCI module ID | \[54\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L54) |
| `DMA_MODULE_ID` | `((uint8_t)0x0CU)` | DMA module ID | \[55\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L55) |
| `EDOUT_MODULE_ID` | `((uint8_t)0x0DU)` | EDOUT module ID | \[56\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L56) |
| `EFUSE_MODULE_ID` | `((uint8_t)0x0EU)` | EFUSE module ID | \[57\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L57) |
| `ENET_MODULE_ID` | `((uint8_t)0x0FU)` | ENET module ID | \[58\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L58) |
| `EXMC_MODULE_ID` | `((uint8_t)0x10U)` | EXMC module ID | \[59\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L59) |
| `EXTI_MODULE_ID` | `((uint8_t)0x11U)` | EXTI module ID | \[60\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L60) |
| `FAC_MODULE_ID` | `((uint8_t)0x12U)` | FAC module ID | \[61\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L61) |
| `FMC_MODULE_ID` | `((uint8_t)0x13U)` | FMC module ID | \[62\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L62) |
| `FWDGT_MODULE_ID` | `((uint8_t)0x14U)` | FWDGT module ID | \[63\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L63) |
| `GPIO_MODULE_ID` | `((uint8_t)0x15U)` | GPIO module ID | \[64\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L64) |
| `HAU_MODULE_ID` | `((uint8_t)0x16U)` | HAU module ID | \[65\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L65) |
| `HPDF_MODULE_ID` | `((uint8_t)0x17U)` | HPDF module ID | \[66\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L66) |
| `HWSEM_MODULE_ID` | `((uint8_t)0x18U)` | HWSEM module ID | \[67\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L67) |
| `I2C_MODULE_ID` | `((uint8_t)0x19U)` | I2C module ID | \[68\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L68) |
| `IPA_MODULE_ID` | `((uint8_t)0x1AU)` | IPA module ID | \[69\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L69) |
| `LPDTS_MODULE_ID` | `((uint8_t)0x1BU)` | LPDTS module ID | \[70\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L70) |
| `MDIO_MODULE_ID` | `((uint8_t)0x1CU)` | MDIO module ID | \[71\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L71) |
| `MDMA_MODULE_ID` | `((uint8_t)0x1DU)` | MDMA module ID | \[72\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L72) |
| `MISC_MODULE_ID` | `((uint8_t)0x1EU)` | MISC module ID | \[73\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L73) |
| `OSPI_MODULE_ID` | `((uint8_t)0x1FU)` | OSPI module ID | \[74\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L74) |
| `OSPIM_MODULE_ID` | `((uint8_t)0x20U)` | OSPIM module ID | \[75\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L75) |
| `PMU_MODULE_ID` | `((uint8_t)0x21U)` | PMU module ID | \[76\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L76) |
| `RAMECCMU_MODULE_ID` | `((uint8_t)0x22U)` | RAMECCMU module ID | \[77\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L77) |
| `RCU_MODULE_ID` | `((uint8_t)0x23U)` | RCU module ID | \[78\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L78) |
| `RSPDIF_MODULE_ID` | `((uint8_t)0x24U)` | RSPDIF module ID | \[79\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L79) |
| `RTC_MODULE_ID` | `((uint8_t)0x25U)` | RTC module ID | \[80\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L80) |
| `RTDEC_MODULE_ID` | `((uint8_t)0x26U)` | RTDEC module ID | \[81\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L81) |
| `SAI_MODULE_ID` | `((uint8_t)0x27U)` | SAI module ID | \[82\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L82) |
| `SDIO_MODULE_ID` | `((uint8_t)0x28U)` | SDIO module ID | \[83\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L83) |
| `SPI_MODULE_ID` | `((uint8_t)0x29U)` | SPI module ID | \[84\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L84) |
| `SYSCFG_MODULE_ID` | `((uint8_t)0x2AU)` | SYSCFG module ID | \[85\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L85) |
| `TIMER_MODULE_ID` | `((uint8_t)0x2BU)` | TIMER module ID | \[86\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L86) |
| `TLI_MODULE_ID` | `((uint8_t)0x2CU)` | TLI module ID | \[87\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L87) |
| `TMU_MODULE_ID` | `((uint8_t)0x2DU)` | TMU module ID | \[88\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L88) |
| `TRIGSEL_MODULE_ID` | `((uint8_t)0x2EU)` | TRIGSEL module ID | \[89\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L89) |
| `TRNG_MODULE_ID` | `((uint8_t)0x2FU)` | TRNG module ID | \[90\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L90) |
| `USART_MODULE_ID` | `((uint8_t)0x30U)` | USART module ID | \[91\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L91) |
| `USBHS_MODULE_ID` | `((uint8_t)0x31U)` | USBHS module ID | \[92\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L92) |
| `VREF_MODULE_ID` | `((uint8_t)0x32U)` | VREF module ID | \[93\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L93) |
| `WWDGT_MODULE_ID` | `((uint8_t)0x33U)` | WWDGT module ID | \[94\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L94) |
| `ESC_MODULE_ID` | `((uint8_t)0x34U)` | ESC module ID | \[95\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L95) |
| `ERR_PERIPH` | `((uint8_t)0x01U)` | peripheral error | \[98\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L98) |
| `ERR_PARAM_POINTER` | `((uint8_t)0x02U)` | invalid pointer | \[99\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L99) |
| `ERR_PARAM_OUT_OF_RANGE` | `((uint8_t)0x03U)` | out of range | \[100\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L100) |
| `ERR_PARAM_INVALID` | `((uint8_t)0x04U)` | invalid parameter | \[101\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L101) |
| `API_ID(x)` | `((uint16_t)(x))` | API ID | \[104\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L104) |
| `NOT_VALID_POINTER(x)` | `((void *) 0 == (x))` | check the invalid pointer | \[107\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L107) |

## 类型定义

共 1 个 typedef 声明。

### 110 行

```c
typedef struct {
    /* module ID where the error occurred */
    uint16_t moduleid;
    /* API ID associated with the error */
    uint16_t apiid;
    /* error ID indicating the specific error type */
    uint8_t errid;
} err_report_struct;
```

## 外部变量

共 2 个非函数 extern 声明。
- `extern err_report_struct err_report_buffer\[ERR_REPORT_BUFFER_SIZE\];` — \[120\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L120)
- `extern uint8_t err_report_buff_index;` — \[122\](../CMSIS/GD/GD32H73x_75x/Include/gd32h73x_75x_err_report.h#L122)

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
