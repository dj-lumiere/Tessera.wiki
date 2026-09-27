# Literals

---

## Integer

```tessera
42           ; decimal
-5           ; negative
0xFF         ; hexadecimal
0b1010       ; binary
0o17         ; octal
```

- Integer literals are untyped. They take their type from context: the annotated binding, the parameter they're
  passed to, or the other operand of an operation.
- A literal may be anything from `-2^(bits-1)` to `2^bits - 1` for its type: a magnitude above the signed range is
  that type's bit pattern, so `0xFFFFFFFFFFFFFFFF` is -1 as an `I64` and xxHash's `0x9E3779B185EBCA87` is
  `-7046029288634856825`. Outside that range is a compile error (a 128-bit all-ones pattern doesn't fit an `I64`).
  The lexer accepts magnitudes up to 256 bits, for `I256`.

> **Planned change:** under [Roadmap #37](Roadmap#open-questions), `b'A'` becomes a `Byte` and `'A'` a `Char`, and
> a number literal must lie in its type's value range (no bit-pattern reading above the signed range). `Byte` /
> `BitsN` literals are hex only, with exactly one digit per four bits (`0xFF`, `0x7FF8000000000000`).

---

## Float

```tessera
3.14
1.5e10
0.5
```

---

## Boolean

```tessera
true
false
```

---

## I8 Byte Literal (`b'...'`)

```tessera
b'A'         ; ASCII byte
b'\n'        ; newline
b'\t'        ; tab
b'\0'        ; null
b'\\'        ; backslash
b'\''        ; single quote
b'\xFF'      ; hex escape
```

- The `b` prefix gives an `I8` (one byte).
- Multi-byte characters such as `b'한'` are rejected because they don't fit in one byte.

---

## I32 Character Literal (`'...'`)

```tessera
'A'          ; Unicode scalar value (U+0041)
'한'          ; U+D55C → 55196 as I32
'\n'         ; newline
'\u{1F600}'  ; emoji codepoint
```

- Without the prefix, a character literal is an `I32` Unicode scalar value.

---

## String

```tessera
"hello"
"한글"        ; UTF-8 byte sequence
"line1\nline2"
```

- A string literal is a static, null-terminated UTF-8 byte sequence.
- Where a `String` is expected, it becomes a `String` constant (`data: Ptr<I8>`, `length: I64`). There's no heap
  allocation, and the `String` is a non-owning view.
- Where a `Ptr<I8>` is expected (typically a C FFI parameter), it becomes a pointer to the first byte:

  ```tessera
  @[external("c"), symbol("printf"), variadic]
  routine c_printf(#fmt: Ptr<I8>) -> I32

  c_printf("hello\n")
  ```

> The `Ptr<I8>` form is what the playground examples rely on. See [Roadmap](Roadmap#open-questions).

---

## Array

```tessera
[1, 2, 3, 4, 5]
[[1, 2, 3], [4, 5, 6]]
```

Array literals appear only as the initializer of `alloca` or of a const array:

```tessera
#arr: Ptr<Array<I32, 5>> = alloca<Array<I32, 5>>([1, 2, 3, 4, 5])
const PRIMES: Array<I64, 5> = [2, 3, 5, 7, 11]
```

- A mismatch between the element count and the Array size is a compile error.
- A scalar or record `alloca` uses a one-element list for its initial value: `alloca<Allocator>([%alloc])`. See
  [Memory Model](Memory-Model#stack-allocation-alloca).

---

## Record

```tessera
Vector3D { x: 1.0, y: 2.0, z: 3.0 }
Pair<I32, Bool> { first: 42, second: true }
Self { data: null, length: 0 }          ; inside a type-associated routine
```

Record literals may span lines inside the braces. See [Lexical Structure](Lexical-Structure#line-continuation).

---

## Choice

Choice variants with explicit values use `:`, matching record literal syntax.

```tessera
choice TokenKind: I32
    EOF:    0
    NUMBER: 1
    PLUS:   2
    MINUS:  3

choice Color: I8
    Red
    Green
    Blue
```

A variant without `:` takes the previous value + 1, starting from 0.

---

## Null

```tessera
#p: Ptr<I32> = null     ; typed null — Ptr<T> taken from context
```

---

## Inline Literal Arguments

Integer and boolean literals may appear directly as operation arguments, or as the receiver, when the type can be
inferred from the other operand. At least one operand must be a typed SSA value.

```tessera
; ok — %cmp: I32 resolves 0 to I32
%equal: Bool = %cmp.eq(0)

; ok — %len: I64 resolves 1 to I64
%next: I64 = %len.add(1)

; ok — literal as receiver, type inferred from the argument
%width: I64 = 1.shl(%height)
%neg:   I32 = 0.sub(%x)

; rejected — both operands are untyped literals
%bad: Bool = 0.eq(1)
```

This avoids naming single-use literal intermediates:

```tessera
; before
%zero: I64 = 0
%empty: Bool = %len.eq(%zero)

; after
%empty: Bool = %len.eq(0)
```

---

## Constants

Named compile-time constants (`const`) are covered in
[Type System → const](Type-System#const-compile-time-constants).
