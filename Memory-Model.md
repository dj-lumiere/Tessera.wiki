# Memory Model

Memory in Tessera is completely explicit: no hidden allocation, no automatic deallocation, no implicit copies.

---

## The Rule

Places compute addresses; only `load` and `store` touch memory.

| Syntax | Meaning | LLVM IR |
|--------|---------|---------|
| `%x: T = expr`, `%p: Ptr<T> = expr` | binding | SSA value definition |
| `%p.f`, `%p[%i]` | address of a field / of the i-th element | `getelementptr` |
| `%p.load()` | load the `T` at `%p` | `load` |
| `%p.store(%v)` | store `%v` at `%p` | `store` |
| `%v.store_into(%p)` | the same store, read from the value's side (`%a.add(%b).store_into(%sum)`) | `store` |
| `claim %p : Ptr<T>` | an uninitialized slot for one `T`, living as long as the routine call | `alloca` |
| `%a.load<U32>()`, `%a.store<U32>(%v)` | load / store through an `Addr`, naming the type | `load` / `store` |
| `%p.volatile_load()`, `%p.volatile_store(%v)` | a volatile access (memory-mapped registers) | `load volatile` / `store volatile` |

- **`=` only binds.** It never reads or writes memory.
- **Volatility is per access, not per type.** There's no `Volatile<T>`: the code that touches a memory-mapped register
  says which of its loads and stores are volatile.
- **Memory is read and written by name.** `load` and `store` are ordinary routines on `Ptr<T>` and `Addr`, LLVM
  templates in `stdlib/types/Ptr.tess` and `Addr.tess`; atomics will join them as `atomic_*` (Roadmap #26).
  (Until 2026-09-28 a load was `%v: T := %p` and a store `%p = %v`; the compiler rejects both with a hint.)

```tessera
%v : S32 = 42  // binding
%p.store(%v)  // store
%w : S32 = %p.load()  // load
%pt.x.store(1.5)  // store into a field
%e : U64 = %data[%i].load()  // load the i-th element
```

A place expression (`%p.field`, `%p[%i]`, `%p.field[%i]`) is an **address**. Binding it takes no memory access:

```tessera
%from : Ptr<Byte>    = %base[%start]  // pointer to element %start (GEP only)
%pay  : Ptr<Payload> = %self.payload  // pointer to a record field (GEP only)
%byte : Byte         = %base[%start].load()  // the byte itself (GEP + load)
```

A place is an address everywhere, call arguments included: memory is never read implicitly. Passing `%p[%i]` where a
value is expected is an error that says to `.load()` it.

On a **value** record, `%s.field` extracts the field. That touches no memory, so it uses `=`:

```tessera
%len  : U64    = %self.length
%data : Ptr<T> = %self.data  // pointer-typed field of a value record
```

---

## Slots (claim)

```tessera
claim %x : Ptr<T>  // an uninitialized slot for one T
%x.store(%initial)  // the value goes in with a store
```

`claim` is a statement: it takes a slot that lives as long as the current routine call and binds its address to
a pointer name. The language promises that lifetime, not a place: it lowers to an LLVM `alloca`, which is a stack
slot on every current target, but LLVM may keep it in registers (SROA) or, on a target without a data stack, in
other memory. The slot's type comes from the binding's `Ptr<T>`, so `claim` needs a typed
pointer (`claim %a : Addr` is an error). It takes no initializer; a slot starts uninitialized and is filled with
`store`, arrays included. An array value comes from `Array<T, N>.from([...])` (a literal), `Array<T, N>.from_ptr(%first)` (N values in memory), or a load:

```tessera
%heap : Allocator = make_heap_allocator()
claim %alloc : Ptr<Allocator>
%alloc.store(%heap)

%grid : Array<Array<S32, 3>, 2> = .from([[1, 2, 3], [4, 5, 6]])
claim %matrix : Ptr<Array<Array<S32, 3>, 2>>
%matrix.store(%grid)
```

- A mismatch between the element count and the Array size is a compile error.
- A slot is released when the routine returns; it never outlives the call. Heap allocation uses the
  [Allocator pattern](#heap-allocation-allocator-pattern).
- A common idiom is to materialize a record value on the stack to call `%self` methods on it:

  ```tessera
  %list_val : List<S32> = .construct(%alloc)
  claim %list : Ptr<List<S32>>
  %list.store(%list_val)
  %list.push(1)
  ```

---

## Field / Index Access

These lower to LLVM `getelementptr`; `.load()` / `.store(...)` on the result then touch memory.

### Record Fields

```tessera
%px : F32 = %point.x  // value record: extract
%px : F32 = %ptr.x.load()  // pointer: GEP + load
%ptr.x.store(3.14)  // pointer: GEP + store
%px_ptr : Ptr<F32> = %ptr.x  // pointer: GEP only (field address)
```

### Pointer Index

`%p[i]` addresses the `i`-th `T` from `%p: Ptr<T>`.

```tessera
%elem : S32 = %data[%i].load()  // load
%data[%i].store(%val)  // store
%first    : S32      = %data[0].load()  // constant index
%elem_ptr : Ptr<S32> = %data[%i]  // element address
```

### Nested Access

```tessera
%value : S32 = %node.inner.value.load()  // record inside record
%key   : K   = %node.keys.get(%i)  // Array<K, N> field: get / set, bounds-checked
%x     : F32 = %points[%i].x.load()  // record inside a pointer-indexed buffer
%points[%i].x.store(1.0)
```

### Arrays Behind a Pointer

`[]` is address arithmetic: `Ptr<X>[%i]` is the address of the i-th `X`, whatever `X` is. On `%arr: Ptr<Array<T, N>>`
that means the i-th whole array (for arrays laid out one after another), so elements go through the bounds-checked
`Array` helpers, or through an element pointer when the check isn't wanted:

```tessera
%e : S32 = %arr.get(2)  // Array<S32, 5>.get: panics if out of bounds
%arr.set(2, %v)
%elems : Ptr<S32> = %arr.to_ptr()  // Ptr<Array<S32, 5>> → Ptr<S32>, element 0
%e2    : S32      = %elems[2].load()  // unchecked
```

---

## Heap Allocation (Allocator Pattern)

A `claim`ed slot lasts only for the routine call. Heap allocation goes through an `Allocator`, a manual vtable of C-ABI callbacks
(`stdlib/memory.tess`):

```tessera
record Allocator
    alloc_fn   : Callable<@callconv("c"), (Addr, CSize), Addr>
    realloc_fn : Callable<@callconv("c"), (Addr, Addr, CSize), Addr>
    free_fn    : Callable<@callconv("c"), (Addr, Addr), Void>
    state      : Addr
```

The callbacks are FFI types (`Addr`, `CSize`); user-facing sizes stay `S64`, and the conversion happens once inside
the helpers.

### Default Heap Allocator

```tessera
// backed by libc malloc / realloc / free
%heap : Allocator = make_heap_allocator()
claim %alloc : Ptr<Allocator>
%alloc.store(%heap)
```

### Generic Helpers

```tessera
%p : Ptr<T> = allocate<T>(%alloc, %count)  // sizeof<T>() * count bytes (null on failure)
%p : Ptr<T> = reallocate<T>(%alloc, %old, %count)  // resize
%p.free(%alloc)  // release
%p.zeroinit(%count)  // memset 0
copy<T>(%dst, %src, %count)  // memcpy (non-overlapping)
```

### Who Holds the Allocator

The allocator is always an explicit argument at the point where ownership begins. This is the core of cost
visibility.

- **Free-standing allocations** take the allocator at every call: `alloc`, `realloc`, `free`, `String.concat`.
- **Collections** take it once, in `new`, store it in the record, and use it for every later growth and for `free`.
  Nothing is passed to `push`, `put`, `free`, and so on:

  ```tessera
  %list_val : List<S32> = .construct(%alloc)  // the allocator is recorded here
  claim %list : Ptr<List<S32>>
  %list.store(%list_val)
  %list.push(42)  // may grow via the stored allocator
  %list.destruct()  // releases via the stored allocator
  ```

---

## Pointer Arithmetic

```tessera
// element-wise: address of element i (preferred)
%next : Ptr<S32> = %p[%i]

// byte-wise: Ptr<T>.offset(%bytes)
%q : Ptr<S32> = %p.offset(8)

// reinterpret
%bytes : Ptr<Byte> = %p.cast<Byte>()
%raw   : Addr      = bitcast<Ptr<S32>, Addr>(%p)
%typed : Ptr<S32>  = bitcast<Addr, Ptr<S32>>(%raw)
```

---

## Read-Only Static Data

A [preset array](Type-System#preset-arrays) lives in the binary's read-only data. The name `K` alone is its address, a
`Ptr<Array<T, N>>`, so an element is `K.get(%i)` (or `K.to_ptr()[%i].load()` unchecked). Writing to it (`set`,
`store`, and the other writing routines) is a compile error.

---

## Memory Copy / Initialization

Prefer the typed helpers `copy<T>` and `%p.zeroinit(%count)`. They wrap the libc externs declared in `stdlib/memory.tess`:

```tessera
@[external("c"), symbol("memcpy")]
routine c_memcpy(%dst: Addr, %src: Addr, %size: CSize) -> Void

@[external("c"), symbol("memset")]
routine c_memset(%ptr: Addr, %value: CInt, %size: CSize) -> Void
```

---

## Pattern: Mutable State

Tessera is SSA-based, so there are no mutable variables. Mutable state lives in memory behind a pointer. Because
values don't cross block boundaries implicitly (see [Control Flow → Visibility](Control-Flow#visibility)), pass the
pointer along:

```tessera
block entry():
    claim %counter : Ptr<S64>
    %counter.store(0)
    jump update(%counter)

block update(%counter: Ptr<S64>):
    %cur : S64 = %counter.load()
    %counter.store(%cur.add(1))
    jump ...
```

Loop "variables" that don't need an address are passed as block parameters directly. See
[Control Flow](Control-Flow#loop-patterns).

---

## Reinterpreting Memory (Type Punning)

Memory is bytes. A load of `T` reads the `sizeof<T>()` bytes at its address and interprets them as a `T`, whatever
type wrote them: `%p.cast<U>()` (or `bitcast<Ptr, Ptr<U>>`) followed by a load reads the same bytes as a `U`. The
overlay-union pattern (a record over `Array<Byte, N>` storage read through casts, see
[Examples and Patterns](Examples-and-Patterns)) relies on this. The sizes don't have to match: reading a `U32` out of a
`Byte` buffer is ordinary.

The compiler never emits type-based alias information (LLVM TBAA), which is what makes this sound.

Punning is an explicit escape hatch, and whoever writes the cast takes on its contract. Breaking it is undefined
behavior:

- **Bounds.** The bytes read must lie inside memory the program owns, as for any pointer access. Reading a `U64`
  from a 4-byte object is out of bounds.
- **Valid values.** The bytes must form a valid value of the type read. Integers, `Byte`, floats, and
  `Ptr<T>` / `Addr` accept every pattern; `Bool` (0 or 1), `Char` (a Unicode scalar value), a choice (a declared
  member), and records containing them don't. To turn raw numbers into those types, use a checked conversion such as
  `U32.to_char()`.
- **Alignment.** The address must be aligned for the type read. Targets differ when it isn't: x86 reads it anyway,
  Cortex-M0 raises a HardFault, and LLVM may assume alignment either way.

Padding bytes inside a record hold whatever the memory held; reading them through a `Byte` view gives an unspecified
value, not undefined behavior. Copying a record by value doesn't necessarily copy its padding, and `%p.zeroinit(%n)`
sets everything, padding included, to 0.

Two pointers may always point to the same memory: the compiler doesn't mark parameters `noalias`. A routine whose
pointer parameters can't overlap will be able to say so with a `@noalias` parameter attribute (planned; parameter
attributes aren't implemented yet), and then the promise is the caller's to keep.

---

## Safety Rules

Tessera doesn't guarantee memory safety at the compiler level. This is intentional and part of cost visibility. The
user is responsible for:

- **Bounds**: check directly with `%i.lt(%len)`, or use the stdlib accessors (`List.get`, `Array.get`, …), which
  `trap()` when out of bounds.
- **Null**: check directly with `%p.is_null()`.
- **Lifetimes**: call `free` after `alloc`, and `.destruct()` on collections. A `String` or iterator must not outlive
  the memory it views.
