# GD32H73X 75X TRNG API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_trng.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h)。
- 实现文件：[gd32h73x_75x_trng.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c)。

## 函数 API

提取到 29 个顶层函数声明/内联函数。

### `trng_deinit`

```c
void trng_deinit(void);
```

**说明：** deinitialize the TRNG (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:156](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L156)；[gd32h73x_75x_trng.c:43](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L43)。

### `trng_enable`

```c
void trng_enable(void);
```

**说明：** enable the TRNG interface (API_ID(0x0002U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:158](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L158)；[gd32h73x_75x_trng.c:55](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L55)。

### `trng_disable`

```c
void trng_disable(void);
```

**说明：** disable the TRNG interface (API_ID(0x0003U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:160](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L160)；[gd32h73x_75x_trng.c:69](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L69)。

### `trng_lock`

```c
void trng_lock(void);
```

**说明：** lock the TRNG control bits (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:162](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L162)；[gd32h73x_75x_trng.c:80](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L80)。

### `trng_mode_config`

```c
void trng_mode_config(trng_modsel_enum mode_select);
```

**说明：** configure TRNG working mode (API_ID(0x0005U))
**参数：**
- `mode_select` \\[in\\]: the TRNG working mode only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_MODSEL_LFSR: TRNG working in LFSR mode
  - 取值/补充：TRNG_MODSEL_NIST: TRNG working in NIST mode
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:164](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L164)；[gd32h73x_75x_trng.c:94](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L94)。

### `trng_postprocessing_enable`

```c
void trng_postprocessing_enable(void);
```

**说明：** enable the TRNG post-processing module (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:166](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L166)；[gd32h73x_75x_trng.c:109](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L109)。

### `trng_postprocessing_disable`

```c
void trng_postprocessing_disable(void);
```

**说明：** disable the TRNG post-processing module (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:168](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L168)；[gd32h73x_75x_trng.c:120](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L120)。

### `trng_conditioning_enable`

```c
void trng_conditioning_enable(void);
```

**说明：** enable the TRNG conditioning module (API_ID(0x0008U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:170](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L170)；[gd32h73x_75x_trng.c:131](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L131)。

### `trng_conditioning_disable`

```c
void trng_conditioning_disable(void);
```

**说明：** disable the TRNG conditioning module (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:172](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L172)；[gd32h73x_75x_trng.c:142](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L142)。

### `trng_conditioning_input_bitwidth`

```c
void trng_conditioning_input_bitwidth(trng_inmod_enum input_bitwidth);
```

**说明：** configure TRNG conditioning module input bitwidth (API_ID(0x000AU))
**参数：**
- `input_bitwidth` \\[in\\]: the input bit width only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_INMOD_256BIT: conditioning module input bitwidth 256bits
  - 取值/补充：TRNG_INMOD_440BIT: conditioning module input bitwidth 440bits
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:174](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L174)；[gd32h73x_75x_trng.c:156](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L156)。

### `trng_conditioning_output_bitwidth`

```c
void trng_conditioning_output_bitwidth(trng_outmod_enum output_bitwidth);
```

**说明：** configure TRNG conditioning module output bitwidth (API_ID(0x000BU))
**参数：**
- `output_bitwidth` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_OUTMOD_128BIT: conditioning module output bitwidth 128bits
  - 取值/补充：TRNG_OUTMOD_256BIT: conditioning module output bitwidth 256bits
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:176](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L176)；[gd32h73x_75x_trng.c:174](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L174)。

### `trng_replace_test_enable`

```c
void trng_replace_test_enable(void);
```

**说明：** enable TRNG replace test (API_ID(0x000CU))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:178](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L178)；[gd32h73x_75x_trng.c:189](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L189)。

### `trng_replace_test_disable`

```c
void trng_replace_test_disable(void);
```

**说明：** disable TRNG replace test (API_ID(0x000DU))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:180](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L180)；[gd32h73x_75x_trng.c:200](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L200)。

### `trng_hash_init_enable`

```c
void trng_hash_init_enable(void);
```

**说明：** enable hash algorithm init when conditioning module enabled (API_ID(0x000EU))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:182](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L182)；[gd32h73x_75x_trng.c:211](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L211)。

### `trng_hash_init_disable`

```c
void trng_hash_init_disable(void);
```

**说明：** disable hash algorithm init when conditioning module enabled (API_ID(0x000FU))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:184](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L184)；[gd32h73x_75x_trng.c:222](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L222)。

### `trng_powermode_config`

```c
void trng_powermode_config(uint32_t powermode);
```

**说明：** configure TRNG analog power mode (API_ID(0x0010U))
**参数：**
- `powermode` \\[in\\]: the power mode selection only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_NR_ULTRALOW: TRNG analog power mode ultralow
  - 取值/补充：TRNG_NR_LOW:      TRNG analog power mode low
  - 取值/补充：TRNG_NR_MEDIUM:   TRNG analog power mode medium
  - 取值/补充：TRNG_NR_HIGH:     TRNG analog power mode high
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:186](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L186)；[gd32h73x_75x_trng.c:238](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L238)。

### `trng_clockdiv_config`

```c
void trng_clockdiv_config(uint32_t clkdiv);
```

**说明：** configure TRNG clock divider (API_ID(0x0011U))
**参数：**
- `clkdiv` \\[in\\]: TRNG clock divider only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_CLK_DIVx (x=1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768)
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:188](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L188)；[gd32h73x_75x_trng.c:255](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L255)。

### `trng_clockerror_detection_enable`

```c
void trng_clockerror_detection_enable(void);
```

**说明：** enable the TRNG clock error detection (API_ID(0x0012U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:190](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L190)；[gd32h73x_75x_trng.c:270](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L270)。

### `trng_clockerror_detection_disable`

```c
void trng_clockerror_detection_disable(void);
```

**说明：** disable the TRNG clock error detection (API_ID(0x0013U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:192](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L192)；[gd32h73x_75x_trng.c:281](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L281)。

### `trng_get_true_random_data`

```c
uint32_t trng_get_true_random_data(void);
```

**说明：** get the true random data (API_ID(0x0014U))
**返回值：**
- the generated random data

定义位置：[gd32h73x_75x_trng.h:194](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L194)；[gd32h73x_75x_trng.c:292](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L292)。

### `trng_conditioning_reset_enable`

```c
void trng_conditioning_reset_enable(void);
```

**说明：** enable the conditioning logic reset (API_ID(0x0015U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:198](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L198)；[gd32h73x_75x_trng.c:303](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L303)。

### `trng_conditioning_reset_disable`

```c
void trng_conditioning_reset_disable(void);
```

**说明：** disable the conditioning logic reset (API_ID(0x0016U))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:200](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L200)；[gd32h73x_75x_trng.c:314](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L314)。

### `trng_conditioning_algo_config`

```c
void trng_conditioning_algo_config(uint32_t module_algo);
```

**说明：** configure the conditioning module hash algorithm (API_ID(0x0017U))
**参数：**
- `module_algo` \\[in\\]: module hash algorithm only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_ALGO_SHA1:   TRNG conditioning module hash SHA1
  - 取值/补充：TRNG_ALGO_MD5:    TRNG conditioning module hash MD5
  - 取值/补充：TRNG_ALGO_SHA224: TRNG conditioning module hash SHA224
  - 取值/补充：TRNG_ALGO_SHA256: TRNG conditioning module hash SHA256
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:202](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L202)；[gd32h73x_75x_trng.c:330](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L330)。

### `trng_health_tests_config`

```c
void trng_health_tests_config(uint32_t adpo_threshold, uint8_t rep_threshold);
```

**说明：** configure health tests default value (API_ID(0x0018U))
**参数：**
- `adpo_threshold` \\[in\\]: adaptive proportion test threshold value
- `rep_threshold` \\[in\\]: repetitive (00/11) test threshold value
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:204](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L204)；[gd32h73x_75x_trng.c:346](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L346)。

### `trng_flag_get`

```c
FlagStatus trng_flag_get(trng_flag_enum flag);
```

**说明：** get the TRNG status flags (API_ID(0x0019U))
**参数：**
- `flag` \\[in\\]: TRNG status flag, refer to trng_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_FLAG_DRDY: random data ready status
  - 取值/补充：TRNG_FLAG_CECS: clock error current status
  - 取值/补充：TRNG_FLAG_SECS: seed error current status
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_trng.h:208](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L208)；[gd32h73x_75x_trng.c:365](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L365)。

### `trng_interrupt_enable`

```c
void trng_interrupt_enable(void);
```

**说明：** enable the TRNG interrupt (API_ID(0x001AU))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:210](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L210)；[gd32h73x_75x_trng.c:384](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L384)。

### `trng_interrupt_disable`

```c
void trng_interrupt_disable(void);
```

**说明：** disable the TRNG interrupt (API_ID(0x001BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:212](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L212)；[gd32h73x_75x_trng.c:395](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L395)。

### `trng_interrupt_flag_get`

```c
FlagStatus trng_interrupt_flag_get(trng_int_flag_enum int_flag);
```

**说明：** get the TRNG interrupt flags (API_ID(0x001CU))
**参数：**
- `int_flag` \\[in\\]: TRNG interrupt flag, refer to trng_int_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_INT_FLAG_CEIF: clock error interrupt flag
  - 取值/补充：TRNG_INT_FLAG_SEIF: seed error interrupt flag
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_trng.h:214](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L214)；[gd32h73x_75x_trng.c:409](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L409)。

### `trng_interrupt_flag_clear`

```c
void trng_interrupt_flag_clear(trng_int_flag_enum int_flag);
```

**说明：** clear the TRNG interrupt flags (API_ID(0x001DU))
**参数：**
- `int_flag` \\[in\\]: TRNG interrupt flag, refer to trng_int_flag_enum only one parameter can be selected which is shown as below:
  - 取值/补充：TRNG_INT_FLAG_CEIF: clock error interrupt flag
  - 取值/补充：TRNG_INT_FLAG_SEIF: seed error interrupt flag
**返回值：**
- none

定义位置：[gd32h73x_75x_trng.h:216](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L216)；[gd32h73x_75x_trng.c:431](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_trng.c#L431)。

## 宏、寄存器与常量

共 56 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `TRNG` | `TRNG_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L41) |
| `TRNG_CTL` | `REG32(TRNG + 0x00000000U)` | control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L44) |
| `TRNG_STAT` | `REG32(TRNG + 0x00000004U)` | status register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L45) |
| `TRNG_DATA` | `REG32(TRNG + 0x00000008U)` | data register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L46) |
| `TRNG_HTCFG` | `REG32(TRNG + 0x00000010U)` | health tests configure register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L47) |
| `TRNG_CTL_TRNGEN` | `BIT(2)` | TRNG enable bit | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L51) |
| `TRNG_CTL_IE` | `BIT(3)` | interrupt enable bit | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L52) |
| `TRNG_CTL_MODSEL` | `BIT(4)` | TRNG working mode config bit | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L53) |
| `TRNG_CTL_CED` | `BIT(5)` | clock error detect enable bit | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L54) |
| `TRNG_CTL_RTEN` | `BIT(7)` | replace test enable | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L55) |
| `TRNG_CTL_INIT` | `BIT(8)` | HASH algorithm init | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L56) |
| `TRNG_CTL_PPEN` | `BIT(9)` | TRNG post-porcessing module enable | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L57) |
| `TRNG_CTL_CONDEN` | `BIT(10)` | TRNG conditioning module enable | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L58) |
| `TRNG_CTL_ALGO` | `BITS(12,13)` | TRNG conditioning module hash algo select | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L59) |
| `TRNG_CTL_OUTMOD` | `BIT(14)` | TRNG conditioning output width config bit | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L60) |
| `TRNG_CTL_INMOD` | `BIT(15)` | TRNG conditioning input width config bit | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L61) |
| `TRNG_CTL_CLKDIV` | `BITS(16,19)` | TRNG clock divider | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L62) |
| `TRNG_CTL_NR` | `BITS(24,25)` | TRNG analog power mode bits | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L63) |
| `TRNG_CTL_CONDRST` | `BIT(30)` | reset TRNG conditioning logic | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L64) |
| `TRNG_CTL_LK` | `BIT(31)` | TRNG_CTL register lock bit | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L65) |
| `TRNG_STAT_DRDY` | `BIT(0)` | random data ready status bit | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L68) |
| `TRNG_STAT_CECS` | `BIT(1)` | clock error current status | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L69) |
| `TRNG_STAT_SECS` | `BIT(2)` | seed error current status | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L70) |
| `TRNG_STAT_ERRSTA` | `BIT(3)` | NIST mode error status | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L71) |
| `TRNG_STAT_CEIF` | `BIT(5)` | clock error interrupt flag | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L72) |
| `TRNG_STAT_SEIF` | `BIT(6)` | seed error interrupt flag | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L73) |
| `TRNG_DATA_TRNDATA` | `BITS(0,31)` | 32-Bit Random data | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L76) |
| `TRNG_HTCFG_RCTTH` | `BITS(0,6)` | repetition (00/11) count test threshold | \[79\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L79) |
| `TRNG_HTCFG_APTTH` | `BITS(16,25)` | adaptive proportion test threshold | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L80) |
| `CTL_ALGO(regval)` | `(BITS(12,13) & ((uint32_t)(regval) << 12U))` | — | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L83) |
| `TRNG_ALGO_SHA1` | `CTL_ALGO(0)` | TRNG conditioning module hash SHA1 | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L84) |
| `TRNG_ALGO_MD5` | `CTL_ALGO(1)` | TRNG conditioning module hash MD5 | \[85\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L85) |
| `TRNG_ALGO_SHA224` | `CTL_ALGO(2)` | TRNG conditioning module hash SHA224 | \[86\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L86) |
| `TRNG_ALGO_SHA256` | `CTL_ALGO(3)` | TRNG conditioning module hash SHA256 | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L87) |
| `CTL_CLKDIV(regval)` | `(BITS(16,19) & ((uint32_t)(regval) << 16U))` | — | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L90) |
| `TRNG_CLK_DIV1` | `CTL_CLKDIV(0)` | TRNG clock TRNG_CLK divider 1 | \[91\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L91) |
| `TRNG_CLK_DIV2` | `CTL_CLKDIV(1)` | TRNG clock TRNG_CLK divider 2 | \[92\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L92) |
| `TRNG_CLK_DIV4` | `CTL_CLKDIV(2)` | TRNG clock TRNG_CLK divider 4 | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L93) |
| `TRNG_CLK_DIV8` | `CTL_CLKDIV(3)` | TRNG clock TRNG_CLK divider 8 | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L94) |
| `TRNG_CLK_DIV16` | `CTL_CLKDIV(4)` | TRNG clock TRNG_CLK divider 16 | \[95\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L95) |
| `TRNG_CLK_DIV32` | `CTL_CLKDIV(5)` | TRNG clock TRNG_CLK divider 32 | \[96\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L96) |
| `TRNG_CLK_DIV64` | `CTL_CLKDIV(6)` | TRNG clock TRNG_CLK divider 64 | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L97) |
| `TRNG_CLK_DIV128` | `CTL_CLKDIV(7)` | TRNG clock TRNG_CLK divider 128 | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L98) |
| `TRNG_CLK_DIV256` | `CTL_CLKDIV(8)` | TRNG clock TRNG_CLK divider 256 | \[99\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L99) |
| `TRNG_CLK_DIV512` | `CTL_CLKDIV(9)` | TRNG clock TRNG_CLK divider 512 | \[100\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L100) |
| `TRNG_CLK_DIV1024` | `CTL_CLKDIV(10)` | TRNG clock TRNG_CLK divider 1024 | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L101) |
| `TRNG_CLK_DIV2048` | `CTL_CLKDIV(11)` | TRNG clock TRNG_CLK divider 2048 | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L102) |
| `TRNG_CLK_DIV4096` | `CTL_CLKDIV(12)` | TRNG clock TRNG_CLK divider 4096 | \[103\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L103) |
| `TRNG_CLK_DIV8192` | `CTL_CLKDIV(13)` | TRNG clock TRNG_CLK divider 8192 | \[104\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L104) |
| `TRNG_CLK_DIV16384` | `CTL_CLKDIV(14)` | TRNG clock TRNG_CLK divider 16384 | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L105) |
| `TRNG_CLK_DIV32768` | `CTL_CLKDIV(15)` | TRNG clock TRNG_CLK divider 32768 | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L106) |
| `CTL_NR(regval)` | `(BITS(24,25) & ((uint32_t)(regval) << 24U))` | — | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L109) |
| `TRNG_NR_ULTRALOW` | `CTL_NR(0)` | TRNG analog power mode ultralow | \[110\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L110) |
| `TRNG_NR_LOW` | `CTL_NR(1)` | TRNG analog power mode low | \[111\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L111) |
| `TRNG_NR_MEDIUM` | `CTL_NR(2)` | TRNG analog power mode medium | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L112) |
| `TRNG_NR_HIGH` | `CTL_NR(3)` | TRNG analog power mode high | \[113\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_trng.h#L113) |

## 类型定义

共 5 个 typedef 声明。

### 117 行

```c
typedef enum
{
    TRNG_INMOD_256BIT = 0,                                     /*!< conditioning module input bitwidth 256bits */
    TRNG_INMOD_440BIT = TRNG_CTL_INMOD                         /*!< conditioning module input bitwidth 440bits */
}trng_inmod_enum;
```

### 124 行

```c
typedef enum
{
    TRNG_OUTMOD_128BIT = 0,                                    /*!< conditioning module output bitwidth 128bits */
    TRNG_OUTMOD_256BIT = TRNG_CTL_OUTMOD                       /*!< conditioning module output bitwidth 256bits */
}trng_outmod_enum;
```

### 131 行

```c
typedef enum
{
    TRNG_MODSEL_LFSR = 0,                                      /*!< TRNG working in LFSR mode */
    TRNG_MODSEL_NIST = TRNG_CTL_MODSEL                         /*!< TRNG working in NIST mode */
}trng_modsel_enum;
```

### 138 行

```c
typedef enum
{ 
    TRNG_FLAG_DRDY = TRNG_STAT_DRDY,                           /*!< random Data ready status */
    TRNG_FLAG_CECS = TRNG_STAT_CECS,                           /*!< clock error current status */
    TRNG_FLAG_SECS = TRNG_STAT_SECS                            /*!< seed error current status */
}trng_flag_enum;
```

### 146 行

```c
typedef enum
{
    TRNG_INT_FLAG_CEIF = TRNG_STAT_CEIF,                       /*!< clock error interrupt flag */
    TRNG_INT_FLAG_SEIF = TRNG_STAT_SEIF                        /*!< seed error interrupt flag */
}trng_int_flag_enum;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
