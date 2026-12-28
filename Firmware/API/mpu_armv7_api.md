# MPU ARMV7 API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[mpu_armv7.h](../CMSIS/mpu_armv7.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 7 个顶层函数声明/内联函数。

### `ARM_MPU_Enable`

```c
__STATIC_INLINE void ARM_MPU_Enable(uint32_t MPU_Control);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:191](../CMSIS/mpu_armv7.h#L191)。

### `ARM_MPU_Disable`

```c
__STATIC_INLINE void ARM_MPU_Disable(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:204](../CMSIS/mpu_armv7.h#L204)。

### `ARM_MPU_ClrRegion`

```c
__STATIC_INLINE void ARM_MPU_ClrRegion(uint32_t rnr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:218](../CMSIS/mpu_armv7.h#L218)。

### `ARM_MPU_SetRegion`

```c
__STATIC_INLINE void ARM_MPU_SetRegion(uint32_t rbar, uint32_t rasr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:228](../CMSIS/mpu_armv7.h#L228)。

### `ARM_MPU_SetRegionEx`

```c
__STATIC_INLINE void ARM_MPU_SetRegionEx(uint32_t rnr, uint32_t rbar, uint32_t rasr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:239](../CMSIS/mpu_armv7.h#L239)。

### `ARM_MPU_OrderedMemcpy`

```c
__STATIC_INLINE void ARM_MPU_OrderedMemcpy(volatile uint32_t* dst, const uint32_t* __RESTRICT src, uint32_t len);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:251](../CMSIS/mpu_armv7.h#L251)。

### `ARM_MPU_Load`

```c
__STATIC_INLINE void ARM_MPU_Load(ARM_MPU_Region_t const* table, uint32_t cnt);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[mpu_armv7.h:264](../CMSIS/mpu_armv7.h#L264)。

## 宏、寄存器与常量

共 45 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `ARM_MPU_REGION_SIZE_32B` | `((uint8_t)0x04U)` | — | \[34\](../CMSIS/mpu_armv7.h#L34) |
| `ARM_MPU_REGION_SIZE_64B` | `((uint8_t)0x05U)` | — | \[35\](../CMSIS/mpu_armv7.h#L35) |
| `ARM_MPU_REGION_SIZE_128B` | `((uint8_t)0x06U)` | — | \[36\](../CMSIS/mpu_armv7.h#L36) |
| `ARM_MPU_REGION_SIZE_256B` | `((uint8_t)0x07U)` | — | \[37\](../CMSIS/mpu_armv7.h#L37) |
| `ARM_MPU_REGION_SIZE_512B` | `((uint8_t)0x08U)` | — | \[38\](../CMSIS/mpu_armv7.h#L38) |
| `ARM_MPU_REGION_SIZE_1KB` | `((uint8_t)0x09U)` | — | \[39\](../CMSIS/mpu_armv7.h#L39) |
| `ARM_MPU_REGION_SIZE_2KB` | `((uint8_t)0x0AU)` | — | \[40\](../CMSIS/mpu_armv7.h#L40) |
| `ARM_MPU_REGION_SIZE_4KB` | `((uint8_t)0x0BU)` | — | \[41\](../CMSIS/mpu_armv7.h#L41) |
| `ARM_MPU_REGION_SIZE_8KB` | `((uint8_t)0x0CU)` | — | \[42\](../CMSIS/mpu_armv7.h#L42) |
| `ARM_MPU_REGION_SIZE_16KB` | `((uint8_t)0x0DU)` | — | \[43\](../CMSIS/mpu_armv7.h#L43) |
| `ARM_MPU_REGION_SIZE_32KB` | `((uint8_t)0x0EU)` | — | \[44\](../CMSIS/mpu_armv7.h#L44) |
| `ARM_MPU_REGION_SIZE_64KB` | `((uint8_t)0x0FU)` | — | \[45\](../CMSIS/mpu_armv7.h#L45) |
| `ARM_MPU_REGION_SIZE_128KB` | `((uint8_t)0x10U)` | — | \[46\](../CMSIS/mpu_armv7.h#L46) |
| `ARM_MPU_REGION_SIZE_256KB` | `((uint8_t)0x11U)` | — | \[47\](../CMSIS/mpu_armv7.h#L47) |
| `ARM_MPU_REGION_SIZE_512KB` | `((uint8_t)0x12U)` | — | \[48\](../CMSIS/mpu_armv7.h#L48) |
| `ARM_MPU_REGION_SIZE_1MB` | `((uint8_t)0x13U)` | — | \[49\](../CMSIS/mpu_armv7.h#L49) |
| `ARM_MPU_REGION_SIZE_2MB` | `((uint8_t)0x14U)` | — | \[50\](../CMSIS/mpu_armv7.h#L50) |
| `ARM_MPU_REGION_SIZE_4MB` | `((uint8_t)0x15U)` | — | \[51\](../CMSIS/mpu_armv7.h#L51) |
| `ARM_MPU_REGION_SIZE_8MB` | `((uint8_t)0x16U)` | — | \[52\](../CMSIS/mpu_armv7.h#L52) |
| `ARM_MPU_REGION_SIZE_16MB` | `((uint8_t)0x17U)` | — | \[53\](../CMSIS/mpu_armv7.h#L53) |
| `ARM_MPU_REGION_SIZE_32MB` | `((uint8_t)0x18U)` | — | \[54\](../CMSIS/mpu_armv7.h#L54) |
| `ARM_MPU_REGION_SIZE_64MB` | `((uint8_t)0x19U)` | — | \[55\](../CMSIS/mpu_armv7.h#L55) |
| `ARM_MPU_REGION_SIZE_128MB` | `((uint8_t)0x1AU)` | — | \[56\](../CMSIS/mpu_armv7.h#L56) |
| `ARM_MPU_REGION_SIZE_256MB` | `((uint8_t)0x1BU)` | — | \[57\](../CMSIS/mpu_armv7.h#L57) |
| `ARM_MPU_REGION_SIZE_512MB` | `((uint8_t)0x1CU)` | — | \[58\](../CMSIS/mpu_armv7.h#L58) |
| `ARM_MPU_REGION_SIZE_1GB` | `((uint8_t)0x1DU)` | — | \[59\](../CMSIS/mpu_armv7.h#L59) |
| `ARM_MPU_REGION_SIZE_2GB` | `((uint8_t)0x1EU)` | — | \[60\](../CMSIS/mpu_armv7.h#L60) |
| `ARM_MPU_REGION_SIZE_4GB` | `((uint8_t)0x1FU)` | — | \[61\](../CMSIS/mpu_armv7.h#L61) |
| `ARM_MPU_AP_NONE` | `0U` | — | \[63\](../CMSIS/mpu_armv7.h#L63) |
| `ARM_MPU_AP_PRIV` | `1U` | — | \[64\](../CMSIS/mpu_armv7.h#L64) |
| `ARM_MPU_AP_URO` | `2U` | — | \[65\](../CMSIS/mpu_armv7.h#L65) |
| `ARM_MPU_AP_FULL` | `3U` | — | \[66\](../CMSIS/mpu_armv7.h#L66) |
| `ARM_MPU_AP_PRO` | `5U` | — | \[67\](../CMSIS/mpu_armv7.h#L67) |
| `ARM_MPU_AP_RO` | `6U` | — | \[68\](../CMSIS/mpu_armv7.h#L68) |
| `ARM_MPU_RBAR(Region, BaseAddress)` | `(((BaseAddress) & MPU_RBAR_ADDR_Msk) \| ((Region) & MPU_RBAR_REGION_Msk) \| (MPU_RBAR_VALID_Msk))` | — | \[75\](../CMSIS/mpu_armv7.h#L75) |
| `ARM_MPU_ACCESS_(TypeExtField, IsShareable, IsCacheable, IsBufferable)` | `((((TypeExtField) << MPU_RASR_TEX_Pos) & MPU_RASR_TEX_Msk) \| (((IsShareable) << MPU_RASR_S_Pos) & MPU_RASR_S_Msk) \| (((IsCacheable) << MPU_RASR_C_Pos) & MPU_RASR_C_Msk) \| (((...` | — | \[88\](../CMSIS/mpu_armv7.h#L88) |
| `ARM_MPU_RASR_EX(DisableExec, AccessPermission, AccessAttributes, SubRegionDisable, Size)` | `((((DisableExec) << MPU_RASR_XN_Pos) & MPU_RASR_XN_Msk) \| (((AccessPermission) << MPU_RASR_AP_Pos) & MPU_RASR_AP_Msk) \| (((AccessAttributes) & (MPU_RASR_TEX_Msk \| MPU_RASR_S_...` | — | \[103\](../CMSIS/mpu_armv7.h#L103) |
| `ARM_MPU_RASR(DisableExec, AccessPermission, TypeExtField, IsShareable, IsCacheable, IsBufferable, SubRegionDisable, Size)` | `ARM_MPU_RASR_EX(DisableExec, AccessPermission, ARM_MPU_ACCESS_(TypeExtField, IsShareable, IsCacheable, IsBufferable), SubRegionDisable, Size)` | — | \[123\](../CMSIS/mpu_armv7.h#L123) |
| `ARM_MPU_ACCESS_ORDERED` | `ARM_MPU_ACCESS_(0U, 1U, 0U, 0U)` | — | \[133\](../CMSIS/mpu_armv7.h#L133) |
| `ARM_MPU_ACCESS_DEVICE(IsShareable)` | `((IsShareable) ? ARM_MPU_ACCESS_(0U, 1U, 0U, 1U) : ARM_MPU_ACCESS_(2U, 0U, 0U, 0U))` | — | \[144\](../CMSIS/mpu_armv7.h#L144) |
| `ARM_MPU_ACCESS_NORMAL(OuterCp, InnerCp, IsShareable)` | `ARM_MPU_ACCESS_((4U \| (OuterCp)), IsShareable, ((InnerCp) >> 1U), ((InnerCp) & 1U))` | — | \[157\](../CMSIS/mpu_armv7.h#L157) |
| `ARM_MPU_CACHEP_NOCACHE` | `0U` | — | \[162\](../CMSIS/mpu_armv7.h#L162) |
| `ARM_MPU_CACHEP_WB_WRA` | `1U` | — | \[167\](../CMSIS/mpu_armv7.h#L167) |
| `ARM_MPU_CACHEP_WT_NWA` | `2U` | — | \[172\](../CMSIS/mpu_armv7.h#L172) |
| `ARM_MPU_CACHEP_WB_NWA` | `3U` | — | \[177\](../CMSIS/mpu_armv7.h#L177) |

## 类型定义

共 1 个 typedef 声明。

### 183 行

```c
typedef struct {
  uint32_t RBAR; //!< The region base address register value (RBAR)
  uint32_t RASR; //!< The region attribute and size register value (RASR) \ref MPU_RASR
} ARM_MPU_Region_t;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
