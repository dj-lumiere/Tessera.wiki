# Algorithms and Concepts

---

## What is a Concept?

A Concept is a **compile-time contract** — it defines the set of routines a type must provide.

- Not a runtime interface — no vtable, no boxing
- Structural — a type satisfies a concept automatically if it has the required routines
- No `impl` blocks — no explicit opt-in
- Checked at compile time, zero runtime overhead

```disl
concept Name<T>
    routine T.required_method(...) -> ...
```

---

## Defined Concepts

### `Equal<T>`

Equality comparison.

```disl
concept Equal<T>
    routine T.equals(%a: T, %b: T) -> Bool
```

### `Compare<T>`

Three-way comparison — used by BTreeMap, BTreeSet, BTreeList.

```disl
concept Compare<T>
    routine T.compare(%a: T, %b: T) -> I32
    ; return: negative = a < b, 0 = a == b, positive = a > b
```

### `Hash<T>`

Hash value computation.

```disl
concept Hash<T>
    routine T.hash(%value: T) -> I64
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
routine I32.compare(%a: I32, %b: I32) -> I32
    block entry():
        %lt: Bool = slt(%a, %b)
        %gt: Bool = sgt(%a, %b)
        select:
            %lt -> return(-1)
            %gt -> return(1)
            _ -> return(0)

; Compare<I32> satisfied automatically
```

### Integer Hash

```disl
routine I32.hash(%value: I32) -> I64
    block entry():
        %wide: I64 = sext<I32, I64>(%value)
        %shifted: I64 = lshr(%wide, 33)
        %mixed: I64 = %wide ^ %shifted
        return(%mixed)

routine I32.equals(%a: I32, %b: I32) -> Bool
    block entry():
        return(%a == %b)

; HashEqual<I32> satisfied automatically
```

---

## Notes

`select` is for multi-way dispatch on already-computed values. All conditions must be named bools — inline expressions are not allowed. `select` does not short-circuit; if lazy evaluation is needed, use nested `branch` blocks instead.

---

## Concept Usage

```disl
; generic algorithm with concept constraint
routine binary_search<T>(
    #arr: Ptr<T>,
    %len: I64,
    %target: T
) -> I64
require Compare<T>
    block entry():
        jump loop(0, %len)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = sge(%lo, %hi)
        branch %done ? not_found() : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %mid: I64 = %lo + sdiv(%hi - %lo, 2)
        %v: T := #arr[%mid]
        %cmp: I32 = T.compare(%v, %target)
        %found: Bool = %cmp == 0
        %less: Bool = slt(%cmp, 0)
        select:
            %found -> return(%mid)
            %less -> loop(%mid + 1, %hi)
            _ -> not_found()

    block not_found():
        return(-1)
```

---

## Required Concepts per Collection

| Collection         | Required Concept   |
|--------------------|--------------------|
| `HashMap<K, V>`    | `HashEqual<K>`     |
| `HashSet<K>`       | `HashEqual<K>`     |
| `BTreeMap<K, V>`   | `Compare<K>`       |
| `BTreeSet<K>`      | `Compare<K>`       |
| `BTreeList<T>`     | none (index-based) |
| `PriorityQueue<T>` | `Priority<T>`      |
