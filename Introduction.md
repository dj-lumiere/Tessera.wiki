# Introduction

## What is Tessera?

**Tessera is a structured SSA language built from explicit operations.** It's a systems language that adopts IR
discipline as its foundation: SSA values, explicit block-based control flow, and explicit memory.

Tessera is an attempt to keep what makes IR honest, one explicit step at a time, while taming what makes it painful
to write by hand. Nothing happens between the lines: phi nodes become block parameters, raw integers become typed
values, and hand-rolled loops over memory become collections.

A tessera is one tile of a mosaic, and a Tessera program is assembled the same way. Each level is made of whole
pieces of the level below:

```
operation → block → routine → module → solution
```

- An **operation** is one explicit step: a named method (`%a.add(%b)`), a load (`%p.load()`), a store (`%p.store(%v)`), a stack slot (`claim`), or
  a call. There are no operators, so each operation names what it does.
- A **block** is a straight run of operations. Values enter as block parameters instead of phi nodes, and the block
  ends in exactly one terminator (`jump`, `branch`, `when`, `return`).
- A **routine** is a set of blocks with one entry. Control moves between its blocks only through terminators.
- A **module** is a namespace for routines, types, and constants (`Standard::Format`). It's declared in the source and
  doesn't follow the file layout.
- A **solution** is the code compiled together to make one application.

Modules and solutions are still a draft ([Modules](Modules)); today every file on the command line, plus the stdlib,
forms one solution with a single namespace.

LLVM IR is machine-targeted and hostile to write by hand; Rust has rich abstractions. Tessera sits between them, with
systems-level control and the structural clarity of an IR.

---

## Positioning

```
LLVM IR ---- Tessera ---- C ---- Rust
(too low)   (here)  (less   (rich
                    explicit) abstraction)
```

- Similar territory to C, but more explicit: control flow is explicit (block parameters, explicit jumps).
- More approachable than LLVM IR: it has a type system, generics, and sugar.
- IR discipline is the foundation of the language design rather than a compilation target.

---

## IR Discipline

The core of Tessera is IR discipline: the properties that make IRs structurally clear, applied as the foundation of
the language design.

**IR discipline = SSA + explicit control flow + explicit memory + cost visibility**

### Features that uphold IR discipline

| Feature                              | Description                      |
|--------------------------------------|----------------------------------|
| **SSA**                              | Implemented via block parameters |
| **Block + branch + jump**            | Explicit control flow            |
| **`load()`, `store()`, claim**      | Explicit memory                  |
| **All routine calls visible**        | Cost is explicit                 |
| **Sigil** (`%`)                      | Values stand apart from everything else |

### Features that don't break IR discipline (zero compile-time / runtime cost)

| Feature                 | Description                |
|-------------------------|----------------------------|
| **Generics**            | Monomorphization           |
| **Method call sugar**   | Static dispatch            |
| **Namespace**           | Name organization          |
| **Inline terminator**   | Avoids block boilerplate   |
| **Array literal sugar** | Initialization convenience |
| **Concepts**            | Compile-time contracts     |

### Features that break IR discipline (rejected by Tessera)

| Feature                | Reason for rejection         |
|------------------------|------------------------------|
| Mutable variable       | Violates SSA                 |
| For/while loop         | Hides control flow           |
| Defer                  | Hides automatic cleanup cost |
| Exception              | Hides control flow           |
| Virtual dispatch       | Hides cost                   |
| Operators / overloading | Hide which operation runs   |
| Closure                | Hides capture mechanism      |
| Async                  | Hides state machine          |
| Macro                  | Hides code generation        |

---

## Good Fit

**Fit:**

- Compiler backends, and a target for code generators to emit (see `Mini/`)
- Embedded and systems code, from the Arduino Uno to Linux boards (below)
- Libraries where cost matters: the stdlib itself is about 37,000 lines of Tessera
- IR learning and research

**Trade-offs:**

- Application logic takes about as many lines as C for loop-heavy code (0.8 to 1.1 times) and more for branchy
  code, because every step is written out (see [Roadmap](Roadmap#size-estimates)).
- There are no built-in closures, async, or virtual dispatch. Patterns cover them (a manual vtable like `Allocator`,
  a record holding a callback's state), and a framework can package those patterns.
- High-level application code is often easier to write in a language that lowers to Tessera.

**Embedded** is a supported domain: explicit control flow, explicit allocation, and no unwinding fit it. The targets
run from an 8-bit AVR (Arduino Uno: 16-bit pointers, 2 KB of RAM, 32 KB of flash, separate program and data memory)
through Cortex-M (M0+ to M33), the Raspberry Pi Pico (RP2040, RP2350) and bare-metal RISC-V, up to hosted 64-bit
Linux boards (Raspberry Pi 4 and 5, rv64). So the stdlib has to work without libc and link only the code a program
reaches, and golden tests can run under emulators (simavr, QEMU). What that still needs, such as mutable globals and
interrupt routines, is in [Roadmap](Roadmap#open-questions).

---

## Design Principles

1. **Explicitness first:** all control flow, memory, and conversions are visible.
2. **Small specification:** 25 keywords, few enough to learn in full.
3. **Cost visibility:** all routine calls, allocations, and dispatches are explicit.
4. **Single-threaded v0.1:** multithreading comes in v0.5+.
5. **Minimal compiler core:** even integers, floats, `Bool`, and `Ptr`, and their operations, are defined in the stdlib (`@llvm` types, `@template` intrinsics).

---

## Core Properties

Six properties define what Tessera is at a design level:

**1. Machine visibility + compile-time abstraction are separate layers**
All runtime operations are visible in the source: there is no hidden dispatch, allocation, or control flow. Compile-time abstractions (generics, concepts, monomorphization) are used freely, but they are erased before runtime. The two layers are strictly separated: what exists at runtime is visible, and what doesn't exist at runtime costs nothing.

**2. Values are marked; memory is a call**
Every value is written `%name`, so a value never shares a name with a routine, type, block, or keyword, and adding a keyword never breaks a program. Every binding states its type, and memory is touched only by a `load` or `store` call; `=` only binds. Reading any line of Tessera tells you which names are values and whether memory is accessed.

**3. Block parameters + explicit terminators**
Control flow reads like function calls. Block parameters are the human-friendly form of phi nodes: values are passed forward explicitly rather than collected from predecessors. Terminators (`jump`, `branch`, `when`, `return`) are always named and always visible; nothing happens implicitly at a block boundary.

**4. Modern hardware assumptions**
8-bit `char`, two's complement integers, IEEE 754 floats, power-of-two integer widths. This hardware model is fixed, so Tessera does not carry C90's undefined-behavior baggage around signedness, overflow, or representation.

**5. Strict at boundaries, free inside**
FFI alias arithmetic is prohibited. The C ABI is supported, but it may not leak into the language model. Inside a Tessera program, the rules are clean and consistent. At the boundary with C, explicit FFI attributes mark the crossing point.

**6. 2026 modernity**
Generics, concepts, methods, and attributes are all included, because omitting them in 2026 would be a step backward. The constraint is that they must disappear at compile time: no vtables, no runtime type information, no hidden overhead. The ergonomics are modern, and the cost model is still that of IR discipline.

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
| Method sugar   | **Included**               | `%obj` is already visible, sugar is short and natural |
| Integer types  | **Signed, unsigned** | `S8` to `S256`, `U8` to `U256`, plus `Byte` for memory; overflow panics |
| Mangling       | **LLVM quoted identifier** | Simple, user-friendly                                 |

---

## Next Steps

- [Quick Start](Quick-Start): verify syntax with real code
- [Type System](Type-System): types and sigils in detail
- [Control Flow](Control-Flow): blocks, jumps, and branches
