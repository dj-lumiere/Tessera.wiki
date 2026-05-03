# Memory Model

Disl's memory is completely explicit. No hidden allocation, no automatic deallocation, no implicit copies.

---

## Load / Store

| Operation   | Syntax         | LLVM IR               |
|-------------|----------------|-----------------------|
| **Binding** | `%x: T = expr` | SSA value definition  |
| **Store**   | `#p = %v`      | `store T %v, Ptr #p`  |
| **Load**    | `%v: T := #p`  | `%v = load T, Ptr #p` |

**LHS sigil distinguishes the meaning:**

```disl
%v: I32 = 42           ; binding (LHS is %)
#p = %v                ; store (LHS is #)
%w: I32 := #p          ; load (RHS is Ptr, uses :=)
```

> `:=` is always a load; `=` is binding or store — distinguished by the LHS sigil.

---

## Stack Allocation (alloca)

```disl
#x: Ptr<T> = alloca<T>                          ; uninitialized
#x: Ptr<T> = alloca<T>(initial_value)           ; initialized (scalar)
#arr: Ptr<Array<T, N>> = alloca<Array<T, N>>    ; array, uninitialized
```

### Array Literal Sugar

```disl
#arr: Ptr<Array<I32, 5>> = alloca<Array<I32, 5>>([1, 2, 3, 4, 5])
#matrix: Ptr<Array<Array<I32, 3>, 2>> = alloca<Array<Array<I32, 3>, 2>>([[1,2,3],[4,5,6]])
```

- Element count mismatch with Array size → compile error
- Element type inferred or explicit

> `alloca` is **stack-only**. Heap allocation uses the Allocator pattern.

---

## Field / Index Access (sugar)

These syntaxes are lowered to LLVM IR's `getelementptr` + load/store at compile time.

### Struct Fields

```disl
; read value field (extract)
%px: F32 = %point.x

; read pointer field (elementptr + load)
%px: F32 := #ptr.x

; store pointer field (elementptr + store)
#ptr.x = 3.14
```

### Array Index

```disl
; index read
%elem: I32 := #arr[%i]

; index store
#arr[%i] = %val

; constant index
%first: I32 := #arr[0]
```

### Nested Access

```disl
; struct inside struct
%value: I32 := #node.inner.value

; struct inside array
%x: F32 := #points[%i].x
#points[%i].x = 1.0
```

---

## Heap Allocation (Allocator Pattern)

`alloca` is stack-only — heap allocation goes through external functions and the Allocator pattern.

### Allocator Struct

```disl
struct Allocator
    alloc_fn:   Callable<@callconv("c"), (Ptr<Void>, I64), Ptr<Void>>
    realloc_fn: Callable<@callconv("c"), (Ptr<Void>, Ptr<Void>, I64), Ptr<Void>>
    free_fn:    Callable<@callconv("c"), (Ptr<Void>, Ptr<Void>), Void>
    state: Ptr
```

Manual vtable — implemented with function pointers, no interfaces or traits.

### Default Heap Allocator

```disl
; backed by libc malloc/free
%alloc: Allocator = make_heap_allocator()
#alloc_ptr: Ptr<Allocator> = alloca<Allocator>(%alloc)
```

### Generic Helper Functions (stdlib)

```disl
; allocate sizeof(T) * count bytes
#p: Ptr<T> = alloc<T>(#alloc, %count)

; reallocate
#p: Ptr<T> = realloc<T>(#alloc, #old_ptr, %new_count)

; free
free<T>(#alloc, #ptr)

; zero-initialize
zero<T>(#ptr, %count)

; copy
copy<T>(#dst, #src, %count)
```

### Usage Pattern

Every function that performs dynamic allocation **takes an allocator as an argument**. This is the core of cost
visibility.

```disl
routine create_list<T>(#alloc: Ptr<Allocator>) -> List<T>
    require T: typename
    block entry():
        %list: List<T> = List<T>.new(#alloc)
        return(%list)

routine push_item<T>(#list: Ptr<List<T>>, %val: T, #alloc: Ptr<Allocator>) -> Void
    require T: typename
    block entry():
        #list.push(%val, #alloc)
        return()
```

---

## Pointer Arithmetic

```disl
; add offset to Ptr<T> (stdlib Ptr<T> helper)
#next: Ptr<I32> = Ptr<I32>.add(#p, %offset)
#prev: Ptr<I32> = Ptr<I32>.sub(#p, %offset)

; raw bitcast (type conversion)
#typed: Ptr<I32> = bitcast<Ptr<Void>, Ptr<I32>>(#raw)
#raw: Ptr<Void> = bitcast<Ptr<I32>, Ptr<Void>>(#typed)
```

---

## Memory Copy / Initialization

```disl
; direct C library use
@[external("c"), callconv("c"), symbol("memcpy")]
routine c_memcpy(#dst: Ptr<Void>, #src: Ptr<Void>, %n: I64) -> Void

@[external("c"), callconv("c"), symbol("memset")]
routine c_memset(#ptr: Ptr<Void>, %val: I32, %n: I64) -> Void

; or stdlib copy<T>, zero<T>
copy<I32>(#dst, #src, %count)
zero<I32>(#buf, %count)
```

---

## Pattern: Mutable State

Disl is SSA-based, so there are no mutable variables. Mutable state is handled with pointers + alloca.

```disl
; counter pattern
#counter: Ptr<I64> = alloca<I64>
#counter = 0

; read and write within a block
block update():
    %cur: I64 := #counter
    %next: I64 = %cur + 1
    #counter = %next
    jump ...
```

Loop "variables" are passed as block parameters — see [Control Flow](Control-Flow).

---

## Safety Rules

Disl does not guarantee memory safety at the compiler level. User responsibilities:

- Bounds check: verify directly with `ult(%i, %len)`
- Null check: verify directly with `%p == null`
- Lifetimes: call `free` explicitly after `alloc`

This is intentional design — part of cost visibility.
