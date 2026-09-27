# Roadmap

---

## Current Status (v0.1 in progress)

- [x] Language specification drafted (this wiki)
- [x] Stdlib written in Tessera: core types (`I8`–`I128`, `F16`, `BF16`, `F32`, `F64`, software `F128` with its math
      library), memory, I/O, formatting and float parsing, hashing, UTF-8, String, 9 collections with iterators, sort
- [x] Compiler in C# (`Tessera/`): it builds the whole stdlib, instantiating generics lazily, and emits LLVM IR text
      that `clang` links
- [x] Golden test suite: `tests/` (numeric methods, formatting, F128, a randomized model test per collection) and
      the playground programs, run with `tessera test tests playground`
- [x] Playground programs: Dijkstra, lazy segment tree, linked list, manual union, SHA-256, calculator
- [x] README
- [ ] Introductory examples (binary search, Caesar cipher, and 5–10 more)
- [ ] Decisions on the open questions below

The stdlib was written ahead of the compiler to validate the design. It's still the largest body of Tessera code there
is, and where the wiki and the stdlib disagree, the stdlib reflects the latest decisions.

---

## v0.1 (target: TBD — originally June–July 2026)

Implement the current specification.

**Compiler:**

- Compiler in C#
- LLVM IR backend (text generation)
- Full support for this wiki's specification

**Standard library** (written, compiled, and tested):

- Prelude intrinsics and per-type methods
- Memory + Allocator pattern
- String, Option, Result, Unit, UTF-8, xxHash64
- I/O (`print`, `println`, `print_int`)
- Collections: List, CircularList, Dict, Set, SortedDict, SortedSet, BTreeList, PriorityQueue, Array

**Documentation and examples:**

- README
- Introductory examples (binary search, Caesar cipher)
- 5–10 additional examples

---

## v0.2 – v0.4

Incorporate user feedback.

- Bug fixes and small improvements
- Module / import system (see open questions)
- ASCII classification helpers for `I8` (`is_ascii_digit`, …)
- IDE tooling (a TextMate bundle exists in `Tessera.tmbundle/`; VS Code, vim/neovim)
- Better error messages

---

## v0.5

Concurrency and advanced features. Design draft: [Concurrency](Concurrency).

- **Atomic\<T>** + memory ordering
- **Threading primitives** (thread create, yield, join)
- **Mutex** (futex-based or spinlock)
- **Runtime interface/vtable system** (optional)
- **C transpile backend** (optional)
- `&&`, `||` (short-circuit, optional)

---

## v1.0

Stabilization.

- **Self-hosting**: the Tessera compiler written in Tessera
- **Stable specification**: no breaking changes
- **Richer stdlib**
- **Fallback mangling** (compatibility option)

---

## Open Questions

Places where the specification is undecided, or where the stdlib and the spec disagree. They need a decision before
the compiler is written.

| # | Question | Where it shows up |
|---|----------|-------------------|
| 1 | **Collection `eq` signatures.** `Equal<T>` requires `eq(%a: Self, %b: Self)` by value, but `Array`, `CircularList`, `Dict`, `Set`, `SortedDict`, `SortedSet`, and `BTreeList` define `eq(#self: Ptr<Self>, #other: Ptr<Self>)`. Either the concept accepts pointer receivers, or those routines change. | `stdlib/collection/*.tess` |
| 2 | **Conditional vs. mandatory constraints on collections.** `record List<T> conform Equal<List<T>> require T: typename, Equal<T>` reads as "every `List<T>` needs `Equal<T>`". `Option` uses the per-`conform` form (`conform Equal<Option<T>> require T: typename, Equal<T>`), which is conditional. Which is intended for collections? | `List.tess`, `CircularList.tess`, `BTreeList.tess`, `SortedDict.tess`, `SortedSet.tess`, `Array.tess` |
| 3 | **Implicit loads in call arguments and Callable fields.** `#alloc.alloc_fn(#alloc.state, %size)` reads two fields without `:=`. Is "call through a Callable field" and "field read as an argument" sugar, or should they be explicit loads? | `stdlib/memory.tess` |
| 4 | **Indexing `Ptr<Array<T, N>>`.** `Array.get` / `set` convert to `Ptr<T>` before indexing, but `shift_left` / `shift_right` index `#self[%i]` directly. Does `#p[i]` on a `Ptr<Array<T, N>>` mean "element i of the array" or "the i-th array"? | `stdlib/collection/Array.tess` |
| 5 | **String literal typing.** The playground passes `"..."` directly to `Ptr<I8>` parameters; the spec says a literal is a `String`. The wiki currently documents both, depending on the expected type. | `playground/*.tess` |
| 6 | **Module system.** There's no import syntax yet. The direction is set: a module is a namespace declared in the source (`module Std::Format`, PascalCase, `::` paths), nothing is imported automatically, everything but `priv` (file-private) is visible, interface sources control what other solutions see, and a shared library can't depend on a module. The rest is open; see [Modules](Modules). | whole stdlib |
| 7 | **Multi-type concept conformance.** A concept such as `LazySegmentOps<T, L>` constrains two types, so no single `record … conform` declares it. How is conformance checked? | `playground/segment_tree_lazy_iterative.tess` |
| 8 | **Undefined-behavior boundaries.** Division by zero, `MIN.sdiv(-1)`, and shifts ≥ the bit width lower to LLVM UB / poison. Should Tessera define them (trap, or mask the shift amount), or document them as UB? `I256` (software division) already traps with `TrapCode.DivByZero` on a zero divisor and wraps `MIN.sdiv(-1)`, so division is now inconsistent across integer types until this is settled. **Shifts, the three candidates:** (a) *shift everything out*: `shl` / `lshr` give 0, `ashr` gives the sign fill (Go, Swift's `<<`, Rust's `unbounded_shl`); (b) *mask the amount* mod the width (Java, C#, JS, Rust release `<<`, x86 / ARM64 hardware); (c) *trap* (Rust debug `<<`). For (a): it is the arithmetic meaning (`x·2ⁿ mod 2^w` is 0 for n ≥ w; `⌊x / 2ⁿ⌋` is 0 or -1), the same wrapping-integer model as `add`; `x.lshr(a).lshr(b) = x.lshr(a + b)` always holds (masking breaks it: `x.lshr(64) = x`); and multi-word code wants it: `hi.shl(s).bitor(lo.lshr(64 - s))` is right at s = 0 only if `lo.lshr(64)` is 0, which the F128 CORE-MATH ports worked around with `(64 - s) & 63` or `lo.lshr(1).lshr(63 - s)`, and a latent 128-bit shift from RazorForge's exp port (guarded in `f128_core/exp_shared.tess`) would have been harmless. Masking is a hardware artifact that differs by architecture (32-bit ARM uses the low byte). Against (a): an oversized shift is often a bug, which the "bugs trap" error model argues should trap; and a variable amount costs a compare and a select (a constant amount costs nothing). Rotation, where mod-width is right, already has `rotl` / `rotr`. No compiler change either way: `I8`–`I128` `shl` / `lshr` / `ashr` are stdlib methods over prelude intrinsics. Tessera's amount is signed, so under (a) a negative amount compares unsigned (`uge`) and shifts everything out, unless it traps. RazorForge chose (a) on 2026-09-27. Undecided. | `Operations`, `stdlib/types/I*.tess` |
| 9 | **Default calling convention** of ordinary Tessera routines, and whether `@callconv("c")` is required on routines stored in `Callable<@callconv("c"), …>`. | `stdlib/memory.tess` |
| 10 | **Float constants from integer bit patterns.** `const F64.NAN: F64 = 0x7FF8000000000000` treats a hex integer literal as raw bits in float context. That should be specified in Literals. | `stdlib/types/f32.tess`, `f64.tess` |
| 11 | **Type punning / TBAA.** The overlay-union pattern reads the same bytes as different types through casts. That's only sound if Tessera never emits TBAA metadata. Should the Memory Model guarantee that cast-based punning is legal? | `playground/union_demo.tess` |
| 12 | **Expressions in inline terminators.** Should `return(...)` and block-call arguments in a `branch` / `select` arm accept pure expressions (for example `return(Result<U, E>.err(%r.error))`)? That would shorten `Result` propagation from 4–5 lines to 2 without hiding control flow. | `stdlib/types/result.tess` |
| 13 | **`try_` variants in collections.** Allocation failure and missing keys currently `trap()`. Server-style code needs non-trapping forms (`try_push -> Result<Unit, AllocError>`, `try_get -> Option<V>`). | `stdlib/collection/*.tess` |
| 14 | **Runtime CPU dispatch.** `@feature` selects at build time only. Shipping one binary that picks an AVX2 or scalar path at runtime needs per-routine target features (LLVM `"target-features"` on a single function) plus a CPUID-style query. How should that be spelled without hiding the dispatch? | `Attributes` |
| 15 | **Trap reasons and a panic handler.** Implemented on `compiler-disl0`: `stdlib/panic.tess` adds `panic(%code: TrapCode)` and `panic_msg(%code, %message: String)`, which write `tessera: runtime error: …` to stderr and exit with status 101 (as Rust does, so a panic is distinguishable from a program returning 1; POSIX keeps only the low 8 bits of a status, and 64–78, 126, 127, and 128+ already mean something). `TrapCode` is an `I8` choice; 0–63 are the stdlib's, 64 and up are free. All 81 stdlib `trap()` sites now panic with a code. `trap()` stays as the runtime-free stop. Still open: (a) `trap(%code)` lowered to `llvm.ubsantrap`, so a freestanding crash still carries its reason and LLVM doesn't merge trap sites; (b) a link-time replaceable panic handler for freestanding targets (the default needs libc `exit` and `write`), which needs weak symbols that behave the same on COFF and ELF; (c) no compiler-injected source locations, relying on debug line tables instead. | `stdlib/prelude.tess`, `stdlib/collection/*.tess`, `stdlib/algorithm/sort.tess` |
| 16 | **Spec independence from LLVM.** The spec defines several things in LLVM terms: the core types and `Array` through `@llvm("i1")` / `@llvm("[{N} x {T}]")`, the bit intrinsics and `trap` through `@external("llvm")` template strings, and division/shift edge cases as "UB / poison in LLVM". A C backend (v0.5) or a native backend would need the spec rewritten first. Should semantics be stated in Tessera's own terms, with intrinsics declared by name and the templates moved to a per-backend lowering file? Related: whether the compiler lowers through its own SSA layer (blocks + block params) before emitting LLVM IR. | `stdlib/prelude.tess`, `stdlib/types/*.tess`, `Operations`, `Type-System` |
| 17 | **Derived `size` predicate and little-endian only.** The target is a triple (`arch-os-abi`, LLVM arch spelling). Proposal: `@target` keys are `arch`, `os`, `abi`, and `size`, where `size` is derived from `arch` + `abi` (kept because `stdlib/memory.tess` selects `i64_to_csize` on it). Tessera supports little-endian targets only: big-endian triples are rejected and there is no `endian` key. Needs the designer's sign-off. | `Compiler-Architecture`, `Attributes`, `stdlib/memory.tess` |
| 18 | **`io.tess` on Windows.** `c_write` binds the POSIX signature `write(int, const void*, size_t)` and declares its return as `CSize`, though POSIX returns the signed `ssize_t`. On `x86_64-windows-msvc` the UCRT function is `_write(int, const void*, unsigned int) -> int`, and `write` exists only as a deprecated alias. Should I/O get `@target(os: "windows")` variants (`_write`, or `WriteFile` on a `GetStdHandle` handle), and what should the return type be? | `stdlib/io.tess` |
| 19 | **Embedded as a target domain.** The stated audience is compiler writers and IR learners, but Tessera's explicit control flow, explicit allocation, and lack of unwinding fit embedded work well. Should embedded be a supported domain? A low-cost step: add a Cortex-M4 target (`thumbv7em-none-eabihf`) under QEMU (`mps2-an385` or similar) to the v0.1 test suite, so questions #20–26 surface in real code. | `Introduction`, Roadmap audience |
| 20 | **Volatile memory access.** There's no volatile load/store, so MMIO register reads and writes can be removed or merged by LLVM. How is it spelled: `volatile_load<T>(#p)` / `volatile_store<T>(#p, %v)` intrinsics, or a marker on `:=` / `=`? | `Memory-Model`, `stdlib/prelude.tess` |
| 21 | **Mutable globals.** Only `const` exists, and the Memory Model says mutable state lives behind a pointer. Interrupt handlers take no arguments, so their state has to be global. Should Tessera have `static` storage (a `Ptr<T>` to a zero-initialized or constant-initialized global), and how does it interact with #26? | `Memory-Model`, `Type-System` |
| 22 | **Placement and layout attributes.** Vector tables, linker-script sections, and register blocks need `@section("…")`, `@used` (keep through dead-stripping), `@align(N)`, and record layout control (`packed`, explicit field offsets). None of these exist yet. | `Attributes`, `Type-System` |
| 23 | **Interrupt and entry-point routines.** Bare-metal code needs an interrupt calling convention (`@interrupt`, or `@callconv("interrupt")` per arch), possibly `@naked`, and a crt-less entry point (`Reset_Handler`) that initializes `.data` / `.bss` before calling Tessera code. | `Attributes`, `Compiler-Architecture` |
| 24 | **`I64` as the default size/index type.** The stdlib uses `I64` for every length, index, and size (about 1,285 uses). On 32-bit MCUs each index op needs two registers and 64-bit division becomes a runtime call (`__aeabi_ldivmod`). But Type-System deliberately rejects a pointer-sized `IAddr`. Options: keep `I64` and accept the cost; a target-selected index type (`@target(size: …)` const alias); or generic collections parameterized by index type. | `stdlib/**`, `Type-System` |
| 25 | **Stdlib layering.** `memory.tess` binds libc `malloc` and `io.tess` binds POSIX `write`, so nothing in the stdlib is usable without libc. Should it split into a core layer (no libc, no allocation), an alloc layer (Allocator-based collections), and a hosted layer (libc / OS I/O)? Freestanding code also needs fixed-capacity collections over caller-provided buffers. Depends on #6. | `stdlib/**` |
| 26 | **Atomics and critical sections before v0.5.** On an MCU, interrupts are the concurrency, so single-core code needs atomics and interrupt-masking critical sections even without threads. The [Concurrency](Concurrency) draft is thread-first and targets v0.5. Should the interrupt-safe subset (atomics, `cpsid` / `cpsie`-style masking) move earlier? | `Concurrency` |
| 27 | **Signedness at the C ABI boundary.** Tessera keeps signedness on operations, not types (see [FAQ](FAQ)), and that stays. Narrow integer arguments and returns are extended to register width by rules that depend on C signedness (x86-64 SysV and AArch64 Apple expect the caller to extend `char` / `short`; RISC-V 64 sign-extends even `unsigned int`). [Attributes](Attributes) already has per-parameter `@zeroext` / `@signext` for this. Open: should return values get the same attributes (where are they written?), and are unsigned C aliases (`CUChar`, `CUShort`, `CUInt`, `CULong`, plus `CChar`, `CShort`) a better spelling, so the extension follows from the declared C type instead of a separate attribute? No `U8`–`U64` types either way. | `Type-System`, `Attributes` |
| 28 | **What "cost visibility" guarantees.** [Introduction](Introduction) says "all routine calls, allocations, and dispatches are explicit". At the source level that's trivially true, since every operation is a method call, and `%a.add(%b)` (one instruction) looks the same as an `I128` `%a.sdiv(%b)` (a call to `__divti3`). At the machine level it's false: `I128` division, `I64` division on 32-bit targets, `popcount` without POPCNT, and `__chkstk` for large stack frames on Windows are all hidden calls or instruction sequences chosen by LLVM. What Tessera actually guarantees is that the language inserts nothing: no destructors, exceptions, vtables, implicit conversions, allocations, or copies. Proposal: restate the principle as translation transparency. "The compiler inserts nothing. Every runtime operation comes from something written in the source, and each statement lowers to one IR operation or one call to a routine you can read. How the backend lowers an operation (instruction selection, libcalls) is outside this guarantee, as it is for LLVM IR." Per-target costs, such as "x86_64-windows: libcall", go in stdlib doc comments rather than syntax. | `Introduction` |
| 29 | **`F128`.** Resolved by a software implementation: `stdlib/types/F128.tess` is binary128 as an ordinary record over `I128`, with correctly rounded `add` / `sub` / `mul` / `div` / `sqrt`, comparisons, single-rounding conversions to `F64` / `F32` / `F16` / `BF16`, and `I128` conversions, checked on about 4,000 random operand pairs against an exact reference. It follows RazorForge's TLFloat-based `B128`, but does the 226-bit product in 64-bit pieces (Tessera has no 256-bit integer), divides with 3-by-2 limb steps (`stdlib/wide_div.tess`: `divq` on x86_64, Möller–Granlund's reciprocal method elsewhere), and takes square roots by Newton's method from an `F64` seed. LLVM's `fp128` stays unused, which also sidesteps the missing `tf` routines in Windows compiler-rt. Formatting (shortest digits by Burger and Dybvig's exact method), correctly rounded parsing, rounding functions, and the math functions of `F64` (exp, exp2, exp_m1, ln, ln_1p, log2, log10, log, sin, cos, tan, asin, acos, atan, atan2, sinh, cosh, tanh, asinh, acosh, atanh, powf, powi, cbrt, hypot, to_degrees, to_radians) are done too, plus `mul_add` (fused multiply-add, one rounding over an exact 256-bit sum) and `erf`, `erfc`, `gamma`, `ln_gamma`. They work in a 192-bit-mantissa intermediate with series coefficients computed to 192 bits; sin/cos/tan reduce their argument by Payne-Hanek against 17,280 bits of 2/π; near zero, sinh, tanh, asinh, acosh, and atanh go through exp_m1 / ln_1p to avoid cancellation. erf and erfc use a continued fraction, and ln_gamma uses Stirling's series after lifting the argument to 20 (and the reflection formula below zero). The guarantee is faithful (within 1 ulp); all 7,795 random test inputs of the F64 set and 6,032 of erf/erfc/gamma/ln_gamma came out correctly rounded, and 6,005 random `mul_add` triples matched an exact reference bit for bit. ln_gamma is only accurate in absolute terms right next to its zeros (1, 2, and one near each negative half-integer). C's `long double` stays a separate `CLongDouble` alias. | `stdlib/types/*.tess`, `Type-System` |
| 30 | **Choices and sum types.** `playground/calc.tess` builds an AST with a tag choice and found that the pain isn't the missing payload but two gaps around the tag. (a) A `switch` with `_ -> …` on the tag compiles even after a new kind is added, so `free_expr` and `eval` can silently mishandle it. (b) Choices have no `eq`, so a two-way test on a tag had to be a `switch`. Payload-carrying choices are **not** proposed: LLVM has no union type, so a payload overlay can't be read as an SSA value without a store and a reinterpreting load (see `playground/union_demo.tess`), and the language would have to pick overlay (max size, memory access) or side-by-side fields (sum of sizes) invisibly; `match` bindings would then hide the casts and loads. Proposal: (1) a `switch` on a choice without `_` must name every member, otherwise it's a compile error; `_` is the explicit opt-out; the missing default lowers to `unreachable`. Integer switches still need `_`. (2) Every choice has `eq` / `ne`, lowered to `icmp`; choices don't borrow any other method of their underlying integer. (3) Document three sum-type layouts in [Examples and Patterns](Examples-and-Patterns) as idioms rather than a language feature: side-by-side fields (`Result`, calc's `Expr`) for small payloads read as values; an overlay (`union_demo`) for C unions or when size matters; a tag plus a pointer to a per-variant record for heap nodes whose variants differ a lot in size. The compiler on `compiler-disl0` implements (1) and (2), plus implicit member values and the default `I32` underlying type that [Literals](Literals#choice) already describe. Open: should choices also conform to `Hash` (for map keys), and does `Equal` conformance come from the compiler or from a declaration? | `Control-Flow`, `Type-System`, `Examples-and-Patterns`, `Tessera/FunctionGen.cs` |
| 31 | **Const arrays and read-only pointers.** `const K: Array<T, N> = [...]` is now read-only static data (a private constant global): `K[i]` is a place loaded with `:=`, the bare name is its `Ptr<Array<T, N>>`, and stores through the name are compile errors. This is what SHA-256's round constants, float formatting tables, and the F128 math tables (Payne-Hanek's 1/(2π), polynomial coefficients) need. Open: (a) a `Ptr` taken from `K` has no read-only marker, so passing it to a routine that writes (`#table.set(0, 1)`) type-checks and faults at run time; is a read-only pointer type (`ConstPtr<T>`, or a `@readonly` parameter attribute) worth it? (b) elements are limited to integer, float, and `Bool` literals; should record and choice elements be allowed? (c) how const arrays relate to mutable globals (#21). | `Type-System`, `Memory-Model`, `Tessera/Compiler.cs` |
| 32 | **Formatting instead of printf.** printf can't print `I128`, `F16`, `BF16`, or a future `F128`, can't take records, and a format/argument mismatch is undefined behavior. `stdlib/format.tess` now has `Writer` / `Format` concepts, an unbuffered `FdWriter`, and `format` / `uformat` / `format_hex` for every integer width, `Bool`, and `String`. printf stays for C interop only. Float output is done too: a Ryu port prints the shortest round-trip digits for `F16`, `BF16`, `F32`, and `F64` (checked exhaustively for the 16-bit formats and on 40,000 random `F32`/`F64` values against an exact reference). Parsing is done as well: `F64/F32/F16/BF16.parse` round correctly through exact big-natural arithmetic (checked on about 2,000 inputs per format, including exact halfway points and inputs past the 800-digit cap). Planned, in order: (b) a software `F128` on `I128` by porting RazorForge's TLFloat-based `B128` and `B128Math`, which removes #29's runtime blocker; (c) `FormatSpec` (width, fill, precision) through `format_with`, and an explicit `BufWriter<W>` with `flush`. Both are done now, with precision split out: `FormatSpec` holds width, fill, and alignment (`Left`, `Right`, `Center`, `AfterSign` for `-0042`), and `format_with` pads any `Format` value by formatting it twice (once into a `CountWriter` to measure it). Precision is a float method instead, `format_fixed(#out, %digits)`, exact and ties-to-even from `BigNat`s for all five float types (checked on 10,040 random cases against an exact reference, and against Python's `%.*f` for `F64`), because a generic `format_with` has no way to hand a precision to the type. Views (`Fixed<T>`, `Hex<T>`, `Unsigned<T>`) wrap a value in one of its other forms so it can be padded. Open: whether a compile-time-checked format syntax that expands to exactly these calls is ever worth amending the no-macro rule. whether a compile-time-checked format syntax that expands to exactly these calls is ever worth amending the no-macro rule. | `stdlib/format.tess`, `stdlib/io.tess` |
| 33 | **Width is code points, not columns.** `format_with` measures text in UTF-8 code points, like Python and Rust. In a terminal, Hangul, CJK, and most emoji take two columns and combining marks take none, so a padded table of such text doesn't line up. Measuring display width needs Unicode East Asian Width and grapheme tables. Undecided: whether that belongs in `FormatSpec` (a `columns` mode) or in a separate text-layout library. | `stdlib/format.tess` |
| 34 | **Untyped literals don't bind type parameters.** `format_with(#out, 42, %spec)` fails with "type parameter 'T' could not be inferred": an integer, float, or string literal has no type of its own until something expects one. Binding the value first works (`%n: I64 = 42`). Undecided: whether an otherwise unbound parameter should default from the literal (`I64`, `F64`, `String`), as Rust does, or stay an error. | `Tessera/FunctionGen.cs` |
| 35 | **Overlapping `Result` payloads.** `Result<T, E>` keeps `value` and `error` in separate fields, so it costs `sizeof(T) + sizeof(E)` instead of the max, but reads with plain field extraction. Sharing the storage can't be a pure SSA operation: LLVM IR has no union type, so any overlapping variant (Rust's choices and `std::variant` included) reads its payload by reinterpreting bytes through memory, which SROA removes at `-O`. Proposal: an `@overlay` field group in a record, so `%r.value` stays field syntax and the compiler emits the alloca / load. Against it: savings are small when `E` is a small choice, the hidden memory trip strains cost visibility (#28), reading the inactive field becomes type punning (#11), and it's a subset of payload choices (#30). Measure size and `-O` code first; undecided. | `stdlib/types/Result.tess`, `playground/union_demo.tess` |
| 36 | **Multiple return values.** [Type System](Type-System) says tuples exist only inside `Callable` and several values are returned as a record. The F128 CORE-MATH ports (`stdlib/f128_core/`) made about 25 one-off records for that (`CmTrigReduced`, `CmAsinNorm`, `CmExpScaled`, `F128Frexp`, ...), all in the one global namespace. Options: (1) *keep records*: field names document the parts (`%r.quadrant`), no new rule; (2) *multiple returns only*: `-> (I128, I128)`, `return(%hi, %lo)`, bound at the call as `%hi: I128, %lo: I128 = mul(%a, %b)`, the mirror of a block call with several arguments and one `{i128, i128}` return in LLVM, with no tuple value type (so no generics, `Equal`/`Hash`, or layout questions), but the result can't be stored or passed as one value or chained; (3) *a tuple value type* `(I128, I128)` with `%t.0`: most general, but a new kind of type, overlapping `Callable`'s tuple spelling, and `.0` reads worse than a field name. Under (2) or (3), bundles with meaningful names stay records. Kept at (1) for now (2026-09-27). Separate from this, and done on 2026-09-27: the same `{ hi: I128, lo: I128 }` record was defined four times (`U256` in `F128.tess`, `CmCbrtU256`, `CmTrigU256`, `CmWideU256`); they are now the primitive `I256` (`@llvm("i256")`), except `CmHypotSquare`, kept because hypot was 3–4% slower with `I256`. | `Type-System`, `stdlib/f128_core/`, `stdlib/types/F128.tess` |

---

## Size Estimates

| Code type                        | Verbosity vs C |
|----------------------------------|----------------|
| Small algorithms (sort)          | 1.0 – 1.5×     |
| Data structure helpers           | 1.0 – 1.3×     |
| Loop-heavy code                  | 2 – 3×         |
| Large data structures (SortedSet) | 1.5 – 2×       |

**Learning curve:**

- Block parameter idiom: a few days
- Sigils + memory ops: a few days
- Full specification: 1–2 weeks

**Target audience:**

- Primary: compiler writers, IR learners and researchers
- Secondary: systems tool authors, small interpreter writers
- Not intended for general applications or large-scale projects
