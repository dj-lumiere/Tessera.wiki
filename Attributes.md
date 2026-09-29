# Attributes

Attributes start with the `@` sigil and attach metadata to routines, records, fields, and parameters.

---

## Syntax

```tessera
@name  // standalone
@name(arg)  // with argument
@[a, b, c]  // multiple, grouped
@[a(x), b, c(y)]  // grouped, with arguments
```

An attribute goes on the line before the declaration it annotates, or directly before a field or parameter.

---

## ABI Attributes

### `@callconv`

The calling convention. `@external("c")` routines use `"c"` without it, so it's only written on a Tessera routine
that C calls back (one stored in a `Callable<@callconv("c"), …>`), or to pick `"fast"` / `"cold"`.

```tessera
@callconv("c")  // C ABI
@callconv("fast")  // LLVM fastcc
@callconv("cold")  // rarely called
```

```tessera
@[external("c"), symbol("malloc")]
routine c_malloc(%size: CSize) -> Addr

/// a Tessera routine stored in a C-ABI Callable
@callconv("c")
routine heap_free_fn(%state: Addr, %ptr: Addr) -> Void
```

### `@variadic`

A C variadic routine (printf style).

```tessera
@[external("c"), symbol("printf"), variadic]
routine c_printf(%fmt: Ptr<Byte>) -> S32
```

### `@zeroext` / `@signext`

The argument extension mode for narrow integers at a C boundary.

```tessera
routine foo(@zeroext %x: S8) -> Void

routine bar(@signext %y: S16) -> Void
```

### `@aligned`

Alignment, on a record or on a single field. The argument is any compile-time `S64` expression.

```tessera
@aligned(16)
record SimdVec
    data : Array<F32, 4>

preset MY_ALIGN: U64 = 32
@aligned(MY_ALIGN)
record AlignedBuffer
    data : Array<Byte, 64>

/// field-level — used for manual unions
record UnionTwo<A, B>
require A: typename, B: typename
    @aligned(max(alignof<A>(), alignof<B>()))
    storage : Array<Byte, max(sizeof<A>(), sizeof<B>())>
```

A record with one field lowers to that field's type (see [Type-System](Type-System#representation)), so `@aligned` on
it, or on its field, needs `@aggregate` as well.

### `@aggregate`

Keeps a one-field record a one-member LLVM struct instead of lowering it to its field's type. Needed to match a C
struct with one member passed by value, and to put `@aligned` on a one-field record. It changes nothing on records with
zero or several fields.

```tessera
@aggregate
record CDuration  // struct { double seconds; } in C
    seconds : F64

@[aggregate, aligned(32)]
record Aligned32
    x : S8
```

### `@llvm`

Maps a stdlib `record` directly to an LLVM type instead of a record layout. This is how the stdlib defines its core
types (integers, floats, `Bool`, `Ptr`, `Array`). `{T}` / `{N}` are replaced with the generic arguments.

```tessera
@llvm("i64")
record S64

@llvm("ptr")
record Ptr<T>
require T: typename

@llvm("[{N} x {T}]")
record Array<T, N>
require T: typename, N: U64, Equal<T>
```

A stdlib record whose name the compiler doesn't know (`F128`, `@llvm("i128")`) lowers to that integer type, with no fields; its code reads it through `bitcast`.

`@llvm` is for the stdlib's core type definitions; user code has no reason to use it.

---

## Behavioral Attributes

### `@noreturn`

Marks a routine that never returns. A call to it can end a block and can be an inline target in `branch` and `when`.

```tessera
@[external("llvm"), template("call void @llvm.trap()"), noreturn]
routine trap() -> Void

@noreturn
routine fatal(%code: S32) -> Void
```

```tessera
branch %valid ? process() : trap()
when:
    %is_fatal -> trap()
    else      -> recover()
```

### `@nounwind`

The routine doesn't unwind (LLVM `nounwind`).

```tessera
@nounwind
routine safe_add(%a: S32, %b: S32) -> S32
```

### `@pure`

No side effects; the same arguments always produce the same result. This is an optimizer hint.

```tessera
@pure
routine hash_value(%x: S32) -> S64
```

### `@readonly`

The routine reads memory but doesn't write it.

```tessera
@readonly
routine string_length(%str: Ptr<Byte>) -> S64
```

### `@inline`

An inlining hint.

```tessera
@inline
routine min3(%a: S32, %b: S32, %c: S32) -> S32
    block entry():
        %r : S32 = %a.min(%b).min(%c)
        return(%r)
```

> `@nounwind`, `@pure`, `@readonly`, and `@inline` are specified but not used anywhere in the current stdlib.

---

## External Attributes

### `@external`

Declares a routine whose implementation lives outside Tessera. The routine has no body.

```tessera
@external("c")  // C library function
@external("llvm")  // LLVM instruction/intrinsic via @template
```

### `@symbol`

The exact linker symbol name. Several Tessera declarations may bind the same symbol with different fixed signatures.

```tessera
@[external("c"), symbol("malloc")]
routine c_malloc(%size: CSize) -> Addr
```

### `@template`

An LLVM IR code template, substituted with generic arguments. See
[Routines and Generics → LLVM Intrinsics](Routines-and-Generics#llvm-intrinsics-template).

```tessera
@[external("llvm"), template("{result} = sext {From} {%val} to {To}")]
routine sext<From, To>(%val: From) -> To
require From: typename, To: typename
```

### `@export`

Adds a plain symbol alias so C can call the routine.

```tessera
@[export("my_api_function")]
routine my_api_function(%x: S32) -> S32
    block entry():
        %r : S32 = %x.mul(2)
        return(%r)
```

```llvm
define i32 @"_D.my_api_function"(i32 %x) { ... }
@my_api_function = alias i32 (i32), ptr @"_D.my_api_function"
```

---

## Target Selection

What the build targets is known at build time, through two attributes. They select declarations: routines,
records, presets, and externals. There is no compile-time `if` inside a routine body.

### `@target`

Includes a declaration only when the build target matches. The target is a triple
`<arch>-<os>-<abi>` (see [Compiler Architecture → Build Target](Compiler-Architecture#build-target-the-triple)).
`size` isn't part of the triple; the compiler derives it from `arch` and `abi`. Only little-endian targets are
supported, so there is no `endian` key.

```tessera
@target(size: 64)
@target(os: "windows")
@target(os: "linux", abi: "musl")  // several keys = all must match
@target(arch: "aarch64", os: "macos")
```

**Predicate keys:**

| Key      | Values                                                        |
|----------|---------------------------------------------------------------|
| `arch`   | `"x86_64"`, `"x86"`, `"aarch64"`, `"arm"`, `"riscv64"`, `"powerpc64le"`, `"wasm32"`, … (LLVM spelling) |
| `os`     | `"linux"`, `"windows"`, `"macos"`, `"wasi"`, `"none"`, …      |
| `abi`    | `"gnu"`, `"gnux32"`, `"musl"`, `"msvc"`, `"eabihf"`, `"none"`, … |
| `size`   | `32`, `64`: pointer / `CSize` width in bits (derived)         |

A value can be negated with `!`, as in `@target(os: !"windows")`.

### `@feature`

Includes a declaration only when the build's CPU feature set (from `--cpu` / `--feature`) contains every listed
feature. Prefix a feature with `!` to require its absence.

```tessera
@feature("avx2")
@feature("avx2", "bmi2")  // both required
@feature(!"avx2")  // the fallback
```

Feature names use LLVM spelling (`avx2`, `popcnt`, `neon`, `sve`, `crc`, `zbb`, …), and a name unknown for the
target's arch is an error. `@feature` is usually combined with `@target(arch: …)`, since feature names are
per-architecture:

```tessera
@[target(arch: "x86_64"), feature("avx2")]
routine sum_i32(%data: Ptr<S32>, %len: U64) -> S64
    // AVX2 path — uses @external("llvm") vector intrinsics
    block entry():
        // ...

@[target(arch: "x86_64"), feature(!"avx2")]
routine sum_i32(%data: Ptr<S32>, %len: U64) -> S64
    // scalar fallback
    block entry():
        // ...
```

### Selection Rules

- A definition is kept when its `@target` **and** `@feature` predicates both hold. A missing attribute counts as
  "always".
- Several definitions of the same name may coexist. Exactly one must survive for the build: none is a compile error,
  and more than one is an ambiguity error. There's no "most specific wins" rule, so make the predicates mutually
  exclusive.
- Presets can be selected too. That's how a build-time value is expressed:

  ```tessera
  @target(arch: "x86_64")
  preset CACHE_LINE: U64 = 64

  @target(arch: "aarch64", os: "macos")
  preset CACHE_LINE: U64 = 128
  ```

- This is **build-time** selection only: the binary assumes the features it was built for. Choosing an
  implementation at runtime based on the CPU (CPUID dispatch) is a separate, not-yet-designed feature. See
  [Roadmap](Roadmap#open-questions).

From `stdlib/memory.tess`:

```tessera
// CSize is U64 on 64-bit (no-op bitcast) and U32 on 32-bit (truncation).

@target(size: 64)
routine u64_to_csize(%n: U64) -> CSize
    block entry():
        %r : CSize = bitcast<U64, CSize>(%n)
        return(%r)

@target(size: 32)
routine u64_to_csize(%n: U64) -> CSize
    block entry():
        %r : CSize = trunc<U64, CSize>(%n)
        return(%r)
```

`@target` and `@feature` are the **only** mechanisms for build-dependent code. C ABI aliases are resolved by the
frontend and don't need annotations where they're used. Only declarations whose IR-level contents differ between
builds need them.

---

## Generated Routines

### `@derive`

Asks the compiler to write a record's or choice's routines for a concept and to declare the conformance. It derives
`Represent`, `Diagnose`, `Equal`, `Hash`, and `Compare`.

```tessera
@derive(Equal, Hash, Compare, Diagnose)
record Version
    major : U32
    minor : U32

@derive(Equal, Diagnose)
record Pair<T>
require T: typename
    first  : T
    second : T

@derive(Represent, Diagnose, Equal)
choice Level: U8
    Low
    High
```

What a record gets, field by field in declaration order:

| Concept | Routine | Derived as |
|---------|---------|------------|
| `Represent` | `represent` | `Pair { first: "x", second: "y" }`, each field diagnosed, so strings keep their quotes |
| `Diagnose` | `diagnose` | the same |
| `Equal` | `eq` | every field `eq` |
| `Hash` | `hash` | the fields' hashes combined in order with `xxh64_combine2` |
| `Compare` | `compare` | the first field whose `compare` isn't 0 decides |

A choice represents as its member (`Low`), diagnoses as `Level.Low`, and compares and hashes as its underlying integer.
A generic record conforms when its type parameters do: `Pair<T>` above is `Equal` when `T` is. The routines are written
in the type's file, so private fields take part, and like any generic routine they're checked where they're used.

`@derive` is the only way to get a generated routine: `conform Equal<Version>` without an `eq` is an error, as for any
concept. It's also an error to derive a concept and declare its routine, to derive `Equal`, `Hash`, or `Compare` for a
record with a pointer field (a pointer compares only through `ptr_eq`), or to derive anything for an `@llvm` record.

---

## Combining Attributes

```tessera
@[external("c"), symbol("printf"), variadic, nounwind]
routine c_printf(%fmt: Ptr<Byte>) -> S32

@[external("llvm"), template("call void @llvm.trap()"), noreturn]
routine trap() -> Void
```

---

## Summary

| Category | Attributes                                                              |
|----------|-------------------------------------------------------------------------|
| ABI      | `@callconv`, `@variadic`, `@zeroext`, `@signext`, `@aligned`, `@aggregate`, `@llvm` |
| Behavior | `@noreturn`, `@nounwind`, `@pure`, `@readonly`, `@inline`               |
| External | `@external`, `@symbol`, `@template`, `@export`                          |
| Target   | `@target`, `@feature`                                                   |
| Generated | `@derive`                                                              |
