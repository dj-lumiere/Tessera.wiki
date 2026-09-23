# Compiler Architecture

---

## Pipeline

```
Source (.disl)
    ↓ Lexer
Tokens
    ↓ Parser
AST
    ↓ Target Resolution (@target filtering, C ABI alias resolution)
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

- 19 keywords
- No operators (all operations are method calls)
- 3 sigils (`%`, `#`, `@`)
- Punctuation (`:=`, `->`, `?`, `_`, `.`, ...)
- Line continuation (`\` at end of line; newlines inside `()`, `[]`, `{}`)
- Literals (integer, float, `b'…'` byte, `'…'` char, string)
- Identifiers
- Comments (starting with `;`)

**Estimated effort:** 1–2 weeks

### Parser

Recursive descent or Pratt parser.

Key syntax:

- `routine` definitions (generic, namespace, attribute)
- `block` and block parameters
- All terminators (`jump`, `branch`, `select`, `switch`, `return`, `unreachable`)
- Inline terminators
- Expressions (routine calls, method calls, value select)
- Type expressions (`Ptr<T>`, `Array<T, N>`, `Callable<...>`)
- Struct/enum/const definitions
- `concept`, `conform`, `require` clauses

**Estimated effort:** 2–3 weeks

### Semantic Analysis

- Type checking (sigil consistency, argument type matching)
- Generic instantiation (monomorphization)
- Concept checking: `conform` declarations have the required routines; `require` constraints hold at each instantiation
- Symbol resolution (namespace), method-call resolution by receiver type
- Block visibility (routine params + block params + same-block values)
- **Target resolution** (`@target` predicate filtering, C ABI alias resolution)
- `const` expression compile-time evaluation

**Estimated effort:** 1–2 weeks

### Code Generation

Typed AST → LLVM IR text (or LLVMSharp API).

Key transformations:

- Block parameters → LLVM IR `phi` nodes (or direct SSA)
- `alloca` → `alloca` instruction
- `:=` → `load`; unannotated `=` → `store`
- Place expressions (`#p.f`, `#p[i]`) → `getelementptr`
- `branch`, `select`, `switch` → `br`, `switch`
- `@template` routines → template substitution
- `@llvm("…")` structs → the named LLVM type (primitives, `Ptr`, `Array`)

**Estimated effort:** 1–2 weeks

---

## Symbol Mangling

Disl uses LLVM IR's quoted identifiers to preserve source names as symbols without complex mangling.

```
source name:            List<I32>.push
LLVM IR symbol:         @"_D.List<I32>.push"
object file symbol:     _D.List<I32>.push
```

**Rules:**

- Prefix `_D.` identifies Disl symbols
- Source name preserved as-is — no encoding
- Leverages LLVM IR `@"..."` quoted identifiers

**Examples:**

| Source                     | LLVM IR                          |
|----------------------------|----------------------------------|
| `my_func`                  | `@"_D.my_func"`                  |
| `my_func<I32>`             | `@"_D.my_func<I32>"`             |
| `List<I32>.push`           | `@"_D.List<I32>.push"`           |
| `Array<I32, 8>.get`        | `@"_D.Array<I32, 8>.get"`        |

**C functions:** plain symbols (`@malloc`, `@printf`) — no mangling.

**Advantages:**

- No demangling tool needed — profiler/debugger output is immediately readable
- Simple compiler implementation (trivial mangling function)
- ELF/Mach-O/COFF all support arbitrary byte-sequence symbols

---

## Target Resolution

Target-conditional code (`@target` annotations, `CInt`/`CSize`/`CLong`/`CWChar` aliases) is resolved entirely in the frontend. The IR emitted for any single build is fully target-specific — no conditional branches, no abstract widths, no runtime dispatch.

### Build Target

The compiler accepts a target via CLI:

```
disl --target=x86_64-unknown-linux-gnu source.disl
disl --target=i686-pc-windows-msvc   source.disl
```

The triple is parsed into a target-context object queried throughout semantic analysis:

```
target_context {
    triple:  "x86_64-unknown-linux-gnu",
    arch:    "x86_64",
    os:      "linux",
    size:    64,             ; pointer / size_t width in bits
    endian:  "little",
}
```

### `@target` Predicate Filtering

For each name with one or more `@target`-annotated definitions:

1. Evaluate every predicate against the target context.
2. Drop non-matching definitions before type-checking proceeds.
3. Error if zero match — `no definition of <name> for target <triple>; candidates: [size:64], [size:32]`.
4. Error if more than one match — `ambiguous definition of <name>; matched: [size:64], [arch:"x86_64"]`.

Dropped definitions must still **parse** cleanly (so syntax errors surface during dev), but they need not type-check for the current target.

### C ABI Alias Resolution

`CInt`, `CLong`, `CSize`, `CWChar` are resolved to fixed-width primitives during semantic analysis using a lookup table keyed by `(arch, os)`:

| Alias    | Linux x86_64 | Windows x86_64 | Linux i386 |
|----------|--------------|----------------|------------|
| `CInt`   | `I32`        | `I32`          | `I32`      |
| `CLong`  | `I64`        | `I32`          | `I32`      |
| `CSize`  | `I64`        | `I64`          | `I32`      |
| `CWChar` | `I32`        | `I16`          | `I32`      |

After resolution the typed AST contains only fixed-width primitives — `CSize` does not appear in IR or in any post-resolution analysis.

### Operation Restrictions on C Aliases

C aliases are boundary markers. The semantic analyzer rejects:

- Arithmetic, comparison, bitwise operations on alias-typed values.
- Implicit conversion to or from any other type.
- Use as struct field types outside FFI structs (structs that mirror a C layout or are passed through `@external` routines).

Permitted:

- Use in `@external` routine declarations and FFI struct fields.
- Explicit conversion via the prelude intrinsics `bitcast` / `trunc` / `zext` / `sext` to a fixed-width primitive.

This forces the target-dependent width to live at exactly one visible operation per FFI boundary; downstream business logic operates on fixed-width types only.

### Pipeline Position

```
Parser → AST
    ↓
Target Resolution
    - apply CLI target → context
    - filter @target overloads
    - resolve C ABI aliases to fixed-width
    ↓
Semantic Analysis (type check, monomorphize, ...)
    ↓
Code Generation
```

Target resolution runs **before** type checking so that subsequent passes see only the surviving definitions and only fixed-width types.

---

## Generic Monomorphization

```
List<I32>.push call encountered
    → no List<I32> instance yet → generate one
    → substitute T = I32 in the body
    → symbol @"_D.List<I32>.push"

List<F64>.push call encountered
    → generate a separate instance
    → symbol @"_D.List<F64>.push"
```

- Concrete type versions generated at compile time
- No runtime boxing/vtable
- Code size may increase (trade-off)

---

## LLVM IR Output Example

```disl
routine add(%a: I32, %b: I32) -> I32
    block entry():
        %result: I32 = %a.add(%b)
        return(%result)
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

```disl
routine binary_search(#arr: Ptr<I32>, %length: I64, %target: I32) -> I64
    block entry():
        jump loop(0, %length)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = %lo.sge(%hi)
        branch %done ? return(-1) : check(%lo, %hi)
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

Block parameters are lowered to `phi` nodes. An inline terminator (`return(-1)` inside a `branch`) becomes a small synthesized block.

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

1:1 structural mapping with Disl:

- Block → LLVM basic block
- Block parameter → phi node
- `alloca` → `alloca`
- `jump/branch/select` → `br/switch`
- SSA preserved

Implementation approach:

- **Text generation** — string concatenation, simple
- **LLVMSharp** — type-safe C# LLVM bindings

### v0.5+

- C transpile backend
- Cranelift backend (optional)

---

## Effort Estimates

| Component         | Estimate                   |
|-------------------|----------------------------|
| Lexer             | 1–2 weeks                  |
| Parser            | 2–3 weeks                  |
| Semantic analysis | 1–2 weeks                  |
| Code generation   | 1–2 weeks                  |
| Stdlib            | 1 week                     |
| **Total**         | **5–8 weeks (1–2 months)** |
