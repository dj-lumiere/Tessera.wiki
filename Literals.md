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

## I8

```disl
'A'          ; ASCII character
'\n'         ; newline
'\t'         ; tab
'\0'         ; null
'\\'         ; backslash
'\''         ; single quote
'\xFF'       ; hex escape
'\u{D55C}'   ; Unicode codepoint (stored as UTF-8)
```

- ASCII byte literal (1 byte, distinct type)
- Multi-byte character literals like `'한'` are rejected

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
Vector3D { x = 1.0, y = 2.0, z = 3.0 }
Pair<I32, Bool> { first = 42, second = true }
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
