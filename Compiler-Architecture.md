# Compiler Architecture

---

## Pipeline

```
Source (.disl)
    ↓ Lexer
Tokens
    ↓ Parser
AST
    ↓ Semantic Analysis (type checking, generic instantiation)
Typed AST
    ↓ Code Generation
LLVM IR
    ↓ LLVM
Machine Code
```

---

## Components

### Lexer

Recognizes:

- 17 keywords
- 9 operators
- 3 sigils (`%`, `#`, `@`)
- Punctuation (`:=`, `->`, `?`, `_`, `.`, ...)
- Literals (integer, float, I8, string)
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
- Expressions (sugar operators, function calls, method calls, value select)
- Type expressions (`Ptr<T>`, `Array<T, N>`, `Callable<...>`)
- Struct/enum definitions

**Estimated effort:** 2–3 weeks

### Semantic Analysis

- Type checking (sigil consistency, argument type matching)
- Generic instantiation (monomorphization)
- Concept satisfaction checking (`require` clauses)
- Symbol resolution (namespace, `Self` substitution)
- `const` expression compile-time evaluation

**Estimated effort:** 1–2 weeks

### Code Generation

Typed AST → LLVM IR text (or LLVMSharp API).

Key transformations:

- Block parameters → LLVM IR `phi` nodes (or direct SSA)
- `alloca` → `alloca` instruction
- `:=` / `=` → `load` / `store`
- Field access → `getelementptr`
- `branch`, `select`, `switch` → `br`, `switch`
- `@template` functions → template substitution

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
| `BTreeList<I32, 8>.remove` | `@"_D.BTreeList<I32, 8>.remove"` |

**C functions:** plain symbols (`@malloc`, `@printf`) — no mangling.

**Advantages:**

- No demangling tool needed — profiler/debugger output is immediately readable
- Simple compiler implementation (trivial mangling function)
- ELF/Mach-O/COFF all support arbitrary byte-sequence symbols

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
        %result: I32 = %a + %b
        return(%result)
```

→

```llvm
define I32 @"_D.add"(I32 %a, I32 %b) {
entry:
    %result = add I32 %a, %b
    ret I32 %result
}
```

---

```disl
routine binary_search(#arr: Ptr<I32>, %length: I64, %target: I32) -> I64
    block entry():
        jump loop(0, %length)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = sge(%lo, %hi)
        branch %done ? not_found() : check(%lo, %hi)
```

→

```llvm
define I64 @"_D.binary_search"(Ptr %arr, I64 %length, I32 %target) {
entry:
    br label %loop

loop:
    %lo = phi I64 [ 0, %entry ], [ ..., %... ]
    %hi = phi I64 [ %length, %entry ], [ ..., %... ]
    %done = icmp sge I64 %lo, %hi
    br i1 %done, label %not_found, label %check

; ...
}
```

Block parameters are lowered to `phi` nodes.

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
