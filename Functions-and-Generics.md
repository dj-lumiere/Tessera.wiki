# Functions and Generics

---

## Function Definition

### Free Function

```disl
routine name<T1, T2>(%arg: T1, #arg: Ptr<T2>) -> ReturnType
    block entry():
        ; ...
        return(...)
```

```disl
routine add(%a: I32, %b: I32) -> I32
    block entry():
        %result: I32 = %a + %b
        return(%result)

routine identity<T>(%x: T) -> T
    require T: typename
    block entry():
        return(%x)
```

### Type-Associated Routine (namespace)

```disl
struct List<T>
    data: Ptr<T>
    length: I64
    capacity: I64
    alloc: Ptr<Allocator>

; namespace: List<T>.new
routine List<T>.new(#alloc: Ptr<Allocator>) -> List<T>
    block entry():
        ; ...

; Self = List<T> (type substitution)
routine List<T>.push(#self: Ptr<Self>, %val: T, #alloc: Ptr<Allocator>) -> Void
    block entry():
        ; ...

routine List<T>.length(%self: Self) -> I64
    block entry():
        return(%self.length)
```

**Rules:**

- `Type<T>.method` namespace
- `Self` keyword — substitutes for the current type
- First argument `#self: Ptr<Self>` or `%self: Self` enables method call sugar
- Static dispatch (compile-time resolution)
- No inheritance, no encapsulation, no virtual dispatch
- Generic parameters inherited from the type — no `require` needed

---

## Function Calls

### Free Function

```disl
%result: I32 = add(%a, %b)

; explicit generic
%r: I64 = identity<I64>(%x)

; inferred generic
%r: I64 = identity(%x)
```

### Type-Associated (explicit namespace)

```disl
%list: List<I32> = List<I32>.new(#alloc)
List<I32>.push(#list, 42, #alloc)
%len: I64 = List<I32>.length(%list)
```

### Method Call Sugar

```disl
; #obj.method(args) → Type.method(#obj, args)
List<I32>.push(#list, 42, #alloc)
; equivalent:
#list.push(42, #alloc)

; %obj.method(args) → Type.method(%obj, args)
%len: I64 = %list.length()
```

- Type inferred from `#obj` or `%obj`
- Compile-time resolution (static dispatch)
- Simply a shorthand — identical semantics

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
; free function — require needed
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
routine List<T>.push(#self: Ptr<Self>, %val: T, #alloc: Ptr<Allocator>) -> Void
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
        %p: Pair<A, B> = Pair<A, B> { first = %a, second = %b }
        return(%p)
```

---

## Concept Constraints

Compile-time contracts — not a runtime interface, no vtable.

```disl
concept Equal<T, Ops>
    routine Ops.equal(%a: T, %b: T) -> Bool

concept Compare<T, Ops>
    routine Ops.compare(%a: T, %b: T) -> I32

concept Hash<T, Ops>
    routine Ops.hash(%val: T) -> I64

concept Iterator<T, Iter>
    routine Iter.next(#iter: Ptr<Iter>) -> Option<T>
```

### Concept Usage

```disl
; Ops must satisfy Compare<T, Ops>
routine sort<T, Ops>(#arr: Ptr<T>, %len: I64) -> Void
    require Compare<T, Ops>
    block entry():
        ; ... uses Ops.compare
```

**Concept Rules:**

- Satisfaction is structural — having the required routines is sufficient
- No `impl` blocks — no opt-in
- Compile-time only, zero runtime overhead

---

## External Functions (FFI)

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
@[external("llvm"), symbol("icmp slt")]
routine slt<T>(%a: T, %b: T) -> Bool
    require T: typename

@[external("llvm"), symbol("llvm.ctpop")]
routine popcount<T>(%x: T) -> T
    require T: typename
```

### Template Substitution

For intrinsics that need inline IR snippets:

```disl
@[external("llvm"), template("{result} = sext {T1} {x} to {T2}")]
routine sext<T1, T2>(%x: T1) -> T2
    require T1: typename
    require T2: typename
```

**Template variables:**

- `{result}` — output value name
- `{T}`, `{T1}`, `{T2}` — generic type parameters
- `{x}`, `{a}`, `{b}` — argument names

### Variadic Functions

```disl
@[external("c"), callconv("c"), symbol("printf"), variadic]
routine c_printf_va(#fmt: Ptr<I8>) -> I32
```

---

## Calling Convention

```disl
@callconv("c")      ; C ABI (default)
@callconv("fast")   ; LLVM fastcc
@callconv("cold")   ; rarely-called function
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
        return(%x * 2)
```

`@export` adds a plain symbol alias (callable as `my_func` from C):

```llvm
define I32 @"_D.my_func"(I32 %x) { ... }
@my_func = alias I32 (I32), Ptr @"_D.my_func"
```

---

## Self

`Self` substitutes for the type in whose namespace the type-associated routine is defined.

```disl
routine BTreeMap<K, V>.insert(#self: Ptr<Self>, ...) -> Void
; Self = BTreeMap<K, V>
; #self: Ptr<BTreeMap<K, V>>
```

---

## Pattern: Manual Vtable

No virtual dispatch means dynamic dispatch requires a struct + Callable.

```disl
struct Animal
    speak_fn: Callable<@callconv("c"), (Ptr<Void>,), Void>
    state: Ptr<Void>

routine Animal.speak(#self: Ptr<Self>) -> Void
    block entry():
        #self.speak_fn(#self.state)
        return()

routine make_dog() -> Animal
    block entry():
        %dog: Animal = Animal { speak_fn = dog_speak, state = null }
        return(%dog)
```
