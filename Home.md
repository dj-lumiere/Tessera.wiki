# Disl

**Disl** *(pronunciation: "diesel")* — Dalmurii's IR Style Language.

An IR-style systems programming language: explicit control flow, manual memory management, a small specification.
Designed for compiler backends, systems tools, and anyone who wants IR discipline without writing IR.

---

## Core Features

| Feature             | Description                                    |
|---------------------|------------------------------------------------|
| **19 keywords**     | Learn once, know the entire spec               |
| **SSA-based**       | Block parameters replace phi nodes             |
| **Explicit memory** | load (`:=`), store (`=`), `alloca`             |
| **No operators**    | Every operation is a named method: `%a.add(%b)` |
| **Generics + concepts** | Monomorphization, zero runtime cost        |
| **C FFI**           | `@external("c")` for direct binding            |
| **LLVM backend**    | 1:1 structural mapping to IR                   |

---

## Quick Example

```disl
routine sum(%n: I64) -> I64
    block entry():
        jump loop(0, 0)

    block loop(%i: I64, %acc: I64):
        %done: Bool = %i.sge(%n)
        branch %done ? return(%acc) : body(%i, %acc)

    block body(%i: I64, %acc: I64):
        %next_acc: I64 = %acc.add(%i)
        jump loop(%i.add(1), %next_acc)
```

---

## Getting Started

- [Introduction](Introduction) — philosophy and positioning
- [Quick Start](Quick-Start) — core syntax at a glance
- [Style Guide](Style-Guide) — how idiomatic Disl reads
- [Roadmap](Roadmap) — status, plan, and open questions
