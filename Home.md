# Tessera

**Tessera is a structured SSA language built from explicit operations.**

Operations make blocks, blocks make routines, routines live in modules, and modules are compiled together as a
solution. It has explicit control flow, manual memory management, and a small specification. It is designed for
compiler backends, systems tools, and anyone who wants IR discipline without writing IR.

## Structure

```
operation → block → routine → module → solution
```

| Level | What it is |
|-------|------------|
| **operation** | One explicit step: a named method (`%a.add(%b)`), a load (`#p.load()`), a store (`#p.store(%v)`), a stack slot (`claim`), a call |
| **block** | Operations in a straight line, with values in as block parameters and exactly one terminator at the end |
| **routine** | Blocks with one entry; control moves between them only through terminators |
| **module** | A namespace for routines, types, and constants, declared in the source *(draft, see [Modules](Modules))* |
| **solution** | The code compiled together to make one application *(draft, see [Modules](Modules))* |

---

## Core Features

| Feature             | Description                                    |
|---------------------|------------------------------------------------|
| **21 keywords**     | Few enough to learn the whole spec             |
| **SSA-based**       | Block parameters replace phi nodes             |
| **Explicit memory** | `load()`, `store()`, `claim`                   |
| **No operators**    | Every operation is a named method: `%a.add(%b)` |
| **Generics + concepts** | Monomorphization, zero runtime cost        |
| **C FFI**           | `@external("c")` for direct binding            |
| **LLVM backend**    | 1:1 structural mapping to IR                   |

---

## Quick Example

```tessera
routine sum(%n: U64) -> U64
    block entry():
        jump loop(0, 0)

    block loop(%i: U64, %acc: U64):
        %done : Bool = %i.ge(%n)
        branch %done ? return(%acc) : body(%i, %acc)

    block body(%i: U64, %acc: U64):
        %next_acc : U64 = %acc.add(%i)
        jump loop(%i.add(1), %next_acc)
```

---

## Getting Started

- [Introduction](Introduction): philosophy and positioning
- [Quick Start](Quick-Start): core syntax at a glance
- [Style Guide](Style-Guide): how idiomatic Tessera reads
- [Roadmap](Roadmap): status, plan, and open questions
