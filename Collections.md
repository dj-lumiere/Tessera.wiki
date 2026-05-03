# Collections

All collections take an explicit `Allocator`.

---

## Option\<T>

Some/None tagged sum type — used for iterator return values, search results, etc.

```disl
struct Option<T>
    tag: Bool      ; true = Some, false = None
    value: T
```

```disl
; construction
%some: Option<I32> = Option<I32>.some(42)
%none: Option<I32> = Option<I32>.none()

; predicates
%is_some: Bool = %opt.is_some()
%is_none: Bool = %opt.is_none()

; value extraction (verify Some first)
%val: I32 = %opt.unwrap()
```

---

## List\<T>

Dynamic array — capacity managed automatically.

```disl
struct List<T>
    require T: typename
    data: Ptr<T>
    length: I64
    capacity: I64
    alloc: Ptr<Allocator>
```

```disl
; construction
%list: List<I32> = List<I32>.new(#alloc)

; add/remove
#list.push(%val, #alloc)
%val: I32 = #list.pop()

; access
%elem: I32 = #list.get(%i)
#list.set(%i, %val)

; info
%len: I64 = #list.length()

; reserve capacity
#list.reserve(%capacity, #alloc)

; free
#list.free(#alloc)
```

**Iterator:**

```disl
%iter: ListIter<I32> = #list.iter()
; satisfies Iterator<I32, ListIter<I32>>
%opt: Option<I32> = #iter.next()
```

---

## Array\<T, N>

Fixed-size array — size is a compile-time constant.

```disl
; construction
#arr: Ptr<Array<I32, 8>> = alloca<Array<I32, 8>>([1,2,3,4,5,6,7,8])

; stdlib helpers (Array<T, N>)
%len: I64 = Array<I32, 8>.length()    ; = 8
%elem: I32 = Array<I32, 8>.get(#arr, %i)
Array<I32, 8>.set(#arr, %i, %val)
```

---

## Deque\<T>

Double-ended queue — O(1) insert/remove at both ends.

```disl
%deque: Deque<I32> = Deque<I32>.new(#alloc)

#deque.push_back(%val, #alloc)
#deque.push_front(%val, #alloc)
%back: I32 = #deque.pop_back()
%front: I32 = #deque.pop_front()
%len: I64 = #deque.length()
#deque.free(#alloc)
```

---

## HashMap\<K, V>

Open-addressing hash map (linear probing), struct-of-arrays layout.

- Requires `HashEqual<K, Ops>` concept

```disl
%map: HashMap<I32, I64, I32Ops> = HashMap<I32, I64, I32Ops>.new(#alloc)

; insert/lookup/remove
#map.insert(%key, %val, #alloc)
%opt: Option<I64> = #map.get(%key)
%removed: Bool = #map.remove(%key)

; predicates
%has: Bool = #map.contains(%key)
%len: I64 = #map.length()
#map.free(#alloc)
```

---

## HashSet\<K>

Open-addressing hash set — backed by HashMap.

```disl
%set: HashSet<I32, I32Ops> = HashSet<I32, I32Ops>.new(#alloc)

#set.insert(%key, #alloc)
%has: Bool = #set.contains(%key)
%removed: Bool = #set.remove(%key)
%len: I64 = #set.length()
#set.free(#alloc)
```

---

## BTreeMap\<K, V>

Sorted map — B-tree (NODE_KEYS=7). Supports order statistics.

- Requires `Compare<K, Ops>` concept

```disl
%map: BTreeMap<I32, I64, I32Cmp> = BTreeMap<I32, I64, I32Cmp>.new(#alloc)

#map.insert(%key, %val, #alloc)
%opt: Option<I64> = #map.get(%key)
%has: Bool = #map.contains(%key)
%removed: Bool = #map.remove(%key, #alloc)

; info
%len: I64 = #map.length()

; iterator (sorted order)
%iter: BTreeMapIter<I32, I64> = #map.iter()
%kv: Option<KVPair<I32, I64>> = #iter.next()
#map.free(#alloc)
```

---

## BTreeSet\<K>

Sorted set — backed by BTreeMap.

```disl
%set: BTreeSet<I32, I32Cmp> = BTreeSet<I32, I32Cmp>.new(#alloc)

#set.insert(%key, #alloc)
%has: Bool = #set.contains(%key)
#set.remove(%key, #alloc)
%len: I64 = #set.length()
#set.free(#alloc)
```

---

## BTreeList\<T>

B-tree-based list — optimized for indexed access.

```disl
%list: BTreeList<I32> = BTreeList<I32>.new(#alloc)

#list.insert(%i, %val, #alloc)
%val: I32 = #list.get(%i)
#list.remove(%i, #alloc)
%len: I64 = #list.length()
#list.free(#alloc)
```

---

## PriorityQueue\<T>

Min-heap priority queue — comparator customizable.

- Requires `Priority<T, Ops>` concept

```disl
%pq: PriorityQueue<I32, I32Priority> = PriorityQueue<I32, I32Priority>.new(#alloc)

#pq.push(%val, #alloc)
%min: I32 = #pq.peek()
%min: I32 = #pq.pop()
%len: I64 = #pq.length()
%empty: Bool = #pq.is_empty()
#pq.free(#alloc)
```

---

## Iterator Pattern

All collections provide an iterator satisfying `Iterator<T, Iter>`.

```disl
concept Iterator<T, Iter>
    routine Iter.next(#iter: Ptr<Iter>) -> Option<T>
```

```disl
; List traversal example
%iter: ListIter<I32> = #list.iter()
jump iter_loop()

block iter_loop():
    %opt: Option<I32> = #iter.next()
    branch %opt.is_none() ? iter_done() : iter_body()

block iter_body():
    %val: I32 = %opt.unwrap()
    ; ... process
    jump iter_loop()

block iter_done():
    ; done
    return()
```

---

## KVPair\<K, V>

Key-value pair returned by BTreeMap/HashMap iterators.

```disl
struct KVPair<K, V>
    require K: typename
    require V: typename
    key: K
    value: V
```

---

## Complexity Summary

| Collection    | Lookup    | Insert         | Delete   | Notes         |
|---------------|-----------|----------------|----------|---------------|
| List          | O(n)      | O(1) amortized | O(n)     | dynamic array |
| Deque         | O(n)      | O(1)           | O(1)     | both ends     |
| HashMap       | O(1) avg  | O(1) avg       | O(1) avg | hash          |
| HashSet       | O(1) avg  | O(1) avg       | O(1) avg | hash          |
| BTreeMap      | O(log n)  | O(log n)       | O(log n) | sorted        |
| BTreeSet      | O(log n)  | O(log n)       | O(log n) | sorted        |
| BTreeList     | O(log n)  | O(log n)       | O(log n) | indexed       |
| PriorityQueue | O(1) peek | O(log n)       | O(log n) | min-heap      |
