# Disl

**Disl** *(pronunciation: "diesel")* — Dalmurii's IR Style Language.

An IR-style systems programming language. Explicit control flow, manual memory management, small specification.
Designed for compiler backends, systems tools, and anyone who wants IR discipline without writing IR.

---

## Core Features

| Feature             | Description                         |
|---------------------|-------------------------------------|
| **17 keywords**     | Learn once, know the entire spec    |
| **SSA-based**       | Block parameters replace phi nodes  |
| **Explicit memory** | load (`:=`), store (`=`), alloca    |
| **Generics**        | Monomorphization, zero runtime cost |
| **C FFI**           | `@external("c")` for direct binding |
| **LLVM backend**    | 1:1 structural mapping to IR        |

---

## Quick Example

```disl
routine sum(%n: I64) -> I64
    block entry():
        jump loop(0, 0)

    block loop(%i: I64, %acc: I64):
        %done: Bool = %i.sge(%n)
        branch %done ? finish(%acc) : body(%i, %acc)

    block body(%i: I64, %acc: I64):
        %next_acc: I64 = %acc.add(%i)
        %next_i: I64 = %i.add(1)
        jump loop(%next_i, %next_acc)

    block finish(%result: I64):
        return(%result)
```

---

## Getting Started

- [Introduction](Introduction) — Philosophy and positioning of Disl
- [Quick Start](Quick-Start) — Core syntax at a glance
- [Roadmap](Roadmap) — v0.1 goals and development plan
