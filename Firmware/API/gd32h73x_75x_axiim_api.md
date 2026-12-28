# GD32H73X 75X AXIIM API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_axiim.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 0 个顶层函数声明/内联函数。

## 宏、寄存器与常量

共 94 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `AXIIM_BASE` | `((uint32_t)0x51000000U)` | AXI interconnect matrix base address | [41](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L41) |
| `AXIIM` | `AXIIM_BASE` | AXI interconnect matrix definition | [42](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L42) |
| `AXI_PERIPH_ID4` | `REG32(AXIIM + 0x00001FD0U)` | AXI peripheral ID4 register | [45](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L45) |
| `AXI_PERIPH_ID0` | `REG32(AXIIM + 0x00001FE0U)` | AXI peripheral ID0 register | [46](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L46) |
| `AXI_PERIPH_ID1` | `REG32(AXIIM + 0x00001FE4U)` | AXI peripheral ID1 register | [47](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L47) |
| `AXI_PERIPH_ID2` | `REG32(AXIIM + 0x00001FE8U)` | AXI peripheral ID2 register | [48](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L48) |
| `AXI_PERIPH_ID3` | `REG32(AXIIM + 0x00001FECU)` | AXI peripheral ID3 register | [49](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L49) |
| `AXI_COMP_ID0` | `REG32(AXIIM + 0x00001FF0U)` | AXI component ID0 register | [51](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L51) |
| `AXI_COMP_ID1` | `REG32(AXIIM + 0x00001FF4U)` | AXI component ID1 register | [52](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L52) |
| `AXI_COMP_ID2` | `REG32(AXIIM + 0x00001FF8U)` | AXI component ID2 register | [53](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L53) |
| `AXI_COMP_ID3` | `REG32(AXIIM + 0x00001FFCU)` | AXI component ID3 register | [54](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L54) |
| `AXI_MPXBM_ISS_CTL(mportx)` | `REG32(AXIIM + 0x00002008U + 0x00001000U * (mportx))` | AXI master port x bus matrix issuing functionality control register | [56](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L56) |
| `AXI_MP0BM_ISS_CTL` | `REG32(AXIIM + 0x00002008U)` | AXI master port 0 bus matrix issuing functionality control register | [57](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L57) |
| `AXI_MP1BM_ISS_CTL` | `REG32(AXIIM + 0x00003008U)` | AXI master port 1 bus matrix issuing functionality control register | [58](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L58) |
| `AXI_MP2BM_ISS_CTL` | `REG32(AXIIM + 0x00004008U)` | AXI master port 2 bus matrix issuing functionality control register | [59](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L59) |
| `AXI_MP3BM_ISS_CTL` | `REG32(AXIIM + 0x00005008U)` | AXI master port 3 bus matrix issuing functionality control register | [60](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L60) |
| `AXI_MP4BM_ISS_CTL` | `REG32(AXIIM + 0x00006008U)` | AXI master port 4 bus matrix issuing functionality control register | [61](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L61) |
| `AXI_MP5BM_ISS_CTL` | `REG32(AXIIM + 0x00007008U)` | AXI master port 5 bus matrix issuing functionality control register | [62](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L62) |
| `AXI_MP6BM_ISS_CTL` | `REG32(AXIIM + 0x00008008U)` | AXI master port 6 bus matrix issuing functionality control register | [63](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L63) |
| `AXI_MP7BM_ISS_CTL` | `REG32(AXIIM + 0x00009008U)` | AXI master port 7 bus matrix issuing functionality control register | [64](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L64) |
| `AXI_MPXBM_CTL(mportx)` | `REG32(AXIIM + 0x00002024U + 0x00001000U * (mportx))` | AXI master port x bus matrix functionality control register | [66](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L66) |
| `AXI_MP0BM_CTL` | `REG32(AXIIM + 0x00002024U)` | AXI master port 0 bus matrix functionality control register | [67](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L67) |
| `AXI_MP1BM_CTL` | `REG32(AXIIM + 0x00003024U)` | AXI master port 1 bus matrix functionality control register | [68](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L68) |
| `AXI_MP6BM_CTL` | `REG32(AXIIM + 0x00008024U)` | AXI master port 6 bus matrix functionality control register | [69](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L69) |
| `AXI_MP7BM_CTL` | `REG32(AXIIM + 0x00009024U)` | AXI master port 7 bus matrix functionality control register | [70](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L70) |
| `AXI_MPX_LB_CTL(mportx)` | `REG32(AXIIM + 0x0000202CU + 0x00001000U * (mportx))` | AXI master port x long burst functionality control register | [72](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L72) |
| `AXI_MP0_LB_CTL` | `REG32(AXIIM + 0x0000202CU)` | AXI master port 0 long burst functionality control register | [73](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L73) |
| `AXI_MP1_LB_CTL` | `REG32(AXIIM + 0x0000302CU)` | AXI master port 1 long burst functionality control register | [74](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L74) |
| `AXI_MPX_ISS_CTL(mportx)` | `REG32(AXIIM + 0x00002108U + 0x00001000U * (mportx))` | AXI master port x issuing functionality control register | [76](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L76) |
| `AXI_MP0_ISS_CTL` | `REG32(AXIIM + 0x00002108U)` | AXI master port 0 issuing functionality control register | [77](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L77) |
| `AXI_MP1_ISS_CTL` | `REG32(AXIIM + 0x00003108U)` | AXI master port 1 issuing functionality control register | [78](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L78) |
| `AXI_MP6_ISS_CTL` | `REG32(AXIIM + 0x00008108U)` | AXI master port 6 issuing functionality control register | [79](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L79) |
| `AXI_MP7_ISS_CTL` | `REG32(AXIIM + 0x00009108U)` | AXI master port 7 issuing functionality control register | [80](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L80) |
| `AXI_SPX_CTL(sportx)` | `REG32(AXIIM + 0x00042024U + 0x00001000U * (sportx))` | AXI slave port x functionality control register | [82](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L82) |
| `AXI_SP0_CTL` | `REG32(AXIIM + 0x00042024U)` | AXI slave port 0 functionality control register | [83](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L83) |
| `AXI_SP2_CTL` | `REG32(AXIIM + 0x00044024U)` | AXI slave port 2 functionality control register | [84](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L84) |
| `AXI_SPX_AHBISS_CTL(sportx)` | `REG32(AXIIM + 0x00042028U + 0x00001000U * (sportx))` | AXI slave port x AHB issuing functionality control register | [86](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L86) |
| `AXI_SP0_AHBISS_CTL` | `REG32(AXIIM + 0x00042028U)` | AXI slave port 0 AHB issuing functionality control register | [87](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L87) |
| `AXI_SP2_AHBISS_CTL` | `REG32(AXIIM + 0x00044028U)` | AXI slave port 2 AHB issuing functionality control register | [88](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L88) |
| `AXI_SPX_RDQOS_CTL(sportx)` | `REG32(AXIIM + 0x00042100U + 0x00001000U * (sportx))` | AXI slave port x read QOS control register | [91](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L91) |
| `AXI_SPX_WRQOS_CTL(sportx)` | `REG32(AXIIM + 0x00042104U + 0x00001000U * (sportx))` | AXI slave port x write QOS control register | [92](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L92) |
| `AXI_SPX_ISS_CTL(sportx)` | `REG32(AXIIM + 0x00042108U + 0x00001000U * (sportx))` | AXI slave port x issuing functionality control register | [93](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L93) |
| `AXI_PERIPH_ID4_JEP106CCODE` | `BITS(0,3)` | JEP106 continuation code | [95](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L95) |
| `AXI_PERIPH_ID4_4KBCNT` | `BITS(4,7)` | register file size | [96](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L96) |
| `AXI_PERIPH_ID0_PARTNUM` | `BITS(0,7)` | part number bit\[7:0\] | [98](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L98) |
| `AXI_PERIPH_ID1_PARTNUM` | `BITS(0,3)` | part number bit\[11:8\] | [100](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L100) |
| `AXI_PERIPH_ID1_JEP106ID` | `BITS(4,7)` | JEP106 identity\[3:0\] | [101](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L101) |
| `AXI_PERIPH_ID2_JEP106ID` | `BITS(0,2)` | JEP106 identity\[6:4\] | [103](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L103) |
| `AXI_PERIPH_ID2_JEP106CF` | `BIT(3)` | JEP106 code flag | [104](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L104) |
| `AXI_PERIPH_ID2_PARTREV` | `BITS(4,7)` | part revision | [105](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L105) |
| `AXI_PERIPH_ID3_CUSTMOD` | `BITS(0,3)` | customer modification\[3:0\] | [107](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L107) |
| `AXI_PERIPH_ID3_CUSTREV` | `BITS(4,7)` | customer version | [108](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L108) |
| `AXI_COMP_ID0_PREAMB` | `BITS(0,7)` | preamble bits\[7:0\] | [110](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L110) |
| `AXI_COMP_ID1_PREAMB` | `BITS(0,3)` | preamble bits\[11:8\] | [112](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L112) |
| `AXI_COMP_ID1_CLASS` | `BITS(4,7)` | component class | [113](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L113) |
| `AXI_COMP_ID2_PREAMB` | `BITS(0,7)` | preamble bits\[19:12\] | [115](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L115) |
| `AXI_COMP_ID3_PREAMB` | `BITS(0,7)` | preamble bits\[27:20\] | [117](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L117) |
| `AXI_MPXBM_ISS_CTL_RD_ISSOV` | `BIT(0)` | override target read issuing function | [119](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L119) |
| `AXI_MPXBM_ISS_CTL_WR_ISSOV` | `BIT(1)` | override target write issuing function | [120](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L120) |
| `AXI_MPXBM_CTL_BPDIS` | `BIT(0)` | beats packing function disable configure | [122](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L122) |
| `AXI_MPX_LB_CTL_LBEN` | `BIT(0)` | control long burst function | [124](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L124) |
| `AXI_MPX_ISS_CTL_RD_ISSOV` | `BIT(0)` | override AMIB read issuing function | [126](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L126) |
| `AXI_MPX_ISS_CTL_WR_ISSOV` | `BIT(1)` | override AMIB write issuing function | [127](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L127) |
| `AXI_SPX_CTL_TRANSALT` | `BIT(0)` | slave port transaction alteration configure bit | [129](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L129) |
| `AXI_SPX_AHBISS_CTL_WR_AHB_ISSOV` | `BIT(0)` | converts AHB-Lite write transaction to single beat AXI transaction | [131](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L131) |
| `AXI_SPX_AHBISS_CTL_RD_AHB_ISSOV` | `BIT(1)` | converts AHB-Lite read transaction to single beat AXI transaction | [132](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L132) |
| `AXI_SPX_RDQOS_CTL_RDQOS` | `BITS(0,3)` | slave port read channel QoS configure bits | [134](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L134) |
| `AXI_SPX_WRQOS_CTL_WRQOS` | `BITS(0,3)` | slave port write channel QoS configure bits | [136](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L136) |
| `AXI_SPX_ISS_CTL_RD_ISSOV` | `BIT(0)` | slave port override ASIB read issuing control bit | [138](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L138) |
| `AXI_SPX_ISS_CTL_WR_ISSOV` | `BIT(1)` | slave port override ASIB write issuing control bit | [139](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L139) |
| `__AXI_MPXBM_READ_ISSOV_ENABLE(mportx)` | `{AXI_MPXBM_ISS_CTL(mportx) \|= AXI_MPXBM_ISS_CTL_RD_ISSOV}` | — | [166](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L166) |
| `__AXI_MPXBM_READ_ISSOV_DISABLE(mportx)` | `{AXI_MPXBM_ISS_CTL(mportx) &= ~AXI_MPXBM_ISS_CTL_RD_ISSOV}` | — | [168](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L168) |
| `__AXI_MPXBM_WRITE_ISSOV_ENABLE(mportx)` | `{AXI_MPXBM_ISS_CTL(mportx) \|= AXI_MPXBM_ISS_CTL_WR_ISSOV}` | — | [171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L171) |
| `__AXI_MPXBM_WRITE_ISSOV_DISABLE(mportx)` | `{AXI_MPXBM_ISS_CTL(mportx) &= ~AXI_MPXBM_ISS_CTL_WR_ISSOV}` | — | [173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L173) |
| `__AXI_MPXBM_BEATS_PACKING_ENABLE(mportx)` | `{AXI_MPXBM_CTL(mportx) &= ~AXI_MPXBM_CTL_BPDIS}` | — | [176](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L176) |
| `__AXI_MPXBM_BEATS_PACKING_DISABLE(mportx)` | `{AXI_MPXBM_CTL(mportx) \|= AXI_MPXBM_CTL_BPDIS}` | — | [178](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L178) |
| `__AXI_MPX_LONG_BURST_ENABLE(mportx)` | `{AXI_MPX_LB_CTL(mportx) \|= AXI_MPX_LB_CTL_LBEN}` | — | [181](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L181) |
| `__AXI_MPX_LONG_BURST_DISABLE(mportx)` | `{AXI_MPX_LB_CTL(mportx) &= ~AXI_MPX_LB_CTL_LBEN}` | — | [183](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L183) |
| `__AXI_MPX_READ_ISSOV_ENABLE(mportx)` | `{AXI_MPX_ISS_CTL(mportx) \|= AXI_MPX_ISS_CTL_RD_ISSOV}` | — | [186](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L186) |
| `__AXI_MPX_READ_ISSOV_DISABLE(mportx)` | `{AXI_MPX_ISS_CTL(mportx) &= ~AXI_MPX_ISS_CTL_RD_ISSOV}` | — | [188](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L188) |
| `__AXI_MPX_WRITE_ISSOV_ENABLE(mportx)` | `{AXI_MPX_ISS_CTL(mportx) \|= AXI_MPX_ISS_CTL_WR_ISSOV}` | — | [191](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L191) |
| `__AXI_MPX_WRITE_ISSOV_DISABLE(mportx)` | `{AXI_MPX_ISS_CTL(mportx) &= ~AXI_MPX_ISS_CTL_WR_ISSOV}` | — | [193](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L193) |
| `__AXI_SPX_TRANSACTION_ALTER_ENABLE(sportx)` | `{AXI_SPX_CTL(sportx) \|= AXI_SPX_CTL_TRANSALT}` | — | [196](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L196) |
| `__AXI_SPX_TRANSACTION_ALTER_DISABLE(sportx)` | `{AXI_SPX_CTL(sportx) &= ~AXI_SPX_CTL_TRANSALT}` | — | [198](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L198) |
| `__AXI_SPX_CONVERT_AHB_WR_TO_SINGLE_BEAT_TRANS_ENABLE(sportx)` | `{AXI_SPX_AHBISS_CTL(sportx) \|= AXI_SPX_AHBISS_CTL_WR_AHB_ISSOV}` | — | [201](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L201) |
| `__AXI_SPX_CONVERT_AHB_WR_TO_SINGLE_BEAT_TRANS_DISABLE(sportx)` | `{AXI_SPX_AHBISS_CTL(sportx) &= ~AXI_SPX_AHBISS_CTL_WR_AHB_ISSOV}` | — | [203](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L203) |
| `__AXI_SPX_CONVERT_AHB_RD_TO_SINGLE_BEAT_TRANS_ENABLE(sportx)` | `{AXI_SPX_AHBISS_CTL(sportx) \|= AXI_SPX_AHBISS_CTL_RD_AHB_ISSOV}` | — | [206](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L206) |
| `__AXI_SPX_CONVERT_AHB_RD_TO_SINGLE_BEAT_TRANS_DISABLE(sportx)` | `{AXI_SPX_AHBISS_CTL(sportx) &= ~AXI_SPX_AHBISS_CTL_RD_AHB_ISSOV}` | — | [208](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L208) |
| `__AXI_SPX_READ_QOS_SET(sportx, priority)` | `{AXI_SPX_RDQOS_CTL(sportx) \|= ( (priority) & AXI_SPX_RDQOS_CTL_RDQOS)}` | — | [211](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L211) |
| `__AXI_SPX_WRITE_QOS_SET(sportx, priority)` | `{AXI_SPX_WRQOS_CTL(sportx) \|= ( (priority) & AXI_SPX_WRQOS_CTL_WRQOS)}` | — | [214](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L214) |
| `__AXI_SPX_READ_ISSOV_ENABLE(sportx)` | `{AXI_SPX_ISS_CTL(sportx) \|= AXI_SPX_ISS_CTL_RD_ISSOV}` | — | [217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L217) |
| `__AXI_SPX_READ_ISSOV_DISABLE(sportx)` | `{AXI_SPX_ISS_CTL(sportx) &= ~AXI_SPX_ISS_CTL_RD_ISSOV}` | — | [219](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L219) |
| `__AXI_SPX_WRITE_ISSOV_ENABLE(sportx)` | `{AXI_SPX_ISS_CTL(sportx) \|= AXI_SPX_ISS_CTL_WD_ISSOV}` | — | [222](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L222) |
| `__AXI_SPX_WRITE_ISSOV_DISABLE(sportx)` | `{AXI_SPX_ISS_CTL(sportx) &= ~AXI_SPX_ISS_CTL_WD_ISSOV}` | — | [224](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_axiim.h#L224) |

## 类型定义

共 2 个 typedef 声明。

### 142 行

```c
typedef enum 
{
    MASTER_PORT0 = 0U,                                   /*!< AXI master port 0 */
    MASTER_PORT1,                                        /*!< AXI master port 1 */
    MASTER_PORT2,                                        /*!< AXI master port 2 */
    MASTER_PORT3,                                        /*!< AXI master port 3 */
    MASTER_PORT4,                                        /*!< AXI master port 4 */
    MASTER_PORT5,                                        /*!< AXI master port 5 */
    MASTER_PORT6,                                        /*!< AXI master port 6 */
    MASTER_PORT7                                         /*!< AXI master port 7 */
} master_port_enum;
```

### 155 行

```c
typedef enum 
{
    SLAVE_PORT0 = 0U,                                    /*!< AXI slave port 0 */
    SLAVE_PORT1,                                         /*!< AXI slave port 1 */
    SLAVE_PORT2,                                         /*!< AXI slave port 2 */
    SLAVE_PORT3,                                         /*!< AXI slave port 3 */
    SLAVE_PORT4,                                         /*!< AXI slave port 4 */
    SLAVE_PORT5                                          /*!< AXI slave port 5 */
} slave_port_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
