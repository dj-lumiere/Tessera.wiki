# Compiler Architecture

---

## Pipeline

```
Source (.tess)
    ↓ Lexer
Tokens
    ↓ Parser
AST
    ↓ Target Resolution (@target / @feature filtering, C ABI alias resolution)
Target-Resolved AST
    ↓ Semantic Analysis (type checking, generic instantiation)
Typed AST
    ↓ Code Generation
LLVM IR (fully target-specific)
    ↓ LLVM
Machine Code
```

---

## Components

### Lexer

Recognizes:

- 23 keywords
- No operators (all operations are method calls)
- `@` for attributes; `%` and `#` are ordinary name characters (no sigils)
- Punctuation (`->`, `?`, `_`, `.`, `::`, ...)
- Line continuation (`\` at end of line; newlines inside `()`, `[]`, `{}`)
- Literals (integer, float, `b'…'` byte, `'…'` char, string)
- Identifiers
- Comments (`//`, and `///` doc comments)

Estimated effort: 1 to 2 weeks.

### Parser

Recursive descent or Pratt parser.

Syntax to cover:

- `routine` definitions (generic, namespace, attribute)
- `block` and block parameters
- All terminators (`jump`, `branch`, `when`, `return`, `unreachable`)
- Inline terminators
- Expressions (routine calls, method calls, value select)
- Type expressions (`Ptr<T>`, `Array<T, N>`, `Callable<...>`)
- Record/choice/preset definitions
- `concept`, `conform`, `require` clauses

Estimated effort: 2 to 3 weeks.

### Semantic Analysis

- Name resolution (values in scope, modules, imports) and type checking (argument type matching)
- Generic instantiation (monomorphization)
- Concept checking: `conform` declarations have the required routines; `require` constraints hold at each instantiation
- Symbol resolution (namespace), method-call resolution by receiver type
- Block visibility (routine params + block params + same-block values)
- **Target resolution** (`@target` / `@feature` predicate filtering, C ABI alias resolution)
- `preset` expression compile-time evaluation

Estimated effort: 1 to 2 weeks.

### Code Generation

Typed AST → LLVM IR text (or LLVMSharp API).

Main transformations:

- Block parameters → LLVM IR `phi` nodes (or direct SSA)
- `claim` → `alloca` instruction
- `p.load()` / `p.store(v)` → `load` / `store` (LLVM templates on `Ptr<T>` and `Addr`)
- Place expressions (`p.f`, `p[i]`) → `getelementptr`
- `branch`, `when:` → `br`; `when v:` → `switch`
- `@template` routines → template substitution
- `@llvm("…")` records → the named LLVM type (integers, floats, `Bool`, `Ptr`, `Array`)

Estimated effort: 1 to 2 weeks.

---

## Symbol Mangling

Tessera uses LLVM IR's quoted identifiers to preserve source names as symbols without complex mangling.

```
source name:            List<S32>.push
LLVM IR symbol:         @"_D.List<S32>.push"
object file symbol:     _D.List<S32>.push
```

**Rules:**

- Prefix `_D.` identifies Tessera symbols
- Source name preserved as is, with no encoding
- Uses LLVM IR `@"..."` quoted identifiers

**Examples:**

| Source                     | LLVM IR                          |
|----------------------------|----------------------------------|
| `my_func`                  | `@"_D.my_func"`                  |
| `my_func<S32>`             | `@"_D.my_func<S32>"`             |
| `List<S32>.push`           | `@"_D.List<S32>.push"`           |
| `Array<S32, 8>.get`        | `@"_D.Array<S32, 8>.get"`        |

C functions keep plain symbols (`@malloc`, `@printf`), with no mangling.

**Advantages:**

- No demangling tool needed: profiler/debugger output is readable as is
- Simple compiler implementation (trivial mangling function)
- ELF/Mach-O/COFF all support arbitrary byte-sequence symbols

---

## Target Resolution

Target-conditional code (`@target` / `@feature` annotations and the `CInt` / `CSize` / `CLong` / `CWChar` aliases)
is resolved entirely in the frontend. The IR emitted for a single build is fully target-specific: no conditional
branches, no abstract widths, no runtime dispatch.

### Build Target: the Triple

A target is written as a **triple** with three mandatory components:

```
<arch>-<os>-<abi>
```

| Component | Meaning                                              | Values                                                            |
|-----------|------------------------------------------------------|-------------------------------------------------------------------|
| `arch`    | instruction set, **including** width variants, in LLVM spelling | `x86_64`, `x86`, `aarch64`, `arm`, `riscv64`, `riscv32`, `powerpc64le`, `mipsel`, `wasm32`, `wasm64`, … |
| `os`      | operating system                                     | `linux`, `windows`, `macos`, `freebsd`, `wasi`, `none` (freestanding), … |
| `abi`     | C library / ABI environment                          | `gnu`, `gnux32`, `gnu_ilp32`, `musl`, `msvc`, `android`, `eabi`, `eabihf`, `none`, … |

Pointer width isn't written in the triple. The compiler derives it from `arch` and `abi` (`x86_64` + `gnux32`
→ 32-bit) and exposes it in the target context as `size`, so `@target(size: 64)` works as a predicate.

Tessera supports little-endian targets only. Big-endian triples (`aarch64_be-…`, `armeb-…`, `powerpc64-…`,
`mips-…`, `s390x-…`) are rejected, and there is no `endian` predicate. Byte order in data (network order, file
formats) is handled explicitly with `bswap`. If a big-endian target is ever needed, an `endian` predicate can be
added then.

The compiler checks each triple against a table of valid combinations. `x86_64-linux-eabihf` is rejected.

| Tessera triple              | LLVM triple                     | `size` |
|--------------------------|---------------------------------|--------|
| `x86_64-linux-gnu`       | `x86_64-unknown-linux-gnu`      | 64     |
| `x86_64-linux-musl`      | `x86_64-unknown-linux-musl`     | 64     |
| `x86_64-linux-gnux32`    | `x86_64-unknown-linux-gnux32`   | 32     |
| `x86_64-windows-msvc`    | `x86_64-pc-windows-msvc`        | 64     |
| `x86-windows-msvc`       | `i686-pc-windows-msvc`          | 32     |
| `aarch64-macos-none`     | `arm64-apple-macosx`            | 64     |
| `powerpc64le-linux-gnu`  | `powerpc64le-unknown-linux-gnu` | 64     |
| `mipsel-linux-gnu`       | `mipsel-unknown-linux-gnu`      | 32     |
| `wasm32-wasi-none`       | `wasm32-unknown-wasi`           | 32     |
| `arm-none-eabihf`        | `armv7-none-eabihf`             | 32     |

LLVM's vendor component (`unknown`, `pc`, `apple`) has no counterpart; the compiler fills it in.

### CPU Features

Separately from the target, a build has a **feature set**: the CPU extensions the generated code may assume.

```
tessera --target=x86_64-linux-gnu --cpu=x86-64-v3 source.tess
tessera --target=x86_64-linux-gnu --feature=+avx2,+bmi2,-avx512f source.tess
tessera --target=aarch64-macos-none --cpu=native source.tess
```

- `--cpu=<name>` sets a baseline feature set: an LLVM CPU name (`x86-64-v3`, `apple-m1`, `cortex-a72`), or `native`
  to probe the build host.
- `--feature=+a,-b` adds or removes individual features on top of the baseline.
- Feature names use LLVM spelling (`avx2`, `bmi2`, `popcnt`, `neon`, `sve`, `crc`, `zbb`, …). A feature that is
  unknown for the target's arch is a compile error.
- The resolved set is passed to LLVM as the module's `target-cpu` / `target-features`.

### Target Context

The triple and the feature set are parsed into one target context, queried throughout semantic analysis:

```
target_context {
    arch:     "x86_64",
    os:       "linux",
    abi:      "gnu",
    size:     64,      ; derived from arch + abi
    cpu:      "x86-64-v3",
    features: { sse2, sse4.2, popcnt, avx, avx2, bmi1, bmi2, fma, … },
    llvm_triple: "x86_64-unknown-linux-gnu",
}
```

`tessera --print-target` prints the fully resolved context. This is useful with `--cpu=native` and with defaults.

### `@target` / `@feature` Predicate Filtering

For each name with one or more annotated definitions:

1. Evaluate every predicate against the target context. A definition matches when its `@target` **and** its
   `@feature` both hold. A missing attribute counts as "always".
2. Drop non-matching definitions before type checking proceeds.
3. Error if none match: `no definition of <name> for target x86_64-linux-gnu [cpu x86-64-v2];
   candidates: [feature: avx2], [feature: sse4.2]`.
4. Error if more than one matches: `ambiguous definition of <name>; matched: [size: 64], [arch: "x86_64"]`.
   There is no specificity ranking; write predicates that are mutually exclusive, for example with `!avx2`.

Dropped definitions must still **parse**, so syntax errors surface during development, but they don't need to type
check for the current target.

### C ABI Alias Resolution

`CInt`, `CLong`, `CSize`, `CWChar` resolve to fixed-width integers from the target context:

| Alias    | Rule                                                        |
|----------|-------------------------------------------------------------|
| `CInt`   | `S32`                                                       |
| `CLong`  | `os: windows` → `S32` (LLP64); otherwise the width of `size` (ILP32 → `S32`, LP64 → `S64`) |
| `CSize`  | the width of `size`                                         |
| `CWChar` | `os: windows` → `S16`; otherwise `S32`                      |

| Alias    | `x86_64-linux-gnu` | `x86_64-windows-msvc` | `x86-linux-gnu` | `x86_64-linux-gnux32` (x32) |
|----------|--------------------------|-----------------------------|-----------------------|--------------------------------|
| `CInt`   | `S32`                    | `S32`                       | `S32`                 | `S32`                          |
| `CLong`  | `S64`                    | `S32`                       | `S32`                 | `S32`                          |
| `CSize`  | `S64`                    | `S64`                       | `S32`                 | `S32`                          |
| `CWChar` | `S32`                    | `S16`                       | `S32`                 | `S32`                          |

After resolution, the typed AST contains only fixed-width integers. `CSize` doesn't appear in the IR or in any
later analysis.

### Operation Restrictions on C Aliases

C aliases are boundary markers. The semantic analyzer rejects:

- Arithmetic, comparison, bitwise operations on alias-typed values.
- Implicit conversion to or from any other type.
- Use as record field types outside FFI records (records that mirror a C layout or are passed through `@external` routines).

Permitted:

- Use in `@external` routine declarations and FFI record fields.
- Explicit conversion via the prelude intrinsics `bitcast` / `trunc` / `zext` / `sext` to a fixed-width integer.

This forces the target-dependent width to live at exactly one visible operation per FFI boundary; downstream business
logic operates on fixed-width types only.

### Pipeline Position

```
Parser → AST
    ↓
Target Resolution
    - parse --target triple + --cpu / --feature → context
    - filter @target / @feature overloads
    - resolve C ABI aliases to fixed-width
    ↓
Semantic Analysis (type check, monomorphize, ...)
    ↓
Code Generation
```

Target resolution runs **before** type checking so that subsequent passes see only the surviving definitions and only
fixed-width types.

---

## Generic Monomorphization

```
List<S32>.push call encountered
    → no List<S32> instance yet → generate one
    → substitute T = S32 in the body
    → symbol @"_D.List<S32>.push"

List<F64>.push call encountered
    → generate a separate instance
    → symbol @"_D.List<F64>.push"
```

- Concrete type versions generated at compile time
- No runtime boxing/vtable
- Code size may increase (trade-off)

---

## LLVM IR Output Example

```tessera
routine add(a: S32, b: S32) -> S32
    block entry():
        result : S32 = a.add(b)
        return(result)
```

→

```llvm
define i32 @"_D.add"(i32 %a, i32 %b) {
entry:
    %result = add i32 %a, %b
    ret i32 %result
}
```

---

```tessera
routine binary_search(arr: Ptr<S32>, length: U64, target: S32) -> S64
    block entry():
        jump loop(0, length)

    block loop(lo: U64, hi: U64):
        done : Bool = lo.ge(hi)
        branch done ? return(-1) : check(lo, hi)
```

→

```llvm
define i64 @"_D.binary_search"(ptr %arr, i64 %length, i32 %target) {
entry:
    br label %loop

loop:
    %lo = phi i64 [ 0, %entry ], [ ..., %... ]
    %hi = phi i64 [ %length, %entry ], [ ..., %... ]
    %done = icmp sge i64 %lo, %hi
    br i1 %done, label %loop.ret, label %check

loop.ret:                     ; inline return(-1)
    ret i64 -1

; ...
}
```

Block parameters are lowered to `phi` nodes. An inline terminator (`return(-1)` inside a `branch`) becomes a small
synthesized block.

---

## Implementation Language

**Recommended: C#**

- Well-suited for compiler development
- LLVMSharp (LLVM C# bindings) available
- Fast development velocity

**Alternatives:**

- C (low-level control, slower development)
- Rust (suitable but has learning cost)
- OCaml/F# (traditional compiler languages)

---

## Backend

### v0.1: LLVM IR

1:1 structural mapping with Tessera:

- Block → LLVM basic block
- Block parameter → phi node
- `claim` → `alloca`
- `jump/branch/when` → `br/switch`
- SSA preserved

Implementation approach:

- Text generation: string concatenation, simple
- LLVMSharp: type-safe C# LLVM bindings

### v0.5+

- C transpile backend
- Cranelift backend (optional)

---

## Effort Estimates

| Component         | Estimate                   |
|-------------------|----------------------------|
| Lexer             | 1 to 2 weeks               |
| Parser            | 2 to 3 weeks               |
| Semantic analysis | 1 to 2 weeks               |
| Code generation   | 1 to 2 weeks               |
| Stdlib            | 1 week                     |
| **Total**         | **5 to 8 weeks (1 to 2 months)** |
