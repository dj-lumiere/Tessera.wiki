# Literals

---

## Integer

```tessera
42           // decimal
-5           // negative
0xFF         // hexadecimal
0b1010       // binary
0o17         // octal
```

- Integer literals are untyped. They take their type from context: the annotated binding, the parameter they're
  passed to, or the other operand of an operation.
- A literal must lie in its type's value range, whatever base it's written in: `0xFFFFFFFFFFFFFFFF` is a fine `U64`
  but out of range for an `S64`, and `-1` is out of range for any `U` type. Write `S64.MIN` or `U64.MAX` for the
  extremes, or a bit pattern for raw bits (below). The lexer accepts magnitudes up to 256 bits, for `S256` / `U256`.
- A `Byte` or `BitsN` literal is a bit pattern: hex only, with exactly one digit per four bits (`0x0A`,
  `0x7FF8000000000000` as a `Bits64`).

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

## Byte Literal (`b'...'`)

```tessera
b'A'         // ASCII byte
b'\n'        // newline
b'\t'        // tab
b'\0'        // null
b'\\'        // backslash
b'\''        // single quote
b'\xFF'      // hex escape
```

- The `b` prefix gives a `Byte`. For its number, use `%b.to_u8()`.
- Multi-byte characters such as `b'한'` are rejected because they don't fit in one byte.

---

## Character Literal (`'...'`)

```tessera
'A'          // Unicode scalar value (U+0041)
'한'          // U+D55C
'\n'         // newline
'\u{1F600}'  // emoji codepoint
```

- Without the prefix, a character literal is a `Char`, a Unicode scalar value. `%c.to_u32()` gives its number.

---

## String

```tessera
"hello"
"한글"        // UTF-8 byte sequence
"line1\nline2"
```

- A string literal is a static, null-terminated UTF-8 byte sequence.
- Where a `String` is expected, it becomes a `String` constant (`data: Ptr<Byte>`, `length: U64`). There's no heap
  allocation, and the `String` is a non-owning view.
- Where a `CStr` is expected, it becomes a pointer to its NUL-terminated bytes; where a `CWStr` is expected, a pointer
  to the text as NUL-terminated wide characters (UTF-16 on Windows, UTF-32 elsewhere), built at compile time. See
  [Type System](Type-System#c-strings).

  ```tessera
  @[external("c"), symbol("puts")]
  routine c_puts(%s: CStr) -> CInt

  c_puts("hello")
  ```

- Where a `Ptr<Byte>` is expected, it becomes a pointer to its NUL-terminated bytes too. Prefer `CStr` in new C
  declarations: its type says the terminator is there.

---

## Array

```tessera
[1, 2, 3, 4, 5]
[[1, 2, 3], [4, 5, 6]]
```

An array literal becomes a value through `Array<T, N>.from`, which is built into the compiler, or initializes a
preset array directly:

```tessera
%nums : Array<S32, 5>      = .from([1, 2, %x, 4, 5])
#arr  : Ptr<Array<S32, 5>> = claim
#arr.store(%nums)
preset PRIMES: Array<U64, 5> = [2, 3, 5, 7, 11]
```

- A mismatch between the element count and the Array size is a compile error.
- A bare literal (`%a: Array<S32, 2> = [1, 2]`) is an error: write `Array<S32, 2>.from([1, 2])`.
- A stack slot is filled with a store: `#arr: Ptr<Array<S32, 5>> = claim`, then `#arr.store(%nums)`. See
  [Memory Model](Memory-Model#stack-slots-claim).

---

## Record

```tessera
Vector3D { x: 1.0, y: 2.0, z: 3.0 }
Pair<S32, Bool> { first: 42, second: true }
Self { data: null, length: 0 }          // inside a type-associated routine
```

Record literals may span lines inside the braces. See [Lexical Structure](Lexical-Structure#line-continuation).

---

## Choice

Choice variants with explicit values use `:`, matching record literal syntax.

```tessera
choice TokenKind: U8
    EOF    : 0
    NUMBER : 1
    PLUS   : 2
    MINUS  : 3

choice Color: U8
    Red
    Green
    Blue
```

A variant without `:` takes the previous value + 1, starting from 0.

---

## Null

```tessera
#p : Ptr<S32> = null     // typed null — Ptr<T> taken from context
```

---

## Inline Literal Arguments

Integer and boolean literals may appear directly as operation arguments, or as the receiver, when the type can be
inferred from the other operand. At least one operand must be a typed SSA value.

```tessera
// ok — %cmp: S32 resolves 0 to S32
%equal : Bool = %cmp.eq(0)

// ok — %len: U64 resolves 1 to U64
%next : U64 = %len.add(1)

// ok — literal as receiver, type inferred from the argument
%width : U64 = 1.shl(%height)
%rest  : S32 = 100.sub(%x)

// rejected — both operands are untyped literals
%bad : Bool = 0.eq(1)
```

This avoids naming single-use literal intermediates:

```tessera
// before
%zero  : U64  = 0
%empty : Bool = %len.eq(%zero)

// after
%empty : Bool = %len.eq(0)
```

---

## Constants

Named compile-time constants (`preset`) are covered in
[Type System → preset](Type-System#preset-compile-time-constants).
