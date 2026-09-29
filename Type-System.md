# Type System

---

## Core Types

Integers, floats, `Bool`, and `Ptr` live in `stdlib/types/` like any other type. Each is an ordinary `record` mapped
to an LLVM type with [`@llvm`](Attributes#llvm), and its methods are ordinary type-associated routines. There's no
separate category of built-in types.

### Integers

| Signed | Unsigned | LLVM | Size |
|--------|----------|------|------|
| `S8`   | `U8`     | `i8`   | 1 byte   |
| `S16`  | `U16`    | `i16`  | 2 bytes  |
| `S32`  | `U32`    | `i32`  | 4 bytes  |
| `S64`  | `U64`    | `i64`  | 8 bytes  |
| `S128` | `U128`   | `i128` | 16 bytes |
| `S256` | `U256`   | `i256` | 32 bytes |

`Byte` (`i8`) is the memory type beside them, below.

Signedness lives on the type. `S` types are two's complement, `U` types are unsigned, and the methods have plain
names: `add`, `div`, `rem`, `lt`, `ge`, `shr` (arithmetic on `S`, logical on `U`), and so on. Operands have the same
type; there's no implicit widening or mixing of `S` and `U`.

**Overflow panics.** `add`, `sub`, `mul`, `div`, `rem`, `neg`, `abs`, `pow`, and a lossy conversion `to_X` panic with
`TrapCode.Overflow` when the true result doesn't fit, and division by zero panics with `TrapCode.DivByZero`. Each
operation that can overflow also has three explicit forms:

| Form | Result | Example |
|------|--------|---------|
| `_checked` | `Option<T>`: `absent` on overflow | `%a.add_checked(%b)` |
| `_wrap` | modular (two's complement) | `%h.mul_wrap(PRIME)` |
| `_clamp` | saturates at `MIN` / `MAX` | `%n.to_u8_clamp()` |

Hashes, PRNGs, and fixed-width bit algorithms use `_wrap`. Other results: `compare` returns `S32` (-1, 0, 1), `hash`
returns `U64`, `abs_diff` returns the unsigned type of the same width, and `mul_wide` (up to 128 bits) returns the
double-width product. Widening conversions (`%x.to_s64()` from `S32`, `%u.to_u128()`) can't fail.

Each integer type has the associated constants `MIN`, `MAX`, and `BITS`. `S128` / `U128` division and some conversions
lower to compiler-rt calls on 64-bit targets. `S256` / `U256` division is software: Knuth's algorithm D over 64-bit
limbs in `stdlib/div256.tess`, about 14 times faster than LLVM's bit-at-a-time loop.

**Byte.** `Byte` is 8 bits of memory with no arithmetic: the unit of memory and text. It has comparisons (unsigned
order), `hash`, `bitand` / `bitor` / `bitxor` / `bitnot`, `shl` / `shr` (logical), and `to_u8`; a `when %v:` can match
it. `U8.from_byte` / `S8.from_byte` read a byte as a number and `%x.bits()` on a `U8` / `S8` goes back. There are no
wider raw-bits types: a float's bits are the unsigned integer of its width (`%f.bits()` is a `U64` for an `F64`, and
`F64.from_bits(%u)` goes back), and reading an `S64` as a `U64` is `%x.to_u64_wrap()`.

**Text.** Memory and strings are `Ptr<Byte>`; a byte literal `b'A'` is a `Byte`. `Char` is a Unicode scalar value
(`'A'`, 0 .. 0x10FFFF without the surrogates), stored as an `i32`. It compares and hashes but has no arithmetic:
`%c.to_u32()` gives its number, and `%n.to_char()` checks a `U32` (`to_char_checked` returns an `Option`).

Lengths, indices, counts, and sizes are `U64`, including `sizeof` and `alignof`. On a 32-bit target they're still
`U64` for now; see [Roadmap](Roadmap#open-questions).

### Floats

| Type   | LLVM     | Size    |
|--------|----------|---------|
| `F16`  | `half`   | 2 bytes |
| `BF16` | `bfloat` | 2 bytes |
| `F32`  | `float`  | 4 bytes |
| `F64`  | `double` | 8 bytes |
| `F128` | (`i128` bits) | 16 bytes |

`F16` is IEEE half precision; `BF16` is bfloat16 (an `F32` with the low 16 mantissa bits dropped). `F128` is IEEE
binary128 implemented in software: an `@llvm("i128")` record whose stdlib code reads the bits as a `U128`
(`f128_bits`, `f128_of`), with arithmetic written as integer code, so it needs no `fp128` support or compiler-rt
routines and gives the same bits on every target. It has `add`,
`sub`, `mul`, `div`, `sqrt` (all correctly rounded), comparisons, and conversions to and from the other float types and
the integers, rounding functions, formatting and parsing, and the same math functions as `F64` (`exp`, `ln`, `sin`, `atan2`,
`powf`, `hypot`, …), plus `mul_add` (fused multiply-add), `erf`, `erfc`, `gamma`, and `ln_gamma`. The math functions
are faithful (within 1 ulp) and work in a 192-bit-mantissa intermediate; `mul_add` rounds once. C's `long double` is
not `F128`: its format differs by target.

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
| `CInt`   | `S32`          | 32-bit on all supported targets.               |
| `CLong`  | `S32` or `S64` | Windows = `S32` (LLP64); otherwise pointer width (ILP32 / LP64). |
| `CSize`  | `U32` or `U64` | the target's pointer width: 32 → `U32`, 64 → `U64`. |
| `CWChar` | `U16` or `S32` | Windows = `U16`, Unix = `S32`.                 |

> **Why no `IAddr` / `intptr_t`?**
> A "pointer-sized integer" has no deterministic width even on a single target:
> - x86-64 uses 48-bit canonical addresses in 64-bit storage.
> - AArch64 with TBI ignores bits 63:56.
> - PAC consumes upper bits for signatures.
>
> A type defined as "the minimum size to hold a pointer" is ambiguous by construction, and every operation defined
> over it inherits that ambiguity. Cross the pointer/integer boundary explicitly with `ptrtoint` / `inttoptr` to a
> concrete `U32` or `U64`.

### C strings

`CStr` (C's `char*`) and `CWStr` (`wchar_t*`) are pointers to text with a terminator: a NUL byte, or a 0 `CWChar`.
Each is a one-field record over the pointer, so it costs nothing, and the type says the terminator is there, which a
`String` view doesn't promise.

| Way to get one | Cost |
|----------------|------|
| A string literal where a `CStr` / `CWStr` is expected | none: static data, built at compile time |
| `%s.to_cstr(%alloc)`, `%s.to_cwstr(%alloc)` on a `String` | a copy through the allocator; free it with `.to_ptr().free(%alloc)` |
| `%buf.to_cstr()` on a `List<Byte>` | none: writes a NUL after the length; valid until the list changes |
| `CStr.from_ptr(%p)`, `CWStr.from_ptr(%p)` | none: the caller promises the terminator |

A `String` never becomes a `CStr` implicitly: it has no terminator, so crossing into C is a visible copy.

`%c.length()` counts up to the terminator (like `strlen` / `wcslen`), and `%c.to_string()` views a `CStr` as a
`String` without copying, for text a C function returned.

### Operation Restrictions

C aliases only mark the C boundary. They support exactly:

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
routine c_strlen(%s: Ptr<Byte>) -> CSize

%raw : CSize = c_strlen(%my_str)
%len : U64   = csize_to_u64(%raw)  // identity on 64-bit, zext on 32-bit
// ... work in U64 from here ...
```

---

## Sigils

Every value carries `%`, pointers included: `%x: S32 = 42`, `claim %p : Ptr<S32>`, and a C `char*` parameter is
`%fmt: Ptr<Byte>`. The binding's type says whether a value is a pointer, and memory is touched only through `load` /
`store` calls, so a separate pointer sigil would repeat what the type already states.

---

## Pointers

```tessera
Ptr<T>  // typed pointer: T is the pointee type
Addr  // an address with no pointee type: C's void*, a register address, an allocator's state
null  // the null pointer, typed by context
```

Both map to LLVM's opaque `ptr`; the type parameter exists only for the type checker. A `Ptr<T>` passes wherever an
`Addr` is expected (as C's `T*` becomes `void*`). The other way takes a cast. A bare `Ptr` without a type argument is
an error that points to `Addr`.

```tessera
claim %p : Ptr<S32>
%raw : Addr     = %p  // Ptr<T> → Addr: implicit
%q   : Ptr<S32> = %raw.cast<S32>()  // Addr → Ptr<T>: explicit
%r   : Ptr<S64> = %p.cast<S64>()  // reinterpret (see Memory Model → type punning)
```

Pointer helpers: `ptr_eq`, `ptr_ne`, `is_null`, `is_not_null`, `offset(bytes)`, and `cast<U>()`, on both `Ptr<T>`
(`stdlib/types/Ptr.tess`) and `Addr` (`stdlib/types/Addr.tess`). See
[Memory Model](Memory-Model#pointer-arithmetic).

### `Ptr<T>` and T's API

Methods dispatch through a pointer. Calling a method on `%p: Ptr<T>` dispatches to T's routine whose first parameter
is `%self: Ptr<Self>`:

```tessera
%list : Ptr<List<S32>> = ...
%len  : U64            = %list.length()  // List<S32>.length(%list)
```

Concept conformance doesn't carry over: `Ptr<T>` doesn't automatically conform to `Equal`, `Hash`, or any other
concept that T satisfies. Pointer equality is always address equality. Two pointers are equal when they point to the
same location, whether or not their referents are equal.

```tessera
// address equality — are these the same allocation?
%same : Bool = %a.ptr_eq(%b)

// value equality — do they point to equal content? (explicit loads required)
%va : T    = %a.load()
%vb : T    = %b.load()
%eq : Bool = %va.eq(%vb)
```

Aliasing detection needs address equality, and so does a hash map keyed by pointer identity, or any other code that
asks "same object?" rather than "same value?". If `Ptr<T>` equality silently delegated to T, those cases couldn't be
expressed.

---

## Array

```tessera
Array<T, N>  // fixed-size inline array (LLVM [N x T]); N is a compile-time U64
```

```tessera
// declaration and initialization
%init : Array<S32, 5> = .from([1, 2, 3, 4, 5])
claim %arr : Ptr<Array<S32, 5>>
%arr.store(%init)

// multi-dimensional
claim %matrix : Ptr<Array<Array<S32, 3>, 3>>

/// size via a preset
preset SIZE: U64 = 8
claim %buf : Ptr<Array<Byte, SIZE>>

// as a record field
record Node
    keys : Array<S64, 7>

%k : S64 = %node.keys.get(%i)
```

Elements are read and written with `get` / `set`, which check bounds, or through `%arr.to_ptr()[%i]`, which doesn't.
`%arr[%i]` itself is the address of the i-th whole array: `[]` always steps over values of the pointee type. See
[Collections → Array](Collections#arrayt-n).

---

## Record

```tessera
record Name
    field : Type
    field : Type
```

```tessera
record Vector3D
    x : F32
    y : F32
    z : F32

record Node
    value : S32
    next  : Ptr<Node>
```

A record can hold itself only through a pointer: `record Loop / next: Loop` is an error ("Loop contains itself").

### Representation

A record with exactly one field is transparent: it lowers to its field's type, so it has the field's size,
alignment, and calling convention, and reading or building it costs nothing. It is still a distinct type; there is no
implicit conversion between it and its field. So newtypes are free:

```tessera
record Meters  // an LLVM double, passed in a float register like F64
    value : F64

record Celsius  // an LLVM i32
    degrees : S32
```

The rule applies per instance and nests: `record Box<T> / value: T` is a `double` for `Box<F64>`, and a one-field
record around `Meters` is a `double` too.

`@aggregate` opts out and keeps a one-member struct. Use it for a C struct with one member passed by value (Win64
passes `struct { double x; }` in an integer register, not like a `double`), and for `@aligned` on a one-field record,
which needs the struct to carry the alignment. Records with zero fields or several fields are always structs.

### Generic Record

Generic parameters and constraints are declared in a `require` clause at column 0, right after the header:

```tessera
record List<T>
require T: typename
    data     : Ptr<T>
    length   : U64
    capacity : U64
    alloc    : Ptr<Allocator>

record Pair<A, B>
require A: typename, B: typename
    first  : A
    second : B
```

See [require](#require-generic-parameter-declaration) below.

### Record Literals

```tessera
%p    : Vector3D        = Vector3D { x: 1.0, y: 2.0, z: 3.0 }
%pair : Pair<S32, Bool> = Pair<S32, Bool> { first: 42, second: true }
```

### Field Access

```tessera
// value record — extract a field (no memory access)
%px : F32 = %p.x

// through a pointer — load a field
%px2 : F32 = %ptr.x.load()

// through a pointer — store a field
%ptr.x.store(3.0)

// through a pointer — address of a field (no memory access)
%px_ptr : Ptr<F32> = %ptr.x
```

See [Memory Model](Memory-Model#the-rule) for `load` / `store`.

A field marked `private` can be read, written, or given in a record literal only in the file that declares the
record; code elsewhere goes through that file's routines. See [Modules → Visibility](Modules#visibility).

```tessera
record FdWriter
    private fd:     S32
    private failed: Bool
```

---

## Choice

A C-style choice is a distinct type; free conversion to or from an integer is rejected.

```tessera
choice TokenKind: U32
    EOF    : 0
    NUMBER : 1
    PLUS   : 2
    MINUS  : 3
```

The underlying type is always written, and it's an `S` or `U` integer type; there's no default. A member without a
value takes the previous value + 1, starting from 0:

```tessera
choice Color: U8
    Red
    Green
    Blue
```

**Rules:**

- Access members through the choice's namespace: `TokenKind.NUMBER`.
- Converting to or from the underlying integer requires an explicit `bitcast`.
- Every choice has `eq` / `ne`, comparing members; it borrows no other method of its underlying integer.
  `Equal`, `Hash`, `Compare`, and text output come from [`@derive`](Attributes#derive), which a map key needs.
- A `when %v:` can match a choice's members. A choice carries no payload; for one, use a [variant](#variant).

```tessera
%kind : TokenKind = TokenKind.NUMBER

when %kind:
    TokenKind.EOF    -> handle_eof()
    TokenKind.NUMBER -> handle_num()
    else             -> unreachable
```

---

## Variant

A variant is a sum type: a value is exactly one of its cases, and a case carries at most one payload of a named type.

```tessera
record BinaryExpr
    left  : S64
    right : S64

variant Expr
    Number : S64
    Add    : BinaryExpr
    Name   : String
    Empty
```

A case takes one payload type, not a list: there are no tuples, so several values go in a record (`BinaryExpr`), which
is then a type of its own that routines can take.

Cases have names, as in Rust, rather than being their payload types (a union of types, as in RazorForge). Named cases
let two cases carry the same type (`Result<String, String>`'s `Success` and `Failure`), keep `Option<Option<T>>`
unambiguous, and don't need a wrapper record for each meaning of a type.

**Building** names the case through the variant's namespace, or with a leading `.` where the type is known:

```tessera
%a : Expr = Expr.Number(40)
%b : Expr = .Add(BinaryExpr { left: 1, right: 2 })
%c : Expr = Expr.Empty
%d : Expr = .Empty
```

**Reading** is a `when` on the value; a case with a payload binds it to a name for that arm's target (see
[Control Flow](Control-Flow#variants)):

```tessera
    block entry():
        when %e:
            Expr.Number(%n) -> return(%n)
            Expr.Add(%b)    -> add(%b)
            Expr.Name       -> return(1)
            Expr.Empty      -> return(0)

    block add(%b: BinaryExpr):
        ...
```

**Generic** variants take type parameters like records: `Option<T>` (`Absent`, `Present : T`) and `Result<T, E>`
(`Failure : E`, `Success : T`) are variants.

**Representation.** The payloads overlap. A variant lowers to `{ tag, [0 x A], [N x iW] }`: the tag is a `U8` (a
`U32` past 256 cases), `A` is the most aligned payload type, which aligns the storage without taking space, and `N`
words of `W` bits (the storage's alignment) hold the largest payload. `Expr` above is 24 bytes: a tag, padding to 8, and
16 bytes of storage. A case without a payload is built with `insertvalue`; building one with a payload, and reading a
payload in a `when` arm, go through a stack slot, because LLVM has no union type to hold the overlap in a register.
That slot is the one memory access the compiler writes for you, and only there; at `-O` SROA turns it into word
extracts, so an optimized `when` reads the payload straight from the value. A variant can hold itself only through a
`Ptr` ("Tree contains itself").

`@derive(Represent, Diagnose, Equal, Hash, Compare)` works on variants: `Number(40)` / `Expr.Number(40)`, equal when
the case and payload are, hashed by case and payload, and ordered by case, then payload.

---

## Callable (routine pointer type)

```tessera
Callable<@callconv("c"), (S32, S64), Bool>
```

- First argument: calling convention attribute
- Second: parameter type tuple `(T1, T2, ...)`; a single parameter is written `(T,)`
- Third: return type

A routine's name is a value of its `Callable` type:

```tessera
record Allocator
    alloc_fn   : Callable<@callconv("c"), (Addr, CSize), Addr>
    realloc_fn : Callable<@callconv("c"), (Addr, Addr, CSize), Addr>
    free_fn    : Callable<@callconv("c"), (Addr, Addr), Void>
    state      : Addr

%a : Allocator = Allocator { alloc_fn: heap_alloc_fn, ... }
```

A `Callable` value is called with `%f.call(args)`; one in memory is loaded first (`%f: Callable<…> = %p.f.load()`).
See [Routines and Generics → Manual Vtable](Routines-and-Generics#pattern-manual-vtable).

Tuples exist only inside `Callable`. There's no tuple value type and no multiple return; to return several values,
return a record, such as `Utf8Decoded` (see [FAQ](FAQ#why-no-tuples-or-multiple-return-values)).

---

## Generic Types

```tessera
record Container<T>
require T: typename
    value : T

routine Container<T>.get(%self: Self) -> T
require T: typename
    block entry():
        %v : T = %self.value
        return(%v)
```

- Generic types are monomorphized: each instantiation is compiled separately at compile time, with zero runtime cost.

### `Self`

Inside a type-associated routine, `Self` is a compile-time alias for the owning type with all its parameters
filled in. It desugars to the concrete type and costs nothing.

```tessera
routine List<T>.push(%self: Ptr<Self>, %value: T) -> Void

routine List<T>.construct(%alloc: Ptr<Allocator>) -> Self
require T: typename
    block entry():
        %list : Self = Self { data: null, length: 0, capacity: 0, alloc: %alloc }
        return(%list)
```

`Self` is valid in return types, parameter types, and bindings or record literals in the body.

- For `Ptr<T>`'s own routines, `Self` is `Ptr<T>`, so the receiver is written `%self: Self`.
- Inside a `concept`, `Self` is the conforming type. See
  [Algorithms and Concepts](Algorithms-and-Concepts#what-is-a-concept).

---

## `require` (Generic Parameter Declaration)

`require` declares the kind of each generic parameter and any concept constraints.

```tessera
require T: typename  // T is a type parameter
require N: U64  // N is a U64 value parameter (compile-time constant)
require T: typename, Compare<T>  // plus a concept constraint
require K: typename, V: typename, HashEqual<K>, Equal<V>
```

**Rules:**

- `typename`: the parameter accepts any type.
- A concrete type such as `S64`: the parameter is a compile-time value of that type.
- A concept name: the argument must conform to that concept. The compiler checks it where the constraint applies:
  a routine's when a call instantiates it, a record's when its type is formed.
- A record's `require` holds for every instantiation. A conformance that holds only sometimes says so with `when`
  (`conform Equal<Option<T>> when T: typename, Equal<T>`), and a constraint only some routines need goes on those
  routines. See [Algorithms and Concepts](Algorithms-and-Concepts#declaring-conformance).
- Everything goes in one comma-separated clause at column 0, right after the `record` / `routine` / `concept` header
  and before the members or the first `block`.
- Every generic routine carries its own `require` clause, including type-associated routines of generic types. The
  clause lists the constraints that routine needs, which may be fewer than the type's:

```tessera
/// free routine
routine allocate<T>(%alloc: Ptr<Allocator>, %count: U64) -> Ptr<T>
require T: typename
    block entry():
        // ...

/// type-associated — only needs T to be a type
routine List<T>.push(%self: Ptr<Self>, %value: T) -> Void
require T: typename
    block entry():
        // ...

/// type-associated — needs Equal<T> for element comparison
routine List<T>.eq(%self: Self, %other: Self) -> Bool
require T: typename, Equal<T>
    block entry():
        // ...
```

Routines of non-generic types (`String`, `S64`, …) have no `require` clause.

---

## `preset` (Compile-Time Constants)

The keyword was `const` until 2026-09-28; the compiler now rejects `const` with a hint.

```tessera
preset NODE_KEYS: U64 = 7
preset NODE_CHILDREN: U64 = NODE_KEYS.add(1)
preset BUF_SIZE: U64 = 1024
preset ALIGN: S64 = max(alignof<S64>(), alignof<F64>())

/// associated constant — lives in a type's namespace
preset S64.MAX: S64 = 9223372036854775807
```

**Rules:**

- Presets are declared at file scope, optionally in a type's namespace (`Type.NAME`).
- The RHS must be computable at compile time.
  - Allowed: integer, boolean, and float arithmetic; other presets; `sizeof<T>()`, `alignof<T>()`, `max()`, `min()`;
    and a float from its bit pattern, `F64.from_bits(0x7FF8000000000000)` (the argument an unsigned literal of the
    float's width), which is how `NAN` and the other float constants are written.
  - Rejected: regular routine calls and runtime-dependent expressions.
- Presets can be used as `N` in `Array<T, N>`, in `@aligned(N)`, as generic arguments, as choice values, in other presets,
  and in ordinary value positions, where the value is substituted at the use site.

### Preset Arrays

A preset of `Array` type is read-only static data: a constant global in the binary, not a value copied to each use.

```tessera
preset K: Array<S32, 4> = [0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5]

%k_t   : S32                = K.get(%t)  // an element, bounds-checked
%table : Ptr<Array<S32, 4>> = K  // the name alone is the address
%k2    : S32                = K.get(2)  // Array methods work through that address
```

- Elements are integer, float, or `Bool` literals (or integer presets), or nested array literals. Each must be in
  range for the element type, as for other literals.
- Writes through the name (`K.set(0, 1)`) are compile errors. A `Ptr` taken from `K` has no read-only marker, so a
  routine that writes through it faults at run time (see [Roadmap](Roadmap#open-questions) #31).

---

## String (stdlib type)

```tessera
record String
    data   : Ptr<Byte>
    length : U64
```

- `String` is a non-owning, immutable view over a UTF-8 byte sequence.
- String literals desugar directly to a `String` constant, with no heap allocation.
- For heap-owned byte buffers, use `List<Byte>`.

See [Standard Library → String](Standard-Library#string) for the API.

---

## Type Conversions

Type conversions are always explicit. There are two layers:

1. **Prelude intrinsics**: free generic routines that map 1:1 to LLVM casts, with both types spelled out.

   ```tessera
   %wide   : S64      = sext<S32, S64>(%narrow)
   %wideu  : U64      = zext<U32, U64>(%narrow)
   %narrow : U32      = trunc<U64, U32>(%wide)
   %f      : F32      = bitcast<U32, F32>(%bits)
   %typed  : Ptr<S32> = bitcast<Addr, Ptr<S32>>(%raw)
   %d      : F64      = sitofp<S64, F64>(%n)
   ```

2. **Type methods**: named conversions defined per type.

   ```tessera
   // integer widening / narrowing: exact, or it panics
   %wide   : S64         = %narrow.to_s64()  // S32 → S64 always fits
   %wideu  : U64         = %narrow.to_u64()  // S32 → U64 panics on a negative value
   %narrow : S32         = %wide.to_s32()  // panics outside S32's range
   %low    : S32         = %wide.to_s32_wrap()  // keeps the low 32 bits
   %sat    : S32         = %wide.to_s32_clamp()  // saturates
   %maybe  : Option<S32> = %wide.to_s32_checked()

   // float bits
   %bits   : U64 = %x.bits()
   %back   : F64 = .from_bits(%bits)

   // any type — generic method form of the intrinsics
   %narrow : S32 = %wide.trunc<S32>()

   // float ↔ integer (float → integer truncates toward zero)
   %n : S32 = %f.to_s32()  // panics on NaN or out of range; also _checked, _clamp
   %f : F64 = %n.to_f64()

   // float size
   %d : F64 = %f.to_f64()
   %f : F32 = %d.to_f32()
   ```

The full method list per type is in [Operations → Conversions](Operations#type-conversions).

---

## Type Information

```tessera
%size  : U64 = sizeof<S32>()  // = 4
%size2 : U64 = sizeof<List<S32>>()
%align : U64 = alignof<F64>()  // = 8
```

`sizeof` and `alignof` are compile-time intrinsics provided by the compiler and folded to constants. They are also
valid in `preset` initializers and `@aligned(...)`.
