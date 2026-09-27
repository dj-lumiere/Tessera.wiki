# Algorithms and Concepts

---

## What is a Concept?

A concept is a **compile-time contract**: a named set of routines that a type must provide.

- It isn't a runtime interface: no vtable, no boxing.
- Conformance is **explicit**: a type declares it with `conform`, and the compiler checks that the required routines
  exist.
- It costs nothing at runtime.

```tessera
concept Name<T>
require T: typename
    routine Self.required_method(...) -> ...
```

Inside a concept, **`Self` is the conforming type**, the type that writes `conform Name<...>`. For
`record I64 conform Equal<I64>`, `Self` is `I64`. For `record ListIter<T> conform Iterator<T, ListIter<T>>`, `Self`
is `ListIter<T>`.

A concept that constrains several types at once has no single conformer. Its required routines name their owner
explicitly (from the playground's lazy segment tree):

```tessera
concept LazySegmentOps<T, L>
require T: typename, L: typename
    routine T.combine(%self: Self, %right: Self) -> Self
    routine T.apply(%self: Self, %lazy: L, %length: I64) -> Self
    routine L.compose(%self: Self, %older: Self) -> Self
    routine T.identity() -> Self
    routine L.identity() -> Self
```

---

## Declaring Conformance

`conform` goes at column 0 right after the record header, before `require`.

**Unconditional**: the type always satisfies the concept.

```tessera
record I64
conform Equal<I64>, Compare<I64>, Hash<I64>

record String
conform Equal<String>, Compare<String>, Hash<String>
    data:   Ptr<I8>
    length: I64
```

**Conditional**: the type satisfies the concept only when its parameters do. Each `conform` line carries its own
`require`:

```tessera
record Option<T>
conform Equal<Option<T>> require T: typename, Equal<T>
conform Hash<Option<T>>  require T: typename, Hash<T>
require T: typename
    tag: Bool
    value: T
```

The routines that implement a conditional conformance repeat the constraint:

```tessera
routine Option<T>.eq(%self: Self, %other: Self) -> Bool
require T: typename, Equal<T>
    block entry():
        ; ...
```

> The collections currently declare `conform Equal<List<T>>` unconditionally, with `Equal<T>` placed in the record's
> own `require` clause. Read literally, that makes `Equal<T>` mandatory for every `List<T>`. See
> [Roadmap](Roadmap#open-questions).

**Refinement**: a concept can require another concept with `conform`:

```tessera
concept HashEqual<T>
conform Equal<T>, Hash<T>
require T: typename
```

---

## Using Concepts as Constraints

List the concept in a generic routine's `require` clause. Inside the body, the concept's routines are callable on
`T` values, either as methods or through the explicit namespace:

```tessera
routine binary_search<T>(#arr: Ptr<T>, %len: I64, %target: T) -> I64
require T: typename, Compare<T>
    block entry():
        jump loop(0, %len)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = %lo.sge(%hi)
        branch %done ? return(-1) : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %half: I64 = %hi.sub(%lo).sdiv(2)
        %mid: I64 = %lo.add(%half)
        %v: T := #arr[%mid]
        %cmp: I32 = %v.compare(%target)          ; or: T.compare(%v, %target)
        select:
            %cmp.eq(0) -> return(%mid)
            %cmp.slt(0) -> loop(%mid.add(1), %hi)
            _ -> loop(%lo, %mid)
```

---

## Stdlib Concepts

Defined in `stdlib/algorithm/concepts.tess`.

### `Equal<T>`

```tessera
concept Equal<T>
require T: typename
    routine Self.eq(%a: Self, %b: Self) -> Bool
```

### `Hash<T>`

```tessera
concept Hash<T>
require T: typename
    routine Self.hash(%value: Self) -> I64
```

### `HashEqual<T>`

`Equal` + `Hash`, used by `Dict` and `Set`.

```tessera
concept HashEqual<T>
conform Equal<T>, Hash<T>
require T: typename
```

### `Compare<T>`

A three-way comparison, used by `SortedDict`, `SortedSet`, and `List.sort`.

```tessera
concept Compare<T>
require T: typename
    ; < 0 when a < b, 0 when equal, > 0 when a > b
    routine Self.compare(%a: Self, %b: Self) -> I32
```

### `Priority<T>`

The heap ordering used by `PriorityQueue`.

```tessera
concept Priority<T>
require T: typename
    ; true when a should be closer to the top than b
    routine Self.less(%a: Self, %b: Self) -> Bool
```

### `Iterator<T, Iter>`

Traversal. Every collection iterator conforms to this.

```tessera
concept Iterator<T, Iter>
require T: typename
    ; the next element, or Option<T>.none() when exhausted
    routine Self.next(#self: Ptr<Self>) -> Option<T>
```

---

## Implementing a Concept

```tessera
record Task
conform Priority<Task>
    deadline: I64
    id: I64

routine Task.less(%a: Self, %b: Self) -> Bool
    block entry():
        %da: I64 = %a.deadline
        %db: I64 = %b.deadline
        %r: Bool = %da.slt(%db)
        return(%r)

; Task can now be used in PriorityQueue<Task>
```

How the stdlib implements `Compare` for integers (`stdlib/types/i64.tess`):

```tessera
routine I64.compare(%self: Self, %other: Self) -> I32
    block entry():
        %lt: Bool = %self.slt(%other)
        branch %lt ? return(-1) : maybe_gt(%self, %other)

    block maybe_gt(%self: Self, %other: Self):
        %gt: Bool = %self.sgt(%other)
        branch %gt ? return(1) : return(0)

routine I64.hash(%self: Self) -> I64
    block entry():
        %h: I64 = xxh64_hash_i64(%self, 0)
        return(%h)
```

---

## Requirements per Collection

| Collection         | Element requirement                     | Conforms to              |
|--------------------|-----------------------------------------|--------------------------|
| `Dict<K, V>`    | `HashEqual<K>`, `Equal<V>`              | `Equal<Dict<K, V>>`   |
| `Set<T>`       | `HashEqual<T>`                          | `Equal<Set<T>>`      |
| `SortedDict<K, V>`   | `Compare<K>`, `Equal<V>`                | `Equal<SortedDict<K, V>>`  |
| `SortedSet<T>`      | `Compare<T>`                            | `Equal<SortedSet<T>>`     |
| `SortedList<T>`     | `Equal<T>`                              | `Equal<SortedList<T>>`    |
| `List<T>`          | `Equal<T>`; `Compare<T>` for `sort()`   | `Equal<List<T>>`         |
| `CircularList<T>`         | `Equal<T>`                              | `Equal<CircularList<T>>`        |
| `Array<T, N>`      | `Equal<T>`                              | `Equal<Array<T, N>>`     |
| `PriorityQueue<T>` | `Priority<T>`                           | —                        |
| iterators          | —                                       | `Iterator<…>`            |

> **Signature mismatch:** `Equal<T>` requires `eq(%a: Self, %b: Self)` by value. `List.eq` and `Option.eq` match
> that, but the other collections define `eq(#self: Ptr<Self>, #other: Ptr<Self>)`. See
> [Roadmap](Roadmap#open-questions).

---

## Sorting

`stdlib/algorithm/sort.tess` provides a stable hybrid merge sort for `List<T>`:

```tessera
routine List<T>.sort(#self: Ptr<Self>) -> Void
require T: typename, Compare<T>
```

- **Length ≤ 32:** in-place insertion sort, no allocation.
- **Longer lists:** insertion-sort runs of 32, then merge them bottom-up using a scratch buffer from the list's own
  allocator. The buffers ping-pong, and the result is copied back if it ends up in the scratch buffer.
- **Stable:** on ties, the merge takes from the left run.

The building blocks are generic over a raw buffer: `sort_insertion<T>(#data, %lo, %hi)` and
`sort_merge<T>(#src, #dst, %lo, %mid, %hi)`.
