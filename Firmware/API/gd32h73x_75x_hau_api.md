# GD32H73X 75X HAU API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_hau.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h)。
- 实现文件：[gd32h73x_75x_hau.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c)、[gd32h73x_75x_hau_sha_md5.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c)。

## 函数 API

提取到 29 个顶层函数声明/内联函数。

### `hau_deinit`

```c
void hau_deinit(void);
```

**说明：** reset the HAU peripheral (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:159](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L159)；[gd32h73x_75x_hau.c:51](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L51)。

### `hau_init`

```c
void hau_init(hau_init_parameter_struct* initpara);
```

**说明：** initialize the HAU peripheral parameters (API_ID(0x0002U))
**参数：**
- `initpara` \\[in\\]: HAU init parameter struct members of the structure and the member values are shown as below:
  algo: HAU_ALGO_SHA1, HAU_ALGO_SHA224, HAU_ALGO_SHA256, HAU_ALGO_MD5 mode: HAU_MODE_HASH, HAU_MODE_HMAC datatype:
  HAU_SWAPPING_32BIT, HAU_SWAPPING_16BIT, HAU_SWAPPING_8BIT, HAU_SWAPPING_1BIT keytype: HAU_KEY_SHORTER_64,
  HAU_KEY_LONGER_64
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:161](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L161)；[gd32h73x_75x_hau.c:70](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L70)。

### `hau_init_struct_para_init`

```c
void hau_init_struct_para_init(hau_init_parameter_struct* initpara);
```

**说明：** initialize the structure hau_initpara with default value (API_ID(0x0003U))
**参数：**
- `initpara` \\[out\\]: HAU init parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:163](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L163)；[gd32h73x_75x_hau.c:100](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L100)。

### `hau_reset`

```c
void hau_reset(void);
```

**说明：** reset the HAU processor core (API_ID(0x0004U))
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:165](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L165)；[gd32h73x_75x_hau.c:122](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L122)。

### `hau_last_word_validbits_num_config`

```c
void hau_last_word_validbits_num_config(uint32_t valid_num);
```

**说明：** configure the number of valid bits in last word of the message (API_ID(0x0005U))
**参数：**
- `valid_num` \\[in\\]: number of valid bits in last word of the message only one parameter can be selected which is shown as below:
  - 取值/补充：0x00: all 32 bits of the last data written are valid
  - 取值/补充：0x01: only bit \\[31\\] of the last data written to HAU_DI after data swapping are valid
  - 取值/补充：0x02: only bits \\[31:30\\] of the last data written to HAU_DI after data swapping are valid
  - 取值/补充：0x03: only bits \\[31:29\\] of the last data written to HAU_DI after data swapping are valid ...
  - 取值/补充：0x1F: only bits \\[31:1\\] of the last data written to HAU_DI after data swapping are valid
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:167](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L167)；[gd32h73x_75x_hau.c:141](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L141)。

### `hau_data_write`

```c
void hau_data_write(uint32_t data);
```

**说明：** write data to the IN FIFO (API_ID(0x0006U))
**参数：**
- `data` \\[in\\]: data to write
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:169](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L169)；[gd32h73x_75x_hau.c:153](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L153)。

### `hau_infifo_words_num_get`

```c
uint32_t hau_infifo_words_num_get(void);
```

**说明：** return the number of words already written into the IN FIFO (API_ID(0x0007U))
**返回值：**
- number of words in the input FIFO

定义位置：[gd32h73x_75x_hau.h:171](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L171)；[gd32h73x_75x_hau.c:164](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L164)。

### `hau_digest_read`

```c
void hau_digest_read(hau_digest_parameter_struct* digestpara);
```

**说明：** read the message digest result (API_ID(0x0008U))
**参数：**
- `digestpara` \[out\]: HAU digest parameter struct out\[x\](x = 0...7): message digest result 0-7
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:173](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L173)；[gd32h73x_75x_hau.c:178](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L178)。

### `hau_digest_calculation_enable`

```c
void hau_digest_calculation_enable(void);
```

**说明：** enable digest calculation (API_ID(0x0009U))
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:175](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L175)；[gd32h73x_75x_hau.c:204](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L204)。

### `hau_multiple_single_dma_config`

```c
void hau_multiple_single_dma_config(uint32_t multi_single);
```

**说明：** configure single or multiple DMA is used, and digest calculation at the end of a DMA transfer or not (API_ID(0x000AU))
**参数：**
- `multi_single` \\[in\\]: only one parameter can be selected which is shown as below:
  - 取值/补充：SINGLE_DMA_AUTO_DIGEST: message padding and message digest calculation at the end of a DMA transfer
  - 取值/补充：MULTIPLE_DMA_NO_DIGEST: multiple DMA transfers needed and CALEN bit is not automatically set at the end of a DMA transfer
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:177](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L177)；[gd32h73x_75x_hau.c:218](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L218)。

### `hau_dma_enable`

```c
void hau_dma_enable(void);
```

**说明：** enable the HAU DMA interface (API_ID(0x000BU))
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:179](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L179)；[gd32h73x_75x_hau.c:230](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L230)。

### `hau_dma_disable`

```c
void hau_dma_disable(void);
```

**说明：** disable the HAU DMA interface (API_ID(0x000CU))
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:181](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L181)；[gd32h73x_75x_hau.c:241](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L241)。

### `hau_context_struct_para_init`

```c
void hau_context_struct_para_init(hau_context_parameter_struct* context);
```

**说明：** initialize the struct context (API_ID(0x000DU))
**参数：**
- `context` \\[out\\]: HAU context parameter struct
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:185](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L185)；[gd32h73x_75x_hau.c:252](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L252)。

### `hau_context_save`

```c
void hau_context_save(hau_context_parameter_struct* context_save);
```

**说明：** save the HAU peripheral context (API_ID(0x000EU))
**参数：**
- `context_save` \\[out\\]: pointer to a hau_context structure that contains the repository for current context
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:187](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L187)；[gd32h73x_75x_hau.c:279](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L279)。

### `hau_context_restore`

```c
void hau_context_restore(hau_context_parameter_struct* context_restore);
```

**说明：** restore the HAU peripheral context (API_ID(0x000FU))
**参数：**
- `context_restore` \\[in\\]: pointer to a hau_context_parameter_struct structure that contains the repository for saved context
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:189](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L189)；[gd32h73x_75x_hau.c:312](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L312)。

### `hau_hash_sha_1`

```c
ErrStatus hau_hash_sha_1(uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using SHA1 in HASH mode (API_ID(0x0010U))
**参数：**
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:193](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L193)；[gd32h73x_75x_hau_sha_md5.c:53](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L53)。

### `hau_hmac_sha_1`

```c
ErrStatus hau_hmac_sha_1(uint8_t key[], uint32_t keysize, uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using SHA1 in HMAC mode (API_ID(0x0011U))
**参数：**
- `key` \\[in\\]: pointer to the key used for HMAC
- `keysize` \\[in\\]: length of the key used for HMAC
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:195](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L195)；[gd32h73x_75x_hau_sha_md5.c:79](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L79)。

### `hau_hash_sha_224`

```c
ErrStatus hau_hash_sha_224(uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using SHA224 in HASH mode (API_ID(0x0012U))
**参数：**
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:197](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L197)；[gd32h73x_75x_hau_sha_md5.c:105](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L105)。

### `hau_hmac_sha_224`

```c
ErrStatus hau_hmac_sha_224(uint8_t key[], uint32_t keysize, uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using SHA224 in HMAC mode (API_ID(0x0013U))
**参数：**
- `key` \\[in\\]: pointer to the key used for HMAC
- `keysize` \\[in\\]: length of the key used for HMAC
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:199](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L199)；[gd32h73x_75x_hau_sha_md5.c:131](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L131)。

### `hau_hash_sha_256`

```c
ErrStatus hau_hash_sha_256(uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using SHA256 in HASH mode (API_ID(0x0014U))
**参数：**
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:201](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L201)；[gd32h73x_75x_hau_sha_md5.c:157](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L157)。

### `hau_hmac_sha_256`

```c
ErrStatus hau_hmac_sha_256(uint8_t key[], uint32_t keysize, uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using SHA256 in HMAC mode (API_ID(0x0015U))
**参数：**
- `key` \\[in\\]: pointer to the key used for HMAC
- `keysize` \\[in\\]: length of the key used for HMAC
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:203](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L203)；[gd32h73x_75x_hau_sha_md5.c:183](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L183)。

### `hau_hash_md5`

```c
ErrStatus hau_hash_md5(uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using MD5 in HASH mode (API_ID(0x0016U))
**参数：**
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:205](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L205)；[gd32h73x_75x_hau_sha_md5.c:209](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L209)。

### `hau_hmac_md5`

```c
ErrStatus hau_hmac_md5(uint8_t key[], uint32_t keysize, uint8_t input[], uint32_t in_length, uint8_t output[]);
```

**说明：** calculate digest using MD5 in HMAC mode (API_ID(0x0017U))
**参数：**
- `key` \\[in\\]: pointer to the key used for HMAC
- `keysize` \\[in\\]: length of the key used for HMAC
- `input` \\[in\\]: pointer to the input buffer
- `in_length` \\[in\\]: length of the input buffer
- `output` \\[out\\]: the result digest
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_hau.h:207](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L207)；[gd32h73x_75x_hau_sha_md5.c:235](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau_sha_md5.c#L235)。

### `hau_flag_get`

```c
FlagStatus hau_flag_get(uint32_t flag);
```

**说明：** get the HAU flag status (API_ID(0x0018U))
**参数：**
- `flag` \\[in\\]: HAU flag status only one parameter can be selected which is shown as below:
  - 取值/补充：HAU_FLAG_DATA_INPUT:           there is enough space (16 bytes) in the input FIFO
  - 取值/补充：HAU_FLAG_CALCULATION_COMPLETE: digest calculation is completed
  - 取值/补充：HAU_FLAG_DMA:                  DMA is enabled (DMAE =1) or a transfer is processing
  - 取值/补充：HAU_FLAG_BUSY:                 data block is in process
  - 取值/补充：HAU_FLAG_INFIFO_NO_EMPTY:      the input FIFO is not empty
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hau.h:211](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L211)；[gd32h73x_75x_hau.c:353](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L353)。

### `hau_flag_clear`

```c
void hau_flag_clear(uint32_t flag);
```

**说明：** clear the HAU flag status (API_ID(0x0019U))
**参数：**
- `flag` \\[in\\]: HAU flag status one or more parameters can be selected which are shown as below:
  - 取值/补充：HAU_FLAG_DATA_INPUT:           there is enough space (16 bytes) in the input FIFO
  - 取值/补充：HAU_FLAG_CALCULATION_COMPLETE: digest calculation is completed
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:213](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L213)；[gd32h73x_75x_hau.c:381](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L381)。

### `hau_interrupt_enable`

```c
void hau_interrupt_enable(uint32_t interrupt);
```

**说明：** enable the HAU interrupts (API_ID(0x001AU))
**参数：**
- `interrupt` \\[in\\]: specify the HAU interrupt source to be enabled one or more parameters can be selected which are shown as below:
  - 取值/补充：HAU_INT_DATA_INPUT: a new block can be entered into the IN buffer
  - 取值/补充：HAU_INT_CALCULATION_COMPLETE: calculation complete
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:215](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L215)；[gd32h73x_75x_hau.c:395](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L395)。

### `hau_interrupt_disable`

```c
void hau_interrupt_disable(uint32_t interrupt);
```

**说明：** disable the HAU interrupts (API_ID(0x001BU))
**参数：**
- `interrupt` \\[in\\]: specify the HAU interrupt source to be disabled one or more parameters can be selected which are shown as below:
  - 取值/补充：HAU_INT_DATA_INPUT:           a new block can be entered into the IN buffer
  - 取值/补充：HAU_INT_CALCULATION_COMPLETE: calculation complete
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:217](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L217)；[gd32h73x_75x_hau.c:409](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L409)。

### `hau_interrupt_flag_get`

```c
FlagStatus hau_interrupt_flag_get(uint32_t int_flag);
```

**说明：** get the HAU interrupt flag status (API_ID(0x001CU))
**参数：**
- `int_flag` \\[in\\]: HAU interrupt flag status only one parameter can be selected which is shown as below:
  - 取值/补充：HAU_INT_FLAG_DATA_INPUT:           there is enough space (16 bytes) in the input FIFO
  - 取值/补充：HAU_INT_FLAG_CALCULATION_COMPLETE: digest calculation is completed
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_hau.h:219](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L219)；[gd32h73x_75x_hau.c:423](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L423)。

### `hau_interrupt_flag_clear`

```c
void hau_interrupt_flag_clear(uint32_t int_flag);
```

**说明：** clear the HAU interrupt flag status (API_ID(0x001DU))
**参数：**
- `int_flag` \\[in\\]: HAU interrupt flag status one or more parameters can be selected which are shown as below:
  - 取值/补充：HAU_INT_FLAG_DATA_INPUT:           there is enough space (16 bytes) in the input FIFO
  - 取值/补充：HAU_INT_FLAG_CALCULATION_COMPLETE: digest calculation is completed
**返回值：**
- none

定义位置：[gd32h73x_75x_hau.h:221](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L221)；[gd32h73x_75x_hau.c:447](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_hau.c#L447)。

## 宏、寄存器与常量

共 61 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `HAU` | `HAU_BASE` | — | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L41) |
| `HAU_CTL` | `REG32(HAU + 0x00000000U)` | control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L44) |
| `HAU_DI` | `REG32(HAU + 0x00000004U)` | data input register | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L45) |
| `HAU_CFG` | `REG32(HAU + 0x00000008U)` | configuration register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L46) |
| `HAU_DO0` | `REG32(HAU + 0x0000000CU)` | data output register 0 | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L47) |
| `HAU_DO1` | `REG32(HAU + 0x00000010U)` | data output register 1 | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L48) |
| `HAU_DO2` | `REG32(HAU + 0x00000014U)` | data output register 2 | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L49) |
| `HAU_DO3` | `REG32(HAU + 0x00000018U)` | data output register 3 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L50) |
| `HAU_DO4` | `REG32(HAU + 0x0000001CU)` | data output register 4 | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L51) |
| `HAU_DO5` | `REG32(HAU + 0x00000324U)` | data output register 5 | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L52) |
| `HAU_DO6` | `REG32(HAU + 0x00000328U)` | data output register 6 | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L53) |
| `HAU_DO7` | `REG32(HAU + 0x0000032CU)` | data output register 7 | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L54) |
| `HAU_INTEN` | `REG32(HAU + 0x00000020U)` | interrupt enable register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L55) |
| `HAU_STAT` | `REG32(HAU + 0x00000024U)` | status and interrupt flag register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L56) |
| `HAU_CTXS(x)` | `REG32(HAU + 0x000000F8U + 0x04U * (x))` | context switch register x, x <= 53 | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L57) |
| `HAU_CTL_START` | `BIT(2)` | set to 1 to reset the HAU processor core, so that it is ready to start the digest calculation | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L61) |
| `HAU_CTL_DMAE` | `BIT(3)` | DMA enable | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L62) |
| `HAU_CTL_DATAM` | `BITS(4,5)` | data type mode | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L63) |
| `HAU_CTL_HMS` | `BIT(6)` | HAU mode selection | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L64) |
| `HAU_CTL_ALGM_0` | `BIT(7)` | algorithm selection bit 0 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L65) |
| `HAU_CTL_NWIF` | `BITS(8,11)` | number of words in the input FIFO | \[66\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L66) |
| `HAU_CTL_DINE` | `BIT(12)` | DI register not empty | \[67\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L67) |
| `HAU_CTL_MDS` | `BIT(13)` | multiple DMA selection | \[68\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L68) |
| `HAU_CTL_KLM` | `BIT(16)` | key length mode | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L69) |
| `HAU_CTL_ALGM_1` | `BIT(18)` | algorithm selection bit 1 | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L70) |
| `HAU_DI_DI` | `BITS(0,31)` | message data input | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L73) |
| `HAU_CFG_VBL` | `BITS(0,4)` | valid bits length in the last word | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L76) |
| `HAU_CFG_CALEN` | `BIT(8)` | digest calculation enable | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L77) |
| `HAU_DOX_DOX` | `BITS(0,31)` | message digest result of hash algorithm | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L80) |
| `HAU_INTEN_DIIE` | `BIT(0)` | data input interrupt enable | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L83) |
| `HAU_INTEN_CCIE` | `BIT(1)` | calculation completion interrupt enable | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L84) |
| `HAU_STAT_DIF` | `BIT(0)` | data input interrupt flag | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L87) |
| `HAU_STAT_CCF` | `BIT(1)` | digest calculation completion interrupt flag | \[88\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L88) |
| `HAU_STAT_DMAS` | `BIT(2)` | DMA status | \[89\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L89) |
| `HAU_STAT_BUSY` | `BIT(3)` | busy bit | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L90) |
| `HAU_ALGO_SHA1` | `((uint32_t)0x00000000U)` | HAU function is SHA1 | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L118) |
| `HAU_ALGO_SHA224` | `HAU_CTL_ALGM_1` | HAU function is SHA224 | \[119\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L119) |
| `HAU_ALGO_SHA256` | `(HAU_CTL_ALGM_1 \| HAU_CTL_ALGM_0)` | HAU function is SHA256 | \[120\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L120) |
| `HAU_ALGO_MD5` | `HAU_CTL_ALGM_0` | HAU function is MD5 | \[121\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L121) |
| `HAU_MODE_HASH` | `((uint32_t)0x00000000U)` | HAU mode is HASH | \[123\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L123) |
| `HAU_MODE_HMAC` | `HAU_CTL_HMS` | HAU mode is HMAC | \[124\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L124) |
| `CTL_DATAM_1(regval)` | `(BITS(4,5) & ((uint32_t)(regval) << 4U))` | write value to HAU_CTL_DATAM bit field | \[126\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L126) |
| `HAU_SWAPPING_32BIT` | `CTL_DATAM_1(0)` | no swapping | \[127\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L127) |
| `HAU_SWAPPING_16BIT` | `CTL_DATAM_1(1)` | half-word swapping | \[128\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L128) |
| `HAU_SWAPPING_8BIT` | `CTL_DATAM_1(2)` | bytes swapping | \[129\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L129) |
| `HAU_SWAPPING_1BIT` | `CTL_DATAM_1(3)` | bit swapping | \[130\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L130) |
| `HAU_KEY_SHORTER_64` | `((uint32_t)0x00000000U)` | HMAC key is <= 64 bytes | \[132\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L132) |
| `HAU_KEY_LONGER_64` | `HAU_CTL_KLM` | HMAC key is > 64 bytes | \[133\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L133) |
| `GET_CTL_NWIF(regval)` | `GET_BITS((regval),8,11)` | get value of HAU_CTL_NWIF bit field | \[135\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L135) |
| `SINGLE_DMA_AUTO_DIGEST` | `((uint32_t)0x00000000U)` | message padding and message digest calculation at the end of a DMA transfer | \[137\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L137) |
| `MULTIPLE_DMA_NO_DIGEST` | `HAU_CTL_MDS` | multiple DMA transfers needed and CALEN bit is not automatically set at the end of a DMA transfer | \[138\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L138) |
| `CFG_VBL(regval)` | `(BITS(0,4) & (((uint32_t)(regval))))` | write value to HAU_CFG_VBL bit field | \[141\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L141) |
| `HAU_INT_DATA_INPUT` | `HAU_INTEN_DIIE` | a new block can be entered into the IN buffer | \[144\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L144) |
| `HAU_INT_CALCULATION_COMPLETE` | `HAU_INTEN_CCIE` | calculation complete | \[145\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L145) |
| `HAU_FLAG_DATA_INPUT` | `HAU_STAT_DIF` | there is enough space (16 bytes) in the input FIFO | \[147\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L147) |
| `HAU_FLAG_CALCULATION_COMPLETE` | `HAU_STAT_CCF` | digest calculation is completed | \[148\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L148) |
| `HAU_FLAG_DMA` | `HAU_STAT_DMAS` | DMA is enabled (DMAE =1) or a transfer is processing | \[149\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L149) |
| `HAU_FLAG_BUSY` | `HAU_STAT_BUSY` | data block is in process | \[150\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L150) |
| `HAU_FLAG_INFIFO_NO_EMPTY` | `HAU_CTL_DINE` | the input FIFO is not empty | \[151\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L151) |
| `HAU_INT_FLAG_DATA_INPUT` | `HAU_STAT_DIF` | there is enough space (16 bytes) in the input FIFO | \[153\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L153) |
| `HAU_INT_FLAG_CALCULATION_COMPLETE` | `HAU_STAT_CCF` | digest calculation is completed | \[154\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_hau.h#L154) |

## 类型定义

共 3 个 typedef 声明。

### 94 行

```c
typedef struct
{
    uint32_t algo;                                                                       /*!< algorithm selection */
    uint32_t mode;                                                                       /*!< HAU mode selection */
    uint32_t datatype;                                                                   /*!< data type mode */
    uint32_t keytype;                                                                    /*!< key length mode */
}hau_init_parameter_struct;
```

### 103 行

```c
typedef struct
{
    uint32_t out[8];                                                                     /*!< message digest result 0-7 */
}hau_digest_parameter_struct;
```

### 109 行

```c
typedef struct
{
    uint32_t hau_ctl_bak;                                                                /*!< backup of HAU_CTL register */
    uint32_t hau_cfg_bak;                                                                /*!< backup of HAU_CFG register */
    uint32_t hau_inten_bak;                                                              /*!< backup of HAU_INTEN register */
    uint32_t hau_ctxs_bak[54];                                                           /*!< backup of HAU_CTXSx registers */
}hau_context_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
