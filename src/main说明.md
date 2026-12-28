# `main.c` 逐行说明与必需项判断

本文按当前 [main.c](./main.c) 的源代码行号解释程序，并区分当前示例正常运行所需的内容与可按产品需求裁剪的内容。行号以本文编写时的文件版本为准；修改源码后可能变化。

## 一、先看程序做什么

当前入口完成的工作：

1. 启用 CPU I-Cache/D-Cache，并配置 MPU。
2. 配置 1 ms SysTick 中断。
3. 初始化两颗 LED、评估板串口和 WAKEUP 按键。
4. 通过串口打印可选固件版本和系统/总线时钟频率。
5. 主循环轮询按键：消抖后按下一次切换一颗 LED。
6. SysTick 中断另行调用 `led_spark()`，让另一颗 LED 约每 500 ms 改变一次状态。

SysTick 中断处理函数实际位于 [gd32h73x_75x_it.c](./gd32h73x_75x_it.c)，其中调用 `led_spark()`、`delay_decrement()` 和 `tick_increment()`。所以 `led_spark()` 虽没有在 `main()` 里直接调用，仍会由中断周期性执行。

## 二、逐行解释

### 文件说明、版权和头文件（第 1–45 行）

| 行号 | 内容 | 说明 |
|---|---|---|
| 1–6 | Doxygen 文件注释 | 标注文件名、示例功能和固件版本，仅供文档/维护使用，不参与运行。 |
| 8–33 | Copyright 与许可证 | 规定源码再发布的条件和免责声明；不是程序逻辑，但分发该源码时应遵守，不能当普通注释随意删除。 |
| 35 | `#include "gd32h73x_75x.h"` | 芯片系列的汇总头文件，提供芯片寄存器、外设库、CMSIS 等声明；当前文件中的时钟查询、MPU 类型和芯片相关定义依赖它。 |
| 36 | `#include "systick.h"` | 提供 `systick_config()`、`delay_1ms()` 等 SysTick/延时接口声明。若删除 SysTick 和延时相关功能，才可能移除此头文件。 |
| 37 | `#include <stdio.h>` | 提供 `printf()` 和 `FILE` 等标准 I/O 声明。仅保留打印时需要；删除所有打印后可移除。 |
| 38 | `#ifndef GD32H75E` | 编译期判断是否定义 `GD32H75E`，用于区分两种评估板配置。 |
| 39 | `#include "gd32h759i_eval.h"` | 未定义 `GD32H75E` 时包含 GD32H759I-EVAL 板级接口。 |
| 40 | `#else` | 切换到另一种板卡配置。 |
| 41 | `#include "gd32h75ey_eval.h"` | 定义 `GD32H75E` 时包含 GD32H75E-EVAL 板级接口；构建配置必须与实际芯片/板卡匹配，且对应头文件要在工程中可用。 |
| 42 | `#endif` | 结束板卡头文件的条件编译。 |
| 44 | `void cache_enable(void);` | `cache_enable()` 在后面才定义；该前置声明让编译器在 `main()` 调用它之前知道函数原型。也可改为在头文件声明或把函数定义移到调用之前。 |
| 45 | `void mpu_config(void);` | 同上，是 `mpu_config()` 的前置声明。 |

### `main()` 初始化、打印和按键循环（第 47–100 行）

| 行号 | 内容 | 说明 |
|---|---|---|
| 47–52 | `main` 的 Doxygen 注释 | 函数说明，不改变程序行为。 |
| 53 | `int main(void)` | C 程序入口。裸机启动代码完成运行库初始化后会调用 `main()`；本工程应用逻辑从这里开始。 |
| 54 | `{` | 开始 `main()` 函数体。 |
| 55 | `#ifdef __FIRMWARE_VERSION_DEFINE` | 只有构建时定义该宏，才编译固件版本打印功能。 |
| 56 | `uint32_t fw_ver = 0;` | 声明 32 位版本值并初始化为 0；只供版本打印代码使用。 |
| 57 | `#endif` | 结束版本功能条件编译。 |
| 58–59 | 注释和 `cache_enable();` | 启用指令缓存与数据缓存，减少 CPU 访问指令/数据的等待。是否启用应结合内存属性、DMA 一致性和应用需求评估。 |
| 60 | `mpu_config();` | 配置 MPU 地址区域及访问属性；本示例按芯片厂商建议屏蔽保留/不可访问区域，防止对外部区域的推测访问引发异常。它不是点灯或按键逻辑本身的必需步骤，但不建议不了解内存映射时直接删除。 |
| 61–62 | 注释和 `systick_config();` | 配置 SysTick 为约 1 kHz（1 ms 一次）中断，并设置中断优先级。该中断既驱动 `delay_1ms()`，也周期调用 `led_spark()`。 |
| 63 | 初始化注释 | 说明接下来初始化 LED、USART 和按键。 |
| 64 | `#ifndef GD32H75E` | 选择 H759I-EVAL 对应的 LED 编号。 |
| 65–66 | `gd_eval_led_init(LED1/LED2);` | 初始化两颗 LED 对应 GPIO；LED1 用于 SysTick 闪烁，LED2 用于按键切换。 |
| 67 | `#else` | 切换到 H75E-EVAL 的 LED 编号。 |
| 68–69 | `gd_eval_led_init(LED3/LED4);` | H75E-EVAL 配置中，LED3 用于闪烁，LED4 用于按键切换。 |
| 70 | `#endif` | 结束 LED 编号的条件编译。 |
| 71 | `gd_eval_com_init(EVAL_COM);` | 初始化评估板串口，包括 GPIO 复用、USART 时钟和串口参数；该板级实现也把 `printf()` 重定向到串口。若不需要串口输出，可连同 `printf()` 一起移除。 |
| 72 | `gd_eval_key_init(KEY_WAKEUP, KEY_MODE_GPIO);` | 将 WAKEUP 按键初始化为普通 GPIO 输入模式；只有保留按键轮询逻辑时需要。 |
| 74 | `#ifdef __FIRMWARE_VERSION_DEFINE` | 版本打印功能的条件编译开始。 |
| 75 | `gd32h73x_75x_firmware_version_get()` | 读取标准外设库提供的版本编码，保存到 `fw_ver`。 |
| 76 | 注释 | 说明下面打印版本号。 |
| 77 | `printf(...)` | 将 `fw_ver` 的第 31–24、23–16、15–8 位分别作为主、次、修订版本输出；`printf` 通过板级串口重定向函数发送。该行仅用于诊断/显示。 |
| 78 | `#endif` | 结束可选版本打印。 |
| 80 | 注释 | 说明接下来输出系统和总线时钟频率。 |
| 81 | `printf(... rcu_clock_freq_get(CK_SYS))` | 查询并打印系统时钟 `CK_SYS`。 |
| 82 | `printf(... rcu_clock_freq_get(CK_AHB))` | 查询并打印 AHB 总线时钟。 |
| 83 | `printf(... rcu_clock_freq_get(CK_APB1))` | 查询并打印 APB1 时钟。 |
| 84 | `printf(... rcu_clock_freq_get(CK_APB2))` | 查询并打印 APB2 时钟。 |
| 86 | `while(1)` | 裸机主循环持续运行，不让 `main()` 返回；本例采用轮询按键的结构。 |
| 87 | `if(RESET == gd_eval_key_state_get(KEY_WAKEUP))` | 读取按键 GPIO。驱动返回引脚电平；本例将低电平 `RESET` 当作按下。按键电气有效电平仍应以板卡原理图为准。 |
| 88 | `delay_1ms(50);` | 等待约 50 ms，进行按下消抖。它依赖 SysTick 中断正常运行。 |
| 89 | 再次读取按键状态 | 只有 50 ms 后仍处于按下状态才确认按键事件。 |
| 90 | `#ifndef GD32H75E` | 为 H759I-EVAL 选择按键控制的 LED。 |
| 91 | `gd_eval_led_toggle(LED2);` | 翻转 LED2 当前状态；每次确认一次按键按下只翻转一次。 |
| 92 | `#else` | H75E-EVAL 的另一种 LED 编号分支。 |
| 93 | `gd_eval_led_toggle(LED4);` | 翻转 H75E-EVAL 上与按键对应的 LED4。 |
| 94 | `#endif` | 结束 LED 编号条件编译。 |
| 96 | `while(RESET == gd_eval_key_state_get(...))` | 按键保持按下时一直等待释放，避免长按期间每次主循环都重复翻转 LED。 |
| 97 | 空循环体 | 只轮询按键释放状态；CPU 在此期间忙等，不进入低功耗模式。 |
| 98–100 | 结束括号 | 结束按键判断、无限循环和 `main()` 函数。 |

### SysTick LED 闪烁函数（第 102–130 行）

| 行号 | 内容 | 说明 |
|---|---|---|
| 102–107 | Doxygen 注释 | 描述 `led_spark()` 的预期功能。 |
| 108 | `void led_spark(void)` | 定义 LED 闪烁处理函数；它由 SysTick ISR 调用，而非 `main()` 直接调用。 |
| 110 | `static __IO uint32_t timingdelaylocal = 0U;` | 静态计数器在多次调用间保留；`__IO` 通常展开为 `volatile`，避免编译器忽略对该变量的实际读写。 |
| 112 | `if(timingdelaylocal)` | 计数器非零时处理当前闪烁阶段。 |
| 113 | `#ifndef GD32H75E` | 选择当前板卡上负责闪烁的 LED。 |
| 114–118 | 判断计数器并开关 LED1 | 计数器大于等于 500 时关闭 LED1；小于 500 时点亮 LED1。由于 SysTick 每毫秒调用一次，两个状态阶段各约 500 ms。 |
| 119 | `#else` | 切换到 H75E-EVAL 分支。 |
| 120–124 | 判断计数器并开关 LED3 | 与上面的逻辑相同，但操作 LED3。 |
| 125 | `#endif` | 结束板卡分支。 |
| 126 | `timingdelaylocal--;` | 每次 SysTick 调用递减计数器。 |
| 127–129 | `else` 与 `timingdelaylocal = 1000U;` | 计数器归零时重新装载 1000，为下一轮约 1 秒闪烁周期做准备。初次进入函数时计数器为 0，因此第一次先装载。 |
| 130 | `}` | 结束 `led_spark()`。 |

### Cache 初始化（第 132–144 行）

| 行号 | 内容 | 说明 |
|---|---|---|
| 132–137 | Doxygen 注释 | 说明下面函数启用 CPU Cache。 |
| 138 | `void cache_enable(void)` | 定义 Cache 初始化函数。 |
| 140–141 | `SCB_EnableICache();` | 启用指令 Cache。 |
| 142–143 | `SCB_EnableDCache();` | 启用数据 Cache。使用 D-Cache 时，DMA 缓冲区需要按芯片和工程约定进行 Cache clean/invalidate；`volatile` 本身不能保证 DMA 与 Cache 一致。 |
| 144 | `}` | 结束函数。 |

### MPU 配置（第 146–179 行）

| 行号 | 内容 | 说明 |
|---|---|---|
| 146–151 | Doxygen 注释 | 说明下面函数配置 MPU 属性。 |
| 152 | `void mpu_config(void)` | 定义 MPU 初始化函数。 |
| 154 | `mpu_region_init_struct mpu_init_struct;` | 创建 MPU 区域配置结构体。 |
| 155 | `mpu_region_struct_para_init(&mpu_init_struct);` | 将结构体初始化为库定义的默认值，避免未赋字段带入随机数据。 |
| 157–158 | 注释和 `ARM_MPU_Disable();` | 配置区域前先关闭 MPU。 |
| 159 | `ARM_MPU_SetRegion(0, 0);` | 清除/复位 MPU 区域 0 的现有配置。 |
| 161–163 | 注释 | 解释将地址空间配置为保留/不可访问区域的目的：避免对外部地址的推测预取造成总线锁定或系统错误。 |
| 164 | `region_base_address = 0x0` | 区域从地址 0 开始。 |
| 165 | `region_size = MPU_REGION_SIZE_4GB` | 区域大小设置为 4 GB。 |
| 166 | `access_permission = MPU_AP_NO_ACCESS` | 不允许通过该区域访问内存。 |
| 167 | `access_bufferable = MPU_ACCESS_NON_BUFFERABLE` | 禁止缓冲属性。 |
| 168 | `access_cacheable = MPU_ACCESS_NON_CACHEABLE` | 禁止 Cache 属性。 |
| 169 | `access_shareable = MPU_ACCESS_SHAREABLE` | 标记为共享属性。 |
| 170 | `region_number = MPU_REGION_NUMBER0` | 选择 MPU 区域 0。 |
| 171 | `subregion_disable = 0x87` | 按 MPU 子区域位图禁用部分子区域；它是位掩码，不是地址或大小。具体覆盖效果应结合 MPU 规则和芯片内存映射理解。 |
| 172 | `instruction_exec = MPU_INSTRUCTION_EXEC_NOT_PERMIT` | 禁止从该区域取指执行。 |
| 173 | `tex_type = MPU_TEX_TYPE0` | 设置 TEX 内存属性字段。 |
| 174 | `mpu_region_config(&mpu_init_struct);` | 将结构体中的属性写入 MPU 区域配置。 |
| 175 | `mpu_region_enable();` | 使能已配置的 MPU 区域。 |
| 177–178 | `ARM_MPU_Enable(MPU_MODE_PRIV_DEFAULT);` | 重新启用 MPU，并启用特权态默认内存映射行为。 |
| 179 | `}` | 结束 `mpu_config()`。 |

## 三、哪些是必须，哪些是可选

“必须”要看希望保留的功能。下面分为当前示例行为和工程/平台配置，不表示每个嵌入式项目都必须采用同一种写法。

| 项目 | 判断 | 说明 |
|---|---|---|
| `main()` 函数 | 必须 | 是本工程裸机应用入口；替代它需要相应修改启动/运行框架。 |
| `gd32h73x_75x.h` | 当前实现必须 | 当前文件使用芯片外设、时钟、CMSIS/MPU 类型和定义。 |
| Cache/MPU 函数前置声明 | 当前代码布局必须 | 因为在 `main()` 前调用、后定义；如果移动定义或放入公共头文件，可以换一种组织方式。 |
| `systick_config()` | 当前闪烁和延时功能必须 | `delay_1ms()` 和 `led_spark()` 依赖 SysTick。若改为硬件定时器/RTOS 或删除这两项功能，可改用其他时基。 |
| `gd_eval_led_init()` | 使用对应 LED 时必须 | 负责 LED GPIO 时钟和模式配置；不用 LED 时可删除初始化及 LED 控制代码。 |
| `gd_eval_key_init()` 与按键轮询 | 需要按键切灯时必须 | 删除按键功能后可移除；如果改用 EXTI 中断，则需改初始化模式和事件处理。 |
| `gd_eval_com_init()`、`stdio.h`、`printf()` | 串口打印时需要 | 仅点灯/按键无需串口。删除打印后可移除串口初始化和 `stdio.h`。 |
| 固件版本宏、变量及版本打印 | 可选 | 仅在构建时定义 `__FIRMWARE_VERSION_DEFINE` 后编译。 |
| 时钟频率打印（第 80–84 行） | 可选诊断 | 用于核对时钟树；产品不需要输出时可删除，不影响本例按键/LED逻辑。 |
| `cache_enable()` | 平台/性能选择项 | 能提高取指和数据访问效率，但不是普通 GPIO 操作的必需条件。启用 D-Cache 后必须考虑 DMA 缓冲区一致性。 |
| `mpu_config()` | 强烈建议保留或按内存映射重做 | 示例按厂商建议限制保留区域访问；若工程使用外部 RAM/Flash 或自定义 MPU 区域，应结合内存映射重新配置，不能机械照抄或随意删除。 |
| Doxygen 注释和普通功能注释 | 可选 | 供维护者阅读，不会生成外设行为。 |
| 许可证声明 | 分发源码时需保留 | 受源码许可证条款约束，不属于运行逻辑。 |

### 最小化示例时的裁剪建议

- **只保留按键切灯**：保留芯片头文件、评估板头文件、LED/按键初始化、按键轮询和无限循环；若继续使用 `delay_1ms()`，还要保留 SysTick 配置及其中断处理。
- **只保留周期闪烁**：保留 LED 初始化、`systick_config()`、`led_spark()` 及 SysTick ISR 中对它的调用；可以移除串口和按键部分。
- **只保留串口日志**：保留 `stdio.h`、`gd_eval_com_init()` 及 `printf()`；LED 和按键部分可移除。
- **移植到自制板**：板级 `gd_eval_*` 函数通常应替换为自己的 GPIO/USART 驱动；同时检查时钟、引脚 AF、LED/按键有效电平和 `printf` 重定向。

## 四、关键执行关系

```text
启动代码
  └─ main()
      ├─ Cache / MPU 配置
      ├─ systick_config()
      │    └─ 每 1 ms 进入 SysTick_Handler()
      │         ├─ led_spark()
      │         ├─ delay_decrement()
      │         └─ tick_increment()
      ├─ LED / USART / 按键初始化
      ├─ 打印可选诊断信息
      └─ while(1)：轮询按键、消抖、切换 LED
```

`delay_1ms(50)` 是基于计数器等待，不是硬件忙延时的独立实现；若 SysTick 中断没有运行或被长时间屏蔽，延时循环可能无法结束。按键释放等待循环也会持续占用 CPU，低功耗场景可改为 EXTI 或休眠等待。

## 五、相关源码

- [main.c](./main.c)
- [SysTick 配置与延时](./systick.c)
- [SysTick 中断处理](./gd32h73x_75x_it.c)
- [H759I-EVAL 板级接口实现](./gd32h759i_eval.c)
- [H759I-EVAL 板级接口声明](../inc/gd32h759i_eval.h)
- [GPIO、UART、SPI、I2C、ADC、DMA 操作 API 参考](../常用外设GPIO_UART_SPI_I2C_ADC_DMA_API.md)
