# GD32H73X 75X OSPIM API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_ospim.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h)。
- 实现文件：[gd32h73x_75x_ospim.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c)。

## 函数 API

提取到 9 个顶层函数声明/内联函数。

### `ospim_deinit`

```c
void ospim_deinit(void);
```

**说明：** reset the OSPIM peripheral (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:105](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L105)；[gd32h73x_75x_ospim.c:44](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L44)。

### `ospim_port_sck_config`

```c
void ospim_port_sck_config(uint8_t port, uint32_t sckconfg);
```

**说明：** configurate SCK for port (API_ID(0x0002U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `sckconfg` \\\[in\\\]: enable or disable SCK only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT_SCK_DISABLE: disable SCK
  - 取值/补充：OSPIM_PORT_SCK_ENABLE: enable SCK
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:109](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L109)；[gd32h73x_75x_ospim.c:64](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L64)。

### `ospim_port_sck_source_select`

```c
void ospim_port_sck_source_select(uint8_t port, uint32_t sck_source);
```

**说明：** select source of SCK for port (API_ID(0x0003U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `sck_source` \\\[in\\\]: source of SCK only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_SCK_SOURCE_OSPI0_SCK: the source of SCK is OSPI0_SCK
  - 取值/补充：OSPIM_SCK_SOURCE_OSPI1_SCK: the source of SCK is OSPI1_SCK
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:111](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L111)；[gd32h73x_75x_ospim.c:84](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L84)。

### `ospim_port_csn_config`

```c
void ospim_port_csn_config(uint8_t port, uint32_t csnconfig);
```

**说明：** configurate CSN for port (API_ID(0x0004U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `csnconfig` \\\[in\\\]: enable or disable CSN only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT_CSN_DISABLE: disable CSN
  - 取值/补充：OSPIM_PORT_CSN_ENABLE: enable CSN
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:113](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L113)；[gd32h73x_75x_ospim.c:103](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L103)。

### `ospim_port_csn_source_select`

```c
void ospim_port_csn_source_select(uint8_t port, uint32_t csn_source);
```

**说明：** select source of CSN for port (API_ID(0x0005U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `csn_source` \\\[in\\\]: source of CSN only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_CSN_SOURCE_OSPI0_CSN: the source of CSN is OSPI0_CSN
  - 取值/补充：OSPIM_CSN_SOURCE_OSPI1_CSN: the source of CSN is OSPI1_CSN
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:115](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L115)；[gd32h73x_75x_ospim.c:122](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L122)。

### `ospim_port_io3_0_config`

```c
void ospim_port_io3_0_config(uint8_t port, uint32_t ioconfig);
```

**说明：** configurate IO\\\[3:0\\\] for port (API_ID(0x0006U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `ioconfig` \\\[in\\\]: enable or disable IO\\\[3:0\\\] only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_IO_LOW_DISABLE: disable IO\\\[3:0\\\]
  - 取值/补充：OSPIM_IO_LOW_ENABLE: enable IO\\\[3:0\\\]
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:117](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L117)；[gd32h73x_75x_ospim.c:141](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L141)。

### `ospim_port_io3_0_source_select`

```c
void ospim_port_io3_0_source_select(uint8_t port, uint32_t io_source);
```

**说明：** select source of IO\\\[3:0\\\] for port (API_ID(0x0007U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `io_source` \\\[in\\\]: source of IO\\\[3:0\\\] only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_SRCPLIO_OSPI0_IO_LOW: select OSPI0_IO\\\[3:0\\\]
  - 取值/补充：OSPIM_SRCPLIO_OSPI0_IO_HIGH: select OSPI0_IO\\\[7:4\\\]
  - 取值/补充：OSPIM_SRCPLIO_OSPI1_IO_LOW: select OSPI1_IO\\\[3:0\\\]
  - 取值/补充：OSPIM_SRCPLIO_OSPI1_IO_HIGH: select OSPI1_IO\\\[7:4\\\]
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:119](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L119)；[gd32h73x_75x_ospim.c:162](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L162)。

### `ospim_port_io7_4_config`

```c
void ospim_port_io7_4_config(uint8_t port, uint32_t ioconfig);
```

**说明：** configurate IO\\\[7:4\\\] for port (API_ID(0x0008U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `ioconfig` \\\[in\\\]: enable or disable IO\\\[7:4\\\] only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_IO_HIGH_DISABLE: disable IO\\\[7:4\\\]
  - 取值/补充：OSPIM_IO_HIGH_ENABLE: enable IO\\\[7:4\\\]
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:121](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L121)；[gd32h73x_75x_ospim.c:181](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L181)。

### `ospim_port_io7_4_source_select`

```c
void ospim_port_io7_4_source_select(uint8_t port, uint32_t io_source);
```

**说明：** select source of IO\\\[7:4\\\] for port (API_ID(0x0009U))
**参数：**
- `port` \\\[in\\\]: number of port only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_PORT0: port 0
  - 取值/补充：OSPIM_PORT1: port 1
- `io_source` \\\[in\\\]: source of IO\\\[7:4\\\] only one parameter can be selected which is shown as below:
  - 取值/补充：OSPIM_SRCPHIO_OSPI0_IO_LOW: select OSPI0_IO\\\[3:0\\\]
  - 取值/补充：OSPIM_SRCPHIO_OSPI0_IO_HIGH: select OSPI0_IO\\\[7:4\\\]
  - 取值/补充：OSPIM_SRCPHIO_OSPI1_IO_LOW: select OSPI1_IO\\\[3:0\\\]
  - 取值/补充：OSPIM_SRCPHIO_OSPI1_IO_HIGH: select OSPI1_IO\\\[7:4\\\]
**返回值：**
- none

定义位置：[gd32h73x_75x_ospim.h:123](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L123)；[gd32h73x_75x_ospim.c:202](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_ospim.c#L202)。

## 宏、寄存器与常量

共 35 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `OSPIM` | `OSPM_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L41) |
| `OSPIM_PCFG0` | `REG32(OSPIM + 0x00000004U)` | OSPI I/O manager port configuration register 0 | \[43\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L43) |
| `OSPIM_PCFG1` | `REG32(OSPIM + 0x00000008U)` | OSPI I/O manager port configuration register 1 | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L44) |
| `OSPIM_PCFG_SCKEN` | `BIT(0)` | enable for sck of port n | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L47) |
| `OSPIM_PCFG_SRCPCK` | `BIT(1)` | source selection for sck of port n | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L48) |
| `OSPIM_PCFG_NCSEN` | `BIT(8)` | enable for csn of port n | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L49) |
| `OSPIM_PCFG_SRCPCS` | `BIT(9)` | source selection for csn of port n | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L50) |
| `OSPIM_PCFG_POLEN` | `BIT(16)` | enable for IO\\\[3:0\\\] of port n | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L51) |
| `OSPIM_PCFG_SRCPLIO` | `BITS(17,18)` | source selection for IO\\\[3:0\\\] of port n | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L52) |
| `OSPIM_PCFG_POHEN` | `BIT(24)` | enable for IO\\\[7:4\\\] of port n | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L53) |
| `OSPIM_PCFG_SRCPHIO` | `BITS(25,26)` | source selection for IO\\\[7:4\\\] of port n | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L54) |
| `OSPIM_PCFG(regval)` | `REG32(OSPIM + 0x4U * ((regval) + 1U))` | the address of OSPI manager port configuration register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L59) |
| `OSPIM_PORT0` | `0x00U` | OSPI manager port 0 | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L62) |
| `OSPIM_PORT1` | `0x01U` | OSPI manager port 1 | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L63) |
| `OSPIM_PORT_SCK_DISABLE` | `0x00000000U` | disable SCK of port | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L66) |
| `OSPIM_PORT_SCK_ENABLE` | `OSPIM_PCFG_SCKEN` | disable SCK of port | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L67) |
| `OSPIM_SCK_SOURCE_OSPI0_SCK` | `0x00000000U` | the source of SCK is OSPI0_SCK | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L70) |
| `OSPIM_SCK_SOURCE_OSPI1_SCK` | `OSPIM_PCFG_SRCPCK` | the source of SCK is OSPI1_SCK | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L71) |
| `OSPIM_PORT_CSN_DISABLE` | `0x00000000U` | disable CSN of port | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L74) |
| `OSPIM_PORT_CSN_ENABLE` | `OSPIM_PCFG_NCSEN` | enable CSN of port | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L75) |
| `OSPIM_CSN_SOURCE_OSPI0_CSN` | `0x00000000U` | the source of CSN is OSPI0_CSN | \[78\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L78) |
| `OSPIM_CSN_SOURCE_OSPI1_CSN` | `OSPIM_PCFG_SRCPCS` | the source of CSN is OSPI1_CSN | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L79) |
| `OSPIM_IO_LOW_DISABLE` | `0x00000000U` | disable IO\\\[3:0\\\] of port | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L82) |
| `OSPIM_IO_LOW_ENABLE` | `OSPIM_PCFG_POLEN` | enable IO\\\[3:0\\\] of port | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L83) |
| `OSPIM_SRCPLIO(regval)` | `(BITS(17,18) & ((uint32_t)(regval) << 17U))` | — | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L86) |
| `OSPIM_SRCPLIO_OSPI0_IO_LOW` | `OSPIM_SRCPLIO(0)` | select OSPI0_IO\\\[3:0\\\] in non-multiplexed mode, and select multiplexed IO\\\[3:0\\\] in multiplex mode | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L87) |
| `OSPIM_SRCPLIO_OSPI0_IO_HIGH` | `OSPIM_SRCPLIO(1)` | select OSPI0_IO\\\[7:4\\\] in non-multiplexed mode, and select multiplexed IO\\\[7:4\\\] in multiplex mode | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L88) |
| `OSPIM_SRCPLIO_OSPI1_IO_LOW` | `OSPIM_SRCPLIO(2)` | select OSPI1_IO\\\[3:0\\\], only valied in non-multiplexed mode | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L89) |
| `OSPIM_SRCPLIO_OSPI1_IO_HIGH` | `OSPIM_SRCPLIO(3)` | select OSPI1_IO\\\[7:4\\\], only valied in non-multiplexed mode | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L90) |
| `OSPIM_IO_HIGH_DISABLE` | `0x00000000U` | disable IO\\\[7:4\\\] of port | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L93) |
| `OSPIM_IO_HIGH_ENABLE` | `OSPIM_PCFG_POHEN` | enable IO\\\[7:4\\\] of port | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L94) |
| `OSPIM_SRCPHIO(regval)` | `(BITS(25,26) & ((uint32_t)(regval) << 25U))` | — | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L97) |
| `OSPIM_SRCPHIO_OSPI0_IO_LOW` | `OSPIM_SRCPHIO(0)` | select OSPI0_IO\\\[3:0\\\] in non-multiplexed mode, and select multiplexed IO\\\[3:0\\\] in multiplex mode | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L98) |
| `OSPIM_SRCPHIO_OSPI0_IO_HIGH` | `OSPIM_SRCPHIO(1)` | select OSPI0_IO\\\[7:4\\\] in non-multiplexed mode, and select multiplexed IO\\\[7:4\\\] in multiplex mode | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L99) |
| `OSPIM_SRCPHIO_OSPI1_IO_LOW` | `OSPIM_SRCPHIO(2)` | select OSPI1_IO\\\[3:0\\\], only valied in non-multiplexed mode | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L100) |
| `OSPIM_SRCPHIO_OSPI1_IO_HIGH` | `OSPIM_SRCPHIO(3)` | select OSPI1_IO\\\[7:4\\\], only valied in non-multiplexed mode | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_ospim.h#L101) |

## 类型定义

共 0 个 typedef 声明。

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
