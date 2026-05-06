# Type System

---

## Primitive Types

### Integers (signed only)

| Type  | Size    | Description    |
|-------|---------|----------------|
| `I8`  | 1 byte  | 8-bit integer  |
| `I16` | 2 bytes | 16-bit integer |
| `I32` | 4 bytes | 32-bit integer |
| `I64` | 8 bytes | 64-bit integer |

> **No type-level signedness:** unsigned types like `u8`, `u32` are not provided.
> Integers are just bit patterns — signedness is determined by the operation (LLVM IR model).
> `slt(%a, %b)` is a signed comparison; `ult(%a, %b)` applies unsigned semantics to the same bits.

### Floats

| Type  | Size    | Description  |
|-------|---------|--------------|
| `F32` | 4 bytes | 32-bit float |
| `F64` | 8 bytes | 64-bit float |

### Other

| Type   | Description                             |
|--------|-----------------------------------------|
| `Bool` | true/false (1 byte)                     |
| `I8`   | ASCII character (1 byte, distinct type) |
| `Void` | no return value                         |

---

## C ABI Aliases

Frontend-only aliases for declaring `extern` C signatures. Resolved to a fixed-width primitive **before IR emission**
based on the target (arch, OS) pair — the serialized IR contains only the resolved `IN`, never the alias name.

| Alias       | Resolves to    | Resolution rule                                |
|-------------|----------------|------------------------------------------------|
| `CChar`     | `I8`           | Always 8-bit. Signedness is platform-defined.  |
| `CShort`    | `I16`          | Universal on real targets.                     |
| `CInt`      | `I32`          | Universal on modern targets.                   |
| `CLong`     | `I32` or `I64` | Windows = `I32`, Unix = `I64` (LLP64 vs LP64). |
| `CLongLong` | `I64`          | C99 mandate: always 64-bit.                    |
| `CSize`     | `I32` or `I64` | 32-bit target = `I32`, 64-bit target = `I64`.  |
| `CWChar`    | `I16` or `I32` | Windows = `I16`, Unix = `I32`.                 |

> **Why no `IAddr` / `intptr_t`?**
> A "pointer-sized integer" has no deterministic width even on a single target — x86-64 uses 48-bit canonical addresses
> in 64-bit storage; AArch64 with TBI ignores bits 63:56; PAC consumes upper bits for signatures. Any type defined as "
> minimum size to hold a pointer" is ambiguous by construction, and every operation defined over it inherits that
> ambiguity. Cross the pointer/integer boundary explicitly with `ptrtoint` / `inttoptr` to a concrete `I32` or `I64`.

### Operation Restrictions

C aliases are **boundary markers**, not value types. They support exactly:

1. Use in `extern` declarations — parameter and return types.
2. Use as field types in FFI structs that mirror C layouts.
3. Explicit conversion to or from a fixed-width primitive via prelude conversion intrinsics (`bitcast`, `sext`, `zext`, `trunc`).

Rejected on C aliases:

- Arithmetic, comparison, and bitwise operations.
- Implicit conversion to or from any other type.
- Use as struct fields outside FFI structs.

Allowing arithmetic on `CLong` would make `CLong + CLong`'s result width target-dependent — the same source would
type-check differently on Windows and Unix. Forcing every use through an explicit conversion contains the
target-dependent width to a single visible operation; business logic stays in fixed-width types where the IR remains
honest.

```disl
extern c_strlen(#s: Ptr<CChar>) -> CSize

%raw: CSize = c_strlen(#my_str)
%len: I64 = bitcast<CSize, I64>(%raw)        ; explicit boundary conversion
; ... work in I64 from here ...
```

---

## Sigils

The type determines the sigil.

| Sigil | Applies to                       | Example                      |
|-------|----------------------------------|------------------------------|
| `%`   | non-pointer SSA value            | `%x: I32 = 42`               |
| `#`   | pointer (`Ptr<T>` / `Ptr<Void>`) | `#p: Ptr<I32> = alloca<I32>` |

`Ptr<T>` variables **must** use `#`. Using `%` with a pointer type is a compile error.

```disl
%v: I32 = 42                   ; value
#p: Ptr<I32> = alloca<I32>     ; pointer
%f: F64 = 3.14                 ; value
#arr: Ptr<Array<I32, 8>> = alloca<Array<I32, 8>>   ; pointer
```

---

## Pointers

```disl
Ptr<T>       ; typed pointer
Ptr<Void>    ; opaque pointer (type-erased; must bitcast before use)
null         ; typed null literal
```

```disl
#p: Ptr<I32> = alloca<I32>
#q: Ptr<F64> = alloca<F64>
#raw: Ptr<Void> = null
```

### `Ptr<T>` and T's API

**Method dispatch** through a pointer works — calling a method on `#p: Ptr<T>` dispatches to T's routine with the pointer as receiver:

```disl
#list: Ptr<List<I32>> = ...
%len: I64 = #list.length()   ; calls List<I32>.length(#list)
```

**Concept conformance does not carry over.** `Ptr<T>` does not automatically conform to `Equal<Ptr<T>>`, `Hash<Ptr<T>>`, or any other concept that T satisfies. Pointer equality is always **address equality** — two pointers are equal when they point to the same location, not when their referents are equal values.

```disl
; address equality — are these the same allocation?
%same: Bool = #a.ptr_eq(#b)

; value equality — do they point to equal content? (explicit load required)
%va: T := #a
%vb: T := #b
%eq: Bool = %va.eq(%vb)
```

This distinction matters for aliasing detection, using pointers as hash map keys by identity, and any case where you need to ask "same object?" vs "same value?". Silently delegating `Ptr<T>` equality to T would make those cases impossible to express.

---

## Array

```disl
Array<T, N>   ; fixed-size array, N is a compile-time constant
```

```disl
; declaration and initialization
#arr: Ptr<Array<I32, 5>> = alloca<Array<I32, 5>>([1, 2, 3, 4, 5])

; multi-dimensional
#matrix: Ptr<Array<Array<I32, 3>, 3>> = alloca<Array<Array<I32, 3>, 3>>

; size via const
const SIZE: I64 = 8
#buf: Ptr<Array<I8, SIZE>> = alloca<Array<I8, SIZE>>
```

---

## Struct

```disl
struct Name
    field: Type
    field: Type
```

```disl
struct Vector3D
    x: F32
    y: F32
    z: F32

struct Node
    value: I32
    next: Ptr<Node>
```

### Generic Struct

Generic parameters declare their kind with `require`.

- `require T: typename` — T is a type parameter
- `require N: I64` — N is an I64 value parameter (compile-time constant)

```disl
struct List<T>
require T: typename
    data: Ptr<T>
    length: I64
    capacity: I64
    alloc: Ptr<Allocator>

struct Pair<A, B>
    require A: typename
    require B: typename
    first: A
    second: B

struct Array<T, N>
require T: typename
    require N: I64
    ; fixed-size array of N elements of type T
```

### Struct Literals

```disl
%p: Vector3D = Vector3D { x: 1.0, y: 2.0, z: 3.0 }
%pair: Pair<I32, Bool> = Pair<I32, Bool> { first: 42, second: true }
```

### Field Access

```disl
; value field (extract)
%px: F32 = %p.x

; pointer field (elementptr + load)
%px2: F32 := #ptr.x

; pointer field store (elementptr + store)
#ptr.x = 3.0
```

---

## Enum

C-style enum — distinct type (free conversion to/from integer is rejected).

```disl
enum TokenKind: I32
    EOF:    0
    NUMBER: 1
    PLUS:   2
    MINUS:  3
```

Default underlying type is `I32`, can be specified explicitly:

```disl
enum Color: I8
    Red
    Green
    Blue
```

**Rules:**

- Access via namespace: `TokenKind.NUMBER`
- No free conversion to/from integer — explicit `bitcast` required
- Integrates naturally with `switch`

```disl
%kind: TokenKind = TokenKind.NUMBER

switch %kind:
    TokenKind.EOF -> handle_eof()
    TokenKind.NUMBER -> handle_num()
    _ -> unreachable
```

---

## Callable (routine pointer type)

```disl
Callable<@callconv("c"), (I32, I64), Bool>
```

- First argument: calling convention attribute
- Second: parameter type tuple `(T1, T2, ...)`
- Third: return type
- Single parameter: `(T,)` (trailing comma)

```disl
struct Allocator
    alloc_fn:   Callable<@callconv("c"), (Ptr<Void>, I64), Ptr<Void>>
    realloc_fn: Callable<@callconv("c"), (Ptr<Void>, Ptr<Void>, I64), Ptr<Void>>
    free_fn:    Callable<@callconv("c"), (Ptr<Void>, Ptr<Void>), Void>
    state: Ptr
```

---

## Generic Types

```disl
struct Container<T>
    value: T

routine Container<T>.get(%self: Container<T>) -> T
    block entry():
        return(%self.value)
```

- `<T1, T2>` — type parameters
- Monomorphization (compile-time instantiation, zero runtime cost)

### `Self`

Inside a type-associated routine, `Self` is a compile-time alias for the owning type with all parameters filled in. Desugars to the concrete type — zero cost.

```disl
routine List<T>.push(#self: Ptr<Self>, %val: T) -> Void

routine List<T>.new(#alloc: Ptr<Allocator>) -> Self
    block entry():
        %list: Self = Self { data: null, length: 0, capacity: 0, alloc: #alloc }
        return(%list)
```

Valid in return types, parameter types, and value bindings in the body.

---

## `require` (Generic Parameter Declaration)

`require` declares the kind of type/value parameters for generic structs or free functions.

```disl
require T: typename    ; T is a type parameter
require N: I64         ; N is an I64 value parameter (compile-time constant)
```

**Rules:**

- `typename` — parameter accepts any type
- Concrete types like `I64` — compile-time value parameter of that type
- Placed at the top of a `struct` body, or at the top of a `routine` body (before the first `block`)
- Type-associated routines (`Type<T>.method`) inherit parameters from their type — no `require` needed

```disl
; free routine — require needed
routine alloc<T>(#alloc: Ptr<Allocator>, %count: I64) -> Ptr<T>
require T: typename
    block entry():
        ; ...

; type-associated routine — inherits T from List<T>, no require needed
routine List<T>.push(#self: Ptr<List<T>>, %val: T, #alloc: Ptr<Allocator>) -> Void
    block entry():
        ; ...
```

---

## `const` (Compile-Time Constants)

```disl
const NODE_KEYS: I64 = 7
const NODE_CHILDREN: I64 = NODE_KEYS.add(1)
const BUF_SIZE: I64 = 1024
const ALIGN: I64 = max(alignof<I64>(), alignof<F64>())
```

**Rules:**

- File-scope declaration
- RHS must be computable at compile time
- Allowed: integer/boolean arithmetic, other consts, `sizeof<T>()`, `alignof<T>()`, `max()`, `min()`
- Rejected: regular routine calls
- Usage: `N` in `Array<T, N>`, `@aligned(N)`, generic arguments, enum values

---

## String (stdlib type)

```disl
struct String
    data:   Ptr<I8>
    length: I64
```

- Non-owning immutable view over a UTF-8 byte sequence
- String literals `"hello"` desugar directly to a `String` constant — no heap allocation
- For heap-owned buffers, use `List<I8>`

See [Standard Library](Standard-Library) for full details.

---

## Type Conversions

Type conversions are always explicit via prelude functions.

```disl
; integer extension
%wide: I64 = sext<I32, I64>(%narrow)   ; signed extension
%wide: I64 = zext<I32, I64>(%narrow)   ; zero extension

; integer truncation
%narrow: I32 = trunc<I64, I32>(%wide)

; bit reinterpretation
%f: F32 = bitcast<I32, F32>(%bits)
#ptr: Ptr<I32> = bitcast<Ptr<Void>, Ptr<I32>>(#raw)

; float ↔ integer
%n: I32 = fptosi<F32, I32>(%f)
%f: F32 = sitofp<I32, F32>(%n)

; float size conversion
%d: F64 = fpext<F32, F64>(%f)
%f: F32 = fptrunc<F64, F32>(%d)
```

---

## Type Information

```disl
%size: I64 = sizeof<I32>()        ; = 4
%size: I64 = sizeof<List<I32>>()
%align: I64 = alignof<F64>()      ; = 8
```

`sizeof` and `alignof` are comptime intrinsics in the prelude — folded to constants at compile time.
