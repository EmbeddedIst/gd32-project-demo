# GD32H73X 75X MISC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_misc.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h)。
- 实现文件：[gd32h73x_75x_misc.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c)。

## 函数 API

提取到 11 个顶层函数声明/内联函数。

### `nvic_priority_group_set`

```c
void nvic_priority_group_set(uint32_t nvic_prigroup);
```

**说明：** set the priority group (API_ID(0x0001U))
**参数：**
- `nvic_prigroup` \\[in\\]: the NVIC priority group
  - 取值/补充：NVIC_PRIGROUP_PRE0_SUB4: 0 bits for pre-emption priority, 4 bits for subpriority
  - 取值/补充：NVIC_PRIGROUP_PRE1_SUB3: 1 bits for pre-emption priority, 3 bits for subpriority
  - 取值/补充：NVIC_PRIGROUP_PRE2_SUB2: 2 bits for pre-emption priority, 2 bits for subpriority
  - 取值/补充：NVIC_PRIGROUP_PRE3_SUB1: 3 bits for pre-emption priority, 1 bits for subpriority
  - 取值/补充：NVIC_PRIGROUP_PRE4_SUB0: 4 bits for pre-emption priority, 0 bits for subpriority
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:181](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L181)；[gd32h73x_75x_misc.c:48](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L48)。

### `nvic_irq_enable`

```c
void nvic_irq_enable(IRQn_Type nvic_irq, uint8_t nvic_irq_pre_priority, uint8_t nvic_irq_sub_priority);
```

**说明：** enable NVIC interrupt request (API_ID(0x0002U))
**参数：**
- `nvic_irq` \\[in\\]: the NVIC interrupt request, detailed in IRQn_Type
- `nvic_irq_pre_priority` \\[in\\]: the pre-emption priority needed to set
- `nvic_irq_sub_priority` \\[in\\]: the subpriority needed to set
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:184](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L184)；[gd32h73x_75x_misc.c:62](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L62)。

### `nvic_irq_disable`

```c
void nvic_irq_disable(IRQn_Type nvic_irq);
```

**说明：** disable NVIC interrupt request (API_ID(0x0003U))
**参数：**
- `nvic_irq` \\[in\\]: the NVIC interrupt request, detailed in IRQn_Type
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:186](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L186)；[gd32h73x_75x_misc.c:108](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L108)。

### `nvic_system_reset`

```c
void nvic_system_reset(void);
```

**说明：** initiates a system reset request to reset the MCU (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:188](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L188)；[gd32h73x_75x_misc.c:120](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L120)。

### `nvic_vector_table_set`

```c
void nvic_vector_table_set(uint32_t nvic_vect_tab, uint32_t offset);
```

**说明：** set the NVIC vector table base address (API_ID(0x0005U))
**参数：**
- `nvic_vect_tab` \\[in\\]: the RAM or FLASH base address
  - 取值/补充：NVIC_VECTTAB_RAM: RAM base address
  - 取值/补充：NVIC_VECTTAB_FLASH: Flash base address
- `offset` \\[in\\]: vector table offset
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:191](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L191)；[gd32h73x_75x_misc.c:134](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L134)。

### `system_lowpower_set`

```c
void system_lowpower_set(uint8_t lowpower_mode);
```

**说明：** set the state of the low power mode (API_ID(0x0006U))
**参数：**
- `lowpower_mode` \\[in\\]: the low power mode state
  - 取值/补充：SCB_LPM_SLEEP_EXIT_ISR: if chose this para, the system always enter low power mode by exiting from ISR
  - 取值/补充：SCB_LPM_DEEPSLEEP: if chose this para, the system will enter the DEEPSLEEP mode
  - 取值/补充：SCB_LPM_WAKE_BY_ALL_INT: if chose this para, the low power mode can be woke up by all the enable and disable interrupts
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:194](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L194)；[gd32h73x_75x_misc.c:151](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L151)。

### `system_lowpower_reset`

```c
void system_lowpower_reset(uint8_t lowpower_mode);
```

**说明：** reset the state of the low power mode (API_ID(0x0007U))
**参数：**
- `lowpower_mode` \\[in\\]: the low power mode state
  - 取值/补充：SCB_LPM_SLEEP_EXIT_ISR: if chose this para, the system will exit low power mode by exiting from ISR
  - 取值/补充：SCB_LPM_DEEPSLEEP: if chose this para, the system will enter the SLEEP mode
  - 取值/补充：SCB_LPM_WAKE_BY_ALL_INT: if chose this para, the low power mode only can be woke up by the enable interrupts
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:196](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L196)；[gd32h73x_75x_misc.c:167](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L167)。

### `systick_clksource_set`

```c
void systick_clksource_set(uint32_t systick_clksource);
```

**说明：** set the systick clock source (API_ID(0x0008U))
**参数：**
- `systick_clksource` \\[in\\]: the systick clock source needed to choose
  - 取值/补充：SYSTICK_CLKSOURCE_CKSYS: systick clock source is from CK_SYS
  - 取值/补充：SYSTICK_CLKSOURCE_CKSYS_DIV8: systick clock source is from CK_SYS/8
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:199](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L199)；[gd32h73x_75x_misc.c:180](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L180)。

### `mpu_region_struct_para_init`

```c
void mpu_region_struct_para_init(mpu_region_init_struct *mpu_init_struct);
```

**说明：** initialize mpu_region_init_struct with the default values (API_ID(0x0009U))
**参数：**
- `mpu_init_struct` \\[in\\]: pointer to a mpu_region_init_struct structure
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:203](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L203)；[gd32h73x_75x_misc.c:199](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L199)。

### `mpu_region_config`

```c
void mpu_region_config(mpu_region_init_struct *mpu_init_struct);
```

**说明：** configure the MPU region (API_ID(0x000AU)) It is highly recommended to use MPU to prevent Speculative
  Prefetching of external memory, which may cause CPU read locks and even system errors.
**参数：**
- `mpu_init_struct` \\[in\\]: MPU initialization structure region_number: region number MPU_REGION_NUMBERn (n=0,..,15)
  region_base_address: region base address region_size: MPU_REGION_SIZE_32B, MPU_REGION_SIZE_64B, MPU_REGION_SIZE_128B,
  MPU_REGION_SIZE_256B, MPU_REGION_SIZE_512B, MPU_REGION_SIZE_1KB, MPU_REGION_SIZE_2KB, MPU_REGION_SIZE_4KB,
  MPU_REGION_SIZE_8KB, MPU_REGION_SIZE_16KB, MPU_REGION_SIZE_32KB, MPU_REGION_SIZE_64KB, MPU_REGION_SIZE_128KB,
  MPU_REGION_SIZE_256KB, MPU_REGION_SIZE_512KB, MPU_REGION_SIZE_1MB, MPU_REGION_SIZE_2MB, MPU_REGION_SIZE_4MB,
  MPU_REGION_SIZE_8MB, MPU_REGION_SIZE_16MB, MPU_REGION_SIZE_32MB, MPU_REGION_SIZE_64MB, MPU_REGION_SIZE_128MB,
  MPU_REGION_SIZE_256MB, MPU_REGION_SIZE_512MB, MPU_REGION_SIZE_1GB, MPU_REGION_SIZE_2GB, MPU_REGION_SIZE_4GB
  subregion_disable: MPU_SUBREGION_ENABLE, MPU_SUBREGION_DISABLE or 0x00~0xFF tex_type: MPU_TEX_TYPE0, MPU_TEX_TYPE1,
  MPU_TEX_TYPE2 or 0x00~0x07 access_permission: MPU_AP_NO_ACCESS, MPU_AP_PRIV_RW, MPU_AP_PRIV_RW_UNPRIV_RO,
  MPU_AP_FULL_ACCESS, MPU_AP_PRIV_RO, MPU_AP_PRIV_UNPRIV_RO access_shareable: MPU_ACCESS_SHAREABLE,
  MPU_ACCESS_NON_SHAREABLE access_cacheable: MPU_ACCESS_CACHEABLE, MPU_ACCESS_NON_CACHEABLE access_bufferable:
  MPU_ACCESS_BUFFERABLE, MPU_ACCESS_NON_BUFFERABLE instruction_exec: MPU_INSTRUCTION_EXEC_PERMIT,
  MPU_INSTRUCTION_EXEC_NOT_PERMIT
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:205](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L205)；[gd32h73x_75x_misc.c:246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L246)。

### `mpu_region_enable`

```c
void mpu_region_enable(void);
```

**说明：** enable the MPU region (API_ID(0x000BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_misc.h:207](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L207)；[gd32h73x_75x_misc.c:274](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_misc.c#L274)。

## 宏、寄存器与常量

共 86 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `NVIC_VECTTAB_RAM` | `((uint32_t)0x24000000U)` | RAM base address | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L60) |
| `NVIC_VECTTAB_FLASH` | `((uint32_t)0x08000000U)` | Flash base address | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L61) |
| `NVIC_VECTTAB_OFFSET_MASK` | `((uint32_t)0x1FFFFC00U)` | — | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L64) |
| `NVIC_AIRCR_VECTKEY_MASK` | `((uint32_t)0x05FA0000U)` | — | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L67) |
| `NVIC_PRIGROUP_PRE0_SUB4` | `((uint32_t)0x00000700U)` | 0 bits for pre-emption priority, 4 bits for subpriority | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L70) |
| `NVIC_PRIGROUP_PRE1_SUB3` | `((uint32_t)0x00000600U)` | 1 bits for pre-emption priority, 3 bits for subpriority | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L71) |
| `NVIC_PRIGROUP_PRE2_SUB2` | `((uint32_t)0x00000500U)` | 2 bits for pre-emption priority, 2 bits for subpriority | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L72) |
| `NVIC_PRIGROUP_PRE3_SUB1` | `((uint32_t)0x00000400U)` | 3 bits for pre-emption priority, 1 bits for subpriority | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L73) |
| `NVIC_PRIGROUP_PRE4_SUB0` | `((uint32_t)0x00000300U)` | 4 bits for pre-emption priority, 0 bits for subpriority | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L74) |
| `SCB_SCR_SLEEPONEXIT` | `((uint8_t)0x02U)` | choose the system whether enter low power mode by exiting from ISR | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L77) |
| `SCB_SCR_SLEEPDEEP` | `((uint8_t)0x04U)` | choose the system enter the DEEPSLEEP mode or SLEEP mode | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L78) |
| `SCB_SCR_SEVONPEND` | `((uint8_t)0x10U)` | choose the interrupt source that can wake up the low power mode | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L79) |
| `SCB_LPM_SLEEP_EXIT_ISR` | `SCB_SCR_SLEEPONEXIT` | low power mode by exiting from ISR | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L81) |
| `SCB_LPM_DEEPSLEEP` | `SCB_SCR_SLEEPDEEP` | DEEPSLEEP mode or SLEEP mode | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L82) |
| `SCB_LPM_WAKE_BY_ALL_INT` | `SCB_SCR_SEVONPEND` | wakeup by all interrupt | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L83) |
| `SYSTICK_CLKSOURCE_CKSYS_DIV8` | `((uint32_t)0xFFFFFFFBU)` | systick clock source is from CK_SYS/8 | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L86) |
| `SYSTICK_CLKSOURCE_CKSYS` | `((uint32_t)0x00000004U)` | systick clock source is from CK_SYS | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L87) |
| `MPU_REGION_NUMBER0` | `((uint8_t)0x00U)` | MPU region number 0 | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L91) |
| `MPU_REGION_NUMBER1` | `((uint8_t)0x01U)` | MPU region number 1 | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L92) |
| `MPU_REGION_NUMBER2` | `((uint8_t)0x02U)` | MPU region number 2 | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L93) |
| `MPU_REGION_NUMBER3` | `((uint8_t)0x03U)` | MPU region number 3 | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L94) |
| `MPU_REGION_NUMBER4` | `((uint8_t)0x04U)` | MPU region number 4 | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L95) |
| `MPU_REGION_NUMBER5` | `((uint8_t)0x05U)` | MPU region number 5 | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L96) |
| `MPU_REGION_NUMBER6` | `((uint8_t)0x06U)` | MPU region number 6 | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L97) |
| `MPU_REGION_NUMBER7` | `((uint8_t)0x07U)` | MPU region number 7 | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L98) |
| `MPU_REGION_NUMBER8` | `((uint8_t)0x08U)` | MPU region number 8 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L99) |
| `MPU_REGION_NUMBER9` | `((uint8_t)0x09U)` | MPU region number 9 | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L100) |
| `MPU_REGION_NUMBER10` | `((uint8_t)0x0AU)` | MPU region number 10 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L101) |
| `MPU_REGION_NUMBER11` | `((uint8_t)0x0BU)` | MPU region number 11 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L102) |
| `MPU_REGION_NUMBER12` | `((uint8_t)0x0CU)` | MPU region number 12 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L103) |
| `MPU_REGION_NUMBER13` | `((uint8_t)0x0DU)` | MPU region number 13 | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L104) |
| `MPU_REGION_NUMBER14` | `((uint8_t)0x0EU)` | MPU region number 14 | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L105) |
| `MPU_REGION_NUMBER15` | `((uint8_t)0x0FU)` | MPU region number 15 | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L106) |
| `MPU_REGION_SIZE_32B` | `ARM_MPU_REGION_SIZE_32B` | MPU region size is 32 bytes, the smallest supported region size is 32 bytes | \[108\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L108) |
| `MPU_REGION_SIZE_64B` | `ARM_MPU_REGION_SIZE_64B` | MPU region size is 64 bytes | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L109) |
| `MPU_REGION_SIZE_128B` | `ARM_MPU_REGION_SIZE_128B` | MPU region size is 128 bytes | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L110) |
| `MPU_REGION_SIZE_256B` | `ARM_MPU_REGION_SIZE_256B` | MPU region size is 256 bytes | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L111) |
| `MPU_REGION_SIZE_512B` | `ARM_MPU_REGION_SIZE_512B` | MPU region size is 512 bytes | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L112) |
| `MPU_REGION_SIZE_1KB` | `ARM_MPU_REGION_SIZE_1KB` | MPU region size is 1K bytes | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L113) |
| `MPU_REGION_SIZE_2KB` | `ARM_MPU_REGION_SIZE_2KB` | MPU region size is 2K bytes | \[114\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L114) |
| `MPU_REGION_SIZE_4KB` | `ARM_MPU_REGION_SIZE_4KB` | MPU region size is 4K bytes | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L115) |
| `MPU_REGION_SIZE_8KB` | `ARM_MPU_REGION_SIZE_8KB` | MPU region size is 8K bytes | \[116\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L116) |
| `MPU_REGION_SIZE_16KB` | `ARM_MPU_REGION_SIZE_16KB` | MPU region size is 16K bytes | \[117\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L117) |
| `MPU_REGION_SIZE_32KB` | `ARM_MPU_REGION_SIZE_32KB` | MPU region size is 32K bytes | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L118) |
| `MPU_REGION_SIZE_64KB` | `ARM_MPU_REGION_SIZE_64KB` | MPU region size is 64K bytes | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L119) |
| `MPU_REGION_SIZE_128KB` | `ARM_MPU_REGION_SIZE_128KB` | MPU region size is 128K bytes | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L120) |
| `MPU_REGION_SIZE_256KB` | `ARM_MPU_REGION_SIZE_256KB` | MPU region size is 256K bytes | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L121) |
| `MPU_REGION_SIZE_512KB` | `ARM_MPU_REGION_SIZE_512KB` | MPU region size is 512K bytes | \[122\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L122) |
| `MPU_REGION_SIZE_1MB` | `ARM_MPU_REGION_SIZE_1MB` | MPU region size is 1M bytes | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L123) |
| `MPU_REGION_SIZE_2MB` | `ARM_MPU_REGION_SIZE_2MB` | MPU region size is 2M bytes | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L124) |
| `MPU_REGION_SIZE_4MB` | `ARM_MPU_REGION_SIZE_4MB` | MPU region size is 4M bytes | \[125\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L125) |
| `MPU_REGION_SIZE_8MB` | `ARM_MPU_REGION_SIZE_8MB` | MPU region size is 8M bytes | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L126) |
| `MPU_REGION_SIZE_16MB` | `ARM_MPU_REGION_SIZE_16MB` | MPU region size is 16M bytes | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L127) |
| `MPU_REGION_SIZE_32MB` | `ARM_MPU_REGION_SIZE_32MB` | MPU region size is 32M bytes | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L128) |
| `MPU_REGION_SIZE_64MB` | `ARM_MPU_REGION_SIZE_64MB` | MPU region size is 64M bytes | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L129) |
| `MPU_REGION_SIZE_128MB` | `ARM_MPU_REGION_SIZE_128MB` | MPU region size is 128M bytes | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L130) |
| `MPU_REGION_SIZE_256MB` | `ARM_MPU_REGION_SIZE_256MB` | MPU region size is 256M bytes | \[131\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L131) |
| `MPU_REGION_SIZE_512MB` | `ARM_MPU_REGION_SIZE_512MB` | MPU region size is 512M bytes | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L132) |
| `MPU_REGION_SIZE_1GB` | `ARM_MPU_REGION_SIZE_1GB` | MPU region size is 1G bytes | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L133) |
| `MPU_REGION_SIZE_2GB` | `ARM_MPU_REGION_SIZE_2GB` | MPU region size is 2G bytes | \[134\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L134) |
| `MPU_REGION_SIZE_4GB` | `ARM_MPU_REGION_SIZE_4GB` | MPU region size is 4G bytes | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L135) |
| `MPU_SUBREGION_ENABLE` | `((uint8_t)0x00U)` | Subregion enable | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L137) |
| `MPU_SUBREGION_DISABLE` | `((uint8_t)0x01U)` | Subregion disable | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L138) |
| `MPU_TEX_TYPE0` | `((uint8_t)0x00U)` | MPU TEX type 0 | \[140\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L140) |
| `MPU_TEX_TYPE1` | `((uint8_t)0x01U)` | MPU TEX type 1 | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L141) |
| `MPU_TEX_TYPE2` | `((uint8_t)0x02U)` | MPU TEX type 2 | \[142\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L142) |
| `MPU_AP_NO_ACCESS` | `ARM_MPU_AP_NONE` | MPU access permission no access | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L144) |
| `MPU_AP_PRIV_RW` | `ARM_MPU_AP_PRIV` | MPU access permission privileged access only | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L145) |
| `MPU_AP_PRIV_RW_UNPRIV_RO` | `ARM_MPU_AP_URO` | MPU access permission unprivileged access read-only | \[146\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L146) |
| `MPU_AP_FULL_ACCESS` | `ARM_MPU_AP_FULL` | MPU access permission full access | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L147) |
| `MPU_AP_PRIV_RO` | `ARM_MPU_AP_PRO` | MPU access permission privileged access read-only | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L148) |
| `MPU_AP_PRIV_UNPRIV_RO` | `ARM_MPU_AP_RO` | MPU access permission privileged and unprivileged read-only access | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L149) |
| `MPU_ACCESS_SHAREABLE` | `((uint8_t)0x01U)` | MPU access shareable | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L151) |
| `MPU_ACCESS_NON_SHAREABLE` | `((uint8_t)0x00U)` | MPU access non-shareable | \[152\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L152) |
| `MPU_ACCESS_CACHEABLE` | `((uint8_t)0x01U)` | MPU access cacheable | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L154) |
| `MPU_ACCESS_NON_CACHEABLE` | `((uint8_t)0x00U)` | MPU access non-cacheable | \[155\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L155) |
| `MPU_ACCESS_BUFFERABLE` | `((uint8_t)0x01U)` | MPU access bufferable | \[157\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L157) |
| `MPU_ACCESS_NON_BUFFERABLE` | `((uint8_t)0x00U)` | MPU access non-bufferable | \[158\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L158) |
| `MPU_INSTRUCTION_EXEC_PERMIT` | `((uint8_t)0x00U)` | execution of an instruction fetched from this region permitted | \[160\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L160) |
| `MPU_INSTRUCTION_EXEC_NOT_PERMIT` | `((uint8_t)0x01U)` | execution of an instruction fetched from this region not permitted | \[161\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L161) |
| `MPU_MODE_HFNMI_PRIVDEF_NONE` | `((uint32_t)0x00000000U)` | HFNMIENA and PRIVDEFENA are 0 | \[163\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L163) |
| `MPU_MODE_HARDFAULT_NMI` | `MPU_CTRL_HFNMIENA_Msk` | use the MPU for memory accesses by HardFault and NMI handlers only | \[164\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L164) |
| `MPU_MODE_PRIV_DEFAULT` | `MPU_CTRL_PRIVDEFENA_Msk` | enables the default memory map as a background region for privileged access only | \[165\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L165) |
| `MPU_MODE_HFNMI_PRIVDEF` | `((uint32_t)MPU_CTRL_HFNMIENA_Msk \| MPU_CTRL_PRIVDEFENA_Msk)` | HFNMIENA and PRIVDEFENA are 1 | \[166\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L166) |
| `NVIC_IRQ_PRIORITY_HIGH` | `((uint8_t)0x0FU)` | — | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L174) |
| `NOT_NVIC_IRQ_PRIORITY(priority)` | `((priority) > NVIC_IRQ_PRIORITY_HIGH)` | — | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_misc.h#L175) |

## 类型定义

共 1 个 typedef 声明。

### 43 行

```c
typedef struct {
    uint32_t region_base_address;    /*!< region base address */
    uint8_t region_number;           /*!< region number */
    uint8_t region_size;             /*!< region size */
    uint8_t subregion_disable;       /*!< subregion disable */
    uint8_t tex_type;                /*!< tex type */
    uint8_t access_permission;       /*!< access permissions(AP) field */
    uint8_t access_shareable;        /*!< shareable */
    uint8_t access_cacheable;        /*!< cacheable */
    uint8_t access_bufferable;       /*!< bufferable */
    uint8_t instruction_exec;        /*!< execute never */
} mpu_region_init_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
