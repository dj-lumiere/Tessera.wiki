# Examples and Patterns

---

## Binary Search

```disl
routine binary_search(#arr: Ptr<I32>, %length: I64, %target: I32) -> I64
    block entry():
        jump loop(0, %length)

    block loop(%lo: I64, %hi: I64):
        %done: Bool = sge(%lo, %hi)
        branch %done ? not_found() : check(%lo, %hi)

    block check(%lo: I64, %hi: I64):
        %diff: I64 = %hi - %lo
        %half: I64 = sdiv(%diff, 2)
        %mid: I64 = %lo + %half
        %v: I32 := #arr[%mid]
        select:
            %v == %target -> found(%mid)
            slt(%v, %target) -> loop_higher(%mid, %hi)
            _ -> loop(%lo, %mid)

    block loop_higher(%mid: I64, %hi: I64):
        %new_lo: I64 = %mid + 1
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
        %is_upper_lo: Bool = sge(%c, 'A')
        %is_upper_hi: Bool = sle(%c, 'Z')
        %is_upper: Bool = %is_upper_lo & %is_upper_hi
        branch %is_upper ? shift_it() : keep_it()

    block shift_it():
        %offset: I32 = sext<I8, I32>(%c - 'A')
        %shifted: I32 = srem(%offset + %shift, 26)
        %new_offset: I8 = trunc<I32, I8>(%shifted)
        %new_c: I8 = bitcast<I8, I8>(%new_offset) + 'A'
        return(%new_c)

    block keep_it():
        return(%c)

routine caesar_encrypt(#text: Ptr<I8>, %length: I64, %shift: I32, #out: Ptr<I8>) -> Void
    block entry():
        jump loop(0)

    block loop(%i: I64):
        %done: Bool = sge(%i, %length)
        branch %done ? finish() : process(%i)

    block process(%i: I64):
        %c: I8 := #text[%i]
        %new_c: I8 = caesar_shift(%c, %shift)
        #out[%i] = %new_c
        %next: I64 = %i + 1
        jump loop(%next)

    block finish():
        #out[%length] = '\0'
        return()
```

**Key patterns:**

- I8 arithmetic: `%c - 'A'` → I8 result
- Explicit type conversions: `sext`, `trunc`, `bitcast`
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
        return(slt(%a.dist, %b.dist))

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
        %done: Bool = sge(%i, %n)
        branch %done ? init_done() : init_set(%i)

    block init_set(%i: I64):
        #dist_out[%i] = 0x7fffffff   ; INF
        jump init_loop(%i + 1)

    block init_done():
        #dist_out[%src] = 0
        %pq: PriorityQueue<State> = PriorityQueue<State, StatePriority>.new(#alloc)
        #pq.push(State { dist = 0, node = %src }, #alloc)
        jump pq_loop()

    block pq_loop():
        %empty: Bool = #pq.is_empty()
        branch %empty ? done() : process_top()

    block process_top():
        %state: State = #pq.pop()
        %cur_dist: I32 := #dist_out[%state.node]
        ; skip stale entries
        branch sgt(%state.dist, %cur_dist) ? pq_loop() : relax(%state)

    block relax(%state: State):
        %edges: List<Edge> = #graph.get(%state.node)
        jump edge_loop(%state, 0)

    block edge_loop(%state: State, %i: I64):
        %done: Bool = sge(%i, %edges.length())
        branch %done ? pq_loop() : process_edge(%state, %i)

    block process_edge(%state: State, %i: I64):
        %edge: Edge = %edges.get(%i)
        %new_dist: I32 = %state.dist + %edge.weight
        %old_dist: I32 := #dist_out[%edge.to]
        branch slt(%new_dist, %old_dist) ? update(%state, %i, %edge, %new_dist) : next_edge(%state, %i)

    block update(%state: State, %i: I64, %edge: Edge, %new_dist: I32):
        #dist_out[%edge.to] = %new_dist
        #pq.push(State { dist = %new_dist, node = %edge.to }, #alloc)
        jump next_edge(%state, %i)

    block next_edge(%state: State, %i: I64):
        jump edge_loop(%state, %i + 1)

    block done():
        #pq.free(#alloc)
        return()
```

**Key patterns:**

- PriorityQueue with custom `Priority` Ops
- Stale entry skip: `branch sgt(...) ? pq_loop() : ...`
- Nested loops: outer (PQ), inner (edge traversal)

---

## Lazy Segment Tree Pattern

```disl
; Range sum + range add
struct SumOps

routine SumOps.combine(%l: I64, %r: I64) -> I64
    block entry():
        return(%l + %r)

routine SumOps.apply(%val: I64, %lazy: I64, %len: I64) -> I64
    block entry():
        return(%val + %lazy * %len)

routine SumOps.compose(%newer: I64, %older: I64) -> I64
    block entry():
        return(%newer + %older)

routine SumOps.identity_value() -> I64
    block entry():
        return(0)

routine SumOps.identity_lazy() -> I64
    block entry():
        return(0)

routine SumOps.is_identity_lazy(%lazy: I64) -> Bool
    block entry():
        return(%lazy == 0)
```

The segment tree core is implemented generically with a `LazySegmentOps<T, L, Ops>` concept.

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
        %done: Bool = sge(%i, 100)
        branch %done ? return_ptr() : set_val(%i)

    block set_val(%i: I64):
        #p[%i] = trunc<I64, I32>(%i)
        jump fill(%i + 1)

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
        branch #f == null ? open_failed() : opened(#f)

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
    %done: Bool = sge(%i, %n)
    branch %done ? exit() : body(%i)

block body(%i: I64):
    ; use %i
    jump loop(%i + 1)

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
    jump loop(%i + 1)
```
