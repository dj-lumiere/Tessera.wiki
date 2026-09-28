# Memory Model

Memory in Tessera is completely explicit: no hidden allocation, no automatic deallocation, no implicit copies.

---

## The Rule

| Syntax                        | Meaning               | LLVM IR                         |
|-------------------------------|-----------------------|---------------------------------|
| `%x: T = expr`                | **binding**           | SSA value definition            |
| `#p: Ptr<T> = expr`           | **binding** (pointer) | SSA value definition / GEP      |
| `#p = %v`, `#p.f = %v`, `#p[i] = %v` | **store**      | `getelementptr` + `store`       |
| `%v: T := #p`, `:= #p.f`, `:= #p[i]` | **load**       | `getelementptr` + `load`        |

- **`:=` always reads memory.**
- **`=` never reads memory.** With a type annotation it's a binding; without one (the target is an existing
  pointer, field, or element) it's a store.

```tessera
%v: S32 = 42           // binding
#p = %v                // store — no annotation
%w: S32 := #p          // load
```

A place expression (`#p.field`, `#p[i]`, `#p.field[i]`) on the right of an annotated `=` is its **address**, not
its value:

```tessera
#from: Ptr<Byte>      = #base[%start]    // pointer to element %start (GEP only)
#pay:  Ptr<Payload> = #self.payload    // pointer to a record field (GEP only)
%byte: Byte        := #base[%start]    // the byte itself (GEP + load)
```

On a **value** record, `%s.field` extracts the field. That touches no memory, so it uses `=`:

```tessera
%len:  U64     = %self.length
#data: Ptr<T>  = %self.data           // pointer-typed field of a value record
```

---

## Stack Allocation (alloca)

```tessera
#x:   Ptr<T>           = alloca<T>                     // uninitialized
#x:   Ptr<T>           = alloca<T>([%initial])         // initialized with one value
#arr: Ptr<Array<T, N>> = alloca<Array<T, N>>           // array, uninitialized
#arr: Ptr<Array<T, N>> = alloca<Array<T, N>>([a, b, …]) // array, initialized
```

The initializer is always a bracketed list; a scalar or record slot takes a one-element list:

```tessera
%heap: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>([%heap])

#matrix: Ptr<Array<Array<S32, 3>, 2>> = alloca<Array<Array<S32, 3>, 2>>([[1, 2, 3], [4, 5, 6]])
```

- A mismatch between the element count and the Array size is a compile error.
- `alloca` is **stack-only**. Heap allocation uses the [Allocator pattern](#heap-allocation-allocator-pattern).
- A common idiom is to materialize a record value on the stack to call `#self` methods on it:

  ```tessera
  %list_val: List<S32> = List<S32>.construct(#alloc)
  #list: Ptr<List<S32>> = alloca<List<S32>>([%list_val])
  #list.push(1)
  ```

---

## Field / Index Access

These lower to LLVM `getelementptr`, followed by `load` / `store` when used with `:=` or as a store target.

### Record Fields

```tessera
%px: F32 = %point.x         // value record: extract
%px: F32 := #ptr.x          // pointer: GEP + load
#ptr.x = 3.14               // pointer: GEP + store
#px_ptr: Ptr<F32> = #ptr.x  // pointer: GEP only (field address)
```

### Pointer Index

`#p[i]` addresses the `i`-th `T` from `#p: Ptr<T>`.

```tessera
%elem: S32 := #data[%i]     // load
#data[%i] = %val            // store
%first: S32 := #data[0]     // constant index
#elem_ptr: Ptr<S32> = #data[%i]   // element address
```

### Nested Access

```tessera
%value: S32 := #node.inner.value      // record inside record
%key:   K   := #node.keys[%i]         // Array<K, N> field, indexed in place
%x:     F32 := #points[%i].x          // record inside a pointer-indexed buffer
#points[%i].x = 1.0
```

### Arrays Behind a Pointer

For `#arr: Ptr<Array<T, N>>`, use the bounds-checked `Array` helpers, or convert to an element pointer:

```tessera
%e: S32 = #arr.get(2)                      // Array<S32, 5>.get — traps if out of bounds
#elems: Ptr<S32> = #arr.cast<S32>()        // Ptr<Array<S32, 5>> → Ptr<S32>
%e2: S32 := #elems[2]
```

---

## Heap Allocation (Allocator Pattern)

`alloca` is stack-only. Heap allocation goes through an `Allocator`, a manual vtable of C-ABI callbacks
(`stdlib/memory.tess`):

```tessera
record Allocator
    alloc_fn:   Callable<@callconv("c"), (Addr, CSize), Addr>
    realloc_fn: Callable<@callconv("c"), (Addr, Addr, CSize), Addr>
    free_fn:    Callable<@callconv("c"), (Addr, Addr), Void>
    state: Addr
```

The callbacks are FFI types (`Addr`, `CSize`); user-facing sizes stay `S64`, and the conversion happens once inside
the helpers.

### Default Heap Allocator

```tessera
// backed by libc malloc / realloc / free
%heap: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>([%heap])
```

### Generic Helpers

```tessera
#p: Ptr<T> = alloc<T>(#alloc, %count)          // sizeof<T>() * count bytes (null on failure)
#p: Ptr<T> = realloc<T>(#alloc, #old, %count)  // resize
free<T>(#alloc, #p)                            // release
zero<T>(#p, %count)                            // memset 0
copy<T>(#dst, #src, %count)                    // memcpy (non-overlapping)
```

### Who Holds the Allocator

The allocator is always an explicit argument at the point where ownership begins. This is the core of cost
visibility.

- **Free-standing allocations** take the allocator at every call: `alloc`, `realloc`, `free`, `String.concat`.
- **Collections** take it once, in `new`, store it in the record, and use it for every later growth and for `free`.
  Nothing is passed to `push`, `put`, `free`, and so on:

  ```tessera
  %list_val: List<S32> = List<S32>.construct(#alloc)   // the allocator is recorded here
  #list: Ptr<List<S32>> = alloca<List<S32>>([%list_val])
  #list.push(42)                                  // may grow via the stored allocator
  #list.destruct()                                    // releases via the stored allocator
  ```

---

## Pointer Arithmetic

```tessera
// element-wise: address of element i (preferred)
#next: Ptr<S32> = #p[%i]

// byte-wise: Ptr<T>.offset(%bytes)
#q: Ptr<S32> = #p.offset(8)

// reinterpret
#bytes: Ptr<Byte> = #p.cast<Byte>()
#raw:   Addr     = bitcast<Ptr<S32>, Addr>(#p)
#typed: Ptr<S32> = bitcast<Addr, Ptr<S32>>(#raw)
```

---

## Read-Only Static Data

A [preset array](Type-System#preset-arrays) lives in the binary's read-only data. `K[i]` is a place like `#p[i]`, so
reading it is a load (`%x: S32 := K[%i]`), and the name `K` alone is its address, a `Ptr<Array<T, N>>`. Writing to
it is a compile error.

---

## Memory Copy / Initialization

Prefer the typed helpers `copy<T>` / `zero<T>`. They wrap the libc externs declared in `stdlib/memory.tess`:

```tessera
@[external("c"), symbol("memcpy")]
routine c_memcpy(#dst: Addr, #src: Addr, %size: CSize) -> Void

@[external("c"), symbol("memset")]
routine c_memset(#ptr: Addr, %value: CInt, %size: CSize) -> Void
```

---

## Pattern: Mutable State

Tessera is SSA-based, so there are no mutable variables. Mutable state lives in memory behind a pointer. Because
values don't cross block boundaries implicitly (see [Control Flow → Visibility](Control-Flow#visibility)), pass the
pointer along:

```tessera
block entry():
    #counter: Ptr<S64> = alloca<S64>([0])
    jump update(#counter)

block update(#counter: Ptr<S64>):
    %cur: S64 := #counter
    #counter = %cur.add(1)
    jump ...
```

Loop "variables" that don't need an address are passed as block parameters directly. See
[Control Flow](Control-Flow#loop-patterns).

---

## Reinterpreting Memory (Type Punning)

Memory is bytes. A load of `T` reads the `sizeof<T>()` bytes at its address and interprets them as a `T`, whatever
type wrote them: `#p.cast<U>()` (or `bitcast<Ptr, Ptr<U>>`) followed by a load reads the same bytes as a `U`. The
overlay-union pattern (a record over `Array<Byte, N>` storage read through casts, see
[Examples and Patterns](Examples-and-Patterns)) relies on this. The sizes don't have to match: reading a `U32` out of a
`Byte` buffer is ordinary.

The compiler never emits type-based alias information (LLVM TBAA), which is what makes this sound. Decided
2026-09-28 ([Roadmap](Roadmap#open-questions) #11).

Punning is an explicit escape hatch, and whoever writes the cast takes on its contract. Breaking it is undefined
behavior:

- **Bounds.** The bytes read must lie inside memory the program owns, as for any pointer access. Reading a `U64`
  from a 4-byte object is out of bounds.
- **Valid values.** The bytes must form a valid value of the type read. Integers, `Byte` / `BitsN`, floats, and
  `Ptr<T>` / `Addr` accept every pattern; `Bool` (0 or 1), `Char` (a Unicode scalar value), a choice (a declared member), and
  records containing them don't. To turn raw numbers into those types, use a checked conversion such as
  `U32.to_char()`.
- **Alignment.** The address must be aligned for the type read. Targets differ when it isn't: x86 reads it anyway,
  Cortex-M0 raises a HardFault, and LLVM may assume alignment either way.

Padding bytes inside a record hold whatever the memory held; reading them through a `Byte` view gives an unspecified
value, not undefined behavior. Copying a record by value doesn't necessarily copy its padding, and `zero<T>` sets
everything, padding included, to 0.

Two pointers may always point to the same memory: the compiler doesn't mark parameters `noalias`. A routine whose
pointer parameters can't overlap will be able to say so with a `@noalias` parameter attribute (planned; parameter
attributes aren't implemented yet), and then the promise is the caller's to keep.

---

## Safety Rules

Tessera doesn't guarantee memory safety at the compiler level. The user is responsible for:

- **Bounds**: check directly with `%i.lt(%len)`, or use the stdlib accessors (`List.get`, `Array.get`, …), which
  `trap()` when out of bounds.
- **Null**: check directly with `#p.is_null()`.
- **Lifetimes**: call `free` after `alloc`, and `.destruct()` on collections. A `String` or iterator must not outlive
  the memory it views.

This is intentional design and part of cost visibility.
