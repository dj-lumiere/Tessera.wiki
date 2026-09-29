# Collections

## Conventions

These apply to every collection in `stdlib/collection/`:

- **The allocator is given once.** `construct(#alloc)` stores it in the record, and every later growth and `destruct()` uses
  it. Other operations take no allocator argument.
- **Operate through a pointer.** Members take `#self: Ptr<Self>`. `construct` returns a value, so put it on the stack
  (or the heap) first:

  ```tessera
  %list_val : List<S32> = .construct(#alloc)
  claim #list : Ptr<List<S32>>
  #list.store(%list_val)
  ```

- **Contract violations trap.** Out-of-bounds `get` / `set`, `pop` / `peek` on an empty collection, and `get` of a
  missing key call `trap()`. Check first with `length()` / `contains()`, or use `Option`-returning APIs where they
  exist.
- **Allocation failure traps.**
- **`destruct()` releases storage and resets the record to empty.** It doesn't touch the elements' own resources.
- **`destruct_all()` destructs every element first, then the collection**, for elements the collection owns: a
  `List<List<S64>>` releases its inner lists this way. It requires `Destruct<T>`, so it's a compile error for elements
  that own nothing. `Dict` and `SortedDict` have `destruct_all()` (keys and values) and `destruct_all_values()`.
  Pointer elements (`List<Ptr<List<Edge>>>`) may be borrowed, so the program releases them itself, as the playground's
  Dijkstra does.
- **Iterators are separate records** created with `XIter.construct(#collection)`. They borrow the collection, which must
  outlive them and must not be mutated during iteration.
- **Every collection has a defined iteration order.** None of them is "unordered": sequences iterate by index,
  `SortedDict` / `SortedSet` in ascending key order, and `Dict` / `Set` in insertion order (see
  [Dict](#dictk-v)). Only `PriorityQueue` has no iterator. `eq` on maps and sets compares contents and ignores
  order.

---

## Option\<T>

A tagged "maybe" value, returned by iterators and `String.find` (`stdlib/types/option.tess`).

```tessera
record Option<T>
conform Equal<Option<T>> when T: typename, Equal<T>
conform Hash<Option<T>>  when T: typename, Hash<T>
require T: typename
    tag   : Bool  // true = Present
    value : T  // meaningful only when tag is true
```

```tessera
// construction
%some : Option<S32> = .present(42)
%none : Option<S32> = .absent()

// predicates and extraction take a pointer
claim #opt : Ptr<Option<S32>>
#opt.store(%some)
%is_present : Bool = #opt.is_present()
%is_absent : Bool = #opt.is_absent()
%val     : S32  = #opt.unwrap()  // traps on Absent

// or read the fields of the value directly
%tag : Bool = %some.tag
%v   : S32  = %some.value
```

---

## KVPair\<K, V>

The element type yielded by `DictIter` and `SortedDictIter`.

```tessera
record KVPair<K, V>
require K: typename, V: typename
    key   : K
    value : V
```

It conforms to `Equal` and `Hash` when `K` and `V` do.

---

## Array\<T, N>

A fixed-size inline array (LLVM `[N x T]`). N is a compile-time `U64`. Elements are `get` / `set`; `#arr[%i]` would
be the i-th whole array, since `[]` is plain address arithmetic.

```tessera
%init : Array<S32, 8> = .from([1, 2, 3, 4, 5, 6, 7, 8])
claim #arr : Ptr<Array<S32, 8>>
#arr.store(%init)

%len  : U64 = Array<S32, 8>.length()  // = 8 (typewise)
%elem : S32 = #arr.get(%i)  // traps if out of bounds
#arr.set(%i, %val)  // traps if out of bounds
#first : Ptr<S32> = #arr.to_ptr()  // pointer to element 0
%same  : Bool     = #arr.eq(#other)  // element-wise, needs Equal<T>

// in-place range helpers — half-open [start, end), no bounds checks
#arr.shift_right(%start, %end)  // move [start, end) one slot right
#arr.shift_left(%start, %end)  // move [start, end) one slot left
#arr.copy(%dst_start, #src, %src_start, %count)
```

**Iterator:** `ArrayIter<T, N>.construct(#arr)` → `Iterator<T, ArrayIter<T, N>>`.

---

## List\<T>

A dynamic array. Capacity starts at 4 and doubles.

```tessera
record List<T>
    data     : Ptr<T>
    length   : U64
    capacity : U64
    alloc    : Ptr<Allocator>
```

```tessera
%list_val : List<S32> = .construct(#alloc)
claim #list : Ptr<List<S32>>
#list.store(%list_val)

#list.push(%val)
%last : S32 = #list.pop()  // traps if empty
%elem : S32 = #list.get(%i)  // traps if out of bounds
#list.set(%i, %val)  // traps if out of bounds

%len   : U64  = #list.length()
%empty : Bool = #list.is_empty()
#list.reserve(%capacity)  // grow to at least %capacity
#list.clear()  // length = 0, keeps capacity
#list.sort()  // stable, needs Compare<T>
#list.destruct()
```

**Iterator:** `ListIter<T>.construct(#list)` → `Iterator<T, ListIter<T>>`.

**Text:** a `List<Byte>` is a `Writer`, so it builds text of unknown length:

```tessera
write(#buf, "Hello, {%name}!")  // appends, growing through the list's allocator
%text : String = #buf.to_string()  // a view: valid until the list grows or is destructed
```

---

## CircularList\<T>

A double-ended queue: a dynamic array with a centered start index, so both ends grow without shifting.

```tessera
%dq_val : CircularList<S32> = .construct(#alloc)
claim #circular_list : Ptr<CircularList<S32>>
#circular_list.store(%dq_val)

#circular_list.push_back(%val)  // also: push
#circular_list.push_front(%val)
%back  : S32 = #circular_list.pop_back()  // also: pop — traps if empty
%front : S32 = #circular_list.pop_front()  // traps if empty
%elem  : S32 = #circular_list.get(%i)  // logical index from the front
#circular_list.set(%i, %val)

%len   : U64  = #circular_list.length()
%empty : Bool = #circular_list.is_empty()
#circular_list.clear()
#circular_list.destruct()
```

**Iterator:** `CircularListIter<T>.construct(#circular_list)` → front to back.

---

## Dict\<K, V>

An insertion-ordered open-addressing hash map. `K` needs `HashEqual<K>`.

It has two layers:

- **Entries arrays** (`keys`, `values`, `hashes`, `entry_states`) hold entries in the order they were first
  inserted. Iteration walks these.
- **Slots** is an index table with linear probing. Each cell is `-1` (empty), `-2` (tombstone), or an entry index.

Insertion order is guaranteed. Precisely, iteration visits the live keys in the order their current entries were
created:

- Updating an existing key (`put` on a present key) keeps its position.
- Removing a key and adding it again moves it to the end.
- Growth and rehashing never reorder: `remove` marks the entry dead and leaves a tombstone, and a rehash drops dead
  entries while keeping the survivors in order.

`eq` ignores order: two maps with the same pairs inserted in different orders are equal but iterate differently.

```tessera
%map_val : Dict<S32, S64> = .construct(#alloc)
claim #map : Ptr<Dict<S32, S64>>
#map.store(%map_val)

#map.put(%key, %val)  // insert or update in place
%has     : Bool = #map.contains(%key)
%v       : S64  = #map.get(%key)  // traps if missing — check contains() first
%removed : Bool = #map.remove(%key)  // false if absent

%len  : U64  = #map.length()
%same : Bool = #map.eq(#other)  // same key→value pairs, order ignored
#map.destruct()
```

**Iterator:** `DictIter<K, V>.construct(#map)` → `KVPair<K, V>` in insertion order.

---

## Set\<T>

An insertion-ordered open-addressing hash set with the same two-layer design as `Dict` (keys only). `T` needs
`HashEqual<T>`. The order guarantee is the same as `Dict`'s: `add` of a present element keeps its position, and
removing and re-adding moves it to the end.

```tessera
%set_val : Set<S32> = .construct(#alloc)
claim #set : Ptr<Set<S32>>
#set.store(%set_val)

%added   : Bool = #set.add(%key)  // false if already present
%has     : Bool = #set.contains(%key)
%removed : Bool = #set.remove(%key)  // false if absent
%len     : U64  = #set.length()
%same    : Bool = #set.eq(#other)  // same elements, order ignored
#set.destruct()
```

**Iterator:** `SetIter<T>.construct(#set)` → insertion order.

---

## SortedDict\<K, V>

A sorted map on an order-statistic B-tree (`NODE_KEYS = 7`, nodes store arrays inline). `K` needs `Compare<K>`.

```tessera
%map_val : SortedDict<S32, S64> = .construct(#alloc)
claim #map : Ptr<SortedDict<S32, S64>>
#map.store(%map_val)

#map.put(%key, %val)  // insert or update
%has     : Bool = #map.contains(%key)
%v       : S64  = #map.get(%key)  // traps if missing
%removed : Bool = #map.remove(%key)

// order statistics: rank 0 is the smallest key; traps if out of range
%entry : KVPair<S32, S64> = #map.get_by_rank(%rank)  // a copy: writing a key would break the order
#value : Ptr<S64>         = #map.value_ptr_by_rank(%rank)  // change the value in place; valid until put / remove

%len : U64 = #map.length()
#map.destruct()
```

**Iterator:** `SortedDictIter<K, V>.construct(#map)` → `KVPair<K, V>` in ascending key order. It keeps the path from
the root on an inline stack of 64 levels, so a full walk is O(n) and the iterator allocates nothing.

---

## SortedSet\<T>

A sorted set on its own order-statistic B-tree. `T` needs `Compare<T>`.

```tessera
%set_val : SortedSet<S32> = .construct(#alloc)
claim #set : Ptr<SortedSet<S32>>
#set.store(%set_val)

%added   : Bool = #set.add(%key)  // false if already present
%has     : Bool = #set.contains(%key)
%removed : Bool = #set.remove(%key)
%k       : S32  = #set.get_by_rank(%rank)  // rank-th smallest; traps if out of range
%len     : U64  = #set.length()
#set.destruct()
```

**Iterator:** `SortedSetIter<T>.construct(#set)` → ascending order, O(n) for a full walk, like `SortedDictIter`.

---

## SortedList\<T>

A sorted sequence that keeps duplicates (`T: Compare<T>`). `push` puts a value after every equal one, so equal values
stay in the order they came; positions count in sorted order. The elements live in a B-tree keyed by position
(subtree counts, no keys), so `get` and `remove` at a position cost O(log n); `push`, `rank`, and `contains` binary
search over `get`, O(log² n).

```tessera
%list_val : SortedList<S32> = .construct(#alloc)
claim #list : Ptr<SortedList<S32>>
#list.store(%list_val)

#list.push(%val)  // in sorted order, after equal values
%v : S32 = #list.get(%i)  // the %i-th smallest; get_by_rank is the same
%r : U64 = #list.rank(%val)  // how many elements are less than %val
%has : Bool = #list.contains(%val)
%old : S32 = #list.remove(%i)  // returns the removed element
%len : U64 = #list.length()
#list.destruct()
```

There's no positional `insert` or `set`: either could break the order. To change a value, `remove` it and `push` the
new one.

**Iterator:** `SortedListIter<T>.construct(#list)` → ascending order, O(n) for a full walk, like `SortedDictIter`.

---

## PriorityQueue\<T>

A binary min-heap ordered by `Priority<T>`: `a.less(b)` is `true` when `a` should be closer to the top.

```tessera
%pq_val : PriorityQueue<Task> = .construct(#alloc)
claim #pq : Ptr<PriorityQueue<Task>>
#pq.store(%pq_val)

#pq.push(%task)
%top   : Task = #pq.peek()  // traps if empty
%next  : Task = #pq.pop()  // traps if empty
%len   : U64  = #pq.length()
%empty : Bool = #pq.is_empty()
#pq.reserve(%capacity)
#pq.clear()
#pq.destruct()
```

---

## Iterator Pattern

Every iterator conforms to `Iterator<T, Iter>`:

```tessera
concept Iterator<T, Iter>
require T: typename
    routine Self.next(#self: Ptr<Self>) -> Option<T>
```

`next` mutates the iterator, so the iterator lives in a stack slot too:

```tessera
routine sum_list(#list: Ptr<List<S64>>) -> S64
    block entry():
        %it_val : ListIter<S64> = .construct(#list)
        claim #it : Ptr<ListIter<S64>>
        #it.store(%it_val)
        jump loop(#it, 0)

    block loop(#it: Ptr<ListIter<S64>>, %acc: S64):
        %opt : Option<S64> = #it.next()
        %has : Bool        = %opt.tag
        branch %has ? body(#it, %acc, %opt) : return(%acc)

    block body(#it: Ptr<ListIter<S64>>, %acc: S64, %opt: Option<S64>):
        %v : S64 = %opt.value
        jump loop(#it, %acc.add(%v))
```

For plain index-based traversal of a `List`, a `get(%i)` loop is just as direct. See
[Control Flow → Loop Patterns](Control-Flow#loop-patterns).

---

## Collections as Text

Every collection conforms to `Represent` and `Diagnose` when its elements conform to `Diagnose`, writing them in iteration order: lists
(`List`, `SortedList`, `CircularList`, `PriorityQueue`) as `[1, 2, 3]`, sets as `{1, 2, 3}`, and maps as
`{"a": 1, "b": 2}`. Both write the elements with `diagnose`, so strings keep their quotes: a `List<String>` is
`["a", "b"]` either way. A `PriorityQueue` writes its heap array, the
top first. In `write(#out, "{...}")` a pointer writes its address, so load the collection: `{#list.load()}`.

---

## Complexity Summary

| Collection    | Lookup            | Insert           | Delete            | Iteration order |
|---------------|-------------------|------------------|-------------------|-----------------|
| Array         | O(1) index        | n/a              | n/a               | index           |
| List          | O(1) index        | O(1) amortized push | O(1) pop       | index           |
| CircularList         | O(1) index        | O(1) amortized both ends | O(1) both ends | front → back |
| Dict       | O(1) avg          | O(1) avg         | O(1) avg          | insertion       |
| Set       | O(1) avg          | O(1) avg         | O(1) avg          | insertion       |
| SortedDict      | O(log n)          | O(log n)         | O(log n)          | sorted          |
| SortedSet      | O(log n)          | O(log n)         | O(log n)          | sorted          |
| SortedList     | O(log n) index    | O(log² n) push   | O(log n) at index | sorted          |
| PriorityQueue | O(1) peek         | O(log n)         | O(log n) pop      | none            |
