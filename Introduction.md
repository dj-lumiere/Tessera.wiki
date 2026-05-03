# Introduction

## What is Disl?

**Disl** *(Dalmurii's IR Style Language)* is a human-readable, human-writable IR — a systems programming language
where you write IR directly, with a small amount of modern-language sugar.

LLVM IR is machine-targeted and hostile to write by hand; Rust has rich abstractions. Disl sits between them —
**keeping all IR values while remaining readable and writable by humans**.

---

## Positioning

```
LLVM IR ──── Disl ──── C ──── Rust
(too low)   (here)  (less   (rich
                    explicit) abstraction)
```

- **Similar territory to C, but more explicit** — control flow is explicit (block parameters, explicit jumps)
- **More approachable than LLVM IR** — type system, generics, sugar
- **Unique position:** "an IR you can actually read and write"

---

## IR Values

The core of Disl is preserving **IR values**.

**IR values = SSA + explicit control flow + explicit memory + cost visibility**

### Features that preserve IR values

| Feature                              | Description                      |
|--------------------------------------|----------------------------------|
| **SSA**                              | Implemented via block parameters |
| **Block + branch + jump**            | Explicit control flow            |
| **Load (`:=`), store (`=`), alloca** | Explicit memory                  |
| **All function calls visible**       | Cost is explicit                 |
| **Sigil** (`%`, `#`)                 | Visual classification            |

### Features that don't break IR values (zero compile-time / runtime cost)

| Feature                 | Description                |
|-------------------------|----------------------------|
| **Generics**            | Monomorphization           |
| **Method call sugar**   | Static dispatch            |
| **Namespace**           | Name organization          |
| **Self keyword**        | Type substitution          |
| **Inline terminator**   | Avoids block boilerplate   |
| **Array literal sugar** | Initialization convenience |

### Features that break IR values (rejected by Disl)

| Feature                | Reason for rejection         |
|------------------------|------------------------------|
| ❌ Mutable variable     | Violates SSA                 |
| ❌ For/while loop       | Hides control flow           |
| ❌ Defer                | Hides automatic cleanup cost |
| ❌ Exception            | Hides control flow           |
| ❌ Virtual dispatch     | Hides cost                   |
| ❌ Operator overloading | Hides function call cost     |
| ❌ Closure              | Hides capture mechanism      |
| ❌ Async                | Hides state machine          |
| ❌ Macro                | Hides code generation        |

---

## Good Fit

**Fit:**

- Compiler backends (LLVM alternative)
- IR learning/research
- Small system tools
- Algorithms (tens to hundreds of lines)
- Small-to-medium data structures

**Limit:**

- General applications (verbose overhead)
- Large programs (tens of thousands of lines)
- Code requiring rich abstractions

---

## Design Principles

1. **Explicitness first** — all control flow, memory, and conversions are visible
2. **Small specification** — ~17 core keywords, learn once to know everything
3. **Cost visibility** — all function calls, allocations, and dispatches are explicit
4. **Single-threaded v0.1** — multithreading in v0.5+
5. **Minimal compiler core** — operations defined in stdlib prelude

---

## Trade-off Framework

Every design decision is evaluated by the *"which is more poison?"* criterion.

**Evaluation criteria:**

- User burden (verbosity, learning)
- Compiler work
- Identity consistency (domain, philosophy)
- 2026 language standards

**Example decisions:**

| Decision       | Choice                     | Reason                                                |
|----------------|----------------------------|-------------------------------------------------------|
| Generics       | **Included**               | Omitting would be outdated in 2026                    |
| Loop           | **Block parameters only**  | for/while weakens identity                            |
| Method sugar   | **Included**               | `#obj` is already visible, sugar is short and natural |
| Unsigned types | **Rejected**               | Signed is sufficient, avoids C pitfalls               |
| Mangling       | **LLVM quoted identifier** | Simple, user-friendly                                 |

---

## Next Steps

- [Quick Start](Quick-Start) — verify syntax with real code
- [Type System](Type-System) — types and sigils in detail
- [Control Flow](Control-Flow) — learn blocks, jumps, and branches
