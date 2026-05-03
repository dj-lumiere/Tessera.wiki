# Standard Library

---

## Overview

The Disl stdlib lives in the `stdlib/` directory.

```
stdlib/
├── prelude.disl              ; auto-imported
├── memory.disl               ; Allocator pattern
├── io.disl                   ; output
├── math.disl                 ; math functions
├── utf8.disl                 ; UTF-8 processing
├── algorithm/
│   └── concepts.disl         ; Concept definitions
├── collection/
│   ├── option.disl
│   ├── list.disl
│   ├── list_iter.disl
│   ├── array.disl
│   ├── array_iter.disl
│   ├── deque.disl
│   ├── deque_iter.disl
│   ├── hash_map.disl
│   ├── hash_map_iter.disl
│   ├── hash_set.disl
│   ├── hash_set_iter.disl
│   ├── btree_map.disl
│   ├── btree_map_iter.disl
│   ├── btree_set.disl
│   ├── btree_set_iter.disl
│   ├── btree_list.disl
│   ├── btree_list_iter.disl
│   └── priority_queue.disl
└── types/
    ├── i8.disl
    ├── i16.disl
    ├── i32.disl
    ├── i64.disl
    ├── f32.disl
    ├── f64.disl
    ├── bool.disl
    ├── ptr.disl
    ├── void.disl
    ├── string.disl
    ├── string_bytes_iter.disl
    └── string_chars_iter.disl
```

---

## Prelude (Auto-Imported)

Imported into every program automatically — no `use` required.

### Comparisons

| Functions                                | Description      |
|------------------------------------------|------------------|
| `slt`, `sgt`, `sle`, `sge`               | Signed compare   |
| `ult`, `ugt`, `ule`, `uge`               | Unsigned compare |
| `feq`, `fne`, `flt`, `fgt`, `fle`, `fge` | Float compare    |

### Division

| Functions      | Description                 |
|----------------|-----------------------------|
| `sdiv`, `srem` | Signed quotient/remainder   |
| `udiv`, `urem` | Unsigned quotient/remainder |

### Shift

| Function | Description                     |
|----------|---------------------------------|
| `shl`    | left shift                      |
| `ashr`   | arithmetic right shift (signed) |
| `lshr`   | logical right shift (unsigned)  |

### Type Conversions

`sext`, `zext`, `trunc`, `bitcast`, `fptosi`, `sitofp`, `uitofp`, `fpext`, `fptrunc`

### Float Arithmetic

`fadd`, `fsub`, `fmul`, `fdiv`

### Bit Builtins

`popcount`, `clz`, `ctz`, `bswap`

> `clz` and `ctz` take a second `Bool` argument (`%is_zero_undef`) — pass `false` for safe behavior on zero input.

### Type Information

`sizeof<T>()`, `alignof<T>()`

### Control

`trap()` — `@noreturn`, lowered to `llvm.trap`

---

## Memory

```disl
; Allocator struct
struct Allocator
    alloc_fn:   Callable<@callconv("c"), (Ptr<Void>, I64), Ptr<Void>>
    realloc_fn: Callable<@callconv("c"), (Ptr<Void>, Ptr<Void>, I64), Ptr<Void>>
    free_fn:    Callable<@callconv("c"), (Ptr<Void>, Ptr<Void>), Void>
    state: Ptr

; default heap allocator (backed by libc malloc/free)
routine make_heap_allocator() -> Allocator

; generic helpers
routine alloc<T>(#alloc: Ptr<Allocator>, %count: I64) -> Ptr<T>
    require T: typename
routine realloc<T>(#alloc: Ptr<Allocator>, #ptr: Ptr<T>, %new_count: I64) -> Ptr<T>
    require T: typename
routine free<T>(#alloc: Ptr<Allocator>, #ptr: Ptr<T>) -> Void
    require T: typename
routine zero<T>(#ptr: Ptr<T>, %count: I64) -> Void
    require T: typename
routine copy<T>(#dst: Ptr<T>, #src: Ptr<T>, %count: I64) -> Void
    require T: typename
```

---

## I/O

```disl
routine print(#str: Ptr<I8>, %len: I64) -> Void
routine println(#str: Ptr<I8>, %len: I64) -> Void
routine print_slice(%slice: StringSlice) -> Void
routine println_slice(%slice: StringSlice) -> Void
routine print_int(%n: I64) -> Void       ; no allocation (20-byte stack buffer)
```

---

## Math

All math routines are generic over their numeric type.

```disl
routine abs_int<T>(%x: T) -> T
    require T: typename
routine min_int<T>(%a: T, %b: T) -> T
    require T: typename
routine max_int<T>(%a: T, %b: T) -> T
    require T: typename

routine abs_float<T>(%x: T) -> T
    require T: typename
routine min_float<T>(%a: T, %b: T) -> T
    require T: typename
routine max_float<T>(%a: T, %b: T) -> T
    require T: typename
```

---

## UTF-8

```disl
routine utf8_decode(#bytes: Ptr<I8>, %pos: I64) -> (I32, I64)  ; (codepoint, width)
routine utf8_encode(%cp: I32, #out: Ptr<I8>) -> I64             ; bytes written
```

---

## I8 Classification

```disl
routine is_ascii_digit(%c: I8) -> Bool
routine is_ascii_alpha(%c: I8) -> Bool
routine is_ascii_space(%c: I8) -> Bool
routine is_ascii_upper(%c: I8) -> Bool
routine is_ascii_lower(%c: I8) -> Bool
routine to_ascii_upper(%c: I8) -> I8
routine to_ascii_lower(%c: I8) -> I8
```

---

## Type Helpers

For each integer type (`I8`, `I16`, `I32`, `I64`):

```disl
routine I32.count_ones(%x: I32) -> I32
routine I32.leading_zeros(%x: I32) -> I32
routine I32.trailing_zeros(%x: I32) -> I32
routine I32.swap_bytes(%x: I32) -> I32
routine I32.abs(%x: I32) -> I32

; conversions
routine I32.to_i8(%x: I32) -> I8
routine I32.to_i64(%x: I32) -> I64
; ...
```

---

## String (stdlib type)

```disl
struct String
    data:   Ptr<I8>
    length: I64
```

- Non-owning immutable view over a UTF-8 byte sequence (analogous to Rust's `&str`)
- String literals desugar directly to a `String` constant — no heap allocation, no allocator
- For heap-owned mutable buffers, use `List<I8>`
- The caller is responsible for ensuring the pointed-to data outlives the `String`

```disl
; construction
routine String.empty() -> String
routine String.from_ptr(#data: Ptr<I8>, %length: I64) -> String

; predicates
routine String.is_empty(%self: String) -> Bool

; element access
routine String.byte_at(%self: String, %index: I64) -> I8    ; traps on out-of-bounds

; slicing
routine String.slice(%self: String, %start: I64, %end: I64) -> String  ; [start, end), traps on OOB

; heap-allocating operations (caller must free data via free<I8>)
routine String.concat(%a: String, %b: String, #alloc: Ptr<Allocator>) -> String

; iterators
routine String.bytes(%self: String) -> StringBytesIter
routine String.chars(%self: String) -> StringCharsIter
```

---

## Collections Summary

See [Collections](Collections) for full details.

| Collection         | Description                   |
|--------------------|-------------------------------|
| `Option<T>`        | Some/None tagged sum type     |
| `List<T>`          | Dynamic array                 |
| `Array<T, N>`      | Fixed-size array helpers      |
| `Deque<T>`         | Double-ended queue            |
| `HashMap<K, V>`    | Hash map                      |
| `HashSet<K>`       | Hash set                      |
| `BTreeMap<K, V>`   | Sorted map (B-tree)           |
| `BTreeSet<K>`      | Sorted set (B-tree)           |
| `BTreeList<T>`     | Index-optimized list (B-tree) |
| `PriorityQueue<T>` | Priority queue (min-heap)     |
