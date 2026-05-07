# Examples and Patterns

---

## Binary Search

```disl
routine binary_search(#arr: Ptr<I32>, %length: I64, %target: I32) -> I64
    block entry():
        jump loop(0, %length)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = %lo.sge(%hi)
        branch %done ? not_found() : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %diff: I64 = %hi.sub(%lo)
        %half: I64 = %diff.sdiv(2)
        %mid: I64 = %lo.add(%half)
        %v: I32 := #arr[%mid]
        select:
            %v.eq(%target) -> found(%mid)
            %v.slt(%target) -> loop_higher(%mid, %hi)
            _ -> loop(%lo, %mid)

    block loop_higher(%mid: I64, %hi: I64):
        %new_lo: I64 = %mid.add(1)
        jump loop(%new_lo, %hi)

    block found(%i: I64):
        return(%i)

    block not_found():
        return(-1)
```

**Key patterns:**

- Loop state via block parameters (`%lo`, `%hi`)
- Three-way condition via `select`
- Early exit via dedicated block

---

## Caesar Cipher

```disl
routine caesar_shift(%c: I8, %shift: I32) -> I8
    block entry():
        %is_upper_lo: Bool = %c.sge('A')
        %is_upper_hi: Bool = %c.sle('Z')
        %is_upper: Bool = %is_upper_lo.bitand(%is_upper_hi)
        branch %is_upper ? shift_it() : keep_it()

    block shift_it():
        %c_a: I8 = %c.sub('A')
        %offset: I32 = %c_a.to_i32()
        %sum: I32 = %offset.add(%shift)
        %shifted: I32 = %sum.srem(26)
        %new_offset: I8 = %shifted.trunc<I8>()
        %new_c: I8 = %new_offset.add('A')
        return(%new_c)

    block keep_it():
        return(%c)

routine caesar_encrypt(#text: Ptr<I8>, %length: I64, %shift: I32, #out: Ptr<I8>) -> Void
    block entry():
        jump loop(0)

    block loop(%i: I64):
        %done: Bool = %i.sge(%length)
        branch %done ? finish() : process(%i)

    block process(%i: I64):
        %c: I8 := #text[%i]
        %new_c: I8 = caesar_shift(%c, %shift)
        #out[%i] = %new_c
        %next: I64 = %i.add(1)
        jump loop(%next)

    block finish():
        #out[%length] = '\0'
        return()
```

**Key patterns:**

- I8 arithmetic: `%c.sub('A')` → I8 result
- Explicit type conversions: `to_i<N>`, `to_u<N>`, `trunc`
- Array traversal loop

---

## Dijkstra's Shortest Path

```disl
struct Edge
    to: I64
    weight: I32

struct State
    dist: I32
    node: I64

; Priority comparison (smaller distance = higher priority)
struct StatePriority

routine StatePriority.higher_priority(%a: State, %b: State) -> Bool
    block entry():
        %ad: I32 = %a.dist
        %bd: I32 = %b.dist
        %r: Bool = %ad.slt(%bd)
        return(%r)

routine dijkstra(
    #graph: Ptr<List<List<Edge>>>,
    %src: I64,
    %n: I64,
    #dist_out: Ptr<I32>,
    #alloc: Ptr<Allocator>
) -> Void
    block entry():
        ; initialize distance array
        jump init_loop(0)

    block init_loop(%i: I64):
        %done: Bool = %i.sge(%n)
        branch %done ? init_done() : init_set(%i)

    block init_set(%i: I64):
        #dist_out[%i] = 0x7fffffff   ; INF
        %next_i: I64 = %i.add(1)
        jump init_loop(%next_i)

    block init_done():
        #dist_out[%src] = 0
        %pq: PriorityQueue<State> = PriorityQueue<State, StatePriority>.new(#alloc)
        #pq.push(State { dist: 0, node: %src }, #alloc)
        jump pq_loop()

    block pq_loop():
        %empty: Bool = #pq.is_empty()
        branch %empty ? done() : process_top()

    block process_top():
        %state: State = #pq.pop()
        %cur_dist: I32 := #dist_out[%state.node]
        %sd: I32 = %state.dist
        %stale: Bool = %sd.sgt(%cur_dist)
        branch %stale ? pq_loop() : relax(%state)

    block relax(%state: State):
        %edges: List<Edge> = #graph.get(%state.node)
        jump edge_loop(%state, 0)

    block edge_loop(%state: State, %i: I64):
        %edge_count: I64 = %edges.length()
        %done: Bool = %i.sge(%edge_count)
        branch %done ? pq_loop() : process_edge(%state, %i)

    block process_edge(%state: State, %i: I64):
        %edge: Edge = %edges.get(%i)
        %sd: I32 = %state.dist
        %ew: I32 = %edge.weight
        %new_dist: I32 = %sd.add(%ew)
        %old_dist: I32 := #dist_out[%edge.to]
        %better: Bool = %new_dist.slt(%old_dist)
        branch %better ? update(%state, %i, %edge, %new_dist) : next_edge(%state, %i)

    block update(%state: State, %i: I64, %edge: Edge, %new_dist: I32):
        #dist_out[%edge.to] = %new_dist
        #pq.push(State { dist: %new_dist, node: %edge.to }, #alloc)
        jump next_edge(%state, %i)

    block next_edge(%state: State, %i: I64):
        %next_i: I64 = %i.add(1)
        jump edge_loop(%state, %next_i)

    block done():
        #pq.free(#alloc)
        return()
```

**Key patterns:**

- PriorityQueue with custom `Priority` Ops
- Stale entry skip: compare dist before relaxing
- Nested loops: outer (PQ), inner (edge traversal)

---

## Lazy Segment Tree Pattern

```disl
; Range sum + range add
; T = I64 (aggregate value), L = I64 (additive lazy tag)
; Both roles satisfied by adding the required routines to I64.

routine I64.combine(%self: I64, %right: I64) -> I64
    block entry():
        %sum: I64 = %self.add(%right)
        return(%sum)

routine I64.apply(%self: I64, %lazy: I64, %len: I64) -> I64
    block entry():
        %product: I64 = %lazy.mul(%len)
        %result: I64 = %self.add(%product)
        return(%result)

; T.identity() and L.identity() both resolve to I64.identity() when T = L = I64.
routine I64.identity() -> I64
    block entry():
        return(0)

routine I64.compose(%self: I64, %older: I64) -> I64
    block entry():
        %sum: I64 = %self.add(%older)
        return(%sum)

routine I64.is_identity_lazy(%self: I64) -> Bool
    block entry():
        %r: Bool = %self.eq(0)
        return(%r)

; usage
%tree: LazySegmentTree<I64, I64> = LazySegmentTree<I64, I64>.new(%n, #alloc)
```

The segment tree core is implemented generically with a `LazySegmentOps<T, L>` concept.

---

## Manual Union Pattern (Result\<T, E>)

```disl
; compute size/alignment with sizeof + alignof
const RESULT_SIZE: I64 = max(sizeof<I64>(), sizeof<I32>())
const RESULT_ALIGN: I64 = max(alignof<I64>(), alignof<I32>())

struct ResultStorage
    @aligned(RESULT_ALIGN)
    data: Array<I8, RESULT_SIZE>
    tag: Bool    ; true = Ok, false = Err

routine ResultStorage.set_ok(#self: Ptr<ResultStorage>, %val: I64) -> Void
    block entry():
        #ptr: Ptr<I64> = bitcast<Ptr<Array<I8, RESULT_SIZE>>, Ptr<I64>>(#self.data)
        #ptr = %val
        #self.tag = true
        return()

routine ResultStorage.get_ok(#self: Ptr<ResultStorage>) -> I64
    block entry():
        #ptr: Ptr<I64> = bitcast<Ptr<Array<I8, RESULT_SIZE>>, Ptr<I64>>(#self.data)
        %val: I64 := #ptr
        return(%val)
```

**Key patterns:**

- `sizeof`, `alignof`, `max` to compute union size
- `bitcast` to reinterpret the same memory as a different type
- tag field to track which variant is active

---

## Allocator Pattern

```disl
; using the heap allocator
routine create_data(#alloc: Ptr<Allocator>) -> Ptr<I32>
    block entry():
        #p: Ptr<I32> = alloc<I32>(#alloc, 100)
        jump fill(0)

    block fill(%i: I64):
        %done: Bool = %i.sge(100)
        branch %done ? return_ptr() : set_val(%i)

    block set_val(%i: I64):
        %v: I32 = %i.trunc<I32>()
        #p[%i] = %v
        %next: I64 = %i.add(1)
        jump fill(%next)

    block return_ptr():
        return(#p)

; caller decides the allocator
routine main() -> I32
    block entry():
        %heap_alloc: Allocator = make_heap_allocator()
        #alloc: Ptr<Allocator> = alloca<Allocator>(%heap_alloc)

        #data: Ptr<I32> = create_data(#alloc)
        ; ... use
        free<I32>(#alloc, #data)
        return(0)
```

---

## C FFI Pattern

```disl
; declarations
@[external("c"), callconv("c"), symbol("printf")]
routine c_printf(#fmt: Ptr<I8>, %x: I64) -> I32

@[external("c"), callconv("c"), symbol("fopen")]
routine c_fopen(#path: Ptr<I8>, #mode: Ptr<I8>) -> Ptr<Void>

@[external("c"), callconv("c"), symbol("fclose")]
routine c_fclose(#file: Ptr<Void>) -> I32

; usage
routine main() -> I32
    block entry():
        c_printf("Hello, %lld!\n", 42)

        #f: Ptr<Void> = c_fopen("data.txt", "r")
        %f_null: Bool = #f.is_null()
        branch %f_null ? open_failed() : opened(#f)

    block open_failed():
        c_printf("Failed to open\n", 0)
        return(1)

    block opened(#f: Ptr<Void>):
        ; ... file processing
        c_fclose(#f)
        return(0)
```

---

## Loop Pattern Collection

### while pattern

```disl
; while (cond) { body }
jump loop()

block loop():
    %cond: Bool = ...
    branch %cond ? body() : exit()

block body():
    ; process
    jump loop()

block exit():
    return()
```

### for i pattern

```disl
; for (i = 0; i < n; i++) { body(i) }
jump loop(0)

block loop(%i: I64):
    %done: Bool = %i.sge(%n)
    branch %done ? exit() : body(%i)

block body(%i: I64):
    ; use %i
    %next: I64 = %i.add(1)
    jump loop(%next)

block exit():
    return()
```

### do-while pattern

```disl
; do { body } while (cond)
jump body()

block body():
    ; process
    %cond: Bool = ...
    branch %cond ? body() : exit()

block exit():
    return()
```

### break pattern

```disl
; conditional exit from loop
block loop(%i: I64):
    %found: Bool = ...
    branch %found ? break_out(%i) : continue_loop(%i)

block break_out(%i: I64):
    ; post-exit processing
    return(%i)

block continue_loop(%i: I64):
    ; next iteration
    %next: I64 = %i.add(1)
    jump loop(%next)
```

---

## Antipatterns

### Wrapper block for a single return

Jumping to a block whose only statement is `return` is noise — use the inline terminator directly.

```disl
; antipattern
branch %done ? finish(%result) : continue(%i)

block finish(%v: T):
    return(%v)

; correct
branch %done ? return(%result) : continue(%i)
```

The same applies to unconditional jumps:

```disl
; antipattern
jump done(%result)

block done(%v: T):
    return(%v)

; correct
return(%result)
```

`return` is an inline terminator — it can appear anywhere a block call can. A single-statement return block adds indirection without adding meaning.
