# FAQ

---

## Why are there no unsigned types (`u8`, `u32`, etc.)?

> **Planned change:** this answer describes the current stdlib. On 2026-09-28 the design moved to separate raw-bits
> (`Byte`, `Bits16`–`Bits256`), signed (`S8`–`S256`), and unsigned (`U8`–`U256`) types with unified operation names
> (`div`, `lt`), because every binding already states its type. See [Roadmap #37](Roadmap#open-questions). This entry
> will be rewritten when the stdlib changes.

Tessera follows the LLVM IR model: integers are **bit patterns**, and signedness is a property of the operation, not
of the type.

```tessera
; same bits, different operation semantics
%a: I32 = 0xFFFFFFFF
%signed:   Bool = %a.slt(0)    ; true  — signed:   -1 < 0
%unsigned: Bool = %a.ult(0)    ; false — unsigned: 4294967295 < 0
```

**The C unsigned problem.** In C, `unsigned` carries two conflicting meanings:

1. *Bit interpretation*: treat the bits as a non-negative value.
2. *Modular arithmetic*: wrapping on overflow is defined behavior.

These are different things folded into one type. `size_t` is unsigned not because array sizes are modular, but
because C needed a "can't be negative" signal. That conflation causes countless bugs: comparing an `int` with a
`size_t` silently converts the signed value to unsigned, turning `-1` into `SIZE_MAX`.

**Tessera's answer.** There is no type-level signedness. Every integer is just bits, and signedness is declared where
the operation happens:

| Operation        | Meaning                           |
|------------------|-----------------------------------|
| `%a.slt(%b)`     | signed less-than                  |
| `%a.ult(%b)`     | unsigned less-than (same bits)    |
| `%a.sdiv(%b)`    | signed division                   |
| `%a.udiv(%b)`    | unsigned division (same bits)     |
| `%b.to_u64()`    | zero-extending widening           |

This makes the intent visible at every use site, with no implicit conversion between types. A value that happens
to be non-negative is still an `I64`; you use `ult` / `udiv` when you need unsigned semantics.

**CSize and friends.** C ABI aliases like `CSize` exist for FFI boundaries, where they represent the C type at the
ABI level. The stdlib converts them to `I64` right at the boundary (`csize_to_i64` / `i64_to_csize`). From then on,
all operations use explicit signedness.

---

## Why are there no `for` or `while` loops?

To preserve SSA discipline and keep control flow explicit. Block-parameter loops express phi nodes directly, and
the loop state is always visible.

```tessera
; equivalent to for (i = 0; i < n; i++)
jump loop(0)

block loop(%i: I64):
    %done: Bool = %i.sge(%n)
    branch %done ? exit() : body(%i)
```

`for` / `while` hide control flow and weaken Tessera's identity as an IR-style language. Loop sugar (`while` / `again`)
was tried and dropped: readability comes from decomposing code into well-named blocks, not from syntax. See
[Style Guide](Style-Guide).

---

## Why is there no `defer`?

`defer` hides cleanup, which violates cost visibility. In Tessera you call `free` explicitly.

```tessera
%heap: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>([%heap])
#data: Ptr<I32> = alloc<I32>(#alloc, 100)

; ... use

free<I32>(#alloc, #data)   ; explicit release
```

Because release is explicit, the code flow always shows when deallocation happens.

---

## Why block parameters instead of phi nodes?

LLVM IR's phi syntax is awkward:

```llvm
; LLVM IR phi syntax
%x = phi i32 [ 0, %entry ], [ %x_next, %loop_body ]
```

Block parameters read like function arguments:

```tessera
block loop(%i: I64, %sum: I64):
    ; %i and %sum are this block's inputs
```

The semantics are identical, and block parameters are lowered to phi nodes during code generation. They also make
the [visibility rule](Control-Flow#visibility) simple: a block sees only what it's given.

---

## Why no operators or operator overloading?

Operators hide what operation happens, and on what types. `%a.add(%b)` is unambiguously wrapping integer addition,
and `%a.sdiv(%b)` says it's signed. A hypothetical `%a / %b` would make the reader look up the type in scope to
know whether it's `sdiv`, `udiv`, or `fdiv`. Named methods make signedness, semantics, and cost visible at every use
site.

---

## Why no inheritance or virtual dispatch?

The cost would be hidden. When you need dynamic dispatch, use a manual vtable (a record of `Callable`s):

```tessera
record Handler
    handle_fn: Callable<@callconv("c"), (Ptr, I32), Void>
    state: Ptr
```

This makes it visible in the code that "this call goes through a function pointer". The stdlib `Allocator` works
this way.

---

## Why quoted identifiers instead of C++ mangling?

C++ mangling is a historical artifact of 1980s linker constraints. Modern linkers (ELF, Mach-O, COFF) accept
arbitrary byte-sequence symbols. Using LLVM IR's `@"..."` quoted identifiers means:

- No demangling tool is needed.
- Profiler and debugger output is readable immediately.
- The compiler implementation stays simple.

```
C++:  _ZN4ListIiE4pushEi    (unreadable without c++filt)
Tessera: _D.List<I32>.push     (immediately recognizable)
```

---

## How do concepts differ from Rust traits?

|                  | Rust trait                     | Tessera concept                               |
|------------------|--------------------------------|--------------------------------------------|
| Conformance      | `impl Trait for Type`          | `conform Concept<Type>` on the record      |
| Implementations  | inside the `impl` block        | ordinary type-associated routines          |
| Dynamic dispatch | possible via `dyn Trait`       | none (static only)                         |
| vtable           | generated for `dyn`            | never                                      |
| Runtime overhead | present for `dyn`              | none                                       |

Both are nominal: a type conforms only when it says so. Tessera concepts are purely compile-time. See
[Algorithms and Concepts](Algorithms-and-Concepts).

---

## Why no exceptions?

Exceptions hide control flow. In Tessera, the split is:

- **Bugs** (contract violations such as out-of-bounds access or unwrapping `None`) call `trap()`.
- **Expected failures** (bad input, I/O errors, allocation failure) are returned as `Result<T, E>`.

```tessera
choice ParseError: I32
    NotADigit: 1

routine parse_digit(%c: I8) -> Result<I64, ParseError>
    block entry():
        %is_digit: Bool = %c.sge(b'0').bitand(%c.sle(b'9'))
        branch %is_digit ? ok() : fail()

    block fail():
        %r: Result<I64, ParseError> = Result<I64, ParseError>.err(ParseError.NotADigit)
        return(%r)

    block ok():
        %v: I64 = %c.sub(b'0').to_i64()
        %r: Result<I64, ParseError> = Result<I64, ParseError>.ok(%v)
        return(%r)
```

Propagation is explicit: check `%r.tag` and `branch`. There's no `?` operator, because it would hide an early
return. For "maybe a value" with no error detail, use `Option<T>` (`String.find`, iterators). See
[Standard Library → Result](Standard-Library#result-typesresulttess).

---

## Are `Dict` and `Set` unordered?

No. Every Tessera collection iterates in a defined order, and for `Dict` / `Set` it's insertion order (as in
Python's `dict`), guaranteed by the spec rather than left to the implementation. Rust's `Dict` and C++'s
`unordered_map` leave order unspecified; Tessera doesn't, because a program whose output depends on hash layout is hard
to test and to reproduce.

The design makes the guarantee cheap. Entries live in an array in insertion order, and the hash table stores only
indices into it, so iteration is a scan of that array. `remove` leaves a tombstone instead of moving the last entry
into the hole, and rehashing keeps the survivors in order. Updating a present key keeps its position; removing and
re-adding a key moves it to the end. When sorted order is wanted, use `SortedDict` / `SortedSet`. See
[Collections → Dict](Collections#dictk-v).

---

## Why write the stdlib before the compiler exists?

To validate the language design. Writing real algorithms and data structures directly in Tessera lets us:

- Check syntax ergonomics
- Find missing features (inline terminators and method chaining came from this)
- Establish block-parameter loop patterns
- Validate the concept system

The [open questions](Roadmap#open-questions) list is also a product of this process.

---

## What are the biggest constraints in v0.1?

- **Loop verbosity**: block-parameter loops take 3–5 more lines than `for` / `while`.
- **Explicit threading**: values reach other blocks only as block arguments, so parameter lists can grow.
- **Single-threaded**: multithreading comes in v0.5+.
- **Manual error handling**: errors are return values; there are no exceptions.

These constraints are intentional trade-offs, chosen to keep v0.1's scope realistic while preserving IR discipline.
