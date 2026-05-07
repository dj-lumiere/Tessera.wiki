# Quick Start

A concise overview of Disl's core syntax.

---

## Token Set Summary

### Keywords (17)

**Block-level (14):**
`routine`, `block`, `struct`, `enum`, `const`,
`jump`, `branch`, `select`, `switch`, `return`,
`unreachable`, `alloca`, `require`, `typename`

**Literals (3):**
`true`, `false`, `null`

> `trap` is not a keyword — it is a `@noreturn` routine in the prelude.

### Sigils (3)

| Sigil | Meaning   |
|-------|-----------|
| `%`   | SSA value |
| `#`   | pointer   |
| `@`   | attribute |

---

## Basic Structure

```disl
routine add(%a: I32, %b: I32) -> I32
    block entry():
        %result: I32 = %a.add(%b)
        return(%result)
```

- `routine` — routine definition
- `block entry():` — entry block (first block is always `entry`)
- `%` — sigil for SSA values
- `#` — sigil for pointers

---

## Types

```disl
%a: I32 = 42          ; 32-bit integer
%b: F64 = 3.14        ; 64-bit float
%c: Bool = true       ; boolean
%d: I8 = b'A'         ; I8 byte literal
%e: I32 = 'A'         ; I32 Unicode scalar value

#p: Ptr<I32> = alloca<I32>    ; typed pointer
```

---

## Memory Operations

```disl
; stack allocation
#x: Ptr<I32> = alloca<I32>

; store
#x = 42

; load
%v: I32 := #x

; array allocation
#arr: Ptr<Array<I32, 5>> = alloca<Array<I32, 5>>([1, 2, 3, 4, 5])

; index access
%elem: I32 := #arr[2]
#arr[0] = 99
```

---

## Control Flow

### Loop (using block parameters)

```disl
routine count_to(%n: I64) -> Void
    block entry():
        jump loop(0)

    block loop(%i: I64):
        %done: Bool = %i.sge(%n)
        branch %done ? finish() : body(%i)

    block body(%i: I64):
        ; ... use %i here
        %next: I64 = %i.add(1)
        jump loop(%next)

    block finish():
        return()
```

### Conditional Branch

```disl
branch %cond ? then_block() : else_block()

; inline terminator
branch %is_valid ? process() : trap()
branch %is_done ? return(0) : continue(%i)
```

### Select (multiple conditions)

```disl
select:
    %x.eq(0) -> handle_zero()
    %x.slt(0) -> handle_neg()
    _ -> handle_pos()
```

### Branch Table (value-based)

```disl
switch %op:
    0 -> op_add()
    1 -> op_sub()
    2 -> op_mul()
    _ -> unknown()
```

### Value Select (ternary)

```disl
%is_neg: Bool = %x.slt(0)
%abs: I32 = %is_neg ? neg(%x) : %x
```

### Method Chaining

Pure `%` value operations may be chained when the intermediate has no meaningful name:

```disl
; chained — type is I64 throughout
%is_right: Bool = %node.bitand(1).ne(0)
%right_child: I64 = %node.shl(1).bitor(1)

; explicit — use when the intermediate name adds meaning
%sum: I64 = %a.add(%b)
%result: I64 = %sum.mul(%c)
```

Loads (`:=`) and stores may not appear in a chain — each memory access must be a named statement.

A single operation may also be inlined as an argument when the intermediate is a mechanical rename:

```disl
; before
%i_m1: I64 = %i.sub(1)
jump shift_children(%i_m1, #left, #right, %mid)

; inlined argument
jump shift_children(%i.sub(1), #left, #right, %mid)
```

---

## Routine Calls

```disl
; free routine
%result: I32 = compute(%a, %b)

; generic routine
%r: I64 = identity<I64>(%x)

; method call
%len: I64 = #list.length()
#list.push(%val, #alloc)

; type-associated (explicit)
%list: List<I32> = List<I32>.new(#alloc)
```

---

## Structs

```disl
struct Point
    x: F32
    y: F32

; construction
%p: Point = Point { x: 1.0, y: 2.0 }

; field access
%px: F32 = %p.x

; pointer field access
%px2: F32 := #ptr.x
```

---

## Enums

```disl
enum TokenKind: I32
    EOF:    0
    NUMBER: 1
    PLUS:   2

; usage
%kind: TokenKind = TokenKind.NUMBER

switch %kind:
    TokenKind.NUMBER -> read_num()
    TokenKind.PLUS -> read_plus()
    _ -> unknown()
```

---

## C FFI

```disl
@[external("c"), callconv("c"), symbol("printf")]
routine c_printf(#fmt: Ptr<I8>, %x: I64) -> I32

; call
c_printf("value: %d\n", %val)
```

---

## Generics

Generic parameters are declared with `require`.

```disl
struct Pair<A, B>
    require A: typename    ; A is a type parameter
    require B: typename    ; B is a type parameter
    first: A
    second: B

routine swap<T>(#a: Ptr<T>, #b: Ptr<T>) -> Void
require T: typename
    block entry():
        %va: T := #a
        %vb: T := #b
        #a = %vb
        #b = %va
        return()

; type-associated routine — inherits parameters from Pair<A, B>, no require needed
routine Pair<A, B>.new(%a: A, %b: B) -> Pair<A, B>
    block entry():
        %p: Pair<A, B> = Pair<A, B> { first: %a, second: %b }
        return(%p)
```

---

## Next Steps

- [Type System](Type-System) — all types in detail
- [Memory Model](Memory-Model) — alloca, load, store in depth
- [Control Flow](Control-Flow) — all terminators in detail
- [Operations](Operations) — prelude routine list
