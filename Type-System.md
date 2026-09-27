# Type System

---

## Core Types

Integers, floats, `Bool`, and `Ptr` live in `stdlib/types/` like any other type. Each is an ordinary `record` mapped
to an LLVM type with [`@llvm`](Attributes#llvm), and its methods are ordinary type-associated routines. There's no
separate category of built-in types.

### Integers (signed only)

| Type  | LLVM  | Size    |
|-------|-------|---------|
| `I8`  | `i8`  | 1 byte  |
| `I16` | `i16` | 2 bytes |
| `I32` | `i32` | 4 bytes |
| `I64` | `i64` | 8 bytes |
| `I128` | `i128` | 16 bytes |
| `I256` | `i256` | 32 bytes |

> **No type-level signedness:** unsigned types such as `u8` and `u32` don't exist.
> An integer is a bit pattern; the operation decides signedness (the LLVM IR model).
> `%a.slt(%b)` is a signed comparison; `%a.ult(%b)` applies unsigned semantics to the same bits.
> See [FAQ](FAQ#why-are-there-no-unsigned-types-u8-u32-etc).
>
> **Planned change:** these types are to be split into raw bits (`Byte`, `Bits16`–`Bits256`), signed `S8`–`S256`,
> and unsigned `U8`–`U256`, with a `Char` type for Unicode scalars. See [Roadmap #37](Roadmap#open-questions).

Bytes and text: `I8` is a byte (`b'A'`), and `I32` is a Unicode scalar value (`'A'`). There's no separate
character type.

Each integer type has associated constants `MIN`, `MAX`, `BITS`, and `UMAX` (all bits set: the largest value read
as unsigned). `I128` division and some conversions lower to compiler-rt calls on 64-bit targets. `I256` division is
software (Knuth's algorithm D over 64-bit limbs in `stdlib/types/I256.tess`, not LLVM's slow bit loop) and traps with
`TrapCode.DivByZero` on a zero divisor, where the other integer types leave division by zero undefined (see
[Roadmap #8](Roadmap#open-questions)).

### Floats

| Type   | LLVM     | Size    |
|--------|----------|---------|
| `F16`  | `half`   | 2 bytes |
| `BF16` | `bfloat` | 2 bytes |
| `F32`  | `float`  | 4 bytes |
| `F64`  | `double` | 8 bytes |
| `F128` | (`i128` bits) | 16 bytes |

`F16` is IEEE half precision; `BF16` is bfloat16 (an `F32` with the low 16 mantissa bits dropped). `F128` is IEEE
binary128 implemented in software: an ordinary record holding its bits in an `I128`, with arithmetic written as integer
code, so it needs no `fp128` support or compiler-rt routines and gives the same bits on every target. It has `add`,
`sub`, `mul`, `div`, `sqrt` (all correctly rounded), comparisons, and conversions to and from the other float types and
`I128`, rounding functions, formatting and parsing, and the same math functions as `F64` (`exp`, `ln`, `sin`, `atan2`,
`powf`, `hypot`, …), plus `mul_add` (fused multiply-add), `erf`, `erfc`, `gamma`, and `ln_gamma`; see
[Roadmap](Roadmap#open-questions) #29.

Associated constants: `INFINITY`, `NEG_INFINITY`, `NAN`, `MAX`, `MIN`, `MIN_POSITIVE`, `EPSILON`, and the math
constants `PI`, `TAU`, `E`, `FRAC_PI_2`, `FRAC_PI_4`, `FRAC_1_PI`, `SQRT_2`, `FRAC_1_SQRT_2`, `LN_2`, `LN_10`,
`LOG2_E`, `LOG10_E` (`F64.NAN`, `F32.PI`, …).

### Other

| Type   | LLVM   | Description                                        |
|--------|--------|----------------------------------------------------|
| `Bool` | `i1`   | `true` / `false`                                   |
| `Void` | `void` | Return type only; no value of type `Void` exists   |
| `Unit` | `{}`   | Zero-size type with one value (`Unit.value()`); use it where a generic slot needs "nothing", e.g. `Result<Unit, E>` |

---

## C ABI Aliases

C ABI aliases are frontend-only names used when declaring C signatures. Before IR emission, each one resolves to a
fixed-width integer based on the target triple (`arch-os-abi`). The serialized IR contains only the resolved type, never
the alias name.

| Alias    | Resolves to    | Resolution rule                                |
|----------|----------------|------------------------------------------------|
| `CInt`   | `I32`          | 32-bit on all supported targets.               |
| `CLong`  | `I32` or `I64` | Windows = `I32` (LLP64); otherwise pointer width (ILP32 / LP64). |
| `CSize`  | `I32` or `I64` | the target's pointer width: 32 → `I32`, 64 → `I64`. |
| `CWChar` | `I16` or `I32` | Windows = `I16`, Unix = `I32`.                 |

> **Why no `IAddr` / `intptr_t`?**
> A "pointer-sized integer" has no deterministic width even on a single target:
> - x86-64 uses 48-bit canonical addresses in 64-bit storage.
> - AArch64 with TBI ignores bits 63:56.
> - PAC consumes upper bits for signatures.
>
> A type defined as "the minimum size to hold a pointer" is ambiguous by construction, and every operation defined
> over it inherits that ambiguity. Cross the pointer/integer boundary explicitly with `ptrtoint` / `inttoptr` to a
> concrete `I32` or `I64`.

### Operation Restrictions

C aliases are **boundary markers**, not value types. They support exactly:

1. Use in `@external` routine declarations, as parameter and return types.
2. Use as field types in FFI records that mirror C layouts, such as the `Allocator` callbacks.
3. Explicit conversion to or from a fixed-width integer with the prelude intrinsics (`bitcast`, `trunc`, `zext`,
   `sext`).

Rejected on C aliases:

- Arithmetic, comparison, and bitwise operations.
- Implicit conversion to or from any other type.
- Use as record fields outside FFI records.

If arithmetic were allowed on `CLong`, the result width of `CLong + CLong` would depend on the target, and the same
source would type-check differently on Windows and Unix. Routing every use through an explicit conversion keeps the
target-dependent width in one visible operation. Business logic stays in fixed-width types, where the IR remains
honest.

The stdlib keeps the conversion in one place, per target (`stdlib/memory.tess`):

```tessera
@[external("c"), symbol("strlen")]
routine c_strlen(#s: Ptr<I8>) -> CSize

%raw: CSize = c_strlen(#my_str)
%len: I64 = csize_to_i64(%raw)        ; bitcast on 64-bit, zext on 32-bit
; ... work in I64 from here ...
```

---

## Sigils

The type determines the sigil.

| Sigil | Applies to                     | Example                      |
|-------|--------------------------------|------------------------------|
| `%`   | non-pointer SSA value          | `%x: I32 = 42`               |
| `#`   | pointer (`Ptr<T>` or `Ptr`)    | `#p: Ptr<I32> = alloca<I32>` |

A `Ptr` value **must** use `#`, and every other value **must** use `%`. A mismatch is a compile error. This applies
to parameters too: a C `char*` parameter is `#fmt: Ptr<I8>`, not `%fmt: Ptr<I8>`.

---

## Pointers

```tessera
Ptr<T>       ; typed pointer — T is the pointee type used by load/store/index
Ptr          ; untyped (opaque) pointer — must be converted before load/store
null         ; typed null literal
```

Both map to LLVM's opaque `ptr`. The type parameter exists only for the type checker.

```tessera
#p:   Ptr<I32> = alloca<I32>
#raw: Ptr      = bitcast<Ptr<I32>, Ptr>(#p)
#q:   Ptr<I32> = bitcast<Ptr, Ptr<I32>>(#raw)
#r:   Ptr<I64> = #p.cast<I64>()               ; Ptr<T>.cast<U>() — same thing, method form
```

Pointer helpers (`stdlib/types/ptr.tess`): `ptr_eq`, `ptr_ne`, `is_null`, `is_not_null`, `offset(bytes)`,
`cast<U>()`. See [Memory Model](Memory-Model#pointer-arithmetic).

### `Ptr<T>` and T's API

**Method dispatch** through a pointer works. Calling a method on `#p: Ptr<T>` dispatches to T's routine whose first
parameter is `#self: Ptr<Self>`:

```tessera
#list: Ptr<List<I32>> = ...
%len: I64 = #list.length()   ; List<I32>.length(#list)
```

**Concept conformance doesn't carry over.** `Ptr<T>` doesn't automatically conform to `Equal`, `Hash`, or any other
concept that T satisfies. Pointer equality is always **address equality**: two pointers are equal when they point to
the same location, not when their referents are equal.

```tessera
; address equality — are these the same allocation?
%same: Bool = #a.ptr_eq(#b)

; value equality — do they point to equal content? (explicit loads required)
%va: T := #a
%vb: T := #b
%eq: Bool = %va.eq(%vb)
```

This distinction matters for aliasing detection, for using pointers as hash map keys by identity, and anywhere you
need to ask "same object?" rather than "same value?". If `Ptr<T>` equality silently delegated to T, those cases
couldn't be expressed.

---

## Array

```tessera
Array<T, N>   ; fixed-size inline array (LLVM [N x T]); N is a compile-time I64
```

```tessera
; declaration and initialization
#arr: Ptr<Array<I32, 5>> = alloca<Array<I32, 5>>([1, 2, 3, 4, 5])

; multi-dimensional
#matrix: Ptr<Array<Array<I32, 3>, 3>> = alloca<Array<Array<I32, 3>, 3>>

; size via const
const SIZE: I64 = 8
#buf: Ptr<Array<I8, SIZE>> = alloca<Array<I8, SIZE>>

; as a record field — indexed in place
record Node
    keys: Array<I64, 7>

%k: I64 := #node.keys[%i]
```

Element access through `Ptr<Array<T, N>>` goes through the `Array<T, N>` helpers or an element pointer. See
[Collections → Array](Collections#arrayt-n).

---

## Record

```tessera
record Name
    field: Type
    field: Type
```

```tessera
record Vector3D
    x: F32
    y: F32
    z: F32

record Node
    value: I32
    next: Ptr<Node>
```

### Generic Record

Generic parameters and constraints are declared in a `require` clause at column 0, right after the header:

```tessera
record List<T>
require T: typename
    data: Ptr<T>
    length: I64
    capacity: I64
    alloc: Ptr<Allocator>

record Pair<A, B>
require A: typename, B: typename
    first: A
    second: B
```

See [require](#require-generic-parameter-declaration) below.

### Record Literals

```tessera
%p: Vector3D = Vector3D { x: 1.0, y: 2.0, z: 3.0 }
%pair: Pair<I32, Bool> = Pair<I32, Bool> { first: 42, second: true }
```

### Field Access

```tessera
; value record — extract a field (no memory access)
%px: F32 = %p.x

; through a pointer — load a field
%px2: F32 := #ptr.x

; through a pointer — store a field
#ptr.x = 3.0

; through a pointer — address of a field (no memory access)
#px_ptr: Ptr<F32> = #ptr.x
```

See [Memory Model](Memory-Model#the-rule) for the `=` / `:=` rule.

---

## Choice

A C-style choice is a distinct type; free conversion to or from an integer is rejected.

```tessera
choice TokenKind: I32
    EOF:    0
    NUMBER: 1
    PLUS:   2
    MINUS:  3
```

The default underlying type is `I32`. You can specify it explicitly:

```tessera
choice Color: I8
    Red
    Green
    Blue
```

**Rules:**

- Access variants through the choice's namespace: `TokenKind.NUMBER`.
- Converting to or from the underlying integer requires an explicit `bitcast`.
- Choices work naturally with `switch`.

```tessera
%kind: TokenKind = TokenKind.NUMBER

switch %kind:
    TokenKind.EOF -> handle_eof()
    TokenKind.NUMBER -> handle_num()
    _ -> unreachable
```

---

## Callable (routine pointer type)

```tessera
Callable<@callconv("c"), (I32, I64), Bool>
```

- First argument: calling convention attribute
- Second: parameter type tuple `(T1, T2, ...)`; a single parameter is written `(T,)`
- Third: return type

A routine's name is a value of its `Callable` type:

```tessera
record Allocator
    alloc_fn:   Callable<@callconv("c"), (Ptr, CSize), Ptr>
    realloc_fn: Callable<@callconv("c"), (Ptr, Ptr, CSize), Ptr>
    free_fn:    Callable<@callconv("c"), (Ptr, Ptr), Void>
    state: Ptr

%a: Allocator = Allocator { alloc_fn: heap_alloc_fn, ... }
```

For calling a `Callable`, see [Routines and Generics → Manual Vtable](Routines-and-Generics#pattern-manual-vtable).

Tuples exist only inside `Callable`. There's no tuple value type; to return several values, return a record, such as
`Utf8Decoded`.

---

## Generic Types

```tessera
record Container<T>
require T: typename
    value: T

routine Container<T>.get(%self: Self) -> T
require T: typename
    block entry():
        %v: T = %self.value
        return(%v)
```

- Generic types are monomorphized: each instantiation is compiled separately at compile time, with zero runtime cost.

### `Self`

Inside a type-associated routine, `Self` is a compile-time alias for the owning type with all its parameters
filled in. It desugars to the concrete type and costs nothing.

```tessera
routine List<T>.push(#self: Ptr<Self>, %value: T) -> Void

routine List<T>.new(#alloc: Ptr<Allocator>) -> Self
require T: typename
    block entry():
        %list: Self = Self { data: null, length: 0, capacity: 0, alloc: #alloc }
        return(%list)
```

`Self` is valid in return types, parameter types, and bindings or record literals in the body.

- For `Ptr<T>`'s own routines, `Self` is `Ptr<T>`, so the receiver is written `#self: Self`.
- Inside a `concept`, `Self` is the conforming type. See
  [Algorithms and Concepts](Algorithms-and-Concepts#what-is-a-concept).

---

## `require` (Generic Parameter Declaration)

`require` declares the kind of each generic parameter and any concept constraints.

```tessera
require T: typename                 ; T is a type parameter
require N: I64                      ; N is an I64 value parameter (compile-time constant)
require T: typename, Compare<T>     ; plus a concept constraint
require K: typename, V: typename, HashEqual<K>, Equal<V>
```

**Rules:**

- `typename`: the parameter accepts any type.
- A concrete type such as `I64`: the parameter is a compile-time value of that type.
- A concept name: the argument must conform to that concept.
- Everything goes in one comma-separated clause at column 0, right after the `record` / `routine` / `concept` header
  and before the members or the first `block`.
- Every generic routine carries its own `require` clause, including type-associated routines of generic types. The
  clause lists the constraints that routine needs, which may be fewer than the type's:

```tessera
; free routine
routine alloc<T>(#alloc: Ptr<Allocator>, %count: I64) -> Ptr<T>
require T: typename
    block entry():
        ; ...

; type-associated — only needs T to be a type
routine List<T>.push(#self: Ptr<Self>, %value: T) -> Void
require T: typename
    block entry():
        ; ...

; type-associated — needs Equal<T> for element comparison
routine List<T>.eq(%self: Self, %other: Self) -> Bool
require T: typename, Equal<T>
    block entry():
        ; ...
```

Routines of non-generic types (`String`, `I64`, …) have no `require` clause.

---

## `const` (Compile-Time Constants)

```tessera
const NODE_KEYS: I64 = 7
const NODE_CHILDREN: I64 = NODE_KEYS.add(1)
const BUF_SIZE: I64 = 1024
const ALIGN: I64 = max(alignof<I64>(), alignof<F64>())

; associated constant — lives in a type's namespace
const I64.MAX: I64 = 9223372036854775807
```

**Rules:**

- Consts are declared at file scope, optionally in a type's namespace (`Type.NAME`).
- The RHS must be computable at compile time.
  - Allowed: integer, boolean, and float arithmetic; other consts; `sizeof<T>()`, `alignof<T>()`, `max()`, `min()`.
  - Rejected: regular routine calls and runtime-dependent expressions.
- Consts can be used as `N` in `Array<T, N>`, in `@aligned(N)`, as generic arguments, as choice values, in other consts,
  and in ordinary value positions, where the value is substituted at the use site.

### Const Arrays

A const of `Array` type is read-only static data: a constant global in the binary, not a value copied to each use.

```tessera
const K: Array<I32, 4> = [0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5]

%k_t:   I32                   := K[%t]      ; K[i] is a place: load it with :=
#table: Ptr<Array<I32, 4>>    = K           ; the name alone is the address
%k2:    I32                   = K.get(2)    ; Array methods work through that address
```

- Elements are integer, float, or `Bool` literals (or integer consts), or nested array literals. An integer past the
  signed range is a bit pattern, as for other literals.
- Stores through the name (`K[0] = 1`) are compile errors. A `Ptr` taken from `K` has no read-only marker, so a
  routine that writes through it faults at run time (see [Roadmap](Roadmap#open-questions) #31).

---

## String (stdlib type)

```tessera
record String
    data:   Ptr<I8>
    length: I64
```

- `String` is a non-owning, immutable view over a UTF-8 byte sequence.
- String literals desugar directly to a `String` constant, with no heap allocation.
- For heap-owned byte buffers, use `List<I8>`.

See [Standard Library → String](Standard-Library#string) for the API.

---

## Type Conversions

Type conversions are always explicit. There are two layers:

1. **Prelude intrinsics**: free generic routines that map 1:1 to LLVM casts, with both types spelled out.

   ```tessera
   %wide:   I64 = sext<I32, I64>(%narrow)
   %wideu:  I64 = zext<I32, I64>(%narrow)
   %narrow: I32 = trunc<I64, I32>(%wide)
   %f:      F32 = bitcast<I32, F32>(%bits)
   #typed:  Ptr<I32> = bitcast<Ptr, Ptr<I32>>(#raw)
   %d:      F64 = sitofp<I64, F64>(%n)
   ```

2. **Type methods**: named conversions defined per type.

   ```tessera
   ; integer widening / narrowing
   %wide:   I64 = %narrow.to_i64()    ; sign extension   (I8/I16/I32 → I64)
   %wideu:  I64 = %narrow.to_u64()    ; zero extension   (I8/I16/I32 → I64)
   %narrow: I32 = %wide.to_i32()      ; truncation       (I64 → I32)

   ; any type — generic method form of the intrinsics
   %narrow: I32 = %wide.trunc<I32>()
   %f:      F32 = %bits.bitcast<F32>()

   ; float ↔ integer (float → integer truncates toward zero)
   %n: I32 = %f.to_i32()
   %f: F64 = %n.to_f64()              ; I32 / I64 only

   ; float size
   %d: F64 = %f.to_f64()
   %f: F32 = %d.to_f32()
   ```

The full method list per type is in [Operations → Conversions](Operations#type-conversions).

---

## Type Information

```tessera
%size:  I64 = sizeof<I32>()        ; = 4
%size2: I64 = sizeof<List<I32>>()
%align: I64 = alignof<F64>()       ; = 8
```

`sizeof` and `alignof` are compile-time intrinsics provided by the compiler and folded to constants. They are also
valid in `const` initializers and `@aligned(...)`.
