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
%v: I32 = 42           ; binding
#p = %v                ; store — no annotation
%w: I32 := #p          ; load
```

A place expression (`#p.field`, `#p[i]`, `#p.field[i]`) on the right of an annotated `=` is its **address**, not
its value:

```tessera
#from: Ptr<I8>      = #base[%start]    ; pointer to element %start (GEP only)
#pay:  Ptr<Payload> = #self.payload    ; pointer to a struct field (GEP only)
%byte: I8          := #base[%start]    ; the byte itself (GEP + load)
```

On a **value** struct, `%s.field` extracts the field. That touches no memory, so it uses `=`:

```tessera
%len:  I64     = %self.length
#data: Ptr<T>  = %self.data           ; pointer-typed field of a value struct
```

---

## Stack Allocation (alloca)

```tessera
#x:   Ptr<T>           = alloca<T>                     ; uninitialized
#x:   Ptr<T>           = alloca<T>([%initial])         ; initialized with one value
#arr: Ptr<Array<T, N>> = alloca<Array<T, N>>           ; array, uninitialized
#arr: Ptr<Array<T, N>> = alloca<Array<T, N>>([a, b, …]) ; array, initialized
```

The initializer is always a bracketed list; a scalar or struct slot takes a one-element list:

```tessera
%heap: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>([%heap])

#matrix: Ptr<Array<Array<I32, 3>, 2>> = alloca<Array<Array<I32, 3>, 2>>([[1, 2, 3], [4, 5, 6]])
```

- A mismatch between the element count and the Array size is a compile error.
- `alloca` is **stack-only**. Heap allocation uses the [Allocator pattern](#heap-allocation-allocator-pattern).
- A common idiom is to materialize a struct value on the stack to call `#self` methods on it:

  ```tessera
  %list_val: List<I32> = List<I32>.new(#alloc)
  #list: Ptr<List<I32>> = alloca<List<I32>>([%list_val])
  #list.push(1)
  ```

---

## Field / Index Access

These lower to LLVM `getelementptr`, followed by `load` / `store` when used with `:=` or as a store target.

### Struct Fields

```tessera
%px: F32 = %point.x         ; value struct: extract
%px: F32 := #ptr.x          ; pointer: GEP + load
#ptr.x = 3.14               ; pointer: GEP + store
#px_ptr: Ptr<F32> = #ptr.x  ; pointer: GEP only (field address)
```

### Pointer Index

`#p[i]` addresses the `i`-th `T` from `#p: Ptr<T>`.

```tessera
%elem: I32 := #data[%i]     ; load
#data[%i] = %val            ; store
%first: I32 := #data[0]     ; constant index
#elem_ptr: Ptr<I32> = #data[%i]   ; element address
```

### Nested Access

```tessera
%value: I32 := #node.inner.value      ; struct inside struct
%key:   K   := #node.keys[%i]         ; Array<K, N> field, indexed in place
%x:     F32 := #points[%i].x          ; struct inside a pointer-indexed buffer
#points[%i].x = 1.0
```

### Arrays Behind a Pointer

For `#arr: Ptr<Array<T, N>>`, use the bounds-checked `Array` helpers, or convert to an element pointer:

```tessera
%e: I32 = #arr.get(2)                      ; Array<I32, 5>.get — traps if out of bounds
#elems: Ptr<I32> = #arr.cast<I32>()        ; Ptr<Array<I32, 5>> → Ptr<I32>
%e2: I32 := #elems[2]
```

---

## Heap Allocation (Allocator Pattern)

`alloca` is stack-only. Heap allocation goes through an `Allocator`, a manual vtable of C-ABI callbacks
(`stdlib/memory.tess`):

```tessera
struct Allocator
    alloc_fn:   Callable<@callconv("c"), (Ptr, CSize), Ptr>
    realloc_fn: Callable<@callconv("c"), (Ptr, Ptr, CSize), Ptr>
    free_fn:    Callable<@callconv("c"), (Ptr, Ptr), Void>
    state: Ptr
```

The callbacks are FFI types (`Ptr`, `CSize`); user-facing sizes stay `I64`, and the conversion happens once inside
the helpers.

### Default Heap Allocator

```tessera
; backed by libc malloc / realloc / free
%heap: Allocator = make_heap_allocator()
#alloc: Ptr<Allocator> = alloca<Allocator>([%heap])
```

### Generic Helpers

```tessera
#p: Ptr<T> = alloc<T>(#alloc, %count)          ; sizeof<T>() * count bytes (null on failure)
#p: Ptr<T> = realloc<T>(#alloc, #old, %count)  ; resize
free<T>(#alloc, #p)                            ; release
zero<T>(#p, %count)                            ; memset 0
copy<T>(#dst, #src, %count)                    ; memcpy (non-overlapping)
```

### Who Holds the Allocator

The allocator is always an explicit argument at the point where ownership begins. This is the core of cost
visibility.

- **Free-standing allocations** take the allocator at every call: `alloc`, `realloc`, `free`, `String.concat`.
- **Collections** take it once, in `new`, store it in the struct, and use it for every later growth and for `free`.
  Nothing is passed to `push`, `put`, `free`, and so on:

  ```tessera
  %list_val: List<I32> = List<I32>.new(#alloc)   ; the allocator is recorded here
  #list: Ptr<List<I32>> = alloca<List<I32>>([%list_val])
  #list.push(42)                                  ; may grow via the stored allocator
  #list.free()                                    ; releases via the stored allocator
  ```

---

## Pointer Arithmetic

```tessera
; element-wise: address of element i (preferred)
#next: Ptr<I32> = #p[%i]

; byte-wise: Ptr<T>.offset(%bytes)
#q: Ptr<I32> = #p.offset(8)

; reinterpret
#bytes: Ptr<I8> = #p.cast<I8>()
#raw:   Ptr     = bitcast<Ptr<I32>, Ptr>(#p)
#typed: Ptr<I32> = bitcast<Ptr, Ptr<I32>>(#raw)
```

---

## Read-Only Static Data

A [const array](Type-System#const-arrays) lives in the binary's read-only data. `K[i]` is a place like `#p[i]`, so
reading it is a load (`%x: I32 := K[%i]`), and the name `K` alone is its address, a `Ptr<Array<T, N>>`. Writing to
it is a compile error.

---

## Memory Copy / Initialization

Prefer the typed helpers `copy<T>` / `zero<T>`. They wrap the libc externs declared in `stdlib/memory.tess`:

```tessera
@[external("c"), callconv("c"), symbol("memcpy")]
routine c_memcpy(#dst: Ptr, #src: Ptr, %size: CSize) -> Void

@[external("c"), callconv("c"), symbol("memset")]
routine c_memset(#ptr: Ptr, %value: CInt, %size: CSize) -> Void
```

---

## Pattern: Mutable State

Tessera is SSA-based, so there are no mutable variables. Mutable state lives in memory behind a pointer. Because
values don't cross block boundaries implicitly (see [Control Flow → Visibility](Control-Flow#visibility)), pass the
pointer along:

```tessera
block entry():
    #counter: Ptr<I64> = alloca<I64>([0])
    jump update(#counter)

block update(#counter: Ptr<I64>):
    %cur: I64 := #counter
    #counter = %cur.add(1)
    jump ...
```

Loop "variables" that don't need an address are passed as block parameters directly. See
[Control Flow](Control-Flow#loop-patterns).

---

## Safety Rules

Tessera doesn't guarantee memory safety at the compiler level. The user is responsible for:

- **Bounds**: check directly with `%i.ult(%len)`, or use the stdlib accessors (`List.get`, `Array.get`, …), which
  `trap()` when out of bounds.
- **Null**: check directly with `#p.is_null()`.
- **Lifetimes**: call `free` after `alloc`, and `.free()` on collections. A `String` or iterator must not outlive
  the memory it views.

This is intentional design and part of cost visibility.
