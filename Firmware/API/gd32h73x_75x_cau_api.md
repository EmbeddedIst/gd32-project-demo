# GD32H73X 75X CAU API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[gd32h73x_75x_cau.h](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h)。
- 实现文件：[gd32h73x_75x_cau.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c)、[gd32h73x_75x_cau_aes.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c)、[gd32h73x_75x_cau_des.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_des.c)、[gd32h73x_75x_cau_tdes.c](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_tdes.c)。

## 函数 API

提取到 36 个顶层函数声明/内联函数。

### `cau_deinit`

```c
void cau_deinit(void);
```

**说明：** reset the CAU peripheral (API_ID(0x0001U))
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:240](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L240)；[gd32h73x_75x_cau.c:51](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L51)。

### `cau_struct_para_init`

```c
void cau_struct_para_init(cau_parameter_struct *cau_parameter);
```

**说明：** initialize the CAU encrypt and decrypt parameter struct with the default values (API_ID(0x0002U))
**参数：**
- `cau_parameter` \\[out\\]: alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key: key key_size: key size in bytes
  iv: initialization vector iv_size: iv size in bytes input: input data in_length: input data length in bytes aad:
  additional authentication data aad_size: header size
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:242](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L242)；[gd32h73x_75x_cau.c:75](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L75)。

### `cau_key_struct_para_init`

```c
void cau_key_struct_para_init(cau_key_parameter_struct *key_initpara);
```

**说明：** initialize the key parameter structure with the default values (API_ID(0x0003U))
**参数：**
- `key_initpara` \\[out\\]: key_0_high: key 0 high key_0_low:  key 0 low key_1_high: key 1 high key_1_low:  key 1 low
  key_2_high: key 2 high key_2_low:  key 2 low key_3_high: key 3 high key_3_low:  key 3 low
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:244](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L244)；[gd32h73x_75x_cau.c:111](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L111)。

### `cau_iv_struct_para_init`

```c
void cau_iv_struct_para_init(cau_iv_parameter_struct *iv_initpara);
```

**说明：** initialize the vectors parameter struct with the default values (API_ID(0x0004U))
**参数：**
- `iv_initpara` \\[out\\]: iv_0_high: init vector 0 high iv_0_low:  init vector 0 low iv_1_high: init vector 1 high iv_1_low:  init vector 1 low
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:246](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L246)；[gd32h73x_75x_cau.c:142](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L142)。

### `cau_context_struct_para_init`

```c
void cau_context_struct_para_init(cau_context_parameter_struct *cau_context);
```

**说明：** initialize the context parameter struct with the default values (API_ID(0x0005U))
**参数：**
- `cau_context` \\[out\\]: ctl_config: current configuration iv_0_high: init vector 0 high iv_0_low:  init vector 0 low
  iv_1_high: init vector 1 high iv_1_low:  init vector 1 low key_0_high: key 0 high key_0_low:  key 0 low key_1_high:
  key 1 high key_1_low:  key 1 low key_2_high: key 2 high key_2_low:  key 2 low key_3_high: key 3 high key_3_low:  key 3
  low gcmccmctxs\\[8\\]: GCM or CCM mode context switch gcmctxs\\[8\\]: GCM mode context switch
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:248](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L248)；[gd32h73x_75x_cau.c:180](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L180)。

### `cau_enable`

```c
void cau_enable(void);
```

**说明：** enable the CAU peripheral (API_ID(0x0006U))
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:252](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L252)；[gd32h73x_75x_cau.c:234](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L234)。

### `cau_disable`

```c
void cau_disable(void);
```

**说明：** disable the CAU peripheral (API_ID(0x0007U))
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:254](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L254)；[gd32h73x_75x_cau.c:246](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L246)。

### `cau_dma_enable`

```c
void cau_dma_enable(uint32_t dma_req);
```

**说明：** enable the CAU DMA interface (API_ID(0x0008U))
**参数：**
- `dma_req` \\[in\\]: specify the CAU DMA transfer request to be enabled one or more parameters can be selected which are shown as below:
  - 取值/补充：CAU_DMA_INFIFO: DMA for incoming(Rx) data transfer
  - 取值/补充：CAU_DMA_OUTFIFO: DMA for outgoing(Tx) data transfer
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:256](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L256)；[gd32h73x_75x_cau.c:261](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L261)。

### `cau_dma_disable`

```c
void cau_dma_disable(uint32_t dma_req);
```

**说明：** disable the CAU DMA interface (API_ID(0x0009U))
**参数：**
- `dma_req` \\[in\\]: specify the CAU DMA transfer request to be disabled one or more parameters can be selected which are shown as below:
  - 取值/补充：CAU_DMA_INFIFO: DMA for incoming(Rx) data transfer
  - 取值/补充：CAU_DMA_OUTFIFO: DMA for outgoing(Tx) data transfer
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:258](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L258)；[gd32h73x_75x_cau.c:276](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L276)。

### `cau_init`

```c
void cau_init(uint32_t alg_dir, uint32_t algo_mode, uint32_t swapping);
```

**说明：** initialize the CAU peripheral (API_ID(0x000AU))
**参数：**
- `alg_dir` \\[in\\]: algorithm direction only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_ENCRYPT: encrypt
  - 取值/补充：CAU_DECRYPT: decrypt
- `algo_mode` \\[in\\]: algorithm mode selection only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_MODE_TDES_ECB: TDES-ECB (3DES Electronic codebook)
  - 取值/补充：CAU_MODE_TDES_CBC: TDES-CBC (3DES Cipher block chaining)
  - 取值/补充：CAU_MODE_DES_ECB: DES-ECB (simple DES Electronic codebook)
  - 取值/补充：CAU_MODE_DES_CBC: DES-CBC (simple DES Cipher block chaining)
  - 取值/补充：CAU_MODE_AES_ECB: AES-ECB (AES Electronic codebook)
  - 取值/补充：CAU_MODE_AES_CBC: AES-CBC (AES Cipher block chaining)
  - 取值/补充：CAU_MODE_AES_CTR: AES-CTR (AES counter mode)
  - 取值/补充：CAU_MODE_AES_KEY: AES decryption key preparation mode
  - 取值/补充：CAU_MODE_AES_GCM: AES-GCM (AES Galois/counter mode)
  - 取值/补充：CAU_MODE_AES_CCM: AES-CCM (AES combined cipher machine mode)
  - 取值/补充：CAU_MODE_AES_CFB: AES-CFB (cipher feedback mode)
  - 取值/补充：CAU_MODE_AES_OFB: AES-OFB (output feedback mode)
- `swapping` \\[in\\]: data swapping selection only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_SWAPPING_32BIT: no swapping
  - 取值/补充：CAU_SWAPPING_16BIT: half-word swapping
  - 取值/补充：CAU_SWAPPING_8BIT: bytes swapping
  - 取值/补充：CAU_SWAPPING_1BIT: bit swapping
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:260](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L260)；[gd32h73x_75x_cau.c:311](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L311)。

### `cau_aes_key_select`

```c
void cau_aes_key_select(uint32_t key_selection);
```

**说明：** configure key selection (API_ID(0x000BU))
**参数：**
- `key_selection` \\[in\\]: key source selection when aes mode only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_KEY:       use the key from CAU register
  - 取值/补充：CAU_EFUSE_KEY: use the key from EFUSE
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:262](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L262)；[gd32h73x_75x_cau.c:335](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L335)。

### `cau_aes_keysize_config`

```c
void cau_aes_keysize_config(uint32_t key_size);
```

**说明：** configure key size if use AES algorithm (API_ID(0x000CU))
**参数：**
- `key_size` \\[in\\]: key length selection when aes mode only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_KEYSIZE_128BIT: 128 bit key length
  - 取值/补充：CAU_KEYSIZE_192BIT: 192 bit key length
  - 取值/补充：CAU_KEYSIZE_256BIT: 256 bit key length
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:264](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L264)；[gd32h73x_75x_cau.c:351](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L351)。

### `cau_key_init`

```c
void cau_key_init(cau_key_parameter_struct *key_initpara);
```

**说明：** initialize the key parameters (API_ID(0x000DU))
**参数：**
- `key_initpara` \\[in\\]: key init parameter struct key_0_high: key 0 high key_0_low:  key 0 low key_1_high: key 1 high
  key_1_low:  key 1 low key_2_high: key 2 high key_2_low:  key 2 low key_3_high: key 3 high key_3_low:  key 3 low
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:266](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L266)；[gd32h73x_75x_cau.c:371](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L371)。

### `cau_iv_init`

```c
void cau_iv_init(cau_iv_parameter_struct *iv_initpara);
```

**说明：** initialize the vectors parameters (API_ID(0x000EU))
**参数：**
- `iv_initpara` \\[in\\]: vectors init parameter struct iv_0_high: init vector 0 high iv_0_low:  init vector 0 low
  iv_1_high: init vector 1 high iv_1_low:  init vector 1 low
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:268](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L268)；[gd32h73x_75x_cau.c:401](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L401)。

### `cau_phase_config`

```c
void cau_phase_config(uint32_t phase);
```

**说明：** configure phase (API_ID(0x000FU))
**参数：**
- `phase` \\[in\\]: gcm or ccm phase only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_PREPARE_PHASE: prepare phase
  - 取值/补充：CAU_AAD_PHASE: AAD phase
  - 取值/补充：CAU_ENCRYPT_DECRYPT_PHASE: encryption/decryption phase
  - 取值/补充：CAU_TAG_PHASE: tag phase
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:270](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L270)；[gd32h73x_75x_cau.c:428](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L428)。

### `cau_fifo_flush`

```c
void cau_fifo_flush(void);
```

**说明：** flush the IN and OUT FIFOs (API_ID(0x0010U))
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:272](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L272)；[gd32h73x_75x_cau.c:447](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L447)。

### `cau_enable_state_get`

```c
ControlStatus cau_enable_state_get(void);
```

**说明：** return whether CAU peripheral is enabled or disabled (API_ID(0x0011U))
**返回值：**
- ControlStatus: ENABLE or DISABLE

定义位置：[gd32h73x_75x_cau.h:274](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L274)；[gd32h73x_75x_cau.c:459](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L459)。

### `cau_data_write`

```c
void cau_data_write(uint32_t data);
```

**说明：** write data to the IN FIFO (API_ID(0x0012U))
**参数：**
- `data` \\[in\\]: data to write (0 - 0xFFFFFFFF)
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:278](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L278)；[gd32h73x_75x_cau.c:474](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L474)。

### `cau_data_read`

```c
uint32_t cau_data_read(void);
```

**说明：** return the last data entered into the output FIFO (API_ID(0x0013U))
**返回值：**
- last data entered into the output FIFO

定义位置：[gd32h73x_75x_cau.h:280](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L280)；[gd32h73x_75x_cau.c:485](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L485)。

### `cau_context_save`

```c
void cau_context_save(cau_context_parameter_struct *cau_context, cau_key_parameter_struct *key_initpara);
```

**说明：** save context before context switching (API_ID(0x0014U))
**参数：**
- `key_initpara` \\[in\\]: key init parameter struct key_0_high: key 0 high key_0_low:  key 0 low key_1_high: key 1 high
  key_1_low:  key 1 low key_2_high: key 2 high key_2_low:  key 2 low key_3_high: key 3 high key_3_low:  key 3 low
- `cau_context` \\[out\\]: ctl_config: current configuration iv_0_high: init vector 0 high iv_0_low:  init vector 0 low
  iv_1_high: init vector 1 high iv_1_low:  init vector 1 low key_0_high: key 0 high key_0_low:  key 0 low key_1_high:
  key 1 high key_1_low:  key 1 low key_2_high: key 2 high key_2_low:  key 2 low key_3_high: key 3 high key_3_low:  key 3
  low gcmccmctxs\\[8\\]: GCM or CCM mode context switch gcmctxs\\[8\\]: GCM mode context switch
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop. Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cau.h:284](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L284)；[gd32h73x_75x_cau.c:520](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L520)。

### `cau_context_restore`

```c
void cau_context_restore(cau_context_parameter_struct *cau_context);
```

**说明：** restore context after context switching (API_ID(0x0015U))
**参数：**
- `cau_context` \\[in\\]: ctl_config: current configuration iv_0_high: init vector 0 high iv_0_low:  init vector 0 low
  iv_1_high: init vector 1 high iv_1_low:  init vector 1 low key_0_high: key 0 high key_0_low:  key 0 low key_1_high:
  key 1 high key_1_low:  key 1 low key_2_high: key 2 high key_2_low:  key 2 low key_3_high: key 3 high key_3_low:  key 3
  low gcmccmctxs\\[8\\]: GCM or CCM mode context switch gcmctxs\\[8\\]: GCM mode context switch
**返回值：**
- none
**注记：**
- note: This function contains scenarios leading to an infinite loop. Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cau.h:286](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L286)；[gd32h73x_75x_cau.c:633](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L633)。

### `cau_aes_ecb`

```c
ErrStatus cau_aes_ecb(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using AES in ECB mode (API_ID(0x0016U))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bits, must be either 128, 192 or 256 input: input data in_length: input data length in
  bytes, must be a multiple of 16 bytes
- `output` \\[out\\]: pointer to the returned buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function includes timeout exit scenarios. Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cau.h:290](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L290)；[gd32h73x_75x_cau_aes.c:64](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L64)。

### `cau_aes_cbc`

```c
ErrStatus cau_aes_cbc(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using AES in CBC mode (API_ID(0x0017U))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bits, must be either 128, 192 or 256 iv: initialization vector, 16 bytes input: input data
  in_length: input data length in bytes, must be a multiple of 16 bytes
- `output` \\[out\\]: pointer to the returned buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function includes timeout exit scenarios. Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cau.h:292](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L292)；[gd32h73x_75x_cau_aes.c:143](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L143)。

### `cau_aes_ctr`

```c
ErrStatus cau_aes_ctr(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using AES in CTR mode (API_ID(0x0018U))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bits, must be either 128, 192 or 256 iv: initialization vector, 16 bytes input: input data
  in_length: input data length in bytes, must be a multiple of 16 bytes
- `output` \\[out\\]: pointer to the returned buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:294](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L294)；[gd32h73x_75x_cau_aes.c:237](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L237)。

### `cau_aes_cfb`

```c
ErrStatus cau_aes_cfb(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using AES in CFB mode (API_ID(0x0019U))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bits, must be either 128, 192 or 256 iv: initialization vector, 16 bytes input: input data
  in_length: input data length in bytes, must be a multiple of 16 bytes
- `output` \\[out\\]: pointer to the returned buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:296](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L296)；[gd32h73x_75x_cau_aes.c:308](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L308)。

### `cau_aes_ofb`

```c
ErrStatus cau_aes_ofb(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using AES in OFB mode (API_ID(0x001AU))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bits, must be either 128, 192 or 256 iv: initialization vector, 16 bytes input: input data
  in_length: input data length in bytes, must be a multiple of 16 bytes
- `output` \\[out\\]: pointer to the returned buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:298](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L298)；[gd32h73x_75x_cau_aes.c:378](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L378)。

### `cau_aes_gcm`

```c
ErrStatus cau_aes_gcm(cau_parameter_struct *cau_parameter, uint8_t *output, uint8_t *tag);
```

**说明：** encrypt and decrypt using AES in GCM mode (API_ID(0x001BU))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bits, must be either 128, 192 or 256 iv: initialization vector, 16 bytes input: input data
  in_length: input data length in bytes, must be a multiple of 16 bytes aad: additional authentication data aad_size:
  aad size in bytes, must be a multiple of 16 bytes
- `output` \\[out\\]: pointer to the returned output data buffer
- `tag` \\[out\\]: pointer to the returned tag buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function contains scenarios leading to an infinite loop. Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cau.h:300](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L300)；[gd32h73x_75x_cau_aes.c:452](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L452)。

### `cau_aes_ccm`

```c
ErrStatus cau_aes_ccm(cau_parameter_struct *cau_parameter, uint8_t *output, uint8_t tag[], uint32_t tag_size, uint8_t aad_buf[]);
```

**说明：** encrypt and decrypt using AES in CCM mode (API_ID(0x001CU))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key key_size: key size in bytes iv: initialization vector iv_size: iv size in bytes input: input data in_length: input
  data length in bytes aad: additional authentication data aad_size: aad size
- `tag_size` \\[in\\]: tag size (in bytes)
- `output` \\[out\\]: pointer to the returned output data buffer
- `tag` \\[out\\]: pointer to the returned tag buffer
- `aad_buf` \\[out\\]: pointer to the user buffer used when formatting aad block
**返回值：**
- ErrStatus: SUCCESS or ERROR
**注记：**
- note: This function contains scenarios leading to an infinite loop. Modify according to the user's actual usage scenarios.

定义位置：[gd32h73x_75x_cau.h:302](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L302)；[gd32h73x_75x_cau_aes.c:605](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_aes.c#L605)。

### `cau_tdes_ecb`

```c
ErrStatus cau_tdes_ecb(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using TDES in ECB mode (API_ID(0x001DU))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key, 24 bytes input: input data in_length: input data length in bytes, must be a multiple of 8 bytes
- `output` \\[out\\]: pointer to the output structure
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:304](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L304)；[gd32h73x_75x_cau_tdes.c:53](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_tdes.c#L53)。

### `cau_tdes_cbc`

```c
ErrStatus cau_tdes_cbc(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using TDES in CBC mode (API_ID(0x001EU))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key, 24 bytes iv: initialization vector, 8 bytes input: input data in_length: input data length in bytes, must be a
  multiple of 8 bytes
- `output` \\[out\\]: pointer to the output structure
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:306](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L306)；[gd32h73x_75x_cau_tdes.c:123](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_tdes.c#L123)。

### `cau_des_ecb`

```c
ErrStatus cau_des_ecb(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using DES in ECB mode (API_ID(0x001FU))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key, 8 bytes input: input data in_length: input data length in bytes, must be a multiple of 8 bytes
- `output` \\[out\\]: pointer to the output buffer
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:308](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L308)；[gd32h73x_75x_cau_des.c:53](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_des.c#L53)。

### `cau_des_cbc`

```c
ErrStatus cau_des_cbc(cau_parameter_struct *cau_parameter, uint8_t *output);
```

**说明：** encrypt and decrypt using DES in CBC mode (API_ID(0x0020U))
**参数：**
- `cau_parameter` \\[in\\]: pointer to the input structure alg_dir: algorithm directory CAU_ENCRYPT, CAU_DECRYPT key:
  key, 8 bytes iv: initialization vector, 8 bytes input: input data in_length: input data length in bytes, must be a
  multiple of 8 bytes
- `output` \\[out\\]: pointer to the output structure
**返回值：**
- ErrStatus: SUCCESS or ERROR

定义位置：[gd32h73x_75x_cau.h:310](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L310)；[gd32h73x_75x_cau_des.c:114](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau_des.c#L114)。

### `cau_flag_get`

```c
FlagStatus cau_flag_get(uint32_t flag);
```

**说明：** get the CAU flag status (API_ID(0x0021U))
**参数：**
- `flag` \\[in\\]: CAU flag status only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_FLAG_INFIFO_EMPTY: input FIFO empty
  - 取值/补充：CAU_FLAG_INFIFO_NO_FULL: input FIFO is not full
  - 取值/补充：CAU_FLAG_OUTFIFO_NO_EMPTY: output FIFO not empty
  - 取值/补充：CAU_FLAG_OUTFIFO_FULL: output FIFO is full
  - 取值/补充：CAU_FLAG_BUSY: the CAU core is busy
  - 取值/补充：CAU_FLAG_INFIFO: input FIFO flag status
  - 取值/补充：CAU_FLAG_OUTFIFO: output FIFO flag status
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_cau.h:314](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L314)；[gd32h73x_75x_cau.c:734](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L734)。

### `cau_interrupt_enable`

```c
void cau_interrupt_enable(uint32_t interrupt);
```

**说明：** enable the CAU interrupts (API_ID(0x0022U))
**参数：**
- `interrupt` \\[in\\]: specify the CAU interrupt source to be enabled one or more parameters can be selected which are shown as below:
  - 取值/补充：CAU_INT_INFIFO: input FIFO interrupt
  - 取值/补充：CAU_INT_OUTFIFO: output FIFO interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:316](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L316)；[gd32h73x_75x_cau.c:764](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L764)。

### `cau_interrupt_disable`

```c
void cau_interrupt_disable(uint32_t interrupt);
```

**说明：** disable the CAU interrupts (API_ID(0x0023U))
**参数：**
- `interrupt` \\[in\\]: specify the CAU interrupt source to be disabled one or more parameters can be selected which are shown as below:
  - 取值/补充：CAU_INT_INFIFO: input FIFO interrupt
  - 取值/补充：CAU_INT_OUTFIFO: output FIFO interrupt
**返回值：**
- none

定义位置：[gd32h73x_75x_cau.h:318](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L318)；[gd32h73x_75x_cau.c:779](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L779)。

### `cau_interrupt_flag_get`

```c
FlagStatus cau_interrupt_flag_get(uint32_t int_flag);
```

**说明：** get the interrupt flag (API_ID(0x0024U))
**参数：**
- `int_flag` \\[in\\]: CAU interrupt flag only one parameter can be selected which is shown as below:
  - 取值/补充：CAU_INT_FLAG_INFIFO: input FIFO interrupt
  - 取值/补充：CAU_INT_FLAG_OUTFIFO: output FIFO interrupt
**返回值：**
- FlagStatus: SET or RESET

定义位置：[gd32h73x_75x_cau.h:320](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L320)；[gd32h73x_75x_cau.c:794](../GD32H73x_75x_standard_peripheral/Source/gd32h73x_75x_cau.c#L794)。

## 宏、寄存器与常量

共 96 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `CAU` | `CAU_BASE` | CAU base address | \[41\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L41) |
| `CAU_CTL` | `REG32(CAU + 0x00000000U)` | control register | \[44\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L44) |
| `CAU_STAT0` | `REG32(CAU + 0x00000004U)` | status register 0 | \[45\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L45) |
| `CAU_DI` | `REG32(CAU + 0x00000008U)` | data input register | \[46\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L46) |
| `CAU_DO` | `REG32(CAU + 0x0000000CU)` | data output register | \[47\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L47) |
| `CAU_DMAEN` | `REG32(CAU + 0x00000010U)` | DMA enable register | \[48\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L48) |
| `CAU_INTEN` | `REG32(CAU + 0x00000014U)` | interrupt enable register | \[49\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L49) |
| `CAU_STAT1` | `REG32(CAU + 0x00000018U)` | status register 1 | \[50\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L50) |
| `CAU_INTF` | `REG32(CAU + 0x0000001CU)` | interrupt flag register | \[51\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L51) |
| `CAU_KEY0H` | `REG32(CAU + 0x00000020U)` | key 0 high register | \[52\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L52) |
| `CAU_KEY0L` | `REG32(CAU + 0x00000024U)` | key 0 low register | \[53\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L53) |
| `CAU_KEY1H` | `REG32(CAU + 0x00000028U)` | key 1 high register | \[54\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L54) |
| `CAU_KEY1L` | `REG32(CAU + 0x0000002CU)` | key 1 low register | \[55\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L55) |
| `CAU_KEY2H` | `REG32(CAU + 0x00000030U)` | key 2 high register | \[56\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L56) |
| `CAU_KEY2L` | `REG32(CAU + 0x00000034U)` | key 2 low register | \[57\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L57) |
| `CAU_KEY3H` | `REG32(CAU + 0x00000038U)` | key 3 high register | \[58\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L58) |
| `CAU_KEY3L` | `REG32(CAU + 0x0000003CU)` | key 3 low register | \[59\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L59) |
| `CAU_IV0H` | `REG32(CAU + 0x00000040U)` | initial vector 0 high register | \[60\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L60) |
| `CAU_IV0L` | `REG32(CAU + 0x00000044U)` | initial vector 0 low register | \[61\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L61) |
| `CAU_IV1H` | `REG32(CAU + 0x00000048U)` | initial vector 1 high register | \[62\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L62) |
| `CAU_IV1L` | `REG32(CAU + 0x0000004CU)` | initial vector 1 low register | \[63\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L63) |
| `CAU_GCMCCMCTXSx(x)` | `REG32(CAU + 0x00000050U + (uint32_t)(4U * (x)))` | GCM or CCM mode context switch register, x = 0...7 | \[64\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L64) |
| `CAU_GCMCTXSx(x)` | `REG32(CAU + 0x00000070U + (uint32_t)(4U * (x)))` | GCM mode context switch register, x = 0...7 | \[65\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L65) |
| `CAU_CTL_KEY_SEL` | `BIT(0)` | key select | \[69\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L69) |
| `CAU_CTL_CAUDIR` | `BIT(2)` | algorithm direction | \[70\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L70) |
| `CAU_CTL_ALGM` | `(BITS(3,5) \| BIT(19))` | cryptographic algorithm mode | \[71\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L71) |
| `CAU_CTL_DATAM` | `BITS(6,7)` | data swapping selection | \[72\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L72) |
| `CAU_CTL_KEYM` | `BITS(8,9)` | key length selection when aes mode | \[73\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L73) |
| `CAU_CTL_FFLUSH` | `BIT(14)` | FIFO flush | \[74\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L74) |
| `CAU_CTL_CAUEN` | `BIT(15)` | cryptographic module enable | \[75\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L75) |
| `CAU_CTL_GCM_CCMPH` | `BITS(16,17)` | GCM CCM phase | \[76\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L76) |
| `CAU_CTL_NBPILB` | `BITS(20,23)` | number of bytes padding in last block | \[77\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L77) |
| `CAU_STAT0_IEM` | `BIT(0)` | IN FIFO empty flag | \[80\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L80) |
| `CAU_STAT0_INF` | `BIT(1)` | IN FIFO not full flag | \[81\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L81) |
| `CAU_STAT0_ONE` | `BIT(2)` | OUT FIFO not empty flag | \[82\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L82) |
| `CAU_STAT0_OFU` | `BIT(3)` | OUT FIFO full flag | \[83\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L83) |
| `CAU_STAT0_BUSY` | `BIT(4)` | busy flag | \[84\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L84) |
| `CAU_DI_DI` | `BITS(0,31)` | data input | \[87\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L87) |
| `CAU_DO_DO` | `BITS(0,31)` | data output | \[90\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L90) |
| `CAU_DMAEN_DMAIEN` | `BIT(0)` | IN FIFO DMA enable | \[93\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L93) |
| `CAU_DMAEN_DMAOEN` | `BIT(1)` | OUT FIFO DMA enable | \[94\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L94) |
| `CAU_INTEN_IINTEN` | `BIT(0)` | IN FIFO interrupt enable | \[97\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L97) |
| `CAU_INTEN_OINTEN` | `BIT(1)` | OUT FIFO interrupt enable | \[98\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L98) |
| `CAU_STAT1_ISTA` | `BIT(0)` | flag set when there is less than 4 words in IN FIFO | \[101\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L101) |
| `CAU_STAT1_OSTA` | `BIT(1)` | flag set when there is one or more word in OUT FIFO | \[102\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L102) |
| `CAU_INTF_IINTF` | `BIT(0)` | IN FIFO interrupt flag | \[105\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L105) |
| `CAU_INTF_OINTF` | `BIT(1)` | OUT FIFO interrupt flag | \[106\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L106) |
| `CAU_KEYXH_KEYXH` | `BITS(0,31)` | the key for des, tdes, aes | \[109\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L109) |
| `CAU_KEYXL_KEYXL` | `BITS(0,31)` | the key for des, tdes, aes | \[112\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L112) |
| `CAU_IVXH_IVXH` | `BITS(0,31)` | the initialization vector for des, tdes, aes | \[115\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L115) |
| `CAU_IVXL_IVXL` | `BITS(0,31)` | the initialization vector for des, tdes, aes | \[118\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L118) |
| `CAU_ENCRYPT` | `((uint32_t)0x00000000U)` | encrypt | \[174\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L174) |
| `CAU_DECRYPT` | `CAU_CTL_CAUDIR` | decrypt | \[175\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L175) |
| `CTL_ALGM(regval)` | `((BITS(3,5) & ((uint32_t)(regval) << 3U)) \| (BIT(19) & ((uint32_t)(regval) << 16U)))` | write value to CAU_CTL_ALGM bit field | \[177\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L177) |
| `CAU_MODE_TDES_ECB` | `CTL_ALGM(0)` | TDES-ECB (3DES Electronic codebook) | \[179\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L179) |
| `CAU_MODE_TDES_CBC` | `CTL_ALGM(1)` | TDES-CBC (3DES Cipher block chaining) | \[180\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L180) |
| `CAU_MODE_DES_ECB` | `CTL_ALGM(2)` | DES-ECB (simple DES Electronic codebook) | \[181\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L181) |
| `CAU_MODE_DES_CBC` | `CTL_ALGM(3)` | DES-CBC (simple DES Cipher block chaining) | \[182\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L182) |
| `CAU_MODE_AES_ECB` | `CTL_ALGM(4)` | AES-ECB (AES Electronic codebook) | \[183\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L183) |
| `CAU_MODE_AES_CBC` | `CTL_ALGM(5)` | AES-CBC (AES Cipher block chaining) | \[184\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L184) |
| `CAU_MODE_AES_CTR` | `CTL_ALGM(6)` | AES-CTR (AES counter mode) | \[185\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L185) |
| `CAU_MODE_AES_KEY` | `CTL_ALGM(7)` | AES decryption key preparation mode | \[186\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L186) |
| `CAU_MODE_AES_GCM` | `CTL_ALGM(8)` | AES-GCM (AES Galois/counter mode) | \[187\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L187) |
| `CAU_MODE_AES_CCM` | `CTL_ALGM(9)` | AES-CCM (AES combined cipher machine mode) | \[188\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L188) |
| `CAU_MODE_AES_CFB` | `CTL_ALGM(10)` | AES-CFB (cipher feedback mode) | \[189\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L189) |
| `CAU_MODE_AES_OFB` | `CTL_ALGM(11)` | AES-OFB (output feedback mode) | \[190\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L190) |
| `CTL_DATAM(regval)` | `(BITS(6,7) & ((uint32_t)(regval) << 6U))` | write value to CAU_CTL_DATAM bit field | \[192\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L192) |
| `CAU_SWAPPING_32BIT` | `CTL_DATAM(0)` | no swapping | \[193\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L193) |
| `CAU_SWAPPING_16BIT` | `CTL_DATAM(1)` | half-word swapping | \[194\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L194) |
| `CAU_SWAPPING_8BIT` | `CTL_DATAM(2)` | bytes swapping | \[195\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L195) |
| `CAU_SWAPPING_1BIT` | `CTL_DATAM(3)` | bit swapping | \[196\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L196) |
| `CAU_KEY` | `0x00000000U` | use the key from CAU register | \[198\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L198) |
| `CAU_EFUSE_KEY` | `0x00000001U` | use the key from EFUSE | \[199\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L199) |
| `CTL_KEYM(regval)` | `(BITS(8,9) & ((uint32_t)(regval) << 8U))` | write value to CAU_CTL_KEYM bit field | \[201\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L201) |
| `CAU_KEYSIZE_128BIT` | `CTL_KEYM(0)` | 128 bit key length | \[202\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L202) |
| `CAU_KEYSIZE_192BIT` | `CTL_KEYM(1)` | 192 bit key length | \[203\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L203) |
| `CAU_KEYSIZE_256BIT` | `CTL_KEYM(2)` | 256 bit key length | \[204\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L204) |
| `CTL_GCM_CCMPH(regval)` | `(BITS(16,17) & ((uint32_t)(regval) << 16U))` | write value to CAU_CTL_GCM_CCMPH bit field | \[206\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L206) |
| `CAU_PREPARE_PHASE` | `CTL_GCM_CCMPH(0)` | prepare phase | \[207\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L207) |
| `CAU_AAD_PHASE` | `CTL_GCM_CCMPH(1)` | AAD phase | \[208\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L208) |
| `CAU_ENCRYPT_DECRYPT_PHASE` | `CTL_GCM_CCMPH(2)` | encryption/decryption phase | \[209\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L209) |
| `CAU_TAG_PHASE` | `CTL_GCM_CCMPH(3)` | tag phase | \[210\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L210) |
| `CAU_PADDING_BYTES(regval)` | `(BITS(20, 23) & ((uint32_t)(regval) << 20U))` | — | \[212\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L212) |
| `CAU_FLAG_INFIFO_EMPTY` | `CAU_STAT0_IEM` | IN FIFO empty | \[215\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L215) |
| `CAU_FLAG_INFIFO_NO_FULL` | `CAU_STAT0_INF` | IN FIFO is not full | \[216\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L216) |
| `CAU_FLAG_OUTFIFO_NO_EMPTY` | `CAU_STAT0_ONE` | OUT FIFO not empty | \[217\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L217) |
| `CAU_FLAG_OUTFIFO_FULL` | `CAU_STAT0_OFU` | OUT FIFO is full | \[218\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L218) |
| `CAU_FLAG_BUSY` | `CAU_STAT0_BUSY` | the CAU core is busy | \[219\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L219) |
| `CAU_DMA_INFIFO` | `CAU_DMAEN_DMAIEN` | DMA input enable | \[222\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L222) |
| `CAU_DMA_OUTFIFO` | `CAU_DMAEN_DMAOEN` | DMA output enable | \[223\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L223) |
| `CAU_INT_INFIFO` | `CAU_INTEN_IINTEN` | IN FIFO Interrupt | \[226\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L226) |
| `CAU_INT_OUTFIFO` | `CAU_INTEN_OINTEN` | OUT FIFO Interrupt | \[227\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L227) |
| `CAU_FLAG_INFIFO` | `(CAU_STAT1_ISTA \| BIT(31))` | IN FIFO flag status | \[230\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L230) |
| `CAU_FLAG_OUTFIFO` | `(CAU_STAT1_OSTA \| BIT(31))` | OUT FIFO flag status | \[231\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L231) |
| `CAU_INT_FLAG_INFIFO` | `CAU_INTF_IINTF` | IN FIFO interrupt status | \[234\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L234) |
| `CAU_INT_FLAG_OUTFIFO` | `CAU_INTF_OINTF` | OUT FIFO interrupt status | \[235\](../GD32H73x_75x_standard_peripheral/Include/gd32h73x_75x_cau.h#L235) |

## 类型定义

共 4 个 typedef 声明。

### 122 行

```c
typedef struct {
    uint32_t key_0_high;   /*!< key 0 high */
    uint32_t key_0_low;    /*!< key 0 low  */
    uint32_t key_1_high;   /*!< key 1 high */
    uint32_t key_1_low;    /*!< key 1 low  */
    uint32_t key_2_high;   /*!< key 2 high */
    uint32_t key_2_low;    /*!< key 2 low  */
    uint32_t key_3_high;   /*!< key 3 high */
    uint32_t key_3_low;    /*!< key 3 low  */
} cau_key_parameter_struct;
```

### 134 行

```c
typedef struct {
    uint32_t iv_0_high;    /*!< init vector 0 high */
    uint32_t iv_0_low;     /*!< init vector 0 low  */
    uint32_t iv_1_high;    /*!< init vector 1 high */
    uint32_t iv_1_low;     /*!< init vector 1 low  */
} cau_iv_parameter_struct;
```

### 142 行

```c
typedef struct {
    uint32_t ctl_config;     /*!< current configuration */
    uint32_t iv_0_high;      /*!< init vector 0 high */
    uint32_t iv_0_low;       /*!< init vector 0 low  */
    uint32_t iv_1_high;      /*!< init vector 1 high */
    uint32_t iv_1_low;       /*!< init vector 1 low  */
    uint32_t key_0_high;     /*!< key 0 high */
    uint32_t key_0_low;      /*!< key 0 low  */
    uint32_t key_1_high;     /*!< key 1 high */
    uint32_t key_1_low;      /*!< key 1 low  */
    uint32_t key_2_high;     /*!< key 2 high */
    uint32_t key_2_low;      /*!< key 2 low  */
    uint32_t key_3_high;     /*!< key 3 high */
    uint32_t key_3_low;      /*!< key 3 low  */
    uint32_t gcmccmctxs[8];  /*!< GCM or CCM mode context switch */
    uint32_t gcmctxs[8];     /*!< GCM mode context switch */
} cau_context_parameter_struct;
```

### 161 行

```c
typedef struct {
    uint32_t alg_dir;      /*!< algorithm directory */
    uint8_t *key;          /*!< key */
    uint32_t key_size;     /*!< key size in bytes */
    uint8_t *iv;           /*!< initialization vector */
    uint32_t iv_size;      /*!< iv size in bytes */
    uint8_t *input;        /*!< input data */
    uint32_t in_length;    /*!< input data length in bytes */
    uint8_t *aad;          /*!< additional authentication data */
    uint32_t aad_size;     /*!< aad size */
} cau_parameter_struct;
```

## 外部变量

共 0 个非函数 extern 声明。

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
