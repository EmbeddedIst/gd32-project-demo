# startup_gd32h73x_75x.S 逐行说明

本文对应 [`startup_gd32h73x_75x.S`](./startup_gd32h73x_75x.S)。当前源文件为 855 行（工具附件显示 856 行，最后的文件换行不计为源码行）。空行仅作排版；重复的中断弱别名按共同指令模式说明，并在向量表映射中列出其名称。

这个文件负责 Cortex-M7 上电后的最早期启动：提供复位入口和向量表、设置初始 RAM 内容、调用系统初始化和 C 运行时初始化，最后进入 `main()`。它不是应用主循环。

## 1. 文件头和汇编目标（第 1–34 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 1–6 | `/*! ... */` | 文件说明注释：文件名、用途和固件版本信息；不生成机器指令。 |
| 8–25 | `/* ... */` | Arm/GigaDevice 版权及 Apache-2.0 许可证说明；不影响汇编结果。 |
| 26 | CMSIS/GigaDevice 备注 | 说明该启动文件参考 CMSIS，并为 GigaDevice 芯片做了调整。 |
| 27 | `.syntax unified` | 使用 GNU/ARM Unified Assembly Language 汇编语法。 |
| 28 | `.cpu cortex-m7` | 告诉汇编器目标处理器为 Cortex-M7，以便选择/检查相应指令。 |
| 29 | `.fpu softvfp` | 指定汇编器的浮点指令/ABI 属性为 softvfp；它不等于在此处启用 FPU。 |
| 30 | `.thumb` | 后续代码使用 Thumb 指令集，Cortex-M 系列仅执行 Thumb 指令。 |
| 32 | `.global Default_Handler` | 将 `Default_Handler` 符号导出，使链接器和其他目标文件可以引用它。 |

## 2. 链接器符号和复位处理函数（第 35–92 行）

### 链接器符号引用（第 35–40 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 34 | `/* necessary symbols ... */` | 注释说明下面涉及的符号由链接脚本定义，用于 RAM 初始化。 |
| 35 | `.word _sidata` | 在当前汇编段输出一个 32 位值，内容由链接器解析为 `_sidata` 地址。 |
| 36 | `.word _sdata` | 输出 `_sdata` 地址对应的 32 位值。 |
| 37 | `.word _edata` | 输出 `_edata` 地址对应的 32 位值。 |
| 38 | `.word _sbss` | 输出 `_sbss` 地址对应的 32 位值。 |
| 39 | `.word _ebss` | 输出 `_ebss` 地址对应的 32 位值。 |

这些 `.word` 是数据项而非执行指令；CPU 复位后不会从这些行逐条执行。下面的初始化循环通过 `ldr =符号` 直接取用链接符号。各符号的地址由 [`gd32h73x_75x_flash.ld`](../ldscripts/gd32h73x_75x_flash.ld) 提供。

### `Reset_Handler` 声明和 RAM 清零（第 42–58 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 41 | `.section .text.Reset_Handler` | 将后续复位函数放入独立输入段 `.text.Reset_Handler`；链接脚本的 `*(.text*)` 会收集它。 |
| 42 | `.weak Reset_Handler` | 将 `Reset_Handler` 声明为弱符号，允许其他目标文件提供同名强符号覆盖。 |
| 43 | `.type Reset_Handler, %function` | 将该符号标记为函数类型，供汇编器、链接器和调试工具识别。 |
| 44 | `/* reset Handler */` | 复位处理函数注释。 |
| 46 | `Reset_Handler:` | 复位入口标签；向量表的第二个字指向这里。 |
| 47 | `LDR r1, =0x24000000` | 将 AXI SRAM 起始地址装入 `r1`。 |
| 48 | `LDR r2, =0x80000` | 将 `0x80000`（512 KiB）装入 `r2`，作为清零字节数。注释说可按实际分配调整，但这里的值是固定常量，不会自动读取链接脚本中的 AXI SRAM 长度。 |
| 49 | `MOV r0, #0x00` | 将清零值 `0` 放入 `r0`。 |
| 50 | `SRAM_INIT:` | AXI SRAM 清零循环入口标签。 |
| 51 | `STM r1!, {r0}` | 将 `r0` 的一个 32 位字写到 `[r1]`，然后通过 `!` 更新 `r1`（前进 4 字节）。 |
| 52 | `SUBS r2, r2, #4` | 清零字节计数减 4，并更新条件标志。 |
| 53 | `CMP r2, #0x00` | 比较剩余字节数与 0。 |
| 54 | `BNE SRAM_INIT` | 剩余字节数非零时回到循环继续清零；总共写 512 KiB。 |
| 56 | `Init:` | `.data` 初始化流程入口标签。 |
| 57 | `movs r1, #0` | 将复制偏移量初始化为 0。 |
| 58 | `b DataInit` | 跳到边界检查；若 `.data` 非空，检查会转去 `CopyData`。 |

### `.data` 复制和 `.bss` 清零（第 60–82 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 60 | `CopyData:` | 复制 `.data` 的循环入口。 |
| 61 | `ldr r3, =_sidata` | 将 `.data` 初始镜像在 Flash 中的加载地址装入 `r3`。 |
| 62 | `ldr r3, [r3, r1]` | 从加载地址加当前偏移处读一个 32 位字。 |
| 63 | `str r3, [r0, r1]` | 将该字写到 `.data` 的 SRAM 运行地址加相同偏移处。 |
| 64 | `adds r1, r1, #4` | 复制偏移加 4，准备复制下一个字。 |
| 66 | `DataInit:` | `.data` 长度检查入口；循环完成后也回到这里。 |
| 67 | `ldr r0, =_sdata` | 将 `.data` 运行地址起点装入 `r0`。 |
| 68 | `ldr r3, =_edata` | 将 `.data` 运行地址终点装入 `r3`。 |
| 69 | `adds r2, r0, r1` | 计算下一个目标地址，即起点加当前偏移。 |
| 70 | `cmp r2, r3` | 比较下一个目标地址和 `.data` 终点。 |
| 71 | `bcc CopyData` | 若目标地址仍小于终点（无符号比较），跳回去继续复制。 |
| 72 | `ldr r2, =_sbss` | `.data` 复制完成后，将 `.bss` 起始地址装入 `r2`。 |
| 73 | `b Zerobss` | 跳到 `.bss` 清零长度检查。 |
| 75 | `FillZerobss:` | `.bss` 实际写零循环入口。 |
| 76 | `movs r3, #0` | 将清零值 0 放入 `r3`。 |
| 77 | `str r3, [r2], #4` | 将 0 写入当前 `.bss` 地址，之后 `r2` 增加 4 字节。 |
| 79 | `Zerobss:` | `.bss` 边界检查入口。 |
| 80 | `ldr r3, =_ebss` | 将 `.bss` 结束地址装入 `r3`。 |
| 81 | `cmp r2, r3` | 比较当前位置与 `.bss` 结束地址。 |
| 82 | `bcc FillZerobss` | 当前位置还小于结束地址时，继续写零。 |

### 进入 C 运行时（第 84–92 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 84 | `/* Call SystemInit function */` | 注释：下一步调用设备系统初始化函数。 |
| 85 | `bl SystemInit` | 调用 CMSIS/GD32 的系统初始化函数，通常在这里完成 FPU、时钟树等系统级配置。 |
| 86 | `/* Call static constructors */` | 注释：下一步初始化 C/C++ 运行时注册的静态初始化项。 |
| 87 | `bl __libc_init_array` | 调用 C 库初始化数组处理函数，执行 `.preinit_array`、`.init_array` 等注册的初始化函数（如 C++ 全局对象构造函数）。 |
| 88 | `/*Call the main function */` | 注释：下一步进入应用入口。 |
| 89 | `bl main` | 调用 C 应用入口 `main()`。 |
| 90 | `bx lr` | 若 `main()` 返回，则按链接寄存器返回；裸机程序通常要求 `main()` 不返回。 |
| 92 | `.size Reset_Handler, .-Reset_Handler` | 告诉汇编器 `Reset_Handler` 函数从其标签到当前位置的大小。 |

## 3. 默认异常处理函数（第 94–98 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 94 | `.section .text.Default_Handler,"ax",%progbits` | 建立可分配、可执行（`a`/`x`）且内容为程序数据（`%progbits`）的输入段。 |
| 95 | `Default_Handler:` | 默认异常/中断处理函数入口。 |
| 96 | `Infinite_Loop:` | 无限循环标签。 |
| 97 | `b Infinite_Loop` | 无条件跳回自身；未提供实际处理函数的异常/中断发生时停在这里。 |
| 98 | `.size Default_Handler, .-Default_Handler` | 记录默认处理函数的代码大小。 |

## 4. 中断向量表（第 100–339 行）

### 向量表段和核心异常（第 100–119 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 100 | `.section .vectors,"a",%progbits` | 新建名为 `.vectors` 的可分配、已初始化数据段；链接脚本将此段放到 Flash。 |
| 101 | `.global __gVectors` | 导出向量表起始符号。 |
| 102 | `__gVectors:` | 向量表起始地址标签。 |
| 103 | `.word _sp` | 第 0 项是初始主栈指针，CPU 复位时从向量表首字加载 MSP。`_sp` 由链接脚本定义。 |
| 104 | `.word Reset_Handler` | 第 1 项是复位入口地址，CPU 随后从这里开始执行。 |
| 105 | `.word NMI_Handler` | 核心异常向量第 2 项：NMI。 |
| 106 | `.word HardFault_Handler` | 第 3 项：HardFault。 |
| 107 | `.word MemManage_Handler` | 第 4 项：内存管理异常。 |
| 108 | `.word BusFault_Handler` | 第 5 项：总线故障异常。 |
| 109 | `.word UsageFault_Handler` | 第 6 项：用法故障异常。 |
| 110–113 | `.word 0` | 第 7–10 项：4 个保留向量。 |
| 114 | `.word SVC_Handler` | 核心异常向量第 11 项：SVCall 异常处理函数。 |
| 115 | `.word DebugMon_Handler` | 第 12 项：Debug Monitor 异常处理函数。 |
| 116 | `.word 0` | 第 13 项：保留向量。 |
| 117 | `.word PendSV_Handler` | 第 14 项：PendSV 异常处理函数。 |
| 118 | `.word SysTick_Handler` | 第 15 项：SysTick 异常处理函数。 |
| 120 | `/* External interrupts handler */` | 注释：下面开始外部设备中断向量。外部 IRQ 的向量表索引 = IRQn + 16。 |

### 外设中断向量编号与函数名

以下编号和处理函数取自向量表中 `.word` 右侧注释；保留项在相应编号处写为 `.word 0`。每个 `.word` 占 4 字节，CPU 按固定向量顺序查表。
外部向量表项连续位于源文件第 121–337 行：向量号 16 对应第 121 行，之后每增加一个向量号就增加一行（源文件行号 = 向量号 + 105）。

| 向量号 | 处理函数 | 向量号 | 处理函数 | 向量号 | 处理函数 |
| ---: | --- | ---: | --- | ---: | --- |
| 16 | `WWDGT_IRQHandler` | 17 | `VAVD_LVD_VOVD_IRQHandler` | 18 | `TAMPER_STAMP_LXTAL_IRQHandler` |
| 19 | `RTC_WKUP_IRQHandler` | 20 | `FMC_IRQHandler` | 21 | `RCU_IRQHandler` |
| 22 | `EXTI0_IRQHandler` | 23 | `EXTI1_IRQHandler` | 24 | `EXTI2_IRQHandler` |
| 25 | `EXTI3_IRQHandler` | 26 | `EXTI4_IRQHandler` | 27 | `DMA0_Channel0_IRQHandler` |
| 28 | `DMA0_Channel1_IRQHandler` | 29 | `DMA0_Channel2_IRQHandler` | 30 | `DMA0_Channel3_IRQHandler` |
| 31 | `DMA0_Channel4_IRQHandler` | 32 | `DMA0_Channel5_IRQHandler` | 33 | `DMA0_Channel6_IRQHandler` |
| 34 | `ADC0_1_IRQHandler` | 35–38 | 保留（0） | 39 | `EXTI5_9_IRQHandler` |
| 40 | `TIMER0_BRK_IRQHandler` | 41 | `TIMER0_UP_IRQHandler` | 42 | `TIMER0_TRG_CMT_IRQHandler` |
| 43 | `TIMER0_Channel_IRQHandler` | 44 | `TIMER1_IRQHandler` | 45 | `TIMER2_IRQHandler` |
| 46 | `TIMER3_IRQHandler` | 47 | `I2C0_EV_IRQHandler` | 48 | `I2C0_ER_IRQHandler` |
| 49 | `I2C1_EV_IRQHandler` | 50 | `I2C1_ER_IRQHandler` | 51 | `SPI0_IRQHandler` |
| 52 | `SPI1_IRQHandler` | 53 | `USART0_IRQHandler` | 54 | `USART1_IRQHandler` |
| 55 | `USART2_IRQHandler` | 56 | `EXTI10_15_IRQHandler` | 57 | `RTC_Alarm_IRQHandler` |
| 58 | 保留（0） | 59 | `TIMER7_BRK_IRQHandler` | 60 | `TIMER7_UP_IRQHandler` |
| 61 | `TIMER7_TRG_CMT_IRQHandler` | 62 | `TIMER7_Channel_IRQHandler` | 63 | `DMA0_Channel7_IRQHandler` |
| 64 | `EXMC_IRQHandler` | 65 | `SDIO0_IRQHandler` | 66 | `TIMER4_IRQHandler` |
| 67 | `SPI2_IRQHandler` | 68 | `UART3_IRQHandler` | 69 | `UART4_IRQHandler` |
| 70 | `TIMER5_DAC_UDR_IRQHandler` | 71 | `TIMER6_IRQHandler` | 72 | `DMA1_Channel0_IRQHandler` |
| 73 | `DMA1_Channel1_IRQHandler` | 74 | `DMA1_Channel2_IRQHandler` | 75 | `DMA1_Channel3_IRQHandler` |
| 76 | `DMA1_Channel4_IRQHandler` | 77 | `ENET0_IRQHandler` | 78 | `ENET0_WKUP_IRQHandler` |
| 79–83 | 保留（0） | 84 | `DMA1_Channel5_IRQHandler` | 85 | `DMA1_Channel6_IRQHandler` |
| 86 | `DMA1_Channel7_IRQHandler` | 87 | `USART5_IRQHandler` | 88 | `I2C2_EV_IRQHandler` |
| 89 | `I2C2_ER_IRQHandler` | 90 | `USBHS0_EP1_OUT_IRQHandler` | 91 | `USBHS0_EP1_IN_IRQHandler` |
| 92 | `USBHS0_WKUP_IRQHandler` | 93 | `USBHS0_IRQHandler` | 94 | `DCI_IRQHandler` |
| 95 | `CAU_IRQHandler` | 96 | `HAU_TRNG_IRQHandler` | 97 | `FPU_IRQHandler` |
| 98 | `UART6_IRQHandler` | 99 | `UART7_IRQHandler` | 100 | `SPI3_IRQHandler` |
| 101 | `SPI4_IRQHandler` | 102 | `SPI5_IRQHandler` | 103 | `SAI0_IRQHandler` |
| 104 | `TLI_IRQHandler` | 105 | `TLI_ER_IRQHandler` | 106 | `IPA_IRQHandler` |
| 107 | `SAI1_IRQHandler` | 108 | `OSPI0_IRQHandler` | 109–110 | 保留（0） |
| 111 | `I2C3_EV_IRQHandler` | 112 | `I2C3_ER_IRQHandler` | 113 | `RSPDIF_IRQHandler` |
| 114–117 | 保留（0） | 118 | `DMAMUX_OVR_IRQHandler` | 119–125 | 保留（0） |
| 126 | `HPDF_INT0_IRQHandler` | 127 | `HPDF_INT1_IRQHandler` | 128 | `HPDF_INT2_IRQHandler` |
| 129 | `HPDF_INT3_IRQHandler` | 130 | `SAI2_IRQHandler` | 131 | 保留（0） |
| 132 | `TIMER14_IRQHandler` | 133 | `TIMER15_IRQHandler` | 134 | `TIMER16_IRQHandler` |
| 135 | 保留（0） | 136 | `MDIO_IRQHandler` | 137 | 保留（0） |
| 138 | `MDMA_IRQHandler` | 139 | 保留（0） | 140 | `SDIO1_IRQHandler` |
| 141 | `HWSEM_IRQHandler` | 142 | 保留（0） | 143 | `ADC2_IRQHandler` |
| 144–152 | 保留（0） | 153 | `CMP0_1_IRQHandler` | 154–159 | 保留（0） |
| 160 | `CTC_IRQHandler` | 161 | `RAMECCMU_IRQHandler` | 162–165 | 保留（0） |
| 166 | `OSPI1_IRQHandler` | 167 | `RTDEC0_IRQHandler` | 168 | `RTDEC1_IRQHandler` |
| 169 | `FAC_IRQHandler` | 170 | `TMU_IRQHandler` | 171–176 | 保留（0） |
| 177 | `TIMER22_IRQHandler` | 178 | `TIMER23_IRQHandler` | 179 | `TIMER30_IRQHandler` |
| 180 | `TIMER31_IRQHandler` | 181 | `TIMER40_IRQHandler` | 182 | `TIMER41_IRQHandler` |
| 183 | `TIMER42_IRQHandler` | 184 | `TIMER43_IRQHandler` | 185 | `TIMER44_IRQHandler` |
| 186 | `TIMER50_IRQHandler` | 187 | `TIMER51_IRQHandler` | 188 | `USBHS1_EP1_OUT_IRQHandler` |
| 189 | `USBHS1_EP1_IN_IRQHandler` | 190 | `USBHS1_WKUP_IRQHandler` | 191 | `USBHS1_IRQHandler` |
| 192 | `ENET1_IRQHandler` | 193 | `ENET1_WKUP_IRQHandler` | 194 | 保留（0） |
| 195 | `CAN0_WKUP_IRQHandler` | 196 | `CAN0_Message_IRQHandler` | 197 | `CAN0_Busoff_IRQHandler` |
| 198 | `CAN0_Error_IRQHandler` | 199 | `CAN0_FastError_IRQHandler` | 200 | `CAN0_TEC_IRQHandler` |
| 201 | `CAN0_REC_IRQHandler` | 202 | `CAN1_WKUP_IRQHandler` | 203 | `CAN1_Message_IRQHandler` |
| 204 | `CAN1_Busoff_IRQHandler` | 205 | `CAN1_Error_IRQHandler` | 206 | `CAN1_FastError_IRQHandler` |
| 207 | `CAN1_TEC_IRQHandler` | 208 | `CAN1_REC_IRQHandler` | 209 | `CAN2_WKUP_IRQHandler` |
| 210 | `CAN2_Message_IRQHandler` | 211 | `CAN2_Busoff_IRQHandler` | 212 | `CAN2_Error_IRQHandler` |
| 213 | `CAN2_FastError_IRQHandler` | 214 | `CAN2_TEC_IRQHandler` | 215 | `CAN2_REC_IRQHandler` |
| 216 | `EFUSE_IRQHandler` | 217 | `I2C0_WKUP_IRQHandler` | 218 | `I2C1_WKUP_IRQHandler` |
| 219 | `I2C2_WKUP_IRQHandler` | 220 | `I2C3_WKUP_IRQHandler` | 221 | `LPDTS_IRQHandler` |
| 222 | `LPDTS_WKUP_IRQHandler` | 223 | `TIMER0_DEC_IRQHandler` | 224 | `TIMER7_DEC_IRQHandler` |
| 225 | `TIMER1_DEC_IRQHandler` | 226 | `TIMER2_DEC_IRQHandler` | 227 | `TIMER3_DEC_IRQHandler` |
| 228 | `TIMER4_DEC_IRQHandler` | 229 | `TIMER22_DEC_IRQHandler` | 230 | `TIMER23_DEC_IRQHandler` |
| 231 | `TIMER30_DEC_IRQHandler` | 232 | `TIMER31_DEC_IRQHandler` |  |  |

### 向量表结束标记（第 339 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 339 | `.size __gVectors, . - __gVectors` | 将当前地址减去 `__gVectors` 起始地址，记录整个向量表的字节数。 |

## 5. 弱默认处理函数别名（第 341–855 行）

### 每组两条指令的含义

| 行号/模式 | 内容 | 说明 |
| --- | --- | --- |
| 341 起，随后每组间隔一个空行 | `.weak HandlerName` | 将处理函数声明为弱符号。若应用或驱动提供同名强符号，链接器优先选用强符号。 |
| 紧随每条 `.weak` | `.thumb_set HandlerName,Default_Handler` | 将该弱符号设为 Thumb 状态下的 `Default_Handler` 别名。没有强实现时，中断就进入无限循环。 |
| 341–855 | 上述两行对所有核心异常和已命名外设 IRQ 重复 | Handler 名称与前面向量表中的名字一致；每一对只是在绑定不同的符号，不会各自生成独立处理逻辑。保留向量没有对应别名。 |

这些重复块按向量表顺序覆盖核心异常和外设 IRQ。应用要处理中断时，定义同名、非弱的 C 函数即可覆盖默认别名。例如工程的 [`gd32h73x_75x_it.c`](../src/gd32h73x_75x_it.c) 定义了强 `SysTick_Handler`，因此 SysTick 不会落到这里的 `Default_Handler`。没有覆盖的处理函数则仍会停在 `Infinite_Loop`。

### 末尾别名对应的向量

| 源码行 | 处理函数 | 默认目标 |
| ---: | --- | --- |
| 848–849 | `TIMER23_DEC_IRQHandler` | `Default_Handler` |
| 851 | `.weak TIMER30_DEC_IRQHandler` | 声明 TIMER30 DEC 弱处理函数。 |
| 852 | `.thumb_set TIMER30_DEC_IRQHandler,Default_Handler` | 将 TIMER30 DEC 弱处理函数别名到默认死循环。 |
| 854 | `.weak TIMER31_DEC_IRQHandler` | 声明 TIMER31 DEC 弱处理函数。 |
| 855 | `.thumb_set TIMER31_DEC_IRQHandler,Default_Handler` | 将 TIMER31 DEC 弱处理函数别名到默认死循环。 |

> 核心规则是每个 `.weak` 后紧跟同名 `.thumb_set ... ,Default_Handler`。具体起始和末尾行可随源码更新而变化。

## 6. 上电到 `main()` 的执行顺序

```text
硬件复位
  -> 从向量表第 0 项加载初始 SP（_sp）
  -> 从向量表第 1 项进入 Reset_Handler
  -> 清零 0x24000000 起的 512 KiB AXI SRAM
  -> 将 .data 的初始值从 Flash (_sidata) 复制到 AXI SRAM (_sdata.._edata)
  -> 将 .bss (_sbss.._ebss) 清零
  -> SystemInit()
  -> __libc_init_array()
  -> main()
```

注意：链接脚本为 AXI SRAM 声明了 832 KiB，但本启动汇编的 `SRAM_INIT` 循环只清零固定的 512 KiB。若工程把需要预清零的数据放到 AXI SRAM 后 320 KiB 区域，必须确认另有初始化逻辑；修改链接脚本的 `LENGTH` 不会自动改变此处常量。
