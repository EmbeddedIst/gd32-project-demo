# CMSIS COMPILER API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[cmsis_compiler.h](../CMSIS/cmsis_compiler.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 0 个顶层函数声明/内联函数。

## 宏、寄存器与常量

共 51 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `__ASM` | `__asm` | — | [71](../CMSIS/cmsis_compiler.h#L71) |
| `__INLINE` | `inline` | — | [74](../CMSIS/cmsis_compiler.h#L74) |
| `__STATIC_INLINE` | `static inline` | — | [77](../CMSIS/cmsis_compiler.h#L77) |
| `__STATIC_FORCEINLINE` | `__STATIC_INLINE` | — | [80](../CMSIS/cmsis_compiler.h#L80) |
| `__NO_RETURN` | `__attribute__((noreturn))` | — | [83](../CMSIS/cmsis_compiler.h#L83) |
| `__USED` | `__attribute__((used))` | — | [86](../CMSIS/cmsis_compiler.h#L86) |
| `__WEAK` | `__attribute__((weak))` | — | [89](../CMSIS/cmsis_compiler.h#L89) |
| `__PACKED` | `__attribute__((packed))` | — | [92](../CMSIS/cmsis_compiler.h#L92) |
| `__PACKED_STRUCT` | `struct __attribute__((packed))` | — | [95](../CMSIS/cmsis_compiler.h#L95) |
| `__PACKED_UNION` | `union __attribute__((packed))` | — | [98](../CMSIS/cmsis_compiler.h#L98) |
| `__UNALIGNED_UINT32(x)` | `(((struct T_UINT32 *)(x))->v)` | — | [102](../CMSIS/cmsis_compiler.h#L102) |
| `__UNALIGNED_UINT16_WRITE(addr, val)` | `(void)((((struct T_UINT16_WRITE *)(void*)(addr))->v) = (val))` | — | [106](../CMSIS/cmsis_compiler.h#L106) |
| `__UNALIGNED_UINT16_READ(addr)` | `(((const struct T_UINT16_READ *)(const void *)(addr))->v)` | — | [110](../CMSIS/cmsis_compiler.h#L110) |
| `__UNALIGNED_UINT32_WRITE(addr, val)` | `(void)((((struct T_UINT32_WRITE *)(void *)(addr))->v) = (val))` | — | [114](../CMSIS/cmsis_compiler.h#L114) |
| `__UNALIGNED_UINT32_READ(addr)` | `(((const struct T_UINT32_READ *)(const void *)(addr))->v)` | — | [118](../CMSIS/cmsis_compiler.h#L118) |
| `__ALIGNED(x)` | `__attribute__((aligned(x)))` | — | [121](../CMSIS/cmsis_compiler.h#L121) |
| `__RESTRICT` | `__restrict` | — | [124](../CMSIS/cmsis_compiler.h#L124) |
| `__ASM` | `__asm` | — | [139](../CMSIS/cmsis_compiler.h#L139) |
| `__INLINE` | `inline` | — | [142](../CMSIS/cmsis_compiler.h#L142) |
| `__STATIC_INLINE` | `static inline` | — | [145](../CMSIS/cmsis_compiler.h#L145) |
| `__STATIC_FORCEINLINE` | `__STATIC_INLINE` | — | [148](../CMSIS/cmsis_compiler.h#L148) |
| `__NO_RETURN` | `__attribute__((noreturn))` | — | [151](../CMSIS/cmsis_compiler.h#L151) |
| `__USED` | `__attribute__((used))` | — | [154](../CMSIS/cmsis_compiler.h#L154) |
| `__WEAK` | `__attribute__((weak))` | — | [157](../CMSIS/cmsis_compiler.h#L157) |
| `__PACKED` | `__packed__` | — | [160](../CMSIS/cmsis_compiler.h#L160) |
| `__PACKED_STRUCT` | `struct __packed__` | — | [163](../CMSIS/cmsis_compiler.h#L163) |
| `__PACKED_UNION` | `union __packed__` | — | [166](../CMSIS/cmsis_compiler.h#L166) |
| `__UNALIGNED_UINT32(x)` | `(((struct T_UINT32 *)(x))->v)` | — | [170](../CMSIS/cmsis_compiler.h#L170) |
| `__UNALIGNED_UINT16_WRITE(addr, val)` | `(void)((((struct T_UINT16_WRITE *)(void *)(addr))->v) = (val))` | — | [174](../CMSIS/cmsis_compiler.h#L174) |
| `__UNALIGNED_UINT16_READ(addr)` | `(((const struct T_UINT16_READ *)(const void *)(addr))->v)` | — | [178](../CMSIS/cmsis_compiler.h#L178) |
| `__UNALIGNED_UINT32_WRITE(addr, val)` | `(void)((((struct T_UINT32_WRITE *)(void *)(addr))->v) = (val))` | — | [182](../CMSIS/cmsis_compiler.h#L182) |
| `__UNALIGNED_UINT32_READ(addr)` | `(((const struct T_UINT32_READ *)(const void *)(addr))->v)` | — | [186](../CMSIS/cmsis_compiler.h#L186) |
| `__ALIGNED(x)` | `__align(x)` | — | [189](../CMSIS/cmsis_compiler.h#L189) |
| `__RESTRICT` | `（无替换文本）` | — | [193](../CMSIS/cmsis_compiler.h#L193) |
| `__ASM` | `_asm` | — | [204](../CMSIS/cmsis_compiler.h#L204) |
| `__INLINE` | `inline` | — | [207](../CMSIS/cmsis_compiler.h#L207) |
| `__STATIC_INLINE` | `static inline` | — | [210](../CMSIS/cmsis_compiler.h#L210) |
| `__STATIC_FORCEINLINE` | `__STATIC_INLINE` | — | [213](../CMSIS/cmsis_compiler.h#L213) |
| `__NO_RETURN` | `（无替换文本）` | — | [217](../CMSIS/cmsis_compiler.h#L217) |
| `__USED` | `（无替换文本）` | — | [221](../CMSIS/cmsis_compiler.h#L221) |
| `__WEAK` | `__weak` | — | [224](../CMSIS/cmsis_compiler.h#L224) |
| `__PACKED` | `@packed` | — | [227](../CMSIS/cmsis_compiler.h#L227) |
| `__PACKED_STRUCT` | `@packed struct` | — | [230](../CMSIS/cmsis_compiler.h#L230) |
| `__PACKED_UNION` | `@packed union` | — | [233](../CMSIS/cmsis_compiler.h#L233) |
| `__UNALIGNED_UINT32(x)` | `(((struct T_UINT32 *)(x))->v)` | — | [237](../CMSIS/cmsis_compiler.h#L237) |
| `__UNALIGNED_UINT16_WRITE(addr, val)` | `(void)((((struct T_UINT16_WRITE *)(void *)(addr))->v) = (val))` | — | [241](../CMSIS/cmsis_compiler.h#L241) |
| `__UNALIGNED_UINT16_READ(addr)` | `(((const struct T_UINT16_READ *)(const void *)(addr))->v)` | — | [245](../CMSIS/cmsis_compiler.h#L245) |
| `__UNALIGNED_UINT32_WRITE(addr, val)` | `(void)((((struct T_UINT32_WRITE *)(void *)(addr))->v) = (val))` | — | [249](../CMSIS/cmsis_compiler.h#L249) |
| `__UNALIGNED_UINT32_READ(addr)` | `(((const struct T_UINT32_READ *)(const void *)(addr))->v)` | — | [253](../CMSIS/cmsis_compiler.h#L253) |
| `__ALIGNED(x)` | `（无替换文本）` | — | [257](../CMSIS/cmsis_compiler.h#L257) |
| `__RESTRICT` | `（无替换文本）` | — | [261](../CMSIS/cmsis_compiler.h#L261) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
