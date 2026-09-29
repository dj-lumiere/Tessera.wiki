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
├── io.tess                   ; the write(2) binding; printing is print / eprint (format.tess)
├── panic.tess                ; TrapCode, panic, panic_msg
├── format.tess               ; Writer, Represent, FdWriter, BufWriter, represent_fixed, FormatSpec / represent_with
├── diagnose.tess             ; Diagnose: values written as Tessera source ("a\n", b'A', .Present(3))
├── ryu.tess                  ; shortest float-to-decimal (Ryu)
├── ryu_tables.tess           ; Ryu's 5^k tables (generated)
├── float_parse.tess          ; F64 / F32 / F16 / BF16 / F128 .parse (correctly rounded)
├── bignat.tess               ; BigNat<N>: fixed-capacity big naturals for exact float text
├── wide_div.tess             ; 2-by-1 and 3-by-2 limb division (divq on x86_64, Möller–Granlund elsewhere)
├── div256.tess               ; U256 / S256 division (Knuth's algorithm D over wide_div's steps)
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
│   ├── SortedList.tess        ; SortedList<T> (sorted, duplicates kept)
│   ├── SortedListIter.tess
│   └── PriorityQueue.tess    ; PriorityQueue<T>
└── types/
    ├── S8.tess  S16.tess  S32.tess  S64.tess  S128.tess  S256.tess
    ├── U8.tess  U16.tess  U32.tess  U64.tess  U128.tess  U256.tess
    ├── Byte.tess             ; Byte
    ├── Char.tess             ; Char, a Unicode scalar value
    ├── F16.tess  BF16.tess  F32.tess  F64.tess  F128.tess (software binary128)
    ├── Bool.tess  Void.tess  Unit.tess  Ptr.tess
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
| Division              | `sdiv`, `srem`, `udiv`, `urem`, `frem`                 |
| Overflow and saturation | `sadd_overflows` … `umul_overflows`, `sadd_sat` … `usub_sat`, `smin` / `smax` / `umin` / `umax` |
| Bitwise               | `band`, `bor`, `bxor`, `bnot`                          |
| Equality              | `ieq`, `ine`                                           |
| Shifts                | `shl`, `ashr`, `lshr` (the three LLVM shift instructions) |
| Float arithmetic      | `fadd`, `fsub`, `fmul`, `fdiv`                         |
| Float compare (ordered) | `feq`, `fne`, `flt`, `fgt`, `fle`, `fge`             |
| Conversions           | `sext`, `zext`, `trunc`, `bitcast`, `fptosi`, `fptoui`, `sitofp`, `uitofp`, `fpext`, `fptrunc`, `ptrtoint`, `inttoptr` |
| Bit intrinsics        | `popcount`, `clz`, `ctz`, `bswap`                      |
| Control               | `trap()` (`@noreturn`)                                 |

User code normally calls the per-type methods that wrap these (`%a.add(%b)` rather than `add<S64>(%a, %b)`).
Ordered integer comparisons have no intrinsic: `S*.lt` and `U*.lt` are themselves templates for `icmp slt` /
`icmp ult`, since the type already says which.
See [Operations → Two Layers](Operations#two-layers).

`sizeof<T>()`, `alignof<T>()`, `max(...)`, and `min(...)` in constant expressions are compiler intrinsics. They
aren't declared in the prelude.

---

## Core Types (`types/`)

| Type                  | Methods (summary)                                           |
|-----------------------|-------------------------------------------------------------|
| `S8` … `S256`, `U8` … `U256` | arithmetic that panics on overflow, with `_checked` / `_wrap` / `_clamp` forms; `div`/`rem`/`div_euclid`, bitwise, shifts, `rotl`/`rotr`, comparisons, `min`/`max`/`clamp`, `abs`/`neg` (S), `abs_diff`, `mul_wide`, bit counting, `pow`, `ilog`/`isqrt`, `eq`/`ne`/`compare`/`hash`, conversions; constants `MIN`, `MAX`, `BITS` |
| `Byte`                | comparisons, `hash`, `bitand`/`bitor`/`bitxor`/`bitnot`, `shl`/`shr`, `to_u8` (no arithmetic) |
| `Char`                | comparisons, `hash`, `is_ascii`, `to_u32` |
| `F16` `BF16` `F32` `F64` `F128` | `add`/`sub`/`mul`/`div`/`rem`, `lt`/`le`/`gt`/`ge`, `abs`/`min`/`max`/`clamp`, rounding, `sqrt` and the libm functions, `eq`/`ne`/`compare`/`hash`, conversions; constants `INFINITY`, `NEG_INFINITY`, `NAN`, `MAX`, `MIN`, `EPSILON`, `PI`, … |
| `Bool`                | `bitand`/`bitor`/`bitxor`/`bitnot`, `eq`/`ne`/`hash`, `to_s8` … `to_s128`, `to_u8` … `to_u128` |
| `Ptr<T>`              | `ptr_eq`, `ptr_ne`, `is_null`, `is_not_null`, `offset`, `cast<U>` |
| `Void`                | none                                                        |
| `Unit`                | `Unit.value()`, `eq`, `hash`; the one-value type, for `Result<Unit, E>` |

Every core type except `Void`, `Ptr<T>`, and `Addr` conforms to `Equal`, `Hash`, and (except `Bool`) `Compare`. The full
method list is in [Operations](Operations).

---

## Memory (`memory.tess`)

```tessera
record Allocator
    alloc_fn   : Callable<@callconv("c"), (Addr, CSize), Addr>
    realloc_fn : Callable<@callconv("c"), (Addr, Addr, CSize), Addr>
    free_fn    : Callable<@callconv("c"), (Addr, Addr), Void>
    state      : Addr

routine make_heap_allocator() -> Allocator  // libc malloc / realloc / free

routine allocate<T>(%alloc: Ptr<Allocator>, %count: U64) -> Ptr<T>

routine reallocate<T>(%alloc: Ptr<Allocator>, %ptr: Ptr<T>, %new_count: U64) -> Ptr<T>

routine Ptr<T>.free(%self: Self,
        %alloc: Ptr<Allocator>) -> Void  // hand the block back to its allocator

routine Ptr<T>.zeroinit(%self: Self,
        %count: U64) -> Void  // all-zero bytes, padding included

routine copy<T>(%dst: Ptr<T>, %src: Ptr<T>, %count: U64) -> Void

/// FFI bridging, one definition per @target(size: …)
routine u64_to_csize(%n: U64) -> CSize

routine csize_to_u64(%n: CSize) -> U64
```

`alloc` and `realloc` return `null` on failure; the collections check for it and `trap()`. See
[Memory Model](Memory-Model#heap-allocation-allocator-pattern).

---

## I/O (`io.tess`)

`io.tess` holds the POSIX `write(2)` binding the writers use. Printing is formatting into a writer (next section):
`print` writes to stdout and `eprint` to stderr.

```tessera
print("hello, world\n")
print("{%name} is {%age} years old\n")
eprint("error: {%code}\n")
```

---

## Formatting (`format.tess`)

`write(%out, "x = {%x}, y = {%y}\n")` writes to any writer. The string is split at compile time and expands in
place, in order, into `write_str(%out, "x = ")`, `%x.represent(%out)`, and so on; nothing is allocated. A brace holds one
expression (`{%total.div(%count)}`, `{%node.value.load()}`), `{{` and `}}` are literal braces, and there are no format
options: pad or print hex with `represent_with` / `represent_hex` outside the string. The writer must be a named value.
`print(...)` and `eprint(...)` are `write` on `StdoutWriter.shared()` and `StderrWriter.shared()`, writers with
no state that stand for fd 1 and 2 (a null pointer, so nothing needs a slot).

This is sugar in a language that rejects operators, and the line between them is this: sugar may remove bookkeeping,
never the name of an operation. A run of `write_str` / `.represent` calls carries nothing but its order, so writing
it as one string loses nothing. `add` vs `add_wrap`, or `shr` on `S` vs `U`, is information an operator would erase.
Each value must conform to `Represent`, checked at compile time; a mismatched printf format is undefined behavior
instead.

Values are written into a `Writer`, any type with `write_bytes(%self, %data: Ptr<Byte>, %length: U64)`. There's no
format string: each value is one visible call, nothing allocates unless the Writer does, and a type that can't be
formatted is a compile error instead of printf's undefined behavior.

```tessera
%out_val : FdWriter = .stdout()
claim %out : Ptr<FdWriter>
%out.store(%out_val)
write_str(%out, "x = ")
%x.represent(%out)
write_line(%out)
```

| Routine | Writes |
|---------|--------|
| `%n.represent(%out)` | `S8` … `S256` and `U8` … `U256` in decimal |
| `%n.represent_hex(%out)` | the value in lowercase hex, no prefix (a negative `S` value prints its two's-complement bits) |
| `%c.represent(%out)` | a `Char` as UTF-8 |
| `%f.represent(%out)` | `F16`, `BF16`, `F32`, `F64`, `F128`: the shortest decimal that reads back to the same value, laid out like Python's `repr` (`0.1`, `1.0`, `1e+16`, `5e-324`, `inf`, `NaN`, `-0.0`) |
| `%f.represent_fixed(%out, %digits)` | the same floats with exactly `%digits` digits after the point, like C's `%.*f`, rounded from the exact value, ties to even (`0.125` at 2 is `0.12`) |
| `%b.represent(%out)` | `true` / `false` |
| `%s.represent(%out)`, `write_str(%out, %s)` | a `String`'s bytes |
| `%p.represent(%out)` | a `Ptr<T>` or `Addr` as its address in hex after `0x`, no leading zeros (`0x7ffd5e8c1a40`, null is `0x0`); never what it points to |
| `%a.represent(%out)` | an `Array<T, N>` as `[1, 2, 3]`, each element diagnosed (`["a", "b"]`) |
| `%o.represent(%out)` | an `Option` as `Present(3)` / `Absent`, a `Result` as `Success(3)` / `Failure("no")`, the payload diagnosed |
| `write_line(%out)` | `"\n"` |

`FdWriter.stdout()` / `.stderr()` write straight to the file descriptor with no buffer. A failed write sets a flag
that `has_failed()` reports. `SliceWriter.construct(%buffer, %capacity)` writes into a caller's buffer instead (no heap;
`to_string()` views the result, and text that doesn't fit sets `has_overflowed()`). A `List<Byte>` is a writer too,
for text of unknown length: `write(%buf, "...")` appends and grows through the list's allocator, and
`%buf.to_string()` views it (there's no separate string builder).

Float digits come from a port of [Ryu](https://github.com/ulfjack/ryu) (`ryu.tess`, with generated tables in
`ryu_tables.tess`). One deviation: digit removal stops at a single digit, so a value whose rounding interval spans a
power of ten prints the nearer one-digit number (BF16's smallest subnormal is `9e-41`, not `1e-40`). `F128` needs up
to 36 digits, past Ryu's tables, so it uses Burger and Dybvig's exact method on `BigNat`s.
Precision is a float method rather than a `FormatSpec` field, because a generic `represent_with` has no way to hand a
precision to the type it pads. `represent_fixed` works on `BigNat`s for every float type: it scales by a power of ten, shifts with round-half-even, and
prints every digit (an `F128` subnormal at full precision is 16,496 digits).

### Width, fill, and alignment

`represent_with(%out, %value, %spec)` pads any `Represent` value to `%spec.width` characters. It formats the value twice:
once into a `CountWriter` (which counts UTF-8 code points and writes nothing), then for real. So it needs no buffer,
and user types that conform to `Represent` get padding too. Width counts code points, not terminal columns (see
[Roadmap](Roadmap#open-questions) #33).

```tessera
%n : S64 = -42
represent_with(%out, %n, FormatSpec.construct(6))  // "   -42"
represent_with(%out, %n, FormatSpec.zero_padded(6))  // "-00042"
represent_with(%out, %n, FormatSpec.construct(6).with_align(Align.Left))  // "-42   "
%s : String = "hé"
represent_with(%out, %s, FormatSpec.construct(6).with_align(Align.Center).with_fill("*"))  // "**hé**"
```

`Align.AfterSign` right-aligns but puts the padding after a leading `-` or `+`; `FormatSpec.zero_padded` uses it
with `"0"`. The value's other forms are views, small records that conform to `Represent`:

| View | Formats as |
|------|------------|
| `Hex<T> { value: %n }` | `%n.represent_hex(%out)` |
| `Fixed<T> { value: %f, digits: 2 }` | `%f.represent_fixed(%out, 2)` |

```tessera
%h : Hex<S32> = Hex<S32> { value: 48879 }
represent_with(%out, %h, FormatSpec.zero_padded(8))  // "0000beef"
```

### Diagnose (`diagnose.tess`)

`Represent` is the program's output; `Diagnose` writes a value as a programmer reads it, as Tessera source where there
is a literal for it: `%v.diagnose(%out)`. A `String` diagnoses in quotes with escapes (`"tab\there\n"`), a `Char` as
`'A'`, a `Byte` as `b'A'` (`b'\x7f'` when it isn't printable ASCII), an `Option` as `.Present(3)` / `.Absent`, a `Result`
as `.Success(3)` / `.Failure("no")`, and an `Array` as `[1, 2, 3]`. Numbers, `Bool`, and pointers write what `represent` writes.

They are two concepts, not one routine with a style argument: a pair that means nothing (a `String` as hex) is then a
compile error rather than a run-time one, only the styles a program uses are linked in, and a new style doesn't break
every exhaustive `when` over a style choice.

### Deriving

A record or choice gets `represent` and `diagnose` written for it with
[`@derive(Represent, Diagnose)`](Attributes#derive): `Point { x: 1, name: "a" }` either way, and a choice member as
`Red` / `Color.Red`. A type without it gets nothing and must declare the routine. A conformance never generates code
by itself: if it did, a misspelled routine would be silently replaced by a derived one.

Inside an aggregate (a derived record, a collection, an `Array`, `Option`, `Result`), `represent` writes the parts with
`diagnose`, so a string keeps its quotes, as Python's `str` of a list uses `repr`: `["a", "b"]`, `Present("a")`.

### Buffering

`BufWriter<W>` collects writes in a 4 KiB buffer and passes them to another Writer in large pieces. Nothing flushes by
itself (Tessera has no destructors), so call `flush()` before the program ends or reads input. A write of 4 KiB or more
flushes and goes straight through.

```tessera
claim %out : Ptr<BufWriter<FdWriter>>
%out.construct(%fd)
%x.represent(%out)
%out.flush()
```

---

## Parsing Floats (`float_parse.tess`)

`F64.parse`, `F32.parse`, `F16.parse`, `BF16.parse`, and `F128.parse` take a `String` and return `Result<T, ParseFloatError>`.
The result is correctly rounded (to nearest, ties to even) however many digits the text has.

```tessera
%parsed : Result<F64, ParseFloatError> = F64.parse("2.5e-3")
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
routine xxh64(%data: Ptr<Byte>, %len: U64, %seed: U64) -> U64  // one-shot byte hash

routine xxh64_hash_u64(%v: U64, %seed: U64) -> U64  // fast path for one 8-byte value

routine xxh64_combine2(%h1: U64, %h2: U64, %seed: U64) -> U64  // combine two hashes
```

---

## UTF-8 (`utf8.tess`)

Text is `Char` (a Unicode scalar value); bytes are `Byte` in `Ptr<Byte>` buffers.

```tessera
record Utf8Decoded
    char     : Char  // U+FFFD on malformed input
    next_pos : U64  // %pos on malformed input
    ok       : Bool

routine utf8_decode(%bytes: Ptr<Byte>, %pos: U64, %len: U64) -> Utf8Decoded

routine utf8_encode(%char: Char,
        %out: Ptr<Byte>) -> U64  // bytes written (1–4); %out needs 4 bytes
```

---

## String

```tessera
record String
conform Equal<String>, Compare<String>, Hash<String>
    data   : Ptr<Byte>  // null-terminated for C interop
    length : U64  // byte count, excluding the terminator
```

- `String` is a non-owning, immutable view over UTF-8 bytes, analogous to Rust's `&str`.
- String literals desugar directly to a `String` constant, with no allocation.
- For heap-owned mutable buffers, use `List<Byte>`, and build a view with `String.from_ptr`.
- The caller must make sure the bytes outlive the `String`.

```tessera
/// construction
routine String.empty() -> Self

routine String.from_ptr(%data: Ptr<Byte>, %length: U64) -> Self

/// queries (by pointer)
routine String.is_empty(%self: Ptr<Self>) -> Bool

routine String.byte_at(%self: Ptr<Self>, %index: U64) -> U8  // traps if out of bounds

routine String.slice(%self: Ptr<Self>, %start: U64,
        %end: U64) -> Self  // [start, end), traps if invalid

routine String.starts_with(%self: Ptr<Self>, %prefix: String) -> Bool

routine String.ends_with(%self: Ptr<Self>, %suffix: String) -> Bool

routine String.find(%self: Ptr<Self>,
        %needle: String) -> Option<U64>  // byte index of first match

routine String.contains(%self: Ptr<Self>, %needle: String) -> Bool

/// Equal / Compare / Hash (by value)
routine String.eq(%self: Self, %other: Self) -> Bool

routine String.compare(%self: Self, %other: Self) -> S32  // bytewise, unsigned

routine String.hash(%self: Self) -> U64  // xxh64 of the bytes

/// allocating — the caller frees the data with %data.free(%alloc)
routine String.concat(%a: Self, %b: Self, %alloc: Ptr<Allocator>) -> Self

/// iterators
routine String.bytes(%self: Ptr<Self>) -> StringBytesIter  // Iterator<U8, StringBytesIter>

routine String.chars(%self: Ptr<Self>) -> StringCharsIter  // Iterator<Char, StringCharsIter>; malformed → U+FFFD
```

---

## Option and KVPair (`types/Option.tess`)

`Option<T>` is the stdlib's "maybe" value, a variant (`Absent`, `Present : T`), returned by iterators and `String.find`. `KVPair<K, V>` is what map
iterators yield. See [Collections](Collections#optiont).

---

## Result (`types/Result.tess`)

`Result<T, E>` is either a success value or an error. It's for expected failures: malformed input, I/O errors,
allocation failure. Bugs (contract violations) still `trap()`.

```tessera
@derive(Represent, Diagnose, Equal, Hash, Compare)
variant Result<T, E>
require T: typename, E: typename
    Failure : E
    Success : T

routine Result<T, E>.is_success(%self: Self) -> Bool
routine Result<T, E>.is_failure(%self: Self) -> Bool
routine Result<T, E>.unwrap(%self: Self) -> T  // traps on a Failure
routine Result<T, E>.unwrap_failure(%self: Self) -> E  // traps on a Success
```

- A [variant](Type-System#variant), so the value and the error share storage: a `Result` costs the larger of the two
  plus a tag. `Failure` is the first case, so `Failure` orders before every `Success`.
- `Void` can't be `T` because it has no values. Use `Result<Unit, E>` for operations that only succeed or fail.
  `Unit` (`types/Unit.tess`) is the zero-size type with exactly one value.

**Propagation.** There's no `?` operator, which would be a hidden early return. Propagation is spelled out with `when`:

```tessera
routine parse_request(%s: String) -> Result<Request, ParseError>
    block entry():
        %r : Result<S64, ParseError> = parse_int(%s)
        when %r:
            .Success(%len)   -> got_len(%len)
            .Failure(%error) -> failed(%error)

    block failed(%error: ParseError):
        %fail : Result<Request, ParseError> = .Failure(%error)
        return(%fail)

    block got_len(%len: S64):
        // ...
```

An arm may return an expression, so passing a failure on doesn't need a block of its own:

```tessera
        when %r:
            .Success(%len)   -> got_len(%len)
            .Failure(%error) -> return(.Failure(%error))
```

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
| `SortedList<T>`     | Sorted sequence with duplicates; get/remove by position |
| `PriorityQueue<T>` | Binary min-heap                               |

---

## Algorithms

- `List<T>.sort()` is a stable hybrid merge sort that requires `Compare<T>`.
- Concepts: `Equal`, `Hash`, `HashEqual`, `Compare`, `Priority`, `Iterator`.

See [Algorithms and Concepts](Algorithms-and-Concepts).
