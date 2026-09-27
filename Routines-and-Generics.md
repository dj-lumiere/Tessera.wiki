# Routines and Generics

---

## Routine Definition

### Free Routine

```tessera
routine name<T1, T2>(%arg: T1, #arg: Ptr<T2>) -> ReturnType
require T1: typename, T2: typename
    block entry():
        ; ...
        return(...)
```

```tessera
routine add(%a: I32, %b: I32) -> I32
    block entry():
        %result: I32 = %a.add(%b)
        return(%result)

routine identity<T>(%x: T) -> T
require T: typename
    block entry():
        return(%x)
```

Parameters follow the sigil rule: `#` for `Ptr` types, `%` for everything else.

### Type-Associated Routine (namespace)

A type-associated routine lives in a type's namespace (`Type.name`). Whether its first parameter is `self`
determines how it's called:

| First parameter        | Kind             | Called as                  |
|------------------------|------------------|----------------------------|
| `%self: Self`          | member routine   | `%val.method(args)`        |
| `#self: Ptr<Self>`     | member routine   | `#ptr.method(args)`        |
| *(no `self`)*          | typewise routine | `Type.method(args)`        |

**Member routines** dispatch off a receiver:

```tessera
routine List<T>.push(#self: Ptr<Self>, %value: T) -> Void
require T: typename
    block entry():
        ; ...

routine String.eq(%self: Self, %other: Self) -> Bool
    block entry():
        ; ...

#list.push(42)                 ; #self dispatch
%same: Bool = %s.eq(%t)        ; %self dispatch
```

**Typewise routines** have no receiver. They are factories or constants that belong to the type but don't operate
on an instance. Call them through the type's namespace:

```tessera
routine List<T>.new(#alloc: Ptr<Allocator>) -> Self
require T: typename
    block entry():
        ; ...

%list: List<I32> = List<I32>.new(#alloc)
%none: Option<I64> = Option<I64>.none()
```

In generic code, the type parameter itself is the namespace:

```tessera
%id: T = T.identity()          ; resolved to the concrete type at monomorphization
```

A member routine can also be called in the explicit namespace form, passing the receiver as the first argument.
The stdlib uses this when the receiver type is a generic parameter:

```tessera
%hk: I64 = K.hash(%k)          ; same as %k.hash()
```

**Rules:**

- The namespace is `Type<Params>.method`.
- Dispatch is static and resolved at compile time. There's no inheritance, encapsulation, or virtual dispatch.
- Generic types' routines carry their own `require` clause. See [Type System → require](Type-System#require-generic-parameter-declaration).

### `Self` Type Alias

Inside a type-associated routine, `Self` is the owning type with all its parameters filled in:

```tessera
; without Self
routine List<T>.new(#alloc: Ptr<Allocator>) -> List<T>

; with Self
routine List<T>.new(#alloc: Ptr<Allocator>) -> Self
```

`Self` is valid in the return type, in parameter types (`#self: Ptr<Self>`), and in bindings and struct literals in
the body.

---

## Routine Calls

### Free Routine

```tessera
%result: I32 = add(%a, %b)

; explicit generic
%r: I64 = identity<I64>(%x)

; inferred generic
%r: I64 = identity(%x)
```

### Method Call Resolution

A method call is resolved from the receiver's static type. There's no overloading; the lookup is purely
type-directed:

| Receiver            | Looks up                     | Needs first parameter |
|---------------------|------------------------------|-----------------------|
| `%v.m(args)`, `%v: T` | `T.m(%v, args)`            | `%self: Self`         |
| `#p.m(args)`, `#p: Ptr<T>` | `T.m(#p, args)`       | `#self: Ptr<Self>`    |
| `#p.m(args)`, `#p: Ptr<T>` | `Ptr<T>.m(#p, args)`  | `#self: Self` (pointer's own routines: `is_null`, `cast`, …) |

The receiver's sigil must match the kind of `self`. There's no implicit load or address-of: to call a
`#self: Ptr<Self>` routine on a value, put the value in memory first:

```tessera
%list_val: List<I32> = List<I32>.new(#alloc)
#list: Ptr<List<I32>> = alloca<List<I32>>([%list_val])
%len: I64 = #list.length()
```

Method calls read left to right (subject, verb, arguments), which follows natural reading order more closely than
the free-routine form:

```tessera
%lt: Bool = %self.slt(%other)        ; reads: self is-less-than other
%lt: Bool = slt<I32>(%self, %other)  ; reads: less-than of self and other
```

### Chaining and Nesting

Pure `%` calls may be chained, and calls may be nested as arguments:

```tessera
%is_right: Bool = %node.bitand(1).ne(0)
%narrow:   I32  = %wide.trunc<I32>()
c_write(1, #newline, i64_to_csize(1))
```

Loads never appear inside an expression. For readability guidance, see
[Style Guide](Style-Guide#chaining-and-inlining).

---

## Generics

### Generic Parameter Declaration

| Declaration form      | Meaning                                             |
|-----------------------|-----------------------------------------------------|
| `require T: typename` | T is an arbitrary type parameter                    |
| `require N: I64`      | N is an I64 value parameter (compile-time constant) |
| `require Compare<T>`  | T must conform to `Compare` (combined in one clause: `require T: typename, Compare<T>`) |

```tessera
routine swap<T>(#a: Ptr<T>, #b: Ptr<T>) -> Void
require T: typename
    block entry():
        %va: T := #a
        %vb: T := #b
        #a = %vb
        #b = %va
        return()

struct Array<T, N>
require T: typename, N: I64

routine sort_insertion<T>(#data: Ptr<T>, %lo: I64, %hi: I64) -> Void
require T: typename, Compare<T>
```

### Monomorphization

```tessera
swap<I32>(#x, #y)    ; instantiates @"_D.swap<I32>"
swap<F64>(#p, #q)    ; instantiates @"_D.swap<F64>"
```

- A concrete version is generated for each instantiation at compile time.
- There's no runtime cost: no vtable and no boxing.
- Code size may grow.

---

## Concepts

Concepts are compile-time contracts: named sets of required routines that a type conforms to explicitly with
`conform`. They are not runtime interfaces and have no vtable.

```tessera
concept Compare<T>
require T: typename
    routine Self.compare(%a: Self, %b: Self) -> I32

struct I64
conform Equal<I64>, Compare<I64>, Hash<I64>

routine sort_insertion<T>(#data: Ptr<T>, %lo: I64, %hi: I64) -> Void
require T: typename, Compare<T>
```

The full definition (declaration syntax, conditional conformance, refinement, and the stdlib's concepts) is in
[Algorithms and Concepts](Algorithms-and-Concepts).

---

## External Routines (FFI)

An external routine is declared without a body and carries `@external`.

### C

```tessera
@[external("c"), callconv("c"), symbol("malloc")]
routine c_malloc(%size: CSize) -> Ptr

@[external("c"), callconv("c"), symbol("free")]
routine c_free(#ptr: Ptr) -> Void

@[external("c"), callconv("c"), symbol("write")]
routine c_write(%fd: CInt, #buf: Ptr<I8>, %count: CSize) -> CSize
```

Use [C ABI aliases](Type-System#c-abi-aliases) (`CInt`, `CSize`, …) for C types whose width depends on the target.

### Variadic C Routines

```tessera
@[external("c"), callconv("c"), symbol("printf"), variadic]
routine c_printf(#fmt: Ptr<I8>) -> I32
```

Arguments after the declared ones get C's default promotions. Always bind a variadic C routine with `@variadic`,
never with a fixed-arity signature such as `routine c_printf_f(#fmt: Ptr<I8>, %x: F64) -> I32`. A variadic call
passes arguments differently: on Windows x64 a double also goes in an integer register, and on x86-64 SysV the
caller sets `%al` to the number of vector registers used. A fixed-arity binding skips both, so printf reads the
wrong register (a playground printed `0.000000` for `3.14` this way).

### LLVM Intrinsics (`@template`)

`@external("llvm")` with a `@template` inlines an IR snippet with the generic types substituted. This is how the
prelude is built:

```tessera
@[external("llvm"), template("{result} = sext {From} {%val} to {To}")]
routine sext<From, To>(%val: From) -> To
require From: typename, To: typename

@[external("llvm"), template("{result} = call {T} @llvm.ctpop.{T}({T} {%val})")]
routine popcount<T>(%val: T) -> T
require T: typename
```

Template variables:

| Variable                 | Meaning                           |
|--------------------------|-----------------------------------|
| `{result}`               | the output SSA name               |
| `{T}`, `{From}`, `{To}`  | generic type parameters, by name  |
| `{%val}`, `{%a}`         | arguments, by name with sigil     |

---

## Calling Convention

```tessera
@callconv("c")      ; C ABI
@callconv("fast")   ; LLVM fastcc
@callconv("cold")   ; rarely-called routine
```

The string is passed directly to LLVM. A Tessera routine used as a C callback (for example `heap_alloc_fn` in an
`Allocator`) needs `@callconv("c")`.

---

## Symbol Names (Mangling)

Tessera uses LLVM IR's quoted identifiers, so source names become symbols without complex mangling.

```
source name:        List<I32>.push
LLVM IR symbol:     @"_D.List<I32>.push"
object file symbol: _D.List<I32>.push
```

- The `_D.` prefix identifies Tessera symbols.
- The source name is preserved, so no demangling tool is needed.
- Profiler and debugger output is readable as-is.

### C-compatible Export

```tessera
@[export("my_func")]
routine my_func(%x: I32) -> I32
    block entry():
        %r: I32 = %x.mul(2)
        return(%r)
```

`@export` adds a plain symbol alias, so C can call the routine as `my_func`:

```llvm
define i32 @"_D.my_func"(i32 %x) { ... }
@my_func = alias i32 (i32), ptr @"_D.my_func"
```

---

## Pattern: Manual Vtable

Without virtual dispatch, dynamic dispatch is a struct of `Callable`s plus an opaque state pointer. The stdlib
`Allocator` is exactly this.

```tessera
struct Animal
    speak_fn: Callable<@callconv("c"), (Ptr,), Void>
    state: Ptr

@callconv("c")
routine dog_speak(#state: Ptr) -> Void
    block entry():
        ; ...
        return()

routine make_dog() -> Animal
    block entry():
        %dog: Animal = Animal { speak_fn: dog_speak, state: null }
        return(%dog)

routine Animal.speak(#self: Ptr<Self>) -> Void
    block entry():
        #state: Ptr := #self.state
        #self.speak_fn(#state)          ; call through the Callable field
        return()
```

`#obj.field(args)` where `field` is a `Callable` calls through the function pointer stored in that field. The call
site makes it visible that this is an indirect call.

> In `stdlib/memory.tess` the state argument is also written inline, as
> `#alloc.alloc_fn(#alloc.state, %size)`. Whether a field read in argument position is an implicit load is an open
> question. See [Roadmap](Roadmap#open-questions).
