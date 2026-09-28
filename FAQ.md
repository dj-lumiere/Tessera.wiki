# FAQ

---

## Why are signed, unsigned, and raw bits separate types?

Earlier versions followed the LLVM IR model: integers were bit patterns (`I8` … `I256`), and signedness lived on the
operation (`slt` / `ult`, `sdiv` / `udiv`). That made every call site spell out its signedness, but it also meant the
type said nothing about what a value *is*: an index, a hash, and a signed offset were all `S64`, and choosing the wrong
`s` / `u` form was a silent bug.

Since every binding already states its type, the type is the natural place for that information. Tessera now has
three families:

| Family | Types | Meaning |
|--------|-------|---------|
| Signed | `S8` … `S256` | two's-complement numbers |
| Unsigned | `U8` … `U256` | non-negative numbers |
| Raw bits | `Byte`, `Bits16` … `Bits256` | bit patterns with no arithmetic |

The operation names are unified (`div`, `lt`, `shr`), and their meaning follows the operand type.

**The C unsigned problem.** In C, `unsigned` carries two conflicting meanings:

1. *Bit interpretation*: treat the bits as a non-negative value.
2. *Modular arithmetic*: wrapping on overflow is defined behavior.

These are different things folded into one type. `size_t` is unsigned not because array sizes are modular, but
because C needed a "can't be negative" signal. That conflation causes countless bugs: comparing an `int` with a
`size_t` silently converts the signed value to unsigned, turning `-1` into `SIZE_MAX`.

**Tessera's answer** separates the two meanings:

- A `U` type means "non-negative", not "modular". Overflow panics in both `S` and `U` types, so `%len.sub(1)` on an
  empty list stops the program instead of producing a huge index.
- Modular arithmetic is asked for by name: `add_wrap`, `mul_wrap`. Saturation is `_clamp`, and `_checked` returns an
  `Option`.
- There's no implicit conversion between `S` and `U`. Comparing an `S64` with a `U64` is a type error; convert one
  side explicitly (`%n.to_u64()` panics on a negative value, `to_u64_checked` returns `none`).
- Raw bits (`Byte`, `BitsN`, what `F64.bits()` returns) aren't numbers at all. `U64.from_bits` / `S64.from_bits`
  say how to read them.

**CSize and friends.** C ABI aliases like `CSize` exist for FFI boundaries, where they represent the C type at the
ABI level. The stdlib converts them to `U64` right at the boundary (`csize_to_u64` / `u64_to_csize`).

---

## Why are there no `for` or `while` loops?

To preserve SSA discipline and keep control flow explicit. Block-parameter loops express phi nodes directly, and
the loop state is always visible.

```tessera
// equivalent to for (i = 0; i < n; i++)
jump loop(0)

block loop(%i: U64):
    %done: Bool = %i.ge(%n)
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
#data: Ptr<S32> = alloc<S32>(#alloc, 100)

// ... use

free<S32>(#alloc, #data)   // explicit release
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
block loop(%i: U64, %sum: S64):
    // %i and %sum are this block's inputs
```

The semantics are identical, and block parameters are lowered to phi nodes during code generation. They also make
the [visibility rule](Control-Flow#visibility) simple: a block sees only what it's given.

---

## Why no operators or operator overloading?

Operators hide what operation happens, and on what types. `%a.add(%b)` is unambiguously integer addition that
panics on overflow, and `%a.add_wrap(%b)` asks for modular arithmetic by name. A hypothetical `%a + %b` would hide which of those
runs. Named methods make semantics and cost visible at every use site, and every binding states the type that decides
signedness.

---

## Why no inheritance or virtual dispatch?

The cost would be hidden. When you need dynamic dispatch, use a manual vtable (a record of `Callable`s):

```tessera
record Handler
    handle_fn: Callable<@callconv("c"), (Addr, S32), Void>
    state: Addr
```

This makes it visible in the code that "this call goes through a function pointer". The stdlib `Allocator` works
this way.

---

## Why no tuples or multiple return values?

A routine that produces several values returns a record:

```tessera
record Div2By1
    quotient:  U64
    remainder: U64

%r: Div2By1 = div_2by1(%u1, %u0, %d, %v)
%q: U64 = %r.quotient
```

Multiple return values (`-> (U64, U64)`, `return(%q, %r)`) would be a tuple too, only one that can't be stored, so
the question is whether Tessera needs tuples at all. It doesn't: a record costs nothing a tuple wouldn't (a
one-field record lowers to its field, a larger one to one LLVM struct), its field names say what each part is where a
tuple would say `.0`, and a tuple type would need its own rules for generics, `Equal` / `Hash`, mangling, and module
interfaces, all to save one declaration. Tuple syntax exists only in `Callable` parameter lists. Decided in
[Roadmap](Roadmap#open-questions) #36.

---

## Why quoted identifiers instead of C++ mangling?

C++ mangling is a historical artifact of 1980s linker constraints. Modern linkers (ELF, Mach-O, COFF) accept
arbitrary byte-sequence symbols. Using LLVM IR's `@"..."` quoted identifiers means:

- No demangling tool is needed.
- Profiler and debugger output is readable immediately.
- The compiler implementation stays simple.

```
C++:  _ZN4ListIiE4pushEi    (unreadable without c++filt)
Tessera: _D.List<S32>.push     (immediately recognizable)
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
choice ParseError: U32
    NotADigit: 1

routine parse_digit(%c: Byte) -> Result<U64, ParseError>
    block entry():
        %is_digit: Bool = %c.ge(b'0').bitand(%c.le(b'9'))
        branch %is_digit ? ok() : fail()

    block fail():
        %r: Result<U64, ParseError> = Result<U64, ParseError>.err(ParseError.NotADigit)
        return(%r)

    block ok():
        %v: U64 = %c.to_u8().sub(b'0'.to_u8()).to_u64()
        %r: Result<U64, ParseError> = Result<U64, ParseError>.ok(%v)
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
