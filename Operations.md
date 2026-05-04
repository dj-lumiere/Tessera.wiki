# Operations

Disl provides 9 sugar operators and all other operations as prelude functions.

---

## Sugar Operators (9)

Operators the compiler knows directly — signedness-agnostic.

### Arithmetic

```disl
%c: I32 = %a + %b    ; addition
%c: I32 = %a - %b    ; subtraction
%c: I32 = %a * %b    ; multiplication
```

### Bitwise

```disl
%c: I32 = %a & %b    ; AND
%c: I32 = %a | %b    ; OR
%c: I32 = %a ^ %b    ; XOR
%c: I32 = ~%a        ; NOT
```

### Comparison

```disl
%eq: Bool = %a == %b    ; equal
%ne: Bool = %a != %b    ; not equal
```

### No Chaining

Each operator expression must be the sole operation on its right-hand side. Using the result of one operation as an operand to another in the same expression — chaining — is a compile error.

```disl
; ERROR — chained operators
%valid: Bool = (%a & %b) & %c
%cp: I32 = (%hi | %mid) | %lo

; CORRECT — use intermediate variables
%ab:    Bool = %a & %b
%valid: Bool = %ab & %c

%hm: I32 = %hi | %mid
%cp: I32 = %hm | %lo
```

---

## Rejected Sugar

The following operators are not in Disl. Use prelude functions instead.

| Missing operator     | Use instead                    | Reason                              |
|----------------------|--------------------------------|-------------------------------------|
| `/`, `%`             | `sdiv`, `srem`, `udiv`, `urem` | Signedness must be explicit         |
| `<`, `>`, `<=`, `>=` | `slt`, `sgt`, `sle`, `sge`     | Signedness must be explicit         |
| `<<`, `>>`           | `shl`, `ashr`, `lshr`          | Conflicts with `<` `>` and generics |
| `&&`, `\|\|`         | explicit branch                | Short-circuit complexity (v0.5+)    |

---

## Prelude Functions

Auto-imported — no `use` required.

All implemented as external LLVM functions (using `@symbol`):

```disl
@[external("llvm"), symbol("icmp slt")]
routine slt<T>(%a: T, %b: T) -> Bool
require T: typename
```

### Comparison — Signed

```disl
slt(%a, %b)    ; a < b  (signed less than)
sgt(%a, %b)    ; a > b  (signed greater than)
sle(%a, %b)    ; a <= b (signed less or equal)
sge(%a, %b)    ; a >= b (signed greater or equal)
```

### Comparison — Unsigned

Applies unsigned semantics to the same bit pattern.

```disl
ult(%a, %b)    ; a < b  (unsigned)
ugt(%a, %b)    ; a > b  (unsigned)
ule(%a, %b)    ; a <= b (unsigned)
uge(%a, %b)    ; a >= b (unsigned)
```

### Comparison — Float

```disl
feq(%a, %b)    ; a == b (float, ordered)
fne(%a, %b)    ; a != b (float, ordered)
flt(%a, %b)    ; a < b  (float, ordered)
fgt(%a, %b)    ; a > b  (float, ordered)
fle(%a, %b)    ; a <= b (float, ordered)
fge(%a, %b)    ; a >= b (float, ordered)
```

### Division — Signed

```disl
sdiv(%a, %b)   ; quotient (signed)
srem(%a, %b)   ; remainder (signed)
```

### Division — Unsigned

```disl
udiv(%a, %b)   ; quotient (unsigned)
urem(%a, %b)   ; remainder (unsigned)
```

### Shift

```disl
shl(%val, %amt)    ; left shift (<<)
ashr(%val, %amt)   ; arithmetic right shift (>> signed)
lshr(%val, %amt)   ; logical right shift (>> unsigned)
```

### Float Arithmetic

```disl
fadd(%a, %b)   ; +
fsub(%a, %b)   ; -
fmul(%a, %b)   ; *
fdiv(%a, %b)   ; /
```

### Type Conversions

```disl
sext<From, To>(%x)       ; signed extension  (I32 → I64)
zext<From, To>(%x)       ; zero extension    (I32 → I64)
trunc<From, To>(%x)      ; truncation        (I64 → I32)
bitcast<From, To>(%x)    ; bit reinterpretation
fptosi<From, To>(%x)     ; float → integer
sitofp<From, To>(%x)     ; integer → float (signed)
uitofp<From, To>(%x)     ; integer → float (unsigned)
fpext<From, To>(%x)      ; float extension   (F32 → F64)
fptrunc<From, To>(%x)    ; float truncation  (F64 → F32)
```

### Bit Builtins

```disl
popcount(%x)                    ; count of set bits
clz(%x, %is_zero_undef: Bool)   ; count leading zeros
ctz(%x, %is_zero_undef: Bool)   ; count trailing zeros
bswap(%x)                       ; reverse byte order
```

> `clz` and `ctz` take a second `Bool` argument: pass `false` for defined behavior when `%x == 0`, or `true` to allow
> undefined behavior (optimizer hint).

### Type Information

```disl
sizeof<T>()    ; byte size of T (compile-time constant)
alignof<T>()   ; alignment of T (compile-time constant)
```

### Control

```disl
trap()         ; intentional crash (@noreturn, lowered to llvm.trap)
```

---

## I8 Arithmetic

```disl
%c: I8 = '5'
%v: I8 = %c - '0'    ; I8 - I8 = I8 (extract numeric value)
```

- I8 arithmetic produces integer results
- I8 ↔ integer conversion requires explicit `bitcast`

---

## Examples

### Absolute Value

```disl
%abs: I32 = slt(%x, 0) ? -%x : %x
; or stdlib
%abs: I32 = abs_int(%x)
```

### Max / Min

```disl
%max: I32 = sgt(%a, %b) ? %a : %b
%min: I32 = slt(%a, %b) ? %a : %b
```

### Bounds Check

```disl
%ok: Bool = ult(%i, %len)   ; 0 <= i < len (one unsigned compare)
branch %ok ? access() : trap()
```

### Bit Flags

```disl
const FLAG_A: I32 = 1
const FLAG_B: I32 = 2
const FLAG_C: I32 = 4

%flags: I32 = FLAG_A | FLAG_C
%has_a: Bool = (%flags & FLAG_A) != 0
%cleared: I32 = %flags & ~FLAG_B
```

### Float Comparison

```disl
%close: Bool = flt(abs_float(%a - %b), 1e-6)
```
