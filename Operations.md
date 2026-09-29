# Operations

Tessera has no infix or prefix operators. Every operation is a named call, so what each step does is explicit at every
use site.

---

## No Sugar

| Absent syntax | Use instead                          |
|---------------|--------------------------------------|
| `+` `-` `*`   | `%a.add(%b)`, `%a.sub(%b)`, `%a.mul(%b)` |
| `/`, `%`      | `%a.div(%b)`, `%a.rem(%b)` (signed or unsigned by the operand type) |
| `&` `\|` `^` `~` | `%a.bitand(%b)`, `%a.bitor(%b)`, `%a.bitxor(%b)`, `%a.bitnot()` |
| `==`, `!=`    | `%a.eq(%b)`, `%a.ne(%b)`             |
| `<`, `>`, …   | `%a.lt(%b)`, `%a.gt(%b)`, `%a.le(%b)`, `%a.ge(%b)` |
| `<<`, `>>`    | `%a.shl(%b)`, `%a.shr(%b)` (arithmetic on `S`, logical on `U`) |
| `&&`, `\|\|`  | `%a.bitand(%b)` on `Bool` (both sides evaluated), or explicit `branch` |
| `-x`          | `%x.neg()`                           |

---

## Two Layers

Operations come in two layers:

| Layer              | Where                    | Form                        | Used by                     |
|--------------------|--------------------------|-----------------------------|-----------------------------|
| Type methods       | `stdlib/types/*.tess`    | `%a.add(%b)`                | user code                   |
| Prelude intrinsics | `stdlib/prelude.tess` | `add<S64>(%a, %b)`          | the type methods themselves |

The prelude intrinsics are free generic routines that map 1:1 to LLVM instructions through `@template`:

```tessera
@[external("llvm"), template("{result} = sdiv {T} {%a}, {%b}")]
routine sdiv<T>(%a: T, %b: T) -> T
require T: typename
```

Each type then exposes them as member routines, adding the checks the language promises:

```tessera
routine S64.div(%self: Self, %other: Self) -> Self
    block entry():
        // ... panic on a zero divisor or MIN.div(-1) ...
        %r : Self = sdiv<Self>(%self, %other)
        return(%r)
```

A method can also be the template itself. The ordered integer comparisons work this way, so the prelude has no
`slt` / `ult` family: signedness belongs to the type, and `S64.lt` is simply `icmp slt`.

```tessera
@[external("llvm"), template("{result} = icmp slt i64 {%self}, {%other}")]
routine S64.lt(%self: Self, %other: Self) -> Bool
```

User code calls the method form. Where LLVM has separate signed and unsigned instructions, the intrinsics keep both
names and the methods pick by type:

| Intrinsic (prelude)                   | Method (types)                        |
|---------------------------------------|---------------------------------------|
| `band`, `bor`, `bxor`, `bnot`         | `bitand`, `bitor`, `bitxor`, `bitnot` |
| `ieq`, `ine`                          | `eq`, `ne` (integers, `Bool`)         |
| `sdiv` / `udiv`, `srem` / `urem`, `ashr` / `lshr` | `div`, `rem`, `shr` on `S` / `U` types |
| `shl`                                 | `shl`                                 |
| `fadd`, `fsub`, `fmul`                | `add`, `sub`, `mul` (floats)          |
| `feq`, `fne`                          | `eq`, `ne` (floats)                   |
| `flt`, `fle`, `fgt`, `fge`            | `lt`, `le`, `gt`, `ge` (floats)       |
| `fdiv`, `frem`                        | `div`, `rem` (floats)                 |
| `popcount`, `clz`, `ctz`, `bswap`     | `count_ones`, `leading_zeros`, `trailing_zeros`, `swap_bytes` |
| `sext`, `zext`, `trunc`, `sitofp`, `uitofp`, `fpext`, `fptrunc` | `to_sN`, `to_uN`, `to_fN` (below) |

Intrinsics without a method wrapper (`ptrtoint`, `inttoptr`) and conversions between types with no named method
are called in their free form with both types spelled
out, for example `ptrtoint<Ptr<T>, U64>(%p)`.

---

## Integer Methods

Available on `S8` … `S256` and `U8` … `U256`. Both operands have the same type, and the type decides signedness:
`div`, `rem`, `lt`, `shr`, `min`, and `compare` are signed on `S` types and unsigned on `U` types. Operations that can
overflow panic with `TrapCode.Overflow`; see [Semantics](#semantics) for the `_checked`, `_wrap`, and `_clamp` forms.

### Arithmetic

```tessera
%c : S32 = %a.add(%b)  // panics on overflow
%c : S32 = %a.sub(%b)
%c : S32 = %a.mul(%b)
%c : S32 = %a.neg()  // S only
%c : S32 = %a.abs()  // S only; S32.MIN.abs() panics
%c : S32 = %a.pow(%e)
%c : S32 = %a.min(%b)
%c : S32 = %a.max(%b)
%d : U32 = %a.abs_diff(%b)  // |a - b| as the unsigned type, never overflows
%w : S64 = %a.mul_wide(%b)  // the full double-width product (up to 128-bit operands)
```

### Division and Remainder

```tessera
%q : S32 = %a.div(%b)  // truncates toward zero; panics on a zero divisor or MIN.div(-1)
%r : S32 = %a.rem(%b)  // sign follows %a
%q : S32 = %a.div_euclid(%b)
%r : S32 = %a.rem_euclid(%b)
%q : U32 = %u.div_ceil(%v)  // U only
```

### Bitwise and Shifts

```tessera
%c : S32 = %a.bitand(%b)
%c : S32 = %a.bitor(%b)
%c : S32 = %a.bitxor(%b)
%c : S32 = %a.bitnot()

%r : S32 = %v.shl(%n)  // left shift
%r : S32 = %v.shr(%n)  // right shift: arithmetic (sign-fills) on S, logical (zero-fills) on U
%r : S32 = %v.rotl(%n)  // rotate left
%r : S32 = %v.rotr(%n)  // rotate right
```

The shift amount has the same type as the value. A shift by `BITS` or more shifts every bit out: `shl` gives 0,
`shr` gives 0 on `U` types and the sign fill (0 or -1) on `S` types. A negative amount counts as out of range. This
is the arithmetic meaning (`x · 2ⁿ mod 2^w` is 0 for n ≥ w), and it keeps multi-word code simple:
`hi.shl(s).bitor(lo.shr(64.sub(s)))` is right at `s = 0` too, and `x.shr(a).shr(b)` is always `x.shr(a.add(b))`.
Masking the amount (Java, C#, x86) is a hardware artifact that differs between architectures and breaks both.
Trapping was the other candidate, since an oversized shift is often a bug, but the result is well defined
arithmetic, and code that wants the check has `shl_checked`. A variable amount costs a compare and a select; a
constant one costs nothing.
`shl_checked` / `shr_checked` return `.Absent` for an out-of-range amount, and `shl_wrap` / `shr_wrap` take it modulo
the width, as x86 hardware does. Rotation, where modulo the width is right, is `rotl` / `rotr`.

### Comparison

```tessera
%r : Bool = %a.eq(%b)
%r : Bool = %a.ne(%b)
%r : Bool = %a.lt(%b)  // also le, gt, ge
%r : Bool = %c.between(b'0', b'9')  // closed [lo, hi]
%r : Bool = %i.in_range(0, %len)  // half-open [lo, end)
%c : S32  = %a.compare(%b)  // -1 / 0 / 1 — Compare<T>
%h : U64  = %a.hash()  // xxh64 — Hash<T>
```

### Bit Counting

```tessera
%n : S32 = %x.count_ones()  // popcount
%n : S32 = %x.leading_zeros()  // clz, defined for 0 (= bit width)
%n : S32 = %x.trailing_zeros()  // ctz, defined for 0 (= bit width)
%y : S32 = %x.swap_bytes()  // bswap
```

The raw intrinsics `clz<T>(%x, %is_zero_undef)` and `ctz<T>(…)` take a `Bool`. The methods pass `false`, which
keeps the result defined for 0. Pass `true` only as an optimizer hint when `%x` is known to be non-zero.

### Byte

`Byte` is memory and has no arithmetic, but it has the methods text processing needs: `eq`, `ne`, `lt`, `le`,
`gt`, `ge`, `compare` (unsigned order), `hash`, `bitand`, `bitor`, `bitxor`, `bitnot`, `shl`, `shr` (logical), and
`to_u8`. For arithmetic, convert: `%b.to_u8()` or `U8.from_byte(%b)`.

---

## Float Methods

Available on `F16`, `BF16`, `F32`, `F64`, and `F128`.

```tessera
%c : F64 = %a.add(%b)
%c : F64 = %a.sub(%b)
%c : F64 = %a.mul(%b)
%c : F64 = %a.div(%b)
%c : F64 = %a.rem(%b)
%c : F64 = %a.abs()
%c : F64 = %a.min(%b)
%c : F64 = %a.max(%b)

// ordered comparisons — false if either operand is NaN
%r : Bool = %a.eq(%b)
%r : Bool = %a.ne(%b)
%r : Bool = %a.lt(%b)
%r : Bool = %a.le(%b)
%r : Bool = %a.gt(%b)
%r : Bool = %a.ge(%b)

%c : S32 = %a.compare(%b)
%h : U64 = %a.hash()  // hash of the bit pattern
```

---

## Bool Methods

```tessera
%c : Bool = %a.bitand(%b)  // logical and (both sides evaluated)
%c : Bool = %a.bitor(%b)
%c : Bool = %a.bitxor(%b)
%c : Bool = %a.bitnot()  // logical not
%r : Bool = %a.eq(%b)
%r : Bool = %a.ne(%b)
%n : U64  = %a.to_u64()  // 0 / 1 — also to_s8 … to_s128, to_u8 … to_u128
```

---

## Type Conversions

| From | Methods |
|------|---------|
| `S8` … `U256` | `to_s8` … `to_u256`: exact, panics when the value doesn't fit; `_checked`, `_wrap` (truncate / reinterpret), and `_clamp` forms for the lossy ones; `to_f32`, `to_f64`; `bits()` / `from_bits` (same-width `Bits`); `to_be`, `from_be`, `to_le`, `from_le` |
| `Byte` | `to_u8`; `U8.from_byte`, `S8.from_byte` |
| `U32` | `to_char` (panics on a surrogate or a value past 0x10FFFF), `to_char_checked` |
| `Char` | `to_u32` |
| `F16` `BF16` `F32` `F64` `F128` | `to_f16`, `to_bf16`, `to_f32`, `to_f64`, `to_f128`; `to_s8` … `to_u128` toward zero (panics on NaN or out of range), `_checked`, `_clamp` (NaN gives 0, out-of-range values saturate); `bits()` / `from_bits` (same-width `Bits`); `to_degrees`, `to_radians` |
| `Bool` | `to_s8` … `to_s128`, `to_u8` … `to_u128` |
| any | `bitcast<U>()`, `trunc<U>()` (`stdlib/conversions.tess`) |
| `Ptr<T>` | `cast<U>()` → `Ptr<U>` |

```tessera
%wide  : S64 = %x.to_s64()  // from S32: can't fail
%small : U8  = %n.to_u8()  // panics unless 0 <= n <= 255
%low   : U8  = %n.to_u8_wrap()  // the low 8 bits
%byte  : U8  = .from_byte(%b)
%bits  : U64 = .from_bits(%f.bits())
%n     : S32 = %f.to_s32_clamp()
%addr  : U64 = ptrtoint<Ptr<T>, U64>(%p)
```

---

## Semantics

- **Overflow panics.** `add`, `sub`, `mul`, `div`, `rem`, `neg`, `abs`, `pow`, and lossy conversions panic with
  `TrapCode.Overflow` when the mathematical result doesn't fit the type, and division by zero panics with
  `TrapCode.DivByZero`. Every such operation has explicit alternatives: `_checked` returns `Option<T>`, `_wrap` is
  modular (two's complement), and `_clamp` saturates. Hashes and PRNGs use `_wrap`; `xxh64` is written with
  `mul_wrap` and `add_wrap`.
- **Eager evaluation.** A call runs where it's written, even if a later `branch` wouldn't use it, and both sides of a
  value select (`%c ? %a : %b`) are evaluated. Compute an operation that is only valid on one path (`%length.sub(1)` when the length may be
  0) in that path's block, or as a `branch` arm argument, which is evaluated only when the arm is taken.
- **Shifts.** A shift by the bit width or more shifts every bit out (0, or the sign fill for `shr` on `S`); a
  variable amount costs a compare and a select, a constant one nothing. `_checked` / `_wrap` are the alternatives.
- **Floats.** IEEE 754. Comparisons are ordered: any comparison involving NaN is `false`, `ne` included.

---

## Chaining

Operations may be chained, and a single operation may be inlined as an argument or as a store value:

```tessera
%is_right : Bool = %node.bitand(1).ne(0)
jump loop(%i.add(1), %acc)
%self.length.store(%length.sub(1))
%count.load().add(1).store_into(%count)
```

A load or store is a method call like any other, so it chains too: `.load()` is written out wherever memory is read,
and the parts of a line run left to right. For when to chain and when to name an intermediate, see [Style Guide](Style-Guide#chaining-and-inlining).

---

## Examples

### Absolute Value

```tessera
%abs : S32 = %x.abs()  // panics for S32.MIN
%mag : U32 = %x.abs_diff(0)  // the magnitude as U32, defined for every input
```

### Bounds Check

```tessera
%ok : Bool = %i.lt(%len)  // indices and lengths are U64, so this is the whole check
branch %ok ? access(%i) : trap()
```

### Bit Flags

```tessera
preset FLAG_A: U32 = 1
preset FLAG_B: U32 = 2
preset FLAG_C: U32 = 4

%ac      : U32  = FLAG_A.bitor(FLAG_C)
%has_a   : Bool = %flags.bitand(FLAG_A).ne(0)
%cleared : U32  = %flags.bitand(FLAG_B.bitnot())
```

### Float Epsilon Compare

```tessera
%diff  : F64  = %a.sub(%b).abs()
%close : Bool = %diff.lt(1e-6)
```
