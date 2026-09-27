# Operations

Tessera has no infix or prefix operators. Every operation is a named call, so signedness and semantics are explicit at
every use site.

---

## No Sugar

| Absent syntax | Use instead                          |
|---------------|--------------------------------------|
| `+` `-` `*`   | `%a.add(%b)`, `%a.sub(%b)`, `%a.mul(%b)` |
| `/`, `%`      | `%a.sdiv(%b)`, `%a.srem(%b)`, `%a.udiv(%b)`, `%a.urem(%b)`; floats: `%a.fdiv(%b)` |
| `&` `\|` `^` `~` | `%a.bitand(%b)`, `%a.bitor(%b)`, `%a.bitxor(%b)`, `%a.bitnot()` |
| `==`, `!=`    | `%a.eq(%b)`, `%a.ne(%b)`             |
| `<`, `>`, …   | integers: `%a.slt(%b)`, `%a.ult(%b)`, …; floats: `%a.lt(%b)`, … |
| `<<`, `>>`    | `%a.shl(%b)`, `%a.ashr(%b)`, `%a.lshr(%b)` |
| `&&`, `\|\|`  | `%a.bitand(%b)` on `Bool` (both sides evaluated), or explicit `branch` |
| `-x`          | `0.sub(%x)`                          |

---

## Two Layers

Operations come in two layers:

| Layer              | Where                    | Form                        | Used by                     |
|--------------------|--------------------------|-----------------------------|-----------------------------|
| **Type methods**   | `stdlib/types/*.tess`    | `%a.add(%b)`                | user code                   |
| **Prelude intrinsics** | `stdlib/prelude.tess` | `add<I64>(%a, %b)`          | the type methods themselves |

The prelude intrinsics are free generic routines that map 1:1 to LLVM instructions through `@template`:

```tessera
@[external("llvm"), template("{result} = icmp slt {T} {%a}, {%b}")]
routine slt<T>(%a: T, %b: T) -> Bool
require T: typename
```

Each type then exposes them as member routines:

```tessera
routine I64.slt(%self: Self, %other: Self) -> Bool
    block entry():
        %r: Bool = slt<Self>(%self, %other)
        return(%r)
```

User code calls the method form. The intrinsic names don't always match the method names:

| Intrinsic (prelude)                   | Method (types)                        |
|---------------------------------------|---------------------------------------|
| `band`, `bor`, `bxor`, `bnot`         | `bitand`, `bitor`, `bitxor`, `bitnot` |
| `ieq`, `ine`                          | `eq`, `ne` (integers, `Bool`)         |
| `fadd`, `fsub`, `fmul`                | `add`, `sub`, `mul` (floats)          |
| `feq`, `fne`                          | `eq`, `ne` (floats)                   |
| `flt`, `fle`, `fgt`, `fge`            | `lt`, `le`, `gt`, `ge` (floats)       |
| `fdiv`                                | `fdiv` (floats)                       |
| `popcount`, `clz`, `ctz`, `bswap`     | `count_ones`, `leading_zeros`, `trailing_zeros`, `swap_bytes` |
| `sext`, `zext`, `trunc`, `sitofp`, `fptosi`, `fpext`, `fptrunc` | `to_iN`, `to_uN`, `to_fN` (below) |

Intrinsics without a method wrapper (`ptrtoint`, `inttoptr`) and conversions between types with no named method
are called in their free form with both
types spelled out, for example `ptrtoint<Ptr<T>, I64>(#p)`.

---

## Integer Methods

> **Planned change:** with the signed / unsigned type split in [Roadmap #37](Roadmap#open-questions), the `s` / `u`
> prefixed names below (`sdiv`, `slt`, `ashr`, `uto_f64`, …) become single names whose meaning follows the operand
> type (`div`, `lt`, `shr`), overflow and lossy conversions panic, and `_checked` / `_wrap` / `_clamp` forms cover the
> other behaviors.

Available on `I8`, `I16`, `I32`, `I64`, `I128`, and `I256` (`I256` has the core set: arithmetic, shifts, bitwise,
comparisons, division, bit counting, and checked / saturating / overflowing `add` and `sub`, but not yet the
mul-overflow, pow, log, and euclid families). `I128.umul_wide` / `smul_wide` give the full 256-bit product, and
`I256.udivrem` / `sdivrem` return quotient and remainder together. Both operands have the same type.

### Arithmetic

```tessera
%c: I32 = %a.add(%b)
%c: I32 = %a.sub(%b)
%c: I32 = %a.mul(%b)
%c: I32 = %a.abs()
%c: I32 = %a.min(%b)       ; signed
%c: I32 = %a.max(%b)       ; signed
```

### Division and Remainder (signedness explicit)

```tessera
%q: I32 = %a.sdiv(%b)      ; signed quotient
%r: I32 = %a.srem(%b)      ; signed remainder
%q: I32 = %a.udiv(%b)      ; unsigned quotient
%r: I32 = %a.urem(%b)      ; unsigned remainder
```

### Bitwise and Shifts

```tessera
%c: I32 = %a.bitand(%b)
%c: I32 = %a.bitor(%b)
%c: I32 = %a.bitxor(%b)
%c: I32 = %a.bitnot()

%r: I32 = %v.shl(%n)       ; left shift
%r: I32 = %v.ashr(%n)      ; arithmetic right shift (sign-fills)
%r: I32 = %v.lshr(%n)      ; logical right shift (zero-fills)
%r: I32 = %v.rotl(%n)      ; rotate left
%r: I32 = %v.rotr(%n)      ; rotate right
```

### Comparison

```tessera
%r: Bool = %a.eq(%b)
%r: Bool = %a.ne(%b)

%r: Bool = %a.slt(%b)      ; signed <      %r: Bool = %a.ult(%b)   ; unsigned <
%r: Bool = %a.sle(%b)      ; signed <=     %r: Bool = %a.ule(%b)   ; unsigned <=
%r: Bool = %a.sgt(%b)      ; signed >      %r: Bool = %a.ugt(%b)   ; unsigned >
%r: Bool = %a.sge(%b)      ; signed >=     %r: Bool = %a.uge(%b)   ; unsigned >=

%c: I32  = %a.compare(%b)  ; -1 / 0 / 1 (signed) — Compare<T>
%h: I64  = %a.hash()       ; xxh64 — Hash<T>
```

### Bit Counting

```tessera
%n: I32 = %x.count_ones()       ; popcount
%n: I32 = %x.leading_zeros()    ; clz, defined for 0 (= bit width)
%n: I32 = %x.trailing_zeros()   ; ctz, defined for 0 (= bit width)
%y: I32 = %x.swap_bytes()       ; bswap — I16 / I32 / I64
```

The raw intrinsics `clz<T>(%x, %is_zero_undef)` and `ctz<T>(…)` take a `Bool`. The methods pass `false`, which
keeps the result defined for 0. Pass `true` only as an optimizer hint when `%x` is known to be non-zero.

---

## Float Methods

Available on `F16`, `BF16`, `F32`, `F64`.

```tessera
%c: F64 = %a.add(%b)
%c: F64 = %a.sub(%b)
%c: F64 = %a.mul(%b)
%c: F64 = %a.fdiv(%b)
%c: F64 = %a.abs()
%c: F64 = %a.min(%b)
%c: F64 = %a.max(%b)

; ordered comparisons — false if either operand is NaN
%r: Bool = %a.eq(%b)
%r: Bool = %a.ne(%b)
%r: Bool = %a.lt(%b)
%r: Bool = %a.le(%b)
%r: Bool = %a.gt(%b)
%r: Bool = %a.ge(%b)

%c: I32 = %a.compare(%b)
%h: I64 = %a.hash()           ; hash of the bit pattern
```

---

## Bool Methods

```tessera
%c: Bool = %a.bitand(%b)      ; logical and (both sides evaluated)
%c: Bool = %a.bitor(%b)
%c: Bool = %a.bitxor(%b)
%c: Bool = %a.bitnot()        ; logical not
%r: Bool = %a.eq(%b)
%r: Bool = %a.ne(%b)
%n: I64  = %a.to_i64()        ; 0 / 1 — also to_i8, to_i32, zext<To>
```

---

## Type Conversions

| From | Methods |
|------|---------|
| `I8` … `I128` | `to_i8` … `to_i128` (truncate to a narrower type, sign-extend to a wider one); `to_uN` to a wider width (zero-extend); `to_f32`, `to_f64` (signed), `uto_f32`, `uto_f64` (unsigned); `to_be`, `from_be`, `to_le`, `from_le` |
| `F16` `BF16` `F32` `F64` | `to_f16`, `to_bf16`, `to_f32`, `to_f64`; `to_i8` … `to_i128`, `to_u8` … `to_u128` (toward zero, saturating: NaN gives 0, out-of-range values clamp); `to_bits` / `from_bits` (same-width integer); `to_degrees`, `to_radians` |
| `Bool` | `to_i8`, `to_i32`, `to_i64` |
| any | `bitcast<U>()`, `trunc<U>()` (`stdlib/conversions.tess`) |
| `Ptr<T>` | `cast<U>()` → `Ptr<U>` |

`to_uN` is the unsigned (zero-extending) widening. Since there are no unsigned types, it returns the signed type of
that width: `%b.to_u64()` is an `I64` holding `0..255` for an `I8`.

```tessera
%wide:   I64 = %x.to_i64()
%bytes:  I64 = %byte.to_u64()
%narrow: I8  = %wide.trunc<I8>()
%n:      I32 = %f.to_i32()
%addr:   I64 = ptrtoint<Ptr<T>, I64>(#p)
```

---

## Semantics

- **Wrapping arithmetic.** `add`, `sub`, `mul`, and `shl` lower to plain LLVM instructions without `nsw` / `nuw`,
  so overflow wraps in two's complement. The stdlib relies on this; `xxh64` depends on wrapping multiplication.
- **Division.** `sdiv` / `udiv` / `srem` / `urem` lower to the LLVM instructions of the same name. A zero divisor
  and `MIN.sdiv(-1)` are undefined behavior in LLVM, so check them yourself.
- **Shifts.** A shift amount ≥ the bit width yields an LLVM poison value. Keep the amount in `0..width-1`.
- **Floats.** IEEE 754. Comparisons are ordered: any comparison involving NaN is `false`, except `ne`, which is also
  ordered and therefore `false` for NaN too.

---

## Chaining

Pure `%` operations may be chained, and a single operation may be inlined as an argument or as a store value:

```tessera
%is_right: Bool = %node.bitand(1).ne(0)
jump loop(%i.add(1), %acc)
#self.length = %length.sub(1)
```

Loads (`:=`) never appear inside an expression; each memory access is its own named statement. For when to chain
and when to name an intermediate, see [Style Guide](Style-Guide#chaining-and-inlining).

---

## Examples

### Absolute Value

```tessera
%abs: I32 = %x.abs()

; spelled out
%neg:   Bool = %x.slt(0)
%neg_x: I32  = 0.sub(%x)
%abs2:  I32  = %neg ? %neg_x : %x
```

### Bounds Check

```tessera
%ok: Bool = %i.ult(%len)   ; 0 <= i < len in one unsigned compare
branch %ok ? access(%i) : trap()
```

### Bit Flags

```tessera
const FLAG_A: I32 = 1
const FLAG_B: I32 = 2
const FLAG_C: I32 = 4

%ac:      I32  = FLAG_A.bitor(FLAG_C)
%has_a:   Bool = %flags.bitand(FLAG_A).ne(0)
%cleared: I32  = %flags.bitand(FLAG_B.bitnot())
```

### Float Epsilon Compare

```tessera
%diff:  F64  = %a.sub(%b).abs()
%close: Bool = %diff.lt(1e-6)
```
