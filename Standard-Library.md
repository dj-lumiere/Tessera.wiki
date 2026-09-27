# Standard Library

The stdlib lives in `stdlib/` and is written entirely in Tessera. Even integers, floats, `Bool`, and `Ptr` are
ordinary `record`s mapped to LLVM types with [`@llvm`](Attributes#llvm).

---

## Layout

```
stdlib/
├── prelude.tess              ; LLVM instruction intrinsics (auto-imported)
├── conversions.tess          ; T.bitcast<U>(), T.trunc<U>() for every type
├── memory.tess               ; Allocator, alloc/realloc/free/zero/copy, CSize bridging
├── io.tess                   ; print, println, print_int; eprint_slice, eprint_int (stderr)
├── panic.tess                ; TrapCode, panic, panic_msg
├── format.tess               ; Writer, Format, FdWriter, BufWriter, format_fixed, FormatSpec / format_with
├── ryu.tess                  ; shortest float-to-decimal (Ryu)
├── ryu_tables.tess           ; Ryu's 5^k tables (generated)
├── float_parse.tess          ; F64 / F32 / F16 / BF16 / F128 .parse (correctly rounded)
├── bignat.tess               ; BigNat<N>: fixed-capacity big naturals for exact float text
├── wide_div.tess             ; 2-by-1 and 3-by-2 limb division (divq on x86_64, Möller–Granlund elsewhere)
├── f128_math.tess            ; F128 math functions, erf, gamma (192-bit intermediate, Payne-Hanek)
├── f128_extra.tess           ; F128 sin_pi / cos_pi / tan_pi (exact reduction, correctly rounded)
├── f128_core/                ; CORE-MATH binary128 ports via RazorForge (MIT, LICENSE-CORE-MATH):
│                             ;   sqrt, hypot, cbrt, exp, exp2, exp10, exp_m1, ln, sin, cos, sin_cos,
│                             ;   asin, acos, atan, atan2 — correctly rounded, integer-only
├── hash.tess                 ; xxHash64
├── utf8.tess                 ; UTF-8 encode/decode
├── algorithm/
│   ├── concepts.tess         ; Equal, Hash, HashEqual, Compare, Priority, Iterator
│   └── sort.tess             ; List<T>.sort (stable hybrid merge sort)
├── collection/
│   ├── Array.tess            ; Array<T, N>
│   ├── ArrayIter.tess
│   ├── List.tess             ; List<T>
│   ├── ListIter.tess
│   ├── CircularList.tess            ; CircularList<T>
│   ├── CircularListIter.tess
│   ├── Dict.tess          ; Dict<K, V> (insertion-ordered)
│   ├── DictIter.tess
│   ├── Set.tess          ; Set<T> (insertion-ordered)
│   ├── SetIter.tess
│   ├── SortedDict.tess         ; SortedDict<K, V> (order statistics)
│   ├── SortedDictIter.tess
│   ├── SortedSet.tess         ; SortedSet<T> (order statistics)
│   ├── SortedSetIter.tess
│   ├── SortedList.tess        ; SortedList<T> (indexed sequence)
│   ├── SortedListIter.tess
│   └── PriorityQueue.tess    ; PriorityQueue<T>
└── types/
    ├── I8.tess  I16.tess  I32.tess  I64.tess  I128.tess  I256.tess
    ├── F16.tess  BF16.tess  F32.tess  F64.tess  F128.tess (software binary128)
    ├── Bool.tess  Void.tess  Unit.tess  Ptr.tess
    ├── Overflowing.tess      ; Overflowing<T>, the result of overflowing_* methods
    ├── Option.tess           ; Option<T>, KVPair<K, V>
    ├── Result.tess           ; Result<T, E>
    ├── String.tess           ; String
    ├── StringBytesIter.tess
    └── StringCharsIter.tess
```

---

## Prelude

`prelude.tess` is imported into every program automatically. It contains only `@external("llvm")` intrinsics,
generic over their operand type:

| Group                 | Intrinsics                                             |
|-----------------------|--------------------------------------------------------|
| Integer arithmetic    | `add`, `sub`, `mul`                                    |
| Signed / unsigned compare | `slt`, `sgt`, `sle`, `sge` / `ult`, `ugt`, `ule`, `uge` |
| Division              | `sdiv`, `srem`, `udiv`, `urem`                         |
| Bitwise               | `band`, `bor`, `bxor`, `bnot`                          |
| Equality              | `ieq`, `ine`                                           |
| Shifts                | `shl`, `ashr`, `lshr`                                  |
| Float arithmetic      | `fadd`, `fsub`, `fmul`, `fdiv`                         |
| Float compare (ordered) | `feq`, `fne`, `flt`, `fgt`, `fle`, `fge`             |
| Conversions           | `sext`, `zext`, `trunc`, `bitcast`, `fptosi`, `sitofp`, `fpext`, `fptrunc`, `ptrtoint`, `inttoptr` |
| Bit intrinsics        | `popcount`, `clz`, `ctz`, `bswap`                      |
| Control               | `trap()` (`@noreturn`)                                 |

User code normally calls the per-type methods that wrap these (`%a.add(%b)` rather than `add<I64>(%a, %b)`).
See [Operations → Two Layers](Operations#two-layers).

`sizeof<T>()`, `alignof<T>()`, `max(...)`, and `min(...)` in constant expressions are compiler intrinsics. They
aren't declared in the prelude.

---

## Core Types (`types/`)

| Type                  | Methods (summary)                                           |
|-----------------------|-------------------------------------------------------------|
| `I8` `I16` `I32` `I64` `I128` `I256` | arithmetic, `sdiv`/`udiv`/…, bitwise, shifts, `rotl`/`rotr`, signed and unsigned comparisons, `abs`/`min`/`max`/`clamp`, bit counting, `checked_*` / `saturating_*` / `wrapping_*` / `overflowing_*`, `pow`, `ilog`/`isqrt`, `eq`/`ne`/`compare`/`hash`, conversions; constants `MIN`, `MAX`, `BITS`, `UMAX` |
| `F16` `BF16` `F32` `F64` | `add`/`sub`/`mul`/`fdiv`, `lt`/`le`/`gt`/`ge`, `abs`/`min`/`max`/`clamp`, rounding, `sqrt` and the libm functions, `eq`/`ne`/`compare`/`hash`, conversions; constants `INFINITY`, `NEG_INFINITY`, `NAN`, `MAX`, `MIN`, `EPSILON`, `PI`, … |
| `Bool`                | `bitand`/`bitor`/`bitxor`/`bitnot`, `eq`/`ne`/`hash`, `to_i8`/`to_i32`/`to_i64` |
| `Ptr<T>`              | `ptr_eq`, `ptr_ne`, `is_null`, `is_not_null`, `offset`, `cast<U>` |
| `Void`                | —                                                           |
| `Unit`                | `Unit.value()`, `eq`, `hash` — the one-value type, for `Result<Unit, E>` |

Every core type except `Void` and `Ptr` conforms to `Equal`, `Hash`, and (except `Bool`) `Compare`. The full
method list is in [Operations](Operations).

---

## Memory (`memory.tess`)

```tessera
record Allocator
    alloc_fn:   Callable<@callconv("c"), (Ptr, CSize), Ptr>
    realloc_fn: Callable<@callconv("c"), (Ptr, Ptr, CSize), Ptr>
    free_fn:    Callable<@callconv("c"), (Ptr, Ptr), Void>
    state: Ptr

routine make_heap_allocator() -> Allocator          ; libc malloc / realloc / free

routine alloc<T>(#alloc: Ptr<Allocator>, %count: I64) -> Ptr<T>
routine realloc<T>(#alloc: Ptr<Allocator>, #ptr: Ptr<T>, %new_count: I64) -> Ptr<T>
routine free<T>(#alloc: Ptr<Allocator>, #ptr: Ptr<T>) -> Void
routine zero<T>(#ptr: Ptr<T>, %count: I64) -> Void
routine copy<T>(#dst: Ptr<T>, #src: Ptr<T>, %count: I64) -> Void

; FFI bridging, one definition per @target(size: …)
routine i64_to_csize(%n: I64) -> CSize
routine csize_to_i64(%n: CSize) -> I64
```

`alloc` and `realloc` return `null` on failure; the collections check for it and `trap()`. See
[Memory Model](Memory-Model#heap-allocation-allocator-pattern).

---

## I/O (`io.tess`)

Thin wrappers over POSIX `write(2)` on stdout:

```tessera
routine print(#str: Ptr<I8>, %len: I64) -> Void
routine println(#str: Ptr<I8>, %len: I64) -> Void
routine print_slice(%slice: String) -> Void
routine println_slice(%slice: String) -> Void
routine print_int(%n: I64) -> Void            ; no allocation (20-byte stack buffer)
```

```tessera
print_slice("hello, ")
println_slice("world")
print_int(-42)
```

---

## Formatting (`format.tess`)

Values are written into a `Writer`, any type with `write_bytes(#self, #data: Ptr<I8>, %length: I64)`. There's no
format string: each value is one visible call, nothing allocates unless the Writer does, and a type that can't be
formatted is a compile error instead of printf's undefined behavior.

```tessera
%out_val: FdWriter      = FdWriter.stdout()
#out:     Ptr<FdWriter> = alloca<FdWriter>([%out_val])
write_str(#out, "x = ")
%x.format(#out)
write_line(#out)
```

| Routine | Writes |
|---------|--------|
| `%n.format(#out)` | `I8` … `I256` as signed decimal |
| `%n.uformat(#out)` | the same bits as unsigned decimal |
| `%n.format_hex(#out)` | the bits in lowercase hex, no prefix |
| `%f.format(#out)` | `F16`, `BF16`, `F32`, `F64`, `F128`: the shortest decimal that reads back to the same value, laid out like Python's `repr` (`0.1`, `1.0`, `1e+16`, `5e-324`, `inf`, `NaN`, `-0.0`) |
| `%f.format_fixed(#out, %digits)` | the same floats with exactly `%digits` digits after the point, like C's `%.*f`, rounded from the exact value, ties to even (`0.125` at 2 is `0.12`) |
| `%b.format(#out)` | `true` / `false` |
| `%s.format(#out)`, `write_str(#out, %s)` | a `String`'s bytes |
| `write_line(#out)` | `"\n"` |

`FdWriter.stdout()` / `.stderr()` write straight to the file descriptor with no buffer. A failed write sets a flag
that `has_failed()` reports. `SliceWriter.new(#buffer, %capacity)` writes into a caller's buffer instead (no heap;
`as_string()` views the result, and text that doesn't fit sets `has_overflowed()`).

Float digits come from a port of [Ryu](https://github.com/ulfjack/ryu) (`ryu.tess`, with generated tables in
`ryu_tables.tess`). One deviation: digit removal stops at a single digit, so a value whose rounding interval spans a
power of ten prints the nearer one-digit number (BF16's smallest subnormal is `9e-41`, not `1e-40`). `F128` needs up to 36 digits, past Ryu's tables, so it uses Burger and Dybvig's exact method on `BigNat`s.
`format_fixed` works on `BigNat`s for every float type: it scales by a power of ten, shifts with round-half-even, and
prints every digit (an `F128` subnormal at full precision is 16,496 digits).

### Width, fill, and alignment

`format_with(#out, %value, %spec)` pads any `Format` value to `%spec.width` characters. It formats the value twice:
once into a `CountWriter` (which counts UTF-8 code points and writes nothing), then for real. So it needs no buffer,
and user types that conform to `Format` get padding too. Width counts code points, not terminal columns (see
[Roadmap](Roadmap#open-questions) #33).

```tessera
%n: I64 = -42
format_with(#out, %n, FormatSpec.new(6))                            ; "   -42"
format_with(#out, %n, FormatSpec.zero_padded(6))                    ; "-00042"
format_with(#out, %n, FormatSpec.new(6).with_align(Align.Left))     ; "-42   "
%s: String = "hé"
format_with(#out, %s, FormatSpec.new(6).with_align(Align.Center).with_fill("*"))   ; "**hé**"
```

`Align.AfterSign` right-aligns but puts the padding after a leading `-` or `+`; `FormatSpec.zero_padded` uses it
with `"0"`. The value's other forms are views, small records that conform to `Format`:

| View | Formats as |
|------|------------|
| `Hex<T> { value: %n }` | `%n.format_hex(#out)` |
| `Unsigned<T> { value: %n }` | `%n.uformat(#out)` |
| `Fixed<T> { value: %f, digits: 2 }` | `%f.format_fixed(#out, 2)` |

```tessera
%h: Hex<I32> = Hex<I32> { value: 48879 }
format_with(#out, %h, FormatSpec.zero_padded(8))                    ; "0000beef"
```

### Buffering

`BufWriter<W>` collects writes in a 4 KiB buffer and passes them to another Writer in large pieces. Nothing flushes by
itself (Tessera has no destructors), so call `flush()` before the program ends or reads input. A write of 4 KiB or more
flushes and goes straight through.

```tessera
#out: Ptr<BufWriter<FdWriter>> = alloca<BufWriter<FdWriter>>
#out.init(#fd)
%x.format(#out)
#out.flush()
```

---

## Parsing Floats (`float_parse.tess`)

`F64.parse`, `F32.parse`, `F16.parse`, `BF16.parse`, and `F128.parse` take a `String` and return `Result<T, ParseFloatError>`.
The result is correctly rounded (to nearest, ties to even) however many digits the text has.

```tessera
%parsed: Result<F64, ParseFloatError> = F64.parse("2.5e-3")
```

| Accepted | Examples |
|----------|----------|
| `[+-] digits [. digits] [(e\|E) [+-] digits]` | `1`, `-0.5`, `.5`, `5.`, `6.02e23`, `1E-7` |
| `[+-] inf \| infinity \| nan`, any case | `inf`, `-Infinity`, `NaN` |

`ParseFloatError.Empty` is for `""`; everything else that doesn't match, including surrounding whitespace, is
`ParseFloatError.Invalid`. The conversion is exact rather than fast: the value becomes a fraction of big naturals
(`BigNat<N>`, fixed capacity, no heap). Only the first significant digits are kept, the rest recorded as "some
nonzero digit was dropped": 800 for the formats up to `F64` and 11,600 for `F128`, enough because an exactly
halfway decimal has at most 767 (F64) or 11,563 (F128) significant digits.

`F128.parse_faithful` is the fast alternative for `F128`: no `BigNat`, a few hundred bytes of stack, and about 200
times quicker on a 36-digit input. It keeps 38 digits and multiplies by a table of 128-bit powers of ten, so the result
is one of the two `F128` values around the decimal (error below 1 ulp). It matches `F128.parse` except within about
2^-7 ulp of a halfway point: 1 in 1,499 random decimals differed in testing, and about half of exact halfway inputs.

---

## Hashing (`hash.tess`)

A reference xxHash64, bit-for-bit compatible with upstream. The core types' `hash()` methods and all
`Dict` / `Set` hashing go through it.

```tessera
routine xxh64(#data: Ptr<I8>, %len: I64, %seed: I64) -> I64      ; one-shot byte hash
routine xxh64_hash_i64(%v: I64, %seed: I64) -> I64               ; fast path for one 8-byte value
routine xxh64_combine2(%h1: I64, %h2: I64, %seed: I64) -> I64    ; combine two hashes
```

---

## UTF-8 (`utf8.tess`)

Codepoints are `I32`; bytes are `I8`.

```tessera
record Utf8Decoded
    codepoint: I32       ; -1 on malformed input
    next_pos:  I64

routine utf8_decode(#bytes: Ptr<I8>, %pos: I64, %len: I64) -> Utf8Decoded
routine utf8_encode(%cp: I32, #out: Ptr<I8>) -> I64   ; bytes written (1–4), 0 if invalid; #out needs 4 bytes
```

---

## String

```tessera
record String
conform Equal<String>, Compare<String>, Hash<String>
    data:   Ptr<I8>     ; null-terminated for C interop
    length: I64         ; byte count, excluding the terminator
```

- `String` is a non-owning, immutable view over UTF-8 bytes, analogous to Rust's `&str`.
- String literals desugar directly to a `String` constant, with no allocation.
- For heap-owned mutable buffers, use `List<I8>`, and build a view with `String.from_ptr`.
- The caller must make sure the bytes outlive the `String`.

```tessera
; construction
routine String.empty() -> Self
routine String.from_ptr(#data: Ptr<I8>, %length: I64) -> Self

; queries (by pointer)
routine String.is_empty(#self: Ptr<Self>) -> Bool
routine String.byte_at(#self: Ptr<Self>, %index: I64) -> I8              ; traps if out of bounds
routine String.slice(#self: Ptr<Self>, %start: I64, %end: I64) -> Self   ; [start, end), traps if invalid
routine String.starts_with(#self: Ptr<Self>, %prefix: String) -> Bool
routine String.ends_with(#self: Ptr<Self>, %suffix: String) -> Bool
routine String.find(#self: Ptr<Self>, %needle: String) -> Option<I64>    ; byte index of first match
routine String.contains(#self: Ptr<Self>, %needle: String) -> Bool

; Equal / Compare / Hash (by value)
routine String.eq(%self: Self, %other: Self) -> Bool
routine String.compare(%self: Self, %other: Self) -> I32                 ; bytewise, unsigned
routine String.hash(%self: Self) -> I64                                  ; xxh64 of the bytes

; allocating — caller frees the data with free<I8>
routine String.concat(%a: Self, %b: Self, #alloc: Ptr<Allocator>) -> Self

; iterators
routine String.bytes(#self: Ptr<Self>) -> StringBytesIter    ; Iterator<I8, StringBytesIter>
routine String.chars(#self: Ptr<Self>) -> StringCharsIter    ; Iterator<I32, StringCharsIter>; malformed → some(-1)
```

---

## Option and KVPair (`types/option.tess`)

`Option<T>` is the stdlib's "maybe" value, returned by iterators and `String.find`. `KVPair<K, V>` is what map
iterators yield. See [Collections](Collections#optiont).

---

## Result (`types/result.tess`)

`Result<T, E>` is either a success value or an error. It's for **expected failures**: malformed input, I/O errors,
allocation failure. Bugs (contract violations) still `trap()`.

```tessera
record Result<T, E>
conform Equal<Result<T, E>> require T: typename, E: typename, Equal<T>, Equal<E>
conform Hash<Result<T, E>>  require T: typename, E: typename, Hash<T>, Hash<E>
require T: typename, E: typename
    tag:   Bool     ; true = Ok
    value: T        ; meaningful only when tag is true
    error: E        ; meaningful only when tag is false

routine Result<T, E>.ok(%value: T) -> Self
routine Result<T, E>.err(%error: E) -> Self
routine Result<T, E>.is_ok(#self: Ptr<Self>) -> Bool
routine Result<T, E>.is_err(#self: Ptr<Self>) -> Bool
routine Result<T, E>.unwrap(#self: Ptr<Self>) -> T          ; traps on Err
routine Result<T, E>.unwrap_err(#self: Ptr<Self>) -> E      ; traps on Ok
```

- **Separate fields, not an overlay.** A `Result` held as a value is read with plain field extraction (`%r.tag`,
  `%r.value`), with no stack slot, cast, or load, at every propagation site. The cost is `sizeof<T>() + sizeof<E>()`
  instead of the max, which is negligible for the usual small error choices. The overlay pattern is for C unions (see
  [Examples → Manual Union](Examples-and-Patterns#manual-union-pattern)).
- The constructors zero the whole record, so the inactive field never holds uninitialized bytes.
- `Void` can't be `T` because it has no values. Use **`Result<Unit, E>`** for operations that only succeed or fail.
  `Unit` (`types/unit.tess`) is the zero-size type with exactly one value.

**Propagation.** There's no `?` operator, which would be a hidden early return. Propagation is spelled out:

```tessera
routine parse_request(%s: String) -> Result<Request, ParseError>
    block entry():
        %r:    Result<I64, ParseError>     = parse_int(%s)
        %ok:   Bool                        = %r.tag
        %e:    ParseError                  = %r.error
        %fail: Result<Request, ParseError> = Result<Request, ParseError>.err(%e)
        branch %ok ? got_len(%r.value) : return(%fail)

    block got_len(%len: I64):
        ; ...
```

Whether an inline terminator may take a pure expression, such as
`return(Result<Request, ParseError>.err(%r.error))`, to shorten this is an open question. See
[Roadmap](Roadmap#open-questions).

---

## Collections

See [Collections](Collections) for the full API.

| Collection         | Description                                   |
|--------------------|-----------------------------------------------|
| `Array<T, N>`      | Fixed-size inline array                       |
| `List<T>`          | Dynamic array                                 |
| `CircularList<T>`         | Double-ended queue                            |
| `Dict<K, V>`    | Hash map, iterates in insertion order         |
| `Set<T>`       | Hash set, iterates in insertion order         |
| `SortedDict<K, V>`   | Sorted map with order statistics              |
| `SortedSet<T>`      | Sorted set with order statistics              |
| `SortedList<T>`     | Sequence with O(log n) insert/remove at index |
| `PriorityQueue<T>` | Binary min-heap                               |

---

## Algorithms

- `List<T>.sort()` is a stable hybrid merge sort that requires `Compare<T>`.
- Concepts: `Equal`, `Hash`, `HashEqual`, `Compare`, `Priority`, `Iterator`.

See [Algorithms and Concepts](Algorithms-and-Concepts).
