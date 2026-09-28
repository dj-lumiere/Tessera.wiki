# Quick Start

A concise tour of Tessera's core syntax. Each section links to the full reference.

---

## Hello, World

```tessera
routine main() -> S32
    block entry():
        print("Hello, world!\n")
        return(0)
```

```
$ dotnet run --project Tessera -- run hello.tess
Hello, world!
```

- `main` returns the process exit code.
- `print` writes to stdout; braces in its string take values: `print("x = {%x}\n")`. The whole stdlib is
  available without imports.

---

## Token Set Summary

**Keywords (19):**
`routine`, `block`, `record`, `choice`, `preset`, `concept`, `conform`, `require`, `typename`,
`jump`, `branch`, `when`, `return`, `unreachable`, `claim`,
`true`, `false`, `null`

**Sigils:** `%` SSA value · `#` pointer · `@` attribute

`trap` is not a keyword; it's a `@noreturn` routine in the prelude. Comments start with `//`, doc comments with `///`. See
[Lexical Structure](Lexical-Structure).

---

## Basic Structure

```tessera
routine add(%a: S32, %b: S32) -> S32
    block entry():
        %result : S32 = %a.add(%b)
        return(%result)
```

- `routine` defines a routine.
- The first block is always `entry`.
- `%` marks SSA values and `#` marks pointers.

---

## Types

```tessera
%a : S32  = 42          // signed 32-bit integer (S8 to S256; U8 to U256 are unsigned)
%b : F64  = 3.14        // 64-bit float
%c : Bool = true
%d : Byte = b'A'        // byte literal
%e : Char = 'A'         // Unicode scalar value

#p : Ptr<S32> = claim    // typed pointer
```

See [Type System](Type-System).

---

## Memory Operations

`=` only binds. Memory is read with `#p.load()` and written with `#p.store(%v)`.

```tessera
#x : Ptr<S32> = claim          // stack allocation
#x.store(42)                             // store
%v : S32 = #x.load()                       // load

#y : Ptr<S32> = claim     // allocation with an initial value
#y.store(7)

#buf : Ptr<S64> = alloc<S64>(#alloc, 8)   // heap allocation via an allocator
#buf[2].store(99)                        // indexed store
%elem : S64 = #buf[2].load()               // indexed load
#buf.free(#alloc)
```

See [Memory Model](Memory-Model).

---

## Control Flow

### Loop (block parameters)

```tessera
routine count_to(%n: U64) -> Void
    block entry():
        jump loop(0)

    block loop(%i: U64):
        %done : Bool = %i.ge(%n)
        branch %done ? return() : body(%i)

    block body(%i: U64):
        // ... use %i here
        jump loop(%i.add(1))
```

A block sees the routine's parameters, its own parameters, and its own values. Everything else is passed as a block
argument.

### Conditional Branch

```tessera
branch %cond ? then_block() : else_block()

// inline terminators
branch %is_valid ? process() : trap()
branch %is_done ? return(0) : continue(%i)
```

### Select (multiple conditions)

```tessera
when:
    %x.eq(0) -> handle_zero()
    %x.lt(0) -> handle_neg()
    _        -> handle_pos()
```

### Switch (value-based)

```tessera
when %op:
    0 -> op_add()
    1 -> op_sub()
    _ -> unknown()
```

### Value Select (ternary)

```tessera
%is_neg : Bool = %x.lt(0)
%neg_x  : S32  = 0.sub(%x)
%abs    : S32  = %is_neg ? %neg_x : %x
```

See [Control Flow](Control-Flow).

---

## Operations

There are no operators; everything is a method:

```tessera
%sum  : S64 = %a.add(%b)
%q    : S64 = %a.div(%b)        // signed, because %a and %b are S64; panics on overflow
%h    : U64 = %u.mul_wrap(%k)   // modular arithmetic is asked for by name
%fl   : F64 = %x.div(%y)
%wide : S64 = %small.to_s64()

// pure operations may be chained or inlined
%is_right : Bool = %node.bitand(1).ne(0)
jump loop(%i.add(1))
```

See [Operations](Operations) and [Style Guide](Style-Guide#chaining-and-inlining).

---

## Routine Calls

```tessera
%result : S32       = compute(%a, %b)            // free routine
%r      : S64       = identity<S64>(%x)               // generic routine
%len    : U64       = #list.length()                // method on a pointer receiver (#self)
%same   : Bool      = %s.eq(%t)                   // method on a value receiver (%self)
%list   : List<S32> = .construct(#alloc)  // typewise (no receiver)
```

---

## Records

```tessera
record Point
    x : F32
    y : F32

%p  : Point = Point { x: 1.0, y: 2.0 }   // construction
%px : F32   = %p.x                        // field of a value
%py : F32   = #ptr.y.load()                     // field through a pointer (load)
#ptr.x.store(3.0)                           // field through a pointer (store)
```

---

## Choices

```tessera
choice TokenKind: U32
    EOF    : 0
    NUMBER : 1
    PLUS   : 2

%kind : TokenKind = TokenKind.NUMBER

when %kind:
    TokenKind.NUMBER -> read_num()
    TokenKind.PLUS   -> read_plus()
    _                -> unknown()
```

---

## Collections

Collections store their allocator; you pass it once, to `new`.

```tessera
%heap  : Allocator      = make_heap_allocator()
#alloc : Ptr<Allocator> = claim
#alloc.store(%heap)

%list_val : List<S64>      = .construct(#alloc)
#list     : Ptr<List<S64>> = claim
#list.store(%list_val)
#list.push(10)
#list.push(20)
%first : S64 = #list.get(0)
#list.destruct()
```

See [Collections](Collections).

---

## C FFI

```tessera
@[external("c"), symbol("printf"), variadic]
routine c_printf(#fmt: Ptr<Byte>) -> S32

c_printf("value: %lld\n", %val)      // extra arguments get C's default promotions
```

---

## Generics and Concepts

Generic parameters and constraints are declared with `require`. Conformance is declared with `conform`.

```tessera
record Pair<A, B>
require A: typename, B: typename
    first  : A
    second : B

routine Pair<A, B>.construct(%a: A, %b: B) -> Self
require A: typename, B: typename
    block entry():
        %p : Self = Self { first: %a, second: %b }
        return(%p)

routine max_of<T>(%a: T, %b: T) -> T
require T: typename, Compare<T>
    block entry():
        %c      : S32  = %a.compare(%b)
        %a_wins : Bool = %c.ge(0)
        %r      : T    = %a_wins ? %a : %b
        return(%r)
```

See [Routines and Generics](Routines-and-Generics) and [Algorithms and Concepts](Algorithms-and-Concepts).

---

## Next Steps

- [Type System](Type-System): all types in detail
- [Memory Model](Memory-Model): claim, load, and store in depth
- [Control Flow](Control-Flow): all terminators and the visibility rule
- [Operations](Operations): the full method list
- [Style Guide](Style-Guide): how idiomatic Tessera reads
