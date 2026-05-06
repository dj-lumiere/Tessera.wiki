# Routines and Generics

---

## Routine Definition

### Free Routine

```disl
routine name<T1, T2>(%arg: T1, #arg: Ptr<T2>) -> ReturnType
    block entry():
        ; ...
        return(...)
```

```disl
routine add(%a: I32, %b: I32) -> I32
    block entry():
        %result: I32 = %a.add(%b)
        return(%result)

routine identity<T>(%x: T) -> T
require T: typename
    block entry():
        return(%x)
```

### Type-Associated Routine (namespace)

Type-associated routines live under a type's namespace. Whether the first parameter is `self` determines the calling style:

| First parameter       | Kind             | Called as                  |
|-----------------------|------------------|----------------------------|
| `%self: T`            | member routine   | `%val.method(args)`        |
| `#self: Ptr<T>`       | member routine   | `#ptr.method(args)`        |
| *(none / no self)*    | typewise routine | `Type.method(args)`        |

**Member routines** dispatch off a receiver — the compiler resolves the type from the sigil and routes the call:

```disl
routine List<T>.push(#self: Ptr<List<T>>, %val: T, #alloc: Ptr<Allocator>) -> Void
    block entry():
        ; ...

routine List<T>.length(%self: List<T>) -> I64
    block entry():
        return(%self.length)

; called via receiver
#list.push(42, #alloc)     ; #self dispatch
%len: I64 = %list.length() ; %self dispatch
```

**Typewise routines** have no receiver — they are factory or identity operations that belong to the type but do not operate on an instance. Called with an explicit type namespace:

```disl
routine List<T>.new(#alloc: Ptr<Allocator>) -> List<T>
    block entry():
        ; ...

routine I64.identity() -> I64
    block entry():
        return(0)

; called via type namespace
%list: List<I32> = List<I32>.new(#alloc)
%zero: I64 = I64.identity()
```

In generic code, the type parameter itself is used as the namespace:

```disl
%id: T = T.identity()   ; resolves to the concrete type at monomorphization
```

**Rules:**

- `Type<T>.method` namespace
- `self` in the first parameter position (either `%self: T` or `#self: Ptr<T>`) enables method call sugar
- No `self` → typewise routine, always called as `Type.method(...)`
- Static dispatch (compile-time resolution)
- No inheritance, no encapsulation, no virtual dispatch
- Generic parameters inherited from the type — no `require` needed

### `Self` type alias

Inside a type-associated routine, `Self` is a compile-time alias for the owning type with all its parameters filled in. It is purely a shorthand — it desugars to the concrete type at compile time.

```disl
; without Self — verbose with generics
routine List<T>.new(#alloc: Ptr<Allocator>) -> List<T>
    block entry():
        %list: List<T> = List<T> { data: null, length: 0, ... }
        return(%list)

; with Self — cleaner
routine List<T>.new(#alloc: Ptr<Allocator>) -> Self
    block entry():
        %list: Self = Self { data: null, length: 0, ... }
        return(%list)
```

`Self` is valid in:
- The return type
- Parameter types (e.g. `#self: Ptr<Self>`)
- Value bindings and struct literals in the body

```disl
routine List<T>.push(#self: Ptr<Self>, %val: T) -> Void
```

---

## Routine Calls

### Free Routine

```disl
%result: I32 = add(%a, %b)

; explicit generic
%r: I64 = identity<I64>(%x)

; inferred generic
%r: I64 = identity(%x)
```

### Typewise (explicit namespace)

Typewise routines (no `self`) are always called with the explicit type namespace:

```disl
%list: List<I32> = List<I32>.new(#alloc)   ; typewise — no receiver
%zero: I64 = I64.identity()                ; typewise — no receiver
%id: T = T.identity()                      ; typewise in generic context
```

### Member (method call sugar)

Member routines (have `self`) support method call syntax. The type is resolved from the receiver's known SSA type — no overloading, purely type-directed lookup:

```disl
; pointer receiver: #obj.method(args) → Type.method(#obj, args)
#list.push(42, #alloc)          ; List<I32>.push(#list, 42, #alloc)

; value receiver: %obj.method(args) → Type.method(%obj, args)
%lt: Bool = %a.slt(%b)          ; I32.slt(%a, %b)
%len: I64 = %list.length()      ; List<I32>.length(%list)
```

The benefit is left-to-right readability — subject, then verb, then arguments — which matches natural reading order better than the free-routine form:

```disl
%lt: Bool = %self.slt(%other)        ; reads: self is-less-than other
%lt: Bool = slt<I32>(%self, %other)  ; reads: less-than of self and other
```

**Chaining is not possible.** SSA requires every intermediate result to be named, so consecutive method calls must be written as separate assignments:

```disl
; not valid — intermediate has no SSA name
%v: I64 = %wide.trunc<I32>().zext<I64>()

; correct
%narrow: I32 = %wide.trunc<I32>()
%v: I64 = %narrow.zext<I64>()
```

- Compile-time resolution — static dispatch, no vtable
- Identical semantics to the explicit namespace form

---

## Generics

### Generic Parameter Declaration

Generic parameters declare their kind with `require`. Placed at the top of a `routine` or `struct` body (before the
first `block`).

| Declaration form      | Meaning                                             |
|-----------------------|-----------------------------------------------------|
| `require T: typename` | T is an arbitrary type parameter                    |
| `require N: I64`      | N is an I64 value parameter (compile-time constant) |

```disl
; free routine — require needed
routine alloc<T>(#alloc: Ptr<Allocator>, %count: I64) -> Ptr<T>
require T: typename
    block entry():
        ; ...

; struct — require needed
struct Array<T, N>
require T: typename
    require N: I64
    ; ...

; type-associated routine — inherits parameters from type, no require needed
routine List<T>.push(#self: Ptr<List<T>>, %val: T, #alloc: Ptr<Allocator>) -> Void
    block entry():
        ; ...
```

### Type Parameters

```disl
routine swap<T>(#a: Ptr<T>, #b: Ptr<T>) -> Void
require T: typename
    block entry():
        %va: T := #a
        %vb: T := #b
        #a = %vb
        #b = %va
        return()

struct Stack<T>
require T: typename
    data: Ptr<T>
    top: I64
```

### Monomorphization

```disl
swap<I32>(#x, #y)    ; generates swap_i32 instance
swap<F64>(#p, #q)    ; generates swap_f64 instance
```

- Concrete type versions generated at compile time
- No runtime cost (no vtable, no boxing)
- Code size may increase

### Multiple Type Parameters

```disl
struct Pair<A, B>
    require A: typename
    require B: typename
    first: A
    second: B

; type-associated routine — inherits A, B from Pair<A, B>, no require needed
routine Pair<A, B>.new(%a: A, %b: B) -> Pair<A, B>
    block entry():
        %p: Pair<A, B> = Pair<A, B> { first: %a, second: %b }
        return(%p)
```

---

## Concept Constraints

Compile-time contracts — not a runtime interface, no vtable.

```disl
concept Equal<T>
    routine Ops.equal(%a: T, %b: T) -> Bool

concept Compare<T>
    routine Ops.compare(%a: T, %b: T) -> I32

concept Hash<T>
    routine Ops.hash(%val: T) -> I64

concept Iterator<T, Iter>
    routine Iter.next(#iter: Ptr<Iter>) -> Option<T>
```

### Concept Usage

```disl
routine sort<T>(#arr: Ptr<T>, %len: I64) -> Void
    require Compare<T>
    block entry():
        ; ... uses Ops.compare
```

**Concept Rules:**

- Satisfaction is structural — having the required routines is sufficient
- No `impl` blocks — no opt-in
- Compile-time only, zero runtime overhead

---

## External Routines (FFI)

### C FFI

```disl
@[external("c"), callconv("c"), symbol("malloc")]
routine c_malloc(%size: I64) -> Ptr<Void>

@[external("c"), callconv("c"), symbol("free")]
routine c_free(#ptr: Ptr<Void>) -> Void

@[external("c"), callconv("c"), symbol("printf")]
routine c_printf(#fmt: Ptr<I8>, %x: I64) -> I32
```

### LLVM Intrinsic

```disl
@[external("llvm"), template("{result} = icmp slt {T} {%a}, {%b}")]
routine slt<T>(%a: T, %b: T) -> Bool
require T: typename

@[external("llvm"), template("{result} = call {T} @llvm.ctpop.{T}({T} {%val})")]
routine popcount<T>(%val: T) -> T
require T: typename
```

### Template Substitution

For intrinsics that need inline IR snippets:

```disl
@[external("llvm"), template("{result} = sext {T1} {%x} to {T2}")]
routine sext<T1, T2>(%x: T1) -> T2
    require T1: typename
    require T2: typename
```

**Template variables:**

- `{result}` — output value name
- `{T}`, `{T1}`, `{T2}` — generic type parameters
- `{%x}`, `{%a}`, `{%b}` — argument names with sigils

### Variadic Routines

```disl
@[external("c"), callconv("c"), symbol("printf"), variadic]
routine c_printf_va(#fmt: Ptr<I8>) -> I32
```

---

## Calling Convention

```disl
@callconv("c")      ; C ABI (default)
@callconv("fast")   ; LLVM fastcc
@callconv("cold")   ; rarely-called routine
```

String-based — passed directly to LLVM.

---

## Symbol Names (Mangling)

Disl uses LLVM IR's quoted identifiers to preserve source names as symbols without complex mangling.

```
source name:        List<I32>.push
LLVM IR symbol:     @"_D.List<I32>.push"
object file symbol: _D.List<I32>.push
```

- Prefix `_D.` identifies Disl symbols
- Source name preserved — no demangling tool needed
- Profiler/debugger output is immediately readable

### C-compatible Export

```disl
@[export("my_func")]
routine my_func(%x: I32) -> I32
    block entry():
        %r: I32 = %x.mul(2)
        return(%r)
```

`@export` adds a plain symbol alias (callable as `my_func` from C):

```llvm
define I32 @"_D.my_func"(I32 %x) { ... }
@my_func = alias I32 (I32), Ptr @"_D.my_func"
```

---

## Pattern: Manual Vtable

No virtual dispatch means dynamic dispatch requires a struct + Callable.

```disl
struct Animal
    speak_fn: Callable<@callconv("c"), (Ptr<Void>,), Void>
    state: Ptr<Void>

routine Animal.speak(#self: Ptr<Animal>) -> Void
    block entry():
        #self.speak_fn(#self.state)
        return()

routine make_dog() -> Animal
    block entry():
        %dog: Animal = Animal { speak_fn: dog_speak, state: null }
        return(%dog)
```
