# SYSTEM GD32H73X 75X API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[system_gd32h73x_75x.h](../CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 3 个顶层函数声明/内联函数。

### `SystemInit`

```c
extern void SystemInit(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[system_gd32h73x_75x.h:44](../CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h#L44)。

### `SystemCoreClockUpdate`

```c
extern void SystemCoreClockUpdate(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[system_gd32h73x_75x.h:46](../CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h#L46)。

### `gd32h73x_75x_firmware_version_get`

```c
extern uint32_t gd32h73x_75x_firmware_version_get(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[system_gd32h73x_75x.h:49](../CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h#L49)。

## 宏、寄存器与常量

共 1 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `__FIRMWARE_VERSION_DEFINE` | `（无替换文本）` | — | \[37\](../CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h#L37) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 1 个非函数 extern 声明。
- `extern uint32_t SystemCoreClock;` — \[40\](../CMSIS/GD/GD32H73x_75x/Include/system_gd32h73x_75x.h#L40)

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
