# Algorithms and Concepts

---

## What is a Concept?

A concept is a compile-time contract: a named set of routines that a type must provide.

- It isn't a runtime interface: no vtable, no boxing.
- Conformance is explicit: a type declares it with `conform`, and the compiler checks the declaration against
  the concept's routines, signature by signature (see [How Conformance Is Checked](#how-conformance-is-checked)).
- It costs nothing at runtime.

```tessera
concept Name<T>
require T: typename
    routine Self.required_method(...) -> ...
```

A required routine written `routine Self.name` belongs to the concept's **first** parameter, and inside a required
routine `Self` is its owner. For `record S64 conform Equal<S64>`, `Self` is `S64`. When the routines belong to
another parameter, they name it: `Iterator<T, Iter>` requires `routine Iter.next(#self: Ptr<Self>) -> Option<T>`, so
for `ListIter<T> conform Iterator<T, ListIter<T>>` the owner and `Self` are `ListIter<T>`.

A concept that constrains several types at once names each routine's owner the same way (from the playground's lazy
segment tree):

```tessera
concept LazySegmentOps<T, L>
require T: typename, L: typename
    routine T.combine(%self: Self, %right: Self) -> Self
    routine T.apply(%self: Self, %lazy: L, %length: U64) -> Self
    routine L.compose(%self: Self, %older: Self) -> Self
    routine T.identity() -> Self
    routine L.identity() -> Self
```

---

## Declaring Conformance

`conform` goes at column 0 on the lines right after the record header, next to `require`. A clause belongs to the
header only if it follows it line by line; after a blank line, `conform` starts a declaration of its own (below).

**Unconditional**: the type always satisfies the concept.

```tessera
record S64
conform Equal<S64>, Compare<S64>, Hash<S64>

record String
conform Equal<String>, Compare<String>, Hash<String>
    data   : Ptr<Byte>
    length : U64
```

**Conditional**: the type satisfies the concept only when its parameters do. The conditions follow `when`, in the
same form as `require`:

```tessera
record Option<T>
conform Equal<Option<T>> when T: typename, Equal<T>
conform Hash<Option<T>>  when T: typename, Hash<T>
require T: typename
    tag   : Bool
    value : T
```

`require` and `when` mean different things. A record's `require` holds for **every** instantiation: `record
PriorityQueue<T> require T: typename, Priority<T>` rejects `PriorityQueue<Job>` unless `Job` is a `Priority`. A
`when` only limits the conformance: `Option<Job>` is fine for any `Job`, and it's `Equal` exactly when `Job` is.
Constraints that only some routines need go on those routines (`List<T>.eq` requires `Equal<T>`; the record doesn't).

The routines that implement a conditional conformance repeat the constraint:

```tessera
routine Option<T>.eq(%self: Self, %other: Self) -> Bool
require T: typename, Equal<T>
    block entry():
        // ...
```

**Top-level**: a conformance no record can carry is its own declaration: a multi-type concept, or a concept for a
type declared in another file. `stdlib/format.tess` declares `Represent` for the built-in types this way, next to their
`represent` routines.

```tessera
conform LazySegmentOps<RangeSum, RangeAdd>
conform Represent<S8>, Represent<S16>, Represent<S32>, Represent<S64>, Represent<S128>, Represent<S256>
conform Equal<Pair<A, B>> when A: typename, B: typename, Equal<A>, Equal<B>
```

**Refinement**: a concept can require another concept with `conform`. A concept that has no routines of its own and
only refines others is satisfied by satisfying them, with no declaration: every type that is `Equal` and `Hash` is a
`HashEqual`.

```tessera
concept HashEqual<T>
conform Equal<T>, Hash<T>
require T: typename
```

**Markers**: a concept with no routines and nothing to refine holds only where it's declared. It states a capability
the compiler can't see in signatures, and a `@target` on the declaration can limit it to some targets (the proposed
atomics use this; see [Roadmap](Roadmap#open-questions) #26).

```tessera
concept Sendable<T>
require T: typename

conform Sendable<U64>
```

### How Conformance Is Checked

- **At declaration.** A conformance whose types are fixed (`conform Equal<Point>`) is checked against the concept
  when the program is compiled, whether or not anything uses it. Every required routine must exist on its owner with
  the same number of parameters, the same sigils, and the same types, and the same return type. The sigil follows
  the type, so where the concept writes `%self: Self`, a pointer type (`Ptr<T>`, `Addr`) declares `#self: Self`. Routine type
  parameters (`Self.represent<W>`) are matched by count. A generic conformance (`Equal<Option<T>>`) is checked for each
  concrete type the first time it's used.
- **At use.** A generic routine's `require` concepts are checked when a call instantiates it, and a record's when its
  type is formed. The error says which constraint failed and why:

  ```text
  Equal<Point> doesn't hold, which 'same' requires: no conformance to Equal<Point> is declared
  Priority<Job> doesn't hold, which PriorityQueue<Job> requires: ...
  ```

---

## Using Concepts as Constraints

List the concept in a generic routine's `require` clause. Inside the body, the concept's routines are callable on
`T` values, either as methods or through the explicit namespace:

```tessera
routine binary_search<T>(#arr: Ptr<T>, %len: U64, %target: T) -> Option<U64>
require T: typename, Compare<T>
    block entry():
        jump loop(0, %len)

    block loop(%lo: U64, %hi: U64):
        %done : Bool = %lo.ge(%hi)
        branch %done ? return(Option<U64>.absent()) : check(%lo, %hi)

    block check(%lo: U64, %hi: U64):
        %half : U64 = %hi.sub(%lo).div(2)
        %mid  : U64 = %lo.add(%half)
        %v    : T   = #arr[%mid].load()
        %cmp  : S32 = %v.compare(%target)  // or: T.compare(%v, %target)
        when:
            %cmp.eq(0) -> return(Option<U64>.present(%mid))
            %cmp.lt(0) -> loop(%mid.add(1), %hi)
            _          -> loop(%lo, %mid)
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
    routine Self.hash(%value: Self) -> U64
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
    /// -1 when a < b, 0 when equal, 1 when a > b
    routine Self.compare(%a: Self, %b: Self) -> S32
```

### `Priority<T>`

The heap ordering used by `PriorityQueue`.

```tessera
concept Priority<T>
require T: typename
    /// true when a should be closer to the top than b
    routine Self.less(%a: Self, %b: Self) -> Bool
```

### `Destruct<T>`

A type that holds resources and releases them in `destruct`. Every collection conforms, which is what lets a
collection of collections use `destruct_all`.

```tessera
concept Destruct<T>
require T: typename
    routine Self.destruct(#self: Ptr<Self>) -> Void
```

### `Iterator<T, Iter>`

Traversal. Every collection iterator conforms to this.

```tessera
concept Iterator<T, Iter>
require T: typename, Iter: typename
    /// the next element, or Option<T>.absent() when exhausted
    routine Iter.next(#self: Ptr<Self>) -> Option<T>
```

---

## Implementing a Concept

```tessera
record Task
conform Priority<Task>
    deadline : S64
    id       : S64

routine Task.less(%a: Self, %b: Self) -> Bool
    block entry():
        %da : S64  = %a.deadline
        %db : S64  = %b.deadline
        %r  : Bool = %da.lt(%db)
        return(%r)

// Task can now be used in PriorityQueue<Task>
```

How the stdlib implements `Compare` and `Hash` for integers (`stdlib/types/S64.tess`, generated):

```tessera
routine S64.compare(%self: Self, %other: Self) -> S32
    block entry():
        %lt : Bool = %self.lt(%other)
        branch %lt ? return(-1) : maybe_gt(%self, %other)

    block maybe_gt(%self: Self, %other: Self):
        %gt : Bool = %self.gt(%other)
        branch %gt ? return(1) : return(0)

routine S64.hash(%self: Self) -> U64
    block entry():
        %h : U64 = xxh64_hash_u64(U64.from_bits(%self.bits()), 0)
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
| `SortedList<T>`     | `Compare<T>`; `Equal<T>` for `eq`       | `Equal<SortedList<T>>`    |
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
