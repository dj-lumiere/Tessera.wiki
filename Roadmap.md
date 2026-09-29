# Roadmap

---

## Current status (v0.1 in progress)

- [x] Language specification drafted (this wiki)
- [x] Stdlib written in Tessera: core types (`S8` through `S256`, `U8` through `U256`, `Byte`, `Char`, `F16`, `BF16`,
      `F32`, `F64`, software `F128` with its math library), memory, I/O, formatting and float parsing, hashing, UTF-8, String, 9 collections with iterators, sort
- [x] Compiler in C# (`Tessera/`): it builds the whole stdlib, instantiating generics lazily, and emits LLVM IR text
      that `clang` links
- [x] Golden test suite: `tests/` (numeric methods, formatting, F128, a randomized model test per collection) and
      the example and playground programs, run with `tessera test tests playground examples`
- [x] Playground programs: Dijkstra, lazy segment tree, linked list, manual union, SHA-256, calculator
- [x] README
- [x] Introductory examples in `examples/`: hello, FizzBuzz, GCD, Fibonacci, Collatz, prime sieve, binary search,
      Caesar cipher, insertion sort, bracket matching, word count, temperature table
- [ ] Decisions on the open questions below

The stdlib was written ahead of the compiler to validate the design. It's still the largest body of Tessera code there
is, and where the wiki and the stdlib disagree, the stdlib reflects the latest decisions.

---

## v0.1 (target: TBD, originally June to July 2026)

Implement the current specification.

**Compiler:**

- Compiler in C#
- LLVM IR backend (text generation)
- Full support for this wiki's specification

**Standard library** (written, compiled, and tested):

- Prelude intrinsics and per-type methods
- Memory + Allocator pattern
- String, Option, Result, Unit, UTF-8, xxHash64
- I/O (`print`, `eprint`, `write`)
- Collections: List, CircularList, Dict, Set, SortedDict, SortedSet, SortedList, PriorityQueue, Array

**Documentation and examples:**

- README
- Introductory examples (binary search, Caesar cipher)
- 5 to 10 additional examples

---

## v0.2 to v0.4

Incorporate user feedback.

- Bug fixes and small improvements
- Module / import system (see open questions)
- ASCII classification helpers for `Byte` and `Char` (`is_ascii_digit`, …)
- IDE tooling (a TextMate bundle exists in `Tessera.tmbundle/`; VS Code, vim/neovim)
- Better error messages

---

## v0.5

Concurrency and advanced features. Design draft: [Concurrency](Concurrency).

- Atomic\<T> + memory ordering
- Threading primitives (thread create, yield, join)
- Mutex (futex-based or spinlock)
- Runtime interface/vtable system (optional)
- C transpile backend (optional)
- `&&`, `||` (short-circuit, optional)

---

## v1.0

Stabilization.

- Self-hosting: the Tessera compiler written in Tessera
- Stable specification: no breaking changes
- Richer stdlib
- Fallback mangling (compatibility option)

---

## Open questions

Places where the specification is undecided, or where the stdlib and the spec disagree. They need a decision before
the compiler is written.

The table lists only unresolved questions, including decisions not yet implemented. A settled question's decision
lives in the pages where a reader would look for it, and its number isn't reused.

| # | Question | Where it shows up |
|---|----------|-------------------|
| 1 | **Collection `eq` signatures.** `Equal<T>` requires `eq(%a: Self, %b: Self)` by value, but `Array`, `CircularList`, `Dict`, `Set`, `SortedDict`, `SortedSet`, and `SortedList` define `eq(%self: Ptr<Self>, %other: Ptr<Self>)`. A declared conformance must match the concept, so those collections don't declare `Equal`; only `List` (value `eq`) does. Open: whether they should take values and conform again, or the concept should accept pointer receivers. | `stdlib/collection/*.tess`, `Algorithms-and-Concepts#requirements-per-collection` |
| 6 | **Module system.** Name lookup follows modules (imports, qualified paths, `private` / `internal`, `Standard::Core` always imported); see [Modules](Modules#decided). Open: the questions listed there (M10, M11), the same name declared in two modules (names are still unique across the solution), the solution manifest that picks modules per target, and interface modules. | whole stdlib, `Modules` |
| 9 | **Default calling convention** of ordinary Tessera routines, and whether `@callconv("c")` is required on routines stored in `Callable<@callconv("c"), …>`. | `stdlib/memory.tess` |
| 13 | **Non-panicking collection operations.** Allocation failure and missing keys panic, and server-style code needs forms that don't. Decided, not implemented: they're spelled with the `_checked` suffix, as on the integers (`get_checked -> Option<V>`, `push_checked`); no collection has them yet. Open: what `push_checked` returns on allocation failure. | `stdlib/collection/*.tess` |
| 14 | **Runtime CPU dispatch.** `@feature` selects at build time only. Shipping one binary that picks an AVX2 or scalar path at runtime needs per-routine target features (LLVM `"target-features"` on a single function) plus a CPUID-style query. How should that be spelled without hiding the dispatch? | `Attributes` |
| 15 | **Trap reasons and a panic handler.** `panic` / `panic_msg` with a `TrapCode` are implemented (see [Control Flow](Control-Flow#panic)), and `trap()` stays as the stop that needs no runtime. Open: (a) `trap(%code)` lowered to `llvm.ubsantrap`, so a freestanding crash still carries its reason and LLVM doesn't merge trap sites; (b) a link-time replaceable panic handler for freestanding targets (the default needs libc `exit` and `write`), which needs weak symbols that behave the same on COFF and ELF; (c) no compiler-injected source locations, relying on debug line tables instead. | `stdlib/panic.tess`, `stdlib/prelude.tess` |
| 16 | **Spec independence from LLVM.** The spec defines several things in LLVM terms: the core types and `Array` through `@llvm("i1")` / `@llvm("[{N} x {T}]")`, the bit intrinsics and `trap` through `@external("llvm")` template strings, and division/shift edge cases as "UB / poison in LLVM". A C backend (v0.5) or a native backend would need the spec rewritten first. Should semantics be stated in Tessera's own terms, with intrinsics declared by name and the templates moved to a per-backend lowering file? Related: whether the compiler lowers through its own SSA layer (blocks + block params) before emitting LLVM IR. | `stdlib/prelude.tess`, `stdlib/types/*.tess`, `Operations`, `Type-System` |
| 17 | **Derived `size` predicate and little-endian only.** The target is a triple (`arch-os-abi`, LLVM arch spelling). Proposal: `@target` keys are `arch`, `os`, `abi`, and `size`, where `size` is derived from `arch` + `abi` (kept because `stdlib/memory.tess` selects `u64_to_csize` on it). Tessera supports little-endian targets only: big-endian triples are rejected and there is no `endian` key. | `Compiler-Architecture`, `Attributes`, `stdlib/memory.tess` |
| 18 | **`io.tess` on Windows.** `c_write` binds the POSIX signature `write(int, const void*, size_t)` and declares its return as `CSize`, though POSIX returns the signed `ssize_t`. On `x86_64-windows-msvc` the UCRT function is `_write(int, const void*, unsigned int) -> int`, and `write` exists only as a deprecated alias. Should I/O get `@target(os: "windows")` variants (`_write`, or `WriteFile` on a `GetStdHandle` handle), and what should the return type be? | `stdlib/io.tess` |
| 21 | **Mutable globals.** Only `preset` exists, and the Memory Model says mutable state lives behind a pointer. Interrupt handlers take no arguments, so their state has to be global. Should Tessera have `static` storage (a `Ptr<T>` to a zero-initialized or constant-initialized global), and how does it interact with #26? | `Memory-Model`, `Type-System` |
| 22 | **Placement and layout attributes.** Vector tables, linker-script sections, and register blocks need `@section("…")`, `@used` (keep through dead-stripping), `@align(N)`, and record layout control (`packed`, explicit field offsets). None of these exist yet. | `Attributes`, `Type-System` |
| 23 | **Interrupt and entry-point routines.** Bare-metal code needs an interrupt calling convention (`@interrupt`, or `@callconv("interrupt")` per arch), possibly `@naked`, and a crt-less entry point (`Reset_Handler`) that initializes `.data` / `.bss` before calling Tessera code. | `Attributes`, `Compiler-Architecture` |
| 24 | **The size/index type on 32-bit targets.** Lengths, indices, counts, and `sizeof` are `U64` on every target, so on a 32-bit MCU each index operation needs two registers and 64-bit division is a runtime call (`__aeabi_ldivmod`). Decided, not implemented: nominal types `Index` (unsigned: lengths, indices, `sizeof`) and `Offset` (signed: pointer offsets and differences), one-field records declared per `@target(size: 16 \| 32 \| 64)` over `U16` / `U32` / `U64` and `S16` / `S32` / `S64`. A one-field record lowers to its field, so they cost nothing, and because each is a distinct type that never mixes implicitly with `U64`, a program type-checks the same way on every target; a plain alias would let code that mixes it with `U64` compile on 64-bit targets and fail on 32-bit ones. `Ptr` and `Addr` stay single types (LLVM sizes `ptr` from the data layout). The work: forwarding methods on the new types, then moving the stdlib's lengths and indices onto them, starting with `sizeof` and the collections' `length` / `get` / `set`. Undecided: whether other target- or feature-dependent types (SIMD width) follow the same pattern. | `stdlib/**`, `Type-System` |
| 25 | **Stdlib layering.** `memory.tess` binds libc `malloc` and `io.tess` binds POSIX `write`, so nothing in the stdlib is usable without libc. Should it split into a core layer (no libc, no allocation), an alloc layer (Allocator-based collections), and a hosted layer (libc / OS I/O)? Freestanding code also needs fixed-capacity collections over caller-provided buffers. Depends on #6. Proposed 2026-09-28 in [Modules](Modules#proposal-layout-for-embedded-targets): core (`Standard::Core`, `Standard::Format`), `Standard::Alloc`, `Standard::Collections`, and `Standard::Os`, with panic output moved behind a link-time handler. | `stdlib/**` |
| 26 | **Atomics and critical sections before v0.5.** On an MCU, interrupts are the concurrency, so single-core code needs atomics and interrupt masking even without threads; the [Concurrency](Concurrency) draft is thread-first and targets v0.5. Decided direction, not implemented: per access, like volatile, instead of the draft's `Atomic<T>` wrapper. `atomic_*` routines sit on `Ptr<T>` next to `load` / `store`: `%p.atomic_load()`, `%p.atomic_store(%v)`, `%p.atomic_swap(%v)`, `%p.atomic_compare_exchange(%expected, %new) -> Result<T, T>`, `%p.atomic_fetch_add(%n)`. Memory order is a name suffix: none means sequentially consistent, and `atomic_load_acquire`, `atomic_store_release`, `atomic_fetch_add_relaxed` choose weaker ones (LLVM fixes the order in the instruction). What an atomic can do depends on `T` (integers add and mask, `Bool` masks, pointers only swap, floats `fadd`) and on the target (Cortex-M0 has no compare-and-swap, Cortex-M3/M4 nothing wider than 32 bits, x86-64 needs `cmpxchg16b` for 128), so each routine requires a marker concept (`AtomicStore<T>`, `AtomicExchange<T>`, `AtomicArith<T>`, `AtomicBits<T>`) that the stdlib declares per type with `@target` / `@feature`, and an unsupported call is a compile error that names the capability. Fences are free routines (`fence_acquire()`); interrupt masking belongs to `Standard::CortexM`. The work: the routines, the per-target marker declarations, and rewriting the Concurrency draft to match. | `Concurrency`, `Memory-Model` |
| 27 | **Signedness at the C ABI boundary.** Narrow integer arguments and returns are extended to register width by rules that depend on C signedness (x86-64 SysV and AArch64 Apple expect the caller to extend `char` / `short`; RISC-V 64 sign-extends even `unsigned int`). [Attributes](Attributes) already has per-parameter `@zeroext` / `@signext`. Open: should return values get the same attributes (where are they written?), or are C aliases for the narrow and unsigned types (`CChar`, `CShort`, `CUChar`, `CUShort`, `CUInt`, `CULong`) a better spelling, so the extension follows from the declared C type instead of a separate attribute? C's unsigned types can map to `U8` through `U64` directly. | `Type-System`, `Attributes` |
| 28 | **What "cost visibility" guarantees.** [Introduction](Introduction) says "all routine calls, allocations, and dispatches are explicit". At the source level that's trivially true, since every operation is a method call, and `%a.add(%b)` (one instruction) looks the same as an `S128` `%a.div(%b)` (a call to `__divti3`). At the machine level it's false: 128-bit division, 64-bit division on 32-bit targets, `popcount` without POPCNT, and `__chkstk` for large stack frames on Windows are all hidden calls or instruction sequences chosen by LLVM. What Tessera actually guarantees is that the language inserts nothing: no destructors, exceptions, vtables, implicit conversions, allocations, or copies. Proposal: restate the principle as translation transparency. "The compiler inserts nothing. Every runtime operation comes from something written in the source, and each statement lowers to one IR operation or one call to a routine you can read. How the backend lowers an operation (instruction selection, libcalls) is outside this guarantee, as it is for LLVM IR." Per-target costs, such as "x86_64-windows: libcall", go in stdlib doc comments rather than syntax. Variants already make one exception: building a case with a payload, and reading one in a `when` arm, go through a stack slot the compiler writes (see [Type System](Type-System#variant)). | `Introduction` |
| 31 | **Read-only pointers and preset array elements.** A preset array is read-only static data, and writes through its name are compile errors (see [Type System](Type-System#preset-arrays)). Open: (a) a `Ptr` taken from it has no read-only marker, so passing it to a routine that writes (`%table.set(0, 1)`) type-checks and faults at run time; is a read-only pointer type (`ConstPtr<T>`, or a `@readonly` parameter attribute) worth it? (b) elements are limited to integer, float, and `Bool` literals; should record and choice elements be allowed? (c) how preset arrays relate to mutable globals (#21). | `Type-System`, `Memory-Model`, `Tessera/Compiler.cs` |
| 33 | **Width is code points, not columns.** `represent_with` measures text in UTF-8 code points, like Python and Rust. In a terminal, Hangul, CJK, and most emoji take two columns and combining marks take none, so a padded table of such text doesn't line up. Measuring display width needs Unicode East Asian Width and grapheme tables. Undecided: whether that belongs in `FormatSpec` (a `columns` mode) or in a separate text-layout library. | `stdlib/format.tess` |
| 40 | **Source locations for generated code.** A generator that emits Tessera (see `Mini/`) needs a runtime panic or a debugger to point at its own source, not at the generated line. The spelling is decided but not implemented: `@source("gcd.mini", 5, 9)`, with the file name, line, and column. Open: where it attaches (one operation, a block, or every line until the next `@source`, like C's `#line`); what it changes (compile errors, the location in a panic message, the DWARF line table once there is debug info); and whether it should wait for debug info, since a generator that checks its own input only sees Tessera compile errors when the generator itself is wrong. | `Mini/`, `stdlib/panic.tess` |
| 43 | **Destructuring a record value.** Reading fields one per line (`%dist: S64 = %entry.dist`) is 366 lines across the repo. A binding that takes several fields at once would remove that bookkeeping, since reading a field of an SSA value is not a load. Open, to be decided carefully: whether fields are matched by name or by declaration order (by name survives reordering fields; by order is shorter but breaks silently); what happens with private fields outside the declaring file (skipped, an error, or only allowed when every named field is visible); whether it must name every field or may take a subset; where the types go (one annotation per field, or the record type once); and whether the bindings may be renamed. | `Style-Guide`, `Type-System` |
| 44 | **Address spaces (Harvard targets).** On AVR, flash and RAM are separate address spaces: data in flash is LLVM `addrspace(1)` and is read with `lpm`, not an ordinary load. A preset array left in RAM's address space is copied from flash into RAM at startup, which on the Uno spends its 2 KB on constant tables (the reason avr-gcc has `PROGMEM`). So a pointer into flash must be a different type from `Ptr<T>`, and it must not mix with it. Open: the spelling (a separate `FlashPtr<T>`, or an address-space parameter on `Ptr`); whether preset arrays live in flash by default on Harvard targets, so the bare name of a preset array is a flash pointer there; and what `load` / `get` look like through it. On single-address-space targets the two spellings would be the same type. | `Memory-Model`, `Type-System`, #31 |
| 47 | **Where generic constraints are written.** `TESSERA-FOR-AI.md` says generic routines repeat their constraints and element constraints go on the routines that need them. The stdlib's keyed collections do the opposite: `SortedDict`, `SortedSet`, `Dict`, `Set`, and `PriorityQueue` put `Compare<K>`, `HashEqual<K>`, or `Priority<T>` on the record, and most of their routines say only `K: typename` though they call `%key.compare(...)` or `.hash()`. It compiles because constraints are checked at instantiation (`Tessera/Concepts.cs`): a record's `require` when its type is formed, a routine's when a call instantiates it, and a routine body is never checked against its own `require`. Routines that add a constraint restate some of the record's anyway (`SortedDict.eq` lists `Compare<K>` beside `Equal<V>`). Options: (1) *a record's constraints hold in every routine on it*: routines list only what they add; matches the stdlib, so the guide changes; (2) *every routine lists what its body uses*: explicit where it's read, but repeats the key constraint on dozens of routines per collection, and fits a compiler that checks generic bodies before instantiation; (3) *constraints only on routines*, records keep `typename`: a `SortedDict<K, V>` of a non-comparable `K` can be formed but not used. Tied to it: whether generic bodies should be checked against `require` at all before instantiation. Undecided. | `TESSERA-FOR-AI.md`, `stdlib/collection/`, `Tessera/Concepts.cs` |
| 53 | **Targets without a data stack.** Every current target (AVR, Cortex-M, RISC-V, x86-64, AArch64) has a stack, and `claim` lowers to `alloca`. Recursion is allowed (see [Routines and Generics](Routines-and-Generics#recursion)). Some targets have no data stack: small PICs have only a hardware call stack (C compilers there build a "compiled stack", overlaying locals in static memory, which requires that no routine recurse), and GPU shaders keep allocas in registers or private memory. `claim` carries over, since it's defined by its lifetime rather than its place. Open, if such a target is ever supported: rejecting recursion there with a target-specific error, which means finding every cycle in the call graph, including calls through `Callable`s; and how `Callable`s and variant payload slots map onto it. | `Routines-and-Generics#recursion`, `Memory-Model#slots-claim`, `Compiler-Architecture` |

---

## Size estimates

| Code type                         | Verbosity vs C |
|-----------------------------------|----------------|
| Small algorithms (sort)           | 1.0 to 1.5×    |
| Data structure helpers            | 1.0 to 1.3×    |
| Loop-heavy code (measured)        | 0.8 to 1.1×    |
| Else-if chains (measured)         | about 1.7×     |
| Large data structures (SortedSet) | 1.5 to 2×      |

The measured rows compare the `Mini/` samples, written in a C-like syntax, with the Tessera the generator emits for
them, counting lines that aren't blank or comments (2026-09-28, with `print`, chained expressions, and else-if
chains lowered to `when:`, compute-only blocks folded into arm arguments, and chain conditions written in the
branch, guards written with `continue`): primes 0.81×, gcd 0.85×, fib 0.86×, collatz 1.07×, fizzbuzz 1.67×. A branch that does something needs its
own block (header, body, jump), which is what keeps FizzBuzz higher. The other rows are estimates.

**Learning curve:**

- Block parameter idiom: a few days
- Sigils + memory ops: a few days
- Full specification: 1 to 2 weeks

**Target audience:**

- Primary: compiler and code generator writers, embedded and systems programmers
- Secondary: IR learners and researchers, library authors
- General applications are possible and pay in line count; frameworks, or a higher-level language that lowers to
  Tessera, make them easier
