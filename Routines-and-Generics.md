# Routines and Generics

---

## Routine Definition

### Free Routine

```tessera
routine name<T1, T2>(%arg: T1, %arg: Ptr<T2>) -> ReturnType
require T1: typename, T2: typename
    block entry():
        // ...
        return(...)
```

```tessera
routine add(%a: S32, %b: S32) -> S32
    block entry():
        %result : S32 = %a.add(%b)
        return(%result)

routine identity<T>(%x: T) -> T
require T: typename
    block entry():
        return(%x)
```

Parameters are values, so each is written with `%`, pointers included.

### Type-Associated Routine (namespace)

A type-associated routine lives in a type's namespace (`Type.name`). Whether its first parameter is `self`
determines how it's called:

| First parameter        | Kind             | Called as                  |
|------------------------|------------------|----------------------------|
| `%self: Self`          | member routine   | `%val.method(args)`        |
| `%self: Ptr<Self>`     | member routine   | `%ptr.method(args)`        |
| *(no `self`)*          | typewise routine | `Type.method(args)`        |

**Member routines** dispatch off a receiver:

```tessera
routine List<T>.push(%self: Ptr<Self>, %value: T) -> Void
require T: typename
    block entry():
        // ...

routine String.eq(%self: Self, %other: Self) -> Bool
    block entry():
        // ...

%list.push(42)  // %self dispatch
%same : Bool = %s.eq(%t)  // %self dispatch
```

**Typewise routines** have no receiver. They are factories or constants that belong to the type but don't operate
on an instance. Call them through the type's namespace:

```tessera
routine List<T>.construct(%alloc: Ptr<Allocator>) -> Self
require T: typename
    block entry():
        // ...

%list : List<S32>   = List<S32>.construct(%alloc)
%none : Option<S64> = Option<S64>.Absent
```

Where the type is already known from where the value goes, a leading `.` leaves it out: the owner is the binding's
type, the parameter's, the block parameter's, or the routine's return type.

```tessera
%list : List<S32>   = .construct(%alloc)
%none : Option<S64> = .Absent
branch %hit ? return(.Present(%index)) : return(.Absent)
```

Only typewise routines can be called this way (`.is_present()` is an error), and only where a type is expected: as a
statement, or at the head of a chain (`.from_bits(%b).shr(1)`), there's no owner, so write the type.

In generic code, the type parameter itself is the namespace:

```tessera
%id : T = .identity()  // resolved to the concrete type at monomorphization
```

A member routine can also be called in the explicit namespace form, passing the receiver as the first argument.
The stdlib uses this when the receiver type is a generic parameter:

```tessera
%hk : U64 = K.hash(%k)  // same as %k.hash()
```

**Rules:**

- The namespace is `Type<Params>.method`.
- Dispatch is static and resolved at compile time. There's no inheritance or virtual dispatch.
- Any file may add routines to a type declared elsewhere (`routine U64.double(%self: Self) -> Self` in a program), as
  long as the type isn't `private`. An added routine can't reuse a name the type already has, and it sees only the
  type's public fields. See [Modules](Modules#routines-on-a-type-from-another-module).
- Generic types' routines carry their own `require` clause. See [Type System → require](Type-System#require-generic-parameter-declaration).

### `Self` Type Alias

Inside a type-associated routine, `Self` is the owning type with all its parameters filled in:

```tessera
/// without Self
routine List<T>.construct(%alloc: Ptr<Allocator>) -> List<T>

/// with Self
routine List<T>.construct(%alloc: Ptr<Allocator>) -> Self
```

`Self` is valid in the return type, in parameter types (`%self: Ptr<Self>`), and in bindings and record literals in
the body.

---

## Routine Calls

### Free Routine

```tessera
%result : S32 = add(%a, %b)

// explicit generic
%r : S64 = identity<S64>(%x)

// inferred generic
%r : S64 = identity(%x)
```

A literal takes its type from what expects it, so a bare literal can't bind a type parameter:
`represent_with(%out, 42, %spec)` is an error ("type parameter 'T' could not be inferred"). Bind it first
(`%n: S64 = 42`) and pass `%n`. Literals have no default type (Rust would pick `i32`), because a literal's type always
comes from something written.

### Method Call Resolution

A method call is resolved from the receiver's static type. There's no overloading; the lookup is purely
type-directed:

| Receiver            | Looks up                     | Needs first parameter |
|---------------------|------------------------------|-----------------------|
| `%v.m(args)`, `%v: T` | `T.m(%v, args)`            | `%self: Self`         |
| `%p.m(args)`, `%p: Ptr<T>` | `T.m(%p, args)`       | `%self: Ptr<Self>`    |
| `%p.m(args)`, `%p: Ptr<T>` | `Ptr<T>.m(%p, args)`  | `%self: Self` (pointer's own routines: `is_null`, `cast`, …) |

The receiver's type must match the kind of `self`. There's no implicit load or address-of: to call a
`%self: Ptr<Self>` routine on a value, put the value in memory first:

```tessera
%list_val : List<S32> = .construct(%alloc)
claim %list : Ptr<List<S32>>
%list.store(%list_val)
%len : U64 = %list.length()
```

Method calls read left to right (subject, verb, arguments), which follows natural reading order more closely than
the free-routine form:

```tessera
%lt : Bool = %self.lt(%other)  // reads: self is-less-than other
%lt : Bool = slt<S32>(%self, %other)  // reads: less-than of self and other
```

### Chaining and Nesting

Calls may be chained, and calls may be nested as arguments:

```tessera
%is_right : Bool = %node.bitand(1).ne(0)
%narrow   : S32  = %wide.trunc<S32>()
c_write(1, %newline, u64_to_csize(1))
```

Loads never appear inside an expression. For readability guidance, see
[Style Guide](Style-Guide#chaining-and-inlining).

### Recursion

A routine may call itself, directly or through other routines and `Callable`s. Each call has its own parameters and
its own `claim` slots: a slot is defined by its lifetime, the routine call, not by where it lives (see
[Memory Model → Slots](Memory-Model#slots-claim)).

Tail recursion, where the routine returns the recursive call's result unchanged, is written as a loop in the first
place: a block with parameters that jumps back to itself.

```tessera
routine gcd(%x: S64, %y: S64) -> S64
    block entry():
        jump loop(%x, %y)

    block loop(%a: S64, %b: S64):
        branch %b.eq(0) ? return(%a) : loop(%b, %a.rem(%b))
```

Recursion whose pending work folds into one value becomes a loop too, with that value as an accumulator parameter.
`fact(n)` is `n * fact(n - 1)`: the multiplications waiting on the recursive calls collapse into one running product.

```tessera
routine factorial(%n: U64) -> U64
    block entry():
        jump loop(%n, 1)

    block loop(%i: U64, %acc: U64):
        branch %i.le(1) ? return(%acc) : loop(%i.sub(1), %acc.mul(%i))
```

Other recursion can't be turned into blocks and jumps, by hand or by inlining: Fibonacci's two calls, tree walks,
recursive-descent parsing. Each pending call has to remember where to return and its own values, and how many are
pending depends on the input, so that memory is a stack: the call stack, or one the routine keeps itself. The sorted
collections' iterators do the second: they hold the path from the root in an inline array instead of recursing
(`stdlib/collection/SortedDictIter.tess`).

---

## Generics

### Generic Parameter Declaration

| Declaration form      | Meaning                                             |
|-----------------------|-----------------------------------------------------|
| `require T: typename` | T is an arbitrary type parameter                    |
| `require N: U64`      | N is a U64 value parameter (compile-time constant) |
| `require Compare<T>`  | T must conform to `Compare` (combined in one clause: `require T: typename, Compare<T>`) |

```tessera
routine swap<T>(%a: Ptr<T>, %b: Ptr<T>) -> Void
require T: typename
    block entry():
        %va : T = %a.load()
        %vb : T = %b.load()
        %a.store(%vb)
        %b.store(%va)
        return()

record Array<T, N>
require T: typename, N: U64

routine sort_insertion<T>(%data: Ptr<T>, %lo: U64, %hi: U64) -> Void
require T: typename, Compare<T>
```

### Monomorphization

```tessera
swap<S32>(%x, %y)  // instantiates @"_D.swap<S32>"
swap<F64>(%p, %q)  // instantiates @"_D.swap<F64>"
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
    routine Self.compare(%a: Self, %b: Self) -> S32

record S64
conform Equal<S64>, Compare<S64>, Hash<S64>

routine sort_insertion<T>(%data: Ptr<T>, %lo: U64, %hi: U64) -> Void
require T: typename, Compare<T>
```

The full definition (declaration syntax, conditional conformance, refinement, and the stdlib's concepts) is in
[Algorithms and Concepts](Algorithms-and-Concepts).

---

## External Routines (FFI)

An external routine is declared without a body and carries `@external`.

### C

```tessera
@[external("c"), symbol("malloc")]
routine c_malloc(%size: CSize) -> Addr

@[external("c"), symbol("free")]
routine c_free(%ptr: Addr) -> Void

@[external("c"), symbol("write")]
routine c_write(%fd: CInt, %buf: Ptr<Byte>, %count: CSize) -> CSize
```

Use [C ABI aliases](Type-System#c-abi-aliases) (`CInt`, `CSize`, …) for C types whose width depends on the target.

### Variadic C Routines

```tessera
@[external("c"), symbol("printf"), variadic]
routine c_printf(%fmt: Ptr<Byte>) -> S32
```

Arguments after the declared ones get C's default promotions. Always bind a variadic C routine with `@variadic`,
never with a fixed-arity signature such as `routine c_printf_f(%fmt: Ptr<Byte>, %x: F64) -> S32`. A variadic call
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
| `{%val}`, `{%a}`         | arguments, by name with `%`       |

---

## Calling Convention

```tessera
@callconv("c")  // C ABI
@callconv("fast")  // LLVM fastcc
@callconv("cold")  // rarely-called routine
```

`@external("c")` routines use `"c"` without it. A Tessera routine used as a C callback (for example `heap_alloc_fn` in an
`Allocator`) needs `@callconv("c")`.

---

## Symbol Names (Mangling)

Tessera uses LLVM IR's quoted identifiers, so source names become symbols without complex mangling.

```
source name:        List<S32>.push
LLVM IR symbol:     @"_D.List<S32>.push"
object file symbol: _D.List<S32>.push
```

- The `_D.` prefix identifies Tessera symbols.
- The source name is preserved, so no demangling tool is needed.
- Profiler and debugger output is readable as-is.

### C-compatible Export

```tessera
@[export("my_func")]
routine my_func(%x: S32) -> S32
    block entry():
        %r : S32 = %x.mul(2)
        return(%r)
```

`@export` adds a plain symbol alias, so C can call the routine as `my_func`:

```llvm
define i32 @"_D.my_func"(i32 %x) { ... }
@my_func = alias i32 (i32), ptr @"_D.my_func"
```

---

## Pattern: Manual Vtable

Without virtual dispatch, dynamic dispatch is a record of `Callable`s plus an opaque state pointer. The stdlib
`Allocator` is exactly this.

```tessera
record Animal
    speak_fn : Callable<@callconv("c"), (Addr,), Void>
    state    : Addr

@callconv("c")
routine dog_speak(%state: Addr) -> Void
    block entry():
        // ...
        return()

routine make_dog() -> Animal
    block entry():
        %dog : Animal = Animal { speak_fn: dog_speak, state: null }
        return(%dog)

routine Animal.speak(%self: Ptr<Self>) -> Void
    block entry():
        %speak_fn : Callable<@callconv("c"), (Addr,), Void> = %self.speak_fn.load()
        %state    : Addr                                    = %self.state.load()
        %speak_fn.call(%state)  // an indirect call
        return()
```

A `Callable` value is called with `.call(args)`. One stored in memory is loaded first, like any other value:
`%obj.speak_fn(args)` is an error, because it would read the field without a `.load()`. The two steps keep both costs
visible: the load of the function pointer and the indirect call.
