# Quick Start

A concise tour of Tessera's core syntax. Each section links to the full reference.

---

## Hello, World

```tessera
routine main() -> I32
    block entry():
        println_slice("Hello, world!")
        return(0)
```

```
$ dotnet run --project Tessera -- run hello.tess
Hello, world!
```

- `main` returns the process exit code.
- `println_slice` comes from `stdlib/io.tess`. The whole stdlib is available without imports.
- The string literal becomes a `String` because that's the parameter type. See [Literals](Literals#string).

---

## Token Set Summary

**Keywords (19):**
`routine`, `block`, `struct`, `enum`, `const`, `concept`, `conform`, `require`, `typename`,
`jump`, `branch`, `select`, `switch`, `return`, `unreachable`, `alloca`,
`true`, `false`, `null`

**Sigils:** `%` SSA value · `#` pointer · `@` attribute

`trap` is not a keyword; it's a `@noreturn` routine in the prelude. Comments start with `;`. See
[Lexical Structure](Lexical-Structure).

---

## Basic Structure

```tessera
routine add(%a: I32, %b: I32) -> I32
    block entry():
        %result: I32 = %a.add(%b)
        return(%result)
```

- `routine` defines a routine.
- The first block is always `entry`.
- `%` marks SSA values and `#` marks pointers.

---

## Types

```tessera
%a: I32  = 42          ; 32-bit integer (I8 to I128 — no unsigned types)
%b: F64  = 3.14        ; 64-bit float
%c: Bool = true
%d: I8   = b'A'        ; byte literal
%e: I32  = 'A'         ; Unicode scalar value

#p: Ptr<I32> = alloca<I32>    ; typed pointer
```

See [Type System](Type-System).

---

## Memory Operations

`:=` always loads. `=` binds when annotated and stores when not.

```tessera
#x: Ptr<I32> = alloca<I32>          ; stack allocation
#x = 42                             ; store
%v: I32 := #x                       ; load

#y: Ptr<I32> = alloca<I32>([7])     ; allocation with an initial value

#buf: Ptr<I64> = alloc<I64>(#alloc, 8)   ; heap allocation via an allocator
#buf[2] = 99                        ; indexed store
%elem: I64 := #buf[2]               ; indexed load
free<I64>(#alloc, #buf)
```

See [Memory Model](Memory-Model).

---

## Control Flow

### Loop (block parameters)

```tessera
routine count_to(%n: I64) -> Void
    block entry():
        jump loop(0)

    block loop(%i: I64):
        %done: Bool = %i.sge(%n)
        branch %done ? return() : body(%i)

    block body(%i: I64):
        ; ... use %i here
        jump loop(%i.add(1))
```

A block sees the routine's parameters, its own parameters, and its own values. Everything else is passed as a block
argument.

### Conditional Branch

```tessera
branch %cond ? then_block() : else_block()

; inline terminators
branch %is_valid ? process() : trap()
branch %is_done ? return(0) : continue(%i)
```

### Select (multiple conditions)

```tessera
select:
    %x.eq(0) -> handle_zero()
    %x.slt(0) -> handle_neg()
    _ -> handle_pos()
```

### Switch (value-based)

```tessera
switch %op:
    0 -> op_add()
    1 -> op_sub()
    _ -> unknown()
```

### Value Select (ternary)

```tessera
%is_neg: Bool = %x.slt(0)
%neg_x:  I32  = 0.sub(%x)
%abs:    I32  = %is_neg ? %neg_x : %x
```

See [Control Flow](Control-Flow).

---

## Operations

There are no operators; everything is a method:

```tessera
%sum:  I64  = %a.add(%b)
%q:    I64  = %a.sdiv(%b)        ; signedness is explicit
%lt:   Bool = %a.ult(%b)         ; unsigned view of the same bits
%fl:   F64  = %x.fdiv(%y)
%wide: I64  = %small.to_i64()

; pure operations may be chained or inlined
%is_right: Bool = %node.bitand(1).ne(0)
jump loop(%i.add(1))
```

See [Operations](Operations) and [Style Guide](Style-Guide#chaining-and-inlining).

---

## Routine Calls

```tessera
%result: I32 = compute(%a, %b)            ; free routine
%r: I64 = identity<I64>(%x)               ; generic routine
%len: I64 = #list.length()                ; method on a pointer receiver (#self)
%same: Bool = %s.eq(%t)                   ; method on a value receiver (%self)
%list: List<I32> = List<I32>.new(#alloc)  ; typewise (no receiver)
```

---

## Structs

```tessera
struct Point
    x: F32
    y: F32

%p: Point = Point { x: 1.0, y: 2.0 }   ; construction
%px: F32 = %p.x                        ; field of a value
%py: F32 := #ptr.y                     ; field through a pointer (load)
#ptr.x = 3.0                           ; field through a pointer (store)
```

---

## Enums

```tessera
enum TokenKind: I32
    EOF:    0
    NUMBER: 1
    PLUS:   2

%kind: TokenKind = TokenKind.NUMBER

switch %kind:
    TokenKind.NUMBER -> read_num()
    TokenKind.PLUS -> read_plus()
    _ -> unknown()
```

---

## Collections

Collections store their allocator; you pass it once, to `new`.

```tessera
%heap: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>([%heap])

%list_val: List<I64> = List<I64>.new(#alloc)
#list: Ptr<List<I64>> = alloca<List<I64>>([%list_val])
#list.push(10)
#list.push(20)
%first: I64 = #list.get(0)
#list.free()
```

See [Collections](Collections).

---

## C FFI

```tessera
@[external("c"), callconv("c"), symbol("printf"), variadic]
routine c_printf(#fmt: Ptr<I8>) -> I32

c_printf("value: %lld\n", %val)      ; extra arguments get C's default promotions
```

---

## Generics and Concepts

Generic parameters and constraints are declared with `require`. Conformance is declared with `conform`.

```tessera
struct Pair<A, B>
require A: typename, B: typename
    first: A
    second: B

routine Pair<A, B>.new(%a: A, %b: B) -> Self
require A: typename, B: typename
    block entry():
        %p: Self = Self { first: %a, second: %b }
        return(%p)

routine max_of<T>(%a: T, %b: T) -> T
require T: typename, Compare<T>
    block entry():
        %c: I32 = %a.compare(%b)
        %a_wins: Bool = %c.sge(0)
        %r: T = %a_wins ? %a : %b
        return(%r)
```

See [Routines and Generics](Routines-and-Generics) and [Algorithms and Concepts](Algorithms-and-Concepts).

---

## Next Steps

- [Type System](Type-System) — all types in detail
- [Memory Model](Memory-Model) — alloca, load, store in depth
- [Control Flow](Control-Flow) — all terminators and the visibility rule
- [Operations](Operations) — the full method list
- [Style Guide](Style-Guide) — how idiomatic Tessera reads
