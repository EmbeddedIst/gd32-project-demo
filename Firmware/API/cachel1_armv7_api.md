# CACHEL1 ARMV7 API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[cachel1_armv7.h](../CMSIS/cachel1_armv7.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 12 个顶层函数声明/内联函数。

### `SCB_EnableICache`

```c
__STATIC_FORCEINLINE void SCB_EnableICache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:57](../CMSIS/cachel1_armv7.h#L57)。

### `SCB_DisableICache`

```c
__STATIC_FORCEINLINE void SCB_DisableICache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:78](../CMSIS/cachel1_armv7.h#L78)。

### `SCB_InvalidateICache`

```c
__STATIC_FORCEINLINE void SCB_InvalidateICache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:95](../CMSIS/cachel1_armv7.h#L95)。

### `SCB_InvalidateICache_by_Addr`

```c
__STATIC_FORCEINLINE void SCB_InvalidateICache_by_Addr(volatile void *addr, int32_t isize);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:115](../CMSIS/cachel1_armv7.h#L115)。

### `SCB_EnableDCache`

```c
__STATIC_FORCEINLINE void SCB_EnableDCache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:141](../CMSIS/cachel1_armv7.h#L141)。

### `SCB_DisableDCache`

```c
__STATIC_FORCEINLINE void SCB_DisableDCache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:181](../CMSIS/cachel1_armv7.h#L181)。

### `SCB_InvalidateDCache`

```c
__STATIC_FORCEINLINE void SCB_InvalidateDCache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:219](../CMSIS/cachel1_armv7.h#L219)。

### `SCB_CleanDCache`

```c
__STATIC_FORCEINLINE void SCB_CleanDCache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:254](../CMSIS/cachel1_armv7.h#L254)。

### `SCB_CleanInvalidateDCache`

```c
__STATIC_FORCEINLINE void SCB_CleanInvalidateDCache(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:289](../CMSIS/cachel1_armv7.h#L289)。

### `SCB_InvalidateDCache_by_Addr`

```c
__STATIC_FORCEINLINE void SCB_InvalidateDCache_by_Addr(volatile void *addr, int32_t dsize);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:328](../CMSIS/cachel1_armv7.h#L328)。

### `SCB_CleanDCache_by_Addr`

```c
__STATIC_FORCEINLINE void SCB_CleanDCache_by_Addr(volatile void *addr, int32_t dsize);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:358](../CMSIS/cachel1_armv7.h#L358)。

### `SCB_CleanInvalidateDCache_by_Addr`

```c
__STATIC_FORCEINLINE void SCB_CleanInvalidateDCache_by_Addr(volatile void *addr, int32_t dsize);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cachel1_armv7.h:388](../CMSIS/cachel1_armv7.h#L388)。

## 宏、寄存器与常量

共 4 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CCSIDR_WAYS(x)` | `(((x) & SCB_CCSIDR_ASSOCIATIVITY_Msk) >> SCB_CCSIDR_ASSOCIATIVITY_Pos)` | — | \[42\](../CMSIS/cachel1_armv7.h#L42) |
| `CCSIDR_SETS(x)` | `(((x) & SCB_CCSIDR_NUMSETS_Msk ) >> SCB_CCSIDR_NUMSETS_Pos )` | — | \[43\](../CMSIS/cachel1_armv7.h#L43) |
| `__SCB_DCACHE_LINE_SIZE` | `32U` | Cortex-M7 cache line size is fixed to 32 bytes (8 words). See also register SCB_CCSIDR | \[46\](../CMSIS/cachel1_armv7.h#L46) |
| `__SCB_ICACHE_LINE_SIZE` | `32U` | Cortex-M7 cache line size is fixed to 32 bytes (8 words). See also register SCB_CCSIDR | \[50\](../CMSIS/cachel1_armv7.h#L50) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
