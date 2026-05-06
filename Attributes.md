# Attributes

Attributes start with the `@` sigil and attach metadata to routines, structs, and arguments.

---

## Syntax

```disl
@name                    ; standalone
@name(arg)               ; with argument
@[a, b, c]               ; multiple grouped
@[a(x), b, c(y)]         ; grouped with arguments
```

---

## ABI Attributes

### `@callconv`

Calling convention — string passed directly to LLVM.

```disl
@callconv("c")      ; C ABI (default)
@callconv("fast")   ; LLVM fastcc
@callconv("cold")   ; rarely called
```

```disl
@[external("c"), callconv("c"), symbol("malloc")]
routine c_malloc(%size: I64) -> Ptr<Void>
```

### `@variadic`

Variadic routine (C printf style).

```disl
@[external("c"), callconv("c"), symbol("printf"), variadic]
routine c_printf(#fmt: Ptr<I8>) -> I32
```

### `@zeroext` / `@signext`

Argument extension mode.

```disl
routine foo(@zeroext %x: I8) -> Void
routine bar(@signext %y: I16) -> Void
```

### `@aligned`

Alignment specification.

```disl
@aligned(16)
struct SimdVec
    data: Array<F32, 4>
```

With a const:

```disl
const MY_ALIGN: I64 = 32
@aligned(MY_ALIGN)
struct AlignedBuffer
    data: Array<I8, 64>
```

---

## Behavioral Attributes

### `@noreturn`

Marks a routine that never returns.
Routines with this attribute can be used as inline targets in `branch`, `select`, and `switch`.

```disl
@noreturn
routine trap() -> Void

@noreturn
routine exit(%code: I32) -> Void
```

```disl
; usable as inline target because @noreturn
branch %valid ? process() : trap()
select:
    %is_fatal -> trap()
    _ -> recover()
```

### `@nounwind`

Routine does not throw exceptions (LLVM `nounwind` attribute).

```disl
@nounwind
routine safe_add(%a: I32, %b: I32) -> I32
    block entry():
        %r: I32 = %a.add(%b)
        return(%r)
```

### `@pure`

No side effects, same arguments always produce the same result (optimizer hint).

```disl
@pure
routine hash_value(%x: I32) -> I64
```

### `@readonly`

Reads memory but does not write.

```disl
@readonly
routine string_length(#str: Ptr<I8>) -> I64
```

### `@inline`

Inlining hint.

```disl
@inline
routine min(%a: I32, %b: I32) -> I32
    block entry():
        %lt: Bool = %a.slt(%b)
        return(%lt ? %a : %b)
```

---

## External Attributes

### `@external`

Declares a routine with an external implementation.

```disl
@external("c")     ; C library function
@external("llvm")  ; LLVM intrinsic
```

### `@symbol`

Specifies the exact symbol name (for C linking or LLVM intrinsics).

```disl
@[external("c"), symbol("malloc")]
routine c_malloc(%size: I64) -> Ptr<Void>
```

### `@template`

LLVM IR code template — substituted with generic arguments.

```disl
@[external("llvm"), template("{result} = sext {T1} {%x} to {T2}")]
routine sext<T1, T2>(%x: T1) -> T2

@[external("llvm"), template("{result} = call {T} @llvm.ctpop.{T}({T} {%val})")]
routine popcount<T>(%val: T) -> T
```

**Template variables:**

| Variable                  | Meaning                      |
|---------------------------|------------------------------|
| `{result}`                | output value name            |
| `{T}`, `{T1}`, `{T2}`    | generic type parameters      |
| `{%x}`, `{%a}`, `{%b}`   | argument names with sigils   |

### `@export`

Adds a plain symbol alias so C can call the routine.

```disl
@[export("my_api_function")]
routine my_api_function(%x: I32) -> I32
    block entry():
        %r: I32 = %x.mul(2)
        return(%r)
```

Generated LLVM IR:

```llvm
define I32 @"_D.my_api_function"(I32 %x) { ... }
@my_api_function = alias I32 (I32), Ptr @"_D.my_api_function"
```

---

## Target Selection

### `@target`

Selects a routine, struct, or declaration for inclusion only when the build target matches the predicate. Non-matching definitions are dropped before IR emission — the IR contains exactly one resolved version per overload set.

```disl
@target(size: 64)
@target(size: 32)
@target(os: "windows")
@target(os: "linux")
@target(arch: "x86_64")
@target(arch: "aarch64")
```

**Predicate keys:**

| Key    | Values                                              |
|--------|-----------------------------------------------------|
| `size` | `32`, `64` — pointer / `CSize` width in bits        |
| `os`   | `"linux"`, `"windows"`, `"macos"`, etc.             |
| `arch` | `"x86_64"`, `"aarch64"`, `"i386"`, etc.             |

Multiple definitions of the same routine may coexist if each is annotated with a `@target` predicate; the frontend picks exactly one based on the build target. Attempting to call into a target that has no matching definition is a compile error.

```disl
; Pick the right LLVM op per target.  CSize is I64 on 64-bit (no-op bitcast)
; and I32 on 32-bit (truncation).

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

`@target` is the **only** mechanism for target-conditional code. C ABI aliases (`CSize`, `CLong`, etc.) are resolved by the frontend and do not require `@target` at their use sites — only routines whose IR-level operations differ between targets need annotation.

---

## Combining Attributes

```disl
@[external("c"), callconv("c"), symbol("printf"), variadic, nounwind]
routine c_printf(#fmt: Ptr<I8>) -> I32

@[external("llvm"), template("{result} = sext {T1} {%x} to {T2}"), pure, inline]
routine sext<T1, T2>(%x: T1) -> T2
```

---

## Summary

| Category | Attributes                                                   |
|----------|--------------------------------------------------------------|
| ABI      | `@callconv`, `@variadic`, `@zeroext`, `@signext`, `@aligned` |
| Behavior | `@noreturn`, `@nounwind`, `@pure`, `@readonly`, `@inline`    |
| External | `@external`, `@symbol`, `@template`, `@export`               |
| Target   | `@target`                                                    |
