# CMSIS VERSION API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[cmsis_version.h](../CMSIS/cmsis_version.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 0 个顶层函数声明/内联函数。

## 宏、寄存器与常量

共 3 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `__CM_CMSIS_VERSION_MAIN` | `( 5U)` | \[31:16\] CMSIS Core(M) main version | [35](../CMSIS/cmsis_version.h#L35) |
| `__CM_CMSIS_VERSION_SUB` | `( 1U)` | \[15:0\]  CMSIS Core(M) sub version | [36](../CMSIS/cmsis_version.h#L36) |
| `__CM_CMSIS_VERSION` | `((__CM_CMSIS_VERSION_MAIN << 16U) \| __CM_CMSIS_VERSION_SUB )` | CMSIS Core(M) version number | [37](../CMSIS/cmsis_version.h#L37) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
