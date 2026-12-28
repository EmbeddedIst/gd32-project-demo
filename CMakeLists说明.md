# CMakeLists.txt 逐行说明

本文对应工程根目录的 [`CMakeLists.txt`](./CMakeLists.txt)（当前共 155 行）。下文的行号指该文件的源码行号；空行只用于排版，不影响 CMake 行为。文件由 mcudeva 管理，自动生成区重新生成时可能被覆盖，手工配置应放在对应的用户自定义区。

## 1. 文件说明、项目声明（第 1–21 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 1 | `# =============================================================================` | 注释分隔线，没有构建作用。 |
| 2 | `# CMakeLists.txt — 由 mcudeva 自动生成` | 标明文件由 mcudeva 自动生成。 |
| 3 | `#` | 注释空行，用于排版。 |
| 4–5 | 自动生成区说明 | 自动区在重新生成或同步 `.project.json` 时可能整体覆盖，因此不应直接在这里添加自定义命令。 |
| 6–7 | 用户自定义区说明 | 用户区会在重新生成时保留；自定义 CMake 命令应添加在相应用户区。 |
| 8 | `#` | 注释空行，用于排版。 |
| 9 | `# =============================================================================` | 注释分隔线，没有构建作用。 |
| 11 | `# ==== [mcudeva:auto] BEGIN project ...` | 标记自动生成的项目配置区开始；括号中的 hash 是生成器管理信息。 |
| 12 | `cmake_minimum_required(VERSION 3.20)` | 声明本工程要求 CMake 3.20 或更高版本，并采用该版本对应的策略行为。 |
| 14 | `project(my-gd32-project C ASM)` | 声明项目名为 `my-gd32-project`，启用 C 和汇编语言，触发 CMake 对相应编译器的检测。 |
| 16 | `set(LINKER_SCRIPT gd32h73x_75x_flash.ld)` | 将链接脚本文件名保存到变量。变量本身不是特殊命令；后面把它拼入 `-T` 链接参数，才会让 GNU 链接器使用该脚本。 |
| 17 | `# ==== ... END project ...` | 标记项目自动配置区结束。 |
| 19 | `# ---- [mcudeva:user] BEGIN prologue ...` | 用户自定义前置区开始。 |
| 20 | `# 可在此设置前置变量 / option()` | 提示可在此定义变量或选项；此处当前只有注释。 |
| 21 | `# ---- [mcudeva:user] END prologue ----` | 用户自定义前置区结束。 |

## 2. 编译器和链接器参数（第 23–57 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 23 | `# ==== [mcudeva:auto] BEGIN flags ...` | 编译及链接配置自动区开始。 |
| 24 | `# 编译参数` | 对后续配置的注释。 |
| 25 | `set(MCU_FLAGS "-mcpu=cortex-m7 -mthumb")` | 定义 MCU 通用参数：针对 Cortex-M7，使用 Thumb 指令集。该变量被 C、汇编和链接参数复用。 |
| 27 | `set(CMAKE_C_FLAGS` | 开始设置 C 编译器参数变量。 |
| 28 | `"... -fmessage-length=0 ... -std=gnu11"` | C 编译参数：`${MCU_FLAGS}` 带入 CPU/指令集设置；`-fmessage-length=0` 不限制诊断信息行宽；`-fsigned-char` 令普通 `char` 按有符号类型处理；`-ffunction-sections` 和 `-fdata-sections` 将函数、数据分别放入独立段，供链接阶段裁剪未引用段；`-std=gnu11` 使用 GNU 扩展的 C11 方言。 |
| 29 | `CACHE STRING "" FORCE)` | 将变量作为字符串写入 CMake 缓存，并用当前设置强制覆盖已有缓存值。 |
| 31 | `set(CMAKE_ASM_FLAGS ...)` | 设置汇编编译参数：复用 Cortex-M7/Thumb 参数，并以 `-x assembler-with-cpp` 让汇编文件经过 C 预处理器处理。 |
| 33 | `# 各配置编译标志...` | 说明下面分别指定 Debug 和 Release 的 C 编译参数。 |
| 34 | `set(CMAKE_C_FLAGS_DEBUG "-O0 -g3" ...)` | Debug 配置下 C 编译不做优化（`-O0`），生成较完整的调试信息（`-g3`）。`FORCE` 会覆盖缓存中的同名设置。 |
| 35 | `set(CMAKE_C_FLAGS_RELEASE "-O0 -g" ...)` | Release 配置下当前仍为不优化（`-O0`），并生成调试信息（`-g`）；这是本工程显式配置，不是常见的 Release 优化配置。 |
| 37 | `set(CMAKE_EXE_LINKER_FLAGS` | 开始设置可执行目标的链接器参数。 |
| 38 | `"${MCU_FLAGS} \` | 链接参数字符串开始，带入 MCU 参数；反斜杠用于把字符串内容分行书写。 |
| 39 | `-T${LINKER_SCRIPT}` | 通过 GNU ld 的 `-T` 指定链接脚本，即 `gd32h73x_75x_flash.ld`。脚本决定 Flash/RAM 布局、段放置和入口等；参见 [`gd32h73x_75x_flash.ld`](./ldscripts/gd32h73x_75x_flash.ld)。 |
| 40 | `-Wl,--print-memory-usage` | `-Wl,` 将后面的选项传给链接器；链接完成时打印各内存区域的使用量。 |
| 41 | `-Xlinker --gc-sections` | 通过 GCC 驱动将 `--gc-sections` 传给链接器，删除未被引用的输入段；它通常与前面的 `-ffunction-sections`、`-fdata-sections` 配合。 |
| 42 | `-Wl,-Map=${PROJECT_NAME}.map` | 要求链接器输出 map 映射文件，文件名为 `my-gd32-project.map`；其中可查看符号地址、段布局和目标文件贡献。 |
| 43 | `--specs=nano.specs` | 选择 Newlib-nano C 库规格，面向资源受限的嵌入式环境。 |
| 44 | `--specs=nosys.specs` | 选择无操作系统的系统调用桩规格；不提供真实操作系统服务。 |
| 45 | `-L${CMAKE_SOURCE_DIR}/ldscripts` | 将工程的 `ldscripts` 目录加入链接器搜索路径，供链接阶段查找相关脚本或链接输入。`${CMAKE_SOURCE_DIR}` 是顶层 CMake 源码目录。 |
| 46 | `-Wl,--no-warn-rwx-segments"` | 将 `--no-warn-rwx-segments` 传给链接器，关闭针对同时可读、可写、可执行段的警告；不改变段本身属性。此行的双引号也结束第 38 行开始的参数字符串。 |
| 47 | `CACHE STRING "" FORCE)` | 将整组链接参数写入缓存并强制覆盖已有值。 |
| 49 | `if(NOT CMAKE_BUILD_TYPE)` | 判断是否未指定单配置生成器使用的构建类型。 |
| 50 | `set(CMAKE_BUILD_TYPE Debug ...)` | 未指定时默认使用 `Debug`；写入缓存并强制生效。若预设或命令行已设置构建类型，此分支不执行。 |
| 51 | `endif()` | 结束构建类型判断。 |
| 53 | `# ==== ... END flags ...` | 编译/链接参数自动区结束。 |
| 55 | `# ---- [mcudeva:user] BEGIN flags ...` | 用户自定义编译/链接参数区开始。 |
| 56 | `# 可在此追加...` | 示例说明：可在此追加 `-Wall` 等编译参数；当前只是注释。 |
| 57 | `# ---- [mcudeva:user] END flags ----` | 用户自定义编译/链接参数区结束。 |

## 3. 预处理宏（第 59–70 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 59 | `# ==== [mcudeva:auto] BEGIN definitions ...` | 自动生成的预处理宏区开始。 |
| 60 | `# 预处理器宏定义` | 对下面配置的注释。 |
| 61 | `add_compile_definitions(` | 为当前目录及其目标添加编译期宏定义。 |
| 62 | `GD32H73X_75X` | 定义芯片系列宏，供设备头文件和源码选择 GD32H73x/75x 相关定义。 |
| 63 | `GD_ECLIPSE_GCC` | 定义工程使用 GCC 工具链相关的宏。 |
| 64 | `USE_STDPERIPH_DRIVER` | 定义使用标准外设库的宏，供设备头文件等选择对应接口。 |
| 65 | `)` | 结束 `add_compile_definitions()` 参数列表。 |
| 66 | `# ==== ... END definitions ...` | 自动生成的宏定义区结束。 |
| 68 | `# ---- [mcudeva:user] BEGIN definitions ...` | 用户自定义宏区开始。 |
| 69 | `# 可在此追加宏定义...` | 示例说明可追加自定义宏；当前只是注释。 |
| 70 | `# ---- [mcudeva:user] END definitions ----` | 用户自定义宏区结束。 |

## 4. 头文件搜索目录（第 72–84 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 72 | `# ==== [mcudeva:auto] BEGIN includes ...` | 头文件目录自动配置区开始。 |
| 73 | `# 头文件路径` | 对下面目录列表的注释。 |
| 74 | `set(INC_DIRS` | 创建 `INC_DIRS` 变量，用来保存 include 搜索目录列表。 |
| 75 | `${CMAKE_SOURCE_DIR}/Firmware/CMSIS` | CMSIS 公共头文件目录。 |
| 76 | `${CMAKE_SOURCE_DIR}/Firmware/CMSIS/GD/GD32H73x_75x/Include` | GD32H73x/75x 设备支持头文件目录。 |
| 77 | `${CMAKE_SOURCE_DIR}/Firmware/GD32H73x_75x_standard_peripheral/Include` | GD32 标准外设库头文件目录。 |
| 78 | `${CMAKE_SOURCE_DIR}/inc` | 工程应用、板级支持及中断等自有头文件目录。 |
| 79 | `)` | 结束 `INC_DIRS` 列表。 |
| 80 | `# ==== ... END includes ...` | 自动生成的 include 配置区结束。 |
| 82 | `# ---- [mcudeva:user] BEGIN includes ...` | 用户自定义头文件目录区开始。 |
| 83 | `# 可在此追加头文件路径...` | 示例说明可用 `list(APPEND INC_DIRS ...)` 添加自有目录；当前只是注释。 |
| 84 | `# ---- [mcudeva:user] END includes ----` | 用户自定义头文件目录区结束。 |

## 5. 收集源文件（第 86–119 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 86 | `# ==== [mcudeva:auto] BEGIN sources ...` | 源文件自动收集区开始。 |
| 87 | `# 源文件列表` | 对下面操作的注释。 |
| 88 | `set(SOURCES)` | 初始化空的 `SOURCES` 列表，后续逐组追加源文件。 |
| 89 | `file(GLOB_RECURSE SOURCE_GLOB_0 CONFIGURE_DEPENDS` | 递归收集匹配文件到 `SOURCE_GLOB_0`；`CONFIGURE_DEPENDS` 让构建系统在匹配文件变化时触发 CMake 重新配置。 |
| 90 | `"${CMAKE_SOURCE_DIR}/src/*.c"` | 收集 `src` 目录及其子目录中的 C 源文件。 |
| 91 | `)` | 结束这一组文件匹配参数。 |
| 92 | `list(REVERSE SOURCE_GLOB_0)` | 将这一组匹配结果的列表顺序反转；不会改变文件内容。 |
| 93 | `list(APPEND SOURCES ${SOURCE_GLOB_0})` | 将应用层 C 文件追加进总源文件列表。 |
| 95 | `file(GLOB_RECURSE SOURCE_GLOB_1 CONFIGURE_DEPENDS` | 开始递归收集启动目录中的文件。 |
| 96 | `"${CMAKE_SOURCE_DIR}/gcc_startup/*.c"` | 收集启动目录中的 C 文件（若存在）。 |
| 97 | `"${CMAKE_SOURCE_DIR}/gcc_startup/*.s"` | 收集小写 `.s` 汇编文件（若存在）。 |
| 98 | `"${CMAKE_SOURCE_DIR}/gcc_startup/*.S"` | 收集大写 `.S` 汇编文件；常用于需要预处理的汇编启动代码。 |
| 99 | `)` | 结束启动目录文件匹配参数。 |
| 100 | `list(REVERSE SOURCE_GLOB_1)` | 反转启动文件匹配列表的顺序。 |
| 101 | `list(APPEND SOURCES ${SOURCE_GLOB_1})` | 将启动目录文件追加到总源文件列表。 |
| 103 | `file(GLOB_RECURSE SOURCE_GLOB_2 CONFIGURE_DEPENDS` | 开始递归收集 GD32 标准外设库源文件。 |
| 104 | `"${CMAKE_SOURCE_DIR}/Firmware/GD32H73x_75x_standard_peripheral/Source/*.c"` | 匹配标准外设库 `Source` 目录下的 C 文件。 |
| 105 | `)` | 结束该组文件匹配参数。 |
| 106 | `list(REVERSE SOURCE_GLOB_2)` | 反转外设库源文件列表的顺序。 |
| 107 | `list(APPEND SOURCES ${SOURCE_GLOB_2})` | 将外设库源文件追加到总源文件列表。 |
| 109 | `file(GLOB_RECURSE SOURCE_GLOB_3 CONFIGURE_DEPENDS` | 开始递归收集 GD32 CMSIS 设备支持源文件。 |
| 110 | `"${CMAKE_SOURCE_DIR}/Firmware/CMSIS/GD/GD32H73x_75x/Source/*.c"` | 匹配该设备 CMSIS `Source` 目录下的 C 文件，例如系统初始化实现。 |
| 111 | `)` | 结束该组文件匹配参数。 |
| 112 | `list(REVERSE SOURCE_GLOB_3)` | 反转 CMSIS 设备源文件列表的顺序。 |
| 113 | `list(APPEND SOURCES ${SOURCE_GLOB_3})` | 将 CMSIS 设备源文件追加到总源文件列表。 |
| 115 | `# ==== ... END sources ...` | 自动生成的源文件收集区结束。 |
| 117 | `# ---- [mcudeva:user] BEGIN sources ...` | 用户自定义源文件区开始。 |
| 118 | `# 可在此增删源文件...` | 示例说明可把额外源码加入或从列表移除；当前只是注释。 |
| 119 | `# ---- [mcudeva:user] END sources ----` | 用户自定义源文件区结束。 |

## 6. 可执行目标（第 121–134 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 121 | `# ==== [mcudeva:auto] BEGIN target ...` | 可执行目标自动配置区开始。 |
| 122 | `set(TARGET_ELF ${PROJECT_NAME}.elf)` | 设置目标文件名；结合项目名后得到 `my-gd32-project.elf`。 |
| 124 | `add_executable(${TARGET_ELF}` | 创建可执行链接目标，目标名为 `${TARGET_ELF}`。对于裸机工程，该目标是链接后的 ELF 固件文件。 |
| 125 | `${SOURCES}` | 将前面收集的应用、启动、外设库和 CMSIS 源文件加入该目标。 |
| 126 | `)` | 结束 `add_executable()` 参数列表。 |
| 128 | `target_include_directories(${TARGET_ELF} PRIVATE ${INC_DIRS})` | 将 `INC_DIRS` 中的目录作为该目标编译时的头文件搜索路径；`PRIVATE` 表示这些目录只供本目标使用，不向其他目标传播。 |
| 130 | `# ==== ... END target ...` | 自动生成的目标配置区结束。 |
| 132 | `# ---- [mcudeva:user] BEGIN target ...` | 用户自定义目标配置区开始。 |
| 133 | `# 可在此写 target_* 命令...` | 示例说明可在此添加目标属性或链接库；当前只是注释。 |
| 134 | `# ---- [mcudeva:user] END target ----` | 用户自定义目标配置区结束。 |

## 7. 构建后生成文件（第 136–155 行）

| 行号 | 内容 | 说明 |
| --- | --- | --- |
| 136 | `# ==== [mcudeva:auto] BEGIN post-build ...` | 构建后处理自动区开始。 |
| 137 | `# 构建后处理` | 对下面命令的注释。 |
| 138 | `set(TARGET_HEX ${PROJECT_NAME}.hex)` | 设置 Intel HEX 输出名 `my-gd32-project.hex`。 |
| 139 | `set(TARGET_BIN ${PROJECT_NAME}.bin)` | 设置裸二进制输出名 `my-gd32-project.bin`。 |
| 140 | `set(TARGET_LST ${PROJECT_NAME}.lst)` | 设置反汇编/源码列表输出名 `my-gd32-project.lst`。 |
| 142 | `add_custom_command(TARGET ${TARGET_ELF} POST_BUILD` | 为 ELF 目标添加构建后命令；目标成功链接后执行。 |
| 143 | `COMMAND ${CMAKE_OBJCOPY} -O ihex ...` | 使用工具链提供的 `objcopy` 将 ELF 转换成 Intel HEX 格式，供下载工具使用。 |
| 144 | `COMMAND ${CMAKE_OBJCOPY} -O binary ...` | 使用 `objcopy` 将 ELF 转换为 BIN 裸二进制文件。 |
| 145 | `COMMAND ${CMAKE_OBJDUMP} --source ... --wide` | 使用 `objdump` 生成包含源码、所有头信息、还原后符号名、行号且不截断宽行的反汇编内容。 |
| 146 | `$<TARGET_FILE:${TARGET_ELF}> > ${TARGET_LST}` | `$<TARGET_FILE:...>` 是生成器表达式，展开为 ELF 文件路径；命令意图是将反汇编结果重定向到 `.lst` 文件。 |
| 147 | `COMMAND ${CMAKE_SIZE} --format=berkeley ...` | 调用工具链的 `size`，按 Berkeley 格式打印 ELF 各段大小。 |
| 148 | `COMMENT "Generating ..."` | 构建时显示的进度说明，不影响生成物内容。 |
| 149 | `BYPRODUCTS ...` | 向构建系统声明 HEX、BIN、LST 是该命令生成的副产物，便于构建图跟踪这些文件。 |
| 150 | `)` | 结束 `add_custom_command()`。 |
| 151 | `# ==== ... END post-build ...` | 构建后处理自动区结束。 |
| 153 | `# ---- [mcudeva:user] BEGIN epilogue ...` | 用户自定义收尾区开始。 |
| 154 | `# 可在此追加自定义 target ...` | 提示可在文件末尾添加额外 target 或 `include()`；当前只是注释。 |
| 155 | `# ---- [mcudeva:user] END epilogue ----` | 用户自定义收尾区结束。 |

## 8. 从配置到产物的整体关系

1. CMake 根据工具链和 `project()` 声明配置 C、汇编编译器。
2. 编译参数、宏和 include 路径应用到收集的源文件。
3. `add_executable()` 将应用代码、启动汇编、标准外设库和 CMSIS 系统代码编译并链接为 ELF。
4. 链接阶段用 `-T` 指定 [`gd32h73x_75x_flash.ld`](./ldscripts/gd32h73x_75x_flash.ld)，由脚本安排向量表、代码、数据、堆栈等在 MCU 内存中的位置。
5. ELF 链接成功后，构建后命令生成 HEX、BIN、LST，并打印段大小。

因此，常见的主要产物是：

| 文件 | 用途 |
| --- | --- |
| `my-gd32-project.elf` | 链接后的带符号文件，常用于调试和分析。 |
| `my-gd32-project.hex` | Intel HEX 格式固件。 |
| `my-gd32-project.bin` | BIN 裸二进制固件。 |
| `my-gd32-project.map` | 链接映射，查看符号与内存分布。 |
| `my-gd32-project.lst` | 反汇编及源码行对应列表。 |
