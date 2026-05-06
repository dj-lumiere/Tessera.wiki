# FAQ

---

## Why are there no unsigned types (`u8`, `u32`, etc.)?

Disl follows the LLVM IR model — integers are **bit patterns**, and signedness is determined by the operation.

```disl
; same bit pattern, different semantics
%signed_cmp: Bool = slt(%a, %b)    ; signed comparison
%unsigned_cmp: Bool = ult(%a, %b)  ; unsigned comparison
```

C's unsigned types carry the meaning of "modular arithmetic integers," which is the source of many bugs (the `size_t`
comparison pitfall, etc.). Disl eliminates type-level signedness and makes operation-level signedness explicit instead.

---

## Why are there no `for` or `while` loops?

To preserve SSA discipline and keep control flow explicit. Block parameter loops directly express phi nodes, and state passing is always visible.

```disl
; equivalent to for (i = 0; i < n; i++)
jump loop(0)

block loop(%i: I64):
    %done: Bool = sge(%i, %n)
    branch %done ? exit() : body(%i)
```

`for`/`while` hide control flow and weaken Disl's identity as an IR-style language. Block parameters feel unfamiliar at first
but become natural within a few days, and the state flow is always visible.

---

## Why is there no `defer`?

`defer` hides cleanup — a violation of cost visibility. In Disl you call `free` explicitly.

```disl
%alloc: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>(%alloc)
#data: Ptr<I32> = alloc<I32>(#alloc, 100)

; ... use

free<I32>(#alloc, #data)   ; explicit release
```

Resource release is explicit, so it's always visible in the code flow when deallocation happens.

---

## Why block parameters instead of phi nodes?

LLVM IR's phi syntax is awkward:

```llvm
; LLVM IR phi syntax
%x = phi I32 [ 0, %entry ], [ %x_next, %loop_body ]
```

Block parameters are natural like function arguments:

```disl
block loop(%i: I64, %sum: I64):
    ; %i and %sum are "inputs" to this block
```

The semantics are identical; they are lowered to phi nodes during code generation.

---

## Why no operators or operator overloading?

Because operators hide what operation is happening and on what types. `%a.add(%b)` is unambiguously integer addition;
a hypothetical `%a + %b` would require the reader to look up what `+` means for the type in scope. Explicit named
method calls make signedness, semantics, and cost visible at every use site.

---

## Why no inheritance / virtual dispatch?

The cost would be hidden. When dynamic dispatch is needed, use a manual vtable (struct + Callable):

```disl
struct Handler
    handle_fn: Callable<@callconv("c"), (Ptr<Void>, I32), Void>
    state: Ptr<Void>
```

This makes it visible in code that "this call goes through a function pointer."

---

## Why quoted identifiers instead of C++ mangling?

C++ mangling is a historical artifact from 1980s linker constraints. Modern linkers (ELF, Mach-O, COFF) support
arbitrary byte-sequence symbols. Using LLVM IR's `@"..."` quoted identifiers provides:

- No demangling tool needed
- Profiler/debugger output is immediately readable
- Simple compiler implementation

```
C++:  _ZN4ListIiE4pushEi    (unreadable without c++filt)
Disl: _D.List<I32>.push     (immediately recognizable)
```

---

## How do Concepts differ from Rust traits?

|                  | Rust trait                     | Disl concept                              |
|------------------|--------------------------------|-------------------------------------------|
| Implementation   | `impl Trait for Type` required | auto-satisfied if required routines exist |
| Dynamic dispatch | possible via `dyn Trait`       | none (static only)                        |
| vtable           | generated for `dyn`            | none                                      |
| Runtime overhead | present for `dyn`              | none                                      |

Disl concepts are purely compile-time tools.

---

## Why no exceptions?

Exceptions hide control flow. In Disl, errors are handled via return values:

```disl
; Result pattern (manual)
struct ParseResult
    ok: Bool
    value: I64
    error: I32

routine parse_int(#s: Ptr<I8>, %len: I64) -> ParseResult
    block entry():
        ; success
        return(ParseResult { ok: true, value: %n, error: 0 })
        ; failure
        return(ParseResult { ok: false, value: 0, error: -1 })
```

---

## Why write the stdlib before the compiler exists?

For language design validation. By writing real algorithms and data structures directly in Disl:

- Verify syntax ergonomics
- Discover missing features (e.g., inline terminators)
- Establish block parameter loop patterns
- Validate the concept system design

This approach thoroughly validates the language before investing in compiler implementation.

---

## What are the biggest constraints in v0.1?

- **Loop verbosity** — block parameter loops need 3–5 more lines than `for`/`while`
- **No automatic length inference** — string length must always be explicit
- **Single-threaded** — multithreading in v0.5+
- **Manual error handling** — errors via return values, no exceptions

These constraints are intentional trade-offs — choices to keep v0.1 scope realistic while preserving IR discipline.
