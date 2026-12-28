# CORE CM7 API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[core_cm7.h](../CMSIS/core_cm7.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 21 个顶层函数声明/内联函数。

### `__NVIC_SetPriorityGrouping`

```c
__STATIC_INLINE void __NVIC_SetPriorityGrouping(uint32_t PriorityGroup);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1876](../CMSIS/core_cm7.h#L1876)。

### `__NVIC_GetPriorityGrouping`

```c
__STATIC_INLINE uint32_t __NVIC_GetPriorityGrouping(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1895](../CMSIS/core_cm7.h#L1895)。

### `__NVIC_EnableIRQ`

```c
__STATIC_INLINE void __NVIC_EnableIRQ(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1907](../CMSIS/core_cm7.h#L1907)。

### `__NVIC_GetEnableIRQ`

```c
__STATIC_INLINE uint32_t __NVIC_GetEnableIRQ(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1926](../CMSIS/core_cm7.h#L1926)。

### `__NVIC_DisableIRQ`

```c
__STATIC_INLINE void __NVIC_DisableIRQ(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1945](../CMSIS/core_cm7.h#L1945)。

### `__NVIC_GetPendingIRQ`

```c
__STATIC_INLINE uint32_t __NVIC_GetPendingIRQ(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1964](../CMSIS/core_cm7.h#L1964)。

### `__NVIC_SetPendingIRQ`

```c
__STATIC_INLINE void __NVIC_SetPendingIRQ(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1983](../CMSIS/core_cm7.h#L1983)。

### `__NVIC_ClearPendingIRQ`

```c
__STATIC_INLINE void __NVIC_ClearPendingIRQ(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:1998](../CMSIS/core_cm7.h#L1998)。

### `__NVIC_GetActive`

```c
__STATIC_INLINE uint32_t __NVIC_GetActive(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2015](../CMSIS/core_cm7.h#L2015)。

### `__NVIC_SetPriority`

```c
__STATIC_INLINE void __NVIC_SetPriority(IRQn_Type IRQn, uint32_t priority);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2037](../CMSIS/core_cm7.h#L2037)。

### `__NVIC_GetPriority`

```c
__STATIC_INLINE uint32_t __NVIC_GetPriority(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2059](../CMSIS/core_cm7.h#L2059)。

### `NVIC_EncodePriority`

```c
__STATIC_INLINE uint32_t NVIC_EncodePriority(uint32_t PriorityGroup, uint32_t PreemptPriority, uint32_t SubPriority);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2084](../CMSIS/core_cm7.h#L2084)。

### `NVIC_DecodePriority`

```c
__STATIC_INLINE void NVIC_DecodePriority(uint32_t Priority, uint32_t PriorityGroup, uint32_t* const pPreemptPriority, uint32_t* const pSubPriority);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2111](../CMSIS/core_cm7.h#L2111)。

### `__NVIC_SetVector`

```c
__STATIC_INLINE void __NVIC_SetVector(IRQn_Type IRQn, uint32_t vector);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2134](../CMSIS/core_cm7.h#L2134)。

### `__NVIC_GetVector`

```c
__STATIC_INLINE uint32_t __NVIC_GetVector(IRQn_Type IRQn);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2150](../CMSIS/core_cm7.h#L2150)。

### `__NVIC_SystemReset`

```c
__NO_RETURN __STATIC_INLINE void __NVIC_SystemReset(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2161](../CMSIS/core_cm7.h#L2161)。

### `SCB_GetFPUType`

```c
__STATIC_INLINE uint32_t SCB_GetFPUType(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2204](../CMSIS/core_cm7.h#L2204)。

### `SysTick_Config`

```c
__STATIC_INLINE uint32_t SysTick_Config(uint32_t ticks);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2255](../CMSIS/core_cm7.h#L2255)。

### `ITM_SendChar`

```c
__STATIC_INLINE uint32_t ITM_SendChar(uint32_t ch);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2297](../CMSIS/core_cm7.h#L2297)。

### `ITM_ReceiveChar`

```c
__STATIC_INLINE int32_t ITM_ReceiveChar(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2318](../CMSIS/core_cm7.h#L2318)。

### `ITM_CheckChar`

```c
__STATIC_INLINE int32_t ITM_CheckChar(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[core_cm7.h:2338](../CMSIS/core_cm7.h#L2338)。

## 宏、寄存器与常量

共 733 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `__CM7_CMSIS_VERSION_MAIN` | `(__CM_CMSIS_VERSION_MAIN)` | deprecated \\[31:16\\] CMSIS HAL main version | \[66\](../CMSIS/core_cm7.h#L66) |
| `__CM7_CMSIS_VERSION_SUB` | `( __CM_CMSIS_VERSION_SUB)` | deprecated \\[15:0\\]  CMSIS HAL sub version | \[67\](../CMSIS/core_cm7.h#L67) |
| `__CM7_CMSIS_VERSION` | `((__CM7_CMSIS_VERSION_MAIN << 16U) \| __CM7_CMSIS_VERSION_SUB )` | deprecated CMSIS HAL version number | \[68\](../CMSIS/core_cm7.h#L68) |
| `__CORTEX_M` | `(7U)` | Cortex-M Core | \[71\](../CMSIS/core_cm7.h#L71) |
| `__FPU_USED` | `1U` | — | \[79\](../CMSIS/core_cm7.h#L79) |
| `__FPU_USED` | `0U` | — | \[82\](../CMSIS/core_cm7.h#L82) |
| `__FPU_USED` | `0U` | — | \[85\](../CMSIS/core_cm7.h#L85) |
| `__FPU_USED` | `1U` | — | \[91\](../CMSIS/core_cm7.h#L91) |
| `__FPU_USED` | `0U` | — | \[94\](../CMSIS/core_cm7.h#L94) |
| `__FPU_USED` | `0U` | — | \[97\](../CMSIS/core_cm7.h#L97) |
| `__FPU_USED` | `1U` | — | \[103\](../CMSIS/core_cm7.h#L103) |
| `__FPU_USED` | `0U` | — | \[106\](../CMSIS/core_cm7.h#L106) |
| `__FPU_USED` | `0U` | — | \[109\](../CMSIS/core_cm7.h#L109) |
| `__FPU_USED` | `1U` | — | \[115\](../CMSIS/core_cm7.h#L115) |
| `__FPU_USED` | `0U` | — | \[118\](../CMSIS/core_cm7.h#L118) |
| `__FPU_USED` | `0U` | — | \[121\](../CMSIS/core_cm7.h#L121) |
| `__FPU_USED` | `1U` | — | \[127\](../CMSIS/core_cm7.h#L127) |
| `__FPU_USED` | `0U` | — | \[130\](../CMSIS/core_cm7.h#L130) |
| `__FPU_USED` | `0U` | — | \[133\](../CMSIS/core_cm7.h#L133) |
| `__FPU_USED` | `1U` | — | \[139\](../CMSIS/core_cm7.h#L139) |
| `__FPU_USED` | `0U` | — | \[142\](../CMSIS/core_cm7.h#L142) |
| `__FPU_USED` | `0U` | — | \[145\](../CMSIS/core_cm7.h#L145) |
| `__FPU_USED` | `1U` | — | \[151\](../CMSIS/core_cm7.h#L151) |
| `__FPU_USED` | `0U` | — | \[154\](../CMSIS/core_cm7.h#L154) |
| `__FPU_USED` | `0U` | — | \[157\](../CMSIS/core_cm7.h#L157) |
| `__CORE_CM7_H_DEPENDANT` | `（无替换文本）` | — | \[174\](../CMSIS/core_cm7.h#L174) |
| `__CM7_REV` | `0x0000U` | — | \[183\](../CMSIS/core_cm7.h#L183) |
| `__FPU_PRESENT` | `0U` | — | \[188\](../CMSIS/core_cm7.h#L188) |
| `__MPU_PRESENT` | `0U` | — | \[193\](../CMSIS/core_cm7.h#L193) |
| `__ICACHE_PRESENT` | `0U` | — | \[198\](../CMSIS/core_cm7.h#L198) |
| `__DCACHE_PRESENT` | `0U` | — | \[203\](../CMSIS/core_cm7.h#L203) |
| `__DTCM_PRESENT` | `0U` | — | \[208\](../CMSIS/core_cm7.h#L208) |
| `__VTOR_PRESENT` | `1U` | — | \[213\](../CMSIS/core_cm7.h#L213) |
| `__NVIC_PRIO_BITS` | `3U` | — | \[218\](../CMSIS/core_cm7.h#L218) |
| `__Vendor_SysTickConfig` | `0U` | — | \[223\](../CMSIS/core_cm7.h#L223) |
| `__I` | `volatile` | Defines 'read only' permissions | \[237\](../CMSIS/core_cm7.h#L237) |
| `__I` | `volatile const` | Defines 'read only' permissions | \[239\](../CMSIS/core_cm7.h#L239) |
| `__O` | `volatile` | Defines 'write only' permissions | \[241\](../CMSIS/core_cm7.h#L241) |
| `__IO` | `volatile` | Defines 'read / write' permissions | \[242\](../CMSIS/core_cm7.h#L242) |
| `__IM` | `volatile const` | Defines 'read only' structure member permissions | \[245\](../CMSIS/core_cm7.h#L245) |
| `__OM` | `volatile` | Defines 'write only' structure member permissions | \[246\](../CMSIS/core_cm7.h#L246) |
| `__IOM` | `volatile` | Defines 'read / write' structure member permissions | \[247\](../CMSIS/core_cm7.h#L247) |
| `APSR_N_Pos` | `31U` | APSR: N Position | \[296\](../CMSIS/core_cm7.h#L296) |
| `APSR_N_Msk` | `(1UL << APSR_N_Pos)` | APSR: N Mask | \[297\](../CMSIS/core_cm7.h#L297) |
| `APSR_Z_Pos` | `30U` | APSR: Z Position | \[299\](../CMSIS/core_cm7.h#L299) |
| `APSR_Z_Msk` | `(1UL << APSR_Z_Pos)` | APSR: Z Mask | \[300\](../CMSIS/core_cm7.h#L300) |
| `APSR_C_Pos` | `29U` | APSR: C Position | \[302\](../CMSIS/core_cm7.h#L302) |
| `APSR_C_Msk` | `(1UL << APSR_C_Pos)` | APSR: C Mask | \[303\](../CMSIS/core_cm7.h#L303) |
| `APSR_V_Pos` | `28U` | APSR: V Position | \[305\](../CMSIS/core_cm7.h#L305) |
| `APSR_V_Msk` | `(1UL << APSR_V_Pos)` | APSR: V Mask | \[306\](../CMSIS/core_cm7.h#L306) |
| `APSR_Q_Pos` | `27U` | APSR: Q Position | \[308\](../CMSIS/core_cm7.h#L308) |
| `APSR_Q_Msk` | `(1UL << APSR_Q_Pos)` | APSR: Q Mask | \[309\](../CMSIS/core_cm7.h#L309) |
| `APSR_GE_Pos` | `16U` | APSR: GE Position | \[311\](../CMSIS/core_cm7.h#L311) |
| `APSR_GE_Msk` | `(0xFUL << APSR_GE_Pos)` | APSR: GE Mask | \[312\](../CMSIS/core_cm7.h#L312) |
| `IPSR_ISR_Pos` | `0U` | IPSR: ISR Position | \[329\](../CMSIS/core_cm7.h#L329) |
| `IPSR_ISR_Msk` | `(0x1FFUL )` | < IPSR_ISR_Pos | \[330\](../CMSIS/core_cm7.h#L330) |
| `xPSR_N_Pos` | `31U` | xPSR: N Position | \[357\](../CMSIS/core_cm7.h#L357) |
| `xPSR_N_Msk` | `(1UL << xPSR_N_Pos)` | xPSR: N Mask | \[358\](../CMSIS/core_cm7.h#L358) |
| `xPSR_Z_Pos` | `30U` | xPSR: Z Position | \[360\](../CMSIS/core_cm7.h#L360) |
| `xPSR_Z_Msk` | `(1UL << xPSR_Z_Pos)` | xPSR: Z Mask | \[361\](../CMSIS/core_cm7.h#L361) |
| `xPSR_C_Pos` | `29U` | xPSR: C Position | \[363\](../CMSIS/core_cm7.h#L363) |
| `xPSR_C_Msk` | `(1UL << xPSR_C_Pos)` | xPSR: C Mask | \[364\](../CMSIS/core_cm7.h#L364) |
| `xPSR_V_Pos` | `28U` | xPSR: V Position | \[366\](../CMSIS/core_cm7.h#L366) |
| `xPSR_V_Msk` | `(1UL << xPSR_V_Pos)` | xPSR: V Mask | \[367\](../CMSIS/core_cm7.h#L367) |
| `xPSR_Q_Pos` | `27U` | xPSR: Q Position | \[369\](../CMSIS/core_cm7.h#L369) |
| `xPSR_Q_Msk` | `(1UL << xPSR_Q_Pos)` | xPSR: Q Mask | \[370\](../CMSIS/core_cm7.h#L370) |
| `xPSR_ICI_IT_2_Pos` | `25U` | xPSR: ICI/IT part 2 Position | \[372\](../CMSIS/core_cm7.h#L372) |
| `xPSR_ICI_IT_2_Msk` | `(3UL << xPSR_ICI_IT_2_Pos)` | xPSR: ICI/IT part 2 Mask | \[373\](../CMSIS/core_cm7.h#L373) |
| `xPSR_T_Pos` | `24U` | xPSR: T Position | \[375\](../CMSIS/core_cm7.h#L375) |
| `xPSR_T_Msk` | `(1UL << xPSR_T_Pos)` | xPSR: T Mask | \[376\](../CMSIS/core_cm7.h#L376) |
| `xPSR_GE_Pos` | `16U` | xPSR: GE Position | \[378\](../CMSIS/core_cm7.h#L378) |
| `xPSR_GE_Msk` | `(0xFUL << xPSR_GE_Pos)` | xPSR: GE Mask | \[379\](../CMSIS/core_cm7.h#L379) |
| `xPSR_ICI_IT_1_Pos` | `10U` | xPSR: ICI/IT part 1 Position | \[381\](../CMSIS/core_cm7.h#L381) |
| `xPSR_ICI_IT_1_Msk` | `(0x3FUL << xPSR_ICI_IT_1_Pos)` | xPSR: ICI/IT part 1 Mask | \[382\](../CMSIS/core_cm7.h#L382) |
| `xPSR_ISR_Pos` | `0U` | xPSR: ISR Position | \[384\](../CMSIS/core_cm7.h#L384) |
| `xPSR_ISR_Msk` | `(0x1FFUL )` | < xPSR_ISR_Pos | \[385\](../CMSIS/core_cm7.h#L385) |
| `CONTROL_FPCA_Pos` | `2U` | CONTROL: FPCA Position | \[404\](../CMSIS/core_cm7.h#L404) |
| `CONTROL_FPCA_Msk` | `(1UL << CONTROL_FPCA_Pos)` | CONTROL: FPCA Mask | \[405\](../CMSIS/core_cm7.h#L405) |
| `CONTROL_SPSEL_Pos` | `1U` | CONTROL: SPSEL Position | \[407\](../CMSIS/core_cm7.h#L407) |
| `CONTROL_SPSEL_Msk` | `(1UL << CONTROL_SPSEL_Pos)` | CONTROL: SPSEL Mask | \[408\](../CMSIS/core_cm7.h#L408) |
| `CONTROL_nPRIV_Pos` | `0U` | CONTROL: nPRIV Position | \[410\](../CMSIS/core_cm7.h#L410) |
| `CONTROL_nPRIV_Msk` | `(1UL )` | < CONTROL_nPRIV_Pos | \[411\](../CMSIS/core_cm7.h#L411) |
| `NVIC_STIR_INTID_Pos` | `0U` | STIR: INTLINESNUM Position | \[444\](../CMSIS/core_cm7.h#L444) |
| `NVIC_STIR_INTID_Msk` | `(0x1FFUL )` | < NVIC_STIR_INTID_Pos | \[445\](../CMSIS/core_cm7.h#L445) |
| `SCB_CPUID_IMPLEMENTER_Pos` | `24U` | SCB CPUID: IMPLEMENTER Position | \[515\](../CMSIS/core_cm7.h#L515) |
| `SCB_CPUID_IMPLEMENTER_Msk` | `(0xFFUL << SCB_CPUID_IMPLEMENTER_Pos)` | SCB CPUID: IMPLEMENTER Mask | \[516\](../CMSIS/core_cm7.h#L516) |
| `SCB_CPUID_VARIANT_Pos` | `20U` | SCB CPUID: VARIANT Position | \[518\](../CMSIS/core_cm7.h#L518) |
| `SCB_CPUID_VARIANT_Msk` | `(0xFUL << SCB_CPUID_VARIANT_Pos)` | SCB CPUID: VARIANT Mask | \[519\](../CMSIS/core_cm7.h#L519) |
| `SCB_CPUID_ARCHITECTURE_Pos` | `16U` | SCB CPUID: ARCHITECTURE Position | \[521\](../CMSIS/core_cm7.h#L521) |
| `SCB_CPUID_ARCHITECTURE_Msk` | `(0xFUL << SCB_CPUID_ARCHITECTURE_Pos)` | SCB CPUID: ARCHITECTURE Mask | \[522\](../CMSIS/core_cm7.h#L522) |
| `SCB_CPUID_PARTNO_Pos` | `4U` | SCB CPUID: PARTNO Position | \[524\](../CMSIS/core_cm7.h#L524) |
| `SCB_CPUID_PARTNO_Msk` | `(0xFFFUL << SCB_CPUID_PARTNO_Pos)` | SCB CPUID: PARTNO Mask | \[525\](../CMSIS/core_cm7.h#L525) |
| `SCB_CPUID_REVISION_Pos` | `0U` | SCB CPUID: REVISION Position | \[527\](../CMSIS/core_cm7.h#L527) |
| `SCB_CPUID_REVISION_Msk` | `(0xFUL )` | < SCB_CPUID_REVISION_Pos | \[528\](../CMSIS/core_cm7.h#L528) |
| `SCB_ICSR_NMIPENDSET_Pos` | `31U` | SCB ICSR: NMIPENDSET Position | \[531\](../CMSIS/core_cm7.h#L531) |
| `SCB_ICSR_NMIPENDSET_Msk` | `(1UL << SCB_ICSR_NMIPENDSET_Pos)` | SCB ICSR: NMIPENDSET Mask | \[532\](../CMSIS/core_cm7.h#L532) |
| `SCB_ICSR_PENDSVSET_Pos` | `28U` | SCB ICSR: PENDSVSET Position | \[534\](../CMSIS/core_cm7.h#L534) |
| `SCB_ICSR_PENDSVSET_Msk` | `(1UL << SCB_ICSR_PENDSVSET_Pos)` | SCB ICSR: PENDSVSET Mask | \[535\](../CMSIS/core_cm7.h#L535) |
| `SCB_ICSR_PENDSVCLR_Pos` | `27U` | SCB ICSR: PENDSVCLR Position | \[537\](../CMSIS/core_cm7.h#L537) |
| `SCB_ICSR_PENDSVCLR_Msk` | `(1UL << SCB_ICSR_PENDSVCLR_Pos)` | SCB ICSR: PENDSVCLR Mask | \[538\](../CMSIS/core_cm7.h#L538) |
| `SCB_ICSR_PENDSTSET_Pos` | `26U` | SCB ICSR: PENDSTSET Position | \[540\](../CMSIS/core_cm7.h#L540) |
| `SCB_ICSR_PENDSTSET_Msk` | `(1UL << SCB_ICSR_PENDSTSET_Pos)` | SCB ICSR: PENDSTSET Mask | \[541\](../CMSIS/core_cm7.h#L541) |
| `SCB_ICSR_PENDSTCLR_Pos` | `25U` | SCB ICSR: PENDSTCLR Position | \[543\](../CMSIS/core_cm7.h#L543) |
| `SCB_ICSR_PENDSTCLR_Msk` | `(1UL << SCB_ICSR_PENDSTCLR_Pos)` | SCB ICSR: PENDSTCLR Mask | \[544\](../CMSIS/core_cm7.h#L544) |
| `SCB_ICSR_ISRPREEMPT_Pos` | `23U` | SCB ICSR: ISRPREEMPT Position | \[546\](../CMSIS/core_cm7.h#L546) |
| `SCB_ICSR_ISRPREEMPT_Msk` | `(1UL << SCB_ICSR_ISRPREEMPT_Pos)` | SCB ICSR: ISRPREEMPT Mask | \[547\](../CMSIS/core_cm7.h#L547) |
| `SCB_ICSR_ISRPENDING_Pos` | `22U` | SCB ICSR: ISRPENDING Position | \[549\](../CMSIS/core_cm7.h#L549) |
| `SCB_ICSR_ISRPENDING_Msk` | `(1UL << SCB_ICSR_ISRPENDING_Pos)` | SCB ICSR: ISRPENDING Mask | \[550\](../CMSIS/core_cm7.h#L550) |
| `SCB_ICSR_VECTPENDING_Pos` | `12U` | SCB ICSR: VECTPENDING Position | \[552\](../CMSIS/core_cm7.h#L552) |
| `SCB_ICSR_VECTPENDING_Msk` | `(0x1FFUL << SCB_ICSR_VECTPENDING_Pos)` | SCB ICSR: VECTPENDING Mask | \[553\](../CMSIS/core_cm7.h#L553) |
| `SCB_ICSR_RETTOBASE_Pos` | `11U` | SCB ICSR: RETTOBASE Position | \[555\](../CMSIS/core_cm7.h#L555) |
| `SCB_ICSR_RETTOBASE_Msk` | `(1UL << SCB_ICSR_RETTOBASE_Pos)` | SCB ICSR: RETTOBASE Mask | \[556\](../CMSIS/core_cm7.h#L556) |
| `SCB_ICSR_VECTACTIVE_Pos` | `0U` | SCB ICSR: VECTACTIVE Position | \[558\](../CMSIS/core_cm7.h#L558) |
| `SCB_ICSR_VECTACTIVE_Msk` | `(0x1FFUL )` | < SCB_ICSR_VECTACTIVE_Pos | \[559\](../CMSIS/core_cm7.h#L559) |
| `SCB_VTOR_TBLOFF_Pos` | `7U` | SCB VTOR: TBLOFF Position | \[562\](../CMSIS/core_cm7.h#L562) |
| `SCB_VTOR_TBLOFF_Msk` | `(0x1FFFFFFUL << SCB_VTOR_TBLOFF_Pos)` | SCB VTOR: TBLOFF Mask | \[563\](../CMSIS/core_cm7.h#L563) |
| `SCB_AIRCR_VECTKEY_Pos` | `16U` | SCB AIRCR: VECTKEY Position | \[566\](../CMSIS/core_cm7.h#L566) |
| `SCB_AIRCR_VECTKEY_Msk` | `(0xFFFFUL << SCB_AIRCR_VECTKEY_Pos)` | SCB AIRCR: VECTKEY Mask | \[567\](../CMSIS/core_cm7.h#L567) |
| `SCB_AIRCR_VECTKEYSTAT_Pos` | `16U` | SCB AIRCR: VECTKEYSTAT Position | \[569\](../CMSIS/core_cm7.h#L569) |
| `SCB_AIRCR_VECTKEYSTAT_Msk` | `(0xFFFFUL << SCB_AIRCR_VECTKEYSTAT_Pos)` | SCB AIRCR: VECTKEYSTAT Mask | \[570\](../CMSIS/core_cm7.h#L570) |
| `SCB_AIRCR_ENDIANESS_Pos` | `15U` | SCB AIRCR: ENDIANESS Position | \[572\](../CMSIS/core_cm7.h#L572) |
| `SCB_AIRCR_ENDIANESS_Msk` | `(1UL << SCB_AIRCR_ENDIANESS_Pos)` | SCB AIRCR: ENDIANESS Mask | \[573\](../CMSIS/core_cm7.h#L573) |
| `SCB_AIRCR_PRIGROUP_Pos` | `8U` | SCB AIRCR: PRIGROUP Position | \[575\](../CMSIS/core_cm7.h#L575) |
| `SCB_AIRCR_PRIGROUP_Msk` | `(7UL << SCB_AIRCR_PRIGROUP_Pos)` | SCB AIRCR: PRIGROUP Mask | \[576\](../CMSIS/core_cm7.h#L576) |
| `SCB_AIRCR_SYSRESETREQ_Pos` | `2U` | SCB AIRCR: SYSRESETREQ Position | \[578\](../CMSIS/core_cm7.h#L578) |
| `SCB_AIRCR_SYSRESETREQ_Msk` | `(1UL << SCB_AIRCR_SYSRESETREQ_Pos)` | SCB AIRCR: SYSRESETREQ Mask | \[579\](../CMSIS/core_cm7.h#L579) |
| `SCB_AIRCR_VECTCLRACTIVE_Pos` | `1U` | SCB AIRCR: VECTCLRACTIVE Position | \[581\](../CMSIS/core_cm7.h#L581) |
| `SCB_AIRCR_VECTCLRACTIVE_Msk` | `(1UL << SCB_AIRCR_VECTCLRACTIVE_Pos)` | SCB AIRCR: VECTCLRACTIVE Mask | \[582\](../CMSIS/core_cm7.h#L582) |
| `SCB_AIRCR_VECTRESET_Pos` | `0U` | SCB AIRCR: VECTRESET Position | \[584\](../CMSIS/core_cm7.h#L584) |
| `SCB_AIRCR_VECTRESET_Msk` | `(1UL )` | < SCB_AIRCR_VECTRESET_Pos | \[585\](../CMSIS/core_cm7.h#L585) |
| `SCB_SCR_SEVONPEND_Pos` | `4U` | SCB SCR: SEVONPEND Position | \[588\](../CMSIS/core_cm7.h#L588) |
| `SCB_SCR_SEVONPEND_Msk` | `(1UL << SCB_SCR_SEVONPEND_Pos)` | SCB SCR: SEVONPEND Mask | \[589\](../CMSIS/core_cm7.h#L589) |
| `SCB_SCR_SLEEPDEEP_Pos` | `2U` | SCB SCR: SLEEPDEEP Position | \[591\](../CMSIS/core_cm7.h#L591) |
| `SCB_SCR_SLEEPDEEP_Msk` | `(1UL << SCB_SCR_SLEEPDEEP_Pos)` | SCB SCR: SLEEPDEEP Mask | \[592\](../CMSIS/core_cm7.h#L592) |
| `SCB_SCR_SLEEPONEXIT_Pos` | `1U` | SCB SCR: SLEEPONEXIT Position | \[594\](../CMSIS/core_cm7.h#L594) |
| `SCB_SCR_SLEEPONEXIT_Msk` | `(1UL << SCB_SCR_SLEEPONEXIT_Pos)` | SCB SCR: SLEEPONEXIT Mask | \[595\](../CMSIS/core_cm7.h#L595) |
| `SCB_CCR_BP_Pos` | `18U` | SCB CCR: Branch prediction enable bit Position | \[598\](../CMSIS/core_cm7.h#L598) |
| `SCB_CCR_BP_Msk` | `(1UL << SCB_CCR_BP_Pos)` | SCB CCR: Branch prediction enable bit Mask | \[599\](../CMSIS/core_cm7.h#L599) |
| `SCB_CCR_IC_Pos` | `17U` | SCB CCR: Instruction cache enable bit Position | \[601\](../CMSIS/core_cm7.h#L601) |
| `SCB_CCR_IC_Msk` | `(1UL << SCB_CCR_IC_Pos)` | SCB CCR: Instruction cache enable bit Mask | \[602\](../CMSIS/core_cm7.h#L602) |
| `SCB_CCR_DC_Pos` | `16U` | SCB CCR: Cache enable bit Position | \[604\](../CMSIS/core_cm7.h#L604) |
| `SCB_CCR_DC_Msk` | `(1UL << SCB_CCR_DC_Pos)` | SCB CCR: Cache enable bit Mask | \[605\](../CMSIS/core_cm7.h#L605) |
| `SCB_CCR_STKALIGN_Pos` | `9U` | SCB CCR: STKALIGN Position | \[607\](../CMSIS/core_cm7.h#L607) |
| `SCB_CCR_STKALIGN_Msk` | `(1UL << SCB_CCR_STKALIGN_Pos)` | SCB CCR: STKALIGN Mask | \[608\](../CMSIS/core_cm7.h#L608) |
| `SCB_CCR_BFHFNMIGN_Pos` | `8U` | SCB CCR: BFHFNMIGN Position | \[610\](../CMSIS/core_cm7.h#L610) |
| `SCB_CCR_BFHFNMIGN_Msk` | `(1UL << SCB_CCR_BFHFNMIGN_Pos)` | SCB CCR: BFHFNMIGN Mask | \[611\](../CMSIS/core_cm7.h#L611) |
| `SCB_CCR_DIV_0_TRP_Pos` | `4U` | SCB CCR: DIV_0_TRP Position | \[613\](../CMSIS/core_cm7.h#L613) |
| `SCB_CCR_DIV_0_TRP_Msk` | `(1UL << SCB_CCR_DIV_0_TRP_Pos)` | SCB CCR: DIV_0_TRP Mask | \[614\](../CMSIS/core_cm7.h#L614) |
| `SCB_CCR_UNALIGN_TRP_Pos` | `3U` | SCB CCR: UNALIGN_TRP Position | \[616\](../CMSIS/core_cm7.h#L616) |
| `SCB_CCR_UNALIGN_TRP_Msk` | `(1UL << SCB_CCR_UNALIGN_TRP_Pos)` | SCB CCR: UNALIGN_TRP Mask | \[617\](../CMSIS/core_cm7.h#L617) |
| `SCB_CCR_USERSETMPEND_Pos` | `1U` | SCB CCR: USERSETMPEND Position | \[619\](../CMSIS/core_cm7.h#L619) |
| `SCB_CCR_USERSETMPEND_Msk` | `(1UL << SCB_CCR_USERSETMPEND_Pos)` | SCB CCR: USERSETMPEND Mask | \[620\](../CMSIS/core_cm7.h#L620) |
| `SCB_CCR_NONBASETHRDENA_Pos` | `0U` | SCB CCR: NONBASETHRDENA Position | \[622\](../CMSIS/core_cm7.h#L622) |
| `SCB_CCR_NONBASETHRDENA_Msk` | `(1UL )` | < SCB_CCR_NONBASETHRDENA_Pos | \[623\](../CMSIS/core_cm7.h#L623) |
| `SCB_SHCSR_USGFAULTENA_Pos` | `18U` | SCB SHCSR: USGFAULTENA Position | \[626\](../CMSIS/core_cm7.h#L626) |
| `SCB_SHCSR_USGFAULTENA_Msk` | `(1UL << SCB_SHCSR_USGFAULTENA_Pos)` | SCB SHCSR: USGFAULTENA Mask | \[627\](../CMSIS/core_cm7.h#L627) |
| `SCB_SHCSR_BUSFAULTENA_Pos` | `17U` | SCB SHCSR: BUSFAULTENA Position | \[629\](../CMSIS/core_cm7.h#L629) |
| `SCB_SHCSR_BUSFAULTENA_Msk` | `(1UL << SCB_SHCSR_BUSFAULTENA_Pos)` | SCB SHCSR: BUSFAULTENA Mask | \[630\](../CMSIS/core_cm7.h#L630) |
| `SCB_SHCSR_MEMFAULTENA_Pos` | `16U` | SCB SHCSR: MEMFAULTENA Position | \[632\](../CMSIS/core_cm7.h#L632) |
| `SCB_SHCSR_MEMFAULTENA_Msk` | `(1UL << SCB_SHCSR_MEMFAULTENA_Pos)` | SCB SHCSR: MEMFAULTENA Mask | \[633\](../CMSIS/core_cm7.h#L633) |
| `SCB_SHCSR_SVCALLPENDED_Pos` | `15U` | SCB SHCSR: SVCALLPENDED Position | \[635\](../CMSIS/core_cm7.h#L635) |
| `SCB_SHCSR_SVCALLPENDED_Msk` | `(1UL << SCB_SHCSR_SVCALLPENDED_Pos)` | SCB SHCSR: SVCALLPENDED Mask | \[636\](../CMSIS/core_cm7.h#L636) |
| `SCB_SHCSR_BUSFAULTPENDED_Pos` | `14U` | SCB SHCSR: BUSFAULTPENDED Position | \[638\](../CMSIS/core_cm7.h#L638) |
| `SCB_SHCSR_BUSFAULTPENDED_Msk` | `(1UL << SCB_SHCSR_BUSFAULTPENDED_Pos)` | SCB SHCSR: BUSFAULTPENDED Mask | \[639\](../CMSIS/core_cm7.h#L639) |
| `SCB_SHCSR_MEMFAULTPENDED_Pos` | `13U` | SCB SHCSR: MEMFAULTPENDED Position | \[641\](../CMSIS/core_cm7.h#L641) |
| `SCB_SHCSR_MEMFAULTPENDED_Msk` | `(1UL << SCB_SHCSR_MEMFAULTPENDED_Pos)` | SCB SHCSR: MEMFAULTPENDED Mask | \[642\](../CMSIS/core_cm7.h#L642) |
| `SCB_SHCSR_USGFAULTPENDED_Pos` | `12U` | SCB SHCSR: USGFAULTPENDED Position | \[644\](../CMSIS/core_cm7.h#L644) |
| `SCB_SHCSR_USGFAULTPENDED_Msk` | `(1UL << SCB_SHCSR_USGFAULTPENDED_Pos)` | SCB SHCSR: USGFAULTPENDED Mask | \[645\](../CMSIS/core_cm7.h#L645) |
| `SCB_SHCSR_SYSTICKACT_Pos` | `11U` | SCB SHCSR: SYSTICKACT Position | \[647\](../CMSIS/core_cm7.h#L647) |
| `SCB_SHCSR_SYSTICKACT_Msk` | `(1UL << SCB_SHCSR_SYSTICKACT_Pos)` | SCB SHCSR: SYSTICKACT Mask | \[648\](../CMSIS/core_cm7.h#L648) |
| `SCB_SHCSR_PENDSVACT_Pos` | `10U` | SCB SHCSR: PENDSVACT Position | \[650\](../CMSIS/core_cm7.h#L650) |
| `SCB_SHCSR_PENDSVACT_Msk` | `(1UL << SCB_SHCSR_PENDSVACT_Pos)` | SCB SHCSR: PENDSVACT Mask | \[651\](../CMSIS/core_cm7.h#L651) |
| `SCB_SHCSR_MONITORACT_Pos` | `8U` | SCB SHCSR: MONITORACT Position | \[653\](../CMSIS/core_cm7.h#L653) |
| `SCB_SHCSR_MONITORACT_Msk` | `(1UL << SCB_SHCSR_MONITORACT_Pos)` | SCB SHCSR: MONITORACT Mask | \[654\](../CMSIS/core_cm7.h#L654) |
| `SCB_SHCSR_SVCALLACT_Pos` | `7U` | SCB SHCSR: SVCALLACT Position | \[656\](../CMSIS/core_cm7.h#L656) |
| `SCB_SHCSR_SVCALLACT_Msk` | `(1UL << SCB_SHCSR_SVCALLACT_Pos)` | SCB SHCSR: SVCALLACT Mask | \[657\](../CMSIS/core_cm7.h#L657) |
| `SCB_SHCSR_USGFAULTACT_Pos` | `3U` | SCB SHCSR: USGFAULTACT Position | \[659\](../CMSIS/core_cm7.h#L659) |
| `SCB_SHCSR_USGFAULTACT_Msk` | `(1UL << SCB_SHCSR_USGFAULTACT_Pos)` | SCB SHCSR: USGFAULTACT Mask | \[660\](../CMSIS/core_cm7.h#L660) |
| `SCB_SHCSR_BUSFAULTACT_Pos` | `1U` | SCB SHCSR: BUSFAULTACT Position | \[662\](../CMSIS/core_cm7.h#L662) |
| `SCB_SHCSR_BUSFAULTACT_Msk` | `(1UL << SCB_SHCSR_BUSFAULTACT_Pos)` | SCB SHCSR: BUSFAULTACT Mask | \[663\](../CMSIS/core_cm7.h#L663) |
| `SCB_SHCSR_MEMFAULTACT_Pos` | `0U` | SCB SHCSR: MEMFAULTACT Position | \[665\](../CMSIS/core_cm7.h#L665) |
| `SCB_SHCSR_MEMFAULTACT_Msk` | `(1UL )` | < SCB_SHCSR_MEMFAULTACT_Pos | \[666\](../CMSIS/core_cm7.h#L666) |
| `SCB_CFSR_USGFAULTSR_Pos` | `16U` | SCB CFSR: Usage Fault Status Register Position | \[669\](../CMSIS/core_cm7.h#L669) |
| `SCB_CFSR_USGFAULTSR_Msk` | `(0xFFFFUL << SCB_CFSR_USGFAULTSR_Pos)` | SCB CFSR: Usage Fault Status Register Mask | \[670\](../CMSIS/core_cm7.h#L670) |
| `SCB_CFSR_BUSFAULTSR_Pos` | `8U` | SCB CFSR: Bus Fault Status Register Position | \[672\](../CMSIS/core_cm7.h#L672) |
| `SCB_CFSR_BUSFAULTSR_Msk` | `(0xFFUL << SCB_CFSR_BUSFAULTSR_Pos)` | SCB CFSR: Bus Fault Status Register Mask | \[673\](../CMSIS/core_cm7.h#L673) |
| `SCB_CFSR_MEMFAULTSR_Pos` | `0U` | SCB CFSR: Memory Manage Fault Status Register Position | \[675\](../CMSIS/core_cm7.h#L675) |
| `SCB_CFSR_MEMFAULTSR_Msk` | `(0xFFUL )` | < SCB_CFSR_MEMFAULTSR_Pos | \[676\](../CMSIS/core_cm7.h#L676) |
| `SCB_CFSR_MMARVALID_Pos` | `(SCB_SHCSR_MEMFAULTACT_Pos + 7U)` | SCB CFSR (MMFSR): MMARVALID Position | \[679\](../CMSIS/core_cm7.h#L679) |
| `SCB_CFSR_MMARVALID_Msk` | `(1UL << SCB_CFSR_MMARVALID_Pos)` | SCB CFSR (MMFSR): MMARVALID Mask | \[680\](../CMSIS/core_cm7.h#L680) |
| `SCB_CFSR_MLSPERR_Pos` | `(SCB_SHCSR_MEMFAULTACT_Pos + 5U)` | SCB CFSR (MMFSR): MLSPERR Position | \[682\](../CMSIS/core_cm7.h#L682) |
| `SCB_CFSR_MLSPERR_Msk` | `(1UL << SCB_CFSR_MLSPERR_Pos)` | SCB CFSR (MMFSR): MLSPERR Mask | \[683\](../CMSIS/core_cm7.h#L683) |
| `SCB_CFSR_MSTKERR_Pos` | `(SCB_SHCSR_MEMFAULTACT_Pos + 4U)` | SCB CFSR (MMFSR): MSTKERR Position | \[685\](../CMSIS/core_cm7.h#L685) |
| `SCB_CFSR_MSTKERR_Msk` | `(1UL << SCB_CFSR_MSTKERR_Pos)` | SCB CFSR (MMFSR): MSTKERR Mask | \[686\](../CMSIS/core_cm7.h#L686) |
| `SCB_CFSR_MUNSTKERR_Pos` | `(SCB_SHCSR_MEMFAULTACT_Pos + 3U)` | SCB CFSR (MMFSR): MUNSTKERR Position | \[688\](../CMSIS/core_cm7.h#L688) |
| `SCB_CFSR_MUNSTKERR_Msk` | `(1UL << SCB_CFSR_MUNSTKERR_Pos)` | SCB CFSR (MMFSR): MUNSTKERR Mask | \[689\](../CMSIS/core_cm7.h#L689) |
| `SCB_CFSR_DACCVIOL_Pos` | `(SCB_SHCSR_MEMFAULTACT_Pos + 1U)` | SCB CFSR (MMFSR): DACCVIOL Position | \[691\](../CMSIS/core_cm7.h#L691) |
| `SCB_CFSR_DACCVIOL_Msk` | `(1UL << SCB_CFSR_DACCVIOL_Pos)` | SCB CFSR (MMFSR): DACCVIOL Mask | \[692\](../CMSIS/core_cm7.h#L692) |
| `SCB_CFSR_IACCVIOL_Pos` | `(SCB_SHCSR_MEMFAULTACT_Pos + 0U)` | SCB CFSR (MMFSR): IACCVIOL Position | \[694\](../CMSIS/core_cm7.h#L694) |
| `SCB_CFSR_IACCVIOL_Msk` | `(1UL )` | < SCB_CFSR_IACCVIOL_Pos | \[695\](../CMSIS/core_cm7.h#L695) |
| `SCB_CFSR_BFARVALID_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 7U)` | SCB CFSR (BFSR): BFARVALID Position | \[698\](../CMSIS/core_cm7.h#L698) |
| `SCB_CFSR_BFARVALID_Msk` | `(1UL << SCB_CFSR_BFARVALID_Pos)` | SCB CFSR (BFSR): BFARVALID Mask | \[699\](../CMSIS/core_cm7.h#L699) |
| `SCB_CFSR_LSPERR_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 5U)` | SCB CFSR (BFSR): LSPERR Position | \[701\](../CMSIS/core_cm7.h#L701) |
| `SCB_CFSR_LSPERR_Msk` | `(1UL << SCB_CFSR_LSPERR_Pos)` | SCB CFSR (BFSR): LSPERR Mask | \[702\](../CMSIS/core_cm7.h#L702) |
| `SCB_CFSR_STKERR_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 4U)` | SCB CFSR (BFSR): STKERR Position | \[704\](../CMSIS/core_cm7.h#L704) |
| `SCB_CFSR_STKERR_Msk` | `(1UL << SCB_CFSR_STKERR_Pos)` | SCB CFSR (BFSR): STKERR Mask | \[705\](../CMSIS/core_cm7.h#L705) |
| `SCB_CFSR_UNSTKERR_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 3U)` | SCB CFSR (BFSR): UNSTKERR Position | \[707\](../CMSIS/core_cm7.h#L707) |
| `SCB_CFSR_UNSTKERR_Msk` | `(1UL << SCB_CFSR_UNSTKERR_Pos)` | SCB CFSR (BFSR): UNSTKERR Mask | \[708\](../CMSIS/core_cm7.h#L708) |
| `SCB_CFSR_IMPRECISERR_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 2U)` | SCB CFSR (BFSR): IMPRECISERR Position | \[710\](../CMSIS/core_cm7.h#L710) |
| `SCB_CFSR_IMPRECISERR_Msk` | `(1UL << SCB_CFSR_IMPRECISERR_Pos)` | SCB CFSR (BFSR): IMPRECISERR Mask | \[711\](../CMSIS/core_cm7.h#L711) |
| `SCB_CFSR_PRECISERR_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 1U)` | SCB CFSR (BFSR): PRECISERR Position | \[713\](../CMSIS/core_cm7.h#L713) |
| `SCB_CFSR_PRECISERR_Msk` | `(1UL << SCB_CFSR_PRECISERR_Pos)` | SCB CFSR (BFSR): PRECISERR Mask | \[714\](../CMSIS/core_cm7.h#L714) |
| `SCB_CFSR_IBUSERR_Pos` | `(SCB_CFSR_BUSFAULTSR_Pos + 0U)` | SCB CFSR (BFSR): IBUSERR Position | \[716\](../CMSIS/core_cm7.h#L716) |
| `SCB_CFSR_IBUSERR_Msk` | `(1UL << SCB_CFSR_IBUSERR_Pos)` | SCB CFSR (BFSR): IBUSERR Mask | \[717\](../CMSIS/core_cm7.h#L717) |
| `SCB_CFSR_DIVBYZERO_Pos` | `(SCB_CFSR_USGFAULTSR_Pos + 9U)` | SCB CFSR (UFSR): DIVBYZERO Position | \[720\](../CMSIS/core_cm7.h#L720) |
| `SCB_CFSR_DIVBYZERO_Msk` | `(1UL << SCB_CFSR_DIVBYZERO_Pos)` | SCB CFSR (UFSR): DIVBYZERO Mask | \[721\](../CMSIS/core_cm7.h#L721) |
| `SCB_CFSR_UNALIGNED_Pos` | `(SCB_CFSR_USGFAULTSR_Pos + 8U)` | SCB CFSR (UFSR): UNALIGNED Position | \[723\](../CMSIS/core_cm7.h#L723) |
| `SCB_CFSR_UNALIGNED_Msk` | `(1UL << SCB_CFSR_UNALIGNED_Pos)` | SCB CFSR (UFSR): UNALIGNED Mask | \[724\](../CMSIS/core_cm7.h#L724) |
| `SCB_CFSR_NOCP_Pos` | `(SCB_CFSR_USGFAULTSR_Pos + 3U)` | SCB CFSR (UFSR): NOCP Position | \[726\](../CMSIS/core_cm7.h#L726) |
| `SCB_CFSR_NOCP_Msk` | `(1UL << SCB_CFSR_NOCP_Pos)` | SCB CFSR (UFSR): NOCP Mask | \[727\](../CMSIS/core_cm7.h#L727) |
| `SCB_CFSR_INVPC_Pos` | `(SCB_CFSR_USGFAULTSR_Pos + 2U)` | SCB CFSR (UFSR): INVPC Position | \[729\](../CMSIS/core_cm7.h#L729) |
| `SCB_CFSR_INVPC_Msk` | `(1UL << SCB_CFSR_INVPC_Pos)` | SCB CFSR (UFSR): INVPC Mask | \[730\](../CMSIS/core_cm7.h#L730) |
| `SCB_CFSR_INVSTATE_Pos` | `(SCB_CFSR_USGFAULTSR_Pos + 1U)` | SCB CFSR (UFSR): INVSTATE Position | \[732\](../CMSIS/core_cm7.h#L732) |
| `SCB_CFSR_INVSTATE_Msk` | `(1UL << SCB_CFSR_INVSTATE_Pos)` | SCB CFSR (UFSR): INVSTATE Mask | \[733\](../CMSIS/core_cm7.h#L733) |
| `SCB_CFSR_UNDEFINSTR_Pos` | `(SCB_CFSR_USGFAULTSR_Pos + 0U)` | SCB CFSR (UFSR): UNDEFINSTR Position | \[735\](../CMSIS/core_cm7.h#L735) |
| `SCB_CFSR_UNDEFINSTR_Msk` | `(1UL << SCB_CFSR_UNDEFINSTR_Pos)` | SCB CFSR (UFSR): UNDEFINSTR Mask | \[736\](../CMSIS/core_cm7.h#L736) |
| `SCB_HFSR_DEBUGEVT_Pos` | `31U` | SCB HFSR: DEBUGEVT Position | \[739\](../CMSIS/core_cm7.h#L739) |
| `SCB_HFSR_DEBUGEVT_Msk` | `(1UL << SCB_HFSR_DEBUGEVT_Pos)` | SCB HFSR: DEBUGEVT Mask | \[740\](../CMSIS/core_cm7.h#L740) |
| `SCB_HFSR_FORCED_Pos` | `30U` | SCB HFSR: FORCED Position | \[742\](../CMSIS/core_cm7.h#L742) |
| `SCB_HFSR_FORCED_Msk` | `(1UL << SCB_HFSR_FORCED_Pos)` | SCB HFSR: FORCED Mask | \[743\](../CMSIS/core_cm7.h#L743) |
| `SCB_HFSR_VECTTBL_Pos` | `1U` | SCB HFSR: VECTTBL Position | \[745\](../CMSIS/core_cm7.h#L745) |
| `SCB_HFSR_VECTTBL_Msk` | `(1UL << SCB_HFSR_VECTTBL_Pos)` | SCB HFSR: VECTTBL Mask | \[746\](../CMSIS/core_cm7.h#L746) |
| `SCB_DFSR_EXTERNAL_Pos` | `4U` | SCB DFSR: EXTERNAL Position | \[749\](../CMSIS/core_cm7.h#L749) |
| `SCB_DFSR_EXTERNAL_Msk` | `(1UL << SCB_DFSR_EXTERNAL_Pos)` | SCB DFSR: EXTERNAL Mask | \[750\](../CMSIS/core_cm7.h#L750) |
| `SCB_DFSR_VCATCH_Pos` | `3U` | SCB DFSR: VCATCH Position | \[752\](../CMSIS/core_cm7.h#L752) |
| `SCB_DFSR_VCATCH_Msk` | `(1UL << SCB_DFSR_VCATCH_Pos)` | SCB DFSR: VCATCH Mask | \[753\](../CMSIS/core_cm7.h#L753) |
| `SCB_DFSR_DWTTRAP_Pos` | `2U` | SCB DFSR: DWTTRAP Position | \[755\](../CMSIS/core_cm7.h#L755) |
| `SCB_DFSR_DWTTRAP_Msk` | `(1UL << SCB_DFSR_DWTTRAP_Pos)` | SCB DFSR: DWTTRAP Mask | \[756\](../CMSIS/core_cm7.h#L756) |
| `SCB_DFSR_BKPT_Pos` | `1U` | SCB DFSR: BKPT Position | \[758\](../CMSIS/core_cm7.h#L758) |
| `SCB_DFSR_BKPT_Msk` | `(1UL << SCB_DFSR_BKPT_Pos)` | SCB DFSR: BKPT Mask | \[759\](../CMSIS/core_cm7.h#L759) |
| `SCB_DFSR_HALTED_Pos` | `0U` | SCB DFSR: HALTED Position | \[761\](../CMSIS/core_cm7.h#L761) |
| `SCB_DFSR_HALTED_Msk` | `(1UL )` | < SCB_DFSR_HALTED_Pos | \[762\](../CMSIS/core_cm7.h#L762) |
| `SCB_CLIDR_LOUU_Pos` | `27U` | SCB CLIDR: LoUU Position | \[765\](../CMSIS/core_cm7.h#L765) |
| `SCB_CLIDR_LOUU_Msk` | `(7UL << SCB_CLIDR_LOUU_Pos)` | SCB CLIDR: LoUU Mask | \[766\](../CMSIS/core_cm7.h#L766) |
| `SCB_CLIDR_LOC_Pos` | `24U` | SCB CLIDR: LoC Position | \[768\](../CMSIS/core_cm7.h#L768) |
| `SCB_CLIDR_LOC_Msk` | `(7UL << SCB_CLIDR_LOC_Pos)` | SCB CLIDR: LoC Mask | \[769\](../CMSIS/core_cm7.h#L769) |
| `SCB_CTR_FORMAT_Pos` | `29U` | SCB CTR: Format Position | \[772\](../CMSIS/core_cm7.h#L772) |
| `SCB_CTR_FORMAT_Msk` | `(7UL << SCB_CTR_FORMAT_Pos)` | SCB CTR: Format Mask | \[773\](../CMSIS/core_cm7.h#L773) |
| `SCB_CTR_CWG_Pos` | `24U` | SCB CTR: CWG Position | \[775\](../CMSIS/core_cm7.h#L775) |
| `SCB_CTR_CWG_Msk` | `(0xFUL << SCB_CTR_CWG_Pos)` | SCB CTR: CWG Mask | \[776\](../CMSIS/core_cm7.h#L776) |
| `SCB_CTR_ERG_Pos` | `20U` | SCB CTR: ERG Position | \[778\](../CMSIS/core_cm7.h#L778) |
| `SCB_CTR_ERG_Msk` | `(0xFUL << SCB_CTR_ERG_Pos)` | SCB CTR: ERG Mask | \[779\](../CMSIS/core_cm7.h#L779) |
| `SCB_CTR_DMINLINE_Pos` | `16U` | SCB CTR: DminLine Position | \[781\](../CMSIS/core_cm7.h#L781) |
| `SCB_CTR_DMINLINE_Msk` | `(0xFUL << SCB_CTR_DMINLINE_Pos)` | SCB CTR: DminLine Mask | \[782\](../CMSIS/core_cm7.h#L782) |
| `SCB_CTR_IMINLINE_Pos` | `0U` | SCB CTR: ImInLine Position | \[784\](../CMSIS/core_cm7.h#L784) |
| `SCB_CTR_IMINLINE_Msk` | `(0xFUL )` | < SCB_CTR_IMINLINE_Pos | \[785\](../CMSIS/core_cm7.h#L785) |
| `SCB_CCSIDR_WT_Pos` | `31U` | SCB CCSIDR: WT Position | \[788\](../CMSIS/core_cm7.h#L788) |
| `SCB_CCSIDR_WT_Msk` | `(1UL << SCB_CCSIDR_WT_Pos)` | SCB CCSIDR: WT Mask | \[789\](../CMSIS/core_cm7.h#L789) |
| `SCB_CCSIDR_WB_Pos` | `30U` | SCB CCSIDR: WB Position | \[791\](../CMSIS/core_cm7.h#L791) |
| `SCB_CCSIDR_WB_Msk` | `(1UL << SCB_CCSIDR_WB_Pos)` | SCB CCSIDR: WB Mask | \[792\](../CMSIS/core_cm7.h#L792) |
| `SCB_CCSIDR_RA_Pos` | `29U` | SCB CCSIDR: RA Position | \[794\](../CMSIS/core_cm7.h#L794) |
| `SCB_CCSIDR_RA_Msk` | `(1UL << SCB_CCSIDR_RA_Pos)` | SCB CCSIDR: RA Mask | \[795\](../CMSIS/core_cm7.h#L795) |
| `SCB_CCSIDR_WA_Pos` | `28U` | SCB CCSIDR: WA Position | \[797\](../CMSIS/core_cm7.h#L797) |
| `SCB_CCSIDR_WA_Msk` | `(1UL << SCB_CCSIDR_WA_Pos)` | SCB CCSIDR: WA Mask | \[798\](../CMSIS/core_cm7.h#L798) |
| `SCB_CCSIDR_NUMSETS_Pos` | `13U` | SCB CCSIDR: NumSets Position | \[800\](../CMSIS/core_cm7.h#L800) |
| `SCB_CCSIDR_NUMSETS_Msk` | `(0x7FFFUL << SCB_CCSIDR_NUMSETS_Pos)` | SCB CCSIDR: NumSets Mask | \[801\](../CMSIS/core_cm7.h#L801) |
| `SCB_CCSIDR_ASSOCIATIVITY_Pos` | `3U` | SCB CCSIDR: Associativity Position | \[803\](../CMSIS/core_cm7.h#L803) |
| `SCB_CCSIDR_ASSOCIATIVITY_Msk` | `(0x3FFUL << SCB_CCSIDR_ASSOCIATIVITY_Pos)` | SCB CCSIDR: Associativity Mask | \[804\](../CMSIS/core_cm7.h#L804) |
| `SCB_CCSIDR_LINESIZE_Pos` | `0U` | SCB CCSIDR: LineSize Position | \[806\](../CMSIS/core_cm7.h#L806) |
| `SCB_CCSIDR_LINESIZE_Msk` | `(7UL )` | < SCB_CCSIDR_LINESIZE_Pos | \[807\](../CMSIS/core_cm7.h#L807) |
| `SCB_CSSELR_LEVEL_Pos` | `1U` | SCB CSSELR: Level Position | \[810\](../CMSIS/core_cm7.h#L810) |
| `SCB_CSSELR_LEVEL_Msk` | `(7UL << SCB_CSSELR_LEVEL_Pos)` | SCB CSSELR: Level Mask | \[811\](../CMSIS/core_cm7.h#L811) |
| `SCB_CSSELR_IND_Pos` | `0U` | SCB CSSELR: InD Position | \[813\](../CMSIS/core_cm7.h#L813) |
| `SCB_CSSELR_IND_Msk` | `(1UL )` | < SCB_CSSELR_IND_Pos | \[814\](../CMSIS/core_cm7.h#L814) |
| `SCB_STIR_INTID_Pos` | `0U` | SCB STIR: INTID Position | \[817\](../CMSIS/core_cm7.h#L817) |
| `SCB_STIR_INTID_Msk` | `(0x1FFUL )` | < SCB_STIR_INTID_Pos | \[818\](../CMSIS/core_cm7.h#L818) |
| `SCB_DCISW_WAY_Pos` | `30U` | SCB DCISW: Way Position | \[821\](../CMSIS/core_cm7.h#L821) |
| `SCB_DCISW_WAY_Msk` | `(3UL << SCB_DCISW_WAY_Pos)` | SCB DCISW: Way Mask | \[822\](../CMSIS/core_cm7.h#L822) |
| `SCB_DCISW_SET_Pos` | `5U` | SCB DCISW: Set Position | \[824\](../CMSIS/core_cm7.h#L824) |
| `SCB_DCISW_SET_Msk` | `(0x1FFUL << SCB_DCISW_SET_Pos)` | SCB DCISW: Set Mask | \[825\](../CMSIS/core_cm7.h#L825) |
| `SCB_DCCSW_WAY_Pos` | `30U` | SCB DCCSW: Way Position | \[828\](../CMSIS/core_cm7.h#L828) |
| `SCB_DCCSW_WAY_Msk` | `(3UL << SCB_DCCSW_WAY_Pos)` | SCB DCCSW: Way Mask | \[829\](../CMSIS/core_cm7.h#L829) |
| `SCB_DCCSW_SET_Pos` | `5U` | SCB DCCSW: Set Position | \[831\](../CMSIS/core_cm7.h#L831) |
| `SCB_DCCSW_SET_Msk` | `(0x1FFUL << SCB_DCCSW_SET_Pos)` | SCB DCCSW: Set Mask | \[832\](../CMSIS/core_cm7.h#L832) |
| `SCB_DCCISW_WAY_Pos` | `30U` | SCB DCCISW: Way Position | \[835\](../CMSIS/core_cm7.h#L835) |
| `SCB_DCCISW_WAY_Msk` | `(3UL << SCB_DCCISW_WAY_Pos)` | SCB DCCISW: Way Mask | \[836\](../CMSIS/core_cm7.h#L836) |
| `SCB_DCCISW_SET_Pos` | `5U` | SCB DCCISW: Set Position | \[838\](../CMSIS/core_cm7.h#L838) |
| `SCB_DCCISW_SET_Msk` | `(0x1FFUL << SCB_DCCISW_SET_Pos)` | SCB DCCISW: Set Mask | \[839\](../CMSIS/core_cm7.h#L839) |
| `SCB_ITCMCR_SZ_Pos` | `3U` | SCB ITCMCR: SZ Position | \[842\](../CMSIS/core_cm7.h#L842) |
| `SCB_ITCMCR_SZ_Msk` | `(0xFUL << SCB_ITCMCR_SZ_Pos)` | SCB ITCMCR: SZ Mask | \[843\](../CMSIS/core_cm7.h#L843) |
| `SCB_ITCMCR_RETEN_Pos` | `2U` | SCB ITCMCR: RETEN Position | \[845\](../CMSIS/core_cm7.h#L845) |
| `SCB_ITCMCR_RETEN_Msk` | `(1UL << SCB_ITCMCR_RETEN_Pos)` | SCB ITCMCR: RETEN Mask | \[846\](../CMSIS/core_cm7.h#L846) |
| `SCB_ITCMCR_RMW_Pos` | `1U` | SCB ITCMCR: RMW Position | \[848\](../CMSIS/core_cm7.h#L848) |
| `SCB_ITCMCR_RMW_Msk` | `(1UL << SCB_ITCMCR_RMW_Pos)` | SCB ITCMCR: RMW Mask | \[849\](../CMSIS/core_cm7.h#L849) |
| `SCB_ITCMCR_EN_Pos` | `0U` | SCB ITCMCR: EN Position | \[851\](../CMSIS/core_cm7.h#L851) |
| `SCB_ITCMCR_EN_Msk` | `(1UL )` | < SCB_ITCMCR_EN_Pos | \[852\](../CMSIS/core_cm7.h#L852) |
| `SCB_DTCMCR_SZ_Pos` | `3U` | SCB DTCMCR: SZ Position | \[855\](../CMSIS/core_cm7.h#L855) |
| `SCB_DTCMCR_SZ_Msk` | `(0xFUL << SCB_DTCMCR_SZ_Pos)` | SCB DTCMCR: SZ Mask | \[856\](../CMSIS/core_cm7.h#L856) |
| `SCB_DTCMCR_RETEN_Pos` | `2U` | SCB DTCMCR: RETEN Position | \[858\](../CMSIS/core_cm7.h#L858) |
| `SCB_DTCMCR_RETEN_Msk` | `(1UL << SCB_DTCMCR_RETEN_Pos)` | SCB DTCMCR: RETEN Mask | \[859\](../CMSIS/core_cm7.h#L859) |
| `SCB_DTCMCR_RMW_Pos` | `1U` | SCB DTCMCR: RMW Position | \[861\](../CMSIS/core_cm7.h#L861) |
| `SCB_DTCMCR_RMW_Msk` | `(1UL << SCB_DTCMCR_RMW_Pos)` | SCB DTCMCR: RMW Mask | \[862\](../CMSIS/core_cm7.h#L862) |
| `SCB_DTCMCR_EN_Pos` | `0U` | SCB DTCMCR: EN Position | \[864\](../CMSIS/core_cm7.h#L864) |
| `SCB_DTCMCR_EN_Msk` | `(1UL )` | < SCB_DTCMCR_EN_Pos | \[865\](../CMSIS/core_cm7.h#L865) |
| `SCB_AHBPCR_SZ_Pos` | `1U` | SCB AHBPCR: SZ Position | \[868\](../CMSIS/core_cm7.h#L868) |
| `SCB_AHBPCR_SZ_Msk` | `(7UL << SCB_AHBPCR_SZ_Pos)` | SCB AHBPCR: SZ Mask | \[869\](../CMSIS/core_cm7.h#L869) |
| `SCB_AHBPCR_EN_Pos` | `0U` | SCB AHBPCR: EN Position | \[871\](../CMSIS/core_cm7.h#L871) |
| `SCB_AHBPCR_EN_Msk` | `(1UL )` | < SCB_AHBPCR_EN_Pos | \[872\](../CMSIS/core_cm7.h#L872) |
| `SCB_CACR_FORCEWT_Pos` | `2U` | SCB CACR: FORCEWT Position | \[875\](../CMSIS/core_cm7.h#L875) |
| `SCB_CACR_FORCEWT_Msk` | `(1UL << SCB_CACR_FORCEWT_Pos)` | SCB CACR: FORCEWT Mask | \[876\](../CMSIS/core_cm7.h#L876) |
| `SCB_CACR_ECCEN_Pos` | `1U` | SCB CACR: ECCEN Position | \[878\](../CMSIS/core_cm7.h#L878) |
| `SCB_CACR_ECCEN_Msk` | `(1UL << SCB_CACR_ECCEN_Pos)` | SCB CACR: ECCEN Mask | \[879\](../CMSIS/core_cm7.h#L879) |
| `SCB_CACR_SIWT_Pos` | `0U` | SCB CACR: SIWT Position | \[881\](../CMSIS/core_cm7.h#L881) |
| `SCB_CACR_SIWT_Msk` | `(1UL )` | < SCB_CACR_SIWT_Pos | \[882\](../CMSIS/core_cm7.h#L882) |
| `SCB_AHBSCR_INITCOUNT_Pos` | `11U` | SCB AHBSCR: INITCOUNT Position | \[885\](../CMSIS/core_cm7.h#L885) |
| `SCB_AHBSCR_INITCOUNT_Msk` | `(0x1FUL << SCB_AHBPCR_INITCOUNT_Pos)` | SCB AHBSCR: INITCOUNT Mask | \[886\](../CMSIS/core_cm7.h#L886) |
| `SCB_AHBSCR_TPRI_Pos` | `2U` | SCB AHBSCR: TPRI Position | \[888\](../CMSIS/core_cm7.h#L888) |
| `SCB_AHBSCR_TPRI_Msk` | `(0x1FFUL << SCB_AHBPCR_TPRI_Pos)` | SCB AHBSCR: TPRI Mask | \[889\](../CMSIS/core_cm7.h#L889) |
| `SCB_AHBSCR_CTL_Pos` | `0U` | SCB AHBSCR: CTL Position | \[891\](../CMSIS/core_cm7.h#L891) |
| `SCB_AHBSCR_CTL_Msk` | `(3UL )` | < SCB_AHBPCR_CTL_Pos | \[892\](../CMSIS/core_cm7.h#L892) |
| `SCB_ABFSR_AXIMTYPE_Pos` | `8U` | SCB ABFSR: AXIMTYPE Position | \[895\](../CMSIS/core_cm7.h#L895) |
| `SCB_ABFSR_AXIMTYPE_Msk` | `(3UL << SCB_ABFSR_AXIMTYPE_Pos)` | SCB ABFSR: AXIMTYPE Mask | \[896\](../CMSIS/core_cm7.h#L896) |
| `SCB_ABFSR_EPPB_Pos` | `4U` | SCB ABFSR: EPPB Position | \[898\](../CMSIS/core_cm7.h#L898) |
| `SCB_ABFSR_EPPB_Msk` | `(1UL << SCB_ABFSR_EPPB_Pos)` | SCB ABFSR: EPPB Mask | \[899\](../CMSIS/core_cm7.h#L899) |
| `SCB_ABFSR_AXIM_Pos` | `3U` | SCB ABFSR: AXIM Position | \[901\](../CMSIS/core_cm7.h#L901) |
| `SCB_ABFSR_AXIM_Msk` | `(1UL << SCB_ABFSR_AXIM_Pos)` | SCB ABFSR: AXIM Mask | \[902\](../CMSIS/core_cm7.h#L902) |
| `SCB_ABFSR_AHBP_Pos` | `2U` | SCB ABFSR: AHBP Position | \[904\](../CMSIS/core_cm7.h#L904) |
| `SCB_ABFSR_AHBP_Msk` | `(1UL << SCB_ABFSR_AHBP_Pos)` | SCB ABFSR: AHBP Mask | \[905\](../CMSIS/core_cm7.h#L905) |
| `SCB_ABFSR_DTCM_Pos` | `1U` | SCB ABFSR: DTCM Position | \[907\](../CMSIS/core_cm7.h#L907) |
| `SCB_ABFSR_DTCM_Msk` | `(1UL << SCB_ABFSR_DTCM_Pos)` | SCB ABFSR: DTCM Mask | \[908\](../CMSIS/core_cm7.h#L908) |
| `SCB_ABFSR_ITCM_Pos` | `0U` | SCB ABFSR: ITCM Position | \[910\](../CMSIS/core_cm7.h#L910) |
| `SCB_ABFSR_ITCM_Msk` | `(1UL )` | < SCB_ABFSR_ITCM_Pos | \[911\](../CMSIS/core_cm7.h#L911) |
| `SCnSCB_ICTR_INTLINESNUM_Pos` | `0U` | ICTR: INTLINESNUM Position | \[934\](../CMSIS/core_cm7.h#L934) |
| `SCnSCB_ICTR_INTLINESNUM_Msk` | `(0xFUL )` | < SCnSCB_ICTR_INTLINESNUM_Pos | \[935\](../CMSIS/core_cm7.h#L935) |
| `SCnSCB_ACTLR_DISDYNADD_Pos` | `26U` | ACTLR: DISDYNADD Position | \[938\](../CMSIS/core_cm7.h#L938) |
| `SCnSCB_ACTLR_DISDYNADD_Msk` | `(1UL << SCnSCB_ACTLR_DISDYNADD_Pos)` | ACTLR: DISDYNADD Mask | \[939\](../CMSIS/core_cm7.h#L939) |
| `SCnSCB_ACTLR_DISISSCH1_Pos` | `21U` | ACTLR: DISISSCH1 Position | \[941\](../CMSIS/core_cm7.h#L941) |
| `SCnSCB_ACTLR_DISISSCH1_Msk` | `(0x1FUL << SCnSCB_ACTLR_DISISSCH1_Pos)` | ACTLR: DISISSCH1 Mask | \[942\](../CMSIS/core_cm7.h#L942) |
| `SCnSCB_ACTLR_DISDI_Pos` | `16U` | ACTLR: DISDI Position | \[944\](../CMSIS/core_cm7.h#L944) |
| `SCnSCB_ACTLR_DISDI_Msk` | `(0x1FUL << SCnSCB_ACTLR_DISDI_Pos)` | ACTLR: DISDI Mask | \[945\](../CMSIS/core_cm7.h#L945) |
| `SCnSCB_ACTLR_DISCRITAXIRUR_Pos` | `15U` | ACTLR: DISCRITAXIRUR Position | \[947\](../CMSIS/core_cm7.h#L947) |
| `SCnSCB_ACTLR_DISCRITAXIRUR_Msk` | `(1UL << SCnSCB_ACTLR_DISCRITAXIRUR_Pos)` | ACTLR: DISCRITAXIRUR Mask | \[948\](../CMSIS/core_cm7.h#L948) |
| `SCnSCB_ACTLR_DISBTACALLOC_Pos` | `14U` | ACTLR: DISBTACALLOC Position | \[950\](../CMSIS/core_cm7.h#L950) |
| `SCnSCB_ACTLR_DISBTACALLOC_Msk` | `(1UL << SCnSCB_ACTLR_DISBTACALLOC_Pos)` | ACTLR: DISBTACALLOC Mask | \[951\](../CMSIS/core_cm7.h#L951) |
| `SCnSCB_ACTLR_DISBTACREAD_Pos` | `13U` | ACTLR: DISBTACREAD Position | \[953\](../CMSIS/core_cm7.h#L953) |
| `SCnSCB_ACTLR_DISBTACREAD_Msk` | `(1UL << SCnSCB_ACTLR_DISBTACREAD_Pos)` | ACTLR: DISBTACREAD Mask | \[954\](../CMSIS/core_cm7.h#L954) |
| `SCnSCB_ACTLR_DISITMATBFLUSH_Pos` | `12U` | ACTLR: DISITMATBFLUSH Position | \[956\](../CMSIS/core_cm7.h#L956) |
| `SCnSCB_ACTLR_DISITMATBFLUSH_Msk` | `(1UL << SCnSCB_ACTLR_DISITMATBFLUSH_Pos)` | ACTLR: DISITMATBFLUSH Mask | \[957\](../CMSIS/core_cm7.h#L957) |
| `SCnSCB_ACTLR_DISRAMODE_Pos` | `11U` | ACTLR: DISRAMODE Position | \[959\](../CMSIS/core_cm7.h#L959) |
| `SCnSCB_ACTLR_DISRAMODE_Msk` | `(1UL << SCnSCB_ACTLR_DISRAMODE_Pos)` | ACTLR: DISRAMODE Mask | \[960\](../CMSIS/core_cm7.h#L960) |
| `SCnSCB_ACTLR_FPEXCODIS_Pos` | `10U` | ACTLR: FPEXCODIS Position | \[962\](../CMSIS/core_cm7.h#L962) |
| `SCnSCB_ACTLR_FPEXCODIS_Msk` | `(1UL << SCnSCB_ACTLR_FPEXCODIS_Pos)` | ACTLR: FPEXCODIS Mask | \[963\](../CMSIS/core_cm7.h#L963) |
| `SCnSCB_ACTLR_DISFOLD_Pos` | `2U` | ACTLR: DISFOLD Position | \[965\](../CMSIS/core_cm7.h#L965) |
| `SCnSCB_ACTLR_DISFOLD_Msk` | `(1UL << SCnSCB_ACTLR_DISFOLD_Pos)` | ACTLR: DISFOLD Mask | \[966\](../CMSIS/core_cm7.h#L966) |
| `SCnSCB_ACTLR_DISMCYCINT_Pos` | `0U` | ACTLR: DISMCYCINT Position | \[968\](../CMSIS/core_cm7.h#L968) |
| `SCnSCB_ACTLR_DISMCYCINT_Msk` | `(1UL )` | < SCnSCB_ACTLR_DISMCYCINT_Pos | \[969\](../CMSIS/core_cm7.h#L969) |
| `SysTick_CTRL_COUNTFLAG_Pos` | `16U` | SysTick CTRL: COUNTFLAG Position | \[993\](../CMSIS/core_cm7.h#L993) |
| `SysTick_CTRL_COUNTFLAG_Msk` | `(1UL << SysTick_CTRL_COUNTFLAG_Pos)` | SysTick CTRL: COUNTFLAG Mask | \[994\](../CMSIS/core_cm7.h#L994) |
| `SysTick_CTRL_CLKSOURCE_Pos` | `2U` | SysTick CTRL: CLKSOURCE Position | \[996\](../CMSIS/core_cm7.h#L996) |
| `SysTick_CTRL_CLKSOURCE_Msk` | `(1UL << SysTick_CTRL_CLKSOURCE_Pos)` | SysTick CTRL: CLKSOURCE Mask | \[997\](../CMSIS/core_cm7.h#L997) |
| `SysTick_CTRL_TICKINT_Pos` | `1U` | SysTick CTRL: TICKINT Position | \[999\](../CMSIS/core_cm7.h#L999) |
| `SysTick_CTRL_TICKINT_Msk` | `(1UL << SysTick_CTRL_TICKINT_Pos)` | SysTick CTRL: TICKINT Mask | \[1000\](../CMSIS/core_cm7.h#L1000) |
| `SysTick_CTRL_ENABLE_Pos` | `0U` | SysTick CTRL: ENABLE Position | \[1002\](../CMSIS/core_cm7.h#L1002) |
| `SysTick_CTRL_ENABLE_Msk` | `(1UL )` | < SysTick_CTRL_ENABLE_Pos | \[1003\](../CMSIS/core_cm7.h#L1003) |
| `SysTick_LOAD_RELOAD_Pos` | `0U` | SysTick LOAD: RELOAD Position | \[1006\](../CMSIS/core_cm7.h#L1006) |
| `SysTick_LOAD_RELOAD_Msk` | `(0xFFFFFFUL )` | < SysTick_LOAD_RELOAD_Pos | \[1007\](../CMSIS/core_cm7.h#L1007) |
| `SysTick_VAL_CURRENT_Pos` | `0U` | SysTick VAL: CURRENT Position | \[1010\](../CMSIS/core_cm7.h#L1010) |
| `SysTick_VAL_CURRENT_Msk` | `(0xFFFFFFUL )` | < SysTick_VAL_CURRENT_Pos | \[1011\](../CMSIS/core_cm7.h#L1011) |
| `SysTick_CALIB_NOREF_Pos` | `31U` | SysTick CALIB: NOREF Position | \[1014\](../CMSIS/core_cm7.h#L1014) |
| `SysTick_CALIB_NOREF_Msk` | `(1UL << SysTick_CALIB_NOREF_Pos)` | SysTick CALIB: NOREF Mask | \[1015\](../CMSIS/core_cm7.h#L1015) |
| `SysTick_CALIB_SKEW_Pos` | `30U` | SysTick CALIB: SKEW Position | \[1017\](../CMSIS/core_cm7.h#L1017) |
| `SysTick_CALIB_SKEW_Msk` | `(1UL << SysTick_CALIB_SKEW_Pos)` | SysTick CALIB: SKEW Mask | \[1018\](../CMSIS/core_cm7.h#L1018) |
| `SysTick_CALIB_TENMS_Pos` | `0U` | SysTick CALIB: TENMS Position | \[1020\](../CMSIS/core_cm7.h#L1020) |
| `SysTick_CALIB_TENMS_Msk` | `(0xFFFFFFUL )` | < SysTick_CALIB_TENMS_Pos | \[1021\](../CMSIS/core_cm7.h#L1021) |
| `ITM_TPR_PRIVMASK_Pos` | `0U` | ITM TPR: PRIVMASK Position | \[1070\](../CMSIS/core_cm7.h#L1070) |
| `ITM_TPR_PRIVMASK_Msk` | `(0xFFFFFFFFUL )` | < ITM_TPR_PRIVMASK_Pos | \[1071\](../CMSIS/core_cm7.h#L1071) |
| `ITM_TCR_BUSY_Pos` | `23U` | ITM TCR: BUSY Position | \[1074\](../CMSIS/core_cm7.h#L1074) |
| `ITM_TCR_BUSY_Msk` | `(1UL << ITM_TCR_BUSY_Pos)` | ITM TCR: BUSY Mask | \[1075\](../CMSIS/core_cm7.h#L1075) |
| `ITM_TCR_TraceBusID_Pos` | `16U` | ITM TCR: ATBID Position | \[1077\](../CMSIS/core_cm7.h#L1077) |
| `ITM_TCR_TraceBusID_Msk` | `(0x7FUL << ITM_TCR_TraceBusID_Pos)` | ITM TCR: ATBID Mask | \[1078\](../CMSIS/core_cm7.h#L1078) |
| `ITM_TCR_GTSFREQ_Pos` | `10U` | ITM TCR: Global timestamp frequency Position | \[1080\](../CMSIS/core_cm7.h#L1080) |
| `ITM_TCR_GTSFREQ_Msk` | `(3UL << ITM_TCR_GTSFREQ_Pos)` | ITM TCR: Global timestamp frequency Mask | \[1081\](../CMSIS/core_cm7.h#L1081) |
| `ITM_TCR_TSPrescale_Pos` | `8U` | ITM TCR: TSPrescale Position | \[1083\](../CMSIS/core_cm7.h#L1083) |
| `ITM_TCR_TSPrescale_Msk` | `(3UL << ITM_TCR_TSPrescale_Pos)` | ITM TCR: TSPrescale Mask | \[1084\](../CMSIS/core_cm7.h#L1084) |
| `ITM_TCR_SWOENA_Pos` | `4U` | ITM TCR: SWOENA Position | \[1086\](../CMSIS/core_cm7.h#L1086) |
| `ITM_TCR_SWOENA_Msk` | `(1UL << ITM_TCR_SWOENA_Pos)` | ITM TCR: SWOENA Mask | \[1087\](../CMSIS/core_cm7.h#L1087) |
| `ITM_TCR_DWTENA_Pos` | `3U` | ITM TCR: DWTENA Position | \[1089\](../CMSIS/core_cm7.h#L1089) |
| `ITM_TCR_DWTENA_Msk` | `(1UL << ITM_TCR_DWTENA_Pos)` | ITM TCR: DWTENA Mask | \[1090\](../CMSIS/core_cm7.h#L1090) |
| `ITM_TCR_SYNCENA_Pos` | `2U` | ITM TCR: SYNCENA Position | \[1092\](../CMSIS/core_cm7.h#L1092) |
| `ITM_TCR_SYNCENA_Msk` | `(1UL << ITM_TCR_SYNCENA_Pos)` | ITM TCR: SYNCENA Mask | \[1093\](../CMSIS/core_cm7.h#L1093) |
| `ITM_TCR_TSENA_Pos` | `1U` | ITM TCR: TSENA Position | \[1095\](../CMSIS/core_cm7.h#L1095) |
| `ITM_TCR_TSENA_Msk` | `(1UL << ITM_TCR_TSENA_Pos)` | ITM TCR: TSENA Mask | \[1096\](../CMSIS/core_cm7.h#L1096) |
| `ITM_TCR_ITMENA_Pos` | `0U` | ITM TCR: ITM Enable bit Position | \[1098\](../CMSIS/core_cm7.h#L1098) |
| `ITM_TCR_ITMENA_Msk` | `(1UL )` | < ITM_TCR_ITMENA_Pos | \[1099\](../CMSIS/core_cm7.h#L1099) |
| `ITM_LSR_ByteAcc_Pos` | `2U` | ITM LSR: ByteAcc Position | \[1102\](../CMSIS/core_cm7.h#L1102) |
| `ITM_LSR_ByteAcc_Msk` | `(1UL << ITM_LSR_ByteAcc_Pos)` | ITM LSR: ByteAcc Mask | \[1103\](../CMSIS/core_cm7.h#L1103) |
| `ITM_LSR_Access_Pos` | `1U` | ITM LSR: Access Position | \[1105\](../CMSIS/core_cm7.h#L1105) |
| `ITM_LSR_Access_Msk` | `(1UL << ITM_LSR_Access_Pos)` | ITM LSR: Access Mask | \[1106\](../CMSIS/core_cm7.h#L1106) |
| `ITM_LSR_Present_Pos` | `0U` | ITM LSR: Present Position | \[1108\](../CMSIS/core_cm7.h#L1108) |
| `ITM_LSR_Present_Msk` | `(1UL )` | < ITM_LSR_Present_Pos | \[1109\](../CMSIS/core_cm7.h#L1109) |
| `DWT_CTRL_NUMCOMP_Pos` | `28U` | DWT CTRL: NUMCOMP Position | \[1155\](../CMSIS/core_cm7.h#L1155) |
| `DWT_CTRL_NUMCOMP_Msk` | `(0xFUL << DWT_CTRL_NUMCOMP_Pos)` | DWT CTRL: NUMCOMP Mask | \[1156\](../CMSIS/core_cm7.h#L1156) |
| `DWT_CTRL_NOTRCPKT_Pos` | `27U` | DWT CTRL: NOTRCPKT Position | \[1158\](../CMSIS/core_cm7.h#L1158) |
| `DWT_CTRL_NOTRCPKT_Msk` | `(0x1UL << DWT_CTRL_NOTRCPKT_Pos)` | DWT CTRL: NOTRCPKT Mask | \[1159\](../CMSIS/core_cm7.h#L1159) |
| `DWT_CTRL_NOEXTTRIG_Pos` | `26U` | DWT CTRL: NOEXTTRIG Position | \[1161\](../CMSIS/core_cm7.h#L1161) |
| `DWT_CTRL_NOEXTTRIG_Msk` | `(0x1UL << DWT_CTRL_NOEXTTRIG_Pos)` | DWT CTRL: NOEXTTRIG Mask | \[1162\](../CMSIS/core_cm7.h#L1162) |
| `DWT_CTRL_NOCYCCNT_Pos` | `25U` | DWT CTRL: NOCYCCNT Position | \[1164\](../CMSIS/core_cm7.h#L1164) |
| `DWT_CTRL_NOCYCCNT_Msk` | `(0x1UL << DWT_CTRL_NOCYCCNT_Pos)` | DWT CTRL: NOCYCCNT Mask | \[1165\](../CMSIS/core_cm7.h#L1165) |
| `DWT_CTRL_NOPRFCNT_Pos` | `24U` | DWT CTRL: NOPRFCNT Position | \[1167\](../CMSIS/core_cm7.h#L1167) |
| `DWT_CTRL_NOPRFCNT_Msk` | `(0x1UL << DWT_CTRL_NOPRFCNT_Pos)` | DWT CTRL: NOPRFCNT Mask | \[1168\](../CMSIS/core_cm7.h#L1168) |
| `DWT_CTRL_CYCEVTENA_Pos` | `22U` | DWT CTRL: CYCEVTENA Position | \[1170\](../CMSIS/core_cm7.h#L1170) |
| `DWT_CTRL_CYCEVTENA_Msk` | `(0x1UL << DWT_CTRL_CYCEVTENA_Pos)` | DWT CTRL: CYCEVTENA Mask | \[1171\](../CMSIS/core_cm7.h#L1171) |
| `DWT_CTRL_FOLDEVTENA_Pos` | `21U` | DWT CTRL: FOLDEVTENA Position | \[1173\](../CMSIS/core_cm7.h#L1173) |
| `DWT_CTRL_FOLDEVTENA_Msk` | `(0x1UL << DWT_CTRL_FOLDEVTENA_Pos)` | DWT CTRL: FOLDEVTENA Mask | \[1174\](../CMSIS/core_cm7.h#L1174) |
| `DWT_CTRL_LSUEVTENA_Pos` | `20U` | DWT CTRL: LSUEVTENA Position | \[1176\](../CMSIS/core_cm7.h#L1176) |
| `DWT_CTRL_LSUEVTENA_Msk` | `(0x1UL << DWT_CTRL_LSUEVTENA_Pos)` | DWT CTRL: LSUEVTENA Mask | \[1177\](../CMSIS/core_cm7.h#L1177) |
| `DWT_CTRL_SLEEPEVTENA_Pos` | `19U` | DWT CTRL: SLEEPEVTENA Position | \[1179\](../CMSIS/core_cm7.h#L1179) |
| `DWT_CTRL_SLEEPEVTENA_Msk` | `(0x1UL << DWT_CTRL_SLEEPEVTENA_Pos)` | DWT CTRL: SLEEPEVTENA Mask | \[1180\](../CMSIS/core_cm7.h#L1180) |
| `DWT_CTRL_EXCEVTENA_Pos` | `18U` | DWT CTRL: EXCEVTENA Position | \[1182\](../CMSIS/core_cm7.h#L1182) |
| `DWT_CTRL_EXCEVTENA_Msk` | `(0x1UL << DWT_CTRL_EXCEVTENA_Pos)` | DWT CTRL: EXCEVTENA Mask | \[1183\](../CMSIS/core_cm7.h#L1183) |
| `DWT_CTRL_CPIEVTENA_Pos` | `17U` | DWT CTRL: CPIEVTENA Position | \[1185\](../CMSIS/core_cm7.h#L1185) |
| `DWT_CTRL_CPIEVTENA_Msk` | `(0x1UL << DWT_CTRL_CPIEVTENA_Pos)` | DWT CTRL: CPIEVTENA Mask | \[1186\](../CMSIS/core_cm7.h#L1186) |
| `DWT_CTRL_EXCTRCENA_Pos` | `16U` | DWT CTRL: EXCTRCENA Position | \[1188\](../CMSIS/core_cm7.h#L1188) |
| `DWT_CTRL_EXCTRCENA_Msk` | `(0x1UL << DWT_CTRL_EXCTRCENA_Pos)` | DWT CTRL: EXCTRCENA Mask | \[1189\](../CMSIS/core_cm7.h#L1189) |
| `DWT_CTRL_PCSAMPLENA_Pos` | `12U` | DWT CTRL: PCSAMPLENA Position | \[1191\](../CMSIS/core_cm7.h#L1191) |
| `DWT_CTRL_PCSAMPLENA_Msk` | `(0x1UL << DWT_CTRL_PCSAMPLENA_Pos)` | DWT CTRL: PCSAMPLENA Mask | \[1192\](../CMSIS/core_cm7.h#L1192) |
| `DWT_CTRL_SYNCTAP_Pos` | `10U` | DWT CTRL: SYNCTAP Position | \[1194\](../CMSIS/core_cm7.h#L1194) |
| `DWT_CTRL_SYNCTAP_Msk` | `(0x3UL << DWT_CTRL_SYNCTAP_Pos)` | DWT CTRL: SYNCTAP Mask | \[1195\](../CMSIS/core_cm7.h#L1195) |
| `DWT_CTRL_CYCTAP_Pos` | `9U` | DWT CTRL: CYCTAP Position | \[1197\](../CMSIS/core_cm7.h#L1197) |
| `DWT_CTRL_CYCTAP_Msk` | `(0x1UL << DWT_CTRL_CYCTAP_Pos)` | DWT CTRL: CYCTAP Mask | \[1198\](../CMSIS/core_cm7.h#L1198) |
| `DWT_CTRL_POSTINIT_Pos` | `5U` | DWT CTRL: POSTINIT Position | \[1200\](../CMSIS/core_cm7.h#L1200) |
| `DWT_CTRL_POSTINIT_Msk` | `(0xFUL << DWT_CTRL_POSTINIT_Pos)` | DWT CTRL: POSTINIT Mask | \[1201\](../CMSIS/core_cm7.h#L1201) |
| `DWT_CTRL_POSTPRESET_Pos` | `1U` | DWT CTRL: POSTPRESET Position | \[1203\](../CMSIS/core_cm7.h#L1203) |
| `DWT_CTRL_POSTPRESET_Msk` | `(0xFUL << DWT_CTRL_POSTPRESET_Pos)` | DWT CTRL: POSTPRESET Mask | \[1204\](../CMSIS/core_cm7.h#L1204) |
| `DWT_CTRL_CYCCNTENA_Pos` | `0U` | DWT CTRL: CYCCNTENA Position | \[1206\](../CMSIS/core_cm7.h#L1206) |
| `DWT_CTRL_CYCCNTENA_Msk` | `(0x1UL )` | < DWT_CTRL_CYCCNTENA_Pos | \[1207\](../CMSIS/core_cm7.h#L1207) |
| `DWT_CPICNT_CPICNT_Pos` | `0U` | DWT CPICNT: CPICNT Position | \[1210\](../CMSIS/core_cm7.h#L1210) |
| `DWT_CPICNT_CPICNT_Msk` | `(0xFFUL )` | < DWT_CPICNT_CPICNT_Pos | \[1211\](../CMSIS/core_cm7.h#L1211) |
| `DWT_EXCCNT_EXCCNT_Pos` | `0U` | DWT EXCCNT: EXCCNT Position | \[1214\](../CMSIS/core_cm7.h#L1214) |
| `DWT_EXCCNT_EXCCNT_Msk` | `(0xFFUL )` | < DWT_EXCCNT_EXCCNT_Pos | \[1215\](../CMSIS/core_cm7.h#L1215) |
| `DWT_SLEEPCNT_SLEEPCNT_Pos` | `0U` | DWT SLEEPCNT: SLEEPCNT Position | \[1218\](../CMSIS/core_cm7.h#L1218) |
| `DWT_SLEEPCNT_SLEEPCNT_Msk` | `(0xFFUL )` | < DWT_SLEEPCNT_SLEEPCNT_Pos | \[1219\](../CMSIS/core_cm7.h#L1219) |
| `DWT_LSUCNT_LSUCNT_Pos` | `0U` | DWT LSUCNT: LSUCNT Position | \[1222\](../CMSIS/core_cm7.h#L1222) |
| `DWT_LSUCNT_LSUCNT_Msk` | `(0xFFUL )` | < DWT_LSUCNT_LSUCNT_Pos | \[1223\](../CMSIS/core_cm7.h#L1223) |
| `DWT_FOLDCNT_FOLDCNT_Pos` | `0U` | DWT FOLDCNT: FOLDCNT Position | \[1226\](../CMSIS/core_cm7.h#L1226) |
| `DWT_FOLDCNT_FOLDCNT_Msk` | `(0xFFUL )` | < DWT_FOLDCNT_FOLDCNT_Pos | \[1227\](../CMSIS/core_cm7.h#L1227) |
| `DWT_MASK_MASK_Pos` | `0U` | DWT MASK: MASK Position | \[1230\](../CMSIS/core_cm7.h#L1230) |
| `DWT_MASK_MASK_Msk` | `(0x1FUL )` | < DWT_MASK_MASK_Pos | \[1231\](../CMSIS/core_cm7.h#L1231) |
| `DWT_FUNCTION_MATCHED_Pos` | `24U` | DWT FUNCTION: MATCHED Position | \[1234\](../CMSIS/core_cm7.h#L1234) |
| `DWT_FUNCTION_MATCHED_Msk` | `(0x1UL << DWT_FUNCTION_MATCHED_Pos)` | DWT FUNCTION: MATCHED Mask | \[1235\](../CMSIS/core_cm7.h#L1235) |
| `DWT_FUNCTION_DATAVADDR1_Pos` | `16U` | DWT FUNCTION: DATAVADDR1 Position | \[1237\](../CMSIS/core_cm7.h#L1237) |
| `DWT_FUNCTION_DATAVADDR1_Msk` | `(0xFUL << DWT_FUNCTION_DATAVADDR1_Pos)` | DWT FUNCTION: DATAVADDR1 Mask | \[1238\](../CMSIS/core_cm7.h#L1238) |
| `DWT_FUNCTION_DATAVADDR0_Pos` | `12U` | DWT FUNCTION: DATAVADDR0 Position | \[1240\](../CMSIS/core_cm7.h#L1240) |
| `DWT_FUNCTION_DATAVADDR0_Msk` | `(0xFUL << DWT_FUNCTION_DATAVADDR0_Pos)` | DWT FUNCTION: DATAVADDR0 Mask | \[1241\](../CMSIS/core_cm7.h#L1241) |
| `DWT_FUNCTION_DATAVSIZE_Pos` | `10U` | DWT FUNCTION: DATAVSIZE Position | \[1243\](../CMSIS/core_cm7.h#L1243) |
| `DWT_FUNCTION_DATAVSIZE_Msk` | `(0x3UL << DWT_FUNCTION_DATAVSIZE_Pos)` | DWT FUNCTION: DATAVSIZE Mask | \[1244\](../CMSIS/core_cm7.h#L1244) |
| `DWT_FUNCTION_LNK1ENA_Pos` | `9U` | DWT FUNCTION: LNK1ENA Position | \[1246\](../CMSIS/core_cm7.h#L1246) |
| `DWT_FUNCTION_LNK1ENA_Msk` | `(0x1UL << DWT_FUNCTION_LNK1ENA_Pos)` | DWT FUNCTION: LNK1ENA Mask | \[1247\](../CMSIS/core_cm7.h#L1247) |
| `DWT_FUNCTION_DATAVMATCH_Pos` | `8U` | DWT FUNCTION: DATAVMATCH Position | \[1249\](../CMSIS/core_cm7.h#L1249) |
| `DWT_FUNCTION_DATAVMATCH_Msk` | `(0x1UL << DWT_FUNCTION_DATAVMATCH_Pos)` | DWT FUNCTION: DATAVMATCH Mask | \[1250\](../CMSIS/core_cm7.h#L1250) |
| `DWT_FUNCTION_CYCMATCH_Pos` | `7U` | DWT FUNCTION: CYCMATCH Position | \[1252\](../CMSIS/core_cm7.h#L1252) |
| `DWT_FUNCTION_CYCMATCH_Msk` | `(0x1UL << DWT_FUNCTION_CYCMATCH_Pos)` | DWT FUNCTION: CYCMATCH Mask | \[1253\](../CMSIS/core_cm7.h#L1253) |
| `DWT_FUNCTION_EMITRANGE_Pos` | `5U` | DWT FUNCTION: EMITRANGE Position | \[1255\](../CMSIS/core_cm7.h#L1255) |
| `DWT_FUNCTION_EMITRANGE_Msk` | `(0x1UL << DWT_FUNCTION_EMITRANGE_Pos)` | DWT FUNCTION: EMITRANGE Mask | \[1256\](../CMSIS/core_cm7.h#L1256) |
| `DWT_FUNCTION_FUNCTION_Pos` | `0U` | DWT FUNCTION: FUNCTION Position | \[1258\](../CMSIS/core_cm7.h#L1258) |
| `DWT_FUNCTION_FUNCTION_Msk` | `(0xFUL )` | < DWT_FUNCTION_FUNCTION_Pos | \[1259\](../CMSIS/core_cm7.h#L1259) |
| `TPI_ACPR_PRESCALER_Pos` | `0U` | TPI ACPR: PRESCALER Position | \[1303\](../CMSIS/core_cm7.h#L1303) |
| `TPI_ACPR_PRESCALER_Msk` | `(0x1FFFUL )` | < TPI_ACPR_PRESCALER_Pos | \[1304\](../CMSIS/core_cm7.h#L1304) |
| `TPI_SPPR_TXMODE_Pos` | `0U` | TPI SPPR: TXMODE Position | \[1307\](../CMSIS/core_cm7.h#L1307) |
| `TPI_SPPR_TXMODE_Msk` | `(0x3UL )` | < TPI_SPPR_TXMODE_Pos | \[1308\](../CMSIS/core_cm7.h#L1308) |
| `TPI_FFSR_FtNonStop_Pos` | `3U` | TPI FFSR: FtNonStop Position | \[1311\](../CMSIS/core_cm7.h#L1311) |
| `TPI_FFSR_FtNonStop_Msk` | `(0x1UL << TPI_FFSR_FtNonStop_Pos)` | TPI FFSR: FtNonStop Mask | \[1312\](../CMSIS/core_cm7.h#L1312) |
| `TPI_FFSR_TCPresent_Pos` | `2U` | TPI FFSR: TCPresent Position | \[1314\](../CMSIS/core_cm7.h#L1314) |
| `TPI_FFSR_TCPresent_Msk` | `(0x1UL << TPI_FFSR_TCPresent_Pos)` | TPI FFSR: TCPresent Mask | \[1315\](../CMSIS/core_cm7.h#L1315) |
| `TPI_FFSR_FtStopped_Pos` | `1U` | TPI FFSR: FtStopped Position | \[1317\](../CMSIS/core_cm7.h#L1317) |
| `TPI_FFSR_FtStopped_Msk` | `(0x1UL << TPI_FFSR_FtStopped_Pos)` | TPI FFSR: FtStopped Mask | \[1318\](../CMSIS/core_cm7.h#L1318) |
| `TPI_FFSR_FlInProg_Pos` | `0U` | TPI FFSR: FlInProg Position | \[1320\](../CMSIS/core_cm7.h#L1320) |
| `TPI_FFSR_FlInProg_Msk` | `(0x1UL )` | < TPI_FFSR_FlInProg_Pos | \[1321\](../CMSIS/core_cm7.h#L1321) |
| `TPI_FFCR_TrigIn_Pos` | `8U` | TPI FFCR: TrigIn Position | \[1324\](../CMSIS/core_cm7.h#L1324) |
| `TPI_FFCR_TrigIn_Msk` | `(0x1UL << TPI_FFCR_TrigIn_Pos)` | TPI FFCR: TrigIn Mask | \[1325\](../CMSIS/core_cm7.h#L1325) |
| `TPI_FFCR_EnFCont_Pos` | `1U` | TPI FFCR: EnFCont Position | \[1327\](../CMSIS/core_cm7.h#L1327) |
| `TPI_FFCR_EnFCont_Msk` | `(0x1UL << TPI_FFCR_EnFCont_Pos)` | TPI FFCR: EnFCont Mask | \[1328\](../CMSIS/core_cm7.h#L1328) |
| `TPI_TRIGGER_TRIGGER_Pos` | `0U` | TPI TRIGGER: TRIGGER Position | \[1331\](../CMSIS/core_cm7.h#L1331) |
| `TPI_TRIGGER_TRIGGER_Msk` | `(0x1UL )` | < TPI_TRIGGER_TRIGGER_Pos | \[1332\](../CMSIS/core_cm7.h#L1332) |
| `TPI_FIFO0_ITM_ATVALID_Pos` | `29U` | TPI FIFO0: ITM_ATVALID Position | \[1335\](../CMSIS/core_cm7.h#L1335) |
| `TPI_FIFO0_ITM_ATVALID_Msk` | `(0x1UL << TPI_FIFO0_ITM_ATVALID_Pos)` | TPI FIFO0: ITM_ATVALID Mask | \[1336\](../CMSIS/core_cm7.h#L1336) |
| `TPI_FIFO0_ITM_bytecount_Pos` | `27U` | TPI FIFO0: ITM_bytecount Position | \[1338\](../CMSIS/core_cm7.h#L1338) |
| `TPI_FIFO0_ITM_bytecount_Msk` | `(0x3UL << TPI_FIFO0_ITM_bytecount_Pos)` | TPI FIFO0: ITM_bytecount Mask | \[1339\](../CMSIS/core_cm7.h#L1339) |
| `TPI_FIFO0_ETM_ATVALID_Pos` | `26U` | TPI FIFO0: ETM_ATVALID Position | \[1341\](../CMSIS/core_cm7.h#L1341) |
| `TPI_FIFO0_ETM_ATVALID_Msk` | `(0x1UL << TPI_FIFO0_ETM_ATVALID_Pos)` | TPI FIFO0: ETM_ATVALID Mask | \[1342\](../CMSIS/core_cm7.h#L1342) |
| `TPI_FIFO0_ETM_bytecount_Pos` | `24U` | TPI FIFO0: ETM_bytecount Position | \[1344\](../CMSIS/core_cm7.h#L1344) |
| `TPI_FIFO0_ETM_bytecount_Msk` | `(0x3UL << TPI_FIFO0_ETM_bytecount_Pos)` | TPI FIFO0: ETM_bytecount Mask | \[1345\](../CMSIS/core_cm7.h#L1345) |
| `TPI_FIFO0_ETM2_Pos` | `16U` | TPI FIFO0: ETM2 Position | \[1347\](../CMSIS/core_cm7.h#L1347) |
| `TPI_FIFO0_ETM2_Msk` | `(0xFFUL << TPI_FIFO0_ETM2_Pos)` | TPI FIFO0: ETM2 Mask | \[1348\](../CMSIS/core_cm7.h#L1348) |
| `TPI_FIFO0_ETM1_Pos` | `8U` | TPI FIFO0: ETM1 Position | \[1350\](../CMSIS/core_cm7.h#L1350) |
| `TPI_FIFO0_ETM1_Msk` | `(0xFFUL << TPI_FIFO0_ETM1_Pos)` | TPI FIFO0: ETM1 Mask | \[1351\](../CMSIS/core_cm7.h#L1351) |
| `TPI_FIFO0_ETM0_Pos` | `0U` | TPI FIFO0: ETM0 Position | \[1353\](../CMSIS/core_cm7.h#L1353) |
| `TPI_FIFO0_ETM0_Msk` | `(0xFFUL )` | < TPI_FIFO0_ETM0_Pos | \[1354\](../CMSIS/core_cm7.h#L1354) |
| `TPI_ITATBCTR2_ATREADY2_Pos` | `0U` | TPI ITATBCTR2: ATREADY2 Position | \[1357\](../CMSIS/core_cm7.h#L1357) |
| `TPI_ITATBCTR2_ATREADY2_Msk` | `(0x1UL )` | < TPI_ITATBCTR2_ATREADY2_Pos | \[1358\](../CMSIS/core_cm7.h#L1358) |
| `TPI_ITATBCTR2_ATREADY1_Pos` | `0U` | TPI ITATBCTR2: ATREADY1 Position | \[1360\](../CMSIS/core_cm7.h#L1360) |
| `TPI_ITATBCTR2_ATREADY1_Msk` | `(0x1UL )` | < TPI_ITATBCTR2_ATREADY1_Pos | \[1361\](../CMSIS/core_cm7.h#L1361) |
| `TPI_FIFO1_ITM_ATVALID_Pos` | `29U` | TPI FIFO1: ITM_ATVALID Position | \[1364\](../CMSIS/core_cm7.h#L1364) |
| `TPI_FIFO1_ITM_ATVALID_Msk` | `(0x1UL << TPI_FIFO1_ITM_ATVALID_Pos)` | TPI FIFO1: ITM_ATVALID Mask | \[1365\](../CMSIS/core_cm7.h#L1365) |
| `TPI_FIFO1_ITM_bytecount_Pos` | `27U` | TPI FIFO1: ITM_bytecount Position | \[1367\](../CMSIS/core_cm7.h#L1367) |
| `TPI_FIFO1_ITM_bytecount_Msk` | `(0x3UL << TPI_FIFO1_ITM_bytecount_Pos)` | TPI FIFO1: ITM_bytecount Mask | \[1368\](../CMSIS/core_cm7.h#L1368) |
| `TPI_FIFO1_ETM_ATVALID_Pos` | `26U` | TPI FIFO1: ETM_ATVALID Position | \[1370\](../CMSIS/core_cm7.h#L1370) |
| `TPI_FIFO1_ETM_ATVALID_Msk` | `(0x1UL << TPI_FIFO1_ETM_ATVALID_Pos)` | TPI FIFO1: ETM_ATVALID Mask | \[1371\](../CMSIS/core_cm7.h#L1371) |
| `TPI_FIFO1_ETM_bytecount_Pos` | `24U` | TPI FIFO1: ETM_bytecount Position | \[1373\](../CMSIS/core_cm7.h#L1373) |
| `TPI_FIFO1_ETM_bytecount_Msk` | `(0x3UL << TPI_FIFO1_ETM_bytecount_Pos)` | TPI FIFO1: ETM_bytecount Mask | \[1374\](../CMSIS/core_cm7.h#L1374) |
| `TPI_FIFO1_ITM2_Pos` | `16U` | TPI FIFO1: ITM2 Position | \[1376\](../CMSIS/core_cm7.h#L1376) |
| `TPI_FIFO1_ITM2_Msk` | `(0xFFUL << TPI_FIFO1_ITM2_Pos)` | TPI FIFO1: ITM2 Mask | \[1377\](../CMSIS/core_cm7.h#L1377) |
| `TPI_FIFO1_ITM1_Pos` | `8U` | TPI FIFO1: ITM1 Position | \[1379\](../CMSIS/core_cm7.h#L1379) |
| `TPI_FIFO1_ITM1_Msk` | `(0xFFUL << TPI_FIFO1_ITM1_Pos)` | TPI FIFO1: ITM1 Mask | \[1380\](../CMSIS/core_cm7.h#L1380) |
| `TPI_FIFO1_ITM0_Pos` | `0U` | TPI FIFO1: ITM0 Position | \[1382\](../CMSIS/core_cm7.h#L1382) |
| `TPI_FIFO1_ITM0_Msk` | `(0xFFUL )` | < TPI_FIFO1_ITM0_Pos | \[1383\](../CMSIS/core_cm7.h#L1383) |
| `TPI_ITATBCTR0_ATREADY2_Pos` | `0U` | TPI ITATBCTR0: ATREADY2 Position | \[1386\](../CMSIS/core_cm7.h#L1386) |
| `TPI_ITATBCTR0_ATREADY2_Msk` | `(0x1UL )` | < TPI_ITATBCTR0_ATREADY2_Pos | \[1387\](../CMSIS/core_cm7.h#L1387) |
| `TPI_ITATBCTR0_ATREADY1_Pos` | `0U` | TPI ITATBCTR0: ATREADY1 Position | \[1389\](../CMSIS/core_cm7.h#L1389) |
| `TPI_ITATBCTR0_ATREADY1_Msk` | `(0x1UL )` | < TPI_ITATBCTR0_ATREADY1_Pos | \[1390\](../CMSIS/core_cm7.h#L1390) |
| `TPI_ITCTRL_Mode_Pos` | `0U` | TPI ITCTRL: Mode Position | \[1393\](../CMSIS/core_cm7.h#L1393) |
| `TPI_ITCTRL_Mode_Msk` | `(0x3UL )` | < TPI_ITCTRL_Mode_Pos | \[1394\](../CMSIS/core_cm7.h#L1394) |
| `TPI_DEVID_NRZVALID_Pos` | `11U` | TPI DEVID: NRZVALID Position | \[1397\](../CMSIS/core_cm7.h#L1397) |
| `TPI_DEVID_NRZVALID_Msk` | `(0x1UL << TPI_DEVID_NRZVALID_Pos)` | TPI DEVID: NRZVALID Mask | \[1398\](../CMSIS/core_cm7.h#L1398) |
| `TPI_DEVID_MANCVALID_Pos` | `10U` | TPI DEVID: MANCVALID Position | \[1400\](../CMSIS/core_cm7.h#L1400) |
| `TPI_DEVID_MANCVALID_Msk` | `(0x1UL << TPI_DEVID_MANCVALID_Pos)` | TPI DEVID: MANCVALID Mask | \[1401\](../CMSIS/core_cm7.h#L1401) |
| `TPI_DEVID_PTINVALID_Pos` | `9U` | TPI DEVID: PTINVALID Position | \[1403\](../CMSIS/core_cm7.h#L1403) |
| `TPI_DEVID_PTINVALID_Msk` | `(0x1UL << TPI_DEVID_PTINVALID_Pos)` | TPI DEVID: PTINVALID Mask | \[1404\](../CMSIS/core_cm7.h#L1404) |
| `TPI_DEVID_MinBufSz_Pos` | `6U` | TPI DEVID: MinBufSz Position | \[1406\](../CMSIS/core_cm7.h#L1406) |
| `TPI_DEVID_MinBufSz_Msk` | `(0x7UL << TPI_DEVID_MinBufSz_Pos)` | TPI DEVID: MinBufSz Mask | \[1407\](../CMSIS/core_cm7.h#L1407) |
| `TPI_DEVID_AsynClkIn_Pos` | `5U` | TPI DEVID: AsynClkIn Position | \[1409\](../CMSIS/core_cm7.h#L1409) |
| `TPI_DEVID_AsynClkIn_Msk` | `(0x1UL << TPI_DEVID_AsynClkIn_Pos)` | TPI DEVID: AsynClkIn Mask | \[1410\](../CMSIS/core_cm7.h#L1410) |
| `TPI_DEVID_NrTraceInput_Pos` | `0U` | TPI DEVID: NrTraceInput Position | \[1412\](../CMSIS/core_cm7.h#L1412) |
| `TPI_DEVID_NrTraceInput_Msk` | `(0x1FUL )` | < TPI_DEVID_NrTraceInput_Pos | \[1413\](../CMSIS/core_cm7.h#L1413) |
| `TPI_DEVTYPE_SubType_Pos` | `4U` | TPI DEVTYPE: SubType Position | \[1416\](../CMSIS/core_cm7.h#L1416) |
| `TPI_DEVTYPE_SubType_Msk` | `(0xFUL )` | < TPI_DEVTYPE_SubType_Pos | \[1417\](../CMSIS/core_cm7.h#L1417) |
| `TPI_DEVTYPE_MajorType_Pos` | `0U` | TPI DEVTYPE: MajorType Position | \[1419\](../CMSIS/core_cm7.h#L1419) |
| `TPI_DEVTYPE_MajorType_Msk` | `(0xFUL << TPI_DEVTYPE_MajorType_Pos)` | TPI DEVTYPE: MajorType Mask | \[1420\](../CMSIS/core_cm7.h#L1420) |
| `MPU_TYPE_RALIASES` | `4U` | — | \[1451\](../CMSIS/core_cm7.h#L1451) |
| `MPU_TYPE_IREGION_Pos` | `16U` | MPU TYPE: IREGION Position | \[1454\](../CMSIS/core_cm7.h#L1454) |
| `MPU_TYPE_IREGION_Msk` | `(0xFFUL << MPU_TYPE_IREGION_Pos)` | MPU TYPE: IREGION Mask | \[1455\](../CMSIS/core_cm7.h#L1455) |
| `MPU_TYPE_DREGION_Pos` | `8U` | MPU TYPE: DREGION Position | \[1457\](../CMSIS/core_cm7.h#L1457) |
| `MPU_TYPE_DREGION_Msk` | `(0xFFUL << MPU_TYPE_DREGION_Pos)` | MPU TYPE: DREGION Mask | \[1458\](../CMSIS/core_cm7.h#L1458) |
| `MPU_TYPE_SEPARATE_Pos` | `0U` | MPU TYPE: SEPARATE Position | \[1460\](../CMSIS/core_cm7.h#L1460) |
| `MPU_TYPE_SEPARATE_Msk` | `(1UL )` | < MPU_TYPE_SEPARATE_Pos | \[1461\](../CMSIS/core_cm7.h#L1461) |
| `MPU_CTRL_PRIVDEFENA_Pos` | `2U` | MPU CTRL: PRIVDEFENA Position | \[1464\](../CMSIS/core_cm7.h#L1464) |
| `MPU_CTRL_PRIVDEFENA_Msk` | `(1UL << MPU_CTRL_PRIVDEFENA_Pos)` | MPU CTRL: PRIVDEFENA Mask | \[1465\](../CMSIS/core_cm7.h#L1465) |
| `MPU_CTRL_HFNMIENA_Pos` | `1U` | MPU CTRL: HFNMIENA Position | \[1467\](../CMSIS/core_cm7.h#L1467) |
| `MPU_CTRL_HFNMIENA_Msk` | `(1UL << MPU_CTRL_HFNMIENA_Pos)` | MPU CTRL: HFNMIENA Mask | \[1468\](../CMSIS/core_cm7.h#L1468) |
| `MPU_CTRL_ENABLE_Pos` | `0U` | MPU CTRL: ENABLE Position | \[1470\](../CMSIS/core_cm7.h#L1470) |
| `MPU_CTRL_ENABLE_Msk` | `(1UL )` | < MPU_CTRL_ENABLE_Pos | \[1471\](../CMSIS/core_cm7.h#L1471) |
| `MPU_RNR_REGION_Pos` | `0U` | MPU RNR: REGION Position | \[1474\](../CMSIS/core_cm7.h#L1474) |
| `MPU_RNR_REGION_Msk` | `(0xFFUL )` | < MPU_RNR_REGION_Pos | \[1475\](../CMSIS/core_cm7.h#L1475) |
| `MPU_RBAR_ADDR_Pos` | `5U` | MPU RBAR: ADDR Position | \[1478\](../CMSIS/core_cm7.h#L1478) |
| `MPU_RBAR_ADDR_Msk` | `(0x7FFFFFFUL << MPU_RBAR_ADDR_Pos)` | MPU RBAR: ADDR Mask | \[1479\](../CMSIS/core_cm7.h#L1479) |
| `MPU_RBAR_VALID_Pos` | `4U` | MPU RBAR: VALID Position | \[1481\](../CMSIS/core_cm7.h#L1481) |
| `MPU_RBAR_VALID_Msk` | `(1UL << MPU_RBAR_VALID_Pos)` | MPU RBAR: VALID Mask | \[1482\](../CMSIS/core_cm7.h#L1482) |
| `MPU_RBAR_REGION_Pos` | `0U` | MPU RBAR: REGION Position | \[1484\](../CMSIS/core_cm7.h#L1484) |
| `MPU_RBAR_REGION_Msk` | `(0xFUL )` | < MPU_RBAR_REGION_Pos | \[1485\](../CMSIS/core_cm7.h#L1485) |
| `MPU_RASR_ATTRS_Pos` | `16U` | MPU RASR: MPU Region Attribute field Position | \[1488\](../CMSIS/core_cm7.h#L1488) |
| `MPU_RASR_ATTRS_Msk` | `(0xFFFFUL << MPU_RASR_ATTRS_Pos)` | MPU RASR: MPU Region Attribute field Mask | \[1489\](../CMSIS/core_cm7.h#L1489) |
| `MPU_RASR_XN_Pos` | `28U` | MPU RASR: ATTRS.XN Position | \[1491\](../CMSIS/core_cm7.h#L1491) |
| `MPU_RASR_XN_Msk` | `(1UL << MPU_RASR_XN_Pos)` | MPU RASR: ATTRS.XN Mask | \[1492\](../CMSIS/core_cm7.h#L1492) |
| `MPU_RASR_AP_Pos` | `24U` | MPU RASR: ATTRS.AP Position | \[1494\](../CMSIS/core_cm7.h#L1494) |
| `MPU_RASR_AP_Msk` | `(0x7UL << MPU_RASR_AP_Pos)` | MPU RASR: ATTRS.AP Mask | \[1495\](../CMSIS/core_cm7.h#L1495) |
| `MPU_RASR_TEX_Pos` | `19U` | MPU RASR: ATTRS.TEX Position | \[1497\](../CMSIS/core_cm7.h#L1497) |
| `MPU_RASR_TEX_Msk` | `(0x7UL << MPU_RASR_TEX_Pos)` | MPU RASR: ATTRS.TEX Mask | \[1498\](../CMSIS/core_cm7.h#L1498) |
| `MPU_RASR_S_Pos` | `18U` | MPU RASR: ATTRS.S Position | \[1500\](../CMSIS/core_cm7.h#L1500) |
| `MPU_RASR_S_Msk` | `(1UL << MPU_RASR_S_Pos)` | MPU RASR: ATTRS.S Mask | \[1501\](../CMSIS/core_cm7.h#L1501) |
| `MPU_RASR_C_Pos` | `17U` | MPU RASR: ATTRS.C Position | \[1503\](../CMSIS/core_cm7.h#L1503) |
| `MPU_RASR_C_Msk` | `(1UL << MPU_RASR_C_Pos)` | MPU RASR: ATTRS.C Mask | \[1504\](../CMSIS/core_cm7.h#L1504) |
| `MPU_RASR_B_Pos` | `16U` | MPU RASR: ATTRS.B Position | \[1506\](../CMSIS/core_cm7.h#L1506) |
| `MPU_RASR_B_Msk` | `(1UL << MPU_RASR_B_Pos)` | MPU RASR: ATTRS.B Mask | \[1507\](../CMSIS/core_cm7.h#L1507) |
| `MPU_RASR_SRD_Pos` | `8U` | MPU RASR: Sub-Region Disable Position | \[1509\](../CMSIS/core_cm7.h#L1509) |
| `MPU_RASR_SRD_Msk` | `(0xFFUL << MPU_RASR_SRD_Pos)` | MPU RASR: Sub-Region Disable Mask | \[1510\](../CMSIS/core_cm7.h#L1510) |
| `MPU_RASR_SIZE_Pos` | `1U` | MPU RASR: Region Size Field Position | \[1512\](../CMSIS/core_cm7.h#L1512) |
| `MPU_RASR_SIZE_Msk` | `(0x1FUL << MPU_RASR_SIZE_Pos)` | MPU RASR: Region Size Field Mask | \[1513\](../CMSIS/core_cm7.h#L1513) |
| `MPU_RASR_ENABLE_Pos` | `0U` | MPU RASR: Region enable bit Position | \[1515\](../CMSIS/core_cm7.h#L1515) |
| `MPU_RASR_ENABLE_Msk` | `(1UL )` | < MPU_RASR_ENABLE_Pos | \[1516\](../CMSIS/core_cm7.h#L1516) |
| `FPU_FPCCR_ASPEN_Pos` | `31U` | FPCCR: ASPEN bit Position | \[1544\](../CMSIS/core_cm7.h#L1544) |
| `FPU_FPCCR_ASPEN_Msk` | `(1UL << FPU_FPCCR_ASPEN_Pos)` | FPCCR: ASPEN bit Mask | \[1545\](../CMSIS/core_cm7.h#L1545) |
| `FPU_FPCCR_LSPEN_Pos` | `30U` | FPCCR: LSPEN Position | \[1547\](../CMSIS/core_cm7.h#L1547) |
| `FPU_FPCCR_LSPEN_Msk` | `(1UL << FPU_FPCCR_LSPEN_Pos)` | FPCCR: LSPEN bit Mask | \[1548\](../CMSIS/core_cm7.h#L1548) |
| `FPU_FPCCR_MONRDY_Pos` | `8U` | FPCCR: MONRDY Position | \[1550\](../CMSIS/core_cm7.h#L1550) |
| `FPU_FPCCR_MONRDY_Msk` | `(1UL << FPU_FPCCR_MONRDY_Pos)` | FPCCR: MONRDY bit Mask | \[1551\](../CMSIS/core_cm7.h#L1551) |
| `FPU_FPCCR_BFRDY_Pos` | `6U` | FPCCR: BFRDY Position | \[1553\](../CMSIS/core_cm7.h#L1553) |
| `FPU_FPCCR_BFRDY_Msk` | `(1UL << FPU_FPCCR_BFRDY_Pos)` | FPCCR: BFRDY bit Mask | \[1554\](../CMSIS/core_cm7.h#L1554) |
| `FPU_FPCCR_MMRDY_Pos` | `5U` | FPCCR: MMRDY Position | \[1556\](../CMSIS/core_cm7.h#L1556) |
| `FPU_FPCCR_MMRDY_Msk` | `(1UL << FPU_FPCCR_MMRDY_Pos)` | FPCCR: MMRDY bit Mask | \[1557\](../CMSIS/core_cm7.h#L1557) |
| `FPU_FPCCR_HFRDY_Pos` | `4U` | FPCCR: HFRDY Position | \[1559\](../CMSIS/core_cm7.h#L1559) |
| `FPU_FPCCR_HFRDY_Msk` | `(1UL << FPU_FPCCR_HFRDY_Pos)` | FPCCR: HFRDY bit Mask | \[1560\](../CMSIS/core_cm7.h#L1560) |
| `FPU_FPCCR_THREAD_Pos` | `3U` | FPCCR: processor mode bit Position | \[1562\](../CMSIS/core_cm7.h#L1562) |
| `FPU_FPCCR_THREAD_Msk` | `(1UL << FPU_FPCCR_THREAD_Pos)` | FPCCR: processor mode active bit Mask | \[1563\](../CMSIS/core_cm7.h#L1563) |
| `FPU_FPCCR_USER_Pos` | `1U` | FPCCR: privilege level bit Position | \[1565\](../CMSIS/core_cm7.h#L1565) |
| `FPU_FPCCR_USER_Msk` | `(1UL << FPU_FPCCR_USER_Pos)` | FPCCR: privilege level bit Mask | \[1566\](../CMSIS/core_cm7.h#L1566) |
| `FPU_FPCCR_LSPACT_Pos` | `0U` | FPCCR: Lazy state preservation active bit Position | \[1568\](../CMSIS/core_cm7.h#L1568) |
| `FPU_FPCCR_LSPACT_Msk` | `(1UL )` | < FPU_FPCCR_LSPACT_Pos | \[1569\](../CMSIS/core_cm7.h#L1569) |
| `FPU_FPCAR_ADDRESS_Pos` | `3U` | FPCAR: ADDRESS bit Position | \[1572\](../CMSIS/core_cm7.h#L1572) |
| `FPU_FPCAR_ADDRESS_Msk` | `(0x1FFFFFFFUL << FPU_FPCAR_ADDRESS_Pos)` | FPCAR: ADDRESS bit Mask | \[1573\](../CMSIS/core_cm7.h#L1573) |
| `FPU_FPDSCR_AHP_Pos` | `26U` | FPDSCR: AHP bit Position | \[1576\](../CMSIS/core_cm7.h#L1576) |
| `FPU_FPDSCR_AHP_Msk` | `(1UL << FPU_FPDSCR_AHP_Pos)` | FPDSCR: AHP bit Mask | \[1577\](../CMSIS/core_cm7.h#L1577) |
| `FPU_FPDSCR_DN_Pos` | `25U` | FPDSCR: DN bit Position | \[1579\](../CMSIS/core_cm7.h#L1579) |
| `FPU_FPDSCR_DN_Msk` | `(1UL << FPU_FPDSCR_DN_Pos)` | FPDSCR: DN bit Mask | \[1580\](../CMSIS/core_cm7.h#L1580) |
| `FPU_FPDSCR_FZ_Pos` | `24U` | FPDSCR: FZ bit Position | \[1582\](../CMSIS/core_cm7.h#L1582) |
| `FPU_FPDSCR_FZ_Msk` | `(1UL << FPU_FPDSCR_FZ_Pos)` | FPDSCR: FZ bit Mask | \[1583\](../CMSIS/core_cm7.h#L1583) |
| `FPU_FPDSCR_RMode_Pos` | `22U` | FPDSCR: RMode bit Position | \[1585\](../CMSIS/core_cm7.h#L1585) |
| `FPU_FPDSCR_RMode_Msk` | `(3UL << FPU_FPDSCR_RMode_Pos)` | FPDSCR: RMode bit Mask | \[1586\](../CMSIS/core_cm7.h#L1586) |
| `FPU_MVFR0_FP_rounding_modes_Pos` | `28U` | MVFR0: FP rounding modes bits Position | \[1589\](../CMSIS/core_cm7.h#L1589) |
| `FPU_MVFR0_FP_rounding_modes_Msk` | `(0xFUL << FPU_MVFR0_FP_rounding_modes_Pos)` | MVFR0: FP rounding modes bits Mask | \[1590\](../CMSIS/core_cm7.h#L1590) |
| `FPU_MVFR0_Short_vectors_Pos` | `24U` | MVFR0: Short vectors bits Position | \[1592\](../CMSIS/core_cm7.h#L1592) |
| `FPU_MVFR0_Short_vectors_Msk` | `(0xFUL << FPU_MVFR0_Short_vectors_Pos)` | MVFR0: Short vectors bits Mask | \[1593\](../CMSIS/core_cm7.h#L1593) |
| `FPU_MVFR0_Square_root_Pos` | `20U` | MVFR0: Square root bits Position | \[1595\](../CMSIS/core_cm7.h#L1595) |
| `FPU_MVFR0_Square_root_Msk` | `(0xFUL << FPU_MVFR0_Square_root_Pos)` | MVFR0: Square root bits Mask | \[1596\](../CMSIS/core_cm7.h#L1596) |
| `FPU_MVFR0_Divide_Pos` | `16U` | MVFR0: Divide bits Position | \[1598\](../CMSIS/core_cm7.h#L1598) |
| `FPU_MVFR0_Divide_Msk` | `(0xFUL << FPU_MVFR0_Divide_Pos)` | MVFR0: Divide bits Mask | \[1599\](../CMSIS/core_cm7.h#L1599) |
| `FPU_MVFR0_FP_excep_trapping_Pos` | `12U` | MVFR0: FP exception trapping bits Position | \[1601\](../CMSIS/core_cm7.h#L1601) |
| `FPU_MVFR0_FP_excep_trapping_Msk` | `(0xFUL << FPU_MVFR0_FP_excep_trapping_Pos)` | MVFR0: FP exception trapping bits Mask | \[1602\](../CMSIS/core_cm7.h#L1602) |
| `FPU_MVFR0_Double_precision_Pos` | `8U` | MVFR0: Double-precision bits Position | \[1604\](../CMSIS/core_cm7.h#L1604) |
| `FPU_MVFR0_Double_precision_Msk` | `(0xFUL << FPU_MVFR0_Double_precision_Pos)` | MVFR0: Double-precision bits Mask | \[1605\](../CMSIS/core_cm7.h#L1605) |
| `FPU_MVFR0_Single_precision_Pos` | `4U` | MVFR0: Single-precision bits Position | \[1607\](../CMSIS/core_cm7.h#L1607) |
| `FPU_MVFR0_Single_precision_Msk` | `(0xFUL << FPU_MVFR0_Single_precision_Pos)` | MVFR0: Single-precision bits Mask | \[1608\](../CMSIS/core_cm7.h#L1608) |
| `FPU_MVFR0_A_SIMD_registers_Pos` | `0U` | MVFR0: A_SIMD registers bits Position | \[1610\](../CMSIS/core_cm7.h#L1610) |
| `FPU_MVFR0_A_SIMD_registers_Msk` | `(0xFUL )` | < FPU_MVFR0_A_SIMD_registers_Pos | \[1611\](../CMSIS/core_cm7.h#L1611) |
| `FPU_MVFR1_FP_fused_MAC_Pos` | `28U` | MVFR1: FP fused MAC bits Position | \[1614\](../CMSIS/core_cm7.h#L1614) |
| `FPU_MVFR1_FP_fused_MAC_Msk` | `(0xFUL << FPU_MVFR1_FP_fused_MAC_Pos)` | MVFR1: FP fused MAC bits Mask | \[1615\](../CMSIS/core_cm7.h#L1615) |
| `FPU_MVFR1_FP_HPFP_Pos` | `24U` | MVFR1: FP HPFP bits Position | \[1617\](../CMSIS/core_cm7.h#L1617) |
| `FPU_MVFR1_FP_HPFP_Msk` | `(0xFUL << FPU_MVFR1_FP_HPFP_Pos)` | MVFR1: FP HPFP bits Mask | \[1618\](../CMSIS/core_cm7.h#L1618) |
| `FPU_MVFR1_D_NaN_mode_Pos` | `4U` | MVFR1: D_NaN mode bits Position | \[1620\](../CMSIS/core_cm7.h#L1620) |
| `FPU_MVFR1_D_NaN_mode_Msk` | `(0xFUL << FPU_MVFR1_D_NaN_mode_Pos)` | MVFR1: D_NaN mode bits Mask | \[1621\](../CMSIS/core_cm7.h#L1621) |
| `FPU_MVFR1_FtZ_mode_Pos` | `0U` | MVFR1: FtZ mode bits Position | \[1623\](../CMSIS/core_cm7.h#L1623) |
| `FPU_MVFR1_FtZ_mode_Msk` | `(0xFUL )` | < FPU_MVFR1_FtZ_mode_Pos | \[1624\](../CMSIS/core_cm7.h#L1624) |
| `FPU_MVFR2_VFP_Misc_Pos` | `4U` | MVFR2: VFP Misc bits Position | \[1628\](../CMSIS/core_cm7.h#L1628) |
| `FPU_MVFR2_VFP_Misc_Msk` | `(0xFUL << FPU_MVFR2_VFP_Misc_Pos)` | MVFR2: VFP Misc bits Mask | \[1629\](../CMSIS/core_cm7.h#L1629) |
| `CoreDebug_DHCSR_DBGKEY_Pos` | `16U` | CoreDebug DHCSR: DBGKEY Position | \[1653\](../CMSIS/core_cm7.h#L1653) |
| `CoreDebug_DHCSR_DBGKEY_Msk` | `(0xFFFFUL << CoreDebug_DHCSR_DBGKEY_Pos)` | CoreDebug DHCSR: DBGKEY Mask | \[1654\](../CMSIS/core_cm7.h#L1654) |
| `CoreDebug_DHCSR_S_RESET_ST_Pos` | `25U` | CoreDebug DHCSR: S_RESET_ST Position | \[1656\](../CMSIS/core_cm7.h#L1656) |
| `CoreDebug_DHCSR_S_RESET_ST_Msk` | `(1UL << CoreDebug_DHCSR_S_RESET_ST_Pos)` | CoreDebug DHCSR: S_RESET_ST Mask | \[1657\](../CMSIS/core_cm7.h#L1657) |
| `CoreDebug_DHCSR_S_RETIRE_ST_Pos` | `24U` | CoreDebug DHCSR: S_RETIRE_ST Position | \[1659\](../CMSIS/core_cm7.h#L1659) |
| `CoreDebug_DHCSR_S_RETIRE_ST_Msk` | `(1UL << CoreDebug_DHCSR_S_RETIRE_ST_Pos)` | CoreDebug DHCSR: S_RETIRE_ST Mask | \[1660\](../CMSIS/core_cm7.h#L1660) |
| `CoreDebug_DHCSR_S_LOCKUP_Pos` | `19U` | CoreDebug DHCSR: S_LOCKUP Position | \[1662\](../CMSIS/core_cm7.h#L1662) |
| `CoreDebug_DHCSR_S_LOCKUP_Msk` | `(1UL << CoreDebug_DHCSR_S_LOCKUP_Pos)` | CoreDebug DHCSR: S_LOCKUP Mask | \[1663\](../CMSIS/core_cm7.h#L1663) |
| `CoreDebug_DHCSR_S_SLEEP_Pos` | `18U` | CoreDebug DHCSR: S_SLEEP Position | \[1665\](../CMSIS/core_cm7.h#L1665) |
| `CoreDebug_DHCSR_S_SLEEP_Msk` | `(1UL << CoreDebug_DHCSR_S_SLEEP_Pos)` | CoreDebug DHCSR: S_SLEEP Mask | \[1666\](../CMSIS/core_cm7.h#L1666) |
| `CoreDebug_DHCSR_S_HALT_Pos` | `17U` | CoreDebug DHCSR: S_HALT Position | \[1668\](../CMSIS/core_cm7.h#L1668) |
| `CoreDebug_DHCSR_S_HALT_Msk` | `(1UL << CoreDebug_DHCSR_S_HALT_Pos)` | CoreDebug DHCSR: S_HALT Mask | \[1669\](../CMSIS/core_cm7.h#L1669) |
| `CoreDebug_DHCSR_S_REGRDY_Pos` | `16U` | CoreDebug DHCSR: S_REGRDY Position | \[1671\](../CMSIS/core_cm7.h#L1671) |
| `CoreDebug_DHCSR_S_REGRDY_Msk` | `(1UL << CoreDebug_DHCSR_S_REGRDY_Pos)` | CoreDebug DHCSR: S_REGRDY Mask | \[1672\](../CMSIS/core_cm7.h#L1672) |
| `CoreDebug_DHCSR_C_SNAPSTALL_Pos` | `5U` | CoreDebug DHCSR: C_SNAPSTALL Position | \[1674\](../CMSIS/core_cm7.h#L1674) |
| `CoreDebug_DHCSR_C_SNAPSTALL_Msk` | `(1UL << CoreDebug_DHCSR_C_SNAPSTALL_Pos)` | CoreDebug DHCSR: C_SNAPSTALL Mask | \[1675\](../CMSIS/core_cm7.h#L1675) |
| `CoreDebug_DHCSR_C_MASKINTS_Pos` | `3U` | CoreDebug DHCSR: C_MASKINTS Position | \[1677\](../CMSIS/core_cm7.h#L1677) |
| `CoreDebug_DHCSR_C_MASKINTS_Msk` | `(1UL << CoreDebug_DHCSR_C_MASKINTS_Pos)` | CoreDebug DHCSR: C_MASKINTS Mask | \[1678\](../CMSIS/core_cm7.h#L1678) |
| `CoreDebug_DHCSR_C_STEP_Pos` | `2U` | CoreDebug DHCSR: C_STEP Position | \[1680\](../CMSIS/core_cm7.h#L1680) |
| `CoreDebug_DHCSR_C_STEP_Msk` | `(1UL << CoreDebug_DHCSR_C_STEP_Pos)` | CoreDebug DHCSR: C_STEP Mask | \[1681\](../CMSIS/core_cm7.h#L1681) |
| `CoreDebug_DHCSR_C_HALT_Pos` | `1U` | CoreDebug DHCSR: C_HALT Position | \[1683\](../CMSIS/core_cm7.h#L1683) |
| `CoreDebug_DHCSR_C_HALT_Msk` | `(1UL << CoreDebug_DHCSR_C_HALT_Pos)` | CoreDebug DHCSR: C_HALT Mask | \[1684\](../CMSIS/core_cm7.h#L1684) |
| `CoreDebug_DHCSR_C_DEBUGEN_Pos` | `0U` | CoreDebug DHCSR: C_DEBUGEN Position | \[1686\](../CMSIS/core_cm7.h#L1686) |
| `CoreDebug_DHCSR_C_DEBUGEN_Msk` | `(1UL )` | < CoreDebug_DHCSR_C_DEBUGEN_Pos | \[1687\](../CMSIS/core_cm7.h#L1687) |
| `CoreDebug_DCRSR_REGWnR_Pos` | `16U` | CoreDebug DCRSR: REGWnR Position | \[1690\](../CMSIS/core_cm7.h#L1690) |
| `CoreDebug_DCRSR_REGWnR_Msk` | `(1UL << CoreDebug_DCRSR_REGWnR_Pos)` | CoreDebug DCRSR: REGWnR Mask | \[1691\](../CMSIS/core_cm7.h#L1691) |
| `CoreDebug_DCRSR_REGSEL_Pos` | `0U` | CoreDebug DCRSR: REGSEL Position | \[1693\](../CMSIS/core_cm7.h#L1693) |
| `CoreDebug_DCRSR_REGSEL_Msk` | `(0x1FUL )` | < CoreDebug_DCRSR_REGSEL_Pos | \[1694\](../CMSIS/core_cm7.h#L1694) |
| `CoreDebug_DEMCR_TRCENA_Pos` | `24U` | CoreDebug DEMCR: TRCENA Position | \[1697\](../CMSIS/core_cm7.h#L1697) |
| `CoreDebug_DEMCR_TRCENA_Msk` | `(1UL << CoreDebug_DEMCR_TRCENA_Pos)` | CoreDebug DEMCR: TRCENA Mask | \[1698\](../CMSIS/core_cm7.h#L1698) |
| `CoreDebug_DEMCR_MON_REQ_Pos` | `19U` | CoreDebug DEMCR: MON_REQ Position | \[1700\](../CMSIS/core_cm7.h#L1700) |
| `CoreDebug_DEMCR_MON_REQ_Msk` | `(1UL << CoreDebug_DEMCR_MON_REQ_Pos)` | CoreDebug DEMCR: MON_REQ Mask | \[1701\](../CMSIS/core_cm7.h#L1701) |
| `CoreDebug_DEMCR_MON_STEP_Pos` | `18U` | CoreDebug DEMCR: MON_STEP Position | \[1703\](../CMSIS/core_cm7.h#L1703) |
| `CoreDebug_DEMCR_MON_STEP_Msk` | `(1UL << CoreDebug_DEMCR_MON_STEP_Pos)` | CoreDebug DEMCR: MON_STEP Mask | \[1704\](../CMSIS/core_cm7.h#L1704) |
| `CoreDebug_DEMCR_MON_PEND_Pos` | `17U` | CoreDebug DEMCR: MON_PEND Position | \[1706\](../CMSIS/core_cm7.h#L1706) |
| `CoreDebug_DEMCR_MON_PEND_Msk` | `(1UL << CoreDebug_DEMCR_MON_PEND_Pos)` | CoreDebug DEMCR: MON_PEND Mask | \[1707\](../CMSIS/core_cm7.h#L1707) |
| `CoreDebug_DEMCR_MON_EN_Pos` | `16U` | CoreDebug DEMCR: MON_EN Position | \[1709\](../CMSIS/core_cm7.h#L1709) |
| `CoreDebug_DEMCR_MON_EN_Msk` | `(1UL << CoreDebug_DEMCR_MON_EN_Pos)` | CoreDebug DEMCR: MON_EN Mask | \[1710\](../CMSIS/core_cm7.h#L1710) |
| `CoreDebug_DEMCR_VC_HARDERR_Pos` | `10U` | CoreDebug DEMCR: VC_HARDERR Position | \[1712\](../CMSIS/core_cm7.h#L1712) |
| `CoreDebug_DEMCR_VC_HARDERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_HARDERR_Pos)` | CoreDebug DEMCR: VC_HARDERR Mask | \[1713\](../CMSIS/core_cm7.h#L1713) |
| `CoreDebug_DEMCR_VC_INTERR_Pos` | `9U` | CoreDebug DEMCR: VC_INTERR Position | \[1715\](../CMSIS/core_cm7.h#L1715) |
| `CoreDebug_DEMCR_VC_INTERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_INTERR_Pos)` | CoreDebug DEMCR: VC_INTERR Mask | \[1716\](../CMSIS/core_cm7.h#L1716) |
| `CoreDebug_DEMCR_VC_BUSERR_Pos` | `8U` | CoreDebug DEMCR: VC_BUSERR Position | \[1718\](../CMSIS/core_cm7.h#L1718) |
| `CoreDebug_DEMCR_VC_BUSERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_BUSERR_Pos)` | CoreDebug DEMCR: VC_BUSERR Mask | \[1719\](../CMSIS/core_cm7.h#L1719) |
| `CoreDebug_DEMCR_VC_STATERR_Pos` | `7U` | CoreDebug DEMCR: VC_STATERR Position | \[1721\](../CMSIS/core_cm7.h#L1721) |
| `CoreDebug_DEMCR_VC_STATERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_STATERR_Pos)` | CoreDebug DEMCR: VC_STATERR Mask | \[1722\](../CMSIS/core_cm7.h#L1722) |
| `CoreDebug_DEMCR_VC_CHKERR_Pos` | `6U` | CoreDebug DEMCR: VC_CHKERR Position | \[1724\](../CMSIS/core_cm7.h#L1724) |
| `CoreDebug_DEMCR_VC_CHKERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_CHKERR_Pos)` | CoreDebug DEMCR: VC_CHKERR Mask | \[1725\](../CMSIS/core_cm7.h#L1725) |
| `CoreDebug_DEMCR_VC_NOCPERR_Pos` | `5U` | CoreDebug DEMCR: VC_NOCPERR Position | \[1727\](../CMSIS/core_cm7.h#L1727) |
| `CoreDebug_DEMCR_VC_NOCPERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_NOCPERR_Pos)` | CoreDebug DEMCR: VC_NOCPERR Mask | \[1728\](../CMSIS/core_cm7.h#L1728) |
| `CoreDebug_DEMCR_VC_MMERR_Pos` | `4U` | CoreDebug DEMCR: VC_MMERR Position | \[1730\](../CMSIS/core_cm7.h#L1730) |
| `CoreDebug_DEMCR_VC_MMERR_Msk` | `(1UL << CoreDebug_DEMCR_VC_MMERR_Pos)` | CoreDebug DEMCR: VC_MMERR Mask | \[1731\](../CMSIS/core_cm7.h#L1731) |
| `CoreDebug_DEMCR_VC_CORERESET_Pos` | `0U` | CoreDebug DEMCR: VC_CORERESET Position | \[1733\](../CMSIS/core_cm7.h#L1733) |
| `CoreDebug_DEMCR_VC_CORERESET_Msk` | `(1UL )` | < CoreDebug_DEMCR_VC_CORERESET_Pos | \[1734\](../CMSIS/core_cm7.h#L1734) |
| `_VAL2FLD(field, value)` | `(((uint32_t)(value) << field ## _Pos) & field ## _Msk)` | — | \[1752\](../CMSIS/core_cm7.h#L1752) |
| `_FLD2VAL(field, value)` | `(((uint32_t)(value) & field ## _Msk) >> field ## _Pos)` | — | \[1760\](../CMSIS/core_cm7.h#L1760) |
| `SCS_BASE` | `(0xE000E000UL)` | System Control Space Base Address | \[1773\](../CMSIS/core_cm7.h#L1773) |
| `ITM_BASE` | `(0xE0000000UL)` | ITM Base Address | \[1774\](../CMSIS/core_cm7.h#L1774) |
| `DWT_BASE` | `(0xE0001000UL)` | DWT Base Address | \[1775\](../CMSIS/core_cm7.h#L1775) |
| `TPI_BASE` | `(0xE0040000UL)` | TPI Base Address | \[1776\](../CMSIS/core_cm7.h#L1776) |
| `CoreDebug_BASE` | `(0xE000EDF0UL)` | Core Debug Base Address | \[1777\](../CMSIS/core_cm7.h#L1777) |
| `SysTick_BASE` | `(SCS_BASE + 0x0010UL)` | SysTick Base Address | \[1778\](../CMSIS/core_cm7.h#L1778) |
| `NVIC_BASE` | `(SCS_BASE + 0x0100UL)` | NVIC Base Address | \[1779\](../CMSIS/core_cm7.h#L1779) |
| `SCB_BASE` | `(SCS_BASE + 0x0D00UL)` | System Control Block Base Address | \[1780\](../CMSIS/core_cm7.h#L1780) |
| `SCnSCB` | `((SCnSCB_Type *) SCS_BASE )` | System control Register not in SCB | \[1782\](../CMSIS/core_cm7.h#L1782) |
| `SCB` | `((SCB_Type *) SCB_BASE )` | SCB configuration struct | \[1783\](../CMSIS/core_cm7.h#L1783) |
| `SysTick` | `((SysTick_Type *) SysTick_BASE )` | SysTick configuration struct | \[1784\](../CMSIS/core_cm7.h#L1784) |
| `NVIC` | `((NVIC_Type *) NVIC_BASE )` | NVIC configuration struct | \[1785\](../CMSIS/core_cm7.h#L1785) |
| `ITM` | `((ITM_Type *) ITM_BASE )` | ITM configuration struct | \[1786\](../CMSIS/core_cm7.h#L1786) |
| `DWT` | `((DWT_Type *) DWT_BASE )` | DWT configuration struct | \[1787\](../CMSIS/core_cm7.h#L1787) |
| `TPI` | `((TPI_Type *) TPI_BASE )` | TPI configuration struct | \[1788\](../CMSIS/core_cm7.h#L1788) |
| `CoreDebug` | `((CoreDebug_Type *) CoreDebug_BASE)` | Core Debug configuration struct | \[1789\](../CMSIS/core_cm7.h#L1789) |
| `MPU_BASE` | `(SCS_BASE + 0x0D90UL)` | Memory Protection Unit | \[1792\](../CMSIS/core_cm7.h#L1792) |
| `MPU` | `((MPU_Type *) MPU_BASE )` | Memory Protection Unit | \[1793\](../CMSIS/core_cm7.h#L1793) |
| `FPU_BASE` | `(SCS_BASE + 0x0F30UL)` | Floating Point Unit | \[1796\](../CMSIS/core_cm7.h#L1796) |
| `FPU` | `((FPU_Type *) FPU_BASE )` | Floating Point Unit | \[1797\](../CMSIS/core_cm7.h#L1797) |
| `CMSIS_NVIC_VIRTUAL_HEADER_FILE` | `"cmsis_nvic_virtual.h"` | — | \[1827\](../CMSIS/core_cm7.h#L1827) |
| `NVIC_SetPriorityGrouping` | `__NVIC_SetPriorityGrouping` | — | \[1831\](../CMSIS/core_cm7.h#L1831) |
| `NVIC_GetPriorityGrouping` | `__NVIC_GetPriorityGrouping` | — | \[1832\](../CMSIS/core_cm7.h#L1832) |
| `NVIC_EnableIRQ` | `__NVIC_EnableIRQ` | — | \[1833\](../CMSIS/core_cm7.h#L1833) |
| `NVIC_GetEnableIRQ` | `__NVIC_GetEnableIRQ` | — | \[1834\](../CMSIS/core_cm7.h#L1834) |
| `NVIC_DisableIRQ` | `__NVIC_DisableIRQ` | — | \[1835\](../CMSIS/core_cm7.h#L1835) |
| `NVIC_GetPendingIRQ` | `__NVIC_GetPendingIRQ` | — | \[1836\](../CMSIS/core_cm7.h#L1836) |
| `NVIC_SetPendingIRQ` | `__NVIC_SetPendingIRQ` | — | \[1837\](../CMSIS/core_cm7.h#L1837) |
| `NVIC_ClearPendingIRQ` | `__NVIC_ClearPendingIRQ` | — | \[1838\](../CMSIS/core_cm7.h#L1838) |
| `NVIC_GetActive` | `__NVIC_GetActive` | — | \[1839\](../CMSIS/core_cm7.h#L1839) |
| `NVIC_SetPriority` | `__NVIC_SetPriority` | — | \[1840\](../CMSIS/core_cm7.h#L1840) |
| `NVIC_GetPriority` | `__NVIC_GetPriority` | — | \[1841\](../CMSIS/core_cm7.h#L1841) |
| `NVIC_SystemReset` | `__NVIC_SystemReset` | — | \[1842\](../CMSIS/core_cm7.h#L1842) |
| `CMSIS_VECTAB_VIRTUAL_HEADER_FILE` | `"cmsis_vectab_virtual.h"` | — | \[1847\](../CMSIS/core_cm7.h#L1847) |
| `NVIC_SetVector` | `__NVIC_SetVector` | — | \[1851\](../CMSIS/core_cm7.h#L1851) |
| `NVIC_GetVector` | `__NVIC_GetVector` | — | \[1852\](../CMSIS/core_cm7.h#L1852) |
| `NVIC_USER_IRQ_OFFSET` | `16` | — | \[1855\](../CMSIS/core_cm7.h#L1855) |
| `EXC_RETURN_HANDLER` | `(0xFFFFFFF1UL)` | return to Handler mode, uses MSP after return | \[1859\](../CMSIS/core_cm7.h#L1859) |
| `EXC_RETURN_THREAD_MSP` | `(0xFFFFFFF9UL)` | return to Thread mode, uses MSP after return | \[1860\](../CMSIS/core_cm7.h#L1860) |
| `EXC_RETURN_THREAD_PSP` | `(0xFFFFFFFDUL)` | return to Thread mode, uses PSP after return | \[1861\](../CMSIS/core_cm7.h#L1861) |
| `EXC_RETURN_HANDLER_FPU` | `(0xFFFFFFE1UL)` | return to Handler mode, uses MSP after return, restore floating-point state | \[1862\](../CMSIS/core_cm7.h#L1862) |
| `EXC_RETURN_THREAD_MSP_FPU` | `(0xFFFFFFE9UL)` | return to Thread mode, uses MSP after return, restore floating-point state | \[1863\](../CMSIS/core_cm7.h#L1863) |
| `EXC_RETURN_THREAD_PSP_FPU` | `(0xFFFFFFEDUL)` | return to Thread mode, uses PSP after return, restore floating-point state | \[1864\](../CMSIS/core_cm7.h#L1864) |
| `ITM_RXBUFFER_EMPTY` | `((int32_t)0x5AA55AA5U)` | Value identifying ref ITM_RxBuffer is ready for next character. | \[2286\](../CMSIS/core_cm7.h#L2286) |

## 类型定义

共 14 个 typedef 声明。

### 279 行

```c
typedef union
{
  struct
  {
    uint32_t _reserved0:16;              /*!< bit:  0..15  Reserved */
    uint32_t GE:4;                       /*!< bit: 16..19  Greater than or Equal flags */
    uint32_t _reserved1:7;               /*!< bit: 20..26  Reserved */
    uint32_t Q:1;                        /*!< bit:     27  Saturation condition flag */
    uint32_t V:1;                        /*!< bit:     28  Overflow condition code flag */
    uint32_t C:1;                        /*!< bit:     29  Carry condition code flag */
    uint32_t Z:1;                        /*!< bit:     30  Zero condition code flag */
    uint32_t N:1;                        /*!< bit:     31  Negative condition code flag */
  } b;                                   /*!< Structure used for bit  access */
  uint32_t w;                            /*!< Type      used for word access */
} APSR_Type;
```

### 318 行

```c
typedef union
{
  struct
  {
    uint32_t ISR:9;                      /*!< bit:  0.. 8  Exception number */
    uint32_t _reserved0:23;              /*!< bit:  9..31  Reserved */
  } b;                                   /*!< Structure used for bit  access */
  uint32_t w;                            /*!< Type      used for word access */
} IPSR_Type;
```

### 336 行

```c
typedef union
{
  struct
  {
    uint32_t ISR:9;                      /*!< bit:  0.. 8  Exception number */
    uint32_t _reserved0:1;               /*!< bit:      9  Reserved */
    uint32_t ICI_IT_1:6;                 /*!< bit: 10..15  ICI/IT part 1 */
    uint32_t GE:4;                       /*!< bit: 16..19  Greater than or Equal flags */
    uint32_t _reserved1:4;               /*!< bit: 20..23  Reserved */
    uint32_t T:1;                        /*!< bit:     24  Thumb bit */
    uint32_t ICI_IT_2:2;                 /*!< bit: 25..26  ICI/IT part 2 */
    uint32_t Q:1;                        /*!< bit:     27  Saturation condition flag */
    uint32_t V:1;                        /*!< bit:     28  Overflow condition code flag */
    uint32_t C:1;                        /*!< bit:     29  Carry condition code flag */
    uint32_t Z:1;                        /*!< bit:     30  Zero condition code flag */
    uint32_t N:1;                        /*!< bit:     31  Negative condition code flag */
  } b;                                   /*!< Structure used for bit  access */
  uint32_t w;                            /*!< Type      used for word access */
} xPSR_Type;
```

### 391 行

```c
typedef union
{
  struct
  {
    uint32_t nPRIV:1;                    /*!< bit:      0  Execution privilege in Thread mode */
    uint32_t SPSEL:1;                    /*!< bit:      1  Stack to be used */
    uint32_t FPCA:1;                     /*!< bit:      2  FP extension active flag */
    uint32_t _reserved0:29;              /*!< bit:  3..31  Reserved */
  } b;                                   /*!< Structure used for bit  access */
  uint32_t w;                            /*!< Type      used for word access */
} CONTROL_Type;
```

### 426 行

```c
typedef struct
{
  __IOM uint32_t ISER[8U];               /*!< Offset: 0x000 (R/W)  Interrupt Set Enable Register */
        uint32_t RESERVED0[24U];
  __IOM uint32_t ICER[8U];               /*!< Offset: 0x080 (R/W)  Interrupt Clear Enable Register */
        uint32_t RESERVED1[24U];
  __IOM uint32_t ISPR[8U];               /*!< Offset: 0x100 (R/W)  Interrupt Set Pending Register */
        uint32_t RESERVED2[24U];
  __IOM uint32_t ICPR[8U];               /*!< Offset: 0x180 (R/W)  Interrupt Clear Pending Register */
        uint32_t RESERVED3[24U];
  __IOM uint32_t IABR[8U];               /*!< Offset: 0x200 (R/W)  Interrupt Active bit Register */
        uint32_t RESERVED4[56U];
  __IOM uint8_t  IP[240U];               /*!< Offset: 0x300 (R/W)  Interrupt Priority Register (8Bit wide) */
        uint32_t RESERVED5[644U];
  __OM  uint32_t STIR;                   /*!< Offset: 0xE00 ( /W)  Software Trigger Interrupt Register */
}  NVIC_Type;
```

### 460 行

```c
typedef struct
{
  __IM  uint32_t CPUID;                  /*!< Offset: 0x000 (R/ )  CPUID Base Register */
  __IOM uint32_t ICSR;                   /*!< Offset: 0x004 (R/W)  Interrupt Control and State Register */
  __IOM uint32_t VTOR;                   /*!< Offset: 0x008 (R/W)  Vector Table Offset Register */
  __IOM uint32_t AIRCR;                  /*!< Offset: 0x00C (R/W)  Application Interrupt and Reset Control Register */
  __IOM uint32_t SCR;                    /*!< Offset: 0x010 (R/W)  System Control Register */
  __IOM uint32_t CCR;                    /*!< Offset: 0x014 (R/W)  Configuration Control Register */
  __IOM uint8_t  SHPR[12U];              /*!< Offset: 0x018 (R/W)  System Handlers Priority Registers (4-7, 8-11, 12-15) */
  __IOM uint32_t SHCSR;                  /*!< Offset: 0x024 (R/W)  System Handler Control and State Register */
  __IOM uint32_t CFSR;                   /*!< Offset: 0x028 (R/W)  Configurable Fault Status Register */
  __IOM uint32_t HFSR;                   /*!< Offset: 0x02C (R/W)  HardFault Status Register */
  __IOM uint32_t DFSR;                   /*!< Offset: 0x030 (R/W)  Debug Fault Status Register */
  __IOM uint32_t MMFAR;                  /*!< Offset: 0x034 (R/W)  MemManage Fault Address Register */
  __IOM uint32_t BFAR;                   /*!< Offset: 0x038 (R/W)  BusFault Address Register */
  __IOM uint32_t AFSR;                   /*!< Offset: 0x03C (R/W)  Auxiliary Fault Status Register */
  __IM  uint32_t ID_PFR[2U];             /*!< Offset: 0x040 (R/ )  Processor Feature Register */
  __IM  uint32_t ID_DFR;                 /*!< Offset: 0x048 (R/ )  Debug Feature Register */
  __IM  uint32_t ID_AFR;                 /*!< Offset: 0x04C (R/ )  Auxiliary Feature Register */
  __IM  uint32_t ID_MFR[4U];             /*!< Offset: 0x050 (R/ )  Memory Model Feature Register */
  __IM  uint32_t ID_ISAR[5U];            /*!< Offset: 0x060 (R/ )  Instruction Set Attributes Register */
        uint32_t RESERVED0[1U];
  __IM  uint32_t CLIDR;                  /*!< Offset: 0x078 (R/ )  Cache Level ID register */
  __IM  uint32_t CTR;                    /*!< Offset: 0x07C (R/ )  Cache Type register */
  __IM  uint32_t CCSIDR;                 /*!< Offset: 0x080 (R/ )  Cache Size ID Register */
  __IOM uint32_t CSSELR;                 /*!< Offset: 0x084 (R/W)  Cache Size Selection Register */
  __IOM uint32_t CPACR;                  /*!< Offset: 0x088 (R/W)  Coprocessor Access Control Register */
        uint32_t RESERVED3[93U];
  __OM  uint32_t STIR;                   /*!< Offset: 0x200 ( /W)  Software Triggered Interrupt Register */
        uint32_t RESERVED4[15U];
  __IM  uint32_t MVFR0;                  /*!< Offset: 0x240 (R/ )  Media and VFP Feature Register 0 */
  __IM  uint32_t MVFR1;                  /*!< Offset: 0x244 (R/ )  Media and VFP Feature Register 1 */
  __IM  uint32_t MVFR2;                  /*!< Offset: 0x248 (R/ )  Media and VFP Feature Register 2 */
        uint32_t RESERVED5[1U];
  __OM  uint32_t ICIALLU;                /*!< Offset: 0x250 ( /W)  I-Cache Invalidate All to PoU */
        uint32_t RESERVED6[1U];
  __OM  uint32_t ICIMVAU;                /*!< Offset: 0x258 ( /W)  I-Cache Invalidate by MVA to PoU */
  __OM  uint32_t DCIMVAC;                /*!< Offset: 0x25C ( /W)  D-Cache Invalidate by MVA to PoC */
  __OM  uint32_t DCISW;                  /*!< Offset: 0x260 ( /W)  D-Cache Invalidate by Set-way */
  __OM  uint32_t DCCMVAU;                /*!< Offset: 0x264 ( /W)  D-Cache Clean by MVA to PoU */
  __OM  uint32_t DCCMVAC;                /*!< Offset: 0x268 ( /W)  D-Cache Clean by MVA to PoC */
  __OM  uint32_t DCCSW;                  /*!< Offset: 0x26C ( /W)  D-Cache Clean by Set-way */
  __OM  uint32_t DCCIMVAC;               /*!< Offset: 0x270 ( /W)  D-Cache Clean and Invalidate by MVA to PoC */
  __OM  uint32_t DCCISW;                 /*!< Offset: 0x274 ( /W)  D-Cache Clean and Invalidate by Set-way */
        uint32_t RESERVED7[6U];
  __IOM uint32_t ITCMCR;                 /*!< Offset: 0x290 (R/W)  Instruction Tightly-Coupled Memory Control Register */
  __IOM uint32_t DTCMCR;                 /*!< Offset: 0x294 (R/W)  Data Tightly-Coupled Memory Control Registers */
  __IOM uint32_t AHBPCR;                 /*!< Offset: 0x298 (R/W)  AHBP Control Register */
  __IOM uint32_t CACR;                   /*!< Offset: 0x29C (R/W)  L1 Cache Control Register */
  __IOM uint32_t AHBSCR;                 /*!< Offset: 0x2A0 (R/W)  AHB Slave Control Register */
        uint32_t RESERVED8[1U];
  __IOM uint32_t ABFSR;                  /*!< Offset: 0x2A8 (R/W)  Auxiliary Bus Fault Status Register */
} SCB_Type;
```

### 926 行

```c
typedef struct
{
        uint32_t RESERVED0[1U];
  __IM  uint32_t ICTR;                   /*!< Offset: 0x004 (R/ )  Interrupt Controller Type Register */
  __IOM uint32_t ACTLR;                  /*!< Offset: 0x008 (R/W)  Auxiliary Control Register */
} SCnSCB_Type;
```

### 984 行

```c
typedef struct
{
  __IOM uint32_t CTRL;                   /*!< Offset: 0x000 (R/W)  SysTick Control and Status Register */
  __IOM uint32_t LOAD;                   /*!< Offset: 0x004 (R/W)  SysTick Reload Value Register */
  __IOM uint32_t VAL;                    /*!< Offset: 0x008 (R/W)  SysTick Current Value Register */
  __IM  uint32_t CALIB;                  /*!< Offset: 0x00C (R/ )  SysTick Calibration Register */
} SysTick_Type;
```

### 1036 行

```c
typedef struct
{
  __OM  union
  {
    __OM  uint8_t    u8;                 /*!< Offset: 0x000 ( /W)  ITM Stimulus Port 8-bit */
    __OM  uint16_t   u16;                /*!< Offset: 0x000 ( /W)  ITM Stimulus Port 16-bit */
    __OM  uint32_t   u32;                /*!< Offset: 0x000 ( /W)  ITM Stimulus Port 32-bit */
  }  PORT [32U];                         /*!< Offset: 0x000 ( /W)  ITM Stimulus Port Registers */
        uint32_t RESERVED0[864U];
  __IOM uint32_t TER;                    /*!< Offset: 0xE00 (R/W)  ITM Trace Enable Register */
        uint32_t RESERVED1[15U];
  __IOM uint32_t TPR;                    /*!< Offset: 0xE40 (R/W)  ITM Trace Privilege Register */
        uint32_t RESERVED2[15U];
  __IOM uint32_t TCR;                    /*!< Offset: 0xE80 (R/W)  ITM Trace Control Register */
        uint32_t RESERVED3[32U];
        uint32_t RESERVED4[43U];
  __OM  uint32_t LAR;                    /*!< Offset: 0xFB0 ( /W)  ITM Lock Access Register */
  __IM  uint32_t LSR;                    /*!< Offset: 0xFB4 (R/ )  ITM Lock Status Register */
        uint32_t RESERVED5[6U];
  __IM  uint32_t PID4;                   /*!< Offset: 0xFD0 (R/ )  ITM Peripheral Identification Register #4 */
  __IM  uint32_t PID5;                   /*!< Offset: 0xFD4 (R/ )  ITM Peripheral Identification Register #5 */
  __IM  uint32_t PID6;                   /*!< Offset: 0xFD8 (R/ )  ITM Peripheral Identification Register #6 */
  __IM  uint32_t PID7;                   /*!< Offset: 0xFDC (R/ )  ITM Peripheral Identification Register #7 */
  __IM  uint32_t PID0;                   /*!< Offset: 0xFE0 (R/ )  ITM Peripheral Identification Register #0 */
  __IM  uint32_t PID1;                   /*!< Offset: 0xFE4 (R/ )  ITM Peripheral Identification Register #1 */
  __IM  uint32_t PID2;                   /*!< Offset: 0xFE8 (R/ )  ITM Peripheral Identification Register #2 */
  __IM  uint32_t PID3;                   /*!< Offset: 0xFEC (R/ )  ITM Peripheral Identification Register #3 */
  __IM  uint32_t CID0;                   /*!< Offset: 0xFF0 (R/ )  ITM Component  Identification Register #0 */
  __IM  uint32_t CID1;                   /*!< Offset: 0xFF4 (R/ )  ITM Component  Identification Register #1 */
  __IM  uint32_t CID2;                   /*!< Offset: 0xFF8 (R/ )  ITM Component  Identification Register #2 */
  __IM  uint32_t CID3;                   /*!< Offset: 0xFFC (R/ )  ITM Component  Identification Register #3 */
} ITM_Type;
```

### 1124 行

```c
typedef struct
{
  __IOM uint32_t CTRL;                   /*!< Offset: 0x000 (R/W)  Control Register */
  __IOM uint32_t CYCCNT;                 /*!< Offset: 0x004 (R/W)  Cycle Count Register */
  __IOM uint32_t CPICNT;                 /*!< Offset: 0x008 (R/W)  CPI Count Register */
  __IOM uint32_t EXCCNT;                 /*!< Offset: 0x00C (R/W)  Exception Overhead Count Register */
  __IOM uint32_t SLEEPCNT;               /*!< Offset: 0x010 (R/W)  Sleep Count Register */
  __IOM uint32_t LSUCNT;                 /*!< Offset: 0x014 (R/W)  LSU Count Register */
  __IOM uint32_t FOLDCNT;                /*!< Offset: 0x018 (R/W)  Folded-instruction Count Register */
  __IM  uint32_t PCSR;                   /*!< Offset: 0x01C (R/ )  Program Counter Sample Register */
  __IOM uint32_t COMP0;                  /*!< Offset: 0x020 (R/W)  Comparator Register 0 */
  __IOM uint32_t MASK0;                  /*!< Offset: 0x024 (R/W)  Mask Register 0 */
  __IOM uint32_t FUNCTION0;              /*!< Offset: 0x028 (R/W)  Function Register 0 */
        uint32_t RESERVED0[1U];
  __IOM uint32_t COMP1;                  /*!< Offset: 0x030 (R/W)  Comparator Register 1 */
  __IOM uint32_t MASK1;                  /*!< Offset: 0x034 (R/W)  Mask Register 1 */
  __IOM uint32_t FUNCTION1;              /*!< Offset: 0x038 (R/W)  Function Register 1 */
        uint32_t RESERVED1[1U];
  __IOM uint32_t COMP2;                  /*!< Offset: 0x040 (R/W)  Comparator Register 2 */
  __IOM uint32_t MASK2;                  /*!< Offset: 0x044 (R/W)  Mask Register 2 */
  __IOM uint32_t FUNCTION2;              /*!< Offset: 0x048 (R/W)  Function Register 2 */
        uint32_t RESERVED2[1U];
  __IOM uint32_t COMP3;                  /*!< Offset: 0x050 (R/W)  Comparator Register 3 */
  __IOM uint32_t MASK3;                  /*!< Offset: 0x054 (R/W)  Mask Register 3 */
  __IOM uint32_t FUNCTION3;              /*!< Offset: 0x058 (R/W)  Function Register 3 */
        uint32_t RESERVED3[981U];
  __OM  uint32_t LAR;                    /*!< Offset: 0xFB0 (  W)  Lock Access Register */
  __IM  uint32_t LSR;                    /*!< Offset: 0xFB4 (R  )  Lock Status Register */
} DWT_Type;
```

### 1274 行

```c
typedef struct
{
  __IM  uint32_t SSPSR;                  /*!< Offset: 0x000 (R/ )  Supported Parallel Port Size Register */
  __IOM uint32_t CSPSR;                  /*!< Offset: 0x004 (R/W)  Current Parallel Port Size Register */
        uint32_t RESERVED0[2U];
  __IOM uint32_t ACPR;                   /*!< Offset: 0x010 (R/W)  Asynchronous Clock Prescaler Register */
        uint32_t RESERVED1[55U];
  __IOM uint32_t SPPR;                   /*!< Offset: 0x0F0 (R/W)  Selected Pin Protocol Register */
        uint32_t RESERVED2[131U];
  __IM  uint32_t FFSR;                   /*!< Offset: 0x300 (R/ )  Formatter and Flush Status Register */
  __IOM uint32_t FFCR;                   /*!< Offset: 0x304 (R/W)  Formatter and Flush Control Register */
  __IM  uint32_t FSCR;                   /*!< Offset: 0x308 (R/ )  Formatter Synchronization Counter Register */
        uint32_t RESERVED3[759U];
  __IM  uint32_t TRIGGER;                /*!< Offset: 0xEE8 (R/ )  TRIGGER Register */
  __IM  uint32_t FIFO0;                  /*!< Offset: 0xEEC (R/ )  Integration ETM Data */
  __IM  uint32_t ITATBCTR2;              /*!< Offset: 0xEF0 (R/ )  ITATBCTR2 */
        uint32_t RESERVED4[1U];
  __IM  uint32_t ITATBCTR0;              /*!< Offset: 0xEF8 (R/ )  ITATBCTR0 */
  __IM  uint32_t FIFO1;                  /*!< Offset: 0xEFC (R/ )  Integration ITM Data */
  __IOM uint32_t ITCTRL;                 /*!< Offset: 0xF00 (R/W)  Integration Mode Control */
        uint32_t RESERVED5[39U];
  __IOM uint32_t CLAIMSET;               /*!< Offset: 0xFA0 (R/W)  Claim tag set */
  __IOM uint32_t CLAIMCLR;               /*!< Offset: 0xFA4 (R/W)  Claim tag clear */
        uint32_t RESERVED7[8U];
  __IM  uint32_t DEVID;                  /*!< Offset: 0xFC8 (R/ )  TPIU_DEVID */
  __IM  uint32_t DEVTYPE;                /*!< Offset: 0xFCC (R/ )  TPIU_DEVTYPE */
} TPI_Type;
```

### 1436 行

```c
typedef struct
{
  __IM  uint32_t TYPE;                   /*!< Offset: 0x000 (R/ )  MPU Type Register */
  __IOM uint32_t CTRL;                   /*!< Offset: 0x004 (R/W)  MPU Control Register */
  __IOM uint32_t RNR;                    /*!< Offset: 0x008 (R/W)  MPU Region RNRber Register */
  __IOM uint32_t RBAR;                   /*!< Offset: 0x00C (R/W)  MPU Region Base Address Register */
  __IOM uint32_t RASR;                   /*!< Offset: 0x010 (R/W)  MPU Region Attribute and Size Register */
  __IOM uint32_t RBAR_A1;                /*!< Offset: 0x014 (R/W)  MPU Alias 1 Region Base Address Register */
  __IOM uint32_t RASR_A1;                /*!< Offset: 0x018 (R/W)  MPU Alias 1 Region Attribute and Size Register */
  __IOM uint32_t RBAR_A2;                /*!< Offset: 0x01C (R/W)  MPU Alias 2 Region Base Address Register */
  __IOM uint32_t RASR_A2;                /*!< Offset: 0x020 (R/W)  MPU Alias 2 Region Attribute and Size Register */
  __IOM uint32_t RBAR_A3;                /*!< Offset: 0x024 (R/W)  MPU Alias 3 Region Base Address Register */
  __IOM uint32_t RASR_A3;                /*!< Offset: 0x028 (R/W)  MPU Alias 3 Region Attribute and Size Register */
} MPU_Type;
```

### 1532 行

```c
typedef struct
{
        uint32_t RESERVED0[1U];
  __IOM uint32_t FPCCR;                  /*!< Offset: 0x004 (R/W)  Floating-Point Context Control Register */
  __IOM uint32_t FPCAR;                  /*!< Offset: 0x008 (R/W)  Floating-Point Context Address Register */
  __IOM uint32_t FPDSCR;                 /*!< Offset: 0x00C (R/W)  Floating-Point Default Status Control Register */
  __IM  uint32_t MVFR0;                  /*!< Offset: 0x010 (R/ )  Media and FP Feature Register 0 */
  __IM  uint32_t MVFR1;                  /*!< Offset: 0x014 (R/ )  Media and FP Feature Register 1 */
  __IM  uint32_t MVFR2;                  /*!< Offset: 0x018 (R/ )  Media and FP Feature Register 2 */
} FPU_Type;
```

### 1644 行

```c
typedef struct
{
  __IOM uint32_t DHCSR;                  /*!< Offset: 0x000 (R/W)  Debug Halting Control and Status Register */
  __OM  uint32_t DCRSR;                  /*!< Offset: 0x004 ( /W)  Debug Core Register Selector Register */
  __IOM uint32_t DCRDR;                  /*!< Offset: 0x008 (R/W)  Debug Core Register Data Register */
  __IOM uint32_t DEMCR;                  /*!< Offset: 0x00C (R/W)  Debug Exception and Monitor Control Register */
} CoreDebug_Type;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
