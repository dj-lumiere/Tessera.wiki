# Attributes

Attributes start with the `@` sigil and attach metadata to routines, structs, fields, and parameters.

---

## Syntax

```tessera
@name                    ; standalone
@name(arg)               ; with argument
@[a, b, c]               ; multiple, grouped
@[a(x), b, c(y)]         ; grouped, with arguments
```

An attribute goes on the line before the declaration it annotates, or directly before a field or parameter.

---

## ABI Attributes

### `@callconv`

The calling convention. `@external("c")` routines use `"c"` without it, so it's only written on a Tessera routine
that C calls back (one stored in a `Callable<@callconv("c"), …>`), or to pick `"fast"` / `"cold"`.

```tessera
@callconv("c")      ; C ABI
@callconv("fast")   ; LLVM fastcc
@callconv("cold")   ; rarely called
```

```tessera
@[external("c"), symbol("malloc")]
routine c_malloc(%size: CSize) -> Ptr

; a Tessera routine stored in a C-ABI Callable
@callconv("c")
routine heap_free_fn(#state: Ptr, #ptr: Ptr) -> Void
```

### `@variadic`

A C variadic routine (printf style).

```tessera
@[external("c"), symbol("printf"), variadic]
routine c_printf(#fmt: Ptr<I8>) -> I32
```

### `@zeroext` / `@signext`

The argument extension mode for narrow integers at a C boundary.

```tessera
routine foo(@zeroext %x: I8) -> Void
routine bar(@signext %y: I16) -> Void
```

### `@aligned`

Alignment, on a struct or on a single field. The argument is any compile-time `I64` expression.

```tessera
@aligned(16)
struct SimdVec
    data: Array<F32, 4>

const MY_ALIGN: I64 = 32
@aligned(MY_ALIGN)
struct AlignedBuffer
    data: Array<I8, 64>

; field-level — used for manual unions
struct UnionTwo<A, B>
require A: typename, B: typename
    @aligned(max(alignof<A>(), alignof<B>()))
    storage: Array<I8, max(sizeof<A>(), sizeof<B>())>
```

### `@llvm`

Maps a stdlib `struct` directly to an LLVM type instead of a struct layout. This is how the stdlib defines its core
types (integers, floats, `Bool`, `Ptr`, `Array`). `{T}` / `{N}` are replaced with the generic arguments.

```tessera
@llvm("i64")
struct I64

@llvm("ptr")
struct Ptr<T>
require T: typename

@llvm("[{N} x {T}]")
struct Array<T, N>
require T: typename, N: I64, Equal<T>
```

`@llvm` is for the stdlib's core type definitions; user code has no reason to use it.

---

## Behavioral Attributes

### `@noreturn`

Marks a routine that never returns. A call to it can end a block and can be an inline target in `branch`, `select`,
and `switch`.

```tessera
@[external("llvm"), template("call void @llvm.trap()"), noreturn]
routine trap() -> Void

@noreturn
routine fatal(%code: I32) -> Void
```

```tessera
branch %valid ? process() : trap()
select:
    %is_fatal -> trap()
    _ -> recover()
```

### `@nounwind`

The routine doesn't unwind (LLVM `nounwind`).

```tessera
@nounwind
routine safe_add(%a: I32, %b: I32) -> I32
```

### `@pure`

No side effects; the same arguments always produce the same result. This is an optimizer hint.

```tessera
@pure
routine hash_value(%x: I32) -> I64
```

### `@readonly`

The routine reads memory but doesn't write it.

```tessera
@readonly
routine string_length(#str: Ptr<I8>) -> I64
```

### `@inline`

An inlining hint.

```tessera
@inline
routine min3(%a: I32, %b: I32, %c: I32) -> I32
    block entry():
        %r: I32 = %a.min(%b).min(%c)
        return(%r)
```

> `@nounwind`, `@pure`, `@readonly`, and `@inline` are specified but not used anywhere in the current stdlib.

---

## External Attributes

### `@external`

Declares a routine whose implementation lives outside Tessera. The routine has no body.

```tessera
@external("c")     ; C library function
@external("llvm")  ; LLVM instruction/intrinsic via @template
```

### `@symbol`

The exact linker symbol name. Several Tessera declarations may bind the same symbol with different fixed signatures.

```tessera
@[external("c"), symbol("malloc")]
routine c_malloc(%size: CSize) -> Ptr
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
routine my_api_function(%x: I32) -> I32
    block entry():
        %r: I32 = %x.mul(2)
        return(%r)
```

```llvm
define i32 @"_D.my_api_function"(i32 %x) { ... }
@my_api_function = alias i32 (i32), ptr @"_D.my_api_function"
```

---

## Target Selection

What the build targets is known at build time, through two attributes. They select **declarations**: routines,
structs, consts, and externals. There is no compile-time `if` inside a routine body.

### `@target`

Includes a declaration only when the build target matches. The target is a triple
`<arch>-<os>-<abi>` (see [Compiler Architecture → Build Target](Compiler-Architecture#build-target-the-triple)).
`size` isn't part of the triple; the compiler derives it from `arch` and `abi`. Only little-endian targets are
supported, so there is no `endian` key.

```tessera
@target(size: 64)
@target(os: "windows")
@target(os: "linux", abi: "musl")          ; several keys = all must match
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

Includes a declaration only when the build's **CPU feature set** (from `--cpu` / `--feature`) contains every listed
feature. Prefix a feature with `!` to require its absence.

```tessera
@feature("avx2")
@feature("avx2", "bmi2")        ; both required
@feature(!"avx2")               ; the fallback
```

Feature names use LLVM spelling (`avx2`, `popcnt`, `neon`, `sve`, `crc`, `zbb`, …), and a name unknown for the
target's arch is an error. `@feature` is usually combined with `@target(arch: …)`, since feature names are
per-architecture:

```tessera
@[target(arch: "x86_64"), feature("avx2")]
routine sum_i32(#data: Ptr<I32>, %len: I64) -> I64
    ; AVX2 path — uses @external("llvm") vector intrinsics
    block entry():
        ; ...

@[target(arch: "x86_64"), feature(!"avx2")]
routine sum_i32(#data: Ptr<I32>, %len: I64) -> I64
    ; scalar fallback
    block entry():
        ; ...
```

### Selection Rules

- A definition is kept when its `@target` **and** `@feature` predicates both hold. A missing attribute counts as
  "always".
- Several definitions of the same name may coexist. Exactly one must survive for the build: none is a compile error,
  and more than one is an ambiguity error. There's no "most specific wins" rule, so make the predicates mutually
  exclusive.
- Consts can be selected too. That's how a build-time **value** is expressed:

  ```tessera
  @target(arch: "x86_64")
  const CACHE_LINE: I64 = 64

  @target(arch: "aarch64", os: "macos")
  const CACHE_LINE: I64 = 128
  ```

- This is **build-time** selection only: the binary assumes the features it was built for. Choosing an
  implementation at runtime based on the CPU (CPUID dispatch) is a separate, not-yet-designed feature. See
  [Roadmap](Roadmap#open-questions).

From `stdlib/memory.tess`:

```tessera
; CSize is I64 on 64-bit (no-op bitcast) and I32 on 32-bit (truncation).

@target(size: 64)
routine i64_to_csize(%n: I64) -> CSize
    block entry():
        %r: CSize = bitcast<I64, CSize>(%n)
        return(%r)

@target(size: 32)
routine i64_to_csize(%n: I64) -> CSize
    block entry():
        %r: CSize = trunc<I64, CSize>(%n)
        return(%r)
```

`@target` and `@feature` are the **only** mechanisms for build-dependent code. C ABI aliases are resolved by the
frontend and don't need annotations where they're used. Only declarations whose IR-level contents differ between
builds need them.

---

## Combining Attributes

```tessera
@[external("c"), symbol("printf"), variadic, nounwind]
routine c_printf(#fmt: Ptr<I8>) -> I32

@[external("llvm"), template("call void @llvm.trap()"), noreturn]
routine trap() -> Void
```

---

## Summary

| Category | Attributes                                                              |
|----------|-------------------------------------------------------------------------|
| ABI      | `@callconv`, `@variadic`, `@zeroext`, `@signext`, `@aligned`, `@llvm`   |
| Behavior | `@noreturn`, `@nounwind`, `@pure`, `@readonly`, `@inline`               |
| External | `@external`, `@symbol`, `@template`, `@export`                          |
| Target   | `@target`, `@feature`                                                   |
