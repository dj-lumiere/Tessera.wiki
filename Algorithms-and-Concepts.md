# Algorithms and Concepts

---

## What is a Concept?

A Concept is a **compile-time contract** — it defines the set of routines a type must provide.

- Not a runtime interface — no vtable, no boxing
- Structural — a type satisfies a concept automatically if it has the required routines
- No `impl` blocks — no explicit opt-in
- Checked at compile time, zero runtime overhead

```disl
concept Name<T, Ops>
    routine Ops.required_method(...) -> ...
```

---

## Defined Concepts

### `Equal<T, Ops>`

Equality comparison.

```disl
concept Equal<T, Ops>
    routine Ops.equal(%a: T, %b: T) -> Bool
```

### `Compare<T, Ops>`

Three-way comparison — used by BTreeMap, BTreeSet, BTreeList.

```disl
concept Compare<T, Ops>
    routine Ops.compare(%a: T, %b: T) -> I32
    ; return: negative = a < b, 0 = a == b, positive = a > b
```

### `Hash<T, Ops>`

Hash value computation.

```disl
concept Hash<T, Ops>
    routine Ops.hash(%val: T) -> I64
```

### `HashEqual<T, Ops>`

Hash + equality — used by HashMap, HashSet.

```disl
concept HashEqual<T, Ops>
    routine Ops.hash(%val: T) -> I64
    routine Ops.equal(%a: T, %b: T) -> Bool
```

### `Priority<T, Ops>`

Priority comparison — used by PriorityQueue.

```disl
concept Priority<T, Ops>
    routine Ops.higher_priority(%a: T, %b: T) -> Bool
    ; true = a has higher priority than b
```

### `Iterator<T, Iter>`

Traversal — all collection iterators satisfy this.

```disl
concept Iterator<T, Iter>
    routine Iter.next(#iter: Ptr<Iter>) -> Option<T>
```

---

## Ops Type Implementation Examples

### Integer Comparison (I32Cmp)

```disl
struct I32Cmp

routine I32Cmp.compare(%a: I32, %b: I32) -> I32
    block entry():
        %lt: Bool = slt(%a, %b)
        %gt: Bool = sgt(%a, %b)
        %result: I32 = %lt ? -1 : (%gt ? 1 : 0)
        return(%result)

; Compare<I32, I32Cmp> satisfied automatically
```

### Integer Hash (I32Hash)

```disl
struct I32Hash

routine I32Hash.hash(%val: I32) -> I64
    block entry():
        %wide: I64 = sext<I32, I64>(%val)
        %mixed: I64 = %wide ^ lshr(%wide, 33)
        return(%mixed)

routine I32Hash.equal(%a: I32, %b: I32) -> Bool
    block entry():
        return(%a == %b)

; HashEqual<I32, I32Hash> satisfied automatically
```

---

## Concept Usage

```disl
; generic algorithm with concept constraint
routine binary_search<T, Ops>(
    #arr: Ptr<T>,
    %len: I64,
    %target: T
) -> I64
    require Compare<T, Ops>
    block entry():
        jump loop(0, %len)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = sge(%lo, %hi)
        branch %done ? not_found() : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %mid: I64 = %lo + sdiv(%hi - %lo, 2)
        %v: T := #arr[%mid]
        %cmp: I32 = Ops.compare(%v, %target)
        select:
            %cmp == 0 -> found(%mid)
            slt(%cmp, 0) -> go_right(%mid, %hi)
            _ -> loop(%lo, %mid)

    block go_right(%mid: I64, %hi: I64):
        jump loop(%mid + 1, %hi)

    block found(%i: I64):
        return(%i)

    block not_found():
        return(-1)
```

---

## Required Concepts per Collection

| Collection              | Required Concept    |
|-------------------------|---------------------|
| `HashMap<K, V, Ops>`    | `HashEqual<K, Ops>` |
| `HashSet<K, Ops>`       | `HashEqual<K, Ops>` |
| `BTreeMap<K, V, Ops>`   | `Compare<K, Ops>`   |
| `BTreeSet<K, Ops>`      | `Compare<K, Ops>`   |
| `BTreeList<T>`          | none (index-based)  |
| `PriorityQueue<T, Ops>` | `Priority<T, Ops>`  |
