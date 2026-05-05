# Algorithms and Concepts

---

## What is a Concept?

A Concept is a **compile-time contract** — it defines the set of routines a type must provide.

- Not a runtime interface — no vtable, no boxing
- Explicit — a type declares conformance with `conform`
- Checked at compile time, zero runtime overhead

```disl
concept Name<T>
    routine T.required_method(...) -> ...
```

---

## Declaring Conformance

Use `conform` as part of the struct declaration to state which concepts a type satisfies.
The compiler verifies that the required routines exist.

**Unconditional** — the type always satisfies the concept:

```disl
struct I64
conform Equal<I64>, Compare<I64>, Hash<I64>
```

**Conditional** — the type satisfies the concept only when its type parameters do:

```disl
struct List<T>
conform Equal<List<T>>
require T: typename, Equal<T>
```

**Multiple conditional conformances with different constraints:**

```disl
struct Option<T>
conform Equal<Option<T>> require T: typename, Equal<T>
conform Hash<Option<T>>  require T: typename, Hash<T>
require T: typename
```

---

## Defined Concepts

### `Equal<T>`

Equality comparison.

```disl
concept Equal<T>
    routine T.eq(%a: T, %b: T) -> Bool
```

### `Compare<T>`

Three-way comparison — used by BTreeMap, BTreeSet, BTreeList, and sort.

```disl
concept Compare<T>
    routine T.compare(%self: T, %other: T) -> I32
    ; return: negative = self < other, 0 = equal, positive = self > other
```

### `Hash<T>`

Hash value computation.

```disl
concept Hash<T>
    routine T.hash(%self: T) -> I64
```

### `HashEqual<T>`

Hash + equality — used by HashMap, HashSet.

```disl
concept HashEqual<T>
    require Equal<T>
    require Hash<T>
```

### `Priority<T>`

Priority comparison — used by PriorityQueue.

```disl
concept Priority<T>
    routine T.less(%a: T, %b: T) -> Bool
    ; true = a should be closer to the top than b
```

### `Iterator<T, Iter>`

Traversal — all collection iterators satisfy this.

```disl
concept Iterator<T, Iter>
    routine Iter.next(#self: Ptr<Iter>) -> Option<T>
```

---

## Concept Implementation Examples

### Integer Comparison

```disl
struct I32
conform Equal<I32>, Compare<I32>, Hash<I32>

routine I32.eq(%self: I32, %other: I32) -> Bool
    block entry():
        %r: Bool = %self.ieq(%other)
        return(%r)

routine I32.compare(%self: I32, %other: I32) -> I32
    block entry():
        %lt: Bool = %self.slt(%other)
        branch %lt ? return(-1) : maybe_gt(%self, %other)

    block maybe_gt(%self: I32, %other: I32):
        %gt: Bool = %self.sgt(%other)
        branch %gt ? return(1) : return(0)

routine I32.hash(%self: I32) -> I64
    block entry():
        %v: I64 = %self.zext<I64>()
        %h: I64 = xxh64_hash_i64(%v, 0)
        return(%h)
```

### Conditional Conformance

```disl
struct List<T>
conform Equal<List<T>>
require T: typename, Equal<T>

routine List<T>.eq(%self: List<T>, %other: List<T>) -> Bool
require T: typename, Equal<T>
    ; ... element-wise comparison
```

---

## Concept Usage

```disl
; generic algorithm with concept constraint
routine binary_search<T>(
    #arr: Ptr<T>,
    %len: I64,
    %target: T
) -> I64
require T: typename, Compare<T>
    block entry():
        jump loop(0, %len)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = %lo.sge(%hi)
        branch %done ? return(-1) : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %diff: I64 = %hi.sub(%lo)
        %half: I64 = %diff.sdiv(2)
        %mid: I64 = %lo.add(%half)
        %v: T := #arr[%mid]
        %cmp: I32 = %v.compare(%target)
        %found: Bool = %cmp.eq(0)
        %less: Bool = %cmp.slt(0)
        %mid_next: I64 = %mid.add(1)
        branch %found ? return(%mid) : check_less(%less, %lo, %hi, %mid, %mid_next)

    block check_less(%less: Bool, %lo: I64, %hi: I64, %mid: I64, %mid_next: I64):
        branch %less ? loop(%mid_next, %hi) : loop(%lo, %mid)
```

---

## Required Concepts per Collection

| Collection         | Required Concept              | Conforms To                  |
|--------------------|-------------------------------|------------------------------|
| `HashMap<K, V>`    | `HashEqual<K>`, `Equal<V>`    | `Equal<HashMap<K, V>>`       |
| `HashSet<T>`       | `HashEqual<T>`                | `Equal<HashSet<T>>`          |
| `BTreeMap<K, V>`   | `Compare<K>`, `Equal<V>`      | `Equal<BTreeMap<K, V>>`      |
| `BTreeSet<T>`      | `Compare<T>`                  | `Equal<BTreeSet<T>>`         |
| `BTreeList<T>`     | `Equal<T>` (for eq only)      | `Equal<BTreeList<T>>`        |
| `List<T>`          | `Equal<T>` (for eq only)      | `Equal<List<T>>`             |
| `Deque<T>`         | `Equal<T>` (for eq only)      | `Equal<Deque<T>>`            |
| `Array<T, N>`      | `Equal<T>` (for eq only)      | `Equal<Array<T, N>>`         |
| `PriorityQueue<T>` | `Priority<T>`                 | —                            |
