# CMSIS GCC API 参考

> 根据此工程随附头文件和实现注释整理；不替代芯片参考手册。

## 来源

- 头文件：[cmsis_gcc.h](../CMSIS/cmsis_gcc.h)。
- 对应实现文件未随工程提供，或接口由 CMSIS/编译器内联实现。

## 函数 API

提取到 254 个顶层函数声明/内联函数。

### `__cmsis_start`

```c
__STATIC_FORCEINLINE __NO_RETURN void __cmsis_start(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:131](../CMSIS/cmsis_gcc.h#L131)。

### `__TZ_set_STACKSEAL_S`

```c
__STATIC_FORCEINLINE void __TZ_set_STACKSEAL_S(uint32_t* stackTop);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:199](../CMSIS/cmsis_gcc.h#L199)。

### `__ISB`

```c
__STATIC_FORCEINLINE void __ISB(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:258](../CMSIS/cmsis_gcc.h#L258)。

### `volatile`

```c
__ASM volatile(:::);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:260](../CMSIS/cmsis_gcc.h#L260)。

### `__DSB`

```c
__STATIC_FORCEINLINE void __DSB(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:269](../CMSIS/cmsis_gcc.h#L269)。

### `volatile`

```c
__ASM volatile(:::);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:271](../CMSIS/cmsis_gcc.h#L271)。

### `__DMB`

```c
__STATIC_FORCEINLINE void __DMB(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:280](../CMSIS/cmsis_gcc.h#L280)。

### `volatile`

```c
__ASM volatile(:::);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:282](../CMSIS/cmsis_gcc.h#L282)。

### `__REV`

```c
__STATIC_FORCEINLINE uint32_t __REV(uint32_t value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:292](../CMSIS/cmsis_gcc.h#L292)。

### `__builtin_bswap32`

```c
return __builtin_bswap32(value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:295](../CMSIS/cmsis_gcc.h#L295)。

### `__REV16`

```c
__STATIC_FORCEINLINE uint32_t __REV16(uint32_t value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:311](../CMSIS/cmsis_gcc.h#L311)。

### `__REVSH`

```c
__STATIC_FORCEINLINE int16_t __REVSH(int16_t value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:326](../CMSIS/cmsis_gcc.h#L326)。

### `__ROR`

```c
__STATIC_FORCEINLINE uint32_t __ROR(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:346](../CMSIS/cmsis_gcc.h#L346)。

### `__RBIT`

```c
__STATIC_FORCEINLINE uint32_t __RBIT(uint32_t value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:373](../CMSIS/cmsis_gcc.h#L373)。

### `__CLZ`

```c
__STATIC_FORCEINLINE uint8_t __CLZ(uint32_t value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:403](../CMSIS/cmsis_gcc.h#L403)。

### `__builtin_clz`

```c
return __builtin_clz(value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:418](../CMSIS/cmsis_gcc.h#L418)。

### `__LDREXB`

```c
__STATIC_FORCEINLINE uint8_t __LDREXB(volatile uint8_t *addr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:432](../CMSIS/cmsis_gcc.h#L432)。

### `volatile`

```c
__ASM volatile(: (result) : (*addr));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:437](../CMSIS/cmsis_gcc.h#L437)。

### `volatile`

```c
__ASM volatile(: (result) : (addr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:442](../CMSIS/cmsis_gcc.h#L442)。

### `__LDREXH`

```c
__STATIC_FORCEINLINE uint16_t __LDREXH(volatile uint16_t *addr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:454](../CMSIS/cmsis_gcc.h#L454)。

### `volatile`

```c
__ASM volatile(: (result) : (*addr));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:459](../CMSIS/cmsis_gcc.h#L459)。

### `volatile`

```c
__ASM volatile(: (result) : (addr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:464](../CMSIS/cmsis_gcc.h#L464)。

### `__LDREXW`

```c
__STATIC_FORCEINLINE uint32_t __LDREXW(volatile uint32_t *addr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:476](../CMSIS/cmsis_gcc.h#L476)。

### `volatile`

```c
__ASM volatile(: (result) : (*addr));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:480](../CMSIS/cmsis_gcc.h#L480)。

### `__STREXB`

```c
__STATIC_FORCEINLINE uint32_t __STREXB(uint8_t value, volatile uint8_t *addr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:493](../CMSIS/cmsis_gcc.h#L493)。

### `volatile`

```c
__ASM volatile(: (result), (*addr) : ((uint32_t)value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:497](../CMSIS/cmsis_gcc.h#L497)。

### `__STREXH`

```c
__STATIC_FORCEINLINE uint32_t __STREXH(uint16_t value, volatile uint16_t *addr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:510](../CMSIS/cmsis_gcc.h#L510)。

### `volatile`

```c
__ASM volatile(: (result), (*addr) : ((uint32_t)value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:514](../CMSIS/cmsis_gcc.h#L514)。

### `__STREXW`

```c
__STATIC_FORCEINLINE uint32_t __STREXW(uint32_t value, volatile uint32_t *addr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:527](../CMSIS/cmsis_gcc.h#L527)。

### `volatile`

```c
__ASM volatile(: (result), (*addr) : (value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:531](../CMSIS/cmsis_gcc.h#L531)。

### `__CLREX`

```c
__STATIC_FORCEINLINE void __CLREX(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:540](../CMSIS/cmsis_gcc.h#L540)。

### `volatile`

```c
__ASM volatile(:::);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:542](../CMSIS/cmsis_gcc.h#L542)。

### `__RRX`

```c
__STATIC_FORCEINLINE uint32_t __RRX(uint32_t value);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:593](../CMSIS/cmsis_gcc.h#L593)。

### `volatile`

```c
__ASM volatile(: __CMSIS_GCC_OUT_REG (result) : __CMSIS_GCC_USE_REG (value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:597](../CMSIS/cmsis_gcc.h#L597)。

### `__LDRBT`

```c
__STATIC_FORCEINLINE uint8_t __LDRBT(volatile uint8_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:608](../CMSIS/cmsis_gcc.h#L608)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:613](../CMSIS/cmsis_gcc.h#L613)。

### `volatile`

```c
__ASM volatile(: (result) : (ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:618](../CMSIS/cmsis_gcc.h#L618)。

### `__LDRHT`

```c
__STATIC_FORCEINLINE uint16_t __LDRHT(volatile uint16_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:630](../CMSIS/cmsis_gcc.h#L630)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:635](../CMSIS/cmsis_gcc.h#L635)。

### `volatile`

```c
__ASM volatile(: (result) : (ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:640](../CMSIS/cmsis_gcc.h#L640)。

### `__LDRT`

```c
__STATIC_FORCEINLINE uint32_t __LDRT(volatile uint32_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:652](../CMSIS/cmsis_gcc.h#L652)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:656](../CMSIS/cmsis_gcc.h#L656)。

### `__STRBT`

```c
__STATIC_FORCEINLINE void __STRBT(uint8_t value, volatile uint8_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:667](../CMSIS/cmsis_gcc.h#L667)。

### `volatile`

```c
__ASM volatile(: (*ptr) : ((uint32_t)value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:669](../CMSIS/cmsis_gcc.h#L669)。

### `__STRHT`

```c
__STATIC_FORCEINLINE void __STRHT(uint16_t value, volatile uint16_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:679](../CMSIS/cmsis_gcc.h#L679)。

### `volatile`

```c
__ASM volatile(: (*ptr) : ((uint32_t)value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:681](../CMSIS/cmsis_gcc.h#L681)。

### `__STRT`

```c
__STATIC_FORCEINLINE void __STRT(uint32_t value, volatile uint32_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:691](../CMSIS/cmsis_gcc.h#L691)。

### `volatile`

```c
__ASM volatile(: (*ptr) : (value));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:693](../CMSIS/cmsis_gcc.h#L693)。

### `__SSAT`

```c
__STATIC_FORCEINLINE int32_t __SSAT(int32_t val, uint32_t sat);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:707](../CMSIS/cmsis_gcc.h#L707)。

### `__USAT`

```c
__STATIC_FORCEINLINE uint32_t __USAT(int32_t val, uint32_t sat);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:732](../CMSIS/cmsis_gcc.h#L732)。

### `__LDAB`

```c
__STATIC_FORCEINLINE uint8_t __LDAB(volatile uint8_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:762](../CMSIS/cmsis_gcc.h#L762)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:766](../CMSIS/cmsis_gcc.h#L766)。

### `__LDAH`

```c
__STATIC_FORCEINLINE uint16_t __LDAH(volatile uint16_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:777](../CMSIS/cmsis_gcc.h#L777)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:781](../CMSIS/cmsis_gcc.h#L781)。

### `__LDA`

```c
__STATIC_FORCEINLINE uint32_t __LDA(volatile uint32_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:792](../CMSIS/cmsis_gcc.h#L792)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:796](../CMSIS/cmsis_gcc.h#L796)。

### `__STLB`

```c
__STATIC_FORCEINLINE void __STLB(uint8_t value, volatile uint8_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:807](../CMSIS/cmsis_gcc.h#L807)。

### `volatile`

```c
__ASM volatile(: (*ptr) : ((uint32_t)value) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:809](../CMSIS/cmsis_gcc.h#L809)。

### `__STLH`

```c
__STATIC_FORCEINLINE void __STLH(uint16_t value, volatile uint16_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:819](../CMSIS/cmsis_gcc.h#L819)。

### `volatile`

```c
__ASM volatile(: (*ptr) : ((uint32_t)value) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:821](../CMSIS/cmsis_gcc.h#L821)。

### `__STL`

```c
__STATIC_FORCEINLINE void __STL(uint32_t value, volatile uint32_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:831](../CMSIS/cmsis_gcc.h#L831)。

### `volatile`

```c
__ASM volatile(: (*ptr) : ((uint32_t)value) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:833](../CMSIS/cmsis_gcc.h#L833)。

### `__LDAEXB`

```c
__STATIC_FORCEINLINE uint8_t __LDAEXB(volatile uint8_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:843](../CMSIS/cmsis_gcc.h#L843)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:847](../CMSIS/cmsis_gcc.h#L847)。

### `__LDAEXH`

```c
__STATIC_FORCEINLINE uint16_t __LDAEXH(volatile uint16_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:858](../CMSIS/cmsis_gcc.h#L858)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:862](../CMSIS/cmsis_gcc.h#L862)。

### `__LDAEX`

```c
__STATIC_FORCEINLINE uint32_t __LDAEX(volatile uint32_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:873](../CMSIS/cmsis_gcc.h#L873)。

### `volatile`

```c
__ASM volatile(: (result) : (*ptr) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:877](../CMSIS/cmsis_gcc.h#L877)。

### `__STLEXB`

```c
__STATIC_FORCEINLINE uint32_t __STLEXB(uint8_t value, volatile uint8_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:890](../CMSIS/cmsis_gcc.h#L890)。

### `volatile`

```c
__ASM volatile(: (result), (*ptr) : ((uint32_t)value) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:894](../CMSIS/cmsis_gcc.h#L894)。

### `__STLEXH`

```c
__STATIC_FORCEINLINE uint32_t __STLEXH(uint16_t value, volatile uint16_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:907](../CMSIS/cmsis_gcc.h#L907)。

### `volatile`

```c
__ASM volatile(: (result), (*ptr) : ((uint32_t)value) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:911](../CMSIS/cmsis_gcc.h#L911)。

### `__STLEX`

```c
__STATIC_FORCEINLINE uint32_t __STLEX(uint32_t value, volatile uint32_t *ptr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:924](../CMSIS/cmsis_gcc.h#L924)。

### `volatile`

```c
__ASM volatile(: (result), (*ptr) : ((uint32_t)value) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:928](../CMSIS/cmsis_gcc.h#L928)。

### `__enable_irq`

```c
__STATIC_FORCEINLINE void __enable_irq(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:949](../CMSIS/cmsis_gcc.h#L949)。

### `volatile`

```c
__ASM volatile(: : :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:951](../CMSIS/cmsis_gcc.h#L951)。

### `__disable_irq`

```c
__STATIC_FORCEINLINE void __disable_irq(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:960](../CMSIS/cmsis_gcc.h#L960)。

### `volatile`

```c
__ASM volatile(: : :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:962](../CMSIS/cmsis_gcc.h#L962)。

### `__get_CONTROL`

```c
__STATIC_FORCEINLINE uint32_t __get_CONTROL(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:971](../CMSIS/cmsis_gcc.h#L971)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:975](../CMSIS/cmsis_gcc.h#L975)。

### `__TZ_get_CONTROL_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_CONTROL_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:986](../CMSIS/cmsis_gcc.h#L986)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:990](../CMSIS/cmsis_gcc.h#L990)。

### `__set_CONTROL`

```c
__STATIC_FORCEINLINE void __set_CONTROL(uint32_t control);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1001](../CMSIS/cmsis_gcc.h#L1001)。

### `volatile`

```c
__ASM volatile(: : (control) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1003](../CMSIS/cmsis_gcc.h#L1003)。

### `__TZ_set_CONTROL_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_CONTROL_NS(uint32_t control);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1014](../CMSIS/cmsis_gcc.h#L1014)。

### `volatile`

```c
__ASM volatile(: : (control) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1016](../CMSIS/cmsis_gcc.h#L1016)。

### `__get_IPSR`

```c
__STATIC_FORCEINLINE uint32_t __get_IPSR(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1027](../CMSIS/cmsis_gcc.h#L1027)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1031](../CMSIS/cmsis_gcc.h#L1031)。

### `__get_APSR`

```c
__STATIC_FORCEINLINE uint32_t __get_APSR(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1041](../CMSIS/cmsis_gcc.h#L1041)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1045](../CMSIS/cmsis_gcc.h#L1045)。

### `__get_xPSR`

```c
__STATIC_FORCEINLINE uint32_t __get_xPSR(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1055](../CMSIS/cmsis_gcc.h#L1055)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1059](../CMSIS/cmsis_gcc.h#L1059)。

### `__get_PSP`

```c
__STATIC_FORCEINLINE uint32_t __get_PSP(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1069](../CMSIS/cmsis_gcc.h#L1069)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1073](../CMSIS/cmsis_gcc.h#L1073)。

### `__TZ_get_PSP_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_PSP_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1084](../CMSIS/cmsis_gcc.h#L1084)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1088](../CMSIS/cmsis_gcc.h#L1088)。

### `__set_PSP`

```c
__STATIC_FORCEINLINE void __set_PSP(uint32_t topOfProcStack);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1099](../CMSIS/cmsis_gcc.h#L1099)。

### `volatile`

```c
__ASM volatile(: : (topOfProcStack) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1101](../CMSIS/cmsis_gcc.h#L1101)。

### `__TZ_set_PSP_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_PSP_NS(uint32_t topOfProcStack);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1111](../CMSIS/cmsis_gcc.h#L1111)。

### `volatile`

```c
__ASM volatile(: : (topOfProcStack) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1113](../CMSIS/cmsis_gcc.h#L1113)。

### `__get_MSP`

```c
__STATIC_FORCEINLINE uint32_t __get_MSP(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1123](../CMSIS/cmsis_gcc.h#L1123)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1127](../CMSIS/cmsis_gcc.h#L1127)。

### `__TZ_get_MSP_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_MSP_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1138](../CMSIS/cmsis_gcc.h#L1138)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1142](../CMSIS/cmsis_gcc.h#L1142)。

### `__set_MSP`

```c
__STATIC_FORCEINLINE void __set_MSP(uint32_t topOfMainStack);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1153](../CMSIS/cmsis_gcc.h#L1153)。

### `volatile`

```c
__ASM volatile(: : (topOfMainStack) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1155](../CMSIS/cmsis_gcc.h#L1155)。

### `__TZ_set_MSP_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_MSP_NS(uint32_t topOfMainStack);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1165](../CMSIS/cmsis_gcc.h#L1165)。

### `volatile`

```c
__ASM volatile(: : (topOfMainStack) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1167](../CMSIS/cmsis_gcc.h#L1167)。

### `__TZ_get_SP_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_SP_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1178](../CMSIS/cmsis_gcc.h#L1178)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1182](../CMSIS/cmsis_gcc.h#L1182)。

### `__TZ_set_SP_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_SP_NS(uint32_t topOfStack);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1192](../CMSIS/cmsis_gcc.h#L1192)。

### `volatile`

```c
__ASM volatile(: : (topOfStack) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1194](../CMSIS/cmsis_gcc.h#L1194)。

### `__get_PRIMASK`

```c
__STATIC_FORCEINLINE uint32_t __get_PRIMASK(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1204](../CMSIS/cmsis_gcc.h#L1204)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1208](../CMSIS/cmsis_gcc.h#L1208)。

### `__TZ_get_PRIMASK_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_PRIMASK_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1219](../CMSIS/cmsis_gcc.h#L1219)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1223](../CMSIS/cmsis_gcc.h#L1223)。

### `__set_PRIMASK`

```c
__STATIC_FORCEINLINE void __set_PRIMASK(uint32_t priMask);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1234](../CMSIS/cmsis_gcc.h#L1234)。

### `volatile`

```c
__ASM volatile(: : (priMask) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1236](../CMSIS/cmsis_gcc.h#L1236)。

### `__TZ_set_PRIMASK_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_PRIMASK_NS(uint32_t priMask);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1246](../CMSIS/cmsis_gcc.h#L1246)。

### `volatile`

```c
__ASM volatile(: : (priMask) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1248](../CMSIS/cmsis_gcc.h#L1248)。

### `__enable_fault_irq`

```c
__STATIC_FORCEINLINE void __enable_fault_irq(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1261](../CMSIS/cmsis_gcc.h#L1261)。

### `volatile`

```c
__ASM volatile(: : :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1263](../CMSIS/cmsis_gcc.h#L1263)。

### `__disable_fault_irq`

```c
__STATIC_FORCEINLINE void __disable_fault_irq(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1272](../CMSIS/cmsis_gcc.h#L1272)。

### `volatile`

```c
__ASM volatile(: : :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1274](../CMSIS/cmsis_gcc.h#L1274)。

### `__get_BASEPRI`

```c
__STATIC_FORCEINLINE uint32_t __get_BASEPRI(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1283](../CMSIS/cmsis_gcc.h#L1283)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1287](../CMSIS/cmsis_gcc.h#L1287)。

### `__TZ_get_BASEPRI_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_BASEPRI_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1298](../CMSIS/cmsis_gcc.h#L1298)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1302](../CMSIS/cmsis_gcc.h#L1302)。

### `__set_BASEPRI`

```c
__STATIC_FORCEINLINE void __set_BASEPRI(uint32_t basePri);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1313](../CMSIS/cmsis_gcc.h#L1313)。

### `volatile`

```c
__ASM volatile(: : (basePri) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1315](../CMSIS/cmsis_gcc.h#L1315)。

### `__TZ_set_BASEPRI_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_BASEPRI_NS(uint32_t basePri);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1325](../CMSIS/cmsis_gcc.h#L1325)。

### `volatile`

```c
__ASM volatile(: : (basePri) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1327](../CMSIS/cmsis_gcc.h#L1327)。

### `__set_BASEPRI_MAX`

```c
__STATIC_FORCEINLINE void __set_BASEPRI_MAX(uint32_t basePri);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1338](../CMSIS/cmsis_gcc.h#L1338)。

### `volatile`

```c
__ASM volatile(: : (basePri) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1340](../CMSIS/cmsis_gcc.h#L1340)。

### `__get_FAULTMASK`

```c
__STATIC_FORCEINLINE uint32_t __get_FAULTMASK(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1349](../CMSIS/cmsis_gcc.h#L1349)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1353](../CMSIS/cmsis_gcc.h#L1353)。

### `__TZ_get_FAULTMASK_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_FAULTMASK_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1364](../CMSIS/cmsis_gcc.h#L1364)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1368](../CMSIS/cmsis_gcc.h#L1368)。

### `__set_FAULTMASK`

```c
__STATIC_FORCEINLINE void __set_FAULTMASK(uint32_t faultMask);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1379](../CMSIS/cmsis_gcc.h#L1379)。

### `volatile`

```c
__ASM volatile(: : (faultMask) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1381](../CMSIS/cmsis_gcc.h#L1381)。

### `__TZ_set_FAULTMASK_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_FAULTMASK_NS(uint32_t faultMask);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1391](../CMSIS/cmsis_gcc.h#L1391)。

### `volatile`

```c
__ASM volatile(: : (faultMask) :);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1393](../CMSIS/cmsis_gcc.h#L1393)。

### `__get_PSPLIM`

```c
__STATIC_FORCEINLINE uint32_t __get_PSPLIM(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1414](../CMSIS/cmsis_gcc.h#L1414)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1422](../CMSIS/cmsis_gcc.h#L1422)。

### `__TZ_get_PSPLIM_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_PSPLIM_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1436](../CMSIS/cmsis_gcc.h#L1436)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1443](../CMSIS/cmsis_gcc.h#L1443)。

### `__set_PSPLIM`

```c
__STATIC_FORCEINLINE void __set_PSPLIM(uint32_t ProcStackPtrLimit);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1459](../CMSIS/cmsis_gcc.h#L1459)。

### `volatile`

```c
__ASM volatile(: : (ProcStackPtrLimit));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1466](../CMSIS/cmsis_gcc.h#L1466)。

### `__TZ_set_PSPLIM_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_PSPLIM_NS(uint32_t ProcStackPtrLimit);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1480](../CMSIS/cmsis_gcc.h#L1480)。

### `volatile`

```c
__ASM volatile(: : (ProcStackPtrLimit));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1486](../CMSIS/cmsis_gcc.h#L1486)。

### `__get_MSPLIM`

```c
__STATIC_FORCEINLINE uint32_t __get_MSPLIM(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1501](../CMSIS/cmsis_gcc.h#L1501)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1509](../CMSIS/cmsis_gcc.h#L1509)。

### `__TZ_get_MSPLIM_NS`

```c
__STATIC_FORCEINLINE uint32_t __TZ_get_MSPLIM_NS(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1524](../CMSIS/cmsis_gcc.h#L1524)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1531](../CMSIS/cmsis_gcc.h#L1531)。

### `__set_MSPLIM`

```c
__STATIC_FORCEINLINE void __set_MSPLIM(uint32_t MainStackPtrLimit);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1547](../CMSIS/cmsis_gcc.h#L1547)。

### `volatile`

```c
__ASM volatile(: : (MainStackPtrLimit));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1554](../CMSIS/cmsis_gcc.h#L1554)。

### `__TZ_set_MSPLIM_NS`

```c
__STATIC_FORCEINLINE void __TZ_set_MSPLIM_NS(uint32_t MainStackPtrLimit);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1568](../CMSIS/cmsis_gcc.h#L1568)。

### `volatile`

```c
__ASM volatile(: : (MainStackPtrLimit));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1574](../CMSIS/cmsis_gcc.h#L1574)。

### `__get_FPSCR`

```c
__STATIC_FORCEINLINE uint32_t __get_FPSCR(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1588](../CMSIS/cmsis_gcc.h#L1588)。

### `__builtin_arm_get_fpscr`

```c
return __builtin_arm_get_fpscr(void);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1596](../CMSIS/cmsis_gcc.h#L1596)。

### `volatile`

```c
__ASM volatile(: (result));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1600](../CMSIS/cmsis_gcc.h#L1600)。

### `__set_FPSCR`

```c
__STATIC_FORCEINLINE void __set_FPSCR(uint32_t fpscr);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1614](../CMSIS/cmsis_gcc.h#L1614)。

### `volatile`

```c
__ASM volatile(: : (fpscr) : ,);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1624](../CMSIS/cmsis_gcc.h#L1624)。

### `__SADD8`

```c
__STATIC_FORCEINLINE uint32_t __SADD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1643](../CMSIS/cmsis_gcc.h#L1643)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1647](../CMSIS/cmsis_gcc.h#L1647)。

### `__QADD8`

```c
__STATIC_FORCEINLINE uint32_t __QADD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1651](../CMSIS/cmsis_gcc.h#L1651)。

### `__SHADD8`

```c
__STATIC_FORCEINLINE uint32_t __SHADD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1659](../CMSIS/cmsis_gcc.h#L1659)。

### `__UADD8`

```c
__STATIC_FORCEINLINE uint32_t __UADD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1667](../CMSIS/cmsis_gcc.h#L1667)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1671](../CMSIS/cmsis_gcc.h#L1671)。

### `__UQADD8`

```c
__STATIC_FORCEINLINE uint32_t __UQADD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1675](../CMSIS/cmsis_gcc.h#L1675)。

### `__UHADD8`

```c
__STATIC_FORCEINLINE uint32_t __UHADD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1683](../CMSIS/cmsis_gcc.h#L1683)。

### `__SSUB8`

```c
__STATIC_FORCEINLINE uint32_t __SSUB8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1692](../CMSIS/cmsis_gcc.h#L1692)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1696](../CMSIS/cmsis_gcc.h#L1696)。

### `__QSUB8`

```c
__STATIC_FORCEINLINE uint32_t __QSUB8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1700](../CMSIS/cmsis_gcc.h#L1700)。

### `__SHSUB8`

```c
__STATIC_FORCEINLINE uint32_t __SHSUB8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1708](../CMSIS/cmsis_gcc.h#L1708)。

### `__USUB8`

```c
__STATIC_FORCEINLINE uint32_t __USUB8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1716](../CMSIS/cmsis_gcc.h#L1716)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1720](../CMSIS/cmsis_gcc.h#L1720)。

### `__UQSUB8`

```c
__STATIC_FORCEINLINE uint32_t __UQSUB8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1724](../CMSIS/cmsis_gcc.h#L1724)。

### `__UHSUB8`

```c
__STATIC_FORCEINLINE uint32_t __UHSUB8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1732](../CMSIS/cmsis_gcc.h#L1732)。

### `__SADD16`

```c
__STATIC_FORCEINLINE uint32_t __SADD16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1741](../CMSIS/cmsis_gcc.h#L1741)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1745](../CMSIS/cmsis_gcc.h#L1745)。

### `__QADD16`

```c
__STATIC_FORCEINLINE uint32_t __QADD16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1749](../CMSIS/cmsis_gcc.h#L1749)。

### `__SHADD16`

```c
__STATIC_FORCEINLINE uint32_t __SHADD16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1757](../CMSIS/cmsis_gcc.h#L1757)。

### `__UADD16`

```c
__STATIC_FORCEINLINE uint32_t __UADD16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1765](../CMSIS/cmsis_gcc.h#L1765)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1769](../CMSIS/cmsis_gcc.h#L1769)。

### `__UQADD16`

```c
__STATIC_FORCEINLINE uint32_t __UQADD16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1773](../CMSIS/cmsis_gcc.h#L1773)。

### `__UHADD16`

```c
__STATIC_FORCEINLINE uint32_t __UHADD16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1781](../CMSIS/cmsis_gcc.h#L1781)。

### `__SSUB16`

```c
__STATIC_FORCEINLINE uint32_t __SSUB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1789](../CMSIS/cmsis_gcc.h#L1789)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1793](../CMSIS/cmsis_gcc.h#L1793)。

### `__QSUB16`

```c
__STATIC_FORCEINLINE uint32_t __QSUB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1797](../CMSIS/cmsis_gcc.h#L1797)。

### `__SHSUB16`

```c
__STATIC_FORCEINLINE uint32_t __SHSUB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1805](../CMSIS/cmsis_gcc.h#L1805)。

### `__USUB16`

```c
__STATIC_FORCEINLINE uint32_t __USUB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1813](../CMSIS/cmsis_gcc.h#L1813)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1817](../CMSIS/cmsis_gcc.h#L1817)。

### `__UQSUB16`

```c
__STATIC_FORCEINLINE uint32_t __UQSUB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1821](../CMSIS/cmsis_gcc.h#L1821)。

### `__UHSUB16`

```c
__STATIC_FORCEINLINE uint32_t __UHSUB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1829](../CMSIS/cmsis_gcc.h#L1829)。

### `__SASX`

```c
__STATIC_FORCEINLINE uint32_t __SASX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1837](../CMSIS/cmsis_gcc.h#L1837)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1841](../CMSIS/cmsis_gcc.h#L1841)。

### `__QASX`

```c
__STATIC_FORCEINLINE uint32_t __QASX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1845](../CMSIS/cmsis_gcc.h#L1845)。

### `__SHASX`

```c
__STATIC_FORCEINLINE uint32_t __SHASX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1853](../CMSIS/cmsis_gcc.h#L1853)。

### `__UASX`

```c
__STATIC_FORCEINLINE uint32_t __UASX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1861](../CMSIS/cmsis_gcc.h#L1861)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1865](../CMSIS/cmsis_gcc.h#L1865)。

### `__UQASX`

```c
__STATIC_FORCEINLINE uint32_t __UQASX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1869](../CMSIS/cmsis_gcc.h#L1869)。

### `__UHASX`

```c
__STATIC_FORCEINLINE uint32_t __UHASX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1877](../CMSIS/cmsis_gcc.h#L1877)。

### `__SSAX`

```c
__STATIC_FORCEINLINE uint32_t __SSAX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1885](../CMSIS/cmsis_gcc.h#L1885)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1889](../CMSIS/cmsis_gcc.h#L1889)。

### `__QSAX`

```c
__STATIC_FORCEINLINE uint32_t __QSAX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1893](../CMSIS/cmsis_gcc.h#L1893)。

### `__SHSAX`

```c
__STATIC_FORCEINLINE uint32_t __SHSAX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1901](../CMSIS/cmsis_gcc.h#L1901)。

### `__USAX`

```c
__STATIC_FORCEINLINE uint32_t __USAX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1909](../CMSIS/cmsis_gcc.h#L1909)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1913](../CMSIS/cmsis_gcc.h#L1913)。

### `__UQSAX`

```c
__STATIC_FORCEINLINE uint32_t __UQSAX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1917](../CMSIS/cmsis_gcc.h#L1917)。

### `__UHSAX`

```c
__STATIC_FORCEINLINE uint32_t __UHSAX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1925](../CMSIS/cmsis_gcc.h#L1925)。

### `__USAD8`

```c
__STATIC_FORCEINLINE uint32_t __USAD8(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1933](../CMSIS/cmsis_gcc.h#L1933)。

### `__USADA8`

```c
__STATIC_FORCEINLINE uint32_t __USADA8(uint32_t op1, uint32_t op2, uint32_t op3);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1941](../CMSIS/cmsis_gcc.h#L1941)。

### `__UXTB16`

```c
__STATIC_FORCEINLINE uint32_t __UXTB16(uint32_t op1);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1965](../CMSIS/cmsis_gcc.h#L1965)。

### `__UXTAB16`

```c
__STATIC_FORCEINLINE uint32_t __UXTAB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1973](../CMSIS/cmsis_gcc.h#L1973)。

### `__SXTB16`

```c
__STATIC_FORCEINLINE uint32_t __SXTB16(uint32_t op1);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1981](../CMSIS/cmsis_gcc.h#L1981)。

### `__SXTB16_RORn`

```c
__STATIC_FORCEINLINE uint32_t __SXTB16_RORn(uint32_t op1, uint32_t rotate);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:1989](../CMSIS/cmsis_gcc.h#L1989)。

### `__SXTAB16`

```c
__STATIC_FORCEINLINE uint32_t __SXTAB16(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2000](../CMSIS/cmsis_gcc.h#L2000)。

### `__SXTAB16_RORn`

```c
__STATIC_FORCEINLINE uint32_t __SXTAB16_RORn(uint32_t op1, uint32_t op2, uint32_t rotate);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2008](../CMSIS/cmsis_gcc.h#L2008)。

### `__SMUAD`

```c
__STATIC_FORCEINLINE uint32_t __SMUAD(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2020](../CMSIS/cmsis_gcc.h#L2020)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2024](../CMSIS/cmsis_gcc.h#L2024)。

### `__SMUADX`

```c
__STATIC_FORCEINLINE uint32_t __SMUADX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2028](../CMSIS/cmsis_gcc.h#L2028)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2032](../CMSIS/cmsis_gcc.h#L2032)。

### `__SMLAD`

```c
__STATIC_FORCEINLINE uint32_t __SMLAD(uint32_t op1, uint32_t op2, uint32_t op3);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2036](../CMSIS/cmsis_gcc.h#L2036)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2), (op3));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2040](../CMSIS/cmsis_gcc.h#L2040)。

### `__SMLADX`

```c
__STATIC_FORCEINLINE uint32_t __SMLADX(uint32_t op1, uint32_t op2, uint32_t op3);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2044](../CMSIS/cmsis_gcc.h#L2044)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2), (op3));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2048](../CMSIS/cmsis_gcc.h#L2048)。

### `__SMLALD`

```c
__STATIC_FORCEINLINE uint64_t __SMLALD(uint32_t op1, uint32_t op2, uint64_t acc);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2052](../CMSIS/cmsis_gcc.h#L2052)。

### `volatile`

```c
__ASM volatile(: (llr.w32[0]), (llr.w32[1]): (op1), (op2) , (llr.w32[0]), (llr.w32[1]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2061](../CMSIS/cmsis_gcc.h#L2061)。

### `volatile`

```c
__ASM volatile(: (llr.w32[1]), (llr.w32[0]): (op1), (op2) , (llr.w32[1]), (llr.w32[0]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2063](../CMSIS/cmsis_gcc.h#L2063)。

### `__SMLALDX`

```c
__STATIC_FORCEINLINE uint64_t __SMLALDX(uint32_t op1, uint32_t op2, uint64_t acc);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2069](../CMSIS/cmsis_gcc.h#L2069)。

### `volatile`

```c
__ASM volatile(: (llr.w32[0]), (llr.w32[1]): (op1), (op2) , (llr.w32[0]), (llr.w32[1]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2078](../CMSIS/cmsis_gcc.h#L2078)。

### `volatile`

```c
__ASM volatile(: (llr.w32[1]), (llr.w32[0]): (op1), (op2) , (llr.w32[1]), (llr.w32[0]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2080](../CMSIS/cmsis_gcc.h#L2080)。

### `__SMUSD`

```c
__STATIC_FORCEINLINE uint32_t __SMUSD(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2086](../CMSIS/cmsis_gcc.h#L2086)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2090](../CMSIS/cmsis_gcc.h#L2090)。

### `__SMUSDX`

```c
__STATIC_FORCEINLINE uint32_t __SMUSDX(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2094](../CMSIS/cmsis_gcc.h#L2094)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2098](../CMSIS/cmsis_gcc.h#L2098)。

### `__SMLSD`

```c
__STATIC_FORCEINLINE uint32_t __SMLSD(uint32_t op1, uint32_t op2, uint32_t op3);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2102](../CMSIS/cmsis_gcc.h#L2102)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2), (op3));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2106](../CMSIS/cmsis_gcc.h#L2106)。

### `__SMLSDX`

```c
__STATIC_FORCEINLINE uint32_t __SMLSDX(uint32_t op1, uint32_t op2, uint32_t op3);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2110](../CMSIS/cmsis_gcc.h#L2110)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2), (op3));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2114](../CMSIS/cmsis_gcc.h#L2114)。

### `__SMLSLD`

```c
__STATIC_FORCEINLINE uint64_t __SMLSLD(uint32_t op1, uint32_t op2, uint64_t acc);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2118](../CMSIS/cmsis_gcc.h#L2118)。

### `volatile`

```c
__ASM volatile(: (llr.w32[0]), (llr.w32[1]): (op1), (op2) , (llr.w32[0]), (llr.w32[1]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2127](../CMSIS/cmsis_gcc.h#L2127)。

### `volatile`

```c
__ASM volatile(: (llr.w32[1]), (llr.w32[0]): (op1), (op2) , (llr.w32[1]), (llr.w32[0]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2129](../CMSIS/cmsis_gcc.h#L2129)。

### `__SMLSLDX`

```c
__STATIC_FORCEINLINE uint64_t __SMLSLDX(uint32_t op1, uint32_t op2, uint64_t acc);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2135](../CMSIS/cmsis_gcc.h#L2135)。

### `volatile`

```c
__ASM volatile(: (llr.w32[0]), (llr.w32[1]): (op1), (op2) , (llr.w32[0]), (llr.w32[1]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2144](../CMSIS/cmsis_gcc.h#L2144)。

### `volatile`

```c
__ASM volatile(: (llr.w32[1]), (llr.w32[0]): (op1), (op2) , (llr.w32[1]), (llr.w32[0]));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2146](../CMSIS/cmsis_gcc.h#L2146)。

### `__SEL`

```c
__STATIC_FORCEINLINE uint32_t __SEL(uint32_t op1, uint32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2152](../CMSIS/cmsis_gcc.h#L2152)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2156](../CMSIS/cmsis_gcc.h#L2156)。

### `__QADD`

```c
__STATIC_FORCEINLINE  int32_t __QADD(int32_t op1, int32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2160](../CMSIS/cmsis_gcc.h#L2160)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2164](../CMSIS/cmsis_gcc.h#L2164)。

### `__QSUB`

```c
__STATIC_FORCEINLINE  int32_t __QSUB(int32_t op1, int32_t op2);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2168](../CMSIS/cmsis_gcc.h#L2168)。

### `volatile`

```c
__ASM volatile(: (result) : (op1), (op2));
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2172](../CMSIS/cmsis_gcc.h#L2172)。

### `__SMMLA`

```c
__STATIC_FORCEINLINE int32_t __SMMLA(int32_t op1, int32_t op2, int32_t op3);
```

源码没有该函数的详细参数说明；请结合头文件声明和参考手册确认用法。

定义位置：[cmsis_gcc.h:2197](../CMSIS/cmsis_gcc.h#L2197)。

## 宏、寄存器与常量

共 44 个宏定义（不含 include guard）。

| 名称 | 定义/展开式 | 头文件注释 | 位置 |
|---|---|---|---|
| `__has_builtin(x)` | `(0)` | — | \[36\](../CMSIS/cmsis_gcc.h#L36) |
| `__ASM` | `__asm` | — | \[41\](../CMSIS/cmsis_gcc.h#L41) |
| `__INLINE` | `inline` | — | \[44\](../CMSIS/cmsis_gcc.h#L44) |
| `__STATIC_INLINE` | `static inline` | — | \[47\](../CMSIS/cmsis_gcc.h#L47) |
| `__STATIC_FORCEINLINE` | `__attribute__((always_inline)) static inline` | — | \[50\](../CMSIS/cmsis_gcc.h#L50) |
| `__NO_RETURN` | `__attribute__((__noreturn__))` | — | \[53\](../CMSIS/cmsis_gcc.h#L53) |
| `__USED` | `__attribute__((used))` | — | \[56\](../CMSIS/cmsis_gcc.h#L56) |
| `__WEAK` | `__attribute__((weak))` | — | \[59\](../CMSIS/cmsis_gcc.h#L59) |
| `__PACKED` | `__attribute__((packed, aligned(1)))` | — | \[62\](../CMSIS/cmsis_gcc.h#L62) |
| `__PACKED_STRUCT` | `struct __attribute__((packed, aligned(1)))` | — | \[65\](../CMSIS/cmsis_gcc.h#L65) |
| `__PACKED_UNION` | `union __attribute__((packed, aligned(1)))` | — | \[68\](../CMSIS/cmsis_gcc.h#L68) |
| `__UNALIGNED_UINT32(x)` | `(((struct T_UINT32 *)(x))->v)` | — | \[76\](../CMSIS/cmsis_gcc.h#L76) |
| `__UNALIGNED_UINT16_WRITE(addr, val)` | `(void)((((struct T_UINT16_WRITE *)(void *)(addr))->v) = (val))` | — | \[84\](../CMSIS/cmsis_gcc.h#L84) |
| `__UNALIGNED_UINT16_READ(addr)` | `(((const struct T_UINT16_READ *)(const void *)(addr))->v)` | — | \[92\](../CMSIS/cmsis_gcc.h#L92) |
| `__UNALIGNED_UINT32_WRITE(addr, val)` | `(void)((((struct T_UINT32_WRITE *)(void *)(addr))->v) = (val))` | — | \[100\](../CMSIS/cmsis_gcc.h#L100) |
| `__UNALIGNED_UINT32_READ(addr)` | `(((const struct T_UINT32_READ *)(const void *)(addr))->v)` | — | \[108\](../CMSIS/cmsis_gcc.h#L108) |
| `__ALIGNED(x)` | `__attribute__((aligned(x)))` | — | \[111\](../CMSIS/cmsis_gcc.h#L111) |
| `__RESTRICT` | `__restrict` | — | \[114\](../CMSIS/cmsis_gcc.h#L114) |
| `__COMPILER_BARRIER()` | `__ASM volatile("":::"memory")` | — | \[117\](../CMSIS/cmsis_gcc.h#L117) |
| `__PROGRAM_START` | `__cmsis_start` | — | \[166\](../CMSIS/cmsis_gcc.h#L166) |
| `__INITIAL_SP` | `__StackTop` | — | \[170\](../CMSIS/cmsis_gcc.h#L170) |
| `__STACK_LIMIT` | `__StackLimit` | — | \[174\](../CMSIS/cmsis_gcc.h#L174) |
| `__VECTOR_TABLE` | `__Vectors` | — | \[178\](../CMSIS/cmsis_gcc.h#L178) |
| `__VECTOR_TABLE_ATTRIBUTE` | `__attribute__((used, section(".vectors")))` | — | \[182\](../CMSIS/cmsis_gcc.h#L182) |
| `__STACK_SEAL` | `__StackSeal` | — | \[187\](../CMSIS/cmsis_gcc.h#L187) |
| `__TZ_STACK_SEAL_SIZE` | `8U` | — | \[191\](../CMSIS/cmsis_gcc.h#L191) |
| `__TZ_STACK_SEAL_VALUE` | `0xFEF5EDA5FEF5EDA5ULL` | — | \[195\](../CMSIS/cmsis_gcc.h#L195) |
| `__CMSIS_GCC_OUT_REG(r)` | `"=l" (r)` | — | \[215\](../CMSIS/cmsis_gcc.h#L215) |
| `__CMSIS_GCC_RW_REG(r)` | `"+l" (r)` | — | \[216\](../CMSIS/cmsis_gcc.h#L216) |
| `__CMSIS_GCC_USE_REG(r)` | `"l" (r)` | — | \[217\](../CMSIS/cmsis_gcc.h#L217) |
| `__CMSIS_GCC_OUT_REG(r)` | `"=r" (r)` | — | \[219\](../CMSIS/cmsis_gcc.h#L219) |
| `__CMSIS_GCC_RW_REG(r)` | `"+r" (r)` | — | \[220\](../CMSIS/cmsis_gcc.h#L220) |
| `__CMSIS_GCC_USE_REG(r)` | `"r" (r)` | — | \[221\](../CMSIS/cmsis_gcc.h#L221) |
| `__NOP()` | `__ASM volatile ("nop")` | — | \[228\](../CMSIS/cmsis_gcc.h#L228) |
| `__WFI()` | `__ASM volatile ("wfi":::"memory")` | — | \[234\](../CMSIS/cmsis_gcc.h#L234) |
| `__WFE()` | `__ASM volatile ("wfe":::"memory")` | — | \[242\](../CMSIS/cmsis_gcc.h#L242) |
| `__SEV()` | `__ASM volatile ("sev")` | — | \[249\](../CMSIS/cmsis_gcc.h#L249) |
| `__BKPT(value)` | `__ASM volatile ("bkpt "#value)` | — | \[364\](../CMSIS/cmsis_gcc.h#L364) |
| `__SSAT(ARG1, ARG2)` | `__extension__ ({ int32_t __RES, __ARG1 = (ARG1); __ASM volatile ("ssat %0, %1, %2" : "=r" (__RES) : "I" (ARG2), "r" (__ARG1) : "cc" ); __RES; })` | — | \[561\](../CMSIS/cmsis_gcc.h#L561) |
| `__USAT(ARG1, ARG2)` | `__extension__ ({ uint32_t __RES, __ARG1 = (ARG1); __ASM volatile ("usat %0, %1, %2" : "=r" (__RES) : "I" (ARG2), "r" (__ARG1) : "cc" ); __RES; })` | — | \[577\](../CMSIS/cmsis_gcc.h#L577) |
| `__SSAT16(ARG1, ARG2)` | `__extension__ ({ int32_t __RES, __ARG1 = (ARG1); __ASM volatile ("ssat16 %0, %1, %2" : "=r" (__RES) : "I" (ARG2), "r" (__ARG1) : "cc" ); __RES; })` | — | \[1949\](../CMSIS/cmsis_gcc.h#L1949) |
| `__USAT16(ARG1, ARG2)` | `__extension__ ({ uint32_t __RES, __ARG1 = (ARG1); __ASM volatile ("usat16 %0, %1, %2" : "=r" (__RES) : "I" (ARG2), "r" (__ARG1) : "cc" ); __RES; })` | — | \[1957\](../CMSIS/cmsis_gcc.h#L1957) |
| `__PKHBT(ARG1,ARG2,ARG3)` | `__extension__ ({ uint32_t __RES, __ARG1 = (ARG1), __ARG2 = (ARG2); __ASM ("pkhbt %0, %1, %2, lsl %3" : "=r" (__RES) : "r" (__ARG1), "r" (__ARG2), "I" (ARG3) ); __RES; })` | — | \[2177\](../CMSIS/cmsis_gcc.h#L2177) |
| `__PKHTB(ARG1,ARG2,ARG3)` | `__extension__ ({ uint32_t __RES, __ARG1 = (ARG1), __ARG2 = (ARG2); if (ARG3 == 0) __ASM ("pkhtb %0, %1, %2" : "=r" (__RES) : "r" (__ARG1), "r" (__ARG2) ); else __ASM ("pkhtb %0,...` | — | \[2185\](../CMSIS/cmsis_gcc.h#L2185) |

## 类型定义

共 2 个 typedef 声明。

### 135 行

```c
typedef struct {
    uint32_t const* src;
    uint32_t* dest;
    uint32_t  wlen;
  } __copy_table_t;
```

### 141 行

```c
typedef struct {
    uint32_t* dest;
    uint32_t  wlen;
  } __zero_table_t;
```

## 外部变量

共 4 个非函数 extern 声明。
- `extern const __copy_table_t __copy_table_start__;` — \[146\](../CMSIS/cmsis_gcc.h#L146)
- `extern const __copy_table_t __copy_table_end__;` — \[147\](../CMSIS/cmsis_gcc.h#L147)
- `extern const __zero_table_t __zero_table_start__;` — \[148\](../CMSIS/cmsis_gcc.h#L148)
- `extern const __zero_table_t __zero_table_end__;` — \[149\](../CMSIS/cmsis_gcc.h#L149)

## 说明

- 宏展开式按照源文件记录；多行定义在本表中折叠显示，过长展开式截断展示，完整内容请打开对应头文件位置。
- 条件编译、目标芯片和工具链会影响部分 API/宏是否可用。
- 未提供详细注释的行为不根据命名推断。
