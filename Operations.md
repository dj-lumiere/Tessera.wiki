# Operations

Disl has no infix or prefix operator sugar. Every operation is a named method call, which makes signedness and semantics explicit at every use site.

---

## No Sugar

The following operators do **not** exist in Disl:

| Absent syntax | Use instead                          |
|---------------|--------------------------------------|
| `+`           | `%a.add(%b)`                         |
| `-`           | `%a.sub(%b)`                         |
| `*`           | `%a.mul(%b)`                         |
| `&`           | `%a.bitand(%b)`                      |
| `\|`          | `%a.bitor(%b)`                       |
| `^`           | `%a.bitxor(%b)`                      |
| `~`           | `%a.bitnot()`                        |
| `==`          | `%a.eq(%b)`                          |
| `!=`          | `%a.ne(%b)`                          |
| `/`, `%`      | `%a.sdiv(%b)`, `%a.srem(%b)`, …      |
| `<`, `>`, …   | `%a.slt(%b)`, `%a.sgt(%b)`, …        |
| `<<`, `>>`    | `%a.shl(%b)`, `%a.ashr(%b)`, …       |
| `&&`, `\|\|`  | explicit `branch`                    |

---

## Prelude Functions

Auto-imported into every translation unit. All map directly to LLVM IR instructions via `template`:

```disl
@[external("llvm"), template("{result} = icmp slt {T} {%a}, {%b}")]
routine slt<T>(%a: T, %b: T) -> Bool
require T: typename
```

Called as member methods — `%a.slt(%b)`, `%val.bnot()`, etc.

---

### Integer Arithmetic

```disl
%c: I32 = %a.add(%b)   ; +
%c: I32 = %a.sub(%b)   ; -
%c: I32 = %a.mul(%b)   ; *
```

### Integer Bitwise

```disl
%c: I32 = %a.bitand(%b)   ; &
%c: I32 = %a.bitor(%b)    ; |
%c: I32 = %a.bitxor(%b)   ; ^
%c: I32 = %a.bitnot()     ; ~
```

### Integer Equality

```disl
%eq: Bool = %a.eq(%b)   ; ==  (also works for Bool)
%ne: Bool = %a.ne(%b)   ; !=
```

Implemented via `ieq<T>` / `ine<T>` in the prelude.

### Comparison — Signed

```disl
%r: Bool = %a.slt(%b)   ; a < b
%r: Bool = %a.sgt(%b)   ; a > b
%r: Bool = %a.sle(%b)   ; a <= b
%r: Bool = %a.sge(%b)   ; a >= b
```

### Comparison — Unsigned

Applies unsigned semantics to the same bit pattern.

```disl
%r: Bool = %a.ult(%b)   ; a < b  (unsigned)
%r: Bool = %a.ugt(%b)   ; a > b  (unsigned)
%r: Bool = %a.ule(%b)   ; a <= b (unsigned)
%r: Bool = %a.uge(%b)   ; a >= b (unsigned)
```

### Division and Remainder

Signedness must be explicit.

```disl
%q: I32 = %a.sdiv(%b)   ; quotient  (signed)
%r: I32 = %a.srem(%b)   ; remainder (signed)
%q: I32 = %a.udiv(%b)   ; quotient  (unsigned)
%r: I32 = %a.urem(%b)   ; remainder (unsigned)
```

### Shifts

```disl
%r: I32 = %val.shl(%amt)    ; left shift
%r: I32 = %val.ashr(%amt)   ; arithmetic right shift (sign-extends)
%r: I32 = %val.lshr(%amt)   ; logical right shift (zero-fills)
```

### Float Arithmetic

```disl
%c: F64 = %a.fadd(%b)   ; +
%c: F64 = %a.fsub(%b)   ; -
%c: F64 = %a.fmul(%b)   ; *
%c: F64 = %a.fdiv(%b)   ; /
```

### Float Comparison (ordered — false if either operand is NaN)

```disl
%r: Bool = %a.feq(%b)   ; ==
%r: Bool = %a.fne(%b)   ; !=
%r: Bool = %a.flt(%b)   ; <
%r: Bool = %a.fgt(%b)   ; >
%r: Bool = %a.fle(%b)   ; <=
%r: Bool = %a.fge(%b)   ; >=
```

### Type Conversions

Called as member methods with an explicit destination type parameter.

```disl
%y: I64 = %x.sext<I64>()      ; signed extension    (I32 → I64)
%y: I64 = %x.zext<I64>()      ; zero extension      (I32 → I64)
%y: I32 = %x.trunc<I32>()     ; truncation          (I64 → I32)
%y: U32 = %x.bitcast<U32>()   ; bit reinterpretation
%y: I32 = %x.fptosi<I32>()    ; float → integer
%y: F64 = %x.sitofp<F64>()    ; integer → float (signed)
%y: F64 = %x.fpext<F64>()     ; float extension     (F32 → F64)
%y: F32 = %x.fptrunc<F32>()   ; float truncation    (F64 → F32)
%y: I64 = #p.ptrtoint<I64>()  ; pointer → integer
#p: Ptr<T> = %x.inttoptr<Ptr<T>>()  ; integer → pointer
```

### Bit Builtins

```disl
%n: I32 = %x.popcount()              ; count of set bits
%n: I32 = %x.clz(%is_zero_undef)    ; count leading zeros
%n: I32 = %x.ctz(%is_zero_undef)    ; count trailing zeros
%y: I32 = %x.bswap()                ; reverse byte order
```

`clz` / `ctz`: pass `false` for well-defined behavior when `%x == 0`; pass `true` to allow undefined behavior (optimizer hint).

### Control

```disl
trap()   ; intentional crash — noreturn, lowered to llvm.trap
```

---

## Chaining

Pure value (`%`) operations may be chained when the intermediate has no meaningful name and the line stays readable (~100 chars).

```disl
; chaining allowed — type is I32 throughout, intermediate is anonymous
%result: I32 = %a.add(%b).mul(%c)

; explicit form — use when the intermediate has a name worth keeping
%sum:    I32 = %a.add(%b)
%result: I32 = %sum.mul(%c)
```

Loads (`:=`) and stores should not appear in a chain — each memory access must be a named statement.

### Argument Inlining

A single operation may also be inlined directly as an argument when the intermediate is a mechanical rename with no meaning of its own:

```disl
; before
%i_m1: I64 = %i.sub(1)
jump shift_children(%i_m1, #left, #right, %mid)

; inlined
jump shift_children(%i.sub(1), #left, #right, %mid)
```

The same constraints apply: pure `%` operations only, no loads, and the result should be obvious at the call site. Deeper nesting (an operation inside an operation as argument) should stay explicit.

---

## Examples

### Absolute Value

```disl
%neg: Bool = %x.slt(0)
%neg_x: I32 = 0.sub(%x)
%abs: I32 = %neg ? %neg_x : %x
```

### Max / Min

```disl
%gt: Bool = %a.sgt(%b)
%max: I32 = %gt ? %a : %b

%lt: Bool = %a.slt(%b)
%min: I32 = %lt ? %a : %b
```

### Bounds Check

```disl
%ok: Bool = %i.ult(%len)   ; 0 <= i < len (one unsigned compare)
branch %ok ? access() : trap()
```

### Bit Flags

```disl
const FLAG_A: I32 = 1
const FLAG_B: I32 = 2
const FLAG_C: I32 = 4

%ac:      I32 = FLAG_A.bitor(FLAG_C)
%has_a:   Bool = %flags.bitand(FLAG_A).ne(0)
%nb:      I32 = FLAG_B.bitnot()
%cleared: I32 = %flags.bitand(%nb)
```

### Float Epsilon Compare

```disl
%diff:  F64 = %a.fsub(%b)
%close: Bool = %diff.flt(1e-6)
```
