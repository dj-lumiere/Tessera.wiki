# Literals

---

## Integer

```disl
42           ; decimal
-5           ; negative
0xFF         ; hexadecimal
0b1010       ; binary
0o17         ; octal
```

- Polymorphic type — inferred from context

---

## Float

```disl
3.14
1.5e10
0.5
```

---

## Boolean

```disl
true
false
```

---

## I8 character literal (`b'...'`)

```disl
b'A'         ; ASCII byte
b'\n'        ; newline
b'\t'        ; tab
b'\0'        ; null
b'\\'        ; backslash
b'\''        ; single quote
b'\xFF'      ; hex escape
```

- `b` prefix → I8 (single byte)
- Multi-byte characters like `b'한'` are rejected — must fit in one byte

---

## I32 character literal (`'...'`)

```disl
'A'          ; Unicode scalar value (U+0041)
'한'          ; U+D55C → 55196 as I32
'\n'         ; newline
'\u{1F600}'  ; emoji codepoint
```

- No `b` prefix → I32 (Unicode scalar value)

---

## String

```disl
"hello"
"한글"        ; UTF-8 byte sequence
"line1\nline2"
```

- String literals desugar to a `String` constant (`data: Ptr<I8>`, `length: I64`) — no heap allocation
- The pointed-to data is static; the `String` is a non-owning view

---

## Array

```disl
[1, 2, 3, 4, 5]
[[1, 2, 3], [4, 5, 6]]
```

Used as the argument to `alloca<Array<...>>`:

```disl
#arr: Ptr<Array<I32, 5>> = alloca<Array<I32, 5>>([1, 2, 3, 4, 5])
```

- Element count mismatch with Array size → compile error

---

## Struct

```disl
Vector3D { x: 1.0, y: 2.0, z: 3.0 }
Pair<I32, Bool> { first: 42, second: true }
```

---

## Enum

Enum variants with explicit values use `:`, matching struct literal syntax.

```disl
enum TokenKind: I32
    EOF:    0
    NUMBER: 1
    PLUS:   2
    MINUS:  3

enum Color: I8
    Red
    Green
    Blue
```

Variants without `:` auto-increment from 0 (or from the previous value + 1).

---

## Inline Literal Arguments

Integer and boolean literals may appear directly as operation arguments when
the type can be inferred from the other operand. At least one operand must be
a typed SSA value.

```disl
; ok — %cmp: I32 resolves 0 to I32
%equal: Bool = %cmp.eq(0)

; ok — %len: I64 resolves 1 to I64
%next: I64 = %len.add(1)

; ok — literal as receiver, type inferred from argument
%width: I64 = 1.shl(%height)

; rejected — both operands are untyped literals
%bad: Bool = 0.eq(1)
```

This avoids naming single-use literal intermediates:

```disl
; before
%zero: I64 = 0
%empty: Bool = %len.eq(%zero)

; after
%empty: Bool = %len.eq(0)
```

---

## Null

```disl
null    ; typed null (Ptr<T> inferred from context)
```

```disl
#p: Ptr<I32> = null
```

---

## `const` (Compile-Time Constants)

```disl
const PI: F64 = 3.14159265358979
const MAX_SIZE: I64 = 1024
const NODE_CHILDREN: I64 = NODE_KEYS.add(1)
const ALIGN: I64 = max(alignof<I64>(), alignof<F64>())
```

**Valid positions:**

- `N` in `Array<T, N>`
- `@aligned(N)`
- Generic arguments
- Enum values
- Other consts
- Regular value positions (compile-time value substituted at use site)

**Allowed RHS:**

- Integer/boolean/float arithmetic
- Other consts
- `sizeof<T>()`, `alignof<T>()`, `max()`, `min()`

**Rejected RHS:**

- Regular routine calls
- Runtime-dependent expressions
